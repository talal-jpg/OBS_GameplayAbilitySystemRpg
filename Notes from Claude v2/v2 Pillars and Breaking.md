↑ [[Notes from Claude v2]]

# v2 Pillars and Breaking

What a platform is made of, when it starts to fall apart, how each pillar breaks, and how to make all of it cheaper to run.

## In plain words

A platform is one [[v2 Words to Know#Instanced mesh|instanced mesh]]: hundreds of copies of one hexagon pillar. Upper platforms use the ice pillar `HexPillar` with a different height for each tile. Lower platforms use one tall rock pillar, `SM_HexRockPillar`.

When the leader moves on to a platform further along, every platform behind starts to lose its tiles, a few at a time. A platform just behind the leader takes 60 s to disappear. One far behind takes 20 s. Big or small makes no difference: platforms at the same distance finish together.

The server only decides **which** tile falls. What you see is made on your own machine and depends on how close you are:

- within 50 m: the pillar breaks into real falling pieces,
- 50 to 200 m: a cheap baked fall (once Talal's baked meshes are in; until then it vanishes),
- further: it just vanishes.

## Mind map

```mermaid
mindmap
  root((Pillars and breaking))
    When
      Behind the leader
      60 s near, 20 s far
      Same end for every size
    How it looks
      Near: real pieces
      Middle: baked fall
      Far: vanishes
    Limits
      64 pillars at once
      2 new per frame
      Gone after 6 s
    What falls with a tile
      Its props and slabs
      Bridges that end there
      Minimap update
    Making it faster
      October pass halved GPU time
      December list of 13 ideas
```

## When a platform falls

```mermaid
flowchart TD
  A["The leader lands on a platform further along"] --> B["Every platform behind is released"]
  B --> C{"Are its bridges built?"}
  C -- "yes" --> D["After 0.5 s the first tiles fall"]
  D --> E["Ten times a second: how many tiles should be gone by now?"]
  E --> F["Pick a random chain of up to 15 neighbouring tiles"]
  F --> G["One tile every 0.1 s"]
  G --> E
  H["The leader gets further away"] --> I["The collapse speeds up"]
  I --> E
```

- The platform the leader stands on never falls. Tiles that vanish under the leader are the work of a Burrower's rotor ([[v2 Burrower]]).
- The first platform of the level also falls, once the leader stands on another one.

## How one tile breaks

```mermaid
flowchart TD
  A["The server picks a tile and sends its number"] --> B["Every machine removes that pillar"]
  B --> C{"Distance to your own player"}
  C -- "under 50 m" --> D["Broken pillar appears, falls apart outwards"]
  C -- "50 to 200 m" --> E["Baked fall, or nothing yet"]
  C -- "more" --> F["Nothing"]
  B --> G["Props, slabs, bridges and the minimap react"]
  D --> H["Removed after 6 s"]
```

Near pieces are [[v2 Words to Know#Geometry Collection|Geometry Collections]]. Upper pillars have three (short, middle, tall) and the closest one is stretched to the exact height. Lower pillars all have the same height, so one is enough.

A client that joins late just removes the tiles that already fell, without pieces.

## Classes

```mermaid
classDiagram
  class AMyGameState {
    ActivatePlatformsUpTo()
    CollapseStartBehindLead
  }
  class AMyHexPlatform {
    HexPillarsISM
    ActivatedTiles
    UpdateCollapse()
    ActivateHex()
  }
  class UMyHexPillarBreakSubsystem {
    QueueBreak()
    MaxActive 64
    AddFarBreak()
  }
  class ABurrowerCharacter {
    rotor cuts tiles
  }
  AMyGameState --> AMyHexPlatform : releases
  ABurrowerCharacter --> AMyHexPlatform : ActivateTilesInWorldBox
  AMyHexPlatform --> UMyHexPillarBreakSubsystem : break this pillar
```

| Class | What it does |
|---|---|
| `AMyHexPlatform` | Builds the pillars, runs the collapse on the server, sends the fallen tiles (`ActivatedTiles`), picks near, far or nothing |
| `AMyGameState` | Releases every platform behind the leader's |
| `UMyHexPillarBreakSubsystem` | One world-wide limit for pieces; also plays the far falls. Not on a dedicated server |
| `BP_MyHexPlatform`, `BP_MyHexPlatformBottom` | Hold the meshes, the broken versions and the draw distances |

## What you can change

On `BP_MyHexPlatform`, category **Hex Platform > Collapse** (distances for HexRadius 100):

| Setting | Default | What it does |
|---|---|---|
| `CollapseDurationNearLead` | 60 s | Time to lose all tiles, just behind the leader |
| `CollapseDurationFarBehind` | 20 s | The same, far behind |
| `CollapseEaseStartDistance` | 5000 (50 m) | Where it starts to speed up |
| `CollapseFarBehindDistance` | 25000 (250 m) | Where it is at full speed |
| `CollapseEaseExponent` | 2 | 1 = even, higher = speeds up later and harder |
| `CollapseChainsPerPlatform` | 12 | In how many groups the tiles go |

**Pieces:** `TopPillarBreak` and `BottomPillarBreak` (most pillars at once 64, new ones per frame 2, outward push 120). **Distances:** `BreakEffectsMaxDistance` 50 m, `FarBreakMaxDistance` 200 m.

**To test:** `Aura.BreakTopPlatform 1` drops one chain of the nearest upper platform, `Aura.BreakTopPlatform 0` drops all of it, and `Aura.BreakTopPlatform 1 0 0 0 1` takes a lower platform near the given point. `Aura.PillarBreakStats` prints the counts.

## Making it faster

**Done on 24 October** (thread "Add far-break ISMs for distant tiles"): simpler far versions of all meshes, draw distances, no moving-surface pass for the pillars, unshadowed torches. The graphics card's time per frame went from 60 to 68 ms down to 33 to 36 ms.

**The December list** (thread "Build hex caves and find compute savings", 15 December). None of it is built yet. Best first:

| # | Idea | Helps | Gain | Work |
|---|---|---|---|---|
| 1 | Tell the shadow system that pillars do not change, so their shadows are not redrawn every frame | Graphics card | High | Small |
| 2 | Simpler reflections instead of Lumen (`r.ReflectionMethod 2`), then drop mesh distance fields | Graphics card, its memory | High | Small |
| 3 | Let finished platforms and bridges go [[v2 Words to Know#Relevant and dormant\|dormant]] | Network, server | High | Medium |
| 4 | Keep pillars out of the navigation mesh and add all tiles in one call | Hitches | High | Small |
| 5 | Spawn a segment's platforms over several frames | Hitches | Medium | Large |
| 6 | Let the bridge planner work about 4 ms per frame and go on in the next | Hitches | Medium | Medium |
| 7 | No collision on small props and on the bridge wood | Physics | Medium | Small |
| 8 | Limit the pieces of one falling bridge | Physics, graphics card | Medium | Small |
| 9 | Merge and test PR 30 (lighter sentinel traffic) | Network | High | Small |
| 10 | One list of falling tiles per platform instead of a timer per tile | Processor | Low | Small |
| 11 | One "who leads" check for all platforms instead of one each | Processor | Low | Medium |
| 12 | No overlap events on pillars, once projectiles use hits | Hitches | Low | Medium |
| 13 | Shorten the path curve behind the players | Processor, memory | Low | Medium |

Quick wins are 1, 2, 4 and 9. The numbers behind this list are partly estimates, because Talal's PC was offline.

Measure before and after in a Standalone game with `stat unit` and `stat gpu`. The full report: https://claude.ai/artifact/Ucw5UwjfU3XPrBJLnJW4tW

## Good to know

- Pieces are only for show and differ on each machine. Never build game rules on where they land.
- Set the pillar Geometry Collections on the Blueprint, never in the C++ constructor; loading them there breaks them.
- When tiles disappear, [[v2 Words to Know#Lumen|Lumen]] redraws the area, and that costs more than the pieces. So the pieces are kept out of Lumen.

## How it got here

- **20 October:** pillars turned to face outward; effects only near your own player.
- **24 to 25 October:** the optimisation pass, upper pillars break into pieces, and the far falls.
- **31 October to 5 November:** the hex rock pillar with glacier ice sides (thread "Build material from ArtStation reference").
- **15 November:** lower pillars break too (PR 5).
- **22 November:** collapse behind the leader, one duration for every size (thread "Tune platform collapse and build order", PR 15). Tested: platforms at the same distance finish within half a second of each other.

## Still open

- The baked far-fall meshes from Houdini (a 3D simulation program) are missing. The export files are on Talal's PC in `Saved/Exports/TilePropSim`.
- The top texture of `M_Pillar1` jumps at tile borders since the pillars were turned. Three fixes were offered, none chosen.
- `MeshLengthLocal` on `MI_SmallPillar_HexRock` is 487.69 but the pillar is 1000 long, so its fog fade is off.

More detail: [[Redo3 Hex Pillars and Breaking]] (v1).

---
← [[v2 Tile Props]] · [[Notes from Claude v2]] · next: [[v2 Look and Atmosphere]] →
