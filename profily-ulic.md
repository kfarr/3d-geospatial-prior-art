# Profily ulic / Street Profiles (barasoukup/profily-ulic)

[Prior-art index](README.md)

- **Repo:** https://github.com/barasoukup/profily-ulic (Bára Soukupová).
  Live at https://streetspace.eu/profiles/. Shareable cuts use links like
  `#cut=lat,lon,azimuth,left,right[,way]`.
- **Read at:** `2a58630` (2026-12-18). 1,462 commits since 2026-11-06, one
  author, built with Claude Code (`CLAUDE.md`, `.claude/skills/`). The
  docs are mostly in Czech; the README is in English. We read the README,
  `docs/measuring.md`, `docs/profile-derivation.md` (steps 1–5, 11, 11b and
  the tram rules), `docs/export.md`, `docs/illustrations.md`, `docs/osm.md`,
  `docs/orthophoto.md`, `docs/editing.md` (the start), the country index
  (`docs/countries/README.md`), `app/public/streetmix.js` and the part
  types in `app/public/types.js`. We didn't run the app or its tests, or
  read the drawing code.
- **License:** **MIT** for the code (`LICENSE`, © 2026 Bára Soukupová).
  The illustrations are Streetmix's (CC BY-SA 4.0), plus the app's own
  drawings, which are MIT like the code. Data: OSM (ODbL), and city and
  state surface maps and orthophotos under their own terms, read live when
  a street is clicked (`LICENSES-AND-SOURCES.md`).
- **Shape:** plain ES modules with no build step, a small local Node server
  that caches map-service answers, packed OSM tiles on Cloudflare R2, an
  ONNX segmentation model run in the browser, and a Cloudflare Worker with
  D1 for an anonymous log of cuts.

## What it is

