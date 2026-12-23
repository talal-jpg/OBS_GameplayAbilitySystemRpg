↑ [[Notes from Claude v2]]

# v2 Hex Platforms

How each 100 m piece of path gets filled with platforms, and why every player sees the same ones.

## In plain words

One [[v2 Words to Know#PCG|PCG]] graph, `PCG_SplineIHexPlatformsFromSpline`, does all the placing. It runs once per path segment, on the server only. It builds two layers (distances for `HexRadius` 100, twice that in StartupMap):

- a **lower chain**: big platforms on the path and to both sides, ringed by medium ones, and those ringed by small ones,
- an **upper chain** above it, set halfway between the lower ones, with short pillars so it does not block the bridges below.

The graph does not send tiles over the network. It gives each platform five numbers (size, outline seed, distance along the path, hex size, pillar height). Every machine builds the same hundreds of tiles from those five numbers.

## Mind map

```mermaid
mindmap
  root((Hex platforms))
    Lower chain
      Centre size 11 to 12
      Sides size 6 to 9
      Medium ring 3 to 5
      Small ring 1 to 2
      BP_MyHexPlatformBottom
    Upper chain
      Big size 10 to 11
      Own rings
      Short pillars
      BP_MyHexPlatform
    Rules
      Keep clear of the world
      Nearest first
      Server only
    Same on every machine
      Five numbers sent once
      Tiles built locally
```

## How it works, step by step

```mermaid
flowchart TD
  A["New segment, server"] --> B["Read the segment: its curve and scale"]
  B --> C["Look for platforms and bridges already there"]
  C --> D["Lower chain: centre and side platforms, shrink to fit"]
  D --> E["Medium rings, then small rings"]
  E --> F["Sort by distance along the path"]
  F --> G["Spawn BP_MyHexPlatformBottom, tag HexLower"]
  C --> H["Upper chain the same way, lifted, short pillars"]
  H --> I["Sort, then spawn BP_MyHexPlatform, tag HexUpper"]
  G --> J["Every machine builds the tiles in BeginPlay"]
  I --> J
  J --> K["Bridges, then props, paving and fog, nearest first"]
```

1. The graph reads the segment's piece of the path. It works in "layout space", as if `HexRadius` were 100, and scales the result at the end. That is why one knob can resize everything ([[v2 Hex Path#One size knob]]).
2. It turns what is already in the world into obstacles, so a new segment never lands on an old platform or bridge.
3. **Centre platforms** stand every 50 m on the path (size 11 or 12). **Side platforms** stand 42 to 48 m left and right (size 6 to 9); about 15% are skipped so it looks natural.
4. A platform that would not fit is made smaller, or dropped when it gets too small.
5. **Rings:** medium platforms (size 3 to 5) around each big one, small ones (size 1 to 2) around each medium one.
6. The **upper chain** does the same with its own platforms, then moves up.
7. Both chains are sorted, so the platforms nearest to you appear first.

"Size" means rings of tiles around the middle one. At HexRadius 100, size 1 is about 5 m across, size 2 about 8 m and size 11 up to 40 m.

## Classes

```mermaid
classDiagram
  class AMyHexPathSegment {
    PCGComponent
    HexRadius
    LayoutScale
  }
  class PCGGraph["PCG_SplineIHexPlatformsFromSpline"] {
    lower chain
    upper chain
  }
  class AMyHexPlatform {
    GridSize
    NoiseOffset
    SplineDistance
    HexRadius
    VerticalScaling
    BuildHexGrid()
  }
  class BP_MyHexPlatformBottom {
    bIsBottomPlatform = true
  }
  AMyHexPathSegment --> PCGGraph : runs once
  PCGGraph --> AMyHexPlatform : spawns
  AMyHexPlatform <|-- BP_MyHexPlatformBottom
```

| Piece | What it is | What it does |
|---|---|---|
| `PCG_SplineIHexPlatformsFromSpline` | PCG graph | The whole layout |
| `AMyHexPathSegment` | Actor, server only | Runs the graph and hands it the scale numbers |
| `AMyHexPlatform` | Actor, replicated | Builds its tiles from the five numbers on every machine |
| `BP_MyHexPlatform` | Blueprint | Upper chain platform, breaks into ice pillars |
| `BP_MyHexPlatformBottom` | Child of it | Lower chain platform, own pillar mesh |
| Hex Platform Tile Scatter (`UPCGHexPlatformTilesSettings`) | Our own PCG node | Gives the prop graphs one point per tile ([[v2 Tile Props]]) |
| `UMyHexTilePropsScheduler` | World subsystem | Runs each platform's props, paving and fog, nearest first, two at a time |

## The five numbers

| Number on the platform | What it decides |
|---|---|
| `GridSize` | How many rings of tiles |
| `NoiseOffset` | The outline: which tiles are cut away |
| `SplineDistance` | How far along the path it is (ranking, collapse) |
| `HexRadius` | How big one tile is |
| `VerticalScaling` | How long the pillars are (upper chain only) |

They are [[v2 Words to Know#Replication|replicated]] once, before the client builds the platform. This fixed the early bug where client and server had completely different platforms.

## What you can change

- **In the graph:** spacing of the streams, the share of side platforms that is skipped, ring sizes. All distances are for HexRadius 100, so in StartupMap (200) they come out twice as big.
- **Height of the upper chain:** the node in the red box, `UpFinal_Lift`. On 22 October the lift in use was the node `TransformPoints_0` at 60 m, with `UpFinal_Lift` not connected. Check which one your graph uses.
- **On the platform Blueprint:** `NoiseFrequency`, `NoiseStrength`, `NoiseCurve` for the outline.

> [!caution] Do not add a Bounding Shape to the three world queries
> In UE 5.8 it makes the segment build itself again and again until the editor crashes. A comment in the graph says so too.

## Good to know

- The graph runs on the server only, so a tag or a PCG value never reaches a client. Anything a client needs must be one of the replicated numbers.
- Any platform class the graph spawns must stay a child of `BP_MyHexPlatform`, or bridges, ranking and clean up do not see it.
- Some small ring platforms stand too high or low for a bridge. Talal accepted that.
- A segment costs about 80 to 90 ms to build, spread over several frames.

## How it got here

- **5 to 6 October:** from a straight line of platforms to streams, rings and an upper chain (thread "Natural hex platform layout in PCG").
- **7 October:** the whole layout scales with one knob (thread "platform and bridge system uptill hex radius scale").
- **12 October:** the graph tidied left to right, with a node by node walkthrough on 22 October (thread "Hex PCG graph walkthroughs").
- **24 October:** separate Blueprint for the lower chain.
- **21 October to 22 November:** a separate actor for small floating top platforms was tried and taken out again.
- **22 November:** nearest platforms first (thread "Tune platform collapse and build order", PR 15).

## Still open

- Check the odd settings seen on 22 October: the 60 m lift, and `InB` 2.0 on the vertical scaling.
- The walkthrough describes the graph of 12 October, before the later changes.
- Each segment still searches the world for old platforms (about 8 ms). Handing them over directly was suggested, not built.

More detail: [[Redo3 Hex Platform PCG]] (v1).

---
← [[v2 Hex Path]] · [[Notes from Claude v2]] · next: [[v2 Hex Bridges]] →
