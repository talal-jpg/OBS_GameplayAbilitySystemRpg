↑ [[Redo3 Changes Index]]

# Double Jump and Hover

AuraRedo3 · redo3 · a362a55..d935af6 · 2026-11-22 to 2026-11-23

The player mech's Space key runs one ability, `GA_JumpHover`. Before this work it jumped on the first press and went into the hover (`MOVE_Flying`) on the second. On 2026-11-22 Talal asked for "a double jump, with the second jump taking movement into account", usable once even when the mech is already falling, and the hover "on the third press". Now each press does what fits the movement: on the ground it jumps, in the air it does one air jump that turns the mech toward the movement input, with the air jump used it starts the hover, and while hovering it drops out again.

To make that work in multiplayer without corrections, the jumps and the hover wish go through the character's move stream. A new movement component, `UMyCharacterMovementComponent`, does the air jump and the hover switch inside each move, so the owning client, the server and the replays after a correction all simulate the same thing. The ability only decides what a press means, and on the server it pays the hover's mana. A second round on 2026-11-23 gave the air jump back while the mech hangs on a grapple rope and added an air jump animation (section `AirJump` of `fallToRoll1_Montage`).

State now (origin/redo3): all of it is merged, as PR #13 (`3e0a7ac`) and PR #17 (`53198d0`), and tested in PIE as standalone, listen server host and listen server client with 60 ms lag. The airship work later added deck jump handling to the same movement component (`7e082ba`, PR #19). Hovering is still free, because `GE_HoverCost` holds a mana cost of 0.

## Mind map

```mermaid
mindmap
  root((Double Jump and Hover))
    One key
      GA_JumpHover on Input.Space
      Local Predicted, one per actor
      HandlePress and ChooseAction
      Jump, air jump, hover, drop out
      Free to activate
    What each press does
      Dead or other flying does nothing
      Hovering drops out
      Root motion lets go of the rope
      Ground jump
      Air jump once, also after a ledge
      Hover when the air jump is used
    Air jump
      JumpMaxCount 2
      DoJump marks it
      Upward speed set, not added
      ApplyAirJumpRedirect toward the input
      AirJumpZVelocity, 800 suggested
      Air control left at 0.05
    Hover
      MOVE_Flying holds the height
      ApplyHover every move
      GE_HoverCost every 0.1 s
      Mana cost 0 for now
      Out of mana via GameCustom1
      Boost flies from the hover
      Leaving it can hard land
    One activation
      LandingCheckTick every 0.05 s
      GroundJumpCheckDelay 0.3 s
      FinishWhenReleased
      Held key never repeats
    Client, server and replays
      Hover wish in FLAG_Custom_0
      FSavedMove_MyCharacter
      bWasJumping before the move
      ResetJumpState keeps the count
      Server copy only pays
    Grapple rope
      IsOnGrappleRope
      Jump count 0 on every move
      Letting go keeps the air jump
      Ship reel not counted
    AirJump montage
      OnAirJumped after the redirect
      Owner plays at once
      Unreliable multicast for others
      fallToRoll1_Montage section AirJump
      Root motion off
    Moving decks
      bStayOnVehicleInAir
      CarriedBaseVelocity
      SetPostLandedPhysics
      Hover drops the base
    Tests
      Template_Default in a separate clone
      Round 1 all passed
      Round 2 with a TEMP slab, all passed
      60 ms lag on the client
    Classes
      UGA_JumpHover
      UMyCharacterMovementComponent
      FSavedMove_MyCharacter
      AMyCharPlayer and AMyCharBase
      GE_HoverCost and BP_MyCharMech
    Threads
      Set up Blender MCP and model airship
      Add double jump before hover mode
      Merge double jump PR
      Merge airship and air jump PRs
    Gotchas
      Needs the custom movement component
      Press during the hook flight jumps
      Rising fast gains little
      Rebuild with the editor closed
      Old advice in the grapple comment
    Open items
      Hover still free
      Deck jumps with lag untested
      Left behind by a moving ship
      No StartupMap play test
```

## How it works

```mermaid
flowchart TD
  KEY["Space: Input.Space"] --> GA["GA_JumpHover: ActivateAbility or InputPressed"]
  GA --> CH{"ChooseAction"}
  CH -- "dead, or flying for another reason" --> NONE["None: end once the key is up"]
  CH -- "hovering" --> STOP["SetHover false"]
  CH -- "root motion source, or on the ground" --> JUMP["ACharacter::Jump"]
  CH -- "falling and CanJump" --> JUMP
  CH -- "falling, air jump used, cost payable" --> START["SetHover true"]
  JUMP --> MOVE["Next move: CheckJumpInput, DoJump"]
  START --> REQ["SetHoverRequest: bHoverRequest"]
  STOP --> REQ
  REQ --> FLAG["Next move: bWantsToHover, sent as FLAG_Custom_0"]
  MOVE -- "already falling, a new press" --> AIR["Air jump: upward speed, then ApplyAirJumpRedirect"]
  AIR --> NOTE["AMyCharPlayer::OnAirJumped: AirJump montage"]
  FLAG --> HOV["ApplyHover: MOVE_Flying, or back to MOVE_Falling"]
  HOV --> COST["Server: HoverCostTick pays GE_HoverCost"]
  ROPE["Hanging on a GA_GrappleSwing2 rope"] -- "jump count reset every move" --> MOVE
  LAND["LandingCheckTick: on the ground"] --> FIN["FinishWhenReleased: EndAbility"]
```

