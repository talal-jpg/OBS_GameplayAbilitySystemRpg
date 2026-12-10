↑ [[Redo3 Changes Index]]

# Timeline

AuraRedo3 · 273 commits since `fc9a077` · `fc9a077`..`9085161` · 2026-10-03 to 2026-11-29 · times in UTC+8 (the PC's clock)

Every commit made since the baseline commit `fc9a077` "before start using claude." (2026-10-03 15:46), oldest first, with the page that explains it. All of them except `059571e` are on `redo3`, with 46 merge commits between them; the last, `9085161`, merged the beam splash follow-up (PR #25) on 2026-11-29 15:55. How the branches and pull requests fit together is on [[Redo3 Branches and PRs]], and which thread did what is on [[Redo3 Threads]].

> [!note] The 2026-11-15 batch
> 31 commits are stamped 2026-11-15 14:18, and one more (`1e23b9d`, the glacier ice textures) 15:09. They hold work done on the PC between about 2026-10-18 and 2026-11-15 that had not been committed yet. The "Push local changes to GitHub" thread split it into one commit per topic on that day, so the commit time is when it was saved to git, not when the work happened. The topic pages give the real work dates from the threads.

## Mind map

```mermaid
mindmap
  root((Timeline since fc9a077))
    The run
      Baseline fc9a077, 3 Oct 15:46
      273 commits, 46 of them merges
      25 pull requests, PR 1 closed
      Last merge 9085161, 29 Nov 15:55
      059571e not merged
      Times in UTC+8
    Phases
      Start, 3 to 7 Oct
        Server side spell menu
        Growing hex path and bridges
      Swing, minimap and beam impacts, 8 to 13 Oct
        GA_GrappleSwing2
        Hex minimap
        Four branches merged into redo3
      Tile props and stone bridges, 16 to 22 Oct
        Rocks, ruins and ice cliffs
        PCG_Bridge2 stone bridge
        Collapsing bridges
      Menus and the PC batch, 30 Oct to 15 Nov
        MainMenu3, PR 2
        31 topic commits of local work
        Swarm, respawn and pillar GCs, PRs 3 to 5
      Swarm and Burrower, 16 to 22 Nov
        Swarm fixes and waves, PRs 6 and 7
        Burrower, PRs 8 and 14
        Sentinel updates, PRs 9 to 12
        Double jump, PR 13
      Airship, beam splash and matches, 23 to 29 Nov
        Drivable airship, PR 16
        Beam splash, PRs 18, 24 and 25
        Turrets, teams and lobby, PRs 19 and 20
        Detailed ship, PR 22
        Collapse behind the leader, PR 15
        Air jump on a swing, PR 17
        Sentinel lanes and XP, PR 21
        Burrower orbits, PR 23
    The 11-15 batch
      31 commits stamped 14:18
      Glacier textures at 15:09
      Work from about 18 Oct to 15 Nov
      Real work dates on the topic pages
    Work streams
      Hex world
      Mech
      Front end
      Enemies and tools
      Airship and matches
    Busiest days
      15 Nov, 61 commits
      22 Nov, 30 commits
      10 Oct, 28 commits
      29 Nov, 24 commits
    Busiest pages
      Mech Sentinel swarm, 32
      Grapple Swing and Burrower, 22 each
      Hex Bridges, 20
      Airship Flight and Controls, 19
      Beam and Gun FX, 17
```

## The whole run at a glance

```mermaid
timeline
    title AuraRedo3 after the baseline commit fc9a077
    section Start, 3 to 7 Oct
        3 Oct : Baseline fc9a077 : Spell menu made server authoritative : Growing hex path, PCG platform segments and bridge subsystem
        4 Oct : Beam charge FX and MainMenu2 graffiti UI
        7 Oct : Bridge pairing rewrite and ranking by path distance : One HexRadius scales path and bridges : Platforms activate up to the leader : GA_GrappleSwing v1
    section Swing, minimap and beam impacts, 8 to 13 Oct
        8 Oct : GA_GrappleSwing2 rewrite
        10 Oct : Swing docs and view direction search : Hex minimap : CR_Mech swing section : Beam hit impact frames : Graffiti main menu : Four branches merged into redo3
        11 Oct : Swing phase for animation : Beam impacts on the caster too
        12 Oct : Hex platform PCG graph reorganised
        13 Oct : Wooden PCG_Bridge
    section Tile props and stone bridges, 16 to 22 Oct
        16 Oct : Tile edge mask : Hex tile props v1 rocks and ruins
        17 Oct : Tile props 2 ice cliffs : Stone bridge PCG_Bridge2
        18 Oct : Bridge settings tuned : M_Pillar2 : Mech joint limits : Gun and beam FX updates : Tile props 3 ice shard crown
        20 Oct : Pillars face away from the centre
        22 Oct : Hard landing montage : Bridges collapse from the broken end
    section Menus and the PC batch, 30 Oct to 15 Nov
        30 Oct : MainMenu3 front end, PR 2
        15 Nov : 31 topic commits of local work : Mech Sentinel swarm, PR 3 : Respawn ahead of the lead, PR 4 : Bottom pillar Geometry Collection, PR 5
    section Swarm and Burrower, 16 to 22 Nov
        16 Nov : Swarm crash fix, gun damage and tentacles, PR 6
        21 Nov : Segment waves, self buffs and platform avoidance, PR 7 : Burrower mesh and character code
        22 Nov : Burrower imported, rigged and PIE tested : Burrower merged into redo3, PR 8 : Sentinel damage numbers, gun damage, XP, orbit and bullets, PRs 9 to 12 : Double jump and hover, PR 13 : Burrower death motion, PR 14
    section Airship, beam splash and matches, 23 to 29 Nov
        23 Nov : Collapse behind the leader, PR 15 : Drivable airship with Point and Fly, PR 16 : Air jump back on a grapple swing, PR 17
        25 Nov : Beam damages every enemy around the hit, PR 18
        28 Nov : Airship turrets, gunners and walkable deck, PR 19 : Teams, ship lives, lanes and in-level lobby, PR 20 : Sentinel lanes skip segments, per-wave XP, PR 21
        29 Nov : Detailed yellow and rust airship, PR 22 : Burrower circles players and ships, PR 23 : Beam splash arcs and zone, PRs 24 and 25
```

## Work streams over time

When each area was worked on, from the threads' activity dates (not the commit stamps).

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Hex world
    Path and ranking :2026-10-03, 2026-10-08
    Platform PCG and HexRadius :2026-10-04, 2026-10-15
    Bridges :2026-10-05, 2026-10-31
    Minimap :2026-10-09, 2026-10-11
    Tile props :2026-10-16, 2026-10-23
    Pillars, breaking and far breaks :2026-10-17, 2026-11-16
    Path paving :2026-10-25, 2026-10-31
    Edge mask and edge fog :2026-10-14, 2026-10-21
    Ink lines and ice look :2026-10-25, 2026-11-07
    Atmosphere optimisation :2026-10-30, 2026-11-02
    Glacier and snow materials :2026-10-31, 2026-11-06
    Collapse order and build order :2026-11-22, 2026-11-23
    section Mech
    Grapple swing :2026-10-07, 2026-10-19
    CR_Mech swing animation :2026-10-10, 2026-10-12
    Beam and gun FX :2026-10-04, 2026-11-02
    Character, death and landing :2026-10-10, 2026-10-23
    Respawn :2026-11-15, 2026-11-16
    Double jump and air jump :2026-11-22, 2026-11-24
    Beam splash :2026-11-24, 2026-11-30
    section Front end
    Spell menu fixes :2026-10-03, 2026-10-04
    MainMenu2 graffiti :2026-10-04, 2026-10-11
    MainMenu3 :2026-10-30, 2026-10-31
    section Enemies and tools
    Mech Sentinel swarm :2026-11-15, 2026-11-29
    Burrower :2026-11-05, 2026-11-30
    Profiling and Vulkan :2026-10-19, 2026-10-24
    VFX showreel :2026-11-29, 2026-11-30
    Push local work :2026-11-15, 2026-11-16
    section Airship and matches
    Airship in Blender :2026-10-30, 2026-11-01
    Rig, pawn and control schemes :2026-11-22, 2026-11-24
    Round 2 turrets, gunners and deck :2026-11-24, 2026-11-28
    Teams, lanes, ship lives and lobby :2026-11-25, 2026-11-29
    Round 3 detailed ship :2026-11-27, 2026-11-29
```

## Commits per page

| Page | Commits | First | Last |
|---|---|---|---|
| [[Redo3 Spell Menu Fixes]] | 4 | `aaaf14b` 2026-10-03 | `45f0aa8` 2026-10-03 |
| [[Redo3 Hex Path and Ranking]] | 6 | `17605e3` 2026-10-03 | `b95b254` 2026-10-07 |
| [[Redo3 Hex Platform PCG]] | 12 | `17605e3` 2026-10-03 | `231bf9f` 2026-11-22 |
| [[Redo3 Hex Bridges]] | 20 | `17605e3` 2026-10-03 | `a864479` 2026-11-29 |
| [[Redo3 Path Paving]] | 1 | `5ccdfef` 2026-11-15 | `5ccdfef` 2026-11-15 |
| [[Redo3 Hex Tile Props]] | 13 | `379dc3b` 2026-10-16 | `2398005` 2026-11-22 |
| [[Redo3 Hex Pillars and Breaking]] | 13 | `fa6ad2f` 2026-10-18 | `2398005` 2026-11-22 |
| [[Redo3 Hex Look and Atmosphere]] | 9 | `808d60c` 2026-10-16 | `32a308e` 2026-11-15 |
| [[Redo3 Hex Minimap]] | 3 | `a3513e0` 2026-10-10 | `0f9d516` 2026-10-10 |
| [[Redo3 Grapple Swing]] | 22 | `157aa06` 2026-10-07 | `1853bc6` 2026-11-25 |
| [[Redo3 Mech Swing Animation]] | 8 | `3a3b09f` 2026-10-10 | `808d60c` 2026-10-16 |
| [[Redo3 Double Jump and Hover]] | 4 | `a362a55` 2026-11-22 | `d935af6` 2026-11-23 |
| [[Redo3 Beam and Gun FX]] | 17 | `9c04634` 2026-10-04 | `58c99c0` 2026-11-24 |
| [[Redo3 Beam Splash]] | 13 | `d416ce8` 2026-11-24 | `7098715` 2026-11-29 |
| [[Redo3 Mech Character]] | 11 | `ab6e9c4` 2026-10-10 | `fedfc4e` 2026-11-23 |
| [[Redo3 Mech Sentinel Updates]] | 6 | `72e821e` 2026-11-22 | `6ddfaab` 2026-11-28 |
| [[Redo3 Menus and Settings]] | 13 | `9c04634` 2026-10-04 | `4ff6078` 2026-11-28 |
| [[Redo3 Airship Flight and Controls]] | 19 | `e4c98b7` 2026-11-23 | `58ff237` 2026-11-28 |
| [[Redo3 Airship Turrets and Crew]] | 10 | `d670ae1` 2026-11-25 | `1a1379e` 2026-11-28 |
| [[Redo3 Airship Model and Rig]] | 11 | `ec329ad` 2026-11-23 | `5ef99b3` 2026-11-29 |
| [[Redo3 Matches and Lobby]] | 10 | `1853bc6` 2026-11-25 | `059571e` 2026-11-29 |
| [[Redo3 Burrower]] | 22 | `7fa2585` 2026-11-21 | `059571e` 2026-11-29 |
| [[Redo3 Engine Tools and Assets]] | 9 | `b9a224f` 2026-10-10 | `cd6db8b` 2026-11-15 |
| [[MechSentinel Index]] | 32 | `8dce75b` 2026-11-15 | `99ab259` 2026-11-21 |

Some commits touch more than one area, so they count on more than one page.

## Commits by day

### 2026-10-03 (Sat)

The baseline `fc9a077` "before start using claude." was made at 15:46. The first Claude work fixed the spell menu and added the growing hex path the same evening.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 17:48 | `aaaf14b` | Make the server the source of truth for spell slot equipping | [[Redo3 Spell Menu Fixes]] |
| 17:49 | `76625c2` | Fix spell menu selection state around equipping | [[Redo3 Spell Menu Fixes]] |
| 17:50 | `a63041a` | Fix crashes from deleted Spell and Attribute menu controllers | [[Redo3 Spell Menu Fixes]] |
| 18:07 | `45f0aa8` | Validate spell point spending on the server | [[Redo3 Spell Menu Fixes]] |
| 20:34 | `17605e3` | Add growing hex path, PCG platform segments and bridge subsystem | [[Redo3 Hex Path and Ranking]], [[Redo3 Hex Bridges]], [[Redo3 Hex Platform PCG]] |

### 2026-10-04 (Sun)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 19:43 | `9c04634` | NS_beamChargeFx.uasset, NS_beam and MainMenu2 Graffiti UI. | [[Redo3 Beam and Gun FX]], [[Redo3 Menus and Settings]] |

### 2026-10-07 (Wed)

The big `e7a2588` commit carries several days of work from the first threads (bridge pairing, platform replication, ranking, damage numbers, muzzle smoke).

| Time | Commit | What changed | Page |
|---|---|---|---|
| 07:02 | `e7a2588` | Rewrite hex bridge pairing, replicate platforms reliably, rank players by path distance, add Niagara damage numbers and muzzle smoke | [[Redo3 Hex Path and Ranking]], [[Redo3 Hex Bridges]], [[Redo3 Beam and Gun FX]], [[Redo3 Menus and Settings]], [[Redo3 Hex Platform PCG]] |
| 07:19 | `a7bd059` | Scale hex path, PCG layout space and bridge lengths with one HexRadius | [[Redo3 Hex Path and Ranking]], [[Redo3 Hex Platform PCG]], [[Redo3 Hex Bridges]] |
| 07:24 | `5bec016` | Qualify bridge trace constants so the unity build finds one definition | [[Redo3 Hex Bridges]] |
| 07:50 | `55f9c66` | Wire the hex PCG graph to layout space and scale bridge trace offsets | [[Redo3 Hex Platform PCG]], [[Redo3 Hex Bridges]] |
| 21:38 | `157aa06` | Add GA_GrappleSwing, a predicted Spider-Man style grapple swing ability | [[Redo3 Grapple Swing]] |
| 21:38 | `cbd8c04` | Activate hex platforms up to the ranking leader's distance | [[Redo3 Hex Path and Ranking]] |
| 23:03 | `3c75a1c` | Collapse platforms faster the further behind the lead they are | [[Redo3 Hex Path and Ranking]] |
| 23:15 | `b95b254` | Far platforms activate with faster rate , till lead player platform all platforms activate, GA_GrappleSwing_v1 | [[Redo3 Hex Path and Ranking]], [[Redo3 Grapple Swing]], [[Redo3 Hex Platform PCG]] |

### 2026-10-08 (Thu)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 07:23 | `09decfd` | Add GA_GrappleSwing2, a rewritten grapple swing (v1 untouched) | [[Redo3 Grapple Swing]] |
| 07:36 | `0060049` | Fix GA_GrappleSwing2 compile errors on UE 5.8 | [[Redo3 Grapple Swing]], [[Redo3 Menus and Settings]] |
| 08:11 | `12423b1` | Add NetCore dependency for GA_GrappleSwing2's SerializePackedVector | [[Redo3 Grapple Swing]] |
| 08:23 | `3c35d35` | Add GA_GrappleSwing2 search diagnostics behind bDrawDebug | [[Redo3 Grapple Swing]] |
| 08:27 | `9d4ae99` | Fix GA_GrappleSwing2 review findings | [[Redo3 Grapple Swing]] |
| 08:27 | `0a09127` | Let GA_GrappleSwing2 hook WorldDynamic geometry | [[Redo3 Grapple Swing]] |

### 2026-10-09 (Fri)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 08:23 | `725b68c` | Only activate GA_GrappleSwing2 while falling | [[Redo3 Grapple Swing]] |

### 2026-10-10 (Sat)

Busiest day before the batch. The minimap, grapple swing, platform activation and swing animation branches were merged into redo3; the beam impact branch followed on 11 Oct.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 06:48 | `7d3c5b6` | Add GA_GrappleSwing2 documentation with mind map and flow diagrams | [[Redo3 Grapple Swing]] |
| 07:19 | `2dedc85` | Search for GA_GrappleSwing2 anchors along the view direction | [[Redo3 Grapple Swing]] |
| 08:00 | `a3513e0` | Add a hex platform minimap baked into one wrapping texture | [[Redo3 Hex Minimap]] |
| 10:39 | `079e1cc` | Turn GA_GrappleSwing2 momentum towards the view when shot against it | [[Redo3 Grapple Swing]] |
| 10:39 | `dfeab8d` | Search along the view only when looking against the motion | [[Redo3 Grapple Swing]] |
| 10:41 | `6235450` | Correct GA_GrappleSwing2 docs against the code | [[Redo3 Grapple Swing]] |
| 10:51 | `367eef8` | *Merge:* Merge claude/project-thread-13pepw into redo3 | [[Redo3 Branches and PRs]] |
| 10:51 | `bcf1566` | *Merge:* Merge claude/project-thread-9166ug into redo3 | [[Redo3 Branches and PRs]] |
| 10:51 | `dc10778` | *Merge:* Merge origin/claude/project-thread-8o9mos into redo3 | [[Redo3 Branches and PRs]] |
| 10:52 | `e038cc3` | Update GA_GrappleSwing2 docs for the look-direction attach | [[Redo3 Grapple Swing]] |
| 10:53 | `40bc15c` | *Merge:* Merge origin/claude/project-thread-9166ug into redo3 | [[Redo3 Branches and PRs]] |
| 11:28 | `ab6e9c4` | Only allow GA_Boost on the ground | [[Redo3 Mech Character]] |
| 11:28 | `73aa727` | Add GA_BPGrappleSwing2 and update ability, input and mech blueprints | [[Redo3 Grapple Swing]] |
| 11:28 | `b1f17f2` | Update the hex platform PCG graphs | [[Redo3 Hex Platform PCG]] |
| 11:28 | `8dd75d0` | Restyle the main menu with graffiti UI assets | [[Redo3 Menus and Settings]] |
| 11:28 | `b9a224f` | Update StartupMap | [[Redo3 Engine Tools and Assets]] |
| 12:16 | `0325be0` | Fix the minimap being placed off screen | [[Redo3 Hex Minimap]] |
| 12:46 | `0f9d516` | Place the minimap with one viewport slot | [[Redo3 Hex Minimap]] |
| 13:59 | `3a3b09f` | Add Event.Swing and set bIsSwinging in MyAnimInstance from it | [[Redo3 Mech Swing Animation]] |
| 14:36 | `146bc6e` | *Merge:* Merge origin/claude/project-thread-99vjzu into redo3 (Event.Swing, bIsSwinging) | [[Redo3 Branches and PRs]] |
| 14:43 | `22c482e` | Add CR_Mech swing section findings and preliminary design | [[Redo3 Mech Swing Animation]] |
| 15:27 | `9bfaf86` | Add beam hit impact (post process, FOV kick, camera shake) on the hit player's screen | [[Redo3 Beam and Gun FX]] |
| 15:29 | `39fd2f5` | Beam hit impact: drive an impact frames material by ImpactTime and Duration | [[Redo3 Beam and Gun FX]] |
| 15:49 | `ff14587` | Add swing section to CR_Mech and bind bIsSwinging in ABP_MyCharMech | [[Redo3 Mech Swing Animation]] |
| 15:52 | `cc0e80c` | Beam hit impact: review fixes for the impact frames | [[Redo3 Beam and Gun FX]] |
| 15:56 | `0fae26e` | Replace the CR_Mech swing notes with the reviewed design | [[Redo3 Mech Swing Animation]] |
| 16:05 | `eca7bb6` | Beam impact frames: caster post process + shake, and headless phase renders | [[Redo3 Beam and Gun FX]] |
| 17:29 | `3deb5fd` | Blend the CR_Mech swing in and out with SwingAlpha | [[Redo3 Mech Swing Animation]] |

### 2026-10-11 (Sun)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 07:59 | `2a8abed` | Add GetGrappleSwing2Phase: where the character is in the arc, -1 to 1 | [[Redo3 Grapple Swing]], [[Redo3 Mech Swing Animation]] |
| 08:08 | `173a497` | *Merge:* Merge origin/claude/project-thread-99vjzu into redo3 (GetGrappleSwing2Phase) | [[Redo3 Branches and PRs]] |
| 08:52 | `c3cb456` | Rescale GetGrappleSwing2Phase: -1 where the rope caught, +1 where the auto release lets go | [[Redo3 Grapple Swing]], [[Redo3 Mech Swing Animation]] |
| 08:52 | `8142c94` | *Merge:* Merge origin/claude/project-thread-99vjzu into redo3 (rescaled GetGrappleSwing2Phase) | [[Redo3 Branches and PRs]] |
| 14:00 | `ece19a8` | Beam impacts: caster gets an FOV kick too, hit impact callable from any machine | [[Redo3 Beam and Gun FX]] |
| 14:00 | `8b23a51` | *Merge:* Merge claude/project-thread-8c5juy into redo3 (beam cast and hit impacts) | [[Redo3 Branches and PRs]] |
| 14:11 | `7b77a84` | Beam impacts: looser client gate for impacts the server sent | [[Redo3 Beam and Gun FX]] |
| 14:11 | `720c0e4` | *Merge:* Merge claude/project-thread-8c5juy into redo3 (beam impact client gate) | [[Redo3 Branches and PRs]] |

### 2026-10-12 (Mon)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 09:15 | `620b1fe` | Reorganize hex platform PCG graph: sections left to right, named reroutes, straight wires | [[Redo3 Hex Platform PCG]] |

### 2026-10-13 (Tue)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 10:52 | `4c227a0` | PCG_Bridge: wooden bridge with end towers, knee braces and torches | [[Redo3 Hex Bridges]] |

### 2026-10-16 (Fri)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 07:29 | `808d60c` | swing phase anim , Hex tile edge mask , beam by claude | [[Redo3 Mech Swing Animation]], [[Redo3 Hex Look and Atmosphere]], [[Redo3 Beam and Gun FX]] |
| 07:37 | `379dc3b` | Hex platform tile props: PCG scatter of rocks/ruins, break into Geometry Collections on tile collapse | [[Redo3 Hex Tile Props]] |
| 08:22 | `ab708f7` | Hex tile props: prop meshes, fractured GCs, PCG_HexTileProps graph wired into BP_MyHexPlatform | [[Redo3 Hex Tile Props]] |
| 08:30 | `ca33354` | Hex tile props: consistent prop names and a laid-out PCG_HexTileProps | [[Redo3 Hex Tile Props]] |
| 08:56 | `7f31267` | Hex tile props: natural rock layout with AncientTechCity rocks | [[Redo3 Hex Tile Props]] |
| 09:10 | `e71e986` | *Merge:* Merge claude/project-thread-pca24g into redo3 (hex tile rocks and ruins) | [[Redo3 Branches and PRs]] |

### 2026-10-17 (Sat)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 11:05 | `6e7c02a` | Hex tile props 2: ice cliffs and frozen rock formations replace the rock layer | [[Redo3 Hex Tile Props]] |
| 11:56 | `6444429` | Hex tile props 2: L_Showcase gate cliff replicas and bridge-to-centre walkways | [[Redo3 Hex Tile Props]] |
| 14:59 | `7a6f01e` | Hex tile props 2: deterministic frozen bridge paths, visible prop GCs, kitbash levels | [[Redo3 Hex Tile Props]], [[Redo3 Hex Bridges]] |
| 17:47 | `669297e` | PCG_Bridge2: stone bridge from the L_Showcase hall span | [[Redo3 Hex Bridges]] |
| 18:33 | `de9336e` | Hex bridges: stone bridges on the lower chain, fixed dip on the upper chain | [[Redo3 Hex Bridges]] |
| 18:54 | `86539d1` | PCG_SplineIHexPlatformsFromSpline: World_Bridges selects every MyHexBridge | [[Redo3 Hex Platform PCG]], [[Redo3 Hex Bridges]] |
| 19:46 | `2b8f15a` | PCG_Bridge2: edge stones set into the deck instead of floating beside it | [[Redo3 Hex Bridges]] |
| 19:54 | `ccb8ddf` | PCG_Bridge2: landings sunk into the tile and kept on it | [[Redo3 Hex Bridges]] |
| 20:03 | `19f78da` | Stone bridge landing: narrow it so it never hangs off the end tile | [[Redo3 Hex Bridges]] |

### 2026-10-18 (Sun)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 11:59 | `c0adc6e` | Hex bridge settings: tune build delay, slope, bridge caps and cross-chain bridges | [[Redo3 Hex Bridges]] |
| 11:59 | `677acf1` | Hex tile props 2: rebuild ice mountain 01 and update PCG_HexTileProps2 | [[Redo3 Hex Tile Props]] |
| 11:59 | `fa6ad2f` | Hex pillar: update M_Pillar1 and the pillar meshes, add M_Pillar2 | [[Redo3 Hex Pillars and Breaking]] |
| 11:59 | `0fb796e` | Mech physics asset: joint limits for legs, arms and spine | [[Redo3 Mech Character]] |
| 11:59 | `2ffcb38` | Gun shot FX: update NS_GunShoot and the GunShootHit impact effect | [[Redo3 Beam and Gun FX]] |
| 11:59 | `3f71d59` | Beam FX: update NS_Claude_Beam and NS_ElectricBeamMy | [[Redo3 Beam and Gun FX]] |
| 11:59 | `8743374` | GA_GrappleSwing2: search for anchors along the facing direction instead of velocity | [[Redo3 Grapple Swing]] |
| 11:59 | `7a178e9` | Update StartupMap; show the environment in the asset preview scene | [[Redo3 Engine Tools and Assets]] |
| 12:02 | `cedd511` | Ignore the AncientTechCity and FrozenNorseEnvironment marketplace packs | [[Redo3 Engine Tools and Assets]] |
| 17:29 | `79bed11` | Hex tile props 3: ice shard crown on the platform rim | [[Redo3 Hex Tile Props]] |
| 18:34 | `f415ce4` | PCG_HexTileProps3: remove stale comment boxes, update the description | [[Redo3 Hex Tile Props]] |

### 2026-10-20 (Tue)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 07:42 | `6a10353` | Hex platform: turn each pillar so +X faces away from the centre | [[Redo3 Hex Pillars and Breaking]] |

### 2026-10-22 (Thu)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 12:55 | `afc2918` | MyCharPlayer: play the fall-to-roll montage on a hard landing after flying | [[Redo3 Mech Character]] |
| 15:55 | `8d98fd7` | Hex bridges collapse from the end whose tile broke; 3x wide stone bridges | [[Redo3 Hex Bridges]] |

### 2026-10-30 (Fri)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 11:28 | `c4b51bd` | Add MainMenu3: Far Far West style front end, options and pause menu | [[Redo3 Menus and Settings]] |
| 15:16 | `14ed4e1` | Fix review findings in MainMenu3, the pause menu, options and sessions | [[Redo3 Menus and Settings]] |
| 18:07 | `f2ddd92` | Fix the clang build of MainMenu3 and add the menu style guide | [[Redo3 Menus and Settings]] |
| 18:13 | `477dba4` | Use GetActiveKeyProfile in SettingsMenu3, GetCurrentKeyProfile is deprecated | [[Redo3 Menus and Settings]] |

### 2026-11-15 (Sun)

The 31 commits at 14:18 and `1e23b9d` at 15:09 are the batch from the "Push local changes to GitHub" thread. The Mech Sentinel, respawn and bottom pillar commits came from their own branches and pull requests the same day.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 10:23 | `a22e41b` | *Merge:* Merge claude/project-thread-hlg7ft (PR #2): MainMenu3 front end, options and pause menu | [[Redo3 Branches and PRs]] |
| 10:23 | `8874616` | *Merge:* Merge claude/project-thread-pca24g: hex tile props 3, ice shard crown on the platform rim | [[Redo3 Branches and PRs]] |
| 10:23 | `69cdf95` | *Merge:* Merge claude/project-thread-er95f6: turn each hex pillar so +X faces away from the centre | [[Redo3 Branches and PRs]] |
| 14:14 | `8dce75b` | Mech Sentinel swarm: Mass entities with GAS combat, replication and wave spawner (WIP, review fixes pending) | [[MechSentinel Index]] |
| 14:18 | `9dd0d5d` | MyCharBase: skip null startup abilities, set bIsDead on all machines | [[Redo3 Mech Character]] |
| 14:18 | `e5d0fec` | Vulkan: work around the swapchain crash and VRAM eviction slowdown | [[Redo3 Engine Tools and Assets]] |
| 14:18 | `9b3df08` | Edge fog: per-chain RVTs from M_Pillar1, RVT volumes follow the mech | [[Redo3 Hex Look and Atmosphere]] |
| 14:18 | `e3d8c35` | MyCharPlayer: start the hard landing montage at its roll section | [[Redo3 Mech Character]] |
| 14:18 | `ce1125d` | Add editor console commands for scripted material edits | [[Redo3 Engine Tools and Assets]] |
| 14:18 | `450006c` | Beam FX v8: textures erode the beam away; charge and release cues | [[Redo3 Beam and Gun FX]] |
| 14:18 | `f84c282` | Respawn FX v10: rebuilt against the reference with own materials | [[Redo3 Mech Character]] |
| 14:18 | `57d2288` | Gun shot cues: muzzle socket and hit offset for NDC_GunShootHit | [[Redo3 Beam and Gun FX]] |
| 14:18 | `9d6fb14` | Mech jetpack: Houdini thruster mesh in place of NS_ThursterFlash | [[Redo3 Mech Character]] |
| 14:18 | `2c1d78b` | Mech death: disintegrate FX, ragdoll, no move or look while dead | [[Redo3 Mech Character]] |
| 14:18 | `02703a2` | Add the AirExplo_ftc explosion mesh from Houdini with M_AirExplo | [[Redo3 Engine Tools and Assets]] |
| 14:18 | `3d05747` | Hex optimisation: thinner bridge debris, lighter GCs, prop LODs | [[Redo3 Hex Bridges]], [[Redo3 Hex Tile Props]], [[Redo3 Hex Pillars and Breaking]] |
| 14:18 | `613707b` | Add UMyHexPillarBreakSubsystem and height-matched top pillar GCs | [[Redo3 Hex Pillars and Breaking]] |
| 14:18 | `b5ff0ef` | Hex platforms: bottom chain, atmosphere variants, GC and far breaks | [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Look and Atmosphere]], [[Redo3 Hex Platform PCG]] |
| 14:18 | `5ccdfef` | Pave hex bridge paths with stone slabs and a centre plaza | [[Redo3 Path Paving]] |
| 14:18 | `cf4ec00` | Ice look V2.1: in-material ink outlines, iteration MIs, blue mist | [[Redo3 Hex Look and Atmosphere]] |
| 14:18 | `bf8dbba` | Add M_HexIce pillar materials, built but kept unassigned | [[Redo3 Hex Look and Atmosphere]] |
| 14:18 | `ac1b069` | Fog fade: bottom pillars and stone bridges fade into the void | [[Redo3 Hex Look and Atmosphere]] |
| 14:18 | `5d2fd5b` | MainMenu3 hook-up: IA_Pause, rebindable keys, sound classes | [[Redo3 Menus and Settings]] |
| 14:18 | `d11e55a` | MainMenu3 widgets: main, pause and settings menus with OFL fonts | [[Redo3 Menus and Settings]] |
| 14:18 | `d334e10` | GA_BPGrappleSwing2: set grapple range and aim assist cone | [[Redo3 Grapple Swing]] |
| 14:18 | `0cc1993` | Stone bridges: back to v1 width with their own GCs and end torches | [[Redo3 Hex Bridges]] |
| 14:18 | `b895169` | Add SM_Airship, a stylized comic-ink airship modelled in Blender | [[Redo3 Engine Tools and Assets]] |
| 14:18 | `08a123a` | Lower-chain clouds as one cloud bank per platform; torches lose fire | [[Redo3 Hex Look and Atmosphere]], [[Redo3 Hex Bridges]] |
| 14:18 | `ff2437c` | Hex path PCG: floating small top platforms, bottom chain class | [[Redo3 Hex Platform PCG]] |
| 14:18 | `82f5399` | Enable Nanite and turn off dynamic GI in the renderer settings | [[Redo3 Engine Tools and Assets]] |
| 14:18 | `fa0ee5e` | Hex pillars: rock pillar bottoms, glacier ice and edge snow drifts | [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Look and Atmosphere]] |
| 14:18 | `7b295de` | BP_MyHexPlatform: rock pillar bottoms, pillar and slab GCs, clouds | [[Redo3 Hex Pillars and Breaking]] |
| 14:18 | `5d3673b` | Resave GE_BoostCost and GE_HoverCost | [[Redo3 Mech Character]] |
| 14:18 | `cd6db8b` | Enable PCGNiagaraInterop; hide the asset preview environment again | [[Redo3 Engine Tools and Assets]], [[Redo3 Hex Platform PCG]] |
| 14:18 | `32a308e` | Update StartupMap: ice look lighting, fog floor, fog fade sync | [[Redo3 Hex Look and Atmosphere]] |
| 14:20 | `3ffe8f1` | Mech Sentinel swarm: review fixes | [[MechSentinel Index]] |
| 14:24 | `005aca9` | Hex platforms: bottom pillars break into a Geometry Collection | [[Redo3 Hex Pillars and Breaking]] |
| 14:27 | `d1b8b03` | Mech Sentinel source art: low-poly head, tentacle, claw tip and far LOD | [[MechSentinel Index]] |
| 14:30 | `3e4c700` | Bottom pillar Geometry Collection: GC_HexRockPillar_H100 + GC material | [[Redo3 Hex Pillars and Breaking]] |
| 14:38 | `df65128` | Mech Sentinel: Niagara ribbon tentacles that follow the head | [[MechSentinel Index]] |
| 14:51 | `b3b02ac` | Respawn dead players ahead of the lead after a fixed delay | [[Redo3 Mech Character]] |
| 14:53 | `5e11888` | AMyGameMode: move the sentinel swarm rules away from the end of the class | [[MechSentinel Index]] |
| 15:05 | `37fe470` | Hex platforms: ActivateHexLocal comment covers the bottom pillar Geometry Collection | [[Redo3 Hex Pillars and Breaking]] |
| 15:09 | `1e23b9d` | Add the T_GlacierIce textures for the rock pillar glacier sides | [[Redo3 Hex Pillars and Breaking]] |
| 15:38 | `7005c06` | Mech Sentinel: second review fixes | [[MechSentinel Index]] |
| 16:05 | `cba7cc4` | Mech Sentinel tentacles: fold in the editor build of NS_MechSentinelTentacles | [[MechSentinel Index]] |
| 16:33 | `38622c2` | Mech Sentinel GAS bridge: store GAS-applied extras, keep application order, no re-rolls | [[MechSentinel Index]] |
| 18:12 | `9f55fa9` | *Merge:* Merge redo3 into the respawn branch | [[Redo3 Branches and PRs]] |
| 19:31 | `3f4e20d` | Mech Sentinel: body and eye materials, spawning walkthrough | [[MechSentinel Index]] |
| 19:32 | `62a3ac2` | *Merge:* Merge redo3 into the Mech Sentinel PR | [[Redo3 Branches and PRs]] |
| 19:34 | `d1a2971` | Mech Sentinel: imported meshes, tentacle material and NS_MechSentinelTentacles | [[MechSentinel Index]] |
| 19:37 | `dc0567d` | *Merge:* Merge PR #3: Mech Sentinel swarm (Mass entities, GAS combat, replication, waves, Niagara tentacles) | [[Redo3 Branches and PRs]] |
| 19:45 | `098c3ca` | *Merge:* Merge pull request #4 from talal-jpg/claude/project-thread-dq7p8s | [[Redo3 Branches and PRs]] |
| 19:45 | `25efc1e` | *Merge:* Merge pull request #5 from talal-jpg/claude/project-thread-2426yz | [[Redo3 Branches and PRs]] |
| 20:16 | `6e61d84` | Mech Sentinel: demo map, entity config, swarm rules and gameplay effects | [[MechSentinel Index]] |
| 20:29 | `df1b5a2` | Mech Sentinel: GE_SentinelAttack as the default sentinel attack effect | [[MechSentinel Index]] |
| 21:30 | `6d1bd6b` | Mech Sentinel: fix the listen server crash and the Mass timing asserts | [[MechSentinel Index]] |
| 21:30 | `8e6923d` | Mech Sentinel: tentacles flow behind the head and catch up | [[MechSentinel Index]] |
| 21:30 | `def3eac` | Mech Sentinel: built-in damage effects; GA_GunShoot damages sentinels | [[MechSentinel Index]] |
| 21:30 | `5ccc654` | Mech Sentinel README: crash fix, timing rule, gun damage, built-in effects, tentacle model | [[MechSentinel Index]] |
| 22:20 | `1d1a2a7` | Mech Sentinel: review fixes for gun hits, spawner timing and tentacles | [[MechSentinel Index]] |

### 2026-11-16 (Mon)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 02:42 | `56d888f` | Mech Sentinel: final review fixes for gun walls, kill timing and DespawnAll | [[MechSentinel Index]] |
| 03:36 | `e0b895e` | Mech Sentinel: gun walls traced from the shooter, characters are not walls | [[MechSentinel Index]] |
| 04:09 | `c5a64fa` | Mech Sentinel: exact gun docs on characters; spawner re-arms on re-show | [[MechSentinel Index]] |
| 07:38 | `21ba7cc` | *Merge:* Merge pull request #6 from talal-jpg/claude/project-thread-mwyd6w | [[Redo3 Branches and PRs]] |

### 2026-11-21 (Sat)

PR #7 merged the swarm's segment waves at 20:32. The two Burrower commits were made in the cloud on the Burrower branch `claude/project-thread-78otz4`.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 14:50 | `e86e5e3` | Mech Sentinel: sentinel hits add the attacker's AttackDamage | [[MechSentinel Index]] |
| 14:50 | `235d551` | Mech Sentinel: a wave per path segment at its corners, wave curves | [[MechSentinel Index]] |
| 15:07 | `bd8369c` | Mech Sentinel: obstacle registry (first version) | [[MechSentinel Index]] |
| 15:47 | `658834c` | Mech Sentinel: sentinels buff themselves (armor, speed, damage) | [[MechSentinel Index]] |
| 15:47 | `5dce00d` | Mech Sentinel: live sentinels steer around platforms in 3D | [[MechSentinel Index]] |
| 15:47 | `a3467f9` | Mech Sentinel: editor script that sets the swarm up in StartupMap | [[MechSentinel Index]] |
| 15:48 | `06fedf9` | Mech Sentinel: processor order comment names the obstacle avoidance | [[MechSentinel Index]] |
| 15:53 | `419c8ee` | Mech Sentinel docs: damage link, segment waves, curves, self-buffs, obstacles, StartupMap | [[MechSentinel Index]] |
| 16:33 | `5e35ce4` | Mech Sentinel: review fixes (buff queue cap, platform radius, script save order) | [[MechSentinel Index]] |
| 16:45 | `7fa2585` | Burrower: UE skeletal mesh FBX with root, Rotor and pipe bone chains | [[Redo3 Burrower]] |
| 16:45 | `a414ca9` | Burrower: character, per-player spawner, rotor tile cutting, anim instance, editor docs | [[Redo3 Burrower]] |
| 20:04 | `c24350b` | Mech Sentinel: StartupMap swarm setup and buff colours in the body and eye materials | [[MechSentinel Index]] |
| 20:24 | `bdb89a0` | Mech Sentinel docs: StartupMap has one path lane | [[MechSentinel Index]] |
| 20:31 | `99ab259` | StartupMap: one path lane | [[MechSentinel Index]] |
| 20:32 | `68dd9e7` | *Merge:* Merge pull request #7 from talal-jpg/claude/project-thread-mwyd6w | [[Redo3 Branches and PRs]] |

### 2026-11-22 (Sun)

The Burrower was imported, rigged and tested on Talal's PC in a separate copy of the project, then redo3 (with PR #7) was merged into its branch and PR #8 merged it into redo3 at 06:48. PRs #9 to #12 (Mech Sentinel damage numbers, gun damage, XP and the orbit with bullets) merged between 07:51 and 16:20, the double jump (PR #13) at 16:53 and the Burrower death motion (PR #14) at 18:11. The airship commits are stamped 2026-11-23 01:26 because they were pushed together.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 00:45 | `5d5f2bc` | Burrower: import SK_Burrower, PA_Burrower, settings, editor scripts | [[Redo3 Burrower]] |
| 01:02 | `a52a516` | Burrower: CR_Burrower, ABP_Burrower, BP_Burrower | [[Redo3 Burrower]] |
| 01:26 | `9727f1d` | Burrower: PIE tested; Control Rig ragdoll on (fallback off) | [[Redo3 Burrower]] |
| 06:36 | `dacbbda` | *Merge:* Merge redo3 (PR #7) into the Burrower branch | [[Redo3 Branches and PRs]] |
| 06:47 | `dbdf818` | Burrower harness: never leave stale inbox requests behind | [[Redo3 Burrower]] |
| 06:48 | `2c7d311` | *Merge:* Merge pull request #8 from talal-jpg/claude/project-thread-78otz4 | [[Redo3 Branches and PRs]] |
| 07:30 | `72e821e` | Mech Sentinel damage numbers through the Niagara damage-number data channel | [[Redo3 Mech Sentinel Updates]] |
| 07:51 | `22f9a62` | *Merge:* Merge pull request #9 from talal-jpg/claude/project-thread-8slvix | [[Redo3 Branches and PRs]] |
| 08:18 | `9cbedcf` | GA_GunShoot: sentinel hits take their damage from DamageEffectClass | [[Redo3 Mech Sentinel Updates]], [[Redo3 Beam and Gun FX]] |
| 08:19 | `9d5367a` | *Merge:* Merge pull request #10 from talal-jpg/claude/project-thread-8slvix | [[Redo3 Branches and PRs]] |
| 08:27 | `acc9404` | Mech Sentinels grant XP to the player who kills them | [[Redo3 Mech Sentinel Updates]] |
| 08:29 | `96ce1fe` | *Merge:* Merge pull request #11 from talal-jpg/claude/project-thread-8slvix | [[Redo3 Branches and PRs]] |
| 08:42 | `80bc769` | Mech Sentinels orbit their player at range and fire bullets (WIP) | [[Redo3 Mech Sentinel Updates]] |
| 11:05 | `75039ee` | Sentinel bullets: review fixes (visible tracers, fair hits, linear orbit speed) | [[Redo3 Mech Sentinel Updates]] |
| 15:42 | `bcaf45d` | Burrower: death keeps its travel velocity; body follows the head's path | [[Redo3 Burrower]] |
| 15:51 | `f98d37d` | Hex collapse: start behind the lead's platform, same duration for every size, nearest props first | [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Tile Props]] |
| 15:58 | `a362a55` | GA_JumpHover: double jump with an air jump toward the input, hover on the third press | [[Redo3 Double Jump and Hover]] |
| 16:12 | `4358489` | Air jump in replays: restore bWasJumping as it was before the move | [[Redo3 Double Jump and Hover]] |
| 16:20 | `4c3b9ef` | *Merge:* Merge pull request #12 from talal-jpg/claude/project-thread-8slvix | [[Redo3 Branches and PRs]] |
| 16:29 | `2398005` | Hex collapse review fixes: last chain at the end, one-tile platforms, start platform, props slots | [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Tile Props]] |
| 16:38 | `310e4b6` | Burrower: client death-motion fixes; mesh ragdoll blocks the hex tiles | [[Redo3 Burrower]] |
| 16:38 | `efdf04b` | Burrower scripts: path follow + death kick in CR_Burrower, 19 ABP pins, PIE checks | [[Redo3 Burrower]] |
| 16:51 | `3879095` | Merge redo3 (PR #12) into claude/project-thread-6ykoxm | [[Redo3 Double Jump and Hover]] |
| 16:53 | `3e0a7ac` | *Merge:* Merge pull request #13 from talal-jpg/claude/project-thread-6ykoxm | [[Redo3 Branches and PRs]] |
| 17:15 | `f28ec3c` | Burrower assets: CR_Burrower path follow + death kick, ABP 19 pins, BP rebuilt | [[Redo3 Burrower]] |
| 17:34 | `53e004b` | Burrower PIE: landing run (kill at speed over intact tiles), ground-aware carry | [[Redo3 Burrower]] |
| 17:35 | `229e9dd` | Merge redo3 (PRs #12, #13) into the Burrower branch | [[Redo3 Burrower]] |
| 18:10 | `4c724ee` | Burrower harness: lock.sh (logged take/release, owner-checked release) | [[Redo3 Burrower]] |
| 18:11 | `ff9d9b9` | *Merge:* Merge pull request #14 from talal-jpg/claude/project-thread-78otz4 | [[Redo3 Branches and PRs]] |
| 19:20 | `231bf9f` | Hex path PCG: one top-platform spawn, nearest platforms spawn first | [[Redo3 Hex Platform PCG]] |

### 2026-11-23 (Mon)

PR #15 (collapse behind the leader) merged at 07:06, PR #16 (the drivable airship) at 12:35 and PR #17 (air jump on a grapple swing) at 14:14.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 01:26 | `ec329ad` | Airship: design research and the SK_Airship rig contract | [[Redo3 Airship Model and Rig]] |
| 01:26 | `ae99560` | Airship: SK_Airship rig source (FBX, prop atlas, Blender scripts) | [[Redo3 Airship Model and Rig]] |
| 01:26 | `e4c98b7` | Airship: drivable, possessable airship pawn (C++) | [[Redo3 Airship Flight and Controls]] |
| 01:26 | `fedfc4e` | Guards for a player piloting a pawn that is not their character | [[Redo3 Airship Flight and Controls]], [[Redo3 Mech Character]] |
| 01:26 | `90e164b` | Airship: Unreal assets, settings and L_AirshipTest | [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Model and Rig]] |
| 01:26 | `8f01bca` | Airship: editor scripts, PIE harness, test reports and notes | [[Redo3 Airship Flight and Controls]] |
| 07:06 | `7e9b39b` | *Merge:* Merge pull request #15 from talal-jpg/claude/project-thread-8j5n1r | [[Redo3 Branches and PRs]] |
| 10:35 | `12fd70d` | Airship controls: three new control schemes, Point & Fly is the default | [[Redo3 Airship Flight and Controls]] |
| 10:35 | `d91215e` | Airship controls: offline flight bench for the control schemes | [[Redo3 Airship Flight and Controls]] |
| 10:35 | `cbd8e76` | Airship controls: PIE harness for the control schemes | [[Redo3 Airship Flight and Controls]] |
| 10:35 | `421646d` | Airship controls: how to fly, results, judging and PIE reports | [[Redo3 Airship Flight and Controls]] |
| 12:24 | `e3adeba` | Airship Point & Fly: Fire held arms the gun lock, a hit keeps the parked free look | [[Redo3 Airship Flight and Controls]] |
| 12:24 | `e1dbf4a` | Airship PIE harness: as_43 without v1 wind sway, as_45 sets the scheme on both ships | [[Redo3 Airship Flight and Controls]] |
| 12:24 | `637edda` | Airship docs: follow-up after the final review (F-A to F-E) | [[Redo3 Airship Flight and Controls]] |
| 12:35 | `615ab3a` | *Merge:* Merge pull request #16 from talal-jpg/claude/project-thread-0emzt1 | [[Redo3 Branches and PRs]] |
| 14:06 | `d935af6` | Air jump: comes back on a grapple swing, plays the AirJump montage | [[Redo3 Double Jump and Hover]], [[Redo3 Grapple Swing]] |
| 14:14 | `53198d0` | *Merge:* Merge pull request #17 from talal-jpg/claude/project-thread-6ykoxm | [[Redo3 Branches and PRs]] |

### 2026-11-24 (Tue)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 20:12 | `d416ce8` | Beam: damage the hit enemy and every enemy around it, sentinels included | [[Redo3 Beam Splash]], [[Redo3 Beam and Gun FX]] |
| 20:56 | `c952bb1` | Beam hit check: keep honest hits on moving and long targets, close wall gaps | [[Redo3 Beam Splash]], [[Redo3 Beam and Gun FX]] |
| 21:22 | `58c99c0` | Beam hit check: pawns stay looked past, stale-pose fallback for characters only | [[Redo3 Beam Splash]], [[Redo3 Beam and Gun FX]] |

### 2026-11-25 (Wed)

PR #18 (beam damage around the hit) merged at 00:14. The three commits at 13:39 are work-in-progress snapshots of the airship round 2 editor stage and part B.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 00:14 | `930c54f` | *Merge:* Merge pull request #18 from talal-jpg/claude/project-thread-3mmyku | [[Redo3 Branches and PRs]] |
| 01:28 | `d670ae1` | Airship round 2: turrets, gunner stations, crew damage, swarm hits, ballistic cannonballs, drift | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Flight and Controls]] |
| 01:28 | `3d5126a` | Airship model round 2: smaller wheel, 5 deck pieces removed, turret meshes | [[Redo3 Airship Model and Rig]] |
| 01:28 | `cce5fc1` | Airship round 2 editor scripts and PIE harness (as_51-as_59) | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Flight and Controls]] |
| 01:28 | `af2a9e0` | Airship round 2 docs: spec, part notes, renders, C++ notes, how to fly | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Model and Rig]] |
| 01:30 | `8c7e599` | Merge redo3 (PR #18 beam splash) into the airship round 2 branch | [[Redo3 Airship Turrets and Crew]] |
| 13:39 | `ea3b3a1` | Airship round 2 editor stage: assets, PA_Airship rebuild, turret FX/BP, hull ink fix, test harnesses | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Model and Rig]] |
| 13:39 | `0157ae5` | WIP (not built): drive only at the wheel, exit in place, walkable deck; gunner dismount prediction reset | [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]] |
| 13:39 | `1853bc6` | WIP PR B: match, teams, lives, lanes + recall, friendly fire, swarm difficulty, ship hook, menu, harnesses; lobby spec draft | [[Redo3 Matches and Lobby]], [[Redo3 Menus and Settings]], [[Redo3 Grapple Swing]] |

### 2026-11-27 (Fri)

| Time | Commit | What changed | Page |
|---|---|---|---|
| 10:22 | `a8f2409` | PR B: fixes from the three reviews (fix pass finished, built); lobby spec critique in progress | [[Redo3 Matches and Lobby]] |
| 18:53 | `fe154ac` | Airship: drive only at the wheel, leave the helm in place, walk on the deck planks | [[Redo3 Airship Flight and Controls]] |
| 23:51 | `7e082ba` | Airship round 2: deck collision rebuild, hull ink, deck jumps, passenger and swarm-aim fixes; tests pass | [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Model and Rig]] |

### 2026-11-28 (Sat)

PR #19 (airship round 2: turrets, gunners, crew damage, walkable deck) merged at 07:21, PR #20 (part B: lanes, teams, ship lives, in-level lobby) at 20:09 and PR #21 (sentinel lanes and per-wave XP) at 23:35.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 06:36 | `3a8c89e` | Airship round 2: review fixes (gunner dismount clock, deck seams and prop boxes, helm on a hull deck, tests) | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Flight and Controls]] |
| 07:14 | `58ff237` | Airship round 2 docs: results, how to fly, media | [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Flight and Controls]] |
| 07:15 | `1a1379e` | Airship round 2: PR description (Docs/Airship/round2/PR_A_BODY.md) | [[Redo3 Airship Turrets and Crew]] |
| 07:21 | `5d178bf` | *Merge:* Merge pull request #19 from talal-jpg/claude/project-thread-0emzt1 | [[Redo3 Branches and PRs]] |
| 09:13 | `8b4fa29` | Airship round 3: zone 1 detail sample (port flank + front-left pod), generators, rig check, renders | [[Redo3 Airship Model and Rig]] |
| 09:16 | `e9636cc` | Merge redo3 (PR #19, round 2 part A) into PR B: team check kept with the helm-reach rule | [[Redo3 Matches and Lobby]] |
| 14:22 | `53d7a06` | PR B: in-level lobby (seamless return travel, ready/teams/rules panel, lobby gating), review fixes; builds clean, not yet run in PIE | [[Redo3 Matches and Lobby]], [[Redo3 Menus and Settings]] |
| 16:33 | `e5ba6a5` | Merge PR B (lanes, teams, ship lives, in-level lobby) into the thread branch for the editor stage | [[Redo3 Matches and Lobby]] |
| 18:58 | `4ff6078` | PR B editor stage: lobby widgets + menu lives row, HUD layer fix, relative lobby travel (keeps the listen port), Mass client bubble guard on seamless travel, harness fixes, results | [[Redo3 Matches and Lobby]], [[Redo3 Menus and Settings]] |
| 19:51 | `ac46de3` | PR B final runs: harness input routing per PIE world (host gun fix), seamless-return waits, IMC read, T2.1 restaged; results and PR body | [[Redo3 Matches and Lobby]] |
| 20:09 | `88ce97f` | *Merge:* Merge pull request #20 from talal-jpg/claude/project-thread-0emzt1 | [[Redo3 Branches and PRs]] |
| 23:21 | `6ddfaab` | Path lanes skip segments between sentinel waves; per-wave kill XP | [[Redo3 Mech Sentinel Updates]], [[Redo3 Matches and Lobby]] |
| 23:27 | `79701e4` | Airship round 3: full-ship detail pass (zones 2-7, open fan backs, stairs, Talal's answers), export prep (palette + ink bake, LODs, FBX), UE import scripts (not run yet) | [[Redo3 Airship Model and Rig]] |
| 23:35 | `f25622e` | *Merge:* Merge pull request #21 from talal-jpg/claude/project-thread-mwyd6w | [[Redo3 Branches and PRs]] |
| 23:38 | `0f47178` | Merge redo3 (PR #21, sentinel swarm) into the thread branch | [[Redo3 Airship Model and Rig]] |

### 2026-11-29 (Sun)

PR #22 (round 3 detailed airship) merged at 07:32, PR #23 (Burrower orbit and bridge touch) at 11:49, and PRs #24 and #25 (beam splash) at 12:34 and 15:55. `059571e` at 11:51 is on the airship branch and is not merged.

| Time | Commit | What changed | Page |
|---|---|---|---|
| 00:29 | `738e235` | Burrower circles its player or the airship; touching a bridge collapses it whole | [[Redo3 Burrower]], [[Redo3 Hex Bridges]] |
| 00:29 | `ea04681` | Burrower PIE: orbit variant (player, leave, ship, bridges wooden + stone) | [[Redo3 Burrower]] |
| 04:36 | `a864479` | Burrower orbit + bridge touch: review fixes | [[Redo3 Burrower]], [[Redo3 Hex Bridges]] |
| 04:36 | `ab580f7` | Burrower PIE orbit variant: review fixes 6-11, match-switch notes | [[Redo3 Burrower]] |
| 04:39 | `5ef99b3` | Airship round 3 editor stage: detailed ship imported, stairs collision, yellow-and-rust look tuned, solo + listen PIE | [[Redo3 Airship Model and Rig]] |
| 04:58 | `ace3456` | Burrower orbit: log 'stops circling (target lost)' and '(orbit turned off)' like the other exits | [[Redo3 Burrower]] |
| 07:32 | `493e584` | *Merge:* Merge pull request #22 from talal-jpg/claude/project-thread-0emzt1 | [[Redo3 Branches and PRs]] |
| 08:21 | `78598a7` | Burrower re-review fixes + circle ships in matches | [[Redo3 Burrower]], [[Redo3 Matches and Lobby]] |
| 09:52 | `67ba819` | Burrower review 2: robust circling pose refresh, spawn behind ships | [[Redo3 Burrower]] |
| 10:27 | `b100b60` | Burrower PIE orbit re-run harness: diagnostics, steady q windows, circle pose, ship spawn, match case | [[Redo3 Burrower]] |
| 10:44 | `f95690a` | Beam splash: charge-scaled radius, splash cue (arcs + zone sphere) through a relay, charging preview | [[Redo3 Beam Splash]] |
| 11:19 | `8ed9ef3` | Beam splash review fixes: no sphere without its material (hard default), no shadowed Instigator, inspectable relay and sphere | [[Redo3 Beam Splash]] |
| 11:49 | `efceb90` | *Merge:* Merge pull request #23 from talal-jpg/claude/project-thread-78otz4 | [[Redo3 Branches and PRs]] |
| 11:51 | `059571e` | Airship harness + docs follow Burrower PR #23 (Burrowers target ship-borne players in matches by default) *(not merged)* | [[Redo3 Matches and Lobby]], [[Redo3 Burrower]] |
| 12:00 | `9f6cb3a` | Beam splash assets: NS_BeamSplashArc, M_BeamSplashZone, GC_BeamSplash; bs_01 re-run fix | [[Redo3 Beam Splash]] |
| 12:00 | `b06b7e9` | Beam splash PIE test: harness, results (all checks pass), screenshots | [[Redo3 Beam Splash]] |
| 12:34 | `7afd3a3` | *Merge:* Merge pull request #24 from talal-jpg/claude/project-thread-3mmyku | [[Redo3 Branches and PRs]] |
| 15:22 | `a378f06` | Beam splash: arcs from the first target, charge preview on sentinels against the sky | [[Redo3 Beam Splash]] |
| 15:22 | `ff6d075` | Beam splash: drop a Python cache file committed by mistake | [[Redo3 Beam Splash]] |
| 15:35 | `ad79aa3` | Beam splash report: unmatched arcs fail instead of crashing; a fallback shot must still test arcs | [[Redo3 Beam Splash]] |
| 15:36 | `34c1bf8` | Beam splash PIE harness: arc particles through a sim cache (UE 5.8), preview frames with the aim off a sentinel | [[Redo3 Beam Splash]] |
| 15:36 | `a1f1cc2` | Merge branch 'claude/project-thread-3mmyku' of https://github.com/talal-jpg/AuraRedo2 into claude/project-thread-3mmyku | [[Redo3 Beam Splash]] |
| 15:54 | `7098715` | Beam splash follow-up fix PIE: arcs from the first hit to each target, preview on sentinels against the sky (all pass) | [[Redo3 Beam Splash]] |
| 15:55 | `9085161` | *Merge:* Merge pull request #25 from talal-jpg/claude/project-thread-3mmyku | [[Redo3 Branches and PRs]] |

## Related

- [[Redo3 Changes Index]]: the start page and the whole-project mind map.
- [[Redo3 Branches and PRs]]: branches, pull requests and how they merged.
- [[Redo3 Threads]]: every thread, what it asked for and what it made.

[[Redo3 Changes Index]] ← → [[Redo3 Branches and PRs]]
