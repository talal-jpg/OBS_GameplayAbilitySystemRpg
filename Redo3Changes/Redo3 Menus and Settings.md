↑ [[Redo3 Changes Index]]

# Menus and Settings

AuraRedo3 · redo3 · 9c04634..4ff6078 · 2026-10-04 to 2026-11-28

The front end is everything around the game itself: the main menu map `MM_MainMenu` (the Game Default Map), where `BP_MM_MainMenu` puts a menu widget on screen; the online sessions it hosts, finds and joins through `UMultiplayerSessionsSubsystem` (Steam is the `DefaultPlatformService`; the EOS plugins are enabled too); the Esc menu in game; and the Options screen with its saved settings and rebindable keys.

It changed in three rounds. In October 2026 the existing `UMainMenu2` got a graffiti look: a C++ hover effect on its buttons, graffiti button materials, a UI material library, the Bomr font, a halftone material and a mech splash image. Then on 2026-10-30 Talal asked for a complete menu system like the Far Far West main menu, with all its options, as a new `MainMenu3` class that keeps the widget-switcher convention and may improve the sessions subsystem. Talal then asked for mock-ups of every screen and finally for all widgets to be built and hooked up in the style of the Persona 5 menus, with yellow in place of red. The C++ came as PR #2 (`c4b51bd` to `477dba4`); the widgets, fonts, sound classes and input hook-up were built on Talal's PC the same day and committed in the 2026-11-15 batch (`5d2fd5b`, `d11e55a`).

