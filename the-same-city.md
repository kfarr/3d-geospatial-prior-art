# Why is everyone building the same city?

[Prior-art index](README.md)

Written 2026-12-30. This note is about the whole folder, not one project. It
starts from a blog post and its Hacker News thread, checks the claim against the
projects here, and proposes what to share.

**In short:** the same few cities keep getting rebuilt from the same open data,
each into its own private format. One group already shows the way out: 64
"Living" city projects, most on one shared engine, where a new city needs a
10-minute script and no AI. The missing piece is a common description of a
**street** and of a **building**. The rest of the base already has standards.

## The post and the thread

[Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/)
(Himanshu Kattelu, 2026-12-28), discussed on
[Hacker News](https://news.ycombinator.com/item?id=51110905) (406 points, about
275 comments when read).

What the post argues:

- **Leftover quota drives it.** Holiday promotions doubled or reset AI plan limits,
  and a browser game is an easy, shareable way to use them up.
- **Vague prompts converge.** The post finds pairs of games with the same name,
  controls and look. Two racing games shared 23 words of prompt in a row.
- **Cities are one of the clone families.** It pairs an e-scooter ride around San
  Francisco with a flight around Singapore, posted the same day as 23.7 and 22
  hours of model work, both apparently after [bikenyc](bikenyc.md). It also finds
  two Paris Métro simulators a day apart.
- **Few people play them.** One of those Métro games averaged about two minutes a
  play.

What the thread adds for us:

