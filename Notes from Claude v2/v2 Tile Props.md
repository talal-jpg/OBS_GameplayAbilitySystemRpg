↑ [[Notes from Claude v2]]

# v2 Tile Props

The ice shards, snow piles and rocks that stand on the platforms, and how they break with their tile.

## In plain words

After a platform has built its tiles, it runs a [[v2 Words to Know#PCG|PCG]] graph on every machine that puts props on them. The graph in use is `PCG_HexTileProps3`, the **ice shard crown**: tall ice spikes and snow along the rim, the middle left open to walk.

Each prop remembers the number of the tile it stands on. When that tile falls, the platform finds all props with that number, removes them, and shows pieces instead if you are close.

## Mind map

```mermaid
mindmap
  root((Tile props))
    Placing
      Ice crown on the rim
      Middle stays open
      Paths stay clear
      Paving and lamp too
    Order
      Nearest platform first
      Two at a time
    Tile number
      Stored in every prop
      Finds what to break
    Breaking
      Near: pieces
      Far: baked fall or vanish
    Older layers
      Rocks and ruins
      Ice cliffs
```

![[redo3_ice_shard_crown.jpg]]

The ice shard crown.

## How it works, step by step

```mermaid
flowchart TD
  A["Platform builds its tiles"] --> B["One info record per tile: number, top, open sides, rings from the edge"]
  B --> C["Wait 3 s for the bridges and paths"]
  C --> D["Queue: platforms nearest along the path go first"]
  D --> E["PCG_HexTileProps3 places ice, snow, slabs and the lamp"]
  E --> F["The platform notes which mesh groups hold props of which tile"]
  G["A tile falls"] --> H{"How far from the player on this machine?"}
  H -- "within 50 m" --> I["Props break into pieces"]
  H -- "up to 200 m" --> J["Cheap baked fall, if one is set"]
  H -- "further" --> K["Props just vanish"]
```

1. `BuildTileInfos` makes one small record per tile. The PCG node **Hex Platform Tile Scatter** reads these and gives the graph one point per tile, with the tile number, how far it is from the rim and how far from a path.
2. The graph builds clusters on rim tiles: a tall spire, ridges, snow at the foot. Bigger platforms get a sparse second row.
3. All props of the same mesh are drawn as one [[v2 Words to Know#Instanced mesh|instanced mesh]], so thousands of props stay cheap.
4. When a tile falls, the platform looks through those meshes for props with that tile number and removes them.

## Classes

```mermaid
classDiagram
  class AMyHexPlatform {
    TileInfos
    TilePropsPCG
    HexTileProps2
    BreakTileProps()
  }
  class UMyHexTilePropsScheduler {
    nearest first
    2 at a time
  }
  class ScatterNode["Hex Platform Tile Scatter node"] {
    one point per tile
  }
  class PCG_HexTileProps3 {
    ice shard crown
  }
  class UMyHexPillarBreakSubsystem {
    far breaks
  }
  AMyHexPlatform --> UMyHexTilePropsScheduler : queue me
  UMyHexTilePropsScheduler --> AMyHexPlatform : your turn
  AMyHexPlatform --> PCG_HexTileProps3 : runs
  PCG_HexTileProps3 --> ScatterNode : starts from
  AMyHexPlatform --> UMyHexPillarBreakSubsystem : far away tiles
```

| Piece | What it does |
|---|---|
| `AMyHexPlatform` | Keeps the tile records, runs the graphs, breaks the props |
| `UMyHexTilePropsScheduler` | Lets the nearest platforms generate first |
| Hex Platform Tile Scatter node | Points for tiles, bridge paths, paving slabs and the lamp |
| `PCG_HexTileProps3` | The ice shard crown (runs on the component named `HexTileProps2`) |
| `PCG_HexTileProps`, `PCG_HexTileProps2` | Older layers: rocks and ruins, ice cliffs. Kept, not running |
| `UMyHexPillarBreakSubsystem` | Plays the cheap far away breaks ([[v2 Pillars and Breaking]]) |

## What you can change

- **Which props:** the graph set on the `HexTileProps2` component of `BP_MyHexPlatform`. Put `PCG_HexTileProps2` there to get the ice cliffs back.
- **What they break into:** the `PropBreakables` map on the Blueprint (mesh to [[v2 Words to Know#Geometry Collection|Geometry Collection]]). A mesh that is not in the map just vanishes.
- **Distances:** `BreakEffectsMaxDistance` (50 m, full break), `FarBreakMaxDistance` (200 m), `PropMaxDrawDistance` (0 = no limit in C++; the Blueprint has its own value).
- **How many platforms at once:** console variable `Aura.HexPropsConcurrency` (2).
- **Off completely:** `bSpawnTileProps`.

## Good to know

- Nothing about props is sent over the network. Every machine gets the same result from the same [[v2 Words to Know#Seed|seeds]].
- Once a platform is frozen (the leader is there, or a tile fell) its props are never placed again.
- The ice and rock packs (**FrozenNorseEnvironment** and **AncientTechCity**, 4.3 GB, from Fab) are not in git because the repo is public. A fresh clone needs them downloaded again.

## How it got here

- **16 October:** rocks and ruins, breaking with their tile (thread "Rocks and ruins on hex tiles").
- **17 to 18 October:** ice cliffs, then the ice shard crown, with walkways kept free from every bridge to the centre (thread "Overlapping Geometry Collections").
- **20 October:** pieces only near your own player (thread "Break effects only near the player").
- **24 October:** simpler far versions of the meshes and draw distances (thread "Add far-break ISMs for distant tiles").
- **22 November:** nearest platforms first (PR 15).

## Still open

- No small ice flakes appear: in the graph `Jitter_Flake` is not connected to `Spawn_Flake`. A few other nodes are loose too.
- Far away props vanish instead of falling until baked meshes are put into `FarPropMeshes`.
- Big ice clusters can hang over the outer edge.

More detail: [[Redo3 Hex Tile Props]] (v1).

---
← [[v2 Path Paving]] · [[Notes from Claude v2]] · next: [[v2 Pillars and Breaking]] →
