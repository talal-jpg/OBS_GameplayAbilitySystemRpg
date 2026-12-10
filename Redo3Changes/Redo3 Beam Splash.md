↑ [[Redo3 Changes Index]]

# Beam Splash

AuraRedo3 · redo3 · d416ce8..7098715 · 2026-11-24 to 2026-11-29

The beam splash turns the mech's beam (`GA_Beam`, hold the right mouse button to charge, release to fire) into an area attack. On release the server damages the first enemy along the beam with `HitDamage` (150) and every other enemy within the splash radius with `SplashDamage` (75): GAS characters (enemies, the Burrower, airships, other players) and Mech Sentinels alike. The longer the beam was held, the wider the splash: 10% of the 600 cm radius for a tap, the whole of it after 2.5 s. Every machine then sees the splash: a faint blue sphere shows the zone, and a lightning arc runs from the first enemy hit to each enemy the splash reached. While charging, the shooter alone sees a fainter sphere where a release would land.

Talal asked for it in three steps. On 2026-11-24 the ask was to "upgrade beam ability to deal damage to all enemies (specially the sentinel swarm) besides the one being hit in a certain radius", as a C++ BlueprintCallable function (PR #18). On 2026-11-27 Talal asked for a splash GameplayCue: a renamed copy of `NS_ElectricBeam` drawn from the first target to every splashed target, a radius that grows with the hold (10% at 0 s to 100% at 2.5 s) and the zone as a low opacity sphere (PR #24). On 2026-11-29 Talal reported that the lightning did not start at the first target and that the charge preview did not show on sentinels against the sky (PR #25).

State now (origin/redo3 at `9085161`): all three PRs are merged and Talal's local AuraRedo3 was updated and rebuilt after each one. Every PIE check in `Docs/BeamSplash/PIE_RESULTS.md` passes, solo and as a 2-player listen server. Nothing was tested under network lag, and no play test by Talal is recorded after PR #25. The beam's own charge and release effects and its hit and cast impacts are on [[Redo3 Beam and Gun FX]]; how sentinels take damage is on [[Redo3 Mech Sentinel Updates]] and [[MechSentinel Combat and GAS]].

## Mind map

```mermaid
mindmap
  root((Beam Splash))
    Asks
      Splash damage 2026-11-24
      Cue, arcs, zone 2026-11-27
      Arc start and sky preview 2026-11-29
    Splash damage library
      GetEnemiesInRadius
      ApplySplashDamage, server only
      ApplySplashDamageWithSpecs core
      FMySplashDamageSettings
        Radius 600 cm
        EdgeDamageScale falloff
        Characters, players, sentinels
        Caps and effect classes
      FMySplashDamageResult
      UMySetByCallerDamageEffect
      Who counts as an enemy
        UMyAttributeSet on the ASC
        Not dead, not the instigator
        Friendly fire check in matches
      Characters by object type overlap
      Sentinels by QueryCapsule
    Beam damage on release
      OnServerMouseCursorData hook
      ApplyBeamDamage
      HitDamage 150, SplashDamage 75
      Four specs, next tick
      BeamSentinelRadius 40 cm
      BeamRange 200 m
      bSplashOnlyOnEnemyHit
    Server hit check
      GetAimShotSegment shared with the gun
      On the line within slack
      Near the server collision
      Stale pose bounds for the Burrower
      IsAimPathClear, no hits through walls
      GetMoveVelocityAt for ships and bases
    Charge-scaled radius
      10 percent at a tap
      Full radius at 2.5 s
      GetChargeTime
      GetSplashRadiusForChargeTime
      Each machine runs its own clock
    Splash cue
      AMyBeamSplashCueRelay
        Initial only replication
        Always relevant, 2 s life
      UGCN_BeamSplash and GC_BeamSplash
      NS_BeamSplashArc
        Start relative, end in world
        Up to 24 arcs, closest first
      AMyBeamSplashSphere zone
      M_BeamSplashZone
    Charge preview
      Shooter only
      FindFirstSentinelOnBeam
      Hash on the host, Mass query on clients
      Character in front wins
      Ticks after the Mass phases
    PIE harness
      Work clone under the Unreal lock
      L_MechSentinelDemo
      bs_01_assets and bs_00_probe
      bs_pie and bs_report
      Round 2 all pass
      Round 3 all pass
      Sim cache for arc particles
    Classes
      UGA_Beam
      UMySplashDamageLibrary
      UMechSentinelCombatLibrary
      UMechSentinelSwarmSubsystem
      AMyBeamSplashCueRelay
      UGCN_BeamSplash
      AMyBeamSplashSphere
    Threads
      Add beam splash damage and effects
        PR 18 damage
        PR 24 cue and preview
        PR 25 arc and sky fix
    Gotchas
      No sentinel hits inside a Mass phase
      Clients get no sentinels
      No sphere without its material
      Material built only when missing
      Players hit outside matches
      Falloff only on SetByCaller damage
    Open items
      No lag test
      Host arc positions not measured
      Cast impact covers the zone
      No play test by Talal
      Pause releases the beam
```

## How it works

```mermaid
flowchart TD
  HOLD["Shooter holds IA_RMB: GA_BeamBP activates"] --> ACT["UGA_Beam: ActivateAbility starts the charge clock"]
  ACT -- "shooter's machine only" --> PREV["StartChargePreview: AMyBeamSplashSphere follows the aim"]
  REL["Release: InputReleased"] --> STOP["MarkChargeReleased, StopChargePreview"]
  REL -- "AT_SendMouseCursorData: the crosshair hit" --> SRV["Server: UGA_Beam::OnServerMouseCursorData"]
  SRV --> ABD["ApplyBeamDamage: specs, beam line, check of the reported hit"]
  ABD -- "SetTimerForNextTick" --> TICK["Next tick, outside the Mass phases"]
  TICK --> FIRST{"First enemy along the beam?"}
  FIRST -- "sentinel" --> HS["HitDamage to the sentinel"]
  FIRST -- "character" --> HC["HitDamage to the character"]
  FIRST -- "none" --> NONE["No splash while bSplashOnlyOnEnemyHit is on"]
  HS --> SPL["UMySplashDamageLibrary::ApplySplashDamageWithSpecs"]
  HC --> SPL
  SPL --> RELAY["AMyBeamSplashCueRelay::PlaySplashCue"]
  RELAY -- "initial replication" --> CUE["Every machine: GameplayCue.BeamSplash"]
  CUE --> ZONE["Zone: AMyBeamSplashSphere with M_BeamSplashZone"]
  CUE --> ARCS["One NS_BeamSplashArc per splashed enemy"]
```

1. The beam's input is `IA_RMB` (`GA_BeamBP`'s `InputTag` is `Input.RMB`). `UGA_Beam::ActivateAbility` stores `ChargeStartTime` (world time) before the Blueprint graph runs. On the shooter's own machine (`IsLocallyControlled`) and with `bShowChargePreview` on, it calls `StartChargePreview`, which spawns a local `AMyBeamSplashSphere` that follows the aim each frame (see [[#The charge preview]]).
2. On release, `InputReleased` on the shooter's machine calls `MarkChargeReleased` (stores `ChargeReleaseTime`) and `StopChargePreview`. `EndAbility` does both too, so the preview never outlives the ability.
3. `AT_SendMouseCursorData` sends the release's crosshair hit as target data. On the server it hands the data to the ability first (`UMyGameplayAbility::OnServerMouseCursorData`, a virtual hook) before `GA_BeamBP`'s graph sees it. `UGA_Beam::OnServerMouseCursorData` marks the charge released on the server and, with `bApplyDamageOnRelease` (default true), calls `ApplyBeamDamage`. No Blueprint edit was needed: before this, the beam dealt no damage at all, only `GA_BeamBP`'s knockback on players.
4. `ApplyBeamDamage` (`BlueprintCallable`, `BlueprintAuthorityOnly`) takes each aim only once (`LastDamagedTargetData`, because the task replays target data that arrived before it listened and the graph may call it too). It builds four damage specs at the ability level while the ability is still active, works out the server's own beam line with `UMechSentinelCombatLibrary::GetAimShotSegment`, and checks the character the client says it hit (see [[#The server's hit check]]). The splash radius is fixed here from the charge time.
5. The damage itself waits for `SetTimerForNextTick`. Hitting sentinels reads and writes Mass entities, which must not happen while a Mass phase runs, and the host's release comes from input in the middle of one. Timers run after `TG_PostPhysics`, as in `GA_GunShoot`.
6. Next tick the server sweeps the beam line against the sentinels' hit capsules (`QueryCapsule` with a radius of `BeamSentinelRadius`, 40 cm) and takes the first living sentinel ahead of the beam's start. If the checked character is closer along the beam, the character is the hit enemy instead. The hit enemy takes `HitDamage`, and the splash centre is its hit point: the sentinel's capsule axis point nearest the beam, or the character's reported hit point.
7. `UMySplashDamageLibrary::ApplySplashDamageWithSpecs` damages every other enemy within the radius of that centre, the hit enemy left out (`IgnoreActors` or `IgnoreSentinel`).
8. With `SplashGameplayCue` set (default `GameplayCue.BeamSplash`), the server collects one arc target per splashed enemy, closest to the centre first, at most `MaxSplashArcs` (24), and spawns an `AMyBeamSplashCueRelay`. That replicated actor executes the cue locally on every machine that renders, and `UGCN_BeamSplash` (asset `GC_BeamSplash`) draws the zone sphere and the arcs.
9. With `log LogBeam Verbose` the server prints one line per shot: `<ability>: hit a sentinel (X sentinel damage), splash of N cm: A character(s) and B sentinel(s) (Y sentinel damage).`

