↑ [[Redo3 Changes Index]]

# Engine Tools and Assets

AuraRedo3 · redo3 · b9a224f..e4c98b7 (with later harness commits as context) · 2026-10-10 to 2026-11-29

This page holds everything in AuraRedo3 that is not one game system: the renderer and Vulkan settings in the project config, the profiling that led to them, the editor-only console commands that scripts use to edit materials, the plugins and modules the project now needs, the repo hygiene (ignored marketplace packs, StartupMap commits, stray copy files), the assets made outside Unreal in Blender and Houdini, the test harnesses and the shared Unreal lock that let several threads use one PC, and the housekeeping threads that pushed Talal's local work and kept Talal's PC awake.

Most of it came from questions Talal asked while other work was running: "where have I disabled nanite", why a second Play In Editor (PIE) session lags "even if I close and play again without restarting the editor", how many commits are not pushed, and "commit and push with proper comments all the work". The airship came from a direct ask to "set up mcp with blender on my PC" and "model a game ready asset". The editor commands were written by the beam and ink-line threads, because the UE 5.8 Python material API could not do what they needed. The static airship from that Blender work became a rigged, flying ship from 2026-11-22; that part is on [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]].

State now (origin/redo3): Nanite is on, dynamic GI is off and GI and reflection quality are pinned at 1; a `[SystemSettings]` block works around a Vulkan swapchain crash and a VRAM eviction slowdown on the 8 GB GPU; seven `Aura.*` material commands are built into the editor; `AllToolsets`, `ModelContextProtocol`, `MassGameplay` and `PCGNiagaraInterop` are enabled, and `Aura.Build.cs` adds `AIModule` for the Burrower and `ControlRig`, `RigVM` and `PhysicsCore` for the airship; the two Fab packs stay out of git; `SM_Airship`, `AirExplo_ftc` and three `SourceArt` folders (Mech Sentinel, Burrower, Airship) are in the repo; and `Docs/Airship`, `Docs/Burrower` and `Docs/BeamSplash` hold the editor scripts and PIE harnesses the threads tested with. Six of the nine commits here are part of the 2026-11-15 14:18 batch, which holds work done on Talal's PC from about 2026-10-18 to 2026-11-15. The real work dates are given below where the threads record them.

## Mind map

```mermaid
mindmap
  root((Engine tools and assets))
    Asks and history
      Asks
        Where have I disabled Nanite
        Why the second PIE lags
        How many commits are unpushed
        Commit and push all the work
        Set up MCP with Blender
        Block sleep until tasks are done
      How it changed
        Plugins on 10-04
        Fab packs ignored on 10-18
        Profiles on 10-20 and 10-23
        Material commands, 10-13 to 11-06
        Blender MCP and SM_Airship, 10-30
        The 11-15 batch
        DefaultMass.ini on 11-15
        Shared lock from 11-21
        Harnesses committed 11-22 to 11-29
    Renderer and profiling
      Renderer settings
        Nanite on
        Dynamic GI off
        Lumen reflections kept
        Virtual shadow maps for the sun
        GI and reflection quality pinned
      Vulkan on Linux
        Swapchain crash workaround
        Eviction limit at 100
        Smaller texture pool
        Smaller render target pool
      Profiling
        Two Insights CPU traces
        Physics and debris bound on 10-20
        GPU memory bound on 10-23
        Second run lag from the redirect
        Dataflow editor teardown crash
        LOD question, GPU time halved
    Editor and engine code
      Editor console commands
        ClearConnectedRootConstants
        MatAddComment and MatClearComments
        MatResizeComment
        MatLinkReroutes
        MatSetAttributeInput
        MatSetRootPos
        Gaps in the Python material API
      Plugins and modules
        AllToolsets and ModelContextProtocol
        MassGameplay and the Mass modules
        PCGNiagaraInterop
        AIModule for the Burrower
        ControlRig, RigVM, PhysicsCore
      Classes
        Command namespaces and FAutoConsoleCommand
        Mech Sentinel replication processor
        Six DeveloperSettings classes
        UMyGameUserSettings
        Proxy classes in pt_guard
      Mass config
        DefaultMass.ini swaps the processor
        Query not found assert
    Repo and assets
      Repo hygiene
        Fab packs in gitignore
        StartupMap commits
        Asset preview environment on, then off
        49 backup copies left untracked
        Four stray copy files
      Made outside Unreal
        SM_Airship through Blender MCP
        AirExplo_ftc from Houdini
        Mech Sentinel source art
        Burrower and airship source art
    Testing and the PC
      Test harnesses
        Shared Unreal lock
        Project clones
        Inbox and pt_boot
        pt_guard blocks crashing calls
        13 GB memory cap
        PIE harnesses in Docs
        Offline flight bench
      Housekeeping on the PC
        Unpushed commit count
        Pushing local work
        Sleep blocks in four threads
        The claude-keepawake service
        Disk full from core dumps
        Screen blanking fix
        i3 rule for Blender
        Editor memory rules
    Threads, gotchas and open items
      Threads
        Where Nanite is disabled
        CPU profile during play
        Commit rounds on 10-18 and 11-15
        Four Keep PC awake threads
        Beam, ink line, Burrower and airship tools
        Swarm, beam splash and others
      Gotchas
        Saved inline constants beat new wires
        Method 2 is SSGI, not Lumen
        Second PIE runs from system RAM
        A restart ends every sleep block
        Harness clicks went to one window
        The swarm killed the test players
      Open items
        Reimport the Fab packs
        Options cannot change GI or reflections
        Lumen reflections without Lumen GI
        Stray copies still tracked
        DefaultMass sections to remove later
        Last sleep blocks never released
        Tidy the fog material comments
```

## How it works

```mermaid
flowchart TD
    UP["Aura.uproject: plugins"] --> ED["UnrealEditor 5.8 on Talal's PC (Linux, Vulkan, i3)"]
    INI["DefaultEngine.ini: RendererSettings, ConsoleVariables, SystemSettings"] --> ED
    MASSINI["DefaultMass.ini: replication processor swap"] --> ED
    ED --> MCP["ModelContextProtocol server on port 8000, shared by threads"]
    ED --> CMD["Aura.* console commands (WITH_EDITOR only)"]
    MCP --> PY["Thread scripts and editor tools"]
    LOCK["Shared Unreal lock (.ue_lock)"] --> CLONE["Project clones: _BurrowerWork, _AirshipWork, _BeamSplashWork"]
    CLONE --> HARN["PIE harnesses in Docs/*/scripts"]
    HARN --> RES["Test results and screenshots in Docs"]
    PY --> CMD
    CMD --> MAT["Material or material function edited, then saved"]
    BL["Blender 4.5.3 + Blender MCP"] --> SHIP["SM_Airship.fbx and comic ink textures"]
    HOU["Houdini HexPillarSetup scene"] --> EXPLO["AirExplo_ftc mesh"]
    CLOUD["build_mech_sentinel.py (Blender in the cloud)"] --> SENT["SourceArt/MechSentinel/Export FBX files"]
    SHIP --> IMP["Imported into /Game; airship and explosion placed in StartupMap"]
    EXPLO --> IMP
    SENT --> IMP
    RES --> GIT
    IMP --> GIT["Topic commits on redo3 (Fab packs and backups left out)"]
    MAT --> GIT
```

