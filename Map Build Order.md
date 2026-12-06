# Map Build Order

> **Campaign status:** Death House (Arc A) is complete. The party emerges into the Svalich Woods and play resumes at [[Arc B - Welcome to Barovia#B1. Old Svalich Road|Arc B — Welcome to Barovia]].
>
> **Purpose:** Build the battlemaps and location maps needed for Foundry VTT in the order the campaign needs them, using Dungeondraft + Forgotten Adventures.
>
> **Rule of thumb:** Build the map for the *next* location before the session. Build hub locations once and reuse them across arcs. Don't build every room — only places where positioning, exploration, or atmosphere matters.

**Campaign structure:** [[Chapter 3 - Running the Game/Adventure Summary|Adventure Summary]] · [[Act I - Into the Mists/Act I Summary|Act I]] · [[Act II - The Shadowed Town/Act II Summary|Act II]] · [[Act III - The Broken Land/Act III Summary|Act III]] · [[Act IV - Secrets of the Ancient/Act IV Summary|Act IV]] · Act V runs through [[Arc U - Dreams of Dawn]].

*The canvas sizes below are starting suggestions, not canon. Use the original module map (or the DM Andy map already in `images/`) as your scale reference where one exists.*

## How to use this checklist

- Work top to bottom. Each numbered item is a map or a multi-floor map pack.
- Nested checkboxes are floors, variants, or sub-scenes of the same location.
- **P1** = blocking, build before the next session or two.
- **P2** = needed within the current act.
- **P3** = later, optional, or fine to run with a generic map.
- ♻️ = existing reference map in `images/`; rebuild it yourself.
- Links go to the scene description. Read the linked section before sketching.
- Tick an item only when the map is built **and** imported/tested in Foundry.

### Priority key

| Tag | Meaning |
| --- | --- |
| **P1** | Blocking — build before next session |
| **P2** | Current act — build within 2–3 sessions |
| **P3** | Later / optional / generic map is enough |
| **P1/P2** | Build the core scene now; finish variants/floors as needed |
| **P2/P3** | Useful this act; can slip if time is short |
| ♻️ | Existing reference map in `images/` — rebuild it yourself |

### Per-map workflow

- [ ] Read the linked area description; note exits, windows, elevation, and cover.
- [ ] Sketch the footprint at 5 ft/square (10 ft/square for Argynvostholt and Castle Ravenloft — check the guide's notes).
- [ ] Block out walls, floors, doors, stairs, and terrain.
- [ ] Detail with FA assets. Keep the Barovian palette cold, damp, and desaturated.
- [ ] Add walls, doors, windows, and light sources in Dungeondraft.
- [ ] Export WebP with no baked grid; import to Foundry, set the grid, test walls and lights.
- [ ] Keep the `.dungeondraft_map` source file beside the export.

## Existing map references in `images/` — all to be rebuilt

These are **not** skipped. Each existing map or schematic is a reference for the rebuild task at the listed number below. The checkboxes live in the build order, so you only tick each map once.

| Reference asset | Scene | Rebuild at |
| --- | --- | --- |
| `Death House Dungeon Map.png`, `Ghoulish Encounter Map.png` | [[Arc A - Escape From Death House#A2. Death House|Arc A]] | #00 |
| `Eastern-Barricades.jpg` | [[Arc B - Welcome to Barovia#B5f. The Eastern Barricade|B5f]] | #01 |
| `Town-Square_4k_NoGrid_30x20_136PPI_Gloom_Fog.jpg` | [[Arc B - Welcome to Barovia#B5g. The Western Barricade|B5g]] | #01 |
| `wolf_ravine.jpg` | [[Arc C - Into the Valley#C7a. The Ravine|C7a]] | #11 |
| `Ancient Oak.jpg` | Unreferenced Svalich Woods / Van Richten's cache scene | #11 (optional) |
| `Lake-Zarovich_Izek-Encounter_4k_NoGrid_40x30_102PPI_Gloom_Fog.jpg` | [[Arc F - Lady Wachter's Wish#F4c. Ambushing Izek|F4c]] | #25 |
| `Nightmare Map.png` (schematic) | [[Arc O - Dinner with the Devil#O8. Varushka’s Nightmare|O8]] | #43 |
| `Yester Hill Layout (Presentation) (1).png` (schematic) | [[Arc J - The Stolen Gem#J5. Yester Hill|J5]] | #36 |
| `Bodak_Lair_4k_NoGrid_60x40_68PPI_Gloom.png`, `Bodak_Lair_Labeled.jpg` | [[Arc R - Trials of the Mountain#R4j. The Bodaks’ Lair|R4j]] | #46 |
| `Frozen-Vault.png` | [[Arc R - Trials of the Mountain#R4k. The Ice Caves|R4k]] | #47 |
| `The-Cave-of-Daggers.png` | [[Arc R - Trials of the Mountain#R4k. The Ice Caves|R4k]] | #47 |
| `The Frozen Lake.png` (schematic) | [[Arc R - Trials of the Mountain#R4k. The Ice Caves|R4k]] | #47 |
| `The-Twin-Falls_4k_NoGrid_40x50_82PPI_Frozen_Snow.jpg` | [[Arc R - Trials of the Mountain#R5a. The Twin Falls|R5a]] | #48 |
| `The_Shrine_of_the_Rozana.jpg` | [[Arc R - Trials of the Mountain#R5f. The Shrine of the Rozana|R5f]] | #48 |
| `Berez_Dungeon.png` (area-flow schematic) | [[Arc T - The Three Fanes#T3g. Manor Cellar|T3g]] | #33 |

> `Marina's Monument.png`, `Heinrichs_Map.png`, `Tower Door.png`, and the Khazan notes are art/handouts rather than battlemaps, so they are not listed as map builds.

## Next session: minimum viable map set

If you only build five locations before resuming:

1. [ ] Village of Barovia overview — **#01**
2. [ ] Blood of the Vine Tavern — **#02**
3. [ ] Burgomaster's Mansion — **#03**
4. [ ] Barovian Church + undercroft — **#04**
5. [ ] River Ivlis Crossroads — **#09**

Then build Tser Pool (**#10**) and the Blue Water Inn (**#16**) before the party leaves the village.

---

# Phase 1 — Act I remainder: Village of Barovia & the road to Vallaki

*Sessions 1–3 after Death House. Build in this order.*

## 00. Death House — rebuild for archive
**P3** · Battlemaps (2) · rebuild from existing assets

Already played, so this isn't needed for the next session. Rebuild it if you want a consistent Forgotten Adventures version for the archive, replays, or later vision scenes.

- [ ] Death House dungeon level — ♻️ rebuild from `Death House Dungeon Map.png`. [[Arc A - Escape From Death House#A2. Death House|A2]]
- [ ] Ghoulish encounter / dungeon fight — ♻️ rebuild from `Ghoulish Encounter Map.png`. [[Arc A - Escape From Death House#A2g. The Dungeon|A2g]]

## 01. Village of Barovia — town overview
**P1** · Regional/handout · ~40×30

A player-facing map of the village inside the trench and barricades: main road, town square with Ismark the Great's statue, burgomaster's mansion, church, mercantile, and Mad Mary's townhouse. Use it as the hub handout; grid it only if you expect street combat.

- [ ] Base map: trench, stakes, eastern/western barricades, rooftops, tents in the square.
- [ ] Player version (no secret labels) + DM version (labels for mansion, church, mercantile, knoll).
- [ ] Optional: burning/damaged variant for after the siege.
- [ ] **Eastern Barricade** — ♻️ rebuild the siege map from `Eastern-Barricades.jpg` (DM Andy). [[Arc B - Welcome to Barovia#B5f. The Eastern Barricade|B5f]]
- [ ] **Town Square** — ♻️ rebuild the square map from `Town-Square_4k_NoGrid_30x20_136PPI_Gloom_Fog.jpg` (DM Andy). [[Arc B - Welcome to Barovia#B5g. The Western Barricade|B5g]]

**Read:** [[Arc B - Welcome to Barovia#B5. The Village of Barovia|B5]] · [[Arc B - Welcome to Barovia#B5a. The Barricade|B5a]] · [[Arc B - Welcome to Barovia#B5b. The Town Square|B5b]]

## 02. Blood of the Vine Tavern — ground floor
**P1** · Building interior · ~25×20

Taproom, bar, tables, stairs, kitchen door. The Bildrath/Mary argument happens here; no tactical combat is expected, but a floor plan helps positioning and atmosphere.

- [ ] Ground floor only; upper floor can be a simple landing if needed.
- [ ] Add the square/statue visible through the front door if using a cutaway.

**Read:** [[Arc B - Welcome to Barovia#B5c. The Blood of the Vine Tavern|B5c]]

## 03. Burgomaster's Mansion (Barovia)
**P1** · Building, 2 floors + grounds · ~30×25 per floor

The party retrieves fire bottles, disperses Alenka's mob, has lunch with Kolyan, and later finds Kolyan's body. Reused for Ismark/Ireena scenes.

- [ ] Ground floor: parlor, dining room, kitchen, front hall, guest rooms.
- [ ] Upper floor: bedrooms, guest room with the Van Richten excerpt, Ireena's room.
- [ ] Grounds: front steps, mob space, garden/stable if visible.
- [ ] Variant: bloodstained parlor after Strahd's visit.

**Read:** [[Arc B - Welcome to Barovia#B5d. The Burgomaster’s Mansion|B5d]] · [[Arc B - Welcome to Barovia#B5h. Return to the Mansion|B5h]]

## 04. The Barovian Church + undercroft
**P1** · Building + dungeon level · ~30×40 chapel; ~20×20 undercroft

The church is damaged, the chapel has a broken window, and the undercroft is Doru's prison. This is a key roleplay/combat location.

- [ ] Ground floor: hall, four side chambers, chapel, altar, broken window, pews.
- [ ] Undercroft: cramped stone crypt, crossbeams/ceiling for Doru's spider climb, trapdoor/steps.
- [ ] Variant: pre/post burial, with Kolyan's coffin.

**Read:** [[Arc B - Welcome to Barovia#B5i. The Barovian Church|B5i]] · [[Arc B - Welcome to Barovia#Descent to the Undercroft|Undercroft]]

## 05. Barovian cemetery
**P3** · Outdoor · ~25×20

Kolyan's burial; two bat swarms watch from the eaves. A small, atmospheric map is enough.

- [ ] Gravestones, mausoleums, church wall, open grave, shovels.

**Read:** [[Arc B - Welcome to Barovia#The Burial|The Burial]]

## 06. Bildrath's Mercantile
**P3** · Building interior · ~15×15

Optional shopping scene; a simple shop interior with counter, shelves, and Parriwimple's room.

**Read:** [[Arc B - Welcome to Barovia#B5e. Bildrath’s Mercantile|B5e]]

## 07. Lugdana's Knoll
**P3** · Outdoor/scenic · ~25×25

Ireena digs up her mother's chest beneath a lonely tree. No combat; a scenic map or handout is enough.

**Read:** [[Arc B - Welcome to Barovia#B5j. Lugdana's Knoll|B5j]]

## 08. Mad Mary's Townhouse
**P3** · Building, 2 floors · ~15×20

Optional; only if the players investigate Gertruda's home. Two small floors.

**Read:** [[Arc B - Welcome to Barovia#B5k. Mad Mary’s Townhouse|B5k]]

## 09. River Ivlis Crossroads + gallows
**P1/P2** · Outdoor encounter · ~30×30

Strahd's carriage arrives here; the Hanged One appears after he leaves. Needs the crossroads, cliff, tree line, and gallows.

- [ ] Day/gloom version for Strahd's arrival.
- [ ] Night/gallows variant for the Hanged One.

**Read:** [[Arc C - Into the Valley#C2. River Ivlis Crossroads|C2]] · [[Arc C - Into the Valley#C2e. Departing the Crossroads|C2e]]

## 10. Tser Pool encampment
**P1/P2** · Outdoor hub · ~40×30

Vistani wagons, central fire, Madam Eva's tent, the pool/waterfall, and the path to the crossroads. Needed for the Tarokka reading and the night at camp.

- [ ] Camp overview: wagons in a ring, fire, tents, pickets.
- [ ] Madam Eva's tent interior: table, cards, candles, chests.
- [ ] Optional: night variant with the March of the Dead / dancing fire.

**Read:** [[Arc C - Into the Valley#C4. Tser Pool|C4]] · [[Arc C - Into the Valley#C4b. Madam Eva's Tent|C4b]] · [[Arc C - Into the Valley#C4f. The Tarokka Reading|C4f]]

## 11. Svalich Woods travel set
**P2** · Modular outdoor · several 30×30 tiles

The road from Barovia to Vallaki has several encounters. Build a reusable set rather than one map per mile.

- [ ] Forest road tile (mud, trees, fog, river edge).
- [ ] Van Richten's cache clearing: ancient oak, hollow roots, five zombies. [[Arc C - Into the Valley#C1b. Van Richten’s Cache|C1b]]
- [ ] **Wolf ravine** — ♻️ rebuild from `wolf_ravine.jpg`. [[Arc C - Into the Valley#C7a. The Ravine|C7a]]
- [ ] **Ancient Oak clearing** (optional) — ♻️ rebuild from `Ancient Oak.jpg` (DM Andy; unreferenced in the guide, but it fits the cache clearing or another Svalich Woods encounter). [[Arc C - Into the Valley#C1b. Van Richten’s Cache|C1b]]
- [ ] Strix ambush road: open road, wounded raven, tree canopy. [[Arc C - Into the Valley#C3. The Strix|C3]]
- [ ] Werewolf clearing: circular treeline, thickets, boulders, ridges. [[Arc C - Into the Valley#C11. The Werewolves' Hunt|C11]]
- [ ] Lake Zarovich shoreline detour. [[Arc C - Into the Valley#C10. The Deep Woods|C10]]

## 12. The Watchtower
**P3** · Building, 3 floors · ~20×20 per floor

Ruined Order of the Silver Dragon watchtower; two graves and a wolf corpse outside. Optional exploration.

- [ ] Ground floor, upper floors, battlements.
- [ ] Exterior with graves and cliff edge.

**Read:** [[Arc C - Into the Valley#C6. The Watchtower|C6]]

## 13. Tser Falls bridge
**P3** · Outdoor encounter · ~30×20

The revenant stands at the midpoint of the bridge. A dramatic vertical map with the falls below.

**Read:** [[Arc C - Into the Valley#C7b. Tser Falls|C7b]]

## 14. Crossroads of Ravenloft
**P3** · Outdoor · ~30×30

The black carriage's road, the cobblestone spur to the castle, and the western gates. Optional travel scene.

**Read:** [[Arc C - Into the Valley#C8. Crossroads of Ravenloft|C8]]

## 15. Vallaki gates + refugee camp
**P2** · Outdoor · ~30×20

The Morning Gate, palisade, guard post, refugee tents. Reused for later gate scenes and the Act V siege.

- [ ] Gate/palisade, toll area, guard positions.
- [ ] Refugee camp tents, cookfires, mud.

**Read:** [[Arc C - Into the Valley#C12a. The Vallakian Gates|C12a]]

## 16. The Blue Water Inn
**P1/P2** · Building, 3 floors + stable · ~30×25 per floor

The party's Vallaki hub. Taproom, kitchen, guest rooms, Rictavio's suite, ravens' loft, stable, and secret stairs/hall. Reused constantly through Acts II–IV.

- [ ] Ground floor: taproom, bar, kitchen, front door, stairs.
- [ ] Upper floor: guest rooms, Rictavio's suite, Martikov family rooms.
- [ ] Attic/ravens' loft and stable.
- [ ] Secret stairs/hall (DM layer).
- [ ] Variant: ransacked by Izek ([[Arc G - The Strazni Siblings#G1. The Blue Water Inn|G1]]).

**Read:** [[Arc C - Into the Valley#C12b. The Blue Water Inn|C12b]] · [[Arc G - The Strazni Siblings#G1. The Blue Water Inn|G1]]

---

# Phase 2 — Act II: The Shadowed Town

*Sessions 4–8. Vallaki is a hub; build the reusable buildings first, then the arc-specific dungeons.*

## 17. Vallaki town overview + street tiles
**P1/P2** · Regional + modular streets · ~40×30 overview; ~20×20 tiles

A player handout of Vallaki's walls, gates, town square, church, Blue Water Inn, Wachterhaus, Vallakovich mansion, stockyard, and Vistani camp. Plus two or three street tiles for chases and ambushes.

- [ ] Overview handout with and without labels.
- [ ] Street tile: market/town square edge.
- [ ] Street tile: narrow residential alley.
- [ ] Street tile: gate/wall approach.

**Read:** [[Arc C - Into the Valley#C12. The Town of Vallaki|C12]] · [[Arc F - Lady Wachter's Wish#F4b. Trailing Izek|F4b]]

## 18. St. Andral's Church
**P1** · Building + crypt · ~30×40; crypt ~20×20

The bones investigation, Volenta's trap, and the Feast attack. This is the Vallaki church, not the village church in Barovia.

- [ ] Chapel: pews, altar, six windows (one broken), doors to hall/office.
- [ ] Hall and side chambers; Father Lucian's office/Yeska's room.
- [ ] Crypt beneath the altar: stone slab, empty depression, cramped entry.
- [ ] Variant: Feast night with candles, congregation, and Volenta's assault.

**Read:** [[Arc D - St. Andral's Feast#D1. St. Andral's Church|D1]] · [[Arc D - St. Andral's Feast#D1c. The Scene of the Crime|D1c]]

## 19. Milivoj's house
**P3** · Building interior · ~20×15

Cramped, impoverished home with nine children. Only needed if the party confronts Milivoj at home.

**Read:** [[Arc D - St. Andral's Feast#D2. Milivoj’s House|D2]]

## 20. Arasek Stockyard
**P2** · Outdoor · ~30×30

Wagons, stalls, the coffin shop at the south end, and Rictavio's wagon. Used for the Arabelle reveal and the Rictavio/Arrigal confrontation.

- [ ] Yard, stalls, wagons, gate, coffin shop exterior.
- [ ] Rictavio's wagon exterior/interior (small; can be a separate 10×15 scene).

**Read:** [[Arc D - St. Andral's Feast#D3. Arasek Stockyard|D3]] · [[Arc E - The Missing Vistana#E8c. Rictavio’s Wagon|E8c]]

## 21. Coffin Maker's Shop
**P1** · Building, 2 floors · ~20×25 per floor

Henrik's workshop, kitchen, bedroom, and the vampire nest. Tight interior fight with Volenta; stairs and ceiling matter.

- [ ] Ground floor: workshop, coffins, kitchen, barred doors/windows.
- [ ] Upper floor: Henrik's bedroom, secret compartment, vampire nest with three dirt-filled coffins and pentagram.
- [ ] DM layer: secret compartment, poison needle, noisemaker wire.

**Read:** [[Arc D - St. Andral's Feast#D4. Coffin Maker's Shop|D4]] · [[Arc D - St. Andral's Feast#D4c. Volenta's Trap|D4c]]

## 22. Blinsky Toys
**P3** · Building interior · ~15×15

Toy shop with shelves, workbench, creepy dolls, and Piccolo's perch. Optional social scene.

**Read:** [[Arc E - The Missing Vistana#E1. Blinsky Toys|E1]]

## 23. Vistani camp + dusk elf hovels
**P2** · Outdoor hub · ~40×30

Wagon ring, central tent, Luvash's wagon, horses, dusk elf hovels at the base of the hill, and Kasimir's hovel. Reused in Act IV.

- [ ] Camp overview: hill, wagon ring, tents, pickets, path to Vallaki.
- [ ] Kasimir's hovel interior (vestibule + main room).
- [ ] Optional: dusk elf hovels exterior cluster.

**Read:** [[Arc E - The Missing Vistana#E2. Vistani Camp|E2]] · [[Arc E - The Missing Vistana#E2c. Kasimir’s Hovel|E2c]]

## 24. Vallakovich Mansion (Burgomaster's Mansion)
**P1** · Building, 3 floors + attic · ~40×35 per floor

The Baron's mansion: library, Victor's workroom, Izek's bedroom, locked closet, and the attic with the spirit mirror. Reused for Arc E (library), Arc G (Izek rescue), and Arc H (Victor/Stella).

- [ ] Ground floor: foyer, den, dining room, kitchen, servants' quarters, library, locked closet.
- [ ] Second floor: bedrooms, Izek's room, Baron/Baroness suite, guest rooms.
- [ ] Attic: Victor's workroom, spirit mirror, clutter, trapdoor.
- [ ] Variant: fire/damage after Izek's rampage; festival preparations.

**Read:** [[Arc E - The Missing Vistana#E3. Burgomaster’s Mansion|E3]] · [[Arc G - The Strazni Siblings#G4. The Rescue|G4]] · [[Arc H - The Lost Soul#H2. Burgomaster’s Mansion|H2]]

## 25. Lake Zarovich shore
**P3** · Outdoor · ~40×30

Arabelle's lakeside area, Izek's ambush, and later the Whispering Wall. Build a reusable shore with reeds, water, rocks, and a jetty.

- [ ] **Izek ambush shoreline** — ♻️ rebuild from `Lake-Zarovich_Izek-Encounter_4k_NoGrid_40x30_102PPI_Gloom_Fog.jpg` (DM Andy). [[Arc F - Lady Wachter's Wish#F4c. Ambushing Izek|F4c]]
- [ ] Generic lake-shore tile for Arabelle's lakeside scene and later Act V variants.

**Read:** [[Arc E - The Missing Vistana#E4. Lake Zarovich|E4]] · [[Arc F - Lady Wachter's Wish#F4c. Ambushing Izek|F4c]]

## 26. Luna River bridge + crossroads
**P2** · Outdoor encounter · ~30×30

The twig blight/scarecrow ambush at the signpost. Reused for travel scenes.

- [ ] Bridge over the Luna River (handkerchief clue).
- [ ] Crossroads with dead saplings, scarecrows, and the snapped signpost.

**Read:** [[Arc E - The Missing Vistana#E5. The Svalich Road|E5]] · [[Arc E - The Missing Vistana#E5b. Luna River Crossroads|E5b]]

## 27. Khazan's Tower (Van Richten's Tower) + Ezmerelda's wagon
**P2** · Building, 4 floors + roof · ~20×20 per floor

The tower door puzzle, scaffolding, gargoyles, and four interior floors. The wagon can be a small separate scene.

- [ ] Exterior: tower, lake shore, scaffolding, causeway, wagon.
- [ ] Ground floor: entry, stairs, furnishings.
- [ ] Second/third/fourth floors; rotted crib, armor, burned notes.
- [ ] Roof: four gargoyle statues; scaffolding access.
- [ ] Ezmerelda's wagon interior (traps, false bottom, chicken cage).

**Read:** [[Arc E - The Missing Vistana#E6. Lake Baratok|E6]] · [[Arc E - The Missing Vistana#E6b. The Tower|E6b]] · [[Arc E - The Missing Vistana#E6a. Ezmerelda’s Wagon|E6a]]

## 28. Wachterhaus
**P1** · Building, 3 floors + cellar · ~35×30 per floor

Lady Wachter's manor: parlor, dining room, kitchen, den, upstairs hall, Stella's room, master bedroom, storage, and cellar. The dinner and the Stella ritual both happen here.

- [ ] Ground floor: vestibule, staircase, parlor, dining room, kitchen, den, servants' quarters.
- [ ] Upper floor: upstairs hall, Stella's room, Karl/Nikolai rooms, master bedroom, storage.
- [ ] Cellar: empty (skeletons removed), ritual space if used.
- [ ] Variant: binding circle / ritual setup for Arc H.

**Read:** [[Arc F - Lady Wachter's Wish#F2. Wachterhaus|F2]] · [[Arc H - The Lost Soul#H5. Wachterhaus|H5]]

## 29. Vallaki town square — Festival of the Blazing Sun
**P2/P3** · Outdoor variant · existing base map

Use the existing DM Andy town square map; add the wicker sun, crowd, stalls, and the Baron's platform.

- [ ] Festival variant with the wicker sun and crowd.
- [ ] Variant: burning/aftermath if Izek's plan succeeds.

**Read:** [[Arc B - Welcome to Barovia#B5g. The Western Barricade|B5g]] · [[Act II - The Shadowed Town/Act II Summary#Timeline|Act II timeline]]

## 30. Old Bonegrinder
**P1** · Building, 3 floors + attic + hilltop · ~20×20 per floor; hilltop ~40×40

The windmill: ground-floor kitchen, bone mill, bedroom/prisoners, domed attic, plus the hilltop and megaliths. The hag fight spills outdoors.

- [ ] Exterior/hilltop: windmill, slope, megaliths, toads/frogs, binding-circle space.
- [ ] Ground floor: kitchen, oven, table, cauldron, trunk, door.
- [ ] Bone mill floor: millstone, gears, secret compartment, bones.
- [ ] Bedroom/attic: children's cages, beds, hags' quarters, domed roof.
- [ ] Variant: ruined/burned windmill if the party destroys it.

**Read:** [[Arc H - The Lost Soul#H7. Old Bonegrinder|H7]] · [[Arc H - The Lost Soul#H7a. Raiding the Windmill|H7a]] · [[Arc H - The Lost Soul#H7b. Claiming the Heartstone|H7b]]

## 31. Ethereal Plane ritual space
**P3** · Optional overlay · ~20×20

Victor's *etherealness* ritual and the fight with the Gallows Speaker. Can be theatre of mind, or a grey, misty overlay on the Wachterhaus/mansion map.

- [ ] Optional ethereal overlay tile (grey fog, ghostly furniture).

**Read:** [[Arc H - The Lost Soul#H8. The Ritual|H8]] · [[Arc H - The Lost Soul#H8b. The Restoration Ritual|H8b]]

## 32. Krezk gates + village + blessed pool
**P2** · Outdoor hub · ~30×20 gate; ~40×30 village; ~20×20 pool

The walled village, gatehouse, main street, Krezkov cottage exterior, and the blessed pool with wolfsbane.

- [ ] Gatehouse and wall approach.
- [ ] Village street/overview with cottages, chapel, abbey road.
- [ ] Blessed pool and shrine, snow, wolfsbane flowers.

**Read:** [[Arc I - The Walls of Krezk#I2. The Gates of Krezk|I2]] · [[Arc I - The Walls of Krezk#I6. The Village of Krezk|I6]] · [[Arc I - The Walls of Krezk#I6a. The Blessed Pool|I6a]]

## 33. Berez ruins
**P1/P2** · Outdoor + buildings · ~50×40 overview; hut ~20×20; manor ~30×25

The swamp village, Baba Lysaga's stump-hut, goat pen, Ulrich Manor, churchyard, Marina's Monument, and the Swamp Fane megaliths. Reused heavily in Act IV.

- [ ] Overview: marsh paths, cottages, river, fog, scarecrows, megaliths.
- [ ] Baba Lysaga's hut interior: crib, tub, cabinet, cages, goat pen.
- [ ] Ulrich Manor exterior/interior shell.
- [ ] Churchyard and Marina's Monument.
- [ ] Swamp Fane stone circle (reuse for T3m).
- [ ] **Manor cellar/dungeon** — ♻️ rebuild using the `Berez_Dungeon.png` area-flow schematic for the connections between T3a–T3m; it shows the layout of Berez's scenes, not the cellar's room geometry. [[Arc T - The Three Fanes#T3g. Manor Cellar|T3g]]

**Read:** [[Arc I - The Walls of Krezk#I4. The Ruins of Berez|I4]] · [[Arc I - The Walls of Krezk#I4b. Baba Lysaga’s Hut|I4b]] · [[Arc T - The Three Fanes#T3. The Witch of Berez|T3]]

## 34. Abbey of St. Markovia — exterior
**P3** · Outdoor · ~40×40

The winding road, north gate, courtyard, tethering posts, and the abbey facade. Interior comes in Phase 3.

**Read:** [[Arc I - The Walls of Krezk#I6b. The Abbey of St. Markovia|I6b]] · [[Arc K - The Fallen Abbey#K2a. Entering the Abbey|K2a]]

---

# Phase 3 — Act III: The Broken Land

*Sessions 9–14. Big set-piece maps; build the winery and Yester Hill first.*

## 35. Wizard of Wines — exterior, cellar, first floor, second floor
**P1** · Building, 3 levels + vineyard · ~40×30 per floor; vineyard ~50×40

The winery siege: vineyard, loading dock, fermentation vats, printing press, loading winch, cellar, and the Martikovs' hidden tunnel.

- [ ] Exterior/vineyard: rows, loading dock, doors, strix patrol space.
- [ ] Cellar: wine racks, brick wall, razorvine, secret door, brown mold tunnel.
- [ ] First floor: fermentation vats, catwalk/balcony, cages, loading dock, barrel storage.
- [ ] Second floor: printing press, loading winch, young Gulthias Tree, rafters.
- [ ] Martikovs' refuge cavern + tunnel (separate small map).

**Read:** [[Arc J - The Stolen Gem#J3. The Wizard of Wines|J3]] · [[Arc J - The Stolen Gem#J3a. The Martikovs’ Refuge|J3a]] · [[Arc J - The Stolen Gem#J3d. The First Floor|J3d]] · [[Arc J - The Stolen Gem#J3e. The Second Floor|J3e]]

## 36. Yester Hill
**P1** · Outdoor set-piece · ~50×50

The great ritual circle, standing stones, wall of roots/mist, Gulthias Tree, Whispering Wall, and Kavan's cairn. One large map with DM layers for the ritual and the tree.

- [ ] Hilltop overview: circle, stones, druids' circle, paths — ♻️ use `Yester Hill Layout (Presentation) (1).png` for the ring positions (Druids' Circle, Shroud of Mist, Wall of Roots, Ludmilla, Svarog/statue).
- [ ] Wall of roots/mist barricade (DM layer or separate tile).
- [ ] Gulthias Tree and Whispering Wall.
- [ ] Kavan's cairn (small separate scene).
- [ ] Variant: ritual in progress / Wintersplinter rising.

**Read:** [[Arc J - The Stolen Gem#J5. Yester Hill|J5]] · [[Arc J - The Stolen Gem#J5e. Ludmilla's Barricade|J5e]] · [[Arc J - The Stolen Gem#J6b. The Whispering Wall|J6b]] · [[Arc J - The Stolen Gem#J4a. Kavan’s Cairn|J4a]]

## 37. Raven River Crossroads + Huntress Monument + spiked pit
**P3** · Outdoor travel · ~30×30

Optional road encounters on the way to the winery: the false trail, spiked pit, and the Huntress's monument.

**Read:** [[Arc J - The Stolen Gem#J2. The Old Svalich Road|J2]]

## 38. Krezkov cottage
**P2** · Building + cellar · ~30×25; cellar ~20×20

The Krezkov home: entryway, kitchen, dining/living, bedrooms, animal pens, garden, graveyard, wine cellar, and hidden basement with silver shackles.

- [ ] Ground floor: entry, kitchen, dining/living, Kala/Ilya rooms.
- [ ] Exterior: garden, graveyard, animal pens, bulkhead.
- [ ] Wine cellar + hidden basement (shackles, salt circles, claw marks).

**Read:** [[Arc K - The Fallen Abbey#K1a. The Krezkovs’ Cottage|K1a]]

## 39. Abbey of St. Markovia — interior
**P2/P3** · Building, main floor + east wing + upper floor · ~50×40; east wing ~30×30

The Abbey: main hall, east wing, madhouse, barracks, upstairs office, curtain wall, and courtyard. Large; build the main hall and east wing first.

- [ ] Main hall: nave, altar, windows, Vasilka's lesson space.
- [ ] East wing: foyer, madhouse, stairs, upstairs office, barracks (Ezmerelda's room), curtain wall.
- [ ] Courtyard: tethering posts, sheds, gate.
- [ ] Variant: Abbot's wrath / divine form.

**Read:** [[Arc K - The Fallen Abbey#K2. The Abbey of Saint Markovia|K2]] · [[Arc K - The Fallen Abbey#K2b. Main Hall|K2b]] · [[Arc K - The Fallen Abbey#K2c. The East Wing|K2c]]

## 40. Werewolf Den
**P1** · Cave dungeon · ~50×40

Cave mouth, guard post, underground spring, wolf den, deep caves, and the Shrine of Mother Night. One connected cave map with the shrine as the deepest area.

- [ ] Cave mouth and guard post; elk carcass outside.
- [ ] Underground spring and wolf den.
- [ ] Deep caves and narrow passages.
- [ ] Shrine of Mother Night: statue, treasure, prisoners, altar.
- [ ] DM layer: pack positions, secret paths, fungus light.
- [ ] Optional: Ezmerelda's stakeout hollow/campfire (can be a small forest tile). [[Arc L - The Den of Wolves#L3. Svalich Woods|L3]]

**Read:** [[Arc L - The Den of Wolves#L4. Werewolf Den|L4]] · [[Arc L - The Den of Wolves#L4e. Shrine of Mother Night|L4e]]

## 41. Argynvostholt
**P1/P2** · Mansion, 4 floors + rooftop · ~60×50 per floor (10 ft squares)

The haunted Order mansion. Huge; build the foyer, chapel, and beacon first, then the upper floors. The official map uses 10 ft squares, so set your canvas and Foundry grid accordingly.

- [ ] Ground floor: foyer, dining hall, chapel, cemetery, steward's wing, spiders' ballroom.
- [ ] Second floor: central hall, northern/southern chambers, upper chapel.
- [ ] Third floor: halls of the Order, Vladimir's bedroom, Argynvost's study/bedroom, audience hall, upstairs gallery.
- [ ] Fourth floor/rooftop: beacon, gargoyle, Vladimir's stand.
- [ ] Exterior: dragon statue, main entrance, collapsed walls.
- [ ] Variant: beacon lit (after Argynvost's skull is returned).

**Read:** [[Arc M - The Dragon's Manor#M3. Entering the Mansion|M3]] · [[Arc M - The Dragon's Manor#M4. The First Floor|M4]] · [[Arc M - The Dragon's Manor#M5. Second Floor|M5]] · [[Arc M - The Dragon's Manor#M6. Third Floor|M6]] · [[Arc M - The Dragon's Manor#M7. Fourth Floor|M7]]

## 42. Mass grave at the Luna River
**P3** · Outdoor · ~30×20

Godfrey's directions lead to the Order's mass grave; the party digs for uniforms. A simple, somber scene.

**Read:** [[Arc M - The Dragon's Manor#Obtaining the Garments|Obtaining the Garments]]

## 43. Castle Ravenloft — modular map pack
**P1/P2** · Mega-dungeon · multiple scenes; 10 ft squares

This is the largest project. Do **not** build every room before the dinner. Build the rooms the dinner and heist actually use, and reuse official/DM Andy Ravenloft maps for the rest if you have them.

- [ ] **Exterior & grounds:** approach road, chasm/bridge, front courtyard, center gate, servants' courtyard, carriage house, chapel garden, overlook. [[Arc P - Ravenloft Heist#P3. Castle Grounds|P3]]
- [ ] **Main floor commons:** main entrance, foyer, great entry, dining hall, hall of faith, chapel, king's hall, audience hall. [[Arc O - Dinner with the Devil#O4. Arrival at Castle Ravenloft|O4]] · [[Arc P - Ravenloft Heist#P4a. Castle Commons, First Floor|P4a]]
- [ ] **Second floor commons:** audience hall, accountant's office, king's hall. [[Arc P - Ravenloft Heist#P4b. Castle Commons, Second Floor|P4b]]
- [ ] **Guest suite:** landing, suite, Escher/Sasha scenes. [[Arc O - Dinner with the Devil#O7. The Guest Suite|O7]]
- [ ] **Varushka's Nightmare:** five stacked guest-suite levels + the Bloody Keep — ♻️ rebuild from the `Nightmare Map.png` schematic. [[Arc O - Dinner with the Devil#O8. Varushka’s Nightmare|O8]]
- [ ] **Servants' wing:** entrance, quarters, upper floor, elevator, basement hall/kitchen/wine cellar. [[Arc P - Ravenloft Heist#P5. Servants’ Wing|P5]]
- [ ] **King's apartments:** stair, court bedchamber, antechamber, dining hall, study, bedchamber, hall of heroes. [[Arc P - Ravenloft Heist#P6. King’s Apartments|P6]]
- [ ] **Bell tower:** false treasury, belfry, treasury. [[Arc P - Ravenloft Heist#P7. Bell Tower|P7]]
- [ ] **Coven's quarters:** familiar room, element room, cauldron room. [[Arc P - Ravenloft Heist#P9. Coven’s Quarters|P9]]
- [ ] **Garrison:** eight floors / archers' posts / north tower. [[Arc P - Ravenloft Heist#P10. Garrison|P10]]
- [ ] **Dungeons:** hall, north/south cells, torture chamber, brazier room, western stair, catacomb tunnel. [[Arc P - Ravenloft Heist#P11. Dungeons|P11]]
- [ ] **Catacombs:** north/central/south crypts, Sergei's tomb, King & Queen's tomb, Strahd's tomb. [[Arc P - Ravenloft Heist#P12. Catacombs|P12]]

## 44. Return to Krezk / Abbey / Argynvostholt / Werewolf Den
**P3** · Reuse · no new maps

Arc Q revisits these locations. Only new variants:

- [ ] Argynvostholt beacon-lit variant (if not already made).
- [ ] Abbey courtyard battle-damaged variant.
- [ ] Werewolf Den post-Kiril variant.

**Read:** [[Arc Q - A Shining Beacon#Q3. Return to Krezk|Q3]] · [[Arc Q - A Shining Beacon#Q5. Pack Attack|Q5]] · [[Arc Q - A Shining Beacon#Q6. Return to Argynvostholt|Q6]]

---

# Phase 4 — Act IV: Secrets of the Ancient

*Sessions 15–20. Mountain travel + the Amber Temple. Most Tsolenka encounters already have maps.*

## 45. Tsolenka Pass
**P2** · Outdoor/ruins · ~30×30 per scene

The pass is a sequence of encounters: druids' vengeance, monument, blizzard, gatehouse, bridge rider, mountain crossroad, avalanche.

- [ ] Gatehouse (ruined guard tower, cliff, pass). [[Arc R - Trials of the Mountain#R4e. The Gatehouse|R4e]]
- [ ] Bridge + rider on the bridge (if not reusing Tser Falls). [[Arc R - Trials of the Mountain#R4g. The Rider on the Bridge|R4g]]
- [ ] Mountain crossroad + avalanche slope. [[Arc R - Trials of the Mountain#R4h. The Mountain Crossroad|R4h]]
- [ ] Huntress monument / druids' vengeance road tile. [[Arc R - Trials of the Mountain#R4c. The Monument|R4c]]
- [ ] Blizzard skill-challenge tile (optional). [[Arc R - Trials of the Mountain#R4d. The Blizzard|R4d]]
- [ ] Mt. Ghakis approach / Sangzor's test (reuse the mountain tiles). [[Arc R - Trials of the Mountain#R6a. Sangzor's Test|R6a]]

## 46. Bodak's Lair
**P3** · Cave battlemap · rebuild from reference

- [ ] ♻️ Rebuild the lair from `Bodak_Lair_4k_NoGrid_60x40_68PPI_Gloom.png`; keep `Bodak_Lair_Labeled.jpg` beside it for DM reference.

**Read:** [[Arc R - Trials of the Mountain#R4j. The Bodaks’ Lair|R4j]]

## 47. Ice Caves — Frozen Vault, Cave of Daggers & Frozen Lake
**P3** · Cave/lake battlemaps · rebuild from references

- [ ] **Frozen Vault** — ♻️ rebuild from `Frozen-Vault.png`.
- [ ] **Cave of Daggers** — ♻️ rebuild from `The-Cave-of-Daggers.png`.
- [ ] **Frozen Lake crossing** — ♻️ rebuild as a proper battlemap from the `The Frozen Lake.png` schematic (orange = solid earth, blue = slippery ice, white = thin ice, green stars = forsaken soldiers under the ice).

**Read:** [[Arc R - Trials of the Mountain#R4k. The Ice Caves|R4k]]

## 48. Soldav
**P3** · Village + interiors · ~40×30; longhouse ~30×20

The hidden Mountain Folk village: twin falls, tunnel, village paths, chief's longhouse, and the Shrine of the Rozana.

- [ ] **Twin Falls** — ♻️ rebuild from `The-Twin-Falls_4k_NoGrid_40x50_82PPI_Frozen_Snow.jpg` (DM Andy). [[Arc R - Trials of the Mountain#R5a. The Twin Falls|R5a]]
- [ ] Village approach/tunnel and village overview. [[Arc R - Trials of the Mountain#R5c. Into Soldav|R5c]]
- [ ] Chief's longhouse (Kaldur, Oroles, Diegia). [[Arc R - Trials of the Mountain#R5d. Chief's Longhouse|R5d]]
- [ ] **Shrine of the Rozana** — ♻️ rebuild from `The_Shrine_of_the_Rozana.jpg` (DM Andy). [[Arc R - Trials of the Mountain#R5f. The Shrine of the Rozana|R5f]]

**Read:** [[Arc R - Trials of the Mountain#R5. Soldav|R5]]

## 49. The Amber Temple
**P2/P3** · Mega-dungeon · multiple scenes; 10 ft squares

A huge multi-level dungeon. Build the entry/atrium and the vaults first; the side wings can be modular tiles reused across rooms.

- [ ] Exterior: facade, fissure, mountain approach. [[Arc S - A Sword of Sunlight#S1. Temple Exterior|S1]]
- [ ] Entry hall + atrium: nave, balconies, overlook, Heinrich's post. [[Arc S - A Sword of Sunlight#S2. Temple Defenses|S2]]
- [ ] West/east garrisons, annexes, galleries. [[Arc S - A Sword of Sunlight#S2c. West Garrison|S2c]] · [[Arc S - A Sword of Sunlight#S2h. East Garrison|S2h]]
- [ ] Central/west/east catacombs. [[Arc S - A Sword of Sunlight#S3. Catacombs|S3]]
- [ ] Western Temple: main floor + lower floor/vaults. [[Arc S - A Sword of Sunlight#S4. Western Temple|S4]]
- [ ] Eastern Temple: main floor + lower floor/vaults. [[Arc S - A Sword of Sunlight#S5. Eastern Temple|S5]]
- [ ] Temple vaults: west/east treasuries, Amber Vault, Vampyr's sarcophagus. [[Arc S - A Sword of Sunlight#S6. Temple Vaults|S6]]
- [ ] Archmage's Quarters: stair, library, quarters, ritual chamber. [[Arc S - A Sword of Sunlight#S7. Archmage’s Quarters|S7]]

## 50. The three Fanes
**P2** · Outdoor ritual sites · ~30×30 each

The climax of Act IV. Reuse Berez and Old Bonegrinder where possible; build the Forest Fane fresh.

- [ ] Swamp Fane — reuse Berez megaliths (T3m).
- [ ] Mountain Fane — reuse Old Bonegrinder hilltop megaliths (T5d).
- [ ] Forest Fane — new: forest clearing, stone circle, Rahadin's ambush space. [[Arc T - The Three Fanes#T4d. The Forest Fane|T4d]]
- [ ] Radanavich caravan / blood rite clearing. [[Arc T - The Three Fanes#T4c. The Radanavich Caravan|T4c]]

**Read:** [[Arc T - The Three Fanes#T3m. The Swamp Fane|T3m]] · [[Arc T - The Three Fanes#T5d. The Mountain Fane|T5d]]

---

# Phase 5 — Act V: The Curse of Strahd

*Sessions 21+. Mostly reuse; two new set-piece maps.*

## 51. Vallaki under siege
**P2** · Outdoor variant · reuse town overview + wall tiles

The eternal night, the Whispering Wall, and the defense of Vallaki. Reuse the town overview and gate map; add night/desecrated variants.

- [ ] Night variant of the Vallaki overview.
- [ ] Gate/wall defense tiles with barricades and civilians.
- [ ] Dream-sequence version of the town square (Festival of Peace). [[Arc U - Dreams of Dawn#U2b. Vallaki Town Square|U2b]]

**Read:** [[Arc U - Dreams of Dawn#U3. The Whispering Wall|U3]] · [[Arc U - Dreams of Dawn#U3j. The Morning Gate|U3j]]

## 52. Lake Zarovich — the Whispering Wall
**P1/P2** · Outdoor set-piece · ~60×40

The Wall erupts from the lake: tendrils, shore, boats, fog, and the Dreamer's Heart. A large, dramatic map.

- [ ] Lake surface, shore, jetty/boats, Wall tendrils.
- [ ] Variant: Wall destroyed / dawn breaking.

**Read:** [[Arc U - Dreams of Dawn#U3c. The Wall|U3c]] · [[Arc U - Dreams of Dawn#U3i. Lake Zarovich|U3i]]

## 53. Castle Ravenloft — the Heart of Sorrow
**P1** · Interior set-piece · ~40×40

The final battle chamber at the Heart of Sorrow. New map; reuse the castle exterior/approach.

- [ ] Heart chamber, stairs, balcony, crystal heart, siege-vision space.
- [ ] Variant: collapsing castle.

**Read:** [[Arc U - Dreams of Dawn#U5c. The Heart of Sorrow|U5c]] · [[Arc U - Dreams of Dawn#U5d. The Final Battle|U5d]]

## 54. Epilogue
**P3** · Reuse · no new maps

The festival, Krezk, Barovia, Tser Pool, and Escher's fate all reuse existing maps.

- [ ] Verify variants: dawn/sunrise lighting for Vallaki, Barovia, Krezk, and Tser Pool.

**Read:** [[Epilogue#2. The Festival of the Dawn|Epilogue]]

---

# Reuse matrix

| Map | Used in |
| --- | --- |
| Village of Barovia overview | B, C12, U, Epilogue |
| Burgomaster's Mansion (Barovia) | B, Epilogue |
| Barovian Church + undercroft | B, Epilogue |
| Blue Water Inn | C, D, E, F, G, H, J, T, U |
| Vallakovich Mansion | E, G, H, T |
| Wachterhaus | F, H, T, U |
| St. Andral's Church | D, T, U |
| Vistani Camp | E, T, Epilogue |
| Old Bonegrinder | H, T (Mountain Fane) |
| Berez | I, T, U |
| Krezk + Abbey | I, K, Q, Epilogue |
| Werewolf Den | L, Q |
| Argynvostholt | M, Q, U (visions) |
| Castle Ravenloft | O, P, U |
| Amber Temple | S, U (visions) |
| Lake Zarovich | C, F, U |

# Build order at a glance

If the detailed list is too much, follow this:

0. Death House retrofit (optional; already played).
1. Village overview → tavern → mansion → church/undercroft → crossroads → Tser Pool → Blue Water Inn.
2. Vallaki overview → St. Andral's → coffin shop → Vallakovich mansion → Wachterhaus → Vistani camp → Old Bonegrinder.
3. Khazan's Tower → Luna River → Berez → Krezk.
4. Wizard of Wines → Yester Hill → Werewolf Den → Argynvostholt.
5. Ravenloft: grounds → main floor → dining hall → guest suite → nightmare → dungeons → catacombs → rest as needed.
6. Tsolenka Pass → Soldav → Amber Temple → Fanes.
7. Lake Zarovich/Whispering Wall → Heart of Sorrow.

# Notes / decisions to make

- [ ] Decide whether to use official/DM Andy Ravenloft maps for the shell and only custom-build key rooms. (Recommended: yes.)
- [ ] Decide on export resolution: 100 px/square (standard Foundry) vs 140 px/square (high detail). Keep it consistent.
- [ ] Decide whether to bake grids. Recommended: no baked grid; use Foundry's grid.
- [ ] Decide on lighting: Dungeondraft lights vs Foundry lights. Recommended: basic ambient lights in Dungeondraft, dynamic lights in Foundry.
- [ ] Create a `maps/` folder beside `images/` for `.dungeondraft_map` sources and exports.
