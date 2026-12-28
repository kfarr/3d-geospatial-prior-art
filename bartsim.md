# bartsim (eddyzow/bartsim)

[Prior-art index](README.md)

- **Repo:** https://github.com/eddyzow/bartsim (eddyzow). Play at
  https://bartsimulator.com (desktop only).
- **Read at:** `7bae3a7` (2026-12-27). **One squashed commit, one day old**, so
  there is no history to learn from. The README says "the past month or so" of
  work, with 3D modelling and most code done with an AI model. We read the README,
  `docs/how-it-works.md`, `docs/sources.md`, part of `docs/red-line.md`, most of
  `sim/README.md`, `street_widths.py` and `street_measured.py` in full, the
  first half and layout code of `street_corridors.py`, parts of
  `street_markings.py`, the traffic light code and part of the car-following
  code. For the rest of the pipeline we read script headers only.
- **License:** **AGPL-3.0-only** (`LICENSE` and `package.json`), the same
  family as ours. Code could be reused with attribution, which is true of few
  projects in this folder. **Not covered:** the 3D models (© eddyzow, not in the
  repo), many of the sounds (Lucent voices, BART's announcements and BBC
  recordings have no open license), and BART's name and designs. Map data is
  OSM and Overture (ODbL).
- **Shape:** Python (numpy, scipy, shapely) and headless Blender build glTF;
  three.js 0.187 on WebGL in plain JavaScript shows it. Static files on GitHub
  Pages. About 210,000 lines. A full rebuild "takes days and has no single
  command", and some hand-measured input tables are not published.

## What it is

A BART train simulator: the Red Line from Millbrae to Richmond, 24 stations and
about 60 km, seen from the cab, a seat, outside or the trackside. The browser
"never makes geometry itself". Everything is built offline in detail along the
track and gets coarser out to 5 km.

The train is not what matters to us. **To dress the view from the window, the
author built the most complete open pipeline we have read for turning plain OSM
ways into painted streets:** widths, medians, lane lines, turn pockets, tapers,
stop lines, crosswalks, and a checker that counts paint mistakes. That is
squarely #2004 and #1930.

## Compared with 3DStreet

| | bartsim | 3DStreet today |
|---|---|---|
| Unit of work | a whole road, joined from its OSM ways | one clicked way, up to 200 m each side |
| Cross-section | varies along the road, eased between changes | constant per managed street |
| Divided road | two halves paired, median between them | each half is its own one-way street |
| Turn lanes | pockets that open near the junction | arrows on lanes that run the full length |
| Lane line rhythm | 3.05 m dash, 9.15 m gap, continuous along the road | 6 m cycle, restarts at each street |
| Tag coverage | lanes, turn lanes, width, simple parking and bike lanes | wider: parking orientation, protected bike lanes, per-lane widths, bus lanes, surface |
| Result | fixed geometry, one place | editable streets, anywhere |
| When | offline, checked against lidar and aerials | live, on click |

So we read more tags and the user can edit the result. bartsim is better at
what happens *along* a road and *between* ways.

## How it relates to our topics

### #1930 (street graph) and #2004 (OSM cross-section)

- **Join ways into a road before deciding its cross-section**
  (`street_corridors.py`, `chains_of`). OSM splits a road wherever a tag
  changes. Painted way by way, "the lines jumped at every joint". bartsim joins
  ways that share a name, class and one-way state, meet within 1.5 m and turn
  less than 90°. We hydrate from one way's tags, so two clicks along one avenue
  can give different streets.
