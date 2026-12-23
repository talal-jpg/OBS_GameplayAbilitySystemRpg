↑ [[Notes from Claude v2]]

# v2 Hex Bridges

How neighbouring platforms get joined, how a bridge looks, and how it falls.

## In plain words

One manager on the server, the **bridge subsystem**, waits until a segment's platforms have all appeared. Then it plans a natural set of bridges between them and spawns one actor per bridge.

- Upper chain: **wooden bridges** with towers and a torch at the ends, hanging a little in the middle.
- Lower chain: **stone bridges**, straight, with rock under them and a torch at the ends.

A bridge is a small [[v2 Words to Know#Spline|spline]] from one tile side to another. The planks and stones are placed by a PCG graph on every machine from that spline, so only the two ends travel over the network.

A bridge falls in two ways. When one of its two end tiles breaks, it falls apart from that end. When a Burrower touches it anywhere, the whole bridge comes down from that spot in both directions.

## Mind map

```mermaid
mindmap
  root((Hex bridges))
    Planning on the server
      Wait for all platforms
      Pairs in the same chain
      Rules against crossing
      Nine passes
    Two kinds
      Wood on top, sags
      Stone below, straight
      Torch at both ends
    Falling
      End tile breaks
      Burrower touches it
      Never rebuilt there
    Sent to clients
      Two ends only
      Pieces built locally
```

![[redo3_curve.jpg]]

A wooden bridge on a curved test line.

## How a bridge is made

```mermaid
flowchart TD
  A["Platforms appear on the server"] --> B["Wait a moment until no more arrive"]
  B --> C["Find pairs that are close enough, same chain"]
  C --> D["Nine passes choose the bridges"]
  D --> E{"Both ends on the lower chain?"}
  E -- "yes" --> F["Stone bridge: BP_MyHexBridge2"]
  E -- "no" --> G["Wooden bridge: BP_MyHexBridge"]
  F --> H["Every machine builds the pieces"]
  G --> H
  D --> I["Tell the platforms their bridges are ready"]
  I --> J["Now they may collapse"]
```

The nine passes, in plain words:

1. **Spine:** join the big centre platforms along the path first, so you can always run forward.
2. **Tree:** join everything else as cheaply as possible, so nothing is cut off.
3. **Loop, Leaf, Route, Bypass, Branch:** add a few extra bridges where the walk around would be long, or where losing one bridge would split the path.
4. **Fallback and Rescue:** if a platform is still alone, use looser rules to reach it.

A bridge is refused when it would cross another one, pass through a third platform, be too steep, leave a tile at a sharp angle, or when the platform already has enough bridges.

## How a bridge falls

```mermaid
flowchart LR
  A["An end tile breaks"] --> C["Pieces go one by one, 15 m per second"]
  B["A Burrower touches any piece"] --> D["Collapse starts at the touch point, both ways"]
  D --> C
  C --> E["Pieces near you turn into falling debris"]
  C --> F["The server removes the bridge"]
  D --> G["Those two tile sides never get a bridge again"]
```

- Stone breaks into [[v2 Words to Know#Geometry Collection|Geometry Collections]], wood falls as loose physics planks.
- Debris only appears within 50 m of you. Further away the pieces just vanish.
- If you stand on it, you fall when the piece under you goes.
- A player who joins late never sees debris of a bridge that is already gone.

## Classes

```mermaid
classDiagram
  class UMyHexBridgeSubsystem {
    RegisterPlatform()
    ProcessPendingPlatforms()
    NotifyBridgeCollapsing()
  }
  class UMyHexBridgeSettings {
    BridgeClass
    BottomBridgeClass
    MaxBridgeLength
  }
  class AMyHexBridge {
    Ends
    BridgeSpline
    CollapseWholeFrom()
  }
  class BP_MyHexBridge {
    wood
  }
  class BP_MyHexBridge2 {
    stone
  }
  UMyHexBridgeSubsystem --> UMyHexBridgeSettings : reads
  UMyHexBridgeSubsystem --> AMyHexBridge : spawns
  AMyHexBridge <|-- BP_MyHexBridge
  AMyHexBridge <|-- BP_MyHexBridge2
```

| Class | What it is | What it does |
|---|---|---|
| `UMyHexBridgeSubsystem` | World subsystem | Plans and spawns bridges (server); also knows the leader and the path curve |
| `UMyHexBridgeSettings` | Project settings | All planner numbers |
| `AMyHexBridge` | Replicated actor | One bridge: its two ends, its pieces, its collapse |
| `BP_MyHexBridge` | Blueprint, graph `PCG_Bridge` | Wooden bridge |
| `BP_MyHexBridge2` | Blueprint, graph `PCG_Bridge2` | Stone bridge |

## What you can change

**Project Settings > Game > Hex Bridges** (saved in `DefaultGame.ini`):

| Setting | Now | What it does |
|---|---|---|
| `MaxBridgeLength` | 9000 (90 m) | Longest bridge (doubles at HexRadius 200) |
| `MaxSlopeDegrees` | 51 | Steepest bridge |
| `MaxBridgesSmall / Medium / Large` | 10 each | Most bridges on one platform |
| `bAllowCrossChain` | off | Bridges between the lower and the upper chain |
| `bCurvedBridges` | on | Bridges may bend a little |
| `bDrawDebug` | off | Draws every planned bridge in the colour of its pass |

**On the two bridge Blueprints:** `SagRatio` (how much wooden bridges hang), `CollapseSpeed` (1500 cm/s), `DebrisMaxDistance` (50 m), `DebrisLifeSpan` (8 s), `MaxDebrisPieces`, `MaxDrawDistance`.

**To test a collapse:** type `Aura.CollapseBridges X Y Z Radius` in the console. It works in Simulate too.

## Good to know

- Planning happens on the server only. Clients just receive the ends.
- The sag is added after planning, so the slope rule does not know about it.
- `DestroyDelay` is 0: the server removes the bridge as soon as its own collapse is done, which can cut a slower client's collapse short by a moment.
- `steps.md` in the game repo describes the first setup of 3 October. The names and numbers there are old.

## How it got here

- **3 October:** first version, a straight bridge to everything in reach. Many crossed each other.
- **6 October:** the planner was rewritten: 0 crossing bridges instead of 82 on Talal's level (thread "Natural bridge placement").
- **13 October:** the wooden bridge from two reference pictures (thread "platform and bridge system uptill hex radius scale").
- **17 to 24 October:** the stone bridge, collapse from the broken end, lighter debris (threads "Overlapping Geometry Collections" and "Collapsing bridges").
- **31 October:** stone bridge back to its narrow first width, with torches (thread "Restore narrower v1 bottom bridge").
- **1 November:** torch fire removed, light kept, because the fire was expensive.
- **29 November:** whole bridge falls when a Burrower touches it (PR 23).

## Still open

- Torch light is still pure yellow and very bright; a warmer, weaker one was suggested.
- Falling stone pieces do not fade into the fog (needs two lines of C++).
- The three times wider stone meshes (`SM_Bridge2_*_W`) are unused and can be deleted.
- Talal never said whether a few ramps between the chains are wanted (`bAllowCrossChain`).
- Platforms with only one bridge are more common than before (89 instead of 35 on the test level).

More detail: [[Redo3 Hex Bridges]] (v1).

---
← [[v2 Hex Platforms]] · [[Notes from Claude v2]] · next: [[v2 Path Paving]] →
