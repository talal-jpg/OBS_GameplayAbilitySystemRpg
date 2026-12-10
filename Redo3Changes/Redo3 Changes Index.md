↑ [[Indexing]]

# Changes Index

AuraRedo3 · talal-jpg/AuraRedo2 · `fc9a077`..`9085161` on redo3 · 2026-10-03 to 2026-11-29 (UTC+8)

These notes cover every change made to AuraRedo3 since the commit "before start using claude." (`fc9a077`, 2026-10-03 15:46), when Talal started building the game with Claude. In eight weeks that came to 226 commits on `redo3`, plus one airship commit (`059571e`) that is not merged; the last pull request, PR #25, merged the beam splash fixes on 2026-11-29. Most of the work was done in 65 project threads (the first commits came from earlier Claude sessions, and some are Talal's own), which also produced 51 published artifacts and 327 files in the project's shared folder.

The game it describes: players race mechs along an endless path of floating hex platforms that grows ahead of them and collapses behind them. The platforms are built by PCG, joined by bridges, dressed with ice, rocks and snow, and break apart into Geometry Collections. The mechs boost, double jump, hover, grapple-swing and fight with a gun and a beam whose charged shot splashes onto every enemy nearby, while swarms of Mech Sentinels circle them and shoot in waves and a Burrower cuts tiles from below. Players can also take the helm of a rigged airship with cannons and machine-gun turrets, and play team matches on airships, set up in a lobby inside StartupMap. The front end, settings and pause menu were rebuilt as MainMenu3.

There is one page per system. Each opens with a mind map of the whole page and a flow diagram of how the system works at runtime. A "Class structure" section follows, with class diagrams of every class involved and a table of what each one does there. Then come the details, settings and assets, a dated list of every commit that changed it, an entry for each thread that worked on it (what it was asked, what it built, found and tested, and what it left open), and the page's open items. Start with [[Redo3 Timeline]] for the order things happened in, or pick a system from the mind map below. The Mech Sentinel swarm already had its own notes before this set was written, so it is linked here rather than repeated.

## Whole-project mind map

```mermaid
mindmap
  root((AuraRedo3 since fc9a077))
    Hex world
      Path and ranking
      Platform PCG
      Bridges
      Path paving
      Tile props
      Pillars and breaking
      Look and atmosphere
      Minimap
    Mech
      Grapple swing
      Swing animation
      Double jump and hover
      Beam and gun FX
      Beam splash
      Character, death and respawn
    Enemies
      Mech Sentinel swarm
      Mech Sentinel updates
      Burrower
    Airship and matches
      Flight and controls
      Turrets and crew
      Model and rig
      Team matches and lobby
    Ability system
      Setup on every actor
      Burrower and airship
      Who gets XP
    Front end
      Spell menu fixes
      MainMenu3 and settings
    Engine and tools
      Renderer and Vulkan settings
      Editor commands
      Blender MCP
      Test harnesses and Unreal lock
      Profiling
    History
      Timeline
      Branches and PRs
      Threads
      Artifacts
```

Which page covers each branch:
- **Hex world**: [[Redo3 Hex Path and Ranking]], [[Redo3 Hex Platform PCG]], [[Redo3 Hex Bridges]], [[Redo3 Path Paving]], [[Redo3 Hex Tile Props]], [[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Look and Atmosphere]], [[Redo3 Hex Minimap]]
- **Mech**: [[Redo3 Grapple Swing]], [[Redo3 Mech Swing Animation]], [[Redo3 Double Jump and Hover]], [[Redo3 Beam and Gun FX]], [[Redo3 Beam Splash]], [[Redo3 Mech Character]]
- **Enemies**: [[MechSentinel Index]], [[Redo3 Mech Sentinel Updates]], [[Redo3 Burrower]]
- **Airship and matches**: [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Model and Rig]], [[Redo3 Matches and Lobby]]
- **Ability system**: [[Redo3 Ability System Setup]]
- **Front end**: [[Redo3 Spell Menu Fixes]], [[Redo3 Menus and Settings]]
- **Engine and tools**: [[Redo3 Engine Tools and Assets]]
- **History**: [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]]

