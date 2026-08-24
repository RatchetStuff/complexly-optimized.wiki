Note: Slightly decreases performance, not only reducing memory usage. Be warned!

## Concurrent Chunk Management Engine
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

## FerriteCore
Change the snippet located in `ferritecore.mixin.properties` in the `config` folder:
```properties
# Use a slightly more compact, but also slightly slower representation for block states
compactFastMap = true
```

## ModernFix
Add these lines in `modernfix-mixins.properties` in the `config` folder:
```properties
mixin.perf.deduplicate_climate_parameters=true
mixin.perf.deduplicate_location=true
```
### What does this do?
From the [ModernFix wiki](https://github.com/embeddedt/ModernFix/wiki/1.20-Summary-of-Patches):
> `mixin.perf.deduplicate_climate_parameters`: Deduplicates climate parameter objects used by the new biome system, can save ~2MB but also slows down datapack reload somewhat.

> `mixin.perf.deduplicate_location`: All versions, but disabled by default due to load time impact. Deduplicates resource location namespaces and paths. This saves RAM but also increases the cost of constructing a new ResourceLocation by quite a bit.