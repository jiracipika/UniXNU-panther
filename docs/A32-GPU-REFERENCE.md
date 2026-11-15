# hakios-a32 GPU stack: what transfers to panther's G710 (CSF)

Reference: /home/rs/.zcode/workspace/7b8c309e-270a-422e-8f9e-0bd0f9992543/references/hakios-a32
(HakiOS, Samsung Galaxy A32 4G, MT6769T, Mali-G52 MC2 Bifrost, XNU 8796.121.2). All A32 paths
below are relative to that clone. Read-only; nothing here modifies it.

A32 = job-manager Mali (Bifrost, no firmware, panfrost UAPI). Panther = Mali-G710 Valhall v10
(10.8), CSF command-stream frontend, no job manager. Established facts (given, do not re-derive):
panfrost CANNOT drive CSF; kernel route is panthor (VM_BIND UAPI, queue groups, syncobjs, tiler
heaps, mali_csffw.bin arch-10.8); Mesa panvk v10 covers Valhall over panthor UAPI; omarchy-mobile
already ran panthor+panvk GLES3.1/Vulkan1.4 on panther at a fixed 151 MHz stub clock (PMU G3D
regs 0x18061e00-0x18062010 EL3-only, never touch CMU_G3D PLLs). GPU node "google,gs201-mali"
0x28000000 size 0x480000, IRQs SPI 329/330/328.

## Layer table

| Layer | What A32 has | Transfers to G710-CSF? | Why |
| --- | --- | --- | --- |
| JM register bring-up | `kernel/bsd/dev/hakios.mali.c` `mali_up()`: mux/SPM domains/BG3D gate/soft reset/core poweron (6 steps) | NO | CSF has no job manager, no JS slots, no GPU_CMD soft-reset flow; panthor owns CSF queue setup and mali_csffw.bin does scheduling. Power/clock story differs (MTK SPM vs gs201 EL3-locked PMU). |
| Hand-rolled GPU page tables + VA allocator | `hakios.mali.c` `map_page()`/`as0_update()`/`redwood_mali_address()` (3-level AArch64 4K, TRANSCFG mode 6, monotonic VA from 0x01000000) | NO | panthor's VM (VM_BIND) is the address space; kernel owns PTEs, TLB ops, VA. Redundant and wrong to duplicate. |
| panfrost UAPI shapes | `hakios.mali.cpp` lines 63-186: panfrost_drm.h ioctl numbers/structs verbatim (SUBMIT 0x40, CREATE_BO 0x42, ...) | NO as literal UAPI | panvk v10 speaks panthor UAPI (DRM_PANTHOR_*: BO create, VM_BIND, GROUP_SUBMIT, tiler heap config). The uapi structs in this doc are JM-shaped and dead on CSF. |
| Single in-order queue + seq numbers | `hakios.mali.c` `redwood_mali_enqueue/wait/done/last` (lines 1004-1076), one worker thread (`mali_worker`, line 941) | PARTIAL | The concept (submit returns seq, waiters poll/sleep on it) maps to panthor syncobj points from GROUP_SUBMIT; but panthor+CSF runs concurrent queue groups, not one serialized chain. |
| Syncobj emulation | `hakios.mali.cpp` `syncobjWait/syncobjArray` (625-698) + `redwood_mali_done()` snapshots | PARTIAL | Real DRM synctobj UAPI exists in panthor backed by kernel fences; no more "always signalled" shortcut (which only worked because A32 drained every job). The wait-with-lock-released pattern is worth keeping. |
| IOKit service + user-client skeleton | `hakios.mali.cpp` `RedwoodMali`/`RedwoodMaliUserClient` (IOService, externalMethod union dispatch, clientMemoryForType for BO mmap) | YES (with changes) | This is exactly the layer we reimplement above panthor, with panthor ioctl numbers. See next section. |
| BO lifecycle | createBO via `IOBufferMemoryDescriptor` (WC), mmap via `clientMemoryForType`, free waits last_seq then unmaps (`hakios.mali.cpp` 339-430, 731-753) | YES (with changes) | Memory objects and the mmap-by-handle contract transfer; backing GEM object + VM_BIND replaces hand mapping. |
| MiniIOSurface + maliSeq sync | `MiniIOSurface.h` field `maliSeq` (121), `MiniIOSurfaceDrawn()` (`hakios.gpu.cpp` 219-234), snapshot-at-queue-time discipline | YES | Hardware-independent; this is the layer the display and CoreAnimation sit on. Needed above panthor unchanged. |
| Bifrost compiler path | y2sios `libredwoodair` links `libpanfrost_bifrost` (docs/metal-a32.md lines 8-13) | NO | G710 needs the Valhall compiler (panvk v10 / libpanfrost_valhall). AIR->NIR front end and the two `air-integer-ubo.patch` fixes are concept-level only. |
| Mesa-on-Darwin shim | `tools/mesa/hakios-drm/hakios.drm.c` + `panfrost-darwin.patch` | YES (with changes) | pan_kmod already has a panthor backend upstream; the shim only routes it. Keep the mmap-offset and BO-cache lessons. |
| Display/flip layer | `MiniIOMobileFramebuffer.cpp` swap queue, per-surface GPU waits, refresh beat | PARTIAL | Architecture and sync discipline transfer; MTK DSI kick/busy/TE registers do not. gs201 DECON/DSIM facts differ (below). |
| Metal plugin discovery | `IOAcceleratorES::setProperties` MetalPluginName + union bind of RedwoodMetal.bundle (docs/metal-a32.md 26-48) | PARTIAL | The mechanism transfers; a Valhall Metal runtime is a separate future project (y2sios runtime is generic, encoder must become Valhall). |

