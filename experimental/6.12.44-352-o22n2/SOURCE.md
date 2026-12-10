# Drivers for kernel 6.12.44-352 on the o22n2 chip (experimental)

**Not confirmed working on a TV yet.**  `get-driver` doesn't offer it.  If your TV runs this kernel, please try it and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

For 2022 to 2025 LG OLEDs (LG's own lg1k chip) upgraded to webOS 26.  Their kernel moved to Linux 6.12, and its built-in `r8152` is an old v1.12.13 that only goes up to the RTL8156, so a Realtek 5G (RTL8157) or 10G (RTL8159/`0bda:815a`) adapter falls back to the generic `cdc_ncm`.  This `r8152_oot` (Realtek's v2.22.1) knows those chips.  This chip does not enforce module signing, so it loads.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2022 to 2025 LG OLEDs with the lg1k chip (o22/o22n/o22n2/o22n3/o24/o24n), upgraded to webOS 26, kernel 6.12.44-352.  First seen on a 2024 C4 (OLED65C41LA), firmware 43.21.96.
- **Kernel source:** mainline Linux 6.12.44 from kernel.org.  LG has not published the webOS 26 (lg1k) kernel source for these models yet, so the module is built against the matching mainline point release with the TV's own kernel config, and its `vermagic` and every imported symbol are checked against the TV's real kernel.
- **Duplicate exports:** this kernel keeps LG's own `r8152` built in, which exports the Realtek symbols, so the module is built with its `EXPORT_SYMBOL` lines dropped (it exports nothing); otherwise the loader rejects it with "exports duplicate symbol rtl8152_get_version".
- **ARM64 erratum 843419:** the TV's kernel has `CONFIG_ARM64_ERRATUM_843419=y` but module PLTs off, so the module is built large code model with PLTs off (no ADRP/PLT relocations the loader can't resolve).
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel and chip
- **License:** GPL-2.0, like the kernel and driver they're built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152/8153 (gigabit), RTL8156 (2.5G), RTL8157 (5G) and RTL8159 (10G, `0bda:815a`)
- **SHA-256:** `ba1508b2cbd278220d5dcbe56bfd2bcfb1abfd645579c0c6be4e919d25998460`
- **Checks:** `vermagic=6.12.44-352 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, exports nothing (built-in r8152 owns those symbols), built large-model for erratum 843419, and all 139 symbols it imports are exported by the TV's kernel (21 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked, so it needs a tester.

`build-*` files are from the build: the module's info, the symbols it imports, and how the build config differs from the TV's.
