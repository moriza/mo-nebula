# AGENTS.md — Mo Nebula

Universal brief for any coding agent (Claude Code, Cursor, GPT/Codex, Grok, others). Read this and `TASKS.md` before changing anything.

## 1. What this is

**Mo Nebula** is an interactive Three.js portfolio sketch: interaction and atmosphere only, with placeholder content (no real portfolio copy or case studies yet).

- **Single file:** `mo-nebula.html`. No build step, no package install. Three.js **0.160.0** loads from jsDelivr through an import map (`three` + `three/addons/`), so it needs internet the first time it loads.
- **Locked baseline: Mo Nebula V.0.1 (2026-12-12).** md5 of `mo-nebula.html` = `ce3afdbaf8b8c9ee7bc8499442518a52`. The git repo is tagged `v0.1`. Compare against it (`git diff v0.1 -- mo-nebula.html`) to see what changed since the lock.

## 2. Architecture & config map of `mo-nebula.html`

Line numbers are from V.0.1 (1412 lines). They drift as the file changes, so search for the `SECTION n` banners instead of trusting the numbers.

| Section | Starts at line | Contents |
|---|---|---|
| HTML/CSS head + overlays | 1 | `<title>Mo Nebula</title>`, header comment with code map (lines 10–37), CSS for labels (60), HUD (72), card carousel (88), zoom-out button (109), modal (116); import map (136) |
| 1 — CONFIG | 176 | Everything likely to be tweaked (see knobs below) |
| 2 — SCENE SETUP | 245 | renderer, camera, lights, glow texture, star field |
| 3 — STAR | 299 | noise-displaced icosphere + atmosphere rim; section markers; `buildSectionFpoLandmark` (337), `buildSectionMarkers` (381) |
| 3b — POLYHEDRA FACTORY | 468 | procedural solids; `BUILDERS` (596), `POLYHEDRA` (640), `createPolyhedronGeometry` (641), `addEdgeHighlight` (646), `validatePolyhedron` (652) |
| 4 — NODES | 664 | `ORBIT_SAFETY` (676), `NODE_DEFS` (677), planets, link lines, `orbitReport` (862) |
| 5 — NEBULA | 779 | one branch nebula per planet + faint backdrop haze; `orbitPoint`, damped trailing lag |
| 6 — TOKEN LAYER | 908 | `?token=` handling, glow + float forward + stellated morph |
| 7 — WISP REVEAL | 939 | branch nodes, `PLATONIC_CYCLE` (944), `BRANCH_SPREAD` (949), per-nebula reveal state, pinning |
| 8 — MODALS | 1043 | one shared dialog (`openModal`, `closeModal`) |
| 9 — CARD CAROUSEL | 1068 | HTML/CSS overlay, `layoutCards`, swipe/arrows/keys |
| 10 — INPUT | 1107 | pointer events + raycasting; `pick` (1123), hover |
| 12 — VIEWS | 1183 | overview ↔ Star close-up ↔ planet lock; `PLANET_VIEW_DISTANCE` (1202), `lockPlanet` (1239) |
| 13 — STAR SECTIONS | 1274 | `sectionTargetQuat`, `updateStarRotation`, `updateSectionMarkers` (surface labels) |
| 11 — INTRO + LOOP | 1357 | fly-in to the overview, animation loop (numbered out of order in the file) |
| Debug handle | 1405 | `window.MoNebula` |

### Config knobs (Section 1 unless noted)

- `TOKENS` (184): role tokens. `microsoft` glows `n0` and `n1`, floats them forward `2.4`, and morphs `n0` → `greatStellatedDodecahedron`, `n1` → `smallStellatedDodecahedron`.
- `STAR_RADIUS = 1.7` (191), `STAR_TAP_RADIUS = 2.6` (192, invisible tap target).
- `BRANCH_NEBULA` (195): `radialOffset: 2.0`, `lagRadians: 0.45`, `lagDamping: 1.6`, `size: 9.0`.
- `INTRO_SECONDS = 5` (201). `VIEWS` (206): `overview.fit: 22.4`; `closeup.distance: 9.0`, `portraitFactor: 1.35`.
- `STAR_SECTIONS` (212): `Artist`, `Explorer`, `Team Builder`, `Wildcard`, each with `yaw`, `pitch`, `tint`; same order as `CARDS` (236).
- `FPO_SCALE = 0.2` (218), `FPO_EMBED = 0.015` (219), `SECTION_VIEW_TILT = 25` (220), `STAR_DETAIL = 6` (221, 980 faces), `SECTION_TINT = 0.92` (222), `STAR_TURN_SECONDS = 0.9` (223), `STAR_SPIN_SPEED = 0.035` (224).
- `ZOOM_SECONDS = 1.6` (226), `REVEAL_HOLD_SECONDS = 4` (227), `WISP_HIT_RADIUS = 0.32` (228). Placeholder copy: `PLACEHOLDER`, `PLACEHOLDER_LONG`.
- `NODE_DEFS` (677, Section 4): 5 category planets. Each has `id`, `label`, `poly`, `rx`/`rz` (ellipse semi-axes; equal = circular), `base`, `scale`, `speed`, `tilt`, `phase`, `color`. `scale` is 0.80 / 0.68 / 0.50 / 0.58 / 0.42. `ORBIT_SAFETY = 0.4` keeps orbit bands apart.
- `PLANET_VIEW_DISTANCE = 28` (1202, Section 12).
- Polyhedron names in `POLYHEDRA`: `tetrahedron`, `cube`, `octahedron`, `icosahedron`, `dodecahedron`, `cuboctahedron`, `icosidodecahedron`, `truncatedOctahedron`, `snubCube`, `stellaOctangula`, `smallStellatedDodecahedron`, `greatStellatedDodecahedron`, `greatDodecahedron`, `greatIcosahedron`.
- FPO landmarks: swap in your own models inside `buildSectionFpoLandmark(section)`; the comments at lines 332–336 show where.

