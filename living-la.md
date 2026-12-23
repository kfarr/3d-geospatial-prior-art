# Living Los Angeles (GeorgePosey/living-LA)

[Prior-art index](README.md)

- **Repo:** https://github.com/GeorgePosey/living-LA (GeorgePosey;
  `city.json` credits the city to Alex Banh). We found no live site: the city
  file has no `home` address and `CITY_URL` is empty.
- **Read at:** `e21eac1` (2026-12-22). A fork of
  [Living Boston](living-boston.md) at `a0ba8ba`, **the same commit our
  Living Boston notes describe**, plus 13 commits from 2026-12-21 and 22. We
  read the full diff (18 files, about 1,100 added lines). Everything not
  mentioned here is Living Boston's; read that entry first.
- **License:** **MIT** (`LICENSE`, unchanged, "Living Boston contributors").
  Data terms are per source. TomTom's rule out a public server (below), and
  several bus feeds are marked "Terms not read".
- **Shape:** as Living Boston. The commits are co-authored by an AI model.
  The README is still Boston's.

## What it is

Los Angeles on the Living Boston engine: the whole city, LAX and both ports,
about 53 by 71 km, with 2.26 million buildings (figures from the commit
messages). It uses the worldwide bake (OSM, Overture, Terrarium), not local
LiDAR or an official 3D model, and has no parcel records, years or future
buildings.

It is useful to us for two reasons: it is **the first outside test of Living
Boston's engine/city split that we have read**, and stretching it to a larger,
hillier city with more freeways **broke the bake in places we will also hit**.

### What the city needed

| Part | Size |
|---|---|
| `city.json`, `bake.json` | 59 lines |
| Adapters: five bus agencies, Caltrans, TomTom (copied from Boston) | 236 lines |
| Source records | 270 lines |
| **Engine and tool changes** | **about 160 changed lines in 8 files** |

The engine changes are the interesting part. They exist because "the engine
names no place" was not quite true: the camera limits, the 120 m height
ceiling and the 255 m beacon effect all fitted Boston.

## How it relates to our topics

### #2083 (buildings) and `osm-buildings`

