# Drivers for kernel 6.12.44-352 on the o22n2 chip (experimental)

**Not confirmed working on a TV yet.**  `get-driver` doesn't offer it.  If your TV runs this kernel, please try it and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

For 2022 to 2025 LG OLEDs (LG's own lg1k chip) upgraded to webOS 26.  Their kernel moved to Linux 6.12, and its built-in `r8152` is an old v1.12.13 that only goes up to the RTL8156, so a Realtek 5G (RTL8157) or 10G (RTL8159/`0bda:815a`) adapter falls back to the generic `cdc_ncm`.  This `r8152_oot` (Realtek's v2.22.1) knows those chips.  This chip does not enforce module signing, so it loads.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2022 to 2025 LG OLEDs with the lg1k chip (o22/o22n/o22n2/o22n3/o24/o24n), upgraded to webOS 26, kernel 6.12.44-352.  First seen on a 2024 C4 (OLED65C41LA), firmware 43.21.96.
- **Kernel source:** mainline Linux 6.12.44 from kernel.org.  LG has not published the webOS 26 (lg1k) kernel source for these models yet, so the module is built against the matching mainline point release with the TV's own kernel config, and its `vermagic` and every imported symbol are checked against the TV's real kernel.
- **ARM64 erratum 843419:** the TV's kernel has `CONFIG_ARM64_ERRATUM_843419=y` but module PLTs **off**.  Mainline forces PLTs on for that erratum, so this module is built the way LG's kernel expects instead: erratum and module PLTs off, large code model (`-mcmodel=large -mpc-relative-literal-loads`), so it carries no ADRP/PLT relocations the TV's loader can't resolve.  (The first 2.11.64 build was the mainline PLT variant, which the TV rejected with "Invalid module format".)
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel and chip
- **License:** GPL-2.0, like the kernel and driver they're built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152/8153 (gigabit), RTL8156 (2.5G), RTL8157 (5G) and RTL8159 (10G, `0bda:815a`)
- **SHA-256:** `758b51f080cb987eaf05ab2f5ecb6b9b07ad0db21066edb5870618f3a944aed1`
- **Checks:** `vermagic=6.12.44-352 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, built large-model for erratum 843419 (no ADRP/PLT relocations), and all 139 symbols it imports are exported by the TV's kernel (21 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked, so it needs a tester.

`build-*` files are from the build: the module's info, the symbols it imports, and how the build config differs from the TV's.
