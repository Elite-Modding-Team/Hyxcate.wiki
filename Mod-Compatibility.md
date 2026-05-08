This is a list regarding compatibility with Hyxcate and potential solutions.

## [Accurate Day/Night-Cycles Mod](https://www.curseforge.com/minecraft/mc-mods/time-speed-mod)
Hyxcate modifies a class in order to make this mod run with it, meaning that both mods should work together. Tweaks for celestial textures by that mod have no effect.

## [Advanced Darkness](https://www.curseforge.com/minecraft/mc-mods/advanced-darkness)
In `config/Hyxcate.cfg`, adjust the `Lightmap Color` for all lunar events to much brighter colors.

## [Advanced Rocketry](https://www.curseforge.com/minecraft/mc-mods/advanced-rocketry-2)
In `config/advRocketry/advancedRocketry.cfg`, make sure `overworldSkyOverride` is disabled if Hyxcate is affecting the Overworld. Otherwise, the unique sun/moon textures and lightmaps will break.

## [Astral Sorcery](https://www.curseforge.com/minecraft/mc-mods/astral-sorcery)
In `config/astralsorcery.cfg`, make sure dimensions affected by Hyxcate are in `weakSkyRenders`. Otherwise, the unique sun/moon textures and lightmaps will break.

Hyxcate events will never trigger on the same day the Horologium constellation (Solar Eclipse) happens, there are no plans to change how this works.

## [Bloodmoon](https://www.curseforge.com/minecraft/mc-mods/bloodmoon)
**INCOMPATIBLE**

Hyxcate already has a far more stable Blood Moon event with similar features like higher monster spawns and special lighting.

## [Calm Down Zombie Guy](https://www.curseforge.com/minecraft/mc-mods/calm-down-zombie-guy)
**INCOMPATIBLE**

Known to break Blue Moon's peaceful spawning due to overwriting vanilla's spawn logic.

## [Cleanroom Loader](https://cleanroommc.com/wiki/end-user-guide/introduction)
Fully compatible! [BareBones Template](https://www.curseforge.com/minecraft/modpacks/barebones-template-cleanroom) is highly recommended to install it.

## [Dyson Cube Project Refitted](https://www.curseforge.com/minecraft/mc-mods/dyson-cube-project-refitted)
Fully compatible! EM Railguns will also be disabled during the Grim Eclipse. 

## [PeacefulSurface](https://www.curseforge.com/minecraft/mc-mods/peacefulsurface)
Hyxcate modifies a class in order to make this mod run with it, meaning that both mods should work together. Spawn filtering functionality by that mod is disabled during active celestial events and mobs will spawn on the surface.

## [Urkaz Moon Tools](https://www.curseforge.com/minecraft/mc-mods/urkaz-moon-tools)
Hyxcate modifies a class in order to make this mod run with it, meaning that both mods should work together.