↑ [[Redo3 Changes Index]]

# Airship Flight and Controls

AuraRedo3 · redo3 · e4c98b7..58ff237 · 2026-11-23 to 2026-11-28

The airship is a pawn the player's controller possesses: the mech walks up to the steering wheel, presses F, and from then on the keys and the mouse fly a 52 m, 40 t ship. `AAirshipPawn` is a physics body (the hull, `SM_Airship` with 8 convex hulls) that the server pushes around with forces at four thruster pods and two fans, while the rigged `SK_Airship` on top of it turns its wheel, pods, fans and rudder through `ABP_Airship` and `CR_Airship`. The flight model lives in `UAirshipFlightComponent`, getting on and off in `UAirshipPilotComponent` (one on every player controller), the bookkeeping (ship registry, deck passengers, console commands) in `UAirshipSubsystem`, and the HUD in `UAirshipHUDWidget`. Four control schemes are built in, Classic (the first version), Galleon, Sky Racer and Point & Fly, and Point & Fly is the default: the camera's direction is the ship's heading.

The ship came out of the thread that modelled and rigged it in Blender (see [[Redo3 Airship Model and Rig]]). The flying version was built and tested on 2026-11-22. Talal then asked to "do 3 iterations of the controls of the ship and judge a winner and implement it", which gave the three new schemes, an offline flight bench, a PIE harness and three judges; Point & Fly won narrowly. In round 2 (2026-11-25 to 2026-11-28) Talal asked that "the player should only be able to drive mount the ship when close enough to hold steering wheel" and that the character "should keep its position in front of the steering wheel" when leaving, so the helm moved to the wheel, the player now walks on the deck planks instead of an invisible lid, and jumps on a flying deck stay with the ship. The turrets, gunners and crew damage of the same round are on [[Redo3 Airship Turrets and Crew]].

State now (origin/redo3): merged as PR #16 (`615ab3a`, 2026-11-23 12:35) and PR #19 (`5d178bf`, 2026-11-28 07:21). PR #20 later added team lanes and lane assist ([[Redo3 Matches and Lobby]]) and PR #22 stairs to the forward deck. Everything was tested in scripted PIE runs (standalone and a listen-server client at 100 ms); Talal said he would play it himself in PIE. Known limits: no scheme menu in game, the client view judders a little at 100 ms, and getting aboard means hovering and boosting up to a deck at least 12.5 m above the ground.

## Mind map

```mermaid
mindmap
  root((Airship Flight and Controls))
    Pawn
      AAirshipPawn
      Hull with 8 convex hulls
      SK_Airship on top
      Camera boom 65 m
      Health 2000
    Ability system
      Own ASC and UMyAttributeSet
      InitAbilityActorInfo in BeginPlay
      Refresh on possession
      No abilities
      Health set directly
      Pilot ASC stays on the PlayerState
    Flight model
      UAirshipFlightComponent
      Four thruster pods
      Two fans and a rudder
      Altitude hold and floor
      Grip and drift
      Boost fuel
      Wind
    Network
      Server owns the physics
      Unreliable input RPC
      RepInput for the looks
      ForceNetUpdate every frame
    Control schemes
      Classic v1
      Galleon
      Sky Racer
      Point and Fly default
    Point and Fly
      Camera yaw is the heading
      Broadside mode on RMB
      Gun lock while Fire is held
      Parked free look
    Judging
      Offline flight bench
      PIE harness as_50
      Course videos
      Three judges
    Helm and deck
      UAirshipPilotComponent
      F at the wheel
      Leave in place
      Planks of PA_Airship
      Deck passengers
      Deck jumps
    Nobody at the helm
      Drift at 2.5 m per s
      Hold the spot
      Coast
    Not your character
      GA_GunShoot
      Mouse cursor task
      XP while flying
      FOV setting
    Assets and settings
      UAirshipSettings
      IMC_Airship
      L_AirshipTest
      ABP_Airship and CR_Airship
      UAirshipHUDWidget
```

## How it works

```mermaid
flowchart TD
  T["AAirshipPawn::Tick, TG_PrePhysics"] --> LC{"Pilot's own machine?"}
  LC -- yes --> GI["GatherLocalInput: keys, camera, scheme"]
  GI --> SLI["Flight SetLocalInput"]
  SLI --> RPC["ServerSetPilotInput, unreliable, 30 per s and on change"]
  SLI --> UF["UAirshipFlightComponent::UpdateFlight"]
  LC -- no --> UF
  UF --> SEL["SelectControls: local, ServerInput, debug or neutral"]
  SEL --> SV{"Server?"}
  SV -- yes --> HD["Point and Fly heading loop writes Steer, RepInput set"]
  SV -- no --> SH
  HD --> SH["ShapeControls: same filters on every machine"]
  SH --> SV2{"Server?"}
  SV2 -- yes --> AF["TraceGround and ApplyForces on the hull"]
  SV2 -- no --> COS
  AF --> COS["UpdateCosmetic: pods, fans, rudder, wheel"]
  COS --> REST["Passengers, cannons, stations, FX, camera, HUD"]
  REST --> NET["Server: ForceNetUpdate while the hull is awake"]
```

```mermaid
sequenceDiagram
  participant C as Owning client
  participant S as Server
  participant Ship as AAirshipPawn
  C->>S: F on IMC_AirshipBoard, ServerRequestBoard
  S->>S: TryUseNearest picks the helm or a free gun
  alt nothing in reach
    S-->>C: ClientUseRefused, since PR 20
  else the helm
    S->>Ship: BoardPilot
    Ship->>Ship: cancel abilities, attach the mech at PilotSeat
    S->>C: Possess the ship, IMC_Airship added
  end
  C->>S: F on IMC_Airship, ServerRequestExit
  S->>Ship: UnboardPilot
  Ship->>Ship: detach on the planks, walking with the ship as base
  S->>C: Possess the mech again, ClientLeftHelm
  C->>C: PlaceLeftPilotLocal
```

1. **Getting the controls.** `UAirshipSubsystem` gives every player controller a `UAirshipPilotComponent` on the server (on login and at `OnWorldBeginPlay`). On the owning client it pushes an input component with `IMC_AirshipBoard` (priority 0). F (`IA_AirshipBoard`) calls `ServerRequestBoard`, and the server's `TryUseNearest` takes the nearest of a helm in reach (`AAirshipPawn::IsWithinHelmReach`) and a free gun station; otherwise nothing happens. Since the team matches of PR #20 the server also answers `ClientUseRefused` (`NothingInRange`, `EnemyShip` or `Locked`), which the HUD shows as a toast.
2. **Taking the helm.** `BoardPilot` (server) cancels the pilot's running abilities, stops and disables the mech's movement, turns its collision off, attaches it to the hull at the pilot seat (`PilotSeatLocal`, the rest position of the `PilotSeat` socket), makes it always relevant, and calls `PC->Possess(Ship)`. On the pilot's machine `UpdateLocalMappingContext` adds `IMC_Airship` at priority 1, over the on-foot `IMC_PlayerMappings` (priority 0), so the same keys fly the ship and no longer fire the mech's abilities. The possession also refreshes the ship's ASC actor info, whose player controller is now the pilot's; the pilot's own ASC stays on their PlayerState with the mech as its avatar ([[#The ship's ability system]]).
3. **Every frame** (`Tick`, in `TG_PrePhysics`), the pilot's machine reads the keys in `GatherLocalInput`. In Point & Fly it also runs `UpdatePointFlyCamera` and packs the camera's yaw into `HeadingTarget`. The result is an `FAirshipPilotInput` (four `int8` axes, a button byte, a sequence number, an aim point and the heading), which `SetLocalInput` keeps for the local simulation and `ServerSetPilotInput` sends to the server (unreliable, 30 times a second plus on every change).
4. **The server picks the controls** in `SelectControls`: the host's own input, the latest `ServerInput` if it is younger than `InputTimeout` (0.5 s) and the ship still has a controller, or neutral controls when nobody flies it. In Point & Fly the server closes the heading loop itself (`ComputeHeadingSteer` against the authoritative hull) and writes the steer. It then copies the controls into `RepInput` (replicated to everyone but the pilot).
5. **Every machine shapes the controls** with the same filters (`ShapeControls`: throttle, boost, lift, steer and strafe time constants), so the wheel, pods and fans move the same way on all screens.
6. **Only the server applies forces.** `ApplyForces` builds the forward, vertical, attitude and yaw commands, mixes them over the four pods (a 3x3 solve for lift, roll and pitch), adds the fans and rudder, lateral grip, strafe, drift, kicks and wind, and applies them as `AddForceAtLocation` at the pods and fans plus a force and torque on the centre of mass.
7. **Replication.** The hull simulates on every machine, but clients have its gravity off while the ship is alive, and the server sends a movement update every frame (`ForceNetUpdate` when `bReplicateEveryFrame` is on and the hull is awake) at `EPhysicsReplicationMode::Default`.
8. **Leaving.** F on `IMC_Airship` (`IA_AirshipExit`) calls `OnExitInput`, which on a client sends `ServerRequestExit` (with `BoardCooldown` 0.5 s). `UnboardPilot` re-possesses the mech, writes back the Health and Mana it had while flying, and, on a ship whose deck is the physics asset, leaves it standing where it stood at the wheel. The owning client places it the same way in `ClientLeftHelm`. The flight component is told the exit speed and heading so the empty ship drifts or holds.

