↑ [[Notes from Claude v2]]

# v2 Path Paving

The stone paths that lead from every bridge to the middle of a platform, and the small plaza where they meet.

## In plain words

When a bridge touches a platform, its end tile becomes the start of a path. From there the platform walks tile by tile to its centre tile. That zigzag of tiles is smoothed into a curve, and stone slabs are laid along the curve, 4 slabs wide.

In the middle the paths meet in a **plaza**: a square for up to 4 paths, a pentagon for 5, a hexagon for 6, up to 8 sides. A lamp stands in its centre. For now the lamp is a plain cube.

Every slab belongs to the tile under it. When that tile falls, its slabs break with it.

## Mind map

```mermaid
mindmap
  root((Path paving))
    Where
      From each bridge end
      To the centre tile
    Laying stones
      Smooth curve
      Three patterns of 4 x 4
      Cut smaller in bends
    Plaza
      4 to 8 sides
      One side per path
      Lamp is a cube
    Breaking
      Slab goes with its tile
    Same everywhere
      Only bridge ends are sent
      Every machine lays the same stones
```

![[redo3_plaza_preview.jpg]]

The three plaza shapes, from the preview made before it was built.

## How it works, step by step

```mermaid
flowchart TD
  A["Bridges end on this platform, server"] --> B["Their end tiles and sides are sent to everyone"]
  B --> C["Each machine walks tile by tile to the centre"]
  C --> D["The zigzag becomes a smooth curve"]
  D --> E["Plan the plaza: how many sides, how big"]
  E --> F["Lay copies of three stone patterns along the curve"]
  F --> G["Where it bends too much, use smaller pieces"]
  G --> H["Stop each lane at the plaza or at another path"]
  H --> I["Lay the plaza rings and the lamp point"]
  I --> J["The prop graph spawns the slab meshes"]
  J --> K["A tile falls: its slabs break"]
```

1. The server collects the end tile of every bridge and which side it leaves by. Only these are [[v2 Words to Know#Replication|replicated]].
2. The platform waits 3 s after it appears, so most bridges are known. When a bridge is added later it lays the paving again, half a second later.
3. Two paths that meet become one: the second path stops at the edge of the first.
4. A path that would reach the plaza at a bad angle gets a turn and a short straight piece, so it always ends square on a side.
5. The pattern, its mirroring and small wobbles come from a fixed calculation of tile numbers, not from chance, so every machine lays the same stones.
6. Once the leader has reached the platform (or a tile has fallen) the paving is frozen and never laid again.

## Classes

The paving has no class of its own. It is part of the platform.

```mermaid
classDiagram
  class AMyHexBridge {
    end tile
  }
  class AMyHexPlatform {
    PathStartTiles
    BuildBridgePaths()
    BuildPathPaving()
    GetPavingSlabs()
    GetPathPlaza()
  }
  class ScatterNode["Hex Platform Tile Scatter node"] {
    Paving pin
    Lamp pin
  }
  class PCG_HexTileProps3 {
    spawns slabs and lamp
  }
  AMyHexBridge --> AMyHexPlatform : gives start tiles
  AMyHexPlatform --> ScatterNode : list of slabs
  ScatterNode --> PCG_HexTileProps3 : points
```

| Piece | What it does |
|---|---|
| `AMyHexPlatform::BuildBridgePaths` | Walks from each bridge tile to the centre |
| `AMyHexPlatform::BuildPathPaving` | Curve, patterns, bends, plaza |
| `FHexPavingSlab` | One laid stone: place, size, bend, and the tile it belongs to |
| `FHexPathPlaza` | The finished plaza: centre, sides, size |
| Hex Platform Tile Scatter node | Turns the slabs and the lamp into PCG points |
| `SM_PathSlab_1x1`, `_2x1`, `_2x2` | The three slab meshes; the material `M_PathSlab` bends them a little |
| `GC_PathSlab_*` | The broken versions |

## What you can change

On `BP_MyHexPlatform`, category **Hex Platform > Paving**:

| Setting | Default | What it does |
|---|---|---|
| `bPaveBridgePaths` | on | Paving on or off |
| `PavingCellSize` | 40 cm | Size of a small slab (doubles at HexRadius 200) |
| `PavingCellsAcross` | 4 | Path width in slabs |
| `PavingMaxBend` | 14 degrees | Lower means smaller stones in bends |
| `PavingSmoothing` | 10 | How strongly the zigzag is smoothed |
| `bPavePlaza` | on | Plaza on or off |
| `PavingPlazaSideCells` | 6 | Smallest plaza side, in slabs |
| `PavingPlazaSizeRatio` | 0.15 | How much the plaza grows on big platforms |
| `PavingPatterns` | 3 patterns | The stone patterns themselves |

**To see what it does:** type `Aura.PathPavingDebug 1` in the console. Curves are drawn red, cuts cyan, slabs orange, the plaza yellow. With 2 it also writes a text file per platform.

The lamp: swap the cube in `PCG_HexTileProps3`, where the Lamp pin leads to a spawner.

## Good to know

- Everything is worked out on each machine from the bridge ends, so it costs no network traffic.
- If a tile under a slab's centre does not exist (a notch in the outline), that slab is left out.
- No rocks or ice stand on path tiles; the props keep clear of them.

## How it got here

- **25 to 30 October:** built in four rounds (thread "Pave bridge paths with stone patterns"): the paths, better bends, the plaza, and then paths that spread over more sides. It was committed on 15 November with the other work from Talal's PC.
- In a test run 25 of 47 platforms got a plaza and all 5,339 stones matched the test program.

## Still open

- The lamp is still a cube.
- Hexagon plazas look busy, with small stones and uneven gaps. A cleaner ring layout was proposed, not built.
- On some platforms a path bows outwards before it reaches its plaza side.
- If a bridge falls and a new one lands on the same tile from another side, the old path still points to the old bridge.

More detail: [[Redo3 Path Paving]] (v1).

---
← [[v2 Hex Bridges]] · [[Notes from Claude v2]] · next: [[v2 Tile Props]] →
