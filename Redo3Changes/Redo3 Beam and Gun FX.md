↑ [[Redo3 Changes Index]]

# Beam and Gun FX

AuraRedo3 · redo3 · 9c04634..58c99c0 · 2026-10-04 to 2026-11-24

The mech fights with two abilities, `GA_Beam` (hold to charge an electric beam, release to fire it) and `GA_GunShoot` (a gun). This page is about how they look and feel: the beam's charge and release Niagara effects and their gameplay cues, the comic-style "impact frames" that play on the screen of the player the beam hits and on the caster's screen, the gun shot's muzzle, tracer and impact effect played once per shot through a Niagara Data Channel, the wispy muzzle smoke, and the damage numbers drawn by Niagara instead of widgets.

Talal asked for each piece separately: a wispy smoke ribbon on the muzzle flash (2026-10-04), damage numbers "using niagara and data channels" from `MyAttributeSet` (2026-10-05), a function on `GA_Beam` that adds a post process "with time and duration", an FOV change and a camera shake to the hit player, then the same for the caster (2026-10-10 and 10-11), and on 2026-10-13 a beam and a gunshot matching a reference video (YouTube `HTPbHeqstT0`, the beam from 3 s, the gunshot from 7 s). The beam was rebuilt eight times against that video and ended as texture erosion inside the real gameplay cues.