A Streetmix-like cross-section tool joined to a map. Click a street and it
builds the profile **from facade to facade** out of open data. You can then
view the existing state (read-only, with each part's source), edit a
proposal, compare the two, and export SVG, PNG or JSON. It covers Czechia
(deployed), and about 25 other places in development branches: most of the
EU, Switzerland, Washington, New York, San Francisco, Boston, Toronto, New
Zealand and Melbourne.

It is **the closest prior art to #2004 (OSM cross-section fidelity) and to
our "Generate Street" click-to-upgrade** (`src/tested/osm-street-import.js`,
`osm-way-tags.js`). It solves the same problem, "what is the cross-section
of this street here?", but goes much further on measured widths, and it
measures its own accuracy.

### How a profile is derived (`docs/profile-derivation.md`)

1. **Place the cut** perpendicular to the nearest OSM street axis, away
   from junctions, crossings and lane mouths. Streets under bridges and in
   tunnels are ignored. A saved link with an azimuth reopens exactly; a
   click is snapped.
2. **Where a surface map exists**, read the widths from it along the cut.
   Examples: Prague's technical map of surfaces, Vienna FMZK, Dutch BGT,
   Berlin's Straßenbefahrung, and town road inventories ("passports"). It
   gives roadway, sidewalk, cycle path, car park, tram body and greenery
   edges. The profile ends at the first building, a garden, or 22 m from
   the axis. A building a little farther away, reached only across lawns,
   paths or parking, pulls the end out to 40 m. Each side can be dragged
   between 3 and 67 m.
3. **Where none exists**, find the kerbs on the orthophoto. A 5 MB int8
   segmentation model (`app/public/ai/street.onnx`, onnxruntime-web,
   downloaded only on the first estimated cut) sees an 83.2 m orthophoto
   square at 20 cm plus eight rasterized OSM layers. It labels each pixel
   roadway, sidewalk, greenery, building or other. Across the cut, a
   majority vote of three lines 3 m apart decides every 20 cm. A cut takes
   about 0.6–0.8 s.
4. **OSM divides the roadway:** lanes per direction and `turn:lanes`
   order, `cycleway:*` (lane, soft lane, sharrow, contraflow),
   `parking:*`, `embedded_rails` and the tram line's `surface`. There are
   three kinds of tram: in a mixed lane, in a reserved lane, or on a
   separate raised body. Which one is decided by whether all of OSM's lanes
   fit next to the tracks. Sidewalk sharing comes from the axis tags
   (`segregated`, `bicycle=designated|yes`).
5. **Rules fill what no data knows,** marked as estimates:
   - Lanes are capped at 4 m (3.75 m on motorways, 4.5 m on local streets),
     and the remainder from 1 m becomes a shoulder or hatching.
   - A two-way local street splits into two lanes from 5.0 m of roadway.
   - Legal parking is inferred from traffic law where a free 3 m lane
     remains (§ 25 of Czech Act 361/2000).
   - The lane count is estimated from roadway width when OSM has none.
6. **Orthophoto lane lines** re-measure lanes and shoulders. Where the
   lines move the outer edge of a group of lanes but none are seen inside
   it, the shift is spread across the lanes, not given to the outer one.
   Berlin's 2014 marking lines are only a second layer: they can refine the
   orthophoto's lines but never outvote them.

Every rule sits behind a switch (`?off=<name>`, `flags.js`) so it can be
compared on and off.

### Part types and per-part provenance (`app/public/types.js`)

The vocabulary is richer than Streetmix's:

- **Sidewalks and paths:** `sidewalk_bikes`, `shared_path`, `platform`.
- **Cycling:** `cycle_track` (raised) versus `cycle_lane` versus
  `advisory_cycle_lane`.
- **Lanes:** `sharrow_lane`, `access_road`, `shoulder`, `bus_bike`.
- **Tram and rail:** `tram_mixed`, `tram_lane` and `tramway` (raised, with
  a bed), and `railway`.
- **Edges and uses:** `front_garden`, `outdoor_seating`, `shared_space`,
  `wall`.
- **Water management:** `swale`, `infiltration_trench`, `retention_basin`
  and underground `trench`, `tank` and `soakaway`, keyed to a Czech
  technical standard.
- **Surfaces:** `unpaved`, `sand`, `bark`.

**Every part records its source:** `dtm` (measured surface map),
`passport` (town inventory), `osm`, `data` (city open data),
`parking_data`, `orthophoto`, `estimate` or `user` (edited by hand). The
legend in the existing state shows them. This is the most granular
provenance in our prior art, and it is per segment, which is the level we
work at.

### Editing (`docs/editing.md`)

- **The existing state is read-only.** You correct data through a separate
  "Fix data" action. The proposal is always editable, and a comparison view
  shows the change in share of space ("was 28%").
- **Edits keep the street width.** "Merge with left/right" gives a part's
  width to its neighbour. Width is checked against the existing state (or
  the pre-fix measurement), and a "Balance" button gives the difference to
  the selected part or the widest one.
- **Widths are checked against design standards:** Prague's public-space
  manual, chapter C.2, with each state's norms in `countries/<ISO>.js`.
  Red means below the minimum (sidewalk 1.5 m, lane 2.5 m, cycle lane
  1.5/1.75/2 m depending on adjacent parking, parallel parking 2 m,
  perpendicular 4.5 m, double tram corridor 6.5 m). Orange means below the
  base width (sidewalk 2 m, lane 3 m and so on). Angled parking depth is
  computed from its angle.

### Export to Streetmix (`app/public/streetmix.js`, `docs/export.md`)

The converter targets Streetmix schema 35 (metric) and has tests. The
button was removed on 2026-11-08 because Streetmix's API has no CORS, so a
static site can't POST to it (streetmix/streetmix#3828). The mapping
documents where Streetmix falls short:

- A shared foot and cycle path becomes a cycle lane at sidewalk level.
- Swales become planting strips, and an infiltration trench becomes a
  median.
- A railway beside the street becomes a gravel median.
- Shared space becomes a drive lane, and water is dropped.
- Turn-lane variants are mapped from OSM `turn` values.
- Parked cars face the nearest drive lane's direction.

### Measuring accuracy (`docs/measuring.md`, `evaluation/`)

This is the most disciplined evaluation method in our prior art:

- **Ground truth is street photos** (Mapillary, and Mapy.com in Czechia).
  An LLM judge scores each cut's **composition** first (the kinds and
  order of parts), then widths, from a written brief that is itself
  calibrated (`evaluation/universal/BRIEF.md`).
- **Results by state** (2026-11-25, 467 cuts): composition agreement
  around 44–84%, mostly 55–65% (Czechia 58%, Slovakia 84%, Germany 57%).
- **Results against measured surface maps:** with OSM alone, kerbs land
  within 0.5 m 26–35% of the time; OSM plus orthophoto reaches 39–49%. The
  AI kerbs reach 42% versus 26% within 0.5 m, and 63% versus 49% within
  1 m, on four towns' road inventories. Orthophoto lane lines against 117
  hand-labelled roadways: lane boundaries within 0.3 m rose from 25% to
  39%.
- **The workflow for a change:**
  1. Put the change behind a switch.
  2. Find the affected cuts offline, with a predicate over recorded
     inputs.
  3. Run a 47-cut **control set** replayed in Node, which hashes every
     output field (about 6 s, 0 changes = OK).
  4. Run a **blind A/B** on only the changed cuts, judged by Claude
     through the API ("about a cent a cut"), with a sign test.
  5. Do a full regression only once, before deploying a series of changes.
- **Verification is scaled to the change:** trivia get unit tests only,
  and agents are capped at 2–3, on Sonnet. This was introduced after "an
  agent on Opus with the full set of measurements ran for over 40 minutes
  for a change of 35 lines".

### Data plumbing

- **OSM packed per state** (`tools/pack_osm_tiles.mjs`, format in
  `app/public/osmpack.js`): a tag dictionary, a short encoding per feature,
  each tile gzipped separately, and a two-level index, read with **HTTP
  Range requests** from one file per state on R2. Czechia is 281 MB instead
  of 1.3 GB in 246,000 files.
