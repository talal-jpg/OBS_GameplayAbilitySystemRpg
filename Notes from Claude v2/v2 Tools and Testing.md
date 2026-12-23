↑ [[Notes from Claude v2]]

# v2 Tools and Testing

How the work gets into the game, how it is tested, and every test command you can type.

## In plain words

The game lives in three places. **GitHub** holds the shared copy. **Talal's PC** holds the working copy, and it is the only place with Unreal. The **cloud** is where most Claude threads run: they can write C++ and make things in Blender, but they cannot compile the game or press Play.

So a change has two halves. The thread writes it, and then somebody builds it on the PC and tries it. When the PC is off, the second half waits. That is why eight pull requests are open right now ([[v2 PRs and Branches]]).

## Mind map

```mermaid
mindmap
  root((Tools))
    On the PC
      Unreal 5.8.2 on Linux
      One editor at a time
      Test copies of the project
    In the cloud
      C++ without a compiler
      Blender models
      Notes and previews
    Testing
      Scripts press Play
      Two players, host and client
      Console commands
    Engine settings
      Nanite on
      Dynamic GI off
      Fixes for the 8 GB card
```

## How a change gets into the game

```mermaid
flowchart TD
  A["Talal asks in a thread"] --> B["The thread writes code or a model on its own branch"]
  B --> C["Pull request into redo3"]
  C --> D{"Is the PC on?"}
  D -- "no" --> E["The steps for the PC are written down and wait"]
  E --> D
  D -- "yes" --> F["Take the lock, open a test copy of the project"]
  F --> G["Build, import, run the test script"]
  G -- "fails" --> B
  G -- "passes" --> H["Merge into redo3"]
  H --> I["Update Talal's own copy, after a backup"]
```

1. `redo3` is the branch that is the game. Every pull request goes into it.
2. **The lock** is a folder, `.ue_lock`. Whoever creates it may run Unreal. Two editors together use up the memory.
3. **Test copies** keep Talal's own project safe. Each big job had its own: `_BurrowerWork`, `_AirshipWork`, `_BeamSplashWork`.
4. **A test script** starts Play with a host and a client, moves the players, and checks numbers and pictures. The scripts and their results are in `Docs/` in the game repo.

## Where things are

| Place | What |
|---|---|
| `/mnt/new_partition/UnrealProjects/AuraRedo3` | Talal's project on the PC |
| `/mnt/new_partition/5.8` | The engine |
| `Docs/Airship`, `Docs/Burrower`, `Docs/BeamSplash` | Test scripts, results, design notes |
| `SourceArt/Airship`, `Burrower`, `MechSentinel` | Blender exports and the scripts that build them |
| [[v2 Artifacts and Files]] | Everything outside git: previews, reports, renders |

Two bought asset packs, `AncientTechCity` and `FrozenNorseEnvironment`, are **not** in git, because the repository is public and they may not be shared. On a new PC, download them from Fab again, or some rocks and cliffs lose their material.

## Engine settings worth knowing

All in `Config/DefaultEngine.ini`:

