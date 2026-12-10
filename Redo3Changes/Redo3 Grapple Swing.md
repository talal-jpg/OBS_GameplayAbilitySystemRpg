↑ [[Redo3 Changes Index]]

# Grapple Swing

AuraRedo3 · redo3 · 157aa06..1853bc6 · 2026-10-07 to 2026-11-25

A Spider-Man style grapple swing for the mech, written as a Gameplay Ability. In the air, the player presses Shift: the ability finds an anchor above and ahead, fires a short hook flight and swings the mech on a rope that keeps its momentum. Letting go gives a vault that depends on where in the arc the player releases, and holding the button lets go at the end of each arc and fires the next web near the top. Talal's ask on 2026-10-07: "make a GameplayAbility similar to spiderman swing, momentum when shooting the grapling hook should be taken into account and swing should be able t control with movement input(not entirely). Largely should be controlled by the dir of the grappling hook pulling character towards itself and centrifugal force being applied. Keep all the logic for the ability inside the gameplayAbility. and account for multiplayer replication."

There are two versions. `GA_GrappleSwing` (v1) was built first and is kept untouched. Talal then asked to "make it better than it already feels, leave this one as it is, make a GA_GrappleSwing2", and `UGA_GrappleSwing2` is the one the mech uses. It is Local Predicted: the swing runs inside the CharacterMovementComponent as a custom root motion source, so it is predicted, replayed and checked by the server like normal movement. The detailed reference is `Docs/GA_GrappleSwing2.md` in the repo (mind map, state machine, flows, full tuning list), also published as [[Redo3 Artifact - GA_GrappleSwing2]] and [[Redo3 Artifact - GA_GrappleSwing2 Map]]. This page summarises it and adds what changed after it was written.

State now (origin/redo3): shipped and in use through the Blueprint child `GA_BPGrappleSwing2` on `Input.Shift`. It only starts while falling, and `GA_Boost` only starts on the ground, so one Shift press starts only one of them. Since `8743374` (2026-10-18) `FindAnchor` uses the mech's facing direction in place of its velocity. In the code that makes the fan of search rays always follow the camera and switches off two velocity-based parts of the search, which the docs still describe the old way (see [[#Search direction]]). The Blueprint now overrides the grapple range to 2000 and the aim assist cone to 339.5 degrees. How the mech is animated while swinging is on [[Redo3 Mech Swing Animation]].

Two later changes came from other threads. Since PR #17 (`d935af6`, 2026-11-23) hanging on the rope gives the mech's air jump back, so letting go always leaves one air jump ([[Redo3 Double Jump and Hover]]). Since PR #20 (`1853bc6`, merged 2026-11-28) the same press with the crosshair on an airship reels the player onto its deck in a match, through a second root motion source with a moving anchor ([[#Ship hook reel]]); it is built and compiled but has not run in PIE. The swing itself was never reported as play-tested in a real client and server session: the PR #17 tests grappled a test slab in PIE (standalone and listen server), but only to check the air jump and its montage. A pull-in mode for targets below the feet was agreed on 2026-11-27 and not built.

## Mind map

```mermaid
mindmap
  root((Grapple Swing))
    Version 1
      UGA_GrappleSwing kept untouched
      One crosshair trace
      FRootMotionSource_GrappleSwing
      Pull, steer and rope stiffness
      Launch 350 up on release
      GA_GrappleSwing Blueprint
    Version 2 pieces
      UGA_GrappleSwing2, Local Predicted
      FRootMotionSource_GrappleSwing2
      FRootMotionSource_GrappleReel2
      Target data sent once
      FGrappleSwing2Tuning
      Ability states Idle to Rejected
      Nine end reasons
    Activation
      Falling only, owning client
      Hover is flying, not falling
      GA_Boost on the ground only
      Air jump back on the rope
    Anchor search
      FindAnchor on the owning client
      Crosshair ray
      Aim assist cone, two rings
      Fan of 3 yaws by 3 elevations
      EvaluateHit rejects and scores
      Crosshair stickiness 0.15
      WorldDynamic for hex platforms
      bDrawDebug diagnostics
    Search direction
      Velocity above 400 at first
      Camera always in 2dedc85
      Velocity unless against the view
      Facing direction since 8743374
      Fan now follows the camera
      Path spline lines in chat only
    Look-direction attach
      AgainstMotionDir in the target data
      AttachRedirect turns the speed
      Scale 0.4 and floor 900
      Behind the player 69 to 6 percent
      Checked in simulation only
    Swing simulation
      Travel phase, no output
      Attach keeps the momentum
      Substeps of 1/120 s
      Rope pulls only when taut
      Slack and catch
      EvaluateEnds in a fixed order
      Release vault by arc position
      Auto release and chaining
    Networking
      ServerValidate tolerances
      Same move on both machines
      Release as a source time
      Corrections replay the server state
      SerializePackedVector needs NetCore
      Rope cue and ForceNetUpdate
    Ship hook reel
      Part B7 of PR 20
      IsShipHookOn and bGrappleShips
      EvaluateShipHit
      FindShipDeckTarget
      Moving anchor A of t
      Arrived, JumpReleased, Timeout
      ServerValidateReel
      NotifyIncomingReel holds the lane
      CheckReelOnServer and DropReel
    Blueprint
      GA_BPGrappleSwing2 on Input.Shift
      Granted by BP_MyCharMech
      Range 2000
      Aim cone 339.5
    Readouts
      GetGrappleSwing2State
      GetGrappleSwing2Phase
      Reel phase reads minus 1
      Rope visual from the hand socket only
    Key tuning
      Class Defaults of the Blueprint
      SharedTuning copied once
      Gravity 2 down, 1.3 up
      IdealRopeLength 1300
      HookSpeed 15000
    Classes
      UMyGameplayAbility base
      UGA_GrappleSwing2 and UGA_GrappleSwing
      Three root motion sources
      Target data and tuning structs
      UMyCharacterMovementComponent
      AMyCharPlayer swing phase
      AAirshipPawn and match rules
    Threads
      Spider-Man grapple swing ability
      Hex platform and bridge minimap
      Count PCG spline sample points
      Unpushed commits count
      Set up Blender MCP and model airship
      Push local changes to GitHub
      Add double jump before hover mode
      Merge airship and air jump PRs
      Open airship PR B for review
    Gotchas
      Hex platforms are WorldDynamic
      Path spline exists on the server only
      Tuning edits at runtime do nothing
      Space on the rope lets go
      Server does not check falling
    Open items
      Collapsing anchor tile
      No real client and server test
      Cone of 339.5 degrees
      No rope cue asset
      No grappling tag
      AI finds no anchor
      Backup copies in the source
      Pull-in mode planned
      Ship hook not run in PIE
```

## How it works

```mermaid
flowchart TD
  IN["Input.Shift pressed or held"] --> CAN{"CanActivateAbility: falling and gate clear?"}
  CAN -- "on the ground" --> BOOST["GA_Boost takes the press instead"]
  CAN -- "in the air" --> ACT["ActivateAbility: State Searching, Poll every tick"]
  ACT --> SHIP{"Ship hook on and crosshair on a ship?"}
  SHIP -- "EvaluateShipHit passes" --> TSA
  SHIP -- "no" --> FIND["FindAnchor: crosshair ray, aim assist cone, fan rays"]
  FIND --> EVAL["EvaluateHit: object type, range, height, rope line of sight, surface, floor clearance"]
  EVAL -- "nothing valid" --> RETRY["retry every SearchInterval 0.05 s while held"]
  RETRY --> FIND
  EVAL -- "best scored anchor" --> TSA["TrySearchAndAttach: CommitCheck, target data, CommitAbility"]
  TSA --> SS["StartSwing: apply the swing source or the reel source, add rope cue"]
  TSA -- "remote client" --> SRV["Server: OnServerHookData, ServerValidate, StartSwing"]
  SS --> TRAV["Travel phase: hook flies 0.06 to 0.16 s, normal falling runs"]
  TRAV -- "ship reel" --> REEL["FRootMotionSource_GrappleReel2: reel onto the deck until Arrived, JumpReleased or Timeout"]
  REEL --> FIN
  TRAV -- "swing" --> ATT["AttachRedirect: keep momentum, turn toward the view if shot against the motion"]
  ATT --> SWING["Swing phase: pendulum substeps on every move"]
  SWING --> ENDS["EvaluateEnds: release, jump, timeout, too close, snapped, landed, auto release"]
  ENDS --> FIN["Finish: CMC keeps the end velocity"]
  FIN -- "auto release with the button held" --> ACT
```

