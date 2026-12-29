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

#### To add: 
* GMNS - https://zephyr-data-specs.github.io/GMNS/spec/node/
* OpenSidewalks - https://tcat.cs.washington.edu/opensidewalks/
* FableFlight - https://github.com/FableFlightTeam/FableFlight (Rust, MIT; bridge heights without deck data, facade types; cited in [LocationQuest](locationquest.md))


## Index

| Project | What it is | License | Read at | Feeds |
|---|---|---|---|---|
| [jeantimex/tokyo](https://github.com/jeantimex/tokyo) ("procedural-tokyo") | three.js driving game: PLATEAU + OSM + GSI compiled offline into binary 256 m tiles, procedural detail in the client | MIT per `package.json` (no LICENSE file yet) | `5a42b00` (2026-10-04) | #1930, #2004, #2083, #2090; [notes](procedural-tokyo.md) |
| [kfarr/zoningviz](https://github.com/kfarr/zoningviz) | parcel redevelopment simulator: per-city adapter → normalized parcel parquet → Monte Carlo; 3DStreet POC | MIT | `a6bc1aa` (main), `d07699a` (`poc/3dstreet-integration`) | #1784, #1744, #2083, #2090; [notes](zoningviz.md) |
| [osmberlin/strassenraumkarte](https://github.com/osmberlin/strassenraumkarte) | Berlin street-space micromap: osm2pgsql + `lanes.lua` lane model per way + PostGIS | Apache-2.0 | see the issues | #2004, #2005 (the research lives in those issue bodies) |
| [PhiloLabs/fable51-worlds](https://github.com/PhiloLabs/fable51-worlds) | agent swarms build a city twin as Three.js code, refined by a visual loop against photos with reviewer agents | MIT | `d240284` (2026-09-08) | #2083, #2090; [notes](fable51-worlds.md) |
| [akbartus/buildings-generator](https://github.com/akbartus/buildings-generator) | builds a real place's buildings: OSM footprints + lidar heights + a vision model filling a JSON recipe per building from Mapillary photos → parametric kernel (`3d/mesh/archkit.js`); grew out of fable51-worlds | see the notes | README only (repo not readable from our session) | #2083, #2090, #1744; [notes](buildings-generator.md) |
| [alzin/japan-rail-sim](https://github.com/alzin/japan-rail-sim) | rail sim; track profile, sleeper and catenary dimensions | MIT | see the issue | #2004 rail fidelity |
| [mkturkcan/valdrada](https://github.com/mkturkcan/valdrada) (Valdrada, formerly BoundlessNYC) | four NYC boroughs compiled from municipal records (footprints joined to PLUTO by BBL, CSCL centrelines, city registries) into `CTL1` tiles; traffic, perception ground truth, CARLA-style API; OpenUSD export rendered in Blender Cycles and Unreal Engine 5; the architecture procedural-tokyo follows | MIT code; compiled city ODbL | `f453c1d` (v0.2.1), `bef9783` (v0.3.1, 2026-10-09) | #2090, #1930, #2004, #2083, play mode, AI rendering; [notes](valdrada.md) |
| [ericrius1/SanFrancisco](https://github.com/ericrius1/SanFrancisco) | open-world multiplayer San Francisco on three.js WebGPU: OSM + DEM → 800 m GLB tiles (quantized, meshopt; 14 MB gzipped for the city), CityGen buildings with OSM IDs, per-building "alive" texture, film-style post chain | **none** (all rights reserved) | `696f7f7` (2026-10-01) | #2090, #2083, play mode, rendering; [notes](sanfrancisco-webgpu.md) |
| [mrdoob/slop-newyork](https://github.com/mrdoob/slop-newyork) | drivable 1:1 Manhattan on three.js WebGPU: CSCL centrelines, NYC Parks and OSM compiled into one 1.1 MB module; blocks are what's left after stamping roadways at curb width; every building procedural by neighbourhood profile; IDM traffic on a lane graph derived from the built curbs | MIT code; NYC Open Data + OSM (ODbL) | `1b54e16` (2026-10-24) | #2090, #2083, #2004, #1930, play mode, rendering; [notes](slop-newyork.md) |
| [perezjoan/opengeoworld](https://github.com/perezjoan/opengeoworld) (OpenGeoWorld) | any place on Earth (≤ 1 km radius) built live in the browser from open data, no server or key: IGN/OSM vector tiles/DEMs/orthophotos → pitched roofs (lower envelope of planes), terrain-draped road and sidewalk ribbons, bridge-deck graph solve, quay walls → one GLB with georeference and per-value provenance (also GeoJSON, 3D Tiles); walkable on the awe engine | **MIT** (code); generated facade tiles free to reuse; data IGN Etalab 2.0 / OSM ODbL | `2c42aa2` (v1.0.1, 2026-11-25) | #2083 roofs, #1930, #2004, #2090, exports; [notes](opengeoworld.md) |
| [RealMithrandir/living-boston](https://github.com/RealMithrandir/living-boston) (Living Boston) | metro Boston on live public data in three.js: official I3S model + LiDAR (or worldwide OSM/Overture) baked into `LBT2` tiles, with separately versioned side layers (parcel records, year per vertex, approved projects, overlays); engine/city-folder split, typed source registry, `basis` on every live item | **MIT** code; tile package ODbL | `a0ba8ba` (2026-12-13) | #2090, #2083, #1744, play mode, rendering; [notes](living-boston.md) |
| [GeorgePosey/living-LA](https://github.com/GeorgePosey/living-LA) (Living Los Angeles) | fork of Living Boston for Los Angeles (2.26 million buildings, worldwide OSM/Overture/Terrarium bake); the new parts are the engine fixes it needed: `building:part` with outline suppression, roads laid on the drawn terrain triangles, bridge decks held between their ends | **MIT** code; data per source (TomTom terms rule out a public server) | `e21eac1` (2026-12-22), forked at `a0ba8ba` | #2083, #1930, #2004, #2090, data sources; [notes](living-la.md) |
| [gelb2/LocationQuest](https://github.com/gelb2/LocationQuest) | abandoned Korean location game whose 3D map of Gwangju and Seoul survives: official building register + OSM/Overture baked into 960 m tiles of seven content-hashed JSON fact layers (source ID and `heightQuality` per building), geometry built in the client; failed on per-building photo verification (5 of 5,103 passed) | **MIT** code; data per source, OSM/Overture ODbL | `a683d7b` (2026-12-16) | #2090, #2083, #1744, #1930 (cautionary on per-building matching); [notes](locationquest.md) |
| [RaemondBW/cablecar-simulator](https://github.com/RaemondBW/cablecar-simulator) | first-person SF cable car game in three.js: no GIS input; each route is a hand-typed list of cross streets with USGS-derived grades, integrated into one arc-length corridor that carries track, switches, seeded street-frontage buildings, `(s, offset)` traffic and signals | ISC per `package.json` (no LICENSE file); audio CC BY/CC0 | `e9e563f` (2026-12-16) | #2083, #1930 (grade), play mode; [notes](cablecar-simulator.md) |
| [barasoukup/profily-ulic](https://github.com/barasoukup/profily-ulic) (Street Profiles) | click a street on the map, get its cross-section facade to facade: city surface maps first, else orthophoto kerbs (5 MB ONNX model in the browser), then OSM tags and rules; per-part source, standards checks, tested Streetmix export; accuracy measured against street photos by blind LLM-judged A/B | **MIT** code; Streetmix illustrations CC BY-SA 4.0 | `2a58630` (2026-12-18) | #2004, #1930 Generate Street, managed-street editor, Streetmix interop; [notes](profily-ulic.md) |
| [Ride a bike through New York](https://bikenyc.netlify.app/) (bikenyc) | rideable Manhattan on three.js WebGPU, built by 100+ agents: OSM + Overture + NYC Open Data compiled into columnar fact packs (1 km packs of 128 m tiles, 13.8 MB); every street edge carries an ordered cross-section of measured strips, every building has two bits of confidence per attribute; geometry built in the client | **none** for code (no public source); map tables ODbL, bike stations excluded | deployed build of 2026-12-22 (no repo) | #2004, #1930, #2090, #2083, play mode; [notes](bikenyc.md) |
| [ivannovazzi/moveet](https://github.com/ivannovazzi/moveet) (Moveet) | fleet simulator that gets believable traffic from plain OSM tags: signal plans derived from geometry as a pure function of time, IDM following, gridlock breaking, vehicles simulated on the centreline and offset into lanes for drawing, drive side looked up by location; deck.gl map | **MIT** code; bundled map ODbL | `17ef6b0` (v0.3.0, 2026-12-26) | play mode traffic, #2004, #1930, #2090; [notes](moveet.md) |
| [burhanazeem/open-cambridge](https://github.com/burhanazeem/open-cambridge) (Open Cambridge) | civic rebuild of Cambridge, MA by about 20 people and their coding agents: dated snapshot of parcels, footprints and street polygons → walkable three.js city, zoning envelopes from a rules table, lidar-first building kit where a vision model only reads pixels, traffic replayed from counts, parking from leftover kerb; every part and claim carries its source | **MIT** code; City 2D data PDDL; City 3D models unclear | `bb36da9` (2026-12-27, four days old) | #2083, #1744, #1784, #2004, #2090, scenarios; [notes](open-cambridge.md) |
| [eddyzow/bartsim](https://github.com/eddyzow/bartsim) (BART Simulator) | browser train simulator of BART's Red Line whose scenery pipeline paints whole streets from OSM: ways joined into roads, divided halves paired, turn pockets, tapers, continuous dashes, and a linter that counts striping faults; lidar roofs, clock-driven signals | **AGPL-3.0-only** code (same family as ours); 3D models and many sounds excluded; OSM/Overture ODbL | `7bae3a7` (2026-12-27, one squashed commit) | #2004, #1930, #2083, play mode; [notes](bartsim.md) |
| [heynish/zurich-live](https://github.com/heynish/zurich-live) (Zurich, live) | ride through Zurich in its current weather: baked 200 m tiles for the centre, and for the whole canton 2 km street fact tiles painted in the browser, where each OSM way carries a carriageway width and a sideways offset (apparently measured for 75% of them); facade recipes measured from the city's photo model | **none** (minified build and data only, no source); data per source, OSM ODbL | `6a1e800` (2026-12-29) | #2004, #1930, #2090, #2083, play mode; [notes](zurich-live.md) |
| [Teleoperator](https://mindblown.ai/games/teleoperator) (Mindblown) | the r/threejs "real SF city on WebGPU" robotaxi game: OSM layout, procedural components, look matched to reference photos by an agent | closed; no source | game page and Reddit thread (2026-10-13) | #2090, #2083 (cautionary); [notes](teleoperator.md) |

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
- bartsim: OSM/Overture/USGS lidar and aerials → per-tile files of measured streets, buildings and trees (not published) → glTF models built in Blender, loaded by distance along the track; finished geometry, not facts, reaches the client
- Zurich, live: swisstopo/canton survey/city data/OSM → (compiler not public) → 200 m tiles of finished meshes for the centre, plus 2 km street fact tiles keyed by OSM way ID for the canton, painted in a browser worker; both approaches in one app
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

## Adding an entry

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
