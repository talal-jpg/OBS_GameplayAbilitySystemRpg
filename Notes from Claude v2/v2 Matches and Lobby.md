↑ [[Notes from Claude v2]]

# v2 Matches and Lobby

Team against team, one airship each: how a match starts, how you win, and the lobby before it.

## In plain words

Two teams, **Blue** and **Orange**. Each team has one airship that flies slowly along its own **lane**, 225 m to the side of the hex path. If nobody steers, the ship keeps going by itself and stays level with its team on the ground.

A ship has 3 lives. Lose them all and your team has lost.

Before the match everyone stands in a **lobby**, which is the start of the same level. Players pick a team and press READY, the host sets the rules and presses START. After 5 s everybody stands on their ship. After the match everyone goes back to the lobby.

One class runs all of it: the [[v2 Words to Know#GameMode, GameState and PlayerState|GameMode]], `AMyGameMode`, on the server.

## Mind map

```mermaid
mindmap
  root((Match))
    Teams
      1 player practice
      2 players 1v1
      3 players 2v1
      4 players 2v2
    Lobby
      In the same level
      Pick a team, READY
      Host sets rules
      No damage
    Ships
      One per team
      3 lives
      10 s to come back
    Lanes
      Fly by themselves
      Pilot can leave
      Flies home after 20 s
    End
      No lives left
      15 min limit
      Back to the lobby
```

## From the menu to the end

```mermaid
flowchart TD
  A["Host a game in the menu"] --> B["Lobby in StartupMap"]
  B --> C["Host presses START"]
  C --> D["5 s countdown, ships appear"]
  D --> E["Everyone stands on their ship, the swarm starts"]
  E --> F["Fight"]
  F --> G{"A ship is destroyed"}
  G -- "lives left" --> H["10 s later a new ship"]
  H --> F
  G -- "no lives left" --> I["The other team wins"]
  F -- "15 min are over" --> J["More lives wins, then more hull, then further along the path"]
  I --> K["20 s end screen"]
  J --> K
  K --> B
```

*Play Solo* in the menu skips the lobby and starts a practice match with one ship.

## Lanes: the ship that flies itself

```mermaid
flowchart TD
  A["Lane: 6 m/s, keeps level with the team"] -- "pilot drives" --> B["Pilot has it"]
  B -- "no input for 1 s, still in the lane" --> A
  B -- "leaves the lane" --> C["Outside"]
  C -- "pilot gets off" --> D["Stands still"]
  D -- "20 s" --> E["Flies itself home"]
  E --> A
```

- It speeds up to 28 m/s when its team is far ahead.
- Outside means more than 40 m to the side or 25 m up or down.
- The two lanes are 450 m apart, too far for any gun. To fight ship against ship, a pilot has to leave the lane.

> [!warning] Not in your game yet: fuel (PR 27)
> A team ship may stay outside its lane for 45 s, then the lane flies it home while you can still aim and shoot. The tank refills in 15 s in the lane. Settings: Project Settings > Match > *Off-lane fuel*. Test: `Aura.Lane.Fuel 0.2`.

## The rules the host can set

| Rule | Default | Choices |
|---|---|---|
| Teams | automatic by player count | Auto, Practice, 1v1, 2v2 |
| Ship lives | 3 | 1 to 9 |
| Swarm difficulty | Normal | Easy, Normal, Hard, Very Hard, Nightmare |
| Time limit | 15 min | 0 to 60, 0 = none |
| Friendly fire | off | on, off |
| Grapple to your ship | on | on, off |
| Lane assist | on | on, off |

In a 2v1 the smaller team gets one more ship life.

**Difficulty** changes the sentinels and the Burrower together:

| | Sentinels | Their health and damage | Burrower comes | Burrower level |
|---|---|---|---|---|
| Easy | x0.6 | x0.7 and x0.6 | later | 1 |
| Normal | x1 | x1 | every 30 s | 1 |
| Hard | x1.3 | x1.3 | faster | 2 |
| Very Hard | x1.6 | x1.6 | faster, 2 per player | 3 |
| Nightmare | x2 | x2 | twice as fast, 2 per player | 4 |

## Damage in a match

- The mech's gun takes a fixed **5** from a ship, a machine-gun round **4**, no matter how strong the gun is set.
- Teammates, their ship and its guns are safe unless friendly fire is on.
- You cannot fly or man the other team's ship.
- A new ship cannot be hurt until somebody uses it, or for 15 s.

## Classes

```mermaid
classDiagram
  direction LR
  class AMyGameMode {
    InitGame()
    BeginLobby()
    BeginRound()
    EndMatch()
    TravelToRound()
  }
  class AMyGameState {
    phase, rules, lives
  }
  class AMyPlayerState {
    team, ready
  }
  class UMyMatchSettings {
    all default numbers
  }
  class UMyLaneSubsystem {
    the two lanes
  }
  class UAirshipLaneComponent {
    flies the empty ship
  }
  class UMyTeamLibrary {
    who may hurt whom
  }
  class UMyMatchMemorySubsystem {
    teams between rounds
  }
  AMyGameMode --> AMyGameState : writes
  AMyGameMode --> AMyPlayerState : assigns team
  AMyGameMode --> UMyMatchSettings : reads
  AMyGameMode --> UMyMatchMemorySubsystem : remembers
  UAirshipLaneComponent --> UMyLaneSubsystem : asks for the lane
  UMyTeamLibrary --> AMyGameState : reads
```

| Class or asset | What it does |
|---|---|
| `AMyGameMode` | The whole match. The lobby half is in `MyGameModeLobby.cpp`, same class |
| `AMyGameState` | What all players may know: phase, lives, rules, clock |
| `UMyMatchSettings` | Project Settings > Game > **Match** |
| `UMyTeamLibrary` | Every damage and "may I use this?" check asks here |
| `UMyLaneSubsystem`, `UAirshipLaneComponent` | Where the lanes are, and the self-flying ship |
| `UMyMatchHUDWidget` | The bar on top, name tags, markers, end screen |
| `UMyLobbyWidget`, `WBP_Lobby3` | The lobby panel (Esc opens and closes it) |

## What you can change

In Project Settings > Match:

| Setting | Default | What it does |
|---|---|---|
| `MatchMaps` | StartupMap | Maps that start as a match |
| `DefaultRules` | the table above | Rules a new game starts with |
| `ShipRespawnDelay` | 10 s | Wait for a new ship |
| `LaneClearance` | 2500 (25 m) | Gap between the hex field and the lane |
| `LaneSpeed`, `LaneCatchUpSpeed` | 600, 2800 | Speed of an empty ship |
| `bShipRecall`, `ShipRecallDelay` | on, 20 s | An empty ship outside flies home |
| `ShipDamageGunHit`, `ShipDamageTurretRound` | 5, 4 | Fixed damage to ships |
| `EndScreenSeconds` | 20 s | Length of the end screen |
| `bLobbyWhenHosting` | on | Host into the lobby |

**Try it** (host): `Aura.Match.Enable 0` turns matches off at the next map load. `Aura.Match.Status`, `Aura.Match.KillShip`, `Aura.Lobby.Bots`, `Aura.Lane.Debug 1`.

## Good to know

- All players reload the level together after a match (seamless travel). Only teams and rules survive. Level and XP start over.
- The editor does not do that kind of travel by itself. Type `net.AllowPIESeamlessTravel 1` first.
- Put the tag `LobbyOnly` on an actor to show it only in the lobby.

## How it got here

- **24 November:** Talal asked for ships that fly "at a certain speed on the line besides platforms", for lives, 1v1 and 2v2.
- **25 to 28 November:** built and merged (PR 20; threads "Set up Blender MCP and model airship" and "Open airship PR B for review"). In the last test with two players 22 checks passed. Two failed because of the test itself.
- **29 November:** Burrowers also hunt players on ships (PR 23).
- **13 December:** off-lane fuel (PR 27, open).

## Still open

Built, but never played:

- 2v1 and 2v2, the time limit, the ship hook, the Easy setting, a ship sunk by real fire
- the way back to the lobby with two real machines on Steam
- the host leaving in the middle of a match

One small unmerged commit (`059571e`) updates the test script for the Burrower rule.

More detail: [[Redo3 Matches and Lobby]] (v1).

---
← [[v2 Airship Model]] · [[Notes from Claude v2]] · next: [[v2 Menus and Settings]] →
