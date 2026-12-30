# Zurich, live (heynish/zurich-live)

[Prior-art index](README.md)

- **Repo:** https://github.com/heynish/zurich-live (Nishant Modi). Live at
  https://heynish.github.io/zurich-live/.
- **Read at:** `6a1e800` (2026-12-29), 26 commits since 2026-12-25. The first
  commit is already a finished city, so earlier work isn't in this history.
- **It is a build, not source.** The repo holds one minified `app.js` (1.6 MB,
  three.js r188 included), `index.html` and about 300 MB of compiled data. The
  scripts that made the data aren't published. We un-minified the bundle, read
  its loaders, street painter, traffic and credits, and decoded the tiles.
  Shader comments survived minification and explain a lot.
- **License:** **none** for the code or the compiled data. The page credits its
  sources one by one: swisstopo, Canton and City of Zurich (open government data,
  much of it CC0), OSM (ODbL), MeteoSwiss, Open-Meteo (CC BY), Microsoft Rocketbox
  people (MIT). Take ideas, and go to the sources for data.
- **Shape:** static files on GitHub Pages, WebGL 2, no server. All 26 commits are
  co-authored by Claude.

## What it is

Walk, cycle or drive through Zurich in its current weather. It opens on a ride
down Bahnhofstrasse to the lake. The centre is detailed; the rest of the canton
is simpler and streams in as you leave.

| Layer | Folder | Tiles | Size | Contents |
|---|---|---|---|---|
| City centre, 18 km² | `b/` | 449 of 200 m | 241 MB | finished meshes: 19,125 buildings, 760,000 windows, ground, furniture |
| Canton streets | `s/` | 507 of 2 km | 125 MB | **facts**: survey polygons, street lines with widths, 4 m heights |
| Canton land and houses | `c/` | 507 of 2 km, 69 of 8 km | 136 MB | air photo, heights, one box and roof per house |

The two approaches sit side by side. The centre costs about **13 MB per km²**
because geometry is baked. The canton streets cost about **0.06 MB per km²**
because the browser draws them from facts.

## How it relates to our topics

### #2004 (cross-section fidelity) and #1930 (street graph)

- **The most useful idea: keep the OSM line, add a measured width and a measured
  sideways offset.** Each street in `s/` has its OSM way ID, class, lanes each way,
  one-way flag, speed limit, bike-lane sides and turn lanes, plus two numbers in
  centimetres: carriageway width, and how far the real carriageway centre sits from
  the OSM line. Example: Kreuzbühlstrasse is 10.34 m wide, 3.25 m off its line.
- **One flag appears to say whether the width was measured.** With it set, 96% of
  streets have an offset. Without it, none do and widths fall on a few round
  defaults (5.4, 6.4, 7.2 m). About 48,500 of 64,600 street pieces have it (75%).
  The survey's road polygons look like the source, but that is our inference.
- **It shows how far class widths miss.** For the most common street class (30,700
  pieces) the width is 5.4 m at the median but runs from 3.8 to 6.7 m between the
  10th and 90th percentile. A table of widths by class can't capture that.