## The IOKit-service architecture (re-implement this against panthor UAPI)

### Service and user-client model

- `RedwoodMali` is an `IOService` started by the kernel driver once bring-up reaches step 6
  (`hakios.mali.c` `mali_thread()` line 1084 calls `RedwoodMaliStart()`, `hakios.mali.cpp`
  249-267 attaches it to the platform expert, sets `kIOUserClientClassKey` =
  "RedwoodMaliUserClient", `registerService()`).
- `RedwoodMaliUserClient::start()` (301-318) refuses clients while the GPU is not ready
  (`redwood_mali_ready()`), then allocates per-client tables: `fBuffers[MALI_BUFFERS=4096]`
  (handle n = fBuffers[n-1]) and `fSyncobjs[1024]` (~0 = free slot). Handles are per-client,
  1-based, never reused until freed.
- One process-wide global lock `gMaliLock` plus a separate job lock (`hakios.mali.c` 544-552);
  waits are deliberately dispatched OUTSIDE the lock (`externalMethod` lines 793-819: kRedwoodWait,
  kPanfrostWaitBO, kDrmSyncobjWait first, everything else under the lock). Lesson: do not hold
  the service lock across a GPU wait; A32 lost a whole core to that before the queue existed
  (`hakios.mali.c` comment at 554-560).

### How DRM ioctls map onto user clients

- `externalMethod` (755-931) is a single dispatcher: the selector is the low byte of the Linux
  ioctl number (shim side: `hakios.drm.c` `drmIoctl()` `request & 0xff`), the input struct is
  memcpy'd into a union of all uapi structs, dispatched, and copied back byte-for-byte
  (`answer:` label 925-929). No per-method dispatch tables; `IOConnectCallStructMethod` carries
  struct in/out. Keep this shape for panthor: union of drm_panthor_* structs, selector = ioctl
  nr.
- Custom (non-Linux) selectors sit above 0x7b so they never collide: kRedwoodSyncobjSet/Get
  0x7b/0x7c, kRedwoodWait 0x7d, kRedwoodSurface 0x7e, kRedwoodShow 0x7f (`hakios.mali.cpp`
  73-77). The Metal driver's libdrm uses them (docs/metal-a32.md 19-24).
