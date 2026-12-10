↑ [[Redo3 Changes Index]]

# Burrower

AuraRedo3 · redo3 (PRs #8, #14 and #23, branch claude/project-thread-78otz4) · 7fa2585..b100b60 · 2026-11-21 to 2026-11-29

The Burrower is a 20 m fish-like burrowing machine with a spinning cutter rotor in its mouth. In the game it appears behind each player, flies after them through the hex platforms and eats the tiles under their feet with its rotor, so the player has to keep moving. Once it is close it circles the player at about 25 m and cuts a ring of tiles round them; if the player drives or rides the airship it circles the ship on a wider ring instead. Any bridge its body touches collapses whole. It takes damage from every player ability like the other enemies, falls into a Control Rig ragdoll that keeps its flight speed and turn when it dies, and a new one comes after an interval. Its body follows the path its head flew, swings in a travelling sine wave on top, and the hoses on its back and flanks swing with physics.

It was built in two halves by one thread, [[Redo3 Threads#Model, rig and export the burrower creature|Model, rig and export the burrower creature]]. From 2026-11-05 to 2026-11-12 the creature was modelled and rigged in Blender in the cloud from Talal's vault note [[horizon fish like burrower]]: segmentation in three passes, a 45-part model, a USD for Houdini and a 5-joint rig. On 2026-11-21 Talal asked for the Unreal side: a rotor bone, an import, and a C++ enemy deriving from `AMyEnemyChar` that spawns behind each player, follows them, uses GAS, ragdolls in the Control Rig, swings its pipes with Control Rig dynamics, waves its body like the third part of the YouTube video `_Fp2nJuU7Q0` at 5:40, and collapses hex tiles with a padded box on the rotor. The C++ and the FBX were written in the cloud (`7fa2585`, `a414ca9`); the import, physics asset, Control Rig, Anim Blueprint, Blueprint and a scripted PIE test were done on Talal's PC in a separate copy of the project (`5d5f2bc`, `a52a516`, `9727f1d`).

Two playtest rounds followed. On 2026-11-22 Talal asked that the ragdoll keep the velocity it was travelling at, that the body bend when it turns up and down (and more when it turns sideways), and reported an `AttachTo` warning he suspected of making corpses fall through the platforms (PR #14). On 2026-11-27 he asked that it circle the player once near, circle the ship with a bigger radius "when ship is being driven by the player or the player is on the ship", and that "as soon as burrower overlaps any part of the bridge the whole bridge should also collapse" (PR #23).

State now: the Burrower is **in redo3** through three pull requests from the same branch. PR #8 (`2c7d311`, 2026-11-22 06:48) brought the enemy. PR #14 (`ff9d9b9`, 2026-11-22 18:11) made the corpse keep its travel velocity and turn on both ragdolls, made the body follow the head's path, and fixed the fall-through (the hex tiles are WorldDynamic, which neither ragdoll blocked). PR #23 (`efceb90`, 2026-11-29 11:49) added the player and ship circles, the whole-bridge collapse on touch and the match switch `bTargetShipBorneDuringMatch`, after four review rounds. Each PR passed listen-server PIE runs, and after each Talal's local AuraRedo3 was updated with his uncommitted changes kept. One follow-up, `059571e` (the airship thread's match harness and docs for PR #23), is **not merged**. The mesh still has one grey material and no UVs, and Nanite is off on it. The `.uasset` files are binary: their detail here comes from the commit messages, the build scripts, the docs in `Docs/Burrower/` and the build report.

## Mind map

```mermaid
mindmap
  root((Burrower))
    Blender pipeline
      Brief and references
      Segmentation in three passes
      Segmented model of 45 parts
      USD for Houdini
      Renders at three levels
    Rig
      Rig v1 with five joints
      Hard and soft weights
      Rig v2 with the Rotor bone
      Eight pipe chains
      UE FBX in centimetres
    Gameplay
      BurrowerCharacter
      BurrowerSpawnSubsystem
      BurrowerSettings
      Rotor box tile cutting
      ActivateTilesInWorldBox
      GAS and death
    Ability system
      Built on AMyEnemyChar
      ASC and UMyAttributeSet inherited
      InitAbilityActorInfo in BeginPlay
      No abilities
      Attributes at CharacterLevel
      Level from the match difficulty
      Warrior XP reward
    Orbit
      Player circle of 25 m
      Ship circle round the hull
      SteerToward
      Ship chase to the tangent point
      Spawn behind the ship
      bTargetShipBorneDuringMatch
    Bridge touch
      Body capsules and rotor box
      Overlap pass on WorldStatic
      Geometric pass FindGeometricTouch
      CollapseWholeFrom
      Server bone refresh
    Death motion
      Inherited velocity and turn
      Death kick in the rig
      Ragdoll blocks WorldDynamic tiles
    Animation
      BurrowerAnimInstance
      ABP_Burrower with 19 pins
      CR_Burrower
      Path follow bend
      Body wave
      Rotor spin
      Hose and wire dynamics
      Control Rig ragdoll
    Assets
      SK_Burrower and SKEL_Burrower
      PA_Burrower
      BP_Burrower
      M_Burrower_Grey
    Tooling
      Editor scripts
      PIE test harness and variants
      Shared Unreal lock and lock script
      Docs folder
    State
      Merged in PRs 8 14 and 23
      Corpse lands on the tiles
      Airship harness follow up not merged
```

## How it works

```mermaid
flowchart TD
  SET["UBurrowerSettings: BurrowerClass = BP_Burrower"] --> SUB["UBurrowerSpawnSubsystem: Poll every 0.25 s, server only"]
  SUB -- "countdown reaches 0" --> SPAWN["SpawnBehind: 3000 cm behind the player, 150 cm below"]
  SPAWN --> BUR["ABurrowerCharacter with TargetPlayer"]
  BUR -- "BeginPlay" --> INIT["AMyEnemyChar BeginPlay: InitAbilityActorInfo(this, this), no abilities, server applies the attribute effects at CharacterLevel"]
  INIT --> GAS
  BUR -- "server Tick" --> FOL["UpdateFollow: ResolveOrbitCircle"]
  FOL -- "far" --> CHASE["Chase: SteerToward the goal, throttle, catch-up speed"]
  FOL -- "inside radius plus OrbitCaptureMargin" --> ORB["Circle: the player at 2500 cm, or the ship hull plus 1500 cm"]
  BUR -- "every 0.05 s" --> ROT["CheckRotorTiles: swept RotorBox"]
  ROT --> PLAT["AMyHexPlatform: ActivateTilesInWorldBox"]
  PLAT -- "ActivateHex" --> REP["ActivatedTiles replicates"]
  REP --> ALL["Every machine: pillar break, props, bridges, minimap"]
  BUR -- "every 0.1 s" --> BT["CheckBridgeTouch: body capsules and swept rotor box"]
  BT -- "touch" --> BR["AMyHexBridge: CollapseWholeFrom the touch point"]
  BUR -- "velocity, dead flag, mesh transform" --> ANIM["UBurrowerAnimInstance: 19 rig values"]
  ANIM --> ABP["ABP_Burrower: Control Rig node"]
  ABP --> CR["CR_Burrower: path bend, wave, ragdoll and death kick, rotor, hoses, wires"]
  DMG["Player abilities: UExecCalc_Damage"] --> GAS["UMyAttributeSet on the Burrower"]
  GAS -- "Health reaches 0" --> DIE["Die: bBurrowerDead, MulticastHandleDeath"]
  DIE -- "CaptureDeathMotion" --> ANIM
  DIE -- "seen by the next Poll" --> SUB
```

1. **Settings.** `UBurrowerSettings` (Project Settings > Game > Burrower) names the class to spawn. The branch's `DefaultGame.ini` sets `BurrowerClass=/Game/Assets/Enemies/Burrower/BP_Burrower.BP_Burrower_C` under `[/Script/Aura.BurrowerSettings]` and adds the folder to `DirectoriesToAlwaysCook`, because only the config soft pointer references it.
2. **Spawning.** `UBurrowerSpawnSubsystem` runs on a listen server or standalone only. Every `PollInterval` (0.25 s) it walks `GameState->PlayerArray`. Each player has a countdown that starts at `FirstSpawnDelay` (10 s) and only runs while the player has a living pawn and room for another Burrower (`MaxAlivePerPlayer` 1). At 0, `SpawnBehind` places a Burrower `SpawnDistanceBehind` (3000 cm) behind the player, against their velocity or facing, `SpawnHeightOffset` (-150 cm) below them, facing them. A player aboard a live airship (pilot, gunner or deck rider) gets theirs behind the ship instead, out past the ship circle ([[#Spawner and settings]]).
3. **Following.** On the server `ABurrowerCharacter::UpdateFollow` first asks `ResolveOrbitCircle` which circle the target has. Far from it, it chases: the head aims at a goal 150 cm below the player (`FollowHeightOffset`), `SteerToward` turns yaw and pitch toward it at `TurnRate` (40 deg/s) each, and it flies at `FollowSpeed` (1400 cm/s), up to `CatchUpSpeed` (3200 cm/s) when far behind. It has no navmesh and collides with nothing; an `AAIController` possesses it only so the movement component runs.
4. **Circling.** Inside the circle's radius plus `OrbitCaptureMargin` (800 cm) it switches to circling: round a player at `OrbitRadiusPlayer` (2500 cm) level with the chase goal, so the rotor cuts a ring of tiles, or round a driven or ridden airship at the hull's flat half diagonal plus `ShipOrbitMargin` (1500 cm), about 43.5 m. It steers at a point `OrbitLeadAngleDeg` (30 deg) ahead on the circle and leaves when it falls too far out or the target or mode changes ([[#Orbit round the player or the ship]]).
5. **Cutting.** Every `RotorCheckInterval` (0.05 s) `CheckRotorTiles` takes the `RotorBox` around the rotor, stretches it over the distance moved, and passes it to `AMyHexPlatform::ActivateTilesInWorldBox` on every platform. Touched tiles collapse through `ActivateHex`, the same call the platform's own collapse chains use, so the replicated `ActivatedTiles` carries them to the clients and the pillar break, props, bridges and minimap react as for any collapse ([[Redo3 Hex Pillars and Breaking]]).
6. **Bridges.** Every `BridgeCheckInterval` (0.1 s) `CheckBridgeTouch` tests the physics asset's capsules at the current pose and the swept rotor box against every live bridge. A touched bridge gets `AMyHexBridge::CollapseWholeFrom(touch point)`, which collapses the whole bridge on every machine from that point both ways, and the planner never bridges those edges again ([[#Bridge touch collapses the whole bridge]], [[Redo3 Hex Bridges]]).
7. **Animation.** On every machine `UBurrowerAnimInstance` turns the Burrower's speed, dead flag, mesh transform and death motion into 19 values (rotor angle, wave phase and amplitudes, eight path-follow angles, death time, death velocity and turn). `ABP_Burrower` is one Control Rig node that passes them to `CR_Burrower`, which bends J1 to J4 along the head's path, waves them, spins the rotor, simulates the hoses and cables, and switches on the ragdoll once `bIsDead` is true, with a one-time kick of the death velocity.
8. **Ability system and combat.** The Burrower is an `AMyEnemyChar`, so it has that class's `UMyAbilitySystemComponent` and `UMyAttributeSet`, and `InitAbilityActorInfo(this, this)` runs in `BeginPlay` on every machine. It gets no abilities, and the server applies its Primary, Secondary and Vital effects at `CharacterLevel` right after ([[#Ability system setup]]). Every player ability damages it through the normal pipeline. At 0 health the server's `Die` sets the replicated `bBurrowerDead` and multicasts the death; each machine captures the velocity and turn rate, stops the movement and the rotor box and hands the corpse to the Control Rig ragdoll, which carries on along the flight path and lands on the tiles.
9. **Respawn.** The next `Poll` sees the dead Burrower, drops it, and re-arms that player's countdown to at least `SpawnInterval` (30 s). The corpse stays for its `LifeSpan` (10 s).

The death on server and clients, including a client that joins after it:

```mermaid
sequenceDiagram
  participant S as Server Burrower
  participant C as Client Burrower
  participant A as Client anim instance
  participant SP as Spawn subsystem
  S->>S: Die once, bBurrowerDead true, LifeSpan 10 s
  S-->>C: MulticastHandleDeath
  C->>C: HandleBurrowerDeath runs once
  Note over C: CaptureDeathMotion first, LastMovingVelocity if the stop already arrived
  Note over C: movement off, rotor box off, health bar hidden, Dissolve, bIsDead true
  A->>A: IsBurrowerDead gives bIsDead true, DeathTime counts up, DeathVelocity set
  Note over A: CR_Burrower ragdoll step goes from pass-through to simulated, kick on the first dead frame
  SP->>SP: next Poll drops it, Countdown at least SpawnInterval
  Note over C: a late joiner gets bBurrowerDead and runs the same death in BeginPlay or OnRep_BurrowerDead
```

## From the brief to the segmented model

Talal's note [[horizon fish like burrower]] holds five reference images and the brief: segment the reference first and show an image with each segment in its own colour, leave out the part circled in blue in the last image (the legs), give three iterations with progressively smaller segments, then model the mesh in Blender with each segment as a separate mesh. The thread copied the brief and the five images (`ref1_side_front`, `ref2_side_head`, `ref3_ingame_leap`, `ref4_ingame_desert`, `ref5_exclude_legs`) into the shared folder.

**Segmentation (2026-11-05).** The taxonomy (`segmentation/segment_list.json`, later `usd/taxonomy.json`) has three levels, drawn as colour sheets on the two reference views:

| Level | Parts | Examples |
|---|---|---|
| L1 coarse | 7 | Head, Forequarters, Dorsal Pack, Midbody, Hindbody, Tail, Belly |
| L2 medium | 21 | Drill Maw, Head Armor, Crest, Canisters, Spine Conduit, Vent Block, Quilted Carapace, Tail Blade, Gullet Teeth |
| L3 fine | 45 | Cutter Rotor, Maw Bezel, Brow Plate, Piston Cluster, Canister Near, Vent Housing, Ridge Nubs, Tail Tip |

Legs and claws are in no segment.

**Model (2026-11-06).** `Burrower.blend` (Blender 5.0) is an original creature, 20 m long, on the reference's body plan: drill maw, armoured head and forequarters, twin canisters on the back, a braided muscle midbody, a quilted hindbody and a flat armoured tail blade. It holds:

- `Burrower_Pass3_Fine`: the 45 fine segments, one mesh each (`L3_<id>_<Name>`, about 1.24M triangles), under `L1_` and `L2_` empties so the outliner shows all three levels. Each mesh carries the custom properties `segment_id`, `segment_name`, `L1`, `L2`, `seg_coarse`, `seg_medium`, `seg_fine` and the int face attributes `seg_coarse_id`, `seg_medium_id`, `seg_fine_id`.
- `Burrower_Pass2_Medium` (21 joined meshes, `SEG2_`) and `Burrower_Pass1_Coarse` (7, `SEG1_`), excluded from the view layer by default.
- Each segment's material is its segmentation colour. +X is forward, Z up, metres: the tail tip is at x = -10 and the maw at x = +10.

24 final renders (clay and the coarse, medium and fine colours from several angles) and 5 sheets, including `Burrower_overview.png` and `Burrower_levels_side.png`, are in `renders/final/`. The procedural build code is backed up in `source/`.

**USD for Houdini.** `usd/Burrower_houdini.usdc` is Y-up, in metres, default prim `/Burrower`, head on +X. Every polygon carries `name` (the fine piece, which Houdini RBD uses for pieces), `seg_coarse`, `seg_medium`, `seg_fine`, the three int ids, and `Cd`, `Cd_coarse`, `Cd_medium` colours, written as uniform primvars. There are 73 GeomSubset groups (7 `L1_`, 21 `L2_`, 45 `L3_`) and the prim paths carry the hierarchy, for example `/Burrower/L1_1_Head/L2_1_1_DrillMaw/L3_1_1_1_CutterRotor`. Blender's USD exporter drops string attributes and groups, so `add_hierarchy_attrs.py` writes them after the export and prints `[verify] 45 meshes, 73 distinct groups`; `prepare_blend.py` sets up the names, empties and ints. `README_Houdini.md` gives the import steps for SOPs and Solaris.

## Rig v1: five joints for Houdini

Built 2026-11-11 to 11-12 (`rig/`). The chain runs along the body axis at mid-height, with a joint at the maw and one at each coarse boundary:

| Joint | Where | x (m) |
|---|---|---|
| `J0_Head` | maw front | 10.0 |
| `J1_Forequarters` | head and forequarters | 6.6 |
| `J2_Midbody` | forequarters and midbody | 2.6 |
| `J3_Hindbody` | midbody and hindbody | -2.6 |
| `J4_Tail` | hindbody and tail | -5.6 (tail tip at -10.17) |

- `Burrower_rig.fbx` is the skeleton and all 45 meshes, skinned, in rest pose: FBX 7.4 binary, Y-up, metres, a root Null `Burrower_Rig` and the 5 joints, no leaf bones. `Burrower_rig_testanim.fbx` adds a 5 s wave (frames 1 to 120 at 24 fps). `Burrower_rigged.blend` is the source.
- Weights: each face is hard or soft from a `rig_class` face attribute written by the modelling code. Soft faces follow a smooth field with a 0.6 m blend at each joint. Hard faces are grouped into rigid pieces that never bend, weighted as big, mounted, rider, plate or unit pieces; the back canister pack is one rigid unit on J1. Soft vertices within 3 cm of a hard piece are pinned to it and eased back over 0.4 m, which keeps hoses on their fittings.
- The rig README counts 20 all-hard segments, 9 hard with soft lines, 3 half and half, and 13 soft with hard fittings (the thread summary gives 29 hard, 12 soft and 4 mixed).
- Checks without Houdini: Blender's FBX parser, ufbx and Assimp read the files; a round trip matches within 0.005 mm; an independent re-skin gave the same deformation. The thread reports the soft gap at a 10 degree bend going from 47 cm to 8 cm.
- Limits: rigid armour opens at its seams when bent (the gullet tooth rails open 29 cm at 10 degrees on J1). Bending J2 so the midbody lifts more than about 2 degrees pushes the vent housing (J2) into the canister pack (J1); a sixth joint for the pack was suggested. The comfortable range per joint is 10, 6, 14 and 18 degrees sideways and 4, 1, 4 and 6 degrees up and down for J1 to J4.

## Rig v2 and the UE FBX

For Unreal (2026-11-21, `rig_v2/`, committed in `7fa2585`) the rig got a `root` bone, a `Rotor` bone and bones for the pipes:

```
root                      origin, ground level under the body centre
├─ J0_Head ... J4_Tail     the five joints (J0_Head at (1000, 0, 180) cm)
│     └─ J1_Forequarters -> 8 pipe chains
└─ Rotor                  rotor centre (977.9, 0, 180.5) cm, spins about +X
```

- **Rotor.** Parented to `root` (Talal's ask: "one more bone for the cutter rotor only parented to the root"), so the Control Rig places it on the head every frame. The disc has a radius of 105.8 cm and is 55.8 cm deep. The v2 check spins it 40 degrees and only `L3_1_1_1_CutterRotor` moves, with no change of radius.
- **Pipe chains.** Eight chains under `J1_Forequarters`, each `_01` to `_NN` plus an `_end` bone, described with their anchor, type and geometry in `SourceArt/Burrower/Burrower_rig_info.json` (and `rig_v2/pipes.json`):

| Chain | Segment | Bones | Length | Radius | Solver |
|---|---|---|---|---|---|
| `pipe_upperhose_l` | 3.3.1 | 7 + end | 2.03 m | 11 cm | rigid body |
| `pipe_upperhose_r` | 3.3.1 | 5 + end | 1.64 m | 11 cm | rigid body |
| `pipe_uppercable_l` | 3.3.1 | 7 + end | 2.13 m | 3.2 cm | wire |
| `pipe_uppercable_r` | 3.3.1 | 9 + end | 2.66 m | 3.2 cm | wire |
| `pipe_side_l_a`, `_l_b`, `_r_a`, `_r_b` | 2.3.2 | 7 + end each | 2.01 to 2.11 m | 3.6 cm | wire |

- **`SourceArt/Burrower/Burrower_UE.fbx`**: 45 skinned meshes, 71 bones, centimetres, head on +X, Z up, one material slot per part (`M_SEG_<id>`), at most 3 influences per vertex. It is 33 MB and stored as a plain git blob, not LFS, because the cloud session could not reach the LFS server; `SourceArt/Burrower/.gitattributes` says `*.fbx -filter -diff -merge binary`.

## ABurrowerCharacter

`Source/Aura/Public/Burrower/BurrowerCharacter.h`. Talal decided it derives from `AMyEnemyChar` (BRIEF.md: "This is fixed; do not derive from AMyCharBase"), so whatever does not fit a 20 m flying worm is neutralised in the subclass, and no base class changes.

Set in the constructor:

- `CharacterClass = Warrior`, `CharacterLevel = 1`, `LifeSpan = 10`. The kill reads the XP reward for `CharacterClass` from `DA_CharClassInfo`, so the class needs an entry there.
- `bAlwaysRelevant = true`: a handful exist and they move fast.
- `AutoPossessAI = PlacedInWorldOrSpawned` with a plain `AAIController` (the branch adds `AIModule` to `Aura.Build.cs` for it). No `ABurrowerAIController`: the steering lives in the character.
- Character movement: `DefaultLandMovementMode = MOVE_Flying`, `MaxFlySpeed` = `FollowSpeed`, `MaxAcceleration` 4000, `BrakingDecelerationFlying` 2000, `GravityScale` 0, no orient-to-movement, no controller rotation.
- Capsule: radius 160, half height 190, on the head body (the actor location is the head, at mesh (830, 0, 187)). QueryOnly, Pawn, **ignores every channel**: it flies through the tiles it cuts, the players and the level.
- Mesh: relative location (-830, 0, -187), facing +X. QueryOnly, Pawn, ignores everything except Visibility (Block) and WorldDynamic and PhysicsBody (Overlap), with overlap events on, so aim traces and projectiles hit the physics asset bodies. Players pass through the body.
- The base class's jetpack and beam spline mesh components are hidden with no collision. Since `bcaf45d` the beam spline mesh is also set to Movable: `USplineMeshComponent` is Static by default, and attached to the movable capsule it logged the "cannot attach ... static" warning Talal saw in PIE (harmless, not the fall-through). The health bar sits at (0, 0, 400) in screen space; if `BP_Burrower` set no widget class, `BeginPlay` puts in an empty `UMyUserWidget`, because `AMyEnemyChar::BeginPlay` uses the widget without a check.

Follow settings (category `Burrower|Follow`, server):

| Property | Default | Effect |
|---|---|---|
| `FollowSpeed` | 1400 cm/s | Cruising speed near the target |
| `CatchUpSpeed` | 3200 cm/s | Speed at `CatchUpFullDistance` and beyond |
| `CatchUpStartDistance` / `CatchUpFullDistance` | 3000 / 8000 cm | Speed ramps from Follow to CatchUp between them (head to goal) |
| `TurnRate` | 40 deg/s | Yaw and pitch each turn at most this fast; the body turns about the head, so the tail swings |
| `MaxPitch` | 25 deg | Steepest climb or dive |
| `StopDistance` | 0 cm | No push once the blade front is this close to the goal; 0 means a player who stands still loses their tile |
| `SlowdownDistance` | 1500 cm | Throttle ramps from 0 to 1 up to this distance from the blade front |
| `FollowHeightOffset` | -150 cm | Goal below the player's actor location, so the rotor cuts the tiles they run on |
| `KeepBehindDistance` | 0 cm | Above 0, the goal is this far behind the target instead of on it |
| `bAutoTargetNearestPlayer` | true | A Burrower placed in a level (not spawned by the subsystem) picks the nearest living player once a second |

How it steers: `SteerToward(Goal, DeltaTime)` (shared by the chase and both circles since `738e235`) turns yaw and pitch toward the goal separately, each clamped to `TurnRate * DeltaTime`, and clamps the pitch goal to `MaxPitch`. Turning along one arc stalled the yaw for a goal behind and slightly above (the pitch clamp threw the turn away), which was a review finding. `SetActorRotation` sets the heading and `AddMovementInput(heading, throttle)` moves along it. In the chase the throttle distance is measured from the front of the blades, about 176 cm ahead of the actor (rotor box centre distance plus `RotorHalfSize.X`). With no living target there is no input and the flying braking stops it (and a circle in progress ends with the log line "stops circling (target lost: ...)"). Running players are trailed by a few metres by design, so their tiles fall behind them.

`TargetPlayer` and `bBurrowerDead` replicate. `GetTargetPlayer()` and `IsBurrowerDead()` are BlueprintPure; `BP_OnBurrowerDied` is a Blueprint hook on every machine. `IsLivingTarget(Pawn, bRequireCombatInterface)` is the one target rule every caller uses (the spawner, `FindNearestLivingPlayer`, the 1 s retarget and `UpdateFollow`): valid, alive when it has the combat interface, and, only during a team match with `UBurrowerSettings::bTargetShipBorneDuringMatch` off, not ship-borne. `bRefreshBonesOnServer` (default false) makes the server refresh the bones every frame (`AlwaysTickPoseAndRefreshBones`) so the hit bodies follow the wave there too, at the cost of a full rig evaluation; with it off the bridge check and the circling switch the refresh on only where they need it ([[#Server pose for hits and bridges]]).

## Orbit round the player or the ship

Talal's ask of 2026-11-27, built in `738e235` and reworked in four review rounds (`a864479`, `ace3456`, `78598a7`, `67ba819`). He chose "Level with the player" for the circle height, so the rotor cuts a ring of tiles round a player who stands still. All of it runs on the server inside `UpdateFollow`; with `bOrbitEnabled` off it is the old chase exactly.

`ResolveOrbitCircle(Target)` picks the circle each update:

| Mode (`OrbitMode`) | When | Centre | Radius |
|---|---|---|---|
| 2, ship | `UAirshipSubsystem::FindShipCarrying(Target)` is a living ship that is driven (it has a pilot, or the target is the ship and has a controller) or that the target rides (attached to it as pilot or gunner, or on its deck) | The hull's local bounds centre turned into the world, plus `ShipOrbitHeightOffset` | The hull's flat half diagonal (local bounds, so it does not breathe as the ship yaws; about 28.5 m for the 51.6 x 24 m hull) plus `ShipOrbitMargin`, about 43.5 m |
| 0, none | The target is a ship nobody drives, a dead ship or one without a hull | | Plain chase: a 25 m player circle would sit inside the hull |
| 1, player | Everything else | The target plus `FollowHeightOffset` | `OrbitRadiusPlayer` (at least 100 cm) |

The hull maths is in `GetShipHullCircle` and `GetShipCaptureRadius` (public, so the spawner can use them); the airship classes are on [[Redo3 Airship Flight and Controls]] and [[Redo3 Airship Turrets and Crew]].

Entering and leaving:

- **In** when the flat distance to the centre is under radius + `OrbitCaptureMargin`. Round a ship it captures earlier when its closing speed x 1.5 s is more than the margin (time to contact), so it turns onto the circle before it flies through it. It keeps the direction it already goes round the centre (`OrbitDirection` +1 or -1).
- **Out** beyond the largest of radius + 2 x margin, 1.15 x radius and the capture distance + margin, and never while it is still within the margin of the closest it came since it entered (`OrbitHoldDistance`); round a ship, while it falls away from the centre, that hold reaches at most radius + 3 x margin. It also leaves on a new target or a new mode (a player stepping onto a ship). Every exit logs "stops circling (...)": out of reach, new target, new mode, target lost, orbit turned off (the last two since `ace3456`).
- **The goal** is the point `OrbitLeadAngleDeg` ahead round the centre, placed at the corrected radius / cos(lead), so pure pursuit settles on the radius itself; the corrected radius takes the current error back once. The thread's simulation (`orbit_sim.py`) gave about 5 % wide round a still player.
- **Speed round a player** is `OrbitSpeed` capped so the turn stays within `OrbitTurnSpeedFraction` x `TurnRate`. **Round a moving ship** the speed along the circle is solved from the ship's speed (`OrbitCircleSpeed`: u^2 <= K x |u - Vs| with K = fraction x TurnRate x R), so the world velocity never passes near zero; the Burrower flies the ship's velocity plus that speed toward the lead point, at most `FollowSpeed` + `ShipChaseSpeed`, with the throttle scaled by how well the heading already points along the wanted velocity. The first version flew out of the circle every lap when the ship moved near `OrbitSpeed` (11.5 to 14 m/s gave a simulated radius of 39 to 151 m); after `a864479` ships at 10 to 50 m/s stayed on a 42.5 to 46.4 m circle.
- **Chasing a ship** (outside its circle) runs in the ship's frame toward the near tangent point of the circle on the side it already goes round, at the catch-up speed plus the ship's velocity, at most `CatchUpSpeed` + `ShipChaseSpeed`. The first version aimed at the hull centre and, head-on at 50 m/s, flew 1 m from the centre and then 365 m past it in the simulation. While the target is a ship, `MaxAcceleration` is raised to at least `ShipChaseAcceleration`.

| Property (`Burrower\|Orbit`) | Default | Effect |
|---|---|---|
| `bOrbitEnabled` | true | Off: the chase only |
| `OrbitRadiusPlayer` | 2500 cm | Circle round a player; keep it above the turn radius v / TurnRate |
| `OrbitCaptureMargin` | 800 cm | Enter under radius + this; leave beyond radius + 2 x this (see above) |
| `OrbitLeadAngleDeg` | 30 deg | How far ahead on the circle it steers |
| `OrbitSpeed` | 1400 cm/s | Speed along the circle (relative to the ship round a ship) |
| `OrbitTurnSpeedFraction` | 0.9 | Circle speed at most this x TurnRate (rad/s) x radius |
| `ShipOrbitMargin` | 1500 cm | Ship circle = hull half diagonal + this |
| `ShipOrbitHeightOffset` | 0 cm | Ship circle height above the hull's bounds centre |
| `ShipChaseSpeed` | 6000 cm/s | Most speed added for a moving ship, on top of `FollowSpeed` (circling) or `CatchUpSpeed` (chasing) |
| `ShipChaseAcceleration` | 8000 cm/s2 | `MaxAcceleration` while the target is a ship (never lowered) |

`OrbitMode`, `OrbitCentre`, `OrbitRadius` and `OrbitDirection` are Transient, VisibleInstanceOnly server values for tests. `Aura.Burrower.DebugOrbit 1` draws every Burrower's circle on the server (green round a player, cyan round a ship, grey while chasing), its capture and exit rings, the goal in yellow, the tangent aim in orange and the mode.

A ship faster than about 74 m/s (`FollowSpeed` + `ShipChaseSpeed`) leaves the circle, and the chase tops out at about 92 m/s (`CatchUpSpeed` + `ShipChaseSpeed`), so a boosting ship (up to 96 m/s) gets away until it slows down. In a team match, a Burrower circling a ship flies a ring about 43.5 m round the hull at the hull's height, so it can stop the other team's cannonballs and turret rounds aimed at that hull; `cpp_notes.md` names `ShipOrbitHeightOffset` as the knob if that hurts the balance, and nothing was changed for it.

## Rotor tile cutting

`RotorBox` is a `UBoxComponent` attached to the mesh with **no socket**, at the rotor centre (977.9, 0, 180.5). Two reasons, from `cpp_notes.md`: a server that does not render the Burrower does not refresh its bones, so a box on the `Rotor` bone would cut with a stale pose there; and the bone's local axes come from Blender. While alive the rig keeps the rotor at its rest place and only spins it (J0_Head gets no wave), and the disc is round, so the box covers it. The box has no collision and is hidden; the server queries the tiles with its transform.

| Property (`Burrower\|Rotor`) | Default | Effect |
|---|---|---|
| `RotorHalfSize` | (27.9, 105.8, 105.8) cm | Half depth along X and the disc radius |
| `RotorBoxPadding` | 50 cm | Added on every side, so tiles go a little before the blades reach them (box half extent 77.9 x 155.8 x 155.8) |
| `RotorCheckInterval` | 0.05 s | Seconds between tile checks; the timer keeps its remainder |
| `bSweepRotorBox` | true | Stretch the box back over the distance moved since the last check, and forward over the distance it moves before the next one |
| `bCutTopPlatforms` / `bCutBottomPlatforms` | true / true | Which chains it cuts (`IsBottomPlatform()`) |
| `RotorSpinSpeed` / `RotorSpinAcceleration` | 720 deg/s / 720 deg/s per s | Cosmetic spin and how fast it spins up and down |

`CheckRotorTiles` (server):

1. Reads the box's world transform and extent. With the sweep on, it moves the box back by half the distance moved along its X since the last check and grows it by the same amount (moves under 1 cm or over 20 m are not a sweep), then forward by half of `forward speed * max(RotorCheckInterval, DeltaTime)`. At 3200 cm/s one check is 1.6 m.
2. Iterates every `AMyHexPlatform` with `TActorIterator` (no physics query, so the tiles' collision settings do not matter), filters top and bottom, and calls `ActivateTilesInWorldBox(BoxToWorld, Extent)`.
3. With `Aura.Burrower.DebugRotorBox 1` it draws the box on the server: green, red when it cut, and the stretched box in yellow.

`AMyHexPlatform::ActivateTilesInWorldBox` (new on the branch, from `hex_api.md` section 6):

- Server only, and it does nothing until `bBridgesReady`: the bridge subsystem plans bridges from the instance indices `BuildHexGrid` cached, and a removed tile reorders them.
- `HexBoxTest::ToActorSpace` turns the world box into the `HexPillarsISM` component's space (exact for any actor rotation and scale). A first test against `TilesLocalBounds`, a new private `FBox` of every tile's bounds filled in `BuildTileInfos`, rejects platforms the box cannot reach.
- `MakeAxes` builds the separating axes once per platform: a hex pillar is the sum of its height and three horizontal segments, one along each pair of opposite sides, the box the sum of its three half axes, so the cross products of pairs of these seven directions (21 at most) are all the axes needed. `TouchesPillar` runs the exact hex prism against oriented box test per tile, using the tile's `Apothem` and `LocalBounds`.
- Touched tiles are gathered first, then each one that is not `IsTileCollapsed` goes through `ActivateHex`. The return value counts the tiles that really fell. A tile a running chain had reserved goes at once; the chain's own later call then returns early.

`CouldWorldBoxTouchTiles` is the cheap bounds test on its own, for any machine; nothing calls it. What the rotor's cut sets off on each machine is described on [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Bridges]] (a cut end tile collapses its bridge from that end; since PR #23 a bridge the body touches also collapses whole, see below) and [[Redo3 Hex Minimap]]. While it circles a player the rotor cuts a ring of tiles round them, which is intended. Rotor cuts do not call `StartCollapsing`, so a bitten platform keeps its own collapse gate ([[Redo3 Hex Path and Ranking]]).

## Bridge touch collapses the whole bridge

Talal's other ask of 2026-11-27: "as soon as burrower overlaps any part of the bridge the whole bridge should also collapse". "Any part" was taken as the whole body plus the rotor box. The Burrower side is `CheckBridgeTouch` (server, from `Tick` every `BridgeCheckInterval`, alive only); the bridge side, `CollapseWholeFrom`, the piece test and the planner block, is on [[Redo3 Hex Bridges#Whole-bridge collapse on a Burrower touch]].

```mermaid
flowchart TD
  T["Server Tick, every BridgeCheckInterval 0.1 s"] --> P{"IsBridgePoseUsable?"}
  P -- "yes" --> C["Capsules of the physics asset at the current bone transforms, padded by 50 cm"]
  P -- "no, refresh just switched on" --> B
  C --> B["Rotor box, padded and stretched back over the distance moved"]
  B --> O["Pass 1: OverlapMultiByObjectType WorldStatic, owner or attach parent is a bridge"]
  O --> G["Pass 2: AMyHexBridge FindGeometricTouch on live bridges whose pieces box meets the body"]
  G --> X["Each touched bridge once: CollapseWholeFrom the touch point"]
```

1. **Shapes.** `BuildBridgeTouchShapes` (server, once in `BeginPlay`) takes every capsule (`FKSphylElem`) of every body of the mesh's physics asset in its bone's space; without capsules it falls back to PA_Burrower's five numbers with a warning. It also measures `BridgeBodyLength`, the diagonal of the box round the capsules and the rotor box in the reference pose (2136 cm for PA_Burrower), which no part of the body can be farther from the head.
2. **Pass 1, collision.** Each capsule (radius and half height + `BridgeTouchPadding`) and the rotor box (stretched back along X over the distance moved since the last check, under 30 m) go through `OverlapMultiByObjectType` on WorldStatic: the wooden deck cubes and the stone walk colliders are BlockAll PCG ISMs of that type, while the hex tiles are WorldDynamic and stay out. A hit counts when its owner, or up to two attach parents up, is an `AMyHexBridge` (`FindOwningBridge`); the touch point is the nearest point on the hit instance's body.
3. **Pass 2, every piece** (`a864479`). The stone bridge's visible spans, edge stones, snow and about 17 m of rock layers have no collision, so pass 1 cannot see them. For every live bridge (`AMyHexBridge::GetLiveBridges`) whose cached pieces box meets the body's box, `FindGeometricTouch` tests the capsule segments and the swept box against every ISM instance (and, since `78598a7`, the drawn or physics parts of the actors attached to the bridge) as oriented boxes.
4. **Collapse.** After both passes each touched bridge gets one `CollapseWholeFrom(point)` and a log line "... touched ... : the whole bridge collapses". The call does nothing on a bridge that is already collapsing, so touching it every check is harmless.
5. **Cost.** `BridgeCheckLastMs`, `BridgeCheckMaxMs` and `BridgeCheckCount` time each check for the PIE harness. `Aura.Burrower.DebugRotorBox 2` also draws the capsules and the box at each bridge check (magenta, red where they touch a bridge, an orange sphere on a pass 2 touch).

| Property (`Burrower\|Bridges`) | Default | Effect |
|---|---|---|
| `bCollapseBridgesOnTouch` | true | Off: no bridge check (and no bone refresh for it) |
| `BridgeCheckInterval` | 0.1 s | Seconds between checks; 0 = every frame |
| `BridgeTouchPadding` | 50 cm | Added to every capsule radius and to the rotor box on every side |

### Server pose for hits and bridges

A server that does not render the Burrower (a dedicated server, or a listen host whose camera is elsewhere, the usual case for a client's Burrower) keeps `ACharacter`'s `AlwaysTickPose` and does not refresh the bones. While circling at 26 m the body bends 1.9 m at J2, 3.7 m at J3 and 5.8 m at J4 off the straight pose, which gave false touches outside the ring and misses inside it (a review finding on `738e235`). `UpdateBridgePoseRefresh` runs every server tick after `UpdateFollow`:

- **Near a bridge** (`IsLiveBridgeNear`: a live bridge's pieces box within `BridgeBodyLength` + padding + the distance flown in one check and 0.1 s of the head) it switches the mesh to `AlwaysTickPoseAndRefreshBones` and holds it 1 s after the last need. It saves the option the mesh had and puts it back at the switch off, leaves alone a mesh someone else already set to refreshing, and yields (no switch until the hold has run out) when someone changes the option while it is on (`78598a7`). Until the bone revision moves after a switch on (at most 0.5 s), the check leaves the capsules out and tests the rotor box only.
- **While circling** with the switch off (`78598a7`, `67ba819`) it calls `RefreshBoneTransforms` itself once the bones have not moved for 0.1 s, about 10 times a second, so the server's projectile, cannonball, turret trace, splash, Shards and Electrocute hits land on the bent body. If the first call only finished the mesh's pending parallel anim task (the revision did not move) it calls it once more; `CirclePoseRefreshCount`, `CirclePoseRefreshRetryCount` and `CirclePoseRefreshStaleCount` count this. It runs only under `AlwaysTickPose`, the one option that keeps updating the anim graph while unrendered.
- At death the switch goes off and the mesh gets its saved option back.

In the last PIE run (on `67ba819`, check `u_circle_pose`) the circling refresh ran 8.75 times a second with no retries and no stale refreshes, the commit log gives the server against client tail as "55 / 67 cm", and a Visibility probe through the tail capsule hit the bent body 13 of 13 times.

## Spawner and settings

`UBurrowerSpawnSubsystem` (`Source/Aura/Public/Burrower/BurrowerSpawnSubsystem.h`) is a `UWorldSubsystem` for Game and PIE worlds.

- `OnWorldBeginPlay` returns on `NM_Client` (clients get Burrowers by replication) and, with a warning, on `NM_DedicatedServer`: there the health bar component creates no widget and `AMyEnemyChar::BeginPlay` would crash. It then async-loads `BurrowerClass` and starts a looping `Poll` timer, which runs even with `bEnabled` off so that console-spawned Burrowers are still retargeted.
- Players are polled, not bound by delegates, and keyed by a weak `APlayerState`, which survives respawns. Each `FPlayerEntry` holds the last living pawn, the living Burrowers (weak pointers), the countdown and a death count.
- A new pawn counts as a respawn: the countdown becomes at least `PlayerRespawnGrace` and the Burrowers are retargeted. A player with no living pawn leaves their Burrower waiting with a null target. A player who leaves takes their living Burrowers with them.
- Auto-spawning needs `bEnabled`, an allowed map, and a GameMode that is an `AMyGameMode` with `DA_MyEnemyCharacterClassInfo` set (`HasEnemyClassInfo`, one warning otherwise), because the attributes and the kill's XP read it.
- `SpawnBehind` uses `SpawnActorDeferred` with `AlwaysSpawn` and calls `MarkSpawnedBySubsystem()` and `SetTargetPlayer()` before `FinishSpawning`. `ResolveBurrowerClass` loads the class synchronously when it is set but not loaded, and warns once when it is unset. When a spawn fails for any reason (no class, or no actor), the tick tries again after 1 s instead of `SpawnInterval`.
- **Behind the ship** (`67ba819`). For a player aboard a live ship (`FindShipCarrying`: the ship itself for its pilot, or the ship a gunner or deck rider is on) `SpawnBehind` measures from the ship circle's centre instead: the larger of `SpawnDistanceBehind` and `GetShipCaptureRadius` (about 51.5 m with the defaults, just outside the capture ring) behind the ship, against its velocity or its bow, as high above the ship circle as an on-foot spawn is above its chase goal. A gunner's velocity is 0 and a deck rider's leaves out the ship's motion, so "behind him" could be inside the hull. The orbit values come from the Burrower class defaults. `DespawnDistance` is then measured from the ship circle's centre and pushed out by the same amount. In PIE the ship-borne spawns appeared 52 m behind the ship.
- **Matches** (PR #20, [[Redo3 Matches and Lobby]]). The match drives the spawner at runtime only: `SetDifficultyOverride(SpawnIntervalScale, MaxAlivePerPlayer, CharacterLevel)` scales `SpawnInterval`, raises `MaxAlivePerPlayer` to the difficulty's value when that is higher, and sets the level of new Burrowers before their attribute effects apply; `SetSpawningPaused` holds the countdowns while the match waits, counts down or is over. `UBurrowerSettings` stays the base.

`UBurrowerSettings` (`Config = Game`, `DefaultConfig`, Project Settings > Game > Burrower, header only):

| Setting | Default | Effect |
|---|---|---|
| `bEnabled` | true | Off: no automatic spawns (`Aura.Burrower.SpawnNow` still works) |
| `BurrowerClass` | none (the branch's ini: `BP_Burrower`) | Class spawned for every player |
| `AllowedMaps` | empty (every game map) | Map names without path or PIE prefix |
| `FirstSpawnDelay` | 10 s | After a player's first pawn appears |
| `SpawnInterval` | 30 s | Between a player's Burrowers, and after one died or was removed |
| `PlayerRespawnGrace` | 5 s | Minimum wait after the player's pawn respawns |
| `SpawnDistanceBehind` | 3000 cm | Horizontal distance behind the player |
| `SpawnHeightOffset` | -150 cm | Spawn height relative to the player (negative is in the tiles) |
| `MinSpeedForVelocityDirection` | 150 cm/s | Above it "behind" is against the velocity, below it against the facing |
| `MaxAlivePerPlayer` | 1 | Burrowers per player at once |
| `bRespawnAfterDeath` | true | Off: a player whose Burrower died gets no new one |
| `DespawnDistance` | 0 (never) | A Burrower further than this from its player is removed and comes back after `SpawnInterval`. Aboard a ship it is measured from the ship circle's centre and pushed out as far as the ship spawn is beyond `SpawnDistanceBehind` |
| `bOnlyCombatPawns` | true | Only pawns with `IMyCombatInterface`, so menu and spectator pawns get none |
| `bTargetShipBorneDuringMatch` | true (also `True` in `DefaultGame.ini`) | During a team match a player aboard an airship stays a target and his Burrower chases and circles the ship. Off: the old SPEC_B B5.5 rule, ship-borne players are no targets while a match runs (no spawn, their Burrower waits) |
| `PollInterval` | 0.25 s (min 0.05) | Seconds between the server's player checks |

`bTargetShipBorneDuringMatch` is Talal's answer "Circle ships in matches too" of 2026-11-29 (`78598a7`). PR #20 had made `IsLivingTarget` skip every ship-borne player during a match, because a Burrower chasing a ship in the lanes about 225 m out carves a path through every platform in between; the flag puts that rule behind a switch that is on by default. `Docs/Burrower/scripts/notes_match_ship_orbit.md` (`ab580f7`) lists everything that relied on the old rule, including the airship thread's harness check, which `059571e` updates on its own branch (not merged).

The repo header has `MaxAlivePerPlayer` 1 and `SpawnHeightOffset` -150. Talal's local `BurrowerSettings.h` has 10 and -1500 (uncommitted, kept through each local update).

Console commands (not in shipping builds, server window only): `Aura.Burrower.SpawnNow [PlayerIndex]` spawns behind every player (or one) ignoring the countdowns, `bEnabled` and `MaxAlivePerPlayer`; `Aura.Burrower.KillAll` runs the normal death on every living Burrower, with no XP; the CVars `Aura.Burrower.DebugRotorBox` (1: the rotor box at each tile check; 2: also the bridge check's capsules and box) and `Aura.Burrower.DebugOrbit` (the circles). Log categories: `LogBurrowerSpawn` and `LogBurrower`.

## GAS and death

GAS follows `gas_patterns.md` section 9. The ASC and `UMyAttributeSet` come from `AMyEnemyChar`; no new attribute set, because `UExecCalc_Damage` and `UMyAttributeSet::PostGameplayEffectExecute` are what turn every player ability into damage, death, XP and damage numbers.

### Ability system setup

| Question | Answer |
|---|---|
| Built on | `ACharacter` > `AMyCharBase` > `AMyEnemyChar` > `ABurrowerCharacter` > `BP_Burrower` |
| ASC and attribute set | `UMyAbilitySystemComponent` "AbilitySystemComponent" and `UMyAttributeSet` "AttributeSet", made by `AMyEnemyChar`'s constructor. The ASC is replicated in Mixed mode, and its `InitializeComponent` registers the set |
| Owner and avatar | the Burrower itself, for both |
| `InitAbilityActorInfo` | `(this, this)` in `AMyEnemyChar::BeginPlay`, reached through `Super::BeginPlay()` on the server and on every client |
| Controller | `AutoPossessAI` spawns a plain `AAIController` and possesses the Burrower in `PostInitializeComponents`, on the server, before `BeginPlay`. No GAS step depends on it, and the actor info has no player controller |
| Abilities | none. `StartupAbilities` stays empty (so no `GA_HitReact`, and no "GiveAbility" errors on clients), and there are no passives |
| Starting attributes | `InitializeBurrowerAttributes`, on the server, right after `Super::BeginPlay()`: Primary, Secondary, Vital at `CharacterLevel`. Clients get the values by replication |
| Level | `CharacterLevel` 1. In a team match the spawner sets the difficulty's `BurrowerLevel` (Easy 1, Normal 1, Hard 2, Very Hard 3, Nightmare 4) before `FinishSpawning`, so the effects and the XP reward use it (`1853bc6`) |
| Damage it deals | none through GAS: it cuts tiles and collapses bridges in code |
| On a kill | `Die` once, then Warrior's `XPReward` at `CharacterLevel`, sent as an `Attribute.Meta.XP` event to the killer's avatar |

The same questions for the airship, the mech and the other actors are answered side by side on [[Redo3 Ability System Setup]].

### Attribute init and the death flow

- `InitializeBurrowerAttributes` (server, after `Super::BeginPlay`) applies Primary, then Secondary, then Vital at `CharacterLevel`. Each comes from the overrides `PrimaryAttributesEffect`, `SecondaryAttributesEffect` and `VitalAttributesEffect` (category `Burrower|GAS`) or, when unset, from the GameMode's `DA_MyEnemyCharacterClassInfo`, the same effects the other enemies get. C++ cannot call `UMyBPFuncLib::InitializeEnemyAttributes` (it is private), and `BP_Burrower` must not call it as well, or the attributes stack.
- `Die` (server) runs once: it sets `bBurrowerDead` for late joiners, then `Super::Die()` sets the life span and multicasts the death.
- `HandleBurrowerDeath` runs once per machine, from the multicast, from `OnRep_BurrowerDead`, or from `BeginPlay` when the first bunch already carried the flag. It first captures the death motion (below), then stops and disables the movement, turns the rotor box off, switches the server's bridge bone refresh off, hides the health bar (`bHideHealthBarOnDeath`), then:
  - with `bUseMeshRagdollFallback` (C++ default true): sets the mesh to PhysicsOnly, makes it block WorldDynamic (`310e4b6`), runs the base `AMyCharBase` death, which simulates the physics asset, and gives every simulating body the death motion (`ApplyDeathMotionToMeshBodies`);
  - without it: capsule and mesh to NoCollision, `Dissolve()`, `bIsDead = true`, `OnDeathDelegate`. The mesh stays kinematic, so the Control Rig ragdoll is what you see. Nothing may hit the corpse, because each fatal hit would pay XP again.
- `BP_Burrower` sets `bUseMeshRagdollFallback` to false since `9727f1d` (re-saved that way in `f28ec3c`). With both ragdolls on they fight over the bones.

### Death motion: the corpse keeps flying

Talal's ask of 2026-11-22 ("the ragdoll keep the velocity it was travelling at"), in `bcaf45d` and `310e4b6`. Before it the corpse dropped straight down.

- **Sampling** (`SampleDeathMotion`, every machine, every tick while alive, after the server's steering): `LastMovingVelocity` is the last velocity above 10 cm/s and expires 0.5 s after the Burrower stopped, so a corpse that had braked to a hover gets no stale braking velocity. Yaw and pitch rates come from the actor rotation, clamped to 2 x `TurnRate` (a spawn or teleport is no turn) and smoothed with a 0.12 s time constant. A client's rotation only changes when a movement update arrives, so a client measures from one change to the next, counts as not turning after 0.25 s without one, and lets the first change after a long straight span at most 0.5 s (the sawtooth fix of `310e4b6`).
- **Capture** (`CaptureDeathMotion`, first thing in the death): `DeathVelocity` = the velocity (on a client whose replicated velocity is already 0, `LastMovingVelocity`) x `DeathVelocityScale`; `DeathAngularVelocity` = up x yaw rate - right x pitch rate (deg/s), so a body at offset R from the head moves at V + Omega x R and a corpse that dies mid-turn keeps curving along the turn.
- **Both ragdolls** use it: the mesh fallback sets each body's linear and angular velocity right after it starts simulating; the anim instance passes `DeathVelocity` and `DeathAngularVelocity` to `CR_Burrower`, which kicks every body once on its first dead frame.
- **The fall-through.** Corpses fell through intact platforms. Talal suspected the `AttachTo` warning; the thread first suspected the rig's `WorldCollisionType` (it was already Static). The cause was the channel: the hex tile ISMs (`HexPillarsISM`, BlockAllDynamic) are WorldDynamic, and neither ragdoll blocked WorldDynamic. The mesh fallback now blocks it at death, and the rig's ragdoll solver collides with All instead of Static.

| Property (`Burrower\|Death`) | Default | Effect |
|---|---|---|
| `bInheritVelocityOnDeath` | true | Both ragdolls start with the flight velocity |
| `DeathVelocityScale` | 1 | Multiplies the inherited velocity (not the turn) |
| `bInheritTurnOnDeath` | true | The ragdoll also keeps turning as it turned at death |

In the listen-server PIE runs of PR #14 a Burrower killed at about 7 to 9.5 m/s (694 to 946 cm/s) carried 6.2 to 9.2 m in the first second and came to rest on the tile tops on server and client, with `DeathVelocity` within 1.4 % of the flight velocity.

## Animation: anim instance, ABP and Control Rig

`UBurrowerAnimInstance` is the parent of `ABP_Burrower`. `NativeUpdateAnimation` copies the velocity size, the dead flag, the death motion and the character's rotor, body wave and path-follow properties into a private struct on the game thread (the class defaults in the editor preview), and works out the path-follow targets there; `NativeThreadSafeUpdateAnimation` integrates and smooths from the copies only. Its 19 public properties are named exactly like the `CR_Burrower` variables. The first nine came with PR #8:

| Property | Meaning |
|---|---|
| `RotorAngleDeg` | Rotor angle in degrees, wrapped to [0, 360) |
| `RotorSpinSpeed` | Current spin, easing toward `RotorSpinSpeed` (720) at `RotorSpinAcceleration`, down to 0 after death |
| `WaveTime` | Wave phase in cycles, wrapped to [0, 1). Rate = `BodyWaveIdleFrequency` (0.3) + speed in m/s x `BodyWaveCyclesPerMeter` (0.045), capped at `BodyWaveMaxFrequency` (1.5): about 0.93 waves a second at 1400 cm/s |
| `WaveAmplitudeDeg` | Tail swing, already scaled with speed: from `BodyWaveIdleAmplitudeFraction` (0.35) at rest to `BodyWaveAmplitudeDeg` (12 since `bcaf45d`, was 10) at `BodyWaveFullAmplitudeSpeed` (800 cm/s), smoothed at `BodyWaveAmplitudeInterpSpeed` (2), 0 after death |
| `WavePitchAmplitudeDeg` | Up and down swing, the same way from `BodyWavePitchAmplitudeDeg` (5 since `bcaf45d`, was 3) |
| `WavePhasePerJointDeg` | 65: phase lag from joint to joint, so the wave travels head to tail |
| `Speed` | cm/s |
| `bIsDead` | True once the Burrower died on this machine |
| `DeathTime` | Seconds since death, 0 while alive |

PR #14 added ten more:

| Property | Meaning |
|---|---|
| `FollowYawDeg1` to `FollowYawDeg4` | Path-follow bend of J1 to J4 sideways, local to the joint in front (degrees) |
| `FollowPitchDeg1` to `FollowPitchDeg4` | The same up and down |
| `DeathVelocity` | World velocity (cm/s) the ragdoll starts with, 0 while alive |
| `DeathAngularVelocity` | World angular velocity (deg/s) at death, 0 while alive |

**Path follow** (`bcaf45d`, Talal: the body should bend when it turns up and down, and more sideways). `UpdatePathFollow` keeps a trail of the head point (J0's reference position through the mesh's transform, so a client's mesh smoothing is part of the path) with a point every `PathFollowSampleSpacing`, trimmed to the body length plus a margin. It samples the trail at J1 to J4's arc lengths behind the head (340.2, 740.3, 1260.3 and 1560.3 cm from the reference skeleton) and the tail tip (`PathFollowTailLength` beyond J4), and turns each segment's direction, seen from the segment in front, into a local yaw and pitch, so the body lies on the path the head flew, at any speed. A jump of over 20 m (spawn, teleport) restarts the trail straight. The targets are scaled by `PathFollowStrength`, clamped per joint and smoothed at `PathFollowInterpSpeed`; after death they fade to 0. The wave stays on top. In PIE the tail's path error fell to about a third of a rigid body's: about 90 cm against 270 cm in climbs and dives, 145 cm against 470 cm in side turns.

| Property (`Burrower\|Path Follow`) | Default | Effect |
|---|---|---|
| `PathFollowStrength` | 1 | 0 = the body turns rigidly with the head; 1 = J1 to J4 trace the head's path |
| `PathFollowMaxYawDeg` | 14 deg | Largest sideways bend per joint before the wave |
| `PathFollowMaxPitchDeg` | 10 deg | Largest up and down bend per joint before the wave |
| `PathFollowSampleSpacing` | 40 cm | Distance between trail points |
| `PathFollowTailLength` | 457 cm | J4_Tail to the tail tip (no bone there) |
| `PathFollowInterpSpeed` | 12 | How quickly the bend angles follow; 0 = at once |

`ABP_Burrower` (`a52a516`) has parent `BurrowerAnimInstance`, a Control Rig node running `CR_Burrower` into Output Pose, and the variables exposed as pins and bound to the properties of the same names: nine at first, all 19 since `f28ec3c`. Ticking the "Use Pin" boxes had to be done through the SlateInspector toolset (`bw_05b_use_pin_ui.py`, since `efdf04b` by exact row name), because `CustomPinProperties.bShowPin` cannot be set from Python. Transfer Input Pose stays on, which resets the pipe bones to the reference pose before the rig runs and keeps the `_end` anchors fixed to J1.

`CR_Burrower` (built by `bw_04_control_rig.py` from `control_rig_recipe.md`; 209 nodes with 124 of 124 numeric checks at first, rebuilt in `f28ec3c` to 293 nodes with `bw_04b` 234 of 234 passing) uses the experimental ControlRigPhysics and ControlRigDynamics plugins; the branch enables `ControlRigPhysics` in `Aura.uproject` next to `ControlRigDynamics`. Its Forwards Solve runs in this order:

1. **Path bend and body wave on J1 to J4.** Per joint i, `theta = WaveTime x 2 pi - i x phase`; yaw is `WaveAmplitudeDeg x wy x sin(theta)` and pitch `WavePitchAmplitudeDeg x wp x cos(theta)`, a slight corkscrew, added in the parent's frame on top of the input pose, with `FollowYawDeg` and `FollowPitchDeg` of that joint added (since `efdf04b`). The yaw weights rise 0.40, 0.60, 0.80, 1.00 toward the tail; the pitch weights are 0.65, 0.45, 0.65, 1.00. J2's pitch weight was 0.15 because of the vent housing limit and went to 0.45 for Talal's "rigid when it turns up and down"; the script warns that armour may clip in steep climbs and dives, and that this weight or `PathFollowMaxPitchDeg` is the knob. J0_Head gets no wave, so the head keeps facing the target and the rotor box stays valid. Keep `WaveAmplitudeDeg` at 14 or less and `WavePitchAmplitudeDeg` at 6 or less.
2. **Ragdoll step.** A ControlRigPhysics solver with bodies instantiated from `PA_Burrower` on J0 to J4. Its Alpha comes from `bIsDead`: 0 is pass-through while alive (near-zero cost, velocities tracked), 1 simulates. J0_Head has no joint to anything, so the whole chain falls. Since `efdf04b` its world collision is `All` instead of `Static` (the hex tiles are WorldDynamic) with a bounds expansion of 2.5 instead of 1.1 (the world objects lag one frame, and 1.1 left about 18 cm of margin), its reset options are set explicitly off so nothing drops the kick, and on the first dead frame, once per life, every body gets an Add Force of type VelocityChange in world space: `DeathVelocity` + Omega x r from the head, and Omega. The wire solver's position reset threshold went from 2000 to 1000000, so a corpse travelling 20 m in a second does not snap its cables back to the animated pose.
3. **Rotor spin.** The rotor's rest offset from J0_Head is rebuilt every frame on the current J0_Head and spun about the body's long axis by `RotorAngleDeg`. It runs after the ragdoll, so the rotor stays on a dead head too.
4. **Upper armoured hoses**: a rigid-body solver on J1, both ends kinematic, with joint limits and drives. They are thick, banded and have only 2 to 3% slack, so a particle wire would look rubbery.
5. **Upper cables and side hoses**: a ControlRigDynamics wire solver, both ends pinned, gravity, damping and a flank capsule collider on J1. The side hoses sag 17 to 29%.
6. **End re-pin**: the eight `_end` bones are put back exactly on their anchors after the wire step.

The hoses simulate in component space and the ragdoll in world space. The C++ never touches the rig, so `Aura.Build.cs` needs no ControlRig module.

## Editor assets

All in `/Game/Assets/Enemies/Burrower/` on the branch (binary, Git LFS):

| Asset | From | What it is |
|---|---|---|
| `SK_Burrower`, `SKEL_Burrower` | `5d5f2bc`, `bw_02_import.py` | Imported with the legacy `FbxFactory` route instead of Interchange (whose FBX options come from the user's ini). 71 bones with `root` above `J0_Head` and `Rotor`, all within 0.1 cm of Blender; 2023 cm long; 45 parts in one skinned mesh; 1,232,914 triangles; 217 MB |
| `M_Burrower_Grey` | `5d5f2bc` | A plain grey material on every slot |
| `PA_Burrower` | `5d5f2bc`, `bw_03_physics_asset.py` | Capsules on J0 to J4 only: J0 centre (830, 0, 187) r 160, J1 (460, 0, 195) r 185, J2 (0, 0, 200) r 175, J3 (-410, 0, 210) r 125, J4 (-785, 0, 205) r 85; 4 constraints limited to 20 degrees on all three axes. No body on `Rotor` or the pipes, so the rotor cannot fall off in the mesh ragdoll. Simulate in editor passed (`bw_03b`, `bw_03c`) |
| `CR_Burrower` | `a52a516`, `bw_04_control_rig.py`; rebuilt in `f28ec3c` | The Control Rig above; since `f28ec3c` with the path bend, the death kick and the ragdoll's world collision All (293 nodes, compiles clean) |
| `ABP_Burrower` | `a52a516`, `bw_05_anim_bp.py`, `bw_05b_use_pin_ui`; `f28ec3c` | Control Rig node with the nine pins, all 19 since `f28ec3c` |
| `BP_Burrower` | `a52a516`, `bw_06_blueprint.py`; `9727f1d`; re-saved in `f28ec3c` (46 of 46 checks) | Parent `BurrowerCharacter`: `SK_Burrower`, `ABP_Burrower`, `WBP_HealthBar` at 100 x 20, no startup abilities, collision inherited from C++, `bUseMeshRagdollFallback` false |

PR #23 changed no asset: the orbit and the bridge touch are C++ only, and the bridge touch reads `PA_Burrower`'s capsules at runtime.

## Scripts, the separate clone and the PIE test

The editor session followed `Docs/Burrower/EDITOR_SESSION.md` on Talal's PC. Its ground rules: never lose Talal's work, never kill an editor that is already running, keep the steps as scripts under `Docs/Burrower/scripts/`, and commit only to the Burrower branch.

- **A separate clone.** Talal's AuraRedo3 had uncommitted `GE_GunShootDamage` and `MyHexPlatform.h` edits, so the work ran in `/mnt/new_partition/UnrealProjects/_BurrowerWork`, whose `.git/lfs/objects` are hard links to AuraRedo3's.
- **One Unreal at a time.** Unreal was shared with the Mech Sentinel thread through a lock directory, `/mnt/new_partition/UnrealProjects/.ue_lock` with an owner file, and a `.ue_lock_log`. The swarm went first; the Burrower session released the lock between steps. `harness/quit_and_release.sh` closes the Burrower asset editors first (an open ABP editor crashed UE 5.8 at shutdown), quits, waits, and releases the lock only when no Unreal process of the clone is left. Later the double jump, airship and collapse threads shared the same lock. After the coordinator noticed release lines in the log with no matching take, `4c724ee` added `harness/lock.sh`: `take` waits in 2-minute checks (120 minutes at most) until no Unreal process runs and the lock is free, writes a `burrower <UTC> <what>` owner line and logs the take; `release` removes only a lock whose owner starts with `burrower` (optionally the exact owner line this run took) and only when no `_BurrowerWork` Unreal process is left; `quit_and_release.sh` releases through it. On 2026-11-27 Talal asked that the threads run one at a time, so the PR #23 work only planned until its turn came on 2026-11-28 23:38.
- **The harness.** `harness/launch.sh` starts the clone's editor with `ModelContextProtocol.StartServer` and `pt_boot.py`, an inbox that runs each `Saved/ClaudeInbox/*.py` every 0.3 s and writes a `.out`; `inbox.sh` drops a script there and waits. `pt_guard.py` blocks editor calls that had crashed UE 5.8 on this PC. `tools/stub_lint.py` checks scripts against the generated Python stub. `notes_cr_core.md` and `notes_cr_plugins.md` audit the recipe against the 5.8 source.
- **Steps as scripts.** `bw_02_import.py` (and the optional `bw_02_nanite.py`, not run), `bw_03_physics_asset.py`, `bw_03b_sim_test.py`, `bw_03c_sim_result.py`, `bw_04_control_rig.py`, `bw_04b_cr_check.py`, `bw_05_anim_bp.py`, `bw_05b_use_pin_ui.py` and `.sh`, `bw_06_blueprint.py`, `bw_07_settings.py` and `bw_07_settings_ini.py`, and the helpers in `bw_cr_helpers.py`. UE 5.8 resolves `RigVMFunction_MathFloatSin` and `Cos` to their double permutation, so the helpers unresolve them and resolve them back to float.

The PIE test (`pie/bw_pie_test.py`, described in `pie/README.md`) is a frame-by-frame state machine on StartupMap with a listen server and one client, at a fixed 30 fps. It sets `bEnabled` off, `FirstSpawnDelay` 4 and `SpawnInterval` 8 in memory, flies the players along the path, and saves nothing. Its checks: (a) one Burrower per player, behind them, on both machines; (b) follow; (c) body wave; (d) rotor spin; (e) tiles cut by the rotor on the server and gone on the client; (f) pipe anchors within 5 cm and the middles moving; (g) gun damage and the health bar; (h) death ragdoll on both machines; (i) a new Burrower after `SpawnInterval`. It ran as `pie_main`, `pie_gun` (players hover 700 cm up so the crosshair reaches the head instead of the tile pillars) and `pie_cr_ragdoll` (with the Control Rig ragdoll).

Results from the build report: one Burrower per player spawned 30 m behind and closed to about 11 m; the body wave reached 289 cm sideways at the tail; the rotor spun at 720 deg/s; 31 tiles were cut with the same counts on server and client; gunfire took health from 220 to 217; `Aura.Burrower.KillAll` ragdolled it on both machines and a new one came after 8 s. The deviations from the recipe were the legacy importer, the float Sin and Cos fix, the Use Pin boxes ticked through UI automation, and skipping recipe step 5.2 (the rig's speed gate), because the C++ already scales the amplitude with speed.

Later variants of the same harness, each off by default so the earlier configs run as before:

| Variant | Commits | What it checks |
|---|---|---|
| Turns (`bw_pie_config_turns.json`) | `efdf04b` | The players weave sideways and up and down, then `KillAll` at speed. Checks j to o: path error against a rigid body (climb and dive 0.33 x rigid, yaw 0.31 x), death carry (621 to 919 cm in 1 s at 694 to 946 cm/s), landing on intact tiles, no NaN with server = client within 0.3 deg, no attach warning. All pass |
| Landing (`bw_pie_config_landing.json`) | `53e004b` | `KillAll` at the first moment a server Burrower flies at speed with J0, J2 and J4 over intact tiles, so the landing is real; a corpse that lands at once (drop under 150 cm) skids and is judged against 0.35 x v x t. The corpses rested on the tile tops on server and client |
| Orbit (`bw_pie_config_orbit.json`) | `ea04681`, `ab580f7` | p player circle, r leaving it, q ship circle (`Aura.Airship.Spawn`, Board, Exit: parked with a pilot, driven at about 14 and 48 m/s in the Galleon scheme, a deck rider), s whole-bridge collapse of wooden and stone bridges (stone also from below) on server and client with no rebuild on the same edges after a forced planner batch |
| Orbit re-run (`bw_pie_config_orbit_player.json`) | `b100b60` | Player diagnostics and a keep-alive, steady-state windows for q, u circle pose on the server, v ship-borne spawns, t a team-match session in which a piloted ship is circled |

The last runs (on `67ba819`, from `b100b60`'s log): q and v passed in multiplayer and solo; t passed (circling the ship 1.8 s after the player took the helm in a running match); u passed its refresh and probe parts; the player circle held at 26.2 to 26.4 m, but p's ring coverage was a WARN (not judgeable); r passed in multiplayer and failed solo at the limit (0.47 against 0.50). The test players kept dying during the first orbit runs; logging showed every Health drop came from the Mech Sentinel swarm, not the Burrower, so the harness keeps them alive. The harness also found that reading a player character's level while its owner pilots the ship crashes (no PlayerState); the harness avoids it and the game code was left as it is.

## What the merge brought

The branch started at `21ba7cc` (PR #6), before PR #7 (`68dd9e7`), so redo3 was merged into it first (`dacbbda`), then PR #8 (`2c7d311`) added to redo3:

- `Source/Aura/{Public,Private}/Burrower/` (character, spawn subsystem, settings, anim instance) and the `ActivateTilesInWorldBox` section in `MyHexPlatform`. PR #7 also changed `MyHexPlatform.h` and `.cpp` (the sentinel obstacle `RefreshSentinelObstacle`), in other functions, and the two merged without conflicts.
- `AIModule` in `Aura.Build.cs`, `ControlRigPhysics` in `Aura.uproject`, and the `[/Script/Aura.BurrowerSettings]` and `DirectoriesToAlwaysCook` lines in `DefaultGame.ini`.
- The seven assets above, `SourceArt/Burrower/` and `Docs/Burrower/`.

With `bEnabled` true and `AllowedMaps` empty, every player on a listen server or standalone game now gets a Burrower 10 s after their first pawn, on any map whose GameMode is an `AMyGameMode` with `DA_MyEnemyCharacterClassInfo` set; `Aura.Burrower.SpawnNow` spawns one at once. Because the cut goes through `ActivateHex`, redo3's sentinel obstacle refresh in `ActivateHexLocal` also follows tiles the rotor cuts ([[MechSentinel Movement and Avoidance]]).

## The later merges

The branch was used twice more, each time restarted from the current redo3:

- **PR #14** "Burrower: ragdoll keeps its travel velocity, body follows the head's path, corpse lands on tiles" (`ff9d9b9`, 2026-11-22 18:11). Branch from `96ce1fe` (PR #11); redo3 with PRs #12 and #13 merged into it as `229e9dd` before the PR. It changed `BurrowerCharacter` and `BurrowerAnimInstance` (C++), `CR_Burrower`, `ABP_Burrower` and `BP_Burrower`, the editor scripts, the PIE harness and `lock.sh`, and `cpp_notes.md`.
- **PR #23** "Burrower circles players and ships; touching a bridge collapses it whole" (`efceb90`, 2026-11-29 11:49). Branch from `f25622e` (PR #21), so it already had the airship and match code of PRs #16, #19 and #20 (PR #22, the detailed airship, merged into redo3 while the branch was under review). It changed `BurrowerCharacter`, `BurrowerSpawnSubsystem` and `BurrowerSettings`, the bridge side (`MyHexBridge`, `MyHexBridgeSubsystem`, the new `MyHexGeometry.h`, and `UnregisterPathBridge` in `MyHexPlatform.cpp`), `bTargetShipBorneDuringMatch=True` in `DefaultGame.ini`, `cpp_notes.md`, `hex_api.md` sections 8 and 9, and the PIE harness. No `.uasset` changed.
- After each, Talal's local AuraRedo3 was backed up and updated with his uncommitted changes kept. For PR #23 the PC-side safety check would not change his tree on a card tap alone, so the thread backed up his 20 modified files to `_AuraRedo3_backup_20261129T035043Z` and prepared `update_auraredo3_efceb90.sh`, which Talal ran himself.
- **Not merged:** `059571e` (2026-11-29 11:51) on `claude/project-thread-0emzt1`, the airship branch. The airship thread's match harness (`as_74_pie_match.py` T5.2) now checks both settings of `bTargetShipBorneDuringMatch` (T5.2a on: the Burrower keeps the boarded player as its target; T5.2b off: the old rule), `as_70_matchlib.py` snapshots and restores the flag, and `SPEC_B.md` B5.5, B9.4 and the T5.2 row and `RESULTS_B.md` note the change. Not run in PIE yet ([[Redo3 Matches and Lobby]]).

## How it changed

- **2026-11-05**: the thread starts from [[horizon fish like burrower]]. The brief and five references are copied in, and the segmentation is drawn in three passes (7, 21 and 45 parts) with the legs and claws left out. Talal chose to go on to the modelling.
- **2026-11-06**: `Burrower.blend` with 45 fine meshes (about 1.24M triangles) and the medium and coarse collections, the USD for Houdini with 73 groups and the post-export attribute step, 24 final renders and the level sheets, and a backup of the build code.
- **2026-11-11 to 11-12**: rig v1: five joints, hard and soft weights, `Burrower_rig.fbx` and a test animation for Houdini's FBX Character Import, checked with three FBX readers, a round trip and a bend test. The thread hit its attachment limit while posting the rig files.
- **2026-11-21**: Talal's Unreal request and his decision that the character derives from `AMyEnemyChar`. Rig v2 adds `root`, `Rotor` and the eight pipe chains. Several agents in the cloud wrote the research notes (`gas_patterns.md`, `hex_api.md`, `control_rig_recipe.md`) and the C++ from `Docs/Burrower/BRIEF.md`; a code review found 10 issues (a yaw stall in the follow, spawning without the GameMode's class info, the stop distance measured from the head, the dedicated server crash, the rotor timing, a physics query that depended on Blueprint collision, the skip check for collapsed tiles, a recipe step that contradicted the code, a shadowed `PlayerState`), and 9 led to changes before the commit.
- **2026-11-21 16:45**, `7fa2585`: `SourceArt/Burrower/Burrower_UE.fbx` (45 skinned meshes, 71 bones, centimetres, root to J0_Head and Rotor, 8 pipe chains on J1) with `Burrower_rig_info.json`, as a plain git blob because the cloud session could not reach LFS.
- **2026-11-21 16:45**, `a414ca9`: `ABurrowerCharacter`, `UBurrowerSpawnSubsystem`, `UBurrowerSettings`, `UBurrowerAnimInstance`, `ActivateTilesInWorldBox` and `CouldWorldBoxTouchTiles` on `AMyHexPlatform`, `AIModule`, `ControlRigPhysics`, and the six docs in `Docs/Burrower/`. Not compiled yet when committed; none of the later PR #8 commits change any C++ (PRs #14 and #23 do).
- **2026-11-22 00:45**, `5d5f2bc`: on Talal's PC in the `_BurrowerWork` clone: `SK_Burrower`, `SKEL_Burrower`, `M_Burrower_Grey` and `PA_Burrower` imported and built, the settings in `DefaultGame.ini`, and the editor scripts for steps 2 to 8 with the inbox harness, the stub linter and the Control Rig API notes.
- **2026-11-22 01:02**, `a52a516`: `CR_Burrower`, `ABP_Burrower` and `BP_Burrower` (still with the mesh ragdoll fallback on), the float permutation fix in `bw_cr_helpers`, `bw_05b_use_pin_ui`, and `quit_and_release.sh`.
- **2026-11-22 01:26**, `9727f1d`: the PIE test passed. `BP_Burrower` switches `bUseMeshRagdollFallback` off so the Control Rig ragdoll takes the corpse on both machines; the gun and Control Rig ragdoll test variants; `quit_and_release.sh` matches Unreal processes by name and closes only the Burrower asset editors.
- **2026-11-22**, after `9727f1d`: the build report was published (2026-11-21 in UTC) and the branch was offered as a pull request.
- **2026-11-22 06:36**, `dacbbda`: Talal asked to pull and update redo3 locally too. The thread first merged the new redo3 (PR #7, the swarm's segment waves) into the Burrower branch in `_BurrowerWork`. There were no conflicts; the only shared files were `MyHexPlatform.h` and `.cpp`, with independent additions. The editor build was clean and the 9 PIE checks passed again.
- **2026-11-22 06:47**, `dbdf818`: `harness/inbox.sh` removes its request on timeout and `launch.sh` clears old requests, because a quit request queued while no editor ran had quit the next editor at startup.
- **2026-11-22 06:48**, `2c7d311`: PR #8 "Burrower: per-player chaser with Control Rig wave, rotor tile cutting and ragdoll" merged into redo3. The thread then backed up Talal's uncommitted changes, fast-forwarded his AuraRedo3 to redo3, pulled the LFS files and rebuilt the editor; `GE_GunShootDamage` and the staged `MyHexPlatform.h` comment were kept.
- **2026-11-22**: Talal's playtest: the ragdoll drops straight down instead of keeping its speed, the body is rigid when it turns up and down, and an `AttachTo` warning he suspected of the fall-through. The branch restarts from redo3 `96ce1fe`.
- **2026-11-22 15:42**, `bcaf45d`: death motion captured before `StopMovementImmediately` on every machine (`bInheritVelocityOnDeath`, `DeathVelocityScale`, `bInheritTurnOnDeath`), given to the mesh fallback's bodies and passed to the rig as `DeathVelocity` and `DeathAngularVelocity`; the path-follow trail and `FollowYawDeg1..4`, `FollowPitchDeg1..4` with the `Burrower|Path Follow` settings; wave defaults 10 and 3 to 12 and 5 degrees; `BeamSplineMeshComponent` Movable, which clears the attach warning. `cpp_notes.md` gets the death velocity and path-follow sections.
- **2026-11-22 16:38**, `310e4b6`: the review of `bcaf45d` found two client issues: a hovering corpse got its old braking velocity (`LastMovingVelocity` now expires after 0.5 s), and the client turn rate was a sawtooth (the time base stays on the last real rotation change). The mesh fallback now blocks WorldDynamic at death, because the hex tile ISMs are WorldDynamic: the real cause of the fall-through.
- **2026-11-22 16:38**, `efdf04b`: `bw_04` adds the follow angles to the wave, raises J2's wave pitch weight from 0.15 to 0.45, adds the once-per-life death kick, switches the rig's ragdoll world collision from Static to All with a 2.5 bounds expansion and turns the wire solver's position reset off for a travelling corpse; `bw_04b` checks them; `bw_05` and `bw_05b` expose all 19 variables as pins; the turns PIE variant (checks j to o); `notes_cr_death_velocity.md` and `notes_cr_world_collision.md` from the 5.8 source.
- **2026-11-22 17:15**, `f28ec3c`: in the `_BurrowerWork` clone, `CR_Burrower` rebuilt (293 nodes, `bw_04b` 234 of 234), `ABP_Burrower` with 19 pins, `BP_Burrower` re-saved with `bUseMeshRagdollFallback` false (46 of 46 checks).
- **2026-11-22 17:34**, `53e004b`: the landing PIE run kills at speed over intact tiles and judges a corpse that lands at once as a skid; `quit_and_release.sh` counts an exiting editor with an empty command line. Every turns and landing check passed; the corpses rest on the tile tops on server and client.
- **2026-11-22 17:35**, `229e9dd`: redo3 with PRs #12 and #13 merged into the Burrower branch.
- **2026-11-22 18:10**, `4c724ee`: `harness/lock.sh` with logged takes and owner-checked releases, after the coordinator saw release lines with no matching take.
- **2026-11-22 18:11**, `ff9d9b9`: PR #14 merged on Talal's "Merge and update local"; his AuraRedo3 was updated with his changes kept.
- **2026-11-25 and 2026-11-27** (in PR #20, merged 2026-11-28 20:09): the airship thread's part B made `IsLivingTarget` skip ship-borne players during a team match (SPEC_B B5.5) and gave the spawner `SetDifficultyOverride` and `SetSpawningPaused` ([[Redo3 Matches and Lobby]]).
- **2026-11-27**: Talal asks for the player circle, the wider ship circle and the whole-bridge collapse on touch, and picks "Level with the player" for the circle height. He also asks that threads run one at a time, so the work waits for its turn (2026-11-28 23:38). The branch restarts from redo3 `f25622e`.
- **2026-11-29 00:29**, `738e235`: the orbit in `UpdateFollow` (player and ship modes, `SteerToward`, `Burrower|Orbit` settings, `Aura.Burrower.DebugOrbit`) and the bridge touch (body capsules and the swept rotor box against WorldStatic, then `CollapseWholeFrom`); on the bridge side `CollapseWholeFrom`, `IsCollapsingOrCollapsed`, the replicated whole collapse and the planner's blocked edges ([[Redo3 Hex Bridges]]).
- **2026-11-29 00:29**, `ea04681`: the orbit PIE variant (checks p, r, q, s).
- **2026-11-29 04:36**, `a864479`: review fixes. The ship circle broke when the ship moved near `OrbitSpeed` (circle speed now solved from the ship speed), the head flew through the hull centre on a head-on chase (now toward the near tangent point, capture by time to contact), the server used a stale pose for bridge touches (up to 5.8 m off at J4 while circling: the bone refresh switch), and the stone bridge's rock had no collision (the geometric pass with `FindGeometricTouch`, `GetLiveBridges` and `MyHexGeometry.h`); `BridgeCheckLastMs`, `MaxMs` and `Count`; the known limits in the docs.
- **2026-11-29 04:36**, `ab580f7`: PIE review fixes 6 to 11 (forced planner batch for the no-rebuild check, drive windows, ring coverage, stone bridge from below, bridge-pass timing) and `notes_match_ship_orbit.md`, where a "circle ships in matches" switch would go.
- **2026-11-29 04:58**, `ace3456`: "stops circling (target lost)" and "(orbit turned off)" logged like the other exits.
- **2026-11-29 08:21**, `78598a7`: re-review fixes: the bone refresh switch only near a live bridge (no longer while circling), saving and restoring the mesh's own option and yielding to someone else's; while circling the bones refresh about 10 times a second instead; the hold distance capped at radius + 3 x margin while falling away from a ship; attached actors count as bridge pieces. Talal answered "Circle ships in matches too", which became `bTargetShipBorneDuringMatch` (default true, also in `DefaultGame.ini`).
- **2026-11-29 09:52**, `67ba819`: review 2: the circling refresh calls `RefreshBoneTransforms` a second time when the first only finished the mesh's pending anim task, with counters; the hull circle maths shared as `GetShipHullCircle` and `GetShipCaptureRadius`; ship-borne players' Burrowers spawn behind the ship, with the despawn distance measured from the ship circle.
- **2026-11-29 10:27**, `b100b60`: the orbit re-run harness (player diagnostics and keep-alive, steady q windows, u circle pose, v ship spawn, t match case) with its results; a `DespawnDistance` tooltip note.
- **2026-11-29 11:49**, `efceb90`: PR #23 merged on Talal's "Merge and update local".
- **2026-11-29 11:51**, `059571e` (**not merged**, airship branch): the airship match harness and SPEC_B and RESULTS_B follow the new default.

## Threads that worked on it

- [[Redo3 Threads#Model, rig and export the burrower creature|Model, rig and export the burrower creature]]: did all of it, from the segmentation and the Blender model and rigs to the C++, the editor session in the separate clone, the PIE tests, the build report and the merge into redo3 in PR #8; then PR #14 (death motion, path follow, landing on the tiles) and PR #23 (player and ship circles, whole-bridge collapse on touch, `bTargetShipBorneDuringMatch`) with their review rounds, and the local updates of Talal's AuraRedo3.
- [[Redo3 Threads#Set up Blender MCP and model airship|Set up Blender MCP and model airship]]: built the airship the Burrower circles and the team-match rule of PR #20 that kept ship-borne players out of reach; after PR #23 it updated its match harness and SPEC_B for the new default in `059571e`, which is not merged.
- [[Redo3 Threads#sentinel swarm waves|sentinel swarm waves]]: the Mech Sentinel thread that shared Unreal on Talal's PC through the `.ue_lock` protocol and went first.
- [[Redo3 Threads#Keep PC awake until tasks finish (1st)|Keep PC awake until tasks finish (1st)]]: blocked sleep on Talal's PC while the swarm and Burrower threads worked.

## Artifacts and files

- [[Redo3 Artifact - Burrower in Unreal - build report]]: the Unreal build of PR #8: every asset in `/Game/Assets/Enemies/Burrower/`, the PIE results with numbers, the deviations from the recipe and what was still open then. PRs #14 and #23 got no artifact of their own; their results are in `Docs/Burrower/cpp_notes.md` and `Docs/Burrower/scripts/pie/README.md`.
- [[Redo3 Files - Burrower]]: the model readme (parts, levels, USD attributes, export notes), with links to the sub-folders below.
- [[Redo3 Files - Burrower Brief and Segmentation]]: Talal's brief and five references, and the three segmentation sheets.
- [[Redo3 Files - Burrower Model and Renders]]: `Burrower.blend`, the 24 final renders, the level sheets and the work-in-progress renders.
- [[Redo3 Files - Burrower USD and Source Backups]]: `Burrower_houdini.usdc`, its readme, `taxonomy.json` and the two scripts, and the build code backups.
- [[Redo3 Files - Burrower Rig v1]]: the 5-joint rig FBX files, the rigged `.blend`, the readme, the checks and the weight renders.
- [[Redo3 Files - Burrower Rig v2 and UE Export]]: the v2 rig with the Rotor and pipe chains, `Burrower_UE.fbx`, `pipes.json` and the bend checks.

![[redo3_Burrower_overview.jpg]]
*The final model's overview sheet (`Burrower_overview.png`).*

![[redo3_segmentation_all_passes.jpg]]
*The three segmentation passes side by side: 7, 21 and 45 parts.*

![[redo3_v2_side_bent.jpg]]
*Rig v2 bend check, side view (`rig_v2/check/v2_side_bent.png`).*

## Where it lives

On redo3 since PR #8 (`2c7d311`), updated by PR #14 (`ff9d9b9`) and PR #23 (`efceb90`); read it with `git show origin/redo3:<path>`. The branch `claude/project-thread-78otz4` still exists and holds the same files.

| What | Path |
|---|---|
| Character (follow, orbit, rotor, bridge touch, death motion) | `Source/Aura/Public/Burrower/BurrowerCharacter.h`, `Source/Aura/Private/Burrower/BurrowerCharacter.cpp` (namespace `BurrowerCharacterPrivate`: the CVars, `OrbitCircleSpeed`, `IsShipOrbitTarget`, `FindOwningBridge`) |
| Spawner and settings | `Source/Aura/{Public,Private}/Burrower/BurrowerSpawnSubsystem.*` (namespace `BurrowerSpawnPrivate`: `FindShipSpawn`, `IsBeyondDespawnDistance`), `Source/Aura/Public/Burrower/BurrowerSettings.h` |
| Anim instance | `Source/Aura/{Public,Private}/Burrower/BurrowerAnimInstance.*` (`UpdatePathFollow`, the trail) |
| Tile cutting API | `Source/Aura/Public/Actors/MyHexPlatform.h` (`ActivateTilesInWorldBox`, `CouldWorldBoxTouchTiles`, `TilesLocalBounds`), `Source/Aura/Private/Actors/MyHexPlatform.cpp` (namespace `HexBoxTest`, `BuildTileInfos`) |
| Bridge side | `Source/Aura/Public/Actors/MyHexBridge.h` and `.cpp` (`CollapseWholeFrom`, `IsCollapsingOrCollapsed`, `GetLiveBridges`, `GetPiecesBounds`, `FindGeometricTouch`), `MyHexBridgeSubsystem.h` and `.cpp` (`NotifyBridgeCollapsing`, `RegisterBridgeActor`), `Source/Aura/Public/Actors/MyHexGeometry.h` |
| Ship lookup | `Source/Aura/Public/Airship/AirshipSubsystem.h` (`FindShipCarrying`, `IsShipBorne`), `UMyTeamLibrary::IsMatchActive` in `Source/Aura/Public/Match/` |
| Module and plugin | `Source/Aura/Aura.Build.cs` (`AIModule`), `Aura.uproject` (`ControlRigPhysics`) |
| Config | `Config/DefaultGame.ini` `[/Script/Aura.BurrowerSettings]` (`BurrowerClass`, `bTargetShipBorneDuringMatch=True`), `+DirectoriesToAlwaysCook=(Path="/Game/Assets/Enemies/Burrower")` |
| Assets | `/Game/Assets/Enemies/Burrower/` (`SK_Burrower`, `SKEL_Burrower`, `M_Burrower_Grey`, `PA_Burrower`, `CR_Burrower`, `ABP_Burrower`, `BP_Burrower`) |
| Source art | `SourceArt/Burrower/Burrower_UE.fbx`, `SourceArt/Burrower/Burrower_rig_info.json`, `SourceArt/Burrower/.gitattributes` |
| Docs | `Docs/Burrower/BRIEF.md`, `EDITOR_SESSION.md`, `cpp_notes.md` (death velocity, path follow, orbit, bridge touch, known limits), `control_rig_recipe.md`, `gas_patterns.md`, `hex_api.md` (sections 8 and 9: whole-bridge collapse and geometric touch) |
| Editor scripts and PIE test | `Docs/Burrower/scripts/` (`bw_*.py`, `harness/` with `lock.sh`, `pie/` with the turns, landing, orbit and orbit player configs, `tools/stub_lint.py`, `notes_cr_*.md`, `notes_match_ship_orbit.md`) |
| Airship harness follow-up (not merged) | `059571e` on `origin/claude/project-thread-0emzt1`: `Docs/Airship/scripts/ue/as_74_pie_match.py`, `as_70_matchlib.py`, `Docs/Airship/round2/SPEC_B.md`, `RESULTS_B.md` |
| Blender work | the project's shared folder `Burrower/` (`brief/`, `segmentation/`, `blender/`, `usd/`, `rig/`, `rig_v2/`, `renders/`, `source/`) |

## Open items

- The working copy `_BurrowerWork` and the backups `_AuraRedo3_backup_20261121T224938Z` and `_AuraRedo3_backup_20261129T035043Z` are still on Talal's PC; the thread said they can be deleted once he is happy.
- The build and quick play check of Talal's AuraRedo3 after the PR #23 update were not reported (the session hit its usage limit), and 16 files in his tree were still LFS pointer files to check.
- `059571e` (the airship match harness and SPEC_B for the new default) is not merged, and its T5.2a and T5.2b checks have not run in PIE.
- A ship faster than about 74 m/s drops the Burrower out of its circle, and a boosting ship faster than its 92 m/s chase cap gets away until it slows. In the final runs `r_orbit_leave` failed solo at the limit (0.47 against 0.50) and the ring coverage check `p` was a WARN (not judgeable).
- In a team match a Burrower circling a ship can stop the other team's shots at that hull; `ShipOrbitHeightOffset` is the knob, left at 0.
- Reading a player character's level while its owner pilots the ship crashes (no PlayerState). The harness found it and avoids it; the game code was not changed.
- Known bridge limits in `cpp_notes.md`: under packet loss a client can get the end tile before the whole-collapse multicast and run that bridge's collapse from the end instead of the touch point (cosmetic, the server's destroy still removes it); and a retained walkway start tile re-bridged from another side keeps leading out toward the old bridge ([[Redo3 Hex Bridges#Whole-bridge collapse on a Burrower touch]]).
- Armour plates may clip in steep climbs and dives with the J2 pitch weight at 0.45 (lower it or `PathFollowMaxPitchDeg`), and when it turns on the spot the body keeps its last curve.
- The FBX has no UVs and every slot uses `M_Burrower_Grey`; there is no final material.
- Nanite is off on the 1.23M-triangle `SK_Burrower`; `bw_02_nanite.py` would turn it on but was not run.
- Four DarkerNodes plugin materials, which the plugin rewrites at every editor start, were left uncommitted on purpose.
- `Burrower_UE.fbx` is a plain git blob, not in LFS.
- Rig limit: J2 cannot lift more than about 2 degrees before the vent housing hits the canister pack; a sixth joint was suggested.
- No Burrowers on a dedicated server: `AMyEnemyChar::BeginPlay` crashes there for every enemy without a widget. `cpp_notes.md` suggests a one-line guard in the base class.
- Damage already in flight can reach a corpse and pay XP again in `UMyAttributeSet::PostGameplayEffectExecute` (shared code, all enemies). The one-line fix in `cpp_notes.md` was left to the lead.
- The PIE test killed the Burrower with `KillAll`, which pays no XP, so a kill through damage (and the `DA_CharClassInfo` XP entry for Warrior) was not part of the checks.
- `CouldWorldBoxTouchTiles` is unused. Players pass through the body (the mesh ignores Pawn).
- When testing, `AMyCharPlayer::DebugDieAfterBeginPlaySeconds` defaults to 3 s in C++; if `BP_MyCharMech` does not set it to 0, players die every 3 s and the spawner keeps pausing.

## Related

- [[Redo3 Changes Index]], [[Redo3 Timeline]], [[Redo3 Branches and PRs]] (the Burrower branch), [[Redo3 Threads]], [[Redo3 Artifacts Index]].
- [[Redo3 Hex Pillars and Breaking]]: what happens to a tile the rotor cuts. [[Redo3 Hex Path and Ranking]]: the platform's own collapse chains and `bBridgesReady`. [[Redo3 Hex Minimap]]: another listener of a tile collapse.
- [[Redo3 Hex Bridges]]: the bridge side of the touch, `CollapseWholeFrom`, the piece test and the planner's blocked edges.
- [[Redo3 Airship Flight and Controls]] and [[Redo3 Airship Turrets and Crew]]: the ship it circles, its pilot, gunners and deck riders. [[Redo3 Airship Model and Rig]]: the hull whose bounds set the ship circle.
- [[Redo3 Matches and Lobby]]: the previous page; the team match, the swarm difficulty that drives the spawner, and the ship-borne rule `bTargetShipBorneDuringMatch` switches. [[Redo3 Ability System Setup]]: the next page, the Burrower's ability system next to the mech's, the airship's and the other actors'. [[Redo3 Engine Tools and Assets]]: the Blender MCP and other assets made outside Unreal.
- [[MechSentinel Index]]: the other enemy, which shared Unreal with this work. [[MechSentinel Movement and Avoidance]]: the platform obstacles a merge would update from rotor cuts.
- [[horizon fish like burrower]]: Talal's brief and reference images.
- [[ControlRig]]: Talal's Control Rig notes and debug commands.

[[Redo3 Matches and Lobby]] ← → [[Redo3 Ability System Setup]]
