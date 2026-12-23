# Ride a bike through New York (bikenyc.netlify.app)

[Prior-art index](README.md)

- **Site:** https://bikenyc.netlify.app/, by Anmol Tukrel
  ([@anmoltukrel](https://x.com/anmoltukrel)), whose X profile says they are
  on Anthropic's technical staff. Released 2026-12-21. Sources and licenses
  are on its [credits page](https://bikenyc.netlify.app/credits/).
- **Read at:** no public repo found, so no commit to pin. We read the
  deployed build on 2026-12-22: `code/main-CGLIIyFK.js`,
  `world/city-ad50cbb2.bin`, and `index.html` with ETag
  `464f027e8ad776e12382fc64de4401ff`. We read the credits page, the file
  manifest, the world-file reader and parts of the minified bundle. We
  decoded all 94 world packs, the city file and the three Manhattan far files
  with the site's own reader. **Counts below are ours, from those files.**
- **License:** **no license for the code or the original assets**, so treat
  both as all rights reserved. The credits page does offer the **map tables in
  the `world/` files under ODbL 1.0** ("may be copied, changed and shared on
  those terms"), except the bike station table, which "is not offered for
  reuse". Third-party assets are mostly CC0 and CC BY.
- **Shape:** three.js 0.186.1 on WebGPU with a WebGL 2 path, TypeScript
  (going by paths left in comments), static files on Netlify, no server.
  The manifest lists 802 files, 80.7 MB in total including phone variants and
  audio, of which `world/` is 19.8 MB. JavaScript is another 4.2 MB.

## What it is

A flyover of Manhattan that lands you on a shared bike, free to ride anywhere
and dock at any of 670 stations. There is traffic, pedestrians, shop
interiors, a clock you can drag, and a set of small scenes to find. The
credits page states the rule for truth: things "stand where they stand in New
York, as public records have them. **Where the records are silent, the game
guesses.** The shops and their names are invented."

It is the fourth NYC project in this folder, and the most relevant to
3DStreet's core model: **every street edge in the city carries an ordered,
measured cross-section**, close to a managed street's segments.

### Sources (from the credits page)

| Source | Used for |
|---|---|
| OpenStreetMap | streets, buildings, parks, paths, street furniture |
| Overture buildings, infrastructure | outlines, parts, heights, colours, merged with OSM |
| Overture places | the **trade and position** of each shop; names are discarded |
| NYC Open Data | kerb lines, elevation points, tax lots (year, storeys, use), tree census, ramps |
| Landmarks Preservation Commission reports | year, storeys and materials of single buildings |
| USDA NAIP aerials (public domain) | one roof colour per building; the view from above |
| SRTM | far shores |
| MTA, Lyft | subway entrances; docks, "some moved a little to stand clear" |

### World files

- **One manifest, content-hashed files.** `world/manifest.json` gives the
  origin (40.7233, -74.0003, plus its UTM zone 18 easting and northing), every
  file with its size, and the source credits. Other files are named by hash too.
- **Packs of 1,024 m, each holding 8 × 8 tiles of 128 m.** 94 packs, 13.8 MB
  gzipped (median 151 KB, largest 395 KB), 53.9 MB unpacked.
- **Facts, not meshes.** A pack is a set of columnar tables: `terrain` (17 × 17
  heights per tile, so 8 m posts), `buildings`, `rings`, `ringPoints`, `shops`,
  `areas`, `lines`, `points`, `cuts`. The client builds the geometry, much of
  it in Web Workers.
- **A small, general encoding** (magic `FWC3`): a JSON header with string and
  column tables, then integers in centimetres, delta-coded, with bytes
  regrouped by significance before gzip. Rows are sorted by tile, so one tile
  is a slice of each column. The schema is one plain object of type strings
  such as `~i32*2`, and the reader is under 3 KB minified.
- **One city-wide file** (986 KB) holds what can't be cut by tile: the street
  graph, stations, neighbourhoods, bridge decks, coast and coarse relief. A
  separate file holds the walking graph.
- **Far LOD is another table**, `blocks`: 18,863 simplified masses, in three
  files (775, 579 and 609 KB) that hold the same masses with different outlines.

### The street model

The city file has 7,293 nodes and 11,301 edges. Every edge owns a list of
`strips`, 61,676 in total, each with four values:

```
kind   Pavement | Parking | Bike | Buffer | Travel | Bus | Shoulder
dir    -1 | 0 | 1      (against, both/none, along the edge)
width  cm
at     cm, centre of the strip from the centreline
```

South End Avenue, as decoded (kind, dir, width, at):

```
Pavement 0 379 -1092 | Parking 0 242 -782 | Travel -1 331 -496 | Travel -1 331 -165
Travel   1 331   165 | Travel  1 331  496 | Parking 0 242  782 | Pavement 0 865 1336
```

- **The strips tile the street.** No edge has a gap or overlap over 3 cm. The
  strips without pavements sum to the edge's stored `width` within 1 cm on 93%
  of edges (828 differ by more).
- **Widths look fitted to the measured kerb**, not taken from a table. Travel
  lanes run 2.90 / 3.44 / 4.29 m (10th / 50th / 90th percentile) with 264
  distinct values. Parking stays near 2.44 m (2.37–2.56), bike lanes near
  1.80 m. So parking is held about constant and travel lanes absorb the rest.
  This is our inference from the output; the compiler isn't public.
- **Pavement width is capped at 9.00 m:** 13% of pavement strips are exactly
  that, and none is wider.
- **The graph and the ground are stored separately.** Strips drive traffic and
  bike routing. What you see comes from the packs: `areas` (roadway,
  pavement, median, refuge, bike lane, bus lane) with one of 16 surfaces, and
  `lines` (kerb, centre, lane, stop, crossing, bike edge, park edge, buffer).
- **Edges also carry** class, one-way, bridge, tunnel, busway and no-bikes
  flags, surface, and 0–255 levels for cars and for pedestrians. The credits
  don't say where those levels come from.

### Buildings

59,689 building rows (14,073 of them parts), each with year, storeys, ground
floor height, use (12 kinds), **style (17 kinds, such as Tenement, Brownstone,
Loft, PrewarOffice)**, wall material (16), roof shape, wall and roof colours,
and flags such as fire escape, water tank and stoop.

- **Confidence is stored per attribute.** `known` packs **two bits per field**
  for nine fields. The client reads it: `known >>> field * 2 & 3`. A wall
  colour is used only at level 2 or higher. Below that, the client picks from
  a palette for that wall material. Levels 2 and 3 cover about 26% of
  buildings for wall colour, against about 99% for the best-covered fields. We
  could not map every field to its name.
- **Facade edges are classified:** street, party wall, side, open, rear or
  court, with the street name and house number on the edge. Only 121,601 of
  530,868 edges (23%) face a street, so detail can go where it's seen.
- **Missing massing is filled by rule, in the client.** Flat-roofed prewar and
  midcentury buildings (1916–1961, at least 41 m, no mapped parts) get
  setbacks generated from their style, seeded by building ID.
- **An override table keyed by building ID** is consulted first (`gone`,
  `height`, `year`, per-building settings), so hand fixes don't touch the data.
- **Shops are slots on an edge:** 95,662 rows of building, edge, from, to and
  kind. Kinds include `HomesDoor`, `OfficeLobby`, `Loading` and `Blank`, so the
  whole ground floor is described, not just the shops.

### Street furniture

509,257 points of 36 kinds, including 143,964 trees (12 named species plus
"other"), 120,881 parked cars, 35,336 lamps, 23,910 kerb ramps, 22,559 manholes
and 9,612 hydrants. The rows have no confidence field, so a surveyed hydrant
and an invented rubbish bag look the same in the data.

### How it was built

From press reports of the author's X thread
([Inven Global](https://www.invenglobal.com/articles/30341/100-claude-opus-56-agents-rebuild-manhattan-and-you-can-bike-through-it));
we did not read the thread itself:

- **"A swarm of 100+ Opus 5.6 agents"** wrote it, and "tiny jobs work best":
  one agent did only trees, another tested all 670 docks.
- **The agents built their own tester:** a robot cyclist that rode around
  looking for places to get stuck, which other agents then fixed.
- **A couple of agents with only the prompt "make it faster"** cut the wait
  before riding from 48 seconds to under 20.
- Cost, duration and review process aren't reported.

## How it relates to our topics

### #2004 (cross-section fidelity) and #1930 (street graph)

- **Best evidence yet that our segment model works at city scale.** An ordered
  strip list per edge covers all of Manhattan in under 1 MB gzipped, graph
  included. The mapping is nearly one to one: `Travel` → `drive-lane`,
  `Bike` → `bike-lane`, `Bus` → `bus-lane`, `Parking` → `parking-lane`,
  `Pavement` → `sidewalk`, `Buffer` → `divider`.
- **A cheap experiment:** convert one edge's strips to managed-street JSON and
  compare it with what `src/tested/osm-street-import.js` makes from OSM tags
  for the same block. The tables are ODbL, so this is allowed with
  attribution; anything derived from them and published stays ODbL.
- **Copy the invariants as tests.** Strips must not gap or overlap, and must
  sum to the kerb-to-kerb width. Both are easy checks on an imported street.
- **Fix the widths people know, stretch the rest.** Hold parking and bike
  lanes near standard widths and let travel lanes absorb the difference to the
  measured kerb.
- **Store the offset as well as the width.** `at` lets one strip be read, drawn
  or routed without summing its neighbours.
- **It stops at the edge.** Medians, refuges, crossings and turn markings are
  separate polygons and lines, not strips. A managed street built from strips
  alone would lose them.

### #2090 (context tile layers)

- **Another vote for fact tiles with client-built geometry**, after
  [LocationQuest](locationquest.md), and far more compact: 13.8 MB for
  Manhattan's buildings, ground, markings, shops and furniture.
- **Two tile sizes solve a real tension.** Fetch by 1 km pack for few requests
  and good compression; build and drop by 128 m tile.
- **Split local facts from the network.** Tiles suit buildings and kerbs. The
  street graph is small enough to load whole, which avoids stitching edges
  across tile borders.
- **Two bits of confidence per attribute** is the cheapest provenance in this
  folder: 4 bytes a building, and the renderer acts on it. It says how sure,
  not which source. We'd want both, with the source list per layer.
- **Overrides by stable ID, checked before generation**, is the "facts in
  tiles, intent in the scene" split #2090 proposes.
- **Publish a license per table.** The credits separate what is ODbL from what
  isn't reusable. Our layers will need the same.

### #2083 (buildings)

- **Style as an enum between facts and geometry.** Year, use, storeys and
  material reduce to one of 17 styles, and the style picks the facade rules. A
  user could change it with one control.
- **Classify edges before generating facades.** Party and court walls need no
  windows or shopfronts. This is a cheap step with footprints alone.
- **Ground floor as slots along an edge**, including doors, lobbies and blank
  wall, would suit storefront editing.
- **Real trade, invented name** avoids trademarks and stale business names
  while keeping a street's character.
- **Roof colour from NAIP** is public domain and covers the US: one colour per
  footprint fixes the view from above for three bytes.

### Play mode and QA

- **A robot rider is a test we could run.** Drive an agent along every
  generated street and log where it stops, falls or clips. It finds broken
  kerbs, gaps and misplaced objects without screenshots, unlike the visual
  loop in [fable51-worlds](fable51-worlds.md).
- **Quality tiers are plain numbers** (phone, low, standard, high, film): draw
  distances, shadow reach, and counts of cars (30–140) and people (70–640).

## Cautions

- **No source and no code license.** Take ideas and the ODbL tables only.
- The compiler isn't public, so how kerbs, tags and guesses are reconciled is
  inferred from output.
- Facts and guesses are mixed. Buildings carry confidence; strips, shops and
  street furniture don't. Don't treat a strip width as surveyed.
- The author's page says records are "a few years old in places and were
  changed to fit the game".
- File names are content-hashed and there is no stable data URL. Keep a copy if
  we use the tables.
- One city with unusually good records. Kerb polygons, PLUTO and a tree census
  don't exist in most places.

## Not verified

- **We did not see it run.** In our headless browser (software rendering) the
  WebGPU path failed with a device error and the WebGL 2 path never produced a
  screenshot. We say nothing about visual quality, frame rate or load time.
- We did not compare any strip, building or tree with the real street.
- We read only parts of the minified code. The meaning of confidence levels 1
  to 3 is inferred from how the client uses them.
- We did not read the author's X thread, and there may be a repo we missed.

## Related

- [Slop New York](slop-newyork.md): keeps streets and invents every building.
  This keeps both and invents the shops.
- [Valdrada](valdrada.md): the same city records compiled for simulation, with
  the code public.
- [Street Profiles](profily-ulic.md): the same cross-section idea, one click at
  a time, with a source per part.
