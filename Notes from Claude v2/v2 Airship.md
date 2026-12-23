↑ [[Notes from Claude v2]]

# v2 Airship

The 52 m ship you can walk on, fly, and fight from with a crew: how it moves, its guns, its health and its ability system.

## In plain words

The ship is one heavy physics body (40 tonnes). The server pushes it with forces at its four thrusters and two fans, so it leans and drifts like something heavy. Everything you see turning, the wheel, the thrusters, the cannons, is a rigged mesh on top that only follows.

One player stands at the wheel and presses **F** to fly. Others press **F** next to a gun to fire it. The others can walk around on the deck, even while it flies.

The ship has its own health (2000). It is hurt by everything that can hurt an enemy.

## Mind map

```mermaid
mindmap
  root((Airship))
    Flying
      F at the wheel
      Point and Fly
      Three other schemes
    Guns
      4 cannons
      2 machine guns
      Any player can man one
      Pilot fires the free ones
    Health
      2000
      Turrets 400 each
      Wreck for 25 s
    Ability system
      Its own
      No abilities
      Pilot keeps theirs
    Empty ship
      Drifts, then holds still
      Or follows its lane
    Open in PR 27
      Slower flight
      Fuel off the lane
      Crew safe on deck
```

![[redo3_r2a_helm_on_planks.jpg]]

## Flying it

```mermaid
flowchart TD
  A["F within 1.5 m of the wheel"] --> B["Your abilities stop, the mech stays at the wheel"]
  B --> C["Your controller takes the ship"]
  C --> D["Your machine reads keys and camera, sends them 30 times a second"]
  D --> E["Server pushes the ship with forces"]
  E --> F["Every machine gets its position"]
  F --> G["Thrusters, fans, wheel and flames follow"]
  C --> H["F again: you are back in the mech at the wheel"]
  H --> I["The empty ship drifts on slowly, then holds its place"]
```

| Key | On the ship |
|---|---|
| Mouse | **the ship turns to where you look** (Point & Fly) |
| W / S | forward, back |
| A / D | sidestep |
| Q / E | turn with keys |
| Space / Ctrl | up, down |
| Shift | boost |
| X | brake |
| Left mouse | fire: the front machine guns if you look ahead, a broadside if you look to a side |
| Hold right mouse | look around freely, the ship keeps its course and turns its side to your target |
| Wheel | zoom |
| F | leave |

**Speeds:** 48 m/s, 87 with boost. It turns 30 to 45 degrees per second.

**Four ways to steer** are built in: Classic, Galleon, Sky Racer and Point & Fly. Point & Fly won a test by three judges with 22.3 points, just ahead of Sky Racer with 22.1. Try another one with `Aura.Airship.Scheme 0`, `1`, `2` or `3`.

**Getting on board:** the deck is at least 12.5 m above flat ground. Hover and boost up to it, or in a match pull yourself up with the grapple ([[v2 Grapple Swing]]).

## The guns

| | 4 deck cannons | 2 machine-gun turrets, front deck |
|---|---|---|
| Fires | a 1 m ball every 1.5 s, in an arc | 10 rounds a second, overheats after 3 s |
| Damage | 60, and less out to 6 m around | 4 times the mech's gun |
| Range | about 240 m | 250 m |
| Special | balls can be shot down in the air (health 30) | can be destroyed (health 400) |

- **Gunner:** press F within 3.5 m of a gun. You aim with your own camera and keep your abilities.
- **Pilot:** fires every gun nobody mans.
- The aim line already counts the ball's drop and the ship's own movement.

![[redo3_r2a_cannonball_arc_splash.jpg]]

## Its class and ability system

This is what Talal asked about in particular:

