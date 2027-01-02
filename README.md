# 3D geospatial prior art

Research notes on external projects that inform [3DStreet](https://github.com/3DStreet/3dstreet)'s geospatial work.
Moved here from `docs/prior-art/` in the 3DStreet repo on 2026-12-19.

**Reading these notes:** a bare issue number such as #2090 means a
[3DStreet issue](https://github.com/3DStreet/3dstreet/issues), and paths such as `src/tested/osm-street-import.js`
are in the 3DStreet repo, as of the date each entry was read.

3DStreet: [codebase guide](https://github.com/3DStreet/3dstreet/blob/main/CLAUDE.md) · related:
[streets and geospatial guidance](https://github.com/3DStreet/3dstreet/blob/main/docs/agent-context/streets-and-geospatial.md),
[OSM street LOD roadmap](https://github.com/3DStreet/3dstreet/blob/main/docs/osm-street-lod.md)

Research notes on other people's (and our own side-project) pipelines that
solve a piece of the "open data → editable digital twin" problem. Each entry
records what the project is, its license, the exact commit we read, and which
3DStreet issues each lesson feeds. They are reference material, not
dependencies: nothing here is imported, and copying code from any of them
needs a license check first (our code is AGPL-3.0).

## Start here

- **[Why is everyone building the same city?](the-same-city.md)** What these projects
  have in common, and which parts could be shared.

## Can we use the code?

3DStreet is AGPL-3.0. This is our reading of each license, not legal advice. Data and
art often have other terms than the code, so check the project's note before copying.

| | Projects |
|---|---|
| 🟢 **Yes**, keep their notice | **MIT:** Living Boston, Living Los Angeles, Valdrada, OpenGeoWorld, Slop New York, LocationQuest, Open Cambridge, Open Medford, Open Somerville, Open Arlington, Open Brookline, zoningviz, Street Profiles, Moveet, fable51-worlds, japan-rail-sim, GeoCAD Civil, OpenStreet3D (code only) · **Apache-2.0:** strassenraumkarte · **AGPL-3.0:** bartsim |
| 🟡 **Ask first** | **Non-commercial data:** OpenStreet3D's scans, layers and 3D model (CC BY-NC) · **License unclear:** procedural-tokyo and Cable Car Simulator (named in `package.json`, no LICENSE file) · buildings-generator (none stated in the README) |
| 🔴 **No**, ideas only | bikenyc (its map tables are ODbL), SanFrancisco, Zurich, live, Teleoperator |

**Map data:** nearly all of them contain OpenStreetMap data, so a compiled city is
usually ODbL: credit it, and keep any database you publish from it open.

## Index

Grouped by what a project is for. **↳ marks a fork or direct descendant** of the row
above. Full license terms, data terms and what we didn't check are in each note.

### City families: Living X and Open X

Two families with unrelated code and the same idea: **one shared base, and each place
adds its own data.** *Living* cities started as an engine and lean towards a live,
game-like metro. *Open* cities started as one civic model, Cambridge, whose neighbours
are now turning it into an engine; they lean towards public records with a source for
each. [What this means for a shared base](the-same-city.md#the-counter-example-no-ai-per-city).

| Project | What it is | Code | Read at | Feeds |
|---|---|---|---|---|
| [Living Boston](living-boston.md) ([repo](https://github.com/RealMithrandir/living-boston)) | miniature metro on live public data; engine plus a folder per city | 🟢 MIT | `a0ba8ba` (2026-12-13) | #2090, #2083, #1744, play mode, rendering |
| ↳ [Living Los Angeles](living-la.md) ([repo](https://github.com/GeorgePosey/living-LA)) | adds building parts, roads on drawn terrain, level bridge decks | 🟢 MIT | `e21eac1` (2026-12-22) | #2083, #1930, #2004, #2090 |
| ↳ other Living cities | 64 projects on the [Living World](https://world.pja.fyi) list, most on this engine | varies | list of 2026-12-25 | not read one by one |
| [Open Cambridge](open-cambridge.md) ([repo](https://github.com/burhanazeem/open-cambridge)) | civic model of Cambridge, MA: zoning, lots, traffic, with a source per claim | 🟢 MIT; city 3D models unclear | `bb36da9` (2026-12-27) | #2083, #1744, #1784, #2004, #2090, scenarios |
| ↳ [Open Medford](open-medford.md) ([repo](https://github.com/natea/OpenMedford)) | makes Open Cambridge reusable: a profile per city, statewide data | 🟢 MIT; some city data unclear | `c8ad454` (2026-12-30) | #2090, #2083, #1744 |
| ↳ [Open Somerville, Arlington, Brookline](open-medford.md) | two built on Open Medford, one (Brookline) separate code; better street widths from OSM | 🟢 MIT | `38d0a5c`, `5ef2820`, `9f5bb56` (2026-12-31) | #2004, #1930, #2083, #2090 |

### Other city engines

| Project | What it is | Code | Read at | Feeds |
|---|---|---|---|---|
| [Valdrada](valdrada.md) ([repo](https://github.com/mkturkcan/valdrada)), formerly BoundlessNYC | New York compiled from city records, for simulation and rendering | 🟢 MIT | `f453c1d`, `bef9783` (2026-10-09) | #2090, #1930, #2004, #2083, play mode, AI rendering |
| ↳ [procedural-tokyo](procedural-tokyo.md) ([repo](https://github.com/jeantimex/tokyo)) | Tokyo driving game on Valdrada's architecture (its own code) | 🟡 MIT, no LICENSE file | `5a42b00` (2026-10-04) | #1930, #2004, #2083, #2090 |
| [OpenGeoWorld](opengeoworld.md) ([repo](https://github.com/perezjoan/opengeoworld)) | any place up to 1 km, built live in the browser; exports GLB and 3D Tiles | 🟢 MIT | `2c42aa2` (2026-11-25) | #2083 roofs, #1930, #2004, #2090, exports |

### One-city worlds: ride, drive or explore

| Place | Project | What it is | Code | Read at | Feeds |
|---|---|---|---|---|---|
| New York | [bikenyc](bikenyc.md) ([site](https://bikenyc.netlify.app/)) | rideable Manhattan; every street is a list of measured strips | 🔴 none; tables ODbL | build of 2026-12-22 | #2004, #1930, #2090, #2083, play mode |
| New York | [Slop New York](slop-newyork.md) ([repo](https://github.com/mrdoob/slop-newyork)) | drivable Manhattan; real streets, invented buildings | 🟢 MIT | `1b54e16` (2026-10-24) | #2090, #2083, #2004, #1930, play mode, rendering |
| San Francisco | [SanFrancisco](sanfrancisco-webgpu.md) ([repo](https://github.com/ericrius1/SanFrancisco)) | multiplayer open world on WebGPU; whole city in 14 MB | 🔴 none | `696f7f7` (2026-10-01) | #2090, #2083, play mode, rendering |
| San Francisco | [Teleoperator](teleoperator.md) ([game](https://mindblown.ai/games/teleoperator)) | robotaxi game matched to photos by an agent | 🔴 closed | game page (2026-10-13) | #2090, #2083 (cautionary) |
| San Francisco | [Cable Car Simulator](cablecar-simulator.md) ([repo](https://github.com/RaemondBW/cablecar-simulator)) | cable car game built from a typed list of cross streets | 🟡 ISC, no LICENSE file | `e9e563f` (2026-12-16) | #2083, #1930 (grade), play mode |
| Bay Area | [bartsim](bartsim.md) ([repo](https://github.com/eddyzow/bartsim)) | train simulator; the best rules here for painting OSM streets | 🟢 AGPL-3.0 | `7bae3a7` (2026-12-27) | #2004, #1930, #2083, play mode |
| Zurich | [Zurich, live](zurich-live.md) ([repo](https://github.com/heynish/zurich-live)) | ride in live weather; OSM streets with measured width and offset | 🔴 none | `6a1e800` (2026-12-29) | #2004, #1930, #2090, #2083, play mode |
| Seoul, Gwangju | [LocationQuest](locationquest.md) ([repo](https://github.com/gelb2/LocationQuest)) | abandoned location game; fact tiles by building ID, photo checks that failed | 🟢 MIT | `a683d7b` (2026-12-16) | #2090, #2083, #1744, #1930 (cautionary) |

### Planning and civic tools

| Project | What it is | Code | Read at | Feeds |
|---|---|---|---|---|
| [zoningviz](zoningviz.md) ([repo](https://github.com/kfarr/zoningviz)) | parcel redevelopment simulator; 3DStreet proof of concept | 🟢 MIT | `a6bc1aa`, `d07699a` | #1784, #1744, #2083, #2090 |
| [GeoCAD Civil](geocad-civil.md) ([repo](https://github.com/sandrolaudares/geocad-civil)) | civil engineering CAD in the browser: road grades, side slopes, drainage, IFC | 🟢 MIT | `35b1600` (2027-01-01) | #1930 (grade), #1828, #2271, #1223, #463, #2090 |

### Building blocks: one piece of the problem

| Piece | Project | What it is | Code | Read at | Feeds |
|---|---|---|---|---|---|
| Streets | [Street Profiles](profily-ulic.md) ([repo](https://github.com/barasoukup/profily-ulic)) | click a street, get its cross-section with a source per part | 🟢 MIT; drawings CC BY-SA | `2a58630` (2026-12-18) | #2004, #1930, Streetmix interop |
| Streets | [OpenStreet3D](openstreet3d.md) ([repo](https://github.com/roadgnar/openstreet3d)) | street scans in parts of 65 US cities, plus federal LiDAR for most US streets read in the browser | 🟢 MIT; 🟡 own data CC BY-NC | `cf3042e` (2026-12-31) | #2090, #2004, #1930, #1828, #1223 |
| Streets | [strassenraumkarte](https://github.com/osmberlin/strassenraumkarte) | Berlin street-space map; lane model per OSM way | 🟢 Apache-2.0 | see the issues | #2004, #2005 (research is in those issues) |
| Rail | [japan-rail-sim](https://github.com/alzin/japan-rail-sim) | track, sleeper and catenary dimensions | 🟢 MIT | see the issue | #2004 rail fidelity |
| Traffic | [Moveet](moveet.md) ([repo](https://github.com/ivannovazzi/moveet)) | believable traffic and signals from plain OSM tags | 🟢 MIT | `17ef6b0` (2026-12-26) | play mode traffic, #2004, #1930, #2090 |
| Buildings | [fable51-worlds](fable51-worlds.md) ([repo](https://github.com/PhiloLabs/fable51-worlds)) | agents author a place and fix it against photos | 🟢 MIT | `d240284` (2026-09-08) | #2083, #2090 |
| Buildings | ↳ [buildings-generator](buildings-generator.md) ([repo](https://github.com/akbartus/buildings-generator)) | a model fills in a recipe per building; code builds it | 🟡 not stated | README only | #2083, #2090, #1744 |

## The pattern they converge on

Every pipeline that turns open data into a browsable or editable city has an
**offline step between the raw source and the client**. Querying the source
(Overpass, a city's ArcGIS server, PLATEAU CityGML) once per object at
runtime does not scale past a single click (see #2005 and the Overpass
measurements in [geospatial-2d-25d-upgrade-plan.md](https://github.com/3DStreet/3dstreet/blob/main/docs/geospatial-2d-25d-upgrade-plan.md)):

```
source adapter        →  normalized facts           →  streamable tiles      →  client hydrates on demand
(one per city/source)    (canonical table)              (derived, on a CDN)      (hover, pick, generate)
```

- zoningviz: `jurisdictions/<city>.py` → `sf_parcels.parquet` → (planned) PMTiles
- strassenraumkarte: osm2pgsql flex + `lanes.lua` → PostGIS → vector tiles
- Valdrada (formerly BoundlessNYC): NYC Open Data + OSM gap-fill → (in memory) → `CTL1` binary tiles (512 m near, 2,048 m far)
- procedural-tokyo: PLATEAU/OSM/GSI fetchers → (in memory) → `TKY1` binary tiles
- slop-newyork: CSCL/NYC Parks/OSM → (in memory) → one 1.1 MB generated module, no tiles (buildings aren't data, so the facts stay small)
- Living Boston: I3S/LiDAR/OSM/Overture (or worldwide OSM/Overture/Terrarium) → (in memory) → `LBT2` binary tiles (1 km near, 4 km far), plus fact layers beside them keyed by tile and position (parcel records, years); Living Los Angeles is the same engine on the worldwide recipe
- LocationQuest: building register/OSM/Overture/Copernicus → (in memory) → per-tile JSON fact layers keyed by official building ID, content-hashed, meshes built in the client; the shape #2090 proposes
- bikenyc: OSM/Overture/NYC Open Data → (compiler not public) → `FWC3` columnar fact packs (1 km, sliced by 128 m tile) plus one city-wide street graph with a cross-section per edge, meshes built in the client; close to what #2090 proposes
- Moveet: Geofabrik OSM extract → (`osmium` clip and filter) → one GeoJSON road network per city, plus z14 JSON building tiles (geometry and height only, no IDs); the lane and signal rules run when the simulator loads the network
- Open Cambridge: City GIS/assessor/USGS lidar → committed CSV and GeoJSON tables keyed by snapshot and row → static bundles for the walk, plus an exporter to 256 m GLB + JSON tiles
- Open Medford, Somerville, Arlington: MassGIS/USGS lidar/OSM/town GIS, listed with checksums in one profile per city → committed CSV and JSON tables → 1,000 ft walk tiles
- bartsim: OSM/Overture/USGS lidar and aerials → per-tile files of measured streets, buildings and trees (not published) → glTF models built in Blender, loaded by distance along the track; finished geometry, not facts, reaches the client
- Zurich, live: swisstopo/canton survey/city data/OSM → (compiler not public) → 200 m tiles of finished meshes for the centre, plus 2 km street fact tiles keyed by OSM way ID for the canton, painted in a browser worker; both approaches in one app
- OpenStreet3D: Cyvl street scans → (pipeline not public) → one GeoJSON file per layer per city, plus LiDAR tiles, some streamable. For other US streets there is no step of its own: the browser reads the federal LiDAR archive, which is already tiled, for an 80 m circle
- OpenGeoWorld (the exception): no offline step, because the radius is capped at 1 km and the visitor waits 4–8 s; the browser fetches IGN/OSM vector tiles/DEMs directly → (in memory) → one GLB per place

**The expensive alternative: a visual feedback loop.** fable51-worlds builds a
twin by having agents author each place, render it, compare it with
photographs and fix it in rounds. It works, but it is laborious (each round
costs screenshots and several reviewer agents' tokens) and lands at similar or
lower fidelity, with its worst errors up close. The reusable value turned out
to be the generators, which became buildings-generator: there the model only
fills in a JSON recipe per building, once, and a parametric kernel builds it on
measured footprints and heights. Spend agent effort on generators run over
data, constrain models to emitting parameters, and keep visual comparison as a
QA tool. See
[fable51-worlds](fable51-worlds.md). [LocationQuest](locationquest.md) is
the same lesson measured: checking each building against photos passed 5 of
5,103 around Namsan before its developer stopped.

3DStreet's version of this is proposed as **context tile layers**
([#2090](https://github.com/3DStreet/3dstreet/issues/2090)): facts live in streamable tiles keyed by
stable IDs, and scenes store only user intent (references by ID plus
overrides).

## To add
* DriveBoston - https://github.com/markleary/drive-boston (207 km² driving game on city curb and sidewalk data; own engine, no LICENSE file)
* Roam Here - https://github.com/ivo/roamhere (directory of 900 browser worlds as JSON, CC0; a list to search, not a project to read)
* GMNS - https://zephyr-data-specs.github.io/GMNS/spec/node/
* OpenSidewalks - https://tcat.cs.washington.edu/opensidewalks/
* FableFlight - https://github.com/FableFlightTeam/FableFlight (Rust, MIT; bridge heights without deck data, facade types; cited in [LocationQuest](locationquest.md))

## Adding an entry

- Put the row in the group that fits, next to projects for the same place. If it's a
  fork or direct descendant, put it under its parent with ↳.
- **A new city on an engine we already list doesn't get its own entry.** Add one only
  if it changes the engine, and then note just the changes.
- Mark the code 🟢 yes, 🟡 ask first or 🔴 ideas only, and add the project to
  "Can we use the code?". Keep the row to one line; detail belongs in the note.
- Pin the commit SHA you read; young repos change daily and file links rot.
- Record the license as found (a `package.json` field without a LICENSE file
  is worth noting).
- Organize lessons by the 3DStreet issue or phase they inform, not as a tour
  of the other repo.
- Say what you did not verify (for example, a pipeline you read but did not run).
- Link the 3DStreet issue back here with a short cross-reference comment, so
  the issue body stays a spec rather than a research dump.
- Point 3DStreet paths at the repo (`https://github.com/3DStreet/3dstreet/blob/main/...`),
  not at relative paths: the two repos live apart.
