The default renderer is **Sodium** (or **Embeddium**) on modern versions, **Nothirium** on vintage (1.12), **Beddium** + **FalseTweaks** on archaic (1.7). You may change to other renderers by following the diff code blocks below. (`+` for additions, `!` for change, `-` for deletions). You cannot combine renderers.
## VulkanMod (modern)
### Mod List
```diff
! Sodium -> VulkanMod

# 26.1 and below
- Gnetum

# May cause flickering issues on some systems
- Dynamic FPS
```
## Celeritas (vintage)
Note that you need Cleanroom loader for this.
> Where do I get Celeritas?
>
> [Here](https://github.com/kappa-maintainer/Celeritas-auto-build/releases/latest), use `01-celeritas-forge-mc12.2-(version)-dev.jar`
### Mod List
```diff
+ Celeritas Leaf Culling
! Nothirium -> Celeritas
! Meldexun's Entity Culling -> tr7zw's Entity Culling
- RenderLib
- Naughthirium
```