# Meta City: a 5-minute talk

[Prior-art index](README.md) · [The analysis behind it](the-same-city.md)

For a flash talk to people building cities with AI. About 500 spoken words, which
leaves room for pauses and laughs. Slide cues are in brackets.

## Script

**[Slide: a wall of city screenshots, no names]**

Hands up if you've built a city with AI this year.

Keep it up if it was New York. Or San Francisco.

Yeah. Me too.

I keep a list of these. Three New Yorks. Four San Francisco Bays. Two Zurichs, both
called Zurich Live.

**[Slide: "Why is everyone making the same game?"]**

This week a post asking why everyone is making the same game hit Hacker News. One
comment said: at this point I assume every major city has been turned into a game.

And I love it. This is the best model railway club in history. Nobody asks a
model railway what its business model is.

**[Slide: one map, eight arrows, eight file formats]**

But look under the table. We all start with the same map. OpenStreetMap, some city
data, some elevation. Then each of us burns a weekend of tokens turning it into
roads and buildings. And we save it in a format only our own app can read.

I counted eight projects. Eight formats. We solved the same bridge eight times.
Some of us did not solve the bridge.

**[Slide: a globe of dots]**

Now, one group did it differently. Living Boston. Someone built one good engine and
said: a city is just a folder. There are now sixty-four Living cities on the list,
most of them on that engine. A new one is a script. About ten minutes. No AI.

That's the lesson. Use AI once, to build the machine. Don't use it again for every
city.

**[Slide: two train tracks, same gauge]**

So back to model railways. Why can you take your train to someone else's layout?
Because everyone agreed on the width of the track. Nobody agreed on the scenery.
Nobody had to.

We need the track gauge for cities.

**[Slide: Place ✓ Street ? Building ? Scene ✓]**

Most of it exists. Where things are: Overture, OpenStreetMap. Finished 3D: glTF,
3D Tiles. Done. Don't touch it.

Two pieces are missing. What is a street, from one side to the other: sidewalk, bike
lane, traffic, how wide, and did you measure that or make it up? And what is a
building, as a recipe instead of a pile of triangles?

At least five projects already describe streets nearly the same way, by accident.
We're one conversation away.

**[Slide: the same block in three different apps]**

So here's the dare. One block. Three apps. Same file. Yours looks like a cartoon,
yours is raining, mine has a bus lane. If it's recognisably the same block in all
three, we have a standard. If not, we've lost a weekend, and we were going to do that
anyway.

**[Slide: "Then what?"]**

And then we get to the good part. Because "I made my city" is not the end. It's the
loading screen.

What if you could change it? Put in the bus lane, and see it before the city pours
concrete. What if your neighbour fixes one wrong kerb, and it's fixed in every game,
every simulator, every planning meeting?

We have all built the same city. Let's build it once more, together, and then go and
do something with it.

I work on 3DStreet, so yes, I want this. Bring me a block. Thank you.

**[Slide: link, one QR code]**

## If someone asks

- **Which standard?** None yet. Converters first, then a small street profile built on
  what exists: Overture IDs, osm2streets, GMNS, Streetmix.
- **How much compute are we wasting?** Nobody publishes it, so I won't guess.
- **Isn't the building the fun part?** Yes. Keep building. Share the boring layer.
- **Who owns it?** Not 3DStreet. It should live somewhere neutral.
- **Licenses?** OpenStreetMap data stays open when you publish a database made from
  it. Every layer should carry its own license.

## Before giving it

- Recount: the list, the formats and the Living World number all change weekly.
- Ask before showing anyone's project by name. The joke is about all of us.
- The strongest version has the one-block demo working. Without it, the dare is the
  ending.
- Shorter: cut the Hacker News slide and the "Then what?" examples to one.
