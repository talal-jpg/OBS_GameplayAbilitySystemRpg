↑ [[Notes from Claude v2]]

# v2 Burrower

The 20 m machine that hunts you and eats the tiles under your feet.

## In plain words

Ten seconds after you start, a Burrower appears 30 m behind you. It flies through the ground, always towards you, and its spinning rotor breaks every tile it touches. When it is close it circles you at 25 m and cuts a ring around you, so you have to keep moving. If you fly a ship, it circles the ship instead.

It never hurts you directly. It only takes the ground away.

You can kill it like any other enemy. It falls limp, pays XP, and 30 s later a new one comes.

## Mind map

```mermaid
mindmap
  root((Burrower))
    Who it is
      An AMyEnemyChar
      Own ability system
      No abilities
    What it does
      Follows its player
      Circles at 25 m
      Circles your ship
      Rotor breaks tiles
      Touch breaks bridges
    Spawner
      One per player
      First after 10 s
      Next after 30 s
    Body
      Bends along its path
      Swims in a wave
      Hoses swing
    Death
      Keeps flying, limp
      Lands on tiles
      Pays XP
```

![[redo3_Burrower_overview.jpg]]

## What it does, step by step

```mermaid
flowchart TD
  A["Spawner, on the server: your countdown ends"] --> B["Burrower appears 30 m behind you"]
  B --> C["Flies towards you, faster when far away"]
  C --> D{"Close enough?"}
  D -- "no" --> C
  D -- "you are on foot" --> E["Circles you at 25 m"]
  D -- "you are on a ship" --> F["Circles the ship at about 43 m"]
  C --> G["Rotor box touches a tile: the tile falls"]
  E --> G
  C --> H["Body touches a bridge: the whole bridge falls"]
  G --> I["The same tiles fall on every machine"]
  C --> J["Health 0: limp body flies on, lands, gone after 10 s"]
  J --> K["30 s later the next one"]
```

- **Moving.** All steering is in its own C++, on the server. It passes through everything and turns at most 40 degrees per second, so a sharp turn gets you away for a moment.
- **Speed.** 14 m/s near you, up to 32 m/s when it is far behind, more when it chases a ship.
- **Tiles.** Every 0.05 s it checks a box around the rotor. The hit tiles go through the same collapse as any other tile ([[v2 Pillars and Breaking]]).
- **Bridges.** Every 0.1 s it checks its whole body. One touch and the complete bridge falls, starting at the touch point ([[v2 Hex Bridges]]).
- **Body.** The first joint leads, the others follow the same path like a snake, with a swimming wave on top.

## Its class and ability system

This is what Talal asked about in particular:

