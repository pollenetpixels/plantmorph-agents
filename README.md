# PlantMorph for AI agents

More than 860 real plant species in 3D at their real size, for landscape design. Connect
[PlantMorph](https://plantmorph.com) to your assistant and ask it for plants by name:
*"add three Hydrangea paniculata to the south bed"*. It finds the species,
gives you the free GLB at real scale (SketchUp, Blender, Twinmotion, three.js) and never
swaps in a look-alike. It can turn a selection into one link to show your client, or
compose a whole garden you open and edit in PlantMorph.

- **MCP server**: `https://plantmorph.com/mcp` (Streamable HTTP, public, no key, no account)
- **Skill**: [`skills/plantmorph/SKILL.md`](skills/plantmorph/SKILL.md), how to place plants (scale, spacing, strata, botanical status)
- **CLI**: [`npx plantmorph`](https://github.com/pollenetpixels/plantmorph-cli)
- **Catalogue**: [pollenetpixels/plantmorph-catalog](https://github.com/pollenetpixels/plantmorph-catalog), [catalog.json](https://plantmorph.com/catalog.json), [prompt.txt](https://plantmorph.com/prompt.txt)

## Try asking

- *"Find shrubs under 1.5 m that flower in June, and give me the GLB files for SketchUp."*
- *"Make a palette of ten perennials and grasses for a border, with one link for my client."*
- *"Compose a 10 × 6 m garden with a terrace, a lawn and a curved mixed border."*

Search takes botanical, English and French names (*Lavandula*, "lavender", « lavande »). A
common name can cover several species: the botanical name is the one to check.

## Install

The [install page](https://plantmorph.com/assistants-ia)
([English](https://plantmorph.com/en/assistants-ia)) is the reference for the commands,
and has one-click buttons for Claude, Cursor and VS Code.

| Assistant | How |
| --- | --- |
| **Claude Code** (MCP + skill) | `/plugin marketplace add pollenetpixels/plantmorph-agents` then `/plugin install plantmorph@pollenetpixels` |
| Claude Code (MCP only) | `claude mcp add --transport http plantmorph https://plantmorph.com/mcp` |
| **Claude.ai / Claude Desktop** | [Connectors](https://claude.ai/customize/connectors) › Add › Add custom connector › URL `https://plantmorph.com/mcp` |
| **ChatGPT** (web; Business, Enterprise, Edu) | Plugins › + › Add custom MCP server, see [below](#chatgpt) |
| **Codex CLI** | `codex mcp add plantmorph --url https://plantmorph.com/mcp` |
| **Gemini CLI** | `gemini mcp add --transport http plantmorph https://plantmorph.com/mcp` |
| **Cursor** | `.cursor/mcp.json`: `{ "mcpServers": { "plantmorph": { "url": "https://plantmorph.com/mcp" } } }` |
| **VS Code** (Copilot) | `.vscode/mcp.json`: `{ "servers": { "plantmorph": { "type": "http", "url": "https://plantmorph.com/mcp" } } }` |
| Any agent with skills | `npx skills add pollenetpixels/plantmorph-agents` |
| No tools at all | Paste `https://plantmorph.com/prompt.txt` into the conversation (no palette that way) |

Menu names move from one release to the next: if a step does not match, look for
"connectors", "plugins", "MCP servers" or "tools" in the assistant's settings.

### ChatGPT

1. On ChatGPT web, open [Plugins](https://chatgpt.com/plugins), select **+**, then
   **Add custom MCP server**.
2. Name it `PlantMorph` and, under Connection, enter the server URL
   `https://plantmorph.com/mcp`.
3. Choose **No authentication**, read the risk warning, tick **I understand and want to
   continue**, then **Create as a plugin**.
4. Install the plugin, then in a new conversation type **@** and select it. The choice
   applies to that message only: select it again when a later message needs PlantMorph.

[OpenAI's help](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt)
offers custom MCP servers on the web only, to Business, Enterprise and Edu workspaces;
Developer mode is no longer needed first. In a Business workspace only admins and owners
can create the plugin; Enterprise and Edu admins can also let chosen members do it.

## Tools

| Tool | What it does |
| --- | --- |
| `search_species` | Find species by botanical, English or French name, family or synonym; filter by type, flowering month, max height or width, pack |
| `get_species` | The full sheet: sizes, flowering, botanical status, page, studio link, licence |
| `get_model` | The fixed URL of the free Éco GLB, with its real size, frame and credit line |
| `create_palette` | One link to a selection: a card per plant, a client presentation to print, the bed designer preloaded, the free Éco GLBs as one ZIP |
| `list_packs`, `get_pack` | Selections by type of project (town garden, four-season border, country hedge…) |
| `get_project_schema` | How to describe a garden: frame, operations, examples, composition rules |
| `planting_styles` | Ways of planting a bed and ready compositions by situation (sun, dry, part shade, shade, wet) |
| `decor_catalogue` | Houses, garden objects and path surfaces that can be placed in a project |
| `compose_project` | Composes a garden (beds, hedges, trees, lawns, paths, terraces, ponds, houses, fences) and returns a link to the editable project |
| `update_project` | Reopens a project link, applies changes and returns a new link |
| `report_need` | A prefilled link to ask for a missing species or variant (sends nothing itself) |

`create_palette` takes `species_ids` (1 to 100 ids from `search_species`) and an
optional `name` (80 characters) and `note` (300). An id that is not in the catalogue is
returned in `rejected`, never replaced by another plant.

The project tools (`compose_project`, `update_project`) belong to PlantMorph Pro and are
open to everyone during the public beta.

No tool needs an account or changes anything on your side. A palette or a project lives in
its link, name and note included: anyone who has the link can read them.

## What to expect

- Models are in **metres, y up, origin at the collar**, standing on y = 0. Never scale them.
- **SketchUp 2024** (Pro and Studio plans) imports the GLB with File › Import; for earlier
  desktop versions, use the free [PlantMorph extension](https://plantmorph.com/sketchup/plantmorph.rbz).
  Blender, Twinmotion, Enscape, Unreal, Unity, Godot and three.js read it too.
- The free model is the **Éco** quality at the stage and season of the species' sheet.
  Other seasons, ages, habits, the 2D plan and the Standard and Détail qualities are
  [PlantMorph Pro](https://plantmorph.com/offres) (coming soon, not on sale yet); the
  [studio](https://plantmorph.com/studio) shows them all on screen for free.
- Hardiness is **not recorded**. Exposure and soil are given for part of the species only: the
  wild habitat in Europe, i.e. what the species tolerates, not a garden requirement. Some models are made from model
  knowledge and are **not botanically validated**: `search_species`, `get_species`, `get_pack` and
  `create_palette` give the status.

## Licence

This repository (skill, plugin, configuration) is MIT. The plant models have their own
terms, the [PlantMorph licence](https://plantmorph.com/conditions-beta) (in French, with an
[English summary](https://plantmorph.com/conditions-beta#licence-en)):

- **Free** in your personal and commercial projects, as many as you like: plans, images, videos,
  games, apps, work for clients. You may modify the models and hand over a project that contains them.
- **Not allowed**: selling, sharing or re-hosting the model files themselves, collecting them in
  bulk, or using them to create or train a 3D model generator.
- Please credit PlantMorph when you publish (a request, not a condition): `get_species` and `get_model`
  return the line to copy.
- A site or an app that shows a scene may host the models of that scene, without offering them for
  download. Keep the files out of public repositories.
- A tool whose users pick plants loads each file from plantmorph.com, at its `model_url`, names itself in the
  `User-Agent` header and says the plants come from PlantMorph. A site or tool mainly meant to offer 3D
  models for download, ours alone or among others, needs a written agreement.

Éco files obtained from 13 December 2026 until this licence took over on 26 December 2026 were also offered under CC BY 4.0
and keep that licence, with its required credit line. The licence is written inside each file.

Missing a species? [Open an issue](https://github.com/pollenetpixels/plantmorph-catalog/issues/new).
Made by [Pollen & Pixels](https://pollenetpixels.com).