- GET_PARAM is answered from hardware registers (`hakios.mali.c`
  `redwood_mali_parameter()` 699-773). For panthor this becomes a passthrough (panthor reports
  everything via its own GET_PARAMS) plus GPU_TIMESTAMP frequency.

### BO lifecycle

- CREATE_BO (405-430): `IOBufferMemoryDescriptor::inTaskWithOptions(kernel_task, kIODirectionInOut
  | kIOMemoryKernelUserShared | kIOMapWriteCombineCache, size, PAGE_SIZE)`; every 4 KB page's
  physical segment entered into GPU tables (`newBuffer()` 359-402 walks
  `getPhysicalSegment(..., kIOMemoryMapperNone)`); handle + GPU VA returned in the uapi struct.
- MMAP_BO (833-836): returns offset = handle << 12; the actual mapping happens when the client
  maps "client memory of type == handle": `clientMemoryForType()` (731-753) retains
  `b->memory` and sets `kIOMapInhibitCache` for program-written buffers (Metal buffers,
  command streams), 0 options (keep existing mapping) for IOSurface-backed ones. This is the
  whole mmap story: no VM tricks, the memory descriptor IS the BO.
- IOSurface import (kRedwoodSurface, `surfaceBuffer()` 438-496): `MiniIOSurfaceCopy(sid)` ->
  `IOSubMemoryDescriptor::withSubRange(s->memory, PAGE_SIZE, allocSize, ...)` (pixels start after
  the shared-state page, `MiniIOSurface.h` 108-122); kRedwoodDescribe=0xffffffff asks for
  geometry only; a surface already imported returns the same buffer. The surface is held until
  the buffer is freed (`MiniIOSurfaceDrop` in `freeBuffer()`).
- GEM_CLOSE -> `freeBuffer()` (339-352): waits `b->last_seq` (max 2 s) so no in-flight job still
  references it, unmaps GPU pages, releases memory, drops surface. For panthor: replace
  wait-last-seq with a syncobj wait on the last submit's point, then DRM_PANTHOR_BO_DESTROY.
- Madvise answered retained=1, SetLabelBO ignored (845-849) -- fine to keep stubbing.
- No dmabuf/fd sharing at all (`hakios.drm.c` 248-250 stubs drmPrimeHandleToFD with ENOSYS).
  panthor UAPI has the same gap (no prime); surfaces cross processes via MiniIOSurface mach
  ports instead.

### Submission / wait model

- SUBMIT (504-617): copyin `bo_handles`, (debug) dump first 4 job descriptors, cache-clean every
  named BO <= 1 MB with `redwood_mali_to_memory()` (`dc civac` per 64 B + `dsb sy`,
  `hakios.mali.c` 86-102 -- CPU caches are NOT coherent with the GPU; big BOs skipped as
  GPU-owned), then `redwood_mali_enqueue(chain, is_fragment)`. Returns seq in `request->jc`
  (in/out), in `submit_ex.seqno` when the request is the longer Metal shape (153-156, 608-610),
  records seq into each named buffer's `last_seq` and, for surface-backed buffers, into
  `surface->maliSeq` (600-603), and stores seq into the out_syncobj (605-607).
- Queue: kernel worker thread runs chains strictly in order (`mali_worker` 941-1000,
  MALI_QUEUE=64 slots, blocking enqueue when full). Fragment jobs slot 0, everything else slot 1
  (`redwood_mali_submit` 868-916). On failure: full soft reset + repower cores + address-space
  re-update, failure state logged once a minute (1078-1118).
- Waits: WAIT_BO waits the buffer's last_seq (799-815); kRedwoodWait waits a raw seq (794-798);
  SYNCOBJ_WAIT snapshots fence values under the lock then polls/sleeps WITHOUT it (625-676),
  WAIT_ALL flag honored, timeout 0 = poll, INT64_MAX = 5 s cap (`milliseconds_left()` 204-222).
  RESET and SIGNAL are identical no-ops that clear the fence (679-698) -- valid only because
  every job finishes before any call returns. Above panthor this all becomes real: GROUP_SUBMIT
  hands back syncobj points, waits are genuine.
