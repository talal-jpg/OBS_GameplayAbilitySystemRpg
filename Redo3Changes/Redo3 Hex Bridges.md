↑ [[Redo3 Changes Index]]

# Hex Bridges

AuraRedo3 · redo3 · 17605e3..67ba819 · 2026-10-03 to 2026-11-29

Neighbouring hex platforms on the endless path are joined by bridges. A server-only world subsystem, `UMyHexBridgeSubsystem`, collects the platforms as the segment PCG graph spawns them, plans which open tile sides to join, and spawns one replicated `AMyHexBridge` per bridge. Each bridge is a spline from one edge tile's open side to the other's plus a PCG component, which builds the bridge locally on every machine: a wooden bridge with end towers (`PCG_Bridge`) on the upper chain (and between the chains when cross-chain bridges are on), and a stone bridge (`PCG_Bridge2`) between two lower-chain platforms. A platform may only start collapsing once its bridges exist, and when an end tile breaks the bridge falls apart from that end, stone into Geometry Collections and wood into physics meshes. Since PR #23 a Burrower whose body touches any piece of a bridge brings the whole bridge down, from the touch point both ways, and the planner never builds a bridge on those two edges again.

Talal's asks, in order: on 2026-10-05 "the placement of bridges does not seem natural at all, please fix it and can revise the logic also by which the platforms are paired" ("do rewriting with ultra effort"); on 2026-10-07 rails that follow the spline and "a scaling factor that scales the whole system of Hexplatform and bridge spawning"; on 2026-10-13 a wooden bridge from two reference images with supports only at the ends; on 2026-10-17 a stone bridge that looks natural, straight on the bottom chain, with the dip kept on top bridges; on 2026-10-22 stone bridges three times as wide that break into Geometry Collections "from the side whose tile broke first", and top bridges that do the same with simulated static meshes; on 2026-10-31 the stone bridge back at its narrow v1 width with torches at both ends; and on 2026-11-01 torches that keep their light but lose the fire. On 2026-11-27, in the Burrower thread, Talal asked that "as soon as burrower overlaps any part of the bridge the whole bridge should also collapse".

