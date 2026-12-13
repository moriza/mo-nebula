# Mo Nebula

An interactive Three.js portfolio sketch: a small central **Star**, five orbiting category planets with trailing branch nebulae, a Star close-up with a card carousel, and a role-token glow. Placeholder content only. **Locked baseline: v0.1 (2026-12-12), git tag `v0.1`.**

## Open it
- Double-click `mo-nebula.html`, or serve the folder: `python3 -m http.server 8793 --bind 127.0.0.1` and open <http://127.0.0.1:8793/mo-nebula.html>.
- It loads Three.js 0.160.0 from jsDelivr, so it needs internet the first time.

## URL parameters
- `mo-nebula.html?token=microsoft`: Strategy and Learning Design glow, float forward and morph into stellated shapes. The small pill at bottom-left toggles the token live.

## Interactions
- **Overview** (default after the fly-in; click to skip): zoomed out, Star in the centre, all planets and nebulae in frame.
- **Click/tap the Star**: close-up with the overlapping card carousel (Artist, Explorer, Team Builder, Wildcard). Centering a card turns that card's area of the Star, with its FPO landmark and label, to face you. Click the front card for a placeholder modal. "← Zoom out" or Esc goes back.
- **Click/tap a planet**: the camera locks onto and follows it, and its branch nodes stay open until you click another planet, the Star, or empty space.
- **Hover/tap a branch nebula**: three small branch nodes spring out; tap one for a placeholder modal. This also works while another planet's branches are pinned.
- Drag to orbit, scroll or pinch to zoom.

## Key config knobs (top of the script, "SECTION 1 — CONFIG")
| Knob | V.0.1 | What it does |
|---|---|---|
| `STAR_RADIUS` | 1.7 | Star size |
| `STAR_DETAIL` | 6 | Star surface detail (980 faces) |
| `STAR_SECTIONS` | 4 areas | Card-to-Star-area mapping, position and tint |
| `SECTION_TINT` | 0.92 | Strength of the area colours |
| `FPO_SCALE` | 0.2 | Size of the placeholder landmarks |
| `STAR_TURN_SECONDS` | 0.9 | Turn to a card's area |
| `BRANCH_NEBULA` | offset 2.0, lag 0.45, size 9.0 | Nebula distance, trailing lag, cloud size |
| `NODE_DEFS` | 5 planets | Shape (`poly`), orbit (`rx`/`rz`), size (`scale`) |
| `PLANET_VIEW_DISTANCE` | 28 | Camera distance when locked to a planet |
| `TOKENS` | `microsoft` | Role tokens and which planets they highlight |

## Folder contents
- `mo-nebula.html`: the sketch (single file, no build step).
- `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/mo-nebula.mdc`: handoff briefs for coding agents. `TASKS.md`: task board and milestone log.
- `LICENSE`: MIT.

## Handing a task to an agent
Open the agent in this folder and point it at the task board. Examples:

- **Claude Code:** `Read AGENTS.md and TASKS.md, then do polish item 3: lower PLANET_VIEW_DISTANCE so the locked planet fills more of the frame, without hiding its neighbours. Verify per AGENTS.md and update TASKS.md.`
- **Cursor:** `Follow .cursor/rules. In TASKS.md, take "FPO landmark visibility" and make the Artist flag and Wildcard spire easier to see without growing past 0.3 scale. Edit mo-nebula.html in place.`
- **GPT / Codex:** `Read AGENTS.md. Fix the category label overlap when planets pass near each other (TASKS.md polish item 1). Check desktop and mobile, normal and ?token=microsoft, and report what changed.`

## License
MIT. See `LICENSE`.