## How the pieces connect

```mermaid
flowchart TD
  MENU["MainMenu3: host or join a session"] --> LOBBY["Lobby in StartupMap: teams, rules, START"]
  LOBBY -- "5 s countdown" --> MAP["StartupMap match"]
  MAP --> SPAWN["AMyHexPathSpawner: grows the path"]
  SPAWN --> SEG["AMyHexPathSegment: PCG places the platforms"]
  SEG --> PLAT["AMyHexPlatform: tiles, pillars, tile props"]
  SEG --> BRIDGE["UMyHexBridgeSubsystem: bridges between platforms"]
  PLAT --> LOOK["Ice look, ink lines, edge fog, clouds"]
  PLAT --> MINI["UMyHexMinimapSubsystem: minimap"]
  MECH["BP_MyCharMech: boost, double jump, hover, swing, beam, gun"] -- "lands on a platform" --> RANK["AMyGameState: rank players by path distance"]
  RANK --> ACT["Platforms up to the leader start to collapse"]
  ACT --> BREAK["Tiles, pillars, props and bridges break"]
  SPAWN -- "new segment" --> SWARM["Mech Sentinel wave"]
  SWARM -- "orbits and shoots" --> MECH
  MECH -- "beam splash" --> SWARM
  MECH -- "F at the wheel" --> SHIP["AAirshipPawn: team ship on its lane"]
  SHIP -- "cannons and turrets" --> SWARM
  SWARM -- "bullets" --> SHIP
  SHIP -- "out of ship lives or time" --> END["Match ends"]
  END -- "seamless travel" --> LOBBY
  BUR["Burrower: cuts tiles under a player"] --> BREAK
  MECH -- "dies" --> RESP["AMyGameMode: respawn ahead of the leader"]
  RESP --> MECH
```

1. The player hosts or joins a session from MainMenu3 ([[Redo3 Menus and Settings]]). Host Game opens a lobby inside StartupMap, where players pick teams and get ready and the host sets the rules and starts the match ([[Redo3 Matches and Lobby]]).
2. On the server, `AMyHexPathSpawner` grows a spline ahead of the players. Each piece becomes an `AMyHexPathSegment` whose PCG graph places `BP_MyHexPlatform` hex platforms, and `UMyHexBridgeSubsystem` joins neighbouring platforms with bridges. One `HexRadius` scales it all ([[Redo3 Hex Path and Ranking]], [[Redo3 Hex Platform PCG]], [[Redo3 Hex Bridges]]).
3. Each platform builds its tiles and pillars, crowns its rim with ice shards and snow (the earlier rock, ruin and ice cliff layers are kept only as assets), and paves the bridge paths with stone ([[Redo3 Hex Tile Props]], [[Redo3 Path Paving]]). The ice look, ink outlines, snow, edge fog and clouds give it its style ([[Redo3 Hex Look and Atmosphere]]), and the minimap draws the platforms and bridges ([[Redo3 Hex Minimap]]).
4. The mechs move with boost, a double jump, the hover and the grapple swing, and fight with the beam and the gun. A charged beam damages every enemy within its splash radius and draws lightning arcs to them ([[Redo3 Grapple Swing]], [[Redo3 Mech Swing Animation]], [[Redo3 Double Jump and Hover]], [[Redo3 Beam and Gun FX]], [[Redo3 Beam Splash]], [[Redo3 Mech Character]]).
5. When a player lands on a platform, `AMyGameState` ranks everyone by how far along the path they are. Every platform up to the leader's distance starts to collapse, faster the further behind it is ([[Redo3 Hex Path and Ranking]]).
6. Collapsing tiles break into Geometry Collections near the player, and the pillars, props and bridges go with them. Further away they are meant to play baked far-break instances, but those still wait for Talal's baked meshes, so far tiles just vanish for now ([[Redo3 Hex Pillars and Breaking]], [[Redo3 Hex Bridges]]).
7. Each new path segment starts a Mech Sentinel wave at its corners, and a lane can skip segments between waves ([[MechSentinel Path Segment Waves]]). The sentinels circle their player about 15 m out and fire bullets; hits show damage numbers and a kill gives XP ([[Redo3 Mech Sentinel Updates]]). The Burrower spawns behind each player and cuts the tiles under them with its rotor, and circles the ship when the player is aboard ([[Redo3 Burrower]]).
8. A player who dies is respawned by `AMyGameMode` on the platform just ahead of the leader, with the respawn effect ([[Redo3 Mech Character]]).
9. A player who walks up to an airship's wheel and presses F flies it with the camera (Point & Fly); others man its cannons and turrets, and every hit on the hull costs the crew a share ([[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Model and Rig]]).
10. In a match each team has one ship that cruises its lane when nobody drives it. A team loses when its ship lives run out, and at the end everyone travels back to the lobby ([[Redo3 Matches and Lobby]]).