| Question | Answer |
|---|---|
| What class is it? | `BP_Burrower` > `ABurrowerCharacter` > `AMyEnemyChar` > `AMyCharBase` > `ACharacter` |
| Where is the [[v2 Words to Know#ASC\|ASC]]? | On the Burrower itself. `AMyEnemyChar` makes it in its constructor |
| Attribute set? | The normal `UMyAttributeSet`, also from `AMyEnemyChar`. So every weapon works on it |
| Owner and avatar? | Both are the Burrower |
| When does `InitAbilityActorInfo` run? | In `AMyEnemyChar::BeginPlay`, on the server and on every client |
| When does it get abilities? | **Never.** Its `StartupAbilities` list is empty. Cutting and circling are plain C++ |
| How does it get its health? | The server applies three effects right after `BeginPlay` (`InitializeBurrowerAttributes`): Primary, Secondary, Vital. Same ones as the Warrior enemy |
| Its level? | 1. In a match: Easy 1, Normal 1, Hard 2, Very Hard 3, Nightmare 4 |
| Who controls it? | A plain `AAIController`, only so that its movement runs |
| What does a kill pay? | The Warrior's `XPReward` at its level |

The other actors side by side: [[v2 Ability System]].

## When it dies

1. The server's `Die` runs once and tells every machine.
2. Each machine remembers its speed and turn at that moment.
3. The [[v2 Words to Know#Control Rig|Control Rig]] `CR_Burrower` lets the body go limp and gives it that speed, so it flies on and crashes onto the tiles instead of dropping like a stone.
4. The body stays 10 s.

## Classes

```mermaid
classDiagram
  class AMyEnemyChar {
    ability system
    attributes
    health bar
  }
  class ABurrowerCharacter {
    UpdateFollow()
    CheckRotorTiles()
    CheckBridgeTouch()
    InitializeBurrowerAttributes()
  }
  class UBurrowerSpawnSubsystem {
    Poll()
    SpawnBehind()
  }
  class UBurrowerSettings {
    BurrowerClass
    SpawnInterval
  }
  class UBurrowerAnimInstance {
    19 values for the rig
  }
  AMyEnemyChar <|-- ABurrowerCharacter
  UBurrowerSpawnSubsystem --> UBurrowerSettings : reads
  UBurrowerSpawnSubsystem --> ABurrowerCharacter : spawns
  ABurrowerCharacter --> UBurrowerAnimInstance : speed, death
```

| Class or asset | What it does |
|---|---|
| `ABurrowerCharacter` | The enemy: follow, circle, cut, touch bridges, die |
| `UBurrowerSpawnSubsystem` | One countdown per player, server only |
| `UBurrowerSettings` | Project Settings > Game > **Burrower** |
| `UBurrowerAnimInstance`, `ABP_Burrower` | Pass speed, wave and death to the rig |
| `CR_Burrower` | Bends the body, spins the rotor, swings the hoses, runs the limp body |
| `PA_Burrower` | Five capsules: what you hit and what falls |
| `SK_Burrower` | The model, 71 bones, 1.2 million triangles |

## What you can change

| Setting | Where | Default |
|---|---|---|
| `bEnabled` | Project Settings > Burrower | on |
| `AllowedMaps` | same | empty = every map |
| `FirstSpawnDelay`, `SpawnInterval` | same | 10 s, 30 s |
| `MaxAlivePerPlayer` | same | 1 |
| `bTargetShipBorneDuringMatch` | same | on: it also hunts players on ships in a match |
| `FollowSpeed`, `CatchUpSpeed`, `TurnRate` | `BP_Burrower`, Follow | 1400, 3200 (14 and 32 m/s), 40 degrees/s |
| `bOrbitEnabled`, `OrbitRadiusPlayer` | `BP_Burrower`, Orbit | on, 2500 (25 m) |
| `RotorBoxPadding`, `bCutTopPlatforms`, `bCutBottomPlatforms` | `BP_Burrower`, Rotor | 50 cm, on, on |
| `bCollapseBridgesOnTouch` | `BP_Burrower`, Bridges | on |
| `BodyWaveAmplitudeDeg` | `BP_Burrower`, Body Wave | 12 degrees |

**Try it** (on the host): `Aura.Burrower.SpawnNow`, `Aura.Burrower.KillAll`, `Aura.Burrower.DebugOrbit 1`, `Aura.Burrower.DebugRotorBox 1`.

## Good to know

- Stand still and you lose your ground: with `StopDistance` 0 it aims right at you.
- Players pass through its body; only its rotor and its touch on bridges matter.
- The rotor box is not on a bone. A server does not always move bones, so the box sits at a fixed place on the mesh.
- No Burrower appears on a dedicated server, because the enemies' health bar crashes there.

> [!warning] Not in your game yet
> - **PR 26:** the 14 swinging upper hose bodies move from the rig into the [[v2 Words to Know#Physics Asset|physics asset]]. Same motion, easier to edit. PC steps: `Docs/Burrower/HOSES_FROM_PA_PC_CHECKS.md`.
> - **PR 30:** the comic look in crimson, violet and amber, with 2 material slots instead of 45. Until then it is plain grey.

![[v2_burrower_new_look.jpg]]
*The Burrower in the new look (render, PR 30).*

## How it got here

- **5 to 12 November:** modelled from Talal's note [[horizon fish like burrower]] and five pictures: first split into coloured parts (7, 21, then 45), then built and rigged in Blender.
- **21 to 22 November:** the enemy itself (PR 8), then a corpse that keeps its speed and a body that follows its path (PR 14).
- **27 to 29 November:** circling you and your ship, and breaking whole bridges (PR 23).
- **13 December:** hoses into the physics asset (PR 26, open). **13 to 22 December:** the look (PR 30, open).

All of it in the thread "Move Burrower hose bodies into physics asset" (earlier title: "Model, rig and export the burrower creature"); the look is from "Texture the sentinels and Burrower".

## Still open

- A ship faster than about 74 m/s shakes it off its circle.
- Its health at level 2 and up depends on curves nobody checked, and its XP was never tested with a real kill.
- [[v2 Words to Know#Nanite|Nanite]] is off on its model. Script `bw_02_nanite.py` turns it on.
- A few armour plates may cut into each other in steep climbs.

More detail: [[Redo3 Burrower]] (v1).

---
← [[v2 Mech Sentinels]] · [[Notes from Claude v2]] · next: [[v2 Airship]] →
