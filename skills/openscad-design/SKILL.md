---
name: openscad-design
description: Design and verify parametric OpenSCAD parts for FDM 3D printing (Ender 3 V3 Plus). Use when creating or editing .scad files, adding STL build targets, checking bearing/bore fits, or verifying renders by volume and pocket geometry.
version: 1.1.0
author: calavia-org
type: skill
category: 3d-design
tags:
  - openscad
  - 3d-printing
  - fdm
  - cad
  - stl
---

# OpenSCAD Design Skill

> **Purpose**: Model parametric, printable OpenSCAD parts and verify them by render + measurement, following the `3d-design` conventions (metric mm, flat print, no supports).

## When to Use Me

- New `.scad` part or variant in `designs/`
- Editing geometry that holds a bearing, bore, or mated interface
- Adding Makefile targets / README rows for new STLs
- Checking a render: volume, pocket openings, slot widths, bounding box

## Repo Structure

Every `3d-design` repo MUST use this layout:

```
<repo-root>/
├── AGENTS.md                 # Repo-specific notes (optional but recommended)
├── README.md                 # Human-facing description + print settings
├── Makefile                  # `make all` renders all STLs; `make clean` removes them
├── .gitignore                # MUST ignore generated STL files and temp dirs
├── designs/                  # Individual .scad design files (one per model/variant)
│   ├── piece_a.scad
│   └── piece_b.scad
├── lib/                      # Shared OpenSCAD modules and helpers
│   └── common.scad
├── stl/                      # Generated STL files (never committed)
│   └── piece_a.stl
└── .opencode/                # Opencode-specific tasks & plans (if used)
    └── plans/
```

### Variations

- Simple repo (few STLs, no shared libs): `.scad` files may live at root alongside a single `Makefile`.
- Parametric variants: one `.scad` file with customizer variables, generating multiple STLs via Makefile targets.

## Hard Rules

- Metric millimeters only. Tunable params at the top of every file with `//` comments.
- `$fn >= 64` for renders; `$fn = 160` for round functional parts (bearings, bores). Never downgrade an existing `$fn = 120/160` surface to meet a global default — set explicit `$fn` per cylinder instead.
- Print flat, no supports. Parts must be manifold (`Simple: yes`, no CGAL warnings).
- Share code via `use <lib/...>` (not `include`) unless module overrides are needed.
- Never commit generated `.stl` files. STL naming: lowercase + underscores, parametric suffix appended (`axle_1kg.stl`, `triangle_8.2.stl`, `clamp_izquierda.stl`).

### `.gitignore` (required)

```gitignore
# Generated STL files
*.stl

# Temp / output dirs
stl/
dist/
.tmp/

# OS files
.DS_Store
Thumbs.db
```

## Printer Envelope

- Creality Ender 3 V3 Plus, bed 300 x 300 mm, usable ~250 x 250 mm.
- Single-piece parts must fit the usable footprint; oversized parts split with interlocking joints (`joint_tol` 0.2-0.3 mm), documented in README.

## Bearing / Bore Invariants (608ZZ + M8)

- Bearing pocket: 22.5 mm dia x 7.5 mm depth (22 mm OD + 0.5 tolerance, 7.5 leaves shield clearance).
- Pockets open at BOTH faces. Piercing rule: extend pocket cylinders 0.02 mm past each face (z=-0.02 / z=width+0.02) so chamfers never seal the opening.
- M8 rod bore: 8.2 mm (0.2 clearance). `fijo` = 8.2 tight, `libre` = 8.5 sliding.
- Weight truth: printed weight at 15-20% infill ~= CAD volume x 1.24 x ~0.30. Only removing wall material saves real weight; interior voids barely move the scale.
- Lock shafts with an **angled** M3 cone-point set screw + captured nut: bore enters the block face above the shaft center and aims at the center, so the tip presses the shaft DOWN into its seat. A horizontal centerline screw cams an open-top shaft up and out; flat metal-on-metal tips slip. Optional center-punch dimple makes the lock positive.

## Fused-Part Pattern (bore must pierce)

When fusing two bodies (e.g. clamp + triangle base), split the donor into solid/cuts modules and subtract AFTER the union — otherwise the host refills the bore:

