# OpenStreet3D (roadgnar/openstreet3d)

[Prior-art index](README.md)

- **Repo:** https://github.com/roadgnar/openstreet3d, by [Cyvl](https://cyvl.com),
  a company that scans streets from vehicles. [Site](https://openstreet3d.org) ·
  [docs](https://docs.openstreet3d.org).
- **Read at:** `cf3042e` (2026-12-31). 77 commits since 2026-12-28. Live API
  checked 2027-01-02. The website is in a separate repo we didn't look for.
- **Code license:** MIT (LICENSE file); the Python package is Apache-2.0 with a
  NOTICE to keep.
- **Data license: not open for commercial use.** It launched as CC BY 4.0 and
  **changed to CC BY-NC 4.0 on 2026-12-30** (`dfc5dee`). Older references, including
  Open Somerville's, may still say CC BY. Federal LiDAR and aerial photos are
  public domain. Building outlines and city maps from OpenStreetMap and Overture are
  mostly ODbL.
- **Shape:** plain JavaScript on three.js with no build step for most of it, a Python
  package, static files on a CDN and a small API. No key or account.

## What it is

Real streets as data, rather than a world to play in. There are three different
things under one name, and they differ a lot in quality:

| | Where | What you get | Data license |
|---|---|---|---|
| **Full 3D model** | one 132 m block: Elm Street, Somerville, MA | storefronts, curbs, trees, signs, cracks; 12 MB | CC BY-NC |
| **Street scans** | parts of 65 US cities; about two thirds of the 1.4 million photos are of Somerville and Cambridge, MA | LiDAR and street photos; for Somerville only, 12 layers of detected objects | CC BY-NC |
| **Aerial** | most US streets | federal LiDAR: ground, roofs, trees | public domain |

"America's streets in 3D" is the goal. Most scans outside Somerville and Cambridge
are a few thousand photos, so a downtown sample and not a whole city. The repo and docs
lag behind the API: the docs name only Davis Square and Cambridge, and the repo marks no
city `live`. Use the API's [scan list](https://openstreet3d.org/v1/scans.json).

## Why it exists

Cyvl scans streets for a living, and this opens part of that work to researchers, students
and hobbyists, with a commercial license for everyone else. We read it as both a real
contribution and a way to show what the scans can do. That is our inference; we haven't
asked them.

- **It is generous for its audience.** About 1.4 million street photos and 3,100 LiDAR
  tiles are listed, with no account or key. The tools are MIT and also work on public data.
- **It is a different kind of "open" from OpenStreetMap,** whose data allows commercial use.
  The site states its terms clearly, but the similar name makes them worth checking.
- **For 3DStreet, Cyvl is a possible data partner,** and the code is open source we can
  learn from today.
- **It is days old.** Expect coverage, docs and terms to keep changing.

## Can 3DStreet use it?

- **The code, yes,** with their notice.
- **The federal data, yes.** The code that reads it is the most useful part for us.
- **Cyvl's scans, photos, layers and the Elm Street model: ask first.** 3DStreet has
  paid plans, and their terms count paid work as commercial. Don't bundle it or
  build a feature on it without an agreement.
- It is still fair to study, and a user can have their own arrangement with Cyvl.

## How it relates to our topics

### #2090 (context tiles): federal LiDAR straight into the browser

`lib/aerial.js` is 93 lines and needs no server:

1. Find the survey that covers the spot, from a bundled list of 2,287.
2. Walk the public USGS point archive on Amazon S3, fetching only boxes that touch
   the circle (80 m radius by default), up to about a million points.
3. Decode with `laz-perf` (WebAssembly) and colour from a federal aerial photo.

- **It works.** Eight US spots, run in a headless browser, were ready in 4 to 7 seconds.
- **What we'd want it for:** ground height, roof height and tree cover for one scene,
  where we have no better source. It is an alternative to a terrain tile service for
  small areas, in the US only.
- **Show the shape first, then the colour.** The photo server is slow, and it failed
  once in our runs, so the library doesn't wait for it.
- **Shuffle the points.** The first tenth of a file is then the whole street at a tenth
  of the detail, so a simple range request gives a cheap preview.
- **Surveys vary in age,** from the 2000s on. The year is kept with the data; show it.

### #2004 and #1930 (streets from data): curb width is hard from the air

The [bike-lanes example](https://github.com/roadgnar/openstreet3d/blob/main/examples/bike-lanes/index.js)
tries what we need: a street's direction and curb-to-curb width at any US address. It
falls back in order, and **tells the user which one it used**:

| | First choice | Then | Then |
|---|---|---|---|
| Direction | most common heading of the scan car's photos | longest gap between buildings | |
| Width | a step of 6 cm or more that stays up | building faces, less an 11 ft sidewalk each side | 40 ft guess |

We ran it on the federal LiDAR at eight spots:

| Result | Spots |
|---|---|
| found both curbs | San Diego 58 ft, Houston 48 ft |
| found one curb and mirrored it | Seattle 40 ft, Elm Street in Somerville 57 or 66 ft |
| used building faces | Nashville 55 ft, Davis Square 58 ft |
| gave up and guessed 40 ft | New Orleans, Cambridge |

- **Small changes move the answer a lot.** The 57 and 66 ft are the *same place*. The
  direction came from buildings when the photo lookup failed and from photos when it
  worked, and the width changed with it.
- **So don't set street widths from aerial LiDAR alone.** Use it for ground and buildings,
  and keep widths from surveys or tags, as in [Open Medford](open-medford.md) and
  [Zurich, live](zurich-live.md).
- **Street scans should do better, but not with this code.** We switched the example to
  street scans in San Diego, Houston, Seattle and Cambridge, and got the 40 ft guess each
  time. It looks for points labelled "ground" (class 2), and none of those four scans has
  any: two are unlabelled and two use other codes. Curb finding there needs its own
  ground step.
- **Do copy the honest message and the slider.** "Comes from the building faces… drag
  the slider if it's off" is a good pattern for any imported street.

### Managed street: fitting a design between real curbs

The [design example](https://github.com/roadgnar/openstreet3d/blob/main/examples/design/index.js)
is 3DStreet's core task in about 40 lines: toggle a bike lane, parking or a travel lane,
and read "It fits", with the feet left over, or "It does not fit".

- **The edge is a function, not a number.** `left(x)` gives the curb at each point along
  the street, and strips are drawn at an offset from it. Strips then follow a wandering
  curb. Our segments have one width each and a straight edge.
- **A running fit check** is cheap if we know the real width: sum of segments against
  curb to curb, with the spare shown. We could do it from an imported width today.
- It lays strips from the left curb only, so all the slack lands on the right.

### One small image answers "what's the ground like here?"

The Elm Street model stores ground height and distance to the nearest obstacle as two
channels of one PNG: 10 cm per pixel, 457 KB for 268 m of street. Curb, road or sidewalk,
building face and walking routes are all worked out from it. That suits play mode and
placing objects on a real surface, without testing against the full mesh.

### What a city inventory looks like

Somerville's layers, as GeoJSON, found by computer vision in street photos:

| Layer | Items | Useful fields |
|---|---|---|
| markings | 6,393 | kind (stop bar, bike lane, double…), colour, condition |
| pavement | 5,080 | street, score 0 to 100 |
| signs | 3,782 | national sign code, condition |
| trees, drains, curbs, sidewalks, lights, ramps, crosswalks, poles, hydrants | 173 to 2,357 each | mostly condition and material |

- **Sign codes are a good join key.** A code such as `R1-1` picks the right model in any
  catalogue. About half of these signs are parking rules (`R7-…`), which could tell an
  import where parking is allowed.
- **A photo link on nearly every item** lets a person check it. Markings and pavement
  have none.
- **The layers barely overlap.** Only about 2% of pavement sections have a mapped curb
  within 15 m. The docs say most layers cover part of the city; they don't say it is
  different parts. You can't build a whole street from these files for most of Somerville.
- **No stable IDs, dates or confidence per item,** so #2090-style references to them
  would break on the next scan. Sidewalks and curbs are lines with no width.

### A block format close to what we proposed

`spec/README.md` (version 0.1, draft) describes a block as a list of elements. Each has
one shape, a **`basis`** (`measured`, `traced` or `inferred`) and a **`source`** with its
own license and date. That is nearly the two rules in
[Why is everyone building the same city?](the-same-city.md#what-to-share), reached
separately.

- **It has no street layer.** A road is one polygon: no lanes, order or widths. That is
  the gap our note describes, and where 3DStreet could contribute.
- **Nobody uses it yet.** The only `block.json` in the repo is a made-up example. The real
  streets use other formats.
- Their rule that a contributor must never make up a fact, and must mark estimates
  `inferred`, is partly enforced: a checker requires a `basis` and a source on every element.

### Exports (#1828, #2271)

Designs and sections save as DXF: a dozen lines of code, in metres, with `CURB`,
`STRIPE` and `GROUND` layers. Coordinates are local to the block, so it fails the
"lands in the right place" checklist in the [GeoCAD note](geocad-civil.md). The Python
package also writes `.laz`, `.ply` and `.obj`.

### Drainage (#1223, #463)

One showcase project ran the same storm on two ground maps of Davis Square. It reports
that the national 10 m map missed 83% of the area that flooded on the street scan, and
the 1 m federal map missed 31%. This is a simulation with no measured water, but it
backs the point in the [GeoCAD note](geocad-civil.md): **curbs decide where water goes,
so coarse terrain can't show it.**

### Made for coding agents

A short [`llms.txt`](https://openstreet3d.org/llms.txt) tells an agent what to ask, which
example to start from and which address to fetch. Examples are single files of roughly 100
lines or less. There is also a read-only MCP server. This is a good model for 3DStreet's
own docs.

## Cautions

- **Terms moved within two days of launch.** Record the license and date with anything
  you download.
- **The library is loaded from their site without a version,** so a change there changes
  your page. Copy the files instead.
- **How the Elm Street model was made isn't published.** The repo has the finished files
  and the viewer. One block shows the quality, not the cost of the next one. Trees stand
  in real places but are stock shapes.
- **Street scans are heavy and uneven.** A 30 m circle took 29 to 70 MB in our four tests,
  none with colour. In about half the cities, Somerville included, the API offers only
  whole LiDAR tiles of hundreds of megabytes, with no streaming.
- **Accuracy is checked on one block,** against the federal survey (80% of road points
  within about 6 cm) and not against surveyed control points. They say so themselves.
- **Photos show real streets.** People and plates are blurred by software, which can miss
  some. Address searches are logged without the house number.
- **The showcase is mostly in-house.** All four projects are by the repo's main author.

## Not verified

- We ran only the bike-lanes example, on our own page, in a headless browser. Some requests
  failed at random, perhaps from our network; one spot (Valencia Street, San Francisco)
  never loaded.
- We have no surveyed widths for the spots above, so we can't say how wrong each one is.
- Scan counts come from the API's list. We sampled streaming near the middle of each scan.
- We didn't check any sign, ramp or marking against its photo, or open the DXF in CAD.
- The 2% overlap compares the first point of each pavement section with curb line points.
- We read but didn't run the Python package, MCP server and showcase projects, and
  didn't read the repo's issues.
- We didn't ask Cyvl about commercial terms.

## Related

- [Open Cambridge](open-cambridge.md) and [Open Medford](open-medford.md): the same towns
  from public records. Open Somerville cites this data.
- [Zurich, live](zurich-live.md): measured widths for a whole canton.
- [Street Profiles](profily-ulic.md): a source for each part of a cross-section.
- [GeoCAD Civil](geocad-civil.md): what engineers need from an export.
