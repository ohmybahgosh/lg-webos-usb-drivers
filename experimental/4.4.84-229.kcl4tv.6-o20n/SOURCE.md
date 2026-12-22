# Driver for kernel 4.4.84-229.kcl4tv.6 on the O20N chip

**Confirmed working on a TV (issue [#83](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/83)).**  A 2021 C1 (OLED55C1RLA) loaded it, came up as `eth0` at 1000 Mbit/s, and it fixed the game-streaming failure from [#82](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/82) with zero RX drops and zero PAUSE frames.  `get-driver` and **Faster driver** now offer it.

- **Built by:** [OhMyBahGosh](https://github.com/ohmybahgosh), with [LG-USB-2-ETH0's scripts/driver-build/build.sh](https://github.com/ohmybahgosh/LG-USB-2-ETH0/tree/main/scripts/driver-build)
- **TVs:** 2021 C1 OLEDs with the O20N chip (OLED48C1 to OLED83C1), on firmware 03.53.45 (webOS 6.5).  The C1 has the kernel's own Realtek `r8152` built in, so an adapter works out of the box; this is an alternative driver to test when the built-in one has trouble under load (issue [#82](https://github.com/ohmybahgosh/LG-USB-2-ETH0/issues/82): sustained low-latency UDP game streaming fails with RX drops and a flood of Ethernet PAUSE frames on the built-in `r8152`)
- **Kernel source:** LG Open Source package "webOS 6.0 EN 1.0", `kdriver/kernel/linux-4.4-lg115x.tgz`: LG's own 4.4.84 kernel.  The O20N (C1) and the E60N (QNED90 to QNED99) run the exact same kernel name, `4.4.84-229.kcl4tv.6`
- **Config:** built and checked against the E60N build of this same kernel (the C1's sibling on the identical kernel name), since the C1's own firmware config isn't on hand here.  Same vermagic, so it loads; the USB struct offsets weren't checked against the C1 image before release, but a real C1 has since loaded and run it (#83)
- **License:** GPL-2.0, like the kernel and drivers it's built from

## r8152_oot.ko

- **Driver:** Realtek's r8152 v2.22.1 as DonZoomik patched it, renamed `r8152_oot`, with [`r8152-4.4.patch`](../source/r8152-4.4.patch) for kernel 4.4.  The same source as the E60N, K6Lp and K7LP builds
- **Adapters:** Realtek RTL8152, RTL8153 and RTL8156 (2.5 gigabit)
- **Why it can sit next to the built-in r8152:** the C1 keeps the kernel's own `r8152` built in, which exports the Realtek symbols.  This out-of-tree build exports nothing (its `EXPORT_SYMBOL` lines are stripped), so it loads alongside the built-in one instead of being rejected for a duplicate symbol
- **SHA-256:** `6cd57779ce7c17522553a69bbb3a2758aa8f68237d4629e01243040aeae79fff`
- **Checks:** `vermagic=4.4.84-229.kcl4tv.6 SMP preempt mod_unload aarch64`, the kernel has MODVERSIONS and module signing off, exports nothing (`__ksymtab` empty), and all 128 symbols it imports are exported by the kernel.  USB struct offsets: not checked against the C1 image before release, but a real C1 has since loaded and run it at 1000 Mbit/s (#83)
