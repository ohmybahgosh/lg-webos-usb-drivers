# Drivers for kernel 6.12.44-67.18.qilian.6 on the K8LpN2 chip (experimental)

**The `ax88179_178a` is confirmed working on a TV ([#90](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/90)), so `get-driver` and Faster driver offer it; the `r8152_oot` still needs a tester.**  If your TV runs this kernel with a Realtek adapter, please try it and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

This kernel has only the older ASIX `asix` driver and `usbnet` built in: no Realtek driver, no AX88179.  It loads drivers LG didn't sign, so these can run.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** LG LCD TVs with Realtek's K8LpN2 chip (UT80, UT83, QNED80T, such as the 43/75QNED80T and 43UT8000/UT8300), on webOS 26 firmware 43.22.79, rooted with ManifestBro (reported in [#90](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/90)).  Only for that chip: other chips run the same kernel name with their own config.
- **Kernel source:** LG's webOS 26 kernel source (Linux 6.12), the only one LG has published for webOS 26.  It has machine support for the K25 and K26 chips but not K8, so `kconfig-stub.py` writes the K8 options from the TV's own config, so every option a kernel header uses keeps the TV's value.
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel and chip (43.22.79)
- **License:** GPL-2.0, like the kernel they're built from

## ax88179_178a.ko

- **Driver:** the kernel's own `ax88179_178a` driver (drivers/net/usb/ax88179_178a.c), which LG leaves out of this kernel, with Linux's 2022 RX fix ([`ax88179-rx-fixup.c`](../source/ax88179-rx-fixup.c)), so it doesn't count RX errors and drops that aren't real, and smaller receive transfers on USB 2.0 ([`ax88179-usb2.py`](../source/ax88179-usb2.py)), for faster downloads on a TV's USB 2.0 port
- **Adapters:** ASIX AX88179 and AX88178A (TP-Link UE306 and the like)
- **Confirmed working** on a 75QNED80TUC (webOS 26) with a TP-Link UE306: it came up as `eth0` at 1000 Mbit/s, 292 Mbit/s down, 276 up, 6 ms ([#90](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/90)).  The newer AX88179B defaults to its CDC-NCM configuration, so LG-USB-2-ETH0 flips it to configuration 1 so the vendor driver can bind.
- **SHA-256:** `1b292a997752680a134bf4f192175b558e8e5cac5d20e9f180bf06ff9a654e97`
- **Checks:** `vermagic=6.12.44-67.18.qilian.6 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 57 symbols it imports are exported by the TV's kernel (5 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156
- **SHA-256:** `7a4f99fe12721c416af9e16ca2da5664f3ba2cc02fc9820505387d7323bccc5c`
- **Checks:** `vermagic=6.12.44-67.18.qilian.6 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 140 symbols it imports are exported by the TV's kernel (22 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked (this image has no symbol table to compare with), so it needs a tester.

`build-*` files are from the build: each module's info, the symbols it imports, and how the build config differs from the TV's.