- Cache discipline transfers: gs201 CPU<->G710 coherency is unverified (flagged in gaps); if
  non-coherent, the "clean the program-written buffers at submit" step is still required, and
  panvk's own push-buffer path (`air-integer-ubo.patch`: bind UBOs <= 4 KB as user buffers so
  panfrost copies them CPU-side into the batch pool) is the pattern that made Metal constants
  work at all.

### The MiniIOSurface sync discipline (keep this layer)

- `MiniIOSurface` (`MiniIOSurface.h`) is a mini IOSurface.kext: one page of shared state
  (`minisurf_shared`, incl. `seed` bumped when pixels change) then pixels; can also wrap client
  memory (`client`/`clientTask`/`clientAddress`). GPU-relevant fields: `drawn` (Adreno fence,
  line 120) and `maliSeq` (Mali job, line 121).
- Producer: `submit()` stamps `maliSeq` with the last job naming the surface's buffer
  (`hakios.mali.cpp` 600-603). Consumer: `MiniIOSurfaceDrawn(surface, ms)`
  (`hakios.gpu.cpp` 219-234) waits maliSeq via `redwood_mali_wait` (or the Adreno fence), so the
  display never shows a surface the GPU is still drawing (docs/gpu-a32.md 51-53).
- Critical bug found on device (docs/metal-a32.md 238-257, test77): the display must snapshot
  the seq WHEN THE SWAP IS QUEUED, not read the live field at show time -- a later job that only
  READS the surface (backdrop blur) advances maliSeq and the display waits on unrelated work,
  times out at 500 ms, tears. Implementation: `IOMobileFramebuffer::present()` copies
  `maliSeq` into `fSwapSeq[slot][layer]` at queue time (`MiniIOMobileFramebuffer.cpp` 1081),
  `show()` waits on the snapshot (1122-1139). This rule survives panthor unchanged: snapshot the
  syncobj point per layer per swap.

## The Mesa-on-Darwin shim anatomy

`tools/mesa/hakios-drm/` (hakios.drm.c + xf86drm.h) is a fake libdrm linked into Mesa where
libdrm would be:

- fd stand-in: `drmOpenWithType(name,...)` matches "panfrost" (-> RedwoodMali service) or "msm"
  (-> HakiosGPU), opens the IOKit service with `IOServiceOpen`, and returns a dup'd /dev/null fd
  as the meaningless "device fd" (30-59). One GPU, one connection per process.
- ioctl dispatch: `drmIoctl` -> `call(number,...)` -> `IOConnectCallStructMethod(connection,
  number, data, size, data, &returned)`; IOReturn -> errno mapping (61-85). `drmCommandWrite/
  WriteRead` use `DRM_COMMAND_BASE + index`. The GL shim additionally blocks 2 s on kRedwoodWait
  after every SUBMIT because its panfrost assumed jobs complete before return (103-118); the
  Metal driver's libdrm instead uses submit_ex.seqno + syncobjs.
- mmap hook: `hakios_drm_map/unmap` -> `IOConnectMapMemory64(connection, handle, ...)` /
  UnmapMemory64 (184-208) -- lands in `clientMemoryForType`.
- Version/caps faked: `drmGetVersion` says 1.1 "panfrost" / 1.7 "msm" (138-154); drmGetCap
  returns 0. Syncobj APIs are stubs that always succeed, every fence pre-signalled, sync files
  are /dev/null fds (250-320) -- again only sound because jobs drain before return.