- The tiles keep only the tags a profile reads: zones, speeds, surfaces,
  stops, crossings, tree species, widths, kerbs, `area:highway`, and
  buildings with levels, `roof:shape`, `start_date` and material.
  Coordinates are integer deltas, and buildings are stored to 1 m. They
  are rebuilt weekly, and Overpass is not used.
- **Failure policy:** retry once, then show "Data could not be loaded",
  never an empty profile. A silent fallback copy on GitHub Pages was
  removed because it made other states read as "no data".
- **A per-country source catalogue** (`docs/countries/<ISO>.md`): for each
  state and town, its surface maps, orthophotos, road inventories, norms
  and parking law. This is the most complete "Geospatial Data Sources per
  jurisdiction" list we have seen for Europe.

## How it relates to our topics

### #2004 (cross-section fidelity) and Generate Street (#1930)

- **Measured widths beat tag inference.** Our click-to-upgrade builds the
  cross-section from OSM tags and class rules. Their numbers say OSM alone
  puts kerbs within 0.5 m only about a quarter to a third of the time. Where
  a city publishes a surface map, read it first. Otherwise the orthophoto
  (lines or the small model) roughly doubles kerb accuracy.
- **The rules are directly reusable:**
  - placing cuts away from junctions;
  - the three-way tram classification (mixed, reserved, separate);
  - the lane width cap with the remainder as a shoulder;
  - splitting a two-way street from 5 m;
  - spreading line shifts across lanes;
  - contraflow cycling tags;
  - sidewalk sharing from `segregated`/`bicycle`.

  Compare each with `src/tested/osm-street-import.js`.
- **Adopt the measurement method** for #2004: a recorded set of cuts with
  street photos, a control set hashing outputs, and a blind A/B judged by an
  LLM on only the changed cuts. It turns "does this tag rule help?" into a
  number at about a cent a cut.

### Managed streets, segments and the editor

- **The segment vocabulary is a checklist for us.** Ours (`drive-lane`,
  `bike-lane`, `bus-lane`, `sidewalk`, `divider`, rail and so on) lacks:
  - separate raised versus painted cycling;
  - advisory lanes;
  - shared foot and cycle paths;
  - the distinction between the three tram kinds;
  - front gardens;
  - sustainable drainage parts (swale, trench, basin).
- **Per-segment provenance** (`dtm`, `osm`, `orthophoto`, `estimate`,
  `user`) is the right granularity for generated managed streets. An
  imported street could show which widths are measured and which are
  guessed, and a hand edit could flip a segment to `user`.
- **Width-preserving edits and standards checks** are features our segment
  panel could borrow: merge into a neighbour, balance to the total, and
  red/orange warnings against minimum and base widths per jurisdiction.
- **Existing versus proposal versus compare** is the before/after workflow
  3DStreet users want. Here the existing state is read-only, with a
  separate "fix data" action.

### Streetmix interop

- **Their JSON could become a managed street:** our `managed-street` loads
  Streetmix URLs and `json-blob`, so a "profile JSON → managed-street JSON"
  converter would turn any click on their map into a 3D street. Their
  Streetmix mapping is a tested starting point, and their part types show
  where our types would need to grow.
- **The CORS block on Streetmix's API** (streetmix/streetmix#3828) affects
  anyone posting from a static site. It's worth knowing before we rely on
  that path ourselves.

### #2090 (context tile layers)

- **One packed file per region, read by HTTP Range,** with a tag
  dictionary and per-tile gzip. This is a home-grown PMTiles-like format,
  and more evidence for one versioned archive per source instead of
  hundreds of thousands of files.
- **Keep only the tags you read:** a 4–5× size cut at no loss to the
  product.

## Cautions

- Docs and rules are mostly Czech. The README is in English, and the
  English IDs are documented in `docs/english-ids.md`.
- The illustrations are Streetmix's (CC BY-SA 4.0, share-alike), separate
  from the MIT code.
- Most states are on undeployed branches. The accuracy figures cover the
  states measured on 2026-11-25, and most sources are queried live from
  third-party map services with their own terms and outages.
- The judge is an LLM looking at photos: useful for A/B sign tests, but
  their own notes show judge noise of a few points.

## Not verified

- We didn't run the app, the model or the evaluation harness. All accuracy
  figures are the repo's.
- We didn't read the drawing code (`app/public/draw/`), the house elevation
  generator (`house-looks*.js`) or most per-country files.

## Related

- strassenraumkarte (#2004, #2005): the OSM lane model this extends with
  measured surfaces.
- [LocationQuest](locationquest.md): a "source values versus rendering
  values" table. This repo does the same thing per segment.
- [Valdrada](valdrada.md): an official centreline file outranking OSM, the
  New York equivalent of a surface map.
