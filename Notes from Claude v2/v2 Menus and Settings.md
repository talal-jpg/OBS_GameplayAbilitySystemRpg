↑ [[Notes from Claude v2]]

# v2 Menus and Settings

The main menu, hosting and joining, the Esc menu, the options, and the spell menu.

## In plain words

The game opens on the map `MM_MainMenu`, which shows one big widget: `WBP_MainMenu3`. It holds every screen (title, home, host, browse, options...) in a **switcher**, and only changes which one is visible.

Hosting and finding games goes through one object, `UMultiplayerSessionsSubsystem`, which talks to Steam. The menu never talks to Steam itself.

Every menu has two halves: a **C++ class** with the logic and a **widget Blueprint** with the look. The C++ finds the buttons **by name**. So you can redesign a widget freely, as long as the names stay.

## Mind map

```mermaid
mindmap
  root((Menus))
    Main menu
      Host, browse, join by code
      Play Solo
      Options
      Credits
    Esc menu
      Session, kick, ban
      Host starts a match
      Same options screen
    Options
      Video, audio, keys
      Gameplay, accessibility
      Apply at once
    Spell menu
      Server decides
      Fixed in October
    New look
      Six previews
      Talal picks one
```

## From menu to game

```mermaid
flowchart TD
  A["Title: press any key"] --> B["Home"]
  B --> C["Create session: rules, lives, difficulty, players"]
  B --> D["Browse sessions, or join with a 6-character code"]
  C --> S["Play Solo"]
  C --> L["Start Lobby"]
  S --> G["Practice match, no session"]
  L --> F["Steam session, then the lobby in StartupMap"]
  D --> F
  G --> H["In game: Esc opens WBP_PauseMenu3"]
  F --> H
```

- The choices of the Create Session screen travel to the game in the map's address, for example `?Teams=1v1?ShipLives=3?Swarm=1`. `AMyGameMode` reads them there ([[v2 Matches and Lobby]]).
- The game does not stop while Esc is open, because it is multiplayer.
- In the lobby, Esc opens and closes the lobby panel instead.

## Options

| Tab | What is in it |
|---|---|
| Video | window, resolution, quality, motion blur, anti-aliasing, Lumen, frame limit |
| Audio | master, music, effects, voice, interface |
| Controls | look speed, invert, rebind every key |
| Gameplay | field of view 70 to 120, damage numbers on or off |
| Accessibility | screen shake, flashes, colour blind mode, UI size, subtitles |

Every change works at once and is saved in `GameUserSettings.ini`. A new resolution asks "Keep these display settings?" and goes back after 15 s.

## The spell menu

You spend spell points here and put an ability on a key. In early October it had four bugs: one ability on two keys, a server crash with a locked ability, buttons that switched back on, and a crash after closing the menu.

The fix is one rule: **the client only asks, the server decides.**

```mermaid
flowchart TD
  A["You: this ability, that key"] --> B["Server checks its own copy"]
  B -- "not allowed" --> C["Nothing changes, no point lost"]
  B -- "ok" --> D["Frees the key, moves the ability"]
  D --> E["Tells your menu and your HUD"]
```

Talal's notes on it: [[SpellMenuFixWithClaude]], [[Aura Spell Menu Flow]].

## Classes

```mermaid
classDiagram
  class UMainMenu3 {
    MenuSwitcher
    MenuSetup()
  }
  class UPauseMenu3 {
    kick, ban, leave
  }
  class USettingsMenu3 {
    five tabs
  }
  class UMyGameUserSettings {
    saved values
  }
  class UMultiplayerSessionsSubsystem {
    CreateSessionWithSettings()
    QuickJoin()
    LookupSessionByCode()
  }
  class UMySpellMenuWidgetController {
    SpellGlobeClicked()
    EquippedRowPressed()
  }
  class UMyAbilitySystemComponent {
    Server_EquipAbility()
    Server_SpendSpellPoint()
  }
  UMainMenu3 --> UMultiplayerSessionsSubsystem : host, find, join
  UMainMenu3 --> USettingsMenu3 : options
  UPauseMenu3 --> USettingsMenu3 : options
  USettingsMenu3 --> UMyGameUserSettings : saves
  UMySpellMenuWidgetController --> UMyAbilitySystemComponent : asks the server
```

