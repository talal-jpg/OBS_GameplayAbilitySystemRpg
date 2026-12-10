↑ [[Redo3 Changes Index]]

# Airship Turrets and Crew

AuraRedo3 · redo3 · d670ae1..1a1379e · 2026-11-25 to 2026-11-28

Airship round 2, part A (PR #19) turned the drivable airship of PR #16 into a ship a crew fights from. Any player can man one of six gunner stations with F (the four deck cannons and two new machine-gun turrets on the narrow forward deck) and aim with their own camera. The cannons fire 1 m cannonballs on a visible ballistic arc, and the balls have health, so a turret or a player can shoot them down in the air. Every loss of hull health costs the pilot and each gunner a quarter of it. The Mech Sentinel swarm's bullets, which could not hurt a ship before, now hit hulls and turrets. The pawn, the flight model, the helm and the walkable deck are on [[Redo3 Airship Flight and Controls]]; the turret meshes, the smaller wheel and the hull ink are on [[Redo3 Airship Model and Rig]].

Talal's asks of 2026-11-24, as `Docs/Airship/round2/RESULTS_A.md` lists them: two machine-gun turrets in front at 4x or 10x the character gun; bigger cannonballs with projectile motion, health and area damage; cannons any player can man, with the driver firing only the unmanned ones; driver, gunner and ship all taking damage, also from the swarm ("find why it couldn't"); and cannon smoke gone within 1 s. When asked how the swarm should treat ships, Talal answered "no swarms only attack ship when driving", so only the hit path changed, not the targeting.

State now (origin/redo3): merged as PR #19 on 2026-11-28 07:21 (`5d178bf`) after the final runs (standalone harness 55 PASS, listen harness 43 PASS, real-swarm harness 20 PASS, 0 FAIL in each). PR #20 then added team rules on top (friendly fire, fixed ship damage in matches, sentinel bullets only on driven team ships; see [[Redo3 Matches and Lobby]]), and PR #22 added stairs up to the turret deck and recoloured the turret meshes. The balance numbers (crew share 0.25, swarm turret aim 0.25, ball health 30, turret 4x the gun) are first guesses.

## Mind map

```mermaid
mindmap
  root((Airship turrets and crew))
    Asks
      Two machine guns in front
      Bigger balls with an arc and health
      Any player mans a cannon
      Crew and ship take damage
      Swarm hits ships
      Smoke gone within 1 s
    How it works
      UpdateStations every ship tick
      One command per turret
      Gunner, console or pilot drives it
      FireOneShot on the server
      Balls, then ASC targets
      Sentinel segment next tick
      Tracers by multicast
      Crew share next tick
    Gunner stations
      Four cannons, two turrets
      F within 350 cm of a seat
      MountGunner attaches the character
      Own camera and HUD
      Aim sent 25 times a second
      Each cannon reloads alone
      Dismount clock kept
      Corpse kept off the hull
    Machine gun turrets
      AAirshipTurret on AActor
      Mounts on the forward deck
      10 rounds a second
      Overheat after about 3 s
      4x the gun per bullet
      Own ASC, 400 health
      Tracers through NDC_GunShootHit
      Burning wreck
      Pilot fires within 50 deg of the bow
    Cannonballs
      1 m ball, gravity x 0.6
      Low arc solver
      Leads the ship's velocity
      Range about 244 m
      Splash 600 cm with falloff
      30 health in gun units
      Shot down state replicated
    Crew damage
      A quarter of each loss
      UAirshipDamageEffect specs
      On foot before a lethal share
      Killing blow flushed first
    Sentinel bullets
      Visibility fallback for tagged blockers
      BulletTargetRedirect to the turret
      BulletAimRedirect at 0.25
      Only driven ships are targets
    Character gun
      Balls take shot units
      Hull hits go on to the turret
      Own ship parts spared
    Friendly fire
      IsRiderForDamage
      GetDamageRiders
    Team matches
      Same team only
      No friendly fire
      Fixed ship damage
      Turrets share spawn protection
    Assets
      BP_AirshipTurret
      SM_AirshipTurret_Base and Gun
      Three turret Niagara copies
      BP_AirshipCannonball
      NS_AirshipMuzzle plays once
    Testing
      Editor scripts as_51 to as_58
      as_59 standalone, 55 PASS
      as_60 listen, 43 PASS
      as_62 real swarm, 20 PASS
      Memory capped editor
    Console and settings
      Aura.Airship.Mount and Dismount
      TurretFire and TurretDamage
      Stations, Crew, Cannons, Turrets
    Classes
      AAirshipTurret
      AAirshipCannonball
      UAirshipDamageEffect
      Station members of AAirshipPawn
      Gunner half of UAirshipPilotComponent
      UMechSentinelSwarmSubsystem hooks
    Threads
      Set up Blender MCP and model airship
      Open airship PR A for review
      Open airship PR B for review
    How it changed
      Asks and spec on 2026-11-24
      C++ in d670ae1
      Editor stage ea3b3a1
      Aim hook in 7e082ba
      Review fixes 3a8c89e
      PR 19, 5d178bf
    Gotchas
      Gun damage 1000x in local trees
      Turrets inside the hull collision
      No sentinel hits in the turret tick
      Copied systems read the old channel
      Niagara edits leak memory
    Open items
      First guess balance
      Turret deck reach
      Rails and truss without collision
      Cannon smoke varies
      Untested crew roles
```

## How it works

```mermaid
flowchart TD
  TICK["AAirshipPawn::UpdateStations, every ship tick (server)"] --> CMD["UpdateTurretCommands"]
  CMD --> WHO{"Who drives this turret?"}
  WHO -- "a gunner at its station" --> G["aim = StationAims, trigger = StationTrigger, instigator = gunner"]
  WHO -- "Aura.Airship.TurretFire" --> C["aim = the point or 100 m ahead, instigator = ship"]
  WHO -- "the pilot, camera in the bow arc" --> P["aim = pilot AimPoint, trigger = Button_FireHeld"]
  G --> SET["AAirshipTurret::SetServerCommand"]
  C --> SET
  P --> SET
  SET --> CAN{"UpdateServerFire: fresh command, trigger, aim in arc, not wrecked, not overheated?"}
  CAN -- "no" --> COOL["heat cools at CoolRate after CoolDelay"]
  CAN -- "yes" --> CLK["AdvanceShotClock: a round every FireInterval"]
  CLK --> SHOT["FireOneShot: Visibility line inside the SpreadDeg cone"]
  SHOT --> BALL{"enemy cannonball on the line or within BallSweepRadius?"}
  BALL -- "yes" --> DOWN["AAirshipCannonball::ApplyShotDamage in gun units"]
  BALL -- "no" --> HIT["ApplyBulletDamage through the ship's ASC"]
  SHOT --> SEN["QueueSentinelSegment, next tick QueryCapsule"]
  SHOT --> MC["MulticastShots: tracers on the other machines"]
  HIT --> SHIP["a ship loses Health"]
  SHIP --> CREW["OnShipHealthChanged: a quarter to its pilot and gunners, next tick"]
```

1. The server's ship runs `AAirshipPawn::UpdateStations` every tick. It first puts down any gunner who died, logged out, was detached, or whose turret is wrecked, then calls `UpdateTurretCommands`, which gives each living turret one `FAirshipTurretCommand` (aim point, has-aim, trigger, instigator).
2. The command comes from the turret's gunner if the station is manned, else from the console test hook (`Aura.Airship.TurretFire`), else from the pilot. The pilot fires the unmanned turrets by holding Fire with the camera within `DriverTurretArcDeg` (50) of the bow; the pilot's machine sets `Airship::Button_FireHeld` and the server re-checks that the aim's bearing is within the arc plus 10 deg.
3. `AAirshipTurret::UpdateServerFire` fires only while the command is fresh (at most 0.5 s old), the trigger is held, the aim point is within the mount's limits plus `ArcToleranceDeg` (3), and the turret is neither wrecked nor overheated. `AdvanceShotClock` then gives one round every `FireInterval` (0.1 s), turret 1 half an interval after turret 0, at most 4 rounds in one tick.
4. `FireOneShot` traces a `Visibility` line from the muzzle inside a `SpreadDeg` (1) cone, `Range` 25000 cm long, ignoring the turret's own ship, everything attached to it and its deck riders. An enemy cannonball on the line, or within a 40 cm sweep of it, takes `TurretGunDamageMultiplier` gun units. Otherwise the hit actor (or the first of its attach parents with an ASC, 4 actors deep in all) takes the bullet damage through a spec made from the ship's ASC.
5. Sentinels have no collision, so the round's segment is queued and queried against the swarm's capsule hash on the next tick, outside the Mass phases.
6. The frame's rounds go to every other machine in one unreliable `MulticastShots`; each machine draws tracers through the gun's `NDC_GunShootHit` data channel. A gunner's own machine predicts its tracers and skips the multicast while its trigger is held.
7. Any loss of ship Health, from a turret, a cannonball, a sentinel bullet or a crash, fires `OnShipHealthChanged`. The next tick `FlushCrewDamage` deals `CrewDamageShare` (0.25) of it to the pilot and to every gunner.

How a client gunner mans and fires a gun:

```mermaid
sequenceDiagram
  participant C as Gunner client
  participant PC as UAirshipPilotComponent
  participant S as Server ship
  participant T as AAirshipTurret
  C->>PC: F near a seat
  PC->>S: ServerRequestBoard, TryUseNearest picks the nearest free station
  S->>S: MountGunner attaches the character at the seat
  S-->>C: ClientMountChanged, gunner input and HUD
  loop every frame while mounted
    C->>T: SetLocalCommand, predicted tracers
    C->>S: ServerSetGunnerAim, at most 25 per second
  end
  C->>S: ServerGunnerTrigger held
  S->>T: SetServerCommand every ship tick
  T-->>C: MulticastShots, skipped while the trigger is held
  C->>S: F again, ServerRequestDismount
  S->>S: DismountGunner puts the character on the deck
  S-->>C: ClientMountChanged with the exit point
```

## Class structure

Four diagrams: the turret and the cannonball; the stations, cannons, crew share and damage effect on the pawn and the pilot component; the shared code the swarm and the character gun use to reach ships; and the Blueprints and assets. Access is as in the headers: + public, # protected, - private. The pawn's flight, helm and deck members are on [[Redo3 Airship Flight and Controls#Class structure]].

### The turret and the cannonball

```mermaid
classDiagram
  direction TB
  class AActor {
    <<engine>>
  }
  class AAirshipPawn {
    See the next diagram
  }
  class AAirshipTurret {
    Implements IAbilitySystemInterface and IMyCombatInterface
    #TObjectPtr~UBoxComponent~ HitBox
    #TObjectPtr~UStaticMeshComponent~ BaseMesh
    #TObjectPtr~UStaticMeshComponent~ GunMesh
    #TObjectPtr~UNiagaraComponent~ MuzzleFXComponent
    #TObjectPtr~UNiagaraComponent~ DestroyedFXComponent
    #TObjectPtr~UMyAbilitySystemComponent~ AbilitySystemComponent
    #TObjectPtr~UMyAttributeSet~ AttributeSet
    #float FireInterval
    #float HeatPerShot
    #float TurretMaxHealth
    #TSubclassOf~UGameplayEffect~ DamageEffectClass
    #TObjectPtr~UNiagaraSystem~ TracerSystem
    #TObjectPtr~AAirshipPawn~ Ship
    #FAirshipTurretMount Mount
    #bool bDestroyed
    #uint8 HeatQ
    #int16 AimYawQ and AimPitchQ
    +InitTurret(InShip, InTurretIndex, InMount)
    +SetServerCommand(Command)
    +SetLocalCommand(Command)
    +ApplyTurretDamage(Damage, DamageInstigator)
    +DestroyTurret()
    +GetBulletDamage() float
    +ReadGunBaseDamage() float
    +Die()
    #BP_OnTurretDestroyed(bExplosion)
    -MulticastShots(Shots)
    -UpdateAim(DeltaSeconds)
    -UpdateServerFire(DeltaSeconds)
    -UpdatePredictedFire(DeltaSeconds)
    -FireOneShot(Params, DamageInstigator)
    -FindBallOnShot(Start, End, Params, OutPoint)
    -ApplyBulletDamage(Hit, DamageInstigator)
    -QueueSentinelSegment(Start, End, DamageInstigator)
    -DrawTracer(Start, End)
  }
  class AAirshipCannonball {
    #TObjectPtr~USphereComponent~ CollisionSphere
    #TObjectPtr~UStaticMeshComponent~ BallMesh
    #TObjectPtr~UProjectileMovementComponent~ Movement
    #float Radius
    #float GravityScale
    #float SplashRadius
    #float BallMaxHealth
    #TObjectPtr~AAirshipPawn~ SourceShip
    #FVector_NetQuantize10 LaunchVelocity
    #bool bShotDown
    +uint8 SourceTeamId
    -FGameplayEffectSpecHandle DamageSpec
    -float BallHealth
    +InitCannonball(InShip, InVelocity, InDamageSpec, InDamage)
    +ApplyShotDamage(DamageUnits, DamageInstigator) bool
    +SpawnTestCannonball(WorldContextObject, BallClass, ...)
    #MulticastImpact(Location, Normal)
    #OnRep_ShotDown()
    -ShouldIgnore(Actor) bool
    -Explode(Location, Normal, DirectHit)
    -QueueSentinelSweep(Start, End, SweepRadius, bSplash)
  }
  class FAirshipTurretMount {
    <<USTRUCT>>
    +FVector Location
    +float YawMinDeg
    +float YawMaxDeg
    +float PitchMinDeg
    +float PitchMaxDeg
  }
  class FAirshipTurretCommand {
    <<struct>>
    +FVector AimPoint
    +bool bHasAim
    +bool bTrigger
    +TWeakObjectPtr~AActor~ Instigator
  }
  class FAirshipTurretShot {
    <<USTRUCT>>
    +FVector_NetQuantize End
    +bool bImpact
  }
  AActor <|-- AAirshipTurret
  AActor <|-- AAirshipCannonball
  AAirshipPawn o-- AAirshipTurret : Turrets, two
  AAirshipPawn ..> AAirshipCannonball : SpawnCannonball
  AAirshipTurret *-- FAirshipTurretMount : Mount
  AAirshipTurret ..> FAirshipTurretCommand : server and local command
  AAirshipTurret ..> FAirshipTurretShot : MulticastShots
  AAirshipTurret ..> AAirshipCannonball : ApplyShotDamage
```

### Stations, cannons, the crew share and the damage effect

```mermaid
classDiagram
  direction TB
  class AAirshipTurret {
    See the diagram above
  }
  class AAirshipPawn {
    Station, cannon and crew members only
    #TArray StationGunners
    #TArray StationAims
    #TArray Turrets
    #TSubclassOf~AAirshipCannonball~ CannonballClass
    #float CannonballSpeed
    #float CannonballDamage
    #float CannonCooldown
    #float RiderZoneHeight
    -float PendingCrewDamage
    +CanMount(Candidate, Station) bool
    +IsWithinStationRange(Station, PawnLocation) bool
    +MountGunner(Gunner, PC, Station) bool
    +DismountGunner(Station, bEject)
    +SetStationAim(Station, AimPoint)
    +SetStationTrigger(Station, bHeld)
    +FireStation(Station, AimPoint)
    +FireCannons(Side, AimPoint)
    +ComputeCannonLaunchDir(Muzzle, Target) FVector
    +IsDriverTurretArc() bool
    +IsRiderForDamage(Character) bool
    +FindTurretBehindHullHit(HullImpact, Direction, ...)
    +RedirectBulletHitToTurret(Block, Direction, OutImpact)
    +RedirectBulletAimToTurret(Target, From, InOutAimPoint)
    #MulticastCannonsFired(CannonMask)
    #OnStationGunnerDied(DeadActor)
    -SpawnTurrets()
    -UpdateStations()
    -UpdateTurretCommands()
    -MakeCannonballSpec(DamageInstigator)
    -OnShipHealthChanged(Data)
    -FlushCrewDamage()
    -EjectCrewAfterDeath()
    -KeepCorpseOffHull(Corpse)
  }
  class UAirshipPilotComponent {
    The gunner half
    +TryMount(Ship, Station, bIgnoreRange) bool
    +TryDismount() bool
    +ClientMountChanged(Ship, Station, ...)
    #ServerRequestMount(Ship, Station)
    #ServerRequestDismount()
    #ServerSetGunnerAim(AimPoint)
    #ServerGunnerFire(AimPoint)
    #ServerGunnerTrigger(bHeld, AimPoint)
    -BeginLocalGunner(Ship, Station)
    -EndLocalGunner(Ship, ExitHullLocal, ...)
    -TickLocalGunner(DeltaTime)
    -ComputeGunnerAim(OutAim) bool
    -SendGunnerTrigger(bHeld)
    -ShowGunnerHUD()
  }
  class UAirshipHUDWidget {
    Gunner mode and the crew rows
    +FVector2D GunnerPanelSize
    +SetGunnerStation(InAirship, InStation)
    -RefreshGunnerValues()
    -RefreshCrewValues(Ship)
    -PaintGunner(AllottedGeometry, ...)
  }
  class UAirshipSettings {
    Stations, Crew, Cannons and Turrets
    +float StationMountDistance
    +float StationMountHeightAbove
    +float StationMountHeightBelow
    +float GunnerAimSendRate
    +float CrewDamageShare
    +float SwarmTurretAimChance
    +float MuzzleFXMaxSeconds
    +bool bSpawnTurrets
    +TSoftClassPtr~AAirshipTurret~ TurretClass
    +TArray~FAirshipTurretMount~ TurretMounts
    +float TurretGunDamageMultiplier
    +float DriverTurretArcDeg
  }
  class UGameplayEffect {
    <<engine>>
  }
  class UAirshipDamageEffect {
    Instant, SetByCaller onto IncomingDamage
  }
  class EAirshipStation {
    <<enumeration>>
    CannonL1
    CannonL2
    CannonR1
    CannonR2
    TurretL
    TurretR
    None
  }
  UAirshipPilotComponent ..> AAirshipPawn : MountGunner, DismountGunner
  UAirshipPilotComponent ..> UAirshipHUDWidget : gunner mode
  AAirshipPawn ..> EAirshipStation : station index
  AAirshipPawn o-- AAirshipTurret : SpawnTurrets
  AAirshipPawn ..> UAirshipSettings : reach, share, mounts
  UAirshipSettings ..> AAirshipTurret : TurretClass
  UGameplayEffect <|-- UAirshipDamageEffect
  AAirshipPawn ..> UAirshipDamageEffect : default DamageEffectClass
```

### The swarm and the character gun

```mermaid
classDiagram
  direction TB
  class UWorldSubsystem {
    <<engine>>
  }
  class UMassProcessor {
    <<engine>>
  }
  class UMechSentinelSwarmSubsystem {
    +FName BulletTargetTag
    +FMechSentinelBulletTargetRedirect BulletTargetRedirect
    +FMechSentinelBulletAimRedirect BulletAimRedirect
    +GatherPlayerTargets(OutTargets)
    #TickBullets()
  }
  class UMechSentinelAttackProcessor {
    Ranged branch asks BulletAimRedirect
  }
  class UAirshipSubsystem {
    +OnWorldBeginPlay(InWorld)
  }
  class UGA_GunShoot {
    +float CannonballShotUnits
    -MyFunc(ImpactPoint, TargetActor)
    -GetShotDirection(ImpactPoint) FVector
    -FVector LastAimTraceStart
    -FVector LastAimImpact
  }
  class AAirshipPawn {
    RedirectBulletHitToTurret, RedirectBulletAimToTurret
    RefreshSentinelBulletTags
  }
  class AAirshipCannonball {
    ApplyShotDamage
  }
  UWorldSubsystem <|-- UMechSentinelSwarmSubsystem
  UMassProcessor <|-- UMechSentinelAttackProcessor
  UAirshipSubsystem ..> UMechSentinelSwarmSubsystem : binds both hooks
  UMechSentinelSwarmSubsystem ..> AAirshipPawn : tagged hit, redirect
  UMechSentinelAttackProcessor ..> UMechSentinelSwarmSubsystem : BulletAimRedirect
  UGA_GunShoot ..> AAirshipCannonball : shot units
  UGA_GunShoot ..> AAirshipPawn : FindTurretBehindHullHit
```

### The Blueprints and assets

```mermaid
classDiagram
  direction TB
  class AAirshipTurret {
    C++ parent
  }
  class AAirshipCannonball {
    C++ parent
  }
  class BP_AirshipTurret {
    <<Blueprint>>
    TurretClass in the settings
  }
  class BP_AirshipCannonball {
    <<Blueprint>>
    CannonballClass of BP_AirshipPawn
  }
  class SM_AirshipTurret_Base {
    <<Static mesh>>
  }
  class SM_AirshipTurret_Gun {
    <<Static mesh>>
  }
  class NS_AirshipTurretMuzzle {
    <<Niagara>>
    Copy of NS_MuzzleFlash
  }
  class NS_AirshipTurretTracer {
    <<Niagara>>
    Copy of PS_06_Flipbook_Sprites_my
  }
  class NS_AirshipTurretFire {
    <<Niagara>>
    Copy of NS_Fire
  }
  class NS_FireExplosion {
    <<Niagara>>
  }
  class NDC_GunShootHit {
    <<Data channel>>
    The gun's tracer channel
  }
  class UAirshipSettings {
    TurretClass, GunDamageEffect
  }
  class GE_GunShootDamage {
    <<Blueprint>>
    Gun base damage for a bullet
  }
  AAirshipTurret <|-- BP_AirshipTurret
  AAirshipCannonball <|-- BP_AirshipCannonball
  BP_AirshipTurret *-- SM_AirshipTurret_Base : BaseMesh
  BP_AirshipTurret *-- SM_AirshipTurret_Gun : GunMesh
  BP_AirshipTurret ..> NS_AirshipTurretMuzzle : MuzzleFXComponent
  BP_AirshipTurret ..> NS_AirshipTurretTracer : TracerSystem
  BP_AirshipTurret ..> NS_AirshipTurretFire : DestroyedFXComponent
  BP_AirshipTurret ..> NS_FireExplosion : DestroyedExplosionFX
  BP_AirshipTurret ..> NDC_GunShootHit : TracerDataChannel
  UAirshipSettings ..> BP_AirshipTurret : TurretClass
  UAirshipSettings ..> GE_GunShootDamage : GunDamageEffect, ReadGunBaseDamage
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `AAirshipTurret` | `AActor`, `IAbilitySystemInterface`, `IMyCombatInterface` | `Airship/AirshipTurret.h` | A machine gun on the forward deck: its own ASC and set at 400 health, aim on every machine, hitscan rounds with heat, tracers and prediction, the wreck. |
| `AAirshipCannonball` | `AActor` | `Airship/AirshipCannonball.h` | A 1 m ball on a ballistic arc that every machine flies from the same launch velocity; splash with falloff, health in gun units, the shot-down state. |
| `UAirshipDamageEffect` | `UGameplayEffect` | `Airship/AirshipDamageEffect.h` | The default instant damage effect for cannonballs, turret rounds, hull impacts, console damage and the crew share. |
| `FAirshipTurretMount`, `FAirshipTurretShot`, `FAirshipTurretCommand` | `USTRUCT`, `USTRUCT`, plain struct | `Airship/AirshipTypes.h` | A mount's place and limits, one round's end for the multicast, and what drives a turret this tick. |
| `EAirshipStation`, `EAirshipSide` | `uint8` enums | `Airship/AirshipTypes.h` | The six stations (helm not included) and the two broadside sides; the `Airship` namespace adds the station helpers and `Button_FireHeld`. |
| `AAirshipPawn` | `APawn` | `Airship/AirshipPawn.h` | Spawns the turrets, runs the stations and their commands, aims and fires the cannons, deals the crew share, decides whom its own fire spares. |
| `UAirshipPilotComponent` | `UActorComponent` | `Airship/AirshipPilotComponent.h` | Mounting with F, the gunner's input, camera and HUD on their own machine, and the gunner RPCs. |
| `UAirshipHUDWidget` | `UUserWidget` | `Airship/AirshipHUDWidget.h` | Gunner mode (crosshair, landing mark, the station panel) and the pilot's `PILOT` and `GUNS` rows. |
| `UAirshipSettings` | `UDeveloperSettings` | `Airship/AirshipSettings.h` | The categories Stations, Crew, Cannons and Turrets ([[#Settings reference]]). |
| `UAirshipSubsystem` | `UWorldSubsystem` | `Airship/AirshipSubsystem.h` | Binds the two swarm hooks on the server and holds the console commands. |
| `UMechSentinelSwarmSubsystem` | `UWorldSubsystem` | `MechSwarm/Core/MechSentinelSwarmSubsystem.h` | The bullet fallback for tagged blockers and the two hooks that keep the swarm free of airship code ([[Redo3 Mech Sentinel Updates]]). |
| `UMechSentinelAttackProcessor` | `UMassProcessor` | `MechSwarm/Sentinel/MechSentinelProcessors.h` | Calls the aim hook in its ranged branch before the lead. |
| `UGA_GunShoot` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_GunShoot.h` | The character gun's three airship rules: balls take shot units, hull hits go on to the turret, a rider's own ship parts are spared. |
| `BP_AirshipTurret`, `BP_AirshipCannonball` | `AAirshipTurret`, `AAirshipCannonball` | `/Game/Assets/MyShip/Drivable/` | The Blueprints the settings and the pawn spawn, set up by `as_55` and `as_52` ([[#Assets]]). |

Statics (`ReadGunBaseDamage`, `SpawnTestCannonball`, `RedirectBulletHitToTurret`, `RedirectBulletAimToTurret`, `BulletTargetTag`) are not marked. Long parameter lists end in `...`, and some return types are left off so the lines fit. The pawn's and the turret's `DamageEffectClass` are empty by default, which means `UAirshipDamageEffect`. `MulticastShots`, `MulticastImpact` and `MulticastCannonsFired` are unreliable multicasts; `ServerSetGunnerAim` is unreliable and the other gunner RPCs are reliable. The turret replicates `Ship`, `TurretIndex` and `Mount` once and `bDestroyed`, `HeatQ`, `bOverheated` and the aim angles on every update; the pawn replicates `StationGunners` (RepNotify), `StationAims` and `Turrets`. The pawn's `TArray` members hold `TObjectPtr` or `FVector_NetQuantize` items. The `.uasset` files are not readable here, so the asset links come from the editor scripts' notes (`NOTES_assets.md`) and the class defaults.

## Gunner stations

Six stations, `EAirshipStation` (`AirshipTypes.h`). The helm is not a station: it stays the pilot's possession flow ([[Redo3 Airship Flight and Controls]]).

| Index | Name | Gun | Seat (hull space) | HUD label |
|---|---|---|---|---|
| 0 | `CannonL1` | cannon 0, forward port | carriage bone `Cannon_L1` + `CannonSeatOffset` (Y mirrored inboard) | `CANNON L1` |
| 1 | `CannonL2` | cannon 1, aft port | `Cannon_L2` + offset | `CANNON L2` |
| 2 | `CannonR1` | cannon 2, forward starboard | `Cannon_R1` + offset | `CANNON R1` |
| 3 | `CannonR2` | cannon 3, aft starboard | `Cannon_R2` + offset | `CANNON R2` |
| 4 | `TurretL` | turret 0, port | `TurretMounts[0].Location` + `TurretSeatOffset` | `GUN L` |
| 5 | `TurretR` | turret 1, starboard | `TurretMounts[1].Location` + `TurretSeatOffset` | `GUN R` |

Helpers in the `Airship` namespace: `NumStations` 6, `NumTurrets` 2, `FirstTurretStation` 4, `IsCannonStation`, `IsTurretStation`, `StationToTurret`, `TurretToStation`.

**Manning a gun (server).** F sends `ServerRequestBoard`; `UAirshipPilotComponent::TryUseNearest` takes the nearest of the helm (only for a character standing at the wheel) and the free stations in range. A station is in range (`AAirshipPawn::IsWithinStationRange`) when the pawn is within `StationMountDistance` (350 cm) horizontally of the seat, in the hull's frame, and its capsule centre is between `StationMountHeightBelow` (200 cm) below and `StationMountHeightAbove` (600 cm) above it. `CanMount` also wants a living player character with a PlayerState, not at any helm or other station, a free station on a living ship, and for a turret station a turret that is not wrecked. Since PR #20 it also wants the same team and ships that are not locked by the lobby.

`MountGunner` then:

- cancels the character's active abilities (`CancelPilotAbilities`: beam, boost, hover);
- stops its movement (`DisableMovement`, component tick off) and sets `bIgnoreClientMovementErrorChecksAndCorrection`, so moves the client sent before it heard of the mount are acked instead of corrected;
- attaches it to `HullCollision` at `GetStationSeatRelativeTransform` with its actor collision left on (the passenger path makes the capsule QueryOnly, so it never pushes the hull, while traces, splash and sentinel sweeps still reach it);
- makes it `bAlwaysRelevant` while mounted, fills `StationGunners`, `StationControllers`, `StationAims`, and calls `ClientMountChanged` on the owner. On a team ship this also ends its spawn protection.

**On the gunner's own machine.** `BeginLocalGunner` pushes a gunner input component with `IMC_Airship` (Look, Fire, Aim, Zoom, Exit; the context's other keys are consumed), shows the gunner HUD and sets `bClientIgnoreMovementCorrections`. `TickLocalGunner` traces the camera's aim through `AAirshipPawn::TraceAimPoint` (it ignores the ship, everything attached to it, its riders and every cannonball), turns the barrel at once, and puts the client's copy of the character back on the seat if it drifts more than 5 cm. It sends:

| RPC | Kind | When |
|---|---|---|
| `ServerSetGunnerAim` | unreliable | at most `GunnerAimSendRate` (25) per second, when the aim moved `GunnerAimSendMinDelta` (5 cm), and every `GunnerAimHeartbeat` (0.5 s) |
| `ServerGunnerFire` | reliable | a cannon press, predicted at once (`PredictStationFire`: recoil and flash) |
| `ServerGunnerTrigger` | reliable | the machine gun's trigger, held or released |
| `ServerRequestDismount` | reliable | F (`IA_AirshipExit`) |

The server ignores an aim point farther than `GunnerMaxAimDistance` (70000 cm) from the seat. Holding Aim narrows the view by `GunnerAimFOVOffset` (-15 deg); the wheel moves the camera arm in `GunnerZoomStep` (75 cm) steps between 0.5 and 1.5 times its length at the mount.

**Cannons with gunners.** Each cannon now reloads on its own (`LastCannonFireTime[4]`, `CannonCooldown` 1.5 s, with 0.1 s of server tolerance for the client's clock). The pilot's broadside (`FireCannons`) fires only the unmanned, loaded cannons of the side, and `MulticastCannonsFired` carries a cannon mask instead of a side. `FireStation` spawns one ball for a gunner's cannon with the gunner as the spec's instigator, so damage numbers and XP go to the gunner while the ship stays the effect causer. A manned cannon tracks its gunner's aim on every machine.

**Leaving.** `DismountGunner(Station, bEject)` clears the station first, then puts the character next to the seat (`CannonExitOffset` (0, 120, 0) inboard for a cannon, `TurretExitOffset` (-150, 0, 0) behind a turret), dropped onto the deck under that point, detaches it, restores its relevancy and its correction flag, turns its movement back on and launches it with the ship's velocity. An eject (ship death, wrecked turret, lethal crew share) adds `EjectUpSpeed` (1200 cm/s) up and `EjectSideSpeed` (600 cm/s) outboard. `UpdateStations` dismounts on its own when the gunner is destroyed, dead, logged out, possessing something else or detached, and ejects when the ship or the turret is destroyed.

**The dismount clock.** A remote gunner sends no moves while mounted, so its next move carries a time stamp from before the mount. Two fixes followed each other:

- `0157ae5` (listen test fix): `DismountGunner` called `ResetPredictionData_Server`, as a new possession does.
- `3a8c89e` (second review): a fresh prediction state starts its copy of the client's clock at 0, and a client stamp more than 120 s above that reads as "a move from before the reset", so a gunner whose clock had passed 120 s walked on their own screen and stood still on the server for up to 2 minutes. Now the state is kept: `ServerTimeStamp` is set to the world time, `ResetForcedUpdateState()` is called and then `ForceClientAdjustment()`. Measured in the listen harness (`T5.8b`, client clock at 127 s): both copies walk 833.6 cm in 1.5 s.

**A gunner killed at the gun.** The seats sit inside the hull's convex collision. `NotifyStationsChanged` binds each gunner's `OnDeathDelegate` on every machine, and `OnStationGunnerDied` calls `KeepCorpseOffHull`, which makes the simulating parts of the body ignore the hull's object type, so the ragdoll does not start inside the simulated hull and kick it.

**HUD.** `UAirshipHUDWidget::SetGunnerStation` puts the widget in gunner mode over the whole viewport: a crosshair, the mark where the gun really points (for a cannon, where its ball comes down at the aim's distance, `GetCannonBallPathPoint`), and a `GunnerPanelSize` (272 x 124) panel with the station label, `LOAD` and `OUT OF ARC` for a cannon or `HEAT`, `OVERHEAT` and the gun's health for a turret, the hull bar and `F  LEAVE`. The pilot's panel gained a `PILOT` row (the pilot's own health, since the on-foot HUD is hidden while flying), a `GUNS` row (both turrets' heat with their health underneath, an X when wrecked, a dot per station) and `MANNED` on a side whose two cannons are manned.

## The machine-gun turrets

`AAirshipTurret` (`Source/Aura/Public/Airship/AirshipTurret.h`) is an actor, not a pawn, that implements `IAbilitySystemInterface` and `IMyCombatInterface`. The ship spawns two of them on the server at BeginPlay (`AAirshipPawn::SpawnTurrets`, off with `bSpawnTurrets`): `TurretClass` (`BP_AirshipTurret`) is spawned deferred at `Mount.Location` in hull space, `InitTurret(Ship, Index, Mount)` runs before `FinishSpawning`, and the turret is attached to `HullCollision` without welding, so its QueryOnly hit box never becomes part of the simulated hull body. A turret whose ship is gone removes itself on its next server tick.

**Mounts** (`UAirshipSettings::TurretMounts`, `FAirshipTurretMount`), on the side edges of the narrow forward deck, a bit behind the small grate near the bow. The yaw is in degrees about hull +Z, 0 = bow, + = toward starboard:

| Turret | Location (hull, cm) | Yaw min / max | Pitch min / max |
|---|---|---|---|
| 0, port (station 4) | (2100, -245, 655) | -110 / +30 | -20 / +40 |
| 1, starboard (station 5) | (2100, 245, 655) | -30 / +110 | -20 / +40 |

So each gun covers its own side from far out to 30 deg across the bow.

**Components.** `Root` (the yaw axis on the deck top), `HitBox` (extent 60 x 60 x 95 at z 95, QueryOnly, WorldDynamic, blocks every channel except Camera and Pawn: gun traces, sentinel bullet traces and cannonballs stop on it, characters walk through it), `BaseMesh` (yaw, `SM_AirshipTurret_Base`), `GunMesh` (pitch, `SM_AirshipTurret_Gun`, at `PivotHeight`), `Muzzle` (at `MuzzleForward` on the gun), `MuzzleFXComponent`, `DestroyedFXComponent`, and its own `UMyAbilitySystemComponent` with a `UMyAttributeSet`, so every damage source of the project can hurt it. The meshes have no collision.

**Tunables** (class defaults, editable on the Blueprint):

| Property | Default | What it does |
|---|---|---|
| `FireInterval` | 0.1 s | 10 rounds a second |
| `SpreadDeg` | 1 | half angle of the cone a round leaves in |
| `Range` | 25000 cm | 250 m |
| `HeatPerShot` | 1/30 | 30 rounds (about 3 s) overheat it |
| `CoolRate` / `CoolDelay` | 0.4 per s / 0.2 s | cooling starts 0.2 s after the last round |
| `OverheatRecover` | 0.35 | an overheated gun fires again at this heat |
| `YawRateDeg` / `PitchRateDeg` | 180 / 120 deg/s | slew rates |
| `ArcToleranceDeg` | 3 | fires only while the aim is within the limits plus this |
| `TurretMaxHealth` / `TurretArmor` | 400 / 0 | set at BeginPlay on the server |
| `BallSweepRadius` | 40 cm | sweep along each round that finds enemy cannonballs |
| `SentinelShotRadius` / `SentinelMaxTargets` | 20 cm / 1 | the capsule query along a round |
| `PivotHeight` / `MuzzleForward` | 150 / 180 cm | from `SourceArt/Airship/turret_dims.json`; `ApplyGeometry` re-applies them at BeginPlay so the Blueprint's values win |
| `LocalCommandTimeout` | 0.25 s | a client's local command counts this long |
| `MuzzleFlashMaxSeconds` | 1 s | the flash is cut this long after the last round |
| `DamageEffectClass` | none | null = `UAirshipDamageEffect` |
| `TracerSystem` / `TracerDataChannel` | none | set on the Blueprint (`NS_AirshipTurretTracer`, `NDC_GunShootHit`) |
| `DestroyedExplosionFX` / `DestroyedExplosionScale` | none / 1 | `NS_FireExplosion` on the Blueprint |

**Ability system.** The turret is an `AActor` with its own ASC, not a part of the ship's: its constructor makes the `UMyAbilitySystemComponent` (replicated, Mixed) and the `UMyAttributeSet`, and the turret is their owner and avatar. `BeginPlay` runs `InitAbilityActorInfo(this, this)` on every machine, and on the server sets `MaxHealth`, then `Health`, to `TurretMaxHealth` and `Armor` to `TurretArmor` as base values. It never gets an ability or an attribute effect, and `GetLevel` returns its ship's level. Its rounds are not its own: each is a spec from the ship's ASC, with the gunner (or the ship) as instigator and the turret as causer (below). A fatal hit calls `Die`, which runs `DestroyTurret` on the server; no XP and no damage numbers. The other actors' setups are on [[Redo3 Ability System Setup]].

**Replication.** `bReplicates`, movement replicated for the attachment, `bAlwaysRelevant`, net update frequency 30, ticks in `TG_PostPhysics` (after the hull has moved, so rounds leave from where the muzzle is drawn). Initial only: `Ship`, `TurretIndex`, `Mount`. Every update: `bDestroyed` (OnRep), `HeatQ` (heat x 255), `bOverheated`, `AimYawQ` and `AimPitchQ` (the server's aim in hundredths of a degree). `GetShip()` falls back to the owner, then the attach parent, while a client's `Ship` reference is not mapped yet.

**Aim (every machine).** `UpdateAim` turns `BaseMesh` (yaw) and `GunMesh` (pitch) toward one of three things: the server's own fresh command; on a client, a fresh local command from `SetLocalCommand` (its gunner, or the pilot's machine for an unmanned turret); otherwise the replicated angles, at twice the slew rate so other machines catch up between updates. `ComputeAimRaw` gives yaw = atan2(Y, X) and pitch = atan2(Z, XY length) from the pivot in the mount's frame (the turret carries the hull's rotation, so the ship's heel is already in it). Beyond the limits the gun waits at the nearest one. Without an aim it rests straight ahead.

**Damage per bullet.** `GetBulletDamage()` = `TurretGunDamageMultiplier` (4, read on every call, so `Aura.Airship.Set Settings.TurretGunDamageMultiplier 10` works at once) x `ReadGunBaseDamage()`. The base is read once: the sum of `GE_GunShootDamage`'s additive `IncomingDamage` modifiers at level 1 (`GetStaticMagnitudeIfPossible`), or `GunDamageFallback` (1) when it cannot be read statically. In the repo the gun does 1 per hit, so a bullet does 4 (measured: 84 damage from 21 bullets). Talal's local `GE_GunShootDamage` is 1000, which makes a bullet 4000 and sinks a 2000-health ship in one hit; PR #20 gives matches fixed ship damage for that reason.

**What a round hits** (`FireOneShot`, server):

1. `BuildShotQueryParams` ignores the turret, its ship, every actor attached to the ship (both turrets, the pilot, the gunners) and the ship's damage riders (`GetDamageRiders`, see [[#Friendly fire inside one ship]]) with whatever they carry.
2. `TraceShotLine` looks past this ship's own cannonballs (up to 4 re-traces). If the line hits another ship's hull over its forward deck, it goes on to that ship's turret behind the hull (`AAirshipPawn::FindTurretBehindHullHit`), because both turrets sit inside the hull's forward-deck convex collision.
3. `FindBallOnShot` sweeps a 40 cm sphere along the line, up to its hit, for enemy balls that are not spent. A ball found takes `ApplyShotDamage(TurretGunDamageMultiplier)` in gun units, so 8 bullets take down a 30-unit ball.
4. Otherwise `ApplyBulletDamage` looks for an ASC on the hit actor or its attach parents, 4 actors deep in all (a weapon on a character, a prop on a ship), skips its own ship, dead targets and (since PR #20) teammates, and applies the spec: from the ship's ASC at the ship's level, instigator the gunner or the ship, causer and source object the turret, SetByCaller `SetDamageByCaller`.
5. The segment from the muzzle to where the round stopped is queued for the sentinels.

**Tracers and prediction.** `DrawTracer` writes one entry (`MuzzlePos`, `HitLocation`) into the gun's `NDC_GunShootHit` channel through the access context, with `bOverrideSystemToSpawn` and `SystemToSpawn = TracerSystem`. It copies `AMechSentinelBulletRelay::ShowBulletsLocal`. A copied system must be written through the gun's own channel, never a new channel, because a copied system's readers still read the original channel. The listen host draws its rounds as it fires them; other machines draw from their own muzzle to each end in `MulticastShots`. The controlling client predicts with `UpdatePredictedFire` (same clock and phase, a local trace, a tracer, no damage) and skips the multicast only while its local trigger is held, so console rounds and the tail after a release still show. The muzzle flash restarts once per batch and is cut `MuzzleFlashMaxSeconds` after the last round.

**Wreck.** At Health 0 `UMyAttributeSet` calls `Die()`, which runs `DestroyTurret()` once: `bDestroyed`, command cleared, Health set to 0, `OnDeathDelegate`, then `PlayDestroyedFX(true)`: the flash stops, `DestroyedFXComponent` (`NS_AirshipTurretFire`) burns until the ship goes, `DestroyedExplosionFX` plays once at the pivot, and `BP_OnTurretDestroyed(bExplosion)` fires. The barrel sags to its lower pitch limit at 30 deg/s. The wreck stays attached and its hit box still stops balls; `IsDead` is true, so sentinel bullets pass it and the hull keeps hits over a wreck. A client that receives the turret already wrecked, or less than 0.5 s after it began play, shows the fire without the explosion. `UpdateStations` ejects the gunner.

**The pilot and the turrets.** `AAirshipPawn::IsDriverTurretArc` is true on the pilot's machine when the camera is within `DriverTurretArcDeg` (50) of the bow and at least one turret is alive and unmanned. Then holding Fire sets `Button_FireHeld` and drives the unmanned turrets at the pilot's aim point (`UpdateLocalTurretCommands` predicts their tracers there), and a press fires no broadside. Outside that arc Fire is the broadside as before. `DriverTurretArcDeg` 0 restores the old behaviour.

## Cannonballs and the ballistic aim

`AAirshipCannonball` came with PR #16; round 2 made it bigger, slower, ballistic and destructible.

| Setting | Before round 2 | Now | Where |
|---|---|---|---|
| `Radius` | 28 cm | 50 cm (a 1 m ball) | `AAirshipCannonball` |
| `GravityScale` | 1.0 | 0.6, replicated once at spawn | `AAirshipCannonball` |
| `MaxLifeSeconds` | 8 s | 10 s | `AAirshipCannonball` |
| `SplashRadius` | 450 cm | 600 cm (falloff to `SplashMinFraction` 0.3 kept) | `AAirshipCannonball` |
| `SentinelHitRadius` | 60 cm | 100 cm | `AAirshipCannonball` |
| `BallMaxHealth` | none | 30 gun units (0 = cannot be shot down) | `AAirshipCannonball` |
| `bSplashWhenShotDown` | none | false (a shot-down ball is defused) | `AAirshipCannonball` |
| `CannonballSpeed` | 12000 cm/s | 7000 cm/s | `AAirshipPawn` |
| `CannonSpawnForwardOffset` | 60 cm | 80 cm, and at least the ball radius + 30 | `AAirshipPawn` |

Unchanged pawn values the aim uses: `CannonballDamage` 60, `CannonCooldown` 1.5 s, `CannonYawLimitDeg` 20, elevation `CannonElevMinDeg` -10 to `CannonElevMaxDeg` 8.5, `CannonSpreadDeg` 0.6, `CannonRecoilImpulseDV` 80 cm/s per cannon.

**The aim.** `ComputeCannonLaunchDir` solves the low arc onto the aim point with the ball's own gravity (world gravity x the ball class's `GravityScale`), and `ComputeCannonAimRaw` turns that into yaw and elevation for firing, barrel tracking and both HUD arc tests. With `bCannonAimLeadShipVelocity` (on), two fixed-point steps on the flight time correct for the velocity the ball inherits at the muzzle (the ship's velocity plus its turn). Out of range the solver returns 45 deg, which is out of arc, and the ball falls short. Level range at the 8.5 deg cap is v^2 sin 17 / g' = 7000^2 x 0.292 / 588 = 244 m.

**Flight.** The ball replicates but its movement does not: every machine flies it with `UProjectileMovementComponent` from the same `LaunchVelocity`, and the server's impact wins. Its sphere is QueryOnly WorldDynamic, blocks Visibility (so guns and turrets can hit it), ignores Camera and overlaps Pawn. The balls of one broadside ignore each other, and the ship's own aim traces look past every ball.

**Hits (server).** `ShouldIgnore` skips the firing ship, everything attached to it, its damage riders, other balls and (since PR #20) its teammates. A blocker stops the ball (`OnProjectileStop`); an overlap stops it only on a GAS actor (a character, the Burrower). `Explode` damages the direct hit with the ship's spec scaled to `CannonballDamage`, then every other GAS actor the `SplashRadius` sphere overlaps, at `60 x lerp(1, 0.3, distance / 600)` (distance to its actor location, clamped to the radius), then queues sentinel sweeps for the next tick (the last bit of the flight and the blast, each sentinel once per ball), sends an unreliable `MulticastImpact`, hides the ball and removes it after `ImpactDestroyDelay` (1 s). A ball whose ship is gone still deals the built-in effect's damage, but not one that needs a source ASC.

**Shot down.** `ApplyShotDamage(DamageUnits, Instigator)` (server) takes gun units off `BallHealth`: 1 per character-gun hit (`UGA_GunShoot::CannonballShotUnits`), `TurretGunDamageMultiplier` per turret bullet. At 0 the ball sets `bShotDown` and `ShotDownLocation`, plays its impact FX, stops (movement tick off, so a hidden ball does not keep falling) and deals no damage. That is replicated state, not a multicast, so every client (late or not) moves its own copy to `ShotDownLocation`, bursts it there and stops it. Client copies of a spent ball also turn their collision off, so a hidden ball does not catch the crosshair at its target.

**Test hook.** `AAirshipCannonball::SpawnTestCannonball(WorldContextObject, BallClass, Location, Velocity, SourceShip, Damage = 60, GravityScaleOverride = -1)` spawns a ball like `FireCannons` without a cannon; with no ship it is harmless but still flies, bursts and can be shot down.

**Measured** (`RESULTS_A.md`, ship parked, PIE at 30 fps): launch 69.98 m/s; aim 150 m off the beam lands 0.9 to 1.4 m from the aim point with a 3.2 to 3.3 m apex after 2.1 s; from a ship at 30 m/s, 1.1 to 2.2 m; aim at 300 m falls 8 to 12 m short; splash 21.4 at 5.51 m (design 21.43); a turret shot a ball down in 0.67 s (7 rounds per gun); a broadside into another ship 4.5 m away cost that ship 120 and the firing ship 0.

## Crew damage

`UAirshipDamageEffect` (from PR #16, unchanged) is an instant `UGameplayEffect` with one Additive modifier on `UMyAttributeSet::IncomingDamage`, magnitude SetByCaller `SetDamageByCaller`. It is the default for hull impacts, console damage, cannonballs, turret bullets and the crew share whenever the pawn's or turret's `DamageEffectClass` is unset.

- `BeginPlay` binds `OnShipHealthChanged` to the ship ASC's Health change. Every drop adds `loss x CrewDamageShare` (0.25) to `PendingCrewDamage` and queues one next-tick `FlushCrewDamage`, because the change fires inside the damage effect's execution and the flush may possess and detach characters. Hits in one frame add up.
- `FlushCrewDamage` collects the pilot and every gunner, skips the dead and anyone without a `UMyAttributeSet` Health, and applies the share as a spec from the ship's ASC (`AddInstigator(ship, ship)`) to each crew member's own ASC.
- A share that would kill puts the member on foot first (`UnboardPilot(true)` or `DismountGunner(Station, true)`), so the normal on-foot death and the GameMode's respawn run instead of a death at the helm or the gun.
- When the ship dies, `EjectCrewAfterDeath` flushes the killing blow's share first, then throws the pilot and every gunner clear. `Aura.Airship.Kill` (`DebugKill`) gives no share (`bSuppressCrewDamage`).
- The boarding snapshot of the pilot's Health and Mana (`SavedPilotHealth`, `SavedPilotMana`) is gone: the values from just before the re-possession are written back after it, so damage taken while flying stays.
- Gunners keep their actor collision, so a splash or a pawn sweep can hit them directly as well; the pilot's collision stays off, so only the share reaches the pilot.

Measured: `Aura.Airship.Damage 100` costs the pilot and a gunner 25 each on both machines; a real swarm of 5 sentinels took 195 from a driven ship in 30 s and exactly 48.75 from its pilot. A 110-health pilot dies when the ship has lost 440 of its 2000, so the pilot's share is what kills first.

## Sentinel bullets on ships and turrets

**Why the swarm could not hurt a ship.** A sentinel bullet's end came from a `Visibility` trace that stopped on the hull, but its hit came from a sphere sweep over `Pawn` object types against player-controlled pawns, and the hull is a PhysicsBody. The fix keeps the Pawn sweep and adds a fallback in `UMechSentinelSwarmSubsystem::TickBullets`: when the sweep finds no player on the stretch, a `Visibility` line over the same stretch (150 cm past the end on arrival, `BulletTargetSlack`) damages the first blocker if it carries `BulletTargetTag` (`MechSentinelBulletTarget`) and is not dead. Untagged blockers do nothing, as before. The bullets themselves are on [[Redo3 Mech Sentinel Updates]].

**Two hooks, so the swarm code knows nothing about airships.** `UAirshipSubsystem::OnWorldBeginPlay` (server) binds both to static functions on `AAirshipPawn`:

| Hook on the swarm subsystem | Bound to | Added in | What it does |
|---|---|---|---|
| `BulletTargetRedirect` | `RedirectBulletHitToTurret` | `d670ae1` | a tagged hit on a hull over the forward deck goes to the living turret behind it (`FindTurretBehindHullHit`) |
| `BulletAimRedirect` | `RedirectBulletAimToTurret` | `7e082ba` | called in `UMechSentinelAttackProcessor`'s ranged branch before the lead: with `SwarmTurretAimChance` (0.25) a bullet at a ship aims at the middle of a random living turret's hit box |

`FindTurretBehindHullHit` traces each living turret's `HitBox` from the hull impact along the shot for up to `TurretHullReach` (2500 cm; a shot from dead ahead enters the forward-deck convex about 10 m in front of the turrets), and only when the impact is no lower than `TurretHullPassMargin` (25 cm) below the turret's deck plane, so the line stays in the open air over the forward deck. The same function serves turret rounds and the character gun.

**Why the aim hook was needed.** The first real-swarm run (2026-11-27) showed turrets 0 and 0: the swarm orbits and aims at the ship's root from at most about 20 m away, and the nearest corner of a turret's hit box is 21.25 m from that point, so no bullet line could cross a turret. With the hook the same run took 15 and 21 from the turrets (about 15 % of the bullets). At that rate 5 sentinels need about 11 minutes for one turret and 30 about 2; the chance is the knob, 0 switches it off.

**Who the swarm shoots.** Targeting did not change: `GatherPlayerTargets` takes each PlayerState's pawn, which is the ship while it is piloted and the gunner's own character while they man a gun. So a parked, empty ship takes nothing (measured 0 in 20 to 30 s), which is what Talal asked for. A gunner on a ship nobody drives is the target: in 22 s of the final run the gunner lost 115.5 (108 direct from 36 hits, 7.5 as the crew share); in the 2026-11-27 run the gunner's turret lost 72 and the ship 13.5. Since PR #20 a team ship carries the tag only while it is driven (`RefreshSentinelBulletTags`, `UMyMatchSettings::bSentinelBulletsHitUndrivenShips` false); a free ship always does, as in PR A.

**Test hook.** `Aura.MechSentinel.TestBullet <FromX> <FromY> <FromZ> <ToX> <ToY> <ToZ> [Damage=3]` (server, non-shipping) fires one deterministic bullet at the default speed (7500 cm/s) and radius (30 cm) with no spread.

The swarm's damage path onto an actor's ASC is described in [[MechSentinel Combat and GAS]].

## The character gun against ships, turrets and balls

`UGA_GunShoot::MyFunc` gained three airship rules (the gun itself is on [[Redo3 Beam and Gun FX]]):

- A hit `AAirshipCannonball` takes `CannonballShotUnits` (1) gun units through `ApplyShotDamage` on the server, unless the shooter rides the ship that fired it.
- A hit on a ship's hull over its forward deck goes on to the turret behind it. The shot's direction comes from `GetShotDirection`: the camera line of the last crosshair hit (`OnServerMouseCursorData` keeps `LastAimTraceStart` and `LastAimImpact`) when that hit is within `SameShotTolerance` (100 cm) of this one, else from the pawn's view.
- Nothing attached to a ship the shooter rides takes damage (`GetShipCarrying`): its turrets and its gunners. The shooter's own hull is still hit, as in round 1.

The merge `8c7e599` brought PR #18 in, which had moved the aim-segment helpers out of `GA_GunShoot` into `UMechSentinelCombatLibrary`; the merge kept only the round 2 helpers (`GetShipCarrying`, `SameShotTolerance`) in `GunShootPrivate` ([[Redo3 Beam Splash]]).

## Friendly fire inside one ship

`AAirshipPawn::IsRiderForDamage` decides whom a ship's own fire spares: a character attached to it (pilot, gunners), standing on it or on something attached to it, or with no movement base inside the hull's own box (turned with the ship) up to `RiderZoneHeight` (400 cm) above it. It replaced the wider passenger zone (the hull's world bounds plus 300 cm) for damage in the 2026-11-25 review, because that zone also spared an enemy jumping or hovering next to the ship. `GetDamageRiders()` lists them from every character in the world. Cannonballs (`ShouldIgnore`), turret rounds (`BuildShotQueryParams`), the ship's aim traces (`TraceAimPoint`) and the character gun all use it. In PR #20 a team ship spares only riders of its own team; a free ship still spares every rider, as in PR A.

## Team matches on top

PR #20 changed this code for team ships; the match itself is on [[Redo3 Matches and Lobby]]:

- `CanMount` refuses the other team's guns and every gun while the lobby locks the ships (`UMyTeamLibrary::CanUseShip`, `AreShipsLocked`).
- `ApplyBulletDamage` spares teammates unless the rules allow friendly fire (`UMyTeamLibrary::IsTeamFireBlocked`), and `IsFriendlyBall` also looks past teammates' balls.
- A turret round on a team ship or its turret deals `UMyMatchSettings::ShipDamageTurretRound` (4) instead of the gun-based bullet; the character gun deals `ShipDamageGunHit` (5) there, through `AAirshipTurret::ApplyTurretDamage` for a turret.
- Each ball carries `SourceTeamId`, stored at spawn, so the rule holds after its ship is gone.
- A new team ship's spawn protection tag (`Airship.State.SpawnProtected`) is put on its turrets' ASCs too.

## Assets

All under `/Game/Assets/MyShip/Drivable/`, made by the editor scripts in `ea3b3a1` (binary assets; the details below come from `NOTES_assets.md`).

| Asset | Made by | What it is |
|---|---|---|
| `Turret/BP_AirshipTurret` | `as_55` | parent `AAirshipTurret`; meshes, `PivotHeight` and `MuzzleForward` from `turret_dims.json`, `MuzzleFXComponent` = `NS_AirshipTurretMuzzle`, `DestroyedFXComponent` = `NS_AirshipTurretFire` at scale 0.3, `TracerSystem` = `NS_AirshipTurretTracer`, `TracerDataChannel` = `NDC_GunShootHit`, `DestroyedExplosionFX` = `NS_FireExplosion`, hit box sized from the base mesh (60 x 60 x 95 at z 95 with these meshes) |
| `Turret/SM_AirshipTurret_Base`, `Turret/SM_AirshipTurret_Gun` | `as_53` | from `SourceArt/Airship/SM_AirshipTurret_{Base,Gun}.fbx`: no collision, Nanite off, every slot `M_AirshipProps`, pivot at the object origin; recoloured in round 3 ([[Redo3 Airship Model and Rig]]) |
| `FX/NS_AirshipTurretMuzzle` | `as_54` | copy of `NS_MuzzleFlash`: shell eject removed, `User.Global Scale` 1.5, plays once, smoke lifetimes capped at 0.5 s |
| `FX/NS_AirshipTurretTracer` | `as_54` | copy of `PS_06_Flipbook_Sprites_my` with its 7500 speed set to 30000 |
| `FX/NS_AirshipTurretFire` | `as_54` | copy of `NS_Fire`, unchanged |
| `FX/NS_AirshipMuzzle` | `as_51` | the cannon muzzle: every emitter now plays once (loop duration 0.2 s), `Blast_Puffs` lifetime 1.2 to 2.2 s cut to 0.5 to 0.85 s with an alpha fade over its age |
| `BP_AirshipCannonball` | `as_52` | class defaults Radius 50, GravityScale 0.6, SplashRadius 600, SentinelHitRadius 100, MaxLifeSeconds 10, BallMaxHealth 30, ImpactFXScale 3; ball mesh scale 1.0 (was 0.56) |

The cannon smoke fix is two layers: the asset (`as_51`, and `as_06` rebuilds keep it) and a C++ cap, `UAirshipSettings::MuzzleFXMaxSeconds` (1 s), which cuts every cannon muzzle component. Measured on the final build: gone 0.87 s after the shot, with or without the cap (the 2026-11-25 run read 0.90 s with it).

While the turret effects were built, the test editor crashed twice on 2026-11-25: the effects script made about 530 Niagara editing calls, each leaking about 25 MB, and took the editor to 16 GB and the Claude app with it. `as_54` was cut to targeted edits and `Docs/Airship/scripts/harness/launch.sh` now starts the editor in its own systemd scope (`MemoryHigh` 12G, `MemoryMax` 13G).

The same editor stage also rebuilt `PA_Airship` and re-baked the hull ink without the five removed deck pieces (`M_AirshipDrivable`, `T_AirshipDrivable_ComicLines`); both are on [[Redo3 Airship Model and Rig]] and the walkable deck on [[Redo3 Airship Flight and Controls]].

## Editor scripts and PIE harness

Everything runs in a separate clone of the project, through an inbox the editor polls, never in Talal's own editor. Every script refuses to change assets while PIE runs, saves only its own assets and prints `PASS / FAIL / WARN / INFO` lines with a JSON report under `Saved/Airship/`.

| Script | Commit | What it does |
|---|---|---|
| `as_51_muzzle_once.py` | `cce5fc1` | `NS_AirshipMuzzle` plays once, shorter puffs with a fade; a library for `as_06`, `as_54`, `as_58` |
| `as_52_cannonball_bp.py` | `cce5fc1` | `BP_AirshipCannonball` round 2 defaults |
| `as_53_turret_import.py` | `cce5fc1` | imports the turret meshes, checks their bounds against `turret_dims.json` |
| `as_54_turret_fx.py` | `cce5fc1` | the three turret Niagara copies |
| `as_55_turret_bp.py` | `cce5fc1` | creates and wires `BP_AirshipTurret` |
| `as_56_reimport_airship.py` | `cce5fc1` | reimports `SK_Airship` keeping `SKEL_Airship` (wheel and bore changes) |
| `as_57_pawn_defaults.py` | `cce5fc1` | resets `BP_AirshipPawn` overrides of `CannonballSpeed`, `CannonSpawnForwardOffset`, `PilotSeatFallback` |
| `as_58_verify_round2.py` | `cce5fc1` | read-only check of the whole round 2 asset state plus a Niagara compile check |
| `as_59_pie_round2.py` (+ `as_59s`, `as_59x`) | `cce5fc1` | standalone PIE harness: smoke, balls, sentinel bullets, crew, stations, turrets, model, boarding, drift, console |
| `as_60_pie_mp_round2.py` (+ `as_60s`, `as_60x`) | `ea3b3a1` | listen server with a client: client gunners, client pilots, crew shares on both machines |
| `as_61_hull_ink.py` | `ea3b3a1` | the drivable hull ink texture and material |
| `as_62_pie_swarm.py` (+ `as_62s`, `as_62x`) | `ea3b3a1` | real Mech Sentinel waves from a temporary wave spawner, no test bullets |
| `as_11`, `as_11a`, `as_11b` | `ea3b3a1` | `PA_Airship` rebuilt from a hull survey |

`cce5fc1` also made `as_30`, `as_43` and `as_45` set `CrewDamageShare` to 0 for their run, since their round 1 checks compare the pilot's health.

Results over time: the standalone harness went from 44 PASS (2026-11-25, after three harness-only fix rounds) to 52 (2026-11-27) to 55 PASS, 0 FAIL, 4 INFO, 13 SKIP on the final build; the listen harness from 38 to 42 to 43 PASS; the real-swarm harness from 17 to 20 PASS. On 2026-11-28 Talal said "do a little less testing", so the final multiplayer run of the round 1 suite was skipped (its paths were not touched by the last two fixes).

## Console commands

Server console unless noted (`RESULTS_A.md` section 6):

| Command | Does |
|---|---|
| `Aura.Airship.Mount <Player> <Station 0-5>` / `Aura.Airship.Dismount [Player]` | man a station of the nearest ship with it free, from any distance / leave it |
| `Aura.Airship.TurretFire <0/1> [X Y Z]` | every ship's unmanned turrets fire at the point (default 100 m ahead of the bow) / stop |
| `Aura.Airship.TurretDamage <0/1> <Amount>` | that turret of every ship takes the damage through its own ASC (400 destroys it) |
| `Aura.Airship.StationFire <Player> [X Y Z] [Seconds]` | that player's cannon fires once, or its turret holds the trigger, at the point |
| `Aura.Airship.Damage <n>` / `Aura.Airship.Kill` | damage every ship (the crew takes its share) / kill them (no share, crew ejected alive) |
| `Aura.Airship.Set Settings.<Name> <Value>` / `Aura.Airship.Get Settings.<Name>` | any `UAirshipSettings` value on this machine, e.g. `Settings.SwarmTurretAimChance 0` |
| `Aura.Airship.Telemetry` | adds a line with unpiloted mode, stations and gunners, turret heat, health and shots, pilot health, cannons ready |
| `Aura.MechSentinel.TestBullet` | one deterministic sentinel bullet (damage 3) |

## Settings reference

`UAirshipSettings` (Project Settings > Game > Airship, `[/Script/Aura.AirshipSettings]` in `DefaultGame.ini`); none of these is owned by a control scheme, so `Aura.Airship.Scheme check` still lists 0 differences for Classic.

| Category | Setting | Default |
|---|---|---|
| Stations | `StationMountDistance` | 350 cm |
| Stations | `StationMountHeightAbove` / `StationMountHeightBelow` | 600 / 200 cm |
| Stations | `CannonSeatOffset` / `TurretSeatOffset` | (-90, 130, 0) / (-100, 0, 0) |
| Stations | `CannonExitOffset` / `TurretExitOffset` | (0, 120, 0) / (-150, 0, 0) |
| Stations | `GunnerAimSendRate` / `GunnerAimSendMinDelta` / `GunnerAimHeartbeat` | 25 per s / 5 cm / 0.5 s |
| Stations | `GunnerMaxAimDistance` | 70000 cm |
| Stations | `GunnerAimFOVOffset` / `GunnerZoomStep` / `GunnerZoomMinScale` / `GunnerZoomMaxScale` | -15 / 75 cm / 0.5 / 1.5 |
| Crew | `CrewDamageShare` | 0.25 (0 = off) |
| Crew | `SwarmTurretAimChance` | 0.25 (0 = off) |
| Cannons | `MuzzleFXMaxSeconds` | 1 s (0 = no cap) |
| Cannons | `bCannonAimLeadShipVelocity` | true |
| Turrets | `bSpawnTurrets` | true |
| Turrets | `TurretClass` | `/Game/Assets/MyShip/Drivable/Turret/BP_AirshipTurret` |
| Turrets | `TurretMounts` | the two mounts above |
| Turrets | `TurretGunDamageMultiplier` | 4 |
| Turrets | `GunDamageEffect` / `GunDamageFallback` | `/Game/Level/GAS/GameplayEffects/GE_GunShootDamage` / 1 |
| Turrets | `DriverTurretArcDeg` | 50 (0 = Fire always fires broadsides) |

The drift and hold settings (category Unpiloted) and the helm reach (category Boarding) of the same round are on [[Redo3 Airship Flight and Controls]].

## Gotchas

- **Gun damage differs by 1000x between trees.** The turret's bullet and the ball's health are tied to `GE_GunShootDamage`; with Talal's local value of 1000 a turret bullet does 4000. Do not run the PIE suites with that value; matches use the fixed values of PR #20.
- **The turrets sit inside the hull's collision** (the forward-deck convex). A trace that stops on the ship over the forward deck must go on through `FindTurretBehindHullHit`. Since `fe154ac` the hull ignores Visibility while `PA_Airship` is the deck, so a line that crosses a turret now reaches its `HitBox` directly; the hand-on still matters for a hit on a deck box, or on the hull of a ship without physics-asset bodies.
- **Sentinel hits cannot run in the turret's tick.** The turret ticks in `TG_PostPhysics`, while a Mass phase may run; sentinel queries are queued to a next-tick timer (turrets and balls alike).
- **A copied Niagara system still reads its original data channel.** Write turret tracers through `NDC_GunShootHit` with `TracerSystem`, never through a channel of their own.
- **Niagara editing calls leak about 25 MB each** in the editor's Python toolset; keep FX scripts targeted and run them in a fresh editor.
- **The wreck keeps its hit box.** Balls still stop on a wrecked turret, but nothing damages it and sentinel bullets skip it.
- **A ball shot down by the gun of its own ship's rider is not counted**, but it still stops the shot (it blocks Visibility).
- **The host's own cannon barrel shows its gunner's aim one frame later** than clients do (cosmetic).

## How it changed

- **2026-11-24: the round 2 asks and the spec.** Talal asked for the turrets, bigger cannonballs, gunner stations, crew and swarm damage, drift after leaving, a character-sized wheel, five deck pieces removed and the smoke gone within 1 s. The thread split it into part A (this page) and part B (lanes, teams, lives, swarm difficulty) and wrote `SPEC_A.md` (decisions D1 to D10) for parallel implementers.
- **2026-11-25 01:28 `d670ae1`: the C++.** `AAirshipTurret` (new), gunner stations on the pawn and the pilot component, crew damage, the sentinel bullet fallback with `BulletTargetTag` and `BulletTargetRedirect`, ballistic cannonballs with health, the gun's cannonball branch, muzzle FX cut after 1 s, drift after leaving the helm ([[Redo3 Airship Flight and Controls]]), boarding from under the hull (`BoardBelowDistance` 1000), and the console commands. The code review of the same day was folded in: `FindTurretBehindHullHit`, `IsRiderForDamage`, the gunner correction flags, spent balls without collision on clients, `KeepCorpseOffHull`, and the drift look-ahead.
- **2026-11-25 01:28 `cce5fc1`: editor scripts and the standalone harness** `as_51` to `as_59`, and the crew share off in the round 1 suites.
- **2026-11-25 01:28 `af2a9e0`: docs.** `SPEC_A.md`, `NOTES_core.md`, `NOTES_turret.md`, `NOTES_combat.md`, `NOTES_assets.md`, `NOTES_blender.md`, renders of the model changes, `CPP_NOTES.md` section 15 and a round 2 section in `HOW_TO_FLY.md`.
- **2026-11-25 01:30 `8c7e599`: merge of redo3 with PR #18 (beam splash)** into the branch; `GA_GunShoot` kept only its two round 2 helpers.
- **2026-11-25: two test editor crashes** from the turret effects script's Niagara calls; the script was made targeted and the editor memory-capped.
- **2026-11-25 13:39 `ea3b3a1`: the editor stage.** The assets saved by `as_51` to `as_58` (muzzle once, cannonball Blueprint, `SK_Airship` reimport, `CR_Airship`, `PA_Airship` with 35 fitted bodies, turret meshes, effects and Blueprint), the listen harness `as_60` and the real-swarm harness `as_62` (written, not yet run), the hull ink fix `as_61`, and `SPEC_B.md` for part B. Standalone 44 of 44 checks passed, listen 38 of 38.
- **2026-11-25 13:39 `0157ae5`: work in progress, not built.** The listen test's fix in `DismountGunner` (`ResetPredictionData_Server` for a remote gunner), and the start of Talal's 11-25 helm rules (helm only at the wheel, exit in place, walk on `PA_Airship`), which set the old board ranges, `BoardBelowDistance` included, to 0. Stopped at the usage limit; the helm work finished in `fe154ac` ([[Redo3 Airship Flight and Controls]]).
- **2026-11-27 23:51 `7e082ba`: deck and swarm fixes, tests pass.** `PA_Airship` rebuilt with the 96-box hull fit, the re-baked hull ink, jumps on a flying deck, passengers no longer shoving the ship, and `BulletAimRedirect` with `SwarmTurretAimChance` 0.25 after the first real-swarm run showed the turrets could never be hit. It also added `TurretMountHeightBelow` (450 cm) so F on the main deck reached a machine gun. Standalone 52 PASS, listen 42, real swarm 17.
- **2026-11-28 06:36 `3a8c89e`: second review fixes.** The dismount clock (state kept, clock brought to now), overlapping deck boxes and 7 prop boxes (35 bodies, 143 boxes), helm reach from the deck actually stood on, a ship removed under its pilot ejects the pilot, and `TurretMountHeightBelow` taken out again: every station uses `StationMountHeightBelow` (200) and the turret deck stays out of reach on foot until the model has stairs. Final runs: standalone 55 PASS, listen 43, real swarm 20.
- **2026-11-28 07:14 `58ff237`: results and media.** `RESULTS_A.md` (every non-PASS with its reason, all measured numbers, known limits, how to test), `HOW_TO_FLY.md`, and seven stills under `round2/media/`.
- **2026-11-28 07:15 `1a1379e`: the PR description** `Docs/Airship/round2/PR_A_BODY.md`.
- **2026-11-28 07:16 to 07:21: PR #19.** Opened from `claude/project-thread-0emzt1` at `1a1379e` (12 commits, 130 files) with the body word for word, merged on Talal's approval as `5d178bf`; the head branch was kept for part B.
- **After this page's commits.** PR #20 (merged 2026-11-28 20:09) added the team rules above; PR #22 (merged 2026-11-29 07:32) added stairs from the main deck to the turret deck and recoloured the turret meshes.

## Threads that worked on it

Three threads worked on what this page describes, oldest first. The airship thread built all of it; the other two opened and merged the pull requests that brought it, and the team rules on top of it, into redo3. The full record of each thread is on [[Redo3 Threads]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29, this page's work 2026-11-24 to 2026-11-28 · branch `claude/project-thread-0emzt1`, PR #19 · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Asked.** On 2026-11-24, as `RESULTS_A.md` lists the asks: two machine-gun turrets in front at 4x or 10x the character gun; bigger cannonballs with projectile motion, health and area damage; cannons any player can man, with the driver firing only the unmanned ones; driver, gunner and ship all taking damage, also from the swarm ("find why it couldn't"); and cannon smoke gone within 1 s. Asked how the swarm should treat ships, Talal answered "no swarms only attack ship when driving".
- **Built.** `SPEC_A.md` (decisions D1 to D10) for parallel implementers, then `d670ae1` (`AAirshipTurret`, the gunner stations on the pawn and the pilot component, the crew share, the sentinel bullet fallback with `BulletTargetTag` and `BulletTargetRedirect`, ballistic cannonballs with health, the gun's cannonball branch, the muzzle FX cap and the console commands), `cce5fc1` (`as_51` to `as_59`), `af2a9e0` (the spec, the part notes and the renders), the merge of PR #18 in `8c7e599`, `ea3b3a1` (the editor stage: the turret meshes, effects and Blueprint, the cannonball Blueprint, `as_60`, `as_61`, `as_62`), `7e082ba` (`BulletAimRedirect` and `SwarmTurretAimChance`), `3a8c89e` (the dismount clock), and `58ff237` and `1a1379e` (the results and the PR body).
- **Reviewed.** The code review of 2026-11-25 was folded into `d670ae1` (`FindTurretBehindHullHit`, `IsRiderForDamage`, the gunner correction flags, spent balls without collision on clients, `KeepCorpseOffHull`, the drift look-ahead); a second review on 2026-11-28 gave `3a8c89e`.
- **Found and fixed.** The swarm could not hurt a ship because its bullets swept only `Pawn` object types and the hull is a PhysicsBody, so a `Visibility` fallback now damages tagged blockers. The bullets could never reach a turret, because the swarm aims at the ship's root from at most about 20 m and the nearest turret corner is 21.25 m from it; the aim hook at 0.25 made the same run hit the turrets for 15 and 21. A remote gunner leaving a gun froze on the server: first `ResetPredictionData_Server` (`0157ae5`), then the state kept and the clock brought to now (`3a8c89e`), after which both copies walk 833.6 cm in 1.5 s. `TurretMountHeightBelow` let F on the main deck reach a machine gun in `7e082ba` and was taken out again in `3a8c89e`.
- **Decided.** A turret bullet is 4x the character gun read from `GE_GunShootDamage`. With Talal's local value of 1000 one bullet does 4000 and sinks a ship, so matches got fixed ship damage in PR #20. The turret deck stays out of reach on foot until the model has stairs (round 3).
- **Problems.** The test editor crashed twice on 2026-11-25: the turret effects script made about 530 Niagara editing calls that each leak about 25 MB, which took the editor to 16 GB and the Claude app with it. The script was cut to targeted edits and the editor now runs under a 13 GB memory cap. On 2026-11-28 Talal asked to "do a little less testing", so the final multiplayer run of the round 1 suite was skipped.
- **Tested.** The standalone harness went from 44 to 52 to 55 PASS (0 FAIL, 4 INFO, 13 SKIP), the listen harness from 38 to 42 to 43, the real-swarm harness from 17 to 20. Measured: a launch at 69.98 m/s landing 0.9 to 1.4 m from an aim 150 m off the beam, a ball shot down by a turret in 0.67 s, 25 to the pilot and to a gunner from `Aura.Airship.Damage 100`, and 195 lost by a driven ship to 5 sentinels in 30 s with exactly 48.75 for its pilot.
- **Published.** PR #19, merged 2026-11-28 07:21 as `5d178bf`.
- **Left open.** The balance numbers are first guesses; Talal's local gun damage; the turret deck reach; the rails and the forward truss without collision; cannon smoke that differs between editor sessions; a gunner killed at the gun on a moving ship staying behind in world space; and nothing tested on StartupMap or with all three crew roles at once ([[#Open items]]).

### Open airship PR A for review

2026-11-28 · PR #19, merged as `5d178bf` · [[Redo3 Threads#Open airship PR A for review|full thread record]]

- **Asked.** By the coordinator: open round 2 part A from `claude/project-thread-0emzt1` with the body committed on the branch and assign Talal; then, on Talal's relayed approval, merge it with a merge commit and keep the head branch, which part B still used.
- **Published.** At 07:16 PR #19, "Airship round 2: turrets, gunner stations, crew and swarm damage, walkable deck" (12 commits, 130 files, no conflicts), with `Docs/Airship/round2/PR_A_BODY.md` word for word as the body once the thread had put back the last line the tool rewrote. GitHub refused the review request because Talal is the PR's author, so Talal was assigned. The thread checked the PR was still mergeable at `1a1379e` (no conflicts, no CI checks, no review comments) and merged it at 07:21 as `5d178bf`, keeping the head branch.
- **For this page.** The body's summary of this work: two turrets at 4x the gun, 10 rounds a second, overheat after about 3 s, 400 health and a burning wreck that throws the gunner off; 1 m balls on a ballistic arc (70 m/s, gravity x 0.6, about 244 m) with a 6 m splash and 30 health; any player mans a free gun with F; a quarter of each hit to the pilot and every gunner; sentinel bullets that hurt ships and turrets. Its tests: `as_59` 55 PASS, 0 FAIL, 4 INFO, 13 SKIP; `as_60` 43 PASS; `as_62` 20 PASS; `as_58` 55 PASS; Control Rig eval 145 of 145; the physics asset 11 PASS and the hull ink 21 PASS.
- **Left open.** The body's limits: Talal's local `GE_GunShootDamage` of 1000, the turret deck 4.2 m above the main deck with no stairs, the rails without collision, the cannon smoke that differs between sessions, and the first-guess balance numbers.

### Open airship PR B for review

2026-11-28 · PR #20, merged as `88ce97f` · [[Redo3 Threads#Open airship PR B for review|full thread record]] · main page [[Redo3 Matches and Lobby]]

- **Asked.** By the coordinator: open round 2 part B (lanes, teams, ship lives, in-level lobby) with the committed body and assign Talal; then, on Talal's request, merge it with a regular merge commit.
- **Published.** Opened at 19:53 from `ac46de3` and merged at 20:09 as `88ce97f`.
- **For this page.** PR #20 put the team rules on this code ([[#Team matches on top]]): `CanMount` refuses the other team's guns and every gun while the lobby locks the ships, turret rounds and cannonballs spare teammates (each ball keeps its `SourceTeamId`), ship damage in a match is fixed (a turret round 4, a gun hit 5), the spawn protection tag goes on the turrets too, and sentinel bullets hit a team ship only while it is driven.

## Artifacts and files

- [[Redo3 Files - Airship Rig and Round 2 Model]]: the round 2 model files, including the hull ink before and after the five deck pieces were removed and the first cannon model.
- [[Redo3 Files - Airship Play Tests and Controls]]: play-test captures and videos of the airship, for the flight and control side this page builds on.

![[redo3_r2a_turrets_firing.jpg]]
*A client gunner on the port machine gun; the turrets and sentinels trading fire over the forward deck (`r2a_turrets_firing.jpg`).*

![[redo3_r2a_gunners.jpg]]
*Gunners at cannon R1 and at the port machine gun, standing on the deck (`r2a_gunners.jpg`).*

![[redo3_r2a_cannonball_arc_splash.jpg]]
*The measured ball paths at 150 m and 300 m, and the splash falloff with the measured point (`r2a_cannonball_arc_splash.png`).*

## Where it lives

| Path | What |
|---|---|
| `Source/Aura/Public/Airship/AirshipTurret.h`, `Source/Aura/Private/Airship/AirshipTurret.cpp` | `AAirshipTurret` |
| `Source/Aura/Public/Airship/AirshipCannonball.h`, `Source/Aura/Private/Airship/AirshipCannonball.cpp` | `AAirshipCannonball` |
| `Source/Aura/Public/Airship/AirshipDamageEffect.h`, `.cpp` | `UAirshipDamageEffect` |
| `Source/Aura/Public/Airship/AirshipPawn.h`, `Source/Aura/Private/Airship/AirshipPawn.cpp` | stations, turret spawning and commands, cannon aim and fire, crew damage, `FindTurretBehindHullHit`, the two redirect functions, `IsRiderForDamage` |
| `Source/Aura/Public/Airship/AirshipPilotComponent.h`, `.cpp` | F, the gunner's input, camera, HUD and RPCs |
| `Source/Aura/Public/Airship/AirshipHUDWidget.h`, `.cpp` | gunner mode, the pilot's `PILOT` and `GUNS` rows |
| `Source/Aura/Public/Airship/AirshipSettings.h` | categories Stations, Crew, Cannons, Turrets |
| `Source/Aura/Public/Airship/AirshipTypes.h` | `EAirshipStation`, station helpers, `Button_FireHeld`, `FAirshipTurretMount`, `FAirshipTurretShot`, `FAirshipTurretCommand`, telemetry fields |
| `Source/Aura/Private/Airship/AirshipSubsystem.cpp` | binds the swarm hooks, console commands |
| `Source/Aura/{Public,Private}/MechSwarm/Core/MechSentinelSwarmSubsystem.*` | `BulletTargetTag`, `BulletTargetRedirect`, `BulletAimRedirect`, `Aura.MechSentinel.TestBullet` |
| `Source/Aura/Private/MechSwarm/Sentinel/MechSentinelCombatProcessors.cpp` | the aim hook call |
| `Source/Aura/{Public,Private}/AbilitySystem/Abilities/GA_GunShoot.*` | `CannonballShotUnits`, `GetShotDirection`, the airship branches of `MyFunc` |
| `Content/Assets/MyShip/Drivable/Turret/` | `BP_AirshipTurret`, `SM_AirshipTurret_Base`, `SM_AirshipTurret_Gun` |
| `Content/Assets/MyShip/Drivable/FX/` | `NS_AirshipTurretMuzzle`, `NS_AirshipTurretTracer`, `NS_AirshipTurretFire`, `NS_AirshipMuzzle` |
| `Content/Assets/MyShip/Drivable/BP_AirshipCannonball` | the cannonball Blueprint |
| `/Game/Assets/Effects/AppreiticeFx/GunShootHit/NDC_GunShootHit` | the gun's tracer channel the turrets write |
| `/Game/Level/GAS/GameplayEffects/GE_GunShootDamage` | the gun damage the turret bullet is read from |
| `SourceArt/Airship/SM_AirshipTurret_Base.fbx`, `SM_AirshipTurret_Gun.fbx`, `turret_dims.json` | turret source meshes and their numbers (round 3 versions in `SourceArt/Airship/r3/`) |
| `Docs/Airship/round2/SPEC_A.md`, `NOTES_turret.md`, `NOTES_combat.md`, `NOTES_core.md`, `NOTES_assets.md`, `RESULTS_A.md`, `PR_A_BODY.md` | spec, part notes, results, PR body |
| `Docs/Airship/CPP_NOTES.md` section 15, `Docs/Airship/HOW_TO_FLY.md` "Round 2" | code overview and the player's guide |
| `Docs/Airship/scripts/ue/as_51` to `as_62`, `Docs/Airship/scripts/harness/launch.sh` | editor scripts, PIE harnesses, the memory-capped editor launch |

## Open items

- **Balance is first guesses:** `CrewDamageShare` 0.25, `SwarmTurretAimChance` 0.25, ball health 30, turret 4x the gun.
- **Talal's local `GE_GunShootDamage` of 1000** makes a turret bullet destroy a free ship in one hit; only team ships in matches have fixed damage.
- **Turret deck reach:** PR A left the turret stations out of reach on foot (4.2 m above the main deck, no stairs). Round 3 added stairs ([[Redo3 Airship Model and Rig]]); the station reach itself (`StationMountHeightBelow` 200) was not changed.
- **Collision gaps:** the rails have no collision and the open truss under the forward deck has no hit box (shots pass through it). The spec's limit that traces at gunners stop on the hull's convex went away when the hull left the Visibility channel (`fe154ac`): shots at a player on deck hit that player, and a gunner on an undriven ship took 36 direct sentinel hits.
- **Cannon smoke differs between editor sessions** (orange-brown puffs, a large grey cloud or only sparks on the same build, never anything at 1.2 s); cause not found, a second broadside in one session was suggested as the test.
- **A gunner killed at the gun on a moving ship** stayed where they died in world space until the disintegration and respawn in the 2026-11-25 run (seen, not fixed).
- **Not tested:** a gunner on a driven ship under the real swarm, all three own-crew roles at once, a client's air jump on a flying deck, anything on StartupMap; the as_45 multiplayer Classic suite was not re-run on the final build.
- **Pre-existing:** "GiveAbility called on the client" errors. `RESULTS_A.md` puts them at a client's re-possession, but in the code they come from `AMyCharPlayer::OnRep_PlayerState` the first time a client sees each player's pawn; a re-possession takes the respawn path and gives nothing ([[Redo3 Ability System Setup#Gotchas]]).

## Related

- [[Redo3 Airship Flight and Controls]]: the pawn, flight model, helm reach, walkable deck, drift and hold, the HUD and the control schemes.
- [[Redo3 Airship Model and Rig]]: the turret meshes, the smaller wheel, the removed deck pieces, `PA_Airship`, the hull ink and the round 3 detail with the stairs.
- [[Redo3 Matches and Lobby]]: teams, friendly fire and fixed ship damage in matches, spawn protection.
- [[Redo3 Ability System Setup]]: the turret's, the ship's and the pilot's ability systems next to the other actors', and who gets XP for which kill.
- [[Redo3 Mech Sentinel Updates]]: sentinel bullets, the orbit and the other swarm changes; [[MechSentinel Combat and GAS]] and [[MechSentinel Behaviour and Targeting]] for how the swarm hits and picks targets.
- [[Redo3 Beam and Gun FX]]: the character gun, its tracer channel and damage numbers.
- [[Redo3 Beam Splash]]: PR #18, merged into this branch in `8c7e599`.
- [[Redo3 Engine Tools and Assets]]: other editor tooling and asset work.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]].

[[Redo3 Airship Flight and Controls]] ← → [[Redo3 Airship Model and Rig]]
