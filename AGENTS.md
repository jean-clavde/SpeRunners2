# SpeRunners2 — Shared Rules (Astra & Gemini)

## Fixed Layout (Do Not Invent Extra Folders)
- `maps/`: Raw JSON maps (Tiled or local benchmark).
- `tools/`: Python map compiler (`compile_map.py`).
- `src/shared/`: `Config.luau` and compiled modules in `Maps/`.
- `src/client/`: Renderer, camera, later player movement.
- `src/server/`: Minimal bootstrap only.

## Hard Rules
1. **One Step Only:** Build ONLY what the active prompt asks. Never start future phases (no physics, bots, items, HUD, or animations until asked).
2. **Small Scripts:** Max 180 lines per file. Zero unnecessary comments, zero stubs, zero `TODO`.
3. **Locked Scale & Look:** `1 cell = 0.72 studs`, runner `3.0 × 1.6` cells (`2.16 × 1.152` studs), slide `1.4` cells, gameplay plane `Z = 0`, camera `22° FOV`. Solid terrain = pure unlit flat black (`RGB(0,0,0)`, `Neon`, `CastShadow = false`).
4. **Handoff Discipline:** Inspect `git status` and actual Studio instances via MCP before editing. Verify zero Studio errors, update `HANDOFF.md`, and reply in max 5 lines.
