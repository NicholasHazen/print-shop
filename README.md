# Print Shop

Experimental functional toys, doodads, and decorations, mostly made on a 3D printer.
Every project lives in its own folder, and every design attempt lives in a numbered iteration folder so nothing gets overwritten and you can always see how a design evolved.

## Layout

```
print-shop/
├── README.md            # this file
├── INDEX.md             # one-line-per-project status board
├── IDEAS.md             # ideas backlog, not projects yet
├── _template/           # copy this to start a new project
├── projects/
│   └── <project-slug>/
│       ├── README.md    # concept, status, decisions, open questions
│       ├── v01/
│       │   ├── NOTES.md     # what changed, print results, what to try next
│       │   ├── cad/         # source: .scad, .FCStd, .f3d, .step, .blend
│       │   ├── exports/     # printable: .stl, .3mf, .obj
│       │   ├── slicer/      # slicer project/profile: .3mf project, .ini, .json
│       │   └── photos/      # test prints, failures, finished pieces
│       └── v02/ ...
└── docs/                # shared notes: printer settings, filament, techniques
```

## Workflow

0. **New idea:** add it to `IDEAS.md`. Promote it to a project when it is ready to design.
1. **New project:** `cp -r _template projects/<project-slug>` (lowercase, hyphens: `fidget-gear-cube`). Fill in its README and add a line to `INDEX.md`.
2. **New iteration:** copy the latest `vNN` folder to `vNN+1`, then change it. Old iterations are never edited after they are printed; they are the record.
3. **After a print:** log the result in that iteration's `NOTES.md` (printer, material, settings, time, outcome, photos).
4. **Commit** with the project and iteration in the message, e.g. `fidget-gear-cube v03: looser tolerance on gears`.

## Status values

`idea` → `designing` → `prototyping` → `done` (or `parked` / `abandoned`). Kept in each project README and in `INDEX.md`.

## Large files

Meshes, CAD binaries, slicer project files, and photos are stored with **Git LFS** (see `.gitattributes`). Run `git lfs install` once on each machine before cloning or committing. G-code is ignored; regenerate it from the slicer project.