1. **Plugins.** `Aura.uproject` enables `AllToolsets` and `ModelContextProtocol` (Talal's `9c04634`, 2026-10-04). The threads that ran on Talal's PC drove the open editor through its Model Context Protocol (MCP) server. The server listened on port 8000 and was shared between threads, so restarts and PIE runs were scheduled through the coordinator. `MassGameplay` (`8dce75b`) brings the Mass modules for the Mech Sentinel swarm, and `PCGNiagaraInterop` (`cd6db8b`) is the engine's PCG and Niagara data exchange plugin. `Source/Aura/Aura.Build.cs` adds the private modules the new systems need: `AIModule` for the Burrower's AI controller (`a414ca9`, 2026-11-21) and `ControlRig`, `RigVM` and `PhysicsCore` for the airship's anim instance and hull physical material (`e4c98b7`, 2026-11-23).
2. **Renderer settings.** `[/Script/Engine.RendererSettings]` in `Config/DefaultEngine.ini` turns Nanite on (`r.Nanite.ProjectEnabled=True`, line 52) and dynamic GI off (`r.DynamicGlobalIlluminationMethod=0`, line 47), keeps Lumen reflections (`r.ReflectionMethod=1`) and virtual shadow maps (`r.Shadow.Virtual.Enable=1`), and sets `r.Lumen.FinalGatherMethod=0`. A `[ConsoleVariables]` section pins `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality` at 1 (`82f5399`).
3. **Vulkan.** `[SystemSettings]` (lines 137 to 147) sets `r.Vulkan.KeepSwapChain=0` against the swapchain assert when i3 hides the editor window, `r.Vulkan.EvictionLimitPercentage=100` against the second-PIE slowdown, and smaller pools: `r.Streaming.PoolSize=500` and `r.RenderTargetPoolMin=100` (`e5d0fec`).
4. **Mass.** `Config/DefaultMass.ini` unregisters the engine's `MassReplicationProcessor` and registers `MechSentinelReplicationProcessor` in its place (`6d1bd6b`), because UE 5.8.2 asserts "Query not found" once a client connects.
5. **Editor commands.** Two editor-only files in `Source/Aura/Private/StaticLib/` register seven console commands with `FAutoConsoleCommand` inside `#if WITH_EDITOR`. Scripts call them by name to do what Python cannot: clear stale inline constants, add or resize comment boxes, link named reroutes, add a pin to a Set Material Attributes node and move the root node (`ce1125d`). The asset is then saved.
6. **Assets from outside Unreal.** Blender (driven through Blender MCP on Talal's PC) made `SM_Airship` and its comic ink textures (`b895169`). Talal's Houdini scene `HexPillarSetup` made `AirExplo_ftc` (`02703a2`). A Blender script run in the cloud made the Mech Sentinel meshes in `SourceArt/MechSentinel` (`d1b8b03`). The meshes were imported into `/Game`, and StartupMap places the airship and the explosion. From 2026-11-22 the airship was rigged and detailed in Blender with scripts in `SourceArt/Airship` (see [[Redo3 Airship Model and Rig]]).
7. **Git.** The "Push local changes to GitHub" thread sorted Talal's working copy into topic commits. The Fab packs are in `.gitignore` (`cedd511`), and backup and test copies were left untracked.
8. **Testing on one PC.** From 2026-11-21 the threads that needed Unreal took turns through a lock directory, worked in their own clones of the project, and ran Play In Editor (PIE) tests from harness scripts that are committed under `Docs/` with their results.

## Class structure

The four diagrams show the code and scripts this page adds or configures: the editor-only material commands and the engine classes they edit; the Mass replication processor that `DefaultMass.ini` swaps in; the project settings classes and where their values are saved; and the PIE harness, with the proxy classes in `pt_guard.py`. On the C++ classes, access is as in the headers: + public, # protected, - private. The command functions sit in an anonymous namespace in each `.cpp`, so nothing outside the file can call them; the diagram names each namespace after its file and marks the commands and their `FAutoConsoleCommand` objects with + and the helpers with -. The script nodes list what each script does.

### The editor console commands and the engine classes they edit

```mermaid
classDiagram
  direction TB
  class AuraMaterialFixCommand {
    <<anonymous namespace>>
    In AuraMaterialFixCommand.cpp, WITH_EDITOR
    +FAutoConsoleCommand GClearConnectedRootConstants
    +ClearConnectedRootConstants(Args)
  }
  class AuraMaterialGraphCommands {
    <<anonymous namespace>>
    In AuraMaterialGraphCommands.cpp, WITH_EDITOR
    +FAutoConsoleCommand GMatAddComment
    +FAutoConsoleCommand GMatClearComments
    +FAutoConsoleCommand GMatResizeComment
    +FAutoConsoleCommand GMatLinkReroutes
    +FAutoConsoleCommand GMatSetAttributeInput
    +FAutoConsoleCommand GMatSetRootPos
    -LoadCollection(Path, OutAsset) FMaterialExpressionCollection
    -FinishEdit(Asset)
    +MatAddComment(Args)
    +MatClearComments(Args)
    +MatResizeComment(Args)
    +MatLinkReroutes(Args)
    +MatSetAttributeInput(Args)
    +MatSetRootPos(Args)
  }
  class UMaterial {
    <<engine>>
    +int32 EditorX
    +int32 EditorY
    +GetEditorOnlyData() UMaterialEditorOnlyData
    +GetExpressionCollection()
  }
  class UMaterialFunction {
    <<engine>>
    +GetExpressionCollection()
  }
  class UMaterialEditorOnlyData {
    <<engine>>
    BaseColor to Refraction, 11 root inputs
    +bool UseConstant on each input
  }
  class FMaterialExpressionCollection {
    <<engine>>
    +Expressions
    +EditorComments
    +AddComment(Comment)
    +RemoveComment(Comment)
  }
  class UMaterialExpressionComment {
    <<engine>>
    +int32 SizeX
    +int32 SizeY
    +FString Text
    +int32 FontSize
  }
  class UMaterialExpressionNamedRerouteUsage {
    <<engine>>
    +UMaterialExpressionNamedRerouteDeclaration Declaration
    +FGuid DeclarationGuid
    +FString Desc
  }
  class UMaterialExpressionSetMaterialAttributes {
    <<engine>>
    +CreateOrGetInputAttribute(Property) int32
    +ConnectInputAttribute(Property, Source, Index) bool
  }
  AuraMaterialFixCommand ..> UMaterial : loads
  AuraMaterialGraphCommands ..> UMaterial : loads
  AuraMaterialGraphCommands ..> UMaterialFunction : loads
  UMaterial *-- UMaterialEditorOnlyData
  UMaterial *-- FMaterialExpressionCollection
  UMaterialFunction *-- FMaterialExpressionCollection
  FMaterialExpressionCollection o-- UMaterialExpressionComment : EditorComments
  FMaterialExpressionCollection o-- UMaterialExpressionNamedRerouteUsage : Expressions
  FMaterialExpressionCollection o-- UMaterialExpressionSetMaterialAttributes : Expressions
```

### The Mass replication processor swap

```mermaid
classDiagram
  direction TB
  class UMassProcessor {
    <<engine>>
    bAutoRegisterWithProcessingPhases, a config value
    #ConfigureQueries(EntityManager)
    #Execute(EntityManager, Context)
  }
  class UMassReplicationProcessor {
    <<engine>>
    MassReplication module, UE 5.8.2
    Server only, PostPhysics, game thread
    PrepareExecution(EntityManager)
  }
  class UMechSentinelReplicationProcessor {
    #FMassEntityQuery ClientReplicationQuery
    -bool bReportedUnsupportedReplicator = false
    +UMechSentinelReplicationProcessor()
    #ConfigureQueries(EntityManager)
    #Execute(EntityManager, Context)
    -ReportUnsupportedReplicators(EntityManager)
    -static IsSupportedReplicator(Replicator) bool
  }
  class DefaultMassIni["DefaultMass.ini"] {
    <<config file>>
    MassReplicationProcessor: bAutoRegister False
    MechSentinelReplicationProcessor: bAutoRegister True
  }
  class UMechSentinelReplicator {
    On UMassReplicatorBase
    +AddRequirements(EntityQuery)
    +ProcessClientReplication(Context, ReplicationContext)
  }
  UMassProcessor <|-- UMassReplicationProcessor
  UMassReplicationProcessor <|-- UMechSentinelReplicationProcessor
  DefaultMassIni ..> UMassReplicationProcessor : turns off
  DefaultMassIni ..> UMechSentinelReplicationProcessor : turns on
  UMechSentinelReplicationProcessor ..> UMechSentinelReplicator : only this exact class
```

### Project settings classes and where their values are saved

```mermaid
classDiagram
  direction LR
  class UDeveloperSettings {
    <<engine>>
    DeveloperSettings module, since 17605e3
    Config Game, DefaultConfig
    Shown in Project Settings, Game
  }
  class UMyHexBridgeSettings {
    Hex Bridges, 17605e3
    DefaultGame.ini section, same commit
  }
  class UMyHexMinimapSettings {
    Hex Minimap, a3513e0
    No section, code defaults
  }
  class UMyMenuSettings {
    Aura Menu, c4b51bd
    DefaultGame.ini section from 5d2fd5b
  }
  class UBurrowerSettings {
    Burrower, a414ca9
    Section and cook folder from 5d5f2bc
  }
  class UAirshipSettings {
    Airship, e4c98b7
    Section and cook folder from 90e164b
    +static Get() UAirshipSettings
  }
  class UMyMatchSettings {
    Match, 1853bc6
    No section, code defaults
    +static Get() UMyMatchSettings
  }
  UDeveloperSettings <|-- UMyHexBridgeSettings
  UDeveloperSettings <|-- UMyHexMinimapSettings
  UDeveloperSettings <|-- UMyMenuSettings
  UDeveloperSettings <|-- UBurrowerSettings
  UDeveloperSettings <|-- UAirshipSettings
  UDeveloperSettings <|-- UMyMatchSettings
  class UGameUserSettings {
    <<engine>>
    Config GameUserSettings
  }
  class UMyGameUserSettings {
    The player's own settings, c4b51bd
    Picked by GameUserSettingsClassName
    in DefaultEngine.ini
  }
  UGameUserSettings <|-- UMyGameUserSettings
```

### The PIE harness and the proxy classes in pt_guard.py

```mermaid
classDiagram
  direction TB
  class LaunchSh["launch.sh"] {
    <<shell script>>
    launch.sh [map]
    Refuses while another editor runs
    Starts UnrealEditor on the clone
    ExecCmds: py pt_boot.py
    Airship and beam splash: 13 GB scope
    Waits for the inbox and idle shaders
  }
  class InboxSh["inbox.sh"] {
    <<shell script>>
    inbox.sh name script [timeout]
    Writes name.py into Saved/ClaudeInbox
    Prints name.out, or TIMEOUT
    Never leaves a request behind
  }
  class LockSh["lock.sh"] {
    <<shell script>>
    take what, release [owner], owner
    Waits until no Unreal runs
    Lock directory .ue_lock with an owner file
    Logs takes and releases to .ue_lock_log
  }
  class QuitSh["quit_and_release.sh"] {
    <<shell script>>
    Closes the asset editors, quits
    Ends a hung editor after 180 s
    Releases the lock when nothing of ours runs
  }
  class PtBoot["pt_boot.py"] {
    <<editor Python>>
    _PT_INBOX, Saved/ClaudeInbox
    _PT_NS, one shared namespace
    _pt_tick(dt) every 0.3 s
  }
  class PtGuard["pt_guard.py"] {
    <<editor Python>>
    _IL_WHY, each blocked call and why
    _il_import(name) returns the proxy
  }
  class ILUnreal["_ILUnreal"] {
    On types.ModuleType
    +#95;#95;getattr#95;#95;(n)
  }
  class ILClassProxy["_ILClassProxy"] {
    +#95;#95;init#95;#95;(cls, blocked)
    +#95;#95;getattr#95;#95;(n)
    +#95;#95;call#95;#95;(a, k)
  }
  class ILInstProxy["_ILInstProxy"] {
    +#95;#95;init#95;#95;(obj, blocked)
    +#95;#95;getattr#95;#95;(n)
  }
  class ILExporter["_ILExporter"] {
    +#95;#95;getattr#95;#95;(n)
  }
  LaunchSh ..> PtBoot : starts the editor with
  LaunchSh ..> InboxSh : alive probe
  QuitSh ..> InboxSh : quit script
  QuitSh ..> LockSh : releases through
  PtBoot ..> PtGuard : runs first in _PT_NS
  PtGuard *-- ILUnreal : unreal in the inbox
  ILUnreal ..> ILClassProxy : two libraries
  ILUnreal ..> ILExporter : Exporter
  ILUnreal ..> ILInstProxy : one subsystem
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `ClearConnectedRootConstants`, `GClearConnectedRootConstants` | function, `FAutoConsoleCommand` | `Source/Aura/Private/StaticLib/AuraMaterialFixCommand.cpp` | `Aura.ClearConnectedRootConstants` (`ce1125d`): for each material path, clears `UseConstant` on every connected one of the 11 root inputs in `UMaterialEditorOnlyData`, recompiles and logs what it cleared |
| `LoadCollection`, `FinishEdit`, the six `Mat*` functions and their `GMat*` objects | functions, `FAutoConsoleCommand` | `Source/Aura/Private/StaticLib/AuraMaterialGraphCommands.cpp` | The six `Aura.Mat*` commands (`ce1125d`). `LoadCollection` returns the expression collection of a `UMaterial` or a `UMaterialFunction`, and `FinishEdit` calls `PreEditChange`, `PostEditChange` and `MarkPackageDirty`. `MatLinkReroutes` gives a declaration a `VariableGuid` when it has none |
| `UMechSentinelReplicationProcessor` | `UMassReplicationProcessor` | `MechSwarm/Replication/MechSentinelReplicationProcessor.h` | Does the engine processor's work with a registered `ClientReplicationQuery`, so the processing queue no longer asserts (`6d1bd6b`). The engine constructor's setup stays: server only, PostPhysics, game thread. It runs only `UMechSentinelReplicator` itself and logs one error for any other replicator |
| `UMechSentinelReplicator` | `UMassReplicatorBase` | `MechSwarm/Replication/MechSentinelReplicator.h` | Adds its requirements to that query and replicates the sentinels ([[MechSentinel Replication and Multiplayer]]) |
| `UMyHexBridgeSettings` | `UDeveloperSettings` | `Actors/MyHexBridgeSettings.h` | Project Settings > Game > Hex Bridges. The first settings class: `17605e3` added it with the `DeveloperSettings` module and its `DefaultGame.ini` section |
| `UMyHexMinimapSettings` | `UDeveloperSettings` | `Actors/MyHexMinimapSettings.h` | Game > Hex Minimap (`a3513e0`). It has no `DefaultGame.ini` section, so the code defaults apply |
| `UMyMenuSettings` | `UDeveloperSettings` | `UI/Settings/MyMenuSettings.h` | Game > Aura Menu (`c4b51bd`). Its section, with the sound mix, five sound classes and `IMC_PlayerMappings`, came in `5d2fd5b` |
| `UBurrowerSettings` | `UDeveloperSettings` | `Burrower/BurrowerSettings.h` | Game > Burrower (`a414ca9`). `5d5f2bc` added its section and the `/Game/Assets/Enemies/Burrower` cook directory |
| `UAirshipSettings` | `UDeveloperSettings` | `Airship/AirshipSettings.h` | Game > Airship (`e4c98b7`). `90e164b` added its section (`AirshipClass`) and the `/Game/Assets/MyShip/Drivable` cook directory |
| `UMyMatchSettings` | `UDeveloperSettings` | `Match/MyMatchSettings.h` | Game > Match (`1853bc6`). No section, so the code defaults apply |
| `UMyGameUserSettings` | `UGameUserSettings` | `UI/Settings/MyGameUserSettings.h` | The player's own settings in `GameUserSettings.ini`, picked by `GameUserSettingsClassName` in `DefaultEngine.ini` (`c4b51bd`); see [[Redo3 Menus and Settings]] |
| `pt_boot.py` | Python, started by `-ExecCmds` | `Docs/Burrower`, `Docs/Airship` and `Docs/BeamSplash`, each in `scripts/harness/` | Every 0.3 s it runs each `.py` in the clone's `Saved/ClaudeInbox` in one shared namespace and writes the output to `<name>.out`, after loading `pt_guard.py`. The three copies differ only in their paths |
| `_ILUnreal`, `_ILClassProxy`, `_ILInstProxy`, `_ILExporter` | Python classes (`types.ModuleType`, plain objects) | `pt_guard.py`, the same three copies | The `unreal` module the inbox scripts see. `_ILUnreal` hands out `_ILClassProxy` for `MaterialEditingLibrary` and `EditorStaticMeshLibrary`, `_ILExporter` for `Exporter` and `_ILInstProxy` for the `StaticMeshEditorSubsystem`; a blocked call raises an error that says what crashed and what to do instead. The three copies are identical |
| `launch.sh`, `inbox.sh`, `lock.sh`, `quit_and_release.sh` | shell scripts | `scripts/harness/` of each feature | Start the test editor, drive it, take and release the shared lock, and quit; [[#Test harnesses and the shared Unreal lock]] lists each feature's copy |

The material commands are compiled only into editor builds (`#if WITH_EDITOR` wraps each file), so a packaged game has none of them. `UMassReplicationProcessor` stays in the engine: `DefaultMass.ini` only keeps it out of the processing phases, and its comment says to remove both sections once the engine is fixed. The settings classes are read through their class default objects, so a value changed in Project Settings is saved to `DefaultGame.ini` for everyone, while `UMyGameUserSettings` saves per player. `pt_guard.py` blocks four `MaterialEditingLibrary` calls (`get_material_property_input_node`, `get_material_property_input_node_output_name` and the two that delete expressions in a material function), `has_vertex_colors` in `EditorStaticMeshLibrary` and `StaticMeshEditorSubsystem`, and texture exports through `Exporter.run_asset_export_task` and `run_asset_export_tasks`. The airship harness has no `lock.sh`; its `quit_and_release.sh` releases an airship-owned lock itself.

## Renderer settings: Nanite on, dynamic GI off

`[/Script/Engine.RendererSettings]` and `[ConsoleVariables]` in `Config/DefaultEngine.ini` at origin/redo3:

| Line | Setting | Now | Before `82f5399` | Meaning |
|---|---|---|---|---|
| 46 | `r.GenerateMeshDistanceFields` | True | True | unchanged |
| 47 | `r.DynamicGlobalIlluminationMethod` | 0 (None) | 2 (Screen Space GI) | In UE 5.8: 0 None, 1 Lumen, 2 Screen Space GI (deprecated). Lumen GI was not on at any point since the baseline. |
| 48 | `r.ReflectionMethod` | 1 | 1 | Lumen reflections |
| 49 | `r.Shadow.Virtual.Enable` | 1 | 1 | With Nanite on, the sun now uses virtual shadow maps instead of cascades. With Nanite off, 5.8 also turns them off. |
| 52 | `r.Nanite.ProjectEnabled` | True | False (since `dbd916d`, 2026-07-03, before the baseline) | The project-wide Nanite switch |
| 53 | `r.Lumen.FinalGatherMethod` | 0 | not set | added with the GI change |
| 56 | `sg.GlobalIlluminationQuality` | 1 | not set | pinned in `[ConsoleVariables]` |
| 57 | `sg.ReflectionQuality` | 1 | not set | pinned in `[ConsoleVariables]` |

Lines 90 to 93 are older and unchanged: Linux targets `SF_VULKAN_SM5` and `SF_VULKAN_SM6` (the editor runs SM6, which Nanite needs) and `bGenerateNaniteFallbackMeshes=True`.

**The "Where Nanite is disabled" research (2026-10-17 to 10-18).** Talal asked "where have I disabled nanite, in my settings, tell me all the places", then where Lumen had been disabled. A read-only session on Talal's PC searched every config file, saved override, device profile, plugin config, the `.uproject`, the Target and Build files and the user-level UE 5.8 settings. The only Nanite switch was `DefaultEngine.ini:52` `r.Nanite.ProjectEnabled=False`, present since `dbd916d` (2026-07-03, before the baseline) and confirmed in the editor log. Other lines mention Nanite without disabling it: the SM5 and SM6 targets, `bGenerateNaniteFallbackMeshes=True`, and `bBuildNanite=True` in `EditorPerProjectUserSettings.ini` (new meshes import with Nanite). Config precedence was checked too: `Saved/Config` overrides `Default*.ini`, and `ConsoleVariables.ini` and device profiles override both, but none of them set a Nanite cvar. Per-asset Nanite flags were left out of the list: earlier that day the "Overlapping Geometry Collections" thread had turned Nanite off on its 18 new tile prop GCs, which have no fallback mesh, because collapsing props looked like they vanished (see [[Redo3 Hex Tile Props]]).

For Lumen, the first answer wrongly said GI method 2 is Lumen. The thread struck it through and corrected it: in UE 5.8 (`EngineTypes.h:454`) 2 is Screen Space GI, so line 47 is what kept Lumen GI off, and the log shows the SSGI deprecation warning. The thread also noted that `r.ReflectionMethod=1` gives Lumen reflections, which are meant to be used with Lumen GI.

**When Nanite went on.** The dates come from three sources, and they do not give one clean switch-on:

- After the research, Talal turned Nanite on by hand, uncommitted. The lag report dates the change to `DefaultEngine.ini` at 2026-10-22 00:21 UTC, and the worse frame times of 10-22 coincided with it.
- The LOD analysis of 10-24 describes the project with Nanite disabled.
- The ArtStation material thread switched it on for the Nanite snow displacement on the bottom pillars. [[Redo3 Hex Look and Atmosphere]] dates that to 2026-11-01.

`82f5399` commits the final state. Its message gives the reasons: Nanite for the bottom pillars' snow displacement, virtual shadow maps for the sun as a result, and GI from Screen Space (2) to None (0).

Side effects that other pages cover:

- Meshes that already had Nanite on started rendering as Nanite, and the ink lines flooded or vanished until their WorldPosition nodes were made camera-relative without offsets. See [[Redo3 Hex Look and Atmosphere]].
- The pinned `sg.*` values mean the Options menu cannot change GI or reflection quality. See [[Redo3 Menus and Settings]].

## Vulkan: the swapchain crash and the VRAM eviction slowdown

The editor runs on Linux under X11 with the i3 window manager, on an RTX 4060 with 8 GB. `e5d0fec` adds a new `[SystemSettings]` section at the end of `Config/DefaultEngine.ini`, with a comment above each workaround (one comment covers both pool settings):

| Line | Setting | Why |
|---|---|---|
| 141 | `r.Vulkan.KeepSwapChain=0` | Recreating the swapchain while the window is hidden hit `check(RecreateInfo.Surface == nullptr)` in `FVulkanViewport::RecreateSwapchain` (`VulkanViewport.cpp:351`). Destroying the old swapchain and surface, instead of passing them on to the new one, avoids that path. |
| 144 | `r.Vulkan.EvictionLimitPercentage=100` | Past 70% VRAM the Vulkan RHI puts every new texture in system RAM and only stops below 42%, so a second PIE ran 2.5 to 4x slower until an editor restart. At 100 a texture moves only on a real allocation failure. |
| 146 | `r.Streaming.PoolSize=500` | Texture streaming pool down from the 1000 MB that Epic scalability sets |
| 147 | `r.RenderTargetPoolMin=100` | Render target pool cache down from the default 400 MB |

**Swapchain crash (2026-10-18).** The "Rocks and ruins on hex tiles" thread traced editor crashes to that assert. It happened when i3 hid the editor window, for example on a workspace switch. The thread suggested `r.Vulkan.KeepSwapChain=0` in `[SystemSettings]` but did not commit it.

**Second-run lag (2026-10-22 to 10-23).** Talal asked why PIE keeps lagging after the first run, suspecting that the bottom bridge GCs were too heavy. The "CPU profile during play" thread logged VRAM live over several PIE runs and read the engine source:

```mermaid
flowchart TD
    A["New ordinary texture or streamed mip"] --> B{"VRAM used above r.Vulkan.EvictionLimitPercentage (default 70)?"}
    B -- "no" --> C["Allocate in device memory"]
    B -- "yes" --> D["Redirect on: place it in system RAM, GPU reads it over PCIe"]
    D --> E{"VRAM below 70% x RenableLimit 60%, about 42%?"}
    E -- "no, the idle editor never gets that low" --> D
    E -- "yes" --> C
    F["e5d0fec sets the limit to 100: system RAM only on a real allocation failure"] -.-> B
```

- The idle editor uses 3.9 to 4.3 GB. PIE adds about 2.5 GB within 2 to 6 s and reaches 6.7 to 6.9 GB, against a 6,919 MB Vulkan budget for heap 0.
- Stopping PIE gives back only part of it, so the redirect stays on, and the next PIE loads its textures into system RAM. Resources already in system RAM never move back. Only an editor restart resets it.
- The engine code was verified (`VulkanMemory.cpp` lines 2980 to 3008). That the redirect caused the lag was an inference, until Talal ran `r.Vulkan.EvictionLimitPercentage 100` and confirmed it.

The evidence table from `PIE_Second_Run_Lag_2026-10-23.md`, frame time for the same content with nothing changed between runs:

| Editor session | PIE 1 | PIE 2 |
|---|---|---|
| 12.21.55 | 47 ms | 127 ms |
| 14.57.10 | 35 ms | 137 ms |
| 23.21.07 | 35 ms | 163 ms |
| 23.37.45 | 66 ms | 168 ms |
| 23.47.06 (no bridges at all) | 52 ms | 217 ms |

PIE 2 used less VRAM than PIE 1 (6.06 to 6.33 GB against 6.82 to 6.89 GB) and logged no allocation failures. That is what happens when new textures go to system RAM. The bridges were ruled out as the VRAM cause: with both bridge classes set to None, PIE 2 still ran at 217 ms. The stone bridge GCs cost frame time instead: a median 25 m bridge collapse spawns about 87 GC actors and about 8.9M non-Nanite triangles, 72% of them from the depth rocks. That is covered on [[Redo3 Hex Bridges]].

After Talal said "Yes add all the variables to the ini", the thread added the eviction and pool cvars to Talal's `DefaultEngine.ini`, uncommitted. `e5d0fec` commits them together with the swapchain workaround.

## CPU profiling during play

Talal asked to "run cpu profiler when i Next play in editor and list the top events during gameplay taking the most computation". A session on Talal's PC started a CPU trace through the editor's trace control port, with the channels cpu, frame, bookmark, log and region. The traces are stored in `~/UnrealEngine/UnrealTrace/Store/001/`, and the thread analysed them with headless Unreal Insights. The three reports are in the shared folder ([[Redo3 Files - Profiling Reports]]).

**Profile 1, 2026-10-20** (`PIE_CPU_Profile_2026-10-20.md`): one listen-server PIE in StartupMap, 207 s long with 3,445 frames. The game thread averaged 60.8 ms per frame (median 45.7 ms, 248 frames over 100 ms).

| Game thread cost | ms per frame | What it is |
|---|---|---|
| Waiting on Chaos physics (`TG_EndPhysics`) | 17.3 | Tracks the live debris GC count: about 160 live, none settle in their 6 s life |
| Waiting on the render thread | 6.6 | Render-bound |
| `HexPillarRbd` falling pillars | 6.4 | About 82 live, 23 kinematic bodies each |
| `FTimerManager_Tick` | 2.7 | Mostly `AMyHexPlatform` timers (tile activation) |
| `UMassEntityEditorSubsystem::Tick` | 1.7 | Editor only |
| Runtime PCG | 1.6 | Small on average, but the worst hitches (up to 466 ms from Spawn Actor batches) |

PCG Static Mesh Spawners creating collision bodies cost 2.3 s in total, and the wooden bridge cubes alone cost 1.2 s. The report ends with fixes, with file and line references. The main ones are a shorter `BrokenPropLifeSpan` with removal settings for the debris GCs, cheaper falling pillars, no collision on the bridge cubes and snow mounds, and no second `BuildHexGrid` in `OnConstruction`.

**Profile 2, 2026-10-23** (`PIE_CPU_Profile_2026-10-23.md`): 109 s with 595 frames, 184 ms per frame on average and rising to about 450 ms by the end. This run was GPU-memory bound. The render thread was stuck in Vulkan allocation (`CreatePlacedResource` 29.3 s, `vkAllocateMemory` 29.0 s on the foreground workers), and the log has 378 "Failed to allocate Device Memory" warnings. The warnings start in the 12:00 editor session on 2026-10-22. Pillar and debris costs cannot be compared with profile 1, because only 114 tiles collapsed against about 4,000. The report notes that none of the 10-20 fixes were in the code yet.

**The 07:11 crash on 2026-10-23** happened on editor shutdown, while the Dataflow editor tab for `GC_Bridge2_Span_01_W` was closing. The assert is `HostedAssetEditorToolkit.IsValid()` at `SStandaloneAssetEditorToolkitHost.cpp:330`, inside `FDataflowEditorToolkit` teardown. It is an engine bug and nothing was lost. The workaround is to close GC editor tabs before quitting.

**Interim advice from the thread:** restart the editor between test runs or use Standalone Game, close Firefox, use Scalability High, and play in a 1920x1080 window instead of the 5120x1440 viewport.

**The LOD question (2026-10-24).** The far-break thread measured a StartupMap playtest at about 64 ms GPU-bound, with 175 platforms and about 96k instances. Hiding every instanced mesh saved about 40 ms, and HLOD cannot work for runtime PCG platforms ([[Redo3 Artifact - Hex platforms - LODs vs switching instances off]]). Its optimisation pass roughly halved GPU time, from 60-68 ms to 33-36 ms (see [[Redo3 Hex Pillars and Breaking]]). The same thread found that DPMS screen blanking after 10 minutes made the graphics driver drop Unreal's GPU and crash the editor. The fix was `xset s off -dpms` while the editor runs, with the 600 s timeout restored afterwards.

## Editor console commands for scripted material edits

`ce1125d` adds two editor-only source files (all code inside `#if WITH_EDITOR`). The commands fill gaps in the UE 5.8 Python material API. A script runs a command, then saves the asset.

| Command | Arguments | What it does |
|---|---|---|
| `Aura.ClearConnectedRootConstants` | `<MaterialPath>...` | Clears `UseConstant` on every connected root input: BaseColor, Metallic, Specular, Roughness, Normal, EmissiveColor, Opacity, OpacityMask, SubsurfaceColor, AmbientOcclusion, Refraction. Then `PreEditChange`, `PostEditChange` (which recompiles) and `MarkPackageDirty`, and it logs what it cleared. |
| `Aura.MatAddComment` | `<AssetPath> <X> <Y> <SizeX> <SizeY> <RRGGBB> <Text...>` | Adds a real comment box (font size 20) |
| `Aura.MatClearComments` | `<AssetPath>...` | Removes every comment box |
| `Aura.MatResizeComment` | `<AssetPath> <X> <Y> <SizeX> <SizeY> <TextPrefix...>` | Moves and resizes the comment boxes whose text starts with the prefix, for example to grow a section box around new nodes |
| `Aura.MatLinkReroutes` | `<AssetPath>...` | Links each named reroute usage whose Desc is `reroute:<Name>` to the declaration called `<Name>`, then clears the Desc. It logs linked, declarations and missing. |
| `Aura.MatSetAttributeInput` | `<MaterialPath> <SetNodeName> <Attribute> [<Source> [<OutputIndex>]]` | Adds the pin for `<Attribute>` (an `EMaterialProperty` name without `MP_`) to a Set Material Attributes node with `CreateOrGetInputAttribute`, and can connect an expression to it by object name |
| `Aura.MatSetRootPos` | `<MaterialPath> <X> <Y>` | Moves the material's root node (`EditorX`, `EditorY`). It changes layout data only, so there is no `PostEditChange` and nothing recompiles. |

**Why each one exists** (from the file headers and the threads):

- **Stale inline constants.** The material editor stores an inline constant (`UseConstant`) on every unconnected output pin when a material is saved. If that pin is wired later from outside the material editor (MaterialEditingLibrary or the MCP tools), the constant wins over the wire. That is why `M_MasterMechDissolve` (the masked copy of `M_MasterMech` used for the mech's death) ignored its opacity mask and showed no disintegration glow. The fix came from the "Beam and gunshot Niagara effects" thread ([[Redo3 Beam and Gun FX]], [[Redo3 Mech Character]]).
- **Comment boxes.** `MaterialEditingLibrary.create_material_expression` puts a comment into the expression list instead of the comment list, and `SizeX` and `SizeY` are not exposed, so a script cannot make a real comment box.
- **Named reroutes.** `NamedRerouteUsage::Declaration` is not exposed, so a script cannot point a usage at its declaration.
- **Set Material Attributes pins.** The node only adds the pin for a new `AttributeSetTypes` entry while a material editor shows it.
- **Root node position.** `UMaterial::EditorX` and `EditorY` are plain `UPROPERTY()`s that Python cannot read or write, and the editor refuses the console SET command.

The six `Aura.Mat*` commands came from the "Fix and extend the hex ink lines" thread (2026-10-25 to 11-06), whose rules from Talal included using comment boxes and named reroutes. The four comment and reroute commands also run on material functions: a shared loader returns the expression collection of either a `UMaterial` or a `UMaterialFunction`. `MatSetAttributeInput` and `MatSetRootPos` load only a `UMaterial`. A shared finish step calls `PreEditChange`, `PostEditChange` and `MarkPackageDirty` for five of the six; `MatSetRootPos` skips it and only calls `Modify` and `MarkPackageDirty`. That thread also hit two editor crashes from Python calls: a SIGSEGV in `UMaterialEditingLibrary::GetMaterialPropertyInputNode`, and an assert on a PNG export of an EXR. Its script `pt_guard.py` blocks both calls. It first lived only on Talal's PC; since `5d5f2bc` copies of it, with more blocked calls, are committed with the PIE harnesses (`Docs/Burrower/scripts/harness/pt_guard.py` and the airship and beam splash copies). A crash watchdog relaunched the editor and was paused whenever Talal used it.

## Plugins, modules and Mass config

Plugins enabled in `Aura.uproject` since the baseline:

| Plugin | Commit | Why |
|---|---|---|
| `AllToolsets` | `9c04634` (Talal, 2026-10-04) | Added together with `ModelContextProtocol` in a commit named for the beam FX and the graffiti menu |
| `ModelContextProtocol` | `9c04634` | The editor's MCP server, which the threads on Talal's PC used to drive Unreal |
| `MassGameplay` | `8dce75b` (2026-11-15 14:14) | Mass modules for the Mech Sentinel swarm ([[MechSentinel Index]]) |
| `PCGNiagaraInterop` | `cd6db8b` (2026-11-15 batch) | PCG and Niagara data exchange. No thread records a graph that uses it ([[Redo3 Hex Platform PCG]]). |

`ControlRigDynamics` was already on at the baseline. The Burrower added `ControlRigPhysics` (`a414ca9`, merged in PR #8, [[Redo3 Burrower]]).

`Source/Aura/Aura.Build.cs` dependencies added since the baseline:

| Module | Commit | For |
|---|---|---|
| `DeveloperSettings` (private) | `17605e3` (Talal, 2026-10-03) | `UMyHexBridgeSettings`, added in the same commit, and the later settings classes `UMyHexMinimapSettings` and `UMyMenuSettings` |
| `NetCore` (private) | `12423b1` (Talal, 2026-10-08) | `SerializePackedVector` in `GA_GrappleSwing2` |
| `GeometryCollectionEngine`, `Chaos` (private) | `379dc3b` (Talal, 2026-10-16) | Tile props that break into Geometry Collections |
| `Slate`, `SlateCore`, `EngineSettings` (private) | `c4b51bd` (2026-10-30) | MainMenu3 |
| `CoreOnline` (private) | `f2ddd92` (2026-10-30) | The clang build fix for MainMenu3 |
| `MassEntity`, `MassCore`, `MassCommon`, `MassSpawner`, `MassSimulation`, `MassLOD`, `MassReplication` (public) | `8dce75b` | The swarm code in `Source/Aura/*/MechSwarm` |

The Burrower added `AIModule` (private, `a414ca9`, merged in PR #8). The airship added `ControlRig`, `RigVM` and `PhysicsCore` (private, `e4c98b7`, merged in PR #16): its anim instance writes `CR_Airship`'s rig variables, and the hull has its own physical material.

`Config/DefaultMass.ini` is new (`6d1bd6b`, 2026-11-15 21:30). The UE 5.8.2 `UMassReplicationProcessor` runs a query it never registered, and the Mass processing queue (`mass.UseProcessingQueue`, on by default) asserts on that as soon as a client connects. The file sets `bAutoRegisterWithProcessingPhases=False` on `/Script/MassReplication.MassReplicationProcessor` and `True` on `/Script/Aura.MechSentinelReplicationProcessor`, which does the same work with a registered query. Its comment says to remove both sections once the engine is fixed. See [[MechSentinel Replication and Multiplayer]].

## Repo hygiene: ignored packs, StartupMap and the asset preview scene

**Fab packs (`cedd511`, 2026-10-18 12:02).** The "Unpushed commits count" thread found about 4.3 GB of AncientTechCity and FrozenNorseEnvironment content in the working copy, on top of about 6 GB of LFS. The repository is public, and Fab content may not be redistributed. Talal said "just add to gitignore". The new `.gitignore` block:

```text
# Fab/marketplace packs: reimport from Fab, never pushed (public repo)
/Content/Assets/AncientTechCity/
/Content/FrozenNorseEnvironment/
```

The ice cliff and rock props use materials from these packs, so a fresh clone needs both packs reimported from Fab. Earlier, the "Overlapping Geometry Collections" thread had raised the same problem: the new props needed the FrozenNorse materials (about 556 MB), so they had to be copied into Props or the pack pushed. The separate clone the swarm thread used for PR #7 lacked both packs and showed about 323 load errors (see [[MechSentinel Index]]).

**StartupMap commits.** `Content/Maps/StartupMap.umap` is binary and is saved by almost every system. Two of its commits are on this page:

- `b9a224f` (2026-10-10 11:28) is only StartupMap. The "Hex platform and bridge minimap" thread committed it with Talal's other local work, in the 11:28 group `ab6e9c4`..`b9a224f`.
- `7a178e9` (2026-10-18 11:59) is StartupMap plus one change in `Config/DefaultEditor.ini`: `bShowEnvironment` goes from False to True in the Epic Headquarters asset preview profile, so the asset editors' preview scene shows its environment cubemap. It was one of the 8 new topic commits from the "Unpushed commits count" thread.

Later StartupMap saves belong to other pages: `32a308e` (the V2.1 ice look, fog floor and test placements of the airship and air explosion, [[Redo3 Hex Look and Atmosphere]]) and `99ab259` (one path lane for the swarm, [[MechSentinel Index]]).

**Asset preview environment (`cd6db8b`).** The 2026-11-15 batch sets `bShowEnvironment` back to False in the same profile, which undoes `7a178e9`. `DefaultEditor.ini` has no net change since the baseline. The same commit enables `PCGNiagaraInterop`.

**What stayed out of git.** The push thread left 49 backup and test copies untracked: `Content/Backups`, `_ClaudeBackups`, files named `*_Before*` and `_Verify` copies. `SourceArt/MechSentinel/.gitattributes` turns LFS off for its PNG and FBX files, which are about 5 MB in total, because the cloud session that made them could not reach the LFS server. `SourceArt/MechSentinel/.gitignore` ignores `__pycache__/` and `*.blend1`.

## Stray copy files in Source/Aura

Four copies are tracked in the source tree. Their extensions keep them out of the build:

| File | Since | Note |
|---|---|---|
| `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing2 (copy).cpp.bakup` | Talal's `808d60c` (2026-10-16) | 1,730 lines, against 1,886 in the current `GA_GrappleSwing2.cpp` |
| `Source/Aura/Public/AbilitySystem/Abilities/GA_GrappleSwing2 (copy).h.backup` | `808d60c` | 817 lines, against 842 in the current header |
| `Source/Aura/Private/EOS/MultiplayerSessionsSubsystem (copy).cpp.Disabled` | before the baseline | |
| `Source/Aura/Public/EOS/MultiplayerSessionsSubsystem (copy).h.disabled` | before the baseline | |

On 10-10 the minimap thread's merge into redo3 was blocked by untracked older `GA_GrappleSwing2.cpp/.h` copies, which it moved to `~/premerge`. The tracked copies arrived later, with Talal's own commit `808d60c`.

## Assets made outside Unreal

### SM_Airship from Blender, through Blender MCP

This section covers the Blender MCP setup and the static ship of 2026-10-30 and 10-31. The rig, the deck props, the turrets and the round 3 detail that followed from 2026-11-22 are on [[Redo3 Airship Model and Rig]], and the static ship's working files (blockouts, hull sheets, comic ink passes, UV layouts, comparisons with the concept) are in [[Redo3 Files - Airship]].

Talal asked to "download everything needed to set up mcp with blender on my PC and set it up", then to "model a game ready asset" from Leo Li's yellow sky-pirate airship on Pinterest, and added "Don't make procedural material in blender, make textures that can be imported in unreal".

**Setup (2026-10-30):**

- Blender 4.5.3, found in OldDownloads.
- uv 0.13.6, installed into `~/.local/bin` (no sudo).
- The blender-mcp addon (now published as mcp-for-blender 2.2.6), installed and enabled after the Blender prefs were backed up.
- The MCP server registered with Claude Code at user scope with `DISABLE_TELEMETRY=true`, and later `blender` added to PATH.

The addon starts its server when Blender opens. Claude Code connects through uv to read the scene and run Python inside the open Blender.

**Modelling (10-30 to 10-31),** in `/mnt/new_partition/BlenderProjects/StylizedAirship`:

- A 12-part blockout (about 31k triangles), a critique round with three reviewers, then Talal's edits: cabin and keel removed, four lift thrusters added.
- Three hull concept sheets (A, B, C), after which Talal edited the mesh by hand.
- A balloon cluster that Talal later removed, a rusted steampunk pass, and comic ink textures.
- A line-art shader, then a UV overlap fix: every face got its own UV space, and coverage of the 4K map fell from about 59% to 46%.
- The final comic ink line set: navy outlines heavier on the shadow side, solid black in deep gaps, tapered hatching.

Before each change the session saved a backup `.blend`.

**Export and import.** `StylizedAirship/export/` holds `SM_Airship.fbx` (69k triangles, 8 UCX collision hulls), the two comic textures and `README_Unreal.txt`. A background Unreal process imported them into `/Game/Assets/MyShip`, so Talal's open editor was not touched. The ship comes in about 52 m long with the bow along +X. `b895169` commits:

- `SM_Airship`
- `M_Airship`: lit, `T_Airship_ComicLines` in Base Color, roughness 0.9
- `T_Airship_ComicLines` and `T_Airship_ComicMask` (mask settings)

StartupMap places the ship as a test placement. After PR #16 merged on 2026-11-23 a drivable ship was also saved in StartupMap, 37 m in front of the spawn: `BP_AirshipPawn` uses this `SM_Airship` as its simulated hull and `SK_Airship` as its visual ([[Redo3 Airship Flight and Controls]]).

### AirExplo_ftc from Houdini

`02703a2` adds `Content/Assets/Effects/AirExplosion/AirExplo_ftc`, a Nanite static mesh of 2.57M triangles exported from Talal's `HexPillarSetup` Houdini scene. Its material `M_AirExplo` is unlit and masked, on the VFXASandbox texture `TX_Plume_Noise` (`Content/VFXASandbox/VFX/01_FireExplosion/Textures`). `PS_Fire_Explosion_Niagara` in the same pack was only recompiled and resaved. StartupMap places the explosion. No thread records this work. It came in with Talal's local changes.

### Mech Sentinel source art

`SourceArt/MechSentinel/` (from `d1b8b03`, 2026-11-15 14:27, with scripts added up to 2026-11-21) was the first `SourceArt` folder on redo3. It contains:

- `build_mech_sentinel.py` with `mech_sentinel_common.py`, `mech_sentinel_head.py` and `mech_sentinel_tentacle.py`. They build every mesh procedurally in Blender, export one FBX per asset to `Export/`, check them, save `MechSentinel.blend` and render `Previews/`.
- `Export/SM_MechSentinel_Head`, `_Far`, `_Tentacle` and `_TentacleTip` FBX files.
- `Previews/`: `hero.png`, `swarm.png`, `head_threequarter.png`, `far_lod.png`, `tentacle.png`.
- Editor scripts: `ue_import_mech_sentinel.py`, `ue_setup_mech_sentinel_demo.py`, `ue_setup_mech_sentinel_startup.py` and `ue_update_mech_sentinel_buff_visuals.py`.

The model is described on [[MechSentinel Representation and Visuals#The sentinel model]] and the scripts on [[MechSentinel Setup and Debugging]].

### The other SourceArt folders

| Folder | First commit | Files | What | Page |
|---|---|---|---|---|
| `SourceArt/Burrower/` | `7fa2585`, 2026-11-21 16:45 | 3 | `Burrower_UE.fbx`, `Burrower_rig_info.json` and a `.gitattributes` | [[Redo3 Burrower]] |
| `SourceArt/Airship/` | `ae99560`, 2026-11-23 01:26 | 135 | `SK_Airship.fbx` and a test animation, the turret meshes, the round 3 meshes and LODs in `r3/`, and the headless Blender scripts that rebuild and check the rig and the detail | [[Redo3 Airship Model and Rig]] |

## Test harnesses and the shared Unreal lock

From 2026-11-21 several threads needed Unreal on Talal's PC at the same time: the sentinel swarm, the Burrower, the double jump, the airship and the small-platform destruction threads. One editor can grow to 14 to 16 GB of memory, so they shared the PC with a few rules.

- **The lock.** A thread takes the lock directory `/mnt/new_partition/UnrealProjects/.ue_lock` (owner file inside) before it starts an editor, and writes takes and releases to `.ue_lock_log`. On 2026-11-22 Talal asked to "make all the working threads coordinate with the editor and in general", and the coordinator told the working threads to run one Unreal editor at a time through the lock. After the coordinator saw release lines with no matching take, the Burrower thread added `Docs/Burrower/scripts/harness/lock.sh` (`4c724ee`), which logs both and releases only a lock that it owns.
- **Clones.** Talal's `AuraRedo3` had uncommitted edits, so the Burrower thread worked in `/mnt/new_partition/UnrealProjects/_BurrowerWork` (LFS objects hard-linked from AuraRedo3), the airship and matches work ran in `_AirshipWork`, and each beam splash round in `_BeamSplashWork`. Talal's own copy was only updated when a PR merged, after a backup.
- **The inbox.** Each harness has a `launch.sh` that starts a test editor on its clone with `pt_boot.py` (the airship and beam splash ones without the MCP server, because Talal's own editor may hold port 8000). Every 0.3 s `pt_boot.py` runs each Python file in the clone's `Saved/ClaudeInbox` and writes its output to a `.out` file; it also loads `pt_guard.py`. `inbox.sh <name> <script> [timeout]` drops a script into the inbox and prints that output, so a thread drives the editor from the shell.
- **Memory cap.** The Niagara editing calls leak about 25 MB each, and the turret effects script crashed the test editor twice on 2026-11-25. Since then the airship harness runs the test editor under a 13 GB memory cap (`launch.sh`, from `ea3b3a1`; the beam splash harness copies it).
- **PIE harnesses.** Each feature thread committed its editor scripts and the harness that drives PIE, with the results:

| Folder | Harness | Results | Page |
|---|---|---|---|
| `Docs/Burrower/scripts` | `pie/bw_pie_test.py` with run configs (turns, landing, orbit, orbit_player and others); `harness/` with `launch.sh`, `inbox.sh`, `lock.sh` and `quit_and_release.sh` (first committed in `5d5f2bc`) | `pie/README.md` (the checks and their results; `EDITOR_SESSION.md` is the work order) | [[Redo3 Burrower]] |
| `Docs/Airship/scripts/ue`, `Docs/Airship/scripts/harness` | `as_00` to `as_96` (first committed in `8f01bca`); `as_50` for the control schemes; `as_70` to `as_80` for matches and the lobby | `Docs/Airship/reports`, `round2`, `round3` | [[Redo3 Airship Flight and Controls]], [[Redo3 Matches and Lobby]] |
| `Docs/Airship/controls/sims` | the offline flight bench (`d91215e`), a Python copy of the flight model calibrated against PIE | `controls/RESULTS.md` | [[Redo3 Airship Flight and Controls]] |
| `Docs/BeamSplash/scripts` | `pie/bs_pie.py`, with the harness shell scripts copied from the airship harness (`b06b7e9`) | `PIE_RESULTS.md`, `media` | [[Redo3 Beam Splash]] |

Two harness problems looked like game bugs at first: "the host's gun hits nothing" was the harness sending both players' clicks to one window, and the test players who kept dying in the Burrower orbit runs were being killed by the sentinel swarm, so that harness keeps them alive.

## Housekeeping on Talal's PC

**Unpushed commits count (2026-10-18).** "how many commits are there, that have not been pushed yet": 0, because redo3 matched origin/redo3 after a fetch, but there was about 4.8 GB of uncommitted work. Then "commit and push with proper comments all the work, break into parts if necessary". The thread put 17 commits on redo3. 9 came from an earlier thread branch and were kept as they were, and 8 were new topic commits at 11:59, ending with `7a178e9`. `cedd511` followed at 12:02. The working tree was clean at the end.

**Push local changes to GitHub (2026-11-15 to 11-21).** About 440 changed files in `/mnt/new_partition/UnrealProjects/AuraRedo3` were sorted by system.

- **Old branches first.** Three Claude branches that had never been merged locally went in first: `a22e41b` (MainMenu3, PR #2), `8874616` (tile props 3) and `69cdf95` (pillar turn).
- **Topic commits.** Then came 31 commits, all stamped 2026-11-15 14:18 +0800, from `9dd0d5d` to `32a308e`. Six of them are on this page.
- **Code comments.** It added 9 code comments and fixed one that named a function that does not exist.
- **The push.** Binary files went through Git LFS (308 objects, 288 MB). The thread pushed `claude/project-thread-weyt5l` and, after Talal agreed to the licence questions, the glacier textures as `1e23b9d`. redo3 on GitHub was then fast-forwarded to that head.

See [[Redo3 Branches and PRs]].

**Keeping the PC awake (2026-11-21).**

- **First block.** Talal asked to "block sleep until tasks done" while the swarm and Burrower threads worked. One thread started a `systemd-inhibit` block for sleep and idle, listed as "Claude (MechMania)", PID 33142. No permanent power settings were changed.
- **After the reboot.** The PC rebooted at about 11:47 UTC, which ended the block. A second thread started a new one, PID 14859, that blocks suspend, idle sleep and the lid switch. `kill 14859` releases it.
- **The screen still blanks.** It blanks after 10 minutes, which does not stop running work.

**Keeping the PC awake, 3rd and 4th times (2026-11-22 to 11-28).**

- **After the 11-22 restart.** At 15:38 Talal wrote "block sleep again and make all the working threads coordinate with the editor and in general". A Remote Control session started a `systemd-inhibit` block for sleep and idle as PID 22946 at 15:40. After another restart at 21:42 it started a new one, PID 11104.
- **For the beam splash and airship work (11-24).** At 20:22 a new block, PID 27637, covered sleep, idle and the lid, with a 24 h safety ceiling.
- **As a user service (11-25).** The block stopped when the Claude app restarted, so at 07:54 it was started again as a systemd user service, `claude-keepawake` (PID 114422), which survives app restarts. It was released at 13:39 because the airship work was paused for the usage limit.
- **Until all threads were done (11-27 to 11-28).** PID 14768 started on 11-27 at 10:01 with a 48 h limit. After a PC restart on 11-28 at 16:52 it was started again as PID 36869, also with a 48 h limit, to stay on until the airship detailing and PR B tests finished.
- **A restart ends every block.** That is why each thread had to start a new one.

**Other fixes on the PC that the threads made or advised:**

- **Disk full (10-17 to 10-18).** The build failure Talal pasted (`ENOSPC`) was a full 98 GB root disk. Two Ubuntu apport core dumps of UnrealEditor (15.3 GB and 8.2 GB) in `/var/lib/apport/coredump` filled it. The thread gave the `sudo rm` command and `sudo systemctl disable --now apport`, plus `systemctl mask apport` and `enabled=0` in `/etc/default/apport` so that upgrades do not turn it back on. The dumps belong to root, so Talal had to delete them.
- **Screen blanking.** `xset s off -dpms` while the editor runs (see the profiling section).
- **Blender workspace.** An i3 rule, `assign [class="(?i)^blender"] workspace 1`, keeps Blender off the Unreal capture workspace. It was added by the ArtStation material thread, with a backup at `~/.config/i3/config.bak-before-blender-assign`.
- **Editor memory.** One editor was shared by several threads. An earlier out-of-memory kill happened at 14.6 GB, and the beam thread saw the editor at 13.6 to 14.6 GB with PC freezes on 10-22. The rule after that was small batches with saves, and a restart before every capture.
- **Unreal lock.** On 11-21 the swarm and Burrower threads shared Unreal through a lock directory, `/mnt/new_partition/UnrealProjects/.ue_lock`.

## How it changed

- **2026-10-04** (context): Talal's `9c04634` enables `AllToolsets` and `ModelContextProtocol`, the editor MCP server that later threads use.
- **2026-10-10 11:28** `b9a224f`: Update StartupMap. The minimap thread committed it with Talal's other local work.
- **2026-10-13 to 11-01**: the "Beam and gunshot Niagara effects" thread writes `Aura.ClearConnectedRootConstants` for `M_MasterMechDissolve` on Talal's PC (uncommitted; the exact day is not recorded).
- **2026-10-17 to 10-18**: the "Where Nanite is disabled" research. Nanite was off at `DefaultEngine.ini:52`, and Lumen GI was off at line 47 (method 2 is SSGI, after a wrong first answer that was struck through). The `ENOSPC` build failure was a disk full of apport core dumps. No project files were changed.
- **2026-10-18**: the "Rocks and ruins on hex tiles" thread explains the Vulkan swapchain assert and suggests `r.Vulkan.KeepSwapChain=0` (uncommitted).
- **2026-10-18 11:59** `7a178e9`: Update StartupMap, and show the environment in the asset preview scene (`bShowEnvironment=True`).
- **2026-10-18 12:02** `cedd511`: ignore the AncientTechCity and FrozenNorseEnvironment packs (4.3 GB of Fab content in a public repo).
- **2026-10-20**: first CPU profile, 60.8 ms per frame, physics and debris bound.
- **2026-10-22**: Talal's uncommitted switch to Nanite on. Vulkan allocation failures start in the 12:00 editor session.
- **2026-10-23**: second CPU profile, 184 ms per frame and GPU-memory bound. The second-run lag report explains the VRAM eviction redirect, and Talal confirms it with `r.Vulkan.EvictionLimitPercentage 100`. The 07:11 crash is the Dataflow editor teardown assert. The eviction and pool cvars go into Talal's `DefaultEngine.ini` (uncommitted).
- **2026-10-24 to 10-25**: the LOD analysis (Nanite off at that point) and the optimisation pass, with GPU time roughly halved. The DPMS crash is found and avoided with `xset`.
- **2026-10-25 to 11-06**: the "Fix and extend the hex ink lines" thread writes the six `Aura.Mat*` commands and uses them on its materials (uncommitted).
- **2026-10-30 to 10-31**: Blender MCP is set up and the airship is modelled, then imported into `/Game/Assets/MyShip` on 10-31 (uncommitted).
- **About 2026-11-01**: Nanite on for the bottom pillar snow displacement (dated on [[Redo3 Hex Look and Atmosphere]]).
- **2026-11-15 14:14** `8dce75b` (swarm, context): `MassGameplay` and the public Mass modules.
- **2026-11-15 14:18**, the batch of Talal's local work from about 10-18 to 11-15:
  - `e5d0fec`: the Vulkan `[SystemSettings]`. The swapchain workaround was suggested on 10-18 and the eviction and pool cvars were added on 10-23.
  - `ce1125d`: `AuraMaterialFixCommand.cpp` and `AuraMaterialGraphCommands.cpp`, from the beam and ink-line threads.
  - `02703a2`: `AirExplo_ftc` and `M_AirExplo` from Houdini, with `PS_Fire_Explosion_Niagara` resaved.
  - `b895169`: `SM_Airship`, `M_Airship` and the two comic textures, from the 10-30 to 10-31 airship work.
  - `82f5399`: Nanite on, GI method 2 to 0, `r.Lumen.FinalGatherMethod=0`, and `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality` pinned at 1.
  - `cd6db8b`: `PCGNiagaraInterop` enabled, and `bShowEnvironment` back to False, undoing `7a178e9`.
- **2026-11-15 14:27** `d1b8b03` (swarm, context): the Mech Sentinel source art in `SourceArt/MechSentinel`.
- **2026-11-15 15:09** `1e23b9d` (context): the glacier textures, the push thread's last commit. redo3 on GitHub is fast-forwarded to it.
- **2026-11-15 21:30** `6d1bd6b` (swarm, context): `Config/DefaultMass.ini`.
- **2026-11-21 16:45** `a414ca9` (Burrower, context): `AIModule` in `Aura.Build.cs`, and `7fa2585` adds `SourceArt/Burrower`. The swarm and Burrower threads start sharing Unreal through `.ue_lock`.
- **2026-11-21**: the sleep blocks, PID 33142 and then PID 14859 after the reboot.
- **2026-11-22 00:45** `5d5f2bc` (Burrower, context): the first committed harness, `Docs/Burrower/scripts/harness` (`launch.sh`, `inbox.sh`, `pt_boot.py`, `pt_guard.py`) and `pie/bw_pie_test.py`.
- **2026-11-22 06:47** `dbdf818` (Burrower, context): `inbox.sh` never leaves a request behind, after a stale quit request ran at a later editor start.
- **2026-11-22 15:40**: a new sleep block, PID 22946, after the restart. The coordinator tells the working threads to run one editor at a time through the lock. After another restart at 21:42, PID 11104.
- **2026-11-22 18:10** `4c724ee` (Burrower, context): `lock.sh`, with logged takes and releases and an owner-checked release.
- **2026-11-23 01:26** `e4c98b7` (airship, context): `ControlRig`, `RigVM` and `PhysicsCore` in `Aura.Build.cs`. `ae99560` adds `SourceArt/Airship`, `8f01bca` the airship editor scripts and PIE harness, and `90e164b` adds `[/Script/Aura.AirshipSettings]` and the `/Game/Assets/MyShip/Drivable` cook directory to `DefaultGame.ini`.
- **2026-11-23 10:35** `d91215e` (airship, context): the offline flight bench in `Docs/Airship/controls/sims`.
- **2026-11-24 20:22**: sleep block PID 27637 for the beam splash and airship work.
- **2026-11-25**: the block moves into the `claude-keepawake` user service at 07:54 and is released at 13:39. The airship harness starts running the test editor under a 13 GB memory cap (`ea3b3a1`, 13:39).
- **2026-11-27 10:01 and 11-28 16:52**: sleep blocks PID 14768 and, after a restart, PID 36869, each with a 48 h limit.
- **2026-11-29 12:00** `b06b7e9` (beam splash, context): the beam splash PIE harness and results in `Docs/BeamSplash`.
- **2026-11-29 15:36** `34c1bf8` (beam splash, context): the harness reads the arc particles through a sim cache, because UE 5.8 dropped `GetNiagaraParticlePositions_DebugOnly`.

## Threads that worked on it

Twenty threads, oldest first. This is the main page of the two research threads, "Where Nanite is disabled" and "CPU profile during play", and the place where the two commit rounds and the four sleep blocks are covered in full. The others wrote the editor tools, harnesses, settings and source art described here, or hit the editor and PC problems this page records. Some threads are not listed: the double jump and platform collapse threads only took turns through the shared lock, the threads that opened or merged a PR only carried this page's context commits, and the two early threads that described Talal's `9c04634` did not mention its plugins. The full record of each thread is on [[Redo3 Threads]].

### Hex platform and bridge minimap

2026-10-09 to 2026-10-10 · branch `claude/project-thread-13pepw`, then straight on redo3 · [[Redo3 Threads#Hex platform and bridge minimap|full thread record]] · main page [[Redo3 Hex Minimap]]

- **For this page.** Asked to "comit and push with proper comments", it committed Talal's remaining local work as five commits after the merge into redo3. The last, `b9a224f` (2026-10-10 11:28), is only `StartupMap`.
- **Problems.** The merge into redo3 was blocked by untracked older `GA_GrappleSwing2.cpp/.h` copies, an old `Docs/GA_GrappleSwing2.md` draft and uncommitted `Aura.Build.cs` and `MultiplayerSessionsSubsystem.h`; the copies were moved to `~/premerge` and redo3 was fast-forwarded. The code was compiled in a git worktree, because the grapple swing thread was building in the main checkout, and the worktree only had Git LFS placeholders. With the Unreal MCP connection down, `M_HexMinimap` was authored in a headless editor run.
- **Left open.** The stale branches `lucid-merkle`, `modest-wu` and `worktree-bridge-*` were not deleted. The two `GA_GrappleSwing2 (copy)` files stayed untracked on Talal's PC; Talal's own `808d60c` committed them on 2026-10-16.

### Beam and gunshot Niagara effects

2026-10-13 to 2026-11-01 · no branch of its own, committed in October and in the 2026-11-15 batch · [[Redo3 Threads#Beam and gunshot Niagara effects|full thread record]] · main page [[Redo3 Beam and Gun FX]]

- **For this page.** Wrote `Aura.ClearConnectedRootConstants` (`AuraMaterialFixCommand.cpp`, in git as `ce1125d`). `M_MasterMechDissolve`, the masked copy of `M_MasterMech` for the mech's death, ignored its opacity mask and glow because the inline constants saved on its unwired outputs won over the wires added later. The record does not give the day.
- **Problems.** The editor was shared with other threads (`PCG_Bridge`, the collapsing bridges, the platform PCG walkthrough), so the coordinator scheduled restarts and PIE. The editor reached 13.6 to 14.6 GB, ran out of memory at 14.6 GB while the gun-shot emitters were built, and the PC froze on 10-22 at about 17:27 and 18:09; each check found no unsaved work lost. The rules afterwards were small batches with saves and a restart before every capture.

### Rocks and ruins on hex tiles

2026-10-16 to 2026-10-22, this page's part 2026-10-18 · branch `claude/project-thread-pca24g`, merged as `e71e986` and later `8874616` · [[Redo3 Threads#Rocks and ruins on hex tiles|full thread record]] · main page [[Redo3 Hex Tile Props]]

- **For this page.** Traced editor crashes to the Vulkan assert `RecreateInfo.Surface == nullptr` in `FVulkanViewport::RecreateSwapchain` (`VulkanViewport.cpp:351`), hit when i3 hid the editor window, and suggested `r.Vulkan.KeepSwapChain=0` under `[SystemSettings]`. It was not committed here; it shipped in `e5d0fec`.
- **Problems.** Its helper `gc_tools.py` lived in `Saved/ClaudeTools`, which git ignores, and first failed because it lacked its registration line.

### Where Nanite is disabled

2026-10-17 to 2026-10-18 · no code, an answer only · [[Redo3 Threads#Where Nanite is disabled|full thread record]]

- **Asked.** "where have I disabled nanite, in my settings, tell me all the places", then "where have I disabled lumen" (twice), and why an AuraEditor build failed with `ENOSPC`.
- **Found.** After the folder link failed twice, a read-only Remote Control session searched every config file, saved override, device profile, plugin config, the `.uproject`, the Target and Build files and the user-level UE 5.8 settings. The only Nanite switch was `DefaultEngine.ini:52` `r.Nanite.ProjectEnabled=False`, there since `dbd916d` and applied in the editor log; nothing overrides it. Lumen GI was off through line 47, `r.DynamicGlobalIlluminationMethod=2`, which in UE 5.8 is Screen Space GI (`EngineTypes.h:454`), confirmed by the SSGI deprecation warning in `Aura.log`. The build failure was a full 98 GB root disk, filled by two apport core dumps of UnrealEditor (15.3 GB and 8.2 GB) in `/var/lib/apport/coredump`.
- **Decided.** The 18 tile prop GCs whose Nanite the "Overlapping Geometry Collections" thread had turned off that day are per-asset settings, so they were left out of the list. Talal then turned Nanite on, uncommitted; `82f5399` holds the final state.
- **Problems.** The first Lumen answer said method 2 is Lumen. It was struck through in place, with an edit pointing to the corrected reply. The core dumps belong to root, so Talal had to delete them; the thread gave the `sudo rm` command and the steps that keep apport off after reboots and upgrades.
- **Left open.** `Saved/tmpcheck.txt`, a scratch file, was left on Talal's PC to delete.

### Overlapping Geometry Collections

2026-10-17 to 2026-11-15 · branch `claude/project-thread-2426yz`, later PR #5 · [[Redo3 Threads#Overlapping Geometry Collections|full thread record]] · main page [[Redo3 Hex Tile Props]]

- **For this page.** Turned Nanite off on its 18 new tile prop GCs, which have no fallback mesh, because collapsing props looked like they vanished. It also raised that the new props needed the FrozenNorse materials (about 556 MB): they had to be copied into Props or the pack pushed. `cedd511` later made git ignore the pack instead.
- **Problems.** The editor was shared with the Niagara thread through one MCP server on port 8000, so restarts went through the coordinator. An earlier out-of-memory kill had happened at 14.6 GB, the editor was at 10.5 GB, and it crashed once at about 11:58 on 10-17. On 11-15 its project writes waited until the push thread had pushed Talal's local work.

### Unpushed commits count

2026-10-18 · straight on redo3 · [[Redo3 Threads#Unpushed commits count|full thread record]]

- **Asked.** "how many commits are there, that have not been pushed yet", then "commit and push with proper comments all the work, break into parts if necessary".
- **Found.** 0 unpushed commits, because redo3 matched origin/redo3 after a fetch, but about 4.8 GB of uncommitted work, about 4.3 GB of it the AncientTechCity and FrozenNorseEnvironment Fab packs.
- **Built.** 17 commits on redo3: 9 from an earlier thread branch kept as they were, and 8 new topic commits at 11:59, ending with `7a178e9` (StartupMap and the asset preview environment). `cedd511` followed at 12:02 and made git ignore the two packs. redo3 was pushed, and the working tree was clean at the end.
- **Decided.** The packs are Fab content that may not be redistributed, the repository is public, and they would have added about 4.3 GB to about 6 GB of LFS. Talal said "just add to gitignore".
- **Left open.** A fresh clone must reimport both packs from Fab, or the ice cliff and rock props lose their materials.

### CPU profile during play

2026-10-19 to 2026-10-23 · no branch, the cvars in git as `e5d0fec` · [[Redo3 Threads#CPU profile during play|full thread record]]

- **Asked.** "run cpu profiler when i Next play in editor and list the top events during gameplay taking the most computation". On 2026-10-22 Talal asked for a fresh profile, said "the problem is with the bottom bridges, may be the bottom bridges GCs are too heavy", and asked why PIE keeps lagging after the first run "even if I close and play again without restarting the editor". Talal also asked about that morning's crash and what the suggested cvars do, and then said "Yes add all the variables to the ini".
- **Built on Talal's PC.** CPU traces through the editor's trace control port (channels cpu, frame, bookmark, log and region; `20261020_065642.utrace` and `20261023_065646.utrace`), read with headless Unreal Insights, and live VRAM logging over several PIE runs. It added `r.Vulkan.EvictionLimitPercentage=100`, `r.Streaming.PoolSize=500` and `r.RenderTargetPoolMin=100` under `[SystemSettings]` in Talal's `DefaultEngine.ini`, uncommitted; `e5d0fec` commits them.
- **Measured.** Profile 1 (10-20): 207 s with 3,445 frames and 60.8 ms per frame on the game thread, led by waiting on Chaos physics (17.3 ms, about 160 live debris GCs), the render thread (6.6 ms) and the falling pillars (6.4 ms). Profile 2 (10-23): 184 ms per frame, stuck in Vulkan allocation, with 378 "Failed to allocate Device Memory" warnings. In five back-to-back pairs the second PIE ran 2.5 to 4x slower.
- **Found.** Past 70% VRAM the Vulkan RHI puts every new texture in system RAM and only stops below about 42%, which the idle editor never reaches (`VulkanMemory.cpp`, lines 2980 to 3008). Talal confirmed it with `r.Vulkan.EvictionLimitPercentage 100`. The bridges were ruled out as the VRAM cause, though the stone bridge GCs cost frame time. The 07:11 crash on 10-23 was an engine assert in the Dataflow editor teardown.
- **Published.** `PIE_CPU_Profile_2026-10-20.md`, `PIE_CPU_Profile_2026-10-23.md` and `PIE_Second_Run_Lag_2026-10-23.md` ([[Redo3 Files - Profiling Reports]]).
- **Left open.** The 10-20 fixes were not made in this thread. What holds 1.1 to 1.5 GB of VRAM after PIE stops was not named, because the memory dumps it asked for never came. The 10-20 report inferred that `BrokenPropImpulse` was never applied, but the code uses it as the debris GC's initial velocity.

### Add far-break ISMs for distant tiles

2026-10-24 to 2026-10-25 · nothing committed in the thread; the work is in the 2026-11-15 batch · [[Redo3 Threads#Add far-break ISMs for distant tiles|full thread record]] · main page [[Redo3 Hex Pillars and Breaking]]

- **For this page.** Answered the LOD question with a doc and two measured playtests: StartupMap was GPU-bound at about 64 ms, and hiding every instanced mesh saved 37 to 40 ms ([[Redo3 Artifact - Hex platforms - LODs vs switching instances off]]). Its optimisation pass took GPU time from 60 to 68 ms down to 33 to 36 ms.
- **Found and fixed.** DPMS screen blanking after 10 minutes made the graphics driver drop Unreal's GPU and crash the editor. The fix was `xset s off -dpms` while the editor runs, with the 600 s timeout restored afterwards.
- **Decided.** Talal asked to be told before each playtest and to keep an eye on memory, so the thread ran one reader at a time and checked free RAM.

### Fix and extend the hex ink lines

2026-10-25 to 2026-11-06 · no branch, committed in the 2026-11-15 batch · [[Redo3 Threads#Fix and extend the hex ink lines|full thread record]] · main page [[Redo3 Hex Look and Atmosphere]]

- **For this page.** Talal's rules for the material work included comment boxes and named reroutes, a backup of the level and of every iteration, a sleep block, and Unreal closed when not in use. The Python material API cannot make real comment boxes, link named reroutes, add Set Material Attributes pins or move the root node, so the thread wrote the six `Aura.Mat*` commands in `AuraMaterialGraphCommands.cpp` (in git as `ce1125d`).
- **Problems.** Two Python calls crashed the editor: a SIGSEGV in `UMaterialEditingLibrary::GetMaterialPropertyInputNode`, and an assert on a PNG export of an EXR. Its `pt_guard.py` blocks both, and a crash watchdog relaunched the editor and was paused whenever Talal used it. Talal's idle editor launched from Rider (PID 12419) blocked the work; the PC's safety check refused to close an editor the session had not started, so Talal asked for it to be killed, and it stopped cleanly with nothing saved.
- **Left open.** The comment boxes and named reroutes in `M_HexGroundFog` and `M_Mist_HexFog` still need tidying with `Aura.MatResizeComment` and `Aura.MatLinkReroutes`.

### Build full main menu system

2026-10-30 · PR #2, merged locally on 2026-11-15 as `a22e41b` · [[Redo3 Threads#Build full main menu system|full thread record]] · main page [[Redo3 Menus and Settings]]

- **For this page.** `c4b51bd` added the `Slate`, `SlateCore` and `EngineSettings` modules to `Aura.Build.cs`, set `GameUserSettingsClassName` to `UMyGameUserSettings` in `DefaultEngine.ini`, and turned on `bEnableUserSettings` in `DefaultInput.ini` for key rebinding. On Talal's PC the clang build also needed `CoreOnline` (`f2ddd92`).

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29 · `b895169` straight on redo3, then branch `claude/project-thread-0emzt1`, PRs #16, #19, #20 and #22 · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Asked (for this page).** "download everything needed to set up mcp with blender on my PC and set it up", then "model a game ready asset" of Leo Li's yellow sky-pirate airship, with "textures that can be imported in unreal" instead of procedural materials.
- **Built on Talal's PC.** It found Blender 4.5.3 in OldDownloads, installed uv 0.13.6 into `~/.local/bin` without sudo, installed and enabled the blender-mcp addon (published as mcp-for-blender 2.2.6) after backing up the Blender prefs, registered the MCP server with Claude Code at user scope with `DISABLE_TELEMETRY=true`, and put `blender` on PATH. The static ship of 10-30 and 10-31 was exported as `SM_Airship.fbx` and imported into `/Game/Assets/MyShip` by a background Unreal process, so Talal's open editor was not touched (`b895169`).
- **Tested.** From 2026-11-22 the drivable ship was built in the `_AirshipWork` clone under the shared lock. `8f01bca` committed the editor scripts and PIE harness, `d91215e` the offline flight bench and `ea3b3a1` the round 2 harness. Its `launch.sh` starts the test editor without the MCP server, because Talal's own editor may hold port 8000.
- **Problems.** The test editor crashed twice on 2026-11-25, at 02:31 and 08:05: the turret effects script made about 530 Niagara editing calls that each leak about 25 MB, the editor reached 16 GB, and it took the Claude app down with it. The script was cut to targeted edits, and since `ea3b3a1` the test editor runs in a systemd scope capped at 13 GB. "The host's gun hits nothing" turned out to be the harness sending both players' clicks to one window.

### Build material from ArtStation reference

2026-10-31 to 2026-11-05 · no branch, committed in the 2026-11-15 batch and as `1e23b9d` · [[Redo3 Threads#Build material from ArtStation reference|full thread record]] · main page [[Redo3 Hex Pillars and Breaking]]

- **For this page.** Switched Nanite on (`r.Nanite.ProjectEnabled=True`) for the snow displacement along the bottom platforms' edges, the state that `82f5399` commits. Its `organize_pillar_mat.py` laid out `M_SmallPillarLines` (12 comment boxes, 16 named reroutes) with an editor-only C++ helper for comment boxes and reroute links; the record does not name the helper, and the `Aura.Mat*` commands are the editor-only code in git that does both. It added the i3 rule `assign [class="(?i)^blender"] workspace 1`, so Blender stays off the Unreal capture workspace, with a backup at `~/.config/i3/config.bak-before-blender-assign`.
- **Problems.** The ArtStation page returned 403, so Talal pasted the maps, and the `T_GlacierIce_*` textures were held back until the licence question was answered (then pushed as `1e23b9d`). On 11-05 the PC crashed from low memory, Unreal asserted when a script deleted `M_Pillar2`'s snow nodes, and after the PC slept the GPU device was lost on wake, which closed Unreal.

### Model, rig and export the burrower creature

2026-11-05 to 2026-11-29, this page's part 2026-11-21 to 11-29 · branch `claude/project-thread-78otz4`, PRs #8, #14 and #23 · [[Redo3 Threads#Model, rig and export the burrower creature|full thread record]] · main page [[Redo3 Burrower]]

- **For this page.** `a414ca9` (2026-11-21 16:45) added `AIModule` to `Aura.Build.cs` and `ControlRigPhysics` to `Aura.uproject`, and `7fa2585` the `SourceArt/Burrower` folder. All editor work ran in `_BurrowerWork`, a clone with its LFS objects hard-linked from AuraRedo3, because Talal's AuraRedo3 had uncommitted edits. `5d5f2bc` (2026-11-22 00:45) committed the first harness (`launch.sh`, `inbox.sh`, `pt_boot.py`, `pt_guard.py` and `pie/bw_pie_test.py`); `dbdf818` made `inbox.sh` never leave a request behind, after a stale quit request ran at a later editor start; and `4c724ee` (18:10) added `lock.sh`, after the coordinator saw release lines with no matching take.
- **Problems.** An open Animation Blueprint editor crashed Unreal at shutdown, so `quit_and_release.sh` closes the Burrower editors first. Test players kept dying in the orbit runs because the swarm shot them, so the harness keeps them alive. For the PR #23 update the PC's safety check would not change Talal's tree on a card tap alone, so the thread backed up the 20 modified files and Talal ran the update script.
- **Left open.** The `_BurrowerWork` clone and the backups `_AuraRedo3_backup_20261121T224938Z` and `_AuraRedo3_backup_20261129T035043Z` can be deleted once Talal is happy with the result.

### Push local changes to GitHub

2026-11-15 to 2026-11-21 · branch `claude/project-thread-weyt5l`, then redo3 fast-forwarded to `1e23b9d` · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **Asked.** Push every local, uncommitted change in Talal's AuraRedo3 (`/mnt/new_partition/UnrealProjects/AuraRedo3`) to GitHub "with proper commits and comments".
- **Built.** It sorted about 440 changed files by system. First it merged three Claude branches that had never been merged locally: `a22e41b` (MainMenu3, PR #2), `8874616` (tile props 3) and `69cdf95` (pillar turn). Then came 31 topic commits, all stamped 2026-11-15 14:18, from `9dd0d5d` to `32a308e`; six are on this page (`e5d0fec`, `ce1125d`, `02703a2`, `b895169`, `82f5399` and `cd6db8b`). It added 9 code comments and fixed one that named a function that does not exist.
- **Published.** It pushed `claude/project-thread-weyt5l` with 308 LFS objects (288 MB). After Talal answered the licence questions ("1. yes 2.yes 3. ok"), it pushed the glacier textures as `1e23b9d`, and redo3 on GitHub was fast-forwarded to it, which also closed PR #2 as merged.
- **Decided.** 49 backup and test copies stayed untracked on purpose. The bottom pillar GC files staged by the "Overlapping Geometry Collections" thread were left alone, and that thread waited for this push. A sleep block request that reached it only through the coordinator was not acted on, because it was not in Talal's own words.
- **Left open.** On 11-21 the coordinator relayed Talal's ask for a document of every change since `fc9a077`, which became these pages. It had not started when the record ends.

### sentinel swarm waves

2026-11-15 to 2026-11-29 · branches `claude/project-thread-mwyd6w` and `claude/project-thread-8slvix`, PRs #3, #6, #7, #9 to #12 and #21 · [[Redo3 Threads#sentinel swarm waves|full thread record]] · main pages [[MechSentinel Index]] and [[Redo3 Mech Sentinel Updates]]

- **For this page.** `8dce75b` (2026-11-15 14:14) enabled `MassGameplay` and added the seven public Mass modules to `Aura.Build.cs`. `d1b8b03` (14:27) added `SourceArt/MechSentinel`, made by a Blender script run in the cloud; its `.gitattributes` turns LFS off for the PNG and FBX files, because that session could not reach the LFS server. `6d1bd6b` (21:30) added `Config/DefaultMass.ini` and `UMechSentinelReplicationProcessor`, because the UE 5.8.2 Mass replication processor asserts once a client connects.
- **Problems.** Assets and tests ran in the clone `_MechSentinelAssetsCommit`, which lacks the two ignored Fab packs (about 323 load errors in StartupMap) and where the DarkerNodes plugin rewrites 4 of its own materials at every start; those 4 files were never committed. The PC's safety check refused pushes and fast-forwards of Talal's tree when the approval came through the agent, so Talal ran `update_redo3.sh` and `update_redo3_pr7.sh` by hand. From 2026-11-21 it shared Unreal with the Burrower thread, and later the platform collapse and airship threads, through `.ue_lock`; from 2026-11-27 the threads ran one at a time.

### Keep PC awake until tasks finish (1st)

2026-11-21 · no code · [[Redo3 Threads#Keep PC awake until tasks finish (1st)|full thread record]]

- **Asked.** "block sleep until tasks done", while the swarm and Burrower threads were working.
- **Built on Talal's PC.** A `systemd-inhibit` block for sleep and idle in block mode, listed as "Claude (MechMania)", PID 33142. No permanent power settings were changed; `kill 33142` would release it.
- **Problems.** The PC rebooted at about 19:47 (11:47 UTC), which ended the block; the coordinator noticed, and the 2nd thread started a new one. The screen still blanked after 10 minutes, which does not stop running work.

### Keep PC awake until tasks finish (2nd)

2026-11-21 · no code · [[Redo3 Threads#Keep PC awake until tasks finish (2nd)|full thread record]]

- **Asked.** After the reboot Talal asked for fresh sessions ("just start fresh sessions"), so the block had to be started again.
- **Built on Talal's PC.** It checked that PID 33142 was gone, then started a new `systemd-inhibit` block, PID 14859, for suspend, idle sleep and the lid switch. No Unreal or AuraRedo3 files were touched.
- **Left open.** `kill 14859` once the tasks were done. The restart on 2026-11-22 ended it instead.

### Keep PC awake until tasks finish (3rd)

2026-11-22 · no code · [[Redo3 Threads#Keep PC awake until tasks finish (3rd)|full thread record]]

- **Asked.** At 15:38, after a usage limit and a PC restart: "block sleep again and make all the working threads coordinate with the editor and in general".
- **Built on Talal's PC.** Through a Remote Control session, a detached `systemd-inhibit` blocker (sleep and idle in block mode, running `sleep infinity`) as PID 22946 at 15:40, and PID 11104 after another restart at 21:42.
- **Decided.** The coordinator handled the editor part in the project chat: the Burrower, sentinel swarm, double jump, airship and small-platform destruction threads were told to run one Unreal editor at a time through the shared `.ue_lock`. At that moment no editor was running and about 15 GB of memory was free.
- **Problems.** The thread resolved itself after the first blocker, and the coordinator reopened it twice: for a lock check and after the second restart.
- **Left open.** No release of PID 11104 is recorded, and the coordinator's 17:49 read-only check of the lock owner, the lock log, the running Unreal processes and free memory has no recorded answer.

### Keep PC awake until tasks finish (4th)

2026-11-24 to 2026-11-28 · no code · [[Redo3 Threads#Keep PC awake until tasks finish (4th)|full thread record]]

- **Asked.** At 20:20 on 11-24: "block sleep until all work is done". The coordinator scoped it to the beam splash and airship threads, and later relayed Talal's asks to block sleep again until all threads were done.
- **Built on Talal's PC.** PID 27637 at 20:22 (sleep, idle and the lid, with a 24 h ceiling). After that blocker died with a Claude app restart, the `claude-keepawake` systemd user service (PID 114422) at 07:54 on 11-25, which survives app restarts; it was released at 13:39. Then PID 14768 at 10:01 on 11-27 with a 48 h limit, and PID 36869 after the PC restart at 16:52 on 11-28, also with 48 h.
- **Decided.** "All work" was read literally: the block stays on until any thread that starts before the named ones finish is done too. It was released early on 11-25 because Talal had paused the airship work for the usage limit and nothing was running; a fallback would have ended it at 14:39 anyway.
- **Left open.** No release of PID 36869 is recorded; its 48 h limit ends it about 2026-11-30 16:52.

### Add beam splash damage and effects

2026-11-24 to 2026-11-29 · branch `claude/project-thread-3mmyku`, PRs #18, #24 and #25 · [[Redo3 Threads#Add beam splash damage and effects|full thread record]] · main page [[Redo3 Beam Splash]]

- **For this page.** Each round was built in its own clone, `_BeamSplashWork`, under the shared `.ue_lock`, and tested in PIE on `L_MechSentinelDemo` (solo and a 2-player listen server) with a Python harness. `b06b7e9` (2026-11-29 12:00) committed that harness, with `PIE_RESULTS.md` and screenshots: shell scripts copied from the airship harness (`launch.sh` with the 13 GB cap), a copy of the Burrower's `lock.sh`, and a `build.sh` that only builds while the lock is held. `34c1bf8` reads the arc particles through a sim cache capture, because UE 5.8 dropped `GetNiagaraParticlePositions_DebugOnly`.
- **Problems.** On 2026-11-27 the coordinator paused the thread, because Talal wanted threads run one at a time. Each update of Talal's tree came after a backup folder per PR (`_pr18`, `_pr24` and `_pr25`).

## Artifacts and files

- [[Redo3 Artifact - Hex platforms - LODs vs switching instances off]]: the 10-24 analysis of LODs, draw distances and HLOD for the instanced platforms, with the playtest numbers. It records the state with Nanite off.
- [[Redo3 Files - Profiling Reports]]: the two CPU profiles (10-20 and 10-23) and the second-run lag report, with engine source lines.
- [[Redo3 Files - Mech Sentinel]]: the three preview renders of the sentinel from Blender.

![[redo3_comicfinal_ref.jpg]]
*The first comic ink texture pass on the airship, at the concept angle (`comicfinal_ref.png`)*

![[redo3_compare_sides.jpg]]
*Airship side views against the Leo Li concept (`compare_sides.png`)*

![[redo3_hero.jpg]]
*Mech Sentinel hero render from `build_mech_sentinel.py` (`hero.png`)*

## Where it lives

| What | Where |
|---|---|
| Renderer settings | `Config/DefaultEngine.ini` `[/Script/Engine.RendererSettings]`, lines 45 to 53 |
| Pinned quality | `Config/DefaultEngine.ini` `[ConsoleVariables]`, lines 55 to 57 |
| Vulkan targets, Nanite fallbacks | `Config/DefaultEngine.ini`, lines 90 to 93 |
| Vulkan workarounds and pools | `Config/DefaultEngine.ini` `[SystemSettings]`, lines 137 to 147 |
| Asset preview profile | `Config/DefaultEditor.ini` (Epic Headquarters, `bShowEnvironment`) |
| Mass processor swap | `Config/DefaultMass.ini` |
| Plugins | `Aura.uproject` |
| Module dependencies | `Source/Aura/Aura.Build.cs` (`AIModule`; `ControlRig`, `RigVM`, `PhysicsCore`) |
| Airship and Burrower settings, cook directories | `Config/DefaultGame.ini` (`[/Script/Aura.AirshipSettings]`, `[/Script/Aura.BurrowerSettings]`, `DirectoriesToAlwaysCook`) |
| Material fix command | `Source/Aura/Private/StaticLib/AuraMaterialFixCommand.cpp` |
| Material graph commands | `Source/Aura/Private/StaticLib/AuraMaterialGraphCommands.cpp` |
| Ignored packs | `.gitignore` (`/Content/Assets/AncientTechCity/`, `/Content/FrozenNorseEnvironment/`) |
| Startup level | `Content/Maps/StartupMap.umap` |
| Airship | `Content/Assets/MyShip/` (`SM_Airship`, `M_Airship`, `T_Airship_ComicLines`, `T_Airship_ComicMask`) |
| Air explosion | `Content/Assets/Effects/AirExplosion/` (`AirExplo_ftc`, `M_AirExplo`), `Content/VFXASandbox/VFX/01_FireExplosion/PS_Fire_Explosion_Niagara` |
| Mech Sentinel source art | `SourceArt/MechSentinel/` |
| Burrower and airship source art | `SourceArt/Burrower/`, `SourceArt/Airship/` |
| Editor scripts and PIE harnesses | `Docs/Burrower/scripts/`, `Docs/Airship/scripts/`, `Docs/Airship/controls/sims/`, `Docs/BeamSplash/scripts/` |
| Unreal lock | Talal's PC, `/mnt/new_partition/UnrealProjects/.ue_lock` and `.ue_lock_log` |
| Project clones for tests | Talal's PC, `/mnt/new_partition/UnrealProjects/_BurrowerWork`, `_AirshipWork` and `_BeamSplashWork` |
| Stray copies | `Source/Aura/Private/AbilitySystem/Abilities/`, `Source/Aura/Public/AbilitySystem/Abilities/`, `Source/Aura/Private/EOS/`, `Source/Aura/Public/EOS/` |
| Profiling reports | the project's shared folder, not the repo ([[Redo3 Files - Profiling Reports]]) |
| Insights traces | Talal's PC, `~/UnrealEngine/UnrealTrace/Store/001/` |
| Airship sources | Talal's PC, `/mnt/new_partition/BlenderProjects/StylizedAirship/` (and `export/`) |

## Open items

- A fresh clone must reimport AncientTechCity and FrozenNorseEnvironment from Fab, or the ice cliff and rock props lose their materials.
- `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality` are pinned at 1 in `[ConsoleVariables]`, so the Options menu cannot change GI or reflection quality.
- Lumen reflections stay on (`r.ReflectionMethod=1`) while dynamic GI is None. The Nanite thread noted that Lumen reflections are meant for use with Lumen GI, and no thread revisited it.
- The 10-23 report says none of the 10-20 fixes were in the code then. The 10-24 optimisation pass took up part of them; see [[Redo3 Hex Pillars and Breaking]] for what shipped.
- With the eviction limit at 100, expect more "Failed to allocate" warnings when VRAM is full. The report also listed fixes that are not in the config: Scalability High in the editor, `r.Shadow.Virtual.MaxPhysicalPages=2048`, `r.TSR.History.ScreenPercentage=100` and `r.Streaming.DropMips=2`.
- The Dataflow editor teardown assert is an engine bug: close GC editor tabs before quitting the editor.
- The four `(copy)` source files are still tracked.
- `Saved/tmpcheck.txt`, a scratch file from the Nanite research, was left on Talal's PC to delete.
- `PCGNiagaraInterop` is enabled, but no thread records a graph that uses it.
- The two `DefaultMass.ini` sections should go once the engine's Mass replication processor is fixed.
- Static `SM_Airship`: the silhouette outlines need an outline post-process in Unreal, the comic lines get ragged up close (about 39 pixels per metre), and only about 46% of the 4K texture is used. The drivable ship shows `SK_Airship` instead (its open items are on [[Redo3 Airship Model and Rig]]).
- The comment boxes and named reroutes in `M_HexGroundFog` and `M_Mist_HexFog` still need tidying with `Aura.MatResizeComment` and `Aura.MatLinkReroutes`.
- No release is recorded for the last sleep blocks: PID 11104 (11-22) and PID 36869 (11-28, whose 48 h limit ends it about 11-30 16:52). A restart ends any of them.
- The coordinator's read-only check of the lock owner, the lock log, the running Unreal processes and free memory (11-22 17:49) has no recorded answer.

## Related

- [[Redo3 Hex Look and Atmosphere]]: the ice look that depends on these renderer settings, and the ink lines under Nanite.
- [[Redo3 Hex Pillars and Breaking]]: the snow displacement that needed Nanite, and the optimisation pass after the profiles.
- [[Redo3 Hex Bridges]]: the stone bridge GCs and their frame time cost.
- [[Redo3 Hex Tile Props]]: the props that use the ignored Fab packs, and the GCs that had Nanite turned off.
- [[Redo3 Hex Platform PCG]]: `PCGNiagaraInterop`.
- [[Redo3 Menus and Settings]]: why the Options menu cannot change GI and reflection quality.
- [[Redo3 Beam and Gun FX]] and [[Redo3 Mech Character]]: `M_MasterMechDissolve` and the death FX that needed `Aura.ClearConnectedRootConstants`.
- [[Redo3 Burrower]]: the other tool-heavy page, with its editor scripts, the separate clone and the shared Unreal lock.
- [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]: what became of `SM_Airship`, the `SourceArt/Airship` scripts, the flight bench and the `as_*` harnesses.
- [[Redo3 Matches and Lobby]] and [[Redo3 Beam Splash]]: the listen PIE harnesses that ran in the airship clone.
- [[MechSentinel Representation and Visuals]], [[MechSentinel Setup and Debugging]] and [[MechSentinel Replication and Multiplayer]]: the swarm side of the source art, scripts and `DefaultMass.ini`.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]] and [[Redo3 Artifacts Index]].
- Talal's notes: [[houdiniBase]] (Houdini, where `AirExplo_ftc` came from), [[MassEntity]] and [[MyMassEntityTest]] (the Mass plugin and the swarm prompts), [[TODOs6]] (swarm to-dos), [[GitLearning]] (git commands), [[Rider]] and [[HlslInRider]] (IDE setup).

[[Redo3 Ability System Setup]] ← → [[Redo3 Artifacts Index]]