- **What we could do:** where a city publishes road or kerb polygons, cut across
  them along each OSM way, take the median width and offset, and pass both to
  [`osm-street-import.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-street-import.js).
  Without the offset, a street with the right width still lands on a sidewalk.
- **Lanes share the measured width.** Take off 0.4 m of edge and 1.5 m per bike
  lane, divide the rest by the lane count, and **draw no lane lines if lanes would be
  2.5 m or less**. A cheap sanity check on OSM lane tags.
- **Lane lines stop at junctions.** Where streets share a node, each line is cut
  back by half the crossing street's width plus 1.2 m. Minor side streets don't
  interrupt a main road. Stop lines, yield triangles and crossings are then placed
  relative to that cut.
- **Real paint in the centre.** There, road markings are stored as shapes; the
  credits say they were read from the 2025 air photo.

### #2090 (context tile layers)

- **Facts tiles work for streets at regional scale.** The browser fetches a 2 km
  facts tile, then a worker paints 200 m pieces: one image of surface type, one of
  paint. Bridges and tunnels are handled in the same step from heights stored along
  the line. This is the split #2090 proposes, next to a baked version to compare.
- **Street IDs survive, building IDs don't.** Streets keep the OSM way ID. A
  building is only its position in a tile, although the building register was an
  input. Nobody can join new data to these buildings later.
- **A small self-describing format.** A JSON header lists each array with its type,
  length and how it was packed; then the arrays follow, gzipped. Three packings
  cover everything: difference from the previous value (positions), difference from
  the highest index so far (triangles), and prediction from the left and lower
  neighbours (height grids). The decoder is about 25 lines.
- **Don't keep built tiles in git.** Five days of rebuilds made the repo a 1.1 GB
  clone for 300 MB of files.

### #2083 (buildings)

- **Measure the facade, then store a recipe.** 76 fronts along the opening ride are
  written as short lists: wall colours, then rows of windows (height, size,
  positions, pane pattern, shutters), bands, pilasters, balconies and shop glass.
  The commit log says they were measured from the city's 3D photo model. It is the
  same shape as the recipes in [buildings-generator](buildings-generator.md), and
  76 of them take 47 KB.
- **Everything else gets sampled values.** Each building has wall, trim, shutter and
  roof colours, floor count, ground-floor and storey height. Credits give the photo
  model for colours, windows and balconies, and the federal register for floors.
- **Fill in missing windows by copying the wall's own rhythm.** On a bare wall near
  the ride, the client reuses the median window size and spacing of that building's
  other walls and skips anything that would collide.
- **Two tiers of effort, by where people look.** Hand-measured fronts only on the
  route, sampled data for the centre, a box with a roof beyond.
- **Shop windows are pictures with depth.** 30 pre-rendered shop interiors are
  picked by OSM shop type, under the shop's real name.

### Play mode, traffic and weather

- **Traffic follows city counts by hour.** Hourly curves for cars, bikes and walkers
  scale how many appear, and rain or snow cuts the cyclists. Trams run the real
  lines with hourly frequencies from the timetable. An easy, honest realism gain
  wherever a city publishes counts.
- **Signals give way to trams and buses.** An approaching one calls or holds its green;
  otherwise they cycle on timers, and cars have no say.
  [Moveet](moveet.md) and [bartsim](bartsim.md) run them from the clock alone, which
  fits our rule that traffic is a pure function of scene time better.
- **Live weather with no server.** The browser reads MeteoSwiss radar and stations
  and an Open-Meteo forecast directly. Snow lies where nothing has touched it: thin
  on wheel tracks, rails and trodden pavement. Open-Meteo's free tier is
  non-commercial, so we would need a paid plan.
- **A picture first.** A still image chosen for the time of day and screen shape
  shows at once, then a light city model, then the full scene.

## Cautions

- **No license and no source.** Nothing here can be copied, and the most valuable
  part (how widths were measured) isn't visible.
- **Exceptional data.** Survey polygons for a whole canton, a city roof model, a
  photo model and tram-pole positions are rare. The width-and-offset idea needs only
  road polygons, which many more cities have.
- **Baked detail is heavy.** The centre's 18 km² takes 241 MB.
- **Real and invented are mixed.** The credits say house colours, windows, shop
  rooms and people "are drawn", but the building data doesn't say which value is
  which.
- One city, right-hand traffic, Swiss markings.

## Not verified

- We ran it locally in a headless browser with software rendering. The opening
  overview and the ride both drew and looked convincing at night in two screenshots.
  We didn't steer, visit the canton view or judge frame rate. The forecast request
  was refused (rate limit) and no radar image loaded, so we didn't see live weather.
- Field meanings are inferred from how the client uses them, above all the
  "measured width" flag.
- We didn't check any width, facade or marking against the real street.
- Street counts are pieces per tile, so a street crossing tiles is counted more than
  once. Sizes are file sizes in the repo; per-km² figures divide by tile area, a
  little more than the canton itself.

## Related

- "Zürich Live" by Sammy Dave, on the [Living World](https://world.pja.fyi) list, is a
  different project with nearly the same name. We haven't read it.
- [bikenyc](bikenyc.md): the same kind of ride with a strip list per street, all
  from facts, 13.8 MB for Manhattan.
- [Street Profiles](profily-ulic.md): survey surfaces first, then guesses, for one
  cross-section at a time.
- [bartsim](bartsim.md): the most complete rules for painting OSM streets.
- [Living Boston](living-boston.md): live data over a baked city.