```openscad
difference() {
    union() {
        host_solid();
        donor_solid();
        translate([DX, 0, 0]) donor_solid();
    }
    host_cuts();
    donor_cuts();
    translate([DX, 0, 0]) donor_cuts();
}
```

- Drop inter-part bolt holes in the fused region; keep each part's own hardware (clamp orejas/M3/hex, gaps).
- Avoid coplanar cut faces: extend cut prisms ~0.5 mm past the top surface.

## U-Slot Pattern (gravity drop-in)

```openscad
slot_w = diam_eje + 0.3;   // total clearance
// 1. straight slot from seat center upward, past all material, through full Z
// 2. seat cylinder d=slot_w at the seat center, through full Z (semicircular bottom)
// 3. lead-in funnel: slot_w + 4 at entry tapering to slot_w over 6 mm depth
```

## Makefile Conventions

All Makefiles MUST support at minimum `all` and `clean` targets:

```makefile
.PHONY: all clean
OPENSCAD ?= openscad
ifeq ($(shell command -v $(OPENSCAD) 2>/dev/null),)
  OPENSCAD := $(firstword $(wildcard /Applications/OpenSCAD*.app/Contents/MacOS/OpenSCAD))
endif
STL_DIR := stl
```

- Every variant gets an explicit target with `-D` overrides; auto-generate nothing by hand.
- Render commands:
  - macOS: `/Applications/OpenSCAD-2021.01.app/Contents/MacOS/OpenSCAD -o out.stl -D 'param="v"' designs/part.scad`
  - ASCII for measurement: add `--export-format asciistl`.
  - CI (ubuntu): `sudo apt-get install -y openscad && make all`.

## Git Conventions

- **Commit messages** in English unless the repo is explicitly Spanish-only:
  - `feat: add axle_200g variant`
  - `fix: adjust clamp tolerance to 0.2 mm`
  - `chore: update Makefile for parallel renders`

## README Template

Each repo SHOULD include a `README.md` with:

1. **Description** — what the model is and what it does.
2. **Print Settings** — layer height, infill, supports, orientation.
3. **Rendering** — how to generate STLs (`make all` or `./render.sh`).
4. **License** — e.g., `CC-BY-4.0`, `MIT`, or `GPL-3.0`.

## CI / Automation (Optional)

Prefer rendering STLs in CI and attaching them to releases rather than committing them (`.github/workflows/render.yml`).

## Verification (after ANY geometry edit)

1. Render: exit 0, `Simple: yes`, no CGAL warnings.
2. Bounding box via ASCII STL vertex scan — must stay in the required envelope.
3. Slot/bore widths: measure wall vertices on the relevant face, must equal nominal + clearance.
4. Bearing pockets: opening ring min radius at face planes ~= 11.25 (22.5/2), never 0 (sealed).
5. Stack-up audit for fused parts: CAD models of bolted plates often interpenetrate (e.g. 2.4 mm overlap) while physical plates meet flush — the fused file must reproduce the PHYSICAL seat height, not the CAD overlap. Compare bore-to-seat distance against the tested build and compensate with an explicit lift param.
6. Report: slot_w per variant, exit codes, bounding box, CAD volume. Flag the scale-vs-slicer caveat for weight claims.

## Language Preference

- **Code / comments**: English preferred for OpenSCAD libraries; Spanish acceptable for design-specific `.scad` files.
- **Docs (README, AGENTS.md)**: match the dominant language of the repo owner (Spanish accepted).
- **Git commits**: English recommended.

## Checklist for New Repos

- [ ] `.gitignore` ignores `*.stl`, `stl/`, `dist/`, `.DS_Store`
- [ ] `Makefile` with `all` and `clean` targets
- [ ] `README.md` with description and print settings
- [ ] No `.stl` files committed to Git
- [ ] Shared modules live under `lib/` (if applicable)
- [ ] OpenSCAD path auto-discovery works on macOS

## File Locations

- **This skill**: deployed by the `omo` role to `~/.config/opencode/skills/openscad-design/SKILL.md` (auto-loaded, priority over builtins)
- **Repo notes**: per-repo `AGENTS.md` (e.g. `spool-holder/AGENTS.md` — read before touching geometry)
- **Sources**: `designs/*.scad` — **outputs**: `stl/*.stl` (gitignored)
