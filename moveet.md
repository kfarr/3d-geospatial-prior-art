# Moveet (ivannovazzi/moveet)

[Prior-art index](README.md)

- **Repo:** https://github.com/ivannovazzi/moveet (Ivan Novazzi). No public
  demo found; it runs locally or from Docker images.
- **Read at:** `17ef6b0` (2026-12-26, release 0.3.0). 222 commits since
  2026-03-10, nearly all by one author, most co-authored by an AI model. We read the
  READMEs, the traffic code (`apps/simulator/src/modules/traffic/`: signals,
  signs, IDM, lane positions and kerb places in full, `TrafficFlow.ts` in
  part), the start of the graph builder, the road-shape and drive-side code, the
  building tile encoder, and the UI's playback clock. We skimmed the rest.
- **License:** **MIT** (`LICENSE`, © 2024). The bundled Nairobi map is OSM
  (ODbL). The left-hand-traffic table is generated from Natural Earth (public
  domain).
- **Shape:** TypeScript monorepo on Node 26. A headless simulator (Express,
  WebSocket), a React and deck.gl map, an adapter to Kafka, MQTT and others,
  and an offline OSM step built on `osmium-tool`.

## What it is

A vehicle fleet simulator. Vehicles route over a city's OSM roads, queue at
signals, follow each other, take jobs and stream their positions. It is built
for testing fleet software, not for showing streets: the map has extruded
buildings and low-poly vehicles, but no sidewalks, bike lanes, pedestrians or
terrain.

It is useful to us for one thing above all: **it gets believable traffic out of
plain OSM tags.** Our other traffic references
([slop-newyork](slop-newyork.md), [Valdrada](valdrada.md)) lean on New York
records. This one works from what OSM has anywhere, and its rules for filling
the gaps are short and written down. The realistic model is new (2026-12-24).

## How it relates to our topics

### Play mode traffic

