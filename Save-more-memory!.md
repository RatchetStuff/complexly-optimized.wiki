Note: Slightly decreases performance, not only reducing memory usage. Be warned!

## Java
### Garbage Collector
- Use G1GC for the most efficient memory usage, at the cost of stop-the-world micro-stutters.
- Use Shenandoah GC (Java 25+, generational mode) for a generational garbage collector. No stutters at the cost of less efficiency.
- Consider stop-the-world Shenandoah GC if G1GC is not for you. Results may be better or worse.
- Do not use ZGC! It is designed for fast garbage collection, not for efficiency.
### Arguments
Your launcher should provide a field to paste the arguments. If you can't find it, consult your launcher for assistance. You can only use one garbage collector. Use your launcher's recommended/default arguments and add the arguments below:
#### Universal
You can use this for any garbage collector.
##### Java 25-26
Enabled by default on versions 26.1 and above by Mojang. If it is overridden, or to make sure, add `-XX:+UseCompactObjectHeaders`
#### G1GC-specific
Enabled by default on versions below 26.1 by Mojang. If it is overridden, or to make sure, add `-XX:+UseG1GC`
#### Shenandoah-specific
`-XX:+UseShenandoahGC`
##### Generational mode (Java 25+)
`-XX:ShenandoahGCMode=generational`
## Mods
### Concurrent Chunk Management Engine
Change the snippet located in `c2me.toml` in the `config` folder:
```toml
[chunkSystem]
	# (Default: false) Whether to enable low memory mode
	# 
	# This option will attempt to aggressively unload unused chunks.
	# Only applies when useLegacyScheduling is disabled.
	# 
	lowMemoryMode = "true"
```

### FerriteCore
Change the snippet located in `ferritecore.mixin.properties` in the `config` folder:
```properties
# Use a slightly more compact, but also slightly slower representation for block states
compactFastMap = true
```

### ModernFix
Add these lines in `modernfix-mixins.properties` in the `config` folder:
```properties
mixin.perf.deduplicate_climate_parameters=true
mixin.perf.deduplicate_location=true
```
#### What does this do?
From the [ModernFix wiki](https://github.com/embeddedt/ModernFix/wiki/1.20-Summary-of-Patches):
> `mixin.perf.deduplicate_climate_parameters`: Deduplicates climate parameter objects used by the new biome system, can save ~2MB but also slows down datapack reload somewhat.

> `mixin.perf.deduplicate_location`: All versions, but disabled by default due to load time impact. Deduplicates resource location namespaces and paths. This saves RAM but also increases the cost of constructing a new ResourceLocation by quite a bit.