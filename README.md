# PlantMorph for AI agents

Real plant species in 3D at their real size, for landscape design. Connect
[PlantMorph](https://plantmorph.com) to your assistant and ask it for plants by name:
*"add three Hydrangea paniculata 'Limelight' to the south bed"*. It finds the species,
gives you the free GLB at real scale and never swaps in a look-alike.

- **MCP server**: `https://plantmorph.com/mcp` (Streamable HTTP, public, no key, no account)
- **Skill**: [`skills/plantmorph/SKILL.md`](skills/plantmorph/SKILL.md), how to place plants (scale, spacing, strata, botanical status)
- **CLI**: [`npx plantmorph`](https://github.com/pollenetpixels/plantmorph-cli)
- **Catalogue**: [pollenetpixels/plantmorph-catalog](https://github.com/pollenetpixels/plantmorph-catalog), [catalog.json](https://plantmorph.com/catalog.json), [prompt.txt](https://plantmorph.com/prompt.txt)

## Install

| Assistant | How |
| --- | --- |
| **Claude Code** (MCP + skill) | `/plugin marketplace add pollenetpixels/plantmorph-agents` then `/plugin install plantmorph@pollenetpixels` |
| Claude Code (MCP only) | `claude mcp add --transport http plantmorph https://plantmorph.com/mcp` |
| **Claude.ai / Claude Desktop** | Settings › Connectors › Add custom connector › URL `https://plantmorph.com/mcp` |
| **ChatGPT** | Settings › Apps & Connectors › Advanced › Developer mode, then Create › URL `https://plantmorph.com/mcp`, no authentication |
| **Codex CLI** | `codex mcp add plantmorph --url https://plantmorph.com/mcp` |
| **Gemini CLI** | `gemini mcp add --transport http plantmorph https://plantmorph.com/mcp` |
| **Cursor** | `.cursor/mcp.json`: `{ "mcpServers": { "plantmorph": { "url": "https://plantmorph.com/mcp" } } }` |
| **VS Code** (Copilot) | `.vscode/mcp.json`: `{ "servers": { "plantmorph": { "type": "http", "url": "https://plantmorph.com/mcp" } } }` |
| Any agent with skills | `npx skills add pollenetpixels/plantmorph-agents` |
| No tools at all | Paste `https://plantmorph.com/prompt.txt` into the conversation |

Menu names move from one release to the next: if a step does not match, look for
"connectors", "MCP servers" or "tools" in the assistant's settings.

## Tools

| Tool | What it does |
| --- | --- |
| `search_species` | Find species by botanical or French name, family or synonym; filter by type, flowering month, max height or width, pack |
| `get_species` | The full sheet: sizes, flowering, botanical status, page, studio link, licence |
| `get_model` | The fixed URL of the free Éco GLB, with its real size, frame and credit line |
| `list_packs`, `get_pack` | Selections by type of project (town garden, four-season border, country hedge…) |
| `report_need` | A prefilled link to ask for a missing species or variant (sends nothing itself) |

All tools only read the public catalogue. Nothing is stored about you.

## What to expect

- Models are in **metres, y up, origin at the collar**, standing on y = 0. Never scale them.
- **SketchUp imports GLB natively** (File › Import). Blender, Twinmotion, Enscape,
  Unreal, Unity, Godot and three.js read it too.
- The free model is the **Éco** quality at the stage and season of the species' sheet.
  Other seasons, ages, habits, the 2D plan and the Standard and Détail qualities are
  [PlantMorph Pro](https://plantmorph.com/offres); the [studio](https://plantmorph.com/studio)
  shows them all on screen for free.
- Exposure, soil and hardiness are **not recorded yet**. Some models are made from model
  knowledge and are **not botanically validated**; every answer says so.

## Licence

This repository (skill, plugin, configuration) is MIT. The plant models have their own
terms: the free Éco GLB is CC BY 4.0, or the PlantMorph licence (no credit, no
redistribution); the one extra ban under the PlantMorph licence is building or training
a commercial 3D model generator. See [plantmorph.com/conditions-beta](https://plantmorph.com/conditions-beta).

Missing a species? [Open an issue](https://github.com/pollenetpixels/plantmorph-catalog/issues/new).
Made by [Pollen & Pixels](https://pollenetpixels.com).
