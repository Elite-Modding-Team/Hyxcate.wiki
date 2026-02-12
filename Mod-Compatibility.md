This is a list of known mods that have conflicts with Hyxcate with potential solutions.

## [Advanced Darkness](https://www.curseforge.com/minecraft/mc-mods/advanced-darkness)
In `config/Hyxcate.cfg`, adjust the `Lightmap Color` for all lunar events to much brighter colors.

## [Advanced Rocketry](https://www.curseforge.com/minecraft/mc-mods/advanced-rocketry-2)
In `config/advRocketry/advancedRocketry.cfg`, make sure `overworldSkyOverride` is disabled if Hyxcate is affecting the Overworld. Otherwise, the unique sun/moon textures and lightmaps will break.

## [Astral Sorcery](https://www.curseforge.com/minecraft/mc-mods/astral-sorcery)
In `config/astralsorcery.cfg`, make sure dimensions affected by Hyxcate are in `weakSkyRenders`. Otherwise, the unique sun/moon textures and lightmaps will break.

## [Urkaz Moon Tools](https://www.curseforge.com/minecraft/mc-mods/urkaz-moon-tools)
Hyxcate modifies a class in order to make this mod run with it, meaning it should work when both are installed.