- **A simple rule for `building:part`, which our Overpass path skips.**
  [`osm-building-geometry.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-building-geometry.js)
  draws outlines only, because parts need "outline-suppression logic". (The
  vector-tile path already relies on the tiles' `hide_3d` flag.) The
  [geospatial plan](https://github.com/3DStreet/3dstreet/blob/main/docs/geospatial-2d-25d-upgrade-plan.md)
  lists that as a known scope cut. The bake (`building_tile` in
  `tools/bake/bake.py`) does it in about 20 lines:
  1. Find parts whose representative point is inside the footprint.
  2. If their union covers **70% or more** of the footprint, the parts are the
     building: draw them and drop the outline block.
  3. If they cover less (a spire, a penthouse), keep the block and draw only
     parts that rise **more than 1 m above it**.
  4. Skip parts under 4 m² or under 0.5 m tall.

  Each part has its own base (`min_height`, else `min_level` × 3.2 m) and top
  (`height`, else levels × 3.2 + 1.2 m, else the building's height). Feet are
  converted. The parts share the building's ground height, style and colour.
- **It needs only OSM tags and footprints,** so it could run in our client at
  the same step that builds the walls. The union is the one costly operation.
- **Make sanity limits a setting per place.** The fixed 120 m ceiling, meant to
  catch bad data, would have cut every tall downtown tower. It is now
  `"tallest": 340` in `bake.json`, with 120 still the default. A clamp hides
  its own errors, so log what it changes.
- **Watch one-byte attributes.** Height was stored in a byte, so any roof over
  255 m read as 255 and its upper part glowed red. The fix skips the effect
  there; the true height is still lost in the shader.

### #1930 (street graph, grade) and #2004: roads on real ground

These are the best notes in our prior art on laying OSM roads over terrain.

- **Sample the triangles you draw, not the smooth height field.** Roads used an
  interpolated height while the ground was drawn as flat triangles. On rough
  ground the two differed by "a metre or more", and hillside came up through
  the road. `surface()` returns the height on the drawn triangle.
- **Take the highest of five points across the width** (`across()`): both
  edges, both quarter points and the centre. A wide road on a slope then sits
  on the high side. The cost is a gap under the low side, and the road stays
  level across, so it is a visual fix and not a graded street.
- **Space samples by width:** every 8 m along roads wider than 9 m, else 16 m
  (it was 24 m for all).
- **Bridge decks need their two ends, not the ground below.** Decks followed
  the ground into the channel or cutting they crossed. Now each deck is at
  least the straight line between its end heights, plus a small arch.
- **Viaducts are many OSM ways.** `deck_ends()` treats joints between bridge
  ways as nodes and relaxes them for 80 rounds to the length-weighted average
  of their neighbours, never below the ground. Ends that meet no other bridge
  stay on the ground. This is a much smaller answer than
  [OpenGeoWorld](opengeoworld.md)'s bridge-deck graph solve, and it ignores
  the OSM `layer` tag, so it doesn't by itself guarantee clearance where decks
  cross.

### #2090 (context tile layers)

- **The engine/place split mostly held.** A city of 2.26 million buildings took
  two short JSON files plus feeds, and the author's work spans two days. But it
  still needed engine edits. If we split layers by jurisdiction, test early
  with a place unlike the first: larger, hillier and taller.
- **Memory is the bake's limit, not time.** Each worker held about 7 GB when
  macOS started it fresh. Sharing the parent's memory (`BAKE_START=fork`)
  fixed it. A bake that streams by tile would avoid the problem.
- **Clip on the building's centre, not the download box.** Overture's extract
  had a margin of about a kilometre, which left buildings standing on nothing
  past the edge.
- **The building key is still positional** (`tile:index`), so the ID gap
  described in [Living Boston](living-boston.md) is unchanged.

### Geospatial data sources (Los Angeles)

- **Caltrans open data** (`cwwp2.dot.ca.gov`, no key; the record says public
  domain unless marked): lane closures and freeway message signs for District
  7. The closure file is 8 MB and gives only two end points, so a closure is a
  straight line.
- **"Approved" is not "happening".** A closure is `observed` only when the crew
  has reported it in place (code 1097), otherwise `scheduled`. This is a good
  example of the `basis` field doing real work.
- **TomTom traffic:** the source record quotes terms that forbid storing results
  or caching them for many users, and concludes "Local use only; switch off on
  a public server". Rule it out for 3DStreet unless we license it.
- **US Census geocoder** for address search: free, no key, US only. The server
  keeps answers in memory for a day, rate-limits lookups, returns only matches
  inside the city, and says so when an address is elsewhere. An option for US
  addresses if we want one without a paid key.
- **LA Metro is missing.** Its feed needs a Swiftly key and has never been run,
  so the map shows five smaller bus agencies and no Metro rail or buses.

## Cautions

- Two days old, one author, no changes to the test suite. The new geometry has
  no tests.
- **The city can't be downloaded.** The tile pack is pinned by checksum but has
  no published address, so you must run the bake.
- Building heights are only as good as OSM and Overture: no LiDAR step.
- Most bus feed addresses were "found by convention", and the records say to
  read the agencies' terms before going public. Foothill asks users to register
  first.
- Some engine fixes would suit upstream. We did not check whether they have
  been offered or merged there.

## Not verified

- We did not run the bake, the app or the tests, and saw no screenshots. We
  can't say how the bridges, roads or towers look.
- The building count, area, memory figures and "a metre or more" are the
  author's. Feed results are from the repo's own source records.
- We did not check the TomTom or Caltrans terms ourselves.

## Related

- [Living Boston](living-boston.md): the engine, tiles, side layers and
  rendering.
- [OpenGeoWorld](opengeoworld.md): terrain-draped roads and bridge decks solved
  more fully, with better roofs.
- [Cable car simulator](cablecar-simulator.md): street grade done as a
  designed profile, with level crossings.
