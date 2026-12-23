↑ [[Notes from Claude v2]]

# v2 Grapple Swing

The Spider-Man style swing on **Shift**, how it looks on the mech, and how the same button pulls you onto your team's ship.

## In plain words

Press Shift while you are **in the air**. The ability looks for a wall, pillar or bridge above and ahead of you, shoots a hook, and swings you on a rope that keeps your speed. Let go to jump off with extra lift. Hold Shift and it lets go by itself at the end of each arc and shoots the next hook.

On the **ground**, Shift is the boost instead.

In a match, aim at your own team's ship and press Shift in the air: the rope pulls you onto its deck, from up to 120 m away.

Your own machine moves you at once and the server checks it ([[v2 Words to Know#Prediction|prediction]]), so it feels direct in multiplayer.

## Mind map

```mermaid
mindmap
  root((Grapple swing))
    Start
      Shift in the air
      Shift on the ground is boost
    Find an anchor
      Crosshair first
      Then rays around the aim
      Best score wins
    Swing
      Rope only pulls
      Heavy down, light up
      Steer with movement keys
    End
      Let go: small vault
      Hold: next web
      Jump: let go now
    Ship hook
      Own team ship
      Up to 120 m
      Drops you on deck
    Pull-in, PR 33
      Aim below your feet
      Straight to that spot
    Looks
      Right hand up
      Body hangs on physics
      Phase from -1 to 1
```

## How it works, step by step

```mermaid
flowchart TD
  A["Shift pressed"] --> B{"In the air?"}
  B -- "no" --> C["Boost"]
  B -- "yes" --> D{"Crosshair on your team's ship?"}
  D -- "yes, in a match" --> E["Pull onto the deck"]
  D -- "no" --> F["Look for an anchor, again every 0.05 s while held"]
  F --> G["Hook flies, 0.06 to 0.16 s"]
  G --> H["Swing: gravity, rope, steering, every move"]
  H --> I{"What ends it?"}
  I -- "you let go" --> J["Vault: more lift near the top"]
  I -- "end of the arc, still held" --> K["Lets go and shoots the next web"]
  I -- "jump, landing, rope blocked" --> L["Falls with the speed it has"]
```

1. **Finding an anchor.** First the point under the crosshair, then rays in a cone around it, then a fan ahead and above. Each hit gets a score for height, distance and direction. The crosshair wins if it is nearly as good as the best.
2. **Attaching.** Your speed is turned into the swing. If you look the opposite way to your motion, the web goes where you look and you keep only 40% of your speed.
3. **Swinging.** Forward pumps, back brakes, sideways turns the arc. Gravity counts double on the way down and 1.3 times on the way up.
4. **Letting go** adds 120 to 500 upwards, depending on where in the arc you are, and 300 forwards.
5. While you hang on a rope your air jump comes back, so you always have one after a swing ([[v2 Jump and Hover]]).

**The ship hook** is a second kind of pull with a moving target. It aims at a deck point of the ship and drops you there. It only takes your own team's ship or a ship that belongs to no team ([[v2 Matches and Lobby]]). Jump lets go early.

## How it looks on the mech

- The tag `Event.Swing` tells the animation that the mech swings.
- `CR_Mech` (the [[v2 Words to Know#Control Rig|Control Rig]]) lifts the right hand and lets the body hang from it with physics, blended in and out over 0.2 s.
- A number called **swing phase** says where in the arc you are: -1 at the start, 0 at the bottom, +1 where it lets go. The [[v2 Words to Know#Animation Blueprint|blend space]] `BS_Swing` plays `startSwing`, `midSwing` and `endSwing` along it.
- The server sends that number to the other players, so they see your swing too.

## Classes

```mermaid
classDiagram
  class UMyGameplayAbility
  class UGA_GrappleSwing2 {
    FindAnchor()
    StartSwing()
    GetGrappleSwing2Phase()
  }
  class SwingSource["FRootMotionSource_GrappleSwing2"] {
    the swing maths
  }
  class ReelSource["FRootMotionSource_GrappleReel2"] {
    pull onto a ship
  }
  class GA_BPGrappleSwing2 {
    Input.Shift
  }
  class UMyAnimInstance {
    bIsSwinging
    SwingPhase
  }
  UMyGameplayAbility <|-- UGA_GrappleSwing2
  UGA_GrappleSwing2 <|-- GA_BPGrappleSwing2
  UGA_GrappleSwing2 --> SwingSource : starts
  UGA_GrappleSwing2 --> ReelSource : or starts
  SwingSource --> UMyAnimInstance : phase
```

| Class | What it does |
|---|---|
| `UGA_GrappleSwing2` | The ability: search, start, end, server checks |
| `GA_BPGrappleSwing2` | The Blueprint the mech uses; given to it in `BP_MyCharMech` StartupAbilities |
| `FRootMotionSource_GrappleSwing2` | The swing itself. It runs inside the character movement, so it is predicted like walking |
| `FRootMotionSource_GrappleReel2` | The pull onto a ship |
| `UGA_GrappleSwing` | The first version, kept unchanged |
| `UMyAnimInstance`, `CR_Mech`, `BS_Swing` | The look |

## What you can change

In the Class Defaults of `GA_BPGrappleSwing2`:

| Setting | Now | What it does |
|---|---|---|
| `MaxGrappleDistance` | 2000 (20 m; C++ 4000) | How far the hook reaches |
| `AimAssistConeDeg` | 339.5 (C++ 14) | How far from the crosshair it may search. 339.5 looks almost everywhere, also behind you |
| `IdealRopeLength` | 1300 (13 m) | Rope length it prefers |
| `Swing.GravityScaleDescending`, `Ascending` | 2, 1.3 | Heavier or lighter feel |
| `Swing.AutoReleaseAngleDeg` | 50 | Where a held swing lets go |
| `Swing.AgainstMotionSpeedScale` | 0.4 | Speed kept when you shoot against your motion |
| `MaxShipHookDistance` | 12000 (120 m) | Reach of the ship hook; 0 turns it off |
| `bDrawDebug` | off | Draws every search ray and why it failed |

The ship hook works only in a match. The host can switch it off in the lobby rules.

> [!warning] Not in your game yet: pull-in to lower targets (PR 33)
> Aim at something **at least 1 m below your feet** while you are in the air and press Shift: the rope pulls you straight to it at 30 m/s, brakes, and lets go just before you touch it. Letting go of the button or jumping ends it early and keeps your speed. Anything at your height or above swings as before, and a held chain of swings never pulls you down.
> - **On and off:** `bPullInLowerTargets` in the Class Defaults of `GA_BPGrappleSwing2` (on), or the node *Set Grapple Pull In Enabled*, called on the server **and** on your own machine.
> - **Other settings** in *Grapple > PullIn*: `PullInMinDepth` 100 (1 m), `PullInSpeed` 3000 (30 m/s), `PullInStopGap` 30.
> - **Reach** is `MaxGrappleDistance`, so 20 m with your Blueprint's value. Raise it if that is too short.
> - For a roll animation there is *Is Grapple Pulling In*.
> - **Test:** build it, then try a floor below you, a floor at your height, letting go half way, and the switch off. With `bDrawDebug` the ray is blue when it pulls and orange when it refuses.

## Good to know

- Pillars and bridges can be hooked because the rope accepts moving objects as well as still ones.
- If the tile you hang on falls, the rope stays at the empty spot until you let go.
- The full reference with every setting is in the game repo: `Docs/GA_GrappleSwing2.md`.

## How it got here

- **7 to 9 October:** first version, then the better second one, in the air only (thread "Spider-Man grapple swing ability").
- **10 October:** the web goes where you look; hand up and body hanging.
- **16 to 18 October:** phase for other players and the swing animations; the search uses the direction the mech faces.
- **23 November:** air jump comes back on the rope (PR 17).
- **28 November:** the ship hook (PR 20).
- **23 December:** pull-in to lower targets, asked for on 27 November (thread "Add grapple pull-in for lower targets", PR 33, open).

## Still open

- **No visible rope.** There is no effect for `GameplayCue.GrappleRope`, so you only see the rope with `bDrawDebug`.
- The swing and the ship hook have not been tested with a real host and client.
- The swing phase is still printed on screen every frame.
- It is not clear in the code who sets `Event.Swing`. Probably the Blueprint does, so check that other machines get it.
- The fuller hanging pose in `Docs/CR_Mech_SwingSection.md` was designed, not built.

More detail: [[Redo3 Grapple Swing]] and [[Redo3 Mech Swing Animation]] (v1).

---
← [[v2 Minimap]] · [[Notes from Claude v2]] · next: [[v2 Jump and Hover]] →