| Setting | Value | Why |
|---|---|---|
| `r.Nanite.ProjectEnabled` | on | Needed for the snow on the bottom pillars |
| `r.DynamicGlobalIlluminationMethod` | 0, none | Bounced light is off. [[v2 Words to Know#Lumen\|Lumen]] reflections stay on |
| `sg.GlobalIlluminationQuality`, `sg.ReflectionQuality` | 1 | Held low. So the two quality settings in the menu probably do nothing |
| `r.Vulkan.KeepSwapChain` | 0 | Stops a crash when the window manager hides the editor |
| `r.Vulkan.EvictionLimitPercentage` | 100 | Stops the second Play from running 2.5 to 4 times slower |
| `r.Streaming.PoolSize`, `r.RenderTargetPoolMin` | 500, 100 | Less graphics memory, for the 8 GB card |

Settings that you change without code are in Project Settings > Game: **Hex Bridges, Hex Minimap, Aura Menu, Burrower, Airship, Match**.

## Every test command

Press the key left of `1` in play and type. Most need the **host** window. Commands without a value print help or status.

**Path, tiles and bridges**

| Command | What it does |
|---|---|
| `Aura.BreakTopPlatform 1` | Breaks one chain of tiles near you. `0` breaks all |
| `Aura.CollapseBridges X Y Z Radius` | Collapses bridges near a point |
| `Aura.PillarBreakStats` | Counts the falling pieces |
| `Aura.PathPavingDebug 1` | Draws the paving plan |
| `Aura.HexPropsConcurrency 2` | How many platforms make their props at once |
| `Aura.AtmosphereVariant 0` | Another set of mist, snow and fog: 0, 1, 2 = A, B, C. `-1` = the spawner's own |

**Enemies**

| Command | What it does |
|---|---|
| `Aura.Burrower.SpawnNow` | A Burrower behind every player |
| `Aura.Burrower.KillAll` | Kills them |
| `Aura.Burrower.DebugOrbit 1`, `DebugRotorBox 1` | Draws the circle it flies, and the box that cuts tiles |
| `mech.Sentinel.DebugObstacles 1` | Draws what sentinels steer around |
| `Aura.MechSentinel.TestBullet ...` | Fires one bullet from a point to a point |

**Airship** (all start with `Aura.Airship.`)

| Command | What it does |
|---|---|
| `Spawn`, `Board`, `Exit`, `Kill`, `Damage 50` | Make a ship, take the helm, leave, destroy, hurt |
| `Scheme 0` to `Scheme 3` | Change the controls: Classic, Galleon, Sky Racer, Point and Fly |
| `Mount 0 4`, `Dismount` | Put player 0 on gun 4 (0 to 3 cannons, 4 and 5 turrets) |
| `TurretFire 1`, `StationFire 0` | Fire the guns |
| `Input 1 0`, `InputClear` | Fly by itself: full throttle, straight on |
| `Set Name Value`, `Get Name` | Change any ship number while playing |
| `Telemetry`, `Passengers`, `Debug 1` | Print and draw what the ship is doing |

**Match, lanes and lobby**

| Command | What it does |
|---|---|
| `Aura.Match.Enable 0` | No match at the next map load |
| `Aura.Match.Status`, `Aura.Lane.Status`, `Aura.Lobby.Status` | Print the state |
| `Aura.Match.Rules Teams=1v1 ShipLives=1` | Change rules now |
| `Aura.Match.KillShip 0`, `DamageShip 0 50`, `End 1` | Test losing lives and the end |
| `Aura.Match.Team 1 0`, `Swarm 3`, `Restart` | Move a player, set the difficulty, start again |
| `Aura.Lane.Teleport 0 300`, `Lane.Debug 1` | Put a ship 300 m along its lane, draw the lanes |
| `Aura.Lobby.Bots`, `Lobby.Start`, `Lobby.Return` | Fill the lobby, start, go back to it |

**Only with an open pull request:** `Aura.Lane.Fuel`, `Aura.Airship.PFPace` (PR 27), `mech.Swarm.NetBudgetLog`, `mech.Swarm.NetPositionTolerance` (PR 30).

**Only in the editor:** seven commands named `Aura.Mat...` and `Aura.ClearConnectedRootConstants`. Scripts use them to tidy material graphs, which Unreal's Python cannot do.

## What makes the game slow

| Measured | Result |
|---|---|
| 20 October | 61 ms per frame. Most of it waited for falling pieces |
| 23 October | 184 ms in the second Play. Graphics memory was full |
| 25 October, after the clean-up | 33 to 36 ms, before that 60 to 68 ms |
| December report | 13 more savings, none done yet: table in [[v2 Pillars and Breaking]] |

## Good to know

- Editor memory grows to 14 to 16 GB. Save and restart it before long jobs.
- Close every Geometry Collection tab before you quit the editor, or it crashes. That is an engine bug.
- While the editor runs, turn off screen blanking with `xset s off -dpms`. The blank screen made the graphics driver drop Unreal.
- The PC goes to sleep unless something blocks it. A restart ends every block.
- A fresh Blender setup is on the PC (Blender 4.5.3 with its Claude connection), used for the airship.

## How it got here

- **4 October:** Talal turned on the editor connection for Claude.
- **18 to 23 October:** Nanite and Lumen settings explained, the slow second Play found and fixed (threads "Where Nanite is disabled" and "CPU profile during play").
- **18 October:** 17 commits pushed, asset packs kept out of git (thread "Unpushed commits count").
- **24 to 25 October:** the big speed-up (thread "Add far-break ISMs for distant tiles").
- **15 November:** 31 commits with everything that was only on the PC (thread "Push local changes to GitHub").
- **21 to 29 November:** the lock, the test copies, the test scripts.
- **23 December:** one script for all waiting PC work (thread "Script all pending desktop PC work"). Talal will say when it may run.

## Still open

- Build and try the eight open pull requests on the PC: steps in [[v2 Still To Do]].
- Two material graphs (`M_HexGroundFog`, `M_Mist_HexFog`) still need tidying.
- Four old source copies with `(copy)` in the name are still in git. They do nothing.
- The test copies and backups on the PC can be deleted when Talal is happy with the results.

More detail: [[Redo3 Engine Tools and Assets]] (v1).

---
← [[v2 Menus and Settings]] · [[Notes from Claude v2]] · next: [[v2 Artifacts and Files]] →
