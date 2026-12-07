# Ideas backlog

Ideas that are not projects yet. Capture fast, refine later. When an idea is ready to design, promote it to `projects/` (see below).

## Format

Each idea is a `###` heading with:

- **Pitch:** one line, in the original wording.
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
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Which bits: heads, ears, bodies, tails, paws, faces? How many of each to start?
  - Kid-friendly sizing: parts large enough not to be a swallowing risk, magnets fully enclosed.

### Magnetic kaiju tiles

- **Pitch:** Magnetic tiles with different kaiju bits to mix and match a custom kaiju
- **Status:** raw
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Keep bits original (spikes, tails, claws, heads) rather than recognizable film monsters, to avoid trademark issues if ever sold.
  - Could the kaiju and kitten sets connect to each other? (kitten-kaiju hybrids)

### Magnetic avatar tiles

- **Pitch:** Magnetic tiles with custom avatars that can have customizable bits and bobs
- **Status:** raw
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Avatar of a real person (family members) or generic characters? Real faces would mean per-person modeling or a parametric face base.
  - Which bits are swappable: hair, hats, glasses, outfits, accessories?

### VW ID Buzz prints

- **Pitch:** VW ID Buzz prints
- **Status:** raw
- **Notes / open questions:**
  - What form: display model, toy with rolling wheels, keychain, ornament, phone stand, storage box?
  - Scale, and source of reference geometry (own measurements, photos, existing models with a compatible license).
  - VW and ID Buzz names, logos and distinctive vehicle design are trademarks: fine for personal prints, would matter if ever sold.

### Pop culture plinko popcorn buckets

- **Pitch:** Various pop culture plinko-style popcorn buckets
- **Status:** raw
- **Notes / open questions:**
  - How does the plinko part work: a pegboard face that kernels or tokens drop through, a game on the lid, or a decorative plinko look?
  - Food safety: most printed plastics are porous and hard to clean. Consider a food-safe liner or insert bag, or keep it for wrapped snacks.
  - Size limits: a full bucket may need to print in sections and join.
  - Licensed characters and franchise trademarks are fine for personal prints, would matter if ever sold. A modular face-plate design would let the bucket body stay generic.

---

## Shared tile spec (magnetic tile series)

Open questions to settle once so the kitten, kaiju and avatar sets interoperate:

- Magnet size and grade (e.g. 6x2 mm or 8x3 mm neodymium discs), and how many per joint.
- Embedding: press-fit pocket, glue, or fully enclosed by pausing the print and dropping magnets in. Fully enclosed is safest for kids.
- Polarity convention so any bit attaches to any matching socket (e.g. bodies always present north outward, bits south).
- Tile grid or connection points: a common joint size and placement so parts from different sets mix.
- Tile thickness and print orientation.

When the first tile set is promoted, write the answers to `docs/magnetic-tile-spec.md`.

---

## Closed

_(none yet)_