- `panfrost-darwin.patch` changes to Mesa 25.0.7:
  - meson.build: allow the stand-in libdrm for `with_gallium_panfrost` on darwin (lines 1-11).
  - `pan_kmod.h` bo_mmap: map the WHOLE BO via hakios_drm_map and add `bo_offset` to the host
    address (12-33). This was the DATA_INVALID_FAULT fix (test52/test54): partial mmap offsets
    are a Linux drm_mm thing; our BOs map whole (docs/gpu-a32.md 127-146).
  - `pan_kmod.c` import: dmabuf "fd" is really an IOSurface ID; size comes from
    `hakios_drm_surface` (34-49) -> `osmesa_surface_resource` in osmesa_target.c imports
    CoreAnimation's surfaces as pipe_resources (324-411).
  - `pan_bo.c`: BO cache keeps idle BOs 30 s / 64 MB budget (upstream 2 s) and cached BOs keep
    their CPU mapping until `panfrost_bo_free` (`panfrost-keepmap`; munmap at refcnt 0 broke the
    BO cache) (50-186).
  - `pan_device.c/h`, `pan_cmdstream.c`, `pan_jm.c`: lazy tiler heap -- 32 MB allocated at first
    tiler job instead of 128 MB at device open, `PAN_TILER_HEAP_MB` env override (186-323).
  - osmesa_target.c: `osmesa_create_panfrost_screen()` must `driParseOptionInfo/ParseConfigFiles`
    before `panfrost_drm_screen_create` or Mesa crashes on NULL options (340-365).
- For panther/panvk: Mesa upstream already ships `src/panfrost/lib/kmod/pan_kmod_panthor.c`
  (panthor backend). The Darwin shim must therefore implement exactly what pan_kmod's panthor
  backend calls: `drmOpen` variant, `drmIoctl` with DRM_PANTHOR_* numbers, prime-less BO mmap
  (same whole-BO + offset rule), and the DRM syncobj/timeline ioctls -- routed through
  IOConnectCallStructMethod. No panfrost-darwin.patch equivalent should be needed in
  pan_cmdstream/pan_bo/pan_jm (those are panfrost-gallium files; panvk has its own but is
  written against pan_kmod, which is the layer the patch touches).

## Display layer notes worth keeping

- Swap protocol (worked out from iOS 16.5 userland, `MiniIOMobileFramebuffer.cpp` 9-11, 246-257):
  user client selectors SwapBegin=4 (allocates swap id), SwapEnd=5 (0x46c-byte struct: swap id
  0x50, per-layer surface id 0x54+4n, source/dest rects 0x64/0xc4, layers-set bitmask 0x104),
  SwapWait=6. `present()` (1047-1086) deep-copies the swap + takes a ref on each surface
  (holder so the maker can let go), snapshots maliSeq per layer, queues it; `presenter()` thread
  (1094-1118) drains one at a time; `show()` (1121+) waits each layer's snapshot
  (SWAP_GPU_MS=500 ms, then shows as-is), draws layers into the boot framebuffer (blit/scale),
  kicks the panel.
- Queue depth matters: 1-deep queues made CA's own clock late (comment at 419-436: 28% vs 33%
  frames over 16.7 ms with two vs one); default 2, boot-arg fb_queue. Refresh-paced "beat"
  scheduling (fb_beat, 437-448 and 1142-1165) evens frame spacing for free.
- Serializing producer vs scanout (test76-78): exactly one side may start the DSI transfer; the
  presenter waits for DSI_BUSY clear BEFORE writing the next frame into the framebuffer, kicks
  after (`mtk_panel_idle()` 143-150, mtk_kick). Watcher-vs-presenter races torn frames.
- TE (tearing effect) GPIO polling exists but measured useless on A32 (no edges seen, 19 vs 26
  fps cost, 49-136); panel is command-mode with one GRAM, no double buffer (docs/display-a32.md
  96-119).
- FLIP DISCIPLINE FOR PANTHER (transfers, registers do not): wait-for-idle before overwriting the
  scanout buffer; one serializer of frame memory; per-surface GPU-done wait with snapshot; show
  fallback after timeout rather than blocking forever. gs201 DECON/DSIM facts differ and are the
  ones to use: TRIG_CON 0x1c240030, DPP0 RDMA 0x1c0b0040, SHD_REG_UP_REQ 0x1c0b0050 (shadow
  register update request), splash fb at 0xfac00000 (given facts for gs201; A32's MTK
  MUTEX/DSI_START/DSI_BUSY 0x1401400c/TE-gpio44 do not apply).

