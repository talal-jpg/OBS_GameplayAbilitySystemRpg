↑ [[Notes from Claude v2]]

# v2 Artifacts and Files

Everything the threads made that is not in the game repo: 57 pages on claude.ai and the project's shared folder.

## In plain words

An **artifact** is a page on claude.ai: a report, a map, a guide or a clickable preview. Click the name to open it. They are private until Talal shares them.

The **project files** are normal files (pictures, videos, Blender files) in the shared folder of the Claude project. Find them in the project's Library.

An artifact shows how things were on its date. When a page here and a v2 note disagree, the v2 note is newer.

## Mind map

```mermaid
mindmap
  root((57 pages))
    World
      Path and bridges 5
      Paving 5
      Tile props and PCG 8
      Look, fog, ice, snow 19
      Speed and breaking 4
    Player
      Grapple 2
      Mech effects 4
    Enemies
      Burrower 1
    Menus
      New looks 5
      Older 3
    Savings report 1
```

## Newest, from December

| Page | What it is |
|---|---|
| [Neon menu](https://claude.ai/artifact/NvDuWTUnKbU63cboBa2VTY) | Main menu look 2 |
| [Mixed menu](https://claude.ai/artifact/Npa45q2vs36zcBcyoja4kg) | Look 3 |
| [Yellow-blue menu](https://claude.ai/artifact/LAFNY4mSEjRYgQXstSSEBX) | Look 4 |
| [Abstract menu](https://claude.ai/artifact/LDtp2QkBB4azopTkQK2TKt) | Look 5 |
| [Game colours menu](https://claude.ai/artifact/7RqctwPhbjioXGDTmacTtS) | Look 6. Pick one: [[v2 Menus and Settings]] |
| [Compute savings](https://claude.ai/artifact/Ucw5UwjfU3XPrBJLnJW4tW) | 13 ways to make the game faster, with the gain of each: [[v2 Pillars and Breaking]] |

## Path and bridges

Notes: [[v2 Hex Path]], [[v2 Hex Platforms]], [[v2 Hex Bridges]]

| Page | What it shows |
|---|---|
| [Hex Platform Flow](https://claude.ai/artifact/Eu9pvSfWyobfjNLSFgcETj) | Clickable map of every function, from the path to the collapse |
| [Hex Bridge Subsystem Map](https://claude.ai/artifact/6aKynVeFcpfGiyfPhNbGxN) | How bridges are planned and built |
| [Lead-Landing Collapse Map](https://claude.ai/artifact/CSc2msP2LYK5pFVdS3oWvQ) | Why platforms no longer collapse when they appear |
| [Hex Path and Bridges](https://claude.ai/artifact/NfkiqDnruAtiAWCZmhkPJm) | First overview, early October |
| [Hex Path Setup Steps](https://claude.ai/artifact/Ek48vnAvDAjafyzAPBKCBD) | Nine steps to put the path into a level |

## Paving

Note: [[v2 Path Paving]]. The patches are all in the game already.

| Page | What it shows |
|---|---|
| [Bridge Path Paving](https://claude.ai/artifact/43thHZGmYWHZmcFtJfSyY9) | Pictures of all rounds, newest first |
| [Path Paving Patch](https://claude.ai/artifact/SsRdkqqLv5XdjYhbntoiWe) | Round 1: stones along the bridge paths |
| [Plaza Paving Patch](https://claude.ai/artifact/7obwugM4KjrfSr529ThMii) | Round 2: the plaza in the middle |
| [Paving Round 3 Patch](https://claude.ai/artifact/SQJaLaijAmnRADk22xdUXa) | Bigger plazas, one side per path |
| [Paving Round 4 Patch](https://claude.ai/artifact/KwJkivcjjyyoCRvGBW7gGP) | A spare side so paths turn less |

## Tile props and PCG

Notes: [[v2 Tile Props]], [[v2 Hex Platforms]]

| Page | What it shows |
|---|---|
| [Hex Platform PCG Walkthrough](https://claude.ai/artifact/5ALhLEyyA4WiJQUPJhmHwe) | The graph that places platforms, 18 steps |
| [Tile Props PCG Walkthrough](https://claude.ai/artifact/EHjsQsqahN8HLqRLxLPRxB) | The graph that places ice, snow and path stones |
| [Hex Tile Props 3](https://claude.ai/code/artifact/3ee24f13-252e-4a40-8df8-d9147f276d0a) | The ice ring on every platform |
| [Hex Tile Props](https://claude.ai/code/artifact/3fba40ce-fd8d-4925-988b-bc7890d8a2ee) | The first version, before the one above |
| [Tile break: ActivateHexLocal to BreakTileProps](https://claude.ai/code/artifact/78ad00e7-ae30-4961-8f8d-7c5aa8a207e7) | How props break with their tile |
| [Hex Ice Cliffs Review](https://claude.ai/artifact/7bUGvhGZWKZZ6wjDRiUFdw) | The ice cliffs that Talal circled, rebuilt |
| [Hex Platform FX Layout](https://claude.ai/artifact/UexDxPmyWaXUWpc7JFNGcP) | Six node chains for fog, snow and dust. [This page](https://claude.ai/artifact/DtgroFen21EEJwPRnNQT1k) only points to it and can be deleted |

## Look, fog, ice and snow

Note: [[v2 Look and Atmosphere]]

| Page | What it shows |
|---|---|
| [Hex Edge Fog](https://claude.ai/artifact/NnwavvPonDrmuK7XvmHViw) | Fog on open platform edges ([earlier draft](https://claude.ai/code/artifact/ee10fa73-b10a-449d-bcb0-6e9e6fc05ffa)) |
| [Atmospherics comparison](https://claude.ai/artifact/KEHABpy1DxnX1jo8d8hrvu) | The atmosphere choices from the same five cameras |
| [Hiding the bottom pillars in fog](https://claude.ai/artifact/HuY1BRsREXufy8jaAT3Aro) | The cheapest way to fade pillars out |
| [Fog fade captures](https://claude.ai/artifact/KtMBGsGDbNymvjjytsZtZb) | The same, measured in the game |
| [Fog volumes under the lower platforms](https://claude.ai/artifact/9Zk3rfWPuRXLDkL3jk7Nki) | An idea that was **not** built |
| [Lower-chain clouds](https://claude.ai/artifact/45raEdu1DAzZZEyqrSBViD) | Clouds around the lower platforms |
| [Hex atmosphere costs](https://claude.ai/artifact/YCtZP4eT7dWwdBVVsVTJ5c) | What fog, snow and torches cost |
| [Ink lines in the hex pillar materials](https://claude.ai/artifact/EMiF3ZxPxgmhrTJSwEAbvi) | How the comic outlines work, node by node |
| [Ink Lines Under Nanite](https://claude.ai/artifact/MKdcuZQ1vEsRdRBTzHUnM8) | Why the lines vanished with Nanite, and the fix |
| [Ice look references](https://claude.ai/artifact/JxABNpmMXfxQFEEm2ry6rE) | The style target and every try |
| [Props outline](https://claude.ai/artifact/L5CsgTcWRGMrUXb69GXLFw), [pillar ink](https://claude.ai/artifact/7NvBEuPhahqSz1jgRM2pYq), [rim line](https://claude.ai/artifact/NdJZ2eUM7jHjcpTKH8PgSR), [snow edge](https://claude.ai/artifact/227oMbLbLvkANcD2wpWLNt), [bridge ink](https://claude.ai/artifact/Qmun4KS5XTtdxXx3XxEDy1) | Five picture pages from the night of 6 November |
| [M_SmallPillarLines](https://claude.ai/artifact/DHgacdaeHb3jF66MNLfnw4) | The bottom pillar material explained |
| [Top Snow Build-up v3](https://claude.ai/artifact/5q3uHYnwrhXckadKeqw5T9) | The snow on the top platforms now |
| [Top Snow Drift Normals](https://claude.ai/artifact/FFPLMSYYgP3A4Bu36BPEdp) | The fix just before it |

## Speed and breaking

Note: [[v2 Pillars and Breaking]]

| Page | What it shows |
|---|---|
| [Hex platform optimization](https://claude.ai/artifact/RfrQAUVQLySq3RjPCVhp8C) | The clean-up that halved the graphics time |
| [LODs vs switching instances off](https://claude.ai/artifact/155GEhSrhCafnhHmYzHMud) | What costs the most, and why |
| [Far-break ISMs](https://claude.ai/artifact/7T68Bs1gquCPMv2ivfgEEh) | Cheap break animation for far tiles |
| [Top pillar GC test](https://claude.ai/artifact/1YcBjoVBnpVsKK9v9YxBpH) | Real broken pieces instead of a baked animation |

The December report [Compute savings](https://claude.ai/artifact/Ucw5UwjfU3XPrBJLnJW4tW) belongs here too.

## Player, enemies and menus

| Page | What it shows | Note |
|---|---|---|
| [GA_GrappleSwing2](https://claude.ai/artifact/Lduv4qKY5tt1DkeBDgPTo2), [map](https://claude.ai/artifact/C8R7XHji58uQoc2CJsGfsj) | The grapple, in full and as one long sheet | [[v2 Grapple Swing]] |
| [Mech FX Reels](https://claude.ai/artifact/4ZyT9YGkn9bKYJ5cTs1nLe) | Videos of the mech's effects | [[v2 Beam and Gun]] |
| [Mech Disintegration: Flow and Structure](https://claude.ai/artifact/RfDZHVmEaWj9bGu8RQ4Q8D) | The death effect now ([first version](https://claude.ai/artifact/ECmYYrJQAPoWGJym7J8tvv)) | [[v2 Mech Character]] |
| [How respawn works](https://claude.ai/artifact/QHZgKzEX3C3aWjN1jForLz) | Coming back ahead of the leader | [[v2 Mech Character]] |
| [Burrower in Unreal](https://claude.ai/artifact/MHNAj2dw7RMVVzB9vC9HfJ) | Import, rig and test report | [[v2 Burrower]] |
| [Main Menu 3 Look](https://claude.ai/artifact/8P51YGjCsdb8Y3y6SRSPYy) | Preview of the yellow menu in the game | [[v2 Menus and Settings]] |
| [Main Menu 3 setup guide](https://claude.ai/artifact/P1fvxL7BRYm7cpPegmvyud) | How to build the menu widgets | [[v2 Menus and Settings]] |
| [Aura Spell Menu Flow](https://claude.ai/artifact/EmiL5reCd4EobeK1q5Dk4e) | From opening the menu to a spell on a key | [[v2 Menus and Settings]] |

## Files in the project folder

**New in December**

| Folder | What is in it | Goes with |
|---|---|---|
| `EnemyInkRenders/` | The sentinel and the Burrower in the new comic look, 7 pictures | PR 30 |
| `TextureConcepts/` | The two looks Talal chose from, A and B | PR 30 |
| `MechSentinelHP/` | The new sentinel head, before and after | PR 30 |
| `MechJetpack/` | The jetpacks: Blender file, export, textures, import script | PR 32 |
| `AirshipKit2/` | The new ship detail: pictures and the first sample | PR 32 |
| `MainMenuNeon/` | The menu previews as files, and the art kits for looks 5 and 6 | menu |

**October and November**

| Files | v1 note with the full list |
|---|---|
| Airship: first model, rig, round 3, play tests | [[Redo3 Files - Airship]], [[Redo3 Files - Airship Rig and Round 2 Model]], [[Redo3 Files - Airship Round 3 Detail]], [[Redo3 Files - Airship Play Tests and Controls]] |
| Burrower: brief, model, two rigs, backups | [[Redo3 Files - Burrower]], [[Redo3 Files - Burrower Brief and Segmentation]], [[Redo3 Files - Burrower Model and Renders]], [[Redo3 Files - Burrower Rig v1]], [[Redo3 Files - Burrower Rig v2 and UE Export]], [[Redo3 Files - Burrower USD and Source Backups]] |
| Sentinel model | [[Redo3 Files - Mech Sentinel]] |
| Beam, gun, death and respawn effects | [[Redo3 Files - Beam and Gun FX]], [[Redo3 Files - Mech Death and Respawn FX]] |
| Path, bridges, platform graph, paving, props | [[Redo3 Files - Hex Path and Bridges]], [[Redo3 Files - Hex Platform PCG]], [[Redo3 Files - Path Paving]], [[Redo3 Files - Hex Tile Props]] |
| Ice, ink, snow, edge mask | [[Redo3 Files - Hex Ice Look and Ink Lines]], [[Redo3 Files - Snow and Ice Pillar Materials]], [[Redo3 Files - Hex Edge Mask]] |
| Grapple, minimap, speed reports | [[Redo3 Files - Grapple Swing]], [[Redo3 Files - Hex Minimap]], [[Redo3 Files - Profiling Reports]] |
| VFX showreel, four versions | [[Redo3 Files - VFX Showreel]] |
| Pictures Talal sent | [[Redo3 Files - Talal Uploads]] |

## Good to know

- The showreel's full quality version is only on Talal's PC. The folder has smaller previews.
- One note per page, with a longer summary: [[Redo3 Artifacts Index]] (v1).

---
← [[v2 Tools and Testing]] · [[Notes from Claude v2]] · back to the start: [[v2 Hex Path]] →
