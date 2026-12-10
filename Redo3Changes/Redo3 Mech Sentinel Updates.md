↑ [[Redo3 Changes Index]]

# Mech Sentinel Updates

AuraRedo3 · redo3 · 72e821e..6ddfaab · 2026-11-22 to 2026-11-28

The Mech Sentinel swarm is the crowd of flying, tentacled robots built on Mass Entity with GAS doing the combat maths. Its design up to PR #7 is documented in [[MechSentinel Index]] and its eleven pages, written to the vault on 2026-11-22 at 01:09. This page covers only what changed after that. On 2026-11-22 Talal asked why raising `GE_GunShootDamage` did not change the damage sentinels take, for damage numbers on sentinel hits "through the Niagara data channel", for XP to the player who kills a sentinel, and for sentinels that "start circling around like the matrix swarm and fire bullets". On 2026-11-27 he asked for a spawn interval on the endless path ("the higher the more segments it skips before the next spawn") and for kill XP that can be set per wave.

What changed in the game: a hit on a sentinel now shows the same Niagara damage number as a hit on a character (PR #9). The gun's damage to sentinels comes from the same gameplay effect as its damage to characters (PR #10). A kill sends `KillXP` (10) to the killer (PR #11), scaled per wave since PR #21. Sentinels no longer close to 3.2 m and hit at once: each one circles its player on its own band about 15 m out and fires bullets that the server flies and checks, drawn on every machine with a crimson copy of the gun's tracer (PR #12). A path lane can also skip segments between sentinel waves (PR #21).

State now (origin/redo3): all of it is merged. PRs #9 to #12 merged on 2026-11-22 (`22f9a62`, `9d5367a`, `96ce1fe`, `4c3b9ef`) and PR #21 on 2026-11-28 (`f25622e`). Each change was compiled and play-tested on Talal's PC (standalone and a 2-player listen server) before it was merged. The airship, match and beam splash work later changed swarm code too. Those changes are listed in [[#Swarm changes made by other work]] and explained on their own pages. The MechSentinel pages and the repo README still describe the melee sentinels (see [[#Open items]]).

## Mind map

```mermaid
mindmap
  root((Mech Sentinel Updates))
    Damage numbers
      OnSentinelDamagedNative
      FMechSentinelDamageEvent
      ConsumeLastIncomingDamage
      Client_ShowSentinelDamageNumbers
      NDC_DamageNumbers
    Gun damage
      GetSentinelBaseDamage
      bSentinelDamageFromDamageEffect
      GE_GunShootDamage
      SentinelDamage fallback 40
    Kill XP
      GrantKillXP
      KillXP 10
      Attribute.Meta.XP event
      GA_ListenForAttribEvents on the mech
      XPMultiplier per wave
      XP wave curve
    Orbit
      MechSentinelOrbit
      Radius 1500 cm with 25 percent jitter
      Height band 200 to 900 cm
      Linear OrbitSpeed 400
      Bob and reverse circlers
      Stickiness from the orbit
    Bullets
      bRangedAttack
      FireSentinelBullet
      TickBullets sweeps
      ApplySentinelAttack
      MechSentinelBulletRelay
      NDC_GunShootHit
      NS_MechSentinelBullet
    Path lanes
      SegmentsBetweenSentinelWaves
      GetSentinelWaveNumberForSegment
      Skipped segments use no wave number
    Other work
      Airship bullet targets
      Turret aim redirect
      Match difficulty scale
      Client bubble guard
      Beam splash on sentinels
```

## How it works

```mermaid
flowchart TD
  SEG["AMyHexPathSpawner: new segment"] -- "GetSentinelWaveNumberForSegment" --> WS["AMechSentinelWaveSpawner: wave k or none"]
  WS -- "SpawnBatch writes XPMultiplier" --> ENT["Sentinel entities (server)"]
  ENT --> STEER["Steering: MechSwarm::Orbit::GetGoal"]
  STEER --> ATK["UMechSentinelAttackProcessor: inside AttackRange 2500 cm"]
  ATK -- "bRangedAttack" --> FIRE["UMechSentinelSwarmSubsystem::FireSentinelBullet"]
  FIRE -- "next tick timer" --> TICK["TickBullets: sweep the stretch flown"]
  TICK -- "first player pawn" --> HITP["ApplySentinelAttack: SentinelAttackEffect"]
  TICK -- "new bullets, one batch" --> RELAY["AMechSentinelBulletRelay::Multicast_ShowBullets"]
  RELAY --> NDC1["NDC_GunShootHit with NS_MechSentinelBullet, every machine"]
  GUN["GA_GunShoot: GetSentinelBaseDamage"] -- "QueryCapsule, ApplySpecToHits" --> APPLY["ApplyGameplayEffectSpecToSentinel"]
  APPLY -- "OnSentinelDamagedNative" --> PC["AMyPlayerController2 (server copy)"]
  PC -- "Client_ShowSentinelDamageNumbers" --> NDC2["NDC_DamageNumbers on the shooter's machine"]
  APPLY --> SYNC["SyncStateFromGAS: Health 0"]
  SYNC -- "GrantKillXP" --> XP["Attribute.Meta.XP event to the killer's avatar"]
```

1. **Waves.** When a path lane adds a segment, `AMechSentinelWaveSpawner::HandlePathSegmentSpawned` now asks the lane `GetSentinelWaveNumberForSegment(SegmentIndex)`. It returns 0 for a segment that gets no wave. With the default `SegmentsBetweenSentinelWaves` 0, every segment from `FirstSegmentWithSentinelWave` (1) on starts the next wave, as before PR #21 ([[#Wave gaps on path lanes]]).
2. **Spawn.** `SpawnBatch` writes the wave's `XPMultiplier` (from the `XP` wave curve or the hand-made wave, times the repeat growth) into `FMechSentinelAttributesFragment::XPMultiplier`. It is not a GAS attribute.
3. **Orbit.** `UMechSentinelTargetSelectionProcessor` chooses a player as before, but it now scores the current player from the sentinel's orbit. `UMechSentinelSteeringProcessor` turns `OrbitDirection` around the up axis at `MechSwarm::Orbit::GetAngularSpeed` and steers to `MechSwarm::Orbit::GetGoal`: a point on the sentinel's own circle (`OrbitRadius` 1500 cm, plus or minus `OrbitRadiusJitter` 0.25), at its own height above the target point (`OrbitHeightMin` 200 to `OrbitHeightMax` 900 cm), with a bob of `OrbitBobAmplitude` 120 cm at `OrbitBobFrequency` 0.35 Hz. `UMechSentinelObstacleAvoidanceProcessor` computes the same goal ([[#The orbit]]).
4. **Attack state.** `UMechSentinelAttackProcessor` enters the attack state inside `AttackRange` (now 2500 cm, was 450) and leaves it beyond `AttackRange x AttackExitRangeScale` (1.25, so 3125 cm). The timing is unchanged ([[MechSentinel Behaviour and Targeting#Attack state and timing]]). With `bRangedAttack` (true) each attack becomes a bullet. After the chunk loop the processor leads a moving target by its velocity times the flight time times `BulletLeadFactor` (0.8), starts the bullet `MuzzleOffset` (90 cm) in front of the sentinel and calls `FireSentinelBullet` with the current `AttackDamage`.
5. **Bullet flight.** `FireSentinelBullet` (server) adds a random error inside `BulletSpreadDegrees` (2 degrees) and traces the `Visibility` channel up to `BulletRange` (5000 cm) for the end point. It stores an `FFlyingBullet`, queues the start and end for the visuals and arms `BulletTimer` for the next tick.
6. **Hits.** `TickBullets` sweeps a sphere of `BulletRadius` (30 cm) over the stretch each bullet flew since the last tick, at `BulletSpeed` (7500 cm/s). The first player-controlled pawn on it takes `ApplySentinelAttack`: the rules' `SentinelAttackEffect` from the GAS proxy's ASC, with SetByCaller `SetDamageByCaller` = the bullet's damage ([[#Ranged attacks and bullets]]).
7. **Look.** The same tick sends that frame's new bullets (at most `MaxBulletFxPerFrame`, 64) in one `Multicast_ShowBullets` of the replicated `AMechSentinelBulletRelay`. Every machine with a view writes them into `NDC_GunShootHit` with `NS_MechSentinelBullet` as the system to spawn ([[#Bullet visuals on every machine]]).
8. **Gun hits.** `UGA_GunShoot::OnServerMouseCursorData` now puts `GetSentinelBaseDamage(Level)` into the sentinel spec: the gun's `DamageEffectClass` (`GE_GunShootDamage`) damage, or `SentinelDamage` (40) as the fallback ([[#Gun damage from the damage effect]]).
9. **Damage event.** `ApplyGameplayEffectSpecToSentinel` reads back both the health removed and the damage before the health clamp. When damage was done it broadcasts the Blueprint `OnSentinelDamaged` as before and the new C++ `OnSentinelDamagedNative`.
10. **Numbers.** Each player's `AMyPlayerController2` on the server keeps the hits its own player dealt and sends them once per frame in `Client_ShowSentinelDamageNumbers`. That client writes them into `NDC_DamageNumbers` with `WriteDamageNumber`, the same code as the character numbers ([[#Damage numbers for sentinel hits]]).
11. **Kill XP.** When health reaches 0, `SyncStateFromGAS` reads the sentinel's `XPMultiplier`, runs the kill flow ([[MechSentinel Combat and GAS#Kill flow and despawn]]) and then calls `GrantKillXP`. That sends `round(KillXP x XPMultiplier)` to the killer's avatar as the gameplay event `Attribute.Meta.XP` ([[#Kill XP]]).

## Damage numbers for sentinel hits

Before PR #9, sentinel hits showed no numbers. The character path cannot be used: `UMyAttributeSet` calls `AMyPlayerController2::ShowDamageNumber_2` with the hit character, and a sentinel is a Mass entity with no actor. The sentinel path starts on the server, where every hit is resolved, and ends in the same Niagara data channel.

```mermaid
sequenceDiagram
  participant C as Shooter client
  participant S as Server swarm subsystem
  participant P as AMyPlayerController2 on the server
  C->>S: shot, beam or projectile hit lands on the server
  S->>S: ApplyGameplayEffectSpecToSentinel, ReadBack with IncomingDamage
  S->>P: OnSentinelDamagedNative with FMechSentinelDamageEvent
  P->>P: HandleSentinelDamaged keeps own hits, queues entry
  P->>P: FlushSentinelDamageNumbers on the next tick
  P->>C: Client_ShowSentinelDamageNumbers, unreliable
  C->>C: WriteDamageNumber into NDC_DamageNumbers, drawn by NS_DamageNumbers
```

- **Unclipped damage.** `UMechSentinelAttributeSet` now adds every `IncomingDamage` execution to `LastIncomingDamage` before `Health` is clamped. `ConsumeLastIncomingDamage` reads it and `ResetDamageTracking` clears both totals; the proxy calls the reset in `SetBaseValues` and `Unload`. `AMechSentinelGASProxy::ReadBack` gained an optional `OutIncomingDamage`. A killing shot therefore shows its full value, not the health that was left, as `UMyAttributeSet` does for characters.
- **The event.** `FMechSentinelDamageEvent` (C++ only, in `MechSentinelSwarmSubsystem.h`) holds `Sentinel`, `Damage` (health removed, the value `OnSentinelDamaged` sends), `IncomingDamage` (`max(Damage, IncomingDamage)`), `Location` (the hit point, else the sentinel's position), `Instigator`, `EffectContext` and `bShielded` (`State.Sentinel.Shielded` after the hit). `OnSentinelDamagedNative` is only broadcast when something is bound and the hit did damage.
- **Who gets the number.** `AMyPlayerController2::BeginPlay` binds `HandleSentinelDamaged` on the authority only; `EndPlay` unbinds it and clears the queue. `IsSentinelDamageInstigator` accepts the hit when the effect context's instigator is the controller or owned by it (it walks the owner chain, 8 steps at most: player state, pawn, a projectile they own), or a pawn this controller possesses. Only the player who dealt the hit sees its number.
- **Flags.** Crit comes from `UMyBPFuncLib::IsCrit` on the context. Blocked comes from `UMyBPFuncLib::IsBlocked` or a shielded sentinel. Both are packed into `FSentinelDamageNumberEntry::Flags` (`Crit` 1, `Blocked` 2) and pick `CritDamageColor` or `BlockedDamageColor` as on characters.
- **Batching.** Hits can arrive from a hit timer or next to a Mass phase, so `HandleSentinelDamaged` only queues. `FlushSentinelDamageNumbers` runs once per frame on a next-tick timer and sends one unreliable RPC for all of that frame's hits (one shot can hit several sentinels). `FSentinelDamageNumberEntry` is a `FVector_NetQuantize` location, a float damage and a `uint8` of flags.
- **Client.** `Client_ShowSentinelDamageNumbers` respects the Show Damage Numbers setting (`UMyGameUserSettings::GetShowDamageNumbers`) and writes each entry through `WriteDamageNumber`, the old body of `ShowDamageNumber_2` moved into a helper (its `DebugSource` names the writer).

| Setting on `AMyPlayerController2` (category DamageNumbers) | Default | Meaning |
|---|---|---|
| `bShowSentinelDamageNumbers` | true | numbers for sentinel hits on or off (Niagara only) |
| `SentinelDamageNumberHeightOffset` | 100 cm | added to the hit point (the sentinel hit capsule's half height is 140) |
| `MaxSentinelDamageNumbersPerFrame` | 32 | server cap per player and frame; more hits that frame show no number |

Debugging: `log LogSentinelDamageNumbers Verbose` prints the server batches and the client writes.

## Gun damage from the damage effect

Talal set `GE_GunShootDamage` to 1000 in his local project and still saw sentinels take 32. Sentinel hits never read that effect: `GA_GunShoot` sent its own `SentinelDamage` (40) through `GE_SentinelDamage`, and `DamageEffectClass` only reached characters through `MyFunc`. PR #10 makes one effect set the gun's damage for both.

- **`bSentinelDamageFromDamageEffect`** (true, category Mech Sentinels, editable when `bDamageSentinels` is on) switches the new path on.
- **`GetSentinelBaseDamage(Level)`** (`BlueprintPure`) makes an outgoing spec of `DamageEffectClass` at the ability level, sets `SetDamageByCaller` to 1 as `MyFunc` does, and adds up every `Additive` modifier on `UMyAttributeSet` `IncomingDamage` (`AttemptCalculateMagnitude`). It falls back to `SentinelDamage` when the flag is off, when there is no `DamageEffectClass`, when a magnitude needs the target (or a custom calculation fails), or when the effect has no such modifier (for example an execution calculation does the damage). The result is never below 0. It needs the ability's actor info, so outside an activation it is the fallback.
- **The rest is unchanged.** The value goes into the sentinel spec as `SetDamageByCaller`. `UExecCalc_SentinelDamage` still adds the shooter's `AttackDamage x SourceAttackDamageScale` and applies armor and shield ([[MechSentinel Combat and GAS#Damage math]]). Talal's 1000 lands as about 806 on a wave 1 sentinel (armor 4 removes 19.4%).
- **Debugging.** `log LogGunShoot Verbose` prints `sentinel base damage %.1f (<source>)` per shot.

The way the shot reaches the sentinels is described in [[MechSentinel Combat and GAS#Gun shots from GA_GunShoot]]. One part moved later: the beam splash work (PR #18) moved the aim segment code out of `GA_GunShoot` into `UMechSentinelCombatLibrary::GetAimShotSegment`, so the gun and the beam share it. `UGA_GunShoot::GetSentinelShotSegment` now only calls it with `SentinelShotRange` ([[Redo3 Beam Splash]]). The gun's look and its airship and match rules are on [[Redo3 Beam and Gun FX]].

## Kill XP

```mermaid
flowchart LR
  KILL["Health reaches 0"] --> SYNC["SyncStateFromGAS: reads XPMultiplier"]
  SYNC --> GRANT["GrantKillXP (server)"]
  GRANT -- "no instigator, or XP 0" --> NONE["nothing"]
  GRANT -- "instigator ASC's avatar is a player" --> EVT["SendGameplayEventToActor: Attribute.Meta.XP"]
  EVT --> LISTEN["GA_ListenForAttribEvents on the avatar"]
  LISTEN --> INC["GE_WaitForAttribEvents: IncomingXP"]
```

- **The grant.** `UMechSentinelSwarmSubsystem::GrantKillXP(Instigator, XPMultiplier)` runs on the authority only. `XP = RoundToFloat(KillXP x max(0, XPMultiplier))`; nothing is sent when that is 0 or there is no instigator. For player hits the instigator is the player's `AMyPlayerState`, so the XP goes to the avatar of its ASC, as `UMyAttributeSet` sends an enemy character's XP reward. Only avatars that implement `IMyPlayerInterface` are rewarded. Kills from `DespawnAll` have no instigator and give nothing.
- **The rule.** `UMechSentinelSwarmRules::KillXP` (category Rewards, default 10, 0 = off). The rules asset is the one on the GameMode ([[MechSentinel Setup and Debugging#DA_MechSentinelSwarmRules]]).
- **The mech had to listen.** `BP_MyCharMech` had no `GA_ListenForAttribEvents`, so the mech ignored every XP event, Burrower kills included. PR #11 added it to its `PassiveStartupAbilities`, like `BP_MyCharPlayer`. The ability turns `Attribute.Meta.XP` into `IncomingXP` through `GE_WaitForAttribEvents`; levelling from there is Talal's existing XP flow ([[RewardingXPAndLevelingup]]).
- **Per wave (PR #21).** `FMechSentinelWave::XPMultiplier` (default 1, category Wave|Scaling) scales the reward for a wave's sentinels. In curve mode the new `FMechSentinelWaveCurves::XP` curve sets it, with default keys (1, 1) (10, 1.5) (20, 2.25) (40, 3.5), linear and growing past the last key like the other curves ([[MechSentinel Spawning and Waves#Wave curves]]). In hand-made mode the repeat growth `StatScalePerRepeat` multiplies it like health, armor and damage. The value is stored on the entity at spawn, so a sentinel keeps the reward of its own wave. Manual spawns (`SpawnSentinelsNow`) use the current wave's definition, its `XPMultiplier` included.
- **Match difficulty does not touch it.** `FMechSentinelDifficultyScale` (PR #20) has no XP factor. When a difficulty change re-resolves a wave, `CopyWaveStats` copies its `XPMultiplier` along with the other stats, unscaled by the difficulty.

Kill XP per sentinel with the defaults in curve mode (`KillXP` 10, rounded):

| Wave | 1 | 2 | 3 | 4 | 10 | 20 | 40 |
|---|---|---|---|---|---|---|---|
| XP curve factor | 1.00 | 1.06 | 1.11 | 1.17 | 1.50 | 2.25 | 3.50 |
| XP per kill | 10 | 11 | 11 | 12 | 15 | 23 | 35 |

Tests: PR #11 in the demo map, 13 kills took the mech from XP 0 to 130 and from level 1 to 3. PR #21 with a gap of 2 started waves 1 to 4 on segments 1, 4, 7 and 10, and 7 kills gave 10, 10, 11, 11, 11, 12 and 12 XP. `log LogMechSentinel Verbose` prints `Kill XP <xp> (KillXP <k> x wave <m>) to <avatar>`.

## The orbit

Before PR #12 an attacker held a spot on a 320 cm sphere around its player (`OrbitRadius`), and the spot turned at `OrbitAngularSpeed` (35 deg/s). Now each sentinel has its own band, defined in the new header `MechSentinelOrbit.h` (namespace `MechSwarm::Orbit`) so that the steering and the obstacle avoidance agree on the goal.

- **`Hash01(Seed, Salt)`** gives a stable value in [0, 1) per entity and purpose. The seed is the entity index, so a sentinel keeps its radius, height, speed and direction for its whole life without storing them.
- **`GetRadius`**: `OrbitRadius x (1 + OrbitRadiusJitter x (2h - 1))`, so 1125 to 1875 cm with the defaults.
- **`GetAngularSpeed`**: the linear `OrbitSpeed` (400 cm/s) times a jitter of plus or minus `OrbitSpeedJitter` (0.4), divided by the sentinel's own radius (at least 100 cm) and turned into deg/s. A share `OrbitReverseChance` (0.35) circles the other way. At 1500 cm the base speed is about 15 deg/s.
- **`GetGoal`** around a player: `TargetLocation` + the horizontal heading of `OrbitDirection` x the radius + up by `Lerp(OrbitHeightMin, OrbitHeightMax, h)` plus `OrbitBobAmplitude x sin(2 pi (OrbitBobFrequency x Time + phase))`. A vertical `OrbitDirection` gets a heading of its own. Around a fallback point nothing changed: `TargetLocation + OrbitDirection x FallbackLoiterRadius`, no orbit.
- **Steering** turns `OrbitDirection` every frame by `GetAngularSpeed x DeltaTime` around the world up axis and steers to `GetGoal` with the world time. The arrival slowdown, wobble and facing are unchanged ([[MechSentinel Behaviour and Targeting#Following the target (steering)]]). `UMechSentinelObstacleAvoidanceProcessor` calls the same `GetGoal` with `World->GetTimeSeconds()` as its clock ([[MechSentinel Movement and Avoidance#Obstacle avoidance (sentinel vs platform)]]).
- **Target stickiness.** In pass 3 of the target choice the current player used to be scored by distance squared x `StickinessDistanceScale` (0.64). It is now scored by `(distance - own orbit radius)^2 x 0.64`, so a sentinel on the far side of a 15 m orbit does not hop to another player standing nearby ([[MechSentinel Behaviour and Targeting#Choosing a target, pass by pass]]).
- **Range.** `AttackRange` (2500 cm) must stay above the orbit's 3D reach, `sqrt((OrbitRadius x (1 + OrbitRadiusJitter))^2 + (OrbitHeightMax + OrbitBobAmplitude)^2)`, which the code comment gives as 2134 cm, or the outer sentinels never attack.
- **Speed buff.** `SpeedBuff.MinTargetDistance` went from 1500 to 3500 cm, because the orbit now sits at about 1500 cm and the sentinels shoot from there ([[MechSentinel Self Buffs#The three buffs]]). The damage buff keeps `MaxTargetDistance` 2500 cm.

Why the speed is linear: the first version kept 35 deg/s for every radius. On a 1875 cm orbit that moves the spot at about 1145 cm/s, more than the 900 cm/s base `MovementSpeed`, so wide orbits lagged behind their spots and shrank. A speed in cm/s makes wide and tight orbits look alike. The header comment says to keep `OrbitSpeed` well below `MovementSpeed`.

## Ranged attacks and bullets

```mermaid
flowchart TD
  A["Attack fires (cooldown 1 / AttackSpeed)"] --> R{"bRangedAttack?"}
  R -- "no" --> M["ApplySentinelAttack now (melee)"]
  R -- "yes" --> AIM["Aim point: TargetLocation, BulletAimRedirect if bound, lead x 0.8"]
  AIM --> F["FireSentinelBullet: spread 2 deg, Visibility trace to 5000 cm"]
  F --> FB["FFlyingBullet: Start, Direction, FireTime, Length, Speed, Damage, Radius"]
  FB --> T["TickBullets every frame while bullets fly"]
  T --> SW{"Player pawn in the sphere sweep of this stretch?"}
  SW -- "yes" --> HIT["ApplySentinelAttack, bullet removed"]
  SW -- "no" --> TAG{"Visibility hit on a BulletTargetTag actor?"}
  TAG -- "yes" --> HIT2["ApplySentinelAttack on it, or on the redirect"]
  TAG -- "no" --> ARR{"Arrived at Length?"}
  ARR -- "yes" --> GONE["Bullet removed"]
  ARR -- "no" --> T
```

- **`ApplySentinelAttack(TargetActor, From, To, Damage)`** is the old body of the attack processor's apply loop, moved into the subsystem so that bullets and melee share it: the rules' `SentinelAttackEffect` from `GetSentinelSourceASC()`, an effect context with the origin and a blocking hit result from `From` to `To`, SetByCaller `SetDamageByCaller = Damage`. No effect or no target ASC: the attack is visual only, as before ([[MechSentinel Combat and GAS#Sentinels attacking players]]).
- **The end point is fixed at fire time.** `FireSentinelBullet` traces `ECC_Visibility` (simple collision): walls, floors and the mech's mesh stop the line, trigger volumes do not, and sentinels have no collision. That end is also where the effect bursts. A platform between a sentinel and its player therefore eats the bullet.
- **Hits are checked along the flight.** `TickBullets` computes `Reached = min(Length, (Now - FireTime) x Speed)` and sweeps a sphere of the bullet's radius over the `Pawn` object type from `Travelled` to `Reached`; on arrival it sweeps `Radius` further. The first pawn that `IsPlayerControlled` takes the hit and the bullet stops. Non-player pawns are passed. So a player who steps into the line after the bullet passed is not hit, and one who dodges before it arrives is missed.
- **Tagged targets.** When no player is on the stretch, a `Visibility` line trace on that stretch may find an actor with `BulletTargetTag` (`MechSentinelBulletTarget`). That fallback was added by the airship round 2 work for hulls and turrets ([[#Swarm changes made by other work]]).
- **Timing.** `BulletTimer` is a next-tick timer that re-arms while bullets fly or wait to be shown. Timers run after the Mass phases, where GAS and traces are safe ([[MechSentinel Frame Flow#The timing rule]]). `GetNumFlyingBullets` reports the count.
- **Damage** is the sentinel's current `AttackDamage` (buffs included) when it fires. `FMechSentinelBulletSettings` carries `Speed`, `Range`, `SpreadDegrees` and `Radius` from the const `FMechSentinelParameters` to the subsystem.
- **Melee is still there.** `bRangedAttack` false makes the attack land at once. The header says a melee config should also bring `AttackRange` and `OrbitRadius` back to about 450 and 320 cm.

## Bullet visuals on every machine

Sentinels are Mass entities, not actors, so their bullets need a carrier to reach the clients. `AMechSentinelBulletRelay` (`NotPlaceable`, `Transient`) is one replicated actor per world.

| Part | What it does |
|---|---|
| Spawn | `UMechSentinelSwarmSubsystem::GetOrCreateBulletRelay`, called in `OnWorldBeginPlay` on the server so its channel to the clients is open before the first batch |
| Network | `bReplicates`, `bAlwaysRelevant`, no movement replication, no tick, `NetUpdateFrequency` 10; the server calls `ForceNetUpdate` after every batch |
| `DataChannel`, `BulletSystem` | replicated; loaded from the rules' soft pointers `BulletDataChannel` (`NDC_GunShootHit`) and `BulletSystem` (`NS_MechSentinelBullet`), reloaded when the rules change (`SetRulesOverride`) |
| `Multicast_ShowBullets` | `NetMulticast`, `Unreliable`: a lost batch only loses the look of those bullets |
| `ShowBulletsLocal` | not on a dedicated server; per bullet an access context at the start with `bOverrideSystemToSpawn` and `SystemToSpawn = BulletSystem`, then `MuzzlePos` and `HitLocation` written for CPU readers |

- **Why the gun's channel.** `NS_MechSentinelBullet` is a crimson copy of the gun's `PS_06_Flipbook_Sprites_my`, and its readers read `NDC_GunShootHit`. A separate copy of the channel (`NDC_MechSentinelBullet`) drew nothing, so it was deleted. The system override gives sentinel bullets their own bucket in the gun's channel.
- **Speed must match.** The tracer flies at a fixed 7500 cm/s, so `BulletSpeed` should stay 7500 or hits and visuals disagree.
- **Cooking.** The rules name the effect only by soft paths, and `Config/DefaultGame.ini` now has `+DirectoriesToAlwaysCook=(Path="/Game/MechSentinel/FX")`. If the assets fail to load, the subsystem warns once ("Sentinel bullet effect not loaded ... Is /Game/MechSentinel/FX cooked?") and bullets still hit, unseen.
- **Cap.** At most `MaxBulletFxPerFrame` (64) bullets are shown per frame; the rest still fly and hit.

## Wave gaps on path lanes

`AMyHexPathSpawner` has a new setting in its "Sentinel Waves" category, `SegmentsBetweenSentinelWaves` (default 0, minimum 0): how many segments are skipped after each segment that starts a wave. The mapping lives in `GetSentinelWaveNumberForSegment` (`BlueprintPure`), and the wave spawner uses it instead of `segment index - FirstSegmentWithSentinelWave + 1` ([[MechSentinel Path Segment Waves#Wave numbering]]).

```text
Offset = SegmentIndex - FirstSegmentWithSentinelWave      (below 0: no wave)
Step   = max(0, SegmentsBetweenSentinelWaves) + 1
wave   = Offset % Step == 0 ? Offset / Step + 1 : 0       (0 = no wave)
```

| Segment index | Gap 0 (default) | Gap 2 |
|---|---|---|
| 0 | none | none |
| 1 | 1 | 1 |
| 2 | 2 | none |
| 3 | 3 | none |
| 4 | 4 | 2 |
| 7 | 7 | 3 |
| 10 | 10 | 4 |

- **Skipped segments use up no wave number.** Talal picked this option, so the wave curves move one step per wave that actually spawns.
- Each lane counts from its own first segment and skips its own gaps, so every lane's k-th wave segment gets wave k.
- `GetSegmentsBetweenSentinelWaves` reads the value. The StartupMap script `ue_setup_mech_sentinel_startup.py` has `PATH_SEGMENTS_BETWEEN_SENTINEL_WAVES = 0`, learned the `xp` curve name and prints `kill XP x<m>` in its wave preview ([[MechSentinel Setup and Debugging#ue_setup_mech_sentinel_startup.py]]). No map or Blueprint was saved with PR #21 or since, so StartupMap's lane keeps the default 0: a wave on every segment, as before.
- `MyMechEntitySystemReadme.md` describes both PR #21 settings (the StartupMap setup steps, the amount controls and the wave curves table).

The endless path itself is on [[Redo3 Hex Path and Ranking]].

## Swarm changes made by other work

- **Beam splash (PR #18, `d416ce8`, `c952bb1`, `58c99c0`, 2026-11-24):** `GA_Beam` damages sentinels in its splash radius through the swarm's damage path, and the aim segment moved into `UMechSentinelCombatLibrary` (`GetAimShotSegment`, `IsAimPathClear`, `GetMoveVelocityAt`). See [[Redo3 Beam Splash]].
- **Swarm hits on airships (PR #19, `d670ae1`, 2026-11-25):** bullets hit actors tagged `MechSentinelBulletTarget` (hulls, turrets) through a `Visibility` fallback trace with 150 cm of slack (`BulletTargetSlack`), `BulletTargetRedirect` hands hull hits over the forward deck to the turret behind them, and `Aura.MechSentinel.TestBullet` fires one test bullet. See [[Redo3 Airship Turrets and Crew]].
- **Swarm aim at turrets (PR #19, `7e082ba`, 2026-11-27):** the optional `BulletAimRedirect` hook lets one bullet in four (`SwarmTurretAimChance` 0.25) at a driven ship aim at a living turret. `fe154ac` made `GetMoveVelocityAt` follow the simulating parent of a deck. See [[Redo3 Airship Turrets and Crew]].
- **Swarm difficulty (PR #20, `1853bc6`, 2026-11-25):** `FMechSentinelDifficultyScale` and `AMechSentinelWaveSpawner::SetDifficultyScale`, set by `AMyGameMode::ApplySwarmDifficulty` from the match rules (plus a rules override for `MaxAttackersPerPlayer`). The in-level lobby (`53d7a06`, 2026-11-28) added `IsStopped`, so the lobby resumes only the spawners that were running. See [[Redo3 Matches and Lobby]].
- **Client bubble guard (PR #20, `4ff6078`, 2026-11-28):** `AMechSentinelClientBubbleInfo::Tick` skips a stale client copy kept through a seamless travel, which had crashed a client on the return to the lobby. See [[Redo3 Matches and Lobby]] and [[MechSentinel Replication and Multiplayer]].

## New and changed settings

All values are C++ defaults. `DA_MechSentinelConfig` and `DA_MechSentinelSwarmRules` were last saved on 2026-11-15 and store only the values the demo script set ([[MechSentinel Setup and Debugging#The assets]]), none of the ones below, so the game should use these defaults. The binary assets were not re-read for this page.

| Setting | Where | Before | Now |
|---|---|---|---|
| `AttackRange` | `FMechSentinelParameters` | 450 cm | 2500 cm |
| `OrbitRadius` | `FMechSentinelParameters` | 320 cm | 1500 cm |
| `OrbitAngularSpeed` | `FMechSentinelParameters` | 35 deg/s | removed, see `OrbitSpeed` |
| `OrbitSpeed`, `OrbitSpeedJitter`, `OrbitReverseChance` | `FMechSentinelParameters` | none | 400 cm/s, 0.4, 0.35 |
| `OrbitRadiusJitter`, `OrbitHeightMin`, `OrbitHeightMax` | `FMechSentinelParameters` | none | 0.25, 200 cm, 900 cm |
| `OrbitBobAmplitude`, `OrbitBobFrequency` | `FMechSentinelParameters` | none | 120 cm, 0.35 Hz |
| `bRangedAttack` | `FMechSentinelParameters` (Combat\|Bullets) | none | true |
| `BulletSpeed`, `BulletRange`, `BulletSpreadDegrees` | `FMechSentinelParameters` | none | 7500 cm/s, 5000 cm, 2 deg |
| `BulletLeadFactor`, `BulletRadius`, `MuzzleOffset` | `FMechSentinelParameters` | none | 0.8, 30 cm, 90 cm |
| `BulletDataChannel`, `BulletSystem` | `UMechSentinelSwarmRules` (Combat) | none | `NDC_GunShootHit`, `NS_MechSentinelBullet` |
| `MaxBulletFxPerFrame` | `UMechSentinelSwarmRules` (Combat) | none | 64 |
| `KillXP` | `UMechSentinelSwarmRules` (Rewards) | none | 10 |
| `SpeedBuff.MinTargetDistance` | `UMechSentinelSwarmRules` constructor | 1500 cm | 3500 cm |
| `XPMultiplier` | `FMechSentinelWave`, `FMechSentinelAttributesFragment` | none | 1 |
| `XP` curve | `FMechSentinelWaveCurves` | none | (1, 1) (10, 1.5) (20, 2.25) (40, 3.5) |
| `SegmentsBetweenSentinelWaves` | `AMyHexPathSpawner` | none | 0 |
| `bSentinelDamageFromDamageEffect` | `UGA_GunShoot` | none | true |
| `bShowSentinelDamageNumbers`, `SentinelDamageNumberHeightOffset`, `MaxSentinelDamageNumbersPerFrame` | `AMyPlayerController2` | none | true, 100 cm, 32 |

## Gotchas

- Keep `AttackRange` above the orbit's reach (2134 cm with the defaults) when you widen or raise the orbit, or the outer sentinels circle without firing.
- Keep `BulletSpeed` at 7500: the tracer's speed is fixed in the effect.
- Keep `OrbitSpeed` well below the swarm's `MovementSpeed` (900), or the sentinels fall behind their spots.
- An avatar only gets kill XP if it implements `IMyPlayerInterface` and has `GA_ListenForAttribEvents` among its passive startup abilities.
- `GetSentinelBaseDamage` reads `DamageEffectClass` at the ability level. If that effect does its damage through an execution calculation or a target-dependent magnitude, sentinel hits silently use `SentinelDamage` (40); `log LogGunShoot Verbose` shows which one was used.
- Bullet visuals and damage numbers are unreliable RPCs: a lost packet loses the look, never the damage.
- Bullets only hit player-controlled pawns and tagged actors. Bots or AI pawns in the line are passed.

## How it changed

- **Starting point (PR #7, `68dd9e7`, 2026-11-21).** Sentinels closed to a 320 cm sphere around their player, turned at 35 deg/s and hit at once inside 450 cm. The gun's sentinel damage was `SentinelDamage` (40) whatever `GE_GunShootDamage` said, hits showed no numbers and kills gave no XP. The MechSentinel pages describe this state (vault commit `e5766e2`, 2026-11-22 01:09). PRs #9 to #12 below ran on branch `claude/project-thread-8slvix`; every change was tested in the build clone `_MechSentinelAssetsCommit` on Talal's PC.
- **2026-11-22 07:30 `72e821e`: damage numbers through the Niagara data channel (PR #9, merged 07:51 as `22f9a62`).** `OnSentinelDamagedNative` and `FMechSentinelDamageEvent`, the unclipped damage in the attribute set and the proxy's `ReadBack`, and the batched `Client_ShowSentinelDamageNumbers` on `AMyPlayerController2` with `WriteDamageNumber` split out of `ShowDamageNumber_2`. The Blueprint `OnSentinelDamaged` is unchanged.
- **2026-11-22 08:18 `9cbedcf`: gun hits take their damage from `DamageEffectClass` (PR #10, merged 08:19 as `9d5367a`).** The answer to Talal's question: his local `GE_GunShootDamage` of 1000 still showed 32 because sentinel hits never read it. With `bSentinelDamageFromDamageEffect` the same shot now lands about 806.
- **2026-11-22 08:27 `acc9404`: kill XP (PR #11, merged 08:29 as `96ce1fe`).** `KillXP` (10) and `GrantKillXP`, plus `GA_ListenForAttribEvents` on `BP_MyCharMech`. Talal had uncommitted lighting channel edits in `BP_MyCharMech` and chose "take the PR's version"; his copy was backed up in `_AuraRedo3_backup_20261122T082337Z`. Tested: 13 kills, XP 0 to 130, level 1 to 3.
- **2026-11-22 08:42 `80bc769`: orbit and bullets, first version (WIP).** `MechSentinelOrbit.h`, `AttackRange` 2500, `bRangedAttack`, `FireSentinelBullet`, `ApplySentinelAttack` and `AMechSentinelBulletRelay`, with `NDC_MechSentinelBullet` and `NS_MechSentinelBullet`. This version turned the orbit at `OrbitAngularSpeed` 35 deg/s with jitter, traced the end point against WorldStatic, WorldDynamic and Pawn objects, checked a hit once when the bullet arrived (one sweep of the whole line), and updated the relay twice a second. It built, and PIE showed the orbit and the bullet damage, but the tracers were not seen. In the first PIE test twelve sentinels killed the mech in about 8 s.
- **2026-11-22 11:05 `75039ee`: review fixes.** A review found invisible bullets, late bullets on clients, unfair hits and shrinking orbits. Bullets are now written into `NDC_GunShootHit` with `SystemToSpawn = NS_MechSentinelBullet` and the separate channel was deleted. The relay forces a net update per batch (unreliable multicasts had waited for the 2 Hz update, two per update). Each tick sweeps only the stretch flown. The fire-time end uses the `Visibility` channel. The orbit speed became linear (`OrbitSpeed` 400 cm/s). Retarget stickiness is measured from the orbit (players hopping in multiplayer). The bullet assets warn once if not loaded, follow rule changes and are always cooked (`Config/DefaultGame.ini`).
- **2026-11-22 16:20: PR #12 merged as `4c3b9ef`** ("Mech Sentinels circle their player and fire bullets from range"). The thread then updated and rebuilt Talal's AuraRedo3 up to `4c3b9ef`, and offered to update the vault docs for the orbit and bullets.
- **2026-11-24 to 2026-11-28: other work changed the swarm** (beam splash, airship hits and aim, match difficulty, the client bubble guard). See [[#Swarm changes made by other work]].
- **2026-11-27: the request for a spawn interval and per-wave kill XP.** On 2026-11-28 Talal picked the option where skipped segments do not use up wave numbers. From 2026-11-27 he had the threads on his PC use Unreal one at a time, so the build and test waited until the airship thread lent its editor slot on 2026-11-28 at 23:16.
- **2026-11-28 23:21 `6ddfaab`: wave gaps and per-wave XP (PR #21, merged 23:35 as `f25622e`).** `SegmentsBetweenSentinelWaves` and `GetSentinelWaveNumberForSegment` on the path spawner, `XPMultiplier` on the wave, the `XP` wave curve, the multiplier on the attributes fragment, `GrantKillXP` with the multiplier, and the README and StartupMap script. The test with a gap of 2 put waves 1 to 4 on segments 1, 4, 7 and 10 and gave 10 to 12 XP per kill. This work ran on branch `claude/project-thread-mwyd6w`. The update of Talal's AuraRedo3 to `f25622e` was left to the airship thread's redo3 fast-forward, and the thread resolved itself on 2026-11-29.

## Threads that worked on it

- [[Redo3 Threads#sentinel swarm waves|sentinel swarm waves]]: built the swarm (PRs #3, #6, #7) and everything on this page: PRs #9 to #12 on `claude/project-thread-8slvix` and PR #21 on `claude/project-thread-mwyd6w`. It tested each change on Talal's PC and updated his AuraRedo3.
- [[Redo3 Threads#Set up Blender MCP and model airship|Set up Blender MCP and model airship]]: in the airship rounds (PRs #19 and #20) it made sentinel bullets hit ships and turrets, added the aim redirect, the match's swarm difficulty and the client bubble guard. It also lent its editor slot for PR #21 and took over the update of Talal's AuraRedo3 to `f25622e` in its redo3 fast-forward.
- [[Redo3 Threads#Add beam splash damage and effects|Add beam splash damage and effects]]: made the beam damage sentinels in its splash and moved the gun's aim segment into `UMechSentinelCombatLibrary` for both weapons.

## Artifacts and files

No artifact was published for these updates; the commit messages, the thread and the README are the record.

- [[Redo3 Files - Mech Sentinel]]: the 2026-11-15 renders of the sentinel head, a group of sentinels and the tentacle sockets, the model that these updates did not change.

## Where it lives

| What | Path |
|---|---|
| Orbit | `Source/Aura/Public/MechSwarm/Sentinel/MechSentinelOrbit.h` (`Hash01`, `GetRadius`, `GetAngularSpeed`, `GetGoal`) |
| Orbit and bullet parameters, `XPMultiplier` | `Source/Aura/Public/MechSwarm/Sentinel/MechSentinelFragments.h` (`FMechSentinelParameters`, `FMechSentinelAttributesFragment`, `FMechSentinelTargetFragment::OrbitDirection`) |
| Steering and stickiness | `Source/Aura/Private/MechSwarm/Sentinel/MechSentinelBehaviorProcessors.cpp` |
| Ranged attacks | `Source/Aura/Private/MechSwarm/Sentinel/MechSentinelCombatProcessors.cpp` (`UMechSentinelAttackProcessor`) |
| Same goal in the platform avoidance | `Source/Aura/Private/MechSwarm/Sentinel/MechSentinelObstacleAvoidanceProcessor.cpp` |
| Bullets, damage event, kill XP | `Source/Aura/{Public,Private}/MechSwarm/Core/MechSentinelSwarmSubsystem.*` (`ApplySentinelAttack`, `FireSentinelBullet`, `TickBullets`, `GetOrCreateBulletRelay`, `OnSentinelDamagedNative`, `GrantKillXP`, `SyncStateFromGAS`) |
| Rules | `Source/Aura/{Public,Private}/MechSwarm/Core/MechSentinelSwarmRules.*` (`BulletDataChannel`, `BulletSystem`, `MaxBulletFxPerFrame`, `KillXP`, `SpeedBuff`) |
| Bullet relay | `Source/Aura/{Public,Private}/MechSwarm/Combat/MechSentinelBulletRelay.*` |
| Unclipped damage | `Source/Aura/{Public,Private}/MechSwarm/GAS/MechSentinelAttributeSet.*`, `MechSentinelGASProxy.*` |
| Waves | `Source/Aura/{Public,Private}/MechSwarm/Spawning/MechSentinelWaveSpawner.*` (`FMechSentinelWave::XPMultiplier`, `FMechSentinelWaveCurves::XP`, `HandlePathSegmentSpawned`, `SpawnBatch`) |
| Wave gaps | `Source/Aura/{Public,Private}/Actors/MyHexPathSpawner.*` (`SegmentsBetweenSentinelWaves`, `GetSentinelWaveNumberForSegment`) |
| Damage numbers | `Source/Aura/{Public,Private}/PlayerInput/MyPlayerController2.*` (`FSentinelDamageNumberEntry`, `HandleSentinelDamaged`, `FlushSentinelDamageNumbers`, `Client_ShowSentinelDamageNumbers`, `WriteDamageNumber`) |
| Gun damage | `Source/Aura/{Public,Private}/AbilitySystem/Abilities/GA_GunShoot.*` (`bSentinelDamageFromDamageEffect`, `GetSentinelBaseDamage`) |
| Bullet effect | `/Game/MechSentinel/FX/NS_MechSentinelBullet`, copied from `/Game/Assets/Effects/AppreiticeFx/GunShootHit/PS_06_Flipbook_Sprites_my`; channel `/Game/Assets/Effects/AppreiticeFx/GunShootHit/NDC_GunShootHit` |
| Damage number effect | `/Game/Level/UI/FloatingText/NiagaraDamageNumbers/NDC_DamageNumbers`, `NS_DamageNumbers` |
| Gun effect and ability | `/Game/Level/GAS/GameplayEffects/GE_GunShootDamage`, `/Game/Level/GAS/GameplayAbilities/GA_GunShoot/GA_GunShootBP` |
| XP listener | `/Game/Level/MechChar/BP_MyCharMech`, `/Game/Level/GAS/GameplayAbilities/GA_ListenForAttribEvents`, `/Game/Level/GAS/GameplayEffects/AttributeEffects/Aura/GE_WaitForAttribEvents` |
| Cooking | `Config/DefaultGame.ini` (`DirectoriesToAlwaysCook` `/Game/MechSentinel/FX`) |
| Docs and scripts | `MyMechEntitySystemReadme.md`, `SourceArt/MechSentinel/ue_setup_mech_sentinel_startup.py` |

## Open items

- The MechSentinel pages in this vault and the repo README still describe melee sentinels (`AttackRange` 450, `OrbitRadius` 320, `OrbitAngularSpeed` 35) and the old gun damage (`SetDamageByCaller = SentinelDamage`). The README says nothing about the new orbit band, the bullets, the damage numbers or the gun's damage from `DamageEffectClass`; it only gained the PR #21 settings (kill XP and the segment gap). Updating the vault docs was offered after PR #12; this page records the changes in the meantime.
- `GE_GunShootDamage` is still 1 in git, as the thread reported (the binary asset was last committed in `e97868b` on 2026-09-19 and was not re-read for this page; Talal's 1000 is a local, uncommitted change), so with `bSentinelDamageFromDamageEffect` on the committed gun does about 1 damage to everything.
- Bullet damage may be too high: twelve sentinels killed the mech in about 8 s in the first PIE test, and no balance pass is recorded.
- Older limits from the thread still stand: the sentinel-to-sentinel avoidance has no wall steering and takes the first 10 neighbours it finds (`MaxNeighbors`) rather than the nearest ([[MechSentinel Movement and Avoidance#Agent avoidance (sentinel vs sentinel)]]).

## Related

- [[MechSentinel Index]]: the swarm as designed up to PR #7, with [[MechSentinel Behaviour and Targeting]] (orbit and attack state before PR #12), [[MechSentinel Combat and GAS]] (damage math, gun shots, attacks on players, kill flow), [[MechSentinel Spawning and Waves]] and [[MechSentinel Path Segment Waves]] (waves and curves), [[MechSentinel Self Buffs]], [[MechSentinel Movement and Avoidance]], [[MechSentinel Replication and Multiplayer]] and [[MechSentinel Setup and Debugging]].
- [[Redo3 Beam and Gun FX]]: the gun ability these hits come from. [[Redo3 Beam Splash]]: the beam's splash damage on sentinels.
- [[Redo3 Airship Turrets and Crew]] and [[Redo3 Matches and Lobby]]: the swarm on airships and in team matches.
- [[Redo3 Hex Path and Ranking]]: the endless path whose segments start the waves.
- [[Redo3 Mech Character]]: the mech that now listens for XP events.
- [[Redo3 Ability System Setup]]: the sentinels' GAS proxy next to every other actor's ability system, and who gets XP for which kill, pilots and gunners included.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].
- Talal's notes: [[RewardingXPAndLevelingup]] (the IncomingXP and level-up flow the kill XP feeds) and [[GunShoot]] (his to-do list for the gun ability).

[[Redo3 Mech Character]] ← → [[Redo3 Menus and Settings]]