- **Don't trust lane counts on short pieces.** A way under 60 m at a junction
  usually counts its turn pockets in `lanes`. Those pieces take the count of the
  nearest long piece. This is a small rule we could add to
  [`osm-way-tags.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-way-tags.js)
  once we fetch neighbouring ways.
- **Turn lanes are pockets, not lanes.** `turn:lanes` on a long way describes
  its far end, so the bay opens only 50 m before the junction, over a 30 m
  taper. Ours run the full length. This needs a cross-section that varies along
  the street, which #1930 would have to allow for.
- **Pair the halves of a divided road** (`partner_gap`). The other half is a
  one-way way of the same name and class, within 40 m on the left, heading the
  other way. The gap becomes the median. We don't pair them, and our class
  rules give a one-way tertiary or residential street parking and a sidewalk on
  **both** sides, so an untagged half gets them in the median. Pairing would fix
  that.
- **Centre turn lanes are missing from our importer.** bartsim reads
  `lanes:both_ways` and `centre_turn_lane`. We found neither in our source: a
  road tagged `lanes=3` with one shared lane imports as 2 + 1.
- **Our dashed line is not US-standard.** bartsim uses the California MUTCD's
  10 ft dash and 30 ft gap (a 12.2 m cycle). Our
  [`dashed-stripe`](https://github.com/3DStreet/3dstreet/blob/main/src/aframe-components/street-generated-striping.js)
  repeats every 6 m, with a dash of about 2 m judging by the texture. The cycle
  also starts afresh on each street. bartsim stores each way's distance along
  its road (`phase_table`), so dashes stay in step across joints and lanes. An
  offset in our striping would do the same for streets split at an
  intersection.
- **Width in a fixed order** (`street_widths.py`, 122 lines): measured from the
  aerial, then the `width` tag, then lanes × 3.6 m plus bike lanes and a 2.4 m
  kerb strip, then a class default. The result is **capped where it would reach
  a building**. We have footprints loaded in the same scene and don't do this.
- **Smooth the centreline before offsetting.** Lines offset from raw OSM nodes
  kinked by up to 26° within 10 m. A smoothing spline that removes bends under
  40 m, ends held in place, fixed it. Lane count and width changes are eased
  over 55 m (the MUTCD merging taper) with a raised cosine.
- **Crosswalks from tags, with the style.** `crossing:markings` picks bars or
  plain lines. A crossing mapped only as a node is drawn square to the road.
  Major junctions with none mapped get a plain one.

### Checking generated streets

- **A paint linter** (`street_paint_check.py`). It counts seven faults outside
  junctions: a line crossing a lane, a solid line between same-way lanes, a jump
  where ways meet, opposing traffic with nothing between, paint inside a
  junction, doubled lines, and a lane pattern that disagrees with the map. We
  could run the same checks on managed streets we generate from OSM, with no
  reference photo.
- **The counts may only go down.** A test compares each tile with a saved
  maximum (`street_paint.json`). It suits any generator that will never be
  perfect.
- **The linter also chooses.** Three layout versions are tried on each road
  and the one with fewest faults wins, so a fix for one avenue can't quietly
  break another.
- **How good did it get?** By our count the saved maximums total 543 faults in
  62 tiles, of which 399 are lane patterns that disagree with the map. A few
  places are pinned by hand to an older version. **Automatic striping from OSM
  gets close, not clean, even with this much work.** That supports our approach
  of generating a street the user can then correct.

### #2083 (buildings) and #2090 (context tiles)

- **Roofs fitted from lidar** (`open_air_roofs.py`): try flat, hipped, gabled
  and single-slope roofs on each footprint and keep the best fit. A pitched roof
  must beat a flat one clearly. With [Open Cambridge](open-cambridge.md) this
  is the second project where lidar roofs work at scale and facades are guessed.
- **Lidar heights need a sanity pass** (`house_heights.py`). A tree over a shed
  reads as a tall shed. Parts too tall for their width get an ordinary height.
  Of 12,345 near footprints this changed about 70 buildings and 130 roof parts.
- **Fronts by kind, seeded by OSM ID** (`house_fronts.py`): row house, house,
  flats, shop, works, office or glass. Long row-house footprints are cut into
  7.6 m lots, each with its own paint. Seeding by ID means a rebuild gives the
  same street, the rule we want for #2083. Districts override paints and
  details.
- **Untagged buildings get a use from their surroundings**
  (`building_uses.py`): a shop or office point inside the outline or at the
  door, then the land use under it.
- **Tiles follow the track, not a grid.** Each model has a start and end
  distance and loads as the train nears. That is simple and right for one
  line, but no help for #2090. No source IDs reach the browser as far as we saw.

### Play mode

- **Signals from the clock alone** (`trafficSignals.js`, 37 lines): a 75 s
  cycle, amber by posted speed, and a longer green for the main street. The lamp
  shader and the cars use the same times, so they always agree, and a frame
  sends one number to the GPU however many signals there are. With
  [Moveet](moveet.md) this is the second project to do it this way.
  `managed-intersection` could take it as is.
- **Where poles go** (`signal_places.py`): lights at the far right corner of
  each approach, stop signs at the near right.
- **Cars follow, queue, merge and take turns** (`trafficFlow.js`, IDM in 0.1 s
  steps). This keeps state per car, so it breaks our rule that traffic is a pure
  function of scene time. Same trade-off as in
  [slop-newyork](slop-newyork.md).
- **Passengers avoid each other** with ORCA, ported to JavaScript from RVO2
  (Apache-2.0). Useful if our pedestrians ever need to walk freely.
- **Cross-fade between detail levels** (`crossFade.js`): around each switch
  distance both models are drawn, each skipping its share of pixels in a noise
  pattern. No popping, no memory between frames. Worth trying for the street LOD
  in our [OSM street plan](https://github.com/3DStreet/3dstreet/blob/main/docs/osm-street-lod.md).

### Rendering

- **Wear from one small texture** (`builtWear.js`): a 40 KB picture laid at
  several scales in the shader adds stains, sealed cracks, patches and sidewalk
  joints. A second small image stores each street's direction so that joints line
  up. Our segments already know their direction, so we would need only the first.
- **Quality levels in one table** (`qualityLevels.js`), with the download size
  of each written beside it and one suggested from the visitor's hardware.

## Cautions

- **Built for one line.** Coordinates, aerial readings and exceptions for named
  streets are written into the code. The street scripts import the project's own
  track and tile modules, so they can't be lifted out as they are. Port the
  rules, not the files.
- **US and right-hand traffic only**, with California's marking standards.
- Python, offline, over whole tiles. Our importer is JavaScript, live, on one
  way. Joining roads needs neighbouring ways, so it costs a bigger Overpass
  query or a prepared tile (#2005).
- Real widths are used for only two named roads so far. Most streets still take
  their class width, because wider ones showed more paint faults.
- Too heavy for phones, which get a note asking for a computer.

## Not verified

- We didn't play it, build anything or run its tests. How the streets look is
  unknown to us; the fault counts come from the saved limits, not a fresh run.
- The street, tile and height data isn't in the repo, so we couldn't reproduce
  any output.
- We didn't check its lane layouts against real streets.
- The dash length in our texture is judged by eye.
- The comparison with 3DStreet is against its `main` at `4f5170d` (2026-12-27).

## Related

- [Street Profiles](profily-ulic.md): one accurate cross-section at a click. This
  is the other half, keeping it consistent along the road.
- [bikenyc](bikenyc.md): a measured cross-section on every street edge.
- [Procedural Tokyo](procedural-tokyo.md): road graph and measured carriageways.
- [Cable car simulator](cablecar-simulator.md): the other Bay Area rail game
  here, built with no map data at all.
