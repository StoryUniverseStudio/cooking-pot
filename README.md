# Cooking pot

An adjustable cast iron pot for Blender, with three feet, a wire handle and a lid that fits.

![Three pots and their lids, made from the same model](images/shapes.jpg)

- **Cast, not perfect:** sand grain, small pits, mould seams, and the ridge underneath where the iron was poured
- **A working handle:** upright for hanging, or folded down
- **A matching lid** from the same settings
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Cooking pot.blend`, or append the **Cooking pot** object to your scene. Select it and change the settings in its Geometry Nodes modifier.
3. **For a common size,** use the settings under [Common sizes](#common-sizes).
4. Replace the two placeholder materials. The pictures here show [Cast iron](https://github.com/StoryUniverseStudio/cast-iron), with [Forged iron](https://github.com/StoryUniverseStudio/forged-iron) on the handle.

Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Piece | Pot or Lid. Use the same sizes for both and they fit |
| Width, Height | The size, including the feet but not the handle |
| Rim width | Across the opening |
| Feet, Wall | Height of the feet, and thickness of the iron |
| Bands | How many raised lines go round the belly |
| Casting marks | Mould seams and the pouring ridge |
| Handle angle | 0 is upright. About 95 degrees folds it down |
| Handle height, Wire | The size of the handle |
| Seed | A different pot for each number |
| Roughness | Sand grain and pits |
| Soot | How far up the smoke black reaches |
| Wear, Rust | How used it is |
| Metal, Handle metal | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "cooking-pot-240:Hero"
```

| Piece | Size | For |
|---|---|---|
| Cooking pot 240 | 24 × 19 cm | Everyday cooking. Handle upright |
| Cooking pot 240 resting | 24 × 19 cm | The same pot, with its handle down |
| Large pot 320 | 32 × 27 cm | A big family |
| Small pot 170 | 17 × 14 cm | Sauces and porridge |
| Lid 220 | 22 cm | Fits Cooking pot 240 |
| Large lid 290 | 29 cm | Fits Large pot 320 |
| Small lid 155 | 15.5 cm | Fits Small pot 170 |

Names, sizes and origins match at every level, so you can swap one level for another.

## Detail levels

![Hero, Standard and Background versions](images/detail-levels.jpg)

| Level | Faces on Cooking pot 240 |
||---|---|
| Hero | 304,692 |
| Standard | 3,252 |
| Background | 318 |

![Close-up at Hero detail](images/close-up.jpg)

## Using your own materials

- Four point attributes, from 0 to 1, are there for your materials to use: `soot`, `wear`, `rust` and `cavity`.
- The UV map is called `UVMap`. One unit is 1 metre.

## Hanging it

**S-hook 100** from [Metal bar](https://github.com/StoryUniverseStudio/metal-bar) fits the handle.

## Where the shape comes from

The size, three feet, raised bands, angular ears and wrought iron handle follow a [cast iron pot at Colonial Williamsburg](https://emuseum.history.org/objects/725/cast-iron-pot), dated to about 1750 to 1820. It isn't an exact copy, and the lid is a guess.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None are included. The pictures use other repositories, made from the textures below with their colours adjusted.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Pot | Metal 046B | [ambientCG](https://ambientcg.com/a/Metal046B) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-046-b) | [8K JPG](https://ambientcg.com/get?file=Metal046B_8K-JPG.zip) |
| Handle | Metal 021 | [ambientCG](https://ambientcg.com/a/Metal021) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-021) | [8K JPG](https://ambientcg.com/get?file=Metal021_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
