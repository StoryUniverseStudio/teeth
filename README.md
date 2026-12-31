# Teeth

Upper and lower human teeth and gums for Blender, with milk teeth for children, which follow the shape of the mouth and jaw.

![Two rows of teeth with gums](images/preview.jpg)

- **Two full rows** with gums
- **Bare gums** at birth, with the first milk teeth from about seven months
- **Milk teeth** fall out and adult teeth come in, one by one
- **Follows the skull and the jaw,** so the lower row opens with the mouth
- **Crooked** moves each tooth a little
- **CC0:** free for anything, with no credit needed

## How to use it

Append the **Teeth** object from `Teeth.blend`, and choose your body under Body. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

For anyone under 12, append the **Milk teeth** object from `Milk teeth.blend` as well, and add the **Teeth** node group to it. Give both the same Body, Age and Crooked.

![The same mouth at 3, 7, 9 and 14](images/ages.jpg)

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Age | In years. Teeth come in and fall out at the usual ages | 0 to 100 |
| Crooked | Small shifts of each tooth | 0 to 3 |
| Smoothness | At most 1 at Standard and 0 at Background | 0 to 4 |

**Material slots:** Enamel, Gum.

## Limits

- With the jaw wide open, the back teeth touch the inside of the cheeks by up to about 1 mm. It can't be seen.
- The ages for each tooth are our own estimates of the usual ones.

## Where it comes from

The mesh is MakeHuman's CC0 teeth, refitted, with the upper row moved to overlap the lower as real teeth do. The milk teeth are the same teeth, made smaller.

No credit is required, but they deserve it:

- [MakeHuman system assets, teeth](https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html), by Data Collection AB, Joel Palmius and Jonas Hauquier, released under CC0 in 2020. See [MakeHuman's licence](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md).

This isn't made or endorsed by the MakeHuman project.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the MakeHuman work credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.2.1:** updated to the newest asset format. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.2.0:** Age now starts at birth, with bare gums. Nothing changes from 2 up
- **1.1.0:** adds Age and a second file of milk teeth. Nothing changes from 18 up
- **1.0.0:** first version
