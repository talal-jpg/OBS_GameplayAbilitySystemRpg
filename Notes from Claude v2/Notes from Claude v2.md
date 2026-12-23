↑ [[Indexing]]

# Notes from Claude v2

Short and simple notes about everything Claude has made for the game, from 3 October to 23 December 2026. New here? Read this page, then go wherever you like.

## The game in one minute

You are a **mech** on an endless path of hexagon platforms, high above the clouds. The path grows in front of whoever leads and **falls apart behind them**, so nobody can stay where they are.

You run, double jump, hover, boost and swing on a rope. You shoot a gun and a beam that hits everything near its target.

Two kinds of enemies hunt you: a **swarm** of flying sentinels, and the **Burrower**, a big flying worm that drills through platforms and bridges.

In a **match** there are two teams with one **airship** each. Fly it, man its guns, defend it. The team whose ship has no lives left has lost.

## Everything on one map

```mermaid
mindmap
  root((The game))
    World
      Endless hex path
      Platforms and bridges
      Stone paths, ice, snow
      Tiles that break
      Minimap
      Caves, not in yet
    You
      The mech
      Jump, hover, swing
      Beam and gun
      Abilities, health, XP
    Enemies
      Sentinel swarm
      Burrower
    Match
      Airship and its guns
      Two teams, ship lives
      Lobby and menus
    Behind the scenes
      Tools and tests
      Threads and pull requests
      Pages and files
```

## How the parts work together

**The path moves with you:**

```mermaid
flowchart TD
  L["The leader runs forward"] --> P["Hex path grows a new segment"]
  L --> CO["Platforms behind the leader collapse"]
  P --> PL["Hex platforms appear, nearest first"]
  P --> SW["A wave of sentinels starts"]
  PL --> BR["Bridges, stone paths, ice and rocks"]
  CO --> MM["Minimap, bridges and props follow"]
```

**Enemies and ships come on top:**

```mermaid
flowchart TD
  SW["Sentinels: one wave per segment"] --> Y["They hunt you, and the ship you use"]
  BU["Burrower: one per player, on a timer"] --> Y
  BU --> C["It also cuts tiles and breaks bridges"]
  M["Match: two teams, one airship each"] --> F["Crews fly, shoot and defend their ship"]
  Y --> D["A ship is destroyed: one life gone"]
  F --> D
  D --> E["No lives left: the other team wins"]
```

## Five ideas that explain almost everything

1. **The server decides, everybody else shows it.** Damage, collapse, enemies and matches are worked out on one machine, the host. Your own moves happen on your screen at once and the server checks them. → [[v2 Words to Know#Server, client and host]]
2. **Same seed, same world.** The server does not send thousands of tiles. It sends one number, and every machine builds the same thing from it. → [[v2 Words to Know#Seed]]
3. **The leader moves the world.** Whoever is furthest ahead makes the path grow, and every platform behind them collapses. → [[v2 Hex Path]]
4. **One ability system for everything that has health.** Mech, enemies, ship and turrets all use the same kind of health, damage and effects. → [[v2 Ability System]]
5. **C++ holds the logic, Blueprints hold the numbers and the look.** Each page tells you where to turn the knobs, and a number in a Blueprint wins over the one in C++.

## All pages

**Start here**
- [[v2 Words to Know]]: every technical word in plain language. All pages link to it.
- [[v2 Still To Do]]: decisions, PC work, tests and known bugs in one list.

**The world**
- [[v2 Hex Path]]: the path that grows, and who leads.
- [[v2 Hex Platforms]]: where platforms appear and how big they are.
- [[v2 Hex Bridges]]: which platforms get connected, and how bridges fall.
- [[v2 Path Paving]]: stone paths and plazas on the platforms.
- [[v2 Tile Props]]: ice, snow and rocks that break with their tile.
- [[v2 Pillars and Breaking]]: how platforms collapse, and what makes the game slow.
- [[v2 Look and Atmosphere]]: ice, ink lines, snow, fog and light.
- [[v2 Hex Caves]]: long caves with two tracks. **Not in the game yet.**
- [[v2 Minimap]]: the small map in the corner.

**You**
- [[v2 Mech Character]]: what the mech can do, dying, coming back.
- [[v2 Jump and Hover]]: jump, double jump, hover.
- [[v2 Grapple Swing]]: the rope.
- [[v2 Beam and Gun]]: weapons, splash damage and effects.
- [[v2 Ability System]]: health, damage, XP, and when each character gets its abilities.

**Enemies**
- [[v2 Mech Sentinels]]: the swarm.
- [[v2 Burrower]]: the worm.

**Ships and matches**
- [[v2 Airship]]: flying, guns, crew.
- [[v2 Airship Model]]: how the ship is built and moves.
- [[v2 Matches and Lobby]]: teams, lives, rules, lanes, lobby.
- [[v2 Menus and Settings]]: main menu, options, spell menu, the new looks.

**Behind the scenes**
- [[v2 Tools and Testing]]: how work gets into the game, every test command.
- [[v2 Artifacts and Files]]: 57 pages on claude.ai and the shared files.
- [[v2 History]]: what happened when.
- [[v2 Threads]]: all 74 threads, one line each.
- [[v2 PRs and Branches]]: what is in the game and what waits.

## In the game, and not yet

| In the game (`redo3`) | Written, waiting for the PC |
|---|---|
| Path, platforms, bridges, paving, props, ice and ink look | Caves (PR 31), ships make the path grow (PR 29) |
| Mech, jump, hover, swing, beam, gun | Grapple pull-in (PR 33), bouncing shots (PR 28), jetpacks (PR 32) |
| Sentinels, Burrower | Smooth swarm and comic look (PR 30), hoses in the physics asset (PR 26) |
| Airship, turrets, matches, lobby | Slower flight, fuel, safer crew (PR 27), more ship detail (PR 32) |
| Main menu, options, Esc menu | One of six new menu looks |

Everything on the right has never been compiled or played. In the notes it stands in a box called **Not in your game yet**.

## How to read a page

Every system page has the same parts: *In plain words*, a mind map, how it works step by step, the classes, **what you can change**, good to know, how it got here, and what is still open. Distances in the tables are the numbers you see in Unreal, in [[v2 Words to Know#Units|centimetres]], with metres in brackets. Path distances are for normal size; **in StartupMap the path is twice as big** ([[v2 Words to Know#HexRadius|why]]).

Want every detail, every function and every commit? That is what the first set is for: [[Notes from Claude v1]].

---
Start: [[v2 Words to Know]] · [[v2 Hex Path]] · [[v2 Still To Do]]