1. `UGA_GrappleSwing2::CanActivateAbility` refuses while `bBlockUntilRelease` is set (the re-fire gate) and, on the locally controlled machine only, while the `UCharacterMovementComponent` is missing or not `IsFalling()`. Hovering with `GA_JumpHover` is `MOVE_Flying`, so it does not count as falling. The server does not check, because it can still be one move behind the client's jump.
2. `ActivateAbility` copies the `Swing` tuning into a shared read-only `SharedTuning` on the first activation, sets `State = Searching` and starts `Poll` on the next tick. On the server for a remote client it only binds the target data and `GameCustom1` release delegates and waits.
3. On the owning client `TrySearchAndAttach` calls `FindAnchor`. If nothing is found and `bSearchWhileHeld` is true (default), it retries every `SearchInterval` (0.05 s).
4. When the ship hook is on, `FindAnchor` first casts one crosshair ray for an airship, and a valid ship wins at once ([[#Ship hook reel]]). Otherwise, or when the ship is refused, it casts a crosshair ray, two rings of `AssistRaysPerRing` (6) aim assist rays and a fan of 3 yaws x 3 elevations on `GrappleTraceChannel` (Visibility), up to `MaxGrappleDistance` (C++ 4000, Blueprint 2000). `EvaluateHit` rejects and scores each hit, and the crosshair hit wins if it is within `CrosshairStickiness` (0.15) of the best score.
5. With an anchor, `CommitCheck` (cost and cooldown), then one `FGameplayAbilityTargetData_GrappleSwing2` goes to the server inside a scoped prediction window, `CommitAbility` runs predicted, and `StartSwing` applies the root motion source and adds the looping `GameplayCue.GrappleRope` cue.
6. The source starts in the Travel phase and outputs nothing while the hook flies (`TravelTime` = distance / `HookSpeed` 15000, clamped to 0.06 to 0.16 s). On the attach move `AttachRedirect` reads the CMC velocity once and turns it into the start of the arc.
7. In the Swing phase the source owns the velocity: gravity (x2 falling, x1.3 rising), drag, input pump, brake and steer, a rope that only pulls, reel-in through the bottom of the arc. `EvaluateEnds` checks once per move whether the swing is over.
8. `Finish` outputs the end velocity on the last move, and the CMC removes the source with `MaintainLastRootMotionVelocity`, so the mech carries that speed into normal falling. After an auto release with Shift still held, the ability ends and the held button fires the next web.
9. For a ship, `StartSwing` applies `FRootMotionSource_GrappleReel2` in place of steps 6 to 8: after the same hook flight it pulls the player toward a deck point that moves with the ship and drops them onto the deck. Letting go of Shift does not end a reel; jump does.

### Client and server

```mermaid
sequenceDiagram
  participant C as Owning client
  participant S as Server
  participant O as Other clients
  C->>C: FindAnchor and CommitCheck
  C->>S: Target data once with SwingId, Anchor, StartLocation, ClientStartTime, TravelTime, floor, ChainCount, AgainstMotionDir
  C->>C: CommitAbility and StartSwing, rope cue predicted
  S->>S: ServerValidate, CommitAbility, StartSwing with the clock at ClientStartTime
  alt validation fails
    S-->>C: GenericSignalFromServer
    C->>C: OnServerRejected removes the source and the cue
  end
  C->>S: Button up sends a GameCustom1 payload with the end time on the source clock
  S->>S: OnServerReleasePayload clamps the time, both finish on the same move
  S-->>O: Replicated movement and the rope cue
```

- Both machines build the source only from the target data plus the shared tuning, so the tuning is never sent.
- The release is not "stop now" but "stop at source time T". The server clamps T between its own source time and `MaxReleaseLead` (1 s) after it and ignores a payload for another `SwingId`.
- For a ship reel the same target data also carries `bShipReel`, `AnchorActor` (the ship, through the package map), `TargetHullLocal` and `AnchorVelocity`, and these extra fields are only serialized when `bShipReel` is set. After the usual start location check the server checks them in `ServerValidateReel` instead of the swing's anchor checks ([[#Ship hook reel]]).
- Simulated proxies do not run the swing simulation; they see replicated movement and the cue. For animation they get the swing phase from the server through `ReplicatedSwingPhase` ([[Redo3 Mech Swing Animation#Other players' swings]]).

## Class structure

Everything the swing needs lives in two headers, `GA_GrappleSwing2.h` (v2, with the ship reel) and `GA_GrappleSwing.h` (v1). The movement component, the character and the airship only hold the few hooks the swing reads or calls. Members shown are the ones this page talks about; `GA_GrappleSwing2.h` alone is about 1,080 lines.

### The abilities and their root motion sources

```mermaid
classDiagram
  direction TB
  class UGameplayAbility {
    <<engine>>
  }
  class UMyGameplayAbility {
    +FGameplayTag InputTag
  }
  class UGA_GrappleSwing2 {
    +float MaxGrappleDistance
    +float AimAssistConeDeg
    +float IdealRopeLength
    +float HookSpeed
    +float MaxShipHookDistance
    +bool bShipHookOwnTeamOnly
    +FGameplayTag RopeCueTag
    +bool bDrawDebug
    +FGrappleSwing2Tuning Swing
    -EGS2AbilityState State
    -TSharedPtr~FGrappleSwing2Tuning~ SharedTuning
    -TWeakObjectPtr~AAirshipPawn~ ReelShip
    +GetGrappleSwing2State(Character, OutAnchor, OutRopeLength, bOutTaut) bool
    +GetGrappleSwing2Phase(Character, OutPhase) bool
    +CanActivateAbility() bool
    +InputReleased()
    #ActivateAbility()
    #EndAbility()
    -FindAnchor(OutBest) bool
    -EvaluateHit(Hit, bCrosshair, bFanRay, Ctx, Out) bool
    -TrySearchAndAttach()
    -StartSwing(Data, bServerForRemote)
    -OnServerHookData(DataHandle, ApplicationTag)
    -ServerValidate(Data) bool
    -OnServerReleasePayload()
    -OnServerRejected()
    -Poll()
    -EvaluateShipHit(Hit, Ship, Ctx, Out) bool
    -FindShipDeckTarget(HullComp, AimPoint, OutTargetLocal) bool
    -ServerValidateReel(Data) bool
    -CheckReelOnServer(Reel) bool
    -DropReel(Reel, Why)
  }
  class UGA_GrappleSwing {
    +float MaxGrappleDistance
    +float MinAnchorHeight
    +float PullAcceleration
    +float ReleaseUpBoost
    +FGameplayTag RopeCueTag
    +bool bDrawDebugRope
    -TraceForAnchor(OutAnchor) bool
    -StartSwing(InAnchor, StartLocation)
    -StopSwing()
    -OnInputReleased(TimeHeld)
    -OnMovementModeChanged(Character, PrevMovementMode, PreviousCustomMode)
  }
  class GA_BPGrappleSwing2 {
    <<Blueprint>>
    InputTag Input.Shift
    MaxGrappleDistance 2000
    AimAssistConeDeg 339.5
  }
  class FRootMotionSource {
    <<engine>>
  }
  class FRootMotionSource_GrappleSwing2 {
    +uint16 SwingId
    +FVector Anchor
    +TSharedPtr~FGrappleSwing2Tuning~ Tuning
    +float TravelTime
    +FVector AgainstMotionDir
    +EGS2Phase Phase
    +EGS2EndReason EndReason
    +float EndTime
    +float RopeLength
    +float AttachArcAngle
    +FVector SwingVelocity
    +PrepareRootMotion(SimulationTime, MovementTickTime, Character, MoveComponent)
    +NetSerialize(Ar, Map, bOutSuccess) bool
    +MatchesAndHasSameState(Other) bool
    +UpdateStateFrom(Source, bMarkForSimulatedCatchup) bool
    -AttachRedirect(InVelocity, Ctx) FVector
    -Substep(X, V, L, H, LGround, Ctx) bool
    -EvaluateEnds(V, Elapsed, Ctx) bool
    -Finish(VOut, Reason, Ctx) bool
  }
  class FRootMotionSource_GrappleReel2 {
    +FVector AnchorStart
    +FVector AnchorVelocity
    +float ReelSpeed
    +float ArriveDistance
    +float MaxReelTime
    +TWeakObjectPtr~UPrimitiveComponent~ Hull
    +FBox DeckBoxLocal
    +EGS2Phase Phase
    +EGS2EndReason EndReason
    +GetAnchorAt(Time) FVector
    +PrepareRootMotion(SimulationTime, MovementTickTime, Character, MoveComponent)
    -VelocityAt(X, Time, Up) FVector
    -IsOnShip(Character, MoveComponent, X, HalfHeight) bool
    -Finish(VOut, Reason, MoveComponent, T1, bJump)
  }
  class FRootMotionSource_GrappleSwing {
    +FVector Anchor
    +float RopeLength
    +float PullAcceleration
    +float RopeStiffness
    +float MaxSwingSpeed
    +PrepareRootMotion(SimulationTime, MovementTickTime, Character, MoveComponent)
  }
  class FGameplayAbilityTargetData {
    <<engine>>
  }
  class FGameplayAbilityTargetData_GrappleSwing2 {
    <<USTRUCT>>
    +uint16 SwingId
    +FVector Anchor
    +FVector AnchorNormal
    +FVector StartLocation
    +float ClientStartTime
    +float TravelTime
    +float FloorHeight
    +uint8 ChainCount
    +FVector AgainstMotionDir
    +uint8 bShipReel
    +TWeakObjectPtr~AActor~ AnchorActor
    +FVector TargetHullLocal
    +FVector AnchorVelocity
    +NetSerialize(Ar, Map, bOutSuccess) bool
  }
  class FGrappleSwing2Tuning {
    <<USTRUCT>>
    +float MaxSubstepDt
    +float GravityScaleDescending
    +float GravityScaleAscending
    +float MinRopeLength
    +float CatchEnergyRetention
    +float AgainstMotionSpeedScale
    +float AutoReleaseAngleDeg
    +float MaxSwingDuration
    +bool bJumpReleases
    +TArray RopeObjectTypes
    and 60 more settings
  }
  class EGS2AbilityState {
    <<enumeration>>
    Idle
    Searching
    Hooked
    Releasing
    Spent
    Rejected
  }
  class EGS2EndReason {
    <<enumeration>>
    None
    Released
    Forced
    JumpReleased
    AutoReleased
    Landed
    Timeout
    TooClose
    Snapped
    Arrived
  }
  UGameplayAbility <|-- UMyGameplayAbility
  UMyGameplayAbility <|-- UGA_GrappleSwing2
  UMyGameplayAbility <|-- UGA_GrappleSwing
  UGA_GrappleSwing2 <|-- GA_BPGrappleSwing2
  FRootMotionSource <|-- FRootMotionSource_GrappleSwing2
  FRootMotionSource <|-- FRootMotionSource_GrappleReel2
  FRootMotionSource <|-- FRootMotionSource_GrappleSwing
  FGameplayAbilityTargetData <|-- FGameplayAbilityTargetData_GrappleSwing2
  UGA_GrappleSwing2 *-- FGrappleSwing2Tuning : Swing
  UGA_GrappleSwing2 ..> FGameplayAbilityTargetData_GrappleSwing2 : sends once per swing
  UGA_GrappleSwing2 ..> FRootMotionSource_GrappleSwing2 : applies for a swing
  UGA_GrappleSwing2 ..> FRootMotionSource_GrappleReel2 : applies for a ship
  UGA_GrappleSwing ..> FRootMotionSource_GrappleSwing : applies
  FRootMotionSource_GrappleSwing2 --> FGrappleSwing2Tuning : shared read only
  FRootMotionSource_GrappleReel2 --> FGrappleSwing2Tuning : shared read only
  UGA_GrappleSwing2 --> EGS2AbilityState
  FRootMotionSource_GrappleSwing2 --> EGS2EndReason
```

### Around the ability

```mermaid
classDiagram
  direction LR
  class UGA_GrappleSwing2 {
    the ability above
  }
  class FRootMotionSource_GrappleSwing2 {
    the swing source above
  }
  class UCharacterMovementComponent {
    <<engine>>
  }
  class UMyCharacterMovementComponent {
    +bool bAirJumpResetsOnSwing
    +IsOnGrappleRope() bool
    +DoJump(bReplayingMoves, DeltaTime) bool
    #UpdateCharacterStateBeforeMovement(DeltaSeconds)
  }
  class AMyCharBase
  class AMyCharPlayer {
    +int8 ReplicatedSwingPhase
  }
  class UMyAnimInstance {
    bIsSwinging and SwingPhase
  }
  class UGA_Boost {
    -CanActivateAbility() bool
  }
  class UGA_JumpHover {
    -ChooseAction() EJumpHoverAction
  }
  class AAirshipPawn {
    +NotifyIncomingReel(Reeler, bActive)
    #float IncomingReelSafetySeconds
  }
  class FMyMatchRules {
    <<USTRUCT>>
    +bool bGrappleShips
  }
  class UMyMatchSettings {
    +FMyMatchRules DefaultRules
    +bool bShipHookOutsideMatch
  }
  class UMyTeamLibrary {
    +CanUseShip(User, Ship) bool
  }
  class BP_MyCharMech {
    <<Blueprint>>
    StartupAbilities hold GA_BPGrappleSwing2
    Input from DA_MyInputCofig
  }
  UCharacterMovementComponent <|-- UMyCharacterMovementComponent
  AMyCharBase <|-- AMyCharPlayer
  AMyCharPlayer <|-- BP_MyCharMech
  AMyCharPlayer *-- UMyCharacterMovementComponent : CharacterMovement
  UMyCharacterMovementComponent ..> FRootMotionSource_GrappleSwing2 : IsOnGrappleRope looks for the Swing phase
  UMyCharacterMovementComponent ..> FRootMotionSource_GrappleSwing2 : runs it every move
  AMyCharPlayer ..> UGA_GrappleSwing2 : server writes the phase in Tick
  UMyAnimInstance ..> UGA_GrappleSwing2 : GetGrappleSwing2Phase
  UGA_Boost ..> UMyCharacterMovementComponent : refuses while IsFalling
  UGA_GrappleSwing2 ..> UMyCharacterMovementComponent : activates only while IsFalling
  UGA_JumpHover ..> FRootMotionSource_GrappleSwing2 : plain jump while a source runs
  UGA_GrappleSwing2 ..> AAirshipPawn : reel target, NotifyIncomingReel
  UGA_GrappleSwing2 ..> FMyMatchRules : bGrappleShips
  UGA_GrappleSwing2 ..> UMyMatchSettings : outside a match
  UGA_GrappleSwing2 ..> UMyTeamLibrary : own team ships only
  UMyMatchSettings *-- FMyMatchRules
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `UGA_GrappleSwing2` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_GrappleSwing2.h` | The v2 ability: `InstancedPerActor`, `LocalPredicted`, tag `Ability.GrappleSwing2`. Activation, anchor and ship search, target data, server checks, start and end, rope cue, the two static Blueprint readouts. |
| `UGA_GrappleSwing` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_GrappleSwing.h` | v1, kept untouched: one crosshair trace, a simpler source and a launch on release. Its Blueprint is `GA_GrappleSwing`. |
| `GA_BPGrappleSwing2` | `UGA_GrappleSwing2` | `/Game/Level/GAS/GameplayAbilities/GA_GrappleSwing/` | The Blueprint the mech uses: `Input.Shift`, range 2000 and aim cone 339.5. |
| `FRootMotionSource_GrappleSwing2` | `FRootMotionSource` | `GA_GrappleSwing2.h` | The swing simulation, run by the CMC each move on the owning client and the server; phases `Travel`, `Swing`, `Done`. |
| `FRootMotionSource_GrappleReel2` | `FRootMotionSource` | `GA_GrappleSwing2.h` | The ship hook reel (`1853bc6`): a deck anchor moving at a constant velocity, `InstanceName` `GrappleReel2`. |
| `FRootMotionSource_GrappleSwing` | `FRootMotionSource` | `GA_GrappleSwing.h` | v1's Override source, priority 500, infinite duration. |
| `FGameplayAbilityTargetData_GrappleSwing2` | `FGameplayAbilityTargetData` | `GA_GrappleSwing2.h` | Everything both machines build a swing or a reel from, sent once, serialized at full precision. |
| `FGrappleSwing2Tuning` | USTRUCT | `GA_GrappleSwing2.h` | The 70 settings the simulation reads, edited as the `Swing` property and shared read-only through `SharedTuning`. |
| `EGS2Phase`, `EGS2EndKind`, `EGS2EndReason`, `EGS2AbilityState` | enums | `GA_GrappleSwing2.h` | Source phase, release or forced end, why a source ended, and the ability's own state. |
| `FGS2SearchCtx`, `FGS2AnchorCandidate`, `FGS2MoveCtx` | plain structs | `GA_GrappleSwing2.h` | Per-search and per-move scratch data: view, attach point and search direction; a scored anchor or ship target; the move's position, gravity and input. |
| `UMyCharacterMovementComponent` | `UCharacterMovementComponent` | `Character/MyCharacterMovementComponent.h` | `IsOnGrappleRope` and `bAirJumpResetsOnSwing` give the air jump back on the rope (`d935af6`). |
| `AMyCharPlayer` | `AMyCharBase` | `Character/MyCharPlayer.h` | `ReplicatedSwingPhase`, one byte for other players' swing animation ([[Redo3 Mech Swing Animation]]). |
| `UGA_Boost` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_Boost.h` | Shares `Input.Shift`; refuses in the air since `ab6e9c4`. |
| `UGA_JumpHover` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_JumpHover.h` | `ChooseAction` returns a plain jump while a root motion source runs, so space on the rope lets go (PR #13). |
| `AAirshipPawn` | `APawn` | `Airship/AirshipPawn.h` | The ship a reel targets; `NotifyIncomingReel` holds its lane speed and heading while a reel runs. |
| `FMyMatchRules`, `UMyMatchSettings`, `UMyTeamLibrary` | USTRUCT, `UDeveloperSettings`, function library | `Match/` | `bGrappleShips` per match, `bShipHookOutsideMatch` outside one, and `CanUseShip` for the own-team rule. |

Not drawn: the file-level helpers in `GA_GrappleSwing2.cpp`. `GS2DebugMessage` prints the search diagnostics, and the `GrappleSwing2` namespace holds `AlignClientTime` (shared by the swing and the reel since `1853bc6`) and `ResolveShip` (walks up to four attach parents to an `AAirshipPawn`). `GetGrappleSwing2State`, `GetGrappleSwing2Phase` and `UMyTeamLibrary::CanUseShip` are static; the diagrams do not mark static members. Both .cpp files define their tags as file-static gameplay tags under different names (v1 `TAG_Ability_GrappleSwing` and `TAG_GameplayCue_GrappleRope`, v2 `TAG_GS2_Ability` and `TAG_GS2_RopeCue`), so they can share a unity build even though both use `GameplayCue.GrappleRope`.

## Version 1: GA_GrappleSwing

`UGA_GrappleSwing` (`157aa06`) is the first, simpler swing, kept as it was when v2 was written.

- **Hook.** `TraceForAnchor` traces once from the camera along the crosshair, starting level with the character, up to `MaxGrappleDistance` 4000. `MinAnchorHeight` is 0. No aim assist.
- **Swing.** `FRootMotionSource_GrappleSwing`, an Override source with priority 500 and infinite duration. Each move it starts from the CMC's current velocity, adds gravity, a `PullAcceleration` (900) toward the hook that fades near `MinRopeLength` (300), steering from input across the rope (`SteerAcceleration` 1200) and `AirDrag` 0.05, reels in at `ReelInSpeed` 150, cancels outward velocity when taut and pulls stretch back with `RopeStiffness` 8, capped at `MaxSwingSpeed` 3500.
- **End.** `UAbilityTask_WaitInputRelease`: on release it removes the source and calls `LaunchCharacter` with `ReleaseUpBoost` 350 up. Landing after `LandingGraceTime` (0.3 s) ends it through `MovementModeChangedDelegate`.
- **Network.** The client sends a `FGameplayAbilityTargetData_LocationInfo` with start and hook point; the server accepts it within 250 cm of its own location and 300 cm beyond the range. The source's parameters are net serialized.
- Tags: `Ability.GrappleSwing` and the same cue string `GameplayCue.GrappleRope`. v2 defines its tags under different C++ symbols so both .cpp files can share a unity build.
- `b95b254` (Talal, same evening) put the identical v1 source on redo3 together with a `GA_GrappleSwing` Blueprint and a `BP_MyCharMech` change.

| | v1 `GA_GrappleSwing` | v2 `GA_GrappleSwing2` |
|---|---|---|
| Hook | One crosshair trace | Crosshair, aim assist cone and fan, scored |
| Hook flight | None, attaches at once | Travel phase of 0.06 to 0.16 s |
| Rope | Always pulls, plus a stiffness spring | Only pulls when taut, can go slack and catch |
| Gravity | CMC gravity | x2 descending, x1.3 ascending |
| Release | Upward launch of 350 | Vault by arc position, auto release and chaining |
| Release timing | Each machine on its own input event | One end time on the source clock, same move on both |
| Activation | Any time | Only while falling |

## The v2 pieces

| Type | What it is | Where it runs |
|---|---|---|
| `UGA_GrappleSwing2` | The ability: input, anchor search, network messages, starting and ending the swing, the rope cue. `InstancedPerActor`, `LocalPredicted`, `AbilityTag` `Ability.GrappleSwing2` | Owning client and server |
| `FRootMotionSource_GrappleSwing2` | The swing simulation, run by the CMC each move. Phases `Travel`, `Swing`, `Done` | Inside the CMC on owning client and server |
| `FRootMotionSource_GrappleReel2` | The ship hook reel (`1853bc6`): a moving deck anchor, the same three phases, `InstanceName` `GrappleReel2` | Inside the CMC on owning client and server |
| `FGameplayAbilityTargetData_GrappleSwing2` | Everything both machines build the swing (or the reel) from, sent once per swing | Client to server |
| `FGrappleSwing2Tuning` | Every number the simulation reads (the `Swing` property, category Grapple, Swing) | Both |
| `EGS2AbilityState` | `Idle`, `Searching`, `Hooked`, `Releasing`, `Spent`, `Rejected` | Ability |
| `EGS2EndReason` | `Released`, `Forced`, `JumpReleased`, `AutoReleased`, `Landed`, `Timeout`, `TooClose`, `Snapped`, and `Arrived` (ship reel only, added in `1853bc6`) | Source |

`Spent` and `Rejected` keep the ability alive with no rope, so a held button does not re-fire every frame after a landing, a jump release, a ship reel's arrival or a failed commit. The state machine and the per-reason follow-up are drawn in `Docs/GA_GrappleSwing2.md` sections 3 and 4.5.

## Activation: in the air only

`725b68c` (2026-10-09) added the `IsFalling()` check to `CanActivateAbility`, after Talal asked for the swing to work only in the air and not while flying. Because a held input retries activation every frame, holding Shift on the ground and then jumping fires the grapple as soon as the mech leaves the ground.

### GA_Boost on the ground only

`GA_Boost` uses the same `Input.Shift` and could start mid-air. Talal added the opposite check to `UGA_Boost::CanActivateAbility` by hand and asked the thread to check it ("ive added myself, just check if good to go"). The first version put the check after the `return`, and it then needed `#include "GameFramework/CharacterMovementComponent.h"`. It shipped as `ab6e9c4` (2026-10-10): on the locally controlled machine Boost refuses when the movement component is missing or `IsFalling()`. So on the ground Shift boosts, in the air it grapples.

### The air jump comes back on the rope

`d935af6` (PR #17, 2026-11-23), from the "Add double jump before hover mode" thread, after Talal asked for the new air jump to come back on a grapple swing too. The change is in `UMyCharacterMovementComponent`, not in the ability:

- `IsOnGrappleRope()` is true while the character's root motion sources hold a `FRootMotionSource_GrappleSwing2` in the `Swing` phase (on the rope, not during the hook flight).
- While it is true and `bAirJumpResetsOnSwing` is on (default true), `UpdateCharacterStateBeforeMovement` sets `JumpCurrentCount` and `JumpCurrentCountPreJump` to 0 on every move, like a landing. It runs inside the move, so the server and replays do the same.
- `DoJump` does not jump while a root motion source overrides the velocity, so the space press that lets go of the rope (`bJumpReleases`) does not use the air jump. Letting go always leaves one.
- The ship reel is a different source type, so it does not give the air jump back.

PR #13 (`a362a55`) had already made `GA_JumpHover::ChooseAction` return a plain jump while any root motion source runs, so space during a swing lets go instead of starting the hover. The air jump montage and the rest of the jump are on [[Redo3 Double Jump and Hover]].

## Anchor search

`FindAnchor` (owning client) builds a `FGS2SearchCtx`: the view point from the PlayerController, the character position, up (minus the gravity direction), the capsule half height, and a predicted attach point `AttachPos` where the character will be when the hook arrives (a travel guess of `IdealRopeLength / HookSpeed` = 1300 / 15000, about 0.087 s).

| Ray set | From | Directions |
|---|---|---|
| Crosshair | the view line, level with the character | the view direction |
| Aim assist cone | the same start | two rings at half and full `AimAssistConeDeg` (C++ 14) around the view, pitched up by `AimAssistUpBiasDeg` 6, `AssistRaysPerRing` 6 each |
| Fan | `AttachPos` | yaws of minus 25, 0 and plus 25 degrees (`SwingFanYawDeg`) around the horizontal search direction `MoveDirH`, at elevations 35, 50 and 65 degrees (`SwingFanElevationsDeg`) |

`EvaluateHit` rejects a hit when:

- the hit component's object type is not in `Swing.RopeObjectTypes` (default WorldStatic and WorldDynamic), or it is a Pawn;
- the anchor (hit point pushed out 8 cm, `AnchorSurfaceOffset`) is closer than `MinRopeLength + 100` (500) or further than `MaxGrappleDistance` from `AttachPos`;
- it is less than `MinAnchorHeight` (250) above `AttachPos`;
- the rope line from the capsule to the anchor is blocked;
- there is no simple collision under the anchor along its normal (the same check the server makes, added to the client in `9d4ae99`);
- the floor under the anchor is too close: the anchor must be at least `MinRopeLength + HalfHeight + GroundClearance` above it (400 + 88 + 120 = 608 cm with an 88 cm capsule half height, the code's fallback value).

Survivors are scored on aim, height (ideal 900, fading out above 2200), how far ahead along `MoveDirH` they are, elevation near 50 degrees, rope length near 1300 and underside surfaces, plus `CrosshairBonus` 0.5 for the crosshair hit. The weights and every default are in the doc's tuning reference.

### WorldDynamic and the hex platforms

The first v2 build hooked nothing ("nothing happens on activate"). The hex platforms keep the default `BlockAllDynamic` collision profile, so they are WorldDynamic, and `RopeObjectTypes` only held WorldStatic. `0a09127` added `ECC_WorldDynamic` to the default. The header warns about the cost: every in-swing rope trace runs on both machines on every move, so anything on those object types that moves can make client and server disagree and cause corrections. A collapsing tile under the anchor is not detected: the anchor is a fixed world point, so the rope stays attached to the empty spot until the swing ends another way (see [[Redo3 Hex Path and Ranking]] for when platforms collapse).

### Diagnostics behind bDrawDebug

`3c35d35` added search diagnostics for that bug. With `bDrawDebug` on (category Grapple, Visuals):

- search rays are drawn green (valid anchor), red (rejected hit) or grey (no hit);
- the first full search of each activation prints every reject reason with its numbers through `GS2DebugMessage`, to the screen (orange, 5 s) and to the log category `LogGrappleSwing2` as warnings; while an auto-chain waits for the apex the message repeats;
- an anchor that failed `CommitCheck` (cost or cooldown) says so on every retry;
- while swinging, the rope line (white taut, yellow slack), the anchor sphere, rope length and speed.

`p.RootMotion.Debug 1` also shows the source through `FRootMotionSource_GrappleSwing2::ToSimpleString`.

## Search direction

The fan rays and the "ahead" score follow `Ctx.MoveDirH`, a horizontal direction. Which direction that is has changed three times since the original rule:

| Commit | Rule | Why |
|---|---|---|
| `09decfd` | Velocity when faster than 400 cm/s, otherwise the camera's horizontal direction | Original design |
| `2dedc85` | Always the camera direction, velocity only when looking straight up or down | Talal: "when you look in a certain direction while the velocity is in the opposite direction the next web goes in the direction of the velocity ... I want the web to go in the direction the character is looking in" |
| `dfeab8d` | Velocity when faster than 400 cm/s and not against the view, otherwise the camera direction | Part of the narrower fix below: search along the view only when looking more than 90 degrees away from the motion |
| `8743374` | `V` is now `Character->GetActorForwardVector()` instead of `MoveComp->Velocity` | "so a grapple from standing still or a sideways drift still aims where the mech faces" |

What `8743374` does in the code as it stands, read from `FindAnchor` (the commit message only states the intent):

- `V` is a unit vector, so `VH.Size() > 400` can never pass and `MoveDirH` is always the camera's horizontal direction, with the actor forward vector only as the fallback when looking straight up or down.
- `AttachPos = Pos + V x TravelGuess - Up x 0.5 x G x TravelGuess^2` no longer leads the character by its speed; it is the current position less a few centimetres of gravity drop.
- The auto-chain apex wait `(V | Up) > ChainAttachMaxRiseSpeed` (250) can no longer trigger, so a held, auto-chained web no longer waits for the top of the rise.
- `TrySearchAndAttach` still uses the real velocity to decide `AgainstMotionDir`, so the look-against-the-motion attach below is unchanged.

`Docs/GA_GrappleSwing2.md` and both artifacts were written before this commit and still describe the velocity-based search.

### Path direction lines (offered, not in the code)

On 2026-10-15 Talal pasted `FindAnchor` into the "Count PCG spline sample points" thread and asked for the path spline's direction at the player, as code lines in chat only. The lines read `UMyHexBridgeSubsystem::GetPathSpline()`, `FindInputKeyClosestToWorldLocation` and `GetDirectionAtDistanceAlongSpline`, flattened against `Ctx.Up`, and set `Ctx.MoveDirH` from it. The catch the thread gave: the path spline only exists on the server (`AMyHexPathSpawner::BeginPlay` returns early on clients), while `FindAnchor` runs on the owning client, so it would only work for the host and in standalone. `FindAnchor` on redo3 has no path spline code; three days later `8743374` changed the search to the facing direction instead. See [[Redo3 Hex Platform PCG#Spline sampling answers]].

## Look-direction attach

Talal's 2026-10-10 ask ("keep everything the same only add this") was that a web shot while looking against the motion should go where the mech looks. `2dedc85` only changed the search, which the thread found to be half a fix: the attach still kept the old momentum, so the swing carried on the old way. The thread put a decision card to Talal, who chose "Fix, narrow search". After five versions and review rounds (an attach-maths simulation, a code and multiplayer review, and a whole-simulation "your ask" check) it shipped as `079e1cc` and `dfeab8d`:

- When the horizontal view points more than 90 degrees away from the horizontal velocity, `TrySearchAndAttach` puts that view direction in the target data as `AgainstMotionDir`. Both machines flatten and normalise it.
- In `AttachRedirect`, the web stops the speed heading away from the view (fully above `AgainstMotionFullStopSpeed` 1000 cm/s, a slow drift only partly).
- A taut start turns `AgainstMotionSpeedScale` (0.4) of that speed along the view, keeps the old start's speed when the old start already went that way, and never goes below `AttachMinSwingSpeed` (900).
- Rising at the anchor with the arc still starting clearly away from the view, the rope starts slack and catches on the way.
- The start is never faster than it would have been without the turn, so the turn cannot be used to gain speed.

In the thread's simulation, held webs fired against the motion that ended up behind the player dropped from 69% to 6%. Weak spots it listed: a short press while rising fast backward at a low hook pulls less than a plain attach, and a tap during a slow backward drift keeps some drift. The turned attach was only checked in simulation.

## The swing simulation

`FRootMotionSource_GrappleSwing2::PrepareRootMotion` runs once per move:

- **Travel**: outputs nothing until `TravelTime`, so normal falling runs. If the ability ended before the hook arrived (cancel, death), the source finishes as `Forced` without attaching and leaves the velocity alone. A tap still asks for the end at `TravelTime + MinSwingTimeAfterAttach` at the earliest, so it gets a short swing.
- **Attach**: switches to `Override`, sets the rope length to the distance (at least `MinRopeLength` 400), keeps the tangential speed plus part of the radial energy (`AttachOutwardRetention` 0.85, `AttachInwardRetention` 0.7), aimed partly toward the anchor (`AttachAimBias` 0.25). Flying up at the anchor faster than `AttachSlackInwardSpeed` (700) starts the rope slack. Chained swings get +5% per stack (`ChainSpeedBonus`), up to `MaxChainStacks` 3. It also stores `AttachArcAngle` for the swing phase.
- **Swing**: substeps of at most 1/120 s (`MaxSubstepDt`, up to `MaxSubsteps` 16). Each one reels in through the bottom of the arc and pays out near the top, applies gravity, linear and quadratic drag (soft cap 3000, hard cap 5000 cm/s), input pump (forward) and brake (back), rotates the swing plane with sideways input, cancels outward velocity while taut, and handles slack and catch (`CatchEnergyRetention` 0.55). A ground probe shortens the rope to clear the ground.
- **Ends** (`EvaluateEnds`, in this order): `Released`/`Forced` (end time reached), `JumpReleased`, `Timeout` (`MaxSwingDuration` 20 s), `TooClose`, `Snapped` (rope blocked for `LOSBreakTime` 0.12 s), `Landed`, `AutoReleased` (past `AutoReleaseAngleDeg` 50 or stalled). A release adds a vault (`ReleaseUpBoostMin` 120 to `ReleaseUpBoostMax` 500 up, `ReleaseForwardBoost` 300), an auto release 0.6 of it.

What the ability does after each end, the chaining rules (`ChainWindow` 0.6 s) and the walk-off-a-ledge refire (`bRefireWhenAirborne`, `RefireAirborneDelay` 0.15) are in `Docs/GA_GrappleSwing2.md` section 4.5.

## Networking

- **Target data.** `FGameplayAbilityTargetData_GrappleSwing2` is net serialized at full precision (`Ar <<` for every field), because both machines build the swing from those exact values.
- **Server checks.** `ServerValidate` rejects a repeated `SwingId` and NaN vectors, a start location further than `ServerStartTolBase` (200) plus speed x `ServerStartTolSpeedTime` (0.25 s) from the server's, an anchor beyond range plus `ServerRangeTolerance` (300) and the longest hook flight, too low, out of line of sight, not on real geometry, or with a floor that disagrees by more than `ServerFloorTolerance` (25). A rejection is sent back with `GenericSignalFromServer`; the predicted cooldown rolls back with its prediction key.
- **Same move on both.** The server starts its source clock at the client's move time stamp `ClientStartTime`, corrected for a time stamp reset and capped at `MaxStartLead` (1 s) ahead.
- **Corrections.** `MatchesAndHasSameState` returns false, so a correction always replays from the server's state, and `UpdateStateFrom` copies the state but keeps the earliest release.
- **SerializePackedVector and NetCore.** The source's `NetSerialize` packs `Anchor`, `SwingVelocity`, `LastStartLocation` and `ExpectedLocation` with `SerializePackedVector<100,30>`. That template calls `UE::Net::WriteQuantizedVector` and `ReadQuantizedVector`, which the modular editor build could not link; the monolithic game target linked without it. `12423b1` added `NetCore` to `PrivateDependencyModuleNames` in `Aura.Build.cs`.
- **Rope cue.** `StartSwing` adds `GameplayCue.GrappleRope` with `Location` = anchor, `Normal` = anchor surface normal, `RawMagnitude` = hook flight time and `EffectCauser`/`Instigator` = the character, predicted on the owner. The cue replicates with the ASC's owner, the PlayerState, which updates rarely by default, so the server calls `ForceNetUpdate` on it when the cue is added and removed (`9d4ae99`).

## Ship hook reel

Added in `1853bc6` (2026-11-25) as part B7 of `Docs/Airship/round2/SPEC_B.md`, the team match work of PR #20 (merged 2026-11-28 20:09 as `88ce97f`). A lane ship's hull is 14 to 84 m beyond the nearest platform edge (the spec's estimate) and keeps moving, while a swing anchor is a fixed world point within the grapple range, so the swing cannot reach them. The ship hook is a separate reel with its own range and a moving anchor that both machines compute the same way. `Docs/GA_GrappleSwing2.md` section 10 is its reference. The matches, lanes and lobby are on [[Redo3 Matches and Lobby]], the ship itself on [[Redo3 Airship Flight and Controls]].

```mermaid
flowchart TD
  AIM["Crosshair on a ship hull or a turret on it"] --> ON{"IsShipHookOn?"}
  ON -- "no" --> NORMAL["Normal search: the ship is a pawn and is rejected"]
  ON -- "yes" --> EV["EvaluateShipHit: alive, own team, slow enough, deck target, not under the hull, rope clear"]
  EV -- "refused" --> NORMAL
  EV -- "valid" --> TD["Target data: bShipReel, AnchorActor, TargetHullLocal, AnchorVelocity"]
  TD --> SV["Server: ServerValidateReel, NotifyIncomingReel true"]
  TD --> RL["Both machines: FRootMotionSource_GrappleReel2 after the hook flight"]
  RL --> ENDS{"Each move"}
  ENDS -- "near the target, on the ship or over its deck" --> ARR["Arrived: ship velocity plus a hop"]
  ENDS -- "jump" --> JR["JumpReleased: keep the reel velocity"]
  ENDS -- "5 s" --> TO["Timeout: same as Arrived"]
  SV --> CHK["Server Poll: CheckReelOnServer, drift allowance"]
  CHK -- "ship left the anchor line or died" --> DROP["DropReel: the player falls"]
```

**Who can hook what.**

- `IsShipHookOn` needs `MaxShipHookDistance` above 0. In a match it reads the replicated rule `FMyMatchRules::bGrappleShips` (default true), which the host can switch in the lobby rules. With no match running it is off unless `UMyMatchSettings::bShipHookOutsideMatch` (default false) and `DefaultRules.bGrappleShips` are both on, so outside a match the grapple behaves exactly as before.
- With `bShipHookOwnTeamOnly` (default true) only the own team's ships and free ships pass (`UMyTeamLibrary::CanUseShip`).
- The match HUD shows "AIM + GRAPPLE" under the own ship's marker for a player on foot within `ShipHookDistance` (12000, the same as `MaxShipHookDistance`).

**Search (owning client).** Before the normal search and before the auto-chain apex wait, `FindAnchor` casts one crosshair ray on `GrappleTraceChannel`, `max(MaxGrappleDistance, MaxShipHookDistance)` long. `ResolveShip` walks up to four attach parents from the hit actor to find an `AAirshipPawn`, so a turret hit counts. The aim assist cone and the fan never pick ships. `EvaluateShipHit` refuses a dead ship, the other team's ship, a ship faster than `ShipHookMaxShipSpeed` (3000 cm/s, above the lane's top speed of 2800), no deck under the aimed point, a deck target beyond `MaxShipHookDistance` or closer than `MinRopeLength + 100`, a hull straight above the player, and a rope line blocked by static geometry (`TraceStaticPastShip` ignores the ship and everything attached to it). With `bDrawDebug` the ship ray is cyan when taken and magenta when refused.

**Deck target.** `FindShipDeckTarget` works in hull space from the hull body's own bounds: the aimed X is clamped `ShipReelDeckInset` (300) inside the bow and stern, Y within `ShipReelDeckHalfWidth` (300) of the centre line, then a trace on the hull only, straight down, needs an upward facing hit (the walkable lid). Where the hull is narrower than its box it tries nearer the centre line, then the middle. The target is that point plus `ShipReelTargetHeight` (150).

**The reel.** `FRootMotionSource_GrappleReel2` follows the swing's pattern: Additive with no output during the hook flight, then Override, started on the server at the client's `ClientStartTime`. The anchor moves at a constant velocity, `A(t) = AnchorStart + AnchorVelocity x t` on the source clock, so client and server get the same point without seeing the ship at the same time. The velocity is `AnchorVelocity + ShipReelSpeed x direction to A(t)` lifted by `min(ShipReelLiftMax, ShipReelLiftFraction x distance)`, so the player comes over the gunwale instead of into the side. Each move, in order:

| Order | End reason | When | Velocity out |
|---|---|---|---|
| a | `Forced` or `Released` | `EndTime` reached; only the ability ending sets it | The reel velocity |
| b | `JumpReleased` | Jump pressed after `MinSwingTimeAfterAttach` | The reel velocity |
| c | `Arrived` | Within `ShipReelArriveDistance` (250) of A(t), standing on the ship, or over the deck box with the hull just below (this machine's view of the ship) | `AnchorVelocity` plus `ShipReelLeaveUpSpeed` (200) up |
| d | `Timeout` | `ShipReelMaxTime` (5 s) after the hook arrives | As c |

Letting go of Shift only moves the ability to `Releasing`; the reel runs on and the ability ends with it. After `Arrived` with the button still held the ability goes to `Spent`, as after a landing.

**Server.** `ServerValidateReel` checks the ship is alive and allowed, its speed under `ShipHookMaxShipSpeed + ShipHookMaxVelocityError`, `TargetHullLocal` inside the hull's box, the server's own hull point within `ShipHookMaxDrift` (600) plus ship speed x `ShipHookLatencyAllowance` (0.3 s) of the client's moving anchor, `AnchorVelocity` within `ShipHookMaxVelocityError` (500) of the ship's, the range and the rope line of sight. Each rejection logs one line to `LogGrappleSwing2`. On a valid reel the server calls `AAirshipPawn::NotifyIncomingReel(Character, true)`, and the lane holds the ship's speed and heading (lane state `Reel`) until the reel ends; a timer of `MaxHookTravelTime + ShipReelMaxTime + 1` s and the ship's own `IncomingReelSafetySeconds` (6) make sure the entry ends. Every `Poll` `CheckReelOnServer` applies the same drift allowance; a ship that turns, brakes or dies drops the reel (`DropReel`): a remote client gets the existing reject and falls, the listen server's own player gets a forced end and no re-fire while the button stays held.

**Readouts.** During a reel `GetGrappleSwing2State` returns the moving anchor A(t), the distance to it and taut; `GetGrappleSwing2Phase` returns -1 for the whole reel. The rope cue's `Location` is still the start point, so on other clients the rope end can lag the ship.

| Setting (category Grapple, ShipHook) | Default |
|---|---|
| `MaxShipHookDistance` (0 turns it off) | 12000 |
| `bShipHookOwnTeamOnly` | true |
| `ShipReelSpeed` | 3000 |
| `ShipReelArriveDistance` / `ShipReelMaxTime` | 250 / 5 |
| `ShipReelLiftFraction` / `ShipReelLiftMax` | 0.25 / 800 |
| `ShipReelTargetHeight` / `ShipReelDeckHalfWidth` / `ShipReelDeckInset` / `ShipReelDeckBoxMargin` | 150 / 300 / 300 / 200 |
| `ShipReelLeaveUpSpeed` | 200 |
| `ShipHookMaxShipSpeed` | 3000 |
| `ShipHookMaxDrift` / `ShipHookLatencyAllowance` / `ShipHookMaxVelocityError` | 600 / 0.3 / 500 |

State: built, compiled and reviewed with the rest of PR B. `Docs/Airship/round2/RESULTS_B.md` lists the ship hook under "Built but not run in PIE".

## GA_BPGrappleSwing2

The Blueprint child at `Content/Level/GAS/GameplayAbilities/GA_GrappleSwing/GA_BPGrappleSwing2`, added in `73aa727` (2026-10-10) together with updates to `DA_MyInputCofig`, `BP_MyCharMech`, `GA_BeamBP`, `GA_BoostBP`, `GA_Launch` and `GC_Beam`. It uses `InputTag` `Input.Shift` and is granted through `BP_MyCharMech` StartupAbilities. Talal's `808d60c` (2026-10-16) saved it again.

`d334e10` (committed 2026-11-15 in the batch push; the edit was made on Talal's PC some time between about 2026-10-18 and 2026-11-15) recorded two overrides of the C++ defaults:

| Property | C++ default | GA_BPGrappleSwing2 |
|---|---|---|
| `MaxGrappleDistance` | 4000 | 2000 |
| `AimAssistConeDeg` (half angle of the cone) | 14 | 339.5 |

The range halves the search and also the server's range check. 339.5 is outside the range a half angle makes sense in. Read against `FindAnchor`, the outer ring at 339.5 degrees behaves like a ring at 20.5 degrees, the inner ring at half of it (169.75 degrees) points almost straight backward from the view, and the aim score `1 - AimAngle / AimAssistConeDeg` barely falls with the angle any more. Whether this is intended is not recorded; the "Push local changes to GitHub" thread listed it as an open item.

Suggested in the class comment and the doc but not done in C++: a "grappling" tag in ActivationOwnedTags to block or cancel `GA_JumpHover` while swinging, because hover changes the movement mode without prediction.

## Readouts for animation and UI

Both are static, `BlueprintPure`, category Grapple, and read the swing source in the character's CMC. The header says they work on the owner and the server:

- `GetGrappleSwing2State(Character, OutAnchor, OutRopeLength, bOutTaut)`: true only once the hook has attached (Swing phase). Talal asked where the rope end is (2026-10-10); the answer was this node for Blueprints and the cue's `Location` for the rope visual. For a rope drawn from the hand socket the advice was to keep the physics on the capsule and only draw the visual from the socket, because animation is not predicted.
- `GetGrappleSwing2Phase(Character, OutPhase)`: where the character is in the arc, -1 where the rope caught, 0 under the anchor, +1 where the auto release lets go. Added in `2a8abed` and rescaled in `c3cb456`; explained on [[Redo3 Mech Swing Animation#GetGrappleSwing2Phase]].
- Since `1853bc6` both also read a ship reel's source: the moving deck anchor and taut for the state, -1 for the phase ([[#Ship hook reel]]).

## Key tuning

All in the Class Defaults of `GA_BPGrappleSwing2`. The full list is in the doc's section 6.

| Setting | Default | Effect |
|---|---|---|
| `MaxGrappleDistance` | 4000 (Blueprint 2000) | Search range and server range check |
| `AimAssistConeDeg` | 14 (Blueprint 339.5) | Half angle of the aim assist cone |
| `MinAnchorHeight` / `IdealAnchorHeight` | 250 / 900 | Anchor height above the attach point |
| `IdealRopeLength` | 1300 | Preferred rope length, also the travel guess |
| `HookSpeed` | 15000 | Hook flight speed; flight clamped to 0.06 to 0.16 s |
| `SearchInterval` / `bSearchWhileHeld` | 0.05 / true | Retry while held |
| `ChainAttachMaxRiseSpeed` / `ChainWindow` | 250 / 0.6 | Apex wait for auto-chained webs (cannot trigger since `8743374`), chain window |
| `RootMotionPriority` | 500 | Must beat other override sources |
| `Swing.GravityScaleDescending` / `Ascending` | 2 / 1.3 | Heavy downswing, floaty upswing |
| `Swing.MinRopeLength` | 400 | Shortest rope |
| `Swing.AutoReleaseAngleDeg` | 50 | Where a held swing lets go |
| `Swing.AgainstMotionSpeedScale` | 0.4 | Share of the speed turned along the view |
| `Swing.RopeObjectTypes` | WorldStatic, WorldDynamic | What the rope can hook and collide with |
| `bDrawDebug` | false | Search rays, reject reasons, rope |

The ship hook settings are listed in [[#Ship hook reel]]. The ability copies `Swing` into `SharedTuning` on its first activation and reuses it, so changing the tuning at runtime on a live instance has no effect; Class Defaults edits are fine.

## How it changed

- **2026-10-07 21:29: the request.** The "Spider-Man grapple swing ability" thread started.
- **2026-10-07 21:38 `157aa06`: v1.** `UGA_GrappleSwing` and `FRootMotionSource_GrappleSwing`, a crosshair hook with momentum, gravity, pull, steering and a rope that cancels stretching velocity, Local Predicted with a target data hook point and the rope cue. Pushed to `claude/project-thread-9166ug`.
- **2026-10-07 22:15 to 23:17: v2 designed.** Talal asked for a better `GA_GrappleSwing2` with v1 left as it was. Three proposals (physics, game feel, networking) were merged into `GrappleSwing2_Spec.md`. Talal asked whether the PC could be turned off, so a cloud session wrote the code. Its push was refused with 403 because the Claude GitHub App was not installed, so the header, source and a `git am` patch went to the shared folder and were applied on the PC through a worktree with sha256 checks after Talal said "go ahead".
- **2026-10-07 23:15 `b95b254`: v1 on redo3.** Talal's own commit put the same v1 source on redo3 with a `GA_GrappleSwing` Blueprint and a `BP_MyCharMech` change, next to the platform activation work described in [[Redo3 Hex Path and Ranking]].
- **2026-10-08 07:23 `09decfd`: v2 added**, v1 untouched.
- **2026-10-08 07:36 `0060049`: UE 5.8 compile fixes.** `CommitAbilityCheck` does not exist, so `CommitCheck`. The new file shifted the unity files and exposed `MultiplayerSessionsSubsystem.h` holding `TArray<FOnlineSessionSearchResult>` with only a forward declaration, so it now includes `OnlineSessionSettings.h`.
- **2026-10-08 08:11 `12423b1`: NetCore** for `SerializePackedVector`.
- **2026-10-08 08:23 `3c35d35`: search diagnostics** behind `bDrawDebug`, after Talal's "nothing happens on activate".
- **2026-10-08 08:27 `0a09127`: WorldDynamic** in `RopeObjectTypes`, the cause of that bug.
- **2026-10-08 08:27 `9d4ae99`: four review fixes.** Drop the hook without attaching when the ability ends during the hook flight (including late hook data on the server and corrections after an attach); end the ability when a rejection or landing arrives after the button is up; run the server's anchor surface check in the client search too; `ForceNetUpdate` the ASC owner so the rope cue replicates promptly.
- **2026-10-09 08:23 `725b68c`: airborne only.** `IsFalling()` on the owning client. The same change was also left as `airborne_only.patch` in the shared folder.
- **2026-10-10 06:48 `7d3c5b6`: docs.** Talal asked for "a complete mind map of structure and flow of the GA and a documentation file md for it": `Docs/GA_GrappleSwing2.md`. A corrected copy written in the cloud could not be pushed, so Talal said "just pin it in the claude ui" and the GA_GrappleSwing2 Map artifact was pinned; the PC session also published the GA_GrappleSwing2 page, updated to match.
- **2026-10-10 07:19 `2dedc85`: search along the view.** The first answer to the look-direction ask, which turned out to be half a fix.
- **2026-10-10 10:39 `079e1cc` and `dfeab8d`: the look-direction attach.** After Talal chose "Fix, narrow search" and five review rounds: `AgainstMotionDir` in the target data, the turned attach in `AttachRedirect`, and the search back on the velocity unless looking against the motion.
- **2026-10-10 10:41 `6235450`: docs corrected against the code**: a tap during the hook flight still swings, the server clamps the release time, underside scoring and lift-off speed, two missing rejection paths in the state diagram, plus the chaining rules, Forced vs Released ends, lost-source handling, the extra server checks and the look-direction behaviour.
- **2026-10-10 10:52 `e038cc3`: docs for the look-direction attach** in the mind map, activation flow, anchor scoring, networking table and known limits. The branch was merged into redo3 as `bcf1566` (10:51) and `40bc15c` (10:53) by the minimap thread.
- **2026-10-10 11:28 `73aa727` and `ab6e9c4`.** `GA_BPGrappleSwing2` and the updated input, ability and mech Blueprints, and Talal's `GA_Boost` ground-only check.
- **2026-10-11 07:59 `2a8abed` and 08:52 `c3cb456`: `GetGrappleSwing2Phase`**, first as an angle over 90 degrees, then rescaled from the catch to the auto release (see [[Redo3 Mech Swing Animation]]). `c3cb456` also added `AttachArcAngle` to the source, copied in `UpdateStateFrom` and serialized.
- **2026-10-15: path direction lines** given in chat only (not applied, see above).
- **2026-10-16 `808d60c`.** Talal's commit saved `GA_BPGrappleSwing2` again, added the replicated swing phase on `AMyCharPlayer`, and added two backup copies, `GA_GrappleSwing2 (copy).cpp.bakup` and `GA_GrappleSwing2 (copy).h.backup`. Its change to `GA_GrappleSwing2.cpp` is one trailing blank line.
- **2026-10-18 11:59 `8743374`: facing direction.** Talal's local edit, committed by the "Unpushed commits count" thread as one of its topic commits: `FindAnchor` uses the actor forward vector instead of the velocity, with the side effects listed in [[#Search direction]].
- **2026-11-15 14:18 `d334e10`: Blueprint range and cone.** `MaxGrappleDistance` 2000 and `AimAssistConeDeg` 339.5 on `GA_BPGrappleSwing2`, split out of Talal's local changes by the "Push local changes to GitHub" thread.
- **2026-11-23 14:06 `d935af6`: the air jump comes back on the rope.** From the double jump work: `UMyCharacterMovementComponent` resets the jump count while the swing source is in its Swing phase (`bAirJumpResetsOnSwing`), and a new air jump plays the AirJump montage. Tested in PIE on Template_Default with a TEMP slab to grapple: standalone 24/24, listen server client with 60 ms lag 29/29, listen server host 24/24. Merged as PR #17 (`53198d0`, 14:14). No change to `GA_GrappleSwing2` itself.
- **2026-11-25 13:39 `1853bc6`: ship hook reel.** The WIP commit of airship round 2 part B added `FRootMotionSource_GrappleReel2`, the ship search and deck target, `ServerValidateReel`, the server drift check and the ship registration to `GA_GrappleSwing2`, the `Arrived` end reason, and section 10 to `Docs/GA_GrappleSwing2.md`. It also moved the client time stamp alignment into a shared `AlignClientTime` helper. Merged with PR #20 on 2026-11-28 20:09 (`88ce97f`); no later commit changed the grapple files.
- **2026-11-27: pull-in mode planned, not built.** Talal asked: "only when the target under the cursor is lower than the character, do a grapple and roll in (pulled to the surface under the cursor)", with a Blueprint switch. The thread planned it and Talal chose "Below feet" over "Same floor" on a decision card, but no code was written because the coordinator ran threads one at a time with the airship thread first.

## Threads that worked on it

Nine threads, oldest first. The swing itself came from one thread between 2026-10-07 and 2026-10-11; everything after that came from other threads' work: a facing-direction tweak, a Blueprint override, the air jump on the rope and the ship hook. Each entry says where its work landed. The full record of each thread is on [[Redo3 Threads]].

### Spider-Man grapple swing ability

2026-10-07 to 2026-11-27 · branches `claude/project-thread-9166ug` (merged into redo3 on 2026-10-10 as `bcf1566` and `40bc15c`) and `claude/project-thread-99vjzu` (merged on the PC as `146bc6e`, `173a497` and `8142c94`), no PR · [[Redo3 Threads#Spider-Man grapple swing ability|full thread record]]

- **Asked.** A Spider-Man style swing as a Gameplay Ability: momentum carried over from the shot, steering "(not entirely)" by input, the hook's pull and centrifugal force in charge, all logic inside the ability, and multiplayer replication. Then "make it better than it already feels, leave this one as it is, make a GA_GrappleSwing2"; airborne-only activation; "a complete mind map of structure and flow of the GA and a documentation file md for it"; webs that go where the mech looks; the animation hooks covered on [[Redo3 Mech Swing Animation]]; and on 2026-11-27 a pull-in for targets below the cursor.
- **Built.** v1 (`157aa06`). v2 (`09decfd`) from three merged proposals (physics, game feel, networking) in `GrappleSwing2_Spec.md`, then the fixes `0060049` (UE 5.8 compile), `12423b1` (NetCore), `3c35d35` (diagnostics), `0a09127` (WorldDynamic) and `9d4ae99` (four review findings); `725b68c` (falling only); `Docs/GA_GrappleSwing2.md` (`7d3c5b6`, `6235450`, `e038cc3`); the look-direction search and attach (`2dedc85`, `079e1cc`, `dfeab8d`); `GetGrappleSwing2Phase` (`2a8abed`, rescaled in `c3cb456`, which also added `AttachArcAngle`).
- **Checked.** Talal's own `GA_Boost` ground-only check ("ive added myself, just check if good to go"): the first version had the check after the `return` and needed the `CharacterMovementComponent.h` include. It shipped as `ab6e9c4`.
- **Found.** "nothing happens on activate" came from the hex platforms being WorldDynamic while the rope only hooked WorldStatic. `2dedc85` turned out to be half a fix, because the attach kept the old momentum.
- **Decided.** v1 stays untouched next to v2. Talal chose "Fix, narrow search" for the look direction; after five review rounds held webs fired against the motion that ended up behind the player dropped from 69% to 6% in simulation. The rope physics stays on the capsule and only the visual comes from the hand socket. On 2026-11-27 Talal picked "Below feet" over "Same floor" for the pull-in.
- **Problems.** The cloud session's push was refused with 403 because the Claude GitHub App was not installed, so v2 went to the shared folder as a header, source and `git am` patch and was applied on the PC with sha256 checks. A corrected copy of the docs could not be pushed either, so the map artifact was pinned in the Claude UI.
- **Published.** [[Redo3 Artifact - GA_GrappleSwing2]] and [[Redo3 Artifact - GA_GrappleSwing2 Map]], plus the files in [[Redo3 Files - Grapple Swing]].
- **Left open.** The pull-in mode, planned and not built because the coordinator ran threads one at a time with the airship thread first; it needs a fresh device approval. The collapsing anchor tile and the look-direction weak spots under [[#Open items]].

### Hex platform and bridge minimap

2026-10-09 to 2026-10-10 · branch `claude/project-thread-13pepw`, then straight on redo3 · [[Redo3 Threads#Hex platform and bridge minimap|full thread record]] · main page [[Redo3 Hex Minimap]]

- **For this page.** Merged the grapple branch into redo3 (`bcf1566` up to `6235450`, then `40bc15c` for `e038cc3`) on a merge-into-redo3 branch after Talal's "go", then committed Talal's remaining local work, among it `ab6e9c4` (the `GA_Boost` ground-only check) and `73aa727` (`GA_BPGrappleSwing2` with the updated input, ability and mech Blueprints).
- **Problems.** The merge was blocked by untracked older `GA_GrappleSwing2.cpp` and `.h` copies, an old `Docs/GA_GrappleSwing2.md` draft and uncommitted `Aura.Build.cs` and `MultiplayerSessionsSubsystem.h` changes; the copies were moved to `~/premerge` and redo3 was fast-forwarded. The minimap itself was compiled in a separate worktree because the grapple thread was building in the main checkout.
- **Left open.** The two `GA_GrappleSwing2 (copy)` backups stayed untracked on Talal's PC; two files with those names arrived later in Talal's `808d60c` (2026-10-16).

### Count PCG spline sample points

2026-10-14 to 2026-10-15 · nothing committed · [[Redo3 Threads#Count PCG spline sample points|full thread record]] · main page [[Redo3 Hex Platform PCG]]

- **For this page.** Talal pasted `UGA_GrappleSwing2::FindAnchor` and asked for the path spline's direction at the player, "only give me the code lines in chat". The answer read `UMyHexBridgeSubsystem::GetPathSpline()`, found the distance along it and set `Ctx.MoveDirH` from the flattened direction ([[#Path direction lines (offered, not in the code)]]).
- **Found.** The path spline only exists on the server, while `FindAnchor` runs on the owning client, so the lines would only work for the host and in standalone. They were never applied; `8743374` took the facing direction three days later.

### Unpushed commits count

2026-10-18 · straight on redo3 · [[Redo3 Threads#Unpushed commits count|full thread record]]

- **For this page.** Sorted Talal's local changes into topic commits, one of them `8743374`: `FindAnchor` reads the actor forward vector instead of the velocity. The commit message states only the intent; the side effects (the fan always follows the camera, no velocity lead, no apex wait) are worked out under [[#Search direction]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29 · branch `claude/project-thread-0emzt1`, PR #16, #19, #20 and #22 · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Found.** Through round 1 and part A of round 2 the grapple could not hook the ship, because the search rejects pawns; boarding was by hover and boost or a running jump.
- **Built.** The ship hook reel as part B7 of `Docs/Airship/round2/SPEC_B.md`, in the WIP commit `1853bc6` (2026-11-25): `FRootMotionSource_GrappleReel2`, `EvaluateShipHit`, `FindShipDeckTarget`, `ServerValidateReel`, the server drift check with `NotifyIncomingReel`, the `Arrived` end reason, the `AlignClientTime` helper, the match rule `bGrappleShips` and the "AIM + GRAPPLE" HUD hint, plus section 10 of `Docs/GA_GrappleSwing2.md`.
- **Left open.** `RESULTS_B.md` lists the ship hook under "Built but not run in PIE".

### Push local changes to GitHub

2026-11-15 to 2026-11-21 · branch `claude/project-thread-weyt5l` · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **For this page.** Split the `GA_BPGrappleSwing2` overrides (`MaxGrappleDistance` 2000, `AimAssistConeDeg` 339.5) out of Talal's local work as `d334e10`.
- **Left open.** It flagged the 339.5 degree cone against the C++ default of 14.

### Add double jump before hover mode

2026-11-22 to 2026-11-23 · branch `claude/project-thread-6ykoxm`, PR #13 and PR #17 · [[Redo3 Threads#Add double jump before hover mode|full thread record]] · main page [[Redo3 Double Jump and Hover]]

- **Asked.** On 2026-11-23, besides the double jump: the air jump should also come back on a grapple swing.
- **Built.** In PR #13 (`a362a55`), `GA_JumpHover::ChooseAction` returns a plain jump while any root motion source runs, so space on the rope lets go instead of hovering. In PR #17 (`d935af6`), `IsOnGrappleRope` and `bAirJumpResetsOnSwing` on `UMyCharacterMovementComponent` reset the jump count inside the move while the swing source is in its Swing phase.
- **Found and fixed.** The first review found that letting go of the rope with space used up the air jump; `DoJump` now does not jump while a source overrides the velocity, so letting go always leaves one.
- **Tested.** PIE on Template_Default with a TEMP slab to grapple: standalone 24/24, listen server client with 60 ms lag 29/29, listen server host 24/24.

### Merge airship and air jump PRs

2026-11-23 · PR #16 and PR #17 · [[Redo3 Threads#Merge airship and air jump PRs|full thread record]] · main page [[Redo3 Airship Flight and Controls]]

- **For this page.** Opened PR #17 with `d935af6`, its body describing the swing reset and the PIE results above, and merged it at 14:14 as `53198d0`. No reviews or CI checks ran on it.

### Open airship PR B for review

2026-11-28 · PR #20 · [[Redo3 Threads#Open airship PR B for review|full thread record]] · main page [[Redo3 Matches and Lobby]]

- **For this page.** Opened PR #20, whose body says the grapple reels a player onto their own ship from up to 120 m and lists the host's ship hook switch among the match rules. PR #20 merged on 2026-11-28 at 20:09 as `88ce97f`.
- **Left open.** The ship hook is in the PR's list of features built but not run in PIE.

## Artifacts and files

- [[Redo3 Artifact - GA_GrappleSwing2]]: the reference page with a contents rail: mind map, pieces, state machine, flows, end reasons, networking, tuning, Blueprint setup, debugging and known limits.
- [[Redo3 Artifact - GA_GrappleSwing2 Map]]: the same reference as one long sheet with sideways-scrolling diagram cards, plus file paths and a one-line description of the controls.
- [[Redo3 Files - Grapple Swing]]: the design spec `GrappleSwing2_Spec.md` and the design candidates, the cloud-written header, source and patch, `airborne_only.patch`, `look-direction-fix.patch`, the corrected `GA_GrappleSwing2.md`, and the CR_Mech swing notes.

Both artifacts predate `8743374`, `d334e10` and the ship hook. `Docs/GA_GrappleSwing2.md` gained section 10 on the ship hook in `1853bc6` but still describes the velocity-based search.

## Where it lives

| What | Path |
|---|---|
| v2 ability, source, target data, tuning | `Source/Aura/Public/AbilitySystem/Abilities/GA_GrappleSwing2.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing2.cpp` |
| v1 ability and source | `Source/Aura/Public/AbilitySystem/Abilities/GA_GrappleSwing.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing.cpp` |
| Backup copies (not compiled) | `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing2 (copy).cpp.bakup`, `Source/Aura/Public/AbilitySystem/Abilities/GA_GrappleSwing2 (copy).h.backup` |
| Blueprints | `/Game/Level/GAS/GameplayAbilities/GA_GrappleSwing/GA_BPGrappleSwing2`, `/Game/Level/GAS/GameplayAbilities/GA_GrappleSwing/GA_GrappleSwing` (v1) |
| Granted by | `/Game/Level/MechChar/BP_MyCharMech` (StartupAbilities), input in `/Game/Level/PlayerInput/Data/DA_MyInputCofig` |
| Ground-only boost | `Source/Aura/Public/AbilitySystem/Abilities/GA_Boost.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_Boost.cpp` |
| Air jump reset on the rope | `Source/Aura/Public/Character/MyCharacterMovementComponent.h`, `Source/Aura/Private/Character/MyCharacterMovementComponent.cpp` (`IsOnGrappleRope`, `bAirJumpResetsOnSwing`) |
| Ship hook: ship side and rules | `Source/Aura/Public/Airship/AirshipPawn.h` (`NotifyIncomingReel`, `IncomingReelSafetySeconds`), `Source/Aura/Public/Match/MyMatchTypes.h` (`FMyMatchRules::bGrappleShips`), `Source/Aura/Public/Match/MyMatchSettings.h` (`bShipHookOutsideMatch`), `Source/Aura/Private/Match/MyMatchHUDWidget.cpp` (AIM + GRAPPLE hint) |
| Ship hook spec and results | `Docs/Airship/round2/SPEC_B.md` (B7), `Docs/Airship/round2/RESULTS_B.md` |
| NetCore dependency | `Source/Aura/Aura.Build.cs` |
| Compile fix include | `Source/Aura/Public/EOS/MultiplayerSessionsSubsystem.h` |
| Reference doc | `Docs/GA_GrappleSwing2.md` |
| Log category | `LogGrappleSwing2` |

## Open items

- If the tile under the anchor collapses while hooked, the rope stays attached to the empty spot.
- Not play-tested in a real client and server session; the look-against-the-motion attach was only checked in simulation. Known weak spots: a short press while rising fast backward at a low hook pulls less, a tap during a slow backward drift keeps some drift.
- `8743374` turned off the velocity lead of the predicted attach point and the auto-chain apex wait, and makes the fan always follow the camera. Whether that was wanted is not recorded, and `Docs/GA_GrappleSwing2.md` and both artifacts still describe the velocity-based search.
- `AimAssistConeDeg` 339.5 on `GA_BPGrappleSwing2` (C++ 14) puts the inner aim assist ring almost straight behind the view and flattens the aim score.
- `/Game/Level/GAS/GameplayCues`, the project's cue path, has no notify asset for `GameplayCue.GrappleRope`, so outside `bDrawDebug` the rope appears to have no visual yet. Talal's [[12-10-2026]] list has "Grapple NS" on it.
- No "grappling" tag blocks or cancels `GA_JumpHover` while swinging, as the class comment suggests. Since PR #13 its `ChooseAction` returns a plain jump while a root motion source runs, so space on the rope lets go instead of starting the hover.
- AI-controlled characters never find an anchor: the search needs a PlayerController.
- The two `GA_GrappleSwing2 (copy)` backup files from `808d60c` are still in the source folders.
- Pull-in mode ("grapple and roll in") for surfaces at least 1 m below the feet, with a Blueprint on and off bool: planned on 2026-11-27 with Talal's "Below feet" choice (the ground the player stands on still swings), not built. The plan: pull straight to the point under the cursor, stop just short and let go; releasing the button or jumping lets go early with the momentum kept. The thread needs a new device approval when its turn comes.
- The ship hook has not run in PIE (built and compiled only). On machines that only see the rope cue, the rope end stays at the reel's start point while the ship moves on.

## Related

- [[Redo3 Mech Swing Animation]]: `Event.Swing`, the CR_Mech swing section, `GetGrappleSwing2Phase` and the replicated swing phase.
- [[Redo3 Mech Character]]: the mech's other abilities, including `GA_Boost` and `GA_JumpHover`.
- [[Redo3 Double Jump and Hover]]: the air jump that comes back on the rope, and the AirJump montage.
- [[Redo3 Matches and Lobby]]: the team matches, lanes and the `bGrappleShips` rule behind the ship hook.
- [[Redo3 Airship Flight and Controls]]: the airship the ship hook reels onto.
- [[Redo3 Hex Path and Ranking]]: the hex platforms the rope hooks onto, and when they collapse.
- [[Redo3 Hex Platform PCG]]: the spline answers from the same thread as the path direction lines.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]].
- Talal's notes: [[GameplayAbilities]] (granting abilities and input activation), [[12-10-2026]] (the to-do list with "Grapple NS" and "CR_ add grapple arm move"), [[ControlRig]] (Control Rig notes for the mech).

[[Redo3 Hex Minimap]] ← → [[Redo3 Mech Swing Animation]]
