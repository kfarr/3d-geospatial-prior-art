# Open Medford and the other Open cities (natea/OpenMedford and relatives)

[Prior-art index](README.md)

Five towns around Boston now have an "Open X". This note covers the four that
followed [Open Cambridge](open-cambridge.md) and **only what they change**. Read that entry first.

| Project | Live | Read at | How it relates |
|---|---|---|---|
| [Open Medford](https://github.com/natea/OpenMedford) (Nate Aune) | [openmedford.org](https://openmedford.org) | `c8ad454` (2026-12-30) | fork of Open Cambridge |
| [Open Somerville](https://github.com/crschmidt/open-somerville) (Christopher Schmidt) | [site](https://crschmidt.github.io/open-somerville/) | `38d0a5c` (2026-12-30) | own repo; fetches Medford's code at a pinned commit and patches it |
| [Open Arlington](https://github.com/vyahhi/open-arlington) (vyahhi) | [site](https://vyahhi.github.io/open-arlington/) | `5ef2820` (2026-12-31) | fork of Open Medford |
| [Open Brookline](https://github.com/citizenlee/openbrookline) (Henry Lee) | [site](https://citizenlee.github.io/openbrookline/) | `9f5bb56` (2026-12-31) | **separate code**, "inspired by" Open Cambridge |

- **License:** **MIT** in all four (`LICENSE`). Data differs per source. Medford's
  City GIS layers (heights, trees, sidewalks) state no reuse terms, and its README
  says so. Arlington's photo-derived appearance data is CC BY-SA 4.0. OSM parts are
  ODbL. Medford's sound clips, reused by Somerville, are under the Stability AI
  Community License, not MIT.
- **Shape:** Medford, Somerville and Arlington are Cambridge's: Python builders,
  three.js, static files. Brookline is TypeScript, Vite and three.js.

## What it is

Open Cambridge draws one unusually well-mapped city, and our note said to take its
methods, not its code. **Open Medford is where it became reusable.** It replaces
Cambridge's own datasets with statewide ones (MassGIS parcels and building outlines,
USGS lidar) plus OSM, and puts each city's values in a profile. Somerville and
Arlington started from Medford, not Cambridge, for that reason.

This is the [Living Boston](living-boston.md) idea reached from the other side. Living
cities began as an engine with a folder per city. Open cities began as one city, and
the engine is being pulled out of it. The code is unrelated.

## How it relates to our topics

### #2090 (one base, many places)

- **A city is one typed file.** `cities/medford.py` holds the origin and, for each
  source layer, its URL, date, expected row count and SHA-256. A missing section
  stops the build and names itself, so nothing is guessed. A check scans shared code
  for any city's URLs, layer names or coordinates.
- **Pin and patch beats forking.** Somerville keeps no copy of the shared code.
  `engine.json` names a commit and paths, and 16 patches sit beside it, each written
  to do nothing in a town that doesn't use it. Its
  [`docs/SHARED.md`](https://github.com/crschmidt/open-somerville/blob/main/docs/SHARED.md)
  is the best write-up we have read of splitting city from engine. Its rule: *a file
  that would be wrong in another city is data, even if it is a script.*
- **The shared part is small.** It counts 711 modules in Cambridge's walk and 48 of
  Medford's own, with only 42 used by both. Most of a rich city is one-off detail.
- **Drift starts within days.** Seven files conflicted when Medford last merged
  Cambridge. There is no shared home for the engine yet; the proposal is to land
  `cities/` in Open Cambridge, which didn't have it at `4a3db9a` (2026-12-31).

### #2004 and #1930 (street width)

- **OSM `width` can mean the wrong thing.** Somerville found that in Massachusetts it
  is nearly always the width between property lines, sidewalks included, so parked
  cars landed on sidewalks. **Check this in
  [`osm-way-tags.js`](https://github.com/3DStreet/3dstreet/blob/main/src/tested/osm-way-tags.js)**
  before trusting a `width` tag there.
- **Their fix needs only OSM.** Every 25 ft along a street, look sideways for a mapped
  sidewalk line running within about 25 degrees of parallel, and take the middle
  distance. With no sidewalk line, use the usual width for the road class, or the tag
  if that is smaller. It is a short, pure function: `street-widths.mjs`, in patch 0008.
- **Arlington joins town records to OSM ways.** A match needs the same name, 18 ft or
  less apart, similar direction, and one profile over 80% of the way. It gave 683 ways
  a surveyed pavement width; the other 1,428 kept OSM or class widths. Right-of-way
  width is never used as pavement.

### #2083 (buildings)

- **Lidar heights work without a city height layer.** Medford measured 15,637 of
  17,942 structures. Against the City's own heights the median difference is 0.16 m
  and the 90th percentile 0.55 m, but 1.5 m for flat roofs. The whole
  town took about an hour on one machine. Somerville reused the method.
- **The building kit travels.** Somerville's version takes an address and finds the
  outline (OSM) and laser points (USGS) itself. In a test on 20 houses in four cities,
  16 roofs came within 0.4 ft of the laser. Its
  [guide](https://github.com/crschmidt/open-somerville/blob/main/docs/MODELS-ELSEWHERE.md)
  is the easiest way to try the kit from our Open Cambridge note.
- **"Show sources" view.** Somerville can colour every building part by laser, map,
  photo or guess. Good pattern for generated context.
- **Mapillary's terms may not allow this.** Medford's reading: photos are CC BY-SA, but
  extracting building attributes is granted only for OSM and Overture. It marked
  Mapillary "unclear" and KartaView "yes". Arlington used Mapillary photos anyway.
  Read the terms ourselves before any photo step.

### #1744 (parcels)

- **One statewide parcel source covers many towns.** MassGIS Level 3 parcels feed
  Medford, Somerville, Arlington and part of Brookline. A Massachusetts adapter
  would reach far more places than a Cambridge one.
- **Zoning did not transfer.** Medford could not establish which edition of its
  ordinance is in force, or that the public map is the adopted one, and published no
  zoning verdicts.

### Civic use

- **Residents' corrections as data.** Brookline's "Suggest a correction" makes a small
  JSON record with the value, when it was seen and how the person knows. The build lays
  it over the public baseline and marks the feature "community-verified".

## Cautions

- **Very new.** Cambridge launched on 2026-12-23; the other four are days old.
- Medford's history includes Cambridge's, so its commit and author counts overstate
  the Medford work: 296 of its 5,837 commits are not in Cambridge's.
- The engine assumes Massachusetts: state plane feet, MassGIS layers.
- Arlington's assessor import stopped when the portal refused it (HTTP 403).

## Not verified

- We read the READMEs, `SHARED.md`, the Medford profile and selected data notes and
  patches. We ran nothing and did not walk any of the cities.
- All accuracy figures and counts are the projects' own, except the commit count.
- We did not check the OSM `width` claim against OSM ourselves.
- Brookline was read from its README and package files only.

## Related

- [Open Cambridge](open-cambridge.md): the parent.
- [Living Boston](living-boston.md) and [Living Los Angeles](living-la.md): the other
  family of cities on one base.
- [Why is everyone building the same city?](the-same-city.md)
