# Eureka Halium (Samsung Galaxy A10 / SM-A105G, Exynos 7884B)

Halium 11 / Droidian kernel source tree for the Samsung Galaxy A10 (`SM-A105G`, Exynos 7884B).

## Upstream Credit
This kernel is based on the original **EurekaKernel** upstream repository:
- https://github.com/eurekadevelopment/Eureka-Kernel

*(Locally this tree was checked out from an intermediate R16 fork, `pindeck/Eureka-Kernel-R16`, which originates from EurekaKernel.)*

## Included Changes
- `drivers/video/fbdev/exynos/dpu_7885/decon_core.c` — diagnostic/defer display work (`A10_DEFER_DEPTH 2`, `A10_IOVA` logging)
- `include/linux/kref.h`, `init/initramfs.c`, `net/ipv4/ping.c` — Halium/Droidian compatibility patches
- `scripts/build_a10.sh` — A10 build script
- `droidian/` — kernel config fragments and porting notes