↑ [[Notes from Claude v2]]

# v2 Mech Sentinels

The flying swarm: how hundreds of robots fit in the game, where they come from, how they choose you, and what you can tune.

## In plain words

A sentinel is **not an actor**. It is a row of numbers in Unreal's [[v2 Words to Know#Mass|Mass]] system: position, health, target, state. A few small programs run over all rows every frame. That is why hundreds are possible.

You see each one as a copy of the same mesh, plus tentacles made by [[v2 Words to Know#Niagara|Niagara]] for the ones near the camera.

When one gets hit, the server puts its numbers into **one shared GAS actor**, lets GAS do the damage maths, and writes the result back into the row. Talal's phrase for this was "GAS logic, Mass storage".

## Mind map

```mermaid
mindmap
  root((Mech sentinels))
    Storage
      Rows in Mass
      No actors
      One GAS helper
    Waves
      One per path segment
      Bigger each time
      At most 500 alive
    Behaviour
      Pick a player
      Circle 15 m out
      Fire bullets
      Steer around platforms
    Buffs from wave 3
      Armor blue
      Speed cyan
      Damage orange
    Death
      Falls 2.5 s
      Pays XP
    Clients
      Get snapshots
      Only draw
    Open in PR 30
      Lag fix
      New model
      Comic look
```

![[redo3_swarm.jpg]]

The first model, still the one in the game.

## From a path segment to your screen

```mermaid
flowchart TD
  A["A new path segment appears"] --> B["Wave spawner starts the next wave, 2 s later"]
  B --> C["Sentinels appear at the 4 top corners of the segment"]
  C --> D["Each picks a player who still has room"]
  D --> E["Flies there, around platforms and other sentinels"]
  E --> F["Circles 11 to 19 m out, 2 to 9 m up"]
  F --> G["Fires bullets, the server decides if they hit"]
  G --> H["Health 0: falls for 2.5 s, pays XP"]
  E --> I["Server sends every client a snapshot: where each one is and what it does"]
  I --> J["Clients draw the swarm smoothly between snapshots"]
```

1. **Waves.** `AMechSentinelWaveSpawner` stands in the level and listens to the path. Segment 1 starts wave 1, segment 2 wave 2, and so on.
2. **Choosing you.** Each sentinel looks again every 1.25 s or so. It takes the nearest player who has fewer than 10 attackers. If everybody is full, it joins the least crowded one.
3. **Orbit.** Each one has its own circle, height, speed and direction, so the swarm looks alive.
4. **Shooting.** Within 25 m it fires. The bullet flies on the server at 75 m/s and hits the first player in its way. It can miss.
5. **Ships.** The swarm attacks a ship only while somebody flies it or mans a gun ([[v2 Airship]]).

## How waves grow

| Wave | Count | Health | Damage | XP per kill |
|---|---|---|---|---|
| 1 | 20 | 120 | 3 | 10 |
| 5 | 30 | 168 | 3.7 | 12 |
| 10 | 44 | 240 | 4.5 | 15 |
| 20 | 70 | 420 | 6.9 | 23 |
| 40 | 110 | 840 | 12 | 35 |

In a match the difficulty scales this again ([[v2 Matches and Lobby]]).

**Buffs.** From wave 3 on, a sentinel may buff itself. The colour on its body tells you which one: **steel blue** = armor x1.75 for 6 s, **cyan** = speed x1.5 for 4 s, **orange** = damage x1.5 for 5 s.

## When you hit one

1. The server tests your shot against each sentinel's simple capsule. There is no normal collision on them.
2. `AMechSentinelGASProxy` loads that sentinel, runs the damage effect, and gives the numbers back.
3. Armor takes a part away. At armor 4 that is about 19%.
4. A damage number shows on your screen, and a kill sends you `KillXP`.

The gun's damage to sentinels comes from the same `GE_GunShootDamage` as for characters.

## Classes

```mermaid
classDiagram
  direction LR
  class AMechSentinelWaveSpawner {
    EntityConfig
    MaxAlive
    StartWaves()
    StopWaves()
    DespawnAll()
  }
  class UMechSentinelSwarmSubsystem {
    the hub
    FireSentinelBullet()
  }
  class UMechSentinelSwarmRules {
    MaxAttackersPerPlayer
    KillXP
    self buffs
  }
  class AMechSentinelGASProxy {
    one per world
  }
  class UMechSentinelCombatLibrary {
    damage in an area
  }
  class AMechSentinelBulletRelay {
    bullets on every screen
  }
  class AMechSentinelClientBubbleInfo {
    snapshots, one per client
  }
  AMechSentinelWaveSpawner --> UMechSentinelSwarmSubsystem : creates sentinels
  UMechSentinelSwarmSubsystem --> UMechSentinelSwarmRules : reads
  UMechSentinelSwarmSubsystem --> AMechSentinelGASProxy : damage maths
  UMechSentinelSwarmSubsystem --> AMechSentinelBulletRelay : shows bullets
  UMechSentinelCombatLibrary --> UMechSentinelSwarmSubsystem : your hits
  UMechSentinelSwarmSubsystem --> AMechSentinelClientBubbleInfo : to clients
```

| Class or asset | What it does |
|---|---|
| `AMechSentinelWaveSpawner` | The one actor you place. Makes the waves, counts who is alive |
| `UMechSentinelSwarmSubsystem` | The hub: rules, targets, hits, bullets, deaths |
| `DA_MechSentinelConfig` | What a sentinel is made of: start numbers, movement, orbit, bullets, meshes |
| `DA_MechSentinelSwarmRules` | Rules for the whole swarm; set on `BP_MyGameMode` |
| `UMechSentinelCombatLibrary` | Blueprint functions to hurt or stun sentinels in an area |
| `UMechSentinelHitCapsuleComponent` | Put it on a projectile or a sword so it hits sentinels |
| `..._Copy` classes | Our own versions of Unreal's Mass movement and drawing, made for flying |

## What you can change

| Setting | Where | Default |
|---|---|---|
| Health, armor, damage, attacks per second | `DA_MechSentinelConfig`, Mech Sentinel [[v2 Words to Know#Mass\|trait]] | 120, 4, 3, 0.6 |
| `MovementSpeed` | same trait | 900 (9 m/s) |
| `OrbitRadius`, `OrbitHeightMin/Max`, `OrbitSpeed` | same trait, Parameters | 1500, 200 to 900, 400 (15 m, 2 to 9 m, 4 m/s) |
| `AttackRange` | same trait | 2500 (25 m) |
| `bRangedAttack` | same trait | on (off = melee) |
| `MaxAttackersPerPlayer` | `DA_MechSentinelSwarmRules` | 10 |
| `KillXP` | same rules | 10 |
| `SelfBuffChance`, `bEnableSelfBuffs` | same rules | 0.25, on |
| `CurveBaseWave.Count`, `WaveCurves` | wave spawner in the level | 20, the table above |
| `CountMultiplier`, `MaxAlive` | wave spawner | 1, 500 in StartupMap |
| `SegmentsBetweenSentinelWaves` | path spawner | 0 (2 = a wave every third segment) |

**In a new level:** place a *Mech Sentinel Wave Spawner* (in the level itself, never spawned while playing), set `EntityConfig` to `DA_MechSentinelConfig`, and use a GameMode with `SentinelSwarmRules` set. The demo map `L_MechSentinelDemo` shows it.

**Look inside:** `mech.Sentinel.DebugObstacles 1` draws the platform shapes the swarm avoids.

## Good to know

- Keep `AttackRange` above about 21 m with this orbit, or the outer ones circle without shooting.
- Keep bullet speed at 7500; the drawn bullet has that speed built in.
- On a client a sentinel cannot be asked for hits or tags. Do such checks on the server.
- `Config/DefaultMass.ini` turns off one engine part that crashes UE 5.8 as soon as a client joins, and turns ours on. Do not remove it.

> [!warning] Not in your game yet: PR 30
> - **Lag fix.** On clients the swarm moved about once a second. All sentinels travel in one package per client, and that package hit Unreal's limit of 100 KB/s. The PR sends far less (clients guess ahead, the server only corrects) and raises the limit to 300 KB/s. To check the cause first: run `net.DisableBandwithThrottling 1` on the host; if clients turn smooth, that was it.
> - **New head** with about 520,000 triangles ([[v2 Words to Know#Nanite|Nanite]]) and tentacles twice as long.
> - **Comic look** for sentinels and Burrower: crimson, violet and amber plates with ink lines. One script imports it all: `SourceArt/EnemyInk/ue_enemy_ink.py`.

![[v2_sentinel_new_look.jpg]]
*A sentinel in the new look (render, PR 30).*

## How it got here

- **15 to 16 November:** the swarm, the fix for the crash when a client joins, and the demo map (thread "sentinel swarm waves", PRs 3 and 6).
- **21 November:** a wave per path segment, buffs, flying around platforms (PR 7).
- **22 November:** damage numbers, one gun damage for all, kill XP, orbit and bullets (PRs 9 to 12).
- **24 to 28 November:** beam splash, ships as targets, difficulty (PRs 18, 19, 20), XP per wave and gaps between waves (PR 21).
- **13 to 22 December:** lag fix, new model and comic look (thread "Texture the sentinels and Burrower", PR 30, open).

## Still open

- The damage may be too high: twelve sentinels killed the mech in about 8 s in the first test.
- `GE_GunShootDamage` is 1 in git, so the gun hardly hurts them until that is decided.
- A client who shoots at a fast sentinel aims at where it was a moment ago; there is no correction for that.

More detail: [[MechSentinel Index]] (eleven pages on the first version) and [[Redo3 Mech Sentinel Updates]] (v1).

---
← [[v2 Ability System]] · [[Notes from Claude v2]] · next: [[v2 Burrower]] →