| Class or asset | What it does |
|---|---|
| `UMainMenu3` / `WBP_MainMenu3` | The front end |
| `UPauseMenu3` / `WBP_PauseMenu3` | The Esc menu |
| `USettingsMenu3` / `WBP_SettingsMenu3` | The options, used by both |
| `UMyGameUserSettings`, `UMySettingsSubsystem` | Save the options, and apply them when the game starts |
| `UMultiplayerSessionsSubsystem` | Sessions: create, search, join, leave, ban |
| `FAuraMenuButtonFX` | The hover effect: grow, tilt, wobble |
| `UMainMenu2` | The older menu. Still there and still works |

The widgets are in `/Game/Level/UI/UserWidgets/MainMenu/Menu3/`.

## What you can change

On `WBP_MainMenu3`:

| Setting | Default |
|---|---|
| `bShowTitleScreen` | on |
| `TutorialMapPath` | empty: the Tutorial button is hidden |
| `DifficultyNames`, `DefaultDifficulty` | Easy to Nightmare, 1 |
| `RuleSets` | Auto teams, 1v1, 2v2, Practice |
| `ShipLivesChoices` | 1, 2, 3, 5, 9 |
| `ButtonFX` | hover size, tilt and speed |

Project Settings > **Aura Menu** holds the sound classes and the list of keys players may change.

## A new look for the main menu

> [!question] Talal has to pick one
> Six looks exist as clickable previews. The chosen one will be built in Unreal as separate widgets, in its own folder and test map. The menu you have now stays as it is.

| Look | Preview |
|---|---|
| 1 | the yellow menu that is in the game |
| 2 | [neon](https://claude.ai/artifact/NvDuWTUnKbU63cboBa2VTY) |
| 3 | [mixed](https://claude.ai/artifact/Npa45q2vs36zcBcyoja4kg) |
| 4 | [muted yellow and blue](https://claude.ai/artifact/LAFNY4mSEjRYgQXstSSEBX) |
| 5 | [abstract, from Talal's key art](https://claude.ai/artifact/LDtp2QkBB4azopTkQK2TKt) |
| 6 | [the same in the game's own colours](https://claude.ai/artifact/7RqctwPhbjioXGDTmacTtS): snowy blue night, ember orange, mech green |

![[v2_menu_look6.jpg]]
*Look 6.*

## Good to know

- Start Lobby and Browse are grey when Steam is not running.
- *Friends Only* games cannot be found with a code.
- UI size does nothing inside the editor, on purpose. Test it in a standalone game.

## How it got here

- **3 October:** spell menu fixes, made before this project had threads.
- **4 October:** graffiti style buttons for the older menu (Talal's own commit).
- **30 October:** the complete new menu in one day (thread "Build full main menu system", PR 2), modelled on the options of Far Far West and the style of Persona 5, with yellow instead of red.
- **25 to 28 November:** team rules, ship lives and lobby in the menus (PR 20).
- **December:** the six looks (same menu thread).

## Still open

- Four small layout bugs, and *Render Scale* shows 0%.
- The two quality settings for [[v2 Words to Know#Lumen|global illumination and reflections]] probably do nothing, because `DefaultEngine.ini` holds both at 1. Not tried yet.
- Nobody has clicked the whole way through yet: menu, host, lobby, match, back, with two machines on Steam.

More detail: [[Redo3 Menus and Settings]], [[Redo3 Spell Menu Fixes]] (v1).

---
← [[v2 Matches and Lobby]] · [[Notes from Claude v2]] · next: [[v2 Tools and Testing]] →