| Question | Answer |
|---|---|
| What class is it? | `BP_AirshipPawn` > `AAirshipPawn` > `APawn`. It is **not** a character |
| Where is the [[v2 Words to Know#ASC\|ASC]]? | On the ship itself, made in its constructor |
| Attribute set? | The normal `UMyAttributeSet`, so every weapon works on it |
| Owner and avatar? | Both are the ship |
| When does `InitAbilityActorInfo` run? | In `BeginPlay`, on every machine. It is refreshed when a pilot takes or leaves the wheel, so it knows whose ship it is |
| When does it get abilities? | **Never.** Flying and firing are plain C++ with their own keys (`IMC_Airship`) |
| How does it get its health? | The server writes `MaxHealth` 2000, then `Health`, then `Armor` 0. No effects |
| Its level? | `ShipLevel` 1. Used for the damage it deals, not for its health |
| The pilot's own ability system? | Stays on the pilot's PlayerState, with the mech as its body. Health and mana are remembered and written back when they leave |

Each **turret** is its own actor (`AAirshipTurret`) with the same setup and 400 health.

**When it dies:** it becomes a burning wreck for 25 s and throws the crew off alive. No XP. In a match it costs the team a ship life ([[v2 Matches and Lobby]]).

## Who gets hurt

- A hit on the ship also costs the pilot and each gunner **a quarter** of it. PR 27 turns this off (see below).
- The swarm attacks a ship only while somebody flies it or mans a gun. One bullet in four aims at a turret.
- Your own ship never hurts its riders.

## Classes

```mermaid
classDiagram
  class AAirshipPawn {
    MaxHealth 2000
    ControlScheme
    BoardPilot()
    UnboardPilot()
    Die()
  }
  class UAirshipFlightComponent {
    ApplyForces()
  }
  class UAirshipPilotComponent {
    F key
    gunner view
  }
  class UAirshipLaneComponent {
    team lanes
  }
  class AAirshipTurret {
    400 health
  }
  class AAirshipCannonball {
    arc and splash
  }
  class UAirshipSubsystem {
    list of ships
    console commands
  }
  AAirshipPawn *-- UAirshipFlightComponent
  AAirshipPawn *-- UAirshipLaneComponent
  AAirshipPawn --> AAirshipTurret : spawns 2
  AAirshipPawn --> AAirshipCannonball : fires
  UAirshipSubsystem --> UAirshipPilotComponent : one per player
  UAirshipPilotComponent --> AAirshipPawn : board, man a gun
```

| Class or asset | What it does |
|---|---|
| `AAirshipPawn` | The ship: body, camera, input, guns, health, crew |
| `UAirshipFlightComponent` | The flying: turns keys into forces, holds an empty ship still |
| `UAirshipPilotComponent` | On every player controller: what F does, the gunner's view |
| `UAirshipSettings` | Project Settings > Game > **Airship** |
| `UAirshipHUDWidget` | Speed, health and gun display, drawn in C++ |
| `ABP_Airship`, `CR_Airship` | Move wheel, thrusters, fans and cannons ([[v2 Airship Model]]) |

## What you can change

| Setting | Where | Default |
|---|---|---|
| `MaxHealth` | `BP_AirshipPawn` | 2000 |
| `ControlScheme` | `BP_AirshipPawn` | Point & Fly |
| `CannonballDamage`, `CannonCooldown`, `CannonballSpeed` | `BP_AirshipPawn` | 60, 1.5 s, 7000 |
| `SplashRadius`, `BallMaxHealth` | `BP_AirshipCannonball` | 600 (6 m), 30 |
| `TurretGunDamageMultiplier` | Project Settings > Airship, Turrets | 4 |
| `CrewDamageShare`, `SwarmTurretAimChance` | same, Crew | 0.25, 0.25 |
| `HelmReach` | same | 150 (1.5 m) |
| `DriverTurretArcDeg` | same, Turrets | 50 degrees to each side of the bow |

**Try it** (on the host): `Aura.Airship.Spawn`, `Aura.Airship.Board`, `Aura.Airship.Damage 500`, `Aura.Airship.Kill`, `Aura.Airship.Mount 0 4`. The test map is `L_AirshipTest`.

> [!warning] Not in your game yet: PR 27
> - **Slower flight.** Project Settings > Airship > *Point & Fly pace*: 5, 7.5 (default) or 10 times slower, so cruise is 9.7, 6.5 or 4.8 m/s. Turning slows down less. Switch live with `Aura.Airship.PFPace 0` to `3`.
> - **Fuel off the lane.** In a match a team ship has 45 s outside its lane, then the lane flies it home. It refills in 15 s. A FUEL row shows it.
> - **Crew only hurt when hit themselves.** `CrewDamageShare` becomes 0. A bullet has to hit the player's own body.
> - **Guns turn with you.** A manned turret turns all the way round, a manned cannon 90 degrees each way.
> - **Rig bodies in the physics asset**, like the Burrower's hoses (PR 26).

## Good to know

- With Talal's local gun damage of 1000, one turret bullet does 4000 and destroys a ship. Matches use fixed numbers instead.
- A key that is on foot but not in `IMC_Airship` still fires the mech's ability while you fly.
- There is no menu for the control scheme yet, only the setting and the console.
- XP earned while flying is lost, and hits on a ship show no damage number.

## How it got here

- **22 to 23 November:** the flying ship and the four schemes (PR 16; threads "Set up Blender MCP and model airship", "Open airship draft PR", "Merge airship and air jump PRs").
- **25 to 28 November:** turrets, gunners, crew damage, the real deck (PR 19, "Open airship PR A for review"). Then lanes and matches (PR 20, "Open airship PR B for review").
- **13 December:** pace, fuel, crew damage off, free guns (thread "Stop ship hits hurting the crew", PR 27, open).

## Still open

- All balance numbers are first guesses.
- The rails do not stop you, you can walk off the edge.
- A ship on a client shakes a little with a slow connection.
- Playing it on StartupMap was never tested by script; Talal wanted to try it in person.

More detail: [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]] (v1).

---
← [[v2 Burrower]] · [[Notes from Claude v2]] · next: [[v2 Airship Model]] →