Our [`street-traffic`](https://github.com/3DStreet/3dstreet/blob/main/src/aframe-components/play/street-traffic.js)
is a pure function of scene time: one speed per lane, looping, no signals and
no reaction to other vehicles. Moveet's parts fall into two groups.

**Fits our design as it is:**

- **Signals as a pure function of time.** `signalColor(controller, phase, now)`
  computes the colour from a fixed cycle and a seeded offset. Nothing is
  stepped, so two viewers at the same scene time see the same light, and
  seeking works. `managed-intersection` places signals today but they have no
  state.
- **A signal plan from geometry alone** (`signals.ts`, about 300 lines), since
  OSM says where signals are but not how they are timed:
  1. Signal nodes within 30 m of each other are one junction with one controller.
  2. Only approaches driving *into* the junction are held. Edges between two of
     its signal nodes are not, so nobody stops in the middle.
  3. Approaches within 45° of the main road's axis share a phase; the rest get
     the other one. Green is split by road class, between 35% and 65%.
  4. The cycle is 90 s, with 2 s of all-red between phases. Amber is
     1 s + v / 2b, kept between 3 and 6 s.
  5. Signals with no junction near are pedestrian ones: 60 s, mostly green.

  With `managed-intersection` we already know the arms, so we need only steps
  3 and 4.

**Needs per-vehicle state, so it would be an opt-in mode** (the same trade-off
as in [slop-newyork](slop-newyork.md)):

- **Car following** is the improved IDM in 75 lines (`idm.ts`), written from the
  published equations. Its companion `brakeTo()` turns every other limit (red
  light, sharp turn, slower road) into "reach this speed within this distance".
  That keeps the model small. Turn speed is a function of angle: 40 km/h for a
  bend, 20 for a right angle, 7 for a hairpin.
- **Stepped traffic can still be reproducible.** Headless runs use fixed steps, a
  fixed start date, one random stream per system and routes applied in request
  order; the README promises a byte-identical report for the same seed. Live
  runs are not reproducible, because routes land when a worker finishes. If we
  step traffic, copy the first set of rules. Seeking would still mean replaying
  from the start or from a snapshot.
- **Plan for gridlock.** Queues that spill back across junctions can wait for
  each other in a circle. Every 5 s the simulator follows each stuck vehicle's
  "blocked by" link; on a circle, every second vehicle pulls over for at least
  30 s and the road is closed to others for two minutes. Nobody is teleported or
  deleted.

### Drawing vehicles in lanes (#1930, curved streets)

- **Simulate on the centreline, offset for drawing.** The model moves a front
  bumper along the middle of the road. `LanePositions.ts` then adds a separate
  offset (east, north, turn) for the lane, the kerb or the stop line. Distances
  and queues stay one-dimensional, and only drawing knows about width.
- **Rounded corners without curve geometry.** The drawn position is the
  average of the offset line over 6 m before and after the point. That closes
  the gap or overlap where two offset lanes meet at a corner, with no fillets
  and no per-junction paths. It is a cheap way to carry vehicles through a
  `managed-intersection` between two streets.
- **Lane changes are capped by distance driven** (about 0.15 m sideways per
  metre), so a standing car never slides. Vehicles also point slightly into the
  change.
- **Stop lines are pulled back from the junction node** by half the width of
  the widest crossing road plus 1 m, up to 8 m. The shift is spread over the 70 m before
  the line, so gaps in a queue don't close.
- **Kerb places:** a parked or arriving vehicle takes the first free oriented
  box along the kerb, clear of junction mouths. Useful for pickup and delivery
  scenes.

### #2004 (OSM cross-section)

- **We should know which side a place drives on.** Our OSM import and signal
  placement assume right-hand traffic
  ([`osm-way-tags.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-way-tags.js),
  [`managed-intersection.md`](https://github.com/3DStreet/3dstreet/blob/main/docs/managed-intersection.md)),
  which is wrong in the UK, Japan, India, Australia and others. Moveet answers
  it offline from a run-length grid of 1/20° cells: a 30 KB source file and a
  short lookup (`driveSideAt`), with a script that builds it from Natural
  Earth. Of everything here, this is the easiest to adopt.
- **Which way does a sign face?** A `stop`, `give_way` or signal node belongs to
  a way that may be two-way. Moveet uses the `direction` or
  `traffic_signals:direction` tag. Without one, it assumes the sign faces the
  traffic that is closer to a junction. We need this rule to place mapped signs.
- **Don't copy its lane model.** It reads only `lanes`, `width`, `oneway` and
  class, splits two-way lanes evenly and ignores `lanes:forward`, `turn:lanes`,
  parking and bike lanes. Ours is already richer. How little is tagged is worth
  noting: in the bundled central Nairobi map, 159 of 868 ways have `lanes` and
  none has `width` (our count).

### #2090 (context tile layers) and #2083 (buildings)

- **A very plain building tile.** One JSON file per z14 tile, holding a flat
  number array per tile: height in decimetres, vertex count, then
  delta-coded corners in 1e-6 degrees. Each building goes in one tile by its centre,
  so none is clipped. The README gives 623,773 Nairobi buildings as 28 MB in 274
  files (11 MB gzipped), from 157 MB of GeoJSON.
- **It shows what is lost by keeping geometry only.** There is no OSM ID, no
  tags and no record of whether a height was tagged or guessed. #2090 needs all
  three. [LocationQuest](locationquest.md) and [bikenyc](bikenyc.md) are the
  better models.
- **Height tags are rare outside mapped cities.** For Nairobi the README reports
  `height` on about 0.2% of buildings and `building:levels` on 0.7%. Almost
  every block is a default, which is a strong case for recording the source of
  each height. Implausible values (over 500 m or 150 levels) fall through to
  the next rule instead of being clamped.
- **Turn restrictions need their own step.** `osmium export` writes geometry
  only, so restriction relations vanish. Moveet extracts them separately and
  adds each as a point at its via node, with the way IDs. Any OSM lane graph of
  ours would hit the same gap.

### Replay and shared sessions

- **Draw a little in the past.** Positions arrive about twice a second. The
  client plays them back by the time they are *for*, not when they arrived, just
  over one update behind, so both ends of each move are known and nothing is
  extrapolated (`playbackClock.ts`). Drift is corrected by running up to 25%
  faster or slower. This suits `street-traffic-replay` if it ever takes a live feed, and
  any shared play session.
- **Send the corners.** Each update carries the bends a vehicle drove through
  since the last one, so it doesn't cut across the block.

## Cautions

- **Vehicles pass through each other inside junctions.** Streams that share no
  road segment don't see each other, and turning across oncoming traffic never
  waits. The README says so. From above it passes; at street level, where
  3DStreet's camera is, it would show.
- **No pedestrians or bikes**, and crossings don't stop traffic. A street scene
  needs both.
- **Heights and grade are ignored.** The traffic is flat.
- Signal phases are only two, so there are no turn phases, and streets that
  meet at odd angles are forced into one of the two.
- Untagged junctions have no priority rule: whoever arrives first goes.
- Two lane defaults coexist: an untagged road has one lane for the traffic model
  and usually two for drawing. If we split traffic from drawing, share the count.
- The route search kernel is written in Blood, a language the README calls
  pre-alpha. A TypeScript version gives the same routes. Not something to adopt.

## Not verified

- We did not run the simulator, the map or the tests. We can't say how the
  traffic looks, and the reproducibility claim is the README's.
- Performance claims (10,000 vehicles on the map) and the Nairobi building
  figures are the author's. We only counted tags in the bundled map.
- The comparison with 3DStreet is against its `main` at `71d4dcb` (2026-12-27).

## Related

- [slop-newyork](slop-newyork.md): IDM traffic with pedestrians and crashes, on
  a lane graph taken from the built kerbs.
- [Valdrada](valdrada.md): lane-level traffic with signal-aware pedestrians.
- [Cable car simulator](cablecar-simulator.md): `(s, offset)` traffic along one
  corridor, closer to a single managed street.