### Debug handle

`window.MoNebula` exposes `landed`, `view` (`'overview' | 'closeup' | 'planet'`), `transitioning`, `viewDistance`, `camera`, `star`, `STAR_SECTIONS`, `activeCard`, `nodes`, `wisps`, `BRANCH_NEBULA`, `STAR_RADIUS`, `controls`, `pick`, `sectionMarkers`, `FPO_SCALE`, `orbitReport`, `lockedPlanet`, `pinnedWisp`, `POLYHEDRA`, `validatePolyhedron`, `screenOf(v)`. It is marked "safe to delete"; keep it, tests use it.

Note: some in-file comments still say "6 satellites" / "6 branch nebulae" from before the polyhedra pass. `NODE_DEFS` actually has **5** category planets, each with its own trailing branch nebula. Trust the code.

## 3. Current behaviour (V.0.1) — don't break these

- Intro fly-in (~5 s, click to skip) lands on the **zoomed-out overview**: small Star in the centre, all 5 category planets and their outer trailing nebulae in frame, cards hidden.
- **Click/tap the Star** → Star close-up with the overlapping card carousel (Artist, Explorer, Team Builder, Wildcard). The Star stops its idle spin; centering a card turns that card's Star area (with its FPO landmark and surface label) to face the viewer. Planets and nebulae keep orbiting. "← Zoom out" or Esc returns.
- **Click/tap a planet** → camera locks to and follows that planet; its branches stay pinned open until you click another planet, the Star, or empty space (or zoom out / Esc).
- **Hover/tap a branch nebula** → 3 branch nodes spring out with tiny labels, then collapse after `REVEAL_HOLD_SECONDS`. While one planet's branches are pinned, hovering another nebula still opens its branches at the same time. Tapping a branch node opens a placeholder modal.
- Each nebula orbits outside its planet (`+2.0`) and trails ~26° behind it. Orbits are a mix of circles and ellipses in separated bands, so planets never collide.
- FPO landmarks are scaled to `0.2`, planted flush on the terrain, axis pointing through the Star's centre.

## 4. Standing rules

1. **Edit `mo-nebula.html` in place.** Do NOT create versioned copies like `mo-nebula-v2.html`. At most one hidden backup, `.mo-nebula.html.bak`, made before you start editing.
2. **No human figures.** If any ever appear, they must be clothed.
3. **No redundant labeling:** don't repeat a heading inside its own value.
4. **No invented facts or stats.** Content stays placeholder unless the maintainer supplies real content.
5. **Keep the six-legged nebula crawler cat parked.** Do not build it unless the maintainer explicitly asks.
6. **Do not upload, deploy, or publish** anywhere without the maintainer explicitly asking.

## 5. Local dev & verification

```bash
# from the repository root
python3 -m http.server 8793 --bind 127.0.0.1
# open http://127.0.0.1:8793/mo-nebula.html
# and  http://127.0.0.1:8793/mo-nebula.html?token=microsoft
```

Opening the file directly (double-click, `file://`) also works.

Checklist before reporting a task done:
- [ ] Loads with **zero console errors and zero page errors**, normal and with `?token=microsoft`.
- [ ] Checked at **desktop 1280×800** and **mobile 390×844**.
- [ ] Overview shows the Star, all 5 planets and their nebulae; Star click → close-up + carousel; card cycling turns the matching Star area to face the viewer.
- [ ] Planet click → camera lock + pinned branches; hover another nebula → its branches open too; empty space / Star / other planet releases.
- [ ] `?token=microsoft`: `n0` and `n1` glow, float forward and morph to their stellated shapes.
- [ ] Non-collision check in the browser console: `MoNebula.orbitReport()` returns `allOk: true`. If you change `NODE_DEFS` orbits, sizes or scales, re-run it and report `sampledMinClearance`.
- [ ] Polyhedra sanity (if you touch shapes): `MoNebula.POLYHEDRA.forEach(t => console.log(t, MoNebula.validatePolyhedron(t)))`.
- [ ] The crawler is still absent; no new versioned HTML files were created.

## 6. Task workflow

1. Read `TASKS.md` first (board, known polish items, parked backlog).
2. Work on **one task at a time**. Make the hidden backup, then edit `mo-nebula.html` in place.
3. Verify with the checklist above.
4. Update `TASKS.md`: move the task to done with a one-line note of what changed, and add any new issues you noticed.
5. Report what changed, how you verified it, and anything left open. Don't claim a visual result you didn't check.
