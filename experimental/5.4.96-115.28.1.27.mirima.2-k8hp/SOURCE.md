# Drivers for kernel 5.4.96-115.28.1.27.mirima.2 on the K8Hp chip (experimental)

**Both drivers are confirmed working on a TV (the `ax88179_178a` in [#93](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/93), the `r8152_oot` in [#94](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/94)), so `get-driver` and Faster driver offer them.**

This kernel has only the older ASIX `asix` driver and `usbnet` built in: no Realtek driver, and no `ax88179_178a` for newer ASIX adapters.  So a Realtek RTL8153 or an ASIX AX88179 is seen but has no driver.  It loads drivers LG didn't sign, so these can run.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** LG TVs with Realtek's K8Hp chip on webOS 22 firmware 04.56.35 (an OLED-A65 reported in [#89](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/89) and [#92](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/92)).  Only for that chip: other chips run the same kernel name with their own config.
- **Kernel source:** LG Open Source package "webOS 22 KLP" (linux-5.4), with `CHIP_NAME=k8`.
- **Config:** the one built into the TV's own kernel, read off the TV with `zcat /proc/config.gz` and supplied by the reporter (this firmware isn't in the EPK archive yet).  It is byte-for-byte the same config as the `5.4.96-115.28.mirima.1` K8Hp kernel apart from the version string, so the exported-symbol check was run against that sibling kernel's image.
- **License:** GPL-2.0, like the kernel and drivers they're built from

## ax88179_178a.ko

- **Driver:** the kernel's own `ax88179_178a` driver (drivers/net/usb/ax88179_178a.c), which LG leaves out of this kernel, with Linux's 2022 RX fix ([`ax88179-rx-fixup.c`](../source/ax88179-rx-fixup.c)), so it doesn't count RX errors and drops that aren't real, and smaller receive transfers on USB 2.0 ([`ax88179-usb2.py`](../source/ax88179-usb2.py)), for faster downloads on a TV's USB 2.0 port
- **Adapters:** ASIX AX88179 and AX88178A (TP-Link UE306 and the like)
- **Confirmed working** on an OLED-A65 (webOS 22) with an ASIX AX88179 adapter: it loaded, came up as `eth0` at 1000 Mbit/s, got an address and pings ([#93](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/93)).
- **SHA-256:** `4e59b942047b3b899764fcb1c40084177cc143dab629fc63d1a7a7db8056f260`
- **Checks:** `vermagic=5.4.96-115.28.1.27.mirima.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 48 symbols it imports are exported by the sibling K8Hp kernel's image.  USB struct offsets: not checked (no image for this exact build), so it needs a tester.

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156
- **Confirmed working** on an OLED-A65 (webOS 22) with a Realtek RTL8153 adapter: it loaded, came up as `eth0` at 1000 Mbit/s, got an address and pings ([#94](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/94)).
- **SHA-256:** `0305a62fe89c64eda2e28c056c76cd16f8254003ae50836b7fd3f13eaaf50fb5`
- **Checks:** `vermagic=5.4.96-115.28.1.27.mirima.2 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, and all 127 symbols it imports are exported by the sibling K8Hp kernel's image.  USB struct offsets: not checked (no image for this exact build), so it needs a tester.

`build-*` files are from the build: each module's info, the symbols it imports, and how the build config differs from the TV's.
