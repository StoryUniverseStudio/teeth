# Teeth: notes for AI agents

Upper and lower human teeth and gums for Blender, with milk teeth for children, which follow the shape of the mouth and jaw. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Teeth.blend` | The node group `Teeth` |
| `Milk teeth.blend` | The milk teeth object, with no modifier. Put the `Teeth` node group on it |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder. `human-body` has to be beside it.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

group, model = load("../human-body/Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
body = bpy.data.objects.new("Body", model.data); bpy.context.scene.collection.objects.link(body)
put(body, group, Bust_only=True)

group, model = load("Teeth.blend", ("node_groups", "Teeth"), ("objects", "Teeth"))
obj = bpy.data.objects.new("My teeth", model.data); bpy.context.scene.collection.objects.link(obj)
put(obj, group, Body=body, Detail="Standard")
```

## What to rely on

- **The mesh is stored on the object,** so load the object as well as the node group.
- **Attributes:** `tooth` numbers each tooth and is 0 on the gums, `with jaw` says what moves with the jaw, and `tip` runs to the biting edge.
- **Age:** the attributes `comes` and `goes` give the ages when each tooth comes in and falls out. Above about 11 the milk teeth are gone. Below about seven months there are only gums, so the result has no `tooth` values above 0.
- **Materials:** `Enamel` and `Gum`, from [Mouth tissue](https://github.com/StoryUniverseStudio/mouth-tissue).

## Change it

The script is `teeth/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them.