## Concrete "panther above-panthor" sketch

```
userland panvk v10 (Mesa, gallium panvk, Valhall v10 compiler)
   |  pan_kmod panthor backend (upstream Mesa): drmIoctl(DRM_PANTHOR_*), bo mmap
   v
Darwin shim (successor of tools/mesa/hakios-drm): IOConnectCallStructMethod(sel=ioctl nr)
   v
IOKit service "PantherMali" (IOService + IOUserClient, port of RedwoodMali skeleton):
   - BO: DRM_PANTHOR_BO_CREATE backed by IOBufferMemoryDescriptor; mmap by
     clientMemoryForType(handle) [WC for program-written, uncached-retained for surfaces]
   - VM: DRM_PANTHOR_VM_BIND per client's VM (kernel panthor owns PTEs/TLB)
   - Submit: DRM_PANTHOR_GROUP_SUBMIT on the client's queue group; out-syncobj points
     recorded per surface into MiniIOSurface (maliSeq field -> rename to submit point)
   - Wait: real DRM_SYNCOBJ_* ioctls; keep waits out of the service lock
   v
UniXNU kernel glue -> panthor (drivers/gpu/drm/panthor) on "google,gs201-mali"
   0x28000000/0x480000, SPI 329/330/328, mali_csffw.bin arch-10.8
```

Sequencing: (1) panthor up on UniXNU kernel (firmware load, IRQ, stub clock 151 MHz per
omarchy-mobile precedent); (2) shim + service carrying pan_kmod ioctls; (3) panvk screen create
over the shim; (4) MiniIOSurface + MiniIOMobileFramebuffer port for flips (Vulkan WSI swapchain
can come later; the OSMesa-style offscreen path the A32 used is the proven first milestone --
`osmesa_create_panfrost_screen` equivalent). Note: UniXNU's own GPU integration path is TBD;
this service belongs in the OS-side kernel work whenever that stage starts -- it is not a
UEFI-stage component.

## Honest gaps: what hakios-a32 does NOT give us

- No CSF anything: no command-stream knowledge, no CS queue ring layout, no firmware handshake,
  no queue-group priority setup. All of that lives in Linux panthor + mali_csffw.bin (must come
  from linux-firmware, arch 10.8).
- No panthor porting notes: A32 needed no GPU firmware at all (docs/gpu-a32.md 4-5); the entire
  firmware-load/recovery path is unexplored here.
- No DVFS: A32 pinned mfg_sel to the main PLL's third (364 MHz, `hakios.mali.c` 475-476) and
  docs concede the part is rated 950 MHz (docs/metal-a32.md 457-461). Panther is a fixed
  151 MHz stub clock with EL3-locked PMU G3D 0x18061e00-0x18062010 and forbidden CMU_G3D PLLs
  (given facts) -- i.e., both stacks punt on GPU clock control; no solution exists in either.
- Coherency unknown on gs201: A32's submit-time cache clean and the <=4 KB user-buffer trick are
  mandatory there; whether G710 on Tensor is IO-coherent (making them no-ops) is not answered by
  this repo or the given facts.
- The working Mesa/panfrost tree of the Infinix Hot 20 (the origin of hakios.mali.cpp) is NOT
  published (docs/gpu-a32.md 44-45, 124-125); the A32 tree has the patches, not the whole
  working diff history.
- No dmabuf/prime, no multi-address-space (A32 ran one AS0 for everyone, docs comment
  `hakios.mali.c` 538-543), no interrupt-driven completion (all polling; CSF+panthor is
  interrupt-driven SPI 329/330/328, so the A32 wait-poll patterns are hints, not templates).
- Wallpaper path, widget/RenderBox metallib union binds, MPS families: Metal-runtime-specific
  A32/Y2sIOS findings (docs/metal-a32.md) -- irrelevant until a Valhall Metal runtime exists.
- Same as the rest of the A32 port: WiFi/BT/audio/camera are missing upstream of the GPU too;
  nothing here helps those.