1. Space is `Input.Space`. The first press activates `GA_JumpHover` (`InstancedPerActor`, `LocalPredicted`). `ActivateAbility` starts a looping `LandingCheckTick` timer every 0.05 s on the owning machine, and the `HoverCostTick` timer every `HoverCostInterval` (0.1 s) on the server, then handles the press. Later presses during the same activation arrive through `InputPressed` on the owning client.
2. `HandlePress` counts the press (`PressCount`) and asks `ChooseAction` what it means, from the movement state on the owning machine (see [[#What each press does]]).
3. A jump or air jump is a plain `ACharacter::Jump()`. The jump flag goes into the next move, where the engine's `CheckJumpInput` calls `UMyCharacterMovementComponent::DoJump`. `AMyCharPlayer` sets `JumpMaxCount` to 2, so the engine allows one jump in the air.
4. `DoJump` marks a jump that starts while already falling, and is not the held part of an earlier jump, as an air jump. It raises the upward speed to `AirJumpZVelocity` (0 means `JumpZVelocity`). Later in the same move, `UpdateCharacterStateBeforeMovement` turns the horizontal velocity toward that move's input (`ApplyAirJumpRedirect`) and, for a new air jump that is not a replay, calls `AMyCharPlayer::OnAirJumped`, which plays the `AirJump` montage section.
5. Starting or stopping the hover only sets `bHoverRequest` on the movement component (`SetHoverRequest`). Each new local move copies it into `bWantsToHover`, the saved move sends it as `FLAG_Custom_0`, and `ApplyHover` switches a falling character to `MOVE_Flying` while the wish is on, and back to `MOVE_Falling` on the move where it goes off. The server reads the flag in `UpdateFromCompressedFlags` and does the same on the same move.
6. On the server, `HoverCostTick` pays `CostGameplayEffectClass` (`GE_HoverCost`) every 0.1 s while the movement component is hovering. When the mana runs out (and `bEndHoverWhenOutOfMana` is on), it tells the owning client to drop out.
7. While the mech hangs on a `GA_GrappleSwing2` rope, the movement component sets the jump count back to 0 on every move, so the air jump is there after the release.
8. When `LandingCheckTick` sees the mech on the ground again, the activation ends, or waits for the key to come up if it is still held. Landing gives the air jump back.

## Class structure

The ability only decides what a press means; the movement component and its saved move do the jumps and the hover inside each move. The character class changed so it could use that movement component.

```mermaid
classDiagram
  direction TB
  class UMyGameplayAbility
  class UGA_JumpHover {
    +float HoverCostInterval
    +bool bEndHoverWhenOutOfMana
    +float GroundJumpCheckDelay
    +bool bHovering
    +int32 PressCount
    #ActivateAbility()
    #EndAbility()
    #InputPressed()
    #InputReleased()
    #CheckCost() bool
    -ChooseAction() EJumpHoverAction
    -HandlePress()
    -SetHover(bOn)
    -CanPayHoverCost() bool
    -HoverCostTick()
    -OnServerStopHover()
    -LandingCheckTick()
    -FinishWhenReleased()
  }
  class EJumpHoverAction {
    <<enumeration>>
    None
    Jump
    AirJump
    StartHover
    StopHover
  }
  class GA_JumpHover {
    <<Blueprint>>
    Input.Space
    Cost effect GE_HoverCost
  }
  class GE_HoverCost {
    <<Gameplay Effect>>
    Mana cost, 0 for now
  }
  class UCharacterMovementComponent {
    <<engine>>
  }
  class UMyCharacterMovementComponent {
    +bool bAirJumpRedirectsVelocity
    +float AirJumpHorizontalSpeed
    +float AirJumpKeepSpeed
    +float AirJumpZVelocity
    +float AirJumpMinInput
    +bool bAirJumpResetsOnSwing
    +bool bStayOnVehicleInAir
    +int32 AirJumpCount
    +bool bWantsToHover
    -bool bHoverRequest
    -bool bPrevWantsToHover
    -bool bWasJumpingBeforeMove
    -bool bPendingAirJumpRedirect
    -bool bPendingAirJumpNotify
    -FVector CarriedBaseVelocity
    +DoJump(bReplayingMoves, DeltaTime) bool
    +SetHoverRequest(bInHover)
    +IsHovering() bool
    +IsOnGrappleRope() bool
    +GetPredictionData_Client() FNetworkPredictionData_Client
    #UpdateCharacterStateBeforeMovement(DeltaSeconds)
    #UpdateFromCompressedFlags(Flags)
    #ControlledCharacterMove(InputVector, DeltaSeconds)
    #ApplyImpartedMovementBaseVelocity()
    #OnMovementModeChanged(PreviousMovementMode, PreviousCustomMode)
    #SetPostLandedPhysics(Hit)
    -ApplyHover()
    -ApplyAirJumpRedirect()
  }
  class FSavedMove_Character {
    <<engine>>
  }
  class FSavedMove_MyCharacter {
    +uint8 bSavedWantsToHover
    +uint8 bSavedPrevWantsToHover
    +uint8 bSavedWasJumpingBeforeMove
    +Clear()
    +SetMoveFor(C, InDeltaTime, NewAccel, ClientData)
    +PrepMoveFor(C)
    +CanCombineWith(NewMove, InCharacter, MaxDelta) bool
    +GetCompressedFlags() uint8
  }
  class FNetworkPredictionData_Client_Character {
    <<engine>>
  }
  class FNetworkPredictionData_Client_MyCharacter {
    +AllocateNewMove() FSavedMovePtr
  }
  class ACharacter {
    <<engine>>
  }
  class AMyCharBase {
    +AMyCharBase(ObjectInitializer)
  }
  class AMyCharPlayer {
    JumpMaxCount 2 set in the constructor
    +bool bFallingFromFlight
    +float HardLandingMinSpeed
    +TSoftObjectPtr~UAnimMontage~ AirJumpMontage
    +FName AirJumpMontageSection
    +float AirJumpMontagePlayRate
    +bool bAirJumpMontageUsesRootMotion
    +AMyCharPlayer(ObjectInitializer)
    +ResetJumpState()
    +OnAirJumped()
    +Multicast_PlayAirJumpMontage()
    +PlayAirJumpMontage()
  }
  class BP_MyCharMech {
    <<Blueprint>>
    JumpZVelocity 588
  }
  class FRootMotionSource_GrappleSwing2 {
    +EGS2Phase Phase
  }
  UMyGameplayAbility <|-- UGA_JumpHover
  UGA_JumpHover <|-- GA_JumpHover
  UGA_JumpHover --> EJumpHoverAction
  GA_JumpHover ..> GE_HoverCost : pays on the server
  UCharacterMovementComponent <|-- UMyCharacterMovementComponent
  FSavedMove_Character <|-- FSavedMove_MyCharacter
  FNetworkPredictionData_Client_Character <|-- FNetworkPredictionData_Client_MyCharacter
  UMyCharacterMovementComponent ..> FNetworkPredictionData_Client_MyCharacter : GetPredictionData_Client
  FNetworkPredictionData_Client_MyCharacter ..> FSavedMove_MyCharacter : allocates
  ACharacter <|-- AMyCharBase
  AMyCharBase <|-- AMyCharPlayer
  AMyCharPlayer <|-- BP_MyCharMech
  AMyCharPlayer *-- UMyCharacterMovementComponent : SetDefaultSubobjectClass
  UGA_JumpHover ..> UMyCharacterMovementComponent : SetHoverRequest
  UGA_JumpHover ..> AMyCharPlayer : Jump
  UMyCharacterMovementComponent ..> AMyCharPlayer : OnAirJumped
  UMyCharacterMovementComponent ..> FRootMotionSource_GrappleSwing2 : IsOnGrappleRope
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `UGA_JumpHover` | `UMyGameplayAbility` | `AbilitySystem/Abilities/GA_JumpHover.h` | The Space ability, `InstancedPerActor` and `LocalPredicted`: decides each press on the owning machine, pays the hover on the server, ends on landing. `CheckCost` is overridden so activating is free. |
| `EJumpHoverAction` | enum | `GA_JumpHover.h` | What `ChooseAction` picks for a press: None, Jump, AirJump, StartHover or StopHover. |
| `GA_JumpHover` (Blueprint) | `UGA_JumpHover` | `/Game/Level/GAS/GameplayAbilities/GA_JumpHover/` | Sets `Input.Space` and `GE_HoverCost` as the cost effect. |
| `GE_HoverCost` | Gameplay Effect | same folder | The hover's mana cost every 0.1 s; it holds 0 for now. |
| `UMyCharacterMovementComponent` | `UCharacterMovementComponent` | `Character/MyCharacterMovementComponent.h` | New in `a362a55`: the air jump and its turn, the hover switch, the jump count reset on the rope (`d935af6`) and the deck jump fixes (`7e082ba`), all inside the move. |
| `FSavedMove_MyCharacter` | `FSavedMove_Character` | `Character/MyCharacterMovementComponent.cpp` | Saves the hover wish (sent as `FLAG_Custom_0`), the previous wish and `bWasJumping` from before the move (`4358489`). |
| `FNetworkPredictionData_Client_MyCharacter` | `FNetworkPredictionData_Client_Character` | `Character/MyCharacterMovementComponent.cpp` | Allocates the saved move above. |
| `AMyCharPlayer` | `AMyCharBase` | `Character/MyCharPlayer.h` | Constructor with `SetDefaultSubobjectClass<UMyCharacterMovementComponent>`, `JumpMaxCount` 2, `ResetJumpState` that keeps the count in `MOVE_Flying`, the AirJump montage, and `bFallingFromFlight` for the hard landing. |
| `AMyCharBase` | `ACharacter` | `Character/MyCharBase.h` | Its constructor now takes an `FObjectInitializer`, so the player can swap the movement component. |
| `BP_MyCharMech` | `AMyCharPlayer` | `/Game/Level/MechChar/` | `JumpZVelocity` 588 on its CharacterMovement; the place to set `AirJumpZVelocity`. |
| `FRootMotionSource_GrappleSwing2` | `FRootMotionSource` | `AbilitySystem/Abilities/GA_GrappleSwing2.h` | Its `Swing` phase is what `IsOnGrappleRope` looks for ([[Redo3 Grapple Swing]]). |

`FSavedMove_MyCharacter` and `FNetworkPredictionData_Client_MyCharacter` are declared in the .cpp, not a header, and the movement component lists the saved move as a friend. `GA_JumpHover.cpp` also holds the `JumpHover` namespace with `StopHoverEvent` (`GameCustom1`) and the log category `LogJumpHover`.

## What each press does

`ChooseAction` (owning client or listen host) checks, in order:

| State on the owning machine | Action | What happens |
|---|---|---|
| No character or movement component, or `State.Dead` on the ASC | None | Nothing |
| `bHovering` | StopHover | `SetHover(false)`: back to falling on the next move |
| `HasRootMotionSources()` (the grapple swing) | Jump | The jump flag lets go of the rope. `DoJump` does not jump there, so the air jump is kept |
| `IsMovingOnGround()` | Jump | Ground jump. `LastGroundJumpTime` is recorded |
| `IsFalling()` and `CanJump()` | AirJump | The air jump (also once after walking off a ledge) |
| `IsFalling()`, air jump used, `CanPayHoverCost()` | StartHover | `SetHover(true)`: `MOVE_Flying` from the next move |
| `IsFalling()`, air jump used, cost not payable | None | Nothing |
| Anything else (flying for another reason such as `GA_BoostBP`, swimming) | None | Nothing |

A None on the first press of an activation ends the activation once the key is up (`FinishWhenReleased`).

Why `CanJump()` gives exactly one air jump: with `JumpMaxCount` 2 the engine allows a jump while `JumpCurrentCount` is below 2, and it counts a first press that comes while already falling (walked off a ledge) as one jump already used. So a ledge fall also gets exactly one air jump. `CanJump()` is false in `MOVE_Flying`, so a press in the hover is never a jump.

The press sequence from the ground is therefore jump, air jump, hover, drop out, hover again, and so on until the mech lands. Dropping out does not give the air jump back (see [[#Client, server and replays]]).

## The air jump

`UMyCharacterMovementComponent::DoJump(bool bReplayingMoves, float DeltaTime)`:

- If root motion owns the velocity (`HasAnimRootMotion()` or `CurrentRootMotion.HasOverrideVelocity()`, which is the case for the grapple swing source in its Swing phase and for root motion montages), it returns false. No jump happens and the air jump is kept. The jump flag still travels with the move, and that is what lets go of the rope.
- `bAirJump = IsFalling() && !CharacterOwner->bWasJumping`, read before `Super::DoJump`, which switches to `MOVE_Falling`.
- After a successful `Super::DoJump`, and only for an air jump, it sets `bPendingAirJumpRedirect` and, when not replaying, `bPendingAirJumpNotify`. For an air jump it also raises the upward speed to `UpSpeed` with `Velocity.Z = Max(Velocity.Z, UpSpeed)` (through `SetGravitySpaceZ` when the character has custom gravity), because the engine's `DoJump` only does that on the first jump (or with `bDontFallBelowJumpZVelocityDuringJump`). It sets the upward speed, it does not add to it. `AirJumpCount` counts new air jumps for debugging and tests.

`DoJump` runs before the move's acceleration is set (`CheckJumpInput` comes first in `ControlledCharacterMove` and `MoveAutonomous`), so the turn waits for `UpdateCharacterStateBeforeMovement` of the same move, which runs after it. `ApplyAirJumpRedirect`:

1. Does nothing when `bAirJumpRedirectsVelocity` is off or root motion owns the velocity.
2. Takes this move's input from `Acceleration` projected onto the horizontal plane. `InputStrength` is its size over `GetMaxAcceleration()`, clamped to 0..1. Below `AirJumpMinInput` (0.1) only the upward kick happens.
3. Splits the velocity into vertical and horizontal, and takes the horizontal part relative to `CarriedBaseVelocity` (zero unless the mech left a moving base, see [[#Jumps on a moving deck]]).
4. `BaseSpeed = (AirJumpHorizontalSpeed, or MaxWalkSpeed when 0) x InputStrength`. `NewSpeed = Max(horizontal speed x AirJumpKeepSpeed, BaseSpeed)`.
5. `Velocity = Vertical + Carried + InputDirection x NewSpeed`. A fast mech keeps its speed in the new direction, a slow one gets at least the walk speed scaled by the input.

Settings on the CharacterMovement component (category `Character Movement: Jumping / Falling|Air Jump`, except `bWantsToHover`, which is under `|Hover`):

| Property | Default | Meaning |
|---|---|---|
| `bAirJumpRedirectsVelocity` | true | Turn the horizontal velocity toward the input on the air jump |
| `AirJumpHorizontalSpeed` | 0 | Horizontal speed at full input (cm/s). 0 means `MaxWalkSpeed` |
| `AirJumpKeepSpeed` | 1 | How much of the earlier horizontal speed is kept in the new direction (0..1) |
| `AirJumpZVelocity` | 0 | Upward speed of the air jump (cm/s). 0 means `JumpZVelocity` |
| `AirJumpMinInput` | 0.1 | Input below this fraction keeps the current direction (only the upward kick) |
| `bAirJumpResetsOnSwing` | true | Hanging on a `GA_GrappleSwing2` rope gives the air jump back (from `d935af6`) |
| `AirJumpCount` | 0 | Transient, visible: air jumps on this machine, not counting replays |
| `bWantsToHover` | false | Transient, visible: hover wish of the move being simulated |

On `BP_MyCharMech` `JumpZVelocity` is 588 with gravity 980, so a jump lifts the feet 176 cm and a jump plus the air jump at its top 353 cm (measured in the airship round 2 tests, `Docs/Airship/CPP_NOTES.md`). When Talal asked how to make the second jump go higher, the answer was Air Jump Z Velocity on `BP_MyCharMech`'s CharacterMovement (for example 800). An extra air control setting for the air jump was offered (Air Control is 0.05 for every fall) and Talal declined it: "no need for air jump air control".

## The hover

The hover existed before this work. What changed is how it starts, how it is predicted and how it is paid for.

- **Switching.** `ApplyHover` runs in `UpdateCharacterStateBeforeMovement` on every move. While `bWantsToHover` is on, a falling character is set to `MOVE_Flying`; this happens on every move while wished, so a correction that put the mech back in falling is re-applied in the replay. When the wish goes from on to off (`bPrevWantsToHover` true, `bWantsToHover` false) and the mode is `MOVE_Flying`, it drops to `MOVE_Falling`. Only on that change, so other flying, such as `GA_BoostBP`'s, is left alone.
- **On this machine.** `IsHovering()` is `bWantsToHover && MovementMode == MOVE_Flying`. The ability keeps its own `bHovering` (the owning machine's request, or what the server copy last saw in the moves).
- **What it does in play.** `MOVE_Flying` has no gravity, so the mech holds its height. The airship tests measured the hover after jump plus air jump at 353 cm above the take-off, moving level at 600 cm/s.
- **Cost.** Activating `GA_JumpHover` is free: `CheckCost` is overridden to return true, so jumps cost nothing. `CostGameplayEffectClass` (`GE_HoverCost`, set on the Blueprint) is the hover's cost: `HoverCostTick` calls `ApplyCost` every `HoverCostInterval` (0.1 s) on the server while the movement component hovers, and `CanPayHoverCost` (the normal `CheckCost`, or true with costs ignored) decides whether a press may start the hover. While `State.Boosting` is on the ASC the hover is not charged, because `GA_BoostBP` pays for its own flight. The asset currently holds a mana cost of 0, so hovering is free in practice (the airship tests read mana 96 before and after). `GE_HoverCost` and `GE_BoostCost` are on [[Redo3 Mech Character]].
- **Out of mana.** With `bEndHoverWhenOutOfMana` (default true), the server ends the hover when the cost cannot be paid. On a listen host it calls `SetHover(false)` itself. For a remote client the hover is the client's wish in its moves, so the server sends the generic replicated event `GameCustom1` (`JumpHover::StopHoverEvent`) with `ClientSetReplicatedEvent` and sets `bServerStopSent`. The client's `OnServerStopHover` consumes it and calls `SetHover(false)`.
- **Boost from the hover.** `GA_Boost` refuses only a falling character and `GA_GrappleSwing2` accepts only a falling one, so in the hover Shift boosts instead of grappling. The airship round 2 tests found that `GA_BoostBP` only flies while the mech is in `MOVE_Flying`, which in play means the hover: the way up to a flying ship's deck is Space three times, then Shift and W ([[Redo3 Airship Turrets and Crew]]).
- **Leaving the hover** is a fall from flight, so `AMyCharPlayer::bFallingFromFlight` is set, and a landing faster than `HardLandingMinSpeed` (1200 cm/s) plays the [[Redo3 Mech Character#Hard landing|hard landing]] roll. One miss in an early test run came from the test's own 12 m drop triggering that roll.

## One activation per stretch in the air

One activation lasts from the first press until the mech lands, so holding Space never repeats a jump or starts a hover by itself.

- `LandingCheckTick` (every 0.05 s on the owning client or host) runs after the movement tick, so a correction's replay is already done and only real landings count. While the mech is off the ground it sets `bLeftGround`.
- On the ground: if the ability still thinks it hovers (something else, such as `GA_BoostBP` ending on the ground, put the mech down), it calls `SetHover(false)`. It then finishes if the mech had left the ground, if there was no ground jump, or if `GroundJumpCheckDelay` (0.3 s) has passed since the ground jump. The delay covers a jump that has not been simulated yet, and ends an activation whose ground jump was blocked.
- `FinishWhenReleased` ends the ability at once if the key is up. If it is still held, it sets `bEndWhenReleased` and `InputReleased` ends it later; ending while held would let the held key activate it again, one jump per landing. A new press while waiting (focus lost, the release never came) clears `bEndWhenReleased` and is handled as a press.
- `EndAbility` clears both timers, drops the hover on the owning machine (the server follows through the moves), resets `bHovering` and unbinds the `GameCustom1` delegate.

Presses, actions and ends are logged on `LogJumpHover` at Verbose (press number, action, movement mode and jump count); running out of mana is logged at Log.

## Client, server and replays

```mermaid
sequenceDiagram
  participant OC as Owning client
  participant SV as Server
  participant OT as Other clients
  OC->>OC: GA_JumpHover HandlePress picks the action
  OC->>OC: New move with the jump flag or the hover wish, saved as FSavedMove_MyCharacter
  OC->>SV: Move with the jump flag and FLAG_Custom_0
  SV->>SV: Same move: DoJump, ApplyAirJumpRedirect, ApplyHover
  SV->>OT: Multicast_PlayAirJumpMontage on a new air jump
  SV->>SV: Server copy of GA_JumpHover pays GE_HoverCost every 0.1 s while hovering
  SV-->>OC: Out of mana: GameCustom1 replicated event
  OC->>OC: OnServerStopHover clears the wish, the next moves drop out
  SV-->>OC: Correction
  OC->>OC: Replay: PrepMoveFor restores bWasJumping and bPrevWantsToHover
```

The design choice, from the thread: use the engine's two jumps and do the turn inside the movement code, not in the ability, so a client is not snapped back by server corrections.

| Machine | What runs |
|---|---|
| Owning client | Decides every press (`HandlePress`), simulates the moves, plays the air jump montage at once, drops out when told |
| Server, remote client's activation | The jumps and the hover arrive with the client's moves. Its copy of the activation only starts `HoverCostTick`, mirrors `bHovering` from the movement component and sends the stop when out of mana. It ends when the client ends it |
| Listen host or standalone | Both: decides presses, simulates, pays, and stops its own hover |
| Other clients | Follow the replicated movement; the air jump montage comes by multicast |

`FSavedMove_MyCharacter` (with `FNetworkPredictionData_Client_MyCharacter`, which allocates it, returned by `GetPredictionData_Client`) saves per move:

| Saved field | Taken from | Used for |
|---|---|---|
| `bSavedWantsToHover` | `bWantsToHover`, copied from `bHoverRequest` at the start of each new local move in `ControlledCharacterMove` | Sent as `FLAG_Custom_0` in `GetCompressedFlags`. The server and replays get it back through `UpdateFromCompressedFlags` |
| `bSavedPrevWantsToHover` | `bPrevWantsToHover` | Restored in `PrepMoveFor`, so a replay sees the same on to off change and drops out on the same move |
| `bSavedWasJumpingBeforeMove` | `bWasJumpingBeforeMove`, set in `ControlledCharacterMove` before `CheckJumpInput` | Restored to `ACharacter::bWasJumping` in `PrepMoveFor` (`4358489`) |

`CanCombineWith` refuses to merge two moves whose three values differ. `bHoverRequest` is never saved: a replay sets `bWantsToHover` from the saved moves and never loses a request made since.

The replay bug fixed in `4358489`: the engine's saved move stores `bWasJumping` after the move's `CheckJumpInput` (in `SetInitialPosition`). In a correction replay the press move therefore looked like the held part of a jump: the jump count did not go up and `DoJump` did not see an air jump, so the turn toward the input was lost. `a362a55` had worked around it with an `AMyCharPlayer::CheckJumpInput` override that cleared `bWasJumping` for a press with `JumpKeyHoldTime` 0 while `bClientUpdating`; the second review found that a replay in the same tick as a new press could defeat that guess. `4358489` removed the override and saves the value from before the move instead.

`AMyCharPlayer::ResetJumpState` keeps the jump count in `MOVE_Flying`. According to the override's code comment, the engine clears the count in every mode but falling, flying included, on mode changes and in the replay after a correction (`FSavedMove_Character::PrepMoveFor`); the engine source itself was not checked for this page. Without the override, entering the hover would give the air jump back. With it, only landing (or a grapple rope) does.

What changed on the class itself: `AMyCharPlayer`'s constructor takes an `FObjectInitializer` and calls `SetDefaultSubobjectClass<UMyCharacterMovementComponent>(ACharacter::CharacterMovementComponentName)`, which needed `AMyCharBase`'s constructor to take one too (`AMyCharBase(const FObjectInitializer& ObjectInitializer = FObjectInitializer::Get())`). Because the movement component class changed, hot reload could not pick it up: Talal's editor had to be closed for a full rebuild.

## Air jump after a grapple swing

`d935af6` (PR #17) answered Talal's follow-up that the air jump should come back on a grapple swing. The swing itself is on [[Redo3 Grapple Swing]].

- `IsOnGrappleRope()` looks through `CurrentRootMotion.RootMotionSources` for an `FRootMotionSource_GrappleSwing2` whose `Phase` is `EGS2Phase::Swing` (on the rope, not the `Travel` phase while the hook flies).
- At the end of `UpdateCharacterStateBeforeMovement`, with `bAirJumpResetsOnSwing` on, it sets `JumpCurrentCount` and `JumpCurrentCountPreJump` to 0 on every move on the rope. It runs inside the move, so the server and replays do the same.
- In the Swing phase the source's accumulate mode is `Override`, so `DoJump` refuses to jump. The Space press that lets go of the rope therefore does not use the air jump: `ChooseAction` returns Jump for any root motion source, the jump flag travels with the move, and the swing source reads it (`ReadMoveJump`) and ends with `EGS2EndReason::JumpReleased` (`bJumpReleases` true, no earlier than `MinSwingTimeAfterAttach` 0.12 s after the hook attaches).
- After any release (jump, button or auto release) one air jump is left, then the hover on the next press.
- `GA_GrappleSwing2::CanActivateAbility` needs a falling character on the owning client, and the hover is `MOVE_Flying`, so the grapple cannot start from the hover.
- The ship hook reel that PR #20 added later (`FRootMotionSource_GrappleReel2`, `1853bc6`) is not checked: `IsOnGrappleRope` looks only for the swing source, so reeling onto a ship does not give the air jump back. A jump lets go of the reel as it does the swing, and `DoJump` does not jump while the reel overrides the velocity.

Before `d935af6`, `a362a55` had already protected the release press (the first review found that letting go of the grapple with Space used up the air jump), but a swing did not give a used air jump back.

## The AirJump montage

Also from `d935af6`. Talal asked for section `AirJump` of `/Game/Assets/Characters/Mech/SKM_mech/Animations/fallToRoll1_Montage` to play on every air jump.

1. `DoJump` sets `bPendingAirJumpNotify` for a new air jump that is not a replay. In the same move, after the redirect (so the montage cannot change this move's velocity), `UpdateCharacterStateBeforeMovement` calls `AMyCharPlayer::OnAirJumped`. That happens on the owning client when it simulates the press, and on the server when it runs the client's move.
2. `OnAirJumped`: the locally controlled mech plays the montage at once (`PlayAirJumpMontage`). On the authority it also calls `Multicast_PlayAirJumpMontage` (`NetMulticast`, `Unreliable`).
3. The multicast plays it everywhere the mech is not locally controlled: other clients, and the server's copy of a remote player. The owner and a listen host do not play it twice.
4. `PlayAirJumpMontage` loads the soft pointer (it is already loaded in `BeginPlay`, "not on the first air jump"), plays `AirJumpMontageSection` if the montage has it (otherwise from the start) at `AirJumpMontagePlayRate`, and with `bAirJumpMontageUsesRootMotion` off calls `PushDisableRootMotion` on the montage instance.

| Property (category `AirJump`) | Default | Notes |
|---|---|---|
| `AirJumpMontage` | `/Game/Assets/Characters/Mech/SKM_mech/Animations/fallToRoll1_Montage` | `TSoftObjectPtr<UAnimMontage>` |
| `AirJumpMontageSection` | `AirJump` | None or missing: from the start |
| `AirJumpMontagePlayRate` | 1 | ClampMin 0.01 |
| `bAirJumpMontageUsesRootMotion` | false | `fallToRoll1` has root motion; off, the air jump's velocity moves the mech and the montage is only the pose |

The assets are Talal's: `fallToRoll1` (the animation) and `fallToRoll1_Montage`, both in `Content/Assets/Characters/Mech/SKM_mech/Animations/`. Only the montage had been saved to disk at first, so the section would have played nothing; Talal saved the animation and both were copied byte-identical into the commit. They are binary, and nothing records how the `AirJump` section is cut. The hard landing uses a different montage in the same folder, `AM_fallToRoll_Montage`.

## Jumps on a moving deck

Not part of this page's commits, but it changed the same class: `7e082ba` (2026-11-27, airship round 2, merged with PR #19 on 2026-11-28) fixed jumps on the deck of a flying ship. At 48 m/s a jump slid 1.7 m on landing, the capsule hit the ship ahead of it, and an air jump with a direction key threw the mech off the ship at the ship's speed. The details are in `Docs/Airship/CPP_NOTES.md` section 15.10 and on [[Redo3 Airship Turrets and Crew]]. What it added to `UMyCharacterMovementComponent`:

- `bStayOnVehicleInAir` (default true): in `OnMovementModeChanged`, when the mode becomes falling and the base is under a pawn that simulates physics (the airship), the engine's `bStayBasedInAir` is set, so a jump stays in the ship's frame until it lands or is no longer over the ship. The ground, the hex platforms and collapsing bridge parts are left as before.
- `CarriedBaseVelocity`: the velocity the engine gave when the mech left a moving base (`ApplyImpartedMovementBaseVelocity`), cleared when the mode is no longer falling. `ApplyAirJumpRedirect` turns only the velocity relative to it, so the air jump keeps the ship's speed. It is not saved with the moves.
- `SetPostLandedPhysics`: landing on a moving base takes the base's velocity off when that leaves the smaller speed.

Measured in the round 2 tests: an air jump with a side key on the flying deck moved 5 cm along the hull and 3 m to the side in 0.5 s. A client's air jump on a flying deck and deck jumps with lag were not tested. The hover drops the base, so a hovering player is left behind by a moving ship.

## Tests

All runs were scripted PIE checks on `Template_Default`, in a separate clone on Talal's PC (`/mnt/new_partition/UnrealProjects/_JumpHoverWork`), so Talal's AuraRedo3 and its uncommitted edits stayed untouched.

| Round | Standalone | Listen server, client | Listen server, host |
|---|---|---|---|
| 1 (`a362a55`, `4358489`) | 20/20 | 25/25, no lag and 60 ms each way | 20/20 |
| 2 (`d935af6`, with a TEMP slab to grapple) | 24/24 | 29/29 at 60 ms | 24/24 |

Round 1 covered the jump, the air jump direction, the hover, dropping out, no second air jump after a hover, the ledge fall, a held key, fast taps and running out of mana, with no client corrections from the jumps or the hover. Round 2 covered the jump count 0 on the rope (owner and server), the air jump after letting go, and the montage on the owner, the server copy and the other client.

## Gotchas

- `GA_JumpHover` needs `UMyCharacterMovementComponent`: on any other character `ActivateAbility` ends at once.
- A Space press while the hook is still flying (the swing source's `Travel` phase is additive, not override) is a normal air jump if one is left, read from the code and not covered by the tests; only on the rope does it let go without jumping.
- The air jump sets the upward speed rather than adding to it, so an air jump while still rising fast does little upward.
- The montage multicast is unreliable: under packet loss other players may miss the pose. The velocity is not affected.
- Dropping out of a high hover can end in the hard landing roll.
- After a change to the movement component class, close the editor and rebuild; hot reload does not pick it up.
- `GA_GrappleSwing2`'s class comment (from `09decfd`, 2026-10-08) and setup step 4 of `Docs/GA_GrappleSwing2.md` still suggest blocking `GA_JumpHover` during a swing because it "changes the movement mode without prediction". Since PR #13 the hover goes through the saved moves and a press on the rope only lets go, so that advice reads as out of date.

## How it changed

- **Before (since `dbd916d`, 2026-07-03, older than the baseline).** `GA_JumpHover` used `WaitInputPress` and `WaitInputRelease` tasks. On activation it jumped if `CanJump()` and ended 0.2 s later; otherwise it set `MOVE_Flying` directly in the ability and called `CommitAbility` every 0.1 s on a timer. A press while active set `MOVE_Falling`. With the engine's single jump, that meant jump on the first press, hover on the second. The cost timer was never cleared after the first hover, the hover never ended on empty mana, and the mode changes were not predicted.
- **2026-11-22: the request.** Talal asked for the double jump with the second jump following the movement input, usable once when already falling, and the hover on the third press. The session worked in the separate clone on branch `claude/project-thread-6ykoxm`. An independent review of the first version found five multiplayer problems: a server correction could cancel a hover, give the air jump back after a hover, or skip the turn toward the input on replay, and letting go of the grapple with Space used up the air jump. They were fixed before the commit by sending the hover wish through the saved moves, keeping the jump count through replays and the hover, and refusing the jump under root motion.
- **2026-11-22 15:58 `a362a55`: double jump, air jump toward the input, hover on the third press.** New `UMyCharacterMovementComponent` (`DoJump`, `UpdateCharacterStateBeforeMovement`, `ApplyAirJumpRedirect`, `ApplyHover`, `FSavedMove_MyCharacter` with the hover wish as `FLAG_Custom_0`, the air jump settings). `AMyCharPlayer`: `FObjectInitializer` constructor with the new movement component, `JumpMaxCount` 2, `ResetJumpState` and a `CheckJumpInput` override for replays. `AMyCharBase`: `FObjectInitializer` constructor. `GA_JumpHover` rewritten (`ChooseAction`, `HandlePress`, `HoverCostTick`, `OnServerStopHover`, `LandingCheckTick`, `FinishWhenReleased`, free `CheckCost`), which also fixed the cost timer that was never cleared.
- **2026-11-22 16:12 `4358489`: `bWasJumping` restored in replays.** A second review found that the saved move keeps `bWasJumping` from after the jump. The saved move now keeps the value from before the move and `PrepMoveFor` restores it; the `AMyCharPlayer::CheckJumpInput` guess based on `JumpKeyHoldTime` was removed.
- **2026-11-22 16:51 `3879095`: redo3 merged into the branch.** PR #12 (Mech Sentinels circling their player and firing bullets, [[Redo3 Mech Sentinel Updates]]) had merged into redo3 at 16:20 as `4c3b9ef`. This merge brought its 13 files (Mech Sentinel orbit and bullet code, `NS_MechSentinelBullet` and one line of `Config/DefaultGame.ini`) into the branch with no conflicts and a clean build. The "Merge double jump PR" thread checked that the two touch no common files and that the result is exactly both combined.
- **2026-11-22 16:53 PR #13 merged as `3e0a7ac`** ("GA_JumpHover: double jump with an air jump toward the input, hover on the third press"), on Talal's "merge and update". GitHub refused Talal as reviewer because Talal is the PR's author, so Talal was assigned instead. Before the update the session warned that Talal's locally modified `BP_MyCharMech` clashed with PR #11 already on redo3; the PR did not touch those edited files, and the fast-forward of Talal's AuraRedo3 changed only the 8 jump and hover C++ files, with the 17 local edits byte-identical and a backup kept. The rebuild waited while the airship thread had the editor (the threads working on Talal's PC took turns with Unreal through a shared lock, `/mnt/new_partition/UnrealProjects/.ue_lock`, because memory was tight).
- **Follow-up after PR #13:** Talal asked how to raise the air jump; the answer was `AirJumpZVelocity` on `BP_MyCharMech`'s CharacterMovement.
- **2026-11-23 14:06 `d935af6`: the air jump comes back on a grapple swing and plays the `AirJump` montage.** Talal said no extra air control was needed. Added `bAirJumpResetsOnSwing`, `IsOnGrappleRope`, `bPendingAirJumpNotify`, `AMyCharPlayer::OnAirJumped`, `Multicast_PlayAirJumpMontage`, `PlayAirJumpMontage` and the `AirJump` properties, plus Talal's `fallToRoll1` and `fallToRoll1_Montage` once Talal had saved the missing animation.
- **2026-11-23 14:14 PR #17 merged as `53198d0`** ("Air jump: comes back on a grapple swing, plays the AirJump montage"). The coordinator relayed Talal's "go" from the double jump thread to the thread that had merged the airship PR #16 at 12:35, which opened PR #17 from `d935af6` on top of `615ab3a` and merged it a minute later. Talal's AuraRedo3 was fast-forwarded again (17 local edits byte-identical, backup kept) and AuraEditor rebuilt.
- **2026-11-27 `7e082ba` (airship round 2, not this page's work):** deck jumps on a flying ship, see [[#Jumps on a moving deck]].

## Threads that worked on it

Four threads, oldest first. One thread built and tested everything in a separate clone; two short threads opened and merged its pull requests; the airship thread later changed the same movement component for jumps on a flying deck. The full record of each thread is on [[Redo3 Threads]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29 · branch `claude/project-thread-0emzt1`, this part in PR #19 (`7e082ba`) · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Found.** In the round 2 tests a jump on a deck flying at 48 m/s slid 1.7 m on landing, and an air jump with a direction key threw the mech off the ship. `GA_BoostBP` only flies in `MOVE_Flying`, so the way up to a flying deck is the hover: Space three times, then Shift and W.
- **Built.** `bStayOnVehicleInAir`, `CarriedBaseVelocity` and the `SetPostLandedPhysics` change on `UMyCharacterMovementComponent` (`7e082ba`, 2026-11-27, merged with PR #19 on 2026-11-28), documented in `Docs/Airship/CPP_NOTES.md` section 15.10 ([[#Jumps on a moving deck]]).
- **Measured.** A jump lifts the feet 176 cm and a jump plus the air jump 353 cm; the hover moves level at 600 cm/s; mana read 96 before and after hovering, because `GE_HoverCost` holds 0.
- **Left open.** A client's air jump on a flying deck and deck jumps with lag were not tested, and a hovering player is left behind by a moving ship.

### Add double jump before hover mode

2026-11-22 to 2026-11-23 · branch `claude/project-thread-6ykoxm`, PR #13 and PR #17 · [[Redo3 Threads#Add double jump before hover mode|full thread record]]

- **Asked.** "a double jump, with the second jump taking movement into account", usable once even when already falling, and the hover "on the third press". Then how to raise the second jump's Z velocity. On 2026-11-23: no extra air control, the air jump back on a grapple swing, and section `AirJump` of `fallToRoll1_Montage` on every air jump.
- **Built.** In a separate clone (`/mnt/new_partition/UnrealProjects/_JumpHoverWork`), so Talal's AuraRedo3 and its uncommitted edits stayed untouched: `UMyCharacterMovementComponent` with its saved move, the `FObjectInitializer` constructors, `JumpMaxCount` 2, `ResetJumpState` and the rewritten `GA_JumpHover` (`a362a55`); `bWasJumping` restored in replays (`4358489`); the rope reset and the AirJump montage (`d935af6`).
- **Decided.** The engine's two jumps, with the turn done inside the movement code rather than in the ability, so a client is not snapped back by corrections. Talal said "no need for air jump air control"; the answer for a higher second jump was Air Jump Z Velocity on `BP_MyCharMech` (for example 800).
- **Found and fixed.** The first review found five multiplayer problems: a correction could cancel a hover, give the air jump back after a hover, or skip the turn on replay, and letting go of the grapple with Space used up the air jump. The second review found the saved move kept `bWasJumping` from after the jump, which `4358489` fixed.
- **Tested.** Scripted PIE on `Template_Default`: round 1 standalone 20/20, listen server client 25/25 with up to 60 ms lag, host 20/20, no corrections from the jumps or the hover; round 2 with a TEMP slab to grapple, 24/24, 29/29 and 24/24.
- **Problems.** RAM on the shared PC was tight (Talal's editor used 8.6 GB, later 13 GB), so the session asked before testing and used the shared Unreal lock; the rebuild after PR #13 waited while the airship thread had the editor. `fallToRoll1` was not on disk at first, so Talal saved it. Changing the movement component class meant a full rebuild with the editor closed.
- **Published.** Nothing beyond the PR bodies and commit messages. AuraRedo3 was fast-forwarded after each PR with backups and Talal's 17 local edits kept byte-identical.

### Merge double jump PR

2026-11-22 · PR #13 · [[Redo3 Threads#Merge double jump PR|full thread record]]

- **For this page.** Carried out Talal's "merge and update": checked that the double jump and PR #12 (merged into the branch as `3879095`) touch no common files and that the result is exactly both combined, opened PR #13 and merged it at 16:53 as `3e0a7ac`, then sent the merge commit through the coordinator for the AuraRedo3 update.
- **Problems.** GitHub refused Talal as reviewer because Talal authored the PR, so Talal was set as assignee instead.

### Merge airship and air jump PRs

2026-11-23 · PR #16 and PR #17 · [[Redo3 Threads#Merge airship and air jump PRs|full thread record]] · main page [[Redo3 Airship Flight and Controls]]

- **For this page.** After merging the airship PR #16 at 12:35, opened PR #17 from `d935af6` on top of `615ab3a` on Talal's relayed "go" and merged it at 14:14 as `53198d0`. No reviews or CI checks ran on it.

## Artifacts and files

No artifact or shared-folder file was made for the double jump and hover. The commit messages, the PR bodies and the thread are the record; the deck jump notes are in `Docs/Airship/CPP_NOTES.md` section 15.10.

## Where it lives

| What | Path |
|---|---|
| Ability | `Source/Aura/Public/AbilitySystem/Abilities/GA_JumpHover.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_JumpHover.cpp` (`ChooseAction`, `HandlePress`, `SetHover`, `HoverCostTick`, `OnServerStopHover`, `LandingCheckTick`, `FinishWhenReleased`, log category `LogJumpHover`) |
| Ability Blueprint and hover cost | `/Game/Level/GAS/GameplayAbilities/GA_JumpHover/GA_JumpHover`, `/Game/Level/GAS/GameplayAbilities/GA_JumpHover/GE_HoverCost` |
| Movement component | `Source/Aura/Public/Character/MyCharacterMovementComponent.h`, `Source/Aura/Private/Character/MyCharacterMovementComponent.cpp` (`DoJump`, `UpdateCharacterStateBeforeMovement`, `ApplyAirJumpRedirect`, `ApplyHover`, `IsOnGrappleRope`, `FSavedMove_MyCharacter`, `FNetworkPredictionData_Client_MyCharacter`) |
| Player character | `Source/Aura/Public/Character/MyCharPlayer.h`, `Source/Aura/Private/Character/MyCharPlayer.cpp` (constructor, `JumpMaxCount`, `ResetJumpState`, `OnAirJumped`, `Multicast_PlayAirJumpMontage`, `PlayAirJumpMontage`, `AirJump` properties) |
| Base character | `Source/Aura/Public/Character/MyCharBase.h`, `Source/Aura/Private/Character/MyCharBase.cpp` (`FObjectInitializer` constructor) |
| Grapple swing source | `Source/Aura/Public/AbilitySystem/Abilities/GA_GrappleSwing2.h`, `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing2.cpp` (`FRootMotionSource_GrappleSwing2`, `EGS2Phase`, `bJumpReleases`) |
| Air jump montage | `/Game/Assets/Characters/Mech/SKM_mech/Animations/fallToRoll1`, `/Game/Assets/Characters/Mech/SKM_mech/Animations/fallToRoll1_Montage` |
| Player Blueprint | `/Game/Level/MechChar/BP_MyCharMech` (`JumpZVelocity` 588 on its CharacterMovement) |
| Input tag | `Input.Space` (`MyTags::Input_Space`), declared in `Source/Aura/Public/AbilitySystem/Data/MyGameplayTags.h`, defined in `Source/Aura/Private/AbilitySystem/Data/MyGameplayTags.cpp` |
| Deck jump notes | `Docs/Airship/CPP_NOTES.md` section 15.10 |

## Open items

- `GE_HoverCost` holds a mana cost of 0, so the hover is free until Talal sets a cost.
- From the airship notes: a client's air jump on a flying deck, deck jumps with lag, and the hover or grapple started from a moving deck are not tested. `CarriedBaseVelocity` is not saved with the moves, so a replay that starts in the air after a landing has no carried velocity until the next correction.
- A hovering player is left behind by a moving ship.
- The suggestion in `GA_GrappleSwing2`'s class comment to block `GA_JumpHover` while swinging was not acted on (see [[#Gotchas]]).
- The tests ran on `Template_Default`; a play test on StartupMap is not recorded.

## Related

- [[Redo3 Mech Character]]: the rest of the mech: the hard landing that a fall from the hover can trigger, boost only from the ground, and the `GE_HoverCost` resave.
- [[Redo3 Grapple Swing]]: the swing whose rope gives the air jump back and which a jump lets go of.
- [[Redo3 Mech Swing Animation]]: how the mech looks on the rope.
- [[Redo3 Airship Turrets and Crew]]: the round 2 deck, where jumps on a flying ship were fixed and the hover plus boost is the way aboard.
- [[Redo3 Airship Flight and Controls]]: the ship itself.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].
- Talal's notes: [[while BoostFlying Control rig]] (ideas for the mech's boost-flying Control Rig section).

[[Redo3 Mech Swing Animation]] ← → [[Redo3 Beam and Gun FX]]
