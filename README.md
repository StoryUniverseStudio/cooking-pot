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
2. **For the Hero file,** see [Getting the Hero file](#getting-the-hero-file). It's too big to keep in git.
3. **For a ready-made one,** append it from the Hero, Standard or Background file.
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


## Ready-made pieces

| Piece | Size | For |
|---|---|---|
| Cooking pot 240 | 24 × 19 cm | Everyday cooking. Handle upright |
| Cooking pot 240 resting | 24 × 19 cm | The same pot, with its handle down |
| Large pot 320 | 32 × 27 cm | A big family |
| Small pot 170 | 17 × 14 cm | Sauces and porridge |
| Lid 220 | 22 cm | Fits Cooking pot 240 |
| Large lid 290 | 29 cm | Fits Large pot 320 |
| Small lid 155 | 15.5 cm | Fits Small pot 170 |

Names, sizes and origins match in every file, so you can swap one level for another.

## Detail levels

![Hero, Standard and Background versions](images/detail-levels.jpg)

| Level | File | Faces on Cooking pot 240 |
|---|---|---|
| Hero | `Cooking pot - Hero.blend` | 304,692 |
| Standard | `Cooking pot - Standard.blend` | 3,252 |
| Background | `Cooking pot - Background.blend` | 318 |

![Close-up at Hero detail](images/close-up.jpg)

## Using your own materials

- Four point attributes, from 0 to 1, are there for your materials to use: `soot`, `wear`, `rust` and `cavity`.
- The UV map is called `UVMap`. One unit is 1 metre.

## Hanging it

**S-hook 100** from [Metal bar](https://github.com/StoryUniverseStudio/metal-bar) fits the handle.

## Where the shape comes from

The size, three feet, raised bands, angular ears and wrought iron handle follow a [cast iron pot at Colonial Williamsburg](https://emuseum.history.org/objects/725/cast-iron-pot), dated to about 1750 to 1820. It isn't an exact copy, and the lid is a guess.

## Getting the Hero file

`Cooking pot - Hero.blend` is 64 MB, so it's attached to the [release](https://github.com/StoryUniverseStudio/cooking-pot/releases) and doesn't come with a clone. Either:

- **Use the tool:** put [Asset format](https://github.com/StoryUniverseStudio/asset-format) beside this folder and run `python3 asset-format/asset_tool.py fetch cooking-pot`. It downloads the file and checks it.
- **Or by hand:** download `Cooking.pot.-.Hero.blend` from the release, rename it to `Cooking pot - Hero.blend`, and put it in this folder.

## Rebuilding it

The scripts that make these files are in `source`. From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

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

- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
