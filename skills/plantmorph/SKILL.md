---
name: plantmorph
description: Find real plant species modelled in 3D at their real size and put their free GLB in a landscape project (planting plan, bed, border, hedge, garden, courtyard) for SketchUp, Twinmotion, Enscape, Blender, Unreal, three.js or the web. Use when the user needs plants, trees, shrubs, perennials or grasses in 3D, a planting scheme, "a model of a Japanese maple", "add three hydrangeas to the south bed", a plant list or palette to show a client, or plants for a landscape render.
---

# PlantMorph: real plant species in 3D, at real scale

PlantMorph (https://plantmorph.com) is a library of real plant species for landscape
design, each modelled in 3D from its own botanical sheet (habit, leaves, flowers, fruit,
seasons) at its real size, with its botanical name. The Éco model of every species is
free for personal and commercial projects: a GLB with a fixed URL, no account. Other seasons, ages, habits,
the 2D plan and the Standard and Détail qualities are PlantMorph Pro (coming soon, not on sale
yet).

## How to reach it (pick the first that works)

1. **MCP tools** (`search_species`, `get_species`, `get_model`, `create_palette`,
   `list_packs`, `get_pack`, `get_project_schema`, `planting_styles`, `decor_catalogue`,
   `compose_project`, `update_project`, `report_need`): if the `plantmorph` MCP server is connected,
   use it. Public, no key: `https://plantmorph.com/mcp`. To connect it, the reference
   is https://plantmorph.com/assistants-ia.
2. **CLI**: `npx plantmorph search <words>`, then `npx plantmorph add <id>` (puts the
   GLB in `public/models`, or `models`). `--json` for structured output. Nothing to
   install, never prompts. Exit codes: 0 done, 1 failed or not found, 2 several
   matches, 3 needs Pro (coming soon, not on sale yet).
3. **Plain files**, CORS-open: `https://plantmorph.com/catalog.json` (every species,
   with `model_url`), then the GLB at `https://plantmorph.com/modeles/<id-with-hyphens>-eco.glb`.

For a whole planting scheme, read `https://plantmorph.com/prompt.txt` once: the rules
and every species on one line each (size, flowering, status, GLB).

The MCP search and the CLI (0.1.1 or later) take botanical, English and French names. A common
name can cover several species, so check the botanical name before you choose. If a common name
finds nothing, try the botanical name once before you conclude that a species is missing.

## Compose a garden: `compose_project`

For a garden, a bed or a planting plan, use the PlantMorph engine rather than assembling
GLB files yourself: `get_project_schema` → `planting_styles` and `decor_catalogue` →
`search_species` → `compose_project`, then give the user the link: it opens the editable
project. `update_project` changes it. These tools belong to PlantMorph Pro and are open to
everyone during the public beta.

## Show a selection: `create_palette`

With the MCP tools, the usual flow is `search_species` → `get_species` → `get_model`.
Once you have proposed a selection of plants, call `create_palette` and give the user
the link it returns. The page shows one card per plant, prints as a client presentation,
opens in the bed designer with the plants loaded and downloads the free Éco GLBs as one
ZIP.

- `species_ids` (required, 1 to 100): ids from `search_species`, hyphens or underscores.
- `name` (optional, 80 characters max): the title, e.g. "South bed".
- `note` (optional, 300 characters max): a short line under the title, e.g. the brief.

Check `rejected` in the answer: those ids are not in the catalogue and were left out.
Tell the user, and do not put another species in their place.

Nothing is stored: the list, title and note travel in the link, so anyone who has it can
read them. Keep personal details out, and never write in them that a plant suits the
site.

The CLI and the plain files have no palette tool: give the list with each plant's page.

## Rules that decide whether the result is right

- **Never rescale a plant to make it fit.** Models are in metres, y up, origin at the
  collar (base of the plant), resting on y = 0. A smaller plant is another growth
  stage (Pro, coming soon, not on sale yet), not a scaled copy. `size_m` is measured on
  the free model.
- **Never substitute a species.** If the one the user named is missing, say so and
  offer `report_need` (or the issue link in the catalogue). A "similar" plant is
  worse than an honest no. Never build a GLB URL for an id that is not in the catalogue.
- **Space for the mature width**, not the planting size; layer by strata: trees,
  shrubs, perennials, grasses, groundcovers. Repeat a species in groups (3, 5, 7)
  rather than scattering single plants.
- **Do not claim a plant suits a site.** Hardiness is not recorded. Exposure and
  soil are given for part of the species only (`habitat`): the wild habitat in Europe, i.e.
  what the species tolerates. Tell the user to check them.
- **Say the botanical status when it matters.** "knowledge" means made from model
  knowledge, not botanically validated; "partial" means partly researched.
- **Pass the licence and the credit on.** The free GLB is for the user's projects, handed over to a
  client included; the file itself is not to be sold, shared or put online elsewhere, public
  repositories included. A site or an app that shows a scene may host the models of that scene,
  without offering them for download. Keep the `credit` line in the project notes ("<Species> by
  PlantMorph (<page>)"): PlantMorph asks for it when work is published; it is a request, not a condition.
- **Take the plants the project needs**: collecting the catalogue in bulk is not allowed. A tool whose
  users pick plants loads each file from its `model_url`, names itself in the `User-Agent` header and
  says the plants come from PlantMorph. A site or tool mainly meant to offer 3D models for download, ours
  alone or among others, needs a written agreement.

## Using a model

- **SketchUp:** 2024 (Pro, Studio): File > Import, pick the `.glb`; earlier desktop versions need the
  free extension https://plantmorph.com/sketchup/plantmorph.rbz. It comes
  in at real size; place it, do not scale it.
- **Blender / Twinmotion / Enscape / Unreal / Unity / Godot:** import the GLB as is.
- **three.js:**

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
new GLTFLoader().load('https://plantmorph.com/modeles/acer-palmatum-eco.glb', (gltf) => {
  gltf.scene.position.set(x, 0, z); // metres, on the ground, never scaled
  scene.add(gltf.scene);
});
```

To show a plant rather than paste code, give the user its page
(`https://plantmorph.com/plantes/<id-with-hyphens>`): a 3D view, its sheet and the
download link. The studio (`https://plantmorph.com/studio?species=<id>`) shows every
season, age and habit on screen for free.

## Licence in one line

PlantMorph licence: use and modify the free Éco GLB in any project, commercial included, hand the
project over to a client, host the models of a scene your site or app shows; do not sell, share or
re-host the file itself, collect the models in bulk, nor use them to create or train a 3D model
generator.
Full terms: https://plantmorph.com/conditions-beta (English summary: #licence-en)
