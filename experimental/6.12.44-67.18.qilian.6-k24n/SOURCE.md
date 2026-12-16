# Drivers for kernel 6.12.44-67.18.qilian.6 on the k24n chip (experimental)

**Not confirmed working on a TV yet.**  `get-driver` doesn't offer it.  If your TV runs this kernel, please try it and report back: see [Testing one](https://github.com/ohmybahgosh/LG-USB-2-ETH0/blob/main/docs/driver-build.md#testing-one).

For 2026 LG B-series TVs (B4/B5) on the k24n (qilian) chip, running webOS 26.  This kernel has **no built-in Realtek driver at all** (only the older `asix` is built in), so a Realtek RTL8152/8153 adapter is simply not detected, there is nothing for it to bind to.  This `r8152_oot` (Realtek's v2.22.1) adds it.  This chip does not enforce module signing (`# CONFIG_MODULE_SIG is not set`), so the module loads.  First reported on a 2025 B5 (OLED48B56LA) upgraded to webOS 26, firmware 43.22.72, whose RTL8153 worked before the update and stopped after it.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2026 LG B-series (B4/B5) with the k24n chip, webOS 26, kernel 6.12.44-67.18.qilian.6.  First seen on a B5 (OLED48B56LA), firmware 43.22.72.
- **Kernel source:** mainline Linux 6.12.44 from kernel.org.  LG has not published the webOS 26 kernel source for these models yet, so the module is built against the matching mainline point release with the TV's own kernel config, and its `vermagic` and every imported symbol are checked against the TV's real kernel.
- **Exports:** the module is built with its `EXPORT_SYMBOL` lines dropped, so it exports nothing (it is a self-contained driver and nothing else needs its symbols).
- **ARM64 erratum 843419:** the TV's kernel has `CONFIG_ARM64_ERRATUM_843419=y`, so the module is built large code model (MOVW relocations, no ADRP) to match LG's own module workaround and avoid relocations the erratum affects.
- **Config:** the one built into the TV's own kernel, from LG's firmware for that kernel and chip
- **License:** GPL-2.0, like the kernel and driver they're built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`.  The same source as [`drivers/5.4.268-329.ptl4tv.5/source`](../../drivers/5.4.268-329.ptl4tv.5/source)
- **Adapters:** Realtek RTL8152/8153 (gigabit), RTL8156 (2.5G), RTL8157 (5G) and RTL8159 (10G, `0bda:815a`)
- **SHA-256:** `e2bc2bfed2a10e56a4306dae46e70401d35e9ae461b993c831c8083fd63d3491`
- **Checks:** `vermagic=6.12.44-67.18.qilian.6 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, exports nothing, built large-model for erratum 843419, and all 140 symbols it imports are exported by the TV's kernel (22 of them found as merged strings in the image and exported in the source).  USB struct offsets: not checked, so it needs a tester.

`build-*` files are from the build: the module's info, the symbols it imports, and how the build config differs from the TV's.
