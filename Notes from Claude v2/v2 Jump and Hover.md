↑ [[Notes from Claude v2]]

# v2 Jump and Hover

What **Space** does: jump, air jump, hover, and off again.

## In plain words

Press Space on the ground to jump. Press it again in the air for one **air jump** that turns you towards the keys you hold. Press it a third time to **hover** at that height. A fourth press drops you.

You get the air jump back when you land, and while you hang on a grapple rope.

All of it is part of the normal movement, not a special push from outside. Your machine does it at once and the server does exactly the same, so you are never pulled back ([[v2 Words to Know#Prediction|prediction]]).

## Mind map

```mermaid
mindmap
  root((Space key))
    On the ground
      Jump
    In the air
      One air jump
      Turns to your input
      Plays the AirJump pose
    After the air jump
      Hover
      No gravity
      Can cost mana
    While hovering
      Drop out
      Shift is boost
    On a rope
      Lets go of it
      Air jump comes back
```

## What each press does

```mermaid
flowchart LR
  A["Space"] --> B{"Where are you?"}
  B -- "on the ground" --> C["Jump"]
  B -- "hanging on a rope" --> D["Let go, the air jump stays"]
  B -- "in the air, air jump left" --> E["Air jump towards your keys"]
  B -- "in the air, air jump used" --> F["Hover"]
  B -- "hovering" --> G["Drop"]
  B -- "dead" --> H["Nothing"]
```

- Walking off a ledge and pressing Space gives the air jump first, then the hover.
- The air jump sets your upward speed, it does not add to it. So it does little while you still rise fast.
- Holding Space does nothing extra. One press, one action.
- With the default numbers a jump lifts you 1.76 m, and jump plus air jump 3.53 m.

## Classes

```mermaid
classDiagram
  class UGA_JumpHover {
    ChooseAction()
    HoverCostInterval
    GE_HoverCost
  }
  class UMyCharacterMovementComponent {
    DoJump()
    ApplyAirJumpRedirect()
    ApplyHover()
  }
  class AMyCharPlayer {
    JumpMaxCount 2
    AirJumpMontage
  }
  UGA_JumpHover --> UMyCharacterMovementComponent : jump or hover wish
  UMyCharacterMovementComponent --> AMyCharPlayer : play the air jump pose
```

| Class | What it does |
|---|---|
| `UGA_JumpHover` | The [[v2 Words to Know#Ability\|ability]] on Space. Decides what a press means; on the server it pays the hover |
| `UMyCharacterMovementComponent` | Does the jump, the turn and the hover inside the movement, the same on client and server |
| `AMyCharPlayer` | Allows two jumps and plays section `AirJump` of `fallToRoll1_Montage` |
| `GE_HoverCost` | The [[v2 Words to Know#Effect\|effect]] that takes mana 10 times a second while hovering |

## What you can change

On `BP_MyCharMech`, component **CharacterMovement**:

| Setting | Now | What it does |
|---|---|---|
| `JumpZVelocity` | 588 | Height of the first jump |
| `AirJumpZVelocity` | 0 = same as the jump | Height of the air jump. Try 800 for a higher one |
| `AirJumpHorizontalSpeed` | 0 = walk speed | Sideways speed of the air jump at full input |
| `AirJumpKeepSpeed` | 1 | How much of your speed is kept when it turns you |
| `bAirJumpResetsOnSwing` | on | Air jump comes back on the rope |

- **Hover cost:** `GE_HoverCost` is 0 now, so hovering is free. Set a number there to make it cost mana. When the mana is empty the server ends the hover.
- **Air jump pose:** the `AirJump` settings on the mech.

## Good to know

- Boost (Shift) works from the ground **and from the hover**. The way up to a high ship is: Space three times, then Shift and W.
- Jumping on a flying ship's deck keeps the ship's speed, so you land on the deck again. The hover does not: a hovering player is left behind by the ship.
- After changing `UMyCharacterMovementComponent`, close the editor and rebuild. Hot reload does not pick it up.

## How it got here

- **22 November:** double jump and hover on the third press (thread "Add double jump before hover mode", PR 13).
- **23 November:** air jump back on a rope, and its pose (PR 17). Tests with a host and a client at 60 ms delay passed.
- **27 November:** jumps on a moving deck fixed with the airship work (PR 19).

## Still open

- The hover has no mana cost yet.
- Air jump and hover on a flying ship's deck were not tested for a client with delay.

More detail: [[Redo3 Double Jump and Hover]] (v1).

---
← [[v2 Grapple Swing]] · [[Notes from Claude v2]] · next: [[v2 Mech Character]] →
