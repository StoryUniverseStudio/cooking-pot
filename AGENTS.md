# Cooking pot: notes for AI agents

An adjustable cast iron pot with three feet, or its lid. It's made for Blender only, with geometry nodes. `README.md` explains every setting to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Cooking pot.blend` | The adjustable model. The node group is called `Cooking pot` |
| `asset.json` | The version. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Cooking pot.blend", link=False) as (src, dst):
    dst.node_groups = ["Cooking pot"]
group = dst.node_groups[0]
obj = bpy.data.objects.new("My piece", bpy.data.meshes.new("My piece"))
bpy.context.scene.collection.objects.link(obj)
mod = obj.modifiers.new("Cooking pot", "NODES")
mod.node_group = group
ids = {s.name: s.identifier for s in group.interface.items_tree
       if s.item_type == "SOCKET" and s.in_out == "INPUT"}
settings = {"Width": 0.2, "Rim width": 0.18, "Height": 0.16, "Detail": "Standard"}
for name, value in settings.items():
    getattr(mod.properties.inputs, ids[name]).value = value
```

- Set values through `modifier.properties.inputs`, as above. In Blender 5.3 the older `modifier["Socket_2"]` way fails.
- Find inputs by name, not number. The numbers can change between versions.
- Units are metres.

## What to rely on

- **Origin of the pot:** in the middle at ground level. It stands on its feet at Z = 0.
- **Origin of the lid:** where it rests. Put it at the pot's position, raised by the pot's **Height**.
- **The ears** are at −X and +X, and the handle swings about the line between them. One foot is at +Y.
- **Handle angle** is in radians.
- **The pot is 7 separate closed pieces** that overlap: the body, three feet, two ears and the handle. All are in one object. The lid is 2.
- **Materials:** two slots, set through the **Metal** and **Handle metal** sockets. The lid only uses **Metal**.
- **Attributes:** `soot`, `wear`, `rust` and `cavity`, all on points, 0 to 1.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Detail levels:** Hero, Standard and Background share the same names, sizes and origins, so they can be swapped.

## Change it

The script is `cooking-pot/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Look at it close up and from a few metres away, at all three detail levels.