Who runs what, for a shot fired by a client:

```mermaid
sequenceDiagram
  participant C as Shooter client
  participant S as Server
  participant O as Other clients
  C->>S: Activate GA_Beam, both start the charge clock
  Note over C: Charge preview sphere, local only
  C->>S: Release, crosshair hit as target data
  Note over S: ApplyBeamDamage checks the hit and makes the specs
  Note over S: Next tick, hit damage and splash damage
  S->>S: Spawn AMyBeamSplashCueRelay
  S-->>C: Relay replicates centre, radius, arc targets
  S-->>O: Relay replicates to every client
  Note over S,O: Relay BeginPlay executes GameplayCue.BeamSplash locally
```

On a listen server the host's world plays the cue from the same relay, so the host sees one zone, not two (checked in PIE). A dedicated server shows nothing.

## Class structure

The splash is spread over five C++ classes and three assets. `UGA_Beam` decides what the beam hit and when, the function library does the area damage for characters and sentinels, and a replicated relay carries the result to every machine, where a static cue notify draws it with a local sphere and Niagara arcs.

### Damage, the beam and the hit check

```mermaid
classDiagram
  direction TB
  class UMyGameplayAbility {
    +OnServerMouseCursorData(TargetData)
  }
  class UGA_Beam {
    +bool bApplyDamageOnRelease
    +FScalableFloat HitDamage
    +bool bDamageHitEnemy
    +bool bHitDamagesPlayers
    +FScalableFloat SplashDamage
    +FMySplashDamageSettings Splash
    +bool bSplashOnlyOnEnemyHit
    +FGameplayTag SplashGameplayCue
    +int32 MaxSplashArcs
    +float BeamSentinelRadius
    +float BeamRange
    +bool bScaleSplashWithCharge
    +float MinChargeSplashScale
    +float FullChargeTime
    +bool bShowChargePreview
    +TSubclassOf~AMyBeamSplashSphere~ ChargePreviewClass
    +TObjectPtr~UMaterialInterface~ ChargePreviewMaterial
    +FLinearColor ChargePreviewColor
    +float ChargePreviewOpacity
    -TSharedPtr~FGameplayAbilityTargetData~ LastDamagedTargetData
    -double ChargeStartTime
    -double ChargeReleaseTime
    -TWeakObjectPtr~AMyBeamSplashSphere~ ChargePreview
    +ApplyBeamDamage(TargetData) bool
    +GetChargeTime() float
    +GetSplashRadiusForChargeTime(ChargeTime) float
    +OnServerMouseCursorData(Data)
    +ActivateAbility(Handle, ActorInfo, ActivationInfo, TriggerEventData)
    +InputReleased(Handle, ActorInfo, ActivationInfo)
    +EndAbility(Handle, ActorInfo, ActivationInfo, bReplicate, bWasCancelled)
    -MarkChargeReleased()
    -StartChargePreview()
    -StopChargePreview()
  }
  class UMySplashDamageLibrary {
    <<function library>>
    +GetEnemiesInRadius(Instigator, Center, Radius) int32
    +ApplySplashDamage(Instigator, Center, Damage, Settings)
    +ApplySplashDamageWithSpecs(Center, CharacterSpec, SentinelSpec)
    +FindDamageableActor(Actor) AActor
    +IsDamageableEnemy(Actor, Instigator, bIncludePlayers) bool
    +IsPlayerActor(Actor, ASC) bool
    +GetFalloffScale(Distance, Radius, EdgeDamageScale) float
    +ApplyScaledSpecToCharacter(Spec, Target, Scale)
    +ApplyScaledSpecToSentinel(Swarm, Spec, Hit, Scale) float
    -GatherCharacters(World, Instigator, Center, Radius, OutCandidates)
    -GatherSentinels(Swarm, Center, Radius, OutHits)
  }
  class FMySplashDamageSettings {
    <<USTRUCT>>
    +float Radius
    +float EdgeDamageScale
    +bool bDamageCharacters
    +bool bDamagePlayers
    +bool bDamageSentinels
    +int32 MaxCharacters
    +int32 MaxSentinels
    +TSubclassOf~UGameplayEffect~ CharacterDamageEffect
    +TSubclassOf~UGameplayEffect~ SentinelDamageEffect
  }
  class FMySplashDamageResult {
    <<USTRUCT>>
    +TArray Characters
    +TArray Sentinels
    +float SentinelDamageDealt
    +Num() int32
  }
  class UGameplayEffect {
    <<engine>>
  }
  class UMySetByCallerDamageEffect {
    Instant, one additive modifier
    IncomingDamage by SetByCaller SetDamageByCaller
  }
  class UMechSentinelCombatLibrary {
    <<function library>>
    +GetAimShotSegment(AimHit, Avatar, MaxRange, OutStart, OutEnd) bool
    +IsAimPathClear(Avatar, From, To, IgnoreActors) bool
    +GetMoveVelocityAt(Actor, Point) FVector
  }
  class UMechSentinelSwarmSubsystem {
    <<world subsystem>>
    +QueryCapsule(SegmentStart, SegmentEnd, Radius, OutHits) int32
    +ApplyGameplayEffectSpecToSentinel(Entity, Spec, HitLocation) float
  }
  class UMyAttributeSet {
    +FGameplayAttributeData IncomingDamage
    +PostGameplayEffectExecute(Data)
  }
  UMyGameplayAbility <|-- UGA_Beam
  UGameplayEffect <|-- UMySetByCallerDamageEffect
  UGA_Beam *-- FMySplashDamageSettings : Splash
  UGA_Beam ..> UMechSentinelCombatLibrary : beam line and hit check
  UGA_Beam ..> UMechSentinelSwarmSubsystem : QueryCapsule along the beam
  UGA_Beam ..> UMySplashDamageLibrary : ApplySplashDamageWithSpecs next tick
  UMySplashDamageLibrary ..> FMySplashDamageResult : returns
  UMySplashDamageLibrary ..> UMySetByCallerDamageEffect : default character effect
  UMySplashDamageLibrary ..> UMechSentinelSwarmSubsystem : sentinels in the radius
  UMySetByCallerDamageEffect ..> UMyAttributeSet : IncomingDamage
```

### The splash cue and the spheres

