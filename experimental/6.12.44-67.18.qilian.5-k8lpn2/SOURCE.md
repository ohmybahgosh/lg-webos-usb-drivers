# Drivers for kernel 6.12.44-67.18.qilian.5 on the K8LpN2 chip (experimental)

**Not tested on a TV yet.**  `get-driver` doesn't offer them.  If your TV runs this kernel, please try one and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

The first drivers here for webOS 26.  This kernel has only the older ASIX `asix` driver and `usbnet` built in: no Realtek driver, no AX88179.  Unlike the 2026 OLEDs and the K25 and K26 chips, it loads drivers LG didn't sign.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2024 LG LCD TVs with Realtek's K8LpN2 chip (UT83, UT93, QNED80T), on webOS 26 firmware 43.22.13 (September 2026), which can still be rooted.  43.22.77 (November 2026) runs a newer kernel and can't be rooted.
- **Kernel source:** LG's webOS 26 kernel source (Linux 6.12), the only one LG has published for webOS 26.  It has machine support for the K25 and K26 chips but not K8, so `kconfig-stub.py` writes the K8 options from the TV's own config, so every option a kernel header uses keeps the TV's value.
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel and chip
- **License:** GPL-2.0, like the kernel they're built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156
- **SHA-256:** `ccf71f06e5b32c2ace4525088f03ed40ab64c10ef43bb700b7a1752acef0f20c`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 140 symbols it imports are exported by the TV's kernel (22 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## r8152.ko

- **Driver:** the kernel's own `r8152` driver (drivers/net/usb/r8152.c), which LG leaves out of this kernel
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156
- **SHA-256:** `d4727951022f5cd8d4efac9f2cfba639ad411695d2a9ba659d74843e2133cb53`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 126 symbols it imports are exported by the TV's kernel (19 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## ax88179_178a.ko

- **Driver:** the kernel's own `ax88179_178a`, with smaller receive transfers on USB 2.0 ([`ax88179-usb2.py`](../source/ax88179-usb2.py)), for faster downloads on a TV's USB 2.0 port
- **Adapters:** ASIX AX88179 and AX88178A
- **SHA-256:** `1f1ff0e765b04051d8804faa708f68bc83cf1efcde446c33fa5052870050a1d6`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 57 symbols it imports are exported by the TV's kernel (5 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## dm9601.ko

- **Driver:** the kernel's own `dm9601`
- **Adapters:** Davicom DM9601 and the 100 Mbit adapters built on it
- **SHA-256:** `3d5ddd7d28abae78cb407d4f6c6d0e78c1dd37c89506c4975f489c5fdf31d2cd`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 43 symbols it imports are exported by the TV's kernel (5 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## aqc111.ko

- **Driver:** the kernel's own `aqc111`
- **Adapters:** Aquantia AQC111U and AQC112 (5G and 2.5G), and the ASIX, TRENDnet and QNAP adapters built on them
- **SHA-256:** `f1374366ef075f52d925a104d3a701afed04d94c7519493d0ca2b83f4f620274`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 52 symbols it imports are exported by the TV's kernel (5 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## lan78xx.ko

- **Driver:** the kernel's own `lan78xx`, which LG leaves out of this kernel
- **Adapters:** Microchip LAN7800 and LAN7850 (gigabit)
- **SHA-256:** `4ee178b8dddeccaa565251b67f44a449d308f964f8df221f72d0e5689d302995`
- **Checks:** `vermagic=6.12.44-67.18.qilian.5 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 149 symbols it imports are exported by the TV's kernel (21 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

`build-*` files are from the build: each module's info, the symbols it imports, and how the build config differs from the TV's.
