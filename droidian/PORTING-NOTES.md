# Droidian / Halium bring-up notes — Galaxy A10 (SM-A105F)

## Confirmed device and kernel identity

Vendor properties supplied by the user:
- `ro.product.first_api_level=28`
- `ro.product.board=universal7884B`
- `ro.board.platform=universal7884B`
- `ro.product.vendor.device=a10`
- `ro.product.vendor.model=SM-A105F`
- `ro.product.vendor.manufacturer=samsung`
- `ro.vendor.build.version.release=11`
- `ro.vendor.build.version.sdk=30`
- `ro.vendor.build.date=Mon Nov 15 13:39:06 UTC 2021`

The reported running kernel is `4.4.302-p6-Eureka_R16-diag`, built with
Proton Clang 13.0.0. The supplied R16 branch's `docs/BUILD-R16.md` records
that exact diagnostic release string and compiler.

Kernel source: `https://github.com/pindeck/Eureka-Kernel-R16/tree/R16`
Checked commit: `e10b8123f41d143fc47aabdf2fae424c046666bc` (2026-12-15).
The local working branch is named `R16-diag` so Git-derived KERNELRELEASE
remains exactly `4.4.302-p6-Eureka_R16-diag`; `make O=out ARCH=arm64
kernelrelease` was checked against that value.
The branch contains `arch/arm64/configs/exynos7885-a10_defconfig` and
A10 device-tree sources for `universal7884B`.

## Kconfig bring-up

A local `droidian/` configuration set has been prepared. It retains the
R16 A10 config sequence and adds the minimal Halium config plus LXC-related
Droidian options. The merged config was passed through Kconfig's
`alldefconfig`; the key Halium/container symbols remained enabled. The
R16 `scripts/verify_config.sh` passed on the combined config. The modified
`scripts/build_a10.sh config` path was also run successfully (1616 symbols).

Fragment order:
1. `exynos7885-a10_defconfig`
2. `droidian/common_fragments/halium.config`
3. `droidian/common_fragments/droidian.config`
4. `droidian/a10.config`
5. `droidian/oneui.config`
6. `droidian/oneui2.config`
7. `droidian/a10fix.config`
8. `droidian/r16.config`

`droidian/oneui*.config`, `a10fix.config`, and `r16.config` are symlinks to
the existing, unchanged R16 fragments.

## Device-tree rule

The R16.2-Diag build report says the currently preferred A10 packaging keeps
the ROM's DTB and DTBO partitions unchanged. Do not include or flash newly
built DTB/DTBO images during the first Droidian bring-up. The kernel package
should initially deliver `Image` and its Halium initramfs only, pending
inspection of the exact installed LineageOS 18.1 boot layout.

## Droidian packaging issues to solve

- Preserve the running kernel release `4.4.302-p6-Eureka_R16-diag` (or
  deliberately rebuild all dependent modules to match). The generic
  `kernel-snippet.mk` sets `KERNELRELEASE` to
  `KERNEL_BASE_VERSION-DEVICE_VENDOR-DEVICE_MODEL`, which would otherwise
  change the release and can break external module vermagic.
- The generic snippet sets `CROSS_COMPILE_ARM32=$(CROSS_COMPILE)`. R16's
  own build script uses separate prefixes: `aarch64-linux-gnu-` for arm64
  and `arm-linux-gnueabi-` for arm32. The package build rules need to keep
  that distinction or call the verified R16 build script.
- The R16 tree's documented toolchain is Proton Clang 13. Use that exact
  compiler/toolchain family for the first comparison build.
- The vendor build fingerprint in the supplied file says
  `google/redfin/redfin` while the vendor model/manufacturer/device identify
  Samsung `SM-A105F` / `a10`. Treat that fingerprint as spoofed or otherwise
  inconsistent until checked against live device properties.
- The first API level 28 is a strong GSI/Treble indicator, but still verify
  `ro.treble.enabled` and VNDK compatibility on the running ROM/vendor.

## Not finalized until exact boot.img is inspected

Do not finalize `KERNEL_BOOTIMAGE_VERSION`, `KERNEL_BOOTIMAGE_CMDLINE`,
boot offsets, DTB embedding, vbmeta behavior, A/B status, partition-name
capitalization, or automatic flashing until the exact LineageOS 18.1
`boot.img` and the live partition map have been inspected. For early bring-up,
keep automatic flashing disabled.

Also inspect `/vendor/lib/modules` and compare module vermagic with
`uname -r` before deciding whether vendor modules can be reused.
