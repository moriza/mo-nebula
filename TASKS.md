# TASKS.md — Mo Nebula task board

Living board. Agents: read `AGENTS.md` first, take one task at a time, and update this file when done.

## Locked Baseline — V.0.1 (2026-12-12)
- `mo-nebula.html`, md5 `ce3afdbaf8b8c9ee7bc8499442518a52`. Git tag `v0.1`.
- Single-file Three.js 0.160.0 sketch; intro fly-in lands on the zoomed-out overview with the small Star (radius 1.7) at the centre.
- Star: smooth higher-detail surface (`STAR_DETAIL = 6`), four coloured areas (Artist, Explorer, Team Builder, Wildcard), each with a radially planted FPO landmark at `FPO_SCALE = 0.2` and a surface label shown in close-up.
- Star close-up: card carousel; the Star stops spinning and turns the centered card's area to face the viewer; planets and nebulae keep orbiting.
- 5 category planets as procedural polyhedra (cuboctahedron, icosidodecahedron, snub cube, truncated octahedron, dodecahedron), scaled 0.42–0.80, on circular and elliptical orbits in separated bands (no collisions).
- One branch nebula per planet, larger and hazier, orbiting outside it and trailing behind; hover/tap reveals 3 branch nodes (small Platonic solids, first one a stella octangula).
- Planet click: camera lock + pinned branches; other nebulae can still be hovered open at the same time.
- `?token=microsoft`: Strategy → Great stellated dodecahedron, Learning Design → Small stellated dodecahedron, both glowing and floating forward.
- Six-legged crawler cat not included (parked).

## Known Minor Polish Items (from V.0.1)
- [ ] **P1.** Category labels can briefly overlap when planets pass near each other.
- [ ] **P2.** The "Branch E" label overlaps the locked planet in the planet-locked view.
- [ ] **P3.** Tune `PLANET_VIEW_DISTANCE` (currently 28): far enough to keep neighbours reachable, but the locked planet reads small.
- [ ] **P4.** `FPO_SCALE` (currently 0.2) leaves the Artist flag and Wildcard spire fairly delicate; check visibility.
- [ ] **P5.** The snub cube (AI & Prototyping) and icosidodecahedron (Learning Design & EdTech) look round and similar at overview size; improve silhouette contrast.

## In Progress
- (none)

## Ready for Agents
Add tasks below, one per item.

```
### T#: <short title>
- Requested by: <maintainer / agent> on <date>
- Goal: <what should be different when done>
- Scope: <files / sections / knobs involved>
- Done when: <observable result + verification checklist in AGENTS.md>
- Notes: <constraints, e.g. keep crawler parked>
```

## Done
- (none since V.0.1)

## Parked / Future Backlog
- **Six-legged nebula crawler cat easter egg** (parked). A continuously moving six-legged creature that steps on six skill nodes at a time, glowing at each stop, with a tappable mini-modal telling a story beat; speeds up slightly when a role token is active. **Do not build until the maintainer asks.** (Note: v0.1 has 5 category planets; the "six" in this note needs confirming when it is specced.)
- Replace the FPO landmarks in `buildSectionFpoLandmark(section)` with the maintainer's custom GLB/OBJ models (swap notes in the comments above the function).
- Real portfolio content, case studies, and additional role tokens in `TOKENS`.