- ["At this point I assume that every major city has been turned by someone into a
  game"](https://news.ycombinator.com/item?id=51111810) (maciejzj), and yet each
  one is still news.
- [Local people do play their own city](https://news.ycombinator.com/item?id=51112124)
  (g-b-r). Place is the part that isn't generic.
- ["Why isn't the creator making it better?"](https://news.ycombinator.com/item?id=51112080)
  (cousin_it, on bikenyc). Launches are common, upkeep is rare.
- [Pool leftover tokens towards common goals](https://news.ycombinator.com/item?id=51112380),
  as BOINC did with idle computers (MayeulC). The nearest thing in the thread to
  our proposal.

## Does it hold for cities? Yes

**Same places.** In this folder alone:

| City | Built separately by |
|---|---|
| New York | [Valdrada](valdrada.md), [Slop New York](slop-newyork.md), [bikenyc](bikenyc.md) |
| San Francisco Bay | [SanFrancisco](sanfrancisco-webgpu.md), [Teleoperator](teleoperator.md), [Cable Car](cablecar-simulator.md), [bartsim](bartsim.md) |
| Zurich | [Zurich, live](zurich-live.md), and an unrelated "Zürich Live" on the Living World list |

**Same sources.** Nearly all start from OpenStreetMap, often through Overture, plus
the city's own records and public elevation data.

**Different, incompatible results.** We know of no project here that reads
another's tiles, apart from forks:

| Project | What it ships | Tile |
|---|---|---|
| Valdrada | `CTL1` binary | 512 m |
| procedural-tokyo | `TKY1` binary | 256 m |
| Living Boston and family | `LBT2` binary | 1 km |
| bikenyc | `FWC3` fact packs | 1 km, cut at 128 m |
| Zurich, live | its own binary | 200 m and 2 km |
| LocationQuest | JSON fact layers | 960 m |
| SanFrancisco | GLB | 800 m |
| Open Cambridge | GLB + JSON | 256 m |

Several reinvented the same trick: a JSON header, then packed arrays, then gzip.

**What we can't say:** how much compute this wastes. Almost nobody publishes costs.
Say "the same work, over and over", not a number.

## The counter-example: no AI per city

[Living World](https://world.pja.fyi) lists 64 "Living" projects (44 live, 20 being
built; 54 link their code). The site says most run on
[Living Boston](living-boston.md)'s code with their own data.

- **A city is a folder of settings and data.** A script bakes it from OSM, Overture
  and open elevation. The docs say 5 to 15 minutes, with no model involved.
- **Fixes can travel.** [Living Los Angeles](living-la.md) needed better bridges and
  building parts, and those fixes apply to any city.
- **It still duplicates.** Toronto is listed three times, and each project bakes its
  own copy of its city. Sharing an engine isn't the same as sharing the base.

**Open X is heading the same way from the other end.** [Open Cambridge](open-cambridge.md)
was built for one city. [Open Medford](open-medford.md) moved the city's values into a
profile, and Somerville and Arlington now build on that. The code has nothing to do with
Living Boston's; the split between engine and city is the same. These towns still take
plenty of AI work each, so they show the split, not the "no AI" part.

So the rule is: **use AI to write and improve the generator once. Run the generator
on data for every city.** [fable51-worlds](fable51-worlds.md) and
[LocationQuest](locationquest.md) show what happens the other way round: cost grows
with every building, and quality doesn't.

## What to share

Not one more tile format. Agree on the facts underneath, and let each project draw
them however it likes.

| Layer | What it holds | Use | State |
|---|---|---|---|
| 1. Place | footprints, road lines, heights, stable IDs | [Overture](https://docs.overturemaps.org/) with its [GERS IDs](https://docs.overturemaps.org/gers/), or OSM IDs | exists |
| 2. **Street** | ordered strips across the street: kind, width, direction, sideways offset | nothing agreed | **gap** |
| 3. **Building** | a recipe on a footprint: floors, roof, window rhythm, materials, ground floor | nothing agreed | **gap** |
| 4. Things | trees, lamps, benches, vehicles | [glTF](https://www.khronos.org/gltf/) models plus a point list | mostly exists |
| 5. Finished scene | geometry ready to draw | glTF, [3D Tiles](https://docs.ogc.org/cs/22-025r4/22-025r4.html) | exists |
| 6. Your idea | the game, the simulation, the proposal | yours | never standardise |

**Two rules for every layer.** Each value says **where it came from** (measured,
estimated or invented, and the source). Each layer says **its license**.
[OpenStreet3D](openstreet3d.md)'s draft block format reached nearly the same rules
separately: every element has a `basis` and a `source`, and each source a license.

### The street layer is closest

Independent projects already landed on the same shape:

- [bikenyc](bikenyc.md): ordered strips with a width and an offset, for all of
  Manhattan, in under 1 MB.
- [Zurich, live](zurich-live.md): OSM way ID plus carriageway width and offset.
- [Street Profiles](profily-ulic.md): a cross-section with a source for each part.
- 3DStreet's managed street and Streetmix: ordered segments with a type and width.
- [osm2streets](https://github.com/a-b-street/osm2streets): lanes from left to right
  with type, direction and width.
- [GMNS](https://github.com/zephyr-data-specs/GMNS), the transport modellers' format:
  has a lane table.

Overture road segments already have an optional edge-to-edge width field. So the
job is a small shared profile and converters, not a new standard from nothing.
Sketch only, to argue with:

```json
{
  "id": "osm:way/4370800",
  "strips": [
    { "kind": "sidewalk", "width": 3.0, "offset": -6.7, "basis": "estimated" },
    { "kind": "drive", "width": 3.4, "offset": -3.5, "direction": "backward", "basis": "measured", "source": "city-survey" }
  ],
  "license": "ODbL-1.0"
}
```

### The building layer is behind

[buildings-generator](buildings-generator.md), [Open Cambridge](open-cambridge.md) and
[Zurich, live](zurich-live.md) each store a building as a short recipe that code
turns into geometry. The idea matches; the fields don't. Collect the three before
proposing anything.

## How to start

1. **One block, three apps.** Describe one real block as layers 1 to 3. Load it in
   3DStreet and two other projects. If it looks like the same place in all three,
   there is something to standardise.
2. **Write converters before a spec.** bikenyc strips to managed street is a good
   first one, since those tables are ODbL.
3. **Publish the base, not just the game.** A city's cleaned facts, as a download,
   with a license.
4. **Point leftover tokens at gaps.** Better roof rules, a missing city's adapter, a
   checker that finds overlapping strips. Each helps every city.

## What comes after the base

If the base is free, the interesting work moves up:

- **Change it.** Propose a bus lane on a real street and compare before and after.
- **Test it.** Run traffic, crossings, shade or emergency access on the same street.
- **Correct it.** A resident fixes their block once, and every app gets the fix.
- **Remember it.** The same street in 1900, today and as planned.
- **Then play in it.** Games differ by their idea, not by whose road mesh is less
  broken.

## Honest objections

- **"The fun is in building it."** True, as with model railways. But model railways
  share track gauges, which is why trains run on each other's layouts. Shared
  gauges didn't make the layouts the same.
- **"Now there are fifteen standards."** The risk is real. Hence existing formats
  wherever they exist, and converters first.
- **"A shared base makes cities look alike."** The base is facts, not looks. Today's
  sameness comes from default prompts.
- **"Licenses will block it."** Some. OSM and most Overture layers are ODbL, so a
  published database built from them stays open too. That suits a commons, but city data and
  3D models vary. Tag each layer.
- **We have an interest.** 3DStreet would gain from this. Better to say so, and to
  let the street profile live outside our repo.

## Not verified

- We read the post in full and searched and skimmed the 264 comments the API
  returned. We didn't check the post's own counts.
- Living World numbers come from its `cities.json` dated 2026-12-25. We didn't open
  the 64 projects or confirm which engine each uses.
- Tile formats and sizes are from the notes in this folder, at the dates given there.
- We haven't surveyed CityJSON, OpenDRIVE or OpenSidewalks for the two gaps. Do that
  before writing any spec.
- Nobody outside 3DStreet has been asked.
