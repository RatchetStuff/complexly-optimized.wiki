### General
- Use Linux as Windows' included drivers are usually the root cause of less performance.
  - Distros that use optimized packages (e.g. CachyOS) are recommended. Use beginner-friendly distros if unfamiliar.
- Prioritize on improving frame consistency, not only throughput. Bad 1% lows and micro-stutters make frame rates feel much lower than they actually are.

### Linux
- Use GameMode. Alternatives (e.g. Ananicy) are unable to tune Java without causing issues.
- Try using a `sched-ext` scheduler, especially the ones that promote frame consistency (e.g. `scx_cosmos`). They may give better or worse performance, depending on your hardware.

#### CachyOS-specific
- Install and use Java from the Arch repository, preferably packages optimized for the CPU architecture. Not only are they easier to update, they may also improve performance.

### Windows
- Use the latest Windows version as they usually include the latest drivers.
- Debloat your installation by using `winget` and removing unnecessary packages from there. You may use third-party tools for this instead, however, like any other software, make sure that it is safe and reputable. Do not remove packages that are unknown to you, as doing so may cause problems.

### Java
- Use the latest Java version as it has the latest bug fixes and arguments. If you play on an older version that doesn't support it, fall back to the nearest LTS, then the LTS before that. (e.g. `OpenJDK 27` -> `OpenJDK 25` -> `OpenJDK 21`)
  - On versions before 1.13, use Java 8 (e.g. `OpenJDK 8`) unless when playing on configurations that support it (e.g. Cleanroom).
- Use Shenandoah GC (generational mode) as it is suitable for most cases. Use ZGC for a more performant but less efficient garbage collector or G1GC for a more efficient but less performant garbage collector.
- Use sane arguments for more performance. Do not use random arguments without researching each one of them! Refer to [this](https://exa.y2k.diy/garden/jvm-args/) for more info.