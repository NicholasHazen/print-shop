# Ideas backlog

Ideas that are not projects yet. Capture fast, refine later. When an idea is ready to design, promote it to `projects/` (see below).

## Format

Each idea is a `###` heading with:

- **Pitch:** one line, in the original wording.
- **Concepts:** optional links to concept images in `ideas/concepts/`.
- **Status:** `raw` (just captured) → `exploring` (thinking, sketching, researching) → `promoted` (now a project; link it) or `dropped` (say why in one line).
- **Notes / open questions:** whatever is worth remembering. Short bullets.

Add new ideas at the bottom of the "Open" section. Move promoted and dropped ideas to the "Closed" section so the open list stays short.

## Promoting an idea

1. `cp -r _template projects/<project-slug>` and fill in its README from the idea's notes.
2. Add a line to `INDEX.md` with status `idea` or `designing`.
3. Set the idea's status here to `promoted` with a link to `projects/<project-slug>/`, and move it to "Closed".

A related group of ideas (for example the magnetic tile sets) can share one project, or share a spec in `docs/` that each project uses.

---

## Open

### Magnetic kitten tiles

- **Pitch:** Magnetic tiles with different kitten bits to mix and match a custom kitten
- **Status:** raw
- **Concepts:** [1](ideas/concepts/kitten-tiles-1.jpg), [2](ideas/concepts/kitten-tiles-2.jpg) (the image model drew 3D figurines rather than flat tiles; useful for the look, not the form factor)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Which bits: heads, ears, bodies, tails, paws, faces? How many of each to start?
  - Kid-friendly sizing: parts large enough not to be a swallowing risk, magnets fully enclosed.

### Magnetic kaiju tiles

- **Pitch:** Magnetic tiles with different kaiju bits to mix and match a custom kaiju
- **Status:** raw
- **Concepts:** [1](ideas/concepts/kaiju-tiles-1.jpg), [2](ideas/concepts/kaiju-tiles-2.jpg) (fridge-magnet form, closest to the tile idea)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Keep bits original (spikes, tails, claws, heads) rather than recognizable film monsters, to avoid trademark issues if ever sold.
  - Could the kaiju and kitten sets connect to each other? (kitten-kaiju hybrids)

### Magnetic avatar tiles

- **Pitch:** Magnetic tiles with custom avatars that can have customizable bits and bobs
- **Status:** raw
- **Concepts:** [1](ideas/concepts/avatar-tiles-1.jpg), [2](ideas/concepts/avatar-tiles-2.jpg) (3D figurines with swappable hair, hats, glasses, tops)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Avatar of a real person (family members) or generic characters? Real faces would mean per-person modeling or a parametric face base.
  - Which bits are swappable: hair, hats, glasses, outfits, accessories?

### VW ID Buzz prints

- **Pitch:** VW ID Buzz prints
- **Status:** raw
- **Concepts:** [1](ideas/concepts/id-buzz-1.jpg), [2](ideas/concepts/id-buzz-2.jpg) (toy with lift-off roof and camper interior, phone stand, keychain)
- **Notes / open questions:**
  - What form: display model, toy with rolling wheels, keychain, ornament, phone stand, storage box?
  - Scale, and source of reference geometry (own measurements, photos, existing models with a compatible license).
  - VW and ID Buzz names, logos and distinctive vehicle design are trademarks: fine for personal prints, would matter if ever sold.

### Pop culture plinko popcorn buckets

- **Pitch:** Various pop culture plinko-style popcorn buckets
- **Status:** raw
- **Concepts:** [1](ideas/concepts/plinko-popcorn-1.jpg), [2](ideas/concepts/plinko-popcorn-2.jpg) (rocket and haunted-house themes, pegboard behind a clear window, numbered prize cups)
- **Notes / open questions:**
  - How does the plinko part work: a pegboard face that kernels or tokens drop through, a game on the lid, or a decorative plinko look?
  - Food safety: most printed plastics are porous and hard to clean. Consider a food-safe liner or insert bag, or keep it for wrapped snacks.
  - Size limits: a full bucket may need to print in sections and join.
  - Licensed characters and franchise trademarks are fine for personal prints, would matter if ever sold. A modular face-plate design would let the bucket body stay generic.

### Magnetic robot / mech tiles

- **Pitch:** Same mix-and-match magnetic tile system, with robot and mech parts (suggested by Claude)
- **Status:** raw
- **Notes / open questions:**
  - Fourth set on the shared tile spec; hard-surface parts are easier to model and print than organic ones, so a good first set to prove the magnet joint.

### Fridge marble run

- **Pitch:** Magnetic marble run modules (ramps, funnels, spinners, bells) that stick to a fridge or whiteboard and rearrange (suggested by Claude)
- **Status:** raw
- **Notes / open questions:**
  - Reuses the magnet spec and the plinko peg/drop mechanics.
  - Marble size vs. choking risk for small kids: use large marbles or wooden balls.

### Plinko candy dispenser / advent board

- **Pitch:** Standalone plinko board that drops a treat into one of several cups, for countdowns, chore rewards or party games (suggested by Claude)
- **Status:** raw
- **Notes / open questions:**
  - Lets you prove the plinko mechanism (peg spacing, token size, jams) before committing to a full bucket.

### Print-in-place articulated critters

- **Pitch:** Articulated kittens and kaiju that print in one piece with moving joints, no assembly (suggested by Claude)
- **Status:** raw
- **Notes / open questions:**
  - Could share character designs with the tile sets; a quick win while the magnet spec is unsettled.

### Mix-and-match camper van

- **Pitch:** Generic retro camper van toy with a lift-off roof and swappable interior modules (beds, kitchen, tiny furniture) (suggested by Claude)
- **Status:** raw
- **Notes / open questions:**
  - An original vehicle sidesteps the ID Buzz trademark question and reuses the interior idea from the Buzz concepts.

---

## Shared tile spec (magnetic tile series)

Open questions to settle once so the kitten, kaiju, avatar (and robot) sets interoperate:

- Magnet size and grade (e.g. 6x2 mm or 8x3 mm neodymium discs), and how many per joint.
- Embedding: press-fit pocket, glue, or fully enclosed by pausing the print and dropping magnets in. Fully enclosed is safest for kids.
- Polarity convention so any bit attaches to any matching socket (e.g. bodies always present north outward, bits south).
- Tile grid or connection points: a common joint size and placement so parts from different sets mix.
- Tile thickness and print orientation.

When the first tile set is promoted, write the answers to `docs/magnetic-tile-spec.md`.

---

## Closed

_(none yet)_
