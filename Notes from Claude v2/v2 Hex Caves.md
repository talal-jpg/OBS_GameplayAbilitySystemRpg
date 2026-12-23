↑ [[Notes from Claude v2]]

# v2 Hex Caves

Long caves of hexagon pillars that replace a piece of the path now and then, with two tracks that wind around each other. From Talal's note [[TODOsCave]].

> [!warning] Not in your game yet
> The caves are in **PR 31**, which is open. The code was written while Talal's PC was offline, so it has not been compiled or tried in Unreal.

## In plain words

After 3 to 6 normal pieces of path, the path spawner makes a **cave** instead: 300 m long, three times a normal piece. (All sizes here are for `HexRadius` 100. In StartupMap everything is twice as big, so the cave is 600 m long.) Think of a long, slightly twisted box that follows the path. Its walls, floor and roof are made of hexagon pillars pointing inwards. A few are missing, so light falls in.

Inside run **two tracks** of hex tiles. They wind around each other one and a half times, so the track that starts left ends right. Both start and end on the path, beside each other.

The server sends the shape of the path piece and one [[v2 Words to Know#Seed|seed]], once. Every machine builds the same 5,000 or so pillars from that.

## Mind map

```mermaid
mindmap
  root((Hex caves))
    When
      After 3 to 6 segments
      300 m long
      Same seed, same places
    Walls
      Twisted box of pillars
      Bumps and bulges
      4 percent gaps for light
    Tracks
      Two, wind around each other
      5 tiles wide
      Steepest about 21 degrees
    Light
      One lamp every 50 m
    Not done yet
      Ranking inside
      Minimap
      Enemies avoid walls
```

## How it works, step by step

```mermaid
flowchart TD
  A["Path spawner needs a new piece"] --> B{"Enough platform pieces since the last cave?"}
  B -- "no" --> C["Normal segment with platforms"]
  B -- "yes" --> D["Cave segment, 300 m"]
  D --> E["Server sends the path piece and a seed, once"]
  E --> F["Every machine: bend the line with noise, but not at the mouths"]
  F --> G["Four walls of hexagon pillars, some left out"]
  G --> H["Two tracks around the middle line"]
  H --> I["Lights along the middle"]
  I --> J["The cave goes dormant: no more network traffic"]
```

1. The number of normal pieces between caves is picked by chance from `NoiseSeed`, so the same seed gives caves in the same places. The first piece is always platforms.
2. The cave's middle line wanders sideways and up and down, but the wandering fades out in the last 40 m at both ends, so the mouths meet the path.
3. The box slowly turns a quarter turn over its length, and gets wider and narrower.
4. If the tracks would touch the walls, they wind in a tighter circle by themselves.

## Classes

```mermaid
classDiagram
  class AMyHexPathSpawner {
    bSpawnCaves
    CaveSegmentClass
    CaveSegmentLength
    IsCaveSegment()
  }
  class AMyHexPathSegment {
    InitSegment()
  }
  class AMyHexCaveSegment {
    WallISM
    TrackISM
    TrackSplineA
    TrackSplineB
    BuildData
  }
  AMyHexPathSegment <|-- AMyHexCaveSegment
  AMyHexPathSpawner --> AMyHexCaveSegment : every 3 to 6 pieces
```

| Class | What it does |
|---|---|
| `AMyHexCaveSegment` (new) | A path segment that builds a cave instead of platforms |
| `FMyHexCaveBuildData` | The small package the server sends: the path piece, scale and seed |
| `AMyHexPathSpawner` | Decides when a cave comes |

## What you can change

On `BP_MyHexPathSpawner`, category **Hex Path > Caves**: `bSpawnCaves` (on), `MinPlatformSegmentsBetweenCaves` (3), `MaxPlatformSegmentsBetweenCaves` (6), `CaveSegmentLength` (300 m), `CaveSegmentClass` (your own Blueprint child, once you make one), `bSentinelWavesInCaves` (off).

On the cave itself, category **Hex Cave**:

| Setting | Default | What it does |
|---|---|---|
| `CaveHalfWidth`, `CaveHalfHeight` | 3000, 2000 | Size of the box: 60 m wide, 40 m high |
| `TwistTurns` | 0.25 | How far the box turns over its length |
| `WallHexRadius`, `WallTileDepth` | 300, 600 (3 and 6 m) | Size and length of a wall pillar |
| `WallJitter` | 150 (1.5 m) | How rough the walls are |
| `WallGapChance` | 0.04 | Share of missing pillars |
| `TrackBraidHalfTurns` | 3 | How often the tracks swap sides |
| `TrackWidthTiles` | 5 | Track width |
| `LightSpacing`, `LightIntensity`, `LightColor` | 5000 (50 m), 800, light blue | The lamps |

The wall and track mesh are both `HexPillar` for now. Any hexagon pillar works, because the code measures the mesh.

You can add rocks and ice with your own PCG graph: give it the splines with the tags `HexCave` (middle line) or `HexCaveTrack` (the tracks).

## Not done yet

- Running on the tracks does not count as "landed". Ranking, respawn and collapse still use the last platform before the cave.
- The minimap does not draw caves.
- Sentinels and the Burrower do not avoid the cave walls. That is why no sentinel wave starts in a cave.
- About 5,000 pillars appear in one frame, on every machine. If that makes the game stutter, the building has to be spread out.
- Nobody has seen it yet: light, look, and whether the mouths fit the platforms.

## First test in Unreal

1. Build the project with PR 31 merged into a test branch.
2. Press Play and run on. The log says `segment N is a cave` and how many tiles it made.
3. Walk both tracks from end to end. Look at slopes, head room and both mouths.
4. Play with a host and one client. Both logs must show the same tile counts.

---
← [[v2 Look and Atmosphere]] · [[Notes from Claude v2]] · next: [[v2 Minimap]] →
