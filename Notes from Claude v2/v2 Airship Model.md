↑ [[Notes from Claude v2]]

# v2 Airship Model

How the ship went from a Blender model to a rigged, detailed ship in Unreal, and which file does what.

## In plain words

There are really **two meshes** on the ship:

- `SM_Airship`, Talal's original simple model. You never see it. It is the heavy box that physics pushes around.
- `SK_Airship`, the ship you see. It has 118 bones, so thrusters, fans, rudder, wheel and cannons can move.

A [[v2 Words to Know#Control Rig|Control Rig]] moves those bones from the numbers the flying code gives it. A [[v2 Words to Know#Physics Asset|physics asset]] made of simple boxes is the floor you walk on and what bullets hit.

All detail is built by scripts, so it can be built again. Nobody drew it by hand.

## Mind map

```mermaid
mindmap
  root((Airship model))
    Meshes
      SM_Airship flies
      SK_Airship is seen
      HullDetail, Nanite
    Rig
      118 bones
      CR_Airship moves them
      Wobbles while alive
      Falls apart when dead
    Deck
      PA_Airship boxes
      Stairs up front
    Look
      Yellow and rust
      Ink lines
      One material
    Rounds
      1 rig
      2 walkable and armed
      3 detail
      Next one in PR 32
```

![[redo3_r3ue_side70_startupmap.jpg]]

The ship of round 3 in StartupMap, the one in the game now.

## From Blender into the game

```mermaid
flowchart TD
  A["Talal's StylizedAirship.blend, never changed"] --> B["A copy gets bones, wheel and cannons"]
  B --> C["Scripts add detail, zone by zone"]
  C --> D["Ink lines baked into textures"]
  D --> E["FBX files in SourceArt/Airship"]
  E --> F["Editor scripts as_90 to as_93 import and check them"]
  F --> G["BP_AirshipPawn uses them"]
```

## What moves it, every frame

```mermaid
flowchart TD
  A["Flying code: thrust, turn, cannon aim"] --> B["UAirshipAnimInstance"]
  B --> C["CR_Airship: 37 numbers in"]
  C --> D{"Dead?"}
  D -- "no" --> E["Parts wobble a little behind the ship"]
  D -- "yes" --> F["Thrusters, fans and rudder break off and fall"]
```

## Classes and assets

| Asset | What it is |
|---|---|
| `SM_Airship` | Talal's model. Hidden. 8 simple shapes, the body that flies |
| `SK_Airship` | The visible ship, 3 levels of detail, 238,430 triangles up close |
| `SM_AirshipR3_HullDetail` | Extra hull detail that never moves, 258,238 triangles, [[v2 Words to Know#Nanite\|Nanite]] |
| `PA_Airship` | Boxes on the bones: deck, stairs, hits |
| `CR_Airship`, `ABP_Airship` | The rig, and the animation Blueprint that feeds it |
| `UAirshipAnimInstance` | C++ parent of `ABP_Airship`; writes the numbers into the rig by name |
| `M_AirshipR3`, `MI_AirshipR3_Look` | The one material and its settings |
| `SM_AirshipTurret_Base`, `_Gun` | The machine guns on the front deck |

Everything is in `/Game/Assets/MyShip/Drivable/`, except Talal's own model in `/Game/Assets/MyShip/`.

```mermaid
classDiagram
  class AAirshipPawn {
    hidden body
    visible mesh
    hull detail
  }
  class UAirshipAnimInstance {
    wheel angle
    thruster angles
    cannon aim
    dead or alive
  }
  class ABP_Airship
  class CR_Airship
  class PA_Airship
  AAirshipPawn --> UAirshipAnimInstance : gives flight numbers
  UAirshipAnimInstance <|-- ABP_Airship
  ABP_Airship --> CR_Airship : runs
  AAirshipPawn --> PA_Airship : deck and hits
```

## What you can change

On `MI_AirshipR3_Look`:

| Setting | Now | What it does |
|---|---|---|
| `Pal_00_paint_yellow` and the others | 24 colours | Repaint the ship without touching a texture |
| `InkPxNear`, `InkPxFar`, `InkColor` | 2.2, 1.2, dark navy | Thickness and colour of the ink lines, in pixels |
| `HasSilhouette`, `SilWidthPx` | on, 1.4 | The outline around the ship |
| `ShadeLift`, `LiftSat` | 0.95, 1.4 | Keep the ship yellow in the blue light of StartupMap |

## Good to know

- **Do not run the old import scripts** (`as_10`, `as_53`, `as_56`, `as_61`): they put the older ship back. If you run `as_11`, run `as_92` after it, or the stairs lose their collision.
- Every time `SK_Airship` is saved, 160 MB more goes into [[v2 Words to Know#Git LFS|Git LFS]].
- Talal's own model file and texture are checked at every run and were never changed.

> [!warning] Not in your game yet: PR 32, a more detailed ship
> The same shape and the same rig, with plates, vents, pipes and rivets from the new jetpacks all over it. The visible mesh goes from 238,430 to 288,766 triangles, the Nanite detail from 258,238 to 452,992.
> **To bring it in:** `git lfs pull`, run `as_90`, `as_91`, `as_91b`, restart the editor, run `as_93`. To go back to the ship you have now, set `AIRSHIP_SET = 'r3'` in `as_9x_r3lib.py` and run them again.
> Known: slightly thinner lines up close, and a black box on the side that round 3 has too.
> The same PR holds the mech's jetpacks ([[v2 Mech Character]]).
>
> **PR 27** also moves the 21 moving bodies and their joints out of the rig into `PA_Airship`.

![[v2_airship_new_detail.jpg]]

## How it got here

- **30 to 31 October:** the static ship, modelled in Blender through Blender MCP after a picture Talal chose.
- **22 to 23 November, round 1:** bones, wheel, four cannons, rig (PR 16).
- **24 to 28 November, round 2:** a wheel in human size, five deck pieces removed, turrets, a deck to walk on (PR 19).
- **27 to 29 November, round 3:** "the ship right now is too low poly": seven detail zones, stairs, new colours (PR 22, "Open airship round 3 PR").
- **16 to 17 December:** more detail (thread "Detail airship with jetpack kit", PR 32, open).

Rounds 1 to 3 are the thread "Set up Blender MCP and model airship".

## Still open

- Talal has not said yet whether to keep the outlines, or whether they play with GI quality High. The colours were chosen with Lumen GI off and look paler with it.
- Four ships at once cost 17% more GPU time on deck than before round 3, mostly shadows.
- Not looked at: flicker in motion, ships far away, a packaged build.

More detail: [[Redo3 Airship Model and Rig]] (v1).

---
← [[v2 Airship]] · [[Notes from Claude v2]] · next: [[v2 Matches and Lobby]] →
