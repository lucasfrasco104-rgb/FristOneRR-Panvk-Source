# FristOneRR PanVK 3.7.0 (binary) vs this tree (1.2.0 + G99 work)

The 3.7.0 **source is not public** (`FristOneRR-Admin/FristOneRR-Panvk-Source`
stops at `v1.2.0-beta`; the driver repo only has README + release zips). A
source-level merge is therefore not possible. This note records what was read
from the official `PanVK-FristOneRR-V.3.7.0.zip`
(sha256 `6e9129a3...e2409c5`, `libvulkan_panfrost.so` sha256
`e6e92930...a12801`, Mesa 27.0.0-devel) with `llvm-objdump`, and what was
ported.

## Dynamic dependencies (the "does it load in WinNative" check)

3.7.0 NEEDED: `libhardware`, `liblog`, `libnativewindow`, `libsync`, `libm`,
`libdl`, `libc`. No `libdrm`, `libz.so.1`, `libzstd.so.1`. A build that needs
any other library cannot be loaded by the app's GPU probe.

## Tiler heap (ported)

| | 1.2.0 (before) | 3.7.0 | this tree now |
|---|---|---|---|
| default size | 512 MiB | 1024 MiB (`PANVK_TILER_HEAP_MB`, 16..2048) | 1024 MiB |
| pass overlap | one heap split in two 256 MiB halves | two separate full-size heaps, 2nd one optional (fallback to one heap) | same as 3.7.0 |
| `PANVK_OVERLAP=0` | no split | no 2nd heap | no 2nd heap |

A pass that needs more than 256 MiB of polygon lists (heavy, high-resolution
overdraw such as the RE4 briefcase screen) overflowed the half heap. The
hierarchy mask was also computed from the size of the whole heap while the pass
only owned half of it.

## AFBC (ported)

3.7.0: on Valhall JM (arch 9) AFBC is ON by default (`PANVK_AFBC=0` turns it
off); on Bifrost it needs `PANVK_AFBC` set explicitly. This tree had AFBC off
on all JM (measured in Far Cry 3, -2-3 FPS). Now the default matches 3.7.0 and
can be flipped at build time with `-DPANVK_JM_AFBC_DEFAULT=0`. CI variant `f`
is the same build with AFBC off, for an A/B test on the briefcase screen.

## Early/late ZS

- `PANVK_FORCE_EARLYZS`: in 3.7.0 it is `getenv ? (*e == '1') : 0`, an explicit
  debug switch only. This tree matches (the RE4 profile no longer enables it).
- `PANVK_SKIP_FS`, `PANVK_NO_SMC`: same code path as this tree.

## In 3.7.0 but not in this tree (not ported, behaviour not verified)

`PANVK_STENCIL_LATE` (mode: unset under Wine/`WINEPREFIX` -> 1, `0` -> off,
`3` -> 3, other -> 2; prints `panvk: PANVK_STENCIL_LATE=%s`),
`PANVK_DISPATCH_MERGE`, `PANVK_JOIN`, `PANVK_UBO_PUSH`, `PANVK_OQ_DEFER`,
`PANVK_LS_OPT`, `PANVK_STALL_LOG`, `PANVK_STATS`, `PANVK_TS_SYSTEM`,
`PANVK_GPL`, `PANVK_GS_PASSTHROUGH`, `PANVK_GS_SKIP`, `PANVK_KEEP_CLIPDIST`,
`PANVK_ROBUST_IMAGE2`, `PANVK_SWAPCHAIN_CPU`, `PANVK_KBASE_DVFS`,
`PANVK_HOSTIMP_*`, `KBASE_POLL_MS`.

Only in this tree: `PANVK_PROFILE`, `PAN_EXPERIMENTAL_KBASE_GL`.
