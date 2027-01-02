# GeoCAD Civil (sandrolaudares/geocad-civil)

[Prior-art index](README.md)

- **Repo:** https://github.com/sandrolaudares/geocad-civil, by Sandro Laudares
  and a geovisualization research group at PUC Minas, Brazil.
  [Live app](https://geografia.lat/geocad/) (not opened).
- **Read at:** `35b1600` (2027-01-01), v2.3.2. 21 commits since the first
  public one on 2026-12-28; several later feature commits are by "Cursor Agent".
- **License:** MIT, with a LICENSE file. `NOTICE` lists third-party parts: MIT
  and Apache-2.0 libraries, plus datum grids from IBGE (Brazil's mapping agency)
  described only as public. The flooding code follows
  [lidar-rs](https://github.com/opengeos/lidar-rs) but is written again, because
  the published lidar-rs binary includes GPL-3.0 code.
- **Shape:** TypeScript, Vite and three.js 0.172, with the engineering maths in
  about 10,000 lines of Rust compiled to WebAssembly. No server. Interface and
  comments are in Portuguese, with an English interface and README.

## What it is

A civil engineering CAD tool in the browser, aimed at the jobs people use
AutoCAD Civil 3D for: survey points, terrain, road design, site grading, drains,
channels, flooding, land registration for Brazil, and IFC building models.

It isn't a city world and has no open-data pipeline: you bring a survey or a
terrain file. It is here because it does what 3DStreet leaves out: **how a street
rises, falls, drains and meets the ground beside it.** Its streets are much
simpler than ours: two lanes, two shoulders and two ditches. There are no
sidewalks, kerbs, bike lanes, parking or intersections.

## How it relates to our topics

### #1930 (street graph): a street with a real grade

The road model (`rust-engine/src/road.rs`) is the part to study. It has three
small inputs, kept apart:

| Input | Fields | Rule |
|---|---|---|
| Plan | corner points, each with a radius and transition lengths | straight, easing curve, arc |
| Profile | `station`, `z`, curve length `lv` | straight grades joined by parabolas |
| Cross-section | lane and shoulder widths, crown, side slopes, ditch | swept along the other two |

- **The profile is the piece we lack.** As the
  [Cable Car note](cablecar-simulator.md) says, a managed street has no grade
  along its length as far as we know. A list of `{station, z, lv}` is enough, and
  it can sit beside #1930's owned centerline without changing it.
- **The two notes fit together.** Cable Car keeps crossings level; this gives
  smooth crests and dips between them. Together: heights on nodes, a profile on
  edges.
- **A curve is a corner plus a radius.** That is easier to edit than many points
  and survives dragging a corner. Impossible curves are refused with a reason,
  such as the straight being too short.
- **Cross fall is two numbers,** one per side, so a street can be crowned
  (default 2%) or tilted through a bend.

### Meeting the ground: side slopes

- **Walk outwards until the slope hits the terrain.** From each road edge,
  `find_daylight` steps 0.5 m at a time, up if the ground is higher (1:1) or down
  if it's lower (1.5:1), and interpolates the crossing. It needs only a "height
  at x, z" function.
- **Why we'd want it:** flattening terrain under a street leaves an edge where the
  two meet. A sloped skirt is a believable finish, and the same walk gives cut
  and fill volumes.
- **Cities need a second answer.** Side slopes take room that a built street
  doesn't have. There the finish is a retaining wall or the building line, which
  this project doesn't model.
- **Don't copy the failure mode.** If one section finds no ground within 80 m, the
  whole road returns an error. We should cap the slope and carry on.
- **For plots,** `grading.rs` does the same around a polygon and can search for the
  height where cut equals fill. That suits a "level this site" action.
- For #2287 (draped shapes) this is the opposite case: a drape follows the
  ground, a graded street changes it.

### Drainage (#1223, #463)

- **Show where water collects.** `hydro.rs` turns terrain into a grid, finds
  hollows inside hollows, and for a given rainfall reports how full each gets and
  where it spills. For us that could show ponding on a street design.
- **It's too coarse for streets as built.** Point terrain is resampled to at most
  180 × 180 cells, 4 m by default. Kerbs and gutters need cells well under a metre
  over a small area.
- **Culverts are cut into the grid** before the water runs, so an embankment doesn't
  act as a dam. Any flow model on our streets would need the same for drains.
- **#463 asks for a drainage channel segment.** `channel.rs` has the usual shapes
  (trapezoid, rectangle, triangle, pipe, compound). We need the shape parameters,
  not the hydraulics.

### Handing a design to engineers (#1828, #2271)

- **Map coordinates are the useful idea.** The IFC export writes small local
  coordinates plus one origin in a named map projection (`IfcMapConversion`). Our
  plan export could do the same with the scene's location, so a drawing lands in
  the right place.
- **Each street element gets a class and properties,** not just a shape: terrain,
  road, pipe, parcel. #1828's named layers are the DXF version of this.
- **Read DWG in the browser.** It uses
  [`acad-ts`](https://www.npmjs.com/package/@node-projects/acad-ts), listed as MIT,
  to read and write DWG. Worth a test if users ask to import a survey or site plan.
- **The exporters themselves aren't models to copy.** See the cautions.

### Terrain files (#2090)

- **Open a remote file without a server.** Cloud-optimized GeoTIFF and COPC point
  clouds are read by URL with HTTP range requests, using `geotiff` and `copc`, and
  reprojected with `proj4`. The host must allow cross-origin requests.
- This is a "bring your own terrain" feature for one site, not a replacement for
  context tiles. Detail is cut hard: rasters to 192 samples on the long side and
  clouds to about 12,000 points.

### Checks shown to the user

The engine checks results against plain rules: finite numbers, volumes not
negative, cut minus fill equals net. The interface shows a badge. A few such checks
on a generated street (strips add up, no gaps, grade under a limit) would be cheap,
as the [bikenyc note](bikenyc.md) also suggests.

## What engineers expect

This is our judgment from reading the feature list and general knowledge of civil
workflows. We haven't asked engineers. The aim would be **a clean handoff, not
replacing their software.**

| When | What | Why |
|---|---|---|
| Early | Exports in real map coordinates, with layers and dimensions | The drawing opens in the right place in their tool |
| Early | A height profile along the street (#1930) | Ramps, drainage and earthwork depend on it |
| Early | Import of survey linework and a terrain surface | Engineers start from a survey, not from OSM |
| Later, as concept-level checks | Side slopes or walls, rough cut and fill, steep grades, ponding | Finds problems before detailed design |
| Leave to their tools | Pipe sizing, design flows, stamped sheets, land registration | Errors carry liability |

**Profile and cross slope are different things.** The profile is the slope *along*
the street. Cross slope is the slope *across* it, and crowning is one kind. Cross
slope moves water to the gutter; the profile moves it along to a drain.

**Checklist for an export that lands in the right place (#1828, #2271):**

- **Coordinates:** convert the scene's location to the local zone (US State Plane,
  for example). Suggest one and let the user change it.
- **Rotation:** true north and the zone's grid north can differ by a degree or more.
  Over 200 m, 1° moves the far end about 3.5 m.
- **Units:** set them in the file. US survey and international feet differ by 2 parts
  per million, which is several feet at coordinates in the millions.
- **A text note** giving zone, datum and units, plus "concept, not survey accurate".
  Plain DXF has no dependable standard place for the coordinate system.
- **Layer names** engineers know, such as the `C-ROAD-STRP` proposed in #1828.

A first test: export one real street, open it over a city's kerb or parcel data in
QGIS, and measure the offset. We haven't checked what coordinates our DXF export
writes today.

**Open question:** is DXF enough, or do engineers want LandXML, a common format for
moving alignments and surfaces between civil tools? GeoCAD is little guide: it sends
LandXML files to its Leica survey-point reader, which has no code for alignments or
surfaces, and we saw no LandXML export.
Ask two or three engineers before building much.

## Cautions

- **"Formal contracts" are not proofs.** The `.rattle` files are shown in the app
  and nothing compiles them. Its own README says the guarantee is the runtime check.
- **The IFC export may not validate.** It declares `IFC4` but writes `IfcRoad`, a
  class added in IFC 4.3, and its channels come out as generic proxies. Write
  `IFC4X3` if we do this.
- **The 3D Tiles export isn't placed on the globe:** one GLB, a fixed 400 m
  half-size box and no transform. It holds terrain and building models, not roads.
- **DWG and DXF R2010 lose information:** drawn lines go to height zero and their
  layers aren't written.
- **Road sections are 20 m apart** in the interface, with straight lines between,
  so tight urban curves would look faceted.
- **Terrain set-up compares every point with every other** to drop duplicates, so it
  slows sharply as points grow. Our own terrain sampling would need a grid lookup.
- **Brazilian road standards are the defaults,** and the bundled examples use
  made-up terrain and a fictitious farm. Nothing here shows use on a real project.
- **Five days old at this commit,** and growing by a large module at a time. Treat
  results as unchecked engineering.

## Not verified

- We read the code but didn't build it, run its tests or open the live app.
- We checked no formula against a textbook or another tool, and no exported IFC,
  DWG or DXF file in other software. The cautions on exports come from the code.
- We skimmed the survey and land registration code (`src/topo/`), the IFC reader
  and the 2D CAD editing.
- We didn't check the licenses of the libraries beyond `NOTICE`.

## Related

- [Cable Car Simulator](cablecar-simulator.md): street grade as one value per block.
- [Living Los Angeles](living-la.md): roads laid on terrain that isn't changed.
- [OpenGeoWorld](opengeoworld.md): draped roads and bridge decks.
- [Street Profiles](profily-ulic.md): the detailed cross-section this one lacks.
