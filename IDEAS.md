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
- **Concepts:** [figurine](ideas/concepts/kitten-figurine.jpg), [fridge magnet](ideas/concepts/kitten-magnet.jpg)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Form factor undecided: 3D figurines with magnetic joints, flat fridge-magnet tiles, or both.
  - Which bits: heads, ears, bodies, tails, paws, faces? How many of each to start?
  - Kid-friendly sizing: parts large enough not to be a swallowing risk, magnets fully enclosed.

### Magnetic kaiju tiles

- **Pitch:** Magnetic tiles with different kaiju bits to mix and match a custom kaiju
- **Status:** raw
- **Concepts:** [figurine](ideas/concepts/kaiju-figurine.jpg), [fridge magnet](ideas/concepts/kaiju-magnet.jpg)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Form factor undecided: 3D figurines with magnetic joints, flat fridge-magnet tiles, or both.
  - Keep bits original (spikes, tails, claws, heads) rather than recognizable film monsters, to avoid trademark issues if ever sold.
  - Could the kaiju and kitten sets connect to each other? (kitten-kaiju hybrids)

### Magnetic avatar tiles

- **Pitch:** Magnetic tiles with custom avatars that can have customizable bits and bobs
- **Status:** raw
- **Concepts:** [figurine](ideas/concepts/avatar-figurine.jpg), [fridge magnet](ideas/concepts/avatar-magnet.jpg)
- **Notes / open questions:**
  - Part of the magnetic tile series: see "Shared tile spec" below.
  - Form factor undecided: 3D figurines with magnetic joints, flat fridge-magnet tiles, or both.
  - Avatar of a real person (family members) or generic characters? Real faces would mean per-person modeling or a parametric face base.
  - Which bits are swappable: hair, hats, glasses, outfits, accessories?

### VW ID Buzz prints

- **Pitch:** VW ID Buzz prints
- **Status:** raw
- **Concepts:** [front console cupholder insert](ideas/concepts/id-buzz-front-cupholder.jpg), [rear-row accessories](ideas/concepts/id-buzz-rear-accessories.jpg)
- **Notes / open questions:**
  - Functional prints that improve or modify the vehicle, driven by owner complaints.
  - Known pain points: the front console's octagonal recess looks like a cupholder but doesn't hold drinks, so they tip over in turns; US second row has no cupholders at all (VW sells a $98 add-on); door bottle pockets are loose. Sources: [InsideEVs](https://insideevs.com/news/759897/vw-idbuzz-no-cupholder-dilemma/), [The Autopian](https://www.theautopian.com/vw-wants-to-charge-98-for-rear-cupholders/).
  - Candidates: drop-in console cupholder insert with TPU grip fins, headrest-post clip-on cupholder/tray for row 2, door-pocket bottle inserts, seatback bag hooks, phone mount, cargo organizers.
  - Needs real measurements from the vehicle (recess dimensions, headrest post spacing and diameter). Check r/IDBuzz and MakerWorld for existing designs before starting.
  - Material: PETG or ASA, not PLA, because a parked car's interior gets hot enough to warp PLA.

### Pop culture popcorn buckets

- **Pitch:** Various pop culture popco-style popcorn buckets (originally written as "plinko-style"): stylized forms of pop culture and cult classic movies
- **Status:** raw
- **Concepts:** character: [alien and mummy, flip-top head](ideas/concepts/popcorn-figurine-fliptop.jpg); scene: [drive-in theater](ideas/concepts/popcorn-drive-in.jpg), [cabin in the woods](ideas/concepts/popcorn-cabin.jpg); iconic object: [VHS tape and CRT TV](ideas/concepts/popcorn-vhs-tv.jpg)
- **Notes / open questions:**
  - Full bucket size, roughly 25 cm tall (concepts show a 16 oz soda cup for scale).
  - Character buckets: only the top of the head opens, as a hinged lid.
  - Not just characters: also scenes (drive-in, horror cabin) and iconic objects/themes (VHS tape, CRT TV). Which movies and references to do is open; concepts use generic placeholders.
  - 25 cm is at or past the limit of a typical 256 mm bed, so plan to print in sections (base, body, lid) and join, which also helps with multicolor.
  - Hinge: print-in-place hinge vs. pin hinge vs. magnetic lift-off lid.
  - Food safety: most printed plastics are porous and hard to clean. Consider a food-safe liner or insert bag, or keep it for wrapped snacks.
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

### Pull-to-open door handle

- **Pitch:** A door handle you pull on to open
- **Status:** raw
- **Concepts:** [character pull handles](ideas/concepts/door-pull-character-handles.jpg), [pull-cord doorknob converter](ideas/concepts/door-pull-knob-converter.jpg)
- **Notes / open questions:**
  - Waiting on Nick: which door (cabinet/drawer, closet or room door, ID Buzz, toy door), decorative swap vs. a mechanism where pulling does the opening, and who pulls (kids, adults, pet).
  - Direction A, character pulls: bolt-on cabinet/closet handles (monster arm reaching out of the door, kaiju tail, cat tail). Two screws at standard centers (96 or 128 mm) so they replace existing hardware. Easy build; strength depends on print orientation (print so layers run along the bar, not across it), and PETG or ASA over PLA for daily use.
  - Direction B, pull-cord knob converter: two-piece clamp sleeve on a round doorknob with a cord drum; one pull on a fun pull-toy turns the knob, then the same pull swings the door open. Hard parts: grip on smooth brass (TPU liner), enough drum radius for the torque a latch needs, and a return spring so the cord rewinds.
  - Lever-handle doors would need a different converter (a cord on the lever end is simpler than a drum).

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