State now (origin/redo3, tip `9085161`): everything is committed. The v8 beam plays in `GC_BeamChargingLooping` and `GC_Beam` at 4x width, the gun shot plays per shot from `NDC_GunShootHit`, and `UGA_Beam` has two Blueprint callable impact functions with their materials, camera shakes and `GA_BeamBP` defaults. As of the impact thread `GA_BeamBP` did not call the two impact functions; the beam splash PIE runs of 2026-11-29 saw the caster's impact frames on the shooter's screen, so at least the cast impact plays now. The character damage numbers are still not confirmed in a multiplayer play test (Talal's one listen-server test showed nothing before the fixes). Since PR #6 (2026-11-16) `GA_GunShoot` also damages Mech Sentinels (see [[MechSentinel Combat and GAS]]), and since PR #10 (`9cbedcf`, 2026-11-22) those hits take their base damage from the same `GE_GunShootDamage` as characters.

Until PR #18 the beam did no damage at all, only the knockback on players in the `GA_BeamBP` graph. Since `d416ce8` (2026-11-24) the server damages the enemy the beam hits and every enemy around it, sentinels included, and PRs #24 and #25 added a splash cue with lightning arcs and a zone sphere. That is on [[Redo3 Beam Splash]]; this page only says where it joins the beam (see [[#Beam damage on release]]). The gun's other changes since PR #8 (airships, crew and team matches) are listed in [[#Other GA_GunShoot changes]]. On 2026-11-29 the beam, its impact frames and the mech death effect went into Talal's real-time VFX showreel ([[#VFX showreel]]).

## Mind map

```mermaid
mindmap
  root((Beam and Gun FX))
    Beam cues
      GC_BeamChargingLooping
      NS_beamChargeFx, local space
      GC_Beam on release
      NS_ElectricBeamMy
      Growth by length, 10 m tiling
      User.BeamWidth at 4
      Secondary size and colour reverted
    Reference beam
      NS_Claude_Beam v1 to v8
      Texture erosion in v8
      M_Claude_Erode and T_Claude textures
      Talal's black emitters left to decide
    Hit and cast impacts
      PlayBeamHitImpact
      PlayBeamCastImpact
      Client_PlayBeamImpact from the server
      Server throttle and client gate
      StartHitImpact on the camera
      Custom depth on characters
      FOV kick plus 12 or minus 8
      CS_BeamHit and CS_BeamCast
    Impact frames materials
      M_PP_ImpactFrames black and white
      M_PP_CastFrames blue palette
      One Custom node each
      HLSL kept in Docs
      PreviewT for the editor
    Beam damage
      OnServerMouseCursorData
      ApplyBeamDamage on release
      HitDamage 150, SplashDamage 75
      Server hit check rounds
      Splash cue on its own page
    Gun shot
      NDC_GunShootHit per shot
      PS_06_Flipbook_Sprites_my
      Muzzle socket and hit offset cues
      Out of memory at 14.6 GB
    Muzzle smoke
      Smoke_Wisps ribbon
      M_SmokeRibbon_Wisp
      Rebuilt after a crash
      No preview screenshots rule
    Gun and sentinels
      Capsule sweep on the server
      Base damage from GE_GunShootDamage
      Airship and match guards
    Damage numbers
      ShowDamageNumber_2 client RPC
      Attacker's screen only
      Access context write
      NDC_DamageNumbers
      NS_DamageNumbers digits and labels
      Bigger with distance
      WriteDamageNumber shared with sentinels
    VFX showreel
      v1 70 s to v4 2 min 44 s
      Beam and impact frames in it
      No repo change
    Classes
      UGA_Beam and GA_BeamBP
      UGA_GunShoot and GA_GunShootBP
      UMyGameplayAbility hook
      AMyPlayerController2
      UMyAttributeSet
      Cues, data channels, systems
    Threads
      Wispy smoke ribbon on muzzle flash
      Niagara damage numbers
      Commit and push current state
      Beam hit impact effect
      Beam and gunshot Niagara effects
      Unpushed commits count
      Push local changes to GitHub
      sentinel swarm waves
      Add beam splash damage and effects
      Build real-time VFX showreel
    Gotchas
      Smoke cut short at fast fire
      One impact at a time
      Remote non-mech controller gets the shake only
      No number on a killing blow
      Channel names matched by string
    Open items
      Hit impact call not recorded
      GE_GunShootDamage is 1 in git
      Damage numbers unconfirmed in play
      Flipbook emitters read one shot
```

## How it works

### Beam

```mermaid
flowchart TD
  BP["GA_BeamBP: hold the beam input"] -- "charge cue" --> GCC["GC_BeamChargingLooping"]
  GCC -- "spawned with the actor rotation" --> NSC["NS_beamChargeFx: glow, aim line, rings, light, local space"]
  BP -- "release cue" --> GCB["GC_Beam"]
  GCB -- "Beam Start, Beam End" --> NSB["NS_ElectricBeamMy: v8 burst, erodes away"]
  BP -- "release aim, server" --> DMG["UGA_Beam: OnServerMouseCursorData, ApplyBeamDamage"]
  DMG -- "hit enemy and splash, next tick" --> SPL["GameplayCue.BeamSplash, see Beam Splash"]
  BP -.->|"to be wired where the beam lands"| HIT["UGA_Beam: PlayBeamHitImpact on the hit character"]
  BP -.->|"plays on release in the 2026-11-29 PIE runs"| CAST["UGA_Beam: PlayBeamCastImpact on the caster"]
  HIT --> LOCAL{"Controller local here?"}
  CAST --> LOCAL
  LOCAL -- "yes" --> PLAY["PlayBeamHitImpactLocal or PlayBeamCastImpactLocal"]
  LOCAL -- "no, on the server" --> RPC["AMyPlayerController2: Client_PlayBeamImpact"]
  RPC -- "class default object, bFromServer" --> PLAY
  PLAY --> START["AMyPlayerController2: StartHitImpact"]
  START --> PP["Dynamic instance of the impact frames material on the pawn camera"]
  START --> FOV["FOV kick that eases out"]
  PLAY --> SHAKE["CS_BeamHit or CS_BeamCast"]
```

1. While the player holds the beam, `GA_BeamBP` runs the looping cue `GC_BeamChargingLooping`, which spawns `NS_beamChargeFx` with the actor's rotation wired in. Its emitters `BeamCharge_Glow`, `BeamCharge_AimLine` (`User.AimLength` 2500), `BeamCharge_Rings` and `BeamCharge_Light` build up and hold at full charge until release. They run in local space so they ride with the mech, like Talal's own `Orb` and `Inner_Fuzzball` emitters in the same system.
2. On release `GC_Beam` spawns `NS_ElectricBeamMy` with `Beam Start` (relative to the component) and `Beam End` (absolute). The system's own `User.BeamWidth` sets the width; the cue runs it at 4 (where the 4 is set is not recorded). Its v8 burst emitters dissolve the beam by texture erosion (see [[#The NS_Claude_Beam reference build]]).
3. Where the beam lands, the ability is meant to call `PlayBeamHitImpact(HitCharacter)` and `PlayBeamCastImpact(Caster)`. Both are `BlueprintCallable` and work from the server or from the player's own machine. As of the impact thread (2026-10-11) the `GA_BeamBP` graph did not call them yet. The beam splash PIE runs of 2026-11-29 recorded the caster's impact frames on release and turned them off for one screenshot through `CastImpactMinInterval` (`Docs/BeamSplash/PIE_RESULTS.md`), so the cast impact is called now; a call to the hit impact is not recorded.
4. If the target player's controller is local on this machine (the listen-server host, or a client calling it for itself), the effect plays at once. Otherwise only the server can reach that player: it sends the reliable client RPC `AMyPlayerController2::Client_PlayBeamImpact(BeamClass, bCaster)`, which runs the `...Local` function on the beam class's default object, so the settings come from the class defaults of `GA_BeamBP`. This is the same route the damage numbers use.
5. `StartHitImpact` puts a dynamic instance of the impact frames material on the pawn's camera with `ImpactTime` = now and `Duration`, turns on custom depth for the characters so the material can draw them, and kicks the FOV. The material plays its whole panel sequence from its own `Time` node.
6. The camera shake (`CS_BeamHit` or `CS_BeamCast`) starts on the same machine through the player camera manager.
7. Separately, on the server, the release's aim reaches `UGA_Beam::OnServerMouseCursorData` before the graph sees it, and `ApplyBeamDamage` damages the hit enemy and the enemies around it; the splash then plays `GameplayCue.BeamSplash` on every machine ([[#Beam damage on release]]).

### Gun shot and damage numbers

```mermaid
flowchart TD
  SHOT["GA_GunShootBP: one shot"] -- "gameplay cues" --> CUES["GC_BurstActor_GunShoot and GC_GunShootLooping"]
  CUES -- "MuzzlePos from the shot socket, HitLocation plus offset" --> NDC["NDC_GunShootHit: GameplayBurst data channel"]
  NDC -- "one system per shot" --> PS["PS_06_Flipbook_Sprites_my: 13 emitters, muzzle to hit"]
  SHOT -- "per shot, reset" --> MF["NS_MuzzleFlash with the Smoke_Wisps ribbon"]
  SHOT -- "DamageEffectClass on a character" --> AS["UMyAttributeSet: PostGameplayEffectExecute, server"]
  SHOT -- "server: OnServerMouseCursorData" --> SEN["Mech Sentinel hit capsules"]
  AS -- "ShowDamageNumber_2, client reliable" --> PC["Attacker's AMyPlayerController or AMyPlayerController2"]
  PC -- "WriteToNiagaraDataChannel_WithContext" --> NDCD["NDC_DamageNumbers"]
  NDCD -- "spawns by itself" --> NSD["NS_DamageNumbers: number and label sprites"]
```

1. Each gun shot fires gameplay cues. Per `57d2288`, `GC_BurstActor_GunShoot` casts the cue target to `AMyCharPlayer` and finds the shot start socket on its skeletal mesh, and `GC_GunShootLooping` breaks the cue parameters and offsets the location before it writes one entry (`MuzzlePos`, `HitLocation`) to `NDC_GunShootHit`. Which cue writes the channel was read from asset names in the thread and is not confirmed in the editor.
2. `NDC_GunShootHit` is a GameplayBurst data channel. It spawns `PS_06_Flipbook_Sprites_my` once per shot, and the 13 emitters aim from the muzzle to the hit.
3. `NS_MuzzleFlash` is reset on every shot (Talal's description); its `Smoke_Wisps` emitter adds two smoke ribbons per shot.
4. On the server, the damage effect on a character goes through `UMyAttributeSet::PostGameplayEffectExecute`, which calls `ShowDamageNumber_2` on the attacker's controller. The client writes one entry to `NDC_DamageNumbers`, which spawns `NS_DamageNumbers` on its own.
5. Also on the server, `UGA_GunShoot::OnServerMouseCursorData` sweeps the shot against the Mech Sentinels' hit capsules, with a base damage read from `DamageEffectClass` (see [[#GA_GunShoot and the Mech Sentinels]]).

## Class structure

The beam and the gun are two `UMyGameplayAbility` classes whose graphs live in their Blueprints; the C++ adds the impacts, the server damage and the sentinel hits. Everything that shows on a screen goes through the player controller (impacts and damage numbers) or through gameplay cues and Niagara.

### Abilities, controllers and damage

```mermaid
classDiagram
  direction TB
  class UGameplayAbility {
    <<engine>>
  }
  class UMyGameplayAbility {
    +FGameplayTag InputTag
    +FGameplayTag AbilityTag
    +FGameplayTag CooldownTag
    +FScalableFloat Damage
    +OnServerMouseCursorData(TargetData)
  }
  class UGA_Beam {
    +TObjectPtr~UMaterialInterface~ HitPostProcessMaterial
    +float HitImpactDuration
    +float HitImpactMinInterval
    +float HitFOVOffset
    +TSubclassOf~UCameraShakeBase~ HitCameraShake
    +TObjectPtr~UMaterialInterface~ CastPostProcessMaterial
    +float CastImpactDuration
    +float CastImpactMinInterval
    +float CastFOVOffset
    +TSubclassOf~UCameraShakeBase~ CastCameraShake
    +bool bApplyDamageOnRelease
    +FScalableFloat HitDamage
    +FScalableFloat SplashDamage
    +FMySplashDamageSettings Splash
    +float BeamRange
    Splash and charge preview settings, see Beam Splash
    +PlayBeamHitImpact(HitCharacter)
    +PlayBeamHitImpactLocal(HitPC, bFromServer)
    +PlayBeamCastImpact(CasterCharacter)
    +PlayBeamCastImpactLocal(CasterPC, bFromServer)
    +ApplyBeamDamage(TargetData) bool
    +OnServerMouseCursorData(Data)
    +ActivateAbility(Handle, ActorInfo, ActivationInfo, TriggerEventData)
    +InputReleased(Handle, ActorInfo, ActivationInfo)
    +EndAbility(Handle, ActorInfo, ActivationInfo, bReplicate, bWasCancelled)
  }
  class UGA_GunShoot {
    +TSubclassOf~UGameplayEffect~ DamageEffectClass
    +bool bDamageSentinels
    +bool bSentinelDamageFromDamageEffect
    +FScalableFloat SentinelDamage
    +float SentinelShotRadius
    +float SentinelShotRange
    +int32 SentinelMaxTargets
    +float CannonballShotUnits
    +GetSentinelBaseDamage(Level) float
    +OnServerMouseCursorData(Data)
    -MyFunc(ImpactPoint, TargetActor)
    -GetShotDirection(ImpactPoint) FVector
  }
  class GA_BeamBP {
    <<Blueprint>>
    Charge and release cues, knockback
    Impact defaults M_PP_ImpactFrames, M_PP_CastFrames
    CS_BeamHit and CS_BeamCast
  }
  class GA_GunShootBP {
    <<Blueprint>>
    Shot cues, DamageEffectClass GE_GunShootDamage
  }
  class UAT_SendMouseCursorData {
    <<ability task>>
    +OnReplicatedDataSetSendMouseCursorDataDelegate
    +GetSendMouseCursorDataTaskInstance(OwningAbility)
    +Activate()
    -NotifyAbilityOnServer(TargetDataHandle)
  }
  class AMyPlayerController2 {
    +float LastHitImpactStartTime
    +float LastHitImpactSentTime
    +float LastCastImpactStartTime
    +float LastCastImpactSentTime
    +bool bUseNiagaraDamageNumbers
    -bool bHitImpactActive
    -TObjectPtr~UCameraComponent~ HitImpactCamera
    -TObjectPtr~UMaterialInstanceDynamic~ HitImpactMID
    -TArray HitImpactCustomDepthMeshes
    -TObjectPtr~UNiagaraDataChannelAsset~ DamageNumberDataChannel
    -FLinearColor NormalDamageColor
    -float DamageNumberSize
    +Client_PlayBeamImpact(BeamClass, bCaster)
    +StartHitImpact(Material, Duration, FOVOffset)
    +ShowDamageNumber(InDamage, TargetCharacter, bIsCrit, bIsBlocked)
    +ShowDamageNumber_2(InDamage, TargetCharacter, bIsCrit, bIsBlocked)
    +Client_ShowSentinelDamageNumbers(Numbers)
    -TickHitImpact(DeltaTime)
    -StopHitImpact()
    -WriteDamageNumber(Location, InDamage, bIsCrit, bIsBlocked, DebugSource)
  }
  class AMyPlayerController {
    +bool bUseNiagaraDamageNumbers
    -TObjectPtr~UNiagaraDataChannelAsset~ DamageNumberDataChannel
    +ShowDamageNumber(InDamage, TargetCharacter, bIsCrit, bIsBlocked)
    +ShowDamageNumber_2(InDamage, TargetCharacter, bIsCrit, bIsBlocked)
  }
  class UMyAttributeSet {
    +PostGameplayEffectExecute(Data)
  }
  class UMySplashDamageLibrary {
    <<function library>>
    see Beam Splash
  }
  UGameplayAbility <|-- UMyGameplayAbility
  UMyGameplayAbility <|-- UGA_Beam
  UMyGameplayAbility <|-- UGA_GunShoot
  UGA_Beam <|-- GA_BeamBP
  UGA_GunShoot <|-- GA_GunShootBP
  UAT_SendMouseCursorData ..> UMyGameplayAbility : OnServerMouseCursorData on the server
  UGA_Beam ..> AMyPlayerController2 : Client_PlayBeamImpact, StartHitImpact
  UGA_Beam ..> UMySplashDamageLibrary : ApplyBeamDamage
  UGA_GunShoot ..> UMyAttributeSet : DamageEffectClass on a character
  UMyAttributeSet ..> AMyPlayerController2 : ShowDamageNumber_2 to the attacker
  UMyAttributeSet ..> AMyPlayerController : ShowDamageNumber_2 in the Aura game
```

### Cues, Niagara and materials

```mermaid
classDiagram
  direction LR
  class GC_BeamChargingLooping {
    <<Gameplay Cue>>
    Looping while charging
  }
  class NS_beamChargeFx {
    <<Niagara>>
    Talal's Orb and Inner_Fuzzball
    Four v8 charge emitters, local space
  }
  class GC_Beam {
    <<Gameplay Cue>>
    On release
  }
  class NS_ElectricBeamMy {
    <<Niagara>>
    Beam Start and Beam End
    v8 burst, User.BeamWidth 4
  }
  class NS_Claude_Beam {
    <<Niagara>>
    Reference build v1 to v8
  }
  class M_Claude_Erode {
    <<Material>>
    Erode instances and T_Claude textures
  }
  class M_PP_ImpactFrames {
    <<Post process material>>
    Hit, black and white, 0.8 s
  }
  class M_PP_CastFrames {
    <<Post process material>>
    Caster, blue palette, 0.9 s
  }
  class CS_BeamHit {
    <<Camera shake>>
  }
  class CS_BeamCast {
    <<Camera shake>>
  }
  class GC_BurstActor_GunShoot {
    <<Gameplay Cue>>
    Shot start socket on AMyCharPlayer
  }
  class GC_GunShootLooping {
    <<Gameplay Cue>>
    Hit offset, writes the entry
  }
  class NDC_GunShootHit {
    <<Data channel>>
    GameplayBurst, MuzzlePos and HitLocation
  }
  class PS_06_Flipbook_Sprites_my {
    <<Niagara>>
    13 emitters, one shot each
  }
  class NS_MuzzleFlash {
    <<Niagara>>
    Smoke_Wisps ribbon
    M_SmokeRibbon_Wisp
  }
  class NDC_DamageNumbers {
    <<Data channel>>
    Six named values
  }
  class NS_DamageNumbers {
    <<Niagara>>
    M_DamageNumber and M_DamageLabel
  }
  class AMyPlayerController2 {
    the controller above
  }
  class GA_BeamBP {
    <<Blueprint>>
    the beam Blueprint above
  }
  class GA_GunShootBP {
    <<Blueprint>>
    the gun Blueprint above
  }
  GA_BeamBP ..> GC_BeamChargingLooping : charge cue
  GA_BeamBP ..> GC_Beam : release cue
  GA_BeamBP ..> CS_BeamHit : HitCameraShake
  GA_BeamBP ..> CS_BeamCast : CastCameraShake
  GA_GunShootBP ..> GC_BurstActor_GunShoot : shot cue
  GA_GunShootBP ..> GC_GunShootLooping : shot cue
  GA_GunShootBP ..> NS_MuzzleFlash : reset per shot
  GC_BeamChargingLooping ..> NS_beamChargeFx : spawns
  GC_Beam ..> NS_ElectricBeamMy : spawns
  NS_Claude_Beam ..> NS_beamChargeFx : v8 charge part copied
  NS_Claude_Beam ..> NS_ElectricBeamMy : v8 burst copied
  NS_Claude_Beam ..> M_Claude_Erode : texture erosion
  AMyPlayerController2 ..> M_PP_ImpactFrames : dynamic instance on the camera
  AMyPlayerController2 ..> M_PP_CastFrames : dynamic instance on the camera
  AMyPlayerController2 ..> NDC_DamageNumbers : WriteDamageNumber
  NDC_DamageNumbers ..> NS_DamageNumbers : spawns by itself
  GC_GunShootLooping ..> NDC_GunShootHit : one entry per shot
  NDC_GunShootHit ..> PS_06_Flipbook_Sprites_my : spawns per shot
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `UMyGameplayAbility` | `UGameplayAbility` | `AbilitySystem/Abilities/MyGameplayAbility.h` | The project's ability base: input, ability and cooldown tags, `Damage`, and the empty virtual `OnServerMouseCursorData` that the two abilities override. |
| `UGA_Beam` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_Beam.h` | The old montage based activation at the end of `GA_Beam.cpp` is commented out and the Blueprint graph runs the beam. The C++ adds the two impact functions with their settings and, since PR #18, `ApplyBeamDamage` on release; its `ActivateAbility`, `InputReleased` and `EndAbility` only time the charge and show the charge preview ([[Redo3 Beam Splash]]). |
| `GA_BeamBP` | `UGA_Beam` | `/Game/Level/GAS/GameplayAbilities/GA_Beam/` | The beam's graph: charge and release cues, knockback, the impact defaults. |
| `UGA_GunShoot` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_GunShoot.h` | `MyFunc` applies `DamageEffectClass`; the server sweeps shots against Mech Sentinels with a base damage read from the same effect (`9cbedcf`). |
| `GA_GunShootBP` | `UGA_GunShoot` | `/Game/Level/GAS/GameplayAbilities/GA_GunShoot/` | The gun's graph and cues, resaved in `57d2288`. |
| `UAT_SendMouseCursorData` | `UAbilityTask` | `AbilitySystem/AbilityTasks/AT_SendMouseCursorData.h` | Sends the crosshair hit as target data; on the server `NotifyAbilityOnServer` calls the ability's `OnServerMouseCursorData`. |
| `AMyPlayerController2` | `APlayerController` | `PlayerInput/MyPlayerController2.h` | The mech game's controller: `StartHitImpact`, `TickHitImpact` and `StopHitImpact` for the impact frames, the impact gate times, and the Niagara damage numbers with `WriteDamageNumber`. `ShowDamageNumber` is the old widget path, used when `bUseNiagaraDamageNumbers` is off. |
| `AMyPlayerController` | `APlayerController` | `PlayerInput/MyPlayerController.h` | The Aura game's controller, with its own `ShowDamageNumber_2` and widget fallback. |
| `UMyAttributeSet` | `UAttributeSet` | `AbilitySystem/MyAttributeSet.h` | `PostGameplayEffectExecute` casts the attacker's controller to either controller and calls `ShowDamageNumber_2`, or `ShowDamageNumber` when the Niagara numbers are off. |
| `GC_BeamChargingLooping`, `GC_Beam` | Gameplay Cue notifies | `/Game/Level/GAS/GameplayCues/` | Spawn `NS_beamChargeFx` while charging and `NS_ElectricBeamMy` on release. |
| `NS_beamChargeFx`, `NS_ElectricBeamMy` | Niagara systems | `/Game/2dFxVfxAppreientice/VFX/BeamCharging/NS_BeamCharge/` and `GA_Beam/Niagara/` | The charge and the beam itself, each with parts copied from the v8 reference. |
| `NS_Claude_Beam` | Niagara system | `GA_Beam/Niagara/NS_BeamClaude/` | The reference beam rebuilt v1 to v8; its parts went into the two real systems. |
| `M_PP_ImpactFrames`, `M_PP_CastFrames` | post process materials | `/Game/Level/GAS/GameplayAbilities/GA_Beam/` | One Custom node each, HLSL kept in `Docs/Materials/`. |
| `CS_BeamHit`, `CS_BeamCast` | camera shakes | `/Game/Level/GAS/GameplayAbilities/GA_Beam/` | Perlin noise shakes for the hit and the caster. |
| `GC_BurstActor_GunShoot`, `GC_GunShootLooping` | Gameplay Cue notifies | `/Game/Level/GAS/GameplayCues/` | The muzzle socket and the hit offset before the data channel write. |
| `NDC_GunShootHit`, `PS_06_Flipbook_Sprites_my` | data channel, Niagara system | `/Game/Assets/Effects/AppreiticeFx/GunShootHit/` | One gun shot effect per written entry. |
| `NS_MuzzleFlash` | Niagara system | `/Game/NiagaraExamples/FX_Weapons/MuzzleFlashes/` | Reset per shot; `Smoke_Wisps` adds the smoke ribbons. |
| `NDC_DamageNumbers`, `NS_DamageNumbers` | data channel, Niagara system | `/Game/Level/UI/FloatingText/NiagaraDamageNumbers/` | Damage numbers with digit and label sprites, no actor in the level. |

Static functions such as `GetSendMouseCursorDataTaskInstance` are not marked as static in the diagrams. The impact gate helpers `ImpactGate` and `ServerImpactGateSlack` are file-level in an unnamed namespace in `GA_Beam.cpp`. Which gun cue writes `NDC_GunShootHit` is known from the commit message only.

## Beam charge and release cues

The cue split was built on 2026-10-21 and 10-22 in the "Beam and gunshot Niagara effects" thread and committed in `450006c` on 2026-11-15.

| Asset | Path | Role |
|---|---|---|
| `GC_BeamChargingLooping` | `/Game/Level/GAS/GameplayCues/` | Looping cue while charging; spawns `NS_beamChargeFx` with `GetActorRotation` wired in |
| `NS_beamChargeFx` | `/Game/2dFxVfxAppreientice/VFX/BeamCharging/NS_BeamCharge/` | Talal's charge system (from `9c04634`) plus the four v8 charge emitters, local space |
| `GC_Beam` | `/Game/Level/GAS/GameplayCues/` | Release cue; spawns `NS_ElectricBeamMy` |
| `NS_ElectricBeamMy` | `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/` | The release burst: Talal's emitters plus the v8 burst emitters |
| `M_ElectricRibbon_AddMy` | `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/` | Ribbon material, only resaved in `450006c` |

What the cue work changed, per the thread:

- **Parameters.** `NS_ElectricBeamMy` reads `Beam Start` (component relative) and `Beam End` (absolute). `GlobalScale` was added as `User.GlobalScale` but is unused.
- **v8 burst.** The v8 burst emitters replace the earlier v7 copies and keep Talal's `SecondarySpawnTime`, the `Age 1.5` start, and `Sparkles` and `Muzzle` switched off.
- **Length.** The beam front used to grow at 40 m/s and was cut 0.6 s after the blast, so it stopped at about 29 m. Growth now scales with the beam length and reaches `Beam End` within 0.1 s. `BlackElectricBeam`, `BlackElectricBeam001`, `WhiteElectricBeam` and `BlueElectricBeam` repeat their texture every 10 m (Tiling Length under UV0).
- **Width.** `User.BeamWidth` (default 1) in `NS_ElectricBeamMy` (10 emitters), `NS_beamChargeFx` (4) and `NS_Claude_Beam` (12) scales ribbon widths, sprite sizes, light radii and offsets from the axis. In a later pass at width 4 (compared with the reference video), the bead and noise tiling is x4, bolts and wisps scale with the beam, and the flash, white-out and light grow by sqrt(4). The Mech FX Reels page shows `GC_Beam` at `BeamWidth` 4 with `BlueElectricBeam` off.
- **Reverted at Talal's request.** On 2026-10-17 the thread added `User.SecondarySize` and `User.SecondaryColor` to `NS_ElectricBeamMy`; Talal asked for them to be reverted, and both variables and their 18 modules were taken out again.

The cues were rendered with a 2 s charge and a target 20 m ahead (`BeamCues_v8.mp4`).

![[redo3_beam_v8_compare.jpg]]
*NS_Claude_Beam v8 against the reference video at eight moments (`beam_v8_compare.png`)*

## The NS_Claude_Beam reference build

`NS_Claude_Beam` (`/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/NS_BeamClaude/`) is where the thread rebuilt the reference beam, version by version, before its parts went into the real cues.

- **v1 to v6 (2026-10-13 to 10-15).** Early builds compared with the video (`beam_preview.jpg`, `beam_v2_preview.jpg`, `beam_v3_preview.jpg`, `beam_v5_first_compare.png`, `beam_v6_compare.png`, `beam_start_end_test.jpg`). Their assets reached the repo in Talal's `808d60c` (2026-10-16): `NS_Claude_Beam`, `NS_Claude_Beam2`, `NS_Claude_BeamBackyp`, the materials `M_Claude_BeamRibbon`, `M_Claude_Glow`, `M_Claude_Ring`, `M_Claude_Wisp` and the instances `MI_Claude_AimLine`, `BeamCore`, `BeamCoreHot`, `BeamGlow`, `BeamHaze`, `BeamWisp`, `Bolt`, `GlowHot`, `GlowSoft`, `GlowTrail`, `RingLine`, `WispLine`, `WispSoft`.
- **2026-10-18.** `3f71d59` committed the current `NS_Claude_Beam` and `NS_ElectricBeamMy`.
- **v8 (2026-10-21).** The beam dissipates through texture erosion instead of 420 bead sprites. `M_Claude_Erode` removes the dim glow first, then the strands, then the brightest beads; the solid rod breaks into beaded strands, then sparse beads, then is gone. Its instances `MI_Claude_BeamErode`, `MI_Claude_BoltErode` and `MI_Claude_ThreadErode` use the generated textures `T_Claude_BeamMask` / `T_Claude_BeamErode`, `T_Claude_BoltMask` / `T_Claude_BoltErode` and `T_Claude_ThreadMask` / `T_Claude_ThreadErode` (in `NS_BeamClaude/Textures/`). The charge part then went into `NS_beamChargeFx` and the burst into `NS_ElectricBeamMy`.

The same folder also holds the mech death and respawn effects (`NS_Claude_Disintegrate`, `NS_Claude_RespawnFX`, `M_Claude_Disintegrate`, `M_Claude_DisCube`, `M_Claude_GlassCube`, the `M_RS_*` materials); those are on [[Redo3 Mech Character]].

Three of Talal's own emitters in `NS_ElectricBeamMy` were flagged as the biggest differences from the reference and left for Talal to decide: `Spikes` and `Flash` (black ink spikes), `BlackElectricBeam` / `BlackElectricBeam001` (black zigzag) and `Muzzle` (off). The reference's rainbow fan and band at the blast were not built.

## Beam hit and cast impacts

Built on 2026-10-10 and 10-11 by the "Beam hit impact effect" thread, from Talal's notes [[BeamImpactOnPlayer]], [[add the postprocess]] and [[PP , CamShake for Beam Casting player]] and the reference panels in [[GettingHitPlayerFrames]] and [[CastingPlayerFrames]]. As Talal asked, there is no text, no camera-angle change and no "guard break" panel.

### UGA_Beam functions

`UGA_Beam` (`Source/Aura/Public/AbilitySystem/Abilities/GA_Beam.h`) is a `UMyGameplayAbility` whose own activation code is commented out; the ability logic lives in `GA_BeamBP`. The C++ only adds the impacts.

| Function | Where it runs | What it does |
|---|---|---|
| `PlayBeamHitImpact(ACharacter* HitCharacter)` | Server or the hit player's machine (`BlueprintCallable`, category `Beam\|HitImpact`) | Local controller: plays it now. Remote, on the server: throttles, then `Client_PlayBeamImpact(GetClass(), false)`. A controller that is not `AMyPlayerController2` only gets `ClientStartCameraShake(HitCameraShake)` |
| `PlayBeamHitImpactLocal(HitPC, bFromServer)` | The hit player's machine | Client gate, then `StartHitImpact(HitPostProcessMaterial, HitImpactDuration, HitFOVOffset)` and `HitCameraShake` |
| `PlayBeamCastImpact(ACharacter* CasterCharacter)` | Server or the caster's machine (`Beam\|CastImpact`) | The same for the caster; returns if the caster's controller is not an `AMyPlayerController2` |
| `PlayBeamCastImpactLocal(CasterPC, bFromServer)` | The caster's machine | Client gate, then `StartHitImpact(CastPostProcessMaterial, CastImpactDuration, CastFOVOffset)` and `CastCameraShake` |

```mermaid
sequenceDiagram
  participant S as Server GA_Beam
  participant PC as Hit player AMyPlayerController2
  participant CDO as UGA_Beam class default
  S->>S: PlayBeamHitImpact, the hit player is remote
  S->>S: skip if LastHitImpactSentTime is less than 1.5 s ago
  S->>PC: Client_PlayBeamImpact BeamClass, bCaster false
  PC->>CDO: PlayBeamHitImpactLocal with bFromServer true
  CDO->>CDO: client gate 1.5 s minus 0.25 s slack
  CDO->>PC: StartHitImpact M_PP_ImpactFrames, 0.8 s, FOV plus 12
  CDO->>PC: StartCameraShake CS_BeamHit
```

### Settings on GA_Beam

| Property | Default | Notes |
|---|---|---|
| `HitPostProcessMaterial` | none in C++ (`M_PP_ImpactFrames` set on `GA_BeamBP`) | Gets `ImpactTime` and `Duration` |
| `HitImpactDuration` | 0.8 s (min 0.05) | Length of the frames and of the FOV ease |
| `HitImpactMinInterval` | 1.5 s | A beam that keeps hitting starts a new impact no sooner than this (and never sooner than the duration) |
| `HitFOVOffset` | +12 degrees | Added at impact, eases back; 0 turns it off |
| `HitCameraShake`, `HitCameraShakeScale` | none (`CS_BeamHit` on `GA_BeamBP`), 1 | |
| `CastPostProcessMaterial` | none (`M_PP_CastFrames` on `GA_BeamBP`) | |
| `CastImpactDuration` | 0.9 s (min 0.05) | |
| `CastImpactMinInterval` | 1.5 s | |
| `CastFOVOffset` | -8 degrees | Negative zooms in |
| `CastCameraShake`, `CastCameraShakeScale` | none (`CS_BeamCast` on `GA_BeamBP`), 1 | |

The `GA_BeamBP` values were set by the thread under `Beam|HitImpact` and `Beam|CastImpact` once the C++ compiled on 2026-10-11, and saved in Talal's `808d60c`.

### Throttling and the client gate

A continuous beam calls the impact every frame, so there are two gates:

- **Server.** Before sending the reliable RPC it checks `LastHitImpactSentTime` / `LastCastImpactSentTime` on the target's `AMyPlayerController2` against `Max(MinInterval, Duration)`, so at most one RPC per 1.5 s per player.
- **Client.** `...Local` checks `LastHitImpactStartTime` / `LastCastImpactStartTime` against `ImpactGate(MinInterval, Duration, bFromServer)`: `Max(MinInterval, Duration)`, or that minus `ServerImpactGateSlack` (0.25 s) for an impact the server sent. Without the slack, network jitter and frame rounding dropped some server impacts and left a double gap (`7b77a84`). The shorter window still drops the server's copy of an impact this machine already played itself, which arrives about one round trip later.

All four times start at -1000, so the first impact always plays.

### StartHitImpact in AMyPlayerController2

`StartHitImpact(Material, Duration, FOVOffset)` (`Source/Aura/Private/PlayerInput/MyPlayerController2.cpp`):

1. Finds the pawn's `UCameraComponent`; no camera, no effect.
2. Reads Options > Accessibility from `UMyGameUserSettings`: Screen Flashes off drops the material, Screen Shake off drops the FOV kick (see [[Redo3 Menus and Settings]]). If both are gone it returns.
3. Stops a running impact first (`bHitImpactActive`), so a hit impact and a cast impact on the same player replace each other.
4. Creates `HitImpactMID` from the material, sets `ImpactTime` = world time and `Duration`, and adds it to the camera's `PostProcessSettings` as a blendable with weight 1.
5. Turns on custom depth for every visible body mesh of every `ACharacter` in the world (skeletal meshes, and static meshes that are not spline meshes, so no health-bar widgets and no beam spline mesh), skipping meshes that already render custom depth, and remembers them in `HitImpactCustomDepthMeshes`.

`TickHitImpact` runs every controller tick. Elapsed time is world time minus `HitImpactStartWorldTime`, the same clock as the material's `Time` node, so a pause freezes both. The FOV offset is `FOVOffset x (1 - Elapsed / Duration)^2`; the previous frame's offset is removed before the new one is added, so other FOV changes (such as the Options FOV) are kept. `StopHitImpact` restores the FOV, removes the blendable and turns custom depth back off.

### M_PP_ImpactFrames and M_PP_CastFrames

Both are post process materials in `/Game/Level/GAS/GameplayAbilities/GA_Beam/` (Scene Color After Tonemapping), authored through the Unreal MCP server. Each is one Custom node whose HLSL is kept in the repo: `Docs/Materials/PP_ImpactFrames.hlsl` and `Docs/Materials/PP_CastFrames.hlsl`. Inputs: `Time`, `ImpactTime`, `Duration`, `Center` (where the lines rush out from), `LineCount`, `InkThreshold`, the scene textures PostProcessInput0, SceneDepth and CustomDepth, and `PreviewT` (-1 in game; 0 to 1 freezes the sequence for editor previews). The cast material adds `BandAngle` and the three inks `Navy`, `Blue` and `Pale`.

`t = (Time - ImpactTime) / Duration`; outside 0 to 1 the scene passes through.

| t | M_PP_ImpactFrames (hit, black and white, 0.8 s) | M_PP_CastFrames (caster, blue palette, 0.9 s) |
|---|---|---|
| 0.00 to 0.12 / 0.20 | Zoom blur towards `Center` on the normal scene | Navy page with bright blue diagonal bands; characters navy with white highlights and rim |
| to 0.37 / 0.40 | White page, black speed lines and ink frame; characters white with a black outline | Mid blue page hatched with fine white diagonals |
| to 0.60 | Inverted: black page, dense thin white lines | Inverted: characters white with navy ink, bands behind black radial wedges |
| to 0.78 / 0.80 | White page, sparse thin lines, characters as ink outlines | Blue page with dense navy radial lines; characters navy with a white rim |
| to 1.00 | White flash fading back to the scene | Pale page with thin radial lines, characters as a hatched ink sketch, fading back |

Details that matter when editing them:

- Characters are found through custom depth (a custom depth value that is the nearest thing on screen), which is why `StartHitImpact` turns it on. Ink detail inside characters comes from luminance edges plus depth creases.
- Each panel is redrawn at about 12 drawings a second, with a fresh drawing at every cut (the "boil").
- The ink frame is a superellipse in viewport UV so it reaches all four edges; lines are anti-aliased analytically.
- `PostProcessOutput_ViewportSize` is guarded with `#if POST_PROCESS_MATERIAL`: the material is also compiled for debug view shaders, which have no `PostProcessOutput`, and the first version failed there even though the editor reported it fine (fixed in `eca7bb6`).

The editor viewport capture skips post process, so the phases were rendered headlessly in a separate offscreen editor with a stand-in mech, using `Docs/Materials/render_impact_frames.py`. The results are `Docs/Materials/Previews/ImpactFrames_hit_phases.png` and `ImpactFrames_cast_phases.png`.

![[redo3_final_hit.jpg]]
*Hit player's impact frames, every phase (`final_hit.png`)*

![[redo3_final_cast.jpg]]
*Caster's blue impact frames, every phase (`final_cast.png`)*

### Camera shakes

`CS_BeamHit` (a 0.5 s hard jolt with roll and pitch) and `CS_BeamCast` (a 0.4 s forward and back recoil), both Perlin noise shakes in `/Game/Level/GAS/GameplayAbilities/GA_Beam/`, made by the thread on 2026-10-11 and committed in `808d60c`. Options > Accessibility > Screen Shake turns the camera shake modifier off for every shake (`TickScreenShakeSetting`).

## Beam damage on release

Talal's ask on 2026-11-24: "upgrade beam ability to deal damage to all enemies (specially the sentinel swarm) besides the one being hit in a certain radius". It shipped as PR #18 (`d416ce8`, `c952bb1`, `58c99c0`, merged 2026-11-25 00:14 as `930c54f`), all in C++, so `GA_BeamBP` needed no edit. The full design, the charge-scaled radius and the splash effect are on [[Redo3 Beam Splash]]; what matters for this page:

- **Where it joins the beam.** `AT_SendMouseCursorData` hands the release's crosshair hit to `UGA_Beam::OnServerMouseCursorData` on the server, which calls `ApplyBeamDamage` when `bApplyDamageOnRelease` is on (default true). The knockback, cues and impacts in the graph are unchanged.
- **What it damages.** The first enemy along the server's beam line, a Mech Sentinel swept with `BeamSentinelRadius` (40 cm) or the character the client reported, up to `BeamRange` (20000 cm), takes `HitDamage` (150); every other enemy within the splash radius (`Splash.Radius`, 600 cm; since PR #24 scaled by how long the beam was held, from 10% for a tap to the whole of it after 2.5 s) takes `SplashDamage` (75) through `UMySplashDamageLibrary`. The damage lands on the next tick, outside the Mass phases. The crosshair shot segment the gun used moved into `UMechSentinelCombatLibrary::GetAimShotSegment` so the beam and the gun share it.
- **Server hit check.** `c952bb1` made the lag slack follow how fast the hit point moves (an airship hull or a character on a moving base), checked skeletal meshes whose bones the server does not refresh (the Burrower's curving body) against their bounds sphere, and stopped hits through walls (`IsAimPathClear`); it also let other pawns block the server's wall trace. `58c99c0` reverted that last part, because a moving airship's server hull blocked honest shots from its deck, kept the bounds sphere fallback for characters only, and replaced the deprecated `GetMovementBase` with `GetMovementBaseObject`.
- **Its look.** The splash has its own cue, `GameplayCue.BeamSplash` (`GC_BeamSplash` with `NS_BeamSplashArc`, a copy of `NS_ElectricBeam`, and the `M_BeamSplashZone` sphere), added in PR #24 and fixed in PR #25. It does not touch `GC_Beam`, `GC_BeamChargingLooping` or the impact frames. On the shooter's screen the cast impact frames cover the start of the zone sphere.
- **Damage numbers.** The beam's damage takes the same code paths as the gun's: character hits go through `UMyAttributeSet::PostGameplayEffectExecute` with the caster's ASC in the effect context, sentinel hits through `ApplyGameplayEffectSpecToSentinel`, which feeds the sentinel numbers of PR #9 ([[#Niagara damage numbers]]). No thread reports checking the beam's numbers on screen.

## Gun shot FX

### Per-shot impact through NDC_GunShootHit

The thread first rebuilt the reference gunshot as `NS_Claude_GunShot` (13 emitters, first capture `gun_impact.jpg` on 2026-10-13), then moved the emitters into `/Game/Level/Niagara/NS_GunShoot`. Talal then named the real target, `PS_06_Flipbook_Sprites_my` in `/Game/Assets/Effects/AppreiticeFx/GunShootHit/`, and the emitters were moved again. The editor ran out of memory at 14.6 GB during that, and the build was redone in four smaller batches. Talal confirmed "the effect is fired and seen in gameplay". The state was committed in `2ffcb38` on 2026-10-18.

- `NDC_GunShootHit` is a GameplayBurst Niagara Data Channel. One written entry spawns `PS_06_Flipbook_Sprites_my` with `MuzzlePos` and `HitLocation`.
- The 13 emitters (muzzle, a tracer at 7500 cm/s, impact flash, core, shards, smoke, sparks, embers) aim from the muzzle to the hit, and the impact waits until the tracer arrives.
- "Override spawn group to data channel index" on `System.NDCRead` gives each particle its own shot, so several shots in one frame do not share data.
- The channel's bounds padding went from 250 to 10000.
- A small System Update module after `Read_NDC_GunShootHit` sets `System.CG_DIR` and `System.CG_RT`, which a leftover hidden expression needs.
- Talal's own flipbook emitters in the system still read only the first shot each frame.

### The cues: muzzle socket and hit offset

`57d2288` (2026-11-15 batch) changed the two gun cues and resaved `GA_GunShootBP` (same nodes, pin links changed):

- `GC_BurstActor_GunShoot` casts the cue target to `AMyCharPlayer`, finds the shot start socket on its skeletal mesh, and lost its `PrintString` debug.
- `GC_GunShootLooping` breaks the gameplay cue parameters and offsets the actor location before it writes the `NDC_GunShootHit` entry that `PS_06_Flipbook_Sprites_my` reads.

The beam thread had noted the opposite reading (that `GC_BurstActor_GunShoot`, on tag `GameplayCue.GunShootLooping`, writes the channel) but only from asset names; the commit message above is the later and more specific source.

### Muzzle smoke

Talal asked on 2026-10-04 for a wispy smoke ribbon on `/Game/NiagaraExamples/FX_Weapons/MuzzleFlashes/NS_MuzzleFlash`, which "gets reset everytime the player shoots", with a backup first. The "Wispy smoke ribbon on muzzle flash" thread made `NS_MuzzleFlash_Backup` and added:

- **`Smoke_Wisps`**, a ribbon emitter in `NS_MuzzleFlash`: two ribbons per shot that shoot forward, slow down quickly, then drift upward while curl noise bends them into wisps. They widen and fade with age, their edges break up, and each is gone after about 0.5 to 1 s. Tuning: curl noise strength and frequency under Particle Update, width and alpha in its last Set Parameters module.
- **`M_SmokeRibbon_Wisp`** in the same Materials folder: translucent grey with scrolling noise; `OpacityScale` and `NoiseAmount` set strength and breakup.

The first build was lost when the editor crashed (a GPU readback during the session's own Niagara preview screenshot, while Talal's PIE was shutting down). The session had scripted the build, so it rebuilt and saved everything after the restart, wider and with broader curls but without a visual check. Taking no viewport or Niagara preview screenshots became a rule for every thread sharing the editor. `e7a2588` committed it, together with `NS_GunWispySmoke` (not mentioned by the thread) and a tweak to `PS_Fire_Explosion_Niagara`.

Because the system resets on every shot, fire rates faster than about 0.7 s cut the previous shot's smoke short. A separate fire-and-forget smoke system per shot was offered, not built.

### GA_GunShoot and the Mech Sentinels

Sentinels are Mass entities with no engine collision, so the crosshair trace passes through them. Since PR #6 (2026-11-16), `UGA_GunShoot::OnServerMouseCursorData` damages them on the server by sweeping each shot against their hit capsules, stopping at the first wall it traces itself. Settings on `UGA_GunShoot`: `bDamageSentinels` (true), `SentinelDamage` (40), `SentinelDamageEffect` (empty: the swarm rules' default), `SentinelShotRadius` (15 cm), `SentinelShotRange` (20000 cm), `SentinelMaxTargets` (1; 0 pierces). The full path is on [[MechSentinel Combat and GAS]]. The visual effects above are unchanged by it.

**Base damage from DamageEffectClass (`9cbedcf`, PR #10, 2026-11-22).** On 2026-11-22 Talal asked why `GE_GunShootDamage` did not change the damage on sentinels: their hits used `SentinelDamage` (40) and never read `DamageEffectClass`, so Talal's local value of 1000 still showed 32. With `bSentinelDamageFromDamageEffect` (new, default true) the base damage is `GetSentinelBaseDamage(Level)` (Blueprint pure): the sum of `DamageEffectClass`'s additive modifiers on `MyAttributeSet.IncomingDamage` at the ability level, with `SetDamageByCaller` set to 1 as in `MyFunc`, passed to the sentinel damage effect as SetByCaller. The shooter's `AttackDamage` and the sentinel's armor and shield still apply (`ExecCalc_SentinelDamage`), so 1000 lands as about 806. `SentinelDamage` stays as the fallback when the flag is off or the damage cannot be read (no class, an execution calculation, a magnitude that needs the target). `log LogGunShoot Verbose` prints the base damage and its source per shot. `GE_GunShootDamage` is still 1 in git (Talal's 1000 is a local change), so the committed gun does about 1 damage. More on [[Redo3 Mech Sentinel Updates]].

### Other GA_GunShoot changes

Changes since PR #8 that belong to other pages, one line each:

- `fedfc4e` (PR #16, 2026-11-23): `MyFunc` damages any GAS actor whose ASC has `UMyAttributeSet` (was `AMyCharBase` only), so the gun damages airships ([[Redo3 Mech Character#Non-character pilots]]).
- `d416ce8` (PR #18, 2026-11-24): the crosshair shot segment moved to `UMechSentinelCombatLibrary::GetAimShotSegment`, shared with the beam ([[#Beam damage on release]]).
- `d670ae1` (PR #19, 2026-11-25): cannonballs take `CannonballShotUnits` (1) per hit, a hull hit over the forward deck passes to the turret behind it (`GetShotDirection`, `FindTurretBehindHullHit`), and nothing riding the shooter's own ship is damaged ([[Redo3 Airship Turrets and Crew]]).
- `1853bc6` (PR #20, 2026-11-25): in a match, no damage to teammates, their ship or its turrets unless friendly fire is on (`UMyTeamLibrary::IsFriendlyFireBlocked`), and a team ship or turret takes a fixed `ShipDamageGunHit` (5) per hit instead of the effect's value ([[Redo3 Matches and Lobby]]).

## Niagara damage numbers

Built on 2026-10-05 by the "Niagara damage numbers" thread, from Talal's to-do [[05-10-2026]] ("Damage numbers with NS data channel"). Committed in `e7a2588`.

### Server: MyAttributeSet

`UMyAttributeSet::PostGameplayEffectExecute` handles `IncomingDamage` on the server. When the damage is above 0 and the source is not the target, it looks at `Props.SourceController`:

- `AMyPlayerController` (the Aura game) or `AMyPlayerController2` (the mech game; added because Talal's first listen-server test with `GA_GunShoot` showed nothing).
- With `bUseNiagaraDamageNumbers` (default true) it calls `ShowDamageNumber_2(Damage, TargetCharacter, bIsCrit, bIsBlocked)`; otherwise the old widget `ShowDamageNumber`. The widget call was replaced rather than kept next to the Niagara call, so numbers never show twice.

### Client: writing the data channel

`ShowDamageNumber_2` is a Client Reliable RPC on both controllers, so the number appears only on the attacker's screen.

1. Location: the target's capsule top plus `DamageNumberHeightOffset` (20).
2. Colour: `BlockedDamageColor` (0.3, 0.6, 1), else `CritDamageColor` (1, 0.25, 0.05), else `NormalDamageColor` (white). Its alpha carries the size: `DamageNumberSize` (1), times `CritDamageScale` (1.5) on a crit.
3. UE 5.8 GameplayBurst channels reject the legacy SearchParams write, so it gets an access context with `UNiagaraDataChannelLibrary::GetUsableAccessContextFromNDC`, sets `Location` with `bOverrideLocation`, and writes with `WriteToNiagaraDataChannel_WithContext`.
4. It writes six values by name, which must match `NDC_DamageNumbers`: `Location`, `DamageAmount` (rounded float), `IsCritical`, `IsBlocked`, `Distance` (local camera to the number) and `Color`.

`NDC_DamageNumbers` is loaded in both controllers' constructors with `ConstructorHelpers` from `/Game/Level/UI/FloatingText/NiagaraDamageNumbers/NDC_DamageNumbers`. On `AMyPlayerController2`, Options > Gameplay > Show Damage Numbers can turn both damage number paths off (added later by the menu work).

Since PR #9 (`72e821e`, 2026-11-22) the body of `ShowDamageNumber_2` lives in a helper, `WriteDamageNumber`, which hits on Mech Sentinels use too: the server batches them once per frame into the unreliable `Client_ShowSentinelDamageNumbers`, and a shielded sentinel shows as blocked. That path is on [[Redo3 Mech Sentinel Updates]].

### NS_DamageNumbers

The data channel spawns `NS_DamageNumbers` by itself; nothing is placed in the level. Both were copied from the footsteps data channel example, because the editor tools could not build a data channel reader from scratch; the `ReadFromNDC` scratch module in Particle Spawn reads the six values.

- `M_DamageNumber` draws the number with a custom HLSL digit lookup into `T_DamageDigits` (up to 6 digits).
- `M_DamageLabel` draws a `CRITICAL!` or `BLOCKED` label from `T_DamageLabels` above it; a hit that is both shows `BLOCKED`.
- Sprites rise, slow down, pop in and fade over 1 s, drawn on top of everything.
- Both sprites scale with `Distance / DistanceScaleReference` (1000), clamped between `DistanceScaleMin` 0.5 and `DistanceScaleMax` 6, so far numbers grow ("the further they are the bigger they get").

What it took: Talal renamed the channel variables and fixed the reader by hand; `DamageAmount` went from Vector to Float; an IDE or another thread had reverted `MyPlayerController2.h` and that was undone; adding a parameter to an existing Set Parameters module hit an engine assert and crashed the editor, so a separate module was added instead; and the last fix switched off a leftover footsteps position offset in Initialize Particle that produced NaN positions. `NDC_DamageNumbers_Backup` and `NS_DamageNumbers_Backup` (taken before Talal's reader fix) are committed too.

| Setting (on both controllers, category `DamageNumbers`) | Default |
|---|---|
| `bUseNiagaraDamageNumbers` | true |
| `DamageNumberDataChannel` | `NDC_DamageNumbers` |
| `NormalDamageColor` / `CritDamageColor` / `BlockedDamageColor` | (1, 1, 1) / (1, 0.25, 0.05) / (0.3, 0.6, 1) |
| `DamageNumberSize` | 1 |
| `CritDamageScale` | 1.5 |
| `DamageNumberHeightOffset` | 20 |

## VFX showreel

On 2026-11-29 Talal asked for a "game dev / tech art / realtime vfx showreel" for real-time job applications, made from four of Talal's clips in `/home/talal/VidsForTechArtShowreel`. The "Build real-time VFX showreel" thread cut it with ffmpeg in a remote session on Talal's PC; no game code or asset changed. Each section has a numbered caption bar naming the technique and a "Real-time - Unreal Engine 5" tag.

| Version | Length | What it shows |
|---|---|---|
| v1 | 70 s | Title card, Charged beam ability with a 0.25x replay of the impact frames, Replicated ability FX (listen server and client side by side), Sentinel swarm combat, Death and respawn, Airship to sky islands, Procedural hex archipelago, Hex ice look, Gameplay framework built solo, end card |
| v2 | 49 s | A tighter cut that adds the cube-kick death ("Death: Disintegrate", HUD removed) and respawn v10 ("Cube respawn") from the Mech FX Reels page; the HLSL ink panels of the impact frames get their own caption, and the splash caption was corrected to arcs that fan out to each enemy, not a chain |
| v3 | 45 s | v2 without the respawn shot, at Talal's request (kept as the 45 s short cut) |
| v4 | 2 min 44 s | About 30 s of highlights, then Talal's own gameplay recording from 10 s to 2:20 uncut, captioned Playing MechMania, Pilotable airship, Character traversal (the swing is part of it), The burrower, Breakable hex platforms, Burrower vs. the path, Waves along the endless path |

The effects from this page in it are the charged beam and its impact frames (which of the two materials is not recorded); which abilities the "Replicated ability FX" shot shows is not recorded. The death and respawn effects are on [[Redo3 Mech Character]]. The reel is silent (the source clips have no audio), the 1080p masters stay on Talal's PC, and the shared folder holds 720p and 540p previews ([[Redo3 Files - VFX Showreel]]).

## Gotchas

- `NS_MuzzleFlash` resets per shot, so fast fire cuts its smoke short; `Smoke_Wisps` also ignores the system's Use Smoke toggle.
- The beam bead tiling is baked for `BeamWidth` 4 and needs re-baking if that default changes.
- Only one impact plays at a time per controller: a cast impact replaces a running hit impact and the other way round.
- An `ACharacter` that already renders custom depth is left alone by `StartHitImpact` and is not switched off afterwards.
- A remote hit player on a controller other than `AMyPlayerController2` gets only the camera shake; a local one gets nothing.
- A killing blow on another player shows no number: the fatal branch of `PostGameplayEffectExecute` returns early when the target is not an `AMyEnemyChar`, before the damage number code.
- Data channel variable names are matched by string in C++; renaming one in `NDC_DamageNumbers` silently breaks the write.

## How it changed

- **2026-10-04 19:43 `9c04634`: Talal's beam charge commit.** `NS_beamChargeFx` (with `NS_beamChargeFx_backUp`) in a new `2dFxVfxAppreientice/VFX/BeamCharging/` folder, where the HealingSpell pack was moved (its old folder keeps only an `NS_beamChargeFx` file); `NS_ElectricBeamMy`, `GC_Beam`, `GC_BeamChargingLooping`, `PS_06_Flipbook_Sprites_my` and `M_Flipbook` updated; the GnomonFx_1 ink set (`NS_InkOrb`, `M_InkOrb`, `M_FxGlow`, `M_FxInk` and nine instances) added. `Aura.uproject` enables the AllToolsets and ModelContextProtocol plugins. The graffiti menu half is on [[Redo3 Menus and Settings]].
- **2026-10-04 to 10-05: muzzle smoke.** `Smoke_Wisps` and `M_SmokeRibbon_Wisp`, lost in an editor crash once and rebuilt from the saved scripts.
- **2026-10-05: damage numbers.** `ShowDamageNumber_2`, the data channel, the system and materials, the `AMyPlayerController2` path, the access-context write, the six named variables, distance scaling and the NaN fix.
- **2026-10-07 07:02 `e7a2588`.** The "Commit and push current state" thread committed both, among 54 files: `MyAttributeSet.cpp`, both controllers, the `NiagaraDamageNumbers` folder with backups, `NS_MuzzleFlash`, `NS_MuzzleFlash_Backup`, `M_SmokeRibbon_Wisp`, `NS_GunWispySmoke` and `PS_Fire_Explosion_Niagara`. The bridge, platform and ranking parts are on [[Redo3 Hex Bridges]] and [[Redo3 Hex Path and Ranking]].
- **2026-10-10 15:27 `9bfaf86`: first hit impact.** `PlayBeamHitImpact` was `BlueprintAuthorityOnly` and sent `Client_PlayBeamHitImpact(BeamClass)`; the controller blended a plain post process material with `HitPostProcessWeight`, fading it and the FOV over `HitImpactDuration` 0.4 s, and restarted the shake at most every `HitCameraShakeMinInterval` 0.25 s.
- **15:29 `39fd2f5`: impact frames material.** The controller makes a dynamic instance and only sets `ImpactTime` and `Duration`; the material plays the sequence itself. Characters get custom depth. `HitImpactDuration` became 0.8 s, `HitImpactMinInterval` 1.5 s replaced the shake interval, and the weight was dropped. `PP_ImpactFrames.hlsl` added.
- **15:52 `cc0e80c`: review fixes.** A 12-item review: FOV ease and teardown on world time (pause safe), body meshes only for custom depth, the server throttles the reliable RPC, and shader work (dense thin rays on the inverted panel, sparse lines on the ink panel, superellipse ink frame, analytic line anti-aliasing, per-panel boil, smoother zoom blur, `PreviewT`).
- **16:05 `eca7bb6`: the caster.** `PlayBeamCastImpact` with `CastCameraShake`, no FOV change yet, and `PP_CastFrames.hlsl` (blue palette) for `M_PP_CastFrames`; the material assets themselves reached git in `808d60c`. The RPC became `Client_PlayBeamImpact(BeamClass, bCaster)`. The debug-view compile guard, a thinner ink frame and thicker outlines; `render_impact_frames.py` and the two phase previews. This branch, `claude/project-thread-dii6qf`, was built while the grapple swing thread held the shared editor, so the C++ stayed uncompiled until Talal closed the editor.
- **2026-10-11 14:00 `ece19a8`: FOV kick for the caster, hit impact from any machine.** `CastFOVOffset` -8. `PlayBeamHitImpact` lost `BlueprintAuthorityOnly`: a local hit character plays it directly, a remote one gets it from the server. A fresh session on Talal's PC (the first session's Remote Control link had gone stale) merged it into redo3 as `8b23a51`.
- **14:11 `7b77a84`: looser client gate.** `ServerImpactGateSlack` 0.25 s for impacts the server sent; merged as `720c0e4`. The session had also created `CS_BeamHit` and `CS_BeamCast`; after Talal closed the editor it compiled AuraEditor and set the `GA_BeamBP` defaults.
- **2026-10-13 to 10-15: reference beam and gunshot.** The "Beam and gunshot Niagara effects" thread built `NS_Claude_Beam` v1 to v6 and `NS_Claude_GunShot` against the video.
- **2026-10-16 07:29 `808d60c`: Talal's commit** "swing phase anim , Hex tile edge mask , beam by claude". For this page: `CS_BeamCast`, `CS_BeamHit`, `M_PP_CastFrames`, `M_PP_ImpactFrames`, `GA_BeamBP` with its impact defaults, the whole `NS_BeamClaude` folder of the time (`NS_Claude_Beam`, `NS_Claude_Beam2`, `NS_Claude_BeamBackyp`, `NS_Claude_GunShot`, the first `NS_Claude_Disintegrate` and `NS_Claude_RespawnFX`, the `M_Claude_*` and `MI_Claude_*` materials) and `NS_beamChargeFx` again. The swing and hex parts are on [[Redo3 Mech Swing Animation]] and [[Redo3 Hex Look and Atmosphere]].
- **2026-10-17.** `User.SecondarySize` and `User.SecondaryColor` were added to `NS_ElectricBeamMy` and reverted again at Talal's request. The same day the gun emitters went to `NS_GunShoot`, then to `PS_06_Flipbook_Sprites_my` with per-shot reads.
- **2026-10-18 11:59 `2ffcb38` and `3f71d59`.** The "Unpushed commits count" thread committed the gun shot state (`NS_GunShoot`, `NDC_GunShootHit`, `PS_06_Flipbook_Sprites_my`) and the beam state (`NS_Claude_Beam`, `NS_ElectricBeamMy`) as separate topic commits.
- **2026-10-21 to 10-22: v8 and the cue split.** Texture erosion, the charge emitters in `NS_beamChargeFx`, the burst in `NS_ElectricBeamMy`, growth by length, 10 m tiling, `User.BeamWidth` and the 4x width pass; published on the Mech FX Reels page.
- **2026-11-15 14:18 `450006c`: Beam FX v8** (the 10-21 to 10-22 work, committed by the "Push local changes to GitHub" thread): `M_Claude_Erode`, the three erode instances, the six `T_Claude_*` textures, `NS_Claude_Beam`, `NS_ElectricBeamMy`, `NS_beamChargeFx`, `GC_BeamChargingLooping`; `GA_BeamBP` and `M_ElectricRibbon_AddMy` only resaved.
- **2026-11-15 14:18 `57d2288`: gun cues.** The shot start socket in `GC_BurstActor_GunShoot`, the hit offset in `GC_GunShootLooping`, `GA_GunShootBP` resaved. Work done on Talal's PC between 2026-10-18 and 11-15; the exact day is not recorded.
- **Later, another page.** PR #6 (merged 2026-11-16 as `21ba7cc`) made `GA_GunShoot` damage Mech Sentinels ([[MechSentinel Combat and GAS]]).
- **2026-11-22 07:30 `72e821e` (PR #9, another page).** Sentinel hits show damage numbers through `NDC_DamageNumbers`; `ShowDamageNumber_2`'s body became `WriteDamageNumber` ([[Redo3 Mech Sentinel Updates]]).
- **2026-11-22 08:18 `9cbedcf`: gun base damage on sentinels.** `bSentinelDamageFromDamageEffect` and `GetSentinelBaseDamage`, so `GE_GunShootDamage` sets the gun's damage for characters and sentinels alike. Made by the "sentinel swarm waves" thread after Talal's question; merged as PR #10 at 08:19 (`9d5367a`).
- **2026-11-23 to 11-25: gun guards for airships and matches (other pages).** `fedfc4e` (any GAS actor with `UMyAttributeSet` takes the hit), `d670ae1` (cannonballs, turrets behind the hull, no damage to the own ship's riders) and `1853bc6` (friendly fire and fixed ship damage in matches); see [[#Other GA_GunShoot changes]].
- **2026-11-24 20:12 `d416ce8`: the beam deals damage.** `ApplyBeamDamage` on release: `HitDamage` 150 to the first enemy on the server's beam line, `SplashDamage` 75 to every enemy within 600 cm, sentinels included, through the new `UMySplashDamageLibrary`; the shot segment moved out of `GA_GunShoot`.
- **20:56 `c952bb1`: beam hit check, review round 2.** Lag slack from the hit point's velocity, the bounds sphere for meshes the server does not pose, no hits through walls, and other pawns blocking the wall trace.
- **21:22 `58c99c0`: beam hit check, round 3.** Pawns are looked past again (a moving airship's server hull blocked honest shots), the bounds sphere only for characters, `GetMovementBaseObject`. PR #18 merged at 2026-11-25 00:14 (`930c54f`).
- **2026-11-29: splash cue (other page).** PR #24 (`7afd3a3`, 12:34) and PR #25 (`9085161`, 15:55) added the charge-scaled radius, `GC_BeamSplash` and the charge preview ([[Redo3 Beam Splash]]).
- **2026-11-29: VFX showreel.** v1 to v4 cut from Talal's clips, the Mech FX Reels videos and Talal's gameplay recording; no repo change.

## Threads that worked on it

Ten threads, oldest first. Each entry says where its work landed. The full record of each thread is on [[Redo3 Threads]].

### Wispy smoke ribbon on muzzle flash

2026-10-04 to 2026-10-05 · on redo3, committed in `e7a2588` · [[Redo3 Threads#Wispy smoke ribbon on muzzle flash|full thread record]]

- **Asked.** "make a backup NS copy of it first then add an emitter in it which spawn a ribbon which moves like a wispy smoke and dies after a while", for `NS_MuzzleFlash`, which "gets reset everytime the player shoots".
- **Built.** `NS_MuzzleFlash_Backup`, the `Smoke_Wisps` ribbon emitter and `M_SmokeRibbon_Wisp` ([[#Muzzle smoke]]).
- **Problems.** The first build was lost when the editor crashed on a GPU readback during the session's own Niagara preview screenshot while Talal's PIE was shutting down. The build was scripted, so it was rebuilt after the restart, wider and with broader curls but without a visual check.
- **Decided.** No more viewport or Niagara preview screenshots, a rule for every thread sharing the editor.
- **Left open.** Talal never reported back on the look. Fire faster than about 0.7 s cuts the smoke short; a per-shot fire-and-forget smoke system was offered, not built. `Smoke_Wisps` ignores the system's Use Smoke toggle.

### Niagara damage numbers

2026-10-05 · on redo3, committed in `e7a2588` · [[Redo3 Threads#Niagara damage numbers|full thread record]]

- **Asked.** `ShowDamageNumber_2` next to the widget `ShowDamageNumber`, using "niagara and data channels to show damage numbers during damage in postGEExecute in MyAttributeSet"; then multi-digit numbers, a Critical or Blocked sprite and "the further they are the bigger they get".
- **Built.** The client RPC with its `DamageNumbers` settings on both controllers, the call from `PostGameplayEffectExecute`, `NDC_DamageNumbers` and `NS_DamageNumbers` copied from the footsteps example, `M_DamageNumber` with the HLSL digit lookup, `M_DamageLabel` and distance scaling ([[#Niagara damage numbers]]).
- **Found and fixed.** Talal's listen-server test showed nothing: the mech game uses `AMyPlayerController2`, a revert of `MyPlayerController2.h` had to be undone, UE 5.8 GameplayBurst channels need the access-context write, `DamageAmount` had to be a float, and a leftover footsteps position offset made NaN positions. Adding a parameter to an existing Set Parameters module crashed the editor, so a separate module was added.
- **Decided.** The widget call was replaced rather than kept beside the Niagara one, so numbers never show twice; Talal renamed the channel variables and fixed the reader by hand.
- **Left open.** Talal did not confirm in the thread that the numbers finally appeared. A killing blow on another player shows no number, because `PostGameplayEffectExecute` returns early when the target is not an enemy. Talal's disabled Gnomon mesh renderer is still in `NS_DamageNumbers`.

### Commit and push current state

2026-10-06 · on redo3 as `e7a2588` · [[Redo3 Threads#Commit and push current state|full thread record]] · main page [[Redo3 Hex Bridges]]

- **For this page.** "commit and push current state with detailed commit message": 54 files in `e7a2588`, among them the damage numbers (`MyAttributeSet.cpp`, both controllers, the `NiagaraDamageNumbers` folder with backups) and the muzzle smoke (`NS_MuzzleFlash`, its backup, `M_SmokeRibbon_Wisp`, `NS_GunWispySmoke`, `PS_Fire_Explosion_Niagara`).

### Beam hit impact effect

2026-10-10 to 2026-10-11 · branches `claude/project-thread-dii6qf` and `claude/project-thread-8c5juy`, merged into redo3 as `8b23a51` and `720c0e4` · [[Redo3 Threads#Beam hit impact effect|full thread record]]

- **Asked.** A function on `GA_Beam` that gives the hit player a post process "with time and duration" in Talal's comic-style reference, an FOV change and a camera shake, with no text, camera-angle change or "guard break"; the same for the caster; then "two blueprint callable functions on the cpp class GA_Beam", the camera shakes and the other assets in the materials' folder.
- **Built.** `9bfaf86`, `39fd2f5`, `cc0e80c` and `eca7bb6` on 2026-10-10: the hit impact, the material-driven frames, a 12-item review and the caster. `ece19a8` and `7b77a84` on 2026-10-11: both functions `BlueprintCallable`, the caster's FOV kick, the hit impact from any machine and the looser client gate. `M_PP_ImpactFrames` and `M_PP_CastFrames` through the Unreal MCP server with their HLSL and `render_impact_frames.py`; `CS_BeamHit` and `CS_BeamCast`; the `GA_BeamBP` defaults.
- **Found and fixed.** The first `M_PP_ImpactFrames` would have failed to compile in game for debug view shaders although the editor reported it fine; guarding `PostProcessOutput` fixed it (`eca7bb6`). Impacts sent by the server could be dropped by the client gate, so they get a window 0.25 s shorter (`7b77a84`). The editor viewport capture skips post process, so every phase was rendered headlessly in a separate offscreen editor with a stand-in mech.
- **Problems.** The grapple swing thread held the shared editor and asked others not to build, so the 2026-10-10 C++ stayed uncompiled until Talal closed the editor; the first session's Remote Control link went stale, so a fresh session finished it.
- **Decided.** Text overlays and the camera-angle change from the reference were left out, as asked.
- **Left open.** The `GA_BeamBP` graph did not call either function yet, and the hit impact was never play-tested on a real beam hit.

### Beam and gunshot Niagara effects

2026-10-13 to 2026-11-01 · no branch; first assets in Talal's `808d60c`, then `2ffcb38`, `3f71d59`, `450006c` and `57d2288` · [[Redo3 Threads#Beam and gunshot Niagara effects|full thread record]]

- **Asked.** A beam and a gunshot matching a reference video (`HTPbHeqstT0`, the beam from 3 s, the gunshot from 7 s) in `NS_BeamClaude`; later the beam in the real cues, longer and wider, the gun effect in Talal's real system, and the mech death and respawn effects on [[Redo3 Mech Character]].
- **Built.** `NS_Claude_Beam` v1 to v8, ending in texture erosion; the charge emitters in `NS_beamChargeFx` and the burst in `NS_ElectricBeamMy`; growth by length, 10 m tiling, `User.BeamWidth` and the 4x width pass; `NS_Claude_GunShot`, then its emitters in `NS_GunShoot` and finally `PS_06_Flipbook_Sprites_my` with per-shot reads from `NDC_GunShootHit`.
- **Problems.** The shared editor had repeated low-memory crashes at 13.6 to 14.6 GB; the move of the gun emitters ran out of memory at 14.6 GB and was redone in four leaner batches, and from then on the thread saved in small batches and restarted before every capture. The gun emitters first went into the wrong system, `NS_GunShoot`, until Talal named `PS_06_Flipbook_Sprites_my`. Talal reverted the `User.SecondarySize` and `User.SecondaryColor` variables in `NS_ElectricBeamMy` on 2026-10-17.
- **Decided.** Talal confirmed "the effect is fired and seen in gameplay" for the gun. Three of Talal's own emitters in `NS_ElectricBeamMy` (Spikes and Flash, BlackElectricBeam and its copy, Muzzle) were flagged as the biggest differences from the reference and left for Talal to keep or turn off.
- **Left open.** That keep or turn-off choice; the RIOT rainbow fan at the blast is not built; the bead tiling is baked for `BeamWidth` 4; which gun cue writes `NDC_GunShootHit` was read from asset names only.
- **Published.** [[Redo3 Artifact - Mech FX Reels]] and the captures in [[Redo3 Files - Beam and Gun FX]].

### Unpushed commits count

2026-10-18 · straight on redo3 · [[Redo3 Threads#Unpushed commits count|full thread record]]

- **For this page.** Committed the 10-18 gun shot state (`2ffcb38`: `NS_GunShoot`, `NDC_GunShootHit`, `PS_06_Flipbook_Sprites_my`) and beam state (`3f71d59`: `NS_Claude_Beam`, `NS_ElectricBeamMy`) as separate topic commits.

### Push local changes to GitHub

2026-11-15 to 2026-11-21 · branch `claude/project-thread-weyt5l` · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **For this page.** Committed beam v8 (`450006c`: `M_Claude_Erode`, the erode instances and textures, the beam systems and `GC_BeamChargingLooping`) and the gun cues (`57d2288`) from Talal's working copy in the 14:18 batch.

### sentinel swarm waves

2026-11-15 to 2026-11-29 · PR #6, #9 and #10 for this page · [[Redo3 Threads#sentinel swarm waves|full thread record]] · main page [[Redo3 Mech Sentinel Updates]]

- **For this page.** PR #6 made `GA_GunShoot` damage Mech Sentinels with a capsule sweep on the server; PR #9 (`72e821e`) moved the damage number write into `WriteDamageNumber` and batched sentinel numbers; PR #10 (`9cbedcf`) answered Talal's question why `GE_GunShootDamage` did not change sentinel damage, by reading the base damage from `DamageEffectClass`.
- **Left open.** `GE_GunShootDamage` is 1 in git; Talal's 1000 is a local change.

### Add beam splash damage and effects

2026-11-24 to 2026-11-29 · branch `claude/project-thread-3mmyku`, PR #18, #24 and #25 · [[Redo3 Threads#Add beam splash damage and effects|full thread record]] · main page [[Redo3 Beam Splash]]

- **For this page.** Gave the beam its server damage on release through `OnServerMouseCursorData` and `ApplyBeamDamage` (PR #18, with two review rounds on the server hit check), then the splash cue and charge preview (PRs #24 and #25). Its PIE runs of 2026-11-29 recorded the cast impact frames on release.

### Build real-time VFX showreel

2026-11-29 · no repo change · [[Redo3 Threads#Build real-time VFX showreel|full thread record]]

- **For this page.** Cut the showreel (v1 at 70 s to v4 at 2 min 44 s, plus a 45 s short cut) from Talal's clips with ffmpeg in a remote session; the charged beam with a 0.25x replay of its impact frames is one of the sections ([[#VFX showreel]]).
- **Published.** [[Redo3 Files - VFX Showreel]].

## Artifacts and files

- [[Redo3 Artifact - Mech FX Reels]]: video gallery, first published as "NS_Claude_Beam v8 video": the v8 beam eroding away (10.7 s, real time, 4x slow and close-up), the charge and burst cues, and `GC_Beam` at `BeamWidth` 4 against the reference frames. Its disintegrate and respawn reels belong to [[Redo3 Mech Character]].
- [[Redo3 Files - Beam and Gun FX]]: the working files: early beam captures, the v8 comparison, close-up and texture sheets, the cue sheet, the 50 m and width tests, the v8 and cue videos, `final_hit.png` and `final_cast.png`, and the first gun impact capture.
- [[Redo3 Files - VFX Showreel]]: the showreel previews (v1 to v3 at 720p, v4 at 540p), the contact sheets of v1 and v2, the v4 run sheet with its captions, and Talal's gameplay recording.

The images above are `redo3_beam_v8_compare.jpg`, `redo3_final_hit.jpg` and `redo3_final_cast.jpg` from that folder; the first gun impact capture, the cue sheet and the erosion textures are on the files note.

## Where it lives

| What | Path |
|---|---|
| Beam impacts and damage on release (C++) | `Source/Aura/Public/AbilitySystem/Abilities/GA_Beam.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_Beam.cpp` (`ApplyBeamDamage`, `OnServerMouseCursorData`) |
| Splash damage and shared shot segment | `Source/Aura/Public/AbilitySystem/MySplashDamageLibrary.h`, `Source/Aura/Private/AbilitySystem/MySplashDamageLibrary.cpp`, `Source/Aura/Private/MechSwarm/Combat/MechSentinelCombatLibrary.cpp` (`GetAimShotSegment`) |
| Beam splash tests | `Docs/BeamSplash/PIE_RESULTS.md`, `Docs/BeamSplash/media/` |
| Impact playback, damage numbers (mech game) | `Source/Aura/Public/PlayerInput/MyPlayerController2.h`, `Source/Aura/Private/PlayerInput/MyPlayerController2.cpp` (`Client_PlayBeamImpact`, `StartHitImpact`, `TickHitImpact`, `StopHitImpact`, `ShowDamageNumber_2`) |
| Damage numbers (Aura game) | `Source/Aura/Public/PlayerInput/MyPlayerController.h`, `Source/Aura/Private/PlayerInput/MyPlayerController.cpp` |
| Damage number trigger | `Source/Aura/Private/AbilitySystem/MyAttributeSet.cpp` (`PostGameplayEffectExecute`) |
| Gun shot sentinel hits, airship and match guards | `Source/Aura/Public/AbilitySystem/Abilities/GA_GunShoot.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_GunShoot.cpp` (`GetSentinelBaseDamage`, `MyFunc`) |
| Beam ability, impact materials, shakes | `/Game/Level/GAS/GameplayAbilities/GA_Beam/` (`GA_BeamBP`, `M_PP_ImpactFrames`, `M_PP_CastFrames`, `CS_BeamHit`, `CS_BeamCast`) |
| Beam Niagara | `/Game/Level/GAS/GameplayAbilities/GA_Beam/Niagara/` (`NS_ElectricBeamMy`, `M_ElectricRibbon_AddMy`), `.../Niagara/NS_BeamClaude/` (`NS_Claude_Beam`, `M_Claude_Erode`, `MI_Claude_*`, `Textures/T_Claude_*`) |
| Beam charge | `/Game/2dFxVfxAppreientice/VFX/BeamCharging/NS_BeamCharge/NS_beamChargeFx` |
| Cues | `/Game/Level/GAS/GameplayCues/` (`GC_BeamChargingLooping`, `GC_Beam`, `GC_BurstActor_GunShoot`, `GC_GunShootLooping`) |
| Gun shot | `/Game/Level/GAS/GameplayAbilities/GA_GunShoot/GA_GunShootBP`, `/Game/Assets/Effects/AppreiticeFx/GunShootHit/` (`NDC_GunShootHit`, `PS_06_Flipbook_Sprites_my`, `M_Flipbook`), `/Game/Level/Niagara/NS_GunShoot`, `.../NS_BeamClaude/NS_Claude_GunShot` |
| Muzzle smoke | `/Game/NiagaraExamples/FX_Weapons/MuzzleFlashes/` (`NS_MuzzleFlash`, `NS_MuzzleFlash_Backup`, `NS_GunWispySmoke`, `Materials/M_SmokeRibbon_Wisp`) |
| Damage number assets | `/Game/Level/UI/FloatingText/NiagaraDamageNumbers/` (`NDC_DamageNumbers`, `NS_DamageNumbers`, `M_DamageNumber`, `M_DamageLabel`, `T_DamageDigits`, `T_DamageLabels`, two backups) |
| Shader sources and renders | `Docs/Materials/PP_ImpactFrames.hlsl`, `Docs/Materials/PP_CastFrames.hlsl`, `Docs/Materials/render_impact_frames.py`, `Docs/Materials/Previews/` |

## Open items

- As of 2026-10-11 the `GA_BeamBP` graph did not call Play Beam Hit Impact or Play Beam Cast Impact. The cast impact frames showed on release in the 2026-11-29 beam splash PIE runs; whether the hit impact is called where the beam lands is not recorded.
- The hit impact was never play-tested on a real beam hit in PIE.
- On the shooter's screen the cast impact frames cover the start of the beam splash zone sphere; `ZoneHoldTime` could be lengthened (not asked for).
- `GE_GunShootDamage` is 1 in git; Talal's 1000 is a local change, so the committed gun does about 1 damage to characters and, since `9cbedcf`, to sentinels.
- No in-play confirmation of the damage numbers after the final NaN fix; Talal's disabled Gnomon mesh renderer is still in `NS_DamageNumbers`.
- A killing blow on another player shows no damage number (asked, not answered).
- Muzzle smoke: no play feedback, cut short at fast fire rates, ignores Use Smoke.
- Talal's `Spikes` and `Flash`, `BlackElectricBeam` / `BlackElectricBeam001` and `Muzzle` emitters in `NS_ElectricBeamMy` await Talal's keep or turn-off choice; the reference's rainbow fan is not built.
- The bead tiling is baked for `BeamWidth` 4.
- Which gun cue writes `NDC_GunShootHit` is known from the commit message only, not checked in the editor.
- Talal's flipbook emitters in `PS_06_Flipbook_Sprites_my` still read only the first shot each frame.

## Related

- [[Redo3 Mech Character]]: the mech's death disintegrate and respawn FX from the same `NS_BeamClaude` folder and thread.
- [[Redo3 Menus and Settings]]: the Screen Flashes, Screen Shake, Field of View and Show Damage Numbers options these effects obey.
- [[Redo3 Mech Swing Animation]]: the other half of `808d60c`, and CR_Mech's beam-hit section.
- [[MechSentinel Combat and GAS]]: how `GA_GunShoot` damages sentinels.
- [[Redo3 Beam Splash]]: the beam's server damage, the charge-scaled splash, `GC_BeamSplash` and the charge preview.
- [[Redo3 Mech Sentinel Updates]]: the sentinel damage numbers (PR #9) and the gun's base damage from `GE_GunShootDamage` (PR #10).
- [[Redo3 Airship Turrets and Crew]] and [[Redo3 Matches and Lobby]]: the gun's cannonball, turret, crew and friendly fire rules.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]].
- Talal's notes: [[Beam]] and [[BeamAbility]] (the beam to-do lists), [[Spline Mesh Visual/Mat For Beam Visuals]] and [[Spline Mesh Visual/NS For Beam Visuals]] (empty beam visual notes linked from [[Beam]]), [[BeamImpactOnPlayer]], [[add the postprocess]], [[GettingHitPlayerFrames]], [[PP , CamShake for Beam Casting player]] and [[CastingPlayerFrames]] (the impact request and reference panels), [[GunShoot]] (gun to-do list), [[05-10-2026]] (the day's to-do list with the data channel damage numbers).

[[Redo3 Double Jump and Hover]] ← → [[Redo3 Beam Splash]]
