↑ [[Notes from Claude v2]]

# v2 Hex Path

The endless path you run along: how it grows ahead of you, how the game knows who leads, and when platforms fall behind you.

## In plain words

One actor, the **path spawner**, sits at the start of the level. It draws a long curve ([[v2 Words to Know#Spline|spline]]) and adds 100 m to it whenever a player gets close to its end. Each piece is a **segment**. A segment runs a [[v2 Words to Know#PCG|PCG]] graph once, and that graph places the platforms ([[v2 Hex Platforms]]). Then the bridges are built ([[v2 Hex Bridges]]).

Each platform knows how far along the path it stands. When you land on one, the game notes that distance. The player with the biggest distance is the **leader**. Every platform behind the leader's platform starts to collapse; the one the leader stands on holds until they move on. Platforms left far behind are deleted.

Only the [[v2 Words to Know#Server, client and host|server]] does all this. Clients get the finished platforms.

> [!note] StartupMap is twice as big
> The distances on this page are for normal size (`HexRadius` 100). StartupMap uses 200, so there a segment is 200 m long and everything along the path is twice as wide.

## Mind map

```mermaid
mindmap
  root((Hex path))
    Growing
      Path spawner
      100 m segments
      Checks every quarter second
    Scale
      One HexRadius knob
      Heights never scale
    Ranking
      Platform you landed on
      Ties lead together
    Collapse
      Waits for bridges
      Waits for the leader
    Clean up
      Platforms 200 m behind
      Segments 300 m behind
    Not merged yet
      Ships grow the path PR 29
      Caves PR 31
```

## How it works, step by step

```mermaid
flowchart TD
  A["A player is within 150 m of the path end"] --> B["Path spawner adds a 100 m segment"]
  B --> C["The segment's PCG graph places the platforms"]
  C --> D["Bridges are planned and built"]
  B --> E["A sentinel wave starts for this segment"]
  F["A player lands on a platform"] --> G["Player state stores the platform's distance"]
  G --> H["Game state sorts the players: who leads"]
  H --> I["Every platform behind the leader is released"]
  D --> J{"Bridges ready and released?"}
  I --> J
  J -- "yes" --> K["The platform collapses tile by tile"]
  H --> L["Platforms 200 m behind the leader are deleted"]
```

1. At the start the spawner builds 2 segments. Then, every 0.25 s, it checks whether any player is within `ExtendDistance` of the end. If so it adds one segment.
2. The direction bends with smooth noise, up to 60 degrees either side of the start direction, so the path never loops back over itself. The same `NoiseSeed` always gives the same path.
3. Each segment places its platforms once and is never run again, so growing the path never touches old platforms.
4. When you land, `AMyCharPlayer::BaseChange` tells your player state, and `AMyGameState::UpdatePlayerRanking` sorts everyone. Walking across a big platform does not change your rank; landing on the next one does.
5. A platform starts to collapse only when two things are true: its bridges exist, and the leader stands on a platform further along the path. Without the first rule, bridges would be built from broken edges.
6. A platform is deleted when it is 200 m behind the leader and nobody is on it or on one of its bridges. At most 4 go per frame.

How a platform falls apart is on [[v2 Pillars and Breaking]].

## One size knob

`HexRadius` on the path spawner scales the whole path: tile size, platform spacing, bridge lengths and segment length. The layout was tuned for 100, StartupMap uses 200. Heights never scale. Change it only on the spawner, not on the platform Blueprint.

## Classes

```mermaid
classDiagram
  class AMyHexPathSpawner {
    HexRadius
    ExtendPath()
    CheckPlayers()
  }
  class AMyHexPathSegment {
    SegmentSpline
    PCGComponent
  }
  class AMyHexPlatform {
    SplineDistance
    StartCollapsing()
  }
  class AMyGameState {
    PlayerRanking
    UpdatePlayerRanking()
  }
  class AMyPlayerState {
    CurrentPlatform
    PlatformSplineDistance
  }
  AMyHexPathSpawner --> AMyHexPathSegment : spawns
  AMyHexPathSegment --> AMyHexPlatform : its graph places
  AMyPlayerState --> AMyGameState : I landed further
  AMyGameState --> AMyHexPlatform : releases
```

| Class | Based on | What it does |
|---|---|---|
| `AMyHexPathSpawner` (`BP_MyHexPathSpawner`) | Actor, server only | Grows the path, owns the size knob, also holds the sentinel wave and fog settings |
| `AMyHexPathSegment` (`BP_MyHexPathSegment`) | Actor, server only | One 100 m piece; runs the platform graph once |
| `AMyHexPlatform` (`BP_MyHexPlatform`) | Actor, replicated | One platform; collapses and deletes itself |
| `AMyGameState` | `AGameStateBase` | Sorts the players and releases the platforms behind the leader |
| `AMyPlayerState` | `APlayerState` | Remembers your last platform and its distance, so your rank survives a respawn |
| `UMyHexBridgeSubsystem` | World subsystem | Besides bridges, finds the leader's body and how far along the path it is |

## What you can change

On `BP_MyHexPathSpawner` in the level (distances are for HexRadius 100):

| Setting | Default | What it does |
|---|---|---|
| `HexRadius` | 100 | Size of everything |
| `SegmentLength` | 10000 (100 m) | Length added each time |
| `ExtendDistance` | 15000 (150 m) | How close you must be before the path grows |
| `MaxYawDeviation` | 60 | How sharply the path may bend |
| `HeightNoiseAmplitude` | 0 | More than 0 makes the path go up and down |
| `NoiseSeed` | 17.31 | A different number gives a different path |
| `DestroySegmentsBehindDistance` | 30000 (300 m) | When old segments are removed |

On `BP_MyHexPlatform`: `bCollapseOnlyWhenLeadLands` (on), `CullBehindDistance` (200 m, not scaled by HexRadius), `bKeepWhileAnyPlayerIsOnIt` (on).

## Good to know

- Until somebody lands on a platform there is no leader, so nothing collapses and nothing is deleted.
- A new setting that changes a platform's shape must be [[v2 Words to Know#Replication|replicated]] as "initial only". Otherwise clients build a different platform from the server.
- The leader is still printed on screen as red debug text. There is no proper HUD element for it yet.

> [!warning] Not in your game yet: ships grow the path too (PR 29)
> On `redo3` only players grow the path, so a ship flying ahead reaches the end of the world. PR 29 lets ships count as well, measured along the lanes, with a new spawner setting **Ship Path Growth**: None, Crewed, or All (default). With All, an empty ship that no teammate runs with still grows a segment and a sentinel wave about every 200 m. Not compiled or tried in Unreal yet.

The caves that will replace some segments are on [[v2 Hex Caves]].

## How it got here

- **3 October:** the growing path and its segments (the first Claude session, before the project had threads).
- **5 to 7 October:** ranking by platform distance, collapse only after the leader, one `HexRadius` knob (threads "Track leaders by spline distance", "Platform activation logic fix", "platform and bridge system uptill hex radius scale").
- **23 November:** one collapse duration per platform instead of chains with changing pauses (PR 15).
- **13 December:** ships grow the path (thread "Extend hex path for ships ahead", PR 29, open).

## Still open

- Nobody has reported a two-player test of the collapse and delete rules on their own.
- The leader is not shown in the HUD.
- The path curve is never shortened, so looking things up on it gets slowly dearer in a very long run (item 13 of the [[v2 Pillars and Breaking#Making it faster|savings list]]).

More detail: [[Redo3 Hex Path and Ranking]] (v1).

---
[[Notes from Claude v2]] · next: [[v2 Hex Platforms]] →
