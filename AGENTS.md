# Tinned iron: notes for AI agents

Dull, stained tinned iron for Blender and Cycles. There are no models here. `README.md` explains it to people. This file covers what you need to use or change it.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Tinned iron.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Tinned iron']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Tinned iron**. The names are the same in every file.
- **UVs:** it reads a UV map called `UVMap`, where 1 unit is 1 metre. It repeats every 0.5 m.
- **Object scale** should be 1, because stains use object coordinates.
- **Optional point attributes, 0 to 1:** `soot`, `wear`, `rust`, `grime` and `cavity`.

## Change it

- There's no build script. Edit the material in Blender, in all three files, so they stay the same apart from their images.
- Test on [Camp kettle](https://github.com/StoryUniverseStudio/camp-kettle), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
