# Drivers for kernel 5.4.96-955.15.nameri.2 (experimental)

**Not tested on a TV yet.**  `get-driver` doesn't offer them.  If your TV runs this kernel, please try one and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

LG's LM21A-family chips have no USB network drivers at all, not even `usbnet`.  Realtek's driver doesn't need `usbnet`, so `r8152_oot` and `r8152` work on their own.  Drivers that do need it (ASIX AX88179, Davicom, Aquantia) come with this kernel's own `usbnet.ko`, which LG-USB-2-ETH0 loads first.  `lan78xx` also needs the kernel's PHY library, which it leaves out too, so it isn't here.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2023 LG LCD TVs with the LM21ANN chip (like the 43UR73), on webOS 23 firmware 03.31.
- **Kernel source:** LG Open Source package "webOS 23 LMAN 5.0" (for the 50UR80006LJ), `chipset/bsp/release_bsp_lm21ann_3.tar.gz`, kernel 5.4.96 with LG's `-955` patches, the same as [the 955.20.namtok.1 drivers](../5.4.96-955.20.namtok.1).  This kernel is an earlier revision of it (955.15).
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel
- **License:** GPL-2.0, like the kernel and drivers they're built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156
- **SHA-256:** `b389b826854a677cb1f1d3483e6fbb0737ca8568eb2ee00d0e2500c9974870a9`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 130 symbols it imports are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

## r8152.ko

- **Driver:** the kernel's own `r8152` driver (drivers/net/usb/r8152.c), which LG leaves out of this kernel
- **Adapters:** Realtek RTL8152 and RTL8153 (gigabit), not RTL8156
- **SHA-256:** `3f45430b2a93708fda4701a4603a6e6c29cd1d8eecedd3eb6070cc98fca4ea8d`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 108 symbols it imports are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

## usbnet.ko

- **Driver:** the kernel's own `usbnet` (drivers/net/usb/usbnet.c), the core the drivers below are built on.  This kernel leaves it out, so LG-USB-2-ETH0 loads this one first, checked against its pinned SHA-256, before any of them
- **Adapters:** none by itself
- **SHA-256:** `f43177df3e4c2aa8091e5cf7d63f66f0c727441e2e117cf9c887a49ae88c417e`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 103 symbols it imports are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

## ax88179_178a.ko

- **Driver:** the kernel's own `ax88179_178a`, built on the `usbnet` above, with Linux's 2022 RX fix ([`ax88179-rx-fixup.c`](../source/ax88179-rx-fixup.c)), so it doesn't count RX errors and drops that aren't real, and smaller receive transfers on USB 2.0 ([`ax88179-usb2.py`](../source/ax88179-usb2.py)), for faster downloads on a TV's USB 2.0 port
- **Adapters:** ASIX AX88179 and AX88178A
- **SHA-256:** `61636969cc1d018ea9c9bfb3c3e5b199e0834bce0c5e64c31f4601cd86b6db51`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and of the 47 symbols it imports, 21 come from the `usbnet.ko` above and the rest are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

## dm9601.ko

- **Driver:** the kernel's own `dm9601`, built on the `usbnet` above
- **Adapters:** Davicom DM9601 and the 100 Mbit adapters built on it
- **SHA-256:** `413acfe9e52a1d45b2c4ae411f9204df5dafa377c3f0145054bff94259dbde68`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and of the 42 symbols it imports, 21 come from the `usbnet.ko` above and the rest are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

## aqc111.ko

- **Driver:** the kernel's own `aqc111`, built on the `usbnet` above
- **Adapters:** Aquantia AQC111U and AQC112 (5G and 2.5G), and the ASIX, TRENDnet and QNAP adapters built on them
- **SHA-256:** `90a53518a4dd72eee648e0a426f714a8056dc909639c6b48f0bbdcdbd946add5`
- **Checks:** `vermagic=5.4.96-955.15.nameri.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and of the 48 symbols it imports, 18 come from the `usbnet.ko` above and the rest are exported by the TV's kernel.  USB struct offsets: not checked, so it needs a tester.

`build-*` files are from the build: each module's info, the symbols it imports, and how the build config differs from the TV's.
