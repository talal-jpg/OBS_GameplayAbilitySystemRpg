↑ [[Redo3 Changes Index]]

# Matches and Lobby

AuraRedo3 · redo3 · 1853bc6..059571e · 2026-11-25 to 2026-11-29

Airship round 2, part B (PR #20) adds team matches played on airships. Each team gets one ship on its own lane just outside the hex platform field; with nobody at the helm it cruises along the lane and keeps pace with its team. Teams follow the player count (1 player is practice, 2 is 1v1, 3 is 2v1 with a bonus life for the smaller team, 4 is 2v2), and a team with no ship lives left loses. The host sets the team mode, ship lives (3 by default, 1 to 9), swarm difficulty (Easy to Nightmare, for sentinel waves and Burrowers), a 15 min time limit with a tie-break, friendly fire (off), the grapple's ship hook and lane assist. Ship damage in a match is fixed (gun 5, machine-gun round 4), because Talal's local gun damage of 1000 sank a hull with one turret bullet. Host Game now opens an in-level lobby in StartupMap: players pick teams and press READY, the host edits the rules and presses START, and after a 5 s countdown everyone stands aboard their team's ship in the same level. After the match a seamless travel brings everyone back to the lobby with teams and rules kept. Play Solo skips the lobby.

Talal's ask (SPEC_B, verbatim): "ship moves at a certain speed on the line besides platforms on either side for both teams, until driven and taken out of its lane and after if parked in lane again and unmounted from drive starts moving auto in lane again / game rules include number of lives for ships, 1v1 or 2 v2 ( will also depend on the number of players.rules might include difficulty of swarms". Asked about the swarm, Talal added "no swarms only attack ship when driving". Asked how the lobby should work, Talal chose "1. Lobby level", then "have the same startup level as lobby level for now".

State now: PR #20 was merged into redo3 on 2026-11-28 20:09 as `88ce97f`. In the final listen PIE run (as_80) 22 checks passed and the 2 failures were harness problems. Steam on two packaged machines, 2v1 and real 2v2 matches, the time limit and the ship hook in play are built but not tested. Three later commits belong here too: PR #21 lets the hex path spawner skip segments between sentinel waves, PR #23 makes Burrowers keep ship-borne players as targets in a match and circle their ship, and `059571e` (not merged) updates the match harness for PR #23.

## Mind map

```mermaid
mindmap
  root((Matches and Lobby))
    Asks
      Ships cruise their lane until driven
      Lives, 1v1 or 2v2 by player count
      Swarm difficulty as a rule
      Swarms attack only driven ships
      A lobby level, StartupMap for now
    The match
      Flow
        InitGame turns it on
        StartPlay sets the stage
        Countdown, then BeginRound
        EndMatch, 20 s end screen
        Restart or back to the lobby
      State
        One OnRep_Match
        FMyTeamState per team
        Team kept through travel
      Teams and rules
        Kept, remembered, balanced
        Practice, 1v1, 2v1, 2v2
        Bonus life for the small team
        Lives 1 to 9, 15 min limit
      End
        Lives without bonus first
        Then hull, then progress
    Ships and lanes
      Team ships
        Spawn at the lane
        New ship 10 s after a loss
        Spawn protection 15 s
        Pilot logout keeps the ship
        Forfeit and fall death
      Lanes
        450 m apart
        Cruise 6, catch up 28 m/s
        Assist, LANE AUTO
        Look ahead and bypass
        Recall after 20 s
      Ship hook, 120 m reel
    Rules in combat
      UMyTeamLibrary asks
      Friendly fire off
      No use of the enemy ship
      Gun 5, turret round 4
      Bullets only on driven ships
    Swarm
      Easy to Nightmare
      Count by player number
      Wave spawner scale
      Burrower override
      Stopped in the lobby
      PR 23, Burrowers circle ships
      PR 21, waves skip segments
    Lobby and travel
      Lobby
        Floor in StartupMap
        Path platform fallback
        Gates ranking, swarm, ships, damage
        Q-L1 to Q-L4 defaults
        READY, teams, host moves
        Hard and soft start blocks
      Travel
        Relative travel keeps the port
        Seamless arrival
        PIE travels hard
        Client bubble guard
    UI and sessions
      Match HUD bar, markers, tags
      WBP_Lobby3 above the HUD
      SHIP LIVES row
      START MATCH, BACK TO LOBBY
      IN MATCH or IN LOBBY advert
      600 m net cull distance
    Tests
      as_70 to as_80
      as_80 PASS 22, two harness FAILs
      Lanes T2.1 to T2.10 PASS
      Solo as_79 17 PASS
    Classes
      AMyGameMode, two halves
      AMyGameState, AMyPlayerState
      UMyMatchSettings and types
      Lane subsystem and component
      UMyTeamLibrary
      Lobby and match widgets
    Threads
      Set up Blender MCP and model airship
      Model, rig and export the burrower creature
      sentinel swarm waves
      Open airship PR B for review
    How it changed
      SPEC_B
      WIP 1853bc6
      Lobby 53d7a06
      Editor stage 4ff6078
      PR 20, 88ce97f
      PR 21, PR 23, 059571e
    Gotchas
      No AMyGameModeLobby
      Lanes need the match at begin play
      Both PIE worlds named StartupMap
      Spawn protection blocks everything
    Open items
      One short LM1.13 run
      Packaged Steam test
      2v1, 2v2, ship hook not played
      PCG ensure on the client
      Lane ships cannot reach each other
```

## How it works

```mermaid
flowchart TD
    Init["InitGame: match on? lobby round?"] -->|lobby round| Lobby["Phase Lobby: BeginLobby"]
    Init -->|practice start| Count["Phase Countdown: StartCountdown"]
    Init -->|versus| Wait["Phase WaitingToStart: pawns held"]
    Wait -->|enough players or host Start| Count
    Lobby -->|host START with no hard block| Count
    Count -->|host CANCEL| Lobby
    Count -->|OnCountdownEnd| Play["Phase InProgress: BeginRound"]
    Play -->|eliminated, forfeit, time limit or host| Over["Phase Ended: EndMatch"]
    Over -->|EndScreenSeconds 20| Decide{"WillReturnToLobby?"}
    Decide -->|yes| Back["TravelToRound true: back to the lobby"]
    Decide -->|no| Again["TravelToRound false: restart"]
    Back --> Init
    Again --> Init
```

1. **The match turns on in `AMyGameMode::InitGame`.**
   - It is on when the map is in `UMyMatchSettings::MatchMaps` (default `{StartupMap}`).
   - The CVar `Aura.Match.Enable` (default -1, which means "by map") overrides that, and the URL option `Match=0|1` overrides both.
   - A URL with `Round=N` is a restart or a lobby return, so `UMyMatchMemorySubsystem` keeps the last teams. Without it the memory is reset.
   - Then `DecideLobby` runs: the CVar `Aura.Lobby.Enable`, then the URL option `Lobby=0|1`.
   - Then `ParseMatchOptions` reads the rules. For a lobby round, `ResolveLobbySpawn` picks where the lobby stands.
2. **`StartPlay` sets the stage.** Before `Super::StartPlay` it copies the rules, round and expected players into `AMyGameState` and calls `ApplySwarmDifficulty`. The order matters: the path spawner builds its first segments in its own BeginPlay, and the wave spawners queue wave 1 from them. After Super:
   - It collects the ships placed in the map.
   - It starts `MatchTick` (every 0.5 s) and `HealthTick` (every 0.25 s).
   - It then goes one of three ways:
     - a lobby round calls `BeginLobby`;
     - a practice start calls `StartCountdown(false)`;
     - otherwise the phase is `WaitingToStart`, every pawn is taken back, and `EvaluateTeams` waits for players.
3. **`StartCountdown`** prepares the round:
   - sets the active teams;
   - swaps the lane sides on odd versus rounds (`bAlternateSides`);
   - gives the handicap (`UpdateHandicap`) and resets lives (`ResetTeamsForRound`);
   - claims or spawns one ship per team (`ClaimOrSpawnShips`);
   - starts the countdown: `MatchStartDelay` 5 s, or `LobbyCountdownSeconds` 5 s from the lobby.
4. **`OnCountdownEnd` then `BeginRound`.**
   - It sets the match end time (versus only), the phase `InProgress` and the `Started` event.
   - From the lobby, it also takes back the lobby pawns, clears ready flags and team requests, leaves the lobby (`SetInLobby(false)`) and restarts the swarm spawners it had stopped (`ResumeSwarm`).
   - It calls `StartSessionIfHost`, and `SpawnWaitingPlayers` puts every player on their team ship's deck (`bStartAboard`).
5. **During the round**, the game mode handles:
   - ship deaths (`OnTeamShipDied`), which cost lives and set the respawn time;
   - the under-attack alert (`OnTeamShipHealthChanged`);
   - forfeits (`UpdateForfeits`) and fall deaths (`UpdateFallDeaths`).
   
   Each ship's `UAirshipLaneComponent` flies it along its lane when nobody drives it.
6. **`EndMatch`** runs when a team is eliminated, forfeits, the time limit ends or the host ends it.
   - It sets the phase `Ended` with `EndScreenSeconds` (20 s), stops the swarm and ends the online session.
   - After `EndScreenSeconds` a timer calls `OnEndScreenDone`. That calls `ReturnToLobby` when `WillReturnToLobby()` (a lobby round, or the host has a session), else `RestartMatch`.
   - Both call `TravelToRound`, which remembers the teams and server-travels to the same map.

### Match start from the lobby

```mermaid
sequenceDiagram
    participant P as Host lobby panel
    participant PC as AMyPlayerController2
    participant GM as AMyGameMode on the server
    participant GS as AMyGameState
    participant C as Client
    P->>P: first click with a soft block arms a 3 s confirm
    P->>PC: START, second click sends bForce
    PC->>GM: ServerLobbyStart
    GM->>GM: StartFromLobby, GetLobbyStartBlocks
    alt hard block or bots present
        GM-->>PC: ClientLobbyMessage with the reason
    else soft block without bForce
        GM-->>PC: click again to start anyway
    else allowed
        GM->>GM: StartCountdown forced, LobbyCountdownSeconds 5
        GM->>GM: ClaimOrSpawnShips and ProtectShip
        GM->>GS: phase Countdown, start block Counting
        GS-->>C: OnRep_Match, HUD shows MATCH STARTS IN n
    end
    GM->>GM: OnCountdownEnd then BeginRound
    GS-->>C: MulticastMatchEvent Started
    GM->>GM: TakeBackLobbyPawns, SetInLobby false, ResumeSwarm
    GM->>GM: StartSessionIfHost, AdvertiseIfHosting in match
    GM->>C: SpawnWaitingPlayers aboard the team ship
```

During the 5 s lobby countdown `bInLobby` stays true, so the lobby zone, damage off, the ship locks and the ranking gate all hold until `BeginRound`.

## Class structure

PR B adds the `Match` folder and spreads the rest over classes that already existed, so most nodes below show only the members PR B, PR #21 and PR #23 added or use. `AMyGameMode` appears four times, once per job. Access is as in the headers: + public, # protected, - private.

### The match: game mode, state, rules and memory

```mermaid
classDiagram
  direction TB
  class AGameModeBase {
    <<engine>>
  }
  class AGameStateBase {
    <<engine>>
  }
  class APlayerState {
    <<engine>>
  }
  class UGameInstanceSubsystem {
    <<engine>>
  }
  class AMyGameMode {
    Match half, in MyGameMode.cpp
    -bool bMatchOn
    -FMyMatchRules MatchRules
    -int32 ExpectedPlayers
    -int32 RoundIndex
    +InitGame(MapName, Options, ErrorMessage)
    +StartPlay()
    +ApplyRules(NewRules)
    +SpawnTeamShip(TeamId, U) AAirshipPawn
    +EndMatch(Result, WinningTeam, Reason)
    +RestartMatch()
    -AssignTeam(PlayerState, UniqueId, PreferredTeam)
    -StartCountdown(bForced, DelayOverride, bFromLobby)
    -BeginRound()
    -MatchTick()
    -ClaimOrSpawnShips(bTwoTeams, bRemoveUntaggedPlaced)
    -ProtectShip(Ship)
    -OnTeamShipDied(DeadActor)
    -ResolveTimeLimit()
    -TravelToRound(bLobby)
  }
  class AMyGameState {
    Match members only
    #EMyMatchPhase MatchPhase
    #FMyMatchRules MatchRules
    #FMyTeamState Teams, one per team
    #EMyMatchResult MatchResult
    #uint8 WinningTeam
    #double MatchEndServerTime
    #bool bInLobby
    #EMyLobbyStartBlock LobbyStartBlock
    The other lobby fields, all RepUsing OnRep_Match
    +MulticastMatchEvent(Event, TeamId, Value)
    +ApplyLobbyActorState()
    #OnRep_Match()
  }
  class AMyPlayerState {
    Match and lobby members only
    -uint8 TeamId
    -bool bLobbyReady
    -uint8 RequestedTeam
    -bool bIsHost
    -bool bArriving
    +SetTeamId(NewTeam)
    +SetCurrentPlatform(Platform)
    #CopyProperties(PlayerState)
  }
  class UMyMatchMemorySubsystem {
    -TMap Teams
    -int32 RoundIndex
    +RememberTeams(GameState)
    +FindTeam(Id, OutTeam) bool
    +NextRound()
    +Reset()
  }
  class FMyMatchRules {
    <<USTRUCT>>
    +EMyTeamMode TeamMode
    +int32 ShipLives
    +int32 SwarmDifficulty
    +int32 TimeLimitMinutes
    +bool bFriendlyFire
    +bool bGrappleShips
    +bool bLaneAssist
  }
  class FMyTeamState {
    <<USTRUCT>>
    +uint8 TeamId
    +int32 LivesLeft
    +int32 BonusLives
    +int32 ShipsLost
    +int8 LaneSide
    +TObjectPtr~AAirshipPawn~ Ship
    +double ShipRespawnServerTime
    +bool bEliminated
    And bActive, NumPlayers, ShipHealthPct, two times
  }
  class EMyMatchPhase {
    <<enumeration>>
    None
    WaitingToStart
    Countdown
    InProgress
    Ended
    Lobby
  }
  AGameModeBase <|-- AMyGameMode
  AGameStateBase <|-- AMyGameState
  APlayerState <|-- AMyPlayerState
  UGameInstanceSubsystem <|-- UMyMatchMemorySubsystem
  AMyGameMode ..> AMyGameState : writes the match
  AMyPlayerState <.. AMyGameMode : AssignTeam
  UMyMatchMemorySubsystem <.. AMyGameMode : teams across rounds
  AMyGameState *-- FMyMatchRules
  AMyGameState *-- FMyTeamState
  AMyGameState ..> EMyMatchPhase
```

### Settings, lanes and the team ship

```mermaid
classDiagram
  direction TB
  class UDeveloperSettings {
    <<engine>>
  }
  class UTickableWorldSubsystem {
    <<engine>>
  }
  class UActorComponent {
    <<engine>>
  }
  class UMyMatchSettings {
    Project Settings, Game, Match
    +TArray MatchMaps
    +FMyMatchRules DefaultRules
    +float MatchStartDelay
    +float ShipRespawnDelay
    +float ShipSpawnProtection
    +float ShipDamageGunHit
    +float ShipDamageTurretRound
    +float MatchNetCullDistance
    +bool bSeamlessTravel
    +TArray SwarmDifficulties
    +float LaneSpeed
    +float ShipRecallDelay
    About 90 more lane, lobby and match values
    +Get() UMyMatchSettings
  }
  class FMySwarmDifficultyPreset {
    <<USTRUCT>>
    +FName Name
    +float Count
    +float Health
    +float Damage
    +float MaxAlive
    +int32 MaxAttackersPerPlayer
    +float BurrowerSpawnIntervalScale
    +int32 BurrowerMaxAlivePerPlayer
    +int32 BurrowerLevel
    And Armor, AttackSpeed, MoveSpeed, SelfBuffChance
  }
  class UMyLaneSubsystem {
    Server only, built at world begin play
    +OnWorldBeginPlay(InWorld)
    +GetSideForTeam(TeamId) int8
    +ProjectU(World) float
    +GetLanePoint(Side, U, OutLocation, OutTangent) bool
    +GetTeamFrontU(TeamId, OutU) bool
    +GetSpawnTransform(TeamId, U, Out) bool
    +DoesSegmentCrossField(A, B, Margin) bool
    +CheckHullClearance(OutMinGapCm, OutAtU) bool
    +RebuildLanes()
    -HandleSegmentSpawned(PathSpawner, Segment)
  }
  class UAirshipLaneComponent {
    #EMyLaneState LaneState
    #FMyLaneHint LaneHint
    #double RecallServerTime
    +UpdateLane(DeltaSeconds)
    +NotifyPilotChanged(bHasPilot)
    +NotifyHullContact(Other, Hit)
    +StartRecall() bool
    -UpdateFollow(Lanes, Flight, Dt, Now, Phase)
    -UpdateReturning(Lanes, Flight, Dt, Now)
    -UpdateParked(Now, Phase, bDebugInput)
    -RunLookAhead(...) bool
    -ReplaceShip(Reason)
  }
  class AAirshipPawn {
    Team members only
    #TObjectPtr~UAirshipLaneComponent~ Lane
    #uint8 TeamId
    #double ProtectionEndServerTime
    +SetTeamId(NewTeam)
    +SetSpawnProtected(Seconds)
    +CanBoard(Candidate) bool
    +CanMount(Candidate, Station) bool
  }
  class UAirshipFlightComponent {
    Lane members only
    +SetLaneTarget(Target, bAssist)
    +SetDriftMaxDistanceOverride(Distance)
  }
  class FMyLaneHint {
    <<USTRUCT>>
    +int16 LateralDm
    +int16 VerticalDm
    +int32 ProgressDm
    +int16 LaneYawDeg10
    +uint8 Clamp
  }
  class EMyLaneState {
    <<enumeration>>
    NoLane
    Cruising
    Waiting
    Assist
    PilotedInLane
    OutOfLane
    Parked
    Returning
  }
  UDeveloperSettings <|-- UMyMatchSettings
  UTickableWorldSubsystem <|-- UMyLaneSubsystem
  UActorComponent <|-- UAirshipLaneComponent
  UMyMatchSettings *-- FMySwarmDifficultyPreset : SwarmDifficulties
  AAirshipPawn *-- UAirshipLaneComponent : Lane
  UAirshipLaneComponent ..> UMyLaneSubsystem : lane points
  UAirshipLaneComponent ..> UAirshipFlightComponent : SetLaneTarget
  UAirshipLaneComponent *-- FMyLaneHint
  UAirshipLaneComponent ..> EMyLaneState
```

### Team rules and the ship hook

```mermaid
classDiagram
  direction TB
  class UBlueprintFunctionLibrary {
    <<engine>>
  }
  class UMyTeamLibrary {
    All functions are static
    +IsMatchActive(WorldContext) bool
    +GetTeamId(Actor) uint8
    +AreTeammates(A, B) bool
    +IsFriendlyFireBlocked(Instigator, Target) bool
    +GetFiringTeamId(Ship, Shooter) uint8
    +IsTeamFireBlocked(SourceTeam, Target) bool
    +CanUseShip(User, Ship) bool
    +IsTeamShipTarget(Target) bool
    +GetTimeLimitLives(Team) int32
    +IsInLobby(WorldContext) bool
    +AreShipsLocked(WorldContext) bool
    +IsDamageOff(WorldContext) bool
    And the colour, name and lobby text helpers
  }
  class UMyAttributeSet {
    Match gate only
    +PostGameplayEffectExecute(Data)
    No damage while spawn protected
    No damage while IsDamageOff
  }
  class UGA_GrappleSwing2 {
    Ship hook members only
    +float MaxShipHookDistance
    +bool bShipHookOwnTeamOnly
    +float ShipReelSpeed
    And the arrive distance, max time, max ship speed
  }
  class FRootMotionSource_GrappleReel2 {
    <<USTRUCT>>
    +uint8 bShipReel
    +float ReelSpeed
    +float MaxReelTime
    -IsOnShip(Character, MoveComponent, X, HalfHeight) bool
  }
  class DamageAndUsePaths {
    The callers
    GA_GunShoot and MySplashDamageLibrary
    MyProjectile, the fireballs
    AAirshipCannonball and AAirshipTurret
    AAirshipPawn CanBoard and CanMount
    UAirshipPilotComponent
  }
  UBlueprintFunctionLibrary <|-- UMyTeamLibrary
  DamageAndUsePaths ..> UMyTeamLibrary : asks
  UMyAttributeSet ..> UMyTeamLibrary : IsDamageOff
  UGA_GrappleSwing2 ..> UMyTeamLibrary : own team only
  UGA_GrappleSwing2 ..> FRootMotionSource_GrappleReel2 : reel mode
```

### Swarm difficulty and the race hooks

```mermaid
classDiagram
  direction TB
  class AMyGameMode {
    Swarm members only
    -TObjectPtr~UMechSentinelSwarmRules~ SwarmRulesCopy
    -int32 SwarmPlayerCount
    -ApplySwarmDifficulty()
    -StopSwarm()
    -ResumeSwarm()
  }
  class AMechSentinelWaveSpawner {
    Match members only
    +StartWaves(bRestartFromFirstWave)
    +StopWaves()
    +IsStopped() bool
    +SetDifficultyScale(Scale)
  }
  class FMechSentinelDifficultyScale {
    <<USTRUCT>>
    Count, Health, Armor, Damage
    AttackSpeed, MoveSpeed, SelfBuffChance, MaxAlive
  }
  class UMechSentinelSwarmSubsystem {
    Match members only
    #TObjectPtr~UMechSentinelSwarmRules~ RulesOverride
    +SetRulesOverride(NewRules)
  }
  class UBurrowerSpawnSubsystem {
    Match members only
    +SetDifficultyOverride(IntervalScale, MaxAlive, Level)
    +SetSpawningPaused(bPaused)
  }
  class UBurrowerSettings {
    PR 23 member only
    +bool bTargetShipBorneDuringMatch
  }
  class AMyHexPathSpawner {
    Match and PR 21 members only
    +OnSegmentSpawned
    +GetSentinelWaveNumberForSegment(SegmentIndex) int32
    #int32 FirstSegmentWithSentinelWave
    #int32 SegmentsBetweenSentinelWaves
    -CheckPlayers()
  }
  AMyGameMode ..> AMechSentinelWaveSpawner : SetDifficultyScale, StopWaves
  AMyGameMode ..> UMechSentinelSwarmSubsystem : SetRulesOverride
  AMyGameMode ..> UBurrowerSpawnSubsystem : SetDifficultyOverride
  AMechSentinelWaveSpawner ..> FMechSentinelDifficultyScale
  AMechSentinelWaveSpawner ..> AMyHexPathSpawner : OnSegmentSpawned
  UBurrowerSpawnSubsystem ..> UBurrowerSettings
```

### The lobby

```mermaid
classDiagram
  direction TB
  class AMyGameMode {
    Lobby half, in MyGameModeLobby.cpp
    +StartFromLobby(bForce, OutWhy) bool
    +CancelLobbyStart(Reason, Cause) bool
    +RequestLobbyTeam(Player, Target, OutWhy) bool
    +MoveLobbyPlayer(Player, Target, OutWhy) bool
    +SetLobbyReady(Player, bReady, OutWhy) bool
    +ApplyLobbyRules(NewRules, MaxPlayers, OutWhy) bool
    +WillReturnToLobby() bool
    +ReturnToLobby()
    +ResolveLobbySpawn(Request)
    #InitSeamlessTravelPlayer(NewController)
    #PostSeamlessTravel()
    -BeginLobby()
    -LobbyTick()
    -UpdateLobbyZone()
    -GetLobbyStartBlocks(OutNotReady, Leaving) uint32
    -OnPlayerArrived(PC, bSeamless)
  }
  class AMyPlayerController2 {
    Lobby members only
    +ServerLobbySetReady(bReady)
    +ServerLobbyRequestTeam(TeamId)
    +ServerLobbySetRules(Rules, MaxPlayers)
    +ServerLobbyStart(bForce)
    +ServerLobbyCancelStart()
    +ServerLobbyMovePlayer(TargetPlayer, TeamId)
    +ClientLobbyMessage(Text)
    +TogglePauseMenu()
    +GetLobbyPanel() IMyLobbyPanel
    +PawnLeavingGame()
  }
  class IMyLobbyPanel {
    <<interface>>
    +OpenPanel()
    +ClosePanel()
    +IsPanelOpen() bool
  }
  class UMyUserWidget {
    The project's widget base, on UUserWidget
  }
  class UMyLobbyWidget {
    Implements IMyLobbyPanel
    #UButton StartButton
    #UButton ReadyButton
    #UComboBoxString TeamModeComboBox
    #UPanelWidget BlueList and OrangeList
    #TSubclassOf~UMyLobbyPlayerRow~ PlayerRowClass
    #float StartConfirmSeconds
    #float RulesSendDelay
    +RequestMovePlayer(Player)
    +SetButtonShown(Button, bShown)
    -StartButtonClicked()
    -ReadyButtonClicked()
  }
  class UMyLobbyPlayerRow {
    #UTextBlock PlayerNameText
    #UTextBlock StatusText
    #UButton MoveButton
    +Setup(InOwner, InPlayer, bInIsLocal, bInHostView)
    +Refresh()
  }
  class WBP_Lobby3 {
    <<Widget Blueprint>>
    Built by as_77 in the Menu3 look
  }
  class WBP_LobbyPlayerRow3 {
    <<Widget Blueprint>>
  }
  UMyUserWidget <|-- UMyLobbyWidget
  UMyUserWidget <|-- UMyLobbyPlayerRow
  UMyLobbyWidget <|-- WBP_Lobby3
  UMyLobbyPlayerRow <|-- WBP_LobbyPlayerRow3
  UMyLobbyWidget *-- UMyLobbyPlayerRow : Rows
  UMyLobbyWidget ..> AMyPlayerController2 : clicks become RPCs
  AMyPlayerController2 ..> AMyGameMode : Server RPCs
  AMyPlayerController2 ..> IMyLobbyPanel : Esc opens the panel
```

### HUD, menus and sessions

```mermaid
classDiagram
  direction TB
  class AHUD {
    <<engine>>
  }
  class UUserWidget {
    <<engine>>
  }
  class UMyUserWidget {
    The project's widget base, on UUserWidget
  }
  class AMyHUD {
    Match members only
    -TSubclassOf~UMyMatchHUDWidget~ MatchWidgetClass
    -TSubclassOf~UMyLobbyWidget~ LobbyWidgetClass
    +GetLobbyWidget() UMyLobbyWidget
    -AddMatchWidget()
    -AddLobbyWidget()
  }
  class BP_MyHUD {
    <<Blueprint>>
    LobbyWidgetClass is WBP_Lobby3_C
  }
  class UMyMatchHUDWidget {
    +FVector2D BarSize
    +float MarkerHeight
    +float EnemyMarkerRange
    +float ShipHookDistance
    +float NameTagHeight
    +float ToastSeconds
    #NativeTick(MyGeometry, InDeltaTime)
    #NativePaint(...) int32
  }
  class UMainMenu3 {
    Match members only
    #TArray RuleSets
    #TArray ShipLivesChoices
    -UComboBoxString ShipLivesComboBox
    -UComboBoxString HostDifficultyComboBox
    #OnCreateSession(bWasSuccessful)
    -BuildMatchOptions(bPlaySolo) FString
  }
  class UPauseMenu3 {
    Match members only
    #FText StartMatchLabel
    #FText RestartMatchLabel
    #FText BackToLobbyLabel
    -StartMatchButtonClicked()
    -RestartMatchButtonClicked()
    -RefreshMatchButtons()
  }
  class WBP_MainMenu3 {
    <<Widget Blueprint>>
    Row_ShipLives added by as_72
  }
  class UMultiplayerSessionsSubsystem {
    Match members only
    +StartSession()
    +EndSession()
    +AdvertiseMatch(TeamMode, Difficulty, MaxPlayers, bInMatch)
    +KickPlayer(Player, Reason, bBan) bool
  }
  class AMyGameMode {
    Session members only
    +RequestStartMatch()
    -StartSessionIfHost()
    -EndSessionIfHost()
    -AdvertiseIfHosting(bInMatch)
  }
  AHUD <|-- AMyHUD
  AMyHUD <|-- BP_MyHUD
  UUserWidget <|-- UMyMatchHUDWidget
  UMyUserWidget <|-- UMainMenu3
  UMyUserWidget <|-- UPauseMenu3
  UMainMenu3 <|-- WBP_MainMenu3
  AMyHUD ..> UMyMatchHUDWidget : player layer, ZOrder 2
  UMainMenu3 ..> UMultiplayerSessionsSubsystem : CreateSessionWithSettings
  UPauseMenu3 ..> AMyGameMode : START MATCH, RESTART MATCH
  AMyGameMode ..> UMultiplayerSessionsSubsystem : start, end, advertise
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `AMyGameMode` | `AGameModeBase` | `MyGameMode.h`, `MyGameMode.cpp`, `MyGameModeLobby.cpp` | The whole match and its lobby: rules, teams, ships and lives, swarm difficulty, the end and the travel. There is no `AMyGameModeLobby`. |
| `AMyGameState` | `AGameStateBase` | `MyGameState.h` | The replicated match and lobby state behind one `OnRep_Match`, the match events and the `LobbyOnly` actors. |
| `AMyPlayerState` | `APlayerState` | `MyPlayerState.h` | The team, the lobby flags and the ranking gate in the lobby ([[#Phases, game state and player state]]). |
| `UMyMatchMemorySubsystem` | `UGameInstanceSubsystem` | `Match/MyMatchMemorySubsystem.h` | Teams by net id and the round index across travels. |
| `UMyMatchSettings` | `UDeveloperSettings` | `Match/MyMatchSettings.h` | Every match, lane, lobby and swarm default, in Project Settings > Game > Match. |
| `FMyMatchRules`, `FMyTeamState`, `FMySwarmDifficultyPreset`, `FMyLaneHint` and the enums | `USTRUCT`, `UENUM` | `Match/MyMatchTypes.h` | The shared types; `EMyLobbyGround` is in `MyGameMode.h`. |
| `UMyLaneSubsystem` | `UTickableWorldSubsystem` | `Match/MyLaneSubsystem.h` | The two lanes beside the path, built from the path spline on the server ([[#Lanes and the recall]]). |
| `UAirshipLaneComponent` | `UActorComponent` | `Airship/AirshipLaneComponent.h` | Each ship's lane state machine: cruise, assist, park and recall. |
| `AAirshipPawn` | `APawn` | `Airship/AirshipPawn.h` | The team id, the `Lane` component, spawn protection and the team checks in `CanBoard` and `CanMount` ([[Redo3 Airship Flight and Controls]]). |
| `UMyTeamLibrary` | `UBlueprintFunctionLibrary` | `Match/MyTeamLibrary.h` | The one place every damage, use and lobby gate asks. |
| `UMyAttributeSet` | `UAttributeSet` | `AbilitySystem/MyAttributeSet.h` | Drops incoming damage while spawn protected or while `IsDamageOff` ([[Redo3 Ability System Setup]]). |
| `UGA_GrappleSwing2`, `FRootMotionSource_GrappleReel2` | `UMyGameplayAbility`, `FRootMotionSource` | `AbilitySystem/Abilities/GA_GrappleSwing2.h` | The ship hook's reel mode ([[Redo3 Grapple Swing]]). |
| `AMechSentinelWaveSpawner`, `UMechSentinelSwarmSubsystem` | `AActor`, `UWorldSubsystem` | `MechSwarm/Spawning/`, `MechSwarm/Core/` | The difficulty scale per wave spawner, the stop for the lobby and the rules override. |
| `UBurrowerSpawnSubsystem`, `UBurrowerSettings` | `UWorldSubsystem`, `UDeveloperSettings` | `Burrower/` | The Burrower difficulty override, the pause for the lobby and PR #23's `bTargetShipBorneDuringMatch`. |
| `AMyHexPathSpawner`, `UMyHexBridgeSubsystem` | `AActor`, `UWorldSubsystem` | `Actors/` | PR #21's wave gaps; `CheckPlayers` and `SelectLeadPawn` skip ship-borne pawns in a match. |
| `AMyPlayerController2` | `APlayerController` | `PlayerInput/MyPlayerController2.h` | The lobby RPCs, Esc to the panel, and `PawnLeavingGame` handing a team ship back. |
| `UMyLobbyWidget`, `UMyLobbyPlayerRow`, `IMyLobbyPanel` | `UMyUserWidget`, `UInterface` | `Match/MyLobbyWidget.h`, `MyLobbyPlayerRow.h`, `MyLobbyPanel.h` | The lobby panel and its rows, parents of `WBP_Lobby3` and `WBP_LobbyPlayerRow3`. |
| `UMyMatchHUDWidget` | `UUserWidget` | `Match/MyMatchHUDWidget.h` | The match bar, ship markers, name tags, toasts and end screen, painted in code. |
| `AMyHUD`, `BP_MyHUD` | `AHUD` | `UI/MyHUD.h`, `Content/Level/UI/BP_MyHUD` | Adds the match HUD in the player layer and the lobby panel in the viewport layer. |
| `UMainMenu3`, `UPauseMenu3`, `UMultiplayerSessionsSubsystem` | `UMyUserWidget`, `UGameInstanceSubsystem` | `EOS/` | The SHIP LIVES row and match options, the host's match rows, and the session start, end and IN MATCH or IN LOBBY advert ([[Redo3 Menus and Settings]]). |
| `AMechSentinelClientBubbleInfo` | `AMassClientBubbleInfoBase` | `MechSwarm/Replication/MechSentinelClientBubble.h` | Its `Tick` skips a stale world after a seamless return. |

`DamageAndUsePaths` in the team rules diagram is not a class: it stands for the callers listed in [[#Friendly fire, ship use and fixed ship damage]]. The `TMap` and `TArray` members hold the types the page describes; statics are not marked. The Blueprint and widget links come from the editor scripts `as_72`, `as_77` and `as_78`.

## Turning a match on and the URL options

`AMyGameMode` carries the whole match. The lobby half is written in `MyGameModeLobby.cpp`, but it is the same class: there is no `AMyGameModeLobby`.

| Source | Read by | What it sets |
|---|---|---|
| `UMyMatchSettings::MatchMaps` | `InitGame` | maps where the match is on (default `StartupMap`; empty means every map) |
| CVar `Aura.Match.Enable` | `InitGame` | -1 by map, 0 off, 1 on (read at map load) |
| URL `Match=0\|1` | `InitGame` | overrides both above |
| URL `Round=N` | `InitGame` | keeps the match memory; versus round index for the side swap |
| CVar `Aura.Lobby.Enable`, URL `Lobby=0\|1` | `DecideLobby` | lobby round on or off |
| URL `Teams`, `ShipLives`, `Swarm`, `TimeLimit`, `FF`, `GrappleShips`, `LaneAssist` | `ParseMatchOptions` | the rules (also on the command line as `-MatchTeams=` and so on) |
| URL `Players=N` | `ParseMatchOptions` | expected players (Play Solo sends 1) |

With the match off, every player and ship stays team 255 (`MyMatch::NoTeam`) and ships fly exactly as in PR A.

## Phases, game state and player state

`MyMatchTypes.h` holds the shared types: the `LogMatch` category, `MyMatch::NoTeam` 255, `NumTeams` 2 and `NumDifficulties` 5.

| Enum | Values |
|---|---|
| `EMyMatchPhase` | None, WaitingToStart, Countdown, InProgress, Ended, Lobby |
| `EMyTeamMode` | Auto, Practice, OneVsOne, TwoVsTwo |
| `EMyMatchResult` | None, TeamWon, Draw, PracticeOver |
| `EMyMatchEndReason` | None, Eliminated, Forfeit, TimeLimit, Host |
| `EMyLobbyStartBlock` | None, Arriving, Counting, Traveling, NeedOpponent (hard); NotReady, NeedTwoPerTeam, Uneven, OneShip (soft) |
| `EMyLobbySpawn` | Auto, PlayerStarts, PathStart |
| `EMyLaneState` | NoLane, Cruising, Waiting, Assist, PilotedInLane, OutOfLane, Parked, Returning |
| `EMyLaneClamp` | None, TeamPace, PathEnd, Blocked, NotStarted, Ended, Bypass, Reel |

**`AMyGameState`** replicates the match through one `OnRep_Match`. The fields are:
- `MatchPhase`, `MatchRules`, `Teams[2]` (`FMyTeamState`), `MatchResult`, `EndReason`, `WinningTeam`;
- `PhaseEndServerTime`, `MatchEndServerTime`, `ExpectedPlayers`, `RoundIndex`, `bLaneSidesSwapped`, `bPlayGoesOn`;
- the lobby fields `bLobbyRound`, `bInLobby`, `LobbyStartBlock`, `LobbyConfirmBlock`, `LobbyNotReady` and `bLobbyRematch`.

`MulticastMatchEvent` (NetMulticast, Reliable) carries the `EMyMatchEvent` toasts, such as Started, ShipUnderAttack, ShipReturning, LobbyRulesChanged, LobbyCancelled and LobbyReturn. `ApplyLobbyActorState` hides actors tagged `LobbyOnly` (and turns off their collision) outside the lobby, and turns off collision on `AMyEffectActor` pickups inside it.

**`FMyTeamState`** holds `TeamId`, `bActive`, `NumPlayers`, `LivesLeft`, `BonusLives`, `ShipsLost`, `LaneSide`, `ShipHealthPct`, `Ship`, `ShipRespawnServerTime`, `EmptySinceServerTime`, `LastUnderAttackServerTime` and `bEliminated`.

**`AMyPlayerState`** adds `TeamId` (`OnRep_TeamId`) and the lobby flags `bLobbyReady`, `RequestedTeam`, `bIsHost` and `bArriving` (`OnRep_Lobby`, which fires `OnLobbyChanged`).
- `CopyProperties` carries the team through a seamless travel (besides the engine's own fields), not the ready, host or arriving flags.
- `bArriving` is set by `AMyGameMode::PostSeamlessTravel` on every carried player state. The state that replaces it when the owner has loaded starts without the flag. The engine's `bActorSeamlessTraveled` could not be used because `InitializeNetworkActors` clears it before game code runs.
- `SetCurrentPlatform` returns early while `IsInLobby`, so nobody is ranked and no platform collapses in the lobby.

## Teams

`AssignTeam` picks a player's team in this order:
1. the preferred team (the team kept through a seamless travel, logged as "kept");
2. the team remembered by `UMyMatchMemorySubsystem` by unique net id ("remembered");
3. balance, with ties going to team 0.

| Players (Auto) | Plays |
|---|---|
| 1 | practice: one ship, team 0 |
| 2 | 1v1 |
| 3 | 2v1, the smaller team gets one more ship life |
| 4 | 2v2 |

- **Handicap (`UpdateHandicap`, `bSmallTeamHandicap` true).** The smaller team gets one bonus life per missing player, capped so lives plus bonus never pass 9. The reasoning in the code: the bigger team can fly and shoot at once.
- **`AutoMaxPlayersPerTeam` (0).** Caps each team in Auto. A join is refused when both teams are full. 0 means more than 4 players keep balancing.
- **`AutoCoopPlayers` (0).** With exactly this many expected players, Auto plays co-op practice on one ship instead of versus. 0 means never.
- **`DefaultExpectedPlayers` (2).** How many players versus waits for on a listen server without a `Players` option.
- **`PreLogin`** refuses a full match with "That match is full".
- **Team names and colours** (`TeamNames`, `TeamColors`): BLUE (0.25, 0.66, 0.96) and ORANGE (0.96, 0.54, 0.25). `TeamLaneSide` is +1 and -1: team 0 flies right of the start heading in round 0.
- **`UMyMatchMemorySubsystem`** is a GameInstance subsystem. It holds a `Teams` map (net id string to team) and `RoundIndex`, with `RememberTeams`, `FindTeam`, `NextRound` and `Reset`. `TravelToRound` writes it, and the next map's `InitGame` reads it when the URL has `Round`.

## Rules

`FMyMatchRules` is replicated on `AMyGameState`. Its defaults live in `UMyMatchSettings::DefaultRules`:

| Field | Default | Range |
|---|---|---|
| `TeamMode` | Auto | Auto, Practice, OneVsOne, TwoVsTwo |
| `ShipLives` | 3 | 1 to 9 |
| `SwarmDifficulty` | 1 (Normal) | 0 to 4 |
| `TimeLimitMinutes` | 15 | 0 to 60 (0 = none) |
| `bFriendlyFire` | false | |
| `bGrappleShips` | true | ship hook |
| `bLaneAssist` | true | |

`ApplyRules` changes them live:
- Lives and the time limit apply at once, and a new time limit restarts the clock from now.
- A team mode change waits for the next restart, except in phase `Lobby`. `Aura.Match.Rules` reports it as "next restart: Teams=...".
- The host form in MainMenu3 sends the rules on the URL. The lobby panel sends them through `ServerLobbySetRules`.

## Team ships and ship lives

- **Spawning (`SpawnTeamShip`).** A ship spawns at the lane's spawn point (`LaneSpawnU` 0). Without lanes it uses an actor tagged `ShipStart<id>`, else a PlayerStart. It is spawned deferred with `SetTeamId` before `FinishSpawning`.
- **Placed ships (`ClaimOrSpawnShips`).** A ship placed in the map with a `ShipTeam<id>` tag is claimed for that team. With `bDestroyUntaggedPlacedShipsInVersus` (true), untagged placed ships are destroyed when a 2-team match starts and stay free in practice.
- **Losing a ship (`OnTeamShipDied`).** It costs a life and sets `ShipRespawnServerTime` to now plus `ShipRespawnDelay` (10 s). A team with no lives left is eliminated, and `ScheduleEndCheck` runs `CheckEnd`:
  - both teams out is a Draw;
  - one team out is TeamWon;
  - a co-op practice that lost its last ship is PracticeOver.
  
  With `bSoloPracticeUnlimitedShips` (true), solo practice never runs out.
- **Removing a ship (`OnTeamShipDestroyed`).** A ship removed without dying (for example replaced by a recall) costs no life, and a recall replacement respawns at once.
- **Where the new ship comes in (`GetShipRespawnU`).** At the team's front on its lane, moved back in 50 m steps until it is at least `ShipSpawnMinEnemyDistance` (25000 cm, 250 m) from the enemy.
- **Spawn protection (`ProtectShip`).**
  - `ShipSpawnProtection` (15 s) puts the loose GAS tag `Airship.State.SpawnProtected` on the ship's ASC and its turrets' ASCs.
  - The countdown time is added for a ship spawned during a countdown, and `MatchStartDelay` for one spawned while waiting.
  - The tag goes when the team first takes the helm or mans a gun, or the time runs out.
  - `UMyAttributeSet` drops all incoming damage while the tag is present: gun, beam, splash, cannonballs, turret rounds, sentinel bullets and hull impacts. No health loss also means no crew share.
- **Pilot logout.** SPEC_B found that a pilot who logged out destroyed their team's ship, because the engine destroys the possessed pawn before `Logout`.
  - `AMyPlayerController2::PawnLeavingGame` now gives a team ship back unpiloted (it cruises or holds), and only the pilot's character goes.
  - `UMultiplayerSessionsSubsystem::KickPlayer` puts a team ship's pilot on foot first, so a kick takes their character and not the ship (review fix F1).
  - Free ships behave as in PR A.
- **Forfeit (`UpdateForfeits`).** A team empty for `TeamEmptyForfeitSeconds` (30 s) while the other plays forfeits.
- **Fall death (`UpdateFallDeaths`).** An on-foot player more than `FallDeathDepth` (8000 cm, 80 m) below the lane or path height dies, after `FallDeathMinFallTime` (1 s) of falling. Before PR B nothing killed a player who fell off the field.
- **Respawns.** Players respawn on their own side, past the lead. `bRespawnAboard` (false) would put them on the team ship's deck.

## Lanes and the recall

**`UMyLaneSubsystem`** is a `UTickableWorldSubsystem` and server only, because the path spline exists only on the server. It is built at `OnWorldBeginPlay` only if the match is on.
- **Frame.** It works in a start-heading frame: origin = the path's first point, forward = the spawner's start yaw. A point's `u` is its progress along that heading and `v` its sideways offset.
- **Lane shape.** Each lane keeps the distance H + `LaneClearance` from every path sample, where H is the segment half width times the layout scale S. At S = 2 that is 200 m + 25 m, so the two lanes are 450 m apart, out of cannon (244 m) and turret (250 m) range. The outer envelope is smoothed outward only, so a bend never brings a lane closer than `LaneClearance` to the field.
- **Extent.** The lane runs from `LaneBackReach` x S before the start to the built path's end. Cruising stops `LaneEndMargin` x S before that end.
- **Fallback and tools.** Without a path spawner, an actor tagged `MatchLaneOrigin` gives a straight virtual path (used on L_AirshipTest). The API includes `GetSideForTeam`, `ProjectU`, `GetLanePoint`, `GetCruiseEndU`, `GetTeamFrontU`, `GetSpawnTransform`, `RebuildLanes`, `DoesSegmentCrossField` and `CheckHullClearance` (`HullCheckLength` 2900, `HullCheckWidth` 2260).

**`UAirshipLaneComponent`** ("Lane" on `AAirshipPawn`) runs `UpdateLane` from the pawn's Tick before the flight model, on the server. It replicates `LaneState`, `RecallServerTime` and `LaneHint`, a `FMyLaneHint` of about 11 bytes sent at 4 Hz (`LaneHintInterval` 0.25). Clients see the lanes only through that hint.

```mermaid
flowchart LR
    Cruise["Cruising or Waiting"] -->|pilot boards with lane assist| Assist["Assist: LANE AUTO"]
    Assist -->|drive input| PIL["PilotedInLane"]
    PIL -->|no drive for LaneAssistDelay, slow, in zone| Assist
    PIL -->|left the lane zone| Out["OutOfLane"]
    Out -->|entered the lane zone| PIL
    Assist -->|pilot leaves, in zone, at most 8 m/s| Cruise
    PIL -->|pilot leaves, in zone, at most 8 m/s| Cruise
    Out -->|pilot leaves| Park["Parked: PR A drift and hold"]
    Park -->|in zone, slow for 0.5 s| Cruise
    Park -->|ShipRecallDelay 20 s in progress| Ret["Returning: recall"]
    Ret -->|back in its lane| Cruise
    Ret -->|pilot boards with lane assist, in zone| Assist
```

- **States.**
  - Cruising and Waiting are unpiloted lane following; Waiting means the target is stopped by the team pace, the path end, a blocker, or a match not started or over.
  - `NoLane` is a free ship, the match off, no lanes, or a dead ship: PR A behaviour.
  - `Parked` is unpiloted and not following: PR A drift, hold and coast.
  - Gunners never count as a pilot.
- **Cruise.**
  - Speed: `LaneSpeed` 600 cm/s (6 m/s), up to `LaneCatchUpSpeed` 2800 (28 m/s) to catch up with the team front.
  - Pace: `LanePaceGain` 0.3, `LanePaceOffset` 1500, at most `LaneMaxLead` 4000 ahead of the team.
  - Target speed ramp: `LaneAccel` 250 cm/s².
  - The target point stays at most `LaneMaxTargetLead` 1500 ahead of the ship and `LaneJoinStep` 1000 across the lane from it, so a ship joins its lane gradually.
  - Position law: a spring and damper (`LaneKp` 0.4, `LaneKd` 0.8) capped at `LaneAccelMax` 600. The held altitude follows the lane at `LaneClimbRate` 200.
  - A cruising ship never passes the built path.
- **Zone**, measured at the hull origin with hysteresis.
  - In: `LaneZoneEnterLateral` 2000 and `LaneZoneEnterVertical` 1500.
  - Out: `LaneZoneExitLateral` 4000 and `LaneZoneExitVertical` 2500.
  - "Parked in lane" means in the zone at no more than `LaneParkSpeed` 800 (8 m/s). A Parked ship must stay like that for `LaneParkSettleTime` 0.5 s.
- **Assist.** After `LaneAssistDelay` (1 s) with no drive input, at no more than `LaneAssistMaxSpeed` 1500, the lane takes the ship again. Point and Fly's steering camera sets the drive-intent bit every frame, so a pilot steering with the mouse alone is never taken over.
- **Safety.**
  - A look-ahead hull sweep stops the target at a blocker. Its length is max(`LaneLookAheadMin` 1500, speed x `LaneLookAheadTime` 3 s + stopping distance), and it runs every `LaneSweepInterval` 0.25 s.
  - A blocked ship needs `LaneBlockedClearChecks` 3 clear sweeps in a row to cruise again.
  - After `LaneBlockedTimeout` 5 s it tries going round the blocker `LaneBypassOffset` 3500 further out.
  - A team ship left outside its lane may drift at most `LaneOutDriftMaxDistance` 30000 from where it left.
- **Recall.** With `bShipRecall` on, the clock runs only while the match is in progress. After `ShipRecallDelay` (20 s) parked outside its lane, the ship flies itself back:
  - at `ShipRecallSpeed` 2500;
  - over the field when the straight path crosses it, first climbing `ShipRecallCrossHeight` 8000 above path height at `ShipRecallClimbRate` 600.
  
  `ReplaceShip` swaps in a new ship, without costing a life, if the ship:
  - is not back after `ShipRecallMaxTime` 60 s;
  - is farther than `ShipRecallMaxDistance` 100000 from its lane point;
  - or is blocked for `ShipRecallBlockedTime` 10 s.
  
  The HUD shows "SHIP RETURNS TO LANE IN n s" from `RecallServerTime`.
- **Debug.** `Aura.Lane.Debug 1` draws the lanes. `Aura.Lane.Status`, `Aura.Lane.Teleport <Team> <U m> [dZ m]`, `Aura.Lane.Rebuild` and `Aura.Lane.Check` are in `MyLaneSubsystem.cpp`.

![[redo3_r2b_lane_assist.jpg]]
*At the helm of a cruising ship: LANE AUTO at 6 m/s (`r2b_lane_assist.jpg`).*

## Friendly fire, ship use and fixed ship damage

`UMyTeamLibrary` is the one place every damage and use path asks.

| Function | Answers |
|---|---|
| `IsMatchActive`, `GetRules`, `GetTimeLimitLives` | match on, current rules, the tie-break count |
| `GetTeamId` | an actor's team (player state, pawn, ship, turret, projectile owner) |
| `AreTeammates`, `IsFriendlyFireBlocked`, `GetFiringTeamId`, `IsTeamFireBlocked` | friendly fire: no damage to teammates, their ship or its guns |
| `CanUseShip`, `IsTeamShipTarget` | nobody drives or mans the other team's ship |
| `IsInLobby`, `IsLobbyCountingDown`, `AreShipsLocked`, `IsDamageOff` | lobby gates |
| `GetTeamColor`, `GetTeamName`, `GetMatchPhaseName`, `GetTeamModeOption`, `GetTeamModeMaxPlayers`, `IsHardLobbyStartBlock`, `GetLobbyStartBlockText` | UI helpers |

- **Call sites:**
  - `GA_GunShoot`;
  - `MySplashDamageLibrary`;
  - `MyProjectile` (fireballs);
  - `AirshipCannonball`;
  - `AirshipTurret` (machine guns);
  - `AAirshipPawn` `CanBoard` and `CanMount` (with a `Locked` reason in the lobby);
  - `AirshipPilotComponent`;
  - `GA_GrappleSwing2` (`bShipHookOwnTeamOnly`);
  - `UMyAttributeSet`, which drops damage when `IsDamageOff` or when spawn protected.
- **`GetFiringTeamId`** gives a free ship's guns the team of whoever fires them (review fix).
- **Fixed ship damage in a match.** `ShipDamageGunHit` is 5 per gun hit and `ShipDamageTurretRound` 4 per machine-gun round. In the final run each gun did 5.0 to the other hull and nothing to its own (LMF_own_ship).
- **Sentinel bullets.** With `bSentinelBulletsHitUndrivenShips` false, they hit a team ship only while someone drives it, which matches "no swarms only attack ship when driving". PR A's targeting was already driven-only.
- **Under attack.** `ShipUnderAttackInterval` (5 s) spaces the ShipUnderAttack events per team.

See [[Redo3 Airship Turrets and Crew]] for the crew share and the turret and cannon damage paths these rules sit on.

## Swarm difficulty

`ApplySwarmDifficulty` runs before `Super::StartPlay`, and again when the player count changes. It reads the preset for `SwarmDifficulty`. The count factor is `min(SwarmPlayerCountBase 0.6 + SwarmPlayerCountPerPlayer 0.4 x N, SwarmPlayerCountMax 2.2)`, where N is the sum of the two teams' `NumPlayers`. Using the team counts rather than the player array was review fix F2: a leaving player was still in the array during `Logout`.

| Preset | Count | Health | Armor | Damage | Atk speed | Move speed | Self buff | Max alive | Attackers per player | Burrower interval | Burrower max per player | Burrower level |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Easy | 0.6 | 0.7 | 0.75 | 0.6 | 0.85 | 0.9 | 0.5 | 0.6 | 6 | 1.5 | 0 | 1 |
| Normal | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 (asset) | 1.0 | 0 | 1 |
| Hard | 1.3 | 1.3 | 1.15 | 1.3 | 1.1 | 1.05 | 1.25 | 1.2 | 12 | 0.8 | 0 | 2 |
| Very Hard | 1.6 | 1.6 | 1.3 | 1.6 | 1.2 | 1.1 | 1.5 | 1.4 | 14 | 0.65 | 2 | 3 |
| Nightmare | 2.0 | 2.0 | 1.5 | 2.0 | 1.3 | 1.15 | 2.0 | 1.6 | 16 | 0.5 | 2 | 4 |

- **Sentinel waves.** Every `AMechSentinelWaveSpawner` gets a `FMechSentinelDifficultyScale` through `SetDifficultyScale`: Count = preset count x factor, plus Health, Armor, Damage, AttackSpeed, MoveSpeed, SelfBuffChance and MaxAlive. `IsStopped` was added for the lobby.
- **Swarm rules.** When `MaxAttackersPerPlayer` is above 0, a copy of the swarm rules asset gets that value and goes to `UMechSentinelSwarmSubsystem::SetRulesOverride`.
- **Burrowers.** `UBurrowerSpawnSubsystem::SetDifficultyOverride` takes the interval scale, the max alive per player and the level. The preset's Burrower max alive per player is a floor on the `UBurrowerSettings` value, never a cut (review fix F10): with Talal's local 10 every preset keeps 10.
- **The race hooks.**
  - `UMyHexBridgeSubsystem::SelectLeadPawn` and `AMyHexPathSpawner::CheckPlayers` skip ship-borne pawns in a match, so a ship flying ahead does not lead the path.
  - With no lead pawn on foot, `CachedLeadPathDistance` falls back to `GetLeadSplineDistance`.
  - See [[Redo3 Hex Path and Ranking]].
- **In the lobby,** `BeginLobby` records which spawners were running and calls `StopSwarm`: `StopWaves` on each spawner, Burrower spawning paused. `ResumeSwarm` restarts only those spawners with `StartWaves(false)` and unpauses the Burrowers.

In the LB1.4 check, Very Hard reached the spawner: count, health and damage x1.6, max alive x1.4.

## Burrowers and ship-borne players

SPEC_B B5.5 and B9.4 first said a Burrower ignores a ship-borne player during a match. PR #23 changed that (`78598a7`, merged as `efceb90` on 2026-11-29 11:49). Talal chose "Circle ships in matches too".
- `UBurrowerSettings::bTargetShipBorneDuringMatch` defaults to true and is also set in `DefaultGame.ini`. With it on, `IsLivingTarget` and the spawner keep pilots, gunners and deck riders as targets.
- The Burrower circles their ship at the hull's flat half-diagonal plus `ShipOrbitMargin` (1500 cm), about 43 m.
- In a team match a piloted ship was circled 1.8 s after the player took the helm.
- With the flag off, `IsLivingTarget` returns false for a ship-borne player while a match is active: the old rule.

The rest of that commit (pose refresh, orbit capture, bridge touch) is on [[Redo3 Burrower]].

`059571e`, on `claude/project-thread-0emzt1` and not merged, makes the airship harness follow PR #23:
- `as_74` T5.2 splits into T5.2a (flag on: the Burrower keeps the player as its target aboard, distance to the ship logged) and T5.2b (flag off: target null, no spawn while aboard). It restores the flag afterwards. It has not run in PIE.
- `as_70` snapshots and restores the flag with the other Burrower settings.
- The SPEC_B B5.5, B9.4 and T5.2 rows and RESULTS_B note the change.

On redo3 those docs still describe the old rule.

## Path segments between sentinel waves (PR #21)

`6ddfaab` (merged as `f25622e`, 2026-11-28 23:35) came from the sentinel swarm waves thread. It waited for an editor slot until the airship thread lent its slot after PR #20. "Path lanes" in its title means the hex path, not ship lanes.
- `AMyHexPathSpawner::SegmentsBetweenSentinelWaves` defaults to 0, meaning every segment. `GetSentinelWaveNumberForSegment` counts from `FirstSegmentWithSentinelWave`: a segment starts a wave when its offset is a multiple of gap + 1, and skipped segments use no wave number. With gap 2, segments 1, 4, 7 and 10 are waves 1 to 4.
- `FMechSentinelWave::XPMultiplier` and an XP wave curve (1, 1), (10, 1.5), (20, 2.25), (40, 3.5) make a kill give the rules' `KillXP` (10) x the sentinel's wave multiplier, rounded.

Details are in [[Redo3 Mech Sentinel Updates]] and [[MechSentinel Path Segment Waves]].

## Ship hook

PR B adds a reel mode to `GA_GrappleSwing2`. The normal swing could not anchor to a ship: its anchor types are WorldStatic and WorldDynamic only, it rejects pawns, and it needs a fixed anchor within 40 m. The ship hook pulls a player onto their own team's ship:

| Setting | Default |
|---|---|
| `MaxShipHookDistance` | 12000 (120 m) |
| `bShipHookOwnTeamOnly` | true |
| `ShipReelSpeed` | 3000 |
| `ShipReelArriveDistance` | 250 |
| `ShipReelMaxTime` | 5 |
| `ShipHookMaxShipSpeed` | 3000 |

The rule `bGrappleShips` turns it on in a match. `bShipHookOutsideMatch` (false) keeps the grapple exactly as in PR A outside a match (review fix F9). While someone reels in, the lane freezes the ship's speed (clamp `Reel`). Not tested in PIE. See [[Redo3 Grapple Swing]].

## Time limit and the end of a match

- **Time limit.** `TimeLimitMinutes` (15) sets `MatchEndServerTime`, versus only. At the end, `ResolveTimeLimit` compares:
  1. `GetTimeLimitLives`: lives left minus bonus lives, unless `bTimeLimitCountsHandicap` is on. Review fix F4: the handicap helps in fights but does not win a match nobody fought.
  2. then the hull fraction;
  3. then `GetTeamProgress`, where the teams must be more than 100 cm apart.
  
  Anything still level is a draw.
- **`EndMatch`** sets `MatchResult`, `WinningTeam` and `EndReason`, stops the swarm and, after `EndScreenSeconds` (20 s), returns to the lobby or restarts. The end panel counts down "Back to the lobby in n s".
- **Host commands.** `Aura.Match.End <team or -1>` ends the match now (reason Host). The pause menu's RESTART MATCH or BACK TO LOBBY travels at once.

## Match HUD

`UMyMatchHUDWidget` draws everything in `NativePaint` in the comic-ink style. `AMyHUD::AddMatchWidget` adds it in the player layer at ZOrder 2.
- **Match bar.** `BarSize` 620 x 76 at `BarTop` 16: both teams' lives, ships lost and hulls, the clock, and YOU on the local team.
- **Ship markers.** Shown `MarkerHeight` 1500 above the ship's origin.
  - The enemy ship's marker shows on screen, or off screen within `EnemyMarkerRange` 60000.
  - AIM + GRAPPLE appears under the own ship's marker within `ShipHookDistance` 12000, which matches `GA_GrappleSwing2`'s `MaxShipHookDistance`.
- **Name tags.** Player names in team colour `NameTagHeight` 220 above players: teammates always, enemies within `EnemyTagRange` 10000 or in sight. TEAMMATE shows under the crosshair when it is on a teammate.
- **Toasts and alerts.** `ToastSeconds` 3, `MaxToasts` 3, objective text `ObjectiveSeconds` 6, FIGHT `FightSeconds` 2, under-attack flash `AttackFlashSeconds` 2.
- **Lobby and end screen.**
  - The lobby strip.
  - The countdown: "FIGHT STARTS IN n" in versus, "MATCH STARTS IN n" in practice and from the lobby.
  - The end panel: VICTORY or DEFEAT (or "BLUE WINS" / "ORANGE WINS" for a player without a team), DRAW, or PRACTICE OVER, then "Back to the lobby in n s" or "Restarting in n s".
- **`4ff6078` fixes.** DEFEAT is drawn in ink: the winner's colour on the loser's screen read as their own team. The countdown text from a lobby round matches the lobby widget's "MATCH STARTS IN n".

![[redo3_r2b_match_1v1_both_aboard.jpg]]
*The 1v1 match in the final as_80 run: host left aboard BLUE's ship, client right aboard ORANGE's. Each match bar marks its own team (YOU) and the edge marker points to the other ship (`r2b_match_1v1_both_aboard.jpg`).*

## The in-level lobby

Talal chose a lobby level and then StartupMap itself as that level, so the lobby happens in the match map. `SPEC_B_LOBBY.md` holds the design (decisions D1 to D17). Its first draft was in `1853bc6`, and revision 2 shipped in `53d7a06`.

**Where the lobby stands (`ResolveLobbySpawn`, `LobbySpawn` Auto).**
1. **PlayerStarts.** It uses PlayerStarts with walkable ground under them, Lobby-tagged ones first. Ground is found by a capsule sweep down `LobbyGroundTraceDepth` 5000 with `LobbyGroundMinNormalZ` 0.7, and spots come from `FindTeleportSpot`. The lobby zone is the ground's bounds grown by `LobbyZoneMargin` 1500 in X and Y, reaching `LobbyZoneHeight` 6000 above the ground's top and `LobbyZoneDepth` 2000 below it, merged with platforms that have no `SplineDistance`. In StartupMap that is the `Floor` with `BP_MyHexPlatform_C_1` 17 m above it.
2. **PathStart.** Else it uses the path platform with the smallest `SplineDistance` (`FindFirstPathPlatform`), waiting up to `LobbyPathStartWait` 10 s for the PCG to build it.
3. **Fall catch.** Else it uses a PlayerStart with a fall catch only (`SetLobbyGroundNone`).

The defaults chosen for Talal's unanswered lobby questions (Q-L1 to Q-L4):
- Q-L1: the floor and platform stay during the match. Tag them `LobbyOnly` to hide them.
- Q-L2: without the floor the lobby moves to the path's first platform.
- Q-L3: Play Solo skips the lobby.
- Q-L4: ready flags are shown, not required.

**`BeginLobby`:**
- records the running spawners and calls `StopSwarm`;
- sets `bInLobby`, `bLobbyRound` and the phase `Lobby`;
- starts `LobbyTick` every 0.25 s;
- calls `AdvertiseIfHosting(false)` (IN LOBBY in the server browser);
- spawns the players at the lobby spots and calls `EvaluateTeams`.

**What the lobby gates:**

| Gate | How |
|---|---|
| Ranking and platform collapse | `AMyPlayerState::SetCurrentPlatform` returns early while `IsInLobby` |
| Swarm | spawners stopped, Burrowers paused, until `ResumeSwarm` |
| Ships | `AreShipsLocked`: no boarding, helm or gunner station (`Locked`) in the lobby and its countdown |
| Damage | `IsDamageOff` in `UMyAttributeSet`, unless `bLobbyDamage` (false) |
| Pickups | `AMyEffectActor` collision off in the lobby; `RemoveTimedEffects` clears timed effects at the start |
| Leaving | `UpdateLobbyZone`: outside the zone for `LobbyZoneGraceSeconds` 0.5 s sends the player back (`SendToLobbySpot`) with "Stay in the lobby: the match starts when the host presses Start" |
| Lobby-only props | actors tagged `LobbyOnly` (`LobbyOnlyActorTag`) hidden without collision outside the lobby |

No separate code gate on path growth was found; the zone keeps players at the lobby spots.

## Lobby teams, ready and rules

All of these run on the server through `AMyPlayerController2` RPCs:
- `ServerLobbySetReady`;
- `ServerLobbyRequestTeam`;
- `ServerLobbySetRules`;
- `ServerLobbyStart(bForce)` and `ServerLobbyCancelStart`;
- `ServerLobbyMovePlayer(APlayerState* TargetPlayer, uint8)`.

`ClientLobbyMessage` (Client, Reliable) answers.

- **Ready (`SetLobbyReady`).** Players toggle READY; the host has no flag. With `bLobbyRulesClearReady` (true), only a change of the team mode or of Max Players clears every flag, with "Teams changed: press READY again" (`ClearLobbyReady`). A team move and the other rules keep it.
- **Switch (`RequestLobbyTeam`).** It moves the player when there is room, swaps when another player asked for the opposite team, or leaves a pending request (WANTS ORANGE). `bLobbyTeamSwitch` is true.
- **Move (`MoveLobbyPlayer`).** The host's button on a row (TO ORANGE, or SWAP TO ORANGE when that team is full) moves the player with no balance rule, or, on a full team, swaps them with the player there who asked for their team first, else the last to join.
- **Team mode change.** In the lobby, a team mode change sets the expected players to the mode's max, runs `RebalanceLobbyTeams` and clears ready flags.
- **Rules (`ApplyLobbyRules`).** The host's rules edit is checked against the players present ("room checks"), sets `ExpectedPlayers` to the new max, fires `LobbyRulesChanged` and re-advertises the session. A START click sends any rules edit still waiting (`RulesSendDelay` 0.75 s).
- **Start blocks.** `GetLobbyStartBlocks` builds a mask each tick, and `GetLobbyConfirmBlock` picks the soft block the host must confirm.

| Block | Kind | Text |
|---|---|---|
| Arriving | hard (until `LobbyArrivalTimeout` 45 s) | "Waiting for n players to load" |
| Counting | hard | "The match is starting" |
| Traveling | hard | "Loading the next round" |
| NeedOpponent | hard | "{mode} needs a player on {team}" (for example "1v1 needs a player on ORANGE") |
| NotReady | soft, hard with `bLobbyRequireReady` | "n not ready" |
| NeedTwoPerTeam | soft | "2v2 with a and b: plays avb" |
| Uneven | soft | "Teams uneven (a - b)" |
| OneShip | soft | "Everyone on one team: one ship" |

A rematch drops NotReady, so the same teams need no second click. `ComputeLobbyRematch` needs valid net ids. With console bots present (`Aura.Lobby.Bots`, AI controllers with player states, at most 8), START is refused with "Remove the test bots first".

**Cancel (`CancelLobbyStart`).** It removes the team ships, returns to phase `Lobby` with the `LobbyCancelled` event, and respawns the players at the lobby spots.

## Lobby panel widgets

- **`UMyLobbyWidget`** (`UMyUserWidget` plus `IMyLobbyPanel`). Its BindWidgetOptional parts are found by name in `WBP_Lobby3`.
  - Settings: `TimeLimitChoices` {0, 5, 10, 15, 20, 30}, `RefreshInterval` 0.25, `StartConfirmSeconds` 3, `RulesSendDelay` 0.75, `MessageSeconds` 3, `bAutoOpen` true, `PracticeRuleLabel` "Practice (co-op, one ship)".
  - The START button reads START with the team counts when both teams have players (for example START 2v1), START 1v1 or START 2v2 while a team is empty in that mode, START CO-OP (ONE SHIP), START PRACTICE (ONE SHIP), or CANCEL during the countdown.
  - On a soft block, the first click arms a 3 s window ("... - click again to start anyway") and the second sends `bForce`.
  - `SetButtonShown` and `FindButtonItem` show or hide a button together with its label and graffiti slab (the `Item_` and `Wrap_` parents that `as_77` builds). In the final run the host saw START and no READY, and the client saw READY and no START. Clients see the host's rules in disabled boxes.
- **`IMyLobbyPanel`** (`MyLobbyPanel.h`) has `OpenPanel`, `ClosePanel` and `IsPanelOpen`. Esc in the lobby goes through `AMyPlayerController2::TogglePauseMenu` to the panel, so it uses the existing `IA_Pause`. The controller holds the panel with `SetLobbyPanel` and `GetLobbyPanel`.
- **`UMyLobbyPlayerRow`** has `PlayerNameText`, `StatusText` (HOST, READY, NOT READY, WANTS ORANGE, LOADING), `PingText`, `LocalHighlight`, `MoveButton` and `MoveText` (TO or SWAP TO the other team). The button shows only to the host, and not for arriving players or in practice.
- **`WBP_Lobby3` and `WBP_LobbyPlayerRow3`** were built by `as_77` with the UMG tools in the Menu3 look (the Menu3 fonts and graffiti slab material instances). `as_78` set `BP_MyHUD`'s `LobbyWidgetClass` to `WBP_Lobby3_C`. The panel sits in a ScaleBox that only scales down, with team lists 236 px high.
- **HUD layer fix (`4ff6078`).** `AMyHUD::AddLobbyWidget` first used `AddWidgetForPlayer`, the player layer. The engine draws that layer under every viewport-layer widget, so the overlay's globes, ability icons and crosshair drew over the panel and its START button. It now uses `UGameViewportSubsystem::AddWidget` in the viewport layer at ZOrder 5: above the overlay (0), the match HUD (2) and the minimap (1), under the pause menu (50).

![[redo3_r2b_lobby_panel.jpg]]
*The lobby panel after the layer fix, before the ScaleBox: START still sits on the card's bottom edge (`r2b_lobby_panel.jpg`).*

## Travel: restart and the return to the lobby

```mermaid
sequenceDiagram
    participant GM as AMyGameMode old round
    participant Mem as UMyMatchMemorySubsystem
    participant S as MultiplayerSessionsSubsystem
    participant W as UWorld
    participant C as Client
    participant GM2 as AMyGameMode lobby round
    GM->>S: EndMatch calls EndSessionIfHost
    GM->>GM: end screen 20 s, OnEndScreenDone, ReturnToLobby
    GM->>Mem: RememberTeams, NextRound after versus
    GM->>C: MulticastMatchEvent LobbyReturn
    GM->>W: ServerTravel relative, Lobby=1, Round=N, SeamlessTravel
    W-->>C: seamless travel on the same address and port
    W->>GM2: InitGame reads Round and Lobby
    GM2->>GM2: PostSeamlessTravel sets bArriving on carried states
    GM2->>GM2: InitSeamlessTravelPlayer keeps the team with AssignTeam
    GM2->>GM2: BeginLobby, swarm stopped, phase Lobby
    GM2->>S: AdvertiseIfHosting IN LOBBY
    C-->>GM2: owner loaded, new player state without bArriving
    GM2->>GM2: OnPlayerArrived, EnsurePilotComponent, EvaluateTeams
```

**`TravelToRound(bLobby)`** builds the URL:
- `BuildRulesOptions` + `?Players=N?Match=1?Round=N`;
- plus `?Lobby=1` for the lobby;
- plus `?SeamlessTravel` when `bSeamlessTravel` (true) and the game is networked.

It puts the option on the URL rather than setting `bUseSeamlessTravel`, because `BP_MyGameMode` is the global default game mode and the flag would leak into other maps' travels. Other details:
- The round goes up by one after a versus round only, so a practice restart keeps the side order.
- When returning to the lobby, `Players` is `GetReturnLobbyMaxPlayers`: the host's Max Players, or the session's slots after Play Solo plus Open Lobby.
- Standalone uses `OpenLevel`.
- A listen server calls `World->ServerTravel(MapPath + "?listen" + Options, /*bAbsolute=*/false)`, adding `?Lobby=0` for a restart from a lobby map.

**Relative travel keeps the port (`4ff6078`).** With an absolute URL, the next map listened on FURL's default port 7777 while the clients were sent back to the old address and port (17777 in PIE). The client froze on the end screen (as_80 LM1.8 to LM1.12). A relative URL keeps the current port.

**Seamless arrival.**
- `PostSeamlessTravel` marks every carried player state as arriving, and the lobby shows LOADING and blocks START.
- `InitSeamlessTravelPlayer` re-runs `AssignTeam` with the kept team before Super, because the start spot depends on the team.
- `OnPlayerArrived` sets the host flag and calls `UAirshipSubsystem::EnsurePilotComponent`, because a seamless client arrives after the post-login hook that normally adds it.
- `StartToLeaveMap` clears all timers, stops the swarm and removes bots.

**PIE caveat.** PIE turns the seamless option off and travels hard unless `net.AllowPIESeamlessTravel 1`. The as_80 seamless test (LM1.13) sets it.

**Mass client bubble guard (`4ff6078`).** A client keeps its copy of a replicated `AMechSentinelClientBubbleInfo` through a seamless travel. Garbage collection then nulls the serializer's world, and the engine's `check(World)` in `MassClientBubbleHandler.h` crashed the client on the return to the lobby. `AMechSentinelClientBubbleInfo::Tick` now skips when `SentinelSerializer.GetWorld()` is null or not this world. The new world's server makes new bubbles. See [[MechSentinel Replication and Multiplayer]].

**Also in `4ff6078`.** `AAirshipPawn` starts `StationAims` at zero (`FVector_NetQuantize(ForceInitToZero)`). The uninitialized value logged "WriteQuantizedVector: Value isn't finite" on every ship's first replication.

## Sessions and menus

These are the PR B changes; the menus themselves are on [[Redo3 Menus and Settings]].

- **MainMenu3.**
  - `RuleSets` is {"Auto teams", "1v1", "2v2", "Practice"}.
  - A new SHIP LIVES row (`Row_ShipLives`, `ShipLivesComboBox`, choices {1, 2, 3, 5, 9}, preselecting the value nearest `DefaultRules.ShipLives`) was added to `WBP_MainMenu3` by `as_72`.
  - `BuildMatchOptions` writes `?Teams=..?ShipLives=..?Swarm=..?Players=..`, with `Players=1` for Play Solo.
  - After `CreateSession` succeeds, Host Game server-travels to the lobby map with `?Lobby=1` when `bLobbyWhenHosting` (true). Play Solo opens the map without it.
- **PauseMenu3.**
  - START MATCH shows while waiting or in the lobby.
  - RESTART MATCH shows from the countdown on, outside the lobby, and reads BACK TO LOBBY when `WillReturnToLobby`.
  - These rows are host only, cloned from the Resume row.
  - Opening a lobby from a running match advertises its real rules, difficulty and slots, with `bInMatch` IN MATCH or IN LOBBY.
- **`UMultiplayerSessionsSubsystem`.**
  - Adds `EndSession` and `AdvertiseMatch(TeamMode, Difficulty, MaxPlayers, bInMatch)` with the session key `AuraSessionKeys::InMatch`.
  - `StartSession` waits while a session is ending.
  - `FAuraHostSettings` and `FAuraSessionInfo` carry `bInMatch`.
  - `KickPlayer` puts a team ship's pilot on foot first.
  
  The game mode calls `StartSessionIfHost` in `BeginRound`, `EndSessionIfHost` in `EndMatch` and on a lobby return, and `AdvertiseIfHosting` on lobby and round changes.

## Relevancy and replication

- **Net cull distance.** With lanes 450 m apart, the default 150 m net cull distance would hide deck riders, players reeling to a ship and enemies across the field. `SetPlayerDefaults` sets `MatchNetCullDistance` (60000, 600 m) on player characters in a match.
- **Server authority.** Clients never decide team, lane, lives, damage or phase. State-changing console commands check for the server.
- **Clocks.** Countdowns use `GetServerWorldTimeSeconds`.
- **Reliable messages.** `ClientLobbyMessage` was made Reliable in the lobby review. `LobbyConfirmBlock` replicates so the client's panel can show the same confirm as the server.

## Console commands

Commands are compiled out of Shipping; the CVars stay.

| Command | Does |
|---|---|
| `Aura.Match.Enable` (CVar) | -1 by map, 0 off, 1 on at the next map load |
| `Aura.Match.Status`, `Aura.Match.Dump` | phase, rules, teams, lane states, players; Dump writes it as JSON to `Saved/Match/match_state.json` |
| `Aura.Match.Rules Teams=auto\|1v1\|2v2\|practice ShipLives=1..9 Swarm=0..4 TimeLimit=0..60 FF=0\|1 GrappleShips=0\|1 LaneAssist=0\|1` | live rules (Teams at the next restart) |
| `Aura.Match.Set`, `Aura.Match.Get` | any `UMyMatchSettings` value on this machine |
| `Aura.Match.Start`, `Aura.Match.End <team or -1>`, `Aura.Match.Restart` | start now, end now, restart with teams kept |
| `Aura.Match.Team`, `Aura.Match.ShipLives`, `Aura.Match.KillShip`, `Aura.Match.DamageShip`, `Aura.Match.Swarm`, `Aura.Match.Recall` | test controls |
| `Aura.Lobby.Enable` (CVar) | -1 by URL, 0 off, 1 on (to test the lobby in the editor) |
| `Aura.Lobby.Status`, `Aura.Lobby.Resolve`, `Aura.Lobby.Zone` | lobby state, spawn choice, zones |
| `Aura.Lobby.Start [strict]`, `Aura.Lobby.Cancel`, `Aura.Lobby.Return` | host's START, CANCEL and BACK TO LOBBY |
| `Aura.Lobby.Ready`, `Aura.Lobby.Team`, `Aura.Lobby.Move`, `Aura.Lobby.Bots`, `Aura.Lobby.Panel` | per-player test controls, bots, panel |
| `Aura.Lane.Debug` (CVar), `Aura.Lane.Status`, `Aura.Lane.Teleport`, `Aura.Lane.Rebuild`, `Aura.Lane.Check` | lanes |

There are no `UMyMatchConsole` or `UMyLobbyConsole` classes: the commands are file-level registrations in `MyMatchConsole.cpp` and `MyLobbyConsole.cpp`.

## Editor scripts and PIE harnesses

All runs were in the airship clone `_AirshipWork` under the shared Unreal lock, with a 13 GB memory cap. `EDITOR_STAGE_B.md` is the runbook. Talal's lean rule was one solo and one multiplayer PIE run per PR.

| Script | Does |
|---|---|
| `as_70_match_plan.py`, `as_70_matchlib.py` | read-only plan and the shared harness library (input injection, snapshots of Burrower settings) |
| `as_71_match_map.py` | optional map edits such as team PlayerStarts (dry run, not part of the stage) |
| `as_72_menu_lives.py` | adds the SHIP LIVES row to `WBP_MainMenu3` |
| `as_73_verify_b.py` | read-only checks of classes, assets and `BP_MyGameMode` |
| `as_74_pie_match.py` | standalone match: lanes, lives, rules, Burrower T5.2 |
| `as_75_pie_match_mp.py` | listen match without the lobby (not run in the final stage) |
| `as_76_regress.py` | PR A regression with the match off and on (not run in the final stage) |
| `as_77_lobby_widget.py` | builds `WBP_Lobby3` and `WBP_LobbyPlayerRow3` |
| `as_78_lobby_hud.py` | sets `BP_MyHUD.LobbyWidgetClass` |
| `as_79_pie_lobby.py`, `as_79_lobbylib.py` | solo lobby PIE |
| `as_80_pie_lobby_mp.py` | listen lobby PIE, 2 players, seamless test last |

**Harness fixes in the stage.**
- `ground_at`, exact names in `placed()`, and `log_wait`.
- Input routing is now keyed per PIE world. Both worlds are named "StartupMap", so input meant for the client had gone to the host, which looked like a broken host gun after the start.
- Seamless-return waits.
- The `IMC_AirshipBoard` read. UE Python returns `None` or the priority, and `bool(0)` read a mapped context as unmapped. The read is now `is not None`.

## Test results

From `RESULTS_B.md`.

- **as_80 final run (listen, 2 players): PASS 22, FAIL 2, SKIP 3.**
  - Both FAILs were LM1.13 and both were harness problems.
  - LM1.13_third_start passed in both fix runs.
  - LM1.13_seamless met every condition in its data: seamless travel, new worlds, teams kept, no GC error, "seamless arrival, 2 carried", 0 still arriving after 5 s. Only the `IMC_AirshipBoard` misread failed it, and the fixed read has not run yet.
- **Lobby (LB) and match (LM) checks:**
  - LB1.4: rules applied at once, and Very Hard reached the spawner.
  - LB1.6: aboard team 0's ship 0.0 s after the start, 12 cm from the lane spawn, timed effects removed, swarm resumed.
  - LB1.7: back in the lobby 3.0 s after the end, rules kept.
  - LB1.8: without the floor, a fall death after 6.4 s and a respawn on a path platform.
  - LB1.9: the lobby moved to the first path platform, and the match started from there.
  - LM1.2: the client was back in the zone after 0.63 s.
  - LM1.3: six gun hits in the lobby with no health drop.
  - LM1.5: the client saw the host's rules 0.13 s later, and a 1v1 with 3 players in was refused.
  - LMS: a lost ship cost one life, and a new ship came 10.37 s later; the last kill ended the match on both machines.
  - LM1.7, LM1.9 to LM1.11: rejoins during the match, lobby, countdown and end screen.
  - LM1.12: a disconnect cancelled a 1v1 countdown 0.1 s later.
- **Friendly fire:**
  - LMF_own_ship: each gun did 5.0 to the other hull and nothing to its own.
  - LMF_players: "the enemy took 1.0 with 6 server hits"; the teammate took nothing.
- **Lanes (as_74):**
  - T2.1 PASS: peak 28.05 m/s, settled 40.13 m ahead. It was restaged at u 350 m because u 200 m was too short for the ramp.
  - T2.7 PASS: Cruising 0.0 s after leaving the helm, 6 m/s after 2.2 s.
  - T2.4 PASS: 5.98 to 6.06 m/s.
  - T2.10 PASS: Returning at 20.0 s, Cruising at 46 s.
- **Solo (as_79):** 17 PASS, 1 SKIP.
- **Asset scripts:** as_72 OK, as_77 OK, as_78 36 PASS, as_73 30 PASS.
- **Seen, not PR B's:**
  - 8 engine PCG ensures (`PCGManagedResourceContainer.cpp:353`) from `AMyHexBridge::EndPlay` on the client during LMS. PR B changes bridge lead selection in a match, so it may be involved.
  - "GiveAbility called on the client" at client pawn spawns, as `RESULTS_B.md` says. In the code they come from `AMyCharPlayer::OnRep_PlayerState` for the first pawn a client sees on each PlayerState, which after every seamless travel is a new one ([[Redo3 Ability System Setup#Gotchas]]).

## Gotchas

- **No `AMyGameModeLobby`.** The lobby is `AMyGameMode` code in `MyGameModeLobby.cpp`; look there for `BeginLobby`, `TravelToRound` and the seamless overrides.
- **Lanes need the match on at world begin play.** Turning `Aura.Match.Enable` on mid-game does nothing until the next map load.
- **PIE never travels seamlessly** without `net.AllowPIESeamlessTravel 1`, and PIE uses the IP net driver, not Steam sockets. The real seamless test needs two packaged machines.
- **Both PIE worlds are named "StartupMap".** Anything keyed by world name mixes up host and client.
- **A rules edit of the team mode** waits for the next restart, except in the lobby.
- **The lobby floor and platform stay during the match.** Tag them `LobbyOnly` to hide them at START.
- **Listen PIE logs the host in before the listen port opens,** so the host looked like a standalone player and got a pawn. `StartPlay` takes that pawn back in versus (SPEC_B 7.3).
- **Spawn protection blocks every damage source,** hull impacts included, until the team takes the helm or mans a gun, or 15 s pass.
- **PR #21 says "path lanes"** but means hex path segments, not ship lanes.

## How it changed

- **2026-11-24 to 11-25: the spec.**
  - Talal's round 2 asks were split into part A (turrets, crew; see [[Redo3 Airship Turrets and Crew]]) and part B (this page).
  - `SPEC_B.md` lists twelve flags where the plan could not work as stated, each with a fix or a decision, among them:
    - the grapple cannot anchor to ships, so a reel mode was added;
    - the lanes are 450 m apart, out of cannon range;
    - a pilot logout destroyed the ship;
    - the start floor is on team 0's side, so sides alternate;
    - nothing killed a player who fell, so a fall death was added;
    - Talal's local gun damage of 1000, so fixed ship damage was added.
  - It also covers the race hooks (B9), the replication table (B10) and the crew roles (B12).
- **2026-11-25 13:39 `1853bc6`: WIP PR B.**
  - The Match folder: `UMyLaneSubsystem`, `UMyTeamLibrary`, `UMyMatchSettings`, `MyMatchTypes`, `UMyMatchHUDWidget`, `MyMatchConsole.cpp`, `UMyMatchMemorySubsystem`.
  - `UAirshipLaneComponent`, the match flow in `AMyGameMode`, `AMyGameState` and `AMyPlayerState`.
  - Friendly fire on every damage path, swarm difficulty, the ship hook, the menu changes, and harnesses `as_70` to `as_76`.
  - `SPEC_B.md` revision 2 and a first draft of `SPEC_B_LOBBY.md` (in-level lobby in StartupMap).
  - Three code reviews were done. The fix pass stopped at the usage limit. Local branch only.
- **2026-11-27 10:22 `a8f2409`: review fixes logged.** The fix code is already in `1853bc6`'s diff. This commit adds SPEC_B section 7 (F1 to F11 and nits N1 to N7 in 7.1), CPP_NOTES and two comment edits:
  - F1: kicking a pilot;
  - F2: swarm count from the team counts;
  - F3: Play Solo practice;
  - F4: the tie-break without bonus lives;
  - F5: sides swap on odd versus rounds only;
  - F6: `IsWaitingForTeamStart`;
  - F7: `AutoMaxPlayersPerTeam` and `AutoCoopPlayers`;
  - F8: Burrower gate on the match;
  - F9: ship hook off outside a match;
  - F10: Burrower max alive as a floor;
  - F11: the Burrower harness turns the match off.
  
  The lobby spec critique was in progress.
- **2026-11-28 09:16 `e9636cc`: merge of redo3 at PR #19 (`5d178bf`) into PR B.** In the conflicts, PR B's team check (`CanUseShip`) was kept together with PR A's new helm-reach rule.
- **2026-11-28 14:22 `53d7a06`: the in-level lobby**, from `SPEC_B_LOBBY.md` revision 2:
  - `MyGameModeLobby.cpp`, seamless return travel, the lobby fields on game and player state;
  - `UMyLobbyWidget`, `IMyLobbyPanel`, `UMyLobbyPlayerRow`, `MyLobbyConsole.cpp`;
  - the lobby gating, the pause menu rows and the session changes;
  - `as_77` to `as_80`.
  
  `REVIEW_lobby.md` had 16 findings, 15 real, all fixed, among them:
  - `bArriving` replacing `bActorSeamlessTraveled`;
  - `GetReturnLobbyMaxPlayers`;
  - `CancelLobbyStart` respawning pawns;
  - `LobbyConfirmBlock` replication;
  - `GetFiringTeamId` for free ships;
  - `SetButtonShown`;
  - START sending a pending rules edit;
  - `ClientLobbyMessage` made Reliable.
  
  It built clean but had not run in PIE.
- **2026-11-28 16:33 `e5ba6a5`: merge of PR B into the thread branch** `claude/project-thread-0emzt1` for the editor stage. The other parent is `8b4fa29`, the round 3 zone 1 detail sample (docs and Blender scripts only), which rode along in PR #20.
- **2026-11-28 18:58 `4ff6078`: editor stage.**
  - Content: `WBP_Lobby3` and `WBP_LobbyPlayerRow3` (`as_77`), the ship lives row in `WBP_MainMenu3` (`as_72`), `BP_MyHUD.LobbyWidgetClass` (`as_78`).
  - Code: the HUD layer fix, relative lobby travel that keeps the listen port, the Mass client bubble guard, `StationAims` at zero, and the countdown and DEFEAT ink text.
  - Docs: harness fixes, `RESULTS_B.md`, `PR_B_BODY.md`, the media.
- **2026-11-28 19:51 `ac46de3`: final runs.**
  - Harness input routing per PIE world. The "host gun" failure was the harness.
  - Seamless-return waits, the IMC read, and T2.1 restaged at u 350 m.
  - Results and PR body updated.
  
  PR #20 opened at 19:53 and was merged on Talal's word at 20:09 as `88ce97f`. The review request was refused because Talal is the PR author.
- **2026-11-28 23:21 `6ddfaab`: PR #21**, hex path segments skipped between sentinel waves and per-wave kill XP. It was merged as `f25622e` after the airship thread lent its editor slot.
- **2026-11-29 08:21 `78598a7`: PR #23**, Burrower re-review fixes and `bTargetShipBorneDuringMatch`: ship-borne players stay targets in a match and the Burrower circles their ship. Merged as `efceb90` at 11:49.
- **2026-11-29 11:51 `059571e` (not merged): harness and docs follow PR #23.** `as_74` T5.2a and T5.2b, the flag snapshot in `as_70`, and the SPEC_B and RESULTS_B notes. Not run in PIE.

## Threads that worked on it

Four threads worked on what this page describes, oldest first. The airship thread designed and built PR B; the Burrower and sentinel swarm threads added PR #23 and PR #21 on top of it, and one thread opened and merged PR #20. The full record of each thread is on [[Redo3 Threads]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29, this page's work 2026-11-24 to 11-29 · branch `claude/project-thread-0emzt1`, PR #20 and the unmerged `059571e` · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Asked.** On 2026-11-24, as SPEC_B quotes it: a ship that moves at a set speed on a line beside the platforms for each team until it is driven out of its lane, and cruises again when parked in the lane and left; rules with ship lives, 1v1 or 2v2 depending on the player count, and the swarm difficulty. Asked about the swarm, Talal answered "no swarms only attack ship when driving". Asked how the lobby should work, Talal chose "1. Lobby level", then "have the same startup level as lobby level for now".
- **Built.** `SPEC_B.md` (2026-11-24 to 11-25, twelve flags where the plan could not work as stated, each with a fix or a decision), then with parallel implementers `1853bc6` (the `Match` folder, `UAirshipLaneComponent`, the match flow in the game mode, game state and player state, friendly fire, swarm difficulty, the ship hook, the menu changes, `as_70` to `as_76`, a first `SPEC_B_LOBBY.md`), `a8f2409` (the review fixes F1 to F11 logged), the merge of PR #19 (`e9636cc`), `53d7a06` (the in-level lobby from `SPEC_B_LOBBY.md` revision 2, `as_77` to `as_80`), the merge into the thread branch (`e5ba6a5`), the editor stage `4ff6078` (the lobby widgets, the menu's lives row, the fixes below, `RESULTS_B.md`, `PR_B_BODY.md`) and the final runs `ac46de3`.
- **Reviewed.** Three code reviews of `1853bc6`, whose fix pass stopped at the usage limit and was finished and logged in `a8f2409`; `REVIEW_lobby.md` on the lobby, with 16 findings, 15 of them real and all fixed (among them `bArriving` replacing `bActorSeamlessTraveled`, `LobbyConfirmBlock` replicated and `ClientLobbyMessage` made Reliable).
- **Found and fixed.** A pilot who logged out destroyed the team ship, because the engine destroys the possessed pawn before `Logout` (`PawnLeavingGame` now hands the ship back, `KickPlayer` puts the pilot on foot first). In the editor stage: the lobby panel drew under the overlay (now in the viewport layer); a client froze on the end screen because the next map listened on port 7777 instead of the session's port (relative `ServerTravel`); `MechSentinelClientBubble` crashed the client on the seamless return (guard in `Tick`); `StationAims` logged non-finite values on a ship's first replication; DEFEAT was drawn in the winner's colour. "The host's gun hits nothing" turned out to be the harness sending both players' clicks to one window, and the `IMC_AirshipBoard` check read priority 0 as unmapped.
- **Decided.** Fixed ship damage in a match (a gun hit 5, a machine-gun round 4), because Talal's local gun damage of 1000 sank a hull with one turret bullet. Lanes 450 m apart, out of cannon and turret range; sides alternate on odd versus rounds; a fall death; a reel mode for the grapple, which could not anchor to a ship. For the four unanswered lobby questions: the floor and platform stay during the match, the lobby moves to the first path platform without the floor, Play Solo skips the lobby, and ready flags are shown but not required.
- **Tested.** The final listen run `as_80`: PASS 22, FAIL 2, SKIP 3, both FAILs harness problems in LM1.13; lanes `as_74` T2.1 (peak 28.05 m/s), T2.4, T2.7 and T2.10 PASS; solo `as_79` 17 PASS, 1 SKIP; asset scripts `as_72`, `as_77`, `as_78` 36 PASS and `as_73` 30 PASS ([[#Test results]]).
- **Problems.** The usage limit cut the first fix pass short. After Talal asked for less testing on 2026-11-28, each PR got one solo and one multiplayer PIE run.
- **Published.** PR #20, merged on Talal's word on 2026-11-28 20:09 as `88ce97f`; Talal's local AuraRedo3 was updated and rebuilt with the local changes untouched. Later the thread lent its editor slot for PR #21 (23:16) and, after PR #23, wrote `059571e` (`as_74` T5.2a and T5.2b, the flag snapshot in `as_70`, the SPEC_B and RESULTS_B notes), which is not merged.
- **Left open.** The short LM1.13 run, everything that needs two packaged Steam machines, the matches and features built but not run in PIE, `059571e`, and the client PCG ensure ([[#Open items]]).

### Model, rig and export the burrower creature

2026-11-05 to 2026-11-29, this page's part 2026-11-29 · branch `claude/project-thread-78otz4`, PR #23 · [[Redo3 Threads#Model, rig and export the burrower creature|full thread record]] · main page [[Redo3 Burrower]]

- **Asked.** On a decision card on 2026-11-29, Talal picked "Circle ships in matches too" over SPEC_B's rule that a Burrower ignores ship-borne players during a match.
- **Built.** In PR #23 (`78598a7`), `UBurrowerSettings::bTargetShipBorneDuringMatch`, true by default and in `DefaultGame.ini`, so `IsLivingTarget` and the spawner keep pilots, gunners and deck riders as targets; the Burrower circles their ship at the hull's flat half-diagonal plus 15 m (about 43 m) and spawns behind it.
- **Tested.** In a team match a piloted ship was circled 1.8 s after the player took the helm, and ship-borne spawns appeared 52 m behind the ship.
- **Found.** The airship harness and SPEC_B still assumed the old B5.5 rule, which led to `059571e` in the airship thread.
- **Published.** PR #23, merged on 2026-11-29 11:49 as `efceb90`.

### sentinel swarm waves

2026-11-15 to 2026-11-29, this page's part 2026-11-27 to 11-28 · branch `claude/project-thread-mwyd6w`, PR #21 · [[Redo3 Threads#sentinel swarm waves|full thread record]] · main pages [[MechSentinel Index]] and [[Redo3 Mech Sentinel Updates]]

- **Asked.** On 2026-11-27, a spawn interval ("the higher the more segments it skips before the next spawn") and kill XP set per wave.
- **Decided.** On 2026-11-28 Talal picked the option where skipped segments use up no wave numbers, so the wave curves move one step per wave that actually spawns.
- **Built.** `6ddfaab`: `AMyHexPathSpawner::SegmentsBetweenSentinelWaves` (0, every segment) with `GetSentinelWaveNumberForSegment`, and `FMechSentinelWave::XPMultiplier` with an XP wave curve. "Path lanes" in the PR title means hex path segments, not ship lanes.
- **Tested.** With a gap of 2, waves 1 to 4 started on segments 1, 4, 7 and 10, and 7 kills gave 10, 10, 11, 11, 11, 12 and 12 XP.
- **Problems.** From 2026-11-27 Talal had the threads run one at a time, so PR #21 waited until the airship thread lent its editor slot after PR #20.
- **Published.** PR #21, opened 2026-11-28 23:24 and merged at 23:35 as `f25622e`.

### Open airship PR B for review

2026-11-28 · PR #20, merged as `88ce97f` · [[Redo3 Threads#Open airship PR B for review|full thread record]]

- **Asked.** By the coordinator: open round 2 part B (lanes, teams, ship lives, in-level lobby) from `claude/project-thread-0emzt1` into redo3 with the committed body, assign Talal and tell the airship thread; then, on Talal's relayed request, merge it with a regular merge commit like #19 and report the sha.
- **Published.** At 19:53 PR #20, "Airship round 2 part B: lanes, teams, ship lives, in-level lobby", from `ac46de3`: 8 commits ahead and 0 behind, 159 files, no conflicts. The body is `Docs/Airship/round2/PR_B_BODY.md` word for word, after the thread put back the footer the tool had swapped. GitHub refused the review request (Talal is the author), so Talal was assigned. At 20:09 the thread checked the PR was still clean and unchanged and merged it as `88ce97f` (parents `5d178bf` and `ac46de3`).
- **Problems.** The thread could not send the PR link to the airship thread, which does not take messages from other threads.
- **For this page.** The body carries the tests above, the editor-stage fixes and the defaults chosen for Q-L1 to Q-L4. The PR also carried `8b4fa29`, the round 3 zone 1 sample ([[Redo3 Airship Model and Rig]]).
- **Left open.** The body's list: the packaged Steam test, the menu end to end, host leave and crash, Play Solo then Open Lobby; the 2v1 and 2v2 matches and the other features built but not run in PIE; one short LM1.13 run; and the client PCG ensure, the "GiveAbility" errors and two cosmetic issues seen in PIE.

## Artifacts and files

- [[Redo3 Files - Airship Play Tests and Controls]]: play-test captures of the airship, including the final lobby panel with the ScaleBox (`r2b_lobby_panel_scalebox.jpg`).
- The other lobby and match stills are in `Docs/Airship/round2/media/` (section 8 of RESULTS_B): `r2b_lobby_rules.jpg`, `r2b_lobby_countdown.jpg`, `r2b_defeat_ink.jpg`, `r2b_lobby_back_in_lobby.jpg`, `r2b_lobby_before_layer_fix.jpg` and `r2b_lobby_panel_pie_narrow.jpg`.

The three images on this page are the lane assist view, the 1v1 match on both machines, and the lobby panel after the layer fix.

## Where it lives

| Path | What |
|---|---|
| `Source/Aura/Public/MyGameMode.h`, `Source/Aura/Private/MyGameMode.cpp` | match flow, teams, ships, lives, swarm difficulty, end |
| `Source/Aura/Private/MyGameModeLobby.cpp` | `AMyGameMode` lobby half: spawn, gating, teams, start, travel, sessions |
| `Source/Aura/Public/MyGameState.h`, `Source/Aura/Private/MyGameState.cpp` | replicated match and lobby state, match events |
| `Source/Aura/Public/MyPlayerState.h`, `Source/Aura/Private/MyPlayerState.cpp` | team, ready, request, host, arriving; ranking gate |
| `Source/Aura/Public/Match/MyMatchTypes.h`, `MyMatchSettings.h` | enums, structs, Project Settings > Game > Match |
| `Source/Aura/{Public,Private}/Match/MyLaneSubsystem.*` | lanes and `Aura.Lane.*` |
| `Source/Aura/{Public,Private}/Airship/AirshipLaneComponent.*` | per-ship lane state machine and recall |
| `Source/Aura/{Public,Private}/Match/MyTeamLibrary.*` | team, friendly fire and lobby gate queries |
| `Source/Aura/{Public,Private}/Match/MyMatchHUDWidget.*` | match HUD |
| `Source/Aura/{Public,Private}/Match/MyMatchMemorySubsystem.*` | teams across rounds |
| `Source/Aura/{Public,Private}/Match/MyLobbyWidget.*`, `MyLobbyPanel.h`, `MyLobbyPlayerRow.*` | lobby panel C++ |
| `Source/Aura/Private/Match/MyMatchConsole.cpp`, `MyLobbyConsole.cpp` | `Aura.Match.*`, `Aura.Lobby.*` |
| `Source/Aura/Private/UI/MyHUD.cpp` | `AddMatchWidget`, `AddLobbyWidget` (layer fix) |
| `Source/Aura/Private/PlayerInput/MyPlayerController2.cpp` | lobby RPCs, Esc to the panel |
| `Source/Aura/Private/EOS/MainMenu3.cpp`, `PauseMenu3.cpp`, `MultiplayerSessionsSubsystem.cpp` | menus and sessions |
| `Source/Aura/Private/AbilitySystem/MyAttributeSet.cpp` | spawn protection and lobby damage gate |
| `Source/Aura/Private/AbilitySystem/Abilities/GA_GrappleSwing2.cpp` | ship hook |
| `Source/Aura/Private/MechSwarm/Replication/MechSentinelClientBubble.cpp` | seamless travel guard |
| `Source/Aura/Private/MechSwarm/Spawning/MechSentinelWaveSpawner.cpp` | `SetDifficultyScale`, `IsStopped` |
| `Source/Aura/Private/Actors/MyHexBridgeSubsystem.cpp`, `MyHexPathSpawner.cpp` | ship-borne skip, PR #21 wave gaps |
| `Source/Aura/Public/Burrower/BurrowerSettings.h`, `Config/DefaultGame.ini` | `bTargetShipBorneDuringMatch=True` |
| `Content/Level/UI/UserWidgets/MainMenu/Menu3/WBP_Lobby3`, `WBP_LobbyPlayerRow3`, `WBP_MainMenu3` | lobby widgets, ship lives row |
| `Content/Level/UI/BP_MyHUD`, `Content/Level/BP_MyGameMode` | `LobbyWidgetClass`; the game mode Blueprint |
| `/Game/Maps/StartupMap` | match and lobby map (`Floor`, `BP_MyHexPlatform_C_1`, `PlayerStart_0`) |
| `Docs/Airship/round2/SPEC_B.md`, `SPEC_B_LOBBY.md`, `NOTES_lobby_core.md`, `NOTES_lobby_ui.md`, `REVIEW_lobby.md`, `EDITOR_STAGE_B.md`, `RESULTS_B.md`, `PR_B_BODY.md` | design, notes, review, runbook, results, PR body |
| `Docs/Airship/scripts/ue/as_70` to `as_80` | editor scripts and PIE harnesses |
| `Docs/Airship/HOW_TO_FLY.md` ("Team match"), `Docs/Airship/CPP_NOTES.md` | player's guide and code overview, extended in `1853bc6` |

## Open items

- **LM1.13_seamless** needs one short listen run (`AS80_ONLY = ('LM1.13',)`) to report its PASS with the fixed read.
- **Needs Talal:**
  - the seamless return on two packaged Steam machines: client stays connected, teams kept, session start and end, IN LOBBY and IN MATCH in the browser;
  - the menu end to end;
  - the host leaving or crashing;
  - Play Solo, then Open Lobby.
- **Built, not run in PIE:**
  - a 2v1 and a real 2v2 match;
  - team 1's lane beyond its spawn, path-end pacing, going round the other ship, curved lanes, the recall fallback;
  - a ship sunk by real fire, spawn protection, crew thrown off, practice over, solo unlimited ships;
  - the ship hook, the time limit and tie-break, the Easy preset;
  - friendly fire from a free ship's guns;
  - the beam's knockback on a teammate;
  - the swarm against Cruising and Assist ships;
  - the as_75 and as_76 regressions.
- **`059571e` is not merged.** On redo3, SPEC_B B5.5 and B9.4, the as_74 T5.2 row and RESULTS_B still describe Burrowers ignoring ship-borne players.
- **Mech Sentinel code.** The crash guard is in Mech Sentinel code, and a packaged client takes the same seamless path (untested).
- **Engine PCG ensure** on the client from `AMyHexBridge::EndPlay` during LMS; what closed the bridge's channel was not traced.
- **Cosmetic:**
  - the host's rules in grey on near black on a client;
  - console bots can push a team past Max Players ("ORANGE 2 / 1");
  - the SHIPS LOST bar touches its title in practice;
  - Talal's "HitActor / IncomingDamage" debug prints in `GA_GunShoot.cpp` draw over the panel's left edge.
- **Design question Q11 in SPEC_B.** Ships in their lanes cannot reach each other, so ship-to-ship fights need a pilot to leave the lane.

## Related

- [[Redo3 Airship Flight and Controls]]: the pawn, helm, flight model, drift and hold that the lanes drive.
- [[Redo3 Airship Turrets and Crew]]: PR #19, the turrets, cannons, crew share and swarm hits these rules sit on.
- [[Redo3 Airship Model and Rig]]: the hull, turret deck and stairs.
- [[Redo3 Menus and Settings]]: MainMenu3, PauseMenu3 and the sessions subsystem these changes extend.
- [[Redo3 Burrower]]: PR #23's orbit and the rest of the Burrower.
- [[Redo3 Ability System Setup]]: where the damage gates sit in `UMyAttributeSet`, why abilities and XP start over after a travel, and every actor's ability system.
- [[Redo3 Mech Sentinel Updates]], [[MechSentinel Spawning and Waves]], [[MechSentinel Path Segment Waves]], [[MechSentinel Replication and Multiplayer]]: wave spawners, difficulty scale, PR #21 and the client bubble.
- [[Redo3 Hex Path and Ranking]], [[Redo3 Hex Bridges]]: the lead pawn and ranking hooks.
- [[Redo3 Grapple Swing]]: `GA_GrappleSwing2` and its ship hook.
- [[MultiplayerMenu2]]: Talal's flow reference for MainMenu2 and `UMultiplayerSessionsSubsystem`.
- [[MainMenu]]: Talal's main menu note.
- [[MatchType set to AuraRedo3 , will filter on find with this and show that session]]: Talal's session search and Steam sockets notes.
- [[twoSteamGameInstances]]: running two Steam instances, useful for the untested packaged seamless test.
- [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]].

[[Redo3 Airship Model and Rig]] ← → [[Redo3 Burrower]]
