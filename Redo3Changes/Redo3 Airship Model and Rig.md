↑ [[Redo3 Changes Index]]

# Airship Model and Rig

AuraRedo3 · redo3 · ec329ad..5ef99b3 · 2026-11-23 to 2026-11-29

The airship as an asset, from Blender to Unreal. Talal's ship started as a static mesh, `SM_Airship`: a stylized yellow sky-pirate airship with comic ink textures that Claude modelled in Blender on Talal's PC through Blender MCP in late October. On 2026-11-22 Talal asked to make it drivable, with the four bottom thrusters, the two rear fans, a new pirate steering wheel and four deck cannons rigged, looking at the Burrower rig for conventions. That gave `SK_Airship`: the same hull, untouched, plus a helm and four cannons, skinned rigidly to 118 world-aligned bones whose names, pivots and Control Rig variables are fixed in one contract (`Docs/Airship/RIG_CONTRACT.md`) that Blender, the C++ and `CR_Airship` all follow. `CR_Airship` moves the nozzles, fans, rudder, wheel and cannons from those variables and adds physics wobble while the ship is alive and a wreck when it dies; `PA_Airship` gives the moving mesh its collision and, since round 2, the deck the players walk on.

Two more rounds reworked the model. Round 2 (2026-11-24 to 2026-11-27) made the wheel the size of the character, removed five deck pieces Talal marked, widened the cannon bores, added the two front machine-gun turret meshes, re-baked the hull ink where the pieces had stood and rebuilt `PA_Airship` so characters walk on the real planks. Round 3 (2026-11-27 to 2026-11-29) answered "the ship right now is too low poly": the same shape with the Burrower's level of detail in the style of Talal's reference image 1, built zone by zone by generator scripts, coloured yellow and rust through a live palette, with stairs up to the turret deck and open fan backs. In Unreal it is a 3-LOD `SK_Airship` (238,430 triangles at LOD0) plus a Nanite static mesh `SM_AirshipR3_HullDetail` (258,238 triangles), drawn with one master material, `M_AirshipR3`.

State now (origin/redo3): all of it is merged, the rig in PR #16 (`615ab3a`, 2026-11-23), round 2 in PR #19 (`5d178bf`, 2026-11-28), the zone 1 sample with PR #20 (`88ce97f`) and round 3 in PR #22 (`493e584`, 2026-11-29). Talal's local AuraRedo3 was updated after each merge. How the ship flies, and what the anim instance feeds the rig, is on [[Redo3 Airship Flight and Controls]]; the cannons, turrets and gunners are on [[Redo3 Airship Turrets and Crew]]; team ships and lanes on [[Redo3 Matches and Lobby]].

## Mind map

```mermaid
mindmap
  root((Airship Model and Rig))
    Asks
      Blender MCP and a game ready ship
      Rig thrusters, fans, wheel, cannons
      Wheel at character size
      Remove five marked pieces
      Make a proper PA for ship
      Too low poly, Burrower detail
    Blender to Unreal
      Talal's blend is never written
      Props first, then rig_all
      verify_all checks it again
      Zone generators on the rig
      Palette UVs and ink bake
      Editor scripts in a clone
    A frame of the game
      Pawn state to the anim instance
      Rig variables written by name
      Controls, then StepFx
      Death kick once
      StepWreck when dead
      PA boxes follow the bones
      Nanite hull detail child
    Static ship
      SM_Airship, 69,210 triangles
      1150 islands, 8 convex hulls
      M_Airship comic ink
      Hidden physics body of the pawn
    Research
      Island classifier
      Clearance sweeps
      Deck survey
      Control Rig physics in UE 5.8
    Rig contract
      World aligned bones
      118 bones, 13 sockets
      36 floats and bIsDead
      Helm and four cannons placed
      Fore cannons moved 488 cm
    Rig source
      SK_Airship.fbx, 31 meshes
      32 s test sweep
      Prop atlas 2048
      Rigid weights, one bone per island
      Safe ranges and deviations
    Unreal assets
      SK_Airship and SKEL_Airship
      PA_Airship kinematic boxes
      ABP_Airship, one Control Rig node
      A_Airship_TestSweep
      CR_Airship
        Wreck solver built first
        Fx solver, zero gravity
        Kick scaled to 0.5 and 0.6
        cr_eval 145 PASS
    Round 2
      Wheel 140 cm, PilotSeat behind
      Five pieces, 21 islands
      Bore 22 cm
      Turret meshes
      Re-import keeps the skeleton
      Hull ink
        Black patches under the pieces
        Re-bake within 1.5 m
        M_AirshipDrivable
      PA_Airship rebuilt
        Ray survey on a 25 cm grid
        35 bodies, 143 boxes
        Deck for walkers
        Rails without collision
    Round 3
      Zone 1 sample
        Pass 2 after a review
        Colour by role
        Three depth levels
        Rivets as low domes
        Keep it as it is
      Zones 2 to 7
        Built in pairs
        Open fan backs
        Stairs to the turret deck
        Whole ship review
        Rust keel, blade caps, steel rails
      Export
        SK plus a Nanite HullDetail
        Palette index in UV1
        Ink as a distance field
        Three LODs
        8 FBX files
      Editor stage
        as_90 to as_93
        M_AirshipR3, Look and four children
        16 stair boxes
        Stairs lip fixed
        Palette tuned in StartupMap
        No outline on thin parts
      Tests and cost
        as_95 38 PASS
        as_96 one accepted FAIL
        Deck GPU up to plus 16.7 percent
        160 MB per re-save
    Classes
      UAirshipAnimInstance
      AAirshipPawn rig members
      ABP_Airship and CR_Airship
      SKEL, SK and PA_Airship
      SM_AirshipR3_HullDetail
      M_AirshipR3 and its instances
    Threads
      Set up Blender MCP and model airship
      Push local changes to GitHub
      Open airship draft PR
      Merge airship and air jump PRs
      Open airship PR A for review
      Open airship PR B for review
      Open airship round 3 PR
    How it changed
      Static ship, b895169
      Rig, PR 16, 615ab3a
      Round 2, PR 19, 5d178bf
      Zone 1 with PR 20
      Round 3, PR 22, 493e584
    Gotchas
      Old scripts overwrite round 3
      Full precision UVs
      HullDetail has no socket
      Stale knobs in the Python inbox
      Niagara calls leak memory
      Generators rebuild from scratch
      Atlas and meshes go together
    Where it lives
      Content Assets MyShip Drivable
      SourceArt Airship
      Docs Airship
      Blender files on Talal's PC
    Open items
      Outlines and GI quality questions
      Deck GPU with four ships
      Motion, far ships, packaged build
      Colours a little off
      Zone questions
      ChainAft clips 6 cm
      Rails and truss without collision
```

## How it works