## The pawn and its parts

`AAirshipPawn` (`APawn`, `IAbilitySystemInterface`, `IMyCombatInterface`) is in `Source/Aura/Public/Airship/AirshipPawn.h`. Its parts:

| Part | What it is |
|---|---|
| `HullCollision` (root) | `SM_Airship` with its 8 UCX hulls, simulating physics on every machine, object type PhysicsBody, hidden in game. It ignores Camera (since v1) and, since `fe154ac`, Pawn and Visibility while the physics asset is the deck. `bReplicatePhysicsToAutonomousProxy` |
| `Mesh` | `SK_Airship` (`SKEL_Airship`, `PA_Airship`, `ABP_Airship`), QueryOnly, object type Pawn, blocks Visibility and Pawn: the deck you walk on and the target shots hit |
| `CameraBoom`, `Camera` | Arm 6500 (zoom 4000 to 12000 in steps of 800, +1000 on boost), target offset z 900, lag 5, rotation lag 7, no roll, probe 50. FOV 85, +10 with speed, +12 on boost, -15 while aiming. Pitch -60 to 25, default -12 |
| `Flight` | `UAirshipFlightComponent` |
| `Lane` | `UAirshipLaneComponent` (PR #20, [[Redo3 Matches and Lobby]]) |
| GAS | its own `UMyAbilitySystemComponent` and `UMyAttributeSet`, made in the constructor, with the ship as owner and avatar; `InitAbilityActorInfo(this, this)` in `BeginPlay`, no abilities, `MaxHealth` 2000 set on the server ([[#The ship's ability system]]) |
| FX | `ThrusterFX_FL/FR/RL/RR` on the `Thruster_*_Flame` sockets and `TurbineFX_L/R` on `Turbine_*_Exhaust` (Niagara, user parameters `Thrust` and `Boost`) |
| Tag | `UMechSentinelSwarmSubsystem::BulletTargetTag`, so sentinel bullets hit it ([[Redo3 Mech Sentinel Updates]]) |

Network settings: `bReplicates`, replicated movement, `bAlwaysRelevant`, net update 60 per second (minimum 30), rotation sent as short components. Crashes do damage from a closing speed of `ImpactMinSpeed` 400 cm/s, `ImpactDamagePerMS` 6 per m/s above it (276 head-on at 50 m/s), at most `ImpactMaxDamage` 500. `bLimitImpactResponse` caps what a contact can do to the hull in one physics step (no bounce, no sideways kick off a slope, no spin kick), on every machine. A dead ship becomes a wreck for `WreckLifeSpan` 25 s.

`Tick` order: `RecordPreStepState`, `GatherLocalInput` (pilot's machine, alive), on the server the sentinel tag refresh and `Lane->UpdateLane`, `Flight->UpdateFlight`, `UAirshipSubsystem::CheckNewPassengers`, `UpdateCannonAim`, `UpdateStations` (server), `UpdateFX`, `UpdateCamera` (pilot), `UpdateShipHUD`, `UpdateRepMode`, `ForceNetUpdate` (server), and `UpdatePassengerCollision` on clients.

## Flight model

`UAirshipFlightComponent` (`AirshipFlightComponent.h/.cpp`) is a hover model, not an aeroplane. The ship floats on four gimballed thruster pods (`Thruster_FL`, `FR`, `RL`, `RR`; nozzle exits at the `Thruster_*_Flame` sockets) and is driven forward and turned by two fans (`Turbine_L_Rotor`, `Turbine_R_Rotor`) and a rudder. `RefreshActuatorLocations` reads those bone positions from the rig at `BeginPlay`, and `ApplyBodySettings` sets the body: `MassKg` 40000, centre of mass (-170, 0, 0), angular damping 0.5, at most 120 deg/s, CCD on.

What `ApplyForces` does, in order:

1. **Forward**: fans accelerate the ship toward the throttle's speed (`AFan` 1323 cm/s² up to `VTop` 5000; boost `AFanBoost` 1960 up to `VTopBoost` 9600; reverse 490), against drag (`DragC1` 0.05, `DragC2` 3e-6) and a hard cap of 11000. The forward command also sets the pitch lean.
2. **Vertical**: Space and Ctrl command a climb or sink speed (`ClimbRate` 1200, `DescendRate` 1500); let go and an altitude hold keeps the height. A floor keeps the nozzle exits `MinClearance` 400 cm over the ground (`TraceGround`), braking at up to `FloorBrakeAccel` 588.
3. **Attitude**: a quaternion PD toward the lean targets: bank into a turn up to `BankMaxDeg` 18, pitch with acceleration.
4. **Yaw**: a turn-rate command that depends on speed (`YawRateAtRest` 30, `YawRateAtMid` 45 deg/s at 1500 cm/s, `YawRateAtTop` 35 at 4800, 50 while drifting, 25 on boost).
5. **Pod mixing**: the collective lift and the roll and pitch torques are spread over the four pods with a 3x3 solve; each pod gimbals up to `ThrusterGimbalMaxDeg` 5.
6. **Fans and rudder**: fan thrust plus a differential and fan yaw (up to `FanYawMaxDeg` 12) for yaw; the rudder (`RudderAuthority` 0.6) sits inside the yaw loop.
7. **Lateral grip, strafe and drift**: side slip is killed at `GripKlat` 4 up to 2.5 g; strafe at `StrafeSpeed` 1200. X with a turn above `DriftMinSpeed` 800 is a drift; a drift of `DriftBoostMinTime` 1.2 s gives a `DriftBoostDV` 600 kick when it ends.
8. **Kicks and boost**: `BoostFuelMax` 100, drained at 25 per s, refilled at 12 per s after 1 s, at least 20 to start and 10 per start, plus a `BoostKickDV` 400 kick every 1.5 s at most.
9. **Station keeping and wind**: a slow wind sways the ship (`WindLateralAccel` 25 at 0.15 Hz, small roll and pitch), faded out above 3000 cm/s; each ship's wind is seeded from `GetUniqueID() % 97`.

The base values are Classic's (v1). The newer schemes switch on a set of "base fixes" (`controls/BASELINE.md` 4f) that are off by default: `bHullAxisInertia` (v1 read the principal inertia in Chaos order, the largest cause of the 16.5 deg nose dip at full throttle), `bFanTorqueFeedForward`, firmer vertical and hold brakes (`VertBrakeAccel`, `HoldBrakeAccel`, `LiftTauRelease`), `bBrakeHoldLead`, `BrakeFadeSpeed` and `StationKeepGain`. Shared mechanisms such as the steady gun deck (`GunDeckBankScale`, 1 = v1) and the cap on the drift kick (`DriftBoostCapSpeed`, 0 = off) are neutral by default too. `Aura.Airship.Debug 1` draws the forces and ground contacts.

## Input and the network

`FAirshipPilotInput` (`AirshipTypes.h`) is what the pilot sends:

| Field | Meaning |
|---|---|
| `Throttle`, `Steer`, `Lift`, `Strafe` | `int8` axes, -127 to 127 |
| `Buttons` | Boost 1, Brake 2, Aim 4, HasAimPoint 8, Stations 16 (Galleon), FireHeld 32 (round 2: Fire held in the bow arc drives the turrets), Drift 64 (set by the server in an unpiloted ship's neutral input, never taken from a pilot), DriveIntent 128 (PR #20 lane assist) |
| `Seq` | `uint8` sequence; the server drops older packets, with wrap-around |
| `AimPoint` | `FVector_NetQuantize`, where the camera looks |
| `HeadingTarget` | `uint16`: 0 = none, 1 to 65534 = a yaw (Point & Fly) |

The keys (`IMC_Airship`, from `CPP_NOTES.md` section 2):

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Throttle | W / S | left stick Y |
| Steer | D / A | left stick X (dead zone 0.15, exponent 1.6) |
| Lift | Space / Left Ctrl or C | triggers |
| Strafe | E / Q | D-pad left and right |
| Boost | Left Shift | A |
| Brake | X | B |
| Fire | left mouse | RB |
| Aim | right mouse | LB |
| Look | mouse | right stick |
| Zoom | wheel | D-pad up and down |
| Exit (on the ship), Board (on foot) | F | Y |

Server versus client:

- **The server owns the flight.** Only the server runs `ApplyForces`; clients get the hull's transform and velocity by replication. The listen-server host applies its own input directly.
- **The pilot's input is an unreliable RPC** (`ServerSetPilotInput`, sent at `InputSendRate` 30 and on change). A packet that is lost is replaced by the next one; after 0.5 s without one the ship goes neutral.
- **The looks are not physics.** `RepInput` (`COND_SkipOwner`) carries the controls to the other machines, and each one shapes them with the same filters, so the wheel, the pods' gimbals and the fans match without replicating the animation.
- **Clients keep gravity off** on their copy of the hull while it is alive, so it does not sag between updates.
- **One update every server frame.** The MP test on 2026-11-22 found the client's view of the ship juddering; `bReplicateEveryFrame` took the acceleration noise from 10.5 to 2.36. `Aura.Airship.RepMode 1` would use `PredictiveInterpolation`, but that needs Physics Prediction (off in this project): without it the client copies coasted hundreds of metres off, so the code stays on `Default` with a warning.
- **A client pilot's latency** is the round trip plus one send interval. Point & Fly sends an absolute heading rather than a steer value, so lag delays the turn but cannot make it oscillate.

## Control schemes

`EAirshipControlScheme`: Classic 0 ("Classic (v1)"), Galleon 1, SkyRacer 2 ("Sky Racer"), PointFly 3 ("Point & Fly"). `AAirshipPawn::ControlScheme` defaults to `PointFly` and replicates (`OnRep_ControlScheme`). `ApplyControlScheme` first copies every scheme property back from the Blueprint's defaults (the archetype; three X-macro lists, `AIRSHIP_FC_SCHEME_PROPS`, `AIRSHIP_PAWN_SCHEME_PROPS` and `AIRSHIP_BOOM_SCHEME_PROPS`), then applies the scheme's preset, tells the flight component (`SetActiveScheme`), resets the scheme's pilot state and the camera, and relays the HUD out. Classic is the archetype itself, so `Aura.Airship.Scheme check` finds 0 differences from v1.

| | Classic | Galleon | Sky Racer | Point & Fly |
|---|---|---|---|---|
| Idea | v1: W/S throttle, A/D turn, Q/E strafe, the mouse only looks | The captain: W/S ring an engine telegraph and the ship holds the order | An arcade racer on Classic's keys | Look where you want to go |
| Speed | 48 m/s, boost 88 | ASTERN 12, STOP, SLOW 14, HALF 28, FULL 48 m/s | 33 m/s after 2 s, 56 top | 48 m/s, boost 86.9 |
| Turning | A/D, banks | Heavy helm, heels 26 deg, "meet her" on release; X + A/D swings the stern | Up to 50 deg/s; X + A/D drifts and charges a three-tier mini-turbo (3, 5, 7.5 m/s), chained within 2.5 s at +15 % | The camera's yaw; 30 to 45 deg/s, 35 at cruise |
| Camera | Recentres after 1.5 s | Turns with the ship, beam watch past 55 deg, 80 m arm | Chase camera that looks into the turn, 54 m arm | The camera is the heading; zoom 40 to 120 m |
| Course (precise bot) | 59.8 s | 61.0 s | 49.0 s | 58.9 s |
| Brake from cruise | 2.17 s, 39 m | 3.07 s, 57 m | 2.87 s, 72 m | 2.47 s, 57 m |
| Nose dip at full throttle | -16.5 deg | -4.0 | -4.9 | -4.0 |

How to switch: `Aura.Airship.Scheme <0-3>` on the server switches every ship at once and replicates; `ControlScheme` on `BP_AirshipPawn` (Airship > Controls) sets the default; **Set Control Scheme** in Blueprint, server only. There is no menu in game.

## Point & Fly

The default scheme. The camera's direction is the heading: move the mouse and the ship banks, swings round and settles on it. W/S drive, A/D sidestep at 14 m/s (the Steer action feeds the strafe here), Q/E turn the heading with keys, Space/Ctrl climb at 12 and sink at 15 m/s, X brakes, and a brake with a big turn still to come is a brake-drift. Camera pitch only aims; looking down never changes height.

How it is built:

- **Pilot side** (`UpdatePointFlyCamera` in `GatherLocalInput`): turns the camera into a heading target and sends it in `HeadingTarget`. In steering mode the target can run up to `PFHeadingMaxLeadDeg` 150 ahead of the nose, so a full spin of the mouse does not flip the ship at 180 deg. A local `ComputeHeadingSteer` gives the cosmetic steer.
- **Server side** (`UAirshipFlightComponent::ComputeHeadingSteer`): a heading loop on the real hull (`PFHeadingKp` 6.5, lead 0.18 s, slowing over the last 55 deg, dead band 0.25 deg). A heading error of 40 deg or more at speed with X held starts a drift that ends 15 deg before the heading.
- **Preset** (`ApplyPointFlyPreset`): quicker steer and strafe filters (0.1 and 0.12 s), `Kr` 5.5, `StrafeSpeed` 1400 with a 7 deg lean, `Kbrake` 2, `AFan` 1400, a 4 deg pitch lean per g, the base fixes on, and camera recentring off.
- **Broadside mode** (right mouse held): the camera is free, the ship keeps its heading, FOV -15, the deck flattens (bank x 0.4), and Q/E turn the ship under a still camera. Let go and the camera eases back onto the heading (`PFLookReturnTau` 0.22 s).
- **Parked free look**: below `PFParkSpeed` 300 cm/s with none of W/S, A/D, Q/E or Shift held, the mouse only looks around and the heading holds, as on foot. The first of those keys turns the ship to where the camera looks.
- **The gun lock**: in broadside mode with the aim 55 to 150 deg off the bow (`PFArcMinBearingDeg`, `PFArcMaxBearingDeg`), once the aim has been out of the guns' arc for `PFArcLockDelay` 0.25 s and is not coming back, the ship swings at most `PFArcRateDeg` 45 deg/s to keep its beam within 3 deg of the aim, leading by `PFLockLeadTime` 0.6 s. It is armed only while Fire is held or for `PFLockArmTime` 6 s after the pilot's own broadside.
- **HUD overlay**: a second `UAirshipHUDWidget` in overlay mode draws a 24 px "+" for the heading, an 18 px chevron for the bow, an amber line for the turn still to come, the gun ring and brackets, a LOCK tag, a ±180 deg strip at the top in broadside mode, a boarding hint and a "HOLD RMB / LB TO LOOK" hint.

The two follow-ups after the final review (`e3adeba`, 2026-11-23 12:24):

- **F-A, Fire held arms the gun lock.** The lock was armed only for 6 s after a broadside, so a pilot holding Fire while waiting for a reload lost it. Fire is now also bound as a value (`BindActionValue`), and its held value, read on the pilot's machine in `GatherLocalInput`, keeps the lock armed (110 of 110 frames in the PIE check). (`Button_FireHeld` is a later round 2 bit for the turrets, not this.)
- **F-B, a hit keeps the parked free look.** A hit that pushed a parked ship above 3 m/s ended the parked look and turned the ship toward the camera. Once parked it now holds at any speed until a drive key, Aim, or a camera set from outside above the park speed; in the check a ship knocked 24.6 deg turned back to 0.1 deg.

Since round 2, holding Fire with the camera within `DriverTurretArcDeg` 50 of the bow fires the unmanned front machine guns instead of a broadside (see [[Redo3 Airship Turrets and Crew]]).

![[redo3_hud_pointfly_broadside_lock.jpg]]
*Point & Fly in broadside mode: the gun ring, the arc strip at the top and the LOCK tag (`hud_pointfly_broadside_lock.png`, 2026-11-23).*

## Judging the schemes

The schemes were designed against numbers before anyone flew them.

- **Offline flight bench** (`d91215e`, `Docs/Airship/controls/sims`): a Python copy of the flight model (`airship_sim.py`), calibrated against PIE to 2 to 4 digits (`calibrate.py`), with twelve metrics M1 to M12 (`metrics.py`), a gate course of 11 gates (G1 straight, slalom S1 to S5, hairpins H1 and H2, climb C, dive D, finish F; `course.py`), a precise and a sloppy bot, and a 100 ms latency model. Each scheme has a model and checks (`scheme_galleon.py`, `scheme_skyracer.py`, `scheme_pointfly.py`, the `*_checks.py` files, `scheme_template.py`).
- **PIE harness** (`cbd8e76`, `as_50`): 17 runs per scheme on `L_AirshipTest` at a fixed 30 fps, all 17 of 17 OK with no script errors or crashes. `as_50_post` makes the contact sheets and the course videos (`compare_course_2x2.mp4`, `course_pointfly.mp4`). The older harnesses `as_43` and `as_45` were pinned to Classic (`AS43_SCHEME`, `AS45_SCHEME`).
- **Three judges** with one lens each (feel: fun in the hex-path race; compete: the best default for a listen-server racer; newplayer: a player with on-foot habits), on eight weighted criteria: Fun 3, Responsiveness 2, Racing 2, Combat 2, Learnability 2, Latency 1.5, Weight 1, Polish risk 1.

| Judge | Classic | Galleon | Sky Racer | Point & Fly |
|---|---|---|---|---|
| feel | 4.55 | 7.10 | **7.59** | 7.41 |
| compete | 4.48 | 7.10 | 7.10 | **7.55** |
| newplayer | 5.00 | 6.97 | **7.38** | 7.34 |
| Total | 14.03 | 21.17 | 22.07 | **22.31** |

Point & Fly won on the total, although Sky Racer took two of the three first places. What decided it: it flies the same at any ping (the sloppy bot missed 0 gates at 100 ms, against Classic 6 and Sky Racer 3), it is the most forgiving, and it matches the on-foot WASD and mouse controls. Sky Racer was the most fun and 10 s faster on the course, but felt light and had a straight-line snake exploit (77.5 m/s against 56.4). The thread offered Talal Sky Racer as the default; he kept Point & Fly.

Polish after the judging, each change modelled in the bench first:

| Change | What | Effect |
|---|---|---|
| P0 | Point & Fly the default | |
| P1 | `DriftBoostCapSpeed` 4800 | drift-kick snake 71.5 to 48.8 m/s |
| P2 | `GyroYawMax` 1.0, `KrSteady` 5.5, `AlphaYawMaxSteady` 1.5 | overshoot after a fast turn 8.63 to 1.67 deg |
| P3 | `PFParkSpeed` 300 | looking around at a hover turned the ship 111 deg, now 0 |
| P4 | `PFLockArmTime` 6 | the lock swinging the ship on an aim alone, 26.9 deg to 0 |
| P5 | `PFLockLeadTime` 0.45 to 0.6 | the target on the beam in a 100 m orbit |
| P6 | Overlay sizes (24 px cross, 18 px chevron, ±180 strip) | |
| P7 | A boarding hint and a look hint | |
| F1 | Text width at the display's DPI (`MeasureWidthAtScale`) | |

The final play test passed 17 of 17 standalone runs and 9 of 9 with a client pilot at 100 ms, with 0 missed gates. After the follow-ups (`e3adeba`, `e1dbf4a`): 9 of 9 follow-up checks, `as_45` under Classic 22 of 22, `as_43` under Classic 24 of 25 on every run (its `f2_boost_path` misses by 5.35 against a 5.0 limit, a v1 limit).

## Helm, deck and passengers

Round 2 replaced the v1 boarding rule (F within 12 m of the seat, or 4 m of the hull, and from round 2's `d670ae1` also 10 m from under it) with a reach to the wheel. `IsWithinHelmReach`:

1. Still accepts the old ranges through `IsWithinBoardRange` if the settings give them, but `BoardDistance`, `BoardHullDistance` and `BoardBelowDistance` are all 0 since Talal's ask.
2. Takes the feet (the capsule's bottom) in the hull's frame, so a heeled ship still works.
3. Requires them within `HelmReach` 150 cm (flat) of `PilotSeatLocal`, the spot 55 cm behind the wheel, and within `HelmReachHeight` 100 cm of `HelmStandLocalZ`, the height of the surface a pilot stands on there.
4. Refuses feet ahead of the wheel's plane (`Feet.X <= HelmWheelLocal.X + capsule radius`): in front of the wheel does not count.

**The deck is the physics asset.** v1 walked on the hull's convex hulls, an invisible lid 1.2 to 2.9 m above the planks. `UpdateDeckCollision` (at `BeginPlay`) now makes the skeletal mesh's `PA_Airship` the deck when `bDeckOnPhysicsAsset` is on and the asset has bodies: the hull then ignores Pawn and Visibility and the mesh blocks Pawn. Without bodies it falls back to the hull and logs a warning. `PA_Airship` was rebuilt in `7e082ba` (35 bodies, 136 boxes fitted to the deck, rails left open) and again in the second review (143 boxes: deck pieces overlapping by 1 cm so nothing catches on seams, and seven prop boxes `Hull_Props_00` to `06`). That second rebuild is described in `3a8c89e`'s message and notes, but the commit does not contain the `.uasset`; the asset next changed in round 3. Details are on [[Redo3 Airship Model and Rig]].

**Deck passengers.** A character standing on the simulating hull pushed it with its own kinematic body: in v1 testing the ship sank about 18 cm/s under a standing character. `UAirshipSubsystem` keeps a list of passengers: a character the ship claims (`IsPassengerCandidate`: standing on it, attached to it, airborne next to it, or standing on something else inside the hull's box plus 3 m) gets its blocking primitives switched to QueryOnly (`ApplyPassengerCollision`), so movement sweeps still walk on the deck but nothing pushes the ship. It is checked every `PassengerCheckInterval` 0.1 s, on boarding and leaving, and every frame before physics for a character new to the ship's zone (`CheckNewPassengers`, added in `7e082ba`: the mech's `CharacterMesh0` and two jet packs had shoved the ship 3 m down and 5.5 m sideways; now 0.1 cm). `RestorePassenger` gives it back. `RepairPhysicsState` fixes the capsule of an ex-pilot whose physics body was destroyed while its collision was off (v1 fix round 3: it fell through every floor).

**Getting aboard.** A hovering ship keeps its nozzles 4 m over the ground, so the main deck is never lower than about 12.5 m over flat ground (18.7 m in `L_AirshipTest`, 13.6 m for the ship placed in StartupMap). A jump reaches 1.76 m and the air jump 3.5 m. The way up is the mech's hover and boost (Space three times, then Shift + W): 5.4 s from the ground 15 m beside the ship, measured in PIE. The grapple refuses pawns, so it cannot hook the ship. In StartupMap the hex platform `BP_MyHexPlatform1` is 7.9 m from the deck and 3.48 m higher; a running jump from its edge (about 9.8 m of reach for that drop) should land on the deck (worked out, not played).

![[redo3_r2a_helm_on_planks.jpg]]
*Round 2 in PIE: the pilot at the wheel, standing on the planks, and the 140 cm wheel next to the 141.6 cm mech (`r2a_helm_on_planks.jpg`, 2026-11-28).*

## Leaving the helm and the empty ship

`UnboardPilot(bEject)`:

- **Leave in place** (F, on a ship whose deck is the physics asset): the mech is detached at its seat transform, pushed clear of deck bodies (`ClearDeckBodies`), and set to `MOVE_Walking` with the ship as its base, with no launch. The owning client places it the same way in `PlaceLeftPilotLocal` (via `ClientLeftHelm`), so it does not pop.
- **Eject** (the ship dies or is removed, or its damage would kill the pilot): the old v1 exit, `ExitOffset` (0, -250, 0) with a hull trace and a launch at the ship's velocity plus `EjectUpSpeed` 1200 and `EjectSideSpeed` 600. Since `3a8c89e`, `EndPlay` with `Destroyed` ejects the pilot too.
- Either way the mech is re-possessed and its Health and Mana are written back, because `AMyCharPlayer::PossessedBy` would otherwise refill them (re-possession counted as a respawn).

**Nobody at the helm** (`EAirshipUnpilotedMode`, server, `UpdateUnpilotedMode`):

| Mode | When | What |
|---|---|---|
| `Drift` (2) | Left while moving faster than `DriftMinExitSpeed` 100 cm/s | Slows to `DriftSpeed` 250 cm/s and keeps going on the same heading, engines idle; a sweep ahead (`DriftLookAheadTime` 3 s, at least 600 cm) stops it at anything in the way |
| `Hold` (3) | At rest, or after a drift stops (`bHoldWhenUnpiloted`, below `HoldEngageSpeed` 300) | Holds a point and heading with a PD (`HoldKp` 0.4, `HoldKd` 0.8, at most 200 cm/s²) |
| `Coast` (1) | Too fast to hold, no drift asked for | The v1 coast with station keeping |
| `Lane` (4) | A team ship (PR #20) | Flies its lane, see [[Redo3 Matches and Lobby]] |

The drift and hold came in `d670ae1` (D9). They fix what was found after PR #16: a parked ship drifted 4 m and turned 13 deg in 90 s, and hovered 4.5 m up. At the time he said "leave fixes for now"; the anchor fix stayed on a local branch (`airship-anchor-wip`, `1f3d2b7`) and its hold law was reused for D9.

## Jumps on a flying deck

`7e082ba` made jumps on the deck of a moving ship work. Before, a jump at 48 m/s slid 1.7 m on landing and an air jump with a direction key threw the mech off at the ship's speed. In `UMyCharacterMovementComponent`:

- `bStayOnVehicleInAir` (default true) keeps a jump in the ship's frame until it lands or is no longer over the ship.
- `CarriedBaseVelocity` keeps the ship's speed through an air jump, which turns only the relative velocity.
- `SetPostLandedPhysics` takes the base's velocity off on landing.

A jump now lands 1 cm from where it took off. The details are on [[Redo3 Double Jump and Hover]]. A hovering player is not held by the ship and is left behind.

## The ship's ability system

The ship is a pawn, not a character, so it sets up GAS itself, the way `research_cpp.md` section 1 planned it before the build ("like an enemy").

| Question | Answer |
|---|---|
| Built on | `APawn` > `AAirshipPawn` > `BP_AirshipPawn`, with `IAbilitySystemInterface` and `IMyCombatInterface`. Nothing comes from `AMyCharBase`: no startup ability lists, no health bar, no character death |
| ASC and attribute set | `UMyAbilitySystemComponent` "AbilitySystemComponent" and `UMyAttributeSet` "AttributeSet", made in the constructor. The ASC is replicated in Mixed mode, and its `InitializeComponent` registers the set. It is `UMyAttributeSet` and not a set of its own because every damage source writes `UMyAttributeSet::IncomingDamage`, and GAS drops modifiers for a set the target lacks (`research_cpp.md` 1.5) |
| Owner and avatar | the ship itself, for both |
| `InitAbilityActorInfo` | `(this, this)` in `BeginPlay`, on the server and on every client |
| Possession | `PossessedBy` and `UnPossessed` on the server and `OnRep_Controller` on clients call `NotifyControllerChanged`, which calls `RefreshAbilityActorInfo` (`e4c98b7`). The actor info takes the controller from the pawn: the pilot's while someone flies the ship, none otherwise. That is where the damage numbers of the ship's own cannon hits go |
| Abilities | none, ever. Flying, aiming and firing are the pawn's own code on `IMC_Airship` |
| Starting attributes | on the server in `BeginPlay`, as base values with `SetNumericAttributeBase`: `MaxHealth` (2000) first, because `PreAttributeChange` clamps Health to it, then `Health` = `MaxHealth`, then `Armor` (0, the cosmetic block chance). No gameplay effects, so Mana, Strength and the rest stay 0 |
| Level | `ShipLevel` 1, the level of every spec the ship sends and of its turrets. It does not scale the health |
| Damage taken | anything that writes `UMyAttributeSet::IncomingDamage`: the gun, the beam and its splash, projectiles, other ships' cannonballs and turret rounds, sentinel bullets, hull impacts. In a match, spawn protection and the lobby block it. Every loss gives the crew a share ([[Redo3 Airship Turrets and Crew#Crew damage]]) |
| Death | `Die` once on the server: `bIsDead`, the death multicast, a wreck for `WreckLifeSpan`, the crew ejected next tick. No XP (only an `AMyEnemyChar` has a reward) and no damage numbers (the number code needs a character target) |

**The pilot's ASC stays on the PlayerState.** Nothing points the pilot's ability system at the ship. `BoardPilot` first cancels the pilot's active abilities (`CancelPilotAbilities`; passives such as the XP listener keep running) while the mech is still the avatar, because the beam, boost and hover need its controller. While flying, the pilot's ASC keeps the unpossessed mech as its avatar, and the mech has no controller and no PlayerState, which the shared code below guards against. `UnboardPilot` reads the pilot's Health and Mana, re-possesses the mech (its `PossessedBy` sees `bAbilitiesGiven` set and takes the respawn path, which refills both), and then writes them back. The same questions for the Burrower, the mech, the turrets and the sentinels are answered side by side on [[Redo3 Ability System Setup]].

## Playing a pawn that is not your character

The project's code assumed the controller's pawn is the mech, `AMyCharPlayer`. `research_cpp.md` section 3 went through every such place before the ship was built: movement and jump (harmless, they return), the ability keys (the on-foot gun crashed), the full heal on re-possession, the GameMode's respawn watch on the character, a logout while flying (which destroys the ship), the pilot's relevancy, the Burrower and the sentinels retargeting the ship, the ranking freezing, and the edge fog no longer following. Most were handled inside the ship's code (IMC priority, `CancelPilotAbilities`, the Health and Mana write-back, `bAlwaysRelevant` on the pilot). `fedfc4e` changed four shared files:

| Code | Before | After |
|---|---|---|
| `GA_GunShoot::MyFunc` | Only an `AMyCharBase` took the hit | Any GAS actor whose ASC has `UMyAttributeSet`, so the gun damages ships |
| `UAT_SendMouseCursorData::Activate` | Dereferenced the avatar's instigator controller: a crash for an unpossessed pilot | No controller: cancels the ability and ends the task |
| `UMyAttributeSet` `IncomingXP` | Assumed a source character and its PlayerState | Returns without them: XP that arrives while flying is dropped |
| `AMyPlayerController2::TickFieldOfViewSetting` | Applied the FOV setting to the pawn's camera | Skipped while the pawn is an `AAirshipPawn`; the ship applies it to its own camera |

The mech side of this is also on [[Redo3 Mech Character]].

The sentinels pick the player's pawn, so they attack the ship instead of its pilot. That also means a ship nobody drives is no target, while a player at one of its guns is, because a gunner stays in their own character. Round 2 kept this targeting as it was (Talal: "no swarms only attack ship when driving") and changed only how bullets hit ships ([[Redo3 Airship Turrets and Crew]]).

![[redo3_r2a_swarm_driven_ship.jpg]]
*Round 2 in PIE: the sentinel swarm on a driven ship, and a gunner on an undriven ship drawing it (`r2a_swarm_driven_ship.jpg`, 2026-11-28).*

## Rig, FX and HUD

**`UAirshipAnimInstance`** is the parent of `ABP_Airship`. It reads the flight component's cosmetic state (pod gimbals and thrust, fan yaw and thrust, steer, boost) and writes the variables of `CR_Airship` (see [[ControlRig]]) directly by name (`GetPublicVariableByName`):

- Pods: nozzles gimbal up to 5 deg; the nozzle petals flare 6 deg at hover thrust plus 40 per unit above it (-10 to 35).
- Fans: yaw up to 12 deg at 40 deg/s; rotors spin at 300 deg/s at idle plus up to 1500 more with fan thrust (backward on reverse thrust), doubled at full boost.
- Rudder: -25 deg per unit of steer, at most 30.
- Wheel: -270 deg per unit of steer on a spring (omega 6, damping 0.4); it spins at 540 deg/s when the ship dies.
- Cannons slew at 45 deg/s and recoil 45 cm; the searchlights pan 30 deg.

**FX**: `NS_AirshipThruster` and `NS_AirshipFanWash` take `Thrust` and `Boost` from `UpdateFX`. The v1 validation replaced the jets' green `M_Fire` with `M_ExplosionSphere`; the smoke puffs use `MI_Ball_01`.

**`UAirshipHUDWidget`** draws the ship panel with `NativePaint` and no assets: 292 x 136 px at the bottom left (`ShipHUDCornerOffset` 24, 24), with HULL, BOOST in %, speed, ALT (metres above the ground) and the PORT and STBD reload. Galleon adds 78 px (telegraph, speed rule, HELM row), Sky Racer 26 (DRIFT row), round 2 a PILOT and a GUNS row (24 px each) and PR #20 a LANE row. While flying the on-foot `AMyHUD` overlay (`OverlayWidget`) is hidden (`bHideOnFootHUD`).

## Settings and input assets

`UAirshipSettings` (`[/Script/Aura.AirshipSettings]`, Project Settings > Game > Airship), the flight and helm part:

| Setting | Default | Notes |
|---|---|---|
| `AirshipClass` | `BP_AirshipPawn_C` | Set in `DefaultGame.ini` by `90e164b` |
| `SpawnDistance`, `SpawnHeight` | 6000, 1500 | `Aura.Airship.Spawn`: 60 m ahead of and 15 m above player 0 |
| `bAddPilotComponent` | true | A pilot component on every player controller |
| `HelmReach`, `HelmReachHeight` | 150, 100 | First in the `0157ae5` WIP, built in `fe154ac` |
| `BoardDistance`, `BoardHullDistance`, `BoardBelowDistance` | 0, 0, 0 | v1 1200 and 400, round 2 1000 from below; 0 = off |
| `BoardCooldown` | 0.5 | Between F presses |
| `PassengerCheckInterval` | 0.1 | |
| `BoardMappingPriority`, `AirshipMappingPriority` | 0, 1 | `IMC_AirshipBoard`, `IMC_Airship` |
| `DriftSpeed`, `DriftMinExitSpeed` | 250, 100 | Unpiloted drift |
| `bHoldWhenUnpiloted`, `HoldEngageSpeed` | true, 300 | Hold after a stop |
| `HoldResetDistance`, `HoldResetYawDeg` | 2000, 60 | A new hold point after the ship is pushed this far |

The input assets are in `Content/Assets/MyShip/Drivable/Input`: twelve actions `IA_AirshipAim`, `Board`, `Boost`, `Brake`, `Exit`, `Fire`, `Lift`, `Look`, `Steer`, `Strafe`, `Throttle` and `Zoom`, and the contexts `IMC_Airship` and `IMC_AirshipBoard`. `IMC_Airship` must map the same physical keys as the on-foot `IMC_PlayerMappings` so they are consumed; it leaves Escape unmapped so the pause menu still works.

`Config/DefaultGame.ini` (`90e164b`) gained `+DirectoriesToAlwaysCook=(Path="/Game/Assets/MyShip/Drivable")` and the `AirshipClass` line. `Source/Aura/Aura.Build.cs` (`e4c98b7`) added `ControlRig`, `RigVM` and `PhysicsCore` to the private dependencies.

## Test map, harnesses and reports

- **`L_AirshipTest`** (`Content/Assets/MyShip/Drivable/Maps`): a start platform, two cannon target walls, eight floating obstacles (`AS_Obstacle_1` to `8`) and a 20 m thick ground block (`as_22_test_map.py`), with the ship placed at z 1600; it holds 16.19 m and its helm deck is 18.7 m up. `A_Airship_TestSweep` is a test animation of about 11 MB (10.6 MB in v1).
- **Console** (server, not in shipping builds): `Aura.Airship.Spawn`, `Board`, `Exit`, `Damage`, `Kill`, `Set`, `Get`, `Input`, `InputClear`, `Telemetry`, `Scheme`, `Passengers`, plus the gunner commands. `Aura.Airship.Board` takes the helm from any distance.
- **Editor scripts and harnesses** (`Docs/Airship/scripts/ue`, `Docs/Airship/scripts/harness`): Python scripts that build the assets and drive PIE. The v1 ones came in `8f01bca`, `as_50` in `cbd8e76`, round 2's `as_51` to `as_59` in `cce5fc1`.
- **Reports**: `Docs/Airship/reports` (v1), `Docs/Airship/controls/PIE_RESULTS.md` and `RESULTS.md` (schemes), `Docs/Airship/round2/RESULTS_A.md` (round 2). The v1 notes are in `CPP_NOTES.md`; the research in `research_flight.md` and `research_cpp.md`.

v1 on 2026-11-22: the smoke test `as_30` (15 of 15 in the notes, top speed 49.5 m/s, boost 87, a 35.16 deg/s turn), a review that ported the flight model to a 6-DOF Python sim (fixes: the rudder in the yaw loop, tilt-only D terms, a boost start cost, the brake reversing the fans, drift keeping the throttle, the floor measured from the nozzle exits), fix round 2 (QueryOnly passengers, an impact cap, jets off at death, the on-foot HUD hidden), fix round 3 (`RepairPhysicsState`), the validation (HUD tint, jet materials, `PM_AirshipHull` with friction 0.2 and restitution 0.08), and the multiplayer test `as_45` (5 of 5 tests, with the debug input path, `bReplicateEveryFrame` and the RepMode warning as its fixes).

Round 2: the last runs (`3a8c89e`) were `as_59` 55 checks with 0 failures, `as_60` 43/0 and `as_62` 20/0. `as_43` stays 24 of 25, `as_45` under Classic 22 of 22, and under Point & Fly 18 of 22, by design.

## Gotchas

- A scheme switch resets every scheme property to the Blueprint's value and then to the preset. A level instance's override of one of them, or an `Aura.Airship.Set` change, lasts only until the next switch.
- `BP_AirshipPawn` and `L_AirshipTest` do not set `ControlScheme`, so both use the C++ default, Point & Fly.
- `IMC_Airship` only silences the on-foot keys it maps itself. A key added to `IMC_PlayerMappings` and not to `IMC_Airship` fires the mech's ability while flying.
- In Point & Fly, looking around without the right mouse button steers. In a hairpin that costs a gate.
- A gamepad stick resting off centre counts as W or S: the throttle axis has no dead zone of its own.
- `Aura.Airship.RepMode 1` does nothing without Physics Prediction; it logs a warning once and stays on `Default`.
- With `bDeckOnPhysicsAsset` off, or a `PA_Airship` without bodies, the deck goes back to the hull's lid, 1.2 to 2.9 m over the planks. `UpdateDeckCollision` logs a warning, and since `7e082ba` the helm reach is measured from the lid.
- `Content/Assets/MyShip/Drivable` is always cooked, so `L_AirshipTest` and the 11 MB test animation go into packaged builds.

## How it changed

- **2026-11-22 (committed the next day): the flying ship, v1.** Built in a separate clone (`_AirshipWork`, branch `claude/project-thread-0emzt1`) and tested in PIE: the smoke test at 12:26 UTC, a review and three fix rounds, the validation at 15:38 to 16:01 UTC and the multiplayer test at 16:17 to 16:59 UTC. Two ideas that did not last: `PredictiveInterpolation` replication, dropped because the project has no Physics Prediction, and standing on the hull's lid.
- **2026-11-23 01:26 `e4c98b7`: the drivable, possessable airship pawn (C++).** `AAirshipPawn`, `UAirshipFlightComponent`, `UAirshipPilotComponent`, `UAirshipSubsystem`, `UAirshipAnimInstance`, `UAirshipHUDWidget`, `UAirshipSettings`, `AirshipTypes.h` (19 files, 8367 lines), and the three modules in `Aura.Build.cs`.
- **2026-11-23 01:26 `fedfc4e`: guards for a player piloting a pawn that is not their character.** The four shared fixes in [[#Playing a pawn that is not your character]].
- **2026-11-23 01:26 `90e164b`: the Unreal assets, settings and `L_AirshipTest`.** `BP_AirshipPawn`, `ABP_Airship`, `CR_Airship`, the input assets, the Niagara systems, `PM_AirshipHull`, the test map, the `DefaultGame.ini` lines and `M_Airship` saved with `bUsedWithSkeletalMesh`.
- **2026-11-23 01:26 `8f01bca`: editor scripts, PIE harness, test reports and notes.** `Docs/Airship/scripts`, `sims/fix_flight`, `fix2`, `fix3`, the reports and `CPP_NOTES.md`.
- **2026-11-23 01:33: PR #16 opened as a draft** by [[Redo3 Threads#Open airship draft PR|Open airship draft PR]]. GitHub refused Talal as reviewer because he is the author, so he was assigned.
- **2026-11-23 10:35 `12fd70d`: three new control schemes, Point & Fly the default.** Galleon, Sky Racer and Point & Fly in the same classes, the base fixes, the scheme presets and the overlay HUD, with the P0 to P7 and F1 polish.
- **2026-11-23 10:35 `d91215e`: the offline flight bench** (`Docs/Airship/controls/sims`, 33 files).
- **2026-11-23 10:35 `cbd8e76`: the PIE harness for the schemes** (`as_50`, `as_50_post`, the scheme pins in `as_43` and `as_45`).
- **2026-11-23 10:35 `421646d`: how to fly, results, judging and PIE reports** (`HOW_TO_FLY.md` v2, `controls/*.md`).
- **2026-11-23 12:24 `e3adeba`: Point & Fly, Fire held arms the gun lock, a hit keeps the parked free look** (F-A and F-B).
- **2026-11-23 12:24 `e1dbf4a`: PIE harness, `as_43` without the v1 wind sway, `as_45` sets the scheme on both ships** (F-D: `AS43_WIND_OFF`, `AS43_A3_AT_REST`, `AS43_PATH_FROM_SPAWN`; F-E).
- **2026-11-23 12:24 `637edda`: docs follow-up F-A to F-E** (F-C was a tooltip).
- **2026-11-23 12:35: PR #16 merged as `615ab3a`** ("Drivable rigged airship with four control schemes (Point & Fly default)", 13 commits, 247 files) by [[Redo3 Threads#Merge airship and air jump PRs|Merge airship and air jump PRs]] on Talal's "YES and GO". Afterwards the parked ship's drift was found; Talal said "leave fixes for now" and "no need to playtest either, ill PIE", so the anchor fix stayed on the local branch.
- **2026-11-25 01:28 `d670ae1`: round 2, turrets, gunner stations, crew damage, swarm hits, ballistic cannonballs, drift.** The flight parts: drift then hold after leaving (D9) and boarding from under the hull (D8, `BoardBelowDistance` 1000). The rest is on [[Redo3 Airship Turrets and Crew]].
- **2026-11-25 01:28 `cce5fc1`: round 2 editor scripts and PIE harness** (`as_51` to `as_59`).
- **2026-11-25 01:28 `af2a9e0`: round 2 docs** (`SPEC_A.md`, `NOTES_core.md` and the other notes).
- **2026-11-25 13:39 `0157ae5`: WIP, not built.** The first answer to Talal's helm request (the reach, exit at the seat, the physics asset blocking pawns) and a gunner dismount that reset the prediction data. The session stopped at the usage limit; the dismount reset was replaced in `3a8c89e`.
- **2026-11-27 18:53 `fe154ac`: drive only at the wheel, leave the helm in place, walk on the deck planks.** `HelmReach` 150 and `HelmReachHeight` 100, built with the old ranges at 0 (already 0 in the `0157ae5` WIP, which withdrew D8's boarding from under the hull), `ClientLeftHelm`, the hull ignoring Pawn and Visibility, and `GetMoveVelocityAt` in the sentinel combat library following a character's simulating base. Built, not yet played.
- **2026-11-27 23:51 `7e082ba`: deck collision rebuild, hull ink, deck jumps, passenger and swarm-aim fixes; tests pass.** `PA_Airship` refitted (35 bodies, 136 boxes), `M_AirshipDrivable` and `T_AirshipDrivable_ComicLines`, the deck jumps, `IsPassengerCandidate` and `CheckNewPassengers` before physics, the helm reach measured from the deck in use (`HelmStandLocalZ`) with a warning when the asset has no bodies, and `SwarmTurretAimChance` 0.25.
- **2026-11-28 06:36 `3a8c89e`: review fixes.** The gunner dismount keeps the movement prediction clock (a 120 s gap had frozen the gunner), `EndPlay` ejects the pilot, the station reach back to one value, and the tests (among them T8.11, the helm on a ship whose deck is the hull). The message also lists the `PA_Airship` rebuild with overlapping deck seams and seven prop boxes, but the asset is not in the commit.
- **2026-11-28 07:14 `58ff237`: round 2 docs** (`RESULTS_A.md`, `HOW_TO_FLY.md`, the media).
- **2026-11-28 07:21: PR #19 merged as `5d178bf`** ("Airship round 2: turrets, gunner stations, crew and swarm damage, walkable deck", 12 commits, 130 files), opened at 07:16 by [[Redo3 Threads#Open airship PR A for review|Open airship PR A for review]].
- **Later, not this page's commits:** PR #20 (`88ce97f`, 2026-11-28 20:09) added lanes and lane assist, and PR #22 (`493e584`, 2026-11-29 07:32) the stairs to the forward deck.

## Threads that worked on it

- [[Redo3 Threads#Set up Blender MCP and model airship|Set up Blender MCP and model airship]]: built everything on this page in the separate clone: v1, its reviews and tests, the three schemes, the bench, the harnesses, the judging and polish, and round 2.
- [[Redo3 Threads#Open airship draft PR|Open airship draft PR]]: opened PR #16 as a draft with 6 commits and added the line "Rebuilt on redo3 ff9d9b9: build clean, validation play test 25/25 PASS."
- [[Redo3 Threads#Merge airship and air jump PRs|Merge airship and air jump PRs]]: retitled PR #16, gave it the v2 body and merged it as `615ab3a`, then opened and merged PR #17 (the air jump).
- [[Redo3 Threads#Open airship PR A for review|Open airship PR A for review]]: opened PR #19 from round 2's branch and merged it as `5d178bf`.

## Artifacts and files

- [[Redo3 Files - Airship Play Tests and Controls]]: the scheme comparison video `compare_course_2x2.mp4`, `course_pointfly.mp4`, the two Point & Fly HUD captures and the first play test captures (`turn_behind.png`, `death_ground_wreck.png`).
- [[Redo3 Files - Airship]]: the parent folder of the airship's shared files, mostly the model and its renders.

The images on this page are from these files and from `Docs/Airship/round2/media` in the repo.

## Where it lives

| What | Path |
|---|---|
| Pawn | `Source/Aura/Public/Airship/AirshipPawn.h`, `Source/Aura/Private/Airship/AirshipPawn.cpp` (`Tick`, `GatherLocalInput`, `UpdatePointFlyCamera`, `ApplyControlScheme`, `ApplySchemePreset`, `ApplyPointFlyPreset`, `IsWithinHelmReach`, `UpdateDeckCollision`, `BoardPilot`, `UnboardPilot`, `PlaceLeftPilotLocal`, `UpdateRepMode`) |
| Flight model | `Source/Aura/Public/Airship/AirshipFlightComponent.h`, `Source/Aura/Private/Airship/AirshipFlightComponent.cpp` (`UpdateFlight`, `SelectControls`, `ShapeControls`, `ApplyForces`, `ComputeHeadingSteer`, `UpdateUnpilotedMode`, `ServerSetPilotInput`, `NotifyPilotLeft`) |
| Pilot component | `Source/Aura/Public/Airship/AirshipPilotComponent.h`, `Source/Aura/Private/Airship/AirshipPilotComponent.cpp` (`TryUseNearest`, `TryBoard`, `TryExit`, `ClientLeftHelm`, `ClientUseRefused`) |
| Subsystem | `Source/Aura/Public/Airship/AirshipSubsystem.h`, `Source/Aura/Private/Airship/AirshipSubsystem.cpp` (registry, passengers, `SpawnAirshipInFront`, console commands) |
| Rig driver | `Source/Aura/Public/Airship/AirshipAnimInstance.h`, `Source/Aura/Private/Airship/AirshipAnimInstance.cpp` |
| HUD | `Source/Aura/Public/Airship/AirshipHUDWidget.h`, `Source/Aura/Private/Airship/AirshipHUDWidget.cpp` |
| Settings and types | `Source/Aura/Public/Airship/AirshipSettings.h`, `Source/Aura/Public/Airship/AirshipTypes.h` |
| Deck jumps | `Source/Aura/Private/Character/MyCharacterMovementComponent.cpp` |
| Shared guards | `GA_GunShoot.cpp`, `AT_SendMouseCursorData.cpp`, `MyAttributeSet.cpp`, `MyPlayerController2.cpp` |
| Assets | `/Game/Assets/MyShip/Drivable/` (`BP_AirshipPawn`, `ABP_Airship`, `CR_Airship`, `SK_Airship`, `PA_Airship`, `Physics/PM_AirshipHull`, `FX/NS_AirshipThruster`, `FX/NS_AirshipFanWash`) |
| Input | `/Game/Assets/MyShip/Drivable/Input/` (12 `IA_Airship*`, `IMC_Airship`, `IMC_AirshipBoard`) |
| Test map | `/Game/Assets/MyShip/Drivable/Maps/L_AirshipTest` |
| Config | `Config/DefaultGame.ini`, `Source/Aura/Aura.Build.cs` |
| Docs | `Docs/Airship/HOW_TO_FLY.md`, `CPP_NOTES.md`, `research_flight.md`, `research_cpp.md`, `controls/`, `reports/`, `round2/` |
| Bench and harnesses | `Docs/Airship/controls/sims`, `Docs/Airship/sims`, `Docs/Airship/scripts/ue`, `Docs/Airship/scripts/harness` |

## Open items

- No control scheme menu in game; the scheme is a console command or a Blueprint default.
- Point & Fly's brake is softer than Classic's (57 m against 39 from cruise).
- A gamepad stick resting off centre drives the throttle; the throttle axis needs a dead zone.
- The client's view of the ship judders a little at 100 ms; real prediction needs Physics Prediction, which is off.
- No XP while flying: the broadside's kills credit the ship, and the `IncomingXP` guard drops any XP that reaches the pilot. No damage numbers for hits on the ship, because the number code needs a character target ([[Redo3 Ability System Setup#Who gets XP]]).
- The 14 `GiveAbility` client errors seen in the PIE logs were there before the ship.
- `Content/Assets/MyShip/Drivable` is always cooked, so `L_AirshipTest` and the 11 MB `A_Airship_TestSweep` end up in packaged builds.
- The grapple does not hook the ship, and a hovering player is left behind by it. The hover and boost that get a player aboard cost no mana.
- A client's air jump on a flying deck and deck jumps with lag are not tested.
- `as_43` under Classic stays 24 of 25 (`f2_boost_path`, a v1 limit). With the round 2 bow arc on, two Point & Fly follow-up checks (`p4_firehold`, `p4_tap60`) fail by design, because Fire within 50 deg of the bow fires the machine guns.
- The rails have no collision (you can walk off the edge), and the truss under the forward deck has no hit box.
- The running jump from StartupMap's hex platform onto the deck is worked out, not played.

## Related

- [[Redo3 Airship Turrets and Crew]]: the cannons, gunner stations, front machine guns, crew damage and the swarm's hits from the same rounds.
- [[Redo3 Airship Model and Rig]]: `SK_Airship`, `CR_Airship`, `PA_Airship` and the round 3 stairs.
- [[Redo3 Matches and Lobby]]: team ships, lanes and lane assist (PR #20).
- [[Redo3 Double Jump and Hover]]: the jumps and the hover that take a player aboard, and the deck jump fix.
- [[Redo3 Mech Character]]: the player mech the ship has to stand in for.
- [[Redo3 Ability System Setup]]: the ship's ability system next to the mech's, the Burrower's, the turrets' and the sentinels'.
- [[Redo3 Mech Sentinel Updates]] and [[MechSentinel Combat and GAS]]: the sentinel bullets that hit the ship.
- [[Redo3 Grapple Swing]]: the rope that refuses the ship.
- [[ControlRig]]: Control Rig notes.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].

[[Redo3 Menus and Settings]] ← → [[Redo3 Airship Turrets and Crew]]
