# CLAUDE.md — Mo Nebula

Read **`AGENTS.md`** (full brief, architecture map, config knobs, rules) and **`TASKS.md`** (task board) before doing anything. This file is the short version.

## Project
Mo Nebula: An interactive Three.js portfolio sketch. One file, `mo-nebula.html`, Three.js 0.160.0 from jsDelivr, no build step. Locked baseline V.0.1 (md5 `ce3afdbaf8b8c9ee7bc8499442518a52`, git tag `v0.1`).

## Non-negotiable rules
- Edit `mo-nebula.html` **in place**. No versioned copies (`mo-nebula-v2.html` etc.); at most one hidden backup `.mo-nebula.html.bak`.
- No human figures (clothed only if any ever appear). No redundant labeling. No invented facts or stats.
- The six-legged nebula crawler cat stays **parked** unless the maintainer explicitly asks for it.
- Do not upload or deploy without an explicit ask.
- Work on one task at a time; update `TASKS.md` when done.

## Run & check
```bash
cp mo-nebula.html .mo-nebula.html.bak          # one hidden backup before editing
python3 -m http.server 8793 --bind 127.0.0.1   # http://127.0.0.1:8793/mo-nebula.html
                                               # http://127.0.0.1:8793/mo-nebula.html?token=microsoft
git diff v0.1 -- mo-nebula.html                # what changed since the locked baseline
md5 -q mo-nebula.html                          # V.0.1 = ce3afdbaf8b8c9ee7bc8499442518a52
```
Verify: desktop 1280×800 and mobile 390×844, normal and `?token=microsoft`, zero console/page errors, and `MoNebula.orbitReport().allOk === true` in the console.
