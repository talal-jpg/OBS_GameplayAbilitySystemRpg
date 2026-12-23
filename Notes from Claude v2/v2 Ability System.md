↑ [[Notes from Claude v2]]

# v2 Ability System

Who has health and abilities, where they live, and when they are set up: the mech, the older enemies, the Burrower, the airship, its turrets and the sentinels.

## In plain words

Everything that can be hurt needs two things: an [[v2 Words to Know#ASC|ASC]] (the box that takes effects) and a `UMyAttributeSet` (the numbers inside it, such as `Health`). Every weapon in the game does the same thing: it writes a number into `IncomingDamage` on the target's attribute set. That one set then takes it off `Health` and decides about death, XP and the damage number.

The difference between the actors is only **where the box lives** and **who fills it**:

- The **player's** box is on the [[v2 Words to Know#GameMode, GameState and PlayerState|PlayerState]], so it survives death and flying a ship.
- The **Burrower** and the **ship** carry their own box, and neither has any abilities. Their moves are plain C++.
- The **sentinels** share one box for all of them, with its own set of numbers, `UMechSentinelAttributeSet`.

## Mind map

```mermaid
mindmap
  root((Ability system))
    Player mech
      Box on the PlayerState
      Abilities given once
      Refill on each new body
    Burrower
      Is an AMyEnemyChar
      Own box
      No abilities
      Pays XP
    Airship
      Is an APawn
      Own box
      No abilities
      2000 health
    Turret
      Own box
      400 health
    Sentinels
      One shared box
      Server only
    Damage
      Always IncomingDamage
      No health left means Die
      XP to the shooter
```

## The four answers, side by side

| | Player mech | Burrower | Airship | Older enemies |
|---|---|---|---|---|
| **Built on** | `ACharacter` > `AMyCharBase` > `AMyCharPlayer` | `ACharacter` > `AMyCharBase` > `AMyEnemyChar` > `ABurrowerCharacter` | `APawn` > `AAirshipPawn` | `ACharacter` > `AMyCharBase` > `AMyEnemyChar` |
| **ASC and attribute set** | made by `AMyPlayerState` | made by `AMyEnemyChar`, so on the Burrower itself | made by the ship, on the ship | on the enemy itself |
| **[[v2 Words to Know#Owner and avatar\|Owner / avatar]]** | PlayerState / mech | itself / itself | itself / itself | itself / itself |
| **`InitAbilityActorInfo`** | `PossessedBy` (server) and `OnRep_PlayerState` (clients), for every new body | `BeginPlay`, on every machine | `BeginPlay`, on every machine; refreshed when a pilot takes or leaves the wheel | `BeginPlay`, on every machine |
| **Abilities given** | first body only, on the server | never, the list is empty | never | `BeginPlay` |
| **Start numbers** | three effects: Primary, Secondary, Vital. Later bodies: only Vital (refill) | the same three effects, from C++, on the server, right after `BeginPlay` | set directly: `MaxHealth` 2000, `Health` 2000, `Armor` 0 | the same three effects, called from the Blueprint |
| **Level** | PlayerState, starts at 1 | 1, or 1 to 4 from the match difficulty | `ShipLevel` 1, does not change its health | set on the Blueprint |
| **When it dies** | cubes, new body after 5 s | falls limp, gone after 10 s, pays XP | wreck for 25 s, crew thrown off, no XP | ragdoll, gone after 5 s, pays XP |

The **turrets** on the ship work like the ship (400 health, own ASC, no abilities). A **cannonball** has no ASC, only a plain number for its health.

## What happens in time

```mermaid
flowchart TD
  A["Constructor makes the ASC and the attribute set"] --> B{"Whose is it?"}
  B -- "player" --> C["Controller takes a body: InitAbilityActorInfo(PlayerState, mech)"]
  C --> D{"First body?"}
  D -- "yes" --> E["Three effects, then all abilities"]
  D -- "no" --> F["Only refill health and mana"]
  B -- "Burrower" --> G["BeginPlay: InitAbilityActorInfo(this, this)"]
  G --> H["Server: three effects at its level"]
  B -- "airship, turret" --> I["BeginPlay: InitAbilityActorInfo(this, this)"]
  I --> J["Server: writes MaxHealth, Health, Armor"]
```

`MaxHealth` always comes before `Health`, because `Health` can never go above `MaxHealth`.

## One hit, from weapon to XP

```mermaid
flowchart TD
  A["A weapon makes an effect with SetDamageByCaller"] --> B["It writes IncomingDamage on the target's UMyAttributeSet"]
  B --> C{"Lobby, or ship just spawned?"}
  C -- "yes" --> D["Nothing happens"]
  C -- "no" --> E["Health goes down, on the server"]
  E --> F{"Health at 0?"}
  F -- "no" --> G["Hit reaction, damage number"]
  F -- "yes" --> H["Die() on the target"]
  H --> I{"Enemy character or Burrower?"}
  I -- "yes" --> J["XP to the shooter"]
  I -- "no" --> K["No XP: players, ships, turrets"]
```

**Who gets the XP?**

| You kill with | Enemy or Burrower | Sentinel |
|---|---|---|
| Mech weapons, on foot | yes | yes |
| A ship's machine-gun turret | yes | yes |
| A ship's cannon as gunner | yes | no, it counts for the ship |
| Broadside as pilot | no | no |

## While you fly the ship

1. Your abilities are cancelled first, because beam, boost and hover need the mech's controller.
2. Your ASC stays on your PlayerState and its avatar stays the mech. It never moves to the ship.
3. The controller takes the ship, and the ship refreshes its own ASC so it knows who flies it.
4. When you leave, the mech goes through the same steps as a new body, which would refill your health. So the ship first remembers your health and mana and writes them back.

Gunners never leave their mech, so their ASC keeps working.

## Sentinels

There can be hundreds, so they get no ASC each. `AMechSentinelGASProxy` is one hidden actor on the server. For each hit it loads that one sentinel's numbers, runs the effect, and gives the result back to the swarm. See [[v2 Mech Sentinels]].

## Classes

```mermaid
classDiagram
  class UMyAbilitySystemComponent {
    bAbilitiesGiven
    AbilityInputPressed()
  }
  class UMyAttributeSet {
    Health
    Mana
    IncomingDamage
    IncomingXP
    PostGameplayEffectExecute()
  }
  class AMyPlayerState
  class AMyEnemyChar
  class ABurrowerCharacter {
    InitializeBurrowerAttributes()
  }
  class AAirshipPawn
  class AMechSentinelGASProxy
  class UMechSentinelAttributeSet
  AMyPlayerState *-- UMyAbilitySystemComponent
  AMyEnemyChar *-- UMyAbilitySystemComponent
  AMyEnemyChar <|-- ABurrowerCharacter
  AAirshipPawn *-- UMyAbilitySystemComponent
  UMyAbilitySystemComponent --> UMyAttributeSet : works on
  AMechSentinelGASProxy --> UMechSentinelAttributeSet : works on
```

| Class | What it does |
|---|---|
| `UMyAbilitySystemComponent` | The project's ASC. Matches keys to abilities by tag |
| `UMyAttributeSet` | All numbers, and everything that happens when damage or XP arrives |
| `UExecCalc_Damage` | Rolls block and crit. For now they only colour the number |
| `IMyCombatInterface` | `Die()`, `IsDead()`, `GetLevel()`. Anything that can die needs it in C++ |

## What you can change

| To change | Do this |
|---|---|
| Ship health | `MaxHealth` on `BP_AirshipPawn` (turrets: `TurretMaxHealth` on `BP_AirshipTurret`) |
| Burrower health | its three effects under **Burrower, GAS** on `BP_Burrower`, or the Warrior row in `DA_CharClassInfo` |
| Give the mech an ability | add it to `StartupAbilities` on `BP_MyCharMech` |
| Give a passive ability | add it to `PassiveStartupAbilities` |
| XP for a kill | `XPReward` per class in `DA_CharClassInfo` |

## Good to know

- "GiveAbility called on the client, not allowed" in the log is harmless. The clients try, and only the server may.
- Every new round makes new PlayerStates. Only your team is copied, so level and XP start over.
- A new thing that should take damage needs an ASC, a `UMyAttributeSet` **and** `IMyCombatInterface` in C++.

## How it got here

- **Before 3 October:** Talal's own GAS setup, unchanged at its core.
- **15 November:** respawn path (PR 4) and the sentinels' shared box (PR 7).
- **21 November:** the Burrower (PR 8). **22 November:** the mech listens for XP (PR 11).
- **23 to 25 November:** airship, turrets, spawn protection (PRs 16, 19, 20). **28 November:** no damage in the lobby.

## Still open

- A hit on a dying enemy can pay its XP a second time (one missing check, left to Talal because it touches every enemy).
- `MoveSpeed` never reaches the clients.
- Enemies crash on a dedicated server, because their health bar does not exist there.
- Nobody has decided if level and XP should survive the trip back to the lobby.

More detail: [[Redo3 Ability System Setup]] (v1). Talal's own note: [[PlayerState]].

---
← [[v2 Beam and Gun]] · [[Notes from Claude v2]] · next: [[v2 Mech Sentinels]] →