## Pages in reading order

**History**

1. [[Redo3 Timeline]]: a mind map of the run, then every commit by day since `fc9a077`, with a timeline and a chart of when each area was worked on.
2. [[Redo3 Branches and PRs]]: the 24 Claude branches, the 25 pull requests and the merges.
3. [[Redo3 Threads]]: all 65 threads, oldest first: what each was asked, what it did, its commits, artifacts and open items, and the pages that cover its work.

**Systems**

4. [[Redo3 Spell Menu Fixes]]: the first four commits. Spell equipping and spell points made server-authoritative, and the menu crash fixes.
5. [[Redo3 Hex Path and Ranking]]: the endless path, player ranking by path distance, when platforms collapse, and the one `HexRadius` that scales it all.
6. [[Redo3 Hex Platform PCG]]: the PCG graphs that lay out the platforms along the path, the bottom chain and the floating small top platforms.
7. [[Redo3 Hex Bridges]]: the bridge subsystem, the wooden and stone PCG bridges, and how bridges collapse.
8. [[Redo3 Path Paving]]: the stone slab paving on bridge paths and the centre plaza.
9. [[Redo3 Hex Tile Props]]: rocks, ruins, ice cliffs and the ice shard crown scattered on the tiles, and how they break.
10. [[Redo3 Hex Pillars and Breaking]]: the pillars, the pillar break subsystem, top and bottom pillar Geometry Collections and far breaks.
11. [[Redo3 Hex Look and Atmosphere]]: the ice look, ink lines, snow, glacier materials, edge fog, fog fade and clouds.
12. [[Redo3 Hex Minimap]]: the minimap baked into one wrapping texture.
13. [[Redo3 Grapple Swing]]: `GA_GrappleSwing2`, the predicted Spider-Man style swing.
14. [[Redo3 Mech Swing Animation]]: the CR_Mech swing section and the swing phase.
15. [[Redo3 Double Jump and Hover]]: the air jump before the hover, run through the character's move stream so it predicts cleanly (PRs #13 and #17).
16. [[Redo3 Beam and Gun FX]]: beam and gun shot Niagara effects, cues, hit impacts and damage numbers.
17. [[Redo3 Beam Splash]]: the charged beam's splash damage, the lightning arc cue, the charge-scaled radius and the charge preview (PRs #18, #24 and #25).
18. [[Redo3 Mech Character]]: the mech's abilities, death, ragdoll, hard landing, jetpack and respawn.
19. [[Redo3 Mech Sentinel Updates]]: what changed in the swarm after its own notes: damage numbers, gun damage, kill XP, the orbit and bullets, and wave gaps (PRs #9 to #12 and #21).
20. [[Redo3 Menus and Settings]]: MainMenu2's graffiti style, then MainMenu3 with its options, key rebinding, pause menu and the lobby's menu changes.

**Airship and matches**

21. [[Redo3 Airship Flight and Controls]]: the drivable airship pawn, its flight model, the four control schemes and how Point & Fly won, the helm and the walkable deck (PRs #16 and #19).
22. [[Redo3 Airship Turrets and Crew]]: gunner stations, the machine-gun turrets, cannonballs on an arc, crew damage and sentinel bullets on ships (PR #19).
23. [[Redo3 Airship Model and Rig]]: from the static Blender ship to the rigged `SK_Airship`, round 2's deck changes and round 3's detail pass (PRs #16, #19, #20 and #22).
24. [[Redo3 Matches and Lobby]]: team matches on airships, lanes, ship lives, rules, the in-level lobby and the travel back to it (PR #20).

**Enemies and the ability system**

25. [[Redo3 Burrower]]: the Burrower creature, from Blender model to rigged, PIE-tested enemy, merged in PR #8, with ragdoll and body fixes in PR #14 and the orbit and bridge collapse in PR #23.
26. [[Redo3 Ability System Setup]]: how GAS is set up on each actor, side by side: base class, ASC and attribute set, owner and avatar, `InitAbilityActorInfo`, abilities, starting attributes and level for the mech, the enemies, the Burrower, the airship, its turrets and the sentinels, then damage, death and who gets XP.

**Tools**

27. [[Redo3 Engine Tools and Assets]]: renderer and Vulkan settings, project config, editor commands, profiling, Blender MCP, the test harnesses and the shared Unreal lock.

**Outputs**

28. [[Redo3 Artifacts Index]]: every artifact and shared-folder file the threads produced, in ten groups.

## The Mech Sentinel swarm

The swarm was documented in its own folder before these notes (vault commit `e5766e2`). Its pages are not repeated here:

- [[MechSentinel Index]]
	- [[MechSentinel Architecture]]
	- [[MechSentinel Frame Flow]]
	- [[MechSentinel Replication and Multiplayer]]
	- [[MechSentinel Spawning and Waves]]
	- [[MechSentinel Path Segment Waves]]
	- [[MechSentinel Setup and Debugging]]
	- [[MechSentinel Behaviour and Targeting]]
	- [[MechSentinel Movement and Avoidance]]
	- [[MechSentinel Combat and GAS]]
	- [[MechSentinel Self Buffs]]
	- [[MechSentinel Representation and Visuals]]

It came in through PRs #3, #6 and #7 ([[Redo3 Branches and PRs#Pull requests|pull requests]]) from the thread [[Redo3 Threads#sentinel swarm waves|sentinel swarm waves]]. Its first 32 commits are listed day by day on [[Redo3 Timeline]].

Those pages describe the swarm as it was at PR #7, when the sentinels still closed in and hit in melee. Everything after that, PRs #9 to #12 and #21 (damage numbers, gun damage from the damage effect, kill XP, the orbit and bullets, and wave gaps on path lanes), and the swarm changes made by the airship, match and beam splash work, are on [[Redo3 Mech Sentinel Updates]].

## Start here for...

- **What happened when**: [[Redo3 Timeline]], then [[Redo3 Branches and PRs]].
- **Why something was built the way it was**: the system page's "How it changed" section, then the thread on [[Redo3 Threads]].
- **The classes behind a system**: the system page's "Class structure" section, with its class diagrams and table.
- **Everything one thread did**: its entry under "Threads that worked on it" on each system page it touched, or its full record on [[Redo3 Threads]], which lists those pages.
- **Changing the size of the path, platforms and bridges**: [[Redo3 Hex Path and Ranking#One HexRadius scales everything]].
- **Who leads and when platforms collapse**: [[Redo3 Hex Path and Ranking#Player ranking]] and [[Redo3 Hex Path and Ranking#Platform activation and collapse]].
- **Tuning the bridges**: [[Redo3 Hex Bridges#UMyHexBridgeSettings]].
- **How tiles, pillars and props break**: [[Redo3 Hex Pillars and Breaking#The pillar break subsystem]], [[Redo3 Hex Pillars and Breaking#Far breaks]] and [[Redo3 Hex Tile Props]].
- **Testing breaks from the console**: [[Redo3 Hex Pillars and Breaking#Debug commands]].
- **The look of the platforms**: [[Redo3 Hex Look and Atmosphere#Ice look and ink outlines]], [[Redo3 Hex Look and Atmosphere#Snow build-up]] and [[Redo3 Hex Look and Atmosphere#Edge fog]].
- **What was tried and dropped in the look**: [[Redo3 Hex Look and Atmosphere#Tried and dropped]].
- **Performance of the hex world**: [[Redo3 Hex Pillars and Breaking#The optimisation pass]], [[Redo3 Hex Pillars and Breaking#CPU profile findings]] and [[Redo3 Engine Tools and Assets]].
- **Tuning the swing**: [[Redo3 Grapple Swing#Key tuning]], then [[Redo3 Mech Swing Animation]].
- **Death and respawn**: [[Redo3 Mech Character#Mech death and disintegrate]] and [[Redo3 Mech Character#Respawn]].
- **Key bindings and options**: [[Redo3 Menus and Settings#Key rebinding and the pause input]] and [[Redo3 Menus and Settings#Options and saved settings]].
- **What the Burrower merge brought**: [[Redo3 Burrower#What the merge brought]], [[Redo3 Burrower#The later merges]] and [[Redo3 Branches and PRs#The burrower branch]].
- **Enemies**: [[MechSentinel Index]], [[Redo3 Mech Sentinel Updates]] and [[Redo3 Burrower]].
- **Where each actor's ability system lives, and when it gets its abilities and attributes**: [[Redo3 Ability System Setup#At a glance]], then [[Redo3 Ability System Setup#The Burrower]] and [[Redo3 Ability System Setup#The airship]].
- **Who gets XP for a kill, pilots and gunners included**: [[Redo3 Ability System Setup#Who gets XP]].
- **The sentinels' orbit and bullets**: [[Redo3 Mech Sentinel Updates#The orbit]] and [[Redo3 Mech Sentinel Updates#Ranged attacks and bullets]].
- **What each Space press does**: [[Redo3 Double Jump and Hover#What each press does]].
- **Tuning the beam splash**: [[Redo3 Beam Splash#The splash damage library]] and [[Redo3 Beam Splash#Charge-scaled radius]].
- **Flying the airship**: [[Redo3 Airship Flight and Controls#Point & Fly]], [[Redo3 Airship Flight and Controls#Control schemes]] and [[Redo3 Airship Flight and Controls#Helm, deck and passengers]].
- **Turrets, cannons and gunners**: [[Redo3 Airship Turrets and Crew#Gunner stations]] and [[Redo3 Airship Turrets and Crew#Settings reference]].
- **The airship's bones and Blender scripts**: [[Redo3 Airship Model and Rig#Research and the rig contract]].
- **Match rules and the lobby**: [[Redo3 Matches and Lobby#Rules]], [[Redo3 Matches and Lobby#The in-level lobby]] and [[Redo3 Matches and Lobby#Console commands]].
- **How the threads tested in PIE on one PC**: [[Redo3 Engine Tools and Assets#Test harnesses and the shared Unreal lock]].
- **Finding an artifact or a render**: [[Redo3 Artifacts Index]].

## The run in numbers

| | |
|---|---|
| Baseline | `fc9a077` "before start using claude.", 2026-10-03 15:46 |
| redo3 now | `9085161`, PR #25 merged 2026-11-29 15:55 |
| Commits | 226, plus 46 merge commits; `059571e` on the airship branch is not merged |
| Files changed on redo3 | 2,242 (2,102 added, 97 changed, 41 removed, 2 renamed) |
| C++ under `Source/` | 186 files added and 47 changed, about 95,700 lines added |
| Content files | 943 asset files touched under `Content/` (855 added, 45 changed, 41 removed, 2 renamed) |
| Branches and PRs | 24 Claude branches, 25 pull requests (24 merged, 1 closed) |
| Threads | 65 |
| Artifacts | 51 (25 in the project's Artifacts list, 26 linked from threads) |
| Shared-folder files | 327, in 25 file notes |

## Artifacts and files

[[Redo3 Artifacts Index]] lists everything the threads published or saved, sorted into ten groups. Each artifact and each set of files has its own note:

- [[Redo3 Artifacts Index]]
	- [[Redo3 Artifacts - Hex Path, Bridges and Paving]]
	- [[Redo3 Artifacts - Hex PCG and Tile Props]]
	- [[Redo3 Artifacts - Hex Performance and Breaking]]
	- [[Redo3 Artifacts - Hex Look, Fog and Ice]]
	- [[Redo3 Artifacts - Grapple Swing]]
	- [[Redo3 Artifacts - Beam, Gun and Mech FX]]
	- [[Redo3 Artifacts - Menus]]
	- [[Redo3 Artifacts - Enemies]]
	- [[Redo3 Artifacts - Airship and Matches]]
	- [[Redo3 Artifacts - Talal Uploads]]

## Words used in these notes

- **The batch**: the 31 topic commits stamped 2026-11-15 14:18, which put about a month of uncommitted work from Talal's PC on GitHub. Their commit time is when they were saved to git, not when the work was done. See [[Redo3 Timeline#2026-11-15 (Sun)]].
- **Thread**: one piece of work in the Claude project, with its own conversation. See [[Redo3 Threads]].
- **Artifact**: a page a thread published on claude.ai, such as a report, a flow map or a comparison. See [[Redo3 Artifacts Index]].
- **PCG**: Unreal's Procedural Content Generation graphs, which lay out the platforms, tile props and bridges.
- **GC**: a Geometry Collection, the Chaos fracture asset that tiles, pillars, props and bridges break into.
- **ISM**: an Instanced Static Mesh component, used for tiles, pillars, far breaks and the sentinels.
- **Far break**: a baked break animation played on instances for tiles far from the player, instead of a real GC.
- **PIE**: Play In Editor, how the threads tested in the editor.
- **Harness**: a script that drives a PIE run (input, camera, checks) and writes the results, so a thread can test without someone at the keyboard. See [[Redo3 Engine Tools and Assets#Test harnesses and the shared Unreal lock]].
- **Lane**: the path a team's airship cruises beside the platform field in a match. See [[Redo3 Matches and Lobby#Lanes and the recall]].
- **RVT**: a Runtime Virtual Texture, used for the edge fog.
- **ASC**: the Gameplay Ability System's ability system component, which holds an actor's abilities, effects, tags and attribute sets. See [[Redo3 Ability System Setup]].
- **Owner and avatar**: the actor that holds an ASC, and the actor that acts for it in the world. The player's ASC is owned by the PlayerState with the mech as avatar; every other ASC is owned by its own actor.

## Related

- [[Indexing]]: the vault's main index.
- [[HexPlatform]] and [[HexPlatformISMs]]: Talal's notes on the hex platforms from before this run.
- [[SpellMenuFixWithClaude]] and [[Aura Spell Menu Flow]]: Talal's notes on the spell menu fixes.
- [[MultiplayerMenu2]]: Talal's notes on the earlier multiplayer menu.
- [[GameplayAbilitySystem]]: Talal's GAS notes.
- [[MassEntity]]: Talal's Mass Entity notes, the base of the swarm.
- [[ControlRig]]: Talal's Control Rig notes, used by the swing animation, the Burrower and the airship.

[[Redo3 Artifacts Index]] ← → [[Redo3 Timeline]]
