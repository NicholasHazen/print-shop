# Maker parts wall: inventory and shopping list

Goal: have the hardware on hand that most 3D-printed projects need, so a build never stalls on a missing $2 part. Scope is the next ~12 months of this repo's work (magnetic tile sets, ID Buzz interior mods, popcorn buckets, fridge marble run, print-in-place / articulated toys). Filament is out of scope. Electronics are a separate list at the bottom.

## How this list was built

Bambu's [Maker's Supply](https://us.store.bambulab.com/collections/makers-supply) store ([hardware parts](https://us.store.bambulab.com/collections/hardware-parts)) is a good map of what MakerWorld designs actually call for. Its recurring categories are:

- Machine screws M1.6 to M5 (socket, button and flat head), mostly M2, M2.5 and M3
- Self-tapping screws for plastic (BT2, BT2.6)
- Shoulder screws M2 and M3 (pivots)
- Brass heat-set inserts M2, M2.5, M3, plus 1/4"-20 camera inserts
- Hex nuts and flat washers
- Compression and torsion springs
- Round magnets
- Brass dowel pins
- Plastic deep-groove bearings and miniature thrust bearings
- Steel and plastic balls
- Rubber tires, a differential gear kit, M3 rod-end ball joints, PTFE tube
- Electronics: gear motors, switches, LEDs, small boards (separate collection)

Bambu prices look low per bag (about $1 to $3), but the packs are small. Bulk kits cost roughly 1 to 3 cents per screw against roughly 10 to 30 cents at Bambu. Buy from Bambu only when a specific MakerWorld model is designed around one of its kits and you want an exact match.

## Where to buy

| Source | Use it for | Trade-off |
|---|---|---|
| Amazon | Assortment kits in labeled cases, fast refills | Sizes and grades are sometimes overstated, especially magnets |
| AliExpress | Cheapest bulk: magnets, bearings, inserts, springs, O-rings | 1 to 3 week shipping, variable quality |
| [McMaster-Carr](https://www.mcmaster.com/products/socket-head-cap-screw-kits/) | Exact spec parts, single sizes in 25 to 100 packs, next-day | Higher price per piece, best for refilling one bin |
| Bolt Depot | US fasteners by the 25/100, cheaper than McMaster for screws | Fasteners only |
| [K&J Magnetics](https://www.kjmagnetics.com/) | Magnets with verified size and grade | About 2x generic price. Worth it for anything sold or given to kids |
| CNC Kitchen / Ruthex / [Prusa](https://www.prusa3d.com/en/product/threaded-inserts-set-standard-200-pcs/) | Heat-set inserts that actually match published hole specs | More than generic, but holes designed around them work first time |
| [VXB](https://vxb.com/products/70-piece-ball-bearings-set-pro-grade-for-3d-printe) | Bearing assortments, specific bearing sizes | Kit pricing swings with sales |

Prices below are rough US street prices as of December 2026. Lines marked ✓ were checked against a live listing. Everything else is an estimate from typical listings; expect ±30%.

## Must-have (buy first)

These cover nearly every project on the current idea list.

### Fasteners

| Item | Spec / sizes | Qty | Source | ~Price |
|---|---|---|---|---|
| Metric screw assortment, button or socket head | M2, M3, M4, M5, 304 stainless, with nuts and washers, in a labeled case | ~1,000 to 1,300 pcs | Amazon ([e.g. 1,290 pc kit ✓](https://homedepot.com/p/MYWISH-1290-Piece-M2-M3-M4-M5-Stainless-Steel-Button-Head-Hex-Socket-Screw-Kit-with-Nuts-Washers-and-Lock-Washers-SF-TZ00005/334334772)) | $18 ✓ |
| M3 socket head top-up | M3 x 6, 8, 10, 12, 16, 20 | 100 each | Bolt Depot / Amazon | $20 |
| Flat head (countersunk) assortment | M3, M4 | ~300 pcs | Amazon | $12 |
| M2.5 assortment | Socket head 4 to 12 mm, nuts | ~300 pcs | Amazon | $10 |
| Self-tapping screws for plastic | M2, M2.5, M3 pan or button head (PT / BT style) | ~500 pcs | Amazon / AliExpress | $12 |
| Nyloc nuts | M3, M4, M5 | 100 / 50 / 50 | Amazon | $8 |
| Square nuts | M3 (slot into printed pockets) | 200 | Amazon / AliExpress | $7 |
| Hex key / driver bits | 1.5, 2, 2.5, 3, 4 mm | 1 set | Anywhere | $15 |

M3 is the workhorse size for printed parts. If budget is tight, over-buy M3 and under-buy M5.

### Heat-set inserts

| Item | Spec / sizes | Qty | Source | ~Price |
|---|---|---|---|---|
| Insert set, standard length | M3 x 5.7 (100), M4 x 8.1 (50), M5 x 9.5 (50) | 200 pcs | [Prusa ✓](https://www.prusa3d.com/en/product/threaded-inserts-set-standard-200-pcs/) / CNC Kitchen / Ruthex | $30 ✓ |
| Small inserts | M2, M2.5 | 100 each | AliExpress / Amazon | $12 |
| 1/4"-20 inserts | For phone and camera mounts (ID Buzz) | 20 | Amazon | $8 |
| Insertion tip set | Matched to your soldering iron, M2 to M8 | 1 set | CNC Kitchen / [West3D](https://west3d.com/products/cnc-kitchen-installation-tips-set) | $20 to $30 |

Pick one insert brand and design holes for it. Mixing generic and CNC Kitchen-style inserts means two hole specs to track.

### Magnets

Standardize on a small number of sizes so tile and figurine pockets can share one spec (`docs/magnetic-tile-spec.md` once it exists).

| Item | Size (dia x thick) | Qty | Source | ~Price |
|---|---|---|---|---|
| Disc, N52 | 6 x 2 mm | 150 | [K&J / Total Element ✓](https://totalelement.com/products/6mm-x-2mm-neodymium-rare-earth-permanent-disc-magnets-n52-150-pack) | $23 ✓ |
| Disc, N52 | 6 x 3 mm | 100 | AliExpress / Amazon | $10 |
| Disc, N52 | 8 x 3 mm | 100 | AliExpress / Amazon | $12 |
| Disc, N52 | 10 x 3 mm | 50 | AliExpress / Amazon | $12 |
| Disc, N52 | 12 x 3 mm (fridge-strength hold) | 30 | AliExpress / Amazon | $12 |
| Steel target discs | 10 to 15 mm, thin, ferrous | 100 | Amazon | $8 |

Steel discs let one side of a joint be a cheap steel target, which halves magnet count and removes polarity mistakes. Generic listings often ship undersized or lower-grade magnets: measure a sample with calipers before you finalize pocket sizes, and keep buying the same SKU.

**Kid safety.** Swallowing two or more neodymium magnets can cause serious intestinal injury. For anything meant for children:
- Fully encapsulate magnets. Use a print pause and print over them, rather than press-fit or glue into an open pocket. Leave at least ~1 mm of plastic on every side.
- Assume any small part will be chewed. Pieces that fit through a toilet-paper tube are small parts for under-3s.
- US toys for under-14s fall under ASTM F963 magnet rules, and loose high-power magnet sets fall under CPSC rules (16 CFR 1262). These matter if anything is ever sold or gifted outside the house. Verify against the current text before selling.
- Store loose magnets in a closed bin up high, not on an open shelf.

### Bearings and balls

| Item | Spec | Qty | Source | ~Price |
|---|---|---|---|---|
| 608ZZ | 8 x 22 x 7 mm (spinners, turntables, wheels) | 20 | Amazon / AliExpress | $12 |
| Mini bearing assortment | 623, 624, 625, 685, 688 / MR series | ~50 to 70 pcs | AliExpress (cheap) or [VXB 70 pc set ✓](https://vxb.com/products/70-piece-ball-bearings-set-pro-grade-for-3d-printe) ($58 ✓) | $15 to $58 |
| Lazy susan bearing | 3" and 6" | 2 each | Amazon | $12 |
| Steel balls | 4, 6, 8 mm (detents, ball joints) | 100 each | AliExpress / Amazon | $10 |
| Glass marbles | 16 mm standard, plus some 14 mm (marble run) | 100 | Amazon / craft store | $12 |

### Springs, pins, shafts

| Item | Spec | Qty | Source | ~Price |
|---|---|---|---|---|
| Compression spring assortment | Small, ~0.3 to 0.8 mm wire | ~200 pcs | Amazon | $12 |
| Torsion spring assortment | Small, for lids and flip-ups | ~100 pcs | AliExpress / Amazon | $10 |
| Extension spring assortment | Small | ~100 pcs | Amazon | $10 |
| Steel dowel pin assortment | 2, 3, 4, 5, 6 mm dia, various lengths (hinge pins) | ~300 pcs | Amazon | $15 |
| Steel rod | 3, 5, 8 mm dia x 200 to 300 mm | 2 each | Amazon / McMaster | $15 |

### Rubber, foam, grip

| Item | Spec | Qty | Source | ~Price |
|---|---|---|---|---|
| Adhesive rubber bumpers | Clear, 8 to 12 mm dia, assorted | ~200 | Amazon | $10 |
| O-ring assortment | Nitrile, metric, in case | ~400 pcs | Amazon | $12 |
| Felt pads / sheet | Adhesive (cupholder and console liners, rattles) | 1 pack | Amazon | $8 |
| EVA foam / silicone sheet | 2 to 3 mm, adhesive-backed (anti-rattle in the Buzz) | 2 sheets | Amazon | $12 |

### Adhesives and consumables

| Item | Notes | ~Price |
|---|---|---|
| CA glue, thin and medium, plus activator | Fastest fix for PLA/PETG joints | $15 |
| 5-minute epoxy | Gap filling, magnets in non-kid parts, metal to plastic | $10 |
| Threadlocker, medium (blue) | Screws into metal that vibrate (vehicle mods) | $8 |
| VHB double-sided tape, 3M | Mounting to car trim and fridges without screws | $12 |
| Zip ties, small and medium | — | $8 |

**Must-have subtotal: about $470 to $520** (lower end with the AliExpress bearing kit, upper end with VXB and a pricier tip set).

## Nice-to-have (buy when a project calls for it, or on a sale)

| Item | Why | ~Price |
|---|---|---|
| Shoulder screws M3, M4 | Clean pivot joints for articulated toys and flip lids | $15 |
| Elastic cord, 1 to 2 mm | Strung articulated figures (kaiju, avatar figurines) | $8 |
| Chicago screws / binding posts | Removable hinges and strap mounts | $12 |
| Thumb screws and knurled nuts, M3 to M5 | Tool-free adjustments | $12 |
| Thread-forming 1/4"-20 screws and wing nuts | Camera and phone mounts | $10 |
| M3 rod-end ball joints | Linkages, steering on toy vehicles | $10 |
| E-clips / retaining rings and cotter pins | Retaining shafts | $10 |
| Threaded rod M3, M5 | Long clamps, adjustable mechanisms | $10 |
| Rubber tires / O-ring tires | Toy vehicles, marble-run lifts | $10 |
| Suction cups with hooks or threaded studs | Window and fridge mounts | $8 |
| Brass rod / tube, small diameters | Telescoping and pin hinges | $15 |
| Hook-and-loop (Velcro) tape | Removable mounts in the van | $10 |
| Taps M2 to M5 and matching drill bits | Thread printed holes when inserts don't fit | $20 |
| Deburring tool and hand reamer | Clean bearing seats and holes | $15 |

**Nice-to-have subtotal: about $165**

## Electronics (separate list)

| Item | Spec | Qty | ~Price |
|---|---|---|---|
| N20 gear motors | 3 to 6 V, a few gear ratios (marble-run lift, moving toys) | 6 | $20 |
| Micro servos | SG90 / MG90S | 6 | $15 |
| Microcontrollers | ESP32-C3 or RP2040 mini boards | 4 | $20 |
| Tactile buttons, slide switches, micro limit switches | Assortment | ~100 pcs | $10 |
| Reed switches and hall sensors | Pair with the magnets above for "magic" triggers | 10 each | $8 |
| LEDs | 5 mm assortment plus a 1 m WS2812B strip | — | $15 |
| Resistor and capacitor assortment | — | — | $12 |
| USB-C power: TP4056 charger boards, USB-C breakout boards | — | 5 each | $10 |
| Batteries and holders | AA/AAA holders with switch, CR2032 holders, small LiPo cells | Assortment | $20 |
| Buzzer and vibration motors | — | 5 each | $8 |
| Silicone wire 22 and 26 AWG, JST-PH connectors, heat shrink | — | — | $25 |

**Electronics subtotal: about $165**

## Budget summary

| Tier | ~Cost |
|---|---|
| Must-have | $470 to $520 |
| Nice-to-have | $165 |
| Electronics | $165 |
| Storage (below) | $60 to $120 |
| **Everything** | **about $860 to $970** |

To start for about $180, buy the screw kit, M3 top-up, insert set and tip, the 6 x 2 and 8 x 3 magnets, 608ZZ bearings, the spring assortment, CA glue and epoxy. That covers most of the current ideas, and the rest can wait until a project needs it.

## Storage and organization for the wall

Recommendation: a parts cabinet for small loose items, plus a pegboard for kits and tools.

1. **Small-drawer cabinet** (e.g. Akro-Mils 44 or 64 drawer, ~$40 to $60) for anything you grab one at a time: screws by size, nuts, inserts, magnets, small bearings, balls, springs. One drawer per size. Label with size and length (e.g. "M3 x 10 SHCS") on the drawer front.
2. **Pegboard or Multiboard** above it for tools, glue, tape, rod stock and kits that came in their own cases. IKEA SKÅDIS or Multiboard both work. Multiboard has the advantage of printable mounts, which is on theme for a print shop.
3. **Keep assortment kits in their cases** until a size runs low. Then decant that size into a drawer and refill from Bolt Depot or McMaster by the 100.
4. **Reorder rule**: put a small mark at the half-full level of each drawer. When a drawer drops below it, add the item to a reorder list. Workhorse sizes (M3 screws, M3 inserts, 6 and 8 mm magnets) will hit this first.
5. **Magnets** go in a lidded drawer or box, sorted by size and kept away from the rest of the hardware. They pick up stray screws and pinch fingers when they snap together.
6. **Calipers live on the wall**. Every new batch of magnets or inserts gets measured once, and the measured size goes on the label.