A third round came with the airship's team match: PR #20 ("Airship round 2 part B: lanes, teams, ship lives, in-level lobby", merged 2026-11-28 as `88ce97f`), written by the [[Redo3 Threads#Set up Blender MCP and model airship|Set up Blender MCP and model airship]] thread. Three of its commits, `1853bc6`, `53d7a06` and `4ff6078`, turned the Create Session Rules box into a team mode picker, added a Ship Lives box, and made hosting send the rules to the game as URL options and start it in the in-level lobby ([[Redo3 Matches and Lobby]]). The host's pause menu gained Start match and Restart match (or Back to lobby) buttons, built at runtime as copies of the Resume row. The sessions subsystem now ends and restarts the online session with each match and advertises whether the host is in the lobby or in a match, which the browse rows show as IN LOBBY or IN MATCH. See [[#Team match options]].

State now: `MM_MainMenu` opens `WBP_MainMenu3`, Esc opens `WBP_PauseMenu3` in game, and both share `WBP_SettingsMenu3`. The test pass found every screen working, with four small layout bugs and a Render Scale value showing 0%. The planned style pass (the extra UI materials and the ransom-letter headings) was never built, because Talal paused the thread ("Just wait for now stop testing"). `UMainMenu2` and `WBP_MainMenu2` are still in the project and still work. The PR #20 menu changes build and the `as_72` script added the Ship Lives row, but the menu end to end (main menu, Host, lobby panel, LEAVE), the host leaving or crashing, Play Solo then Open Lobby, and the seamless return between two packaged Steam machines were left for Talal to test (`Docs/Airship/round2/RESULTS_B.md` section 6).

## Mind map

```mermaid
mindmap
  root((Menus and settings))
    Asks and history
      Asks
        A Far Far West style menu
        MainMenu3 with a widget switcher
        Mock-ups of every screen
        Persona 5 look in yellow
        Team mode, lives and lobby
      How it changed
        Graffiti MainMenu2, October
        Sessions include fix, 10-08
        PR 2, MainMenu3, 10-30
        Widgets built on the PC, 10-30
        Pushed in the 11-15 batch
        PR 20, team match, 11-25 to 11-28
    Front end
      Main menu map
        MM_MainMenu and BP_MM_MainMenu
        MenuSetup and UI-only input
        Title, then Home
      MainMenu2 graffiti
        Spring scale and hover kick
        Rest tilt and wobble
        Graffiti MIs and UIMaterialLab
        Bomr font and halftone
      MainMenu3 panels
        Create Session
        Browse Sessions and quick join
        Join with a 6 letter code
        Busy and Confirm overlays
        Credits and Quit
        Back stack and waiting flags
      Session rows
        Lobby, host, players, ping
        Ping colours at 60 and 120 ms
        IN LOBBY or IN MATCH
    In game
      Pause menu
        IA_Pause, Escape or Start
        Nothing pauses
        Resume, Options, Leave, Quit
      Current Session tab
        Code, copy and invite
        Privacy changed in place
        Open Lobby from solo
        Player rows every second
      Kick and ban
        KickPlayer and ClientWasKicked
        Bans until the next lobby
        PreLogin refuses banned and full
        Host leaving kicks everyone
      Match buttons
        Host only, cloned from Resume
        Start match
        Restart match
        Back to lobby
    Options and sessions
      Options
        Five tabs, LB and RB
        Applies at once
        Display confirm, 15 s
        Reset tab
      Saved settings
        21 values in GameUserSettings
        Volumes through a sound mix
        Gamma, Lumen, anti-aliasing
        FOV, shake, flashes, UI scale
        Settings subsystem at startup
      Key rebinding
        Enhanced Input user settings
        One row per mapping
        Two keyboard keys and a gamepad key
        IA_Pause not rebindable
      Sessions subsystem
        Quick join, cancel, code lookup
        Host settings updated in place
        Disconnect reasons for the menu
        Start guard and EndSession
        AdvertiseMatch and InMatch
      Team match options
        Rules box picks the team mode
        1v1 and 2v2 lock Max Players
        Ship Lives box
        Teams, ShipLives, Swarm, Players, Lobby
        Lobby panel above the HUD
    Classes and threads
      Classes
        UMainMenu2 and UMainMenu3
        USessionEntry3
        UPauseMenu3 and USessionPlayerRow3
        USettingsMenu3 and UKeyBindingRow3
        UMyGameUserSettings
        UMySettingsSubsystem and UMyMenuSettings
        UMultiplayerSessionsSubsystem
        FAuraMenuButtonFX
      Threads
        Build full main menu system
        Airship thread, PR B
        Push local changes to GitHub
        Commit and push current state
        Hex minimap thread, 8dd75d0
        Grapple swing thread, include fix
        Open airship PR B
      Where it lives
        EOS folder
        UI Settings folder
        Menu3 widgets and fonts
        Config ini sections
    Look, files and limits
      Look
        Yellow FFD400 on ink
        Seven OFL font families
        M_UI_Slab and its MIs
        Shared button effect
      Files
        Main Menu 3 Look
        Main Menu 3 setup guide
        MainMenu3_Style.md
        PR B specs and results
      Open items
        Four layout bugs
        Render Scale shows 0%
        Style pass never built
        GI and reflection pinned
        Font licences not staged
        Online status not reset
        PR 20 flows not run by hand
        Lobby lists from C++ defaults
```

## How it works

```mermaid
flowchart TD
  MAP["MM_MainMenu: BP_MM_MainMenu"] -- "MenuSetup" --> MM3["WBP_MainMenu3 (UMainMenu3)"]
  MM3 --> TITLE["TitlePanel: press any key"]
  TITLE --> HOME["HomePanel"]
  HOME --> HOST["HostPanel: Create Session"]
  HOME --> BROWSE["BrowsePanel: Browse Sessions"]
  BROWSE --> CODE["CodePanel: Join with Code"]
  HOME --> OPT["OptionsPanel: WBP_SettingsMenu3"]
  HOST -- "CreateSessionWithSettings" --> MSS["UMultiplayerSessionsSubsystem"]
  BROWSE -- "FindSessionsFiltered, QuickJoin" --> MSS
  CODE -- "LookupSessionByCode, then JoinCachedSession" --> MSS
  MSS -- "create done: ServerTravel to the lobby map with ?listen, the match options and ?Lobby=1" --> LOBBY["In-level lobby: see Matches and Lobby"]
  LOBBY -- "host presses START: the match starts in the same map" --> GAME["Game map"]
  MSS -- "join done: TravelToJoinedSession" --> GAME
  HOST -- "Play Solo: open the lobby map with ?listen and the match options, no session, no lobby" --> GAME
  GAME --> PC["AMyPlayerController2: IA_Pause"]
  PC -- "TogglePauseMenu" --> PM["WBP_PauseMenu3 (UPauseMenu3)"]
  PM -- "host only: Start match, Restart match, Back to lobby" --> GM["AMyGameMode on the host"]
  GM -- "StartSession, EndSession, AdvertiseMatch" --> MSS
  PM --> SESS["SessionPanel: code, privacy, players"]
  PM --> OPT
  OPT -- "every change applies at once" --> GUS["UMyGameUserSettings: GameUserSettings.ini"]
  OPT -- "key rows" --> EIS["Enhanced Input user settings"]
  GUS -- "read by Rotate and the camera ticks" --> PC
  SUB["UMySettingsSubsystem"] -- "apply at startup and per map" --> GUS
```

1. **Main menu map.** `MM_MainMenu` is the Game Default Map in `DefaultEngine.ini`. Since `d11e55a`, `BP_MM_MainMenu` creates `WBP_MainMenu3` and calls `MenuSetup` (per the thread, `MenuSetup(4, "FreeForAll", "/Game/Maps/StartupMap")`). `MenuSetup` has the same signature as `UMainMenu2::MenuSetup`, stores the lobby path with `?listen`, seeds the Create Session settings (new lobbies start Friends Only, difficulty `DefaultDifficulty` 1, the first rule set), switches to UI-only input, binds the subsystem delegates once, and shows a pending disconnect reason if there is one, else the title screen.
2. **Title and Home.** The title panel pulses `PressAnyKeyText` (opacity `0.55 + 0.45 * sin(3t)`) until any key or mouse click. Home holds Create Session, Browse Sessions, Tutorial (hidden while `TutorialMapPath` is empty), Options, Credits and Quit. Without the online service, Browse Sessions and Start Lobby are disabled and `OnlineStatusText` turns red.
3. **Hosting.** Start Lobby reads the Create Session widgets into `PendingHostSettings` and calls `CreateSessionWithSettings`. On success the menu calls `ServerTravel` to the lobby path. Since PR #20 the path carries the match options (`?Teams`, `?ShipLives`, `?Swarm`, `?Players`) and, while `UMyMatchSettings::bLobbyWhenHosting` is on (the default), `?Lobby=1`, so the hosted game starts in the in-level lobby. Play Solo reads the same boxes and opens the lobby map as a listen server with `?Players=1`, no lobby and no online session; the pause menu can open it to others later.
4. **Finding and joining.** Browse calls the filtered search, quick join picks a lobby for you, and Join with Code looks a 6-character code up first and asks "Join lobby?" before joining. A successful join calls `TravelToJoinedSession`.
5. **In game.** `AMyPlayerController2` binds `IA_Pause` (Escape and Gamepad Special Right) to `TogglePauseMenu`, which creates `PauseMenuClass` once and opens or closes it. The game keeps running underneath. In the in-level lobby, while the pause menu is closed, the same key opens and closes the lobby panel instead (`53d7a06`). In a match the host's pause menu also starts, restarts or ends the match through `AMyGameMode`, which starts, ends and re-advertises the online session.
6. **Options.** `WBP_SettingsMenu3` is the Options panel of both menus. Every control applies the moment it changes; window mode and resolution ask "Keep these display settings?" and revert after a countdown. Closing saves `GameUserSettings.ini` and, if they changed, the key bindings.
7. **Applying settings without a menu.** `UMySettingsSubsystem` applies the rendering and accessibility settings when the game instance starts and the volumes for every map it loads. `AMyPlayerController2` reads look sensitivity, invert, field of view, screen shake, screen flashes and damage numbers from `UMyGameUserSettings` while playing.

## Class structure

The four diagrams show the menu and settings classes and the game classes they reach: the main menus and the shared button effect; the pause menu, its player rows and the host's match buttons; Options and the saved settings; and the sessions subsystem with its types. Access on the C++ classes is as in the headers: + public, # protected, - private. Every Menu3 widget is a `UMyUserWidget` (Aura's `UUserWidget` with a widget controller slot, which these menus do not use) and binds its parts with `BindWidgetOptional`, so a Widget Blueprint may leave any of them out.

### The main menus and the shared button effect

```mermaid
classDiagram
  direction TB
  class UUserWidget {
    <<engine>>
  }
  class UMyUserWidget {
    +UObject* MyWidgetController
    +SetWidgetController(InWidgetController)
  }
  class UMainMenu2 {
    #float GraffitiHoverScale = 1.08
    #float GraffitiRestTilt = 3
    #FLinearColor GraffitiHoverTextColor
    -TArray~FGraffitiButtonFX~ GraffitiButtons
    -UMultiplayerSessionsSubsystem* MultiplayerSessionsSubsystem
    +MenuSetup(NumberOfPublicConnections, TypeOfMatch, LobbyPath)
    -SetupGraffitiButtons()
    -TickGraffitiButtons(DeltaTime)
  }
  class UMainMenu3 {
    #FAuraMenuButtonFXSettings ButtonFX
    #TArray~FString~ RuleSets
    #TArray~int32~ ShipLivesChoices
    #TSubclassOf~USessionEntry3~ SessionEntryClass
    -UWidgetSwitcher* MenuSwitcher
    -TArray~UWidget*~ PanelHistory
    -USettingsMenu3* OptionsMenu
    -UMultiplayerSessionsSubsystem* MultiplayerSessionsSubsystem
    -FAuraHostSettings PendingHostSettings
    -EMainMenu3QueuedSearch QueuedSearch
    +MenuSetup(NumberOfPublicConnections, TypeOfMatch, LobbyPath)
    +JoinLobbyByIndex(ResultIndex)
    +static GetTeamModeForRuleSet(RuleSet) EMyTeamMode
    +static GetDefaultRuleSets()
    -ShowPanel(PanelToShow)
    -ReadHostSettingsFromWidgets()
    -BuildMatchOptions(bPlaySolo) FString
  }
  class USessionEntry3 {
    #int32 GoodPingMs = 60
    #int32 OkPingMs = 120
    -UMainMenu3* OwningMenu
    -FAuraSessionInfo SessionInfo
    +Setup(InOwningMenu, Info)
    #OnSessionInfoSet(Info)
  }
  class FAuraMenuButtonFX {
    -TArray~FButtonState~ Buttons
    -FAuraMenuButtonFXSettings Settings
    +Setup(WidgetTree, InSettings)
    +Tick(DeltaTime)
    +Reset()
  }
  class FAuraMenuButtonFXSettings {
    <<USTRUCT>>
    +float HoverScale = 1.08
    +float HoverKick = 2.5
    +float RestTilt = 3
    +float Wobble = 2.2
    +FLinearColor HoverTextColor
  }
  class AuraMenu {
    <<namespace>>
    +FocusFirstControl(Root) bool
    +IsBackKey(Key, bIncludeStart) bool
  }
  UUserWidget <|-- UMyUserWidget
  UMyUserWidget <|-- UMainMenu2
  UMyUserWidget <|-- UMainMenu3
  UMyUserWidget <|-- USessionEntry3
  UMainMenu3 o-- USessionEntry3 : one row per lobby
  UMainMenu3 *-- FAuraMenuButtonFX : ButtonFXState
  FAuraMenuButtonFX *-- FAuraMenuButtonFXSettings
  UMainMenu3 ..> AuraMenu : back key, focus
```

### The pause menu, its player rows and the host's match buttons

```mermaid
classDiagram
  direction TB
  class AMyPlayerController2 {
    +UInputAction* IA_Pause
    +TSubclassOf~UPauseMenu3~ PauseMenuClass
    -UPauseMenu3* PauseMenu
    +TogglePauseMenu()
    +OpenPauseMenu()
    +OpenLeaveSessionConfirm()
    +ClientWasKicked_Implementation(KickReason)
    -EnsurePauseMenu() bool
  }
  class UPauseMenu3 {
    On UMyUserWidget
    #FString MainMenuMapPath
    #FAuraHostSettings OpenLobbySettings
    #TSubclassOf~USessionPlayerRow3~ PlayerRowClass
    #float SessionRefreshSeconds = 1
    #FText KickReason
    #FText HostLeftReason
    -TArray~USessionPlayerRow3*~ PlayerRows
    -FPauseMenu3MatchRow StartMatchRow
    -FPauseMenu3MatchRow RestartMatchRow
    -EPauseMenu3ConfirmAction PendingConfirmAction
    -TWeakObjectPtr~AMyGameState~ MatchGameState
    +OpenMenu()
    +CloseMenu()
    +RequestLeaveSession()
    +RequestKick(PlayerState, bBan)
    -SetupMatchButtons()
    -RefreshMatchButtons()
    -GetHostMatchGameMode() AMyGameMode
    -SendClientsHostLeft()
  }
  class USessionPlayerRow3 {
    On UMyUserWidget
    -UPauseMenu3* OwningMenu
    -TWeakObjectPtr~APlayerState~ PlayerState
    +Setup(OwningMenu, PlayerState, bHost, bLocal, bCanModerate)
    +Refresh()
    -KickButtonClicked()
    -BanButtonClicked()
  }
  class FPauseMenu3MatchRow {
    +TWeakObjectPtr~UWidget~ Row
    +ESlateVisibility ShownVisibility
  }
  class AMyGameMode {
    +IsMatchOn() bool
    +RequestStartMatch()
    +RestartMatch()
    +WillReturnToLobby() bool
    +ReturnToLobby()
  }
  AMyPlayerController2 *-- UPauseMenu3 : PauseMenu, made once
  UPauseMenu3 o-- USessionPlayerRow3 : PlayerRows
  UPauseMenu3 *-- FPauseMenu3MatchRow : Start and Restart rows
  UPauseMenu3 ..> AMyGameMode : host only
```

### Options and the saved settings

```mermaid
classDiagram
  direction TB
  class USettingsMenu3 {
    On UMyUserWidget
    #float DisplayConfirmSeconds = 15
    #TArray~int32~ FrameRateLimits
    #TSubclassOf~UKeyBindingRow3~ KeyBindingRowClass
    +FOnSettingsMenu3Closed OnClosed
    -TArray~UKeyBindingRow3*~ KeyBindingRows
    -bool bDisplayConfirmPending
    +OpenSettings()
    +CloseSettings()
    +RebindKey(MappingName, KeySlot, NewKey)
    +ResetKeyRow(MappingName)
    -RebuildKeyBindingRows()
    -StartDisplayConfirm()
    -EndDisplayConfirm(bKeep)
    -FlushPendingApplies()
  }
  class UKeyBindingRow3 {
    On UMyUserWidget
    -USettingsMenu3* OwningMenu
    -FName MappingName
    -UInputKeySelector* PrimaryKeySelector
    -UInputKeySelector* SecondaryKeySelector
    -UInputKeySelector* GamepadKeySelector
    +Setup(InOwningMenu, InMappingName, InDisplayName, InCategory)
    +Refresh(Row)
  }
  class UMyGameUserSettings {
    On UGameUserSettings, Config GameUserSettings
    #float MasterVolume = 1
    #float Gamma = 2.2
    #float LookSensitivity = 1
    #float FieldOfView = 90
    #EAuraColorBlindMode ColorBlindMode
    #float UIScale = 1
    +FOnAuraSettingsChangedSignature OnAuraSettingsChanged
    +static GetMyGameUserSettings()
    +ResetGroupToDefaults(Group)
    +ApplyAudioSettings(WorldContextObject)
    +ApplyRenderingAndAccessibilitySettings()
  }
  class UMySettingsSubsystem {
    On UGameInstanceSubsystem
    +Initialize(Collection)
    -HandleWorldInitializedActors(Params)
  }
  class UMyMenuSettings {
    On UDeveloperSettings, Config Game
    +TSoftObjectPtr~USoundMix~ VolumeSoundMix
    +TSoftObjectPtr~USoundClass~ MasterSoundClass
    +RebindableMappingContexts
  }
  class UEnhancedInputUserSettings {
    <<engine>>
    +RegisterInputMappingContext(IMC)
    +GetActiveKeyProfile()
    +MapPlayerKey(Args, FailureReason)
    +ResetAllPlayerKeysInRow(Args, FailureReason)
    +ApplySettings()
  }
  USettingsMenu3 o-- UKeyBindingRow3 : one row per mapping
  USettingsMenu3 ..> UMyGameUserSettings : applies and saves
  USettingsMenu3 ..> UEnhancedInputUserSettings : rebinds
  USettingsMenu3 ..> UMyMenuSettings : contexts to list
  UMySettingsSubsystem ..> UMyGameUserSettings : startup and each map
  UMyGameUserSettings ..> UMyMenuSettings : sound mix and classes
```

### The sessions subsystem and its types

```mermaid
classDiagram
  direction TB
  class UGameInstanceSubsystem {
    <<engine>>
  }
  class UMultiplayerSessionsSubsystem {
    -TArray~FOnlineSessionSearchResult~ CachedResults
    -TSet~FString~ BannedPlayerIds
    -FString PendingMenuMessage
    -bool bStartSessionAfterEnd
    +FMultiplayerOnSessionsFound MultiplayerOnSessionsFound
    +CreateSessionWithSettings(HostSettings)
    +FindSessionsFiltered(Filter)
    +QuickJoin(Filter)
    +CancelFindSessions()
    +LookupSessionByCode(JoinCode)
    +JoinCachedSession(ResultIndex)
    +UpdateHostSettings(HostSettings)
    +StartSession()
    +EndSession()
    +AdvertiseMatch(TeamMode, Difficulty, MaxPlayers, bInMatch)
    +KickPlayer(Player, Reason, bBan) bool
    +CheckJoinAllowed(PlayerId, NumPlayersInGame) FString
    +NotifyKicked(Reason)
    +ConsumePendingMenuMessage() FString
    +LeaveSessionAndOpenLevel(LevelPath)
  }
  class FAuraHostSettings {
    <<USTRUCT>>
    +int32 NumPublicConnections = 4
    +EAuraSessionPrivacy Privacy
    +int32 Difficulty = 1
    +FString Rules
    +FString JoinCode
    +FString LobbyName
    +bool bAllowJoinInProgress = true
    +bool bInMatch = false
  }
  class FAuraSessionFilter {
    <<USTRUCT>>
    +EAuraSearchDistance Distance
    +int32 Difficulty = -1
    +FString Rules
    +FString JoinCode
    +bool bOnlyJoinable = true
  }
  class FAuraSessionInfo {
    <<USTRUCT>>
    +FString HostName
    +FString LobbyName
    +FString Rules
    +int32 PingInMs
    +int32 OpenSlots
    +int32 ResultIndex
    +bool bInMatch
  }
  class AuraSessionKeys {
    <<namespace>>
    GameName, MatchType, JoinCode
    Difficulty, Rules, Listed
    LobbyName, InMatch
  }
  class AMyGameMode {
    +PreLogin(Options, Address, UniqueId, ErrorMessage)
    -StartSessionIfHost()
    -EndSessionIfHost()
    -AdvertiseIfHosting(bInMatch)
  }
  class AGameSession {
    <<engine>>
    +KickPlayer(KickedPlayer, KickReason) bool
  }
  UGameInstanceSubsystem <|-- UMultiplayerSessionsSubsystem
  UMultiplayerSessionsSubsystem ..> FAuraHostSettings : hosts with
  UMultiplayerSessionsSubsystem ..> FAuraSessionFilter : searches with
  UMultiplayerSessionsSubsystem ..> FAuraSessionInfo : reports
  UMultiplayerSessionsSubsystem ..> AuraSessionKeys : advertised keys
  AMyGameMode ..> UMultiplayerSessionsSubsystem : join check, start, end, advert
  UMultiplayerSessionsSubsystem ..> AGameSession : KickPlayer
```

| Class | Built on | File | What it does here |
|---|---|---|---|
| `UMainMenu2` | `UMyUserWidget` | `EOS/MainMenu2.h` | The baseline Host and Join menu, 29 bindings. `9c04634` added the graffiti hover effect: the nested `FGraffitiButtonFX`, `SetupGraffitiButtons`, `TickGraffitiButtons` and five `Graffiti*` settings |
| `UMainMenu3` | `UMyUserWidget` | `EOS/MainMenu3.h` | The new front end (PR #2): nine panels on `MenuSwitcher`, a back stack, waiting flags, a queued search (`EMainMenu3QueuedSearch`) and a Confirm overlay (`EMainMenu3ConfirmAction`: Quit or JoinLobby); 57 bindings, 58 with `ShipLivesComboBox`. PR #20 added the team mode rule sets, the Ship Lives box, `BuildMatchOptions` and the static lists the lobby panel reads |
| `USessionEntry3` | `UMyUserWidget` | `EOS/SessionEntry3.h` | One browse row, 8 bindings; its Join button calls `UMainMenu3::JoinLobbyByIndex`. Shows IN LOBBY or IN MATCH since `53d7a06` |
| `UPauseMenu3` | `UMyUserWidget` | `EOS/PauseMenu3.h` | The Esc menu with the Current Session tab, Open Lobby, kick, ban and leave; 29 bindings (27 in PR #2, then `StartMatchButton` and `RestartMatchButton` in PR #20) and the host's match rows |
| `USessionPlayerRow3` | `UMyUserWidget` | `EOS/SessionPlayerRow3.h` | One player in the Current Session list, 7 bindings; Profile, Kick and Ban call back into the pause menu |
| `FPauseMenu3MatchRow`, `EPauseMenu3ConfirmAction` | struct, enum | `EOS/PauseMenu3.h` | A match button's row, shown and hidden as one (PR #20). The confirm's action: LeaveSession, QuitGame, KickPlayer, BanPlayer, RestartMatch (`1853bc6`) and ReturnToLobby (`53d7a06`) |
| `USettingsMenu3` | `UMyUserWidget` | `UI/Settings/SettingsMenu3.h` | The Options screen of both menus: five tabs, 71 bindings, the display confirm countdown and the key rows |
| `UKeyBindingRow3` | `UMyUserWidget` | `UI/Settings/KeyBindingRow3.h` | One rebindable mapping: two keyboard and mouse selectors, one gamepad selector and a reset button, 6 bindings |
| `UMyGameUserSettings` | `UGameUserSettings` | `UI/Settings/MyGameUserSettings.h` | 21 `Config` values in `GameUserSettings.ini` for audio, video extras, controls, gameplay and accessibility, with the enums `EAuraVolumeChannel`, `EAuraAntiAliasingMethod`, `EAuraColorBlindMode` and `EAuraSettingsGroup`, and the `OnAuraSettingsChanged` event |
| `UMySettingsSubsystem` | `UGameInstanceSubsystem` | `UI/Settings/MySettingsSubsystem.h` | Applies the saved rendering and accessibility values at startup and the volumes in each world its game instance loads |
| `UMyMenuSettings` | `UDeveloperSettings` | `UI/Settings/MyMenuSettings.h` | Project Settings > Game > Aura Menu: the volume sound mix, five sound classes and the rebindable mapping contexts |
| `FAuraMenuButtonFX`, `FAuraMenuButtonFXSettings`, `AuraMenu` | plain class, `USTRUCT`, namespace | `EOS/MenuButtonFX.h` | The hover effect each Menu3 widget owns as `ButtonFXState`, its settings (the `ButtonFX` property), and the focus and back key helpers |
| `UMultiplayerSessionsSubsystem` | `UGameInstanceSubsystem` | `EOS/MultiplayerSessionsSubsystem.h` | Existed at the baseline. `0060049` added the missing `OnlineSessionSettings.h` include; PR #2 added quick join, cancel, code lookup, host updates, moderation and disconnect reasons; PR #20 added the start guard, `EndSession` and `AdvertiseMatch` |
| `FAuraHostSettings`, `FAuraSessionFilter`, `FAuraSessionInfo`, `AuraSessionKeys` | `USTRUCT`, namespace | `EOS/MultiplayerSessionTypes.h` | What a host offers, what a search asks for, and what a found session shows. `LobbyName` and `bAllowJoinInProgress` are from PR #2, `InMatch` and `bInMatch` from `53d7a06`; the enums `EAuraSessionPrivacy` (Public, FriendsOnly, CodeOnly) and `EAuraSearchDistance` (Close to Worldwide) are unchanged |
| `AMyGameMode` | `AGameModeBase` | `MyGameMode.h` | `PreLogin` refuses banned players and full lobbies (PR #2). The match buttons' `RequestStartMatch`, `RestartMatch` and `ReturnToLobby`, and the session start, end and advert, came with the team match (PR #20) |
| `AMyPlayerController2` | `APlayerController` | `PlayerInput/MyPlayerController2.h` | `IA_Pause`, `PauseMenuClass`, `TogglePauseMenu`, `ClientWasKicked` and the reads of the gameplay settings (PR #2); `OpenPauseMenu`, `IsPauseMenuOpen` and `OpenLeaveSessionConfirm` for the lobby panel (`53d7a06`) |
| `AMyHUD` | `AHUD` | `UI/MyHUD.h` | `AddLobbyWidget` puts the lobby panel in the viewport layer at Z order 5 (`4ff6078`) |
| `WBP_MainMenu3`, `WBP_PauseMenu3`, `WBP_SettingsMenu3`, `WBP_SessionEntry3`, `WBP_SessionPlayerRow3`, `WBP_KeyBindingRow3`, `WBP_OptionRow`, `WBP_Lobby3`, `WBP_LobbyPlayerRow3` | Widget Blueprints | `/Game/Level/UI/UserWidgets/MainMenu/Menu3/` | The built screens, each parented to its C++ class (`d11e55a`); the two lobby widgets came in `4ff6078` |

`EnsurePauseMenu` creates the pause menu the first time Esc is pressed, so a map without a `PauseMenuClass` simply has no pause menu. `FAuraMenuButtonFX` is MainMenu2's `FGraffitiButtonFX` pulled out into its own file, so `UMainMenu3`, `UPauseMenu3` and `USettingsMenu3` each own one and tick it themselves; the row widgets do not. The lobby panel's own classes (`UMyLobbyWidget`, `UMyLobbyPlayerRow`, `IMyLobbyPanel`) are on [[Redo3 Matches and Lobby]].

## MainMenu2 graffiti restyle

`UMainMenu2` (`Source/Aura/Public/EOS/MainMenu2.h`) is the Host/Join menu that existed at the baseline: privacy modes, join codes, Steam invites and a filtered browse list, on one `UWidgetSwitcher` with `BindWidgetOptional` widgets. Its function flow is in Talal's note [[MultiplayerMenu2]].

`9c04634` (Talal's own commit) gave it the "graffiti hover juice" in C++:

- `NativeConstruct` calls `SetupGraffitiButtons`, which walks the widget tree. Every `UButton` whose parent panel also holds an `Image` named `Graffiti_*` takes part; the last `TextBlock` sibling is its label. Each gets a "hand placed" rest tilt of `sin(Index * 2.3 + 0.7) * GraffitiRestTilt`, alternating left and right.
- `NativeTick` calls `TickGraffitiButtons`. Hover eases with `FInterpTo` at speed 12 and press at speed 30. A damped spring (stiffness 260, damping 14, time step capped at 1/30 s) drives the scale, with an extra kick the moment the cursor arrives. Hovered buttons lean into a sine wobble with a 2.5 px Perlin jitter, move (10, -4) px and shear by -8; pressed buttons squash. The image's `Hovered` material parameter (`M_UI_Button`) follows the hover value, and the label fades to `GraffitiHoverTextColor` with its shadow going from black to white.

The settings sit in the `Aura|Menu|Graffiti` category of the widget's Class Defaults:

| Setting | Default |
|---|---|
| `GraffitiHoverScale` | 1.08 |
| `GraffitiHoverKick` | 2.5 |
| `GraffitiRestTilt` | 3 degrees |
| `GraffitiWobble` | 2.2 degrees |
| `GraffitiHoverTextColor` | linear (0.02, 0.02, 0.03, 1) |

Assets, all binary and known only from their names and the commit messages:

- `9c04634`: `GraffitiUI/MI_GraffitiBtn_Cyan`, `_Lime`, `_Orange`, `_Pink`, `_Yellow` and `MI_GraffitiWall`; a UI material library under `MainMenu/UIMaterialLab/` (material functions for SDF shapes, masks, patterns such as halftone, hexagon tiling and Truchet, distortions, time and utilities; demo pages `1_MaterialLab_Transforms` to `9_MaterialLab_Applications`; component widgets such as `WBP_HalftoneMenu`; `M_UI_Button`; Permanent Marker and Roboto fonts); example UI materials under `MainMenu/Materials/` (transforms, gradients, time, shapes, masks, patterns, UV distortion, utilities); `2_HexagonalTiling/M_UI_HexagonalTiling`; an updated `WBP_MainMenu2` and a `WBP_MainMenu2_Backup`.
- `e7a2588`: the graffiti MIs and `WBP_MainMenu2` updated, and `M_UI_Button` moved into `GraffitiUI/` (the old folder keeps `M_UI_Button_Backup`).
- `8dd75d0`: the Bomr font (`Bomr`, `Bomr_Font`), `M_UI_Halftone` and the splash image `minimalSplashScreenMech_1`, used in `WBP_MainMenu2`.

## MainMenu3 front end

`UMainMenu3` (`Source/Aura/Public/EOS/MainMenu3.h`, a `UMyUserWidget`) keeps MainMenu2's convention: one `UWidgetSwitcher` called `MenuSwitcher` with a panel per screen, every widget bound with `BindWidgetOptional` (57 of them, 58 since `ShipLivesComboBox` in `1853bc6`), and a visibility fallback when there is no switcher. Panels: `TitlePanel`, `HomePanel`, `HostPanel`, `BrowsePanel`, `CodePanel`, `BusyPanel`, `ConfirmPanel`, `OptionsPanel` (or the `OptionsMenu` widget itself) and `CreditsPanel`.

- **Back stack.** `ShowPanel` pushes onto `PanelHistory`; Esc, gamepad B or Circle (`AuraMenu::IsBackKey`) go back. Busy and Confirm are overlays and never go on the stack, so closing them returns to the screen that opened them.
- **Waiting flags.** `bAwaitingCodeLookup`, `bAwaitingQuickJoin`, `bAwaitingJoin` and `bAwaitingCreate` make the menu ignore subsystem broadcasts meant for another flow. A search asked for while a browse refresh is still running is queued (`EMainMenu3QueuedSearch`) and starts when the refresh reports back.
- **Browse.** Filters `DistanceComboBox`, `DifficultyFilterComboBox`, `RulesFilterComboBox` and `ShowFullLobbiesCheckBox` build an `FAuraSessionFilter`. Rows are `SessionEntryClass` (`USessionEntry3`). `OnLobbyListUpdated` is a Blueprint hook for re-skinning the list. A code lookup replaces the subsystem's cached results that the rows join by index, so the list is cleared and searched again when Browse is shown (`bBrowseListStale`, a review fix in `14ed4e1`).
- **Join with Code.** The text box is sanitised to upper case, the code alphabet and at most `JoinCodeLength` (6) characters; Confirm only works with a complete code. The lookup result opens a Confirm with lobby name, host, players, difficulty and ping, or a "Lobby not found" or "Lobby full" message.
- **Credits** scroll by themselves at `CreditsScrollSpeed`, rest 3 s at the bottom, then start again. **Quit** asks first.
- **Disconnect reasons.** `MenuSetup` calls `ConsumePendingMenuMessage` and shows the reason once in a "Disconnected" message (lost connection, kicked, banned, host left).

| Setting | Default | Effect |
|---|---|---|
| `bShowTitleScreen` | true | Off, or no `TitlePanel`, goes straight to Home |
| `TutorialMapPath` | empty | Map the Tutorial button opens offline; empty hides the button |
| `DifficultyNames` | Easy, Normal, Hard, Very Hard, Nightmare | Index is the Difficulty stored on the session |
| `DefaultDifficulty` | 1 | Difficulty a new lobby starts on |
| `RuleSets` | Auto teams, 1v1, 2v2, Practice (was Default before `1853bc6`) | Offered when hosting and filtering; the first is the default. Each one is a team mode, advertised as the session's Rules and sent as the `Teams` option; 1v1 and 2v2 set Max Players to 2 and 4 and lock it |
| `MaxPlayerChoices` | 1, 2, 3, 4 | Max Players box; `MenuSetup`'s count is preselected |
| `ShipLivesChoices` | 1, 2, 3, 5, 9 | Ship Lives box (`1853bc6`); the choice nearest `UMyMatchSettings` `DefaultRules.ShipLives` (3) is preselected |
| `CreditsScrollSpeed` | 40 px/s | Credits scroll speed |
| `ButtonFX` | `FAuraMenuButtonFXSettings` defaults | Hover effect tuning |

`USessionEntry3` shows `LobbyNameText`, `HostNameText`, `PlayersText`, `PingText`, `DifficultyText`, `RulesText` (since `53d7a06` the rule set followed by IN LOBBY or IN MATCH), a `FullBadge` and `JoinEntryButton`, which calls `UMainMenu3::JoinLobbyByIndex`. Ping is green up to `GoodPingMs` (60), yellow up to `OkPingMs` (120) and red above. `OnSessionInfoSet` is a Blueprint restyle hook.

## Pause menu and Current Session

`UPauseMenu3` (`Source/Aura/Public/EOS/PauseMenu3.h`) is the in-game Esc menu: Resume, Current Session, Options, Leave Session and Quit Game (plus the host's match buttons since PR #20, see [[#Pause menu match buttons]]), on a `MenuSwitcher` with `PauseHomePanel`, `SessionPanel`, `OptionsPanel` and `ConfirmPanel`. Nothing pauses: it is co-op. `OpenMenu` adds it to the viewport at Z order 50, flushes held keys and switches to UI input; `CloseMenu` saves open options and gives input back.

The Current Session tab is Far Far West's lobby tab:

- The join code (`SessionCodeText`) with `CopyCodeButton`, and `InviteFriendsButton` (Steam overlay).
- Privacy buttons. Only the host can change privacy, and the running lobby is changed in place through `UpdateHostSettings`, so the code and everyone in it stay.
- `OpenLobbyButton` for a solo game: `CreateSessionWithSettings` with `OpenLobbySettings` and the chosen privacy (`SelectedPrivacy`, default Friends Only), named "<nickname>'s lobby" when no name is set. No travel: the world already listens.
- The player list (`PlayerRowClass`, `USessionPlayerRow3`) with name, ping, host and you badges, and Profile, Kick and Ban buttons. Kick and Ban only show for the host and never on the host's own row. The tab re-reads players, pings and the session every `SessionRefreshSeconds` (1 s).

Leaving as host first kicks every client with `HostLeftReason` ("The host closed the lobby."), then `LeaveSessionAndOpenLevel` opens `MainMenuMapPath` (empty means the Game Default Map). `KickReason` and `BanReason` are the texts a removed player sees.

Kick and ban go through the server and back:

```mermaid
sequenceDiagram
  participant H as Host pause menu
  participant HS as Host sessions subsystem
  participant GS as AGameSession on the host
  participant GM as AMyGameMode on the host
  participant C as Kicked player controller
  participant CS as Client sessions subsystem
  H->>H: RequestKick, Confirm panel
  H->>HS: KickPlayer with BanReason and bBan, or KickReason
  Note over HS: a ban adds the player's unique id to BannedPlayerIds
  HS->>GS: KickPlayer Player, Reason
  GS->>C: ClientWasKicked Reason
  C->>CS: NotifyKicked Reason
  Note over CS: keeps the reason as the menu message, destroys the stale session
  C->>C: ReturnToMainMenu
  Note over C: MainMenu3 shows the reason once
  C->>GM: the banned player tries to join again
  GM->>HS: PreLogin calls CheckJoinAllowed
  HS-->>GM: You are banned from this lobby.
  GM-->>C: connection refused with that message
  Note over CS: HandleNetworkFailure keeps the refusal as the menu message
```

Bans last until this game instance hosts a new lobby (`CreateSessionWithSettings` calls `ClearBans`). `CheckJoinAllowed` also refuses anyone once `NumPublicConnections` players are in ("That lobby is full."), which covers players connecting by address.

## Options and saved settings

`USettingsMenu3` (`Source/Aura/Public/UI/Settings/SettingsMenu3.h`, 71 optional bindings) is placed as the Options panel of both menus. Its tabs follow the same convention: `SettingsSwitcher` with `VideoTab`, `AudioTab`, `ControlsTab`, `GameplayTab` and `AccessibilityTab`, each opened by its `*TabButton`, and LB / RB cycle the tabs. A tab missing from the layout no longer collapses the others (`14ed4e1`).

| Setting | Default | Effect |
|---|---|---|
| `DisplayConfirmSeconds` | 15 (min 3) | Seconds before an unconfirmed window mode or resolution change reverts |
| `FrameRateLimits` | 30, 60, 90, 120, 144, 165, 240, 0 | FPS limit choices; 0 is unlimited |
| `KeyBindingRowClass` | none | Row widget for the Controls tab |
| `ButtonFX` | `FAuraMenuButtonFXSettings` defaults | Hover effect tuning |

- `OpenSettings` fills every control from the saved settings and opens the first tab the layout has. `CloseSettings` reverts an unconfirmed display change, flushes pending applies, saves, and fires `OnClosed`.
- Reset Tab calls `UMyGameUserSettings::ResetGroupToDefaults`. On the Video tab that sets the desktop resolution, so the default mode is really applied and confirmed (`14ed4e1`).
- Video also has quality boxes for every scalability group, render scale, VSync, HDR, motion blur, Lumen, anti-aliasing method, gamma and Auto Detect.

`UMyGameUserSettings` (`Config = GameUserSettings`, set as `GameUserSettingsClassName` in `DefaultEngine.ini`) stores what `UGameUserSettings` does not:

| Group | Values (default, range) | How it is applied |
|---|---|---|
| Audio | Master, Music, Effects, Voice, Interface volume (1, 0 to 1); mute when unfocused (off) | `ApplyAudioSettings`: a class override per sound class in `VolumeSoundMix` (or a runtime mix), then `PushSoundMixModifier`. Master falls back to the default sound class |
| Video extras | Gamma (2.2, 1.4 to 3.2); motion blur (on); anti-aliasing (TSR); Lumen (on) | `GEngine->DisplayGamma`; `r.MotionBlurQuality` by post-process level; `r.Lumen.DiffuseIndirect.Allow` and `r.Lumen.Reflections.Allow` when the quality level is 2 or more; `r.AntiAliasingMethod` 0, 1, 2 or 4 |
| Controls | Look sensitivity (1, 0.1 to 5); invert Y and X (off) | Read in `AMyPlayerController2::Rotate` |
| Gameplay | Field of view (90, 70 to 120); show damage numbers (on) | FOV added to the pawn camera's own FOV as an offset from 90 (`TickFieldOfViewSetting`); damage numbers checked in `ShowDamageNumber` and `ShowDamageNumber_2` |
| Accessibility | Screen shake (on); screen flashes (on); colour blind mode (Off) and strength (10, 0 to 10); UI scale (1, 0.75 to 1.5); subtitles (on) | Shake turns the camera shake modifier off; flashes and shake also gate the hit impact flash and FOV kick; colour blind mode corrects (not simulates) through `SetColorVisionDeficiencyType`; UI scale writes `ApplicationScale` outside the editor only |

The rendering CVars are set with `ECVF_SetByGameSetting`, which outranks the scalability values. `UMySettingsSubsystem` applies the rendering and accessibility values in `Initialize` and the volumes on `FWorldDelegates::OnWorldInitializedActors` for each world of its own game instance, because a sound mix only lives as long as the world's audio state.

## Key rebinding and the pause input

- `DefaultInput.ini` turns on Enhanced Input user settings (`bEnableUserSettings=True`), and `AMyPlayerController2::SetupInputComponent` adds its mapping context with `bNotifyUserSettings`, so saved binds apply in game.
- `UMyMenuSettings` (Project Settings > Game > Aura Menu, saved to `DefaultGame.ini`) names the sound mix, the five sound classes and `RebindableMappingContexts`. Since `5d2fd5b` that is `/Game/Level/PlayerInput/IMC_PlayerMappings`, `SMix_MenuVolume`, and `SC_Master`, `SC_Music`, `SC_Effects`, `SC_Voice`, `SC_Interface` in `/Game/Level/Audio/`.
- `RebuildKeyBindingRows` registers each listed context with the user settings (the main menu has no gameplay controller that would), reads `GetActiveKeyProfile()` (`477dba4`; `GetCurrentKeyProfile` is deprecated), and makes one `UKeyBindingRow3` per mapping row, sorted by category, then by name. A row's name and category come from its first mapping, read with an iterator (`f2ddd92`, the clang fix).
- `UKeyBindingRow3` has two keyboard and mouse selectors and one gamepad selector (default slots First, Second, Third; `Refresh` sorts the row's mappings into keyboard and mouse or gamepad by their default key to find each selector's slot) and a reset button. `USettingsMenu3::RebindKey` calls `MapPlayerKey`, `ResetKeyRow` calls `ResetAllPlayerKeysInRow`, and both call `ApplySettings`. Failure reasons show in the hint text.
- `5d2fd5b` added `IA_Pause` (Escape, Gamepad Special Right) to `IMC_PlayerMappings` and gave the other mappings Player Mappable Key Settings with names and categories. Per the thread, Move was split into forward, back, left and right, and `IA_Pause` is not rebindable. `d11e55a` set `IA_Pause` and `PauseMenuClass = WBP_PauseMenu3` on `BP_MyPlayerController2`.

## Sessions subsystem changes

`c4b51bd` and `14ed4e1` added to `UMultiplayerSessionsSubsystem` without breaking `UMainMenu` and `UMainMenu2`:

| Function | What it does |
|---|---|
| `QuickJoin` | Filtered browse, then joins the open lobby with the most players, lowest ping breaking ties (the header comment says lowest ping; the code fills the fullest lobby first) |
| `CancelFindSessions` | Drops a running search; `MultiplayerOnFindSessionsCancelled` fires instead of the results. A cancelled Steam search that completes during the next search is ignored |
| `LookupSessionByCode` | Finds the lobby for a code without joining, so the menu can ask first |
| `UpdateHostSettings` | Host only: changes privacy, max players, lobby name, difficulty, rules and join in progress of the running session, keeping the code |
| `GetCurrentSessionInfo`, `GetCurrentHostSettings`, `IsInSession`, `IsHostingSession`, `IsSessionOwner` | Session state for the pause menu |
| `TravelToJoinedSession`, `LeaveSessionAndOpenLevel` | Travel after a join; destroy the session, then open a map |
| `KickPlayer`, `IsPlayerBanned`, `ClearBans`, `CheckJoinAllowed`, `NotifyKicked` | Host moderation and the `PreLogin` check |
| `ConsumePendingMenuMessage` | Why the last session ended, shown once by the main menu |
| `IsOnlineServiceAvailable`, `GetOnlineServiceName`, `GetLocalPlayerNickname`, `ShowFriendsUI`, `ShowPlayerProfile` | Online status line, friends and profile overlays |

Other behaviour:

- `JoinSession` now destroys a leftover session before joining instead of failing with AlreadyInSession, and an accepted invite travels by itself, so it also works in game with no menu open.
- `HandleNetworkFailure` and `HandleTravelFailure` destroy the stale session after a dropped connection or failed travel and store a readable reason. A listen server ignores its clients timing out.
- Unchanged from the baseline: join codes are 6 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no I, O, 0 or 1). Code Only lobbies are still advertised but carry `Listed = 0`, so only a code lookup shows them. Friends Only sets `bAllowJoinViaPresenceFriendsOnly`, which the Steam OSS turns into a friends-only lobby.
- Sessions still advertise and filter on `GameName = AuraRedo3`, as at the baseline (see [[MatchType set to AuraRedo3 , will filter on find with this and show that session]]). New keys and fields: `AuraSessionKeys::LobbyName`, `FAuraHostSettings::LobbyName` and `bAllowJoinInProgress`, `FAuraSessionInfo::LobbyName`, `Privacy` and `bAllowJoinInProgress`.
- `AMyGameMode::PreLogin` refuses banned players and joins past the player limit with `CheckJoinAllowed`'s message. `AMyPlayerController2::ClientWasKicked` keeps the reason and returns to the main menu.

## Team match options

PR #20 (`1853bc6`, `53d7a06`, `4ff6078`) connected the menus to the team match of airship round 2 part B. The match itself, the in-level lobby and its panel are on [[Redo3 Matches and Lobby]]; the specs are `Docs/Airship/round2/SPEC_B.md` (B4.2, B4.6, B5.2) and `SPEC_B_LOBBY.md`. The menus' side:

```mermaid
flowchart TD
  RULES["Rules box: Auto teams, 1v1, 2v2, Practice"] -- "OnHostRulesChanged" --> LOCK["RefreshMaxPlayersForRules: 1v1 locks 2, 2v2 locks 4"]
  LIVES["Ship Lives box: 1, 2, 3, 5, 9"] --> READ["ReadHostSettingsFromWidgets"]
  RULES --> READ
  LOCK --> READ
  READ --> OPTS["BuildMatchOptions: ?Teams ?ShipLives ?Swarm ?Players"]
  OPTS -- "Start Lobby, after CreateSession" --> HOSTED["ServerTravel with ?Lobby=1"]
  OPTS -- "Play Solo, Players=1" --> SOLO["OpenLevel, no lobby"]
  HOSTED --> LOBBY["In-level lobby"]
  LOBBY -- "START, countdown" --> MATCH["Match"]
  SOLO --> MATCH
  MATCH -- "Esc on the host: Restart match" --> MATCH
  MATCH -- "Esc on the host: Back to lobby, or the end screen" --> LOBBY
  MATCH -. "AdvertiseMatch: IN MATCH" .-> BROWSER["Browse rows: rules, IN LOBBY or IN MATCH"]
  LOBBY -. "AdvertiseMatch: IN LOBBY" .-> BROWSER
```

### Main menu host panel

- **Rules box.** `GetTeamModeForRuleSet` turns a `RuleSets` entry into an `EMyTeamMode`: a name containing "1v1" is OneVsOne, "2v2" TwoVsTwo, "Practice" Practice, anything else Auto; case, spaces and "vs" for "v" do not matter. When the box changes, `RefreshMaxPlayersForRules` sets Max Players to the mode's count (`UMyTeamLibrary::GetTeamModeMaxPlayers`: 2 for 1v1, 4 for 2v2, 0 for any) and disables it; Auto and Practice give back the host's own earlier pick. `ReadHostSettingsFromWidgets` also forces `NumPublicConnections` to that count, so a 1v1 lobby never advertises 4 slots that would let a third player find it only to be refused "That match is full" by `AMyGameMode::PreLogin`.
- **Ship Lives box.** `ShipLivesComboBox` is a new optional binding filled from `ShipLivesChoices`. Without it `PendingShipLives` stays 0 and the game uses its own default. `4ff6078` added it to `WBP_MainMenu3` with `Docs/Airship/scripts/ue/as_72_menu_lives.py`: a `WBP_OptionRow` called `Row_ShipLives` right after `Row_HostRules` in `HostForm`, styled like the Rules row and built with `UMGToolSet` through the harness inbox. The PR B results list it as "OK: WBP_MainMenu3 has Row_ShipLives and ShipLivesComboBox".
- **The match options.** `BuildMatchOptions` appends them to the lobby path, which `AMyGameMode` reads at `InitGame` (see [[Redo3 Matches and Lobby#Turning a match on and the URL options]]). The header calls the option names and values "the contract".

| Option | Comes from | Notes |
|---|---|---|
| `?Teams=` | Rules box | `auto`, `practice`, `1v1` or `2v2` (`GetTeamsOption`) |
| `?ShipLives=` | Ship Lives box | Left out when there is no box |
| `?Swarm=` | Difficulty box | The swarm difficulty; `AMyGameMode` clamps it to its presets |
| `?Players=` | Max Players box | 1 for Play Solo. Its own name, because the engine's `MaxPlayers` is read by `AGameSession` too |
| `?Lobby=1` | `UMyMatchSettings::bLobbyWhenHosting` (true) | Hosting only, added in `53d7a06`. Play Solo skips the lobby |

- **Shared lists.** `GetRuleSetForTeamMode` finds the `RuleSets` entry for a mode, so a lobby opened from a running game advertises its real rules. Since `53d7a06`, `GetDefaultRuleSets`, `GetDefaultDifficultyNames`, `GetDefaultMaxPlayerChoices` and `GetDefaultShipLivesChoices` hand the C++ class defaults to the lobby panel (`UMyLobbyWidget`), so it offers what the host menu offers. A list changed only on `WBP_MainMenu3` does not reach them; the header notes that `as_78` warns about it.

### Pause menu match buttons

- **Host only.** `GetHostMatchGameMode` returns the game mode only for a local controller with authority (the listen host, or a standalone player) while `IsMatchOn`. Clients and games with the match off keep exactly the WBP's Home panel.
- **Built at runtime.** `SetupMatchButtons` runs from `NativeOnInitialized`, before the hover effect looks for buttons. If the WBP has no `StartMatchButton` or `RestartMatchButton`, `CloneButtonRow` copies the Resume button's row (`FindButtonRow`: the highest ancestor that holds no other button, `Wrap_Resume` in the WBP) and inserts it after Resume. The copy takes every editable, non-object property and the slot layout; names get "Resume" replaced, so `Graffiti_Resume` becomes `Graffiti_StartMatch` and keeps the `Graffiti_` prefix `FAuraMenuButtonFX` looks for. A one-letter stamp text gets the label's first letter, longer texts the label, and each graffiti image gets the parent material instead of sharing the source's dynamic one. A row that holds a user widget cannot be copied: the menu logs a warning and the console commands `Aura.Match.Start` and `Aura.Match.Restart` still work.
- **Which button shows.** `RefreshMatchButtons` runs when the menu opens and on `AMyGameState::OnMatchChanged` while it is open. START MATCH shows in the phases `WaitingToStart` and `Lobby`; RESTART MATCH from `Countdown` through `InProgress` and `Ended`, but never in the lobby or its countdown, where a restart would reload the map without the lobby. Hiding the focused button moves focus to the panel's first control so a gamepad is not left with nothing focused.
- **What they do.** Start match calls `AMyGameMode::RequestStartMatch` (a versus match waiting for players starts with whoever is in; in the lobby it starts the lobby countdown) and closes the menu. Restart match asks "Restart the match? The map reloads for everyone with the same rules, and every team gets its ship lives back." and calls `RestartMatch`. When `WillReturnToLobby` is true (the map load had a lobby, or the host now has an online session), `53d7a06` relabels the row BACK TO LOBBY: it asks "End the match and take everyone back to the lobby?" and calls `ReturnToLobby`.
- **Leave from the lobby panel.** `RequestLeaveSession` (`53d7a06`) opens the menu if needed on the Leave Session confirm; the lobby panel's LEAVE reaches it through `AMyPlayerController2::OpenLeaveSessionConfirm`.
- **Input after a removal.** `NativeDestruct` (`53d7a06`) gives game input and the cursor state back when the menu is removed while open without `CloseMenu`, for example by a world cleanup or a HUD rebuild.
- **Open Lobby from a running match.** Since `1853bc6` it advertises the match's real rule set, swarm difficulty and, for 1v1 or 2v2, only the team slots; since `53d7a06` also IN MATCH or IN LOBBY, and in the lobby it no longer calls `StartSession` because the round starts the session.

### Sessions subsystem and browse rows

| Change | Commit | What it does |
|---|---|---|
| `StartSession` guard | `1853bc6` | A session already `InProgress` reports success without starting again (a restart reloads the map and the host's `PostLogin` asks again); one still `Starting` is left to its first call |
| Start after an end | `53d7a06` | While Steam is still `Ending` the session, `StartSession` sets `bStartSessionAfterEnd` and `OnEndSessionComplete` starts it |
| `EndSession` | `53d7a06` | For the host's game mode: `InProgress` to `Ended`, with one end in flight; skipped in any other state |
| `AdvertiseMatch(TeamMode, Difficulty, MaxPlayers, bInMatch)` | `53d7a06` | One `UpdateHostSettings` with the rule set name, swarm difficulty, the slots when `MaxPlayers` is above 0, and `bInMatch`; nothing without a hosted session |
| `AuraSessionKeys::InMatch` | `53d7a06` | Advertised as 0 in the lobby and 1 in a match; `FAuraHostSettings::bInMatch` and `FAuraSessionInfo::bInMatch` carry it, and hosts that do not set it read as false |
| `KickPlayer` and pilots | `1853bc6` | The engine kick destroys the pawn first, which for a pilot is the ship. A team ship's pilot is put on foot (`UnboardPilot`) so the ship stays and the kick takes the character; with a free ship, the pilot's character left without a controller is destroyed after the kick |

`AMyGameMode` calls these: `StartSessionIfHost` when a round begins, `EndSessionIfHost` at a match's end and on a lobby return, and `AdvertiseIfHosting` on lobby and round changes (see [[Redo3 Matches and Lobby#Sessions and menus]]).

### Lobby widgets and the HUD layer

`4ff6078` added `WBP_Lobby3` and `WBP_LobbyPlayerRow3` next to the other Menu3 widgets and updated `BP_MyHUD`. `AMyHUD::AddLobbyWidget` now puts the lobby panel in the viewport layer at Z order 5, above the overlay (0) and under the pause menu (50); in the player layer the overlay's globes, ability icons and crosshair drew over the panel and its START button. The panel's widgets and behaviour are on [[Redo3 Matches and Lobby#Lobby panel widgets]].

## Look: style guide, fonts and the shared button effect

`Docs/MainMenu3_Style.md` (added in `f2ddd92`, revision 2 after a critic pass) is the style spec for the Menu3 widgets: Persona 5's menu rules with yellow in place of red, every asset original. In short:

- **Originality rules**: copy the design rules, not the assets; Aura's motifs (hexagons, the mech silhouette, fog, hazard stripes) replace Persona's; the burst has 16 points.
- **Palette**: Yellow `#FFD400` as the key colour, Ink `#0B0B0B`, Coal `#161616`, Paper `#FFFFFF` as the focus accent, plus hover, press, dim, grey, Error and Good tokens with WCAG contrast checks. Text on yellow is always Ink; Paper never touches Yellow.
- **Type**: Anton for big words, Archivo Black, Alfa Slab One and Abril Fatface for ransom letters, Bebas Neue for tags, Barlow Condensed for everything that changes, Rubik Mono One for join codes, all SIL OFL 1.1 and imported unmodified.
- **Materials**: `MPC_UI`, `M_UI_Slab` (the new material for `Graffiti_*` images; it must keep the `Hovered` scalar), `M_UI_Plate`, `M_UI_Burst`, `M_UI_Dots`, `M_UI_Stripes`, `M_UI_Silhouette`, `M_UI_CodeSlots`.
- **The C++ hover effect**, control archetypes (Word, Tag, Chip), a motion kit, per-screen layouts, accessibility rules, a build order, and a prioritised list of optional small C++ changes. Sections 1 to 11 need no new C++ beyond `14ed4e1`.

`FAuraMenuButtonFX` (`Source/Aura/Public/EOS/MenuButtonFX.h`) is MainMenu2's graffiti hover effect pulled out so every Menu3 widget can share it: `Setup` from `NativeConstruct`, `Tick` from `NativeTick`, same defaults as MainMenu2 (`HoverScale` 1.08, `HoverKick` 2.5, `RestTilt` 3, `Wobble` 2.2). Keyboard and gamepad focus count as hover, so it follows menu navigation. It only touches buttons in the widget's own tree, so spawned rows get no effect. The same file has `AuraMenu::FocusFirstControl` and `AuraMenu::IsBackKey`. The style guide suggests per-widget `ButtonFX` values (for `WBP_MainMenu3` a `HoverScale` of 1.14, `HoverKick` 5.0, `RestTilt` 1.5); whether the built widgets use them is not recorded.

What `d11e55a` built: `M_UI_Slab` with `MI_UI_Slab_Ring`, `MI_UI_Slab_Tag` and `MI_UI_Slab_Word_A`, `_B`, `_C`; the seven font families as Font Faces and `F_*` fonts in `Menu3/Fonts/`; and the TTFs with their `OFL.txt` in `ThirdPartyFonts/` at the repo root.

## How it changed

- **2026-10-04 19:43**, `9c04634`: Talal's commit of `NS_beamChargeFx`, `NS_beam` and the MainMenu2 graffiti UI. Adds the graffiti hover effect to `UMainMenu2`, the graffiti button MIs, the UIMaterialLab library and example UI materials, and updates `WBP_MainMenu2`. The beam half is on [[Redo3 Beam and Gun FX]].
- **2026-10-07 07:02**, `e7a2588`: the big hex commit from the "Commit and push current state" thread. For the menu it updates the graffiti MIs and `WBP_MainMenu2` and moves `M_UI_Button` into `GraffitiUI/`, leaving a backup.
- **2026-10-08 07:36**, `0060049`: one of the UE 5.8 compile fixes from the [[Redo3 Threads#Spider-Man grapple swing ability|Spider-Man grapple swing ability]] thread. Adding `GA_GrappleSwing2` shifted the unity build files and exposed that `MultiplayerSessionsSubsystem.h` held a `TArray<FOnlineSessionSearchResult>` with only a forward declaration, so it now includes `OnlineSessionSettings.h` (see [[Redo3 Grapple Swing]]).
- **2026-10-10 11:28**, `8dd75d0`: "Restyle the main menu with graffiti UI assets": the Bomr font, `M_UI_Halftone` and the `minimalSplashScreenMech_1` splash image in `WBP_MainMenu2`. Committed from Talal's local work by the [[Redo3 Threads#Hex platform and bridge minimap|Hex platform and bridge minimap]] thread.
- **2026-10-30 11:28**, `c4b51bd`: PR #2 on `claude/project-thread-hlg7ft` (base `afc2918`), written in the cloud without a build. Adds `UMainMenu3`, `USessionEntry3`, `UPauseMenu3`, `USessionPlayerRow3`, `USettingsMenu3`, `UKeyBindingRow3`, `UMyGameUserSettings`, `UMySettingsSubsystem`, `UMyMenuSettings` and `FAuraMenuButtonFX`, the subsystem API above, `AMyGameMode::PreLogin`, the player controller settings hooks, `GameUserSettingsClassName`, `bEnableUserSettings`, and the Slate, SlateCore and EngineSettings modules.
- **2026-10-30 15:16**, `14ed4e1`: the review fixes (the thread counts 12: 3 compile, 9 flow). Compile: `Slot` parameters renamed `KeySlot` (they hid `UWidget::Slot`) and `SessionPlayerRow3`'s host flag renamed. Flow: stale browse rows after a code lookup, the pause menu listening to session results for its whole life, missing tabs, Video reset, the colour blind strength slider, PreLogin refusals shown to the player, late cancelled Steam searches, quick-join and code-join flags taken before broadcasting, and no double session destroy.
- **2026-10-30 17:39 to 18:51**, on Talal's PC: PR #2 was applied and built with the two fixes below, the widgets were built and hooked up, fonts and sound classes added, and a test pass took 21 screenshots. Every screen worked; four small layout bugs and Render Scale at 0% were found, and the editor crashed on shutdown after a clean quit. Talal stopped the testing at 18:42, and the planned style pass never started.
- **2026-10-30 18:07**, `f2ddd92`: clang build fix on Talal's PC (the one-pass `for` loop tripped `-Wunreachable-code-loop-increment` under `-Werror`), the `CoreOnline` module for `FUniqueNetIdWrapper::ToString`, and `Docs/MainMenu3_Style.md`.
- **2026-10-30 18:13**, `477dba4`: `GetActiveKeyProfile` instead of the deprecated `GetCurrentKeyProfile`.
- **2026-11-15 10:23**, `a22e41b`: the "Push local changes to GitHub" thread merges PR #2's branch into the local redo3.
- **2026-11-15 14:18**, `5d2fd5b`: the hook-up from 2026-10-30, committed in the batch: `IA_Pause`, Player Mappable Key Settings on `IMC_PlayerMappings`, the sound classes and `SMix_MenuVolume`, and the `UMyMenuSettings` section of `DefaultGame.ini`. The same ini hunk turns hex bridge debug drawing off, stops bridges between the two chains and sets `MaxBridgeLength` 9000 (see [[Redo3 Hex Bridges]]).
- **2026-11-15 14:18**, `d11e55a`: the widgets from 2026-10-30: `WBP_MainMenu3`, `WBP_PauseMenu3`, `WBP_SettingsMenu3`, `WBP_SessionEntry3`, `WBP_SessionPlayerRow3`, `WBP_KeyBindingRow3`, `WBP_OptionRow`, `M_UI_Slab` and its MIs, the fonts and `ThirdPartyFonts/`; `BP_MM_MainMenu` now opens `WBP_MainMenu3`, and `BP_MyPlayerController2` uses `IA_Pause` and `WBP_PauseMenu3`.
- **2026-11-15 15:09**: redo3 on GitHub fast-forwarded to `1e23b9d`, so PR #2 shows as merged. See [[Redo3 Branches and PRs]].
- **2026-11-25 13:39**, `1853bc6`: "WIP PR B: match, teams, lives, lanes + recall, friendly fire, swarm difficulty, ship hook, menu, harnesses; lobby spec draft", on a local PR B branch that was later merged into `claude/project-thread-0emzt1`. For the menus: `RuleSets` became the four team modes with the Max Players lock, the C++ for the Ship Lives box, `BuildMatchOptions` for hosting and Play Solo, the pause menu's Start match and Restart match rows built from the Resume row, Open Lobby advertising a running match's rules, the `StartSession` guard for a restart, and `KickPlayer` putting a team ship's pilot on foot first.
- **2026-11-28 14:22**, `53d7a06`: "PR B: in-level lobby (seamless return travel, ready/teams/rules panel, lobby gating), review fixes; builds clean, not yet run in PIE". For the menus: `?Lobby=1` when hosting, START MATCH in the lobby phase and no RESTART MATCH during the lobby, the BACK TO LOBBY label and confirm, `RequestLeaveSession`, the `NativeDestruct` input fix, the `InMatch` key and `bInMatch`, `EndSession` and the start after an end, `AdvertiseMatch`, IN LOBBY and IN MATCH on the browse rows, no `StartSession` from Open Lobby in the lobby, the `GetDefault*` lists for the lobby panel, and Esc toggling the lobby panel.
- **2026-11-28 18:58**, `4ff6078`: "PR B editor stage: lobby widgets + menu lives row, HUD layer fix, relative lobby travel (keeps the listen port), ...". Adds `WBP_Lobby3` and `WBP_LobbyPlayerRow3`, the `Row_ShipLives` row on `WBP_MainMenu3` (from `as_72`), `BP_MyHUD`, and the lobby panel's move to the viewport layer in `MyHUD.cpp`. The relative lobby travel is in `MyGameModeLobby.cpp` (see [[Redo3 Matches and Lobby]]).
- **2026-11-28 20:09**, `88ce97f`: PR #20 merged into redo3 by the [[Redo3 Threads#Open airship PR B for review|Open airship PR B for review]] thread.

## Threads that worked on it

Seven threads, oldest first. The main menu thread wrote MainMenu3, its Options screen and pause menu, and built the widgets on Talal's PC; the airship thread added the team match options in PR B; the others committed menu work, fixed a build break in the sessions subsystem, or opened and merged the PRs. Two early read-only threads, [[Redo3 Threads#Continue the AuraProj session|Continue the AuraProj session]] and [[Redo3 Threads#Explore AuraRedo2 and work in flight|Explore AuraRedo2 and work in flight]], only described Talal's `9c04634` and are not listed. The full record of each thread is on [[Redo3 Threads]].

### Commit and push current state

2026-10-06 · on redo3 as `e7a2588` · [[Redo3 Threads#Commit and push current state|full thread record]]

- **For this page.** "commit and push current state with detailed commit message": the 54 files of `e7a2588`, pushed on 2026-10-07 at 07:02, include the graffiti UI edits that were on disk. The five `MI_GraffitiBtn_*` instances, `MI_GraffitiWall`, `MI_UI_Button` and `WBP_MainMenu2` changed, and `M_UI_Button` moved into `GraffitiUI/`. The old folder keeps `M_UI_Button_Backup`, committed on purpose; the commit message says the backups can be deleted later.

### Spider-Man grapple swing ability

2026-10-07 to 2026-11-27, this page's part 2026-10-08 · branch `claude/project-thread-9166ug`, merged into redo3 on 2026-10-10 as `bcf1566` and `40bc15c` · [[Redo3 Threads#Spider-Man grapple swing ability|full thread record]] · main page [[Redo3 Grapple Swing]]

- **For this page.** `0060049` (2026-10-08 07:36), one of its UE 5.8 compile fixes. Adding `GA_GrappleSwing2` shifted the unity build files and exposed that `MultiplayerSessionsSubsystem.h` held a `TArray<FOnlineSessionSearchResult>` with only a forward declaration, so the header now includes `OnlineSessionSettings.h`. It is the only change to the sessions subsystem before PR #2.

### Hex platform and bridge minimap

2026-10-09 to 2026-10-10 · branch `claude/project-thread-13pepw`, then straight on redo3 · [[Redo3 Threads#Hex platform and bridge minimap|full thread record]] · main page [[Redo3 Hex Minimap]]

- **For this page.** Asked to "comit and push with proper comments", it committed Talal's remaining local work as five commits after the merge into redo3. One of them is `8dd75d0` (2026-10-10 11:28), "Restyle the main menu with graffiti UI assets": the Bomr font (`Bomr`, `Bomr_Font`), `M_UI_Halftone` and the splash image `minimalSplashScreenMech_1`, used in `WBP_MainMenu2`.
- **Problems.** The merge into redo3 was first blocked by untracked copies and two uncommitted files, one of them `MultiplayerSessionsSubsystem.h`. The record does not say what that local change held; the grapple swing fix above touched the same header.

### Build full main menu system

2026-10-30 · PR #2 from `claude/project-thread-hlg7ft` (base `afc2918`, head `477dba4`), merged locally on 2026-11-15 as `a22e41b` · [[Redo3 Threads#Build full main menu system|full thread record]]

- **Asked.** At 10:34: "Make a complete menu system, similar to far far west main menu, list all the options available in far far west game menu and implement then", as a new MainMenu3 class that follows MainMenu2's widget switcher convention and may use or improve the multiplayer subsystem. At 11:41: "Add mock up views of diagrams of each widget views and description in the document". At 16:27: "After the hide bottom pillars thread is done, make all the widgets and hook every thing up", and at 16:30: "Look up persona 5 menu, which is red and black , replace red with yellow, that is the look I want for the main menu".
- **Built in the cloud.** `c4b51bd` at 11:28, 29 files: the ten classes in [[#Class structure]], the subsystem additions in [[#Sessions subsystem changes]], `AMyGameMode::PreLogin`, the controller's pause key and settings reads, `GameUserSettingsClassName`, `bEnableUserSettings`, and the Slate, SlateCore and EngineSettings modules. Then the setup guide with 15 drawn screens (the main menu panels, the five Options tabs and the pause menu), every control labelled with its widget name. The usage limit stopped the work from 12:08 to about 15:00.
- **Reviewed.** Four reviewers with verifiers confirmed 12 issues (3 compile errors, 9 flow bugs). They were fixed in `14ed4e1` at 15:16, and PR #2 opened at 15:18 ([[#How it changed]] lists the fixes).
- **Built on Talal's PC.** A read-only check at 16:39 while the fog and paving threads had the editor, then from 17:39 the real work. The patch went in with two hand merges: `DefaultEngine.ini`, and `MyPlayerController2.cpp`, whose `Rotate` keeps the local `State_Dead` return with the sensitivity and invert block after it. The build needed `f2ddd92` (18:07: the one-pass loop and the `CoreOnline` module) and `477dba4` (18:13: `GetActiveKeyProfile`), and a local "Falsed" typo in `bAuthorizeAutomaticWidgetVariableCreation` was fixed (it never reached git). Then `IA_Pause`, the Player Mappable Key Settings (Move split into forward, back, left and right), the five sound classes and `SMix_MenuVolume`, the Aura Menu project settings, the seven OFL font families imported unmodified, and the six widgets with every bound name matched; `BP_MM_MainMenu` opens `WBP_MainMenu3` and `BP_MyPlayerController2` uses `WBP_PauseMenu3`.
- **Tested.** From 18:27, a Standalone pass from `MM_MainMenu`. Privacy, browse, quick join, join code, all five Options tabs, key rebinding with reset, credits, quit and the pause menu in game (Esc, Current Session, Leave, Resume) all worked. It found four small layout bugs and a Render Scale value of 0% to check outside the editor, and saved 21 screenshots to `Saved/ClaudeScreens/MainMenu3/` on the PC.
- **Decided.** Persona 5's look was turned into an original yellow and black style with free fonts and Aura's own motifs rather than copied: `Docs/MainMenu3_Style.md` (in `f2ddd92`) and the clickable preview shown at 18:15. The `BindWidgetOptional` counts were handed to the PC session as the contract: MainMenu3 57, SettingsMenu3 71, PauseMenu3 27, SessionEntry3 8, SessionPlayerRow3 7, KeyBindingRow3 6.
- **Problems.** The C++ was written in the cloud and could not be compiled there. Unreal was shared, so the thread waited for the fog and paving threads before touching the editor. At 18:42 Talal said "Just wait for now stop testing", to free the editor for the paving thread's test; the editor was closed cleanly at 18:51 with a resume note (`Saved/ClaudeBackups/MainMenu3_RESUME.md`), and crashed during its own shutdown after the clean quit without losing anything.
- **Left open.** At 21:27 the thread reported the paving test done and held for a go to fix the four layout bugs, check Render Scale and the display countdown outside the editor, and do the style pass (slanted plates, the jagged focus slab, burst, dots, mixed-letter headings, animations). No go came, and the font choice was never reviewed. The PC-side work reached GitHub only in the 2026-11-15 push.
- **Published.** PR #2, [[Redo3 Artifact - Main Menu 3 setup guide]] and [[Redo3 Artifact - Main Menu 3 Look]].

### Set up Blender MCP and model airship

2026-10-30 to 2026-11-29, this page's work 2026-11-25 to 11-28 · branch `claude/project-thread-0emzt1`, PR #20 · [[Redo3 Threads#Set up Blender MCP and model airship|full thread record]] · main pages [[Redo3 Airship Model and Rig]] and [[Redo3 Airship Flight and Controls]]

- **Built.** PR B's menu side ([[#Team match options]]). `1853bc6` (11-25 13:39): `RuleSets` became Auto teams, 1v1, 2v2 and Practice with the Max Players lock, the Ship Lives box in C++, `BuildMatchOptions` for hosting and Play Solo, the pause menu's Start match and Restart match rows cloned from the Resume row, Open Lobby advertising a running match's rules, the `StartSession` guard, and `KickPlayer` putting a team ship's pilot on foot first. `53d7a06` (11-28 14:22): `?Lobby=1` when hosting, START MATCH in the lobby and no RESTART MATCH there, BACK TO LOBBY, `RequestLeaveSession`, the `NativeDestruct` input fix, the `InMatch` key, `EndSession`, `AdvertiseMatch`, IN LOBBY and IN MATCH on the browse rows, the `GetDefault*` lists and Esc toggling the lobby panel. `4ff6078` (11-28 18:58): `Row_ShipLives` on `WBP_MainMenu3` from `as_72_menu_lives.py` (a `WBP_OptionRow` built with `UMGToolSet` through the harness inbox), `WBP_Lobby3` and `WBP_LobbyPlayerRow3`, and the lobby panel moved to the viewport layer above the overlay.
- **Decided.** Asked how Far Far West does it, Talal chose "1. Lobby level", then "have the same startup level as lobby level for now". Of the defaults the thread chose for the open lobby questions, the one for the menus is that Play Solo skips the lobby.
- **Tested.** `as_72` reported "OK: WBP_MainMenu3 has Row_ShipLives and ShipLivesComboBox". The menu flows themselves were not run by hand.
- **Left open.** For Talal (`RESULTS_B.md` section 6): the menu end to end, the host leaving or crashing, Play Solo then Open Lobby, and the seamless return and the browse text between two packaged Steam machines.

### Push local changes to GitHub

2026-11-15 to 2026-11-21 · branch `claude/project-thread-weyt5l`, redo3 fast-forwarded to `1e23b9d` · [[Redo3 Threads#Push local changes to GitHub|full thread record]]

- **For this page.** It merged PR #2's branch first (`a22e41b`, 10:23), so the menu C++ was not committed again as local edits. The 2026-10-30 PC work became two of its 31 topic commits, both stamped 14:18. `5d2fd5b` is the hook-up: `IA_Pause`, the Player Mappable Key Settings on `IMC_PlayerMappings`, the sound classes and `SMix_MenuVolume`, and the `UMyMenuSettings` section of `DefaultGame.ini`, whose hunk also carries three hex bridge settings. `d11e55a` is the widgets: the `WBP_*3` screens and `WBP_OptionRow`, `M_UI_Slab` and its instances, the fonts and `ThirdPartyFonts/`, `BP_MM_MainMenu` and `BP_MyPlayerController2`. When redo3 was fast-forwarded to `1e23b9d` at 15:09, PR #2 showed as merged.
- **Left open.** Its record notes that the renderer commit `82f5399` pins `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality` at 1, so the Options boxes for GI and reflection quality have no effect (not tested in game, see [[#Open items]]).

### Open airship PR B for review

2026-11-28 · PR #20, merged as `88ce97f` · [[Redo3 Threads#Open airship PR B for review|full thread record]] · main page [[Redo3 Matches and Lobby]]

- **For this page.** It opened PR #20 at 19:53 from `ac46de3` with `Docs/Airship/round2/PR_B_BODY.md` as the description and, on Talal's relayed request, merged it at 20:09 as `88ce97f`, which brought `1853bc6`, `53d7a06` and `4ff6078` into redo3. GitHub refused the review request because Talal is the PR's author, so Talal was assigned instead.
- **Left open.** The body's manual checks for the menus: the main menu end to end, the host leaving or crashing, Play Solo then Open Lobby, and the packaged Steam test.

## Artifacts and files

- [[Redo3 Artifact - Main Menu 3 Look]]: the clickable 1920x1080 mock-up of seven screens (Title, Home, Create Session, Browse Sessions, Join With Code, Options, Pause) with the palette, fonts and design rules. Some of its ranges differ from the code (for example FOV 70 to 110; the code allows 70 to 120).
- [[Redo3 Artifact - Main Menu 3 setup guide]]: what was built and left out against Far Far West, the exact widget names to bind in each WBP, the editor setup steps, how each session flow runs, and known limits. It predates PR #20, so it has no Ship Lives row and no match buttons.
- PR B's documents in the repo: `Docs/Airship/round2/SPEC_B.md`, `SPEC_B_LOBBY.md`, `RESULTS_B.md` (how to play from the main menu, the `as_72` result, and the manual checks left for Talal) and `PR_B_BODY.md`. The airship and match artifacts are on [[Redo3 Artifacts - Airship and Matches]].

## Where it lives

| What | Path |
|---|---|
| MainMenu2 and its graffiti effect | `Source/Aura/Public/EOS/MainMenu2.h`, `Source/Aura/Private/EOS/MainMenu2.cpp` |
| Main menu, session row | `Source/Aura/{Public,Private}/EOS/MainMenu3.*`, `.../EOS/SessionEntry3.*` |
| Pause menu, player row | `Source/Aura/{Public,Private}/EOS/PauseMenu3.*`, `.../EOS/SessionPlayerRow3.*` |
| Shared hover effect and focus helpers | `Source/Aura/{Public,Private}/EOS/MenuButtonFX.*` |
| Sessions subsystem and types | `Source/Aura/{Public,Private}/EOS/MultiplayerSessionsSubsystem.*`, `Source/Aura/Public/EOS/MultiplayerSessionTypes.h` |
| Options, key rows, saved settings | `Source/Aura/{Public,Private}/UI/Settings/` (`SettingsMenu3`, `KeyBindingRow3`, `MyGameUserSettings`, `MySettingsSubsystem`, `MyMenuSettings.h`) |
| PreLogin ban and full check | `Source/Aura/{Public,Private}/MyGameMode.*` |
| Pause input, settings hooks, kick handling | `Source/Aura/{Public,Private}/PlayerInput/MyPlayerController2.*` |
| Menu3 widgets, slab material, fonts | `/Game/Level/UI/UserWidgets/MainMenu/Menu3/` (`WBP_*3`, `WBP_OptionRow`, `Materials/`, `Fonts/`) |
| MainMenu2 widget and graffiti assets | `/Game/Level/UI/UserWidgets/MainMenu/WBP_MainMenu2`, `GraffitiUI/`, `UIMaterialLab/`, `Materials/`, `2_HexagonalTiling/` |
| Main menu map and actor | `/Game/Maps/MM_MainMenu`, `/Game/Level/Actors/BP_MM_MainMenu` |
| Input | `/Game/Level/PlayerInput/IA_Pause`, `IMC_PlayerMappings`, `BP_MyPlayerController2` |
| Sound classes and mix | `/Game/Level/Audio/SC_Master`, `SC_Music`, `SC_Effects`, `SC_Voice`, `SC_Interface`, `SMix_MenuVolume` |
| Font files and licences | `ThirdPartyFonts/<Family>/` (TTF and `OFL.txt`) |
| Config | `DefaultEngine.ini` `[/Script/Engine.Engine] GameUserSettingsClassName`; `DefaultInput.ini` `[/Script/EnhancedInput.EnhancedInputDeveloperSettings] bEnableUserSettings`; `DefaultGame.ini` `[/Script/Aura.MyMenuSettings]` |
| Style guide | `Docs/MainMenu3_Style.md` |
| Team match settings the menus read | `Source/Aura/Public/Match/MyMatchSettings.h` (`bLobbyWhenHosting`, `DefaultRules`), `Source/Aura/Public/Match/MyMatchTypes.h` (`EMyTeamMode`, `FMyMatchRules`) |
| Lobby panel widgets | `/Game/Level/UI/UserWidgets/MainMenu/Menu3/WBP_Lobby3`, `WBP_LobbyPlayerRow3` |
| Lobby panel placement | `Source/Aura/{Public,Private}/UI/MyHUD.*`, `/Game/Level/UI/BP_MyHUD` |
| Ship Lives row script | `Docs/Airship/scripts/ue/as_72_menu_lives.py` |
| PR B specs and results | `Docs/Airship/round2/SPEC_B.md`, `SPEC_B_LOBBY.md`, `RESULTS_B.md`, `PR_B_BODY.md` |

## Open items

- The four small layout bugs from the test pass are not fixed, and the Render Scale option shows 0%.
- The style pass was never built: `MPC_UI`, `M_UI_Plate`, `M_UI_Burst`, `M_UI_Dots`, `M_UI_Stripes` and `WBP_RansomWord` / `WBP_RansomLetter` are not in the repo. Talal has not reviewed the font choice.
- `DefaultEngine.ini` pins `sg.GlobalIlluminationQuality` and `sg.ReflectionQuality` at 1 in `[ConsoleVariables]` (from `82f5399`), which probably overrides what the Options boxes for GI and reflection quality set. Not tested in game.
- The style guide asks for the OFL texts to ship with packaged builds (under `Content/Licenses/Fonts/` with a `DirectoriesToAlwaysStageAsNonUFS` entry). On redo3 they sit in `ThirdPartyFonts/` and `DefaultGame.ini` has no staging entry.
- `OnlineStatusText` turns red when the online service is unreachable but is not set back when it returns (noted in the style guide's optional C++ changes, confirmed in `RefreshOnlineStatus`).
- Friends Only lobbies cannot be found by code, and there is no "allow join in progress" checkbox because `AMyGameMode::PostLogin` starts the session as soon as the host arrives (setup guide's known limits). Since `53d7a06` that holds only without the lobby: a game hosted into the lobby starts the session when each round begins, and there is still no checkbox.
- The `QuickJoin` header comment says lowest ping wins; the code fills the fullest lobby first.
- UI scale is not applied in the editor on purpose (it would be written into `DefaultEngine.ini`); test it in `-game` or packaged builds.
- The editor crashed on shutdown after a clean quit during the test pass; the cause was not looked into.
- PR #20's menu flows were not run by hand: the menu end to end (main menu, Host, the lobby panel, the host editing rules while the client's boxes follow and stay disabled, the START texts, LEAVE back to the menu), the host leaving or crashing ("The host closed the lobby." or "Lost connection to the host."), Play Solo then Open Lobby, and two packaged Steam machines for the seamless return and the IN LOBBY and IN MATCH browse text. All are left for Talal (`RESULTS_B.md` section 6).
- The lobby panel's option lists come from the C++ class defaults (`GetDefaultRuleSets` and the others), so a list changed only on `WBP_MainMenu3` makes the host menu and the lobby panel disagree.
- If the Resume row of a pause menu WBP ever holds a nested user widget, the Start match and Restart match rows are not built; only the console commands are left.

## Related

- [[Redo3 Changes Index]], [[Redo3 Timeline]], [[Redo3 Branches and PRs]], [[Redo3 Threads]], [[Redo3 Artifacts Index]].
- [[Redo3 Mech Character]]: `AMyPlayerController2`, which opens the pause menu and reads the gameplay settings.
- [[Redo3 Beam and Gun FX]]: the other half of `9c04634` and `e7a2588`. [[Redo3 Hex Bridges]]: the bridge settings in the `5d2fd5b` ini hunk. [[Redo3 Hex Minimap]]: the minimap work, whose thread also committed `8dd75d0`.
- [[Redo3 Matches and Lobby]]: the team match, the URL options the main menu sends, the in-level lobby and its panel, and the travel back to the lobby. [[Redo3 Airship Flight and Controls]]: the ships the match is played with.
- [[MultiplayerMenu2]]: Talal's function flow reference for `UMainMenu2` and the sessions subsystem.
- [[MatchType set to AuraRedo3 , will filter on find with this and show that session]]: Talal's notes on the `GameName` filter and the Steam net driver.
- [[MainMenu]] and [[LoadScreen]]: Talal's main menu and load screen notes.
- [[blackAndYellowAbstractMenu]]: Talal's black and yellow reference images. [[graffiti slashes]]: a graffiti slash video reference.
- [[commonui]]: Talal's CommonUI notes. The Menu3 widgets do not use CommonUI; they are `UMyUserWidget` subclasses with their own back stack.

[[Redo3 Mech Sentinel Updates]] ← → [[Redo3 Airship Flight and Controls]]
