# Divine Kernel — Xiaomi 15 (dada)

Battery-focused GKI kernel (android15-6.6) for the Xiaomi 15, based on
[xiaomi-dada/android_kernel_xiaomi_sm8750](https://github.com/xiaomi-dada/android_kernel_xiaomi_sm8750).

## Changes
- **Wakelock blocker** (`drivers/base/power/wakeup.c`): block named wakeup sources at runtime.
  - `/sys/module/divine_wakelock/parameters/blocklist` — names separated by `;`, `,` or newlines (max 32)
  - `/sys/module/divine_wakelock/parameters/blocked_count` — how many wake events were blocked
  - Empty by default: nothing is blocked unless you add it.
- **Power-efficient workqueues** (`CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y`): unbound work runs on
  already-awake CPUs instead of waking idle ones.
- **Stock kernel release string** (`scripts/setlocalversion`): reports
  `6.6.118-android15-8-g0908354dac1b-ab16143355-4k`, so the stock vendor/system_dlkm modules load.

## Userspace tweaks (`divine/tweaks/`)
Boot scripts for `/data/adb/post-fs-data.d` and `service.d`:
- schedstats off, lazier dirty writeback (15 s)
- relaxed lmkd (fewer background app kills), HyperOS memory_standard off
- applies `divine.conf` settings and the wakelock blocklist

`divine/divine-wakelocks.sh` prints the wakeup sources that kept the phone awake longest.

## Build
```
CLANG_DIR=/path/to/clang-r510928 divine/build.sh
```
Output: `out/arch/arm64/boot/Image` (swap into the stock boot.img).

Crafted by Dipsan. Licensed under GPL-2.0 like the rest of the kernel.