```mermaid
classDiagram
  direction TB
  class AActor {
    <<engine>>
  }
  class UGameplayCueNotify_Static {
    <<engine>>
  }
  class UGA_Beam {
    the ability above
  }
  class AMyBeamSplashCueRelay {
    -FGameplayTag CueTag
    -FVector_NetQuantize Center
    -float Radius
    -TArray~FVector_NetQuantize~ ArcTargets
    -TObjectPtr~AActor~ CueInstigator
    +PlaySplashCue(World, InInstigator, InCueTag, InCenter, InRadius, InTargets)
    +GetSplashCenter() FVector
    +GetSplashRadius() float
    +GetArcTargets() TConstArrayView
    +GetLifetimeReplicatedProps(OutLifetimeProps)
    #BeginPlay()
  }
  class UGCN_BeamSplash {
    +TObjectPtr~UNiagaraSystem~ ArcSystem
    +FName ArcStartParameter
    +FName ArcEndParameter
    +bool bArcStartIsRelative
    +bool bArcEndIsRelative
    +float ArcLifetime
    +float ArcSpreadTime
    +bool bShowZone
    +TSubclassOf~AMyBeamSplashSphere~ ZoneSphereClass
    +TObjectPtr~UMaterialInterface~ ZoneMaterial
    +FLinearColor ZoneColor
    +float ZoneOpacity
    +float ZoneGrowTime
    +float ZoneHoldTime
    +float ZoneFadeTime
    +OnExecute_Implementation(MyTarget, Parameters) bool
    -SpawnArc(World, Start, End)
  }
  class GC_BeamSplash {
    <<Blueprint>>
    ArcSystem NS_BeamSplashArc
    ZoneMaterial M_BeamSplashZone
  }
  class AMyBeamSplashSphere {
    #TObjectPtr~UStaticMeshComponent~ Sphere
    #TObjectPtr~UMaterialInterface~ DefaultMaterial
    #FName ColorParameter
    #FName OpacityParameter
    -TObjectPtr~UMaterialInstanceDynamic~ MaterialInstance
    -TFunction FollowFunction
    -float CurrentRadius
    -float CurrentOpacity
    -bool bZone
    +SpawnSphere(World, SphereClass, Location, Material, Color, Opacity)
    +PlayZone(Radius, GrowTime, HoldTime, FadeTime)
    +Follow(InFollow)
    +SetRadius(Radius)
    +SetOpacityScale(Scale)
    +GetRadius() float
    +GetOpacity() float
    +IsFollowing() bool
    +Tick(DeltaSeconds)
  }
  class EMyBeamSplashSphereFollow {
    <<enumeration>>
    Show
    Hide
    Destroy
  }
  class NS_BeamSplashArc {
    <<Niagara>>
    Copy of NS_ElectricBeam
    User Beam Start and Beam End
  }
  class M_BeamSplashZone {
    <<Material>>
    Translucent, unlit, fresnel rim
    Color and Opacity parameters
  }
  AActor <|-- AMyBeamSplashCueRelay
  AActor <|-- AMyBeamSplashSphere
  UGameplayCueNotify_Static <|-- UGCN_BeamSplash
  UGCN_BeamSplash <|-- GC_BeamSplash
  UGA_Beam ..> AMyBeamSplashCueRelay : PlaySplashCue on the server
  UGA_Beam ..> AMyBeamSplashSphere : charge preview with Follow
  AMyBeamSplashCueRelay ..> GC_BeamSplash : cue on every machine that renders
  UGCN_BeamSplash ..> AMyBeamSplashSphere : zone with PlayZone
  UGCN_BeamSplash ..> NS_BeamSplashArc : one arc per target
  AMyBeamSplashSphere ..> EMyBeamSplashSphereFollow : follow result
  AMyBeamSplashSphere ..> M_BeamSplashZone : DefaultMaterial
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `UGA_Beam` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_Beam.h` | Times the charge and shows the preview on the shooter's machine; on the server turns the release into hit damage, splash damage and the splash cue. |
| `UMySplashDamageLibrary` | `UBlueprintFunctionLibrary` | `AbilitySystem/MySplashDamageLibrary.h` | Finds and damages every enemy around a point, GAS characters and Mech Sentinels alike: two Blueprint functions and the C++ core. |
| `FMySplashDamageSettings`, `FMySplashDamageResult` | `USTRUCT`s | `AbilitySystem/MySplashDamageLibrary.h` | Who the splash reaches and with which effects; what it hit and the sentinel damage dealt. |
| `UMySetByCallerDamageEffect` | `UGameplayEffect` | `AbilitySystem/MySplashDamageLibrary.h` | The built-in instant character damage effect: SetByCaller damage into `IncomingDamage`, without `ExecCalc_Damage`. |
| `UMechSentinelCombatLibrary` | `UBlueprintFunctionLibrary` | `MechSwarm/Combat/MechSentinelCombatLibrary.h` | The aim helpers the beam shares with the gun: `GetAimShotSegment`, `IsAimPathClear`, `GetMoveVelocityAt`. |
| `UMechSentinelSwarmSubsystem` | `UWorldSubsystem` | `MechSwarm/Core/MechSentinelSwarmSubsystem.h` | `QueryCapsule` against the sentinels' hit capsules, and the GAS bridge that applies a spec to a sentinel ([[MechSentinel Combat and GAS]]). |
| `UMyAttributeSet` | `UAttributeSet` | `AbilitySystem/MyAttributeSet.h` | Turns `IncomingDamage` into health loss, hit react, death and damage numbers. |
| `AMyBeamSplashCueRelay` | `AActor` | `AbilitySystem/GameplayCues/MyBeamSplashCueRelay.h` | A 2 s replicated actor per splash with centre, radius and arc targets; its `BeginPlay` plays the cue locally. |
| `UGCN_BeamSplash` | `UGameplayCueNotify_Static` | `AbilitySystem/GameplayCues/GCN_BeamSplash.h` | Handles `GameplayCue.BeamSplash`: the zone sphere and one arc per target. |
| `GC_BeamSplash` | `UGCN_BeamSplash` | `/Game/Level/GAS/GameplayCues/` | The cue asset, with `NS_BeamSplashArc` and `M_BeamSplashZone` set. |
| `AMyBeamSplashSphere` | `AActor` | `AbilitySystem/GameplayCues/MyBeamSplashSphere.h` | A local, never replicated sphere: the zone (`PlayZone`) and the charge preview (`Follow`). |
| `EMyBeamSplashSphereFollow` | `uint8` enum | `AbilitySystem/GameplayCues/MyBeamSplashSphere.h` | What a follow function asks for each tick: `Show`, `Hide` or `Destroy`. |
| `NS_BeamSplashArc`, `M_BeamSplashZone` | Niagara system, material | `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/SplashBeam/` | The arc, a copy of `NS_ElectricBeam`, and the zone material. |

Static functions (`PlaySplashCue`, `SpawnSphere` and every function of the two libraries) are not marked as static in the diagrams, and the library's functions show their main parameters only; the full lists are in [[#The splash damage library]]. Both apply functions return an `FMySplashDamageResult`, `PlaySplashCue` the new relay and `SpawnSphere` the new sphere. `FCharacterCandidate` is a private struct inside `UMySplashDamageLibrary`. `FindFirstSentinelOnBeam`, its answer `EBeamSentinelLookup` (`Found`, `None`, `Unknown`), `IsNearActorCollision`, `CharacterHitSlack` and `CharacterMoveSlackSeconds` are file-level helpers in an unnamed namespace in `GA_Beam.cpp`.

## The splash damage library

`UMySplashDamageLibrary` (`Source/Aura/Public/AbilitySystem/MySplashDamageLibrary.h`) is the reusable part: "every enemy around a point takes damage, GAS characters and Mech Sentinels alike". `GA_Beam` is its only caller in the code so far.

### Blueprint functions

Both are in the category `Combat|Splash`.

| Function | What it does |
|---|---|
| `GetEnemiesInRadius(WorldContextObject, Instigator, Center, Radius, bIncludePlayers, bIncludeSentinels, IgnoreActors, OutCharacters, OutSentinels)` | Lists the enemies around `Center`, both lists sorted closest first; returns how many. Characters on any machine, sentinels only on the authority (0 on clients). |
| `ApplySplashDamage(WorldContextObject, Instigator, Center, Damage, Settings, IgnoreActors, IgnoreSentinel)` | `BlueprintAuthorityOnly`. Every enemy around `Center` takes `Damage` through GAS; returns an `FMySplashDamageResult`. The instigator's ASC makes the spec when it has one, so damage numbers and kill XP go to it; a plain actor without an ASC has each target make the spec with the instigator in the context. |

The header warns that hitting sentinels must happen outside the Mass phases: called from input, an anim notify or an ability event, go through Set Timer for Next Tick first, as `GA_Beam` does.

### C++ helpers