State now (origin/redo3): all of it shipped. The planner is the path-flow rewrite of `e7a2588` with lengths scaled by `HexRadius`, the stone bridges are back at v1 width with their own GCs and end torches (`0cc1993`), the torches have no Niagara fire (`08a123a`), and the settings in `DefaultGame.ini` are Talal's tuning plus the 2026-11-15 hunk that turned debug drawing and cross-chain bridges off. PR #23 (merged 2026-11-29 11:49) added `AMyHexBridge::CollapseWholeFrom`, a replicated whole-bridge collapse that reuses the end-tile collapse, an exact piece test the Burrower calls (`FindGeometricTouch`) and the planner's blocked edges ([[#Whole-bridge collapse on a Burrower touch]]). `PCG_Bridge` and `PCG_Bridge2` are binary assets, so their node detail here comes from the commit messages and the thread notes.

## Mind map

```mermaid
mindmap
  root((Hex Bridges))
    Planner
      UMyHexBridgeSubsystem, server
      RegisterPlatform from BeginPlay
      Batch after BuildDelay
      Bursts re-planned together
      Serial order, never pointers
      FPlanner Run
      Pairs and options without traces
      Nine passes
        Spine
        Tree
        Loop
        Leaf
        Route
        Bypass
        Branch
        Fallback
        Rescue
      Finish keeps identical bridges
      NotifyBridgesReady
    Rules
      Ends near square on
      Slope limit
      Caps per platform size
      No crossings or near passes
      Chains kept apart
      Revalidation of older bridges
    Scaling
      Lengths times HexRadius over 100
      Trace offsets scaled
      Heights and clearances not scaled
    Bridge actor
      AMyHexBridge, replicated
      Ends and tangents initial only
      Spline from edge to edge
      Rope dip on top bridges
      PCG builds it on every machine
      Binds to both platforms
      Path bridges for the walkways
    Graphs
      PCG_SplineISMs rails follow the spline
      PCG_Bridge wooden top bridge
      PCG_Bridge2 stone bottom bridge
      Torches at the ends
    Collapse
      From the broken end tile
      Front at 1500 cm per s
      Stone into Geometry Collections
      Wood into physics meshes
      Debris only near the local player
      Server destroys at the end
      Aura.CollapseBridges in Simulate
    Burrower touch
      CollapseWholeFrom
      Multicast and OnRep
      Front both ways from the touch
      FindGeometricTouch over every piece
      MyHexGeometry boxes
      Edges never bridged again
    Width history
      v1 narrow
      3x wide with GCs
      Lighter GCs
      Back to v1 with end torches
    Settings
      UMyHexBridgeSettings
      Project Settings Hex Bridges
      Talal's ini tuning
      Debug and cross chain off
    Classes
      UMyHexBridgeSubsystem
      FPlanner and its records
      UMyHexBridgeSettings
      AMyHexBridge
      FMyHexBridgeEnds
      BP_MyHexBridge and BP_MyHexBridge2
      AMyHexPlatform
      ABurrowerCharacter
    Threads
      Natural bridge placement
      Mind map of hex collapse changes
      Commit and push current state
      HexRadius scale thread
      Bridge rails follow spline tangent
      Overlapping Geometry Collections
      Unpushed commits count
      CPU profile during play
      Collapsing bridges
      Restore narrower v1 bottom bridge
      Add far-break ISMs
      Fix and extend the hex ink lines
      Optimize the hex atmosphere effects
      Pave bridge paths with stone patterns
      Bring pinned artifacts into project
      Push local changes to GitHub
      Burrower thread, PR 23
    Open items
      No wooden collapse close-up
      Unused wide meshes
      More dead ends than before
      Torch light colour
      Packet loss edge case
```

## How it works

### From a new platform to a bridge on every machine

```mermaid
flowchart TD
  SEG["Segment PCG spawns AMyHexPlatforms, server"] --> REG["AMyHexPlatform BeginPlay: RegisterPlatform"]
  REG --> DEB{"BuildDelay since the last registration, at most MaxBuildDelay"}
  DEB --> PPP["ProcessPendingPlatforms: burst, prune, InitPlatformEntry"]
  PPP --> RUN["FPlanner::Run: SplitRecords, FormPairs, nine passes"]
  RUN --> FIN["Finish: keep identical bridges, destroy replaced ones"]
  FIN --> CLS{"Both ends on the lower chain?"}
  CLS -- "yes" --> B2["SpawnBridge: BottomBridgeClass BP_MyHexBridge2, bIsBottomBridge"]
  CLS -- "no" --> B1["SpawnBridge: BridgeClass BP_MyHexBridge"]
  B1 --> BP["AMyHexBridge BeginPlay on every machine: ApplyEnds, BindToPlatforms, GenerateLocal"]
  B2 --> BP
  FIN --> NBR["NotifyBridgesReady on every new platform"]
  NBR --> GATE["Platform collapses once the lead has reached it"]
  GATE --> TILE["End tile collapses: OnHexTileActivated"]
  TILE --> COL["StartCollapse from that end, every machine"]
  BUR["Burrower touches any piece, server"] --> WHOLE["CollapseWholeFrom: multicast and bWholeCollapse"]
  WHOLE --> COLW["StartCollapse from the touch point both ways, every machine"]
  WHOLE --> BLOCK["NotifyBridgeCollapsing: its two edges never bridged again"]
  COL --> DEST["Server destroys the bridge"]
  COLW --> DEST
```

1. The segment graph spawns the platforms on the server ([[Redo3 Hex Platform PCG]]). In `AMyHexPlatform::BeginPlay`, on the authority, each platform measures its `FootprintRadius` from the full grid and calls `UMyHexBridgeSubsystem::RegisterPlatform`. If there is no subsystem, or `bWaitForBridgesBeforeCollapsing` (default true) is off, it calls `NotifyBridgesReady` itself.
2. `RegisterPlatform` adds the platform to `PendingPlatforms` and restarts one timer: `BuildDelay` after the latest registration (0.1 s in C++, 0.01 s in `DefaultGame.ini`), but never later than `MaxBuildDelay` (0.5 s) after the first one, with a 0.01 s floor. Everything PCG spawns for one segment is normally one batch.
3. `ProcessPendingPlatforms` starts a new burst when the last batch is more than `BurstQuietTime` (1 s) old or the burst is longer than `BurstMaxDuration` (8 s), and clears the trace cache with it. It prunes platforms that are gone and bridges that are gone, dying (a life span set), lost an end platform, have a collapsed end tile or, since `738e235`, are collapsing (`IsCollapsingOrCollapsed`, which a whole collapse sets with both end tiles intact).
4. `InitPlatformEntry` records each new platform: a registration `Serial` (the only ordering key, never pointer order), its burst, grid size, `bIslet` (GridSize 2 or less), footprint, `SplineDistance`, the six hexagon corners, its kind (`Centre` for GridSize 6 or more within `CentreMaxOffset` 1500 cm x HexRadius / 100 of the path, `Side` further out, `Ring` below GridSize 6) and its chain from the PCG tags `HexLower` (0) or `HexUpper` (1). Its open edges come from the cached `EdgeInstances`, stored by tile coordinate because instance indices move once tiles collapse, and every pillar's top and bottom come from the real mesh bounds. `LengthScale` rises to the largest `HexRadius / 100` seen.
5. `FPlanner::Run` builds the batch's view of all platforms in `Serial` order, splits the existing bridges (this burst's bridges become tentative and are planned again, fixed bridges that a new platform clips are dropped, and a bridge a player is on or near is never touched), forms the pairs and their options without any trace, and runs the nine passes. The passes only plan; nothing is spawned until the plan is final.
6. `Finish` keeps the actor of any tentative bridge whose pair and edges came out the same, destroys the others and the dropped ones, and spawns the rest with `SpawnBridge`. The bridge starts on the platform registered later (a deck planned the other way round has its tangents swapped and negated). It is a bottom bridge when both ends are on chain 0.
7. `SpawnBridge` loads `BottomBridgeClass` for a bottom bridge, otherwise (or when that is unset) `BridgeClass`, otherwise the native `AMyHexBridge`. It spawns deferred at the start edge's midpoint with `AlwaysSpawn`, calls `InitBridge(Start, End, StartTangent, EndTangent, bBottom)` and `FinishSpawning`.
8. Every new platform of the batch then gets `NotifyBridgesReady()`. Bridges are therefore always built from untouched edges; the platform still waits for the lead player before it collapses (see [[Redo3 Hex Path and Ranking#The collapse gate]]).
9. The batch writes one `LogHexBridgeSubsystem` line: platforms, burst, pairs, candidates, bridges planned per pass, kept, spawned, destroyed (re-plan and revalidation), curved, traces and cache hits, route cuts left and the time in ms.
10. On every machine, `AMyHexBridge::BeginPlay` registers the bridge in the subsystem's bridge actor list (`RegisterBridgeActor`, since `a864479`), puts the spline on the two ends (`ApplyEnds`), binds to both platforms (`BindToPlatforms`) and runs `PCGComponent->GenerateLocal(true)`. PCG output is not replicated, so each machine builds the same bridge from the same spline. When the graph has generated, `OnGraphGenerated` caches the bridge's pieces for the Burrower's touch test.
11. When either end tile collapses, the bridge runs its collapse from that end and the server destroys it once the front is through ([[#The collapse]]).
12. When a Burrower touches any piece of the bridge, the server calls `CollapseWholeFrom(touch point)`: the same collapse runs on every machine with the front starting at the touch point and spreading both ways, and the planner blocks the bridge's two end edges for good ([[#Whole-bridge collapse on a Burrower touch]]).

### Server and client

```mermaid
sequenceDiagram
  participant SV as Server
  participant CL as Client
  SV->>SV: Finish, SpawnActorDeferred, InitBridge, FinishSpawning
  SV->>CL: new AMyHexBridge with Ends and bIsBottomBridge, initial only
  CL->>CL: BeginPlay, ApplyEnds, BindToPlatforms, GenerateLocal
  SV->>CL: platform ActivatedTiles replicate, a bridge tile collapses
  SV->>SV: OnHexTileActivated, StartCollapse, FinishCollapse, Destroy
  CL->>CL: OnHexTileActivated, StartCollapse with local debris
  Note over SV,CL: or a Burrower touch on the server
  SV->>CL: MulticastCollapseWholeFrom, reliable, and bWholeCollapse with WholeCollapseOrigin
  SV->>SV: RunWholeCollapse, StartCollapse from the touch point, FinishCollapse, Destroy
  CL->>CL: RunWholeCollapse once, StartCollapse from the touch point
  SV->>CL: bridge actor destroyed
```

1. `AMyHexBridge` has `bReplicates = true`, `bAlwaysRelevant = true` (like the platforms, so a client never keeps a bridge without its platforms) and no movement replication. Its tick is off except during a collapse.
2. `Ends` (`FMyHexBridgeEnds`: start and end platform, hex tile coordinate and world location, plus `StartTangent` and `EndTangent`) and `bIsBottomBridge` replicate `COND_InitialOnly`. Both are set before `FinishSpawning`, so a client has them in `BeginPlay`.
3. `OnRep_Ends` runs `ApplyEnds` and `BindToPlatforms` again, because on a client a platform reference can resolve after the bridge arrives.
4. The collapse runs on every machine from the platform's own `OnHexTileActivated`, which `ActivateHexLocal` broadcasts on the server and on clients. Only the server destroys the bridge; that destroys it on every client.
5. A late joiner whose end tile has already collapsed (`IsTileCollapsed` reads `LocalActivatedTiles` and the replicated `ActivatedTiles`) never generates the bridge and spawns no debris. The same holds for a bridge a Burrower brought down: `bWholeCollapse` arrives before `BeginPlay`, `OnRep_WholeCollapse` marks the bridge collapsed, and `BeginPlay` skips the PCG.
6. `bWholeCollapse` and `WholeCollapseOrigin` replicate with no condition (not InitialOnly), because they are set during play; a client that missed the multicast runs the collapse from the OnRep instead.

## Class structure

Two sides work together. The planner side runs on the server only: the world subsystem, its settings and the plan records. The bridge side runs everywhere: one replicated actor per bridge whose PCG graph builds the deck locally, and the two Blueprints that pick the graph and the collapse mode.

### The planner

```mermaid
classDiagram
  class UWorldSubsystem
  class UDeveloperSettings
  class UMyHexBridgeSubsystem {
    -TMap~Key, FPlatformEntry~ Platforms
    -TArray~AMyHexPlatform~ PendingPlatforms
    -TArray~FBridgeRecord~ Bridges
    -TArray~AMyHexBridge~ BridgeActors
    -TMap~Pair, bool~ TraceCache
    -int32 NextSerial
    -int32 CurrentBurst
    -float LengthScale
    +OnWorldBeginPlay(World)
    +RegisterPlatform(Platform)
    +UnregisterPlatform(Platform)
    +NotifyBridgeCollapsing(Bridge)
    +RegisterBridgeActor(Bridge)
    +GetBridgeActors()
    +GetLengthScale() float
    +GetLeadPawn() APawn
    +GetLeadPathDistance(OutDistance) bool
    +RegisterPathSpline(Spline)
    +TryConsumeCullBudget() bool
    -ProcessPendingPlatforms()
    -InitPlatformEntry(Platform, Entry)
    -TraceReaches(From, To, Target) bool
    -SpawnBridge(A, EdgeA, B, EdgeB, Tangents) AMyHexBridge
    -SelectLeadPawn() APawn
  }
  class FPlanner {
    <<struct in the .cpp>>
    +Run()
    -SplitRecords()
    -FormPairs()
    -MakeCandidate()
    -BuildDeck()
    -SpinePass()
    -TreePass()
    -LoopPass()
    -LeafPass()
    -RoutePass()
    -BypassPass()
    -BranchPass()
    -FallbackPass()
    -RescuePass()
    -Finish()
  }
  class FPlatformEntry {
    +Platform
    +TArray~FEdgeTile~ EdgeTiles
    +TArray~FTileInfo~ Tiles
    +HexVerts, Footprint
    +float SplineDistance
    +int32 Serial
    +int32 Burst
    +uint8 Chain
    +EPlatformKind Kind
    +bool bIslet
    +TArray~FEdgeTile~ CollapsedEdges
  }
  class FBridgeRecord {
    +Bridge
    +KeyA, KeyB
    +TileA, TileB
    +TangentA, TangentB
    +Deck
    +double Length
    +EBridgePass Pass
    +bool bCurved
    +bool bDying
  }
  class EPlatformKind {
    <<enumeration>>
    Centre
    Side
    Ring
  }
  class EBridgePass {
    <<enumeration>>
    Spine
    Tree
    Loop
    Leaf
    Route
    Bypass
    Branch
    Fallback
    Rescue
  }
  class UMyHexBridgeSettings {
    +BridgeClass
    +BottomBridgeClass
    +float BuildDelay, MaxBuildDelay
    +float NeighborRadiusMultiplier
    +float MaxEdgeGap, MaxBridgeLength
    +float MaxSlopeDegrees
    +bool bCurvedBridges
    +float MaxEndAngleDegrees
    +int32 MaxBridgesSmall, Medium, Large
    +float BridgeSeparation
    +float PlatformClearance
    +bool bAllowCrossChain
    +float ChainSplitHeight
    +bool bReplanBursts
    +bool bRevalidateBridges
    +bool bDrawDebug
  }
  class AMyHexBridgeBuilder {
    <<older actor, from before this run>>
  }
  UWorldSubsystem <|-- UMyHexBridgeSubsystem
  UDeveloperSettings <|-- UMyHexBridgeSettings
  UMyHexBridgeSubsystem *-- FPlatformEntry : Platforms
  UMyHexBridgeSubsystem *-- FBridgeRecord : Bridges
  UMyHexBridgeSubsystem ..> FPlanner : one per batch
  FPlanner ..> FPlatformEntry : reads
  FPlanner ..> FBridgeRecord : plans
  FPlatformEntry --> EPlatformKind
  FBridgeRecord --> EBridgePass
  UMyHexBridgeSubsystem ..> UMyHexBridgeSettings : GetDefault
```

### The bridge actor

```mermaid
classDiagram
  class AActor
  class AMyHexBridge {
    #USplineComponent BridgeSpline
    #UPCGComponent PCGComponent
    +bool bIsBottomBridge
    #float SagRatio
    #EMyHexBridgeCollapseMode CollapseMode
    #BreakableMeshes
    #float CollapseSpeed
    #float CollapseJitter
    #debris limits
    -FMyHexBridgeEnds Ends
    -bool bWholeCollapse
    -WholeCollapseOrigin
    +OnEndTileCollapsed
    +InitBridge(Start, End, StartTangent, EndTangent, bBottom)
    +GetEnds() FMyHexBridgeEnds
    +HasEndTileCollapsed() bool
    +CollapseWholeFrom(WorldPoint)
    +IsCollapsingOrCollapsed() bool
    +GetLiveBridges(World, Out)
    +GetPiecesBounds() FBox
    +FindGeometricTouch(Capsules, Box, OutPoint) bool
    +DebugCollapse(Near)
    #HandleEndTileCollapsed(Platform, Tile)
    -ApplyEnds()
    -BindToPlatforms()
    -OnPlatformTileActivated(Platform, Tile)
    -NotifyEndTileCollapsed(Platform, Tile)
    -MarkCollapsed()
    -CollapseOrDestroy(bWithDebris)
    -StartCollapse(bWithDebris)
    -AdvanceCollapse()
    -FinishCollapse()
    -MulticastCollapseWholeFrom(Point)
    -RunWholeCollapse(Origin)
    -OnRep_Ends()
    -OnRep_WholeCollapse()
    -OnGraphGenerated(Component)
    -CachePieces()
  }
  class FMyHexBridgeEnds {
    +FMyHexBridgeEnd Start
    +FMyHexBridgeEnd End
    +FVector StartTangent
    +FVector EndTangent
  }
  class FMyHexBridgeEnd {
    +AMyHexPlatform Platform
    +FIntVector Tile
    +FVector Location
  }
  class EMyHexBridgeCollapseMode {
    <<enumeration>>
    None
    GeometryCollections
    PhysicsMeshes
  }
  class BP_MyHexBridge {
    <<Blueprint>>
    PCG_Bridge, wooden
    PhysicsMeshes
  }
  class BP_MyHexBridge2 {
    <<Blueprint>>
    PCG_Bridge2, stone
    GeometryCollections
  }
  class AMyHexPlatform {
    +OnHexTileActivated
    +RegisterBridge(Bridge)
    +RegisterPathBridge(Bridge)
    +IsTileCollapsed(Coord) bool
    +EdgeInstances
  }
  class ABurrowerCharacter {
    -CheckBridgeTouch()
  }
  class MyHexGeometry {
    <<namespace>>
    FObb
    SegmentObbDistanceSquared()
    ObbsOverlap()
  }
  AActor <|-- AMyHexBridge
  AMyHexBridge <|-- BP_MyHexBridge
  AMyHexBridge <|-- BP_MyHexBridge2
  AMyHexBridge *-- FMyHexBridgeEnds : Ends
  FMyHexBridgeEnds *-- FMyHexBridgeEnd
  AMyHexBridge --> EMyHexBridgeCollapseMode
  AMyHexBridge ..> AMyHexPlatform : binds OnHexTileActivated and OnEndPlay
  ABurrowerCharacter ..> AMyHexBridge : FindGeometricTouch, CollapseWholeFrom
  AMyHexBridge ..> MyHexGeometry : piece test
```

| Class or asset | Built on | File | What it does here |
|---|---|---|---|
| `UMyHexBridgeSubsystem` | `UWorldSubsystem` (Game and PIE worlds) | `Source/Aura/Public/Actors/MyHexBridgeSubsystem.h` | Server: collects platforms, plans and spawns bridges, notifies platforms, blocks the edges of collapsed bridges. Every machine: async-loads the two bridge classes and keeps the list of bridge actors. Also the lead pawn, path spline and cull budget ([[Redo3 Hex Path and Ranking#The lead pawn]]). |
| `FPlanner` | struct inside `MyHexBridgeSubsystem.cpp` | `Source/Aura/Private/Actors/MyHexBridgeSubsystem.cpp` | One batch: splits the old records, forms pairs and options, runs the nine passes, then `Finish` spawns, keeps or destroys. |
| `FPlatformEntry`, `FBridgeRecord`, `FEdgeTile`, `FEdgeWorld`, `FTileInfo` | private structs of the subsystem | `MyHexBridgeSubsystem.h` | What the planner knows about a platform (serial, burst, chain, kind, edges stored by tile coordinate, collapsed edges) and about a bridge (ends, tangents, deck, pass). |
| `EPlatformKind`, `EBridgePass` | private enums | same | Centre, Side or Ring; the pass that planned a bridge (for logs and debug colours). |
| `UMyHexBridgeSettings` | `UDeveloperSettings` (`Config = Game`) | `Source/Aura/Public/Actors/MyHexBridgeSettings.h` | Project Settings > Game > Hex Bridges: classes, batching, lengths, angles, caps, clearances, chains, bursts, revalidation, debug. |
| `AMyHexBridge` | `AActor`, replicated, `bAlwaysRelevant` | `Source/Aura/Public/Actors/MyHexBridge.h` | One bridge: the spline and PCG component, the replicated ends, the dip, the listeners on both platforms, the end-tile collapse, the whole collapse and the piece test. |
| `FMyHexBridgeEnds`, `FMyHexBridgeEnd` | `USTRUCT`s | same | The two ends (platform, tile, location) and the tangents, replicated `COND_InitialOnly`. |
| `EMyHexBridgeCollapseMode` | `UENUM` | same | None, GeometryCollections (stone), PhysicsMeshes (wood). |
| `BP_MyHexBridge`, `BP_MyHexBridge2` | Blueprints of `AMyHexBridge` | `/Game/Assets/MyPlatform/` | `BridgeClass` (wooden, `PCG_Bridge`) and `BottomBridgeClass` (stone, `PCG_Bridge2`). |
| `AMyHexPlatform` | `AActor` | `Source/Aura/Public/Actors/MyHexPlatform.h` | Registers with the planner, exposes its open edges (`EdgeInstances`), keeps its bridges and path bridges, fires `OnHexTileActivated`. |
| `ABurrowerCharacter` | `AMyEnemyChar` | `Source/Aura/Public/Burrower/BurrowerCharacter.h` | Its server-side touch check calls `CollapseWholeFrom` ([[Redo3 Burrower#Bridge touch collapses the whole bridge]]). |
| `MyHexGeometry` | header-only namespace | `Source/Aura/Public/Actors/MyHexGeometry.h` | Oriented boxes and segment tests for the piece test. |
| `AMyHexBridgeBuilder` | `AActor` | `Source/Aura/Public/Actors/MyHexBridgeBuilder.h` | The older hand-placed builder from before this run; `steps.md` says to remove it from levels. Its trace constants clashed with the subsystem's in a unity build until `5bec016`. |

## UMyHexBridgeSubsystem

A `UWorldSubsystem` for Game and PIE worlds. Everything in it runs on the server, with two exceptions on clients too: `OnWorldBeginPlay` async-loads `BridgeClass` and `BottomBridgeClass` through the asset manager's streamable manager, so the first stone bridge does not block the game thread to load its Blueprint and graph; and since `a864479` the list of bridge actors (`RegisterBridgeActor`, `UnregisterBridgeActor`, `GetBridgeActors`, weak pointers kept by each bridge's `BeginPlay` and `EndPlay`), which `AMyHexBridge::GetLiveBridges` reads without an actor iterator.

### Pairs and options

- `FormPairs` pairs each planned platform with every platform in nearby grid cells (`SpatialCellSize` 10000 cm, searched as far as the largest pair range seen so far) that is on the same chain (unless `bAllowCrossChain`), not collapsing, and in range: origins within `NeighborRadiusMultiplier` (5) x GridSize x HexRadius of the larger platform, or within both footprints plus `MaxEdgeGap` (3000 cm, scaled).
- `MakeCandidate` picks the live edges of each platform that face the other (`CandidateEdges` 12, `FacingDot` 0.25) and keeps up to `MaxOptions` 10 edge-pair options per pair (`OptionsPerEndTile` 2), cheapest first. Cost is length plus visual terms for bending, meeting a tile side at an angle, net heading change and slope.
- `BuildDeck`: a deck is straight, or one cubic Hermite segment that leaves and arrives square to the two tile sides, with a turn radius of at least 4 m and a bulge of at most 1.5 m. Decks under 5 m stay straight. `MaxEndAngleDegrees` (40) and `MaxStraightEndAngleDegrees` (15) limit how far off square an end may be. The slope is checked along the whole curve against `MaxSlopeDegrees`.

### The rules a bridge must pass

| Check | What it rejects |
|---|---|
| `EndConflict` | Over the platform's cap (`MaxBridgesSmall`, `MaxBridgesMedium`, `MaxBridgesLarge`), the same tile side twice, ends closer than `MinEndSpacingRadii` (3 HexRadius), ends closer than `MinBridgeSpreadDegrees` (40) around the centre, and fans of nearly parallel decks within 8 m. An islet may have two ends 1.4 R apart when the bridges leave at least 100 degrees apart (a stepping stone). |
| `CrossConflict` | Decks that cross or pass within `BridgeSeparation` (300 cm) top-down at heights closer than `MinBridgeVerticalClearance` (500 cm). Same-chain decks never come within `SameChainSeparation` (250 cm). |
| `ClearOfPlatforms` | A deck within `PlatformClearance` (230 cm, exact hexagon distance) of any tile of a third platform while it is inside that pillar's height band (top + 5 m down to bottom - 2.5 m). `OwnClear` keeps the deck, past a short skip at each end, clear of the other tiles of its own two platforms near deck height (a deck grazing the pillar next to its edge looks clipped). |
| `LensBlocked` | Optional links whose "lens" (a disc at its middle whose diameter is 0.9 x the chord) holds a tile of a third same-chain platform: only natural neighbours get extra bridges. |
| `TraceOk` | The line traces, run only after every geometric rule has passed. A straight deck is traced both ways (`TraceReaches`), each from 5 cm outside one side to 10 cm inside the other, 5 cm below the walking surface; a curved deck traces 2 to 8 segments just under the deck. The first hit must be the target platform within 0.6 HexRadius of the target side. All bridge actors are ignored, and results are cached per burst. |

### The nine passes

Lengths are at HexRadius 100 and scale with it.

| Pass | What it plans | Debug colour |
|---|---|---|
| Spine | Consecutive centre platforms of each chain (sorted by `SplineDistance`, up to 75 m apart along the path) get their best route first, at most 4 hops | Blue |
| Tree | Kruskal on cost over every candidate. A failed option queues the pair's next one; one that failed only an end rule is retried once at 1.3x cost with relaxed rules | Green |
| Loop | A pair not linked yet gets a natural link when the walk over the network is longer than 1.5 to 3 times its length (short to long links), up to `LoopMaxLength` 2200 cm | Cyan |
| Leaf | A platform with one bridge gets a short second link that saves a real walk, up to 16 m | Yellow |
| Route | A bridge whose loss would split the main route gets the link across it that removes the most route cuts per cost | Orange |
| Bypass | For consecutive centre platforms around the batch, when the outer two cannot reach each other without the middle one within 2x their distance, the cheapest set of links that gives such a walk | Magenta |
| Branch | A bridge that alone holds a side branch of 2 or more platforms gets the cheapest short link across | Purple |
| Fallback | Pairs still in different components: any option with relaxed rules, then wide options | Red |
| Rescue | A platform still without a bridge tries every platform in reach, nearest first, with wide options and no length cap | White |

With `bDrawDebug` on, each spawned deck is drawn 30 cm above the bridge for 10 s in its pass colour, the straight traces in green (reached) or red, and the curved trace segments in orange (hit) or cyan.

### Other jobs

The subsystem is also the per-world home of the lead pawn (`GetLeadPawn`, `SelectLeadPawn` returns the first living pawn among `AMyGameState::GetLeadingPlayerStates()`), the lead's distance along the registered path spline (`GetLeadPathDistance`, both cached per frame), the path spline itself (`RegisterPathSpline`, last one wins) and a cull budget of 4 platforms per frame (`TryConsumeCullBudget`). These serve collapse and culling and are described on [[Redo3 Hex Path and Ranking#The lead pawn]]. Since PR #20, during a team match `SelectLeadPawn` skips a leader aboard an airship, and with no lead pawn `GetLeadPathDistance` falls back to the leader's last platform distance ([[Redo3 Matches and Lobby]]).

It also keeps, per platform entry, the `CollapsedEdges` that `NotifyBridgeCollapsing` fills when a bridge starts collapsing ([[#The planner never rebuilds a collapsed bridge]]).

## UMyHexBridgeSettings

A `UDeveloperSettings` class, Config = Game, shown as Project Settings > Game > Hex Bridges and saved to `DefaultGame.ini` under `[/Script/Aura.MyHexBridgeSettings]`. Lengths are for HexRadius 100; the ones marked "scaled" are multiplied by `GetLengthScale()` (largest registered platform HexRadius / 100). Heights, slopes, clearances and separations are not scaled: the deck and the player keep their size.

| Setting | C++ default | DefaultGame.ini now | What it does |
|---|---|---|---|
| `BridgeClass` | unset | `BP_MyHexBridge` | Actor for every bridge |
| `BottomBridgeClass` | unset | `BP_MyHexBridge2` | Actor for bridges with both ends on `HexLower` |
| `BuildDelay` | 0.1 s | 0.01 | Debounce after the latest registration |
| `MaxBuildDelay` | 0.5 s | | A batch is built at most this long after its first registration |
| `NeighborRadiusMultiplier` | 5 | 5 | Pair range in GridSize x HexRadius |
| `MaxEdgeGap` | 3000 cm, scaled | | Or within both footprints plus this |
| `MaxBridgeLength` | 4500 cm, scaled | 9000 | Longest bridge except in Rescue |
| `MaxSlopeDegrees` | 30 | 51.36 | Steepest deck, before any trace |
| `TraceChannel`, `SpatialCellSize` | Visibility, 10000 cm | | Trace channel, neighbour grid cell |
| `bCurvedBridges` | true | | Decks may bend to meet offset tile sides |
| `MaxEndAngleDegrees`, `MaxStraightEndAngleDegrees`, `StraightOnlyMaxEndAngleDegrees` | 40, 15, 30 | | How square an end must be (curved, straight, curves off) |
| `MaxBridgesSmall`, `MaxBridgesMedium`, `MaxBridgesLarge` | 3, 4, 6 | 10, 10, 10 | Caps for GridSize 2 or less, 3 to 5, 6 or more; Large is the hard limit |
| `MinEndSpacingRadii`, `MinBridgeSpreadDegrees` | 3, 40 | | End spacing in HexRadius, spread around the centre |
| `SameChainSeparation`, `BridgeSeparation`, `MinBridgeVerticalClearance`, `PlatformClearance` | 250, 300, 500, 230 cm | | Separation and clearance rules |
| `LoopMaxLength`, `IsletMaxLength`, `RouteMaxLength` | 2200, 1800, 2500 cm, scaled | | Longest loop, islet and route-repair links (an islet that becomes a through stepping stone allows 22 m) |
| `MaxSplineDistanceJump` | 0 (off), scaled | | Optional bridges never join platforms further apart along the path |
| `bAllowCrossChain` | false | False | Bridges between the lower and upper chains |
| `bSkipCollapsingPlatforms` | true | | Collapsing platforms are never paired |
| `ChainSplitHeight` | 860 cm | | Chain fallback for an untagged platform (height above the path), warned once |
| `bReplanBursts`, `BurstQuietTime`, `BurstMaxDuration` | true, 1 s, 8 s | | Re-plan the bridges of a burst with each new batch |
| `bRevalidateBridges`, `RevalidateClearance` | true, 120 cm | | Replace a fixed bridge that a new platform clips |
| `bDrawDebug` | false | False | Draw decks and traces |

The ini history: `17605e3` set `BridgeClass`, `NeighborRadiusMultiplier=5` and `bDrawDebug=True`; `de9336e` added `BottomBridgeClass`; Talal's `c0adc6e` (2026-10-18) added `BuildDelay=0.01`, `MaxSlopeDegrees=51.36`, all three caps at 10 and `bAllowCrossChain=True`; the 2026-11-15 commit `5d2fd5b` (filed under the MainMenu3 hook-up) set `bDrawDebug=False`, `bAllowCrossChain=False` and `MaxBridgeLength=9000`.

## AMyHexBridge

`Blueprintable` actor with a `USplineComponent` root (`BridgeSpline`) and a `UPCGComponent` whose trigger is Generate On Demand. The graph is set in the Blueprint child.

### Ends, spline and the rope dip

- `InitBridge` (server only, between deferred spawn and `FinishSpawning`) stores the ends, the tangents and `bIsBottomBridge`. `BeginPlay` on the server destroys a bridge whose end platform was culled between planning and spawning.
- `ApplyEnds` puts the spline on `Ends.Start.Location` and `Ends.End.Location`, the middle of each tile's open side at walking height. Non-zero tangents are applied verbatim, so every machine gets the same curve.
- A top bridge (`bIsBottomBridge` false) dips like a rope bridge: its middle sits `SagRatio` (0.1143) x the end distance below the planned deck. The planned cubic is split at its middle into two cubics with halved tangents (the same path from above), the middle point drops by the sag and the end tangents' Z move by the same amount. Bottom bridges never dip.
- The planner's slope and clearance checks do not include the dip, and the planner has its own sag constant (`HexBridgePlan::SagRatio`), which is 0.
- `ApplyEnds` also registers the deck with `UMyHexMinimapSubsystem`, which draws it ([[Redo3 Hex Minimap]]).

### Listening to the end platforms

- `BindToPlatforms` binds `OnPlatformTileActivated` to both platforms' `OnHexTileActivated`. On the server it also binds `HandleEndPlatformEndPlay` to their `OnEndPlay` (a culled or streamed-out platform takes its bridges with it), adds itself to the platform's `Bridges` list (`RegisterBridge`, used to keep a platform alive while a player is within `BridgeKeepDistance` 300 cm of one of its bridges) and to `PathBridges` (`RegisterPathBridge`), whose end tiles become the replicated `PathStartTiles` that the tile paths and the paving start from ([[Redo3 Path Paving]]).
- If an end tile has already collapsed when it binds, it treats that like seeing the collapse, with `bEndTileCollapseSeen` false so no debris spawns.
- `NotifyEndTileCollapsed` only counts the first end, marks the bridge collapsed (`MarkCollapsed`, since `738e235`: it sets `bEndTileCollapsed` and, on the server, tells the planner through `NotifyBridgeCollapsing`), records whether it was the start (`bCollapseFromStart`), runs the `HandleEndTileCollapsed` BlueprintNativeEvent and broadcasts `OnEndTileCollapsed(Bridge, Platform, Tile)`.
- `EndPlay` unbinds from both platforms, unregisters from their bridge and path lists, from the minimap and from the subsystem's bridge actor list. `AMyHexPlatform::UnregisterPathBridge` keeps the walkway when the bridge `IsCollapsingOrCollapsed` (before `738e235` it tested `HasEndTileCollapsed`), so the walkway to a bridge that came down is not rebuilt.

### The collapse

```mermaid
flowchart LR
  T["Platform OnHexTileActivated"] --> Q{"Is it one of the two end tiles?"}
  Q -- "first one" --> N["NotifyEndTileCollapsed: MarkCollapsed, bCollapseFromStart"]
  N --> H["HandleEndTileCollapsed"]
  W["RunWholeCollapse: MarkCollapsed, bCollapseFromPoint"] --> CD
  H --> CD["CollapseOrDestroy"]
  CD -- "CollapseMode None" --> D0["Server destroys after DestroyDelay"]
  CD -- "GeometryCollections or PhysicsMeshes" --> S["StartCollapse: time per piece from the front distance"]
  S --> A["AdvanceCollapse each tick: RemoveInstances, destroy torches"]
  A -- "visible piece near the local player" --> DB["Debris: GC actor or physics mesh"]
  A --> F["FinishCollapse: server Destroy"]
```

1. `HandleEndTileCollapsed_Implementation` calls `CollapseOrDestroy(bWithDebris)` (split out in `738e235`, so the whole collapse can share it), with debris only if the collapse was seen and `IsNearLocalPlayer()` (the first local player's pawn, or its camera, within `DebrisMaxDistance` 5000 cm of the spline, horizontally). `CollapseOrDestroy` calls `StartCollapse(bWithDebris)` on every machine when `CollapseMode` is not `None`; with `None` the server destroys the bridge (after `DestroyDelay` when `bDestroyWhenEndTileCollapses`).
2. `StartCollapse` cancels a generation still in progress, then makes one piece per instance of every ISM on the actor and one per piece actor (`GetPieceActors`: attached, valid, not replicated, so the torches). The front starts at `FrontDistance` along the spline: 0 or the spline length for the broken end, or for a whole collapse the deck point nearest the touch point (`bCollapseFromPoint`). Each piece's time is the absolute distance along the spline from there divided by `CollapseSpeed` (1500 cm/s) plus a random 0 to `CollapseJitter` (0.15 s), from a stream seeded with the two end locations, so the walk colliders go at about the same time everywhere. For the end-tile path these are the same times as before.
3. Invisible ISMs (the walk colliders) never spawn debris. With `GeometryCollections`, each visible mesh looks up its GC in `BreakableMeshes`.
4. `AdvanceCollapse` runs from `Tick`, removes all reached instances of each ISM in one `RemoveInstances` call (high to low, with `SetRemoveSwap` bookkeeping) and destroys reached torches. A player on the deck falls when the colliders under them go.
5. Debris: a Geometry Collection becomes a non-replicated `AGeometryCollectionActor`, `Chaos_Object_Dynamic`, with a user-defined initial velocity of `DebrisVelocity` (0, 0, -100) plus a random sideways spread of up to half the piece size per axis (at most 100 cm/s), ignoring Pawn and Camera, life span `DebrisLifeSpan` (8 s), and `CrumbleActiveClusters` after `CrumbleDelay` (0.25 s). A physics mesh (and a GC-mode mesh without a GC) becomes a `UStaticMeshComponent` on a holder actor that outlives the bridge, `PhysicsActor` profile, ignoring Pawn and Camera, spinning at up to `DebrisMaxSpin` (90 deg/s). A mesh without simple collision just vanishes.
6. `FinishCollapse` stops the tick and, on the server, destroys the bridge (or sets `DestroyDelay` as its life span).

| Property (Hex Bridge, Collapse, Optimization) | Default | Notes |
|---|---|---|
| `bGenerateOnBeginPlay` | true | |
| `SagRatio` | 0.1143 | Top bridges only |
| `bDestroyWhenEndTileCollapses`, `DestroyDelay` | true, 0 s | With a collapse mode, counted from the end of the collapse |
| `CollapseMode` | `PhysicsMeshes` | `BP_MyHexBridge` keeps it; `BP_MyHexBridge2` uses `GeometryCollections` |
| `BreakableMeshes` | empty | Static mesh to GC map, set on `BP_MyHexBridge2` |
| `CollapseSpeed`, `CollapseJitter` | 1500 cm/s, 0.15 s | |
| `DebrisLifeSpan`, `DebrisVelocity`, `DebrisMaxSpin`, `CrumbleDelay` | 8 s, (0, 0, -100), 90, 0.25 s | `CrumbleDelay` below 0 never crumbles |
| `DebrisMaxDistance` | 5000 cm | No debris further from the local player |
| `DebrisMaxDepth`, `DebrisMinRadius` | 0, 0 | Deeper or smaller pieces just vanish (0 = off) |
| `MaxDebrisPieces` | 0 | Evenly spaced subset along the bridge (0 = no limit) |
| `bDebrisCastShadow` | false | |
| `MaxDrawDistance` | 0 | `SetCullDistance` on every ISM once the graph has generated (`OnGraphGenerated`) |

The Blueprint values are not readable from the repo. The 2026-10-24 optimisation notes give the ones that pass set: no debris from stone bridge pieces more than 6 m below the deck or smaller than 60 cm, at most 24 debris pieces per stone bridge and 40 per wooden one, and bridges drawn to 800 m.

### Testing in Simulate

`Aura.CollapseBridges X Y Z Radius` (not in shipping builds) collapses every bridge whose spline passes within Radius of the point, on this machine only, with debris, from the end nearer the point (`DebugCollapse`). It works in Simulate, where no tile ever breaks. Since `738e235` it marks the bridge through `MarkCollapsed` like the other triggers, so on a server the planner also blocks that bridge's edges. It stays local and end-based; it does not call `CollapseWholeFrom`.

## Whole-bridge collapse on a Burrower touch

Talal's ask of 2026-11-27, in the Burrower thread: "as soon as burrower overlaps any part of the bridge the whole bridge should also collapse". The Burrower decides what a touch is (its physics asset capsules and its swept rotor box, every 0.1 s on the server, see [[Redo3 Burrower#Bridge touch collapses the whole bridge]]) and calls the bridge. The bridge side came in `738e235`, got the piece test in `a864479`, and attached actors as pieces in `78598a7`; `hex_api.md` sections 8 and 9 in `Docs/Burrower/` describe it.

```mermaid
flowchart TD
  B["Burrower CheckBridgeTouch, server"] --> L["GetLiveBridges and GetPiecesBounds near the body"]
  L --> G["FindGeometricTouch: every ISM instance and attached part as an oriented box"]
  B --> O["Engine overlap on WorldStatic: deck cubes, walk colliders"]
  G --> C["CollapseWholeFrom touch point, server"]
  O --> C
  C --> R["bWholeCollapse and WholeCollapseOrigin replicated, ForceNetUpdate"]
  C --> M["MulticastCollapseWholeFrom, reliable"]
  M --> RW["RunWholeCollapse once per machine"]
  R -- "OnRep_WholeCollapse" --> RW
  RW --> MC["MarkCollapsed: server tells NotifyBridgeCollapsing"]
  RW --> CO["CollapseOrDestroy: StartCollapse from the touch point both ways"]
  CO --> FIN["FinishCollapse: server destroys"]
```

### CollapseWholeFrom and its replication

- **`CollapseWholeFrom(FVector WorldPoint)`** (BlueprintCallable, BlueprintAuthorityOnly). Server only; it does nothing while the bridge is being destroyed or once any collapse has started, so the Burrower may call it every check while it touches. It rounds the point to whole centimetres (what `FVector_NetQuantize` sends, so every machine starts the front at the same point), sets `bWholeCollapse` and `WholeCollapseOrigin`, calls `ForceNetUpdate`, then `MulticastCollapseWholeFrom` (NetMulticast, Reliable).
- **`RunWholeCollapse(Origin)`** runs once per machine (`bWholeCollapseRun`), from the multicast (the server's own call runs it first) or from `OnRep_WholeCollapse` (a client that missed the multicast, or a late joiner). It does nothing on a machine where an end tile already brought the bridge down. Otherwise it calls `MarkCollapsed`, sets `bCollapseFromPoint` and `CollapseFrontPoint`, and runs `CollapseOrDestroy(IsNearLocalPlayer())`, the same path as an end tile: the collapse with debris near the local player, or with `CollapseMode` None the server's destroy. A client that gets the bridge with the flag already set (before `BeginPlay`) only marks it and returns; `BeginPlay` then skips the PCG.
- **`IsCollapsingOrCollapsed()`** (BlueprintPure) is `bEndTileCollapsed || bWholeCollapse || bCollapsing`: true once an end tile fell or a whole collapse started, also after it finished. `HasEndTileCollapsed()` now also returns true after a whole collapse (both set `bEndTileCollapsed`).
- `HandleEndTileCollapsed` and `OnEndTileCollapsed` fire only for an end tile, never for a whole collapse.

### The planner never rebuilds a collapsed bridge

A whole collapse leaves both end tiles intact, so the planner would see those tile sides as free and bridge them again. `MarkCollapsed` (both triggers and `DebugCollapse`) calls `UMyHexBridgeSubsystem::NotifyBridgeCollapsing(Bridge)` on the server: it finds the bridge's record and adds its two end edges (tile plus missing neighbour) to each platform entry's `CollapsedEdges`. The planner's edge pass skips those edges in every later batch, and the next batch prunes the record because the bridge `IsCollapsingOrCollapsed`. The planner can still link the same two platforms on other edges (near the generation front, or Route and Rescue repairing a split). In the PIE runs, wooden and stone bridges (stone also from below) collapsed whole on server and client and a forced planner batch did not rebuild them.

### Live bridges and the piece test

The engine overlap only sees pieces with collision: the wooden deck cubes and the stone bridge's invisible walk colliders. The stone bridge's visible spans, edge stones, snow and about 17 m of rock layers have none, so `a864479` added a geometric test on the bridge:

- **`GetLiveBridges(World, Out)`** (static, any machine): every registered bridge that is valid, not being destroyed and not `IsCollapsingOrCollapsed`.
- **`GetPiecesBounds()`**: the world box of all pieces, colliding or not: `GetComponentsBoundingBox(true)` plus every ISM's instance boxes plus the attached actors' parts. `CachePieces` fills it from `OnGraphGenerated` (now bound whenever there is a PCG component, not only when `BeginPlay` generates); it is invalid before generation, after a cancelled one and on a late joiner that skipped the PCG.
- **`FindGeometricTouch(CapsuleStart, CapsuleEnd, CapsuleRadius, BoxToWorld, BoxHalfExtent, OutTouchPoint)`**: capsules as world segments with radii (padding added by the caller) and one box (transform scale ignored, half extent in world cm, as `AMyHexPlatform::ActivateTilesInWorldBox` takes it). Every instance of every ISM the graph spawned, visible or not, is its static mesh's bounds box through the instance and component matrices, an oriented box. It rejects by `PiecesBounds`, then each ISM's cached box, then per instance with the `GetInstancesOverlappingBox` test done inline, then tests exactly: segment to box distance against the radius, and box against box by separating axes. It returns the first touch and the point of that piece nearest the capsule's axis (or the box centre). No heap allocation up to 16 capsules.
- **Attached actors** (`78598a7`): `GetPieceActors` (the actors attached to the bridge that are valid and not replicated, the same rule `StartCollapse` now uses) adds each one's mesh components drawn in game and any primitive with physics collision, an instanced one per instance, any other as one oriented box. Triggers, hidden helpers, effects, splines, lights and sounds do not count, so today's `B_BridgeTorchFire` (a point light and a flicker timeline) adds nothing; the torch stick is already an ISM of the graph. `RefreshPiecesIfAttachChanged` caches again when the number of components attached to the root changes, so an actor a Blueprint attaches after the graph finished counts too.
- The cache assumes the bridge and its attached parts are static (`67ba819` documents this): a part that moves after the cache is only tested while the query also meets its cached box.
- **`MyHexGeometry.h`** (new, header only, namespace `MyHexGeometry`): `FObb`, `MakeObb`, `GetBounds`, `ClosestPointOnObb`, `PointSegmentDistanceSquared`, `SegmentObbDistanceSquared` and `ObbsOverlap` (15-axis separating axis test). `hex_api.md` records an offline test of these against brute-force references and a bench of 0.06 to 22.6 microseconds per bridge on a 40 m wooden-bridge-like ISM of 498 cubes.

The instance counts the docs give for scale: a wooden bridge has about 290 pieces at 20 m and 540 at 40 m; a stone bridge about 100 at 20 m and 350 at 72 m.

## The bridge PCG graphs

All three build from `BridgeSpline`, and all run locally on every machine. Which graph a bridge uses is set on its Blueprint.

| Graph | Blueprint | Used for |
|---|---|---|
| `PCG_SplineISMs` | `BP_MyHexBridge` until mid-October | Talal's original plank bridge (planks every 38 cm, two rails), already in the project at `fc9a077` |
| `PCG_Bridge` | `BP_MyHexBridge` | Wooden top bridges and cross-chain bridges |
| `PCG_Bridge2` | `BP_MyHexBridge2` | Stone bottom bridges |

No thread records `BP_MyHexBridge` being switched from `PCG_SplineISMs` to `PCG_Bridge`. The thread that built `PCG_Bridge` asked and got no answer; Talal's own `808d60c` (2026-10-16) changed `BP_MyHexBridge` and `PCG_Bridge`, and by 2026-10-20 the CPU profile counted the wooden bridge cubes in play.

### PCG_SplineISMs: rails that follow the spline

On 2026-10-07 Talal pointed out that the rails were pushed right, left and up without taking the spline's direction into account, and asked to "only make changes to the push to right/left/up. not random rotations". Each rail used two Add nodes on `Position.Y` and `Position.Z` in world space, so on a spline running along world Y both rails were shifted along the spline instead of out to the sides. They became one Transform Points node each, `RailOffset_Right` and `RailOffset_Left`, with the offset applied relative to each point's rotation and the same distances (rail 1: 143.6 right and 54.8 up; rail 2: 146.7 left and 54 up). Random rotations and seeds were left alone. The backup is `PCG_SplineISMs_BeforeTangentOffset`; both were committed in `b1f17f2` on 2026-10-10. An unconnected Add node of Talal's (Rotation.Right into an attribute `right`) was saved with it.

### PCG_Bridge: the wooden top bridge

Built on 2026-10-13 (`4c227a0`) in the empty `PCG_Bridge` from two reference images, with "supporting pillars only at the ends that merge into the floating platforms" and every mesh one mesh at different scales except the torch.

- Deck: chunky planks, slightly skewed, about 4% missing; stringers and cross beams underneath.
- Railings: posts about every 3 m, a top and a mid rail, one diagonal per panel.
- At each end a gate tower with X braces. Its posts stop 200 cm below the deck, inside the platform's edge pillar (about 215 cm deep), so they never reach the floor. A diagonal knee brace runs from low on the post to the deck underside.
- A torch on the right post: a cylinder stick plus the `B_BridgeTorchFire` actor. All wood is one cube mesh with `M_BridgeWood`.
- Layout: 10 sections left to right with named reroutes; the final Merge Points (8 wires into one pin) is the one exception.
- Tested on straight, sloped and curved splines, but only between the editor's 3-ring default platforms at HexRadius 300. The editor ran out of memory twice during the work.

![[redo3_curve.jpg]]

The whole wooden bridge on a curved test spline between two temporary platforms (`curve.png`, 2026-10-13).

![[redo3_cap5.jpg]]

One end tower close up: X braces, knee brace and the torch (`cap5.png`, 2026-10-13).

### PCG_Bridge2: the stone bottom bridge

Built on 2026-10-17 by the "Overlapping Geometry Collections" thread from the hall span in FrozenNorse's `L_Showcase` level (`669297e`).

- Deck: stone segments about every 170 cm, fitted to the length (the count grows with length, nothing is stretched), with seeded wobble, from `SM_Bridge2_Span_01` and `SM_Bridge2_Span_02` (the Cliff_01 deck slab and underside, merged from `L_Showcase` pieces).
- Landings: `SM_Bridge2_Landing` (Tilekit Tile_07 paving) on the tile at each end.
- Walking: invisible smooth collision boxes, one every 100 cm along the deck plus one per landing.
- Dressing: broken edge stones, thin snow, and about 17 m of rock mass in four tapering layers under the deck. Seeds are fixed. It passed tests at 13, 22 and 72 m and on curved bridges.
- Talal found the first version "not looking natural" because of repeating blocks; the rework added per-slab variation, edge rocks and the tapering rock mass.
- Edge stones (`2b8f15a`): `SM_Bridge2_Span_02` had its slab turned 180 degrees but kept the other mesh's sideways offset, so every other segment sat about 48 cm off centre and its edge stones floated. The mesh was re-merged so both spans span Y -146 to 146, and the edge stones now come from each wobbled deck segment (`Span_Wobble` to `Edges_Pick`), 105 to 135 cm out and 22 to 45 cm below the deck top.
- Landings (`ccb8ddf`, `19f78da`): first sunk 12 cm and narrowed from about 7.7 x 6.3 m to 4.6 x 3.9 m. Talal was then offered "Narrow" (graph only, recommended) or "Wide, smart" (C++, needs a restart) and Narrow was built: `SM_Bridge2_Landing` re-merged from five full-size slabs in a 2.6 x 3.7 m footprint plus the lip over the deck, `Ends_Landing` at scale 1, sunk 12 cm and shifted 7 cm, `Walk_Landing` box 350 x 260. Overhang past the end tile is 0 cm for bridges up to 30 degrees off square (the most seen in game was 29.5 degrees).
- Materials (2026-10-30, `ac1b069`): copies `MM_Cliffs_HexBridge` and `MM_SnowAssets_HexBridge` with seven MIs fade the bridge into the fog along the deck (`MF_FogFadeDepth_Deck`, from custom primitive data), and on 2026-11-05 to 11-06 they got the ink outline ([[Redo3 Hex Look and Atmosphere]]).

### Width: three times wider, then back to v1

- **3x (2026-10-22, `8d98fd7`).** Talal asked for bottom bridges three times as wide with fractured meshes. The thread made `SM_Bridge2_Span_01_W`, `SM_Bridge2_Span_02_W` and `SM_Bridge2_Landing_W` (Y x3), spread the lateral offsets, walk colliders and depth rocks x3, added denser depth rocks and more snow, and fractured the 11 stone meshes into GCs (`GC_Bridge2_Span_01_W`, `GC_Bridge2_Span_02_W`, `GC_Bridge2_Landing_W`, `GC_Boulder_01`, `GC_Cliff_02` to `GC_Cliff_05`, `GC_Snow_Pile`, `GC_Snow_Pile_03`, `GC_Snow_Pile_04`).
- **The catch.** The planner still spaced bridge ends for the old width (`MinEndSpacingRadii` is 3 HexRadius), so two 8.7 m decks leaving one platform could overlap. The CPU profile of 2026-10-23 also found a stone collapse spawned about 87 debris actors and 8.9 million triangles, 72% of them from the depth rocks.
- **Lighter GCs (2026-10-24, committed in `3d05747`).** The 11 GCs were rebuilt from `*_Lite` render-LOD copies in `Props/Bridge2/GCSource` with box implicits, and the debris limits above were added.
- **Back to v1 (2026-10-31, committed in `0cc1993`).** Talal asked to "fix the bottom bridge to the v1 narrower mode and replace all SMs and GCs spawns". The "Restore narrower v1 bottom bridge" thread found what v1 meant and, at Talal's request, handed the job to the thread that built the wide version. `PCG_Bridge2` went back to `SM_Bridge2_Span_01/02` and `SM_Bridge2_Landing` at v1 spacing, the fog-fade material moved to the slot that renders (the narrow meshes have an extra slot), and `GC_Bridge2_Span_01`, `GC_Bridge2_Span_02` and `GC_Bridge2_Landing` were fractured from light copies of the narrow meshes. `BP_MyHexBridge2` breaks into them and writes the deck spline ends to custom primitive data for the fog fade (its `ApplyDeckFogData`). The `_W` meshes and their GCs are still in the project, unused.

### Torches

- `B_BridgeTorchFire` (`/Game/Assets/MyPlatform/Bridge`) is a point light plus, until November, a fire Niagara system. The top bridges get one per end tower from `PCG_Bridge`.
- On 2026-10-31 the stone bridges got one at each end: the wooden bridge's torch nodes copied into `PCG_Bridge2`, a cylinder stick plus `B_BridgeTorchFire` on the right side of the landing, about 0.5 m back from the deck, with the fire 3 m up. The position is one point each in the "Torch Stick Point" and "Torch Fire Point" nodes. Simulate showed 64 torches on 32 stone bridges.
- The light: pure yellow (255, 241, 0) at 100,000 intensity with a 25.7 m radius. The 2026-10-24 pass made the lights unshadowed with a 60 m draw distance. The ice-look comparisons used a PIE-only peach override that went onto the shared Blueprint with the winning look, and on 2026-10-26 the torches went back to the original light. A warmer, weaker light suggested on 2026-10-24 was not applied.
- `08a123a` (work of 2026-11-01): the 126 bridge torch fires on the measured layout cost 2.9 to 3.9 ms of GPU sim, so the fire was removed and the light kept.
- Collapsing bridges destroy their torches when the front reaches them.

## Natural placement: how the planner was redesigned

The planner of `17605e3` gave a straight bridge to every pair of platforms within 5x the bigger one's grid size (up to 60 m) and picked the closest edges even when a bridge left an edge almost sideways. Talal's ask on 2026-10-05 was handed to the "Natural bridge placement" thread, which left the platform layout alone and rewrote only the pairing and the splines:

- Two short PIE runs captured 308 platforms and the 500 bridges the old logic built. A Python simulator outside the project ported Unreal's Perlin noise, `BuildHexGrid` (307 of 308 platforms identical) and the bridge rules, and rebuilt all 500 bridges to the millimetre.
- Four competing pairing designs were scored by three judges (path flow won 2 of 3, an organic curved design won the visual judge), merged, checked by a critic, ported to C++ and reviewed; three medium logic issues were fixed. The critic's find, a segment bridged in two batches never re-checking its first-batch bridges, became `bRevalidateBridges`.
- Against the old logic on Talal's level: 0 vs 82 crossing bridges, 0 vs 83 bridges passing over another platform, at most 6 vs 17 bridges on one platform, 0 vs 53 bridges between the chains, and both chains fully reachable (the old logic split the upper chain in 3).
- Accepted trade-off: about 30% of platforms, mostly small side ones, end up with one bridge (89 dead ends against 35). The old logic also built about 50 steep ramps between the chains by accident; the new one builds none by default (`bAllowCrossChain` false), and Talal did not say whether a few were wanted.

## HexRadius scaling

On 2026-10-07 Talal reported that bigger platforms overlapped and then got no bridges, and asked for one factor for the whole platform and bridge system ([[Redo3 Hex Path and Ranking#One HexRadius scales everything]]). On the bridge side:

- `a7bd059`: `GetLengthScale()` (largest registered HexRadius / 100). The planner multiplies the scaled settings and its horizontal constants (option length, curve radius and bulge, coarse step, trace segment length, fan distance, shared-end trims, own-tile skips, spine gap, loop, leaf, route, bypass and cut distances) by it. Centre platforms are found within 1500 cm x HexRadius / 100 of the path.
- `5bec016`: Unreal's unity build compiles `MyHexBridgeSubsystem.cpp` together with `MyHexBridgeBuilder.cpp` (the older level-placed `AMyHexBridgeBuilder`), whose anonymous namespace defines the same trace constant names. A `using namespace HexBridgeSubsystemTrace` in the planner made them ambiguous; it was removed and the uses qualified.
- `55f9c66`: the first radius 200 test had no overlaps but only 10 bridges, because the fixed trace offsets missed the doubled pillar side inset and bevelled top. `BridgeTraceStartOffset` (5 cm) and `BridgeTraceOvershoot` (10 cm) now scale; `BridgeTraceDepth` (5 cm) does not. Simulate then gave 194 bridges at radius 100 and 197 at radius 200 for the same 161 platforms.
- With `MaxBridgeLength=9000` in the ini, a map at HexRadius 200 allows straight bridges up to 180 m outside Rescue.

## Gotchas

- Everything in the planner is server only. Clients only see bridges as replicated actors with their ends; the chain tags and the path spline exist on the server only.
- Bottom means both ends on `HexLower`. A cross-chain bridge, when `bAllowCrossChain` is on, uses `BridgeClass` and dips.
- The dip is applied after planning and is not in the slope and clearance checks, and `MaxSlopeDegrees` is 51.36 in the ini.
- `DestroyDelay` defaults to 0: the server destroys the bridge as soon as its own front is through, which can cut a slightly later client collapse short. The code comment suggests a short delay; the Blueprint values are not recorded.
- Debris checks only the first local player controller, and a dedicated server never spawns debris.
- `MaxDrawDistance` uses `SetCullDistance`, which the 2026-10-24 analysis notes is ignored on Nanite components.
- The header comment on `SelectLeadPawn` still says "the first player on the server"; the code has used the `AMyGameState` ranking since Talal's `b95b254` (2026-10-07).
- `World_Bridges` in the platform graph must select the native `MyHexBridge` class, or platforms land on bridges of a sibling Blueprint (fixed in `86539d1`).
- Edit spline points only through the `USplineComponent` API: a mismatched point count crashed the editor while `PCG_Bridge2` was being built.
- The swarm readme says other geometry, bridges included, is only avoided by sentinels when its Blueprint has a `UMechSentinelObstacleComponent`; no thread records adding one to the bridges ([[MechSentinel Movement and Avoidance]]).
- Closing a GC editor tab before quitting avoids an engine assert in the Dataflow editor teardown, which crashed the editor on 2026-10-23 with `GC_Bridge2_Span_01_W` open.
- A whole collapse does not fire `HandleEndTileCollapsed` or `OnEndTileCollapsed`; Blueprint code that listens for a bridge going down should check `IsCollapsingOrCollapsed` too.
- The bridge touch reads the bridge's pieces from a cache made when the graph generated; a bridge whose generation was cancelled has no pieces and cannot be touched geometrically (only its collision, if any, through the overlap pass). PCG GPU or procedural instancing (`UPCGProceduralISMComponent`, not an ISM) would be invisible to both the touch and the collapse.

## How it changed

- **2026-10-03** `17605e3`: the bridge subsystem, built in an earlier Claude session with the growing path. Platforms register in `BeginPlay`; batches after `BuildDelay`; a coarse grid; one straight bridge per pair from the `CandidateEdgesPerPlatform` (4) closest facing edges (`MinFacingDot` 0.5), checked against `sin(MaxSlopeDegrees)` and traced both ways like `AMyHexBridgeBuilder`. `AMyHexBridge` with replicated ends and `HandleEndTileCollapsed`; the subsystem called `StartCollapsing` on every platform right after the batch. `BP_MyHexBridge`, `steps.md`, and `bDrawDebug=True`.
- **2026-10-04** (uncommitted then, in `e7a2588`): the earlier session's lead-landing work, rebuilt by "Mind map of hex collapse changes" for the Lead-Landing Collapse Map. `ProcessPendingPlatforms` calls `NotifyBridgesReady()` instead of `StartCollapsing()`, the root cause of platforms collapsing about 0.1 s after spawning. Bridges bind to both platforms' `OnEndPlay`, register in their bridge lists and destroy themselves if an end platform was already culled; a player within 300 cm of a bridge keeps both ends alive. The same work put the lead pawn (then the host's pawn), the path spline registry and the cull budget on the subsystem.
- **2026-10-05 to 10-06** (committed 2026-10-07 07:02 in `e7a2588`): the natural placement rewrite. `FPlanner` with its nine passes, curved decks (`StartTangent`, `EndTangent`), bursts and revalidation, and the new settings. "Commit and push current state" committed it with the rest of that week's work and noted it was untested in multiplayer PIE.
- **2026-10-07** `a7bd059`, `5bec016`, `55f9c66`: bridge lengths, then trace offsets, scale with HexRadius; the unity build clash fixed.
- **2026-10-07**: the rail offsets in `PCG_SplineISMs` follow each point's rotation (committed on 2026-10-10 in `b1f17f2`). Later that day Talal's `b95b254` made the lead pawn the top of the ranking.
- **2026-10-13** `4c227a0`: `PCG_Bridge`, `M_BridgeWood` and `B_BridgeTorchFire`. The thread's question whether to point `BP_MyHexBridge` at it got no answer.
- **2026-10-16** `808d60c` (Talal's commit): a rope dip of 0.1143 x the bridge length, added in `BeginPlay` as an inserted middle point, plus changes to `BP_MyHexBridge` and `PCG_Bridge`.
- **2026-10-17** `6444429`, `7a6f01e`: bridges register as path bridges so the platforms lay walkways from their end tiles; `7a6f01e` makes that server only, with the start tiles replicated (`PathStartTiles`) for deterministic paths ([[Redo3 Path Paving]], [[Redo3 Hex Tile Props]]).
- **2026-10-17 17:47** `669297e`: `PCG_Bridge2`, the `Props/Bridge2` meshes and `BP_MyHexBridge2`, at first only selectable as `BridgeClass`.
- **2026-10-17 18:33** `de9336e` (stamped 10:33 UTC): `bIsBottomBridge` and `BottomBridgeClass`, so lower-chain bridges are stone and straight. The dip moved into `ApplyEnds` as `SagRatio` with the split cubic, because the inserted point overshot and gave S-bends, pulling curved decks up to 2.7 m off their path. Both bridge classes are async-loaded at world begin play.
- **2026-10-17 18:54** `86539d1`: `World_Bridges` selects every `MyHexBridge`, so platforms no longer land on stone bridges.
- **2026-10-17 19:46 to 20:03** `2b8f15a`, `ccb8ddf`, `19f78da`: edge stones set into the deck, landings sunk and kept on the tile, then the narrow landing. The thread's branch reached redo3 through "Unpushed commits count" on 2026-10-18.
- **2026-10-18** `c0adc6e`: Talal's settings tuning (build delay 0.01, slope 51.36, caps 10, cross-chain on), committed by "Unpushed commits count".
- **2026-10-20 to 10-23**: CPU profiles. Runtime PCG gave the worst hitches (up to 466 ms) through Spawn Actor batches and per-instance collision, the wooden bridge cubes alone 1.2 s; Talal suspected the bottom bridge GCs of the second-run lag, which turned out to be Vulkan VRAM eviction, while the stone GCs did cost frame time.
- **2026-10-22** `8d98fd7`: the collapse from the broken end, `Aura.CollapseBridges`, GC mode on `BP_MyHexBridge2` and physics meshes on `BP_MyHexBridge`, and the 3x wide stone bridge. Tested in Simulate and PIE; the wooden capture missed its bridge.
- **2026-10-24** (committed 2026-11-15 in `3d05747`): `DebrisMaxDepth`, `DebrisMinRadius`, `MaxDebrisPieces`, `bDebrisCastShadow`, `MaxDrawDistance`; the 11 stone GCs rebuilt from `*_Lite` copies; LODs on the wide bridge meshes. The same pass made the torch lights unshadowed with a 60 m draw distance.
- **2026-10-26**: torch lights restored after the ice-look comparisons (no commit of its own).
- **2026-10-30** (in `ac1b069`): fog fade on the stone bridge materials.
- **2026-10-31** (committed 2026-11-15 in `0cc1993`): stone bridges back at v1 width, their own GCs, torches at both ends.
- **2026-11-01** (committed 2026-11-15 in `08a123a`): `B_BridgeTorchFire` loses its fire Niagara.
- **2026-11-15**: the "Push local changes to GitHub" thread split Talal's working copy into topic commits, among them `3d05747`, `ac1b069`, `0cc1993`, `08a123a` and `5d2fd5b`, whose ini hunk turned `bDrawDebug` and `bAllowCrossChain` off and set `MaxBridgeLength=9000`.
- **2026-11-25** (in PR #20, merged 2026-11-28 20:09): in a team match `SelectLeadPawn` skips leaders aboard a ship and `GetLeadPathDistance` falls back to the leader's last platform ([[Redo3 Matches and Lobby]]).
- **2026-11-27**: Talal asks the Burrower thread that a bridge the Burrower overlaps anywhere collapses whole.
- **2026-11-29 00:29** `738e235`: `CollapseWholeFrom`, `MulticastCollapseWholeFrom`, `RunWholeCollapse`, the replicated `bWholeCollapse` and `WholeCollapseOrigin`, `IsCollapsingOrCollapsed`, `MarkCollapsed` and `CollapseOrDestroy` (the end-tile path split so both triggers share it), the front from a point both ways in `StartCollapse`; `NotifyBridgeCollapsing` and `CollapsedEdges` in the planner, which also prunes collapsing bridges; `UnregisterPathBridge` keeps the walkway of any collapsed bridge. At first the Burrower's touch only used the engine overlap on the bridges' collision.
- **2026-11-29 04:36** `a864479`: review fixes. The review found the stone bridge's rock layers had no collision, so the overlap missed them: `GetLiveBridges` with the subsystem's bridge actor list on every machine, `GetPiecesBounds` and `FindGeometricTouch` over every ISM instance, the cache in `OnGraphGenerated` (bound whenever there is a PCG component), and the new `MyHexGeometry.h`. The docs got the known limits (client divergence under packet loss, the walkway lead-out of a re-bridged start tile).
- **2026-11-29 08:21** `78598a7`: actors attached to the bridge count as pieces (`GetPieceActors`, also used by `StartCollapse`), and the piece cache rebuilds when the root's attach children change (`RefreshPiecesIfAttachChanged`). `67ba819` (09:52) only documents that the cache assumes static parts. PR #23 merged at 11:49 (`efceb90`).

## Threads that worked on it

Seventeen threads built, tuned, measured or committed the bridges, oldest first. Several worked in Talal's working copy, so their bridge work reached GitHub later; each entry says where it landed. The full record of each thread is on [[Redo3 Threads]].

### Bring pinned artifacts into project

2026-10-04 · [[Redo3 Threads#Bring pinned artifacts into project|full thread record]]

- **For this page.** Listed the pinned artifacts [[Redo3 Artifact - Hex Path and Bridges]] and [[Redo3 Artifact - Hex Path Setup Steps]] from the earlier session that built `17605e3` in the project Library, unchanged.

### Mind map of hex collapse changes

2026-10-04 · [[Redo3 Threads#Mind map of hex collapse changes|full thread record]] · main page [[Redo3 Hex Path and Ranking]]

- **For this page.** Replayed the earlier session's 22 uncommitted edits on `9c04634` and mapped them in [[Redo3 Artifact - Lead-Landing Collapse Map]]. The bridge parts: `ProcessPendingPlatforms` calls `NotifyBridgesReady()` instead of `StartCollapsing()` (the root cause of platforms collapsing about 0.1 s after spawning); a bridge binds to both end platforms' `OnEndPlay` and dies with either; platforms keep a list of their bridges so a player within 300 cm of one keeps both ends alive (the mid-bridge jump fix). All of it landed in `e7a2588`.

### Natural bridge placement

2026-10-05 to 2026-10-06 · committed in `e7a2588` · [[Redo3 Threads#Natural bridge placement|full thread record]]

- **Asked.** "now the placement of bridges does not seem natural at all, please fix it and can revise the logic also by which the platforms are paired and splines spawned for the bridges", then "do rewriting with ultra effort", and at the end "make a mind map , explaining the structure and the flow of the whole subsystem and pin to claude".
- **Found.** The pairing lived in C++, not in PCG: every pair within 5x the bigger grid size (up to 60 m) got a straight bridge between the closest edges, even edges leaving almost sideways.
- **Measured.** Two short PIE runs captured 308 platforms and the 500 bridges the old logic built. A Python simulator ported Unreal's Perlin noise and `BuildHexGrid` (307 of 308 platforms identical) and rebuilt all 500 bridges to the millimetre.
- **Designed.** Four competing pairing designs were scored by three judges (path-flow won two of three, an organic curved design won the visual judge), merged and checked by a critic, which found that bridges from a segment's first batch were never re-checked (fixed with revalidation).
- **Built.** `FPlanner` with the nine passes, curved decks (`StartTangent`, `EndTangent` on `AMyHexBridge`), burst re-planning, revalidation and the new settings. A separate code review fixed three medium logic issues.
- **Result.** Against the old logic on Talal's level: 0 vs 82 crossing bridges, 0 vs 83 bridges over another platform, at most 6 vs 17 bridges on one platform, 0 vs 53 lower-to-upper bridges, both chains fully connected (the old logic split the upper chain in 3). Trade-off: 89 dead ends against 35.
- **Published.** [[Redo3 Artifact - Hex Bridge Subsystem Map]], pinned.
- **Left open.** No in-engine playtest result; no answer on a few ramps between the chains; `bDrawDebug` still on.

### Commit and push current state

2026-10-06 · [[Redo3 Threads#Commit and push current state|full thread record]]

- **For this page.** Committed the planner rewrite, the curved bridges, burst re-planning and the settings in `e7a2588` (2026-10-07 07:02), noting it was untested in multiplayer PIE and that `bDrawDebug=True` from `17605e3` was still on.

### platform and bridge system uptill hex radius scale

2026-10-07 to 2026-10-13 · [[Redo3 Threads#platform and bridge system uptill hex radius scale|full thread record]] · main page [[Redo3 Hex Platform PCG]]

- **Scaling.** Bridge lengths (`MaxEdgeGap`, `MaxBridgeLength`, `LoopMaxLength`, `IsletMaxLength`, `RouteMaxLength`, `MaxSplineDistanceJump` and the planner's horizontal constants) scale with `GetLengthScale()` (`a7bd059`); the trace offsets scale too after the radius 200 test found only 10 bridges (`55f9c66`); the unity build clash between the subsystem's trace constants and `MyHexBridgeBuilder.cpp` was fixed by qualifying them (`5bec016`). Radius 200 then gave 197 bridges with no fallback or rescue.
- **Wooden bridge (`4c227a0`, 2026-10-13).** Built `PCG_Bridge` from two reference images with supports only at the ends that end inside the platform's edge pillar, plus `M_BridgeWood` and `B_BridgeTorchFire`, tested on straight, sloped and curved splines. The editor ran out of memory twice (Rider about 6 GB and the editor about 12 GB of 23 GB).
- **Left open.** Whether to switch `BP_MyHexBridge` from `PCG_SplineISMs` to `PCG_Bridge` got no answer here; the towers may poke out under thin small platforms.

### Bridge rails follow spline tangent

2026-10-07 · committed in `b1f17f2` · [[Redo3 Threads#Bridge rails follow spline tangent|full thread record]]

- **Asked.** `PCG_SplineISMs` only moves the rails left, right and up "with taking into account the tangent of the spline"; "only make changes to the push to right/left/up. not random rotations".
- **Did.** Backed up the graph as `PCG_SplineISMs_BeforeTangentOffset`, paused while Talal edited the same graph, then replaced each rail's two world-space Add nodes with one Transform Points node (`RailOffset_Right`, `RailOffset_Left`) relative to the point rotation, with the same distances (143.6 right and 54.8 up; 146.7 left and 54 up). Checked on a spline along world Y. Talal's own unconnected Add node was saved with it.

### Overlapping Geometry Collections

2026-10-17 to 2026-11-15 · branch `claude/project-thread-2426yz` · [[Redo3 Threads#Overlapping Geometry Collections|full thread record]] · main page [[Redo3 Hex Tile Props]]

- **Asked (bridge parts).** A stone bridge that should look natural, straight stone bridges on the bottom chain (a `bIsBottomBridge` flag), the dip kept on top bridges without bad bends, sunken edge rocks and landings, and landings that do not hang over the void.
- **Built.** `PCG_Bridge2`, the `Props/Bridge2` meshes and `BP_MyHexBridge2` from the hall span in FrozenNorse's `L_Showcase` (`669297e`), reworked after Talal found it "not looking natural"; `bIsBottomBridge` and `BottomBridgeClass` with the dip moved into `ApplyEnds` as `SagRatio` on a split cubic, because the inserted point made S-bends (`de9336e`); `World_Bridges` selecting every `MyHexBridge` (`86539d1`); edge stones set into the deck (`2b8f15a`); landings sunk and kept on the tile, then the narrow landing Talal chose on a card (`ccb8ddf`, `19f78da`).
- **Problem.** A spline point count mismatch crashed the editor while `PCG_Bridge2` was being built; spline points are now only edited through the component API.

### Unpushed commits count

2026-10-18 · [[Redo3 Threads#Unpushed commits count|full thread record]]

- **For this page.** Brought the 2026-10-17 bridge commits from the branch onto redo3 unchanged and committed Talal's settings tuning as `c0adc6e` (build delay 0.01, slope 51.36, caps 10, cross-chain on).

### CPU profile during play

2026-10-19 to 2026-10-23 · [[Redo3 Threads#CPU profile during play|full thread record]] · main page [[Redo3 Engine Tools and Assets]]

- **For this page.** The 2026-10-20 profile found the worst hitches in runtime PCG (up to 466 ms, from Spawn Actor batches and per-instance collision), the wooden bridge cubes alone 1.2 s. Talal then suspected "the bottom bridges GCs are too heavy" for the second-run lag; that lag was Vulkan VRAM eviction, but a stone collapse did spawn about 87 debris actors and 8.9 million triangles, 72% from the depth rocks. The suggestion to turn off collision on the wooden cubes was not taken up.

### Collapsing bridges

2026-10-22 to 2026-10-31 · `8d98fd7` on `claude/project-thread-rbw5mj`, later work in `0cc1993` · [[Redo3 Threads#Collapsing bridges|full thread record]]

- **Asked.** Stone bridges three times as wide with fractured meshes, breaking into Geometry Collections "from the side whose tile broke first", and wooden bridges doing the same with simulated static meshes. On 2026-10-31: back to the v1 narrow width with GCs from the narrow meshes, and torches at both ends using the top bridges' actor.
- **Built (`8d98fd7`).** The collapse in `AMyHexBridge` (front from the broken end, `CollapseMode`, debris near the local player), the `Aura.CollapseBridges` test command, the 3x wide span and landing meshes and the 11 stone GCs. Tested in Simulate and PIE after coordinating an editor restart with the beam thread.
- **Reverted (2026-10-31, `0cc1993`).** `PCG_Bridge2` back on the narrow meshes at v1 spacing, the fog-fade material moved to the slot that renders, `GC_Bridge2_Span_01`, `GC_Bridge2_Span_02` and `GC_Bridge2_Landing` from light copies of the narrow meshes, a torch stick and `B_BridgeTorchFire` at both ends (64 torches on 32 stone bridges in Simulate). The wide meshes and GCs were kept but are unused.

### Add far-break ISMs for distant tiles

2026-10-24 to 2026-10-25 · committed 2026-11-15 in `3d05747` · [[Redo3 Threads#Add far-break ISMs for distant tiles|full thread record]] · main page [[Redo3 Hex Pillars and Breaking]]

- **For this page.** In the optimisation pass: `DebrisMaxDepth`, `DebrisMinRadius`, `MaxDebrisPieces`, `bDebrisCastShadow` and `MaxDrawDistance` on the bridge (no debris from stone pieces more than 6 m below the deck or smaller than 60 cm, at most 24 pieces per stone bridge and 40 per wooden one, drawn to 800 m), the 11 stone GCs rebuilt from `*_Lite` copies with box implicits, LODs on the wide meshes, and unshadowed torch lights with a 60 m draw distance.

### Fix and extend the hex ink lines

2026-10-25 to 2026-11-06 · committed 2026-11-15 · [[Redo3 Threads#Fix and extend the hex ink lines|full thread record]] · main page [[Redo3 Hex Look and Atmosphere]]

- **For this page.** Restored the bright bridge torch lights after the ice-look comparisons (2026-10-26, Talal asked for "the bright original bridge lamps"), and on 2026-11-05 added the ink outline to the stone bridge materials.

### Restore narrower v1 bottom bridge

2026-10-31 · answer only · [[Redo3 Threads#Restore narrower v1 bottom bridge|full thread record]]

- **Asked.** "fix the bottom bridge to the v1 narrower mode and replace all SMs and GCs spawns", then "shouldnt this be passed to the thread that did the bottom bridge work?"
- **Did.** Worked out that "v1" meant the width before `8d98fd7`, changed nothing, and the job went to "Collapsing bridges", which did it in `0cc1993`.

### Optimize the hex atmosphere effects

2026-10-30 to 2026-11-01 · committed 2026-11-15 · [[Redo3 Threads#Optimize the hex atmosphere effects|full thread record]] · main page [[Redo3 Hex Look and Atmosphere]]

- **For this page.** The stone bridges fade into the fog along the deck: copies `MM_Cliffs_HexBridge` and `MM_SnowAssets_HexBridge` with seven MIs and `MF_FogFadeDepth_Deck` (in `ac1b069`). On 2026-11-01 Talal asked to keep the torch lights but drop their Niagara fire, so `B_BridgeTorchFire` lost it (`08a123a`). Falling stone pieces still lose the fog fade, which needs a small C++ change.

### Pave bridge paths with stone patterns

2026-10-25 to 2026-10-30 · committed 2026-11-15 in `5ccdfef` · [[Redo3 Threads#Pave bridge paths with stone patterns|full thread record]] · main page [[Redo3 Path Paving]]

- **For this page.** Paves the tile paths that start at each bridge's end tile (the platform's `PathBridges` and replicated `PathStartTiles`), so the stones lead from every bridge into the platform's plaza.

### Push local changes to GitHub

2026-11-15 · branch `claude/project-thread-weyt5l` · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **For this page.** Committed the October and November bridge work from Talal's working copy as topic commits: `3d05747` (lighter GCs and debris limits), `ac1b069` (fog fade materials), `0cc1993` (v1 width, GCs, end torches), `08a123a` (no torch fire) and the ini hunk in `5d2fd5b` that turned `bDrawDebug` and `bAllowCrossChain` off and set `MaxBridgeLength=9000`.

### Model, rig and export the burrower creature

2026-11-05 to 2026-11-29 · PR #23, merged as `efceb90` · [[Redo3 Threads#Model, rig and export the burrower creature|full thread record]] · main page [[Redo3 Burrower]]

- **Asked.** On 2026-11-27: "as soon as burrower overlaps any part of the bridge the whole bridge should also collapse".
- **Built (`738e235`).** `CollapseWholeFrom`, the reliable multicast and the replicated `bWholeCollapse` / `WholeCollapseOrigin`, `RunWholeCollapse`, `IsCollapsingOrCollapsed`, `MarkCollapsed` and `CollapseOrDestroy` (shared with the end-tile path), a front that runs both ways from the touch point, and the planner's `NotifyBridgeCollapsing` with `CollapsedEdges`, so a bridge brought down is never rebuilt on the same edges.
- **Review fixes (`a864479`, `78598a7`, `67ba819`).** The stone bridge's rock layers have no collision, so the engine overlap missed them: `GetLiveBridges` with the subsystem's bridge actor list, `GetPiecesBounds` and `FindGeometricTouch` over every ISM instance, the piece cache in `OnGraphGenerated`, the new `MyHexGeometry.h`, attached actors as pieces with a re-cache when they change, and a note that the cache assumes static parts.
- **Tested.** Wooden and stone bridges in listen-server PIE.
- **Left open.** Under packet loss a client can run the collapse from an end instead of the touch point; a re-bridged start tile keeps its old walkway lead-out.

## Artifacts and files

- [[Redo3 Artifact - Hex Bridge Subsystem Map]]: the pinned page of 2026-10-06 with a mind map of the subsystem, a flowchart of one batch in six steps, and line numbers in `MyHexBridgeSubsystem.cpp` from the then uncommitted working copy.
- [[Redo3 Artifact - Lead-Landing Collapse Map]]: the 2026-10-04 map of the changes that made platforms wait for their bridges and the lead, with the bridge's end-platform bindings.
- [[Redo3 Artifact - Hex platforms - LODs vs switching instances off]]: the 2026-10-24 analysis with the triangle shares of the stone bridge kit and the wooden bridge cubes, and the draw-distance advice for `AMyHexBridge`.
- [[Redo3 Artifact - Hex platform optimization - what changed]]: the 2026-10-24 pass, with the stone bridge debris limits, the lighter GCs and the torch and bridge draw distances.
- [[Redo3 Artifact - Hex Path and Bridges]]: pinned from an earlier session; a walkthrough of the first version (`17605e3`): the path spawner, segments, bridge subsystem, bridge actor and settings, with a structure diagram, a sequence diagram of one path extension, four flows with code line references and a table of defaults.
- [[Redo3 Artifact - Hex Path Setup Steps]]: pinned from the same earlier session; a nine-step setup checklist that mirrors the repo's `steps.md`, "Hex Path and Bridges: Setup Steps".
- [[Redo3 Files - Hex Path and Bridges]]: the wooden bridge captures `curve.png` and `cap5.png`, and the collapse captures `collapse_bottom.png`, `collapse_bottom2.png`, `collapse_narrow.png` and `collapse_top.png` (the last shows no collapse, because the test command missed the bridge).

## Where it lives

| What | Path |
|---|---|
| Bridge subsystem | `Source/Aura/Public/Actors/MyHexBridgeSubsystem.h`, `Source/Aura/Private/Actors/MyHexBridgeSubsystem.cpp` (`HexBridgePlan` constants, `FPlanner`) |
| Settings | `Source/Aura/Public/Actors/MyHexBridgeSettings.h`; `Config/DefaultGame.ini` `[/Script/Aura.MyHexBridgeSettings]`; Project Settings > Game > Hex Bridges |
| Bridge actor | `Source/Aura/Public/Actors/MyHexBridge.h`, `Source/Aura/Private/Actors/MyHexBridge.cpp` (the whole-bridge collapse and the piece test in their own sections; `Aura.CollapseBridges` at the end) |
| Piece test maths | `Source/Aura/Public/Actors/MyHexGeometry.h` (header only, namespace `MyHexGeometry`) |
| The caller | `ABurrowerCharacter::CheckBridgeTouch` in `Source/Aura/Private/Burrower/BurrowerCharacter.cpp` ([[Redo3 Burrower]]) |
| Whole-collapse API notes | `Docs/Burrower/hex_api.md` sections 8 and 9; known limits in `Docs/Burrower/cpp_notes.md` |
| Platform side | `Source/Aura/Public/Actors/MyHexPlatform.h` and `.cpp`: `RegisterPlatform` call in `BeginPlay`, `NotifyBridgesReady`, `RegisterBridge`, `RegisterPathBridge`, `OnHexTileActivated`, `IsTileCollapsed`, `bWaitForBridgesBeforeCollapsing`, `BridgeKeepDistance` |
| Older builder (not used by the path) | `Source/Aura/Public/Actors/MyHexBridgeBuilder.h`, `Source/Aura/Private/Actors/MyHexBridgeBuilder.cpp`, `/Game/Assets/MyPlatform/BP_MyHexBridgeBuilder` |
| Bridge Blueprints | `/Game/Assets/MyPlatform/BP_MyHexBridge` (wooden, top), `/Game/Assets/MyPlatform/BP_MyHexBridge2` (stone, bottom) |
| Bridge graphs | `/Game/Assets/MyPlatform/PCGs/PCG_Bridge`, `PCG_Bridge2`, `PCG_SplineISMs`, `PCG_SplineISMs_BeforeTangentOffset` |
| Wooden bridge assets | `/Game/Assets/MyPlatform/Bridge/M_BridgeWood`, `/Game/Assets/MyPlatform/Bridge/B_BridgeTorchFire` |
| Stone bridge meshes | `/Game/Assets/MyPlatform/Props/Bridge2/SM_Bridge2_Span_01`, `SM_Bridge2_Span_02`, `SM_Bridge2_Landing` and the unused `_W` copies |
| Stone bridge GCs | `/Game/Assets/MyPlatform/Props/Bridge2/GCs/` (14), sources `/Game/Assets/MyPlatform/Props/Bridge2/GCSource/*_Lite` (14) |
| Stone bridge materials | `/Game/Assets/MyPlatform/HexPlatforms/Bridge/MM_Cliffs_HexBridge`, `MM_SnowAssets_HexBridge` and seven MIs; `/Game/Assets/MyPlatform/Mats/MF_FogFadeDepth_Deck` |
| Bridges as platform obstacles | `World_Bridges` in `/Game/Assets/MyPlatform/PCGs/PCG_SplineIHexPlatformsFromSpline` |
| Setup doc | `steps.md` (repo root, the setup of `17605e3`) |
| Log category | `LogHexBridgeSubsystem` |

## Open items

- No clean close-up of the wooden bridge collapse was ever captured.
- The unused 3x wide `SM_Bridge2_*_W` meshes and their GCs could be deleted.
- Talal planned to check the stone bridge torch placement; no result is recorded.
- The pure yellow torch light (255, 241, 0 at 100,000) is unchanged; the suggested warmer, weaker light was not applied.
- Collapsing stone bridge pieces fall without the fog fade, which the atmosphere thread says needs a 2-line C++ change.
- At angled bridges a corner of the stone landing can poke about 5 cm past the bevelled tile rim; trimming the width to 2.4 m would clear it.
- `PCG_Bridge` was tested only between 3-ring platforms at HexRadius 300; its tower posts may poke out under small upper-chain platforms with thin edges.
- The planner leaves more dead ends than the old logic (89 vs 35), no in-engine playtest result of the rewrite was reported in its thread, and Talal never said whether to build a few ramps between the chains.
- The 2026-10-20 profile's suggestion to turn off collision on the wooden bridge cubes was not made in that thread, and no later thread records it.
- Talal's unconnected Add node is still in `PCG_SplineISMs`, and the backup `PCG_SplineISMs_BeforeTangentOffset` is kept.
- The `SelectLeadPawn` header comment is out of date (see Gotchas).
- Under packet loss a client can get a touched bridge's end tile (cut by the Burrower flying on) before the whole-collapse multicast; it then runs that bridge's collapse from the end instead of the touch point. Cosmetic for a second or two, since the server's destroy still removes the bridge everywhere and the planner side is the same; not fixed.
- A collapsed bridge's end tile stays in `RetainedPathStarts` with that bridge's side. If a later batch builds a new bridge on the same tile toward another neighbour, the walkway there keeps leading out toward the old bridge. `cpp_notes.md` suggests dropping a retained start when a live bridge registers on the same tile with another side.
- The piece cache assumes static bridges and attached parts; a moving attachment would need its own re-cache trigger.

## Related

- [[Redo3 Hex Platform PCG]]: the segment graph that spawns the platforms this page bridges, the chain tags and `World_Bridges`.
- [[Redo3 Hex Path and Ranking]]: the collapse gate after `NotifyBridgesReady`, culling, the lead pawn and the HexRadius knob.
- [[Redo3 Path Paving]]: the walkways and paving that start at the bridge end tiles.
- [[Redo3 Hex Tile Props]]: the props laid out around the bridge paths.
- [[Redo3 Hex Pillars and Breaking]]: how the end tiles break, which starts a bridge collapse.
- [[Redo3 Hex Look and Atmosphere]]: the fog fade and ink on the stone bridges, and the clouds under them.
- [[Redo3 Hex Minimap]]: draws every bridge deck.
- [[Redo3 Burrower]]: the enemy whose touch collapses a bridge whole, and whose rotor cuts the end tiles that start the end collapse.
- [[Redo3 Matches and Lobby]]: the team-match rule for the lead pawn.
- [[Redo3 Engine Tools and Assets]]: the profiling and Vulkan findings.
- [[MechSentinel Movement and Avoidance]]: what the swarm steers around.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]].
- Talal's notes: [[HexPlatform]] (how a platform builds its grid and activates its tiles on the server), [[05-10-2026]] (Talal's to-do "fix bridge building logic, keep optimized", crossed off), [[12-10-2026]] ("bridges pcg", crossed off), [[StoneBridge]] (three pasted bridge reference images, 2026-10-13).

[[Redo3 Hex Platform PCG]] ← → [[Redo3 Path Paving]]