There are two flows: how the asset is built (offline, on Talal's PC) and what it does in a frame of the game.

### From Blender to Unreal

```mermaid
flowchart TD
  TAL["StylizedAirship.blend: Talal's SM_Airship, never written"] --> SRC["rig/AirshipRig_src.blend: byte copy"]
  SRC --> BUILD["rig_build.py: armature, rigid skin, deck removals"]
  PROPS["props_all.sh: helm, cannon, turret, prop atlas bake"] --> BUILD
  BUILD --> RIG["rig/AirshipRig.blend: 118 bones, 31 meshes"]
  RIG --> EXP2["rig_export.py: SK_Airship.fbx for rounds 1 and 2"]
  RIG --> ZONES["detail_zone1.py to detail_z7.py: 34 detail objects"]
  ZONES --> FULL["detail_assemble.py: AirshipRig_detail_full.blend"]
  FULL --> PREP["r3_prep.py and r3_bake.py: palette UVs and ink textures"]
  PREP --> EXP3["rig_export.py --round3 and r3_export_static.py: 8 FBX files"]
  EXP2 --> UE1["as_10, as_11, as_12, as_14: SK, PA, CR, ABP"]
  EXP3 --> UE3["as_90 to as_93: M_AirshipR3, 3 LODs, HullDetail, stair boxes"]
  UE1 --> BP["BP_AirshipPawn"]
  UE3 --> BP
```

1. **Talal's file is never written.** Every script opens `rig/AirshipRig_src.blend`, a byte copy of `StylizedAirship.blend` (md5 `4cb832de...`), or the rig file made from it, and checks that md5 at the start and the end of every run. All Blender work after 2026-10-31 ran headless (Blender 4.5.3, `-b --factory-startup`, later through a memory-capped wrapper), not through Blender MCP.
2. **Props** come first when they change: `props_all.sh` runs `props/model_helm.py`, `model_cannon.py`, `model_turret.py` (round 2) and `bake_props_comic.py`, which packs the props onto one 2048 atlas and bakes `T_AirshipProps_ComicLines` and `T_AirshipProps_ComicMask`.
3. **The rig**: `rig_all.sh` (about 2 minutes) runs `rig_place.py` (helm and cannon placement and clearance), `rig_build.py` (armature, 100 % rigid skin per island, props, the round 2 deck removals, test action), `rig_export.py` (FBX), then the FBX inspection, a round trip, the motion ranges, renders and `rig_readme.py`, which writes `README_rig.md`. `verify_all.sh` (about 1 minute) checks it all again with independent `verify_*.py` code.
4. **Round 3 detail** sits on top of the unchanged rig: one generator script per zone writes a zone `.blend`, and `detail_assemble.py` puts the seven zones together, applies the base edits (fan backs, ChainAft bars) and checks the whole ship.
5. **Export prep**: `r3_prep.py` gives every face a palette index in UV channel 1 and lays out the ink atlases, `r3_bake.py` bakes the ink as a signed distance field, and the exporters write three `SK_Airship` LOD files, three `SM_AirshipR3_HullDetail` LOD files and the two turret meshes into `SourceArt/Airship/r3/`.
6. **Unreal**: editor scripts in `Docs/Airship/scripts/ue/` import and check everything inside a clone of the project (`_AirshipWork`), save only their own assets by explicit path, never a map, and end with a `RESULT:` line. Round 1 used `as_10` (skeletal mesh), `as_11` (physics asset), `as_12` (Control Rig) and `as_14` (Anim Blueprint); round 3 used `as_90` to `as_93`.

### In a frame of the game

```mermaid
flowchart TD
  PAWN["AAirshipPawn: flight state, cannon aim, shots, death"] --> AI["UAirshipAnimInstance, parent of ABP_Airship"]
  AI -- "writes the 37 rig variables by name" --> CTRL["CR_Airship Forwards Solve: controls"]
  CTRL --> FX["StepFx: Alpha = 1 - bIsDead"]
  FX --> DEAD{"First dead frame?"}
  DEAD -- yes --> IMP["Death kick on the break-off bodies, once"]
  DEAD -- no --> WR
  IMP --> WR["StepWreck: Alpha = bIsDead"]
  WR --> POSE["SK_Airship pose on the Mesh component"]
  POSE --> PA["PA_Airship boxes follow the bones: deck, traces, bounds"]
  POSE --> HD["HullDetail child: SM_AirshipR3_HullDetail, Nanite, no collision"]
```

1. **Anim instance.** `ABP_Airship`'s parent class is `UAirshipAnimInstance`. `NativeUpdateAnimation` copies the pawn's cosmetic state on the game thread; `NativeThreadSafeUpdateAnimation` integrates springs, spins and slew limits and writes the rig variables straight into the Control Rig node's instance (`GetPublicVariableByName`), so the Anim Blueprint has no exposed pins and a rebuilt rig keeps working. The values it sends are on [[Redo3 Airship Flight and Controls#Rig, FX and HUD]].
2. **Controls.** `CR_Airship`'s Forwards Solve turns each nozzle (pitch and roll), flares the 12 petals of each nozzle about their hinge axes, yaws and spins the fans, turns the rudder and the wheel, and yaws, elevates and recoils each cannon (with the quoin sliding back and the truck wheels rolling), and pans the searchlight heads. Every axis is baked from the rest pose when the rig is built.
3. **Alive: the Fx solver** (owner `root`, Component space, no world collision, zero gravity) holds 22 bodies, 21 of them simulated and driven toward the control pose. The ship's own accelerations make the pods, fans, rudder, barrels, rods and searchlight posts lag and overshoot.
4. **Death.** `bIsDead` fades the Fx solver out and the Wreck solver in. On the first dead frame a kick (velocity change plus spin) throws the break-off parts outward, once per life (`bDeathKickDone`, and only within 0.5 s of `DeathTime`).
5. **Dead: the Wreck solver** (owner `Hull`, world collision on) lets the pods, fan nacelles, rods, rudder and searchlight posts fall off, while the cannons hang limp on their joints and rest on four deck pads.
6. **Collision.** `PA_Airship` is all kinematic boxes, so its bodies follow the bones: the mesh bounds grow with falling debris, traces and sentinel bullets hit the moving parts, and since round 2 its hull boxes are the deck characters walk on (`bDeckOnPhysicsAsset`). The C++ sets the collision type; the hidden `SM_Airship` with its 8 convex hulls stays the physics body that flies.
7. **Hull detail.** Since round 3 the static hull details are a separate Nanite mesh on `BP_AirshipPawn`'s `HullDetail` component, a child of `Mesh` with no collision and no distance fields. It stays on the wreck; the fans fall with their own details.

## Class structure

This page is mostly about assets, so the diagrams show the rig chain from the C++ to the bones, and how the meshes, materials and textures of round 3 fit together on `BP_AirshipPawn`. Access on the C++ classes is as in the headers: + public, # protected, - private.

### The rig in a frame of the game

```mermaid
classDiagram
  direction TB
  class UAnimInstance {
    <<engine>>
  }
  class AAirshipPawn {
    Rig facing members only
    #FName PilotSeatSocket
    #FVector PilotSeatFallback
    #FName HelmWheelBone
    #FVector HelmWheelFallback
    #TArray CannonMuzzleSockets
    #TArray CannonCarriageBones
    #TArray CannonMuzzleFallback
    #bool bDeckOnPhysicsAsset
    +GetMeshRestLocation(BoneOrSocket, OutHullLocal) bool
    +GetCosmeticState() FAirshipCosmeticState
    -UpdateDeckCollision()
  }
  class UAirshipAnimInstance {
    The 36 float rig variables and bIsDead
    +bool bWriteRigVariables
    +NativeUpdateAnimation(DeltaSeconds)
    +NativeThreadSafeUpdateAnimation(DeltaSeconds)
    -TObjectPtr~AAirshipPawn~ Ship
    -FindControlRig() UControlRig
    -WriteRigVariables(Rig)
  }
  class ABP_Airship {
    <<Anim Blueprint>>
    One Control Rig node into Output Pose
    Multi-threaded, no exposed pins
  }
  class CR_Airship {
    <<Control Rig>>
    37 public variables from the contract
    Private bDeathKickDone
    Forwards Solve: controls, StepFx, kick, StepWreck
    Fx solver, owner root, 22 bodies
    Wreck solver, owner Hull, 22 bodies
  }
  class SKEL_Airship {
    <<Skeleton>>
    118 world aligned bones, 105 deform
    root and Hull
    Thruster_FL to RR, Nozzle, 12 petals, Flame
    Turbine_L and R, Rotor, Rod, Exhaust
    Rudder, searchlight posts and heads
    Helm, Helm_Wheel, PilotSeat
    Cannon_L1 to R2, Barrel, Muzzle, Quoin, wheels
  }
  class SK_Airship {
    <<Skeletal mesh>>
    Rigid skin, one bone per island
    3 LODs since round 3
  }
  class PA_Airship {
    <<Physics asset>>
    All kinematic boxes on the bones
    35 bodies, 143 boxes, 16 stair boxes
  }
  class A_Airship_TestSweep {
    <<Animation>>
    32 s sweep of every control
  }
  UAnimInstance <|-- UAirshipAnimInstance
  UAirshipAnimInstance <|-- ABP_Airship
  UAirshipAnimInstance ..> AAirshipPawn : reads the cosmetic state
  ABP_Airship ..> CR_Airship : writes the variables by name
  CR_Airship ..> SKEL_Airship : drives the bones
  SK_Airship ..> SKEL_Airship : skeleton
  SK_Airship ..> PA_Airship : physics asset
  A_Airship_TestSweep ..> SKEL_Airship : test animation
  AAirshipPawn ..> SKEL_Airship : sockets and rest bones
  AAirshipPawn ..> PA_Airship : the deck
```

### Meshes, materials and textures since round 3

```mermaid
classDiagram
  direction TB
  class BP_AirshipPawn {
    <<Blueprint>>
  }
  class SM_Airship {
    <<Static mesh>>
    69,210 triangles, 8 UCX hulls
    Hidden physics body
  }
  class M_Airship {
    <<Material>>
    Talal's comic ink material
  }
  class SK_Airship {
    <<Skeletal mesh>>
    238,430 triangles at LOD0
  }
  class SM_AirshipR3_HullDetail {
    <<Static mesh>>
    Nanite, 258,238 triangles
    No collision, no distance fields
  }
  class SM_AirshipTurret_Base {
    <<Static mesh>>
    And SM_AirshipTurret_Gun
  }
  class M_AirshipR3 {
    <<Material>>
    Palette index in UV1, 24 slots
    Ink as a distance field
    Silhouette and look lift
  }
  class MI_AirshipR3_Look {
    <<Material instance>>
    Every knob and the palette
  }
  class MI_AirshipR3_Hull {
    <<Material instance>>
    T_AirshipR3_HullInk on UV2, two sided
  }
  class MI_AirshipR3_Props {
    <<Material instance>>
    T_AirshipR3_PropsInk
  }
  class MI_AirshipR3_Moving {
    <<Material instance>>
    T_AirshipR3_DetailInk_M
  }
  class MI_AirshipR3_HullDetail {
    <<Material instance>>
    T_AirshipR3_DetailInk_H
  }
  BP_AirshipPawn *-- SM_Airship : HullCollision
  BP_AirshipPawn *-- SK_Airship : Mesh
  BP_AirshipPawn *-- SM_AirshipR3_HullDetail : HullDetail under Mesh
  SM_Airship ..> M_Airship
  M_AirshipR3 <|-- MI_AirshipR3_Look
  MI_AirshipR3_Look <|-- MI_AirshipR3_Hull
  MI_AirshipR3_Look <|-- MI_AirshipR3_Props
  MI_AirshipR3_Look <|-- MI_AirshipR3_Moving
  MI_AirshipR3_Look <|-- MI_AirshipR3_HullDetail
  SK_Airship ..> MI_AirshipR3_Hull : slot 0
  SK_Airship ..> MI_AirshipR3_Props : slot 1
  SK_Airship ..> MI_AirshipR3_Moving : slot 2
  SM_AirshipR3_HullDetail ..> MI_AirshipR3_HullDetail
  SM_AirshipTurret_Base ..> MI_AirshipR3_Props
```

| Class or asset | Built on | File | What it does here |
|---|---|---|---|
| `UAirshipAnimInstance` | `UAnimInstance` | `Airship/AirshipAnimInstance.h` | Parent of `ABP_Airship`. Copies the pawn's cosmetic state on the game thread, integrates springs and spins on the worker thread, and writes the rig variables into `CR_Airship` by name. |
| `ABP_Airship` | `UAirshipAnimInstance` | `/Game/Assets/MyShip/Drivable/` | Made by `as_14`: target `SKEL_Airship`, one Control Rig node, no exposed pins. |
| `CR_Airship` | Control Rig | `/Game/Assets/MyShip/Drivable/` | Made by `as_12`: the controls from the contract's variables, the Fx solver while alive and the Wreck solver after death, switched by `bIsDead` ([[#CR_Airship]]). |
| `SKEL_Airship`, `SK_Airship` | Skeleton, skeletal mesh | `/Game/Assets/MyShip/Drivable/` | The 118 bones of [[#The rig contract]] and the rigid-skinned ship: 104,730 triangles in round 1, 3 LODs from 238,430 in round 3. |
| `PA_Airship` | Physics asset | `/Game/Assets/MyShip/Drivable/` | Kinematic boxes that follow the bones: traces, bounds and, since round 2, the deck ([[#PA_Airship rebuilt]]). |
| `A_Airship_TestSweep` | Animation sequence | `/Game/Assets/MyShip/Drivable/` | The 32 s control sweep from `SK_Airship_testanim.fbx`. |
| `SM_Airship`, `M_Airship`, `T_Airship_ComicLines`, `T_Airship_ComicMask` | Static mesh, material, textures | `/Game/Assets/MyShip/` | Talal's static ship, still the pawn's hidden physics body; only `M_Airship`'s `bUsedWithSkeletalMesh` flag changed. |
| `M_AirshipProps`, `T_AirshipProps_ComicLines`, `T_AirshipProps_ComicMask` | Material, textures | `Drivable/Materials`, `Drivable/Textures` | The prop atlas material on slot 1 in rounds 1 and 2; kept, no longer on the ship. |
| `M_AirshipDrivable`, `T_AirshipDrivable_ComicLines` | Material, texture | `Drivable/Materials`, `Drivable/Textures` | Round 2's hull ink without the removed pieces on slot 0; kept, no longer on the ship. |
| `M_AirshipR3`, `MI_AirshipR3_Look` and its four children | Material, material instances | `Drivable/Materials` | The round 3 look: palette colours, ink lines a fixed number of pixels wide, outlines and the look lift (see the editor stage below). |
| `T_AirshipR3_HullInk`, `T_AirshipR3_PropsInk`, `T_AirshipR3_DetailInk_M`, `T_AirshipR3_DetailInk_H`, `T_AirshipR3_HullComicMask` | Textures | `Drivable/Textures` | The five round 3 textures, about 80 MiB shared by every ship. |
| `SM_AirshipR3_HullDetail` | Static mesh, Nanite | `/Game/Assets/MyShip/Drivable/` | The detail that never moves against the hull, on `BP_AirshipPawn`'s `HullDetail` component. |
| `SM_AirshipTurret_Base`, `SM_AirshipTurret_Gun` | Static meshes | `Drivable/Turret/` | The machine-gun meshes, recoloured in round 3 ([[Redo3 Airship Turrets and Crew]]). |
| `AAirshipPawn` | `APawn` | `Airship/AirshipPawn.h` | Reads the pilot seat, the wheel and the cannon sockets from the rig, with fallbacks that match the contract, and makes `PA_Airship` the deck. |

The `TArray` members of `AAirshipPawn` hold `FName` or `FVector` items, four per cannon. The `.uasset` files are not readable here, so the asset links come from the editor scripts and their reports (`as_10` to `as_14`, `as_56`, `as_90` to `as_93`). `M_AirshipDrivable` and `M_AirshipProps` are copies of `M_Airship`'s graph, not instances of it.

## The static ship

Talal asked on 2026-10-30 to "download everything needed to set up mcp with blender on my PC and set it up", then to "model a game ready asset" of Leo Li's yellow sky-pirate airship, with "textures that can be imported in unreal". The setup (Blender 4.5.3, uv 0.13.6, the blender-mcp addon, the MCP server registered with Claude Code) and the modelling rounds of 2026-10-30 and 10-31 are described on [[Redo3 Engine Tools and Assets#SM_Airship from Blender, through Blender MCP]].

What the later rounds build on:

- `SM_Airship`: 36,908 vertices, 69,210 triangles, 1150 loose islands, about 52 m long with the bow along +X, and 8 `UCX_` convex collision hulls. Talal edited the hull by hand (raising the bow underside, `Underside_Front`), which is why every later round keeps its geometry and UVs exactly.
- `M_Airship` (lit, `T_Airship_ComicLines` in Base Color, roughness 0.9) with the 4096 textures `T_Airship_ComicLines` and `T_Airship_ComicMask`, baked by Talal's `scripts/comic_lines.py`.
- All in `/Game/Assets/MyShip`, committed in the 2026-11-15 batch (`b895169`). The drivable pawn still uses this `SM_Airship` as its hidden physics body. Apart from `M_Airship`'s `bUsedWithSkeletalMesh` flag, saved in round 1 by `as_42_flags_physmat.py` (in `90e164b`), nothing in rounds 1 to 3 changed these four assets; the later editor scripts check their bytes.

## Research and the rig contract

Before anything was rigged, four read-only studies were written on 2026-11-22 (`ec329ad`): `research_blender.md` (the model), `research_control_rig.md` (Control Rig physics in UE 5.8, checked against the engine source and the Burrower build), `research_cpp.md` (what possession, GAS and input change in the game) and `research_flight.md` (the flight model). The last two belong to [[Redo3 Airship Flight and Controls]].

![[redo3_parts_chase.jpg]]
*The research's check render: every island of `SM_Airship` coloured by the rig part it belongs to (`Docs/Airship/research/img/parts_chase.jpg`).*

**Island classification** (`Docs/Airship/research/classify_islands.py`): every vertex was matched to the nearest of the original Blender parts, and every island took one rig part: Hull (669 islands), four pods (60 each), four nozzles (18 each, 12 of them petals), two fan housings, rotors and mounts, the rudder, four searchlights, four hang strips, two chains and two winches. The result, `sm_airship_vertex_parts.json`, gives a bone for each of the 36,908 vertices, so the skin can be 100 % rigid per island, like the Burrower's hard pieces.

**What the clearance sweeps found** (`rig_analysis.py`, `rig_clearance.json`):

- The thruster pods sit in tight hull pockets and clip after 1 to 4 degrees of tilt. So thrust vectoring moved to the **nozzles** (about +-5 degrees, limited by the flat drum joint), and the pods only get a small physics jiggle.
- The petals flare out freely to 45 degrees and close to 17.
- The rear fans can only yaw about a pivot **2.25 m inboard** of the duct axis; about the duct centre the pylon slab and the steam-pipe ends block the turn at 1 to 2 degrees. Clamp +-12 degrees.
- The rudder is free to 60 degrees; the searchlight posts tilt 6 to 20 degrees; ChainFwd swings, ChainAft and the hang strips are buried in the bow and stay on the hull.
- The pods are not mirror-exact (Talal placed them by hand), so every pod gets its own pivot.
- A deck survey (`deck_placement.py`) measured the deck height, rail posts and gaps and proposed a helm spot and four cannon stations firing through the rail gaps.

**Control Rig research**: two ControlRigPhysics solvers, both in Component space (a World-space solver would start the wreck without the ship's velocity), an Fx solver for alive wobble and a Wreck solver for death switched by `bIsDead` (the Burrower's verified ragdoll switch), the variables written from C++, and a simple kinematic physics asset so the mesh bounds follow falling debris.

### The rig contract

`Docs/Airship/RIG_CONTRACT.md`, decided 2026-11-22 from the four studies and Talal's sketches. It says: "Change it only together with every consumer."

- **Coordinates**: Blender metres with +X bow, +Y port, +Z up; Unreal component space is (100x, -100y, 100z) cm. Names use physical sides: L = port (Unreal -Y), R = starboard.
- **Bones**: every bone's rest orientation is world-aligned (head at the pivot, tail straight up, roll 0), so in Unreal every bone has the identity rest rotation and its local axes are the component axes. The Control Rig still bakes its axes from the rest pose. Every part root is a direct child of `Hull`.
- **Meshes**: `SM_Airship` geometry and UVs unchanged in material slot 0 (`M_Airship`); the helm and four cannons in slot 1 (`M_AirshipProps`, the prop atlas); all skinned to one armature and exported as one FBX.
- **Placement**: the helm on the deck centreline at x -6.5 m, the pilot behind it; two cannons per side, broadside, snapped to the middle of a rail-post gap so the ball flies between the mid and top rail bars.

The 118 bones (105 deform, 13 are sockets with no vertices):

| Group | Bones | Count | Motion |
|---|---|---:|---|
| Root | `root`, `Hull` | 2 | actor origin; `Hull` carries the hull, deck, rails, gantry, pipes (26,202 vertices since round 2) |
| Thrusters FL, FR, RL, RR | `Thruster_XX`, `_Nozzle`, `_Petal00` to `_Petal11`, `_Flame` | 60 | pod physics jiggle; nozzle pitch and roll +-5 deg; petals flare -10 to +35 deg; `_Flame` is the exhaust socket |
| Fans L, R | `Turbine_X`, `_Rotor`, `_Rod`, `_Exhaust` | 8 | nacelle yaw +-12 deg; rotor spin (28 blades); hanging rod pendulum; `_Exhaust` socket |
| Rudder | `Rudder` | 1 | +-30 deg about a vertical hinge at x -16.364 m |
| Searchlights | `SearchLight_AftL`, `MidL`, `MidR`, `FwdC` and their `_Head` | 8 | post wobble, head pan |
| Chain | `ChainFwd`, `ChainFwd_End` | 2 | pendulum about the line between them |
| Winches | `Winch_Fwd`, `Winch_Aft` | 2 | optional spin |
| Helm | `Helm`, `Helm_Wheel` | 2 | wheel spins about its axle, many turns |
| Pilot | `PilotSeat` | 1 | marker where the pilot stands |
| Cannons L1, L2, R1, R2 | `Cannon_XX`, `_Barrel`, `_Muzzle`, `_Quoin`, `_Wheel_FL`, `_FR`, `_BL`, `_BR` | 32 | yaw +-20 deg, elevation -10 to +8.75 deg, recoil 0 to 60 cm, quoin slides with elevation, wheels roll with recoil; `_Muzzle` is the projectile socket |

L1 is forward port, L2 aft port, R1 forward starboard, R2 aft starboard.

The Control Rig variables (contract section 5), written by `UAirshipAnimInstance` and read by `CR_Airship`: 36 floats and the bool `bIsDead`.

| Variable | Range | Meaning |
|---|---|---|
| `NozzlePitchDeg_FL` .. `_RR`, `NozzleRollDeg_*` | +-5 deg | nozzle about hull +Y and +X |
| `NozzleFlareDeg_*` | -10 .. +35 deg | petal flare, + opens |
| `ThrustAlpha_*` | 0 .. 1.5 | thrust level for FX (the rig ignores it) |
| `TurbineYawDeg_L`, `_R` | +-12 deg | fan yaw about hull +Z |
| `RotorAngleDeg_L`, `_R` | 0 .. 360 deg | rotor spin angle |
| `RudderDeg` | +-30 deg | a right turn (D) is negative |
| `WheelAngleDeg` | unbounded | a right turn is negative |
| `CannonYawDeg_L1` .. `_R2` | +-20 deg | about hull +Z |
| `CannonElevDeg_*` | -10 .. +8.75 deg | 8.75 is where the barrel meets its carriage; the C++ sends at most 8.5 |
| `CannonRecoilCm_*` | 0 .. 60 cm | slide back along the aim |
| `SearchLightPanDeg` | deg | shared pan of the 4 heads |
| `bIsDead`, `DeathTime` | bool, s | the death switch; seconds since death |

**The fore cannons moved on 2026-11-22.** The contract first read Talal's fore cannon mark in the sketch `3_cannon_spots.png` as "about x -5.3", which put the guns between Talal's two marks. The sketch camera was then solved from 6 landmarks (within 1.4 px) and the rigged cannon was projected at every rail gap: at x -0.463 it sits in the middle of the mark. `Cannon_L1` and `Cannon_R1` moved about 488 cm forward in Unreal, and `AirshipPawn.h`'s `CannonMuzzleFallback` follows the new muzzle sockets.

## Rig source in SourceArt/Airship

`ae99560` put the rig's outputs and the scripts that make them into the repo (the Blender files stay on Talal's PC in `/mnt/new_partition/BlenderProjects/StylizedAirship/rig/`).

| File | What it is |
|---|---|
| `SK_Airship.fbx` | skeleton (118 bones) and 31 skinned meshes in rest pose, no animation: the file Unreal imports |
| `SK_Airship_testanim.fbx` | the same plus a 32 s test sweep (961 frames at 30 fps, take `SK_Airship_TestSweep`): every control through its range, one group every 2 s. Imported as `A_Airship_TestSweep` |
| `textures/T_AirshipProps_ComicLines.png`, `T_AirshipProps_ComicMask.png` | the 2048 prop atlas (sRGB lines, linear mask); the hull keeps Talal's 4096 textures |
| `scripts/rig_*.py`, `rig_all.sh` | build, export, inspect, round trip, motion check, render, README |
| `scripts/verify_*.py`, `verify_all.sh` | independent checks that do not use the `rig_*` code: FBX structure, a second import with a per-bone deform test, the prop atlas, Talal's sketch camera and marks |
| `scripts/props/` | `model_helm.py`, `model_cannon.py`, `uv_layouts.py`, `bake_props_comic.py` |
| `README_rig.md` | generated: the bone tree with every pivot, how the weights work, placement, safe ranges, import settings, deviations, checks |

**Mesh and export.** Round 1: 55,948 vertices and 104,730 triangles in 31 mesh nodes, which Unreal merges into one skeletal mesh with two slots. The prop meshes are named `SM_AirshipProp_*` so that `SM_Airship` sorts first in the FBX and `M_Airship` stays slot 0. Export settings follow the Burrower FBX: centimetres with UnitScaleFactor 1, an armature node named `Armature` that Unreal's legacy FBX importer drops (so the root bone is `root`), X forward and Z up, no leaf bones, smoothing by face, no UCX (the pawn uses `SM_Airship` for physics). One deviation from the Burrower: `primary_bone_axis='Z'`, `secondary_bone_axis='X'`, so the up-pointing Blender bones arrive in Unreal as identity rotations.

**Weights.** Every vertex is in exactly one vertex group with weight 1.0, checked in Blender and again in the FBX. Before skinning, the island classifier's 1150 islands were checked to still be the mesh's loose parts, and the kept part of `SM_Airship` (positions, UVs, face corners) is hashed before and after, so its geometry provably does not change.

**Safe ranges** (`rig_place.py`, `rig_check_motion.py`): the cannons yaw freely to 45 degrees except L2 and R2 toward the stern (21.4), elevation stops at +8.75 where the barrel meets its carriage, recoil has 1.2 m of free deck behind every gun, the wheel turns freely, nozzles to 6 to 12 degrees (12 was the test limit), petals -16 to +45, fans yaw -33 to +12 (outboard 33), the rudder +-60, and the pods are clean only within +-0.5 degrees (the contract's +-3 pushes ribs up to 15 cm into the pocket, visible only up close).

**Deviations from the contract** (listed in the README): the cannons are rolled to the sloping deck (1.02 and 2.52 degrees) so all four wheels touch it; the aft guns sit 0.18 m further inboard so their muzzles clear the rail when they yaw; the petal hinge radius is 1.42 m (mid-thickness) instead of 1.45; and the ChainFwd end labels follow the contract's coordinates.

## Unreal assets

`90e164b` brought the round 1 assets into `/Game/Assets/MyShip/Drivable/`, made by the editor scripts that `8f01bca` committed (see [[Redo3 Airship Flight and Controls]] for the pawn, input and FX assets of the same commit).

| Asset | Made by | What it is |
|---|---|---|
| `SK_Airship`, `SKEL_Airship` | `as_10_import.py` | the skeletal mesh and its new skeleton, imported with the legacy `FbxFactory` (the Burrower route), slot 0 `M_Airship`, slot 1 `M_AirshipProps`, checked bone by bone against `bones_ue.csv` |
| `A_Airship_TestSweep` | `as_10_import.py` | the 32 s test animation on `SKEL_Airship` |
| `M_AirshipProps`, `T_AirshipProps_ComicLines`, `T_AirshipProps_ComicMask` | `as_02_textures_material.py`, `as_10b_props_usage.py` | a copy of `M_Airship`'s graph with the prop atlas in Base Color, roughness 0.9; `as_10b` gives it `bUsedWithSkeletalMesh` (it is slot 1) |
| `M_Airship` | `as_42_flags_physmat.py` | Talal's material, saved with `bUsedWithSkeletalMesh` (its only change) |
| `PA_Airship` | `as_11_physics_asset.py` | all-kinematic boxes, no constraints: in round 1, 4 hand-made hull boxes plus one box per moving part |
| `CR_Airship` | `as_12_control_rig.py`, `as_12_reuse.py` | the Control Rig (section below) |
| `ABP_Airship` | `as_14_anim_bp.py` | parent `UAirshipAnimInstance`, target `SKEL_Airship`, multi-threaded update, AnimGraph = one Control Rig node (`CR_Airship`) into Output Pose, no exposed pins |

The test map `L_AirshipTest` and `BP_AirshipPawn` are in the same commit; `Config/DefaultGame.ini` always cooks `/Game/Assets/MyShip/Drivable`, so `A_Airship_TestSweep` goes into packaged builds too.

### CR_Airship

Built by `as_12_control_rig.py` the Burrower's way (`as_cr_helpers.py` is the Burrower's verified helper with airship paths). `as_12_reuse.py` rebuilds every node in place and keeps the variables: on 2026-11-22 the session deleted `CR_Airship` while it was loaded and crashed the editor, so it is rebuilt in place since.

- **Variables**: the 37 public ones of the contract, plus a private `bDeathKickDone`.
- **Construction**: the Wreck solver first (so its bodies keep the plain name `PhysicsBody`, which the death kick refers to), then the Fx solver (its bodies on the same bones become `PhysicsBody_2`). After construction: 22 Wreck bodies, 22 Fx bodies, 10 Wreck joints and 21 Fx joints.
- **Forwards Solve**: controls, then `StepFx` (Alpha `1 - bIsDead`), the death kick, then `StepWreck` (Alpha `bIsDead`).
- **Changes from the research**: the variables follow the contract (`NozzlePitch`, `NozzleRoll`, `NozzleFlare`, `ThrustAlpha` instead of pod pitch and roll and a nozzle scale); the pods have no control, only a soft 1 degree Fx limit; cannon yaw, rudder and wheel are standard rotations as the C++ uses them; the Fx solver has zero gravity so the parts keep their pose at rest; the Wreck solver collides with everything (`All`, because the hex tiles are WorldDynamic) with a bounds expansion of 1.6; the Wreck `Hull` body is four deck pads under the cannons plus deck and gantry slabs from `deck_slabs.json` (`as_20a`, `as_20b`), so kicked parts land on the ship instead of falling through it; the fast break-off parts use CCD; the kick is scaled to 0.5 (linear) and 0.6 (spin) after the first smoke test scattered parts 34 to 120 m.
- **Check**: `as_13_cr_eval.py` evaluates a rig instance against the contract and the Blender test sweep. The committed report `Docs/Airship/reports/cr_eval.txt` (2026-11-22 23:54) has 145 PASS, 0 FAIL; round 2's re-runs also gave 145.

## Round 2: the model for a walkable, armed ship

Talal's asks on 2026-11-24 for the model: a wheel "smaller to the size of the character", five deck pieces Talal marked with arrows on a top view removed, bigger cannonballs and two machine-gun turrets in front. `SPEC_A.md` section D7 set the Blender work; `round2/NOTES_blender.md` records it. It ran headless on the rig copy; the skeleton kept its 118 bones and names.

**Wheel at character size** (`props/model_helm.py` v3): 140 cm across the handle tips (was 310), axle 100 cm above the deck (was 165), the pedestal scaled by 1.00 / 1.65. `Helm_Wheel` moved to (-685.0, 0.0, 360.5) and `PilotSeat` to (-740.0, 0.0, 264.2) UE cm, 55 cm behind the wheel plane (the 141.6 cm mech's capsule radius plus its arms). `AirshipPawn.h`'s `PilotSeatFallback` and `HelmWheelFallback` hold the same numbers. The helm's ink is baked at a smaller length scale (`INK_SCALE` wheel 0.45, pedestal 0.6) so the small wheel keeps the round 1 look.

**Five deck pieces removed** (`scripts/deck_removals.json`, deleted in `rig_build.py`): 21 islands, 392 vertices, 700 triangles, all on `Hull`.

| Arrow | Piece | Islands |
|---:|---|---|
| 1 | aft grate box near the stern fans (hatch and 5 slats) | 18 to 24 |
| 2 | grate box mid-deck on the wide part | 11 to 17 |
| 3 | tall narrow post at the waist (`BowFin` and 2 side plates) | 0, 1, 2 |
| 4 | big flat hatch on the narrow forward deck | 237 |
| 5 | three stepped boxes near the bow tip | 234, 235, 236 |

Only the rig's copy changed: Talal's `.blend` and the Unreal `SM_Airship` with its convex hulls keep the pieces. `SK_Airship.fbx` now has 55,556 vertices and 104,030 triangles.

**Cannon bore** (`props/model_cannon.py` v3): radius 22 cm (was 13) for the 1 m cannonball. Sockets and barrel length are unchanged.

**Turret meshes** (`props/model_turret.py`, `export_turret.py`): `SM_AirshipTurret_Base` (the yaw part, pivot on the deck, radius 43.6 cm, 187.7 cm tall, 3,766 triangles, with a curved armour shield and an ammo crate) and `SM_AirshipTurret_Gun` (the pitch part, pivot on the trunnion, twin water-jacketed barrels, spade grips, a ring sight, 4,012 triangles). They are not part of `SK_Airship`: the pawn spawns two turret actors. `turret_dims.json` gives Unreal `PivotHeight` 150 cm, `MuzzleForward` 180 cm, the mounts at (2100, +-245, 655) UE cm, the gunner seats 1 m behind, and a sweep through the full yaw range and pitch -20 to +40 with 0 contacts. The turret joined the helm and cannon on the prop atlas, so all prop UVs moved and the atlas textures had to be re-imported with the meshes. How the turrets shoot is on [[Redo3 Airship Turrets and Crew]].

**Unreal side** (`ea3b3a1`, run on 2026-11-25): `as_56_reimport_airship.py` re-imported `SK_Airship` with the existing `SKEL_Airship` (a plain re-import would have made a new skeleton and cut `CR_Airship` and `ABP_Airship` loose), `as_12_reuse.py` rebuilt `CR_Airship`, `as_53` imported the turret meshes.

### Hull ink without the removed pieces

Talal's hull texture was baked with the five pieces in place, so the deck under each was solid ink: five black rectangles and a bar showed on the drivable ship. `hull_ink_drivable.py` re-baked the ink twice on the rig copy with Talal's own `comic_lines.py` shader and settings, once with and once without the pieces. The bake with the pieces matches Talal's texture byte for byte on 99.99 % of the texels near them, so the script took the new bake only where the removal changed it, within 1.5 m of a removed piece: 59,869 texels (0.36 % of the 4096 texture), the deck under the pieces going from luminance 0.15 to about 0.92.

In Unreal `as_61_hull_ink.py` imported it as `T_AirshipDrivable_ComicLines` and made `M_AirshipDrivable`, a copy of `M_Airship` with only that texture swapped, on `SK_Airship` slot 0 (`7e082ba`). Talal's `M_Airship`, textures and `SM_Airship` stay byte-identical. Its first editor run failed at the slot (it changed a copy of the material struct) and saved nothing; the second passed 21 checks.

### PA_Airship rebuilt

The round 1 physics asset had 4 hand-made hull boxes from a 2.5 m hull profile, standing up to 5.2 m above the hull, so sentinel bullets and traces hit invisible boxes. Talal's local `PA_Airship` had no bodies at all after 2026-11-23, and Talal's answer to the question was "no make a proper PA for ship" (2026-11-24).

- `as_11a_hull_survey_blender.py` (headless Blender) shoots rays down on a 25 cm grid over the round 2 rig; `as_11b_hull_boxes.py` (plain Python) fits boxes per 2 m slab and region (stern, main deck, the forward main deck under the open truss, the bow well, the bow, the forward platform) so that no box ever stands above the hull's top or below its bottom in any column it covers; `as_11_physics_asset.py` builds the asset. Every bone with geometry gets a body (petals merged into their nozzle, rotor into its nacelle, quoin and wheels into the carriage), one box per ChainFwd link, and the winches and rods get bodies for the first time. The open truss and the removed pieces get nothing.
- `ea3b3a1` (2026-11-25 02:16 build): 35 bodies, 119 boxes (79 hull boxes).
- Since round 2 characters walk on these boxes (Talal's helm and deck ask of 2026-11-25, see [[Redo3 Airship Flight and Controls#Helm, deck and passengers]]). The first fit had two holes a walker fell through: the main deck's forward end with the bow well behind the bow wedge, and the stern over the rudder notch. The refit gave **96 hull boxes, 35 bodies, 136 boxes**, saved in `7e082ba`.
- A later review fix (`3a8c89e`, 2026-11-28) made neighbouring deck boxes overlap by 1 cm instead of leaving 10 cm slots, and added seven boxes for the crates and barrels (`Hull_Props_00` to `06`): 143 boxes. Round 3 adds 16 stair boxes (below).
- The rails have no collision, on purpose.

## Round 3: the detail pass

On 2026-11-27 Talal wrote "the ship right now is too low poly. keep the general shape of the ship but have the same level of details as the burrower ... but take the type and shape of details from the reference image 1." The detail is new geometry on top of the unchanged ship: `SM_Airship`, its UVs and the props are not touched, and every detail object is skinned 100 % to one existing bone, so the skeleton, `CR_Airship` and `ABP_Airship` did not change.

### Zone 1 sample

`8b4fa29` (2026-11-28 09:13) is the sample for approval: the port hull flank between the cannon stations and the front-left pod (`Thruster_FL`) with its nozzle, petals and hull pocket. A review of the first pass found it about half as dense as the Burrower, coloured "like a sticker collage", and with pieces that read as things Talal had removed before (portholes, windows) or as faces. Pass 2 fixed that:

- **Colour by role**: base plates hull yellow plus or minus one step, rust red for heavy armour, strakes, teeth, ribs and bay frames, dark metal and machinery grey in recesses; the pod has no yellow.
- **Three depth levels**: base plates 4.5 cm, layers on them 10 to 11 cm, ribs and teeth about 12 to 13 cm, machinery bays and the pipe channel 18 to 20 cm. About 30 % of the plate area stays calm.
- **Kinds**: machinery bays (a riveted rust frame round a dark floor, housings with hinged and latched lids, a pump, a gas bottle, valves), slotted armour plates, a rack of rust teeth under a riveted strake, a pipe channel with two big pipes, picture-frame plates, conduits that drop into riveted glands.
- **Rivets**: low domes (8 sides, 14 triangles) only on corners, ribs, straps and flanges, about 28 cm apart; 24 % of the zone's triangles (pass 1 had spiky hex bolts at 45 %).
- **Checks** in the build: every loose piece must touch the ship or another piece (0 floating), every plate whose patch of skin has a step is left out, 243 pod, nozzle and petal poses with 0 new overlaps, the port cannons swept with the closest detail 1.06 m away, and nothing above a `PA_Airship` box top (nothing on the walkable deck).

Zone 1 adds 51,204 triangles. Extrapolated, the whole ship would land at 0.48 to 0.58 M triangles. The generators live in `detail_common.py` (`solid_plate`, `picture_frame`, `slotted_plate`, `housing`, `pump_body`, `tank`, `pipe_run`, `gland`, `valve_body` without a hand wheel, `rivet`, `drop_floating` and more); `detail_ship.py` maps the base mesh, `detail_rigcheck.py` poses every moving part, `detail_render.py` renders a toon preview (reference 1's palette with Freestyle ink), the old in-game paper-and-ink look and clay.

![[redo3_q34_toon_after.jpg]]
*The zone 1 sample: port flank and front-left pod in the final yellow and rust (`q34_toon_after.jpg`, 2026-11-28).*

Talal's answers on 2026-11-28: zone 1 "keep it as it is" (the offer to raise the density toward 0.8 to 1 M triangles was declined), "yellow and rust" rather than the paper white with navy ink, stairs to the turret deck "where looks better", and "remove the back of the fans so that they are visible from back". The sample went into redo3 with PR #20 because it sat on the branch before PR B's merge.

### Zones 2 to 7

`ZONES.md` split the rest of the ship into six more zones (`detail_zones.py` gives every `SM_Airship` face one owner), with seam rules, runs that continue at the same height below the steam bands across every seam, keep-clear volumes round the helm, turrets and cannons, and "never add" items Talal had removed before (teal bars, windows, portholes, round grilles, the big gear, hanging ladders). They were built two at a time, each by its own script and seed.

| Zone | Where | Triangles | What is on it |
|---|---|---:|---|
| Z1 | port flank, pod FL | 51,204 | the approved sample |
| Z2 | starboard flank, pod FR | 52,294 | zone 1's kinds and code (`Flank(ship, K, side=-1)`), seed 2341 |
| Z3 | aft flanks, pods RL and RR | 60,068 | zone 1's runs continued past the seam, both rear pods |
| Z4 | bow, bow wedge, keel block | 63,774 | heavy rust plates, angle irons on every crease, bays, a pipe channel |
| Z5 | belly and keel | 58,782 | a riveted keel girder, pipe mains, belly frames on a bilge stringer, bays, two heavy hoses |
| Z6 | stern, fans, rudder | 60,918 | the open fan backs, plated fan housings, blade collars and tip caps, transom pipes, the rudder |
| Z7 | gantry, turret deck, stairs, rails | 46,102 | the stairs, truss gussets, pipes under the turret deck, searchlight and winch details, a heavy ChainAft |

`detail_assemble.py` puts the 34 detail objects together (`AirshipRig_detail_full.blend`) and checks the whole ship: 0 floating pieces of 13,199, 0 overlaps between zones, 0 new contacts for every moving part through its range (pods 243 poses each, fans 99, searchlights 216, the rudder, chain and cannons), 0 vertices in the keep-clear volumes, nothing on the deck planks. The whole ship has 496,668 triangles in Blender (`SM_Airship` 68,006 after the base edits, props 35,520, details 393,142), 27.6 % of the detail triangles rivets.

- **Open fan backs**: the base edits `z6_fan_back_L` and `_R` delete the disc behind the blades and the big tail cone (60 faces each). Behind the blades is now an open exhaust: a dark liner, a five-strut stator holding a bearing housing with a short tail cone, a riveted rim. Fan collision did not change.
- **Stairs**: two straight flights with a landing half way, from the main deck to the turret deck's aft edge, 0.6 m to port of the centre line in the gap between the crates (true centring would have meant moving the crates and their boxes). 19 risers of 0.219 m, 0.30 m going, 36.1 degrees, 1.55 m between the hand rails, rust steel stringers, wooden treads, guard rails along the rest of the turret deck's edge.
- **The whole-ship review** (5 major, 10 minor points, all major fixed): the stern read as a face (two dark bays as eyes, the rudder as a nose), so the bays were replaced by a pipe header and a riser pair and the rudder got fewer, bigger plates; the thin belly chains read as necklaces and were removed (the hoses got thicker, ChainAft became a heavy link chain, replacing six bars with the base edit `z7_chain_aft_bars`); slotted plates on the forward deck's walls read as lettering; belly frames ended in the middle of the skin and now end on a riveted bilge stringer.
- **Talal's answers of 2026-11-28 19:00 (11:00 UTC)**, "1. yes, 2. yes, 3. make them steel": the grey keel block under the bow (`Underside_Front`, 8,381 faces) is drawn rust (a colour override in `base_recolor/z4.json`, palette slot `keel_block`, no geometry change); both rotors got a riveted rust collar ring, a cuff on every blade and a steel cap on every blade tip (216 to 4,136 triangles per rotor; the caps leave the front 8 cm of each tip bare because the fan pylon passes 2.7 mm from it at full yaw); the stair hand rails are a light steel tube. Talal then said the rails could be dark and right after "Can leave them light for now", and approved recolouring the white cannons, helm and turrets.

`79701e4` (2026-11-28 23:27) holds all of it: the zone docs, the scripts, the reports and about 400 renders and sheets.

### Export: palette, ink, LODs and FBX

`EXPORT_R3.md` set how the detailed ship goes into the game; the UV and bake run, the export run and a review of both are in the same commit.

- **Mesh layout.** `SK_Airship` keeps `SM_Airship` (base edits applied), the 30 props and the moving-part details merged into one object, `SM_AirshipR3Detail_Moving`: 238,430 triangles. The 12 detail objects on the `Hull` bone (257k triangles that never move against the hull) become a separate static mesh, `SM_AirshipR3_HullDetail`, because only a static mesh can use Nanite here (Nanite and virtual shadow maps are on in the project) and a skinned mesh would draw every triangle in every shadow page. It is a Blueprint component, so no C++ changed.
- **Colour is a palette index**, not a baked colour: every face stores an integer 0 to 23 in UV channel 1 (`R3Palette`), and the material looks it up in 24 vector parameters. Colour edges stay exactly on the geometry at any distance, there is no colour texture, and every colour is a live knob. Slots 0 to 11 are the detail roles (`paint_yellow` to `wood`), 12 `hull_paint`, 13 `deck`, 14 `recess`, 16 `keel_block`, 17 to 19 the props and turrets.
- **Ink is a signed distance field.** The ink textures store the distance to the nearest ink line (R, -2 to 12 cm), rivet dots (G) and nothing in B. The material draws lines a fixed number of pixels wide at any distance (2.2 px near, 1.2 px far). `SM_Airship` got its own ink atlas in a third UV channel (`R3Ink`), because Talal's UVs at 2.6 cm per texel dashed the edges of crates and deck props up close; Talal's UV0 stays for the comic mask. Every ink line is a UV island border, a numpy rasteriser replaced the Cycles bake, and rivets became dots.
- **LODs**: LOD1 drops the rivet geometry (the baked dots stay) and pieces under 15 cm, LOD2 keeps only pieces of 0.6 m and more. `SK_Airship` 238,430 / 186,492 / 164,688 triangles, screen sizes 1.93 and 0.72 (about 30 m and 80 m at FOV 85); players on the deck always see LOD0. `SM_AirshipR3_HullDetail` is Nanite (its Nanite fallback is the full LOD0), with LOD1 and LOD2 of 170,538 and 119,664 triangles for the non-Nanite case.
- **FBX**: `rig_export.py --round3 [--lod 1|2]` writes the three SK files with the same 118 bones (checked identical to round 2's), slots `M_Airship`, `M_AirshipProps`, `M_AirshipR3_Detail` in that order; `r3_export_static.py` writes the hull detail and the turrets (with a palette UV). The offline checks found three things the Unreal scripts must do: store full-precision UVs (half floats put the ink up to a texel off), set the SK's `ThresholdUV` to 1/65536 (240 corner pairs of the hull ink atlas would weld), and set the LOD screen sizes through a JSON route because Python cannot reach them.
- **The review of the export** found that StartupMap's blue moon and cyan sky light turned the plain lit yellow teal and the rust slate grey; `M_AirshipR3` v2 added a look lift (`BaseColor = c * LitMix`, `Emissive = EyeAdaptationInverse(Sat(c, LiftSat) * ShadeLift, LiftLock)`) and a silhouette option.

### Editor stage: import, stairs collision and the look

`0f47178` merged redo3 (PR #21, the sentinel swarm, see [[Redo3 Mech Sentinel Updates]]) into the branch first, so the editor stage ran on top of PR #20 and PR #21. Then `5ef99b3` (2026-11-29 04:39):

| Script | What it did | Last result |
|---|---|---|
| `as_90_r3_textures_material.py` | the 5 ink textures, `M_AirshipR3` (v3) and its instances | PASS 30 |
| `as_91_r3_reimport.py` | re-imported `SK_Airship` with 3 LODs and the new slots, skeleton, sockets and `PA_Airship` kept | PASS 31, 1 expected WARN |
| `as_91b_r3_hull_detail.py` | `SM_AirshipR3_HullDetail` (Nanite) and `BP_AirshipPawn`'s `HullDetail` component under `Mesh`, no collision, no distance fields | PASS 26, then 10 |
| `as_91c_r3_turrets.py` | the turret meshes, recoloured (its first two runs brought them in turned 90 degrees) | PASS 11 |
| `as_92_r3_pa_stairs.py` | 16 stair boxes on `PA_Airship`'s `Hull` body | PASS 12 |
| `as_93_r3_verify.py` | read-only check of all of it, and that Talal's assets, `M_AirshipDrivable`, `M_AirshipProps`, `CR_Airship`, `ABP_Airship` and `IMC_Airship` are unchanged | PASS 52, FAIL 0 |

![[redo3_r3ue_side70_startupmap.jpg]]
*The detailed ship in Unreal, StartupMap, side view from about 70 m (`r3ue_side70_startupmap.jpg`, from the first PIE runs, before the palette and outline fixes of 2026-11-29).*

**Material and instances.** `M_AirshipR3` is the one master material. `MI_AirshipR3_Look` holds every knob, and its four children only pick a texture and switches: `MI_AirshipR3_Hull` (`SK_Airship` slot 0, `T_AirshipR3_HullInk` on UV2, two-sided because `SM_Airship` shows backfaces round the pods), `MI_AirshipR3_Props` (slot 1 and both turrets, `T_AirshipR3_PropsInk`), `MI_AirshipR3_Moving` (slot 2, `T_AirshipR3_DetailInk_M`) and `MI_AirshipR3_HullDetail` (`T_AirshipR3_DetailInk_H`). `M_AirshipDrivable` and `M_AirshipProps` stay in the project but are no longer on the ship. The textures take about 80 MiB, shared by all ships.

| Knob (on `MI_AirshipR3_Look`) | Value | What it does |
|---|---|---|
| `LitMix`, `ShadeLift`, `LiftSat`, `LiftLock` | 0.35, 0.95, 1.4, 1 | the look lift that keeps the ship yellow and rust in StartupMap's blue light |
| `InkPxNear`, `InkPxFar`, `InkColor` | 2.2 px, 1.2 px, #1C2230 | the navy plate lines |
| `HasSilhouette` | on | one switch for every outline |
| `SilWidthPx` | 1.4 | was 2.4 (the renders' width), which dashed along the thin rails |
| `SilSkipMask` | 896 | bit per palette slot: 7 steel, 8 copper, 9 brass get no outline |
| `SilThinStart`, `SilThinEnd` | 0.35, 0.6 | no outline on parts only a few pixels across |
| `HasComic`, `ComicAmount` | off, 0 (on `MI_AirshipR3_Hull`) | Talal's comic shading, kept as an option because it read as dirt |
| `Pal_00_paint_yellow` .. `Pal_23_spare_23` | linear RGB | the 24 palette colours |

A change on the instance shows at once on every ship, also in PIE. To keep it through a re-run of the import scripts it must also go into `as_90_r3_textures_material.py` (`AS90_PALETTE_TUNED`, `AS90_LOOK_DEFAULT`, `AS90_SIL_SKIP_SLOTS`, `AS90_SILHOUETTE`); the hull detail's distance fields are the `as_91b` knob `AS91B_AFFECT_DF`.

**Stairs collision.** `stairs_collision.json` (written by the Blender generator) gives 16 boxes: two walkable ramps at 36.1 degrees (`Stairs_Ramp1`, `Stairs_Ramp2`), the walkable `Stairs_Landing` and `Stairs_TopStep`, and 12 blocking boxes (six hand rail boxes, four landing columns, two guard rails). In PIE a 10.9 cm lip at the top made the player pop up in one frame: the top step's box started 15 cm before the ramp reached deck height. The fix (2026-11-29) moved `Stairs_TopStep` to x 1050 to 1065 cm and the landing to start at x 660 (it had a 3.6 cm lip), in the json and the generator; the largest step per frame is now the ramp's own 14.6 cm against a 22.5 cm limit.

**The look, tuned in StartupMap** (the match level, without Lumen GI because the game's settings allow it only at GI quality High). Palette ID captures gave the screen colour of every slot; two measured rounds moved 16 slots toward the approved renders (golden yellow instead of lemon, beige deck, brick rust, charcoal metal) and the mean colour error fell from 16.1 to 3.8 (daylight in `L_AirshipTest` 18.0 to 10.8). The thin hand rails and pipes lost their outline (M_AirshipR3 v3: `SilSkipMask`, `SilThinStart`).

**Tests** (lean, after Talal said "do a little less testing" on 2026-11-28): solo `as_95` 38 PASS, 0 FAIL, 4 INFO (round 2's guns, traces and deck still work; walking the stairs parked and in flight; lines and bullets from behind the open fan backs hit the fans); listen server `as_96` 20 PASS, 1 FAIL, 3 INFO. The one FAIL is a single 1.763 cm server movement correction walking down the stairs at 48 m/s against UE's 1.73 cm default limit; Talal accepted it. The two-player run came before the 2026-11-29 fixes and was not repeated.

**Performance** (GPU ms in the editor, `L_AirshipTest`, medians):

| View | Round 2 ship | Round 3 ship | Change |
|---|---:|---:|---:|
| Chase camera 65 m, 1 ship | 18.09 | 18.96 | +4.8 % |
| Chase camera 65 m, 4 ships | 18.72 | 19.99 | +6.8 % |
| On the deck, 1 ship | 15.57 | 17.32 | +11.2 % |
| On the deck, 4 ships | 16.37 | 19.10 | +16.7 % |
| Flying, chase camera, 1 ship | 18.09 | 18.61 | +2.9 % |

Most of the deck cost is shadows. Turning off the hull detail's distance fields saved up to 0.5 ms with Lumen on. The game thread grew 1.7 to 2.1 ms in the editor, mostly the editor's own Slate tick; the ship's own share is about 0.25 ms per ship (animation and body sync).

## Gotchas

- **Old scripts overwrite round 3.** Do not run `as_56_reimport_airship.py` (re-imports round 2's FBX), `as_10_import.py` (expects 2 slots and 104,730 triangles), `as_61_hull_ink.py` (puts `M_AirshipDrivable` back on slot 0) or `as_53_turret_import.py` alone (round 2's turret FBX). `as_11_physics_asset.py` rebuilds `PA_Airship` without the stair boxes: run `as_92` after it. `as_58_verify_round2.py` expects round 2's materials and 143 boxes.
- **A re-import needs full-precision UVs and `ThresholdUV` 1/65536**, or the ink lines shift and break along seams. `as_91` sets both, also in the stored import pipeline.
- **`HullDetail` has no parent socket.** Python cannot set `AttachToName`, so it is attached to `Mesh` with no socket. That is the same result while the `Hull` bone rests at the origin and never animates; setting "Parent Socket: Hull" by hand is optional.
- **Every re-save of `SK_Airship` adds a 160 MB Git LFS object** (round 2's was 26 MB).
- **The editor's Python inbox keeps one namespace per session**: a knob read with `globals().pop()` and assigned again is read back by the next run (`as_90` once ignored the tuned palette); `as_90` and `as_91b` now clear their knobs. A fresh editor reads the ink textures as 32 x 32 for about a minute, so `as_93` fails its size checks right after a start and passes a minute later.
- **The Niagara editing calls leak about 25 MB each**: the turret effects script crashed the test editor twice on 2026-11-25, so the test editor now runs under a 13 GB memory cap (`launch.sh`).
- **The Blender generators rebuild their files from scratch.** A hand edit in a zone file is lost unless it is reported; only Talal's own zone 1 file (`rig/detail/AirshipRig_detail.blend`) is read back by the assembler, which lists every difference.
- **Props atlas and meshes go together.** In round 2 the atlas was repacked, so the old textures on the new meshes (or the reverse) put the wrong ink on the helm and cannons.

## How it changed

- **2026-10-30 to 10-31 (committed 2026-11-15 14:18 in `b895169`, not this page's commit): the static ship.** Blender MCP on Talal's PC and `SM_Airship` with comic ink, described on [[Redo3 Engine Tools and Assets]].
- **2026-11-22: the rig.** Talal asked to rig the four bottom thrusters, the two rear fans, a new pirate steering wheel and four deck cannons. Four research studies, the contract, the helm and cannon models (`model_helm.py`, `model_cannon.py`, first wheel 3.1 m across, cannon barrel 2.6 m), the rig with its 32 s sweep and an independent check, then the Unreal import, `CR_Airship` and the first play test. The same day the fore cannons moved to Talal's mark after the sketch camera was solved, and the editor crashed once when `CR_Airship` was deleted while loaded (it is rebuilt in place since).
- **2026-11-23 01:26 `ec329ad`: design research and the SK_Airship rig contract.** `RIG_CONTRACT.md`, the four `research_*.md` files and `research/` (island classifier, deck placement and clearance data, part renders).
- **2026-11-23 01:26 `ae99560`: SK_Airship rig source.** The two FBX files (118 bones, 31 meshes), the prop atlas, the Blender rig, prop and verify scripts and `README_rig.md`.
- **2026-11-23 01:26 `90e164b`: Unreal assets, settings and `L_AirshipTest`.** `SK_Airship`, `SKEL_Airship`, `PA_Airship`, `A_Airship_TestSweep`, `CR_Airship` with the Fx and Wreck solvers, `ABP_Airship`, `M_AirshipProps` and the prop textures, `M_Airship` with `bUsedWithSkeletalMesh`, and the pawn, input, FX and map assets of [[Redo3 Airship Flight and Controls]].
- **2026-11-23 01:33: PR #16 opened as a draft** with these three commits and three more; merged at 12:35 as `615ab3a` with the control schemes.
- **2026-11-24: round 2 asks.** The smaller wheel, the five marked pieces, bigger cannonballs, two front machine guns, and "make a proper PA for ship". The Blender side (D7) ran headless the same day.
- **2026-11-25 01:28 `3d5126a`: model round 2.** The 140 cm wheel with `PilotSeat` behind it, the wider bores, the five deck pieces removed (`deck_removals.json`), the turret meshes and `turret_dims.json`; 118 bones unchanged.
- **2026-11-25 01:28 `af2a9e0`: round 2 docs.** `SPEC_A.md`, `NOTES_blender.md` and the other part notes, the renders in `round2/media`, `CPP_NOTES.md` and `HOW_TO_FLY.md` updates.
- **2026-11-25 13:39 `ea3b3a1`: round 2 editor stage.** `SK_Airship` re-imported with its skeleton kept (`as_56`), `CR_Airship` rebuilt, `PA_Airship` rebuilt from the hull survey (35 bodies, 119 boxes), the turret meshes, effects and Blueprint, the hull ink re-bake on the Blender side and `as_61` written but not run, and `SPEC_B.md` for [[Redo3 Matches and Lobby]]. The test editor crashed twice that day from the Niagara leak, hence the memory cap.
- **2026-11-27 23:51 `7e082ba`: deck collision rebuild and hull ink.** `PA_Airship` with the 96-box hull fit (35 bodies, 136 boxes, no holes) now that characters walk on it, `M_AirshipDrivable` and `T_AirshipDrivable_ComicLines` on slot 0 (no black patches), plus the deck jumps, passenger and swarm-aim fixes in C++ described on [[Redo3 Airship Flight and Controls]] and [[Redo3 Airship Turrets and Crew]].
- **2026-11-27: round 3 ask**, "the ship right now is too low poly".
- **2026-11-28 07:21: PR #19 merged as `5d178bf`** (130 files), after `3a8c89e` brought `PA_Airship` to 143 boxes.
- **2026-11-28 09:13 `8b4fa29`: zone 1 detail sample** (pass 2 after the review of pass 1), the shared generators, the rig check and the renders. It reached redo3 with PR #20 (`88ce97f`, 20:09).
- **2026-11-28: zones 2 to 7, the review and Talal's answers.** Zone 1 approved as it is, yellow and rust, stairs, open fan backs; the six zones built in pairs; the whole-ship review fixed (the face at the stern, the belly necklaces, the deck wall lettering, the frame ends); the 19:00 answers (rust keel block, blade collars and tip caps, steel rails); the export plan, the UV and ink bake, the FBX export and its review (M_AirshipR3 v2).
- **2026-11-28 23:27 `79701e4`: full-ship detail pass and export prep.** Zones 2 to 7, open fan backs, stairs, Talal's answers, palette and ink bake, LODs, the 8 FBX files and the 5 ink PNGs, and the Unreal import scripts `as_90` to `as_93` (not run yet).
- **2026-11-28 23:38 `0f47178`: merge of redo3 (PR #21, sentinel swarm) into the thread branch**, so the editor stage ran on the current redo3.
- **2026-11-28 to 11-29: the editor stage.** The import, the solo and listen-server PIE runs, then the fixes of 2026-11-29: the stairs lip, the outline skipped on thin rails and pipes (M_AirshipR3 v3), 16 palette colours tuned in StartupMap, the hull detail's distance fields off.
- **2026-11-29 04:39 `5ef99b3`: round 3 editor stage.** The detailed ship imported, stairs collision, the yellow and rust look tuned, solo and listen PIE, `RESULTS_R3.md`, `EDITOR_STAGE_R3.md` and `PR_R3_BODY.md`.
- **2026-11-29 04:41: PR #22 opened** with 3 commits and 627 files; the thread warned about roughly 196 MB of new Git LFS objects. Merged at 07:32 as `493e584` on Talal's request, and Talal's local AuraRedo3 was updated from redo3.

## Threads that worked on it

Seven threads worked on what this page describes, oldest first. The airship thread built all of it on Talal's PC; one thread pushed the static ship to GitHub, and five opened and merged the pull requests that brought the rig and its later rounds into redo3. The full record of each thread is on [[Redo3 Threads]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29, the model work 2026-10-30 to 10-31 and 2026-11-22 to 11-29 · branch `claude/project-thread-0emzt1`, PRs #16, #19, #20 and #22 · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main page [[Redo3 Airship Flight and Controls]]

- **Asked.** On 2026-10-30, to "download everything needed to set up mcp with blender on my PC and set it up", then to "model a game ready asset" of Leo Li's yellow sky-pirate airship with "textures that can be imported in unreal". On 2026-11-22, to rig the four bottom thrusters, the two rear fans, a new pirate steering wheel and four deck cannons, looking at the Burrower rig for conventions. On 2026-11-24, a wheel "smaller to the size of the character", the five deck pieces Talal marked with arrows on a top view removed, bigger cannonballs, two machine-gun turrets in front, and, for the empty local physics asset, "no make a proper PA for ship". On 2026-11-27, "the ship right now is too low poly": the Burrower's level of detail in the style of reference image 1, keeping the general shape. The flight, turret and match work of the same thread is on [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]] and [[Redo3 Matches and Lobby]].
- **Built the static ship** (2026-10-30 and 10-31). Blender MCP on Talal's PC (Blender 4.5.3, uv 0.13.6, the blender-mcp addon, the server registered with Claude Code), a blockout and critique rounds, Talal's own hull edits, then `SM_Airship` with 8 UCX hulls, `M_Airship` and the 4096 comic ink textures, imported into `/Game/Assets/MyShip` by a background Unreal process. The modelling rounds and their decisions are on [[Redo3 Engine Tools and Assets#SM_Airship from Blender, through Blender MCP]].
- **Built the rig** (2026-11-22, committed 2026-11-23 01:26). The four research studies and `RIG_CONTRACT.md` (`ec329ad`); the helm and cannon models, the 2048 prop atlas, the 118-bone `SK_Airship` with 31 rigid-skinned meshes, the 32 s test sweep, `README_rig.md` and the independent `verify_*` checks (`ae99560`); then in Unreal `SK_Airship`, `SKEL_Airship`, `PA_Airship`, `A_Airship_TestSweep`, `CR_Airship` with its Fx and Wreck solvers, `ABP_Airship` and `M_AirshipProps` (`90e164b`), made by the editor scripts that `8f01bca` committed.
- **Found in the rig round.** The pods clip their hull pockets after 1 to 4 degrees of tilt, so thrust vectoring moved to the nozzles and the pods only jiggle; the fans can only yaw about a pivot 2.25 m inboard of the duct axis. The pods are not mirror-exact, so each got its own pivot.
- **Found and fixed in the rig round.** The contract first read Talal's fore cannon mark as "about x -5.3", which put the guns between Talal's two marks; solving the sketch camera from 6 landmarks moved `Cannon_L1` and `Cannon_R1` about 488 cm forward, and `CannonMuzzleFallback` followed. The session deleted `CR_Airship` while it was loaded and crashed the editor, so `as_12_reuse.py` rebuilds it in place since. The first smoke test's death kick scattered parts 34 to 120 m, so the kick was scaled to 0.5 (linear) and 0.6 (spin).
- **Tested in the rig round.** The `verify_all.sh` checks, which share no code with the build, passed; `as_13_cr_eval.py` gave 145 PASS, 0 FAIL against the contract and the Blender sweep (`reports/cr_eval.txt`, 2026-11-22 23:54; the thread's summary quotes 136 of 136 in-editor checks). The first play test of the drivable ship is on [[Redo3 Airship Flight and Controls]].
- **Built in round 2** (2026-11-24 to 2026-11-28). The Blender side headless on the rig copy (`SPEC_A.md` D7, `NOTES_blender.md`): the 140 cm wheel with `PilotSeat` 55 cm behind it, the five pieces removed (21 islands), the 22 cm bore, the turret meshes and `turret_dims.json` (`3d5126a`, `af2a9e0`). The editor stage `ea3b3a1`: `SK_Airship` re-imported with its skeleton kept, `CR_Airship` rebuilt, `PA_Airship` fitted from a ray survey (35 bodies, 119 boxes), the turret meshes. Then `7e082ba` (the 96-box hull fit, 136 boxes, and the re-baked hull ink as `M_AirshipDrivable`) and `3a8c89e` (overlapping deck boxes and seven prop boxes, 143 boxes).
- **Found and fixed in round 2.** Talal's hull texture had solid ink under the removed pieces, five black rectangles and a bar on the drivable ship; the re-bake with Talal's own shader replaced only the 59,869 texels within 1.5 m of a removed piece. Talal's local `PA_Airship` had no bodies after 2026-11-23, and the round 1 boxes stood up to 5.2 m above the hull, so sentinel bullets and traces hit invisible boxes; the first deck fit then had two holes a walker fell through. The first `as_61` run failed at the slot and saved nothing. The turret effects script crashed the test editor twice on 2026-11-25 (about 25 MB leaked per Niagara call), so the editor runs under a 13 GB cap since.
- **Built in round 3** (2026-11-27 to 2026-11-29). The zone 1 sample `8b4fa29` (pass 2, after a review found pass 1 half as dense as the Burrower and coloured "like a sticker collage"); zones 2 to 7 in pairs, the whole-ship review, Talal's answers, the export prep (a palette index per face, ink as a distance field, three LODs, 8 FBX files) and `as_90` to `as_93` written but not run (`79701e4`); the merge of PR #21 (`0f47178`); and the editor stage `5ef99b3`.
- **Decided in round 3.** Talal kept zone 1 "as it is" (the offer of 0.8 to 1 M triangles was declined), chose "yellow and rust" over paper white with navy ink, stairs "where looks better" and "remove the back of the fans so that they are visible from back"; then answered "1. yes, 2. yes, 3. make them steel" (a rust keel block, blade collars and tip caps, steel stair rails), said the rails "Can leave them light for now", and approved recolouring the white cannons, helm and turrets. The thread put the static detail in its own Nanite mesh, because a skinned mesh would draw every triangle in every shadow page.
- **Found and fixed in round 3.** The whole-ship review saw a face at the stern, necklaces on the belly and lettering on the forward deck walls, and fixed all five major points. In Unreal StartupMap's blue light turned the yellow teal (the look lift in `M_AirshipR3` v2), the outline dashed along thin rails and pipes (v3), a 10.9 cm lip at the stair top made the player pop up, `as_91c`'s first two runs brought the turrets in turned 90 degrees, and a stale knob in the editor's Python inbox once made `as_90` ignore the tuned palette.
- **Tested in round 3.** The assembled ship: 0 floating pieces of 13,199, 0 overlaps between zones, 0 new contacts for every moving part through its range. `as_93` PASS 52, FAIL 0; solo `as_95` 38 PASS, 0 FAIL, 4 INFO; listen `as_96` 20 PASS, 1 FAIL (a 1.763 cm correction on the stairs, which Talal accepted), 3 INFO; the colour error to the renders 16.1 to 3.8. **Measured**: GPU time +2.9 % to +6.8 % in chase views, +11.2 % on the deck with one ship and +16.7 % with four.
- **Problems.** Test runs were cut short when Talal clicked or pressed Esc in the test editor window, and from 2026-11-28 ("do a little less testing") each stage ran one solo and one multiplayer test. Every re-save of `SK_Airship` adds a 160 MB Git LFS object.
- **Published.** PR #16 (2026-11-23, `615ab3a`, the rig), PR #19 (2026-11-28, `5d178bf`, round 2), PR #20 (2026-11-28, `88ce97f`, which carried the zone 1 sample) and PR #22 (2026-11-29, `493e584`, round 3), each merged on Talal's word; Talal's local AuraRedo3 was backed up, updated and rebuilt after each, with Talal's local changes untouched.
- **Left open.** The two questions on outlines and GI quality, the deck GPU time with four ships, the untested motion, distance and packaged-build cases, a few colours, the zone questions, the ChainAft clip and the 160 MB LFS cost ([[#Open items]]).

### Push local changes to GitHub

2026-11-15 to 2026-11-21 · branch `claude/project-thread-weyt5l`, redo3 fast-forwarded to it · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **Asked.** Talal asked for all local, uncommitted changes in the AuraRedo3 project to be pushed to GitHub "with proper commits and comments".
- **Published.** Among its 31 topic commits, all stamped 2026-11-15 14:18, `b895169` "Add SM_Airship, a stylized comic-ink airship modelled in Blender": `SM_Airship`, `M_Airship`, `T_Airship_ComicLines` and `T_Airship_ComicMask` in `/Game/Assets/MyShip`, the static ship every later round builds on. The final StartupMap of the same push (`32a308e`) has the airship among its test placements. redo3 was fast-forwarded to the pushed head, so the static ship came in without a PR.

### Open airship draft PR

2026-11-23 · PR #16 opened as a draft · [[Redo3 Threads#Open airship draft PR|full thread record]] · main page [[Redo3 Airship Flight and Controls]]

- **Asked.** By the coordinator: open a draft pull request from `claude/project-thread-0emzt1` into redo3 for the first airship round and assign Talal for review; later, change one sentence of the description.
- **Published.** At 01:33 PR #16, "Drivable, rigged airship with cannons, Ability System and Control Rig physics", a draft with the first 6 airship commits and no conflicts. Three of them are this page's: `ec329ad` (the research and the contract), `ae99560` (the rig source) and `90e164b` (the Unreal assets). The description listed the `SK_Airship` rig and `CR_Airship`'s Control Rig physics first.
- **Problems.** GitHub refused the review request because the PR is under Talal's own account, so Talal was assigned instead. The sentence to replace was not in the description, so the thread added the 25 of 25 validation line on the coordinator's word.

### Merge airship and air jump PRs

2026-11-23 · PR #16 merged as `615ab3a` · [[Redo3 Threads#Merge airship and air jump PRs|full thread record]] · main page [[Redo3 Airship Flight and Controls]]

- **Asked.** By the coordinator: give PR #16 its new title and the v2 body and mark it ready; then, on Talal's relayed "YES and GO", merge it; and on Talal's "go" in the double jump thread, open and merge a PR for the air jump.
- **Published.** At 12:27 PR #16 became "Drivable rigged airship with four control schemes (Point & Fly default)" with the v2 body, which the coordinator pasted because the file was on Talal's computer. At 12:35 it merged as `615ab3a` (13 commits, 247 files), bringing this page's rig into redo3. PR #17, the air jump, merged at 14:14 ([[Redo3 Double Jump and Hover]]).
- **For this page.** The v2 body describes the 118-bone rig (4 bottom thrusters with gimballed nozzles and 12 petals each, 2 rear turning fans, a rudder, the pirate steering wheel, 4 deck cannons, searchlights and a chain) and `CR_Airship` with Control Rig physics and a wreck solver. Its tests include the Control Rig eval, 145 of 145.

### Open airship PR A for review

2026-11-28 · PR #19, merged as `5d178bf` · [[Redo3 Threads#Open airship PR A for review|full thread record]] · main page [[Redo3 Airship Turrets and Crew]]

- **Asked.** By the coordinator: open round 2 part A with the body committed on the branch and assign Talal; then, on Talal's relayed approval, merge it with a merge commit and keep the head branch.
- **Published.** At 07:16 PR #19 (12 commits, 130 files) with `PR_A_BODY.md` as the body, its last line put back after the tool rewrote it; GitHub refused the review request (Talal is the author), so Talal was assigned. Merged at 07:21 as `5d178bf`, head branch kept.
- **For this page.** The body lists the model changes: the 140 cm wheel, the five marked deck pieces removed with the hull ink repainted, the wider cannon bore, the turret meshes, and `PA_Airship` rebuilt (35 bodies, 143 boxes) so players walk on the planks. Its tests: the Control Rig eval 145 of 145, the physics asset 11 PASS, the hull ink 21 PASS.
- **Left open.** The body's limits for this page: the rails and the open truss under the forward deck have no collision, Talal's empty local `PA_Airship` conflicts with the rebuilt one, and the turret deck has no stairs (round 3 added them).

### Open airship PR B for review

2026-11-28 · PR #20, merged as `88ce97f` · [[Redo3 Threads#Open airship PR B for review|full thread record]] · main page [[Redo3 Matches and Lobby]]

- **Asked.** By the coordinator: open round 2 part B (lanes, teams, ship lives, in-level lobby) with the committed body and assign Talal; then, on Talal's request, merge it with a regular merge commit.
- **Published.** Opened at 19:53 from `ac46de3` and merged at 20:09 as `88ce97f`.
- **For this page.** The PR also carried `8b4fa29`, the round 3 zone 1 sample (docs and Blender scripts only), because it sat on the branch before the merge. That is how the sample reached redo3 a day before PR #22.

### Open airship round 3 PR

2026-11-29 · PR #22, merged as `493e584` · [[Redo3 Threads#Open airship round 3 PR|full thread record]]

- **Asked.** By the coordinator: open the round 3 pull request from `claude/project-thread-0emzt1` with the body committed on the branch and assign Talal for review; later the coordinator relayed that "Talal asked for PR 22 to be merged".
- **Published.** At 04:41 PR #22, "Airship round 3: detailed yellow-and-rust ship, stairs, open fan backs", from `5ef99b3`: 3 commits, 627 files, no conflicts, with `Docs/Airship/round3/PR_R3_BODY.md` as the body. GitHub refused the review request (Talal is the author), so Talal was assigned. At 07:32 it merged as `493e584` (parents `f25622e` and `5ef99b3`).
- **Checked.** The thread warned that the PR adds about 196 MB of new Git LFS objects and asked Talal to check the LFS quota before merging.
- **For this page.** The body's summary: 238,430 skinned triangles (round 2: 104,730) plus 258,238 in the Nanite hull detail, three LODs switching at 30 m and 80 m, the yellow and rust look on `MI_AirshipR3_Look`, the outline and ink knobs, the stairs with 16 boxes, the open fan backs with unchanged fan collision, and no C++, map or Config change. Its tests: `as_93` 52 PASS, 0 FAIL; the import scripts with no FAIL; `as_95` 38 PASS; `as_96` 20 PASS and the one accepted FAIL.
- **Problems.** The thread could not reach the airship thread on Talal's machine, so it asked the coordinator to have Talal's local AuraRedo3 updated from redo3.
- **Left open.** The body's untested cases (shimmer and LOD pops, ships at 200 to 300 m, two players after the fixes or with lag, Lumen GI, a packaged build, a side-by-side with the Burrower), the deck frame time with four ships, the colours still a little off, and the two questions for Talal.

## Artifacts and files

- [[Redo3 Files - Airship]]: the static ship's working files: blockouts, hull concept sheets, the balloon and steampunk passes, the comic ink passes, the UV layout and the comparison with Leo Li's concept.
- [[Redo3 Files - Airship Rig and Round 2 Model]]: the first wheel and cannon models, the test pose of the 118-bone rig, the cannon spots on Talal's sketch, and the round 2 hull ink before and after.
- [[Redo3 Files - Airship Round 3 Detail]]: the zone 1 sheet and close-ups, the stern with open fan backs, the stairs, the whole-ship views, the baked textures with Talal's three changes, the outline option, the light fix, and the ship in Unreal after the colour tuning.

No claude.ai Artifacts were made for the model. The repo has more renders in `Docs/Airship/research/img`, `Docs/Airship/round2/media` and `Docs/Airship/round3/media` (zones, full ship, export, and the in-game captures in `media/ue`).

## Where it lives

| What | Path |
|---|---|
| Static ship | `Content/Assets/MyShip/` (`SM_Airship`, `M_Airship`, `T_Airship_ComicLines`, `T_Airship_ComicMask`) |
| Rig and its assets | `Content/Assets/MyShip/Drivable/` (`SK_Airship`, `SKEL_Airship`, `PA_Airship`, `CR_Airship`, `ABP_Airship`, `A_Airship_TestSweep`, `SM_AirshipR3_HullDetail`, `BP_AirshipPawn`) |
| Materials | `Content/Assets/MyShip/Drivable/Materials/` (`M_AirshipR3`, `MI_AirshipR3_Look`, `MI_AirshipR3_Hull`, `MI_AirshipR3_Props`, `MI_AirshipR3_Moving`, `MI_AirshipR3_HullDetail`; older `M_AirshipProps`, `M_AirshipDrivable`) |
| Textures | `Content/Assets/MyShip/Drivable/Textures/` (`T_AirshipR3_HullInk`, `T_AirshipR3_DetailInk_H`, `T_AirshipR3_DetailInk_M`, `T_AirshipR3_PropsInk`, `T_AirshipR3_HullComicMask`; older `T_AirshipProps_*`, `T_AirshipDrivable_ComicLines`) |
| Turret meshes | `Content/Assets/MyShip/Drivable/Turret/` (`SM_AirshipTurret_Base`, `SM_AirshipTurret_Gun`) |
| Rig source | `SourceArt/Airship/` (`SK_Airship.fbx`, `SK_Airship_testanim.fbx`, `SM_AirshipTurret_*.fbx`, `turret_dims.json`, `README_rig.md`, `textures/`) |
| Round 3 source | `SourceArt/Airship/r3/` (8 FBX files, `r3_unreal_inputs.json`), `SourceArt/Airship/textures/r3/` (5 ink PNGs) |
| Blender scripts | `SourceArt/Airship/scripts/` (`rig_*.py`, `verify_*.py`, `props/`, `deck_removals.json`, `hull_ink_*.py`, `export_turret.py`, `detail_*.py`, `r3_*.py`, `base_edits/`, `base_recolor/`) |
| Unreal editor scripts | `Docs/Airship/scripts/ue/` (`as_02`, `as_09` to `as_14`, `as_11a`, `as_11b`, `as_20a`, `as_20b`, `as_53`, `as_56`, `as_61`, `as_90` to `as_96`, `as_9x_r3lib.py`) and `Docs/Airship/scripts/harness/` |
| Docs | `Docs/Airship/RIG_CONTRACT.md`, `research_blender.md`, `research_control_rig.md`, `research/`, `reports/cr_eval.txt`, `round2/SPEC_A.md` (D7), `round2/NOTES_blender.md`, `round2/NOTES_assets.md`, `round3/` (`ZONE1.md`, `ZONES.md`, `ZONE_2.md` to `ZONE_7.md`, `FULL.md`, `EXPORT_R3.md`, `EDITOR_STAGE_R3.md`, `RESULTS_R3.md`, `PR_R3_BODY.md`, `stairs_collision.json`) |
| C++ that reads the rig | `Source/Aura/Public/Airship/AirshipAnimInstance.h` (rig variables), `AirshipPawn.h` (`PilotSeatSocket`, `PilotSeatFallback`, `HelmWheelFallback`, `CannonMuzzleSockets`, `CannonMuzzleFallback`, `bDeckOnPhysicsAsset`) |
| Blender files (Talal's PC) | `/mnt/new_partition/BlenderProjects/StylizedAirship/` (`StylizedAirship.blend`, `rig/AirshipRig.blend`, `rig/props/`, `rig/detail/zones/AirshipRig_detail_full.blend`) |

## Open items

- Two questions for Talal are still open: keep the outlines as they are (none on the thin rails and pipes) or turn them off everywhere, and does Talal play with GI quality High (Lumen)? The colours were tuned with Lumen GI off; with it on the ship looks paler.
- GPU time on the deck with 4 ships is +16.7 %, over the 10 % line, mostly shadows. The options in `RESULTS_R3.md` section 5 were not taken.
- Not tested: shimmer and LOD pops in motion (every capture is a still), ships at 200 to 300 m, two players after the 2026-11-29 fixes or with 100 ms lag, the look with Lumen GI on, a packaged build, a side-by-side with the Burrower.
- A few colours are still a little off: `paint_yellow`, brass and copper in StartupMap; in daylight the rust leans pink and the untuned ochre is very saturated. A faint broken ink line runs along the rust stair stringers up close.
- Zone questions left open: the rear pods' fronts are plainer than FL's, a plain yellow ring stays round each pod on the belly, keep the guard rails on the turret deck's edge, and whether the belly should get one purposeful heavy chain.
- The heavy ChainAft hangs over the narrow outer ledge of the forward main deck with no collision; a mech walking on that ledge under its bracket would clip it by about 6 cm. A blocking box was suggested, not added.
- The deck rails have no collision, and the open truss under the forward deck has no box.
- `SK_Airship.uasset` is 160 MB; every re-save adds that much to Git LFS.
- The static `SM_Airship` uses only about 46 % of its 4K texture after the UV overlap fix; that comic texture is no longer on the drivable ship, which uses its own ink atlas since round 3.
- Scratch tools of the editor stage (view configs, `csvsum.py`, `idsplit.py`) are outside the repo, and only `as_90` and `as_91b` were checked for the stale-knob pattern.

## Related

- [[Redo3 Airship Flight and Controls]]: the pawn that carries this mesh, the anim instance values, the deck and the helm.
- [[Redo3 Airship Turrets and Crew]]: the cannons, the turrets built on these meshes, and the gunners.
- [[Redo3 Matches and Lobby]]: team ships on lanes, where the detailed ship is played (StartupMap).
- [[Redo3 Burrower]]: the rig whose conventions this one follows, and the level of detail Talal asked for.
- [[Redo3 Engine Tools and Assets]]: Blender MCP and the static `SM_Airship`.
- [[Redo3 Mech Sentinel Updates]]: the swarm work merged into the branch in `0f47178`, and the bullets that hit `PA_Airship`.
- [[ControlRig]]: Talal's Control Rig notes.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].

[[Redo3 Airship Turrets and Crew]] ← → [[Redo3 Matches and Lobby]]