| Function | Role |
|---|---|
| `ApplySplashDamageWithSpecs(World, Instigator, Center, Settings, CharacterSpec, SentinelSpec, IgnoreActors, IgnoreSentinel)` | The core: specs made by the caller (for `GA_Beam`, `MakeOutgoingGameplayEffectSpec` at the ability level), each carrying its damage as SetByCaller `MyTags::SetDamageByCaller`. An invalid spec skips that kind of enemy. Server only. Logs `Splash at ... (r N): A character(s), B sentinel(s), X sentinel damage.` to `LogMySplashDamage` at Verbose. |
| `FindDamageableActor(Actor)` | `Actor`, or the first actor it is attached to, whose ASC has `UMyAttributeSet`. |
| `IsDamageableEnemy(Actor, Instigator, bIncludePlayers)` | See [[#Who counts as an enemy]]. |
| `IsPlayerActor(Actor, ASC)` | True when the ASC lives on an `APlayerState`, or the pawn is player controlled (player characters and ships players fly). |
| `GetFalloffScale(Distance, Radius, EdgeDamageScale)` | `Lerp(1, EdgeDamageScale, clamp(Distance / Radius))`. |
| `ApplyScaledSpecToCharacter`, `ApplyScaledSpecToSentinel` | Apply a spec, scaling a copy's SetByCaller damage when the scale is not 1. The sentinel version calls `UMechSentinelSwarmSubsystem::ApplyGameplayEffectSpecToSentinel` and returns the health removed. |

### FMySplashDamageSettings

| Field | Default | Meaning |
|---|---|---|
| `Radius` | 600 cm | Enemies whose collision (characters) or hit capsule (sentinels) is within this distance are hit. On `GA_Beam` this is the full-charge radius. |
| `EdgeDamageScale` | 1 | Damage multiplier at the edge, linear from 1 at the centre. 1 means the same damage everywhere. |
| `bDamageCharacters` | true | GAS characters and pawns whose ASC has `UMyAttributeSet`. |
| `bDamagePlayers` | true | Also player characters and ships players fly, other than the instigator. |
| `bDamageSentinels` | true | Mech Sentinels (server only). |
| `MaxCharacters`, `MaxSentinels` | 0 | Caps, closest first; 0 means all. |
| `CharacterDamageEffect` | empty | Empty means `UMySetByCallerDamageEffect`. |
| `SentinelDamageEffect` | empty | Should run `ExecCalc_SentinelDamage`. Empty means the GameMode rules' `DefaultSentinelDamageEffect`. |

`FMySplashDamageResult` returns `Characters` (closest first), `Sentinels` (`FMechSentinelHit`, closest first) and `SentinelDamageDealt`.

### Who counts as an enemy

`IsDamageableEnemy` accepts an actor when all of these hold:

- its ASC has `UMyAttributeSet` (without it `IncomingDamage` does nothing);
- it is not the instigator, not dead (`IMyCombatInterface::IsDead`), and its ASC is not the instigator's own (so not its weapon or its player state either);
- in a match, `UMyTeamLibrary::IsFriendlyFireBlocked(Instigator, Actor)` is false: teammates, their ship and its turrets are skipped unless the rules allow friendly fire. This check came later, with the team match work (`1853bc6`, see [[Redo3 Matches and Lobby]]). The beam's hit and every character splash go through it;
- it is not a player, unless `bIncludePlayers` (the splash's `bDamagePlayers`, the hit's `bHitDamagesPlayers`).

### How enemies are found

- **Characters (`GatherCharacters`).** A sphere overlap by object type `Pawn`, `PhysicsBody`, `Vehicle` and `WorldDynamic` (not a trace channel, so a capsule or physics body is found whatever it responds to): `Pawn` covers character capsules and meshes (the Burrower's bodies, the airship's mesh), `PhysicsBody` the airship's hull. Each hit is mapped to its damageable actor, and each ASC counts once at its nearest point. The distance is `GetDistanceToCollision` from the centre to the overlapping collision (0 inside it), so a long body is hit where it passes the centre.
- **Sentinels (`GatherSentinels`).** Authority only. `QueryCapsule(Center, Center, Radius)` (a sphere is a capsule with a zero-length segment) against the swarm's hit capsules, dead and ignored sentinels removed. An overlap has no sweep distance, so the sort uses the distance from the centre to the sentinel's axis point.
- A target killed earlier in the same loop is skipped.

### Damage, falloff and the built-in effect

- `UMySetByCallerDamageEffect` (display name "SetByCaller Damage (built-in)") is an instant effect built in C++: one additive modifier on `UMyAttributeSet::IncomingDamage` with the SetByCaller magnitude `MyTags::SetDamageByCaller`. `UMyAttributeSet` turns it into health loss, hit react, death and damage numbers. It skips `ExecCalc_Damage` and its block and crit rolls; assign a GE that runs it to get those.
- Sentinels get the sentinel damage effect, where the SetByCaller damage is the base that `ExecCalc_SentinelDamage` adds the caster's `AttackDamage` to before armor ([[MechSentinel Combat and GAS]]).
- Falloff scales only the SetByCaller damage. Characters with the built-in effect lose their whole damage to it; for sentinels only the base falls off, the `AttackDamage` bonus stays whole, and a base scaled to 0 deals nothing.

## Beam damage on release

All damage settings live on `UGA_Beam` and can be tuned in `GA_BeamBP`'s class defaults (categories `Beam|Damage` and `Beam|Charge`). `GA_BeamBP` has not changed in the repo since 2026-11-15, so it runs with the C++ defaults below.

| Setting (Beam\|Damage) | Default | Meaning |
|---|---|---|
| `bApplyDamageOnRelease` | true | The server hook calls `ApplyBeamDamage` on release. Off: the graph can call it itself. |
| `HitDamage` | 150 (`FScalableFloat`) | Damage to the hit enemy at the ability level. For sentinels this is the base. |
| `bDamageHitEnemy` | true | Off: only the enemies around it are damaged. |
| `bHitDamagesPlayers` | true | The beam also hits players and ships players fly, like the knockback in `GA_BeamBP`. |
| `SplashDamage` | 75 (`FScalableFloat`) | Damage to each enemy around the hit. |
| `Splash` | `FMySplashDamageSettings` | Who the splash reaches; its effects are also the hit enemy's. |
| `bSplashOnlyOnEnemyHit` | true | Off: a beam that hits the ground or a wall splashes there too (only where something stopped it, not at the end of its range in the air). |
| `SplashGameplayCue` | `GameplayCue.BeamSplash` | The splash cue; empty means none. |
| `MaxSplashArcs` | 24 | Arcs the cue draws at most, to the closest enemies. |
| `BeamSentinelRadius` | 40 cm | Radius of the beam's sweep against the sentinels' hit capsules (the header calls it the beam's thickness). |
| `BeamRange` | 20000 cm | How far the beam reaches when no wall stops it. |

Details of `ApplyBeamDamage`:

- The four specs are `HitCharacterSpec`, `HitSentinelSpec`, `SplashCharacterSpec` and `SplashSentinelSpec`, each with the amount as SetByCaller `MyTags::SetDamageByCaller`. When no sentinel effect can be found, the server logs a warning that the beam will not hurt sentinels.
- Only the radius grows with the hold; `HitDamage` and `SplashDamage` do not (an assumption the thread stated and kept).
- Sentinels have no engine collision, so the crosshair trace passes through them. That is why the server sweeps its own line against their capsules instead of trusting the crosshair's actor.
- The sweep's round end cap also reaches sentinels beside or behind the caster; only those ahead of the beam's start (`AlongBeam >= 0`) count.
- The checked character is checked again next tick (alive, still an enemy), in case another hit that frame killed it.
- Arc targets: a sentinel's capsule axis point, or for a character the centre of its colliding components' bounds (its location when it has none).

## The server's hit check

The client names both the actor and the point it hit, so the server only takes a character hit that it can confirm. Review rounds in the thread hardened this: the first is already in `d416ce8`, then came `c952bb1` and `58c99c0`.

```mermaid
flowchart TD
  AIM["Release target data: the client's AimHit"] --> SEG["GetAimShotSegment: the server's line, Start to End"]
  SEG -- "no line, the start is in a wall" --> NOHIT["No hit and no splash"]
  SEG --> CHAR{"AimHit actor is a damageable enemy?"}
  CHAR -- "yes" --> CHK["On the line, near its server collision, path clear?"]
  CHK -- "all three" --> KEEP["Character kept as a candidate"]
  CHK -- "any fails" --> DROP["Character dropped"]
  SEG --> SWEEP["Next tick: QueryCapsule along the line"]
  SWEEP --> PICK{"Which is first along the beam?"}
  KEEP --> PICK
  PICK --> CENTER["Hit enemy and splash centre"]
```

- **The line (`UMechSentinelCombatLibrary::GetAimShotSegment`).** Moved out of `GA_GunShoot` in `d416ce8` unchanged, so the gun and the beam share it. The segment runs along the client's aim, starting at the aim line's point nearest the shooter, and stops at the first wall the server finds, at the crosshair's first hit when that lies ahead, or after the range. The server bounds the client's aim: an aim trace starting more than `MaxAimOriginDistance` (5000 cm) from the shooter, or passing more than `MaxShotLineOffset` (300 cm, plus 0.25 s of the shooter's movement from `GetMoveVelocityAt`, the base it stands on included) from it, is replaced by the pawn's own view. No line at all when the start is hidden from the shooter by a wall.
- **The wall trace.** `ECC_Visibility`, complex collision, the shooter and its attachments left out. Every pawn is looked past (the airship's hull too), as is local physics debris (simulating and not replicated, for example a collapsing hex bridge's pieces); after 8 such skips in a row the next one counts as a wall.
- **On the line.** The reported hit point must lie within the slack of the server's segment. The slack is `CharacterHitSlack` (100 cm) plus `CharacterMoveSlackSeconds` (0.25 s) of the hit point's speed from `GetMoveVelocityAt`.
- **On the character (`IsNearActorCollision`).** The point must lie within the slack of the actor's collision as the server has it: the nearest colliding component's simple collision, else the actor's colliding bounds. A character's skeletal mesh whose bones the server does not refresh (not rendered there, not `AlwaysTickPoseAndRefreshBones`, not rendered in the last 0.2 s) keeps an old pose, for example the [[Redo3 Burrower|Burrower]]'s body straight on the server while it curves on the client; for those only the bounds sphere counts.
- **In the open (`IsAimPathClear`).** No wall between the beam's start and the hit point by the same trace rules, the hit actor itself aside, so no character is hit through a wall within the slack.
- **Moving targets (`GetMoveVelocityAt`).** A physics-simulating root (the airship's hull) gives its velocity at the point, rotation included; a character gives its own velocity plus that of the base it stands on (`GetMovementBaseObject`). Since `fe154ac` (airship thread, 2026-11-27) the base walks up to the simulating body it rides on, because the deck is kinematic boxes attached to the hull. Airship details are on [[Redo3 Airship Flight and Controls]].

## Charge-scaled radius

```
radius = Splash.Radius x Lerp(MinChargeSplashScale, 1, clamp(ChargeTime / FullChargeTime, 0, 1))
       = 600 x (0.1 + 0.9 x min(t / 2.5, 1))   with the defaults
```

| Setting (Beam\|Charge) | Default |
|---|---|
| `bScaleSplashWithCharge` | true (off: always `Splash.Radius`) |
| `MinChargeSplashScale` | 0.1 |
| `FullChargeTime` | 2.5 s (holding longer changes nothing) |

- `GetChargeTime` (`BlueprintPure`) is the time from `ActivateAbility` to the release, or to now while still held; 0 before the first activation. `GetSplashRadiusForChargeTime(ChargeTime)` (`BlueprintPure`) applies the formula.
- Each machine runs its own clock. The shooter's ends at `InputReleased`; the server's ends when the release's target data arrives (`OnServerMouseCursorData`). Under latency both the activation and the release reach the server one trip late, so the server's charge is expected to match the hold, but this was not tested with lag.
- PIE radii (30 fps game time): a one-frame tap (0.033 s) gave 67.2 cm, 1.267 s gave 333.6 cm, 2.0 s gave 492.0 cm, and 3.0 s gave 600.0 cm, each exactly as the formula says.

## The splash cue

### AMyBeamSplashCueRelay

A cue's parameters hold one location, but a splash needs a position per enemy, and sentinel positions exist only on the server. Executing one cue per enemy would need several unreliable multicasts, and past a couple per net update those are dropped. So the server spawns one short-lived replicated actor per splash instead.

- `PlaySplashCue(World, InInstigator, InCueTag, InCenter, InRadius, InTargets)` (server only) spawns the relay deferred, fills it and finishes spawning.
- Class flags `NotBlueprintable`, `NotPlaceable`, `Transient`. No tick, `bReplicates` true, no movement replication, `bAlwaysRelevant` (the beam reaches 200 m, so a splash can land far from a player and still be in view), `NetUpdateFrequency` 100, `NetPriority` 2, `InitialLifeSpan` 2 s.
- Replicated with `COND_InitialOnly`: `CueTag`, `Center` (`FVector_NetQuantize`), `Radius`, `ArcTargets` (`TArray<FVector_NetQuantize>`, closest first) and `CueInstigator`. Since `8ed9ef3` they are `VisibleInstanceOnly` and `BlueprintReadOnly`, so the relay can be inspected in the editor.
- `BeginPlay` runs on a client once the initial replication has arrived. On every machine except a dedicated server it calls `UGameplayCueManager::ExecuteGameplayCue_NonReplicated` on itself with `Location` = centre, `RawMagnitude` = radius, `Instigator` and `EffectCauser` = the shooter, `SourceObject` = the relay.

### UGCN_BeamSplash and GC_BeamSplash

`UGCN_BeamSplash` (display name "Beam Splash Cue", a `UGameplayCueNotify_Static`) handles `GameplayCue.BeamSplash` (`MyTags::GameplayCue_BeamSplash`, added in `f95690a`). Its asset is the Blueprint `GC_BeamSplash` in `/Game/Level/GAS/GameplayCues/`, made by `bs_01_assets.py` with `ArcSystem` = `NS_BeamSplashArc` and `ZoneMaterial` = `M_BeamSplashZone`.

`OnExecute` does nothing on a dedicated server. Otherwise it spawns the zone sphere at `Location` with `RawMagnitude` as its radius, and, only when the cue's target is an `AMyBeamSplashCueRelay`, one arc per entry of `GetArcTargets()`. Executed any other way, only the zone shows.

| Setting | Default | Meaning |
|---|---|---|
| `ArcSystem` | `NS_BeamSplashArc` on `GC_BeamSplash` | A beam system with a start and an end. Empty: no arcs. |
| `ArcStartParameter`, `ArcEndParameter` | `Beam Start`, `Beam End` | The system's user vectors. |
| `bArcStartIsRelative` | true | The start is given relative to the system, which sits at the start, so it is 0,0,0. |
| `bArcEndIsRelative` | false | The end is given in world space. |
| `ArcLifetime` | 0.5 s | After this the arc is deactivated and its particles finish. |
| `ArcSpreadTime` | 0.12 s | Arcs start one after another over this time, closest first, like chain lightning: arc `i` of `N` waits `ArcSpreadTime x i / (N - 1)`. |
| `bShowZone` | true | |
| `ZoneSphereClass` | `AMyBeamSplashSphere` | |
| `ZoneMaterial` | `M_BeamSplashZone` on `GC_BeamSplash` | Empty: the sphere class's default. |
| `ZoneColor` | (0.35, 0.75, 1) | |
| `ZoneOpacity` | 0.15 | |
| `ZoneGrowTime`, `ZoneHoldTime`, `ZoneFadeTime` | 0.12 s, 0.25 s, 0.5 s | Grow from 0 with an ease out, hold, fade, then destroy (0.87 s in all). |

`SpawnArc` spawns the system at the start with `bAutoActivate` false and no pooling, sets both user vectors so the first frame already knows where the arc goes, then activates it and sets a timer to deactivate it after `ArcLifetime`.

![[redo3_bs_fix_arc_to_target.jpg]]
*After the PR #25 fix: the zone and the arc from the hit sentinel (at the crosshair) to a sentinel at the top right (`Docs/BeamSplash/media/bs_fix_arc_to_target.jpg`)*

### NS_BeamSplashArc

A copy of `/Game/Assets/Effects/Shock/NS_ElectricBeam` (the original stays), in `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/SplashBeam/`. From the read-only probe `bs_00_probe_ns.py`, as recorded in `PIE_RESULTS.md`:

- User parameters `User.Beam Start` (default 0,0,0) and `User.Beam End` (default 200,0,0).
- 5 CPU emitters, all in world space: `BlueElectricBeam` (ribbon and light), `BlackElectricBeam` (ribbon), `WhiteElectricBeam` (ribbon and light), `Sparks` and `Sparks001` (sprite and light).
- It never ends by itself: the system loops forever (5 s loop, inactive response Complete) and every emitter loops too. The beam emitters burst 60, 60 or 120 particles living 0.1 to 0.35 s. So the cue's `Deactivate` after 0.5 s is what ends an arc, and the auto-destroy component is gone 0.83 to 0.90 s after it spawned.
- Like `GC_Beam` with the same effect, the start must be relative to the system and the end in world space. Giving both in world space was the PR #24 bug.

### AMyBeamSplashSphere and M_BeamSplashZone

`AMyBeamSplashSphere` (`Blueprintable`, `NotPlaceable`) is a local-only, never-replicated actor: the engine's `/Engine/BasicShapes/Sphere` mesh with no collision, no shadow and no decals, scaled to a radius in cm. The cue uses it as the zone (`PlayZone`), and `UGA_Beam` uses it as the charge preview (`Follow`).

- `SpawnSphere(World, SphereClass, Location, Material, Color, Opacity)` spawns it transient on this machine, makes a dynamic material instance and sets `ColorParameter` (`Color`) and `OpacityParameter` (`Opacity`). With no material passed it uses the class's `DefaultMaterial`. With no material at all it spawns nothing and warns once ("no material for the splash sphere (M_BeamSplashZone missing?), not shown."): the mesh's own material is opaque, and a review found it showed as a solid ball.
- `DefaultMaterial` is a hard reference to `M_BeamSplashZone` set through `ConstructorHelpers`, so the material is cooked and loaded with the class (the charge preview has no asset of its own).
- `PlayZone(Radius, GrowTime, HoldTime, FadeTime)` grows the radius with `1 - (1 - t)^2`, holds, fades the opacity to 0, then destroys itself.
- `Follow(Function)` runs the function each tick; it returns the centre and radius and `Show`, `Hide` or `Destroy`. It runs once right away as well.
- The actor ticks in `TG_PostUpdateWork` (since `a378f06`), when no Mass phase runs, because the preview's follow function reads sentinels. Its tick starts disabled until `PlayZone` or `Follow`.
- `GetRadius`, `GetOpacity` and `IsFollowing` are `BlueprintPure` getters added in `8ed9ef3` for the PIE harness.

`M_BeamSplashZone`, as `bs_01_assets.py` builds it: translucent, unlit, two-sided; vector parameter `Color` (default 0.35, 0.75, 1) and scalar parameter `Opacity` (default 0.15); a fresnel (exponent 2.5) makes the rim brighter (emissive `Color` times 0.8 to 2.5) and more opaque (`Opacity` times 0.35 to 1); a depth fade of 40 softens where the sphere cuts the ground. 8 expressions.

![[redo3_bs_zone_600cm_arc.jpg]]
*PR #24 test: a full-charge 600 cm zone around the hit sentinel, with one arc to a sentinel inside it; the caster's impact frames were turned off for this grab. This was before the arc start fix of PR #25 (`Docs/BeamSplash/media/bs_zone_600cm_arc.jpg`)*

## The charge preview

Talal chose this on a decision card: show the sphere only where the splash lands (the recommendation), or "Also a preview while charging". Talal picked the preview.

```mermaid
flowchart TD
  F["Preview tick: follow function"] --> ACTV{"Ability still active?"}
  ACTV -- "no" --> DEL["Destroy"]
  ACTV -- "yes" --> LINE["GetAimShotSegment from HitResultLineTrace"]
  LINE -- "no line" --> HIDE1["Hide"]
  LINE --> FIND["FindFirstSentinelOnBeam"]
  FIND -- "found" --> CMP{"Enemy character in the crosshair before it?"}
  CMP -- "yes" --> ONCHAR["Show at the crosshair hit"]
  CMP -- "no" --> ONSEN["Show on the sentinel"]
  FIND -- "none" --> AIMHIT{"Crosshair hit within BeamRange?"}
  AIMHIT -- "yes" --> ATHIT["Show at the crosshair hit"]
  AIMHIT -- "no" --> HIDE2["Hide"]
```

- `StartChargePreview` runs only for a local `AMyPlayerController2`. It spawns the sphere with `ChargePreviewClass` (default `AMyBeamSplashSphere`), `ChargePreviewMaterial` (empty: `M_BeamSplashZone`), `ChargePreviewColor` (0.35, 0.75, 1) and `ChargePreviewOpacity` (0.08), and makes it tick after the controller, which refreshes the crosshair trace `HitResultLineTrace`.
- Each frame the radius is `GetSplashRadiusForChargeTime(GetChargeTime())`, so the sphere grows from 60 cm to 600 cm over 2.5 s.
- The centre is where the server's splash would land: the beam's line is built from the same aim with `GetAimShotSegment` and swept against the sentinels by `FindFirstSentinelOnBeam`. On the authority (the host, or solo) it reads the swarm's collision hash with `QueryCapsule`. A client has no hash (it is built on the authority only), so it runs an `FMassEntityQuery` over the replicated sentinels' `FTransformFragment`, building each capsule along the sentinel's forward axis from `FMechSentinelParameters` (see [[MechSentinel Replication and Multiplayer]]).
- The lookup answers `Unknown` while a Mass phase may run (`TG_PrePhysics` to `TG_PostPhysics`, `TG_LastDemotable`, or while the entity manager is processing), and the preview then keeps the last sentinel point. This covers the first call, made from the activation.
- An enemy character in the crosshair that lies before the sentinel takes the preview, as it would take the hit on the server.
- Only the shooter sees the preview; PIE confirmed it existed only in the shooter's world, client or host.

Before `a378f06` the preview sat only at the crosshair hit, so aimed at a sentinel with sky behind it (sentinels hover 4 to 6 m up) it stayed hidden; `PIE_RESULTS.md` noted this and Talal asked for the fix.

![[redo3_bs_charge_preview_2s.jpg]]
*PR #24 test: the charge preview after a 2.0 s hold (about 485 cm) on the ground 7 m out, opacity 0.08 with the brighter rim (`Docs/BeamSplash/media/bs_charge_preview_2s.jpg`)*

## PIE test harness and results

Rounds 2 and 3 (PRs #24 and #25) were built and tested in a separate work clone on Talal's PC (`/mnt/new_partition/UnrealProjects/_BeamSplashWork`, UE 5.8) under the shared Unreal lock, on `/Game/MechSentinel/Demo/L_MechSentinelDemo` (`BP_MechSentinelDemoGameMode`, one sentinel wave spawner, 8 sentinels at the start), with game time fixed at 30 fps. Results and screenshots are in `Docs/BeamSplash/PIE_RESULTS.md` and `Docs/BeamSplash/media/`.

| Script | Role |
|---|---|
| `scripts/bs_01_assets.py` | Headless asset build (`UnrealEditor-Cmd -run=pythonscript`): copies `NS_ElectricBeam` to `NS_BeamSplashArc`, builds `M_BeamSplashZone` only when it is missing, creates `GC_BeamSplash`, and prints the user parameters, each emitter's space (from the Niagara toolset) and the cue's registry `GameplayCueName`. |
| `scripts/bs_00_probe_ns.py` | Read-only probe of the arc system's user parameters, emitters and loop settings. |
| `scripts/harness/` | `lock.sh`, `build.sh`, `launch.sh`, `inbox.sh`, `xgrab_loop.sh`, `set_play_mode.sh`, `quit_keep_lock.sh`, `quit_and_release.sh`, `pt_boot.py`, `pt_guard.py`, copied from the airship harness. |
| `scripts/pie/bs_pie.py` | The harness: aims the crosshair with a camera feedback loop, holds `IA_RMB` through Enhanced Input injection on the shooter's local player, then watches every PIE world for 3 s for spheres, relays and arc components. |
| `scripts/pie/bs_run_*.py` | Run plans: `standalone`, `listen`, `listen_client_arcs`, `preview`, `fix_standalone`, `fix_listen`; `bs_status.py`, `bs_stop.py`, `bs_probe.py` help. |
| `scripts/pie/bs_report.py` | Re-checks a run's `Saved/BeamSplash/pie/<run>/result.json` and the editor log offline. |

**Round 2 (PR #24, at `8ed9ef3`, all pass).** Build: full AuraEditor in 107 s, the 5 changed files outside unity in 31 s, no new warnings. Relay radius equal to the formula (difference 0.00) and alive 2.00 s; `ArcTargets` equal to the LogBeam counts; one zone per world (the host too), reaching the radius at +0.10 s and destroyed 0.87 s after it appeared; one arc per target at +0.000 and +0.133 s, gone after 0.83 to 0.90 s; the client's relay replica within 1 cm (net quantize); the preview 0.00 cm from the crosshair hit, 60 to 600 cm by 2.5 s, only on the shooter's machine and gone one frame after the release.

**Round 3 (PR #25, build of `ff6d075`, all pass).** Build: 74 s full, 33 s for the 3 changed files. Standalone: every arc ran from the relay centre to its target (both ends within 0.5 cm, at most 24 cm off the straight line); the preview sat on the sentinel with the sky behind it on 59 of 59 and 78 of 89 frames (max 38.4 cm from it), the other frames having the aim off every sentinel or at the edge of the reach (`BeamSentinelRadius` 40 plus capsule radius 70 = 110 cm). Listen, 2 players: client-fired arcs ran centre to target in both worlds; the client preview was on the sentinel against the sky on 59, 75, 54 and 76 frames, the host's on 51 and 53. Host-fired arc positions were not measured (no neighbour stayed in range).

Harness lessons:

- UE 5.8 has no `UNiagaraComponent::GetNiagaraParticlePositions_DebugOnly`, so the first round 3 run checked no arc position. `bs_pie.py` now captures each arc's current frame into a transient sim cache (`NiagaraSimCacheFunctionLibrary.capture_niagara_sim_cache_immediate`, rebasing off) and reads `BlueElectricBeam`'s `Position`, plus the `Beam Start` and `Beam End` the cue set.
- Right after the press the aim loop lags a flying sentinel by up to 5.5 degrees, so `bs_report.py` does not count frames with the aim off every sentinel as misses, and prints frames at the very edge of the reach as "edge". Two reviewers re-checked this change against `GA_Beam.cpp` independently.
- A Burrower that follows every player got in front of the client's camera in the first listen run; the preview and the hit correctly moved onto it, but no arc was left to check, so the rerun set `UBurrowerSettings.bEnabled` false in memory.
- Pausing the game while holding the beam releases it (Enhanced Input reports the press as completed), which cut an early hold short. This is existing release behaviour.

## Gotchas

- Hitting sentinels inside a Mass phase is not allowed: anything that calls `ApplySplashDamage` from input, an anim notify or an ability event has to wait for the next tick.
- `ApplySplashDamage` does nothing on a client, and `GetEnemiesInRadius` returns no sentinels there: the hit capsules exist only on the authority.
- `NS_ElectricBeam` and its copy take `Beam Start` relative to the system and `Beam End` in world space. Keep `bArcStartIsRelative` true and `bArcEndIsRelative` false unless the arc system changes.
- A sphere without a material is never spawned. If `M_BeamSplashZone` is missing, neither zone nor preview shows, and the log warns once.
- `bs_01_assets.py` never rebuilds an existing `M_BeamSplashZone`: the class hard-loads it at startup and deleting its expressions asserts. To rebuild it, close every editor of the clone, delete the `.uasset`, and run the script again.
- Outside a match the splash also hits other players (`bDamagePlayers` and `bHitDamagesPlayers` default true): in the listen test the host's splash reached the client's mech. In a match teammates are spared unless friendly fire is on.
- Falloff (`EdgeDamageScale`) scales only the SetByCaller damage; a custom character effect that ignores `MyTags::SetDamageByCaller` does not fall off.
- On the shooter's own screen the caster's impact frames (`M_PP_CastFrames`, 0.15 s) cover the start of the zone; other players see it clearly ([[Redo3 Beam and Gun FX]]).

## How it changed

- **2026-11-24: the ask.** Talal asked for beam damage to all enemies around the hit, "specially the sentinel swarm", as a C++ BlueprintCallable function, and pointed to the sentinel swarm work as the source of the Mass swarm, so the splash reuses its damage path in `MechSwarm/` (`UMechSentinelCombatLibrary`, `ExecCalc_SentinelDamage`).
- **2026-11-24 20:12 `d416ce8`: splash damage.** New `UMySplashDamageLibrary` with `GetEnemiesInRadius`, `ApplySplashDamage`, `FMySplashDamageSettings`, `FMySplashDamageResult` and `UMySetByCallerDamageEffect`. `UGA_Beam` got `OnServerMouseCursorData`, `ApplyBeamDamage` and the `Beam|Damage` settings: the first enemy along the server's line takes `HitDamage`, every other enemy within `Splash.Radius` takes `SplashDamage`, next tick. The crosshair shot segment moved from `GA_GunShoot` to `UMechSentinelCombatLibrary::GetAimShotSegment` unchanged. The thread's first review is already in this commit: the server checks the client's reported hit (within 100 cm of its line, and within 100 cm plus 0.25 s of the character's own velocity of the character's server collision) and sentinels behind the caster no longer count. The commit also added `SplashGameplayCue`, then empty by default and executed straight on the source ASC at the centre.
- **20:56 `c952bb1`: second review.** The lag slack uses the hit point's speed (`GetMoveVelocityAt`: a turning airship hull, a character plus the base it stands on), and the shot line's offset check counts the shooter's base too. Meshes whose bones the server does not refresh (the Burrower's curving body) are checked against their bounds sphere. `IsAimPathClear` stops hits through walls. The wall trace now looked past characters and local physics debris only, so other pawns, such as the airship's hull, stopped a shot.
- **21:22 `58c99c0`: part of that reverted.** The wall trace looks past every pawn again, as `GA_GunShoot` always did: a moving airship sits elsewhere on the shooting client, so its server hull blocked honest shots from its deck and at its passengers. The bounds-sphere fallback is limited to characters (the airship's mesh moves rigidly and is measured exactly). `GetMovementBase` is deprecated in 5.8 and became `GetMovementBaseObject`.
- **2026-11-25 00:14: PR #18 merged as `930c54f`.** Talal's local AuraRedo3 was backed up, fast-forwarded and rebuilt, with the uncommitted work left untouched.
- **Later, another page: `1853bc6` (2026-11-25 13:39).** The team match work added the friendly-fire check to `IsDamageableEnemy` ([[Redo3 Matches and Lobby]]).
- **2026-11-27: the cue ask.** Talal asked for the splash cue, the arcs, the hold-scaled radius and the zone sphere. The coordinator paused the thread the same day because Talal wanted threads run one at a time; the work was planned then and started on 2026-11-29 from redo3 `493e584`. The same day `fe154ac` (airship thread) changed `GetMoveVelocityAt` to walk up to the simulating hull ([[Redo3 Airship Flight and Controls]]).
- **2026-11-29 10:44 `f95690a`: radius, cue, relay, preview.** `bScaleSplashWithCharge`, `MinChargeSplashScale`, `FullChargeTime`, `GetChargeTime`, `GetSplashRadiusForChargeTime`; the tag `GameplayCue.BeamSplash` as the default `SplashGameplayCue`; `MaxSplashArcs`; new `UGCN_BeamSplash`, `AMyBeamSplashCueRelay` and `AMyBeamSplashSphere`; the charge preview at the crosshair hit.
- **11:19 `8ed9ef3`: C++ review fixes before the build.** A sphere with no material showed as a solid opaque ball, so `SpawnSphere` now returns nothing without one, and `DefaultMaterial` became a hard `ConstructorHelpers` reference instead of a soft pointer. `PlaySplashCue`'s parameter `Instigator` shadowed `AActor::Instigator`, a Windows-only name clash, and was renamed `InInstigator` (with `InTargets`). The relay's properties became visible in the editor, and the sphere got `GetRadius`, `GetOpacity` and `IsFollowing`. The commit also added `bs_01_assets.py`.
- **12:00 `9f6cb3a`: the assets.** `NS_BeamSplashArc`, `M_BeamSplashZone` and `GC_BeamSplash`. `bs_01_assets.py` had crashed on its second run (`Assertion failed: !IsRooted()` in `UMaterialEditingLibrary::DeleteAllMaterialExpressions`), so it now builds the material only when missing; it reads user parameters and emitter spaces through the Niagara toolset (the name-table guess had said local space) and prints the cue's registry name. `bs_00_probe_ns.py` added.
- **12:00 `b06b7e9`: PIE test, all pass.** The harness, `PIE_RESULTS.md` sections 1 to 6 and three screenshots. No C++ change was needed.
- **12:34: PR #24 merged as `7afd3a3`.** Talal's local tree updated and rebuilt again.
- **2026-11-29: Talal's report.** Solo and as a client, the lightning did not run from the first enemy hit to the targets, and the charge preview did not show when aiming at sentinels against the sky.
- **15:22 `a378f06`: the fix.** `NS_ElectricBeam` takes `Beam Start` relative to the system (`GC_Beam` sets it to 0,0,0) and `Beam End` in world space, but the cue gave the start as a world position, so every arc started far from the first enemy. `bArcStartIsRelative` (on) and `bArcEndIsRelative` (off) now say how each end is given. The preview sweeps the beam line against the sentinels (`FindFirstSentinelOnBeam`: collision hash on the authority, a Mass query on clients), lets a closer enemy character win, and hides with no beam line. `AMyBeamSplashSphere` ticks in `TG_PostUpdateWork`. The harness learned to measure arc particle positions and the sky case.
- **15:22 `ff6d075`.** Removed a Python cache file (`bs_report.cpython-313.pyc`) committed by mistake in `a378f06`.
- **15:35 `ad79aa3`.** `bs_report.py`: unmatched arcs fail instead of crashing, and a fallback shot must still test arcs.
- **15:36 `34c1bf8`.** `bs_pie.py` reads arc particles through a sim cache (UE 5.8 dropped `GetNiagaraParticlePositions_DebugOnly`); `bs_report.py` stops counting preview frames with the aim off a sentinel as misses and prints edge frames.
- **15:36 `a1f1cc2`.** Merged the pushed `ad79aa3` into the local `34c1bf8` (both had changed `bs_report.py`); the merge adds only `ad79aa3`'s `bs_report.py` change.
- **15:54 `7098715`: follow-up PIE, all pass.** `PIE_RESULTS.md` section 7, four `bs_fix_*.jpg` screenshots, the client-window grab in `xgrab_loop.sh` (`WIN_RE`) and the listen plan's 0.45 s zone grab delay. No C++ change was needed.
- **15:55: PR #25 merged as `9085161`.** Talal's local tree updated and rebuilt; the thread was resolved at 15:57.

## Threads that worked on it

One thread built all of it, in three rounds with one PR each. The full record is on [[Redo3 Threads]].

### Add beam splash damage and effects

2026-11-24 to 2026-11-29 · branch `claude/project-thread-3mmyku`, PRs #18, #24 and #25 into redo3 · [[Redo3 Threads#Add beam splash damage and effects|full thread record]]

- **Asked.** On 2026-11-24: "upgrade beam ability to deal damage to all enemies (specially the sentinel swarm) besides the one being hit in a certain radius", as a C++ BlueprintCallable function, then "merge and update local". On 2026-11-27: a splash GameplayCue with a renamed copy of `NS_ElectricBeam` from the first target to every splashed target, a radius that grows with the hold (10% at 0 s to 100% at 2.5 s) and the zone as a low opacity sphere. On 2026-11-29: arcs that start at the first target, and the charge preview on sentinels against the sky.
- **Built in round 1 (PR #18, merged 2026-11-25 00:14 as `930c54f`).** `UMySplashDamageLibrary` with `GetEnemiesInRadius`, `ApplySplashDamage`, `FMySplashDamageSettings`, `FMySplashDamageResult` and `UMySetByCallerDamageEffect` ([[#The splash damage library]]); `UGA_Beam::OnServerMouseCursorData` and `ApplyBeamDamage` with the `Beam|Damage` settings ([[#Beam damage on release]]); the crosshair segment moved from `GA_GunShoot` to `UMechSentinelCombatLibrary::GetAimShotSegment` so both abilities share it. `GA_BeamBP` needed no edit; before this the beam dealt no damage, only knockback on players.
- **Reviewed.** Two review rounds and a partial revert hardened the server's check of the client's hit ([[#The server's hit check]]): the first review, already in `d416ce8`, made the server check the reported hit and dropped sentinels behind the caster; `c952bb1` added the velocity at the hit point, the bounds-sphere fallback for meshes the server does not pose (the Burrower) and `IsAimPathClear`; `58c99c0` let the wall trace look past every pawn again, because a moving airship's server hull blocked honest shots from its deck, and limited the fallback to characters.
- **Built in round 2 (PR #24, merged 2026-11-29 12:34 as `7afd3a3`).** The charge-scaled radius ([[#Charge-scaled radius]]); `GameplayCue.BeamSplash` with `UGCN_BeamSplash` and `GC_BeamSplash`, played on every machine through `AMyBeamSplashCueRelay` ([[#The splash cue]]); `AMyBeamSplashSphere` for the zone and the charge preview ([[#The charge preview]]); `NS_BeamSplashArc`, `M_BeamSplashZone` and `GC_BeamSplash` made by `bs_01_assets.py`.
- **Found and fixed.** Before the build, a C++ review found that a sphere with no material showed as a solid opaque ball and that `PlaySplashCue`'s `Instigator` parameter clashed with `AActor::Instigator` on Windows (`8ed9ef3`). `bs_01_assets.py` crashed on its second run deleting the expressions of a material the sphere class hard-loads, so it now builds `M_BeamSplashZone` only when it is missing (`9f6cb3a`).
- **Built in round 3 (PR #25, merged 2026-11-29 15:55 as `9085161`).** After Talal's report, `bArcStartIsRelative` makes every arc start at the first target, because `NS_ElectricBeam` takes `Beam Start` relative to the system; the preview sweeps the beam line against the sentinels (`FindFirstSentinelOnBeam`) so it sits on a sentinel with the sky behind it, on the host and on clients (`a378f06`).
- **Tested.** Rounds 2 and 3 were built in a separate work clone under the shared Unreal lock and tested in PIE on `L_MechSentinelDemo`, solo and as a 2-player listen server, with a Python harness that aims, holds `IA_RMB` and measures spheres, relays and arcs. Every check passed in both rounds ([[#PIE test harness and results]]); the harness learned to read arc particles through a sim cache because UE 5.8 dropped `GetNiagaraParticlePositions_DebugOnly`.
- **Decided.** Talal picked "Also a preview while charging" on a decision card over a sphere only at the hit. Only the radius grows with the hold, not the damage, and the hold is timed in C++ from activation to release (stated assumptions that stayed). Talal pointed to the sentinel swarm thread's `MechSwarm/` code, so the splash reuses its sentinel damage path.
- **Problems.** The coordinator paused the thread on 2026-11-27 because Talal wanted threads run one at a time; the effect work started on 2026-11-29 from redo3 `493e584`. A Python cache file slipped into `a378f06` and was removed in `ff6d075`. A Burrower that follows every player stepped in front of the client's camera in the first listen run, so the rerun turned it off in memory.
- **Published.** No artifact; `Docs/BeamSplash/PIE_RESULTS.md` and the screenshots in `Docs/BeamSplash/media/` are in the repo ([[#Artifacts and files]]). After each merge Talal's local AuraRedo3 was backed up, fast-forwarded and rebuilt with the uncommitted work left untouched.
- **Left open.** No test under network lag; the host's arc positions in a listen session were not measured; the cast impact frames cover the start of the zone on the shooter's screen; no play test by Talal is recorded after PR #25.

Later, outside this thread, the team match work (`1853bc6`) added the friendly-fire check to `IsDamageableEnemy` ([[Redo3 Matches and Lobby]]), and the airship thread's `fe154ac` made `GetMoveVelocityAt` walk up to the simulating hull ([[Redo3 Airship Flight and Controls]]).

## Artifacts and files

No published artifact or shared-folder note covers this work. Its record is in the repo: `Docs/BeamSplash/PIE_RESULTS.md` and the screenshots in `Docs/BeamSplash/media/` (`bs_charge_preview_2s.jpg`, `bs_zone_600cm_arc.jpg`, `bs_zone_under_cast_impact_frames.jpg`, `bs_fix_preview_on_sentinel_sky.jpg`, `bs_fix_arc_to_target.jpg`, `bs_fix_client_preview_on_sentinel_sky.jpg`, `bs_fix_client_two_arcs.jpg`). The three images on this page are copies of `bs_fix_arc_to_target.jpg`, `bs_zone_600cm_arc.jpg` and `bs_charge_preview_2s.jpg`.

## Where it lives

| What | Path |
|---|---|
| Splash library | `Source/Aura/Public/AbilitySystem/MySplashDamageLibrary.h`, `Source/Aura/Private/AbilitySystem/MySplashDamageLibrary.cpp` |
| Beam damage, charge, preview | `Source/Aura/Public/AbilitySystem/Abilities/GA_Beam.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_Beam.cpp` |
| Cue notify | `Source/Aura/Public/AbilitySystem/GameplayCues/GCN_BeamSplash.h`, `Source/Aura/Private/AbilitySystem/GameplayCues/GCN_BeamSplash.cpp` |
| Cue relay | `Source/Aura/Public/AbilitySystem/GameplayCues/MyBeamSplashCueRelay.h`, `Source/Aura/Private/AbilitySystem/GameplayCues/MyBeamSplashCueRelay.cpp` |
| Zone and preview sphere | `Source/Aura/Public/AbilitySystem/GameplayCues/MyBeamSplashSphere.h`, `Source/Aura/Private/AbilitySystem/GameplayCues/MyBeamSplashSphere.cpp` |
| Shared aim helpers | `Source/Aura/Public/MechSwarm/Combat/MechSentinelCombatLibrary.h`, `Source/Aura/Private/MechSwarm/Combat/MechSentinelCombatLibrary.cpp` (`GetAimShotSegment`, `IsAimPathClear`, `GetMoveVelocityAt`) |
| Gun shot, same segment | `Source/Aura/Private/AbilitySystem/Abilities/GA_GunShoot.cpp` (`GetSentinelShotSegment`) |
| Cue tag | `Source/Aura/Public/AbilitySystem/Data/MyGameplayTags.h`, `Source/Aura/Private/AbilitySystem/Data/MyGameplayTags.cpp` (`GameplayCue_BeamSplash`) |
| Beam ability defaults | `Content/Level/GAS/GameplayAbilities/GA_Beam/GA_BeamBP.uasset` (Beam\|Damage, Beam\|Charge), input `Content/Level/PlayerInput/IA_RMB.uasset` |
| Arc and zone material | `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/SplashBeam/` (`NS_BeamSplashArc`, `M_BeamSplashZone`), copied from `/Game/Assets/Effects/Shock/NS_ElectricBeam` |
| Cue asset | `/Game/Level/GAS/GameplayCues/GC_BeamSplash` |
| Test map | `/Game/MechSentinel/Demo/L_MechSentinelDemo` |
| Docs and scripts | `Docs/BeamSplash/PIE_RESULTS.md`, `Docs/BeamSplash/media/`, `Docs/BeamSplash/scripts/` (`bs_00_probe_ns.py`, `bs_01_assets.py`, `harness/`, `pie/`) |

## Open items

- Not tested under network lag: every PIE run was one process with no latency.
- Where the host's arcs land in a listen session was not measured: no second sentinel stayed in range on those shots.
- On the shooter's own screen the cast impact frames cover the start of the zone; `ZoneHoldTime` could be lengthened. Talal did not ask for a change.
- No play test by Talal is recorded after PR #25.
- Pausing while the beam is held releases it (existing Enhanced Input behaviour, likely with the pause menu too).

## Related

- [[Redo3 Beam and Gun FX]]: the beam's charge and release cues (`GC_BeamChargingLooping`, `GC_Beam`), its hit and cast impacts, and `GA_GunShoot`.
- [[Redo3 Mech Sentinel Updates]]: the sentinel side of the damage; [[MechSentinel Combat and GAS]] for hit capsules, `QueryCapsule` and `ExecCalc_SentinelDamage`; [[MechSentinel Replication and Multiplayer]] for the replicated sentinels the client preview reads.
- [[Redo3 Matches and Lobby]]: teams and the friendly-fire rule that `IsDamageableEnemy` asks.
- [[Redo3 Airship Flight and Controls]] and [[Redo3 Airship Turrets and Crew]]: the moving hull, deck and turrets the hit check and the team check deal with.
- [[Redo3 Burrower]]: the long, curving enemy behind the stale-pose fallback, and the enemy that stepped into the listen test.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].
- Talal's notes: [[Beam]] and [[BeamAbility]] (the beam to-do lists), [[NS For Beam Visuals]] (an empty beam visual note linked from [[Beam]]), [[GunShoot]] (the gun to-do list).

[[Redo3 Beam and Gun FX]] ← → [[Redo3 Mech Character]]
