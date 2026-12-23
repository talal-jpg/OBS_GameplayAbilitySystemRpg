↑ [[Notes from Claude v2]]

# v2 Mech Character

The player's mech: what each key does, where its health and abilities live, and what happens from death to respawn.

## In plain words

You play `BP_MyCharMech`. Its body is in the world, but its [[v2 Words to Know#ASC|ability system]] (health, mana, abilities, XP, level) lives on your **[[v2 Words to Know#GameMode, GameState and PlayerState|PlayerState]]**, not on the body. So when the body dies, nothing is lost. The next body just picks everything up again.

When you die the mech falls limp and is eaten away into glowing cubes. After 5 s you get a new body on the platform just ahead of the leader.

## Mind map

```mermaid
mindmap
  root((Mech character))
    Keys
      Left mouse gun
      Right mouse beam
      Space jump and hover
      Shift boost or grapple
    Ability system
      Lives on the PlayerState
      Survives death
      Abilities given once
    Death
      Ragdoll
      Turns into cubes
      Input stops
    Respawn
      5 s later
      Ahead of the leader
      Effect after 2 s
    Body
      Hard landing roll
      Joint limits
      New jetpack, PR 32
```

## Keys and abilities

| Key | Ability | Page |
|---|---|---|
| Left mouse | `GA_GunShootBP`: gun | [[v2 Beam and Gun]] |
| Right mouse, hold and release | `GA_BeamBP`: beam with splash | [[v2 Beam and Gun]] |
| Space | `GA_JumpHover`: jump, air jump, hover | [[v2 Jump and Hover]] |
| Shift on the ground or while hovering | `GA_BoostBP`: boost | this page |
| Shift in the air | `GA_BPGrappleSwing2`: grapple | [[v2 Grapple Swing]] |
| No key | `GA_ListenForAttribEvents`: passive, turns kills into XP | [[v2 Ability System]] |

The **boost** does not start while you fall, so one Shift press never starts both boost and grapple.

## From birth to respawn

```mermaid
flowchart TD
  A["The controller takes over a mech body"] --> B["InitAbilityActorInfo: owner PlayerState, avatar this mech"]
  B --> C{"Abilities given before?"}
  C -- "no, first body" --> D["Start values, then all abilities, once"]
  C -- "yes, respawn or back from a ship" --> E["Only refill health and mana"]
  D --> F["Playing"]
  E --> F
  F --> G["Health reaches 0, server"]
  G --> H["Everybody sees it die: limp, eaten into cubes"]
  H --> I["2 s later: respawn effect at the new place"]
  I --> J["5 s after death: old body removed, new body"]
  J --> A
```

1. `InitAbilityActorInfo` runs on the server in `PossessedBy` and on each client in `OnRep_PlayerState`, for every new body.
2. The **first** body gives the start attributes and all abilities. Later bodies only refill health and mana. Points you spent are kept.
3. `AMyCharPlayer::Die` runs once, sets the tag `State.Dead` everywhere, and stops moving and turning.
4. The mesh swaps to a dissolving material and `NS_Claude_Disintegrate` plays. The [[v2 Words to Know#Control Rig|Control Rig]] makes the body fall limp.
5. `AMyGameMode` looks for the nearest platform ahead of the leader, plays `NS_Claude_RespawnFX` there and puts the new body down. Falling out of the world counts too.

A new round makes a new PlayerState, so level and XP start over then ([[v2 Matches and Lobby]]).

## Other body things

- **Hard landing:** after flying, landing faster than 12 m/s plays the fall to roll animation, turned to where you were going.
- **Joint limits:** all 17 joints of the [[v2 Words to Know#Physics Asset|physics asset]] have soft limits, so the limp body does not bend the wrong way.
- **Jetpack:** a thruster mesh sits on `JetPackSocket`.

> [!warning] Not in your game yet: new jetpacks (PR 32)
> A back pack and two heel thrusters in the mech's own style, for `JetPackSocket` and two new foot sockets. The meshes and textures are ready in `SourceArt/MechJetpack`. In Unreal you run `ue_import_mech_jetpack.py` and then follow the Blueprint steps in its README.

![[v2_mech_jetpack.jpg]]
*The mech with its new jetpacks (render, PR 32).*

## Classes

```mermaid
classDiagram
  class AMyCharBase {
    StartupAbilities
    JetPackMeshComponent
  }
  class AMyCharPlayer {
    Die()
    Landed()
    HardLandingMinSpeed
  }
  class BP_MyCharMech
  class AMyPlayerState {
    ability system
    attributes
    Level
  }
  class AMyGameMode {
    RespawnDelay
    FindRespawnSpot()
  }
  class UMyAnimInstance {
    bIsDead
    StartDisintegrate()
  }
  AMyCharBase <|-- AMyCharPlayer
  AMyCharPlayer <|-- BP_MyCharMech
  AMyCharPlayer --> AMyPlayerState : uses its ability system
  AMyGameMode --> AMyCharPlayer : new body
  AMyCharPlayer --> UMyAnimInstance : I died
```

| Class | What it does |
|---|---|
| `AMyCharBase` | Shared by player and enemies: start ability lists, death basics |
| `AMyCharPlayer` | The mech: keys to abilities, death, hard landing, jump settings |
| `AMyPlayerState` | Owns ability system, attributes, XP and level |
| `AMyPlayerController2` | Input, screen effects, damage numbers |
| `AMyGameMode` | Decides when and where you come back |
| `UMyAnimInstance`, `ABP_MyCharMech`, `CR_Mech` | Animation, limp body, disintegrate |

## What you can change

| Setting | Where | Default |
|---|---|---|
| `RespawnDelay` | GameMode, **Respawn** | 5 s |
| `RespawnFXLeadTime` | GameMode | 3 s before the new body |
| `bRespawnEnabled` | GameMode | on |
| `HardLandingMinSpeed` | mech, **HardLanding** | 1200 |
| `bHardLandingEnabled`, `HardLandingMontage` | mech | on, `AM_fallToRoll_Montage` |
| `DisintegrateSystem`, `DisintegrateDelay` | anim instance, **Death** | the cube effect, 0 s |
| `StartupAbilities`, `PassiveStartupAbilities` | mech | the abilities above |

## Good to know

- `DebugDieAfterBeginPlaySeconds` is a test switch that is 3 in C++. `BP_MyCharMech` sets it to 0. A new Blueprint child that does not set 0 dies after 3 s, again and again.
- While you fly a ship, the mech stands at the helm without a controller. Code that asks the mech for its controller gets nothing back.
- Players do not use the enemies' ragdoll and dissolve; the mech has its own.

## How it got here

- **10 October:** boost only from the ground (Talal). **18 October:** joint limits, and two fixes so abilities and death work on every machine.
- **21 to 23 October:** the disintegrate (thread "Beam and gunshot Niagara effects"). **22 October:** hard landing and the respawn effect.
- **15 November:** respawn ahead of the leader (thread "Respawn players ahead of leader", PR 4).
- **16 to 17 December:** the new jetpacks (thread "Detail airship with jetpack kit", PR 32, open).

## Still open

- Other ability keys (gun, beam, Shift) still fire while you are dead.
- In StartupMap, a second player on a host game cannot spawn once platforms cover the PlayerStart.
- XP you earn while flying a ship is lost.
- The hard landing was never tested on purpose.

More detail: [[Redo3 Mech Character]] (v1).

---
← [[v2 Jump and Hover]] · [[Notes from Claude v2]] · next: [[v2 Beam and Gun]] →
