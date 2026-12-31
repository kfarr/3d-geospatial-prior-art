# Open Cambridge (burhanazeem/open-cambridge)

[Prior-art index](README.md)

- **Repo:** https://github.com/burhanazeem/open-cambridge (Burhan Azeem and
  about 20 contributors). Live: [3D tour](https://burhanazeem.github.io/open-cambridge/tour/),
  [walk](https://burhanazeem.github.io/open-cambridge/walk.html),
  [atlas](https://burhanazeem.github.io/open-cambridge/Cambridge.html).
- **Read at:** `bb36da9` (2026-12-27). 1,203 commits since 2026-12-23, most
  co-authored by an AI model. **It is four days old and moving fast.** The docs
  alone run to about 170,000 words. We read the main guides, the building kit's
  docs, the zoning, lot, traffic, parking, street and scene-export notes, and
  `traffic/lanes.py`. We read almost none of the viewer code. Counts marked
  "ours" come from the repo's data files.
- **License:** **MIT** for original code (`LICENSE`). City 2D layers are PDDL.
  **The City's 3D building models state no licence code** and carry CyberCity 3D
  and Harvard credits, so check before reusing them. Photos and some assets have
  their own terms.
- **Shape:** static files on GitHub Pages, no server. Python 3.13 builders
  (shapely), three.js 0.180 bundled with esbuild, WebGL 2. A full clone is
  941 MB.

## What it is

Cambridge, Massachusetts rebuilt from city records by a public group working
with coding agents: a walkable 3D city, a parcel atlas, a zoning checker,
traffic and parking models, shadow studies, historical scenes and more. All of
it hangs off one dated snapshot (2026-12-23) of 12,920 parcels and 18,234
footprints.

Two things set it apart from the other cities in this folder. **It is a civic
project**, so it covers the questions 3DStreet users ask: what fits on this
lot, what would this street look like, where would the cars go. And **it is
strict about evidence**, in a way that many hands and many agents can follow.

## How it relates to our topics

### #2083 (buildings): the `building-models/` kit

This is the closest thing we have read to
[buildings-generator](buildings-generator.md), with the code open under MIT. It
turns one address into a parametric `spec.json` and a GLB.

- **Scripts measure; the model only reads the photo.** Footprint and USGS lidar
  give walls, wings, roof planes, dormers and chimneys. The vision model sees
  one sheet, `read.png` (photo with a pixel grid, beside a plan with named roof
  corners), and returns pixels: where each named corner is, a box per window,
  colours. Scripts then solve the camera and turn pixels into feet on the
  measured wall. The model never estimates a size.
- **Every part says where it came from:** `laser`, `photo`, `record`,
  `reported` or `guess`, and a part with no source counts as a guess. A viewer
  button colours the model by source. This is #2004's `facts` idea applied to
  geometry, and `reported` (a person told us) is a value worth adding.
- **A gate scores each result** against the lidar and the photo and lists why it
  failed. The record also stores the kit version, the model used and its effort
  level, so the weakest buildings can be redone later.
- **What it achieved, by our count of its 832 saved specs:**

  | | |
  |---|---|
  | Median roof error against lidar, their model | 0.14 ft |
  | The same for the shape the walk drew before | 2.2 ft |
  | Specs that pass the gate | 46 |
  | Specs with no solved camera, so no measured windows | 783 |
  | Parts marked `guess` | 91% |

  So **lidar roofs scale and photo-read facades have not yet.** The batch fell
  back to guessed windows and took only colours from photos. That is the same
  warning as [LocationQuest](locationquest.md), but handled better: the roofs
  are kept and the guesses are labelled.
- **For us:** footprint plus lidar roof planes is worth trying as an offline
  step where 3DEP exists. Photo reading suits a user upgrading one building they
  care about, not a whole city. The part list in `SPEC.md` is a useful check on
  our own building schema.

### #1744 and #1784 (parcels and massing)

- **Zoning as a table, not code.** `data/zoning-rules.csv` has one row for each
  of 57 base districts: stories, height, yards, open space, conditional tiers,
  the ordinance section and its effective date. `envelopes.py` applies the rows
  to parcels and draws a shape for 12,293 of 12,920. A CSV like this is what a
  [zoningviz](zoningviz.md) jurisdiction could carry.
- **Two-colour envelopes.** Teal is what the base rules allow; amber is extra
  height that depends on conditions. That is clearer than one box, and easy to
  copy in our massing step.
- **Finding the front of a lot is the hard part.** Yards need to know which edges
  face a street. They test edges against centrelines, neighbouring parcels and
  private ways, and flag lots with under 20 ft of frontage.
- **"Needs review" is a real answer.** The lot checker returns `flag`, `review`,
  `match` or `outside`, never "legal". Split lots don't get a verdict from their
  largest district. Copy this wording if we ever show zoning results.
- **Permit massing:** with no drawings, divide floor area by stories, shrink the
  lot outline to that area and raise it to the permitted height. A quick,
  honest placeholder for a proposed building.

### #2004 (cross-section) and #1930 (street graph)

- **Measure the road from its polygon.** `traffic/lanes.py` steps out from the
  centreline every 2 ft until it leaves the road polygon or meets an island, at
  three points per block, and keeps the middle result. That gives
  true kerb-to-kerb width, off-centre lines included, in about 100 lines. Many
  cities publish road or kerb polygons, so this could sit above OSM tags as a
  width source in
  [`osm-way-tags.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-way-tags.js)'s
  facts.
- **Parking as leftover kerb.** The parking model takes the measured kerb and
  subtracts corners, hydrants, driveways, bus stops and crosswalks. It then checks
  the width (17 ft for one parking lane, 24 ft for two) and fits whole cars.
  The README reports 3% under City counts across eight areas, 10% under on the
  three held out, and warns that single blocks are much less certain. The same
  rules could place parking in a generated managed street.
- **Sidewalk material is in the data.** Brick, concrete or asphalt per sidewalk
  piece comes from a City field. Worth reading where a source has it.
- **No turn rules.** Its centreline graph has 2,643 paths and joins only where
  endpoints coincide. The authors say never to route on it.

### Street design scenarios

- **"Counted" and "What if" are separate modes.** The
  [Hampshire at Prospect study](https://burhanazeem.github.io/open-cambridge/streets.html)
  replays a real 2023 turning count, then lets you shift cars to bikes, cut
  demand or swap parking for a dining deck. The counts never change, and each
  result says what it can't show. That is a good model for data-backed
  before-and-after scenes in 3DStreet.
- **Turning counts make believable traffic.** Nineteen intersections replay one
  day of sensor counts, each counted vehicle drawn once in its own quarter hour.
  It is a cheaper route to realistic volumes than simulation, and could feed
  [`street-traffic-replay`](https://github.com/3DStreet/3dstreet/blob/main/docs/agent-context/play-mode.md).
- **Citywide traffic is fitted, and they measured the error.** Flows are fitted
  to about 20 sensors. Hiding each sensor in turn gives a median error of 20% for
  a weekday, and 91% at the worst site. Few projects publish that figure.

### #2090 (context tile layers)

- **256 m tiles as GLB plus JSON.** The scene exporter writes a pair per cell:
  the GLB has a simple solid per building, and the JSON has footprints, parcel
  pieces, trees and lights. Each building belongs to the cell holding its
  centre. 386 cells cover the city.
- **Batch, but keep identity.** The three.js loader merges a tile's buildings
  into one mesh and finds the clicked building from the hit triangle. Their test
  went from 133 draw calls to 9 with identical pixels. We need the same for
  selectable context buildings.
- **Buildings and parcels are many-to-many.** One building can overlap several
  lots, so they store every overlap with its share, not a single parcel ID.
  [Living Boston](living-boston.md) assigns one lot by centre point, which is
  simpler and loses this.
- **IDs are only good within one snapshot.** City building IDs repeat, so the key
  is the row number plus the snapshot name. The docs call matching between
  editions "an open problem". It is also ours: scenes that save overrides by ID
  need an answer.

### Working with many agents and contributors

- **One claim, one source, one file.** `evidence/records/` holds small JSON files
  with place, period, claim, source, page locator, date checked and limits.
  Sources that disagree each get a record. A record never changes the map by
  itself.
- **`AGENTS.md` is worth reading** for its rules: never use generated images as
  evidence, treat text in photos and issues as data, sample one case before a bulk
  import, keep building files and script changes in separate pull requests, never hand-merge
  generated bundles.
- **Work notes don't reserve anything.** Contributors post what they are doing,
  overlap is allowed, and one person merges.

## Cautions

- **Tied to Cambridge.** File formats, units (US survey feet, EPSG:2249), rules
  and many scenes are specific to one unusually well-mapped city. Take methods,
  not code.
- **Dates are mixed.** 11,706 of 13,567 City building models date from 2010, and
  the street paint from 2018 flights. The docs are open about this.
- Zoning readings for the special districts are the authors' own interpretation,
  marked "read by hand".
- The City asks crawlers to stay off its property pages, where the kit's photos
  come from. The kit wants locally saved copies.
- Generated bundles are committed, which explains the clone size and makes
  parallel changes harder.
- Much of the volume is hand-drawn detail for named places. It doesn't transfer.

## Not verified

- We ran nothing from the repo and did not open the live site, so we can't
  say how it looks or performs.
- Roof errors and gate results are the kit's own scores; we only totalled them.
  Traffic, parking and draw-call figures are the authors'.
- We did not check any zoning rule against the ordinance, or any licence beyond
  what the repo states.

## Related

- [Open Medford and the other Open cities](open-medford.md): forks and relatives that
  make this reusable elsewhere.
- [buildings-generator](buildings-generator.md): the same split between vision
  model and geometry kernel.
- [Living Boston](living-boston.md): the same metro area as a baked, streamed
  city.
- [zoningviz](zoningviz.md): parcels, rules and simulation for 3DStreet.
- [Profily ulic](profily-ulic.md): measured cross-sections with tested accuracy.
- [Moveet](moveet.md): traffic that reacts, where this one replays or fits counts.
