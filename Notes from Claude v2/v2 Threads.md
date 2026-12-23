↑ [[Notes from Claude v2]]

# v2 Threads

All 74 threads of the project, by topic, with one line on what came out of each.

## In plain words

A [[v2 Words to Know#Thread|thread]] is one conversation with Claude about one piece of work. Some built a big system, some only answered a question. The name leads to the full record of the thread: what Talal asked, what was built, decided and left open. Nine have no v1 record (the eight newest and the one that writes these notes). Their names open the thread itself.

## Mind map

```mermaid
mindmap
  root((74 threads))
    Path, platforms, bridges 20
    Tiles, breaking and look 12
    Player and weapons 16
    Enemies 3
    Airship, match, menus 9
    Tools, PC and notes 14
```

## Path, platforms and bridges (20)

| Started | Thread | What came out of it |
|---|---|---|
| 5 Oct | [[Redo3 Threads#Continue the AuraProj session\|Continue the AuraProj session]] | A summary of the very first Claude session |
| 5 Oct | [[Redo3 Threads#Mind map of hex collapse changes\|Mind map of hex collapse changes]] | A clickable map of the collapse |
| 5 Oct | [[Redo3 Threads#Playtest the platform collapse fix\|Playtest the platform collapse fix]] | Stopped, the PC could not be reached |
| 5 Oct | [[Redo3 Threads#Natural hex platform layout in PCG\|Natural hex platform layout in PCG]] | Streams, rings, heights and an upper chain → [[v2 Hex Platforms]] |
| 5 Oct | [[Redo3 Threads#Track leaders by spline distance\|Track leaders by spline distance]] | Platforms know how far along they are, players get ranked → [[v2 Hex Path]] |
| 6 Oct | [[Redo3 Threads#Natural bridge placement\|Natural bridge placement]] | A new bridge planner, no more crossing bridges → [[v2 Hex Bridges]] |
| 6 Oct | [[Redo3 Threads#Chain activation frequency in MyHexPlatform\|Chain activation frequency in MyHexPlatform]] | Answer: where the collapse speed was set |
| 7 Oct | [[Redo3 Threads#Platform activation logic fix\|Platform activation logic fix]] | A landing leader releases every platform up to them |
| 7 Oct | [[Redo3 Threads#platform and bridge system uptill hex radius scale\|platform and bridge system uptill hex radius scale]] | One number, `HexRadius`, scales everything. Tidy graph, wooden bridge |
| 8 Oct | [[Redo3 Threads#Bridge rails follow spline tangent\|Bridge rails follow spline tangent]] | Rails lean with the bridge |
| 9 Oct | [[Redo3 Threads#Hex platform and bridge minimap\|Hex platform and bridge minimap]] | The minimap → [[v2 Minimap]] |
| 14 Oct | [[Redo3 Threads#Count PCG spline sample points\|Count PCG spline sample points]] | Answer: counting points on a path in PCG |
| 15 Oct | [[Redo3 Threads#Spline direction at hex platforms\|Spline direction at hex platforms]] | Answer: reading the path's direction in PCG |
| 22 Oct | [[Redo3 Threads#Hex PCG graph walkthroughs\|Hex PCG graph walkthroughs]] | Two pages that explain the graphs node by node |
| 22 Oct | [[Redo3 Threads#Collapsing bridges\|Collapsing bridges]] | Bridges fall from the broken end, torches |
| 25 Oct | [[Redo3 Threads#Pave bridge paths with stone patterns\|Pave bridge paths with stone patterns]] | Stone paths and plazas → [[v2 Path Paving]] |
| 31 Oct | [[Redo3 Threads#Restore narrower v1 bottom bridge\|Restore narrower v1 bottom bridge]] | Passed on to "Collapsing bridges", which did it |
| 1 Nov | [[Redo3 Threads#Tune platform collapse and build order\|Tune platform collapse and build order]] | Collapse behind the leader, nearest built first (PR 15) |
| 13 Dec | [Extend hex path for ships ahead](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLc1hkxh6yWZ6GBVttVpucvFz) | Ships make the path grow (PR 29, open) |
| 15 Dec | [Build hex caves and find compute savings](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcVERrKqf4xt4TDkEkn2fpB7) | Caves (PR 31, open) and the list of 13 savings → [[v2 Hex Caves]] |

## Tiles, breaking and look (12)

| Started | Thread | What came out of it |
|---|---|---|
| 14 Oct | [[Redo3 Threads#Hex edge mask in material\|Hex edge mask in material]] | Tiles know which side is open → [[v2 Look and Atmosphere]] |
| 16 Oct | [[Redo3 Threads#Rocks and ruins on hex tiles\|Rocks and ruins on hex tiles]] | Rocks and ruins that break with their tile, ice shard crown → [[v2 Tile Props]] |
| 17 Oct | [[Redo3 Threads#Overlapping Geometry Collections\|Overlapping Geometry Collections]] | Ice cliffs, walkways, stone bridges, breaking lower pillars (PR 5) |
| 20 Oct | [[Redo3 Threads#Hex grid instances face outward\|Hex grid instances face outward]] | Pillars turned to face outward |
| 20 Oct | [[Redo3 Threads#Tile index check when props break\|Tile index check when props break]] | Answer: how a tile finds its props |
| 20 Oct | [[Redo3 Threads#Fog on platform edges\|Fog on platform edges]] | Fog on open edges |
| 20 Oct | [[Redo3 Threads#Break effects only near the player\|Break effects only near the player]] | Pieces only within 50 m of your player |
| 24 Oct | [[Redo3 Threads#Add far-break ISMs for distant tiles\|Add far-break ISMs for distant tiles]] | Graphics time halved, upper pillars break, far falls → [[v2 Pillars and Breaking]] |
| 25 Oct | [[Redo3 Threads#Fix and extend the hex ink lines\|Fix and extend the hex ink lines]] | The ice look and the comic ink lines |
| 30 Oct | [[Redo3 Threads#Optimize the hex atmosphere effects\|Optimize the hex atmosphere effects]] | Pillars fade into fog, clouds, cheaper torches |
| 31 Oct | [[Redo3 Threads#Build material from ArtStation reference\|Build material from ArtStation reference]] | Hex rock pillars, glacier sides, soft snow |
| 15 Nov | [[Redo3 Threads#Make hex platform bottom pillars breakable\|Make hex platform bottom pillars breakable]] | Passed on to "Overlapping Geometry Collections" |

## Player and weapons (16)

| Started | Thread | What came out of it |
|---|---|---|
| 5 Oct | [[Redo3 Threads#Wispy smoke ribbon on muzzle flash\|Wispy smoke ribbon on muzzle flash]] | Smoke at the gun's muzzle |
| 5 Oct | [[Redo3 Threads#Niagara damage numbers\|Niagara damage numbers]] | Damage numbers as particles → [[v2 Beam and Gun]] |
| 7 Oct | [[Redo3 Threads#Spider-Man grapple swing ability\|Spider-Man grapple swing ability]] | The swing → [[v2 Grapple Swing]] |
| 10 Oct | [[Redo3 Threads#Recent CR_Mech changes\|Recent CR_Mech changes]] | The mech's rig put back to the saved version |
| 10 Oct | [[Redo3 Threads#ASC tag changed delegate\|ASC tag changed delegate]] | Answer: `RegisterGameplayTagEvent` |
| 10 Oct | [[Redo3 Threads#Beam hit impact effect\|Beam hit impact effect]] | Comic frames when the beam hits |
| 13 Oct | [[Redo3 Threads#Beam and gunshot Niagara effects\|Beam and gunshot Niagara effects]] | Beam, gun shot, death and respawn effects |
| 18 Oct | [[Redo3 Threads#Mech physics joint limits\|Mech physics joint limits]] | Limits on all 17 joints of the mech |
| 18 Oct | [[Redo3 Threads#Death delegate compile error\|Death delegate compile error]] | Build error fixed, death works on every machine |
| 22 Oct | [[Redo3 Threads#Hard landing montage\|Hard landing montage]] | A roll after a hard landing (PR 1 closed, change is in) |
| 15 Nov | [[Redo3 Threads#Respawn players ahead of leader\|Respawn players ahead of leader]] | Come back ahead of the leader (PR 4) → [[v2 Mech Character]] |
| 22 Nov | [[Redo3 Threads#Add double jump before hover mode\|Add double jump before hover mode]] | Double jump, then hover (PRs 13, 17) → [[v2 Jump and Hover]] |
| 22 Nov | [[Redo3 Threads#Merge double jump PR\|Merge double jump PR]] | Merged PR 13 |
| 24 Nov | [[Redo3 Threads#Add beam splash damage and effects\|Add beam splash damage and effects]] | The beam hurts everything near the target (PRs 18, 24, 25) |
| 13 Dec | [Add bounce damage to gunshot ability](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcXBefMd86bYYZr9hnN1M9qV) | Shots jump to more enemies (PR 28, open) |
| 23 Dec | [Add grapple pull-in for lower targets](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcQfjWWVEvXo4hPrxpTSQh6s) | The rope pulls you down to a target (PR 33, open) |

## Enemies (3)

| Started | Thread | What came out of it |
|---|---|---|
| 5 Nov | [[Redo3 Threads#Model, rig and export the burrower creature\|Move Burrower hose bodies into physics asset]] | The whole Burrower, from model to enemy (PRs 8, 14, 23; 26 open). Its old name: "Model, rig and export the burrower creature" → [[v2 Burrower]] |
| 15 Nov | [[Redo3 Threads#sentinel swarm waves\|sentinel swarm waves]] | The sentinels (PRs 3, 6, 7, 9 to 12, 21) → [[v2 Mech Sentinels]] |
| 13 Dec | [Texture the sentinels and Burrower](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcS9ZCmU2QHXekX24V6ArypH) | Lag fix, new head, comic look (PR 30, open) |

## Airship, match and menus (9)

| Started | Thread | What came out of it |
|---|---|---|
| 30 Oct | [[Redo3 Threads#Build full main menu system\|Build full main menu system]] | All menus (PR 2), and the menu looks to choose from → [[v2 Menus and Settings]] |
| 30 Oct | [[Redo3 Threads#Set up Blender MCP and model airship\|Set up Blender MCP and model airship]] | The airship, its guns, the matches and the lobby (PRs 16, 19, 20, 22) → [[v2 Airship]] |
| 23 Nov | [[Redo3 Threads#Open airship draft PR\|Open airship draft PR]] | Opened PR 16 |
| 23 Nov | [[Redo3 Threads#Merge airship and air jump PRs\|Merge airship and air jump PRs]] | Merged PRs 16 and 17 |
| 28 Nov | [[Redo3 Threads#Open airship PR A for review\|Open airship PR A for review]] | PR 19 |
| 28 Nov | [[Redo3 Threads#Open airship PR B for review\|Open airship PR B for review]] | PR 20 |
| 29 Nov | [[Redo3 Threads#Open airship round 3 PR\|Open airship round 3 PR]] | PR 22 |
| 13 Dec | [Stop ship hits hurting the crew](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcGYar31J8yboSvzhZ63MdXG) | Pace, fuel, free guns, safe crew (PR 27, open) |
| 16 Dec | [Detail airship with jetpack kit](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcHxtDpGt7CzK7aE66sv19kD) | Mech jetpacks, more ship detail (PR 32, open) → [[v2 Airship Model]] |

## Tools, PC and notes (14)

| Started | Thread | What came out of it |
|---|---|---|
| 5 Oct | [[Redo3 Threads#Explore AuraRedo2 and work in flight\|Explore AuraRedo2 and work in flight]] | A first look at the repo |
| 5 Oct | [[Redo3 Threads#Bring pinned artifacts into project\|Bring pinned artifacts into project]] | Three older pages added to the project |
| 7 Oct | [[Redo3 Threads#Commit and push current state\|Commit and push current state]] | 54 files pushed |
| 18 Oct | [[Redo3 Threads#Where Nanite is disabled\|Where Nanite is disabled]] | Answer: where Nanite and Lumen are switched, and a full disk → [[v2 Tools and Testing]] |
| 18 Oct | [[Redo3 Threads#Unpushed commits count\|Unpushed commits count]] | 17 commits pushed, asset packs kept out of git |
| 20 Oct | [[Redo3 Threads#CPU profile during play\|CPU profile during play]] | What makes the game slow, and the slow second Play fixed |
| 15 Nov | [[Redo3 Threads#Push local changes to GitHub\|Push local changes to GitHub]] | 31 commits with a month of work from the PC |
| 21 Nov | [[Redo3 Threads#Keep PC awake until tasks finish (1st)\|Keep PC awake until tasks finish]] ([[Redo3 Threads#Keep PC awake until tasks finish (2nd)\|2nd]], [[Redo3 Threads#Keep PC awake until tasks finish (3rd)\|3rd]], [[Redo3 Threads#Keep PC awake until tasks finish (4th)\|4th]]) | Four threads, 21 to 28 November, that kept the PC from sleeping |
| 22 Nov | [Write concise Claude v2 notes](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcGvTADW9UfPUhFJDo6G4Dwc) | The v1 notes and these v2 notes |
| 29 Nov | [[Redo3 Threads#Build real-time VFX showreel\|Build real-time VFX showreel]] | Talal's showreel in four versions |
| 23 Dec | [Script all pending desktop PC work](https://claude.ai/code/project/chan_01Spzu5fNbYB2wfTMSDFqGLc?thread=cmsg_01Spzu5fNbYB2wfTMSDFqGLcLv98ivwPYTDE3pssDDtdSr) | One script for all open pull requests (being written) |

---
← [[v2 History]] · [[Notes from Claude v2]] · next: [[v2 PRs and Branches]] →
