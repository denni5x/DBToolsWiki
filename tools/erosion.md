# Erosion

Paint where the rain falls. Water runs downhill out of the stroke, cuts channels, and drops what
it carries where it slows down.

Terms used here are defined in the [glossary](../glossary.md); the ideas behind them are in
[Concepts](../concepts.md).

## What it's for

Terrain that was sculpted rather than grown. A hand-made hillside has no gullies, no fans at its
foot, and no rock ribs between channels. This runs the water and lets it cut the detail.

It moves terrain rather than dressing it, as the [River](river-tool.md) tool does. The two differ
in who picks the route. The River tool carves the course you drew. This one is told where the rain
starts and works out the rest.

## The stroke is the water source

You paint where the water starts. The result appears below the stroke, as far down the slope as
`Channel Reach` allows. So the stroke for an eroded hillside is the ridge along its top, not the
hillside itself. Paint the area you want changed instead and you have to paint every gully you
wanted the tool to find for you.

The painted columns are a standing selection, the same [column mask](../glossary.md#column-mask)
the Biome Brush paints. It survives strokes, nothing is written when you release, and the
parameters are dialled against it.

## The loop

1. Select the tool and size the brush.
2. Paint the high ground with right mouse. `Strength` sets how much water a column releases, so a
   ridge at full strength with lighter flanks sends the run down one face.
3. Wait a frame. The run starts on release and publishes partial results, so a coarse answer
   appears at once and sharpens over about a second.
4. Tune. Everything re-solves against the same stroke. Nothing is written yet.
5. Commit with Enter.

Three [presets](../glossary.md#preset) ship with the tool: `Basic Erosion`, `Full Erosion` and
`Green Hills`.

`Instant Apply` commits when you release the brush. It waits for the full run rather than writing
the partial result that was on screen.

`From Selection` releases the water over Axiom's current selection instead of a stroke, using its
top face.

## What a parameter costs

The panel is grouped by what moving something re-runs, which is roughly the order the groups
matter in.

| Group | What it decides | What a change re-runs |
|---|---|---|
| `Erosion` | How much water, how deep and how far it cuts | The simulation |
| `Slopes` | What happens to loose material afterwards | The simulation |
| `Shaping` | How a height change becomes blocks, and how far it may go | The blocks only |
| `Colouring` | What material the four kinds of eroded ground take | The blocks only |
| `Scatter` | Blueprints over the result | The blocks only |

The simulation runs over a heightmap read out of the world once, so re-running it costs
milliseconds and no block reads. Rebuilding the preview costs more. A `Colouring` depth is a
heavier drag than an `Erosion` slider even though it re-runs less.

## The knobs that matter

### `Amount`

Droplets per painted column, not a flat total, so the look holds as the stroke grows. Raising it
deepens the channels already there, connects them, and broadens the fans.

It is also the cost knob. Find the shape at a low value and raise it last.

### `Channel Depth`

How much sediment a fast droplet on a steep slope carries, per block of descent. This sets how
deep a channel cuts.

The slider is logarithmic because the useful range sits at the bottom of it. Around 0.05 cuts
channels and leaves the ground between them standing. Much past 0.2, every column in reach bottoms
out against `Max Cut` and the result is a trench.

### `Keep Rocks`

Every other parameter here scales how much erosion happens, and erosion of any amount takes the
surface detail with it. The droplets wear the slope down together and the slump pass relaxes what
survived, so a run that cuts a good channel also flattens the ground around it.

`Keep Rocks` protects ground that stands above its own neighbourhood, the bumps, crests and ribs,
from both the cutting and the slumping. The soft ground between them drops and they are left
standing as rock. It measures convexity, not height or steepness, so an even slope is untouched
however steep it is and you lose no channels.

At full strength it keeps about three quarters of the block-scale detail the run would otherwise
take, leaves four times as much ground above 55° as the terrain started with, and still moves 86%
of the material.

### `Channel Width`, `Channel Reach` and `Channel Life`

`Channel Width` is how wide one droplet cuts. At 0 it carves single-column grooves that read as
noise. 2 or 3 gives visible channels. Widening it without raising `Amount` spreads the same
removal over more ground, so the channels get broader and shallower.

`Channel Reach` is how far a droplet may travel from where it spawned. It caps channel length and
keeps a stroke on the slope you painted instead of carving the valley below it. `Channel Life`
caps the steps a droplet may take getting there, since one circling in a hollow spends steps
without covering ground. Raise both for longer channels.

### `Slopes`

`Rest Angle` is the steepest slope loose material holds. Anything steeper slumps downhill, which
puts scree at the foot of a cut face instead of leaving the face vertical. Lower it for softer
ground.

`Slumping` is how many passes the material may travel over, and 0 turns it off. That also turns
off `Scree` colouring, which reads the slump pass.

Slumping acts only where the water ran, so it does not relax untouched terrain inside the
footprint.

### `Shaping`

`Max Cut` and `Max Fill` cap how far one column may move. `Feather` fades the change to nothing
over that many blocks at the edge of the affected area, so the result runs into untouched terrain
instead of ending in a step. It is capped at `Channel Reach`, since a wider fade would scale down
the whole result instead of its edge.

`Clear Plants Above Cut` removes grass, flowers and snow left hanging over a cut column.

## Colouring

Four kinds of ground the run can tell apart, each taking a material of its own. None of them costs
a second pass. By the time the preview is built, the run knows per column how far the ground moved,
how much of that was material sliding rather than water cutting, and how much water crossed it.

At block scale this carries much of the result. A cut of half a block is invisible as a change of
shape and obvious as a change of material.

| Layer | Where it lands |
|---|---|
| `Sediment` | Where water dropped what it was carrying, which is the fans |
| `Scree` | Where loose ground slid to rest instead of being carried, past `Scree Depth` of slump |
| `Bare Rock` | Ground steeper than `Rock Above` on the result, so it follows the faces the water cut |
| `Water Courses` | Wherever more than `Flow Threshold` of the area's heaviest flow crossed |

Each is a noise-painted mix rather than one block, the same primitive the
[Biome Brush](biome-brush.md)'s terrain layers use. Scree made of three cobbles in varying
proportion reads as scree. One cobblestone reads as a texture.

Three are off by default, because turning one on changes what a saved preset writes. `Sediment` is
on, set to copy whatever was on top of the column the sediment settles on, which keeps a fan
looking like more hillside. Tick it to give sediment a mix of its own.

A column matching two layers takes the more specific one. Water courses beat bare rock, which
beats scree. A channel floor is steep and wet, and wet describes it better.

`Water Courses` works at zero erosion, which finds where the drainage goes before you commit to
any cutting.

### `Block Depth`

Each layer has its own `Block Depth`, and all three default deep. A single block of colour only
reads as a material from directly above. From the side, the block beside it is the old ground, so
a one-deep rock face is a rock hat on dirt. It is the River tool's bed and bank bands under the
same name and means the same thing. It moves no terrain, it only sets how deep the restyling goes.

`Scree Depth` is a different parameter. It is the threshold that decides whether a column counts
as scree at all.

Erring deep costs only blocks that were going to be buried. It does cost preview size. A layer
over a hundred thousand columns at depth 32 is millions of blocks, rebuilt every time one of these
moves. If a drag gets slow, lower a depth rather than the footprint.

## Scatter

One scatter group over the result. The chance at each column comes from one of the maps the run
already produced: `Water courses`, `Scree`, `Bare rock`, `Cut ground`, `Filled ground` or
`Anywhere eroded`. Boulders where the scree piled up, driftwood along the water courses.

`Place Above` is the share of that map a column needs before anything lands on it. The chance is
rescaled from there rather than jumping, so a column barely over the line is rare. The group's own
`Strength Factor` decides how many of the likely columns get an object.

The group is the Biome Brush's object layer: a weighted blueprint set, `Min Spacing` measured in
each object's footprint, random yaw and flip, per-entry offsets, its own
[mask](../glossary.md#mask) and presets. See
[Biome Brush → a blueprint's own offset](biome-brush.md#a-blueprints-own-offset).

Objects sit on the surface after erosion, not on the ground the stroke started from.

## The preview

The world's own blocks are hidden wherever the result writes, so what you see is what Enter
produces.

The tool needs this. A cut previews as air, and air renders as nothing, so a cut drawn over intact
terrain shows no change at all. Drawing the doomed blocks in a removal colour, which this tool used
to do, puts the ground being removed on top of the ground being added and hides what you are
dialling the sliders against.

The preview is drawn solid and without a pulse for the same reason. You are judging a material and
a depth against the terrain around it.

The status line under `Water Source` reports columns painted, droplets done out of droplets asked
for, and blocks cut, filled and coloured.

## Gotchas

- **Paint the ridge, not the gully.** The stroke is where the water starts. The erosion happens
  downhill of it, within `Channel Reach`.
- **`Channel Depth` past about 0.2 is a trench.** Every column in reach bottoms out against
  `Max Cut`, so the top half of the slider looks the same.
- **Enter clears the selection.** Left standing, it would simulate over ground that has already
  been eroded and erode it again.
- **Undo means two things.** With a selection up, Undo clears the selection, since nothing has
  been written yet. With none up it reaches Axiom's undo and takes the committed blocks back.
  Delete and `Clear` always mean the selection.
- **One history entry.** The air that cuts the ground down and the sediment that piles up commit
  together, so one undo takes back the whole erosion.
- **Colouring lands only where the water ran.** Without that gate, bare rock above 55° would
  repaint every natural cliff in the footprint, including the margin you never painted.
- **`Scree` needs `Slumping`.** It reads the slump pass, so at 0 passes there is nothing to find.
- **The footprint is capped at 768 blocks a side.** It is the painted area grown by the reach, so a
  long drag at a large reach can ask for millions of columns. Past the cap the tool clamps it
  around the painted centre and says so in the panel.
- **One surface per column.** Overhangs are not represented. A cut stops at the first non-solid
  block under the surface, so it exposes a cave rather than breaking through its roof, and a column
  that hit one takes no colouring.
- **Sediment settling into water is placed dry.** It is not waterlogged and does not displace the
  water above it.
- **Plant clearing reaches four blocks.** A trunk over a deeper cut has to go by hand.
- **The same seed and settings give the same terrain.** Each droplet seeds itself from the run's
  seed and its own index, not from a shared stream, so the result does not depend on machine speed
  or where the batches were cut.
- **Presets do not store the painted selection.** That is selection state, the same split the
  Biome Brush makes.
- **A preset saved before the sliders were renamed still loads.** The stored keys kept the old
  names, `Density` and `Capacity`, while the panel moved to `Amount` and `Channel Depth`.

## Keys

Actions this tool claims, in Axiom's terms (see [Keys](../concepts.md#keys)):

| Action | What it does |
|---|---|
| `Right mouse` | Paint or erase the water source, per `Mode` |
| `Enter` | Apply the erosion |
| `Delete` | Clear the painted selection |
| `Undo` | Clear the painted selection if one is up, otherwise Axiom's undo |
| `Escape` | Cancel the stroke in progress |

No Minecraft keybinding of its own and no number key. Select it from Axiom's toolbar.

## Related

- [River](river-tool.md) - the other tool that moves terrain. Its source trace reads this tool's
  heightmap
- [Biome Brush](biome-brush.md) - dresses a surface instead of moving it, and supplies the scatter
- [Slab Brush](slab-brush.md) - the other finishing pass over shaped terrain
- [Concepts → Preview, then commit](../concepts.md#preview-then-commit)
- [Concepts → Masks](../concepts.md#masks)
- [Concepts → Presets](../concepts.md#presets)
