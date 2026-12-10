↑ [[Redo3 Changes Index]]

# Branches and PRs

AuraRedo3 · talal-jpg/AuraRedo2 · 24 Claude branches · 25 pull requests · 2026-10-03 to 2026-11-29 (UTC+8)

All the work since the baseline `fc9a077` "before start using claude." lives on the `redo3` branch. Work reached `redo3` in four ways: commits made straight on `redo3` (by a session on Talal's PC or pushed by a thread), Claude branches merged locally on the PC, pull requests merged on GitHub, and the 2026-11-15 batch that put a month of uncommitted PC work into topic commits. `main` is still at `8136fa2` (2026-04-21), from before this run, and was not touched.

`redo3` is now at `9085161` (PR #25, the beam splash follow-up, 2026-11-29 15:55). Every pull request except the closed PR #1 is merged, #2 to #25. One commit is not merged: `059571e` on `claude/project-thread-0emzt1` (2026-11-29 11:51), which updates the airship match harness and notes for the Burrower change in PR #23. It was made after PR #22 merged and has no pull request.

The first version of these notes stopped at `2c7d311` (PR #8, 2026-11-22 06:48). PRs #9 to #25 came after it, from five new branches and two older ones: the Mech Sentinel updates, the double jump, the Burrower's death motion and orbit, the collapse order, the airship with its matches and lobby, and the beam splash.

## Mind map

Everything on this page in one map: the ways work reached `redo3`, every branch and pull request, the merge commits, the two long-lived branches and what is still open. The tables below give the full branch names, commits and times.

```mermaid
mindmap
  root((redo3 and its branches))
    How work reached redo3
      Straight commits
      Merges on Talal's PC
      Pull requests on GitHub
      The 11-15 batch
      main untouched at 8136fa2
    Straight on redo3
      Spell menu fixes
      Hex path and bridges
      HexRadius, also on 6klx6h
      Minimap fixes, also on gbr4lv
      PCG and wooden bridge, 6oj0y2
      Stone bridges and props 2, 2426yz
      10-18 push and Fab ignore
      Bridge collapse, rbw5mj
      Hard landing afc2918
    Merged on the PC
      10-10 minimap 13pepw
      10-10 grapple swing 9166ug
      10-10 activation 8o9mos
      10-10 to 10-11 swing animation 99vjzu
      10-11 beam impacts 8c5juy
      10-16 tile props pca24g
      11-15 MainMenu3, props 3, pillars
    The 11-15 batch, weyt5l
      Three old branches merged
      31 topic commits at 14:18
      Glacier ice 1e23b9d
      redo3 fast-forwarded
    Pull requests
      PRs 1 to 8
        PR 1 hard landing, closed
        PR 2 MainMenu3
        PR 3 sentinel swarm
        PR 4 respawn
        PR 5 bottom pillar GC
        PR 6 swarm crash fix
        PR 7 segment waves
        PR 8 Burrower
      PRs 9 to 25
        PR 9 to 12 sentinel updates
        PR 13 and 17 double jump
        PR 14 and 23 Burrower
        PR 15 collapse order
        PR 16, 19, 20, 22 airship
        PR 18, 24, 25 beam splash
        PR 21 sentinel lanes
    46 merge commits
      24 PR merges
      12 branch merges on the PC
      8 merges of redo3 into branches
      e5ba6a5 PR B into the airship branch
      a1f1cc2 joins beam splash copies
    Long-lived branches
      Burrower 78otz4
        Separate project copy
        From 21ba7cc, before PR 7
        dacbbda, no conflicts
        PRs 8, 14 and 23
      Airship 0emzt1
        PR 16 pawn and controls
        PR 19 turrets and crew
        PR 20 matches and lobby
        PR 22 round 3 ship
        059571e not merged
    Open items
      059571e, no PR or PIE run
      q3b3hx can be deleted
      Merged branches still on origin
      Burrower work copy and backup
      main still at 8136fa2
```

## How it fits together

The graph shows the main merges in order. Branch names are shortened; the table below gives the full names.

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'redo3'}} }%%
gitGraph
    commit id: "fc9a077 baseline"
    commit id: "45f0aa8 spell menu"
    commit id: "17605e3 hex path"
    commit id: "e7a2588 bridges"
    commit id: "55f9c66 HexRadius"
    branch activation
    commit id: "3c75a1c activation"
    checkout redo3
    branch swing
    commit id: "157aa06 swing v1"
    commit id: "e038cc3 swing v2"
    checkout redo3
    branch minimap
    commit id: "a3513e0 minimap"
    checkout redo3
    merge minimap id: "367eef8"
    merge swing id: "bcf1566"
    merge activation id: "dc10778"
    branch swinganim
    commit id: "c3cb456 swing phase"
    checkout redo3
    merge swinganim id: "8142c94"
    branch beamimpact
    commit id: "7b77a84 beam impacts"
    checkout redo3
    merge beamimpact id: "720c0e4"
    commit id: "4c227a0 wooden bridge"
    branch tileprops
    commit id: "7f31267 tile props"
    checkout redo3
    merge tileprops id: "e71e986"
    commit id: "19f78da stone bridges"
    commit id: "cedd511 Oct 18 push"
    checkout tileprops
    commit id: "f415ce4 props 3"
    checkout redo3
    branch pillarsout
    commit id: "6a10353 pillars outward"
    checkout redo3
    branch hardlanding
    commit id: "dc82566 PR 1" type: REVERSE
    checkout redo3
    commit id: "afc2918 hard landing"
    commit id: "8d98fd7 bridge collapse"
    branch mainmenu3
    commit id: "477dba4 MainMenu3"
    checkout redo3
    merge mainmenu3 id: "a22e41b PR 2"
    merge tileprops id: "8874616"
    merge pillarsout id: "69cdf95"
    commit id: "32a308e PC batch"
    commit id: "1e23b9d glacier ice"
    branch swarm
    commit id: "d1a2971 swarm"
    checkout redo3
    branch respawn
    commit id: "b3b02ac respawn"
    checkout redo3
    branch bottomgc
    commit id: "37fe470 bottom pillar GC"
    checkout redo3
    merge swarm id: "dc0567d PR 3"
    merge respawn id: "098c3ca PR 4"
    merge bottomgc id: "25efc1e PR 5"
    checkout swarm
    commit id: "c5a64fa crash fix"
    checkout redo3
    merge swarm id: "21ba7cc PR 6"
    branch burrower
    commit id: "7fa2585 burrower mesh"
    commit id: "9727f1d burrower PIE"
    checkout swarm
    commit id: "99ab259 segment waves"
    checkout redo3
    merge swarm id: "68dd9e7 PR 7"
    checkout burrower
    merge redo3 id: "dacbbda"
    commit id: "dbdf818 harness fix"
    checkout redo3
    merge burrower id: "2c7d311 PR 8"
    branch sentinelxp
    commit id: "72e821e damage numbers"
    checkout redo3
    merge sentinelxp id: "22f9a62 PR 9"
    checkout sentinelxp
    commit id: "9cbedcf gun damage"
    checkout redo3
    merge sentinelxp id: "9d5367a PR 10"
    checkout sentinelxp
    commit id: "acc9404 kill XP"
    checkout redo3
    merge sentinelxp id: "96ce1fe PR 11"
    checkout sentinelxp
    commit id: "75039ee orbit and bullets"
    checkout redo3
    merge sentinelxp id: "4c3b9ef PR 12"
    branch jumphover
    commit id: "4358489 double jump"
    checkout redo3
    merge jumphover id: "3e0a7ac PR 13"
    checkout burrower
    commit id: "4c724ee death motion"
    checkout redo3
    merge burrower id: "ff9d9b9 PR 14"
    branch collapse
    commit id: "231bf9f collapse order"
    checkout redo3
    merge collapse id: "7e9b39b PR 15"
    branch airship
    commit id: "637edda airship and controls"
    checkout redo3
    merge airship id: "615ab3a PR 16"
    checkout jumphover
    commit id: "d935af6 air jump on swing"
    checkout redo3
    merge jumphover id: "53198d0 PR 17"
    branch beamsplash
    commit id: "58c99c0 beam area damage"
    checkout redo3
    merge beamsplash id: "930c54f PR 18"
    checkout airship
    commit id: "1a1379e round 2 part A"
    checkout redo3
    merge airship id: "5d178bf PR 19"
    checkout airship
    commit id: "ac46de3 part B lobby"
    checkout redo3
    merge airship id: "88ce97f PR 20"
    checkout swarm
    commit id: "6ddfaab lanes and wave XP"
    checkout redo3
    merge swarm id: "f25622e PR 21"
    checkout airship
    commit id: "5ef99b3 round 3 ship"
    checkout redo3
    merge airship id: "493e584 PR 22"
    checkout burrower
    commit id: "b100b60 orbit and bridges"
    checkout redo3
    merge burrower id: "efceb90 PR 23"
    checkout airship
    commit id: "059571e not merged"
    checkout beamsplash
    commit id: "b06b7e9 splash cue"
    checkout redo3
    merge beamsplash id: "7afd3a3 PR 24"
    checkout beamsplash
    commit id: "7098715 arcs from first hit"
    checkout redo3
    merge beamsplash id: "9085161 PR 25"
```

1. **2026-10-03 to 10-07: straight on `redo3`.** The spell menu fixes, the growing hex path (`17605e3`), the bridge rewrite (`e7a2588`) and the HexRadius scaling (`a7bd059`..`55f9c66`) were committed on `redo3` directly. See [[Redo3 Spell Menu Fixes]], [[Redo3 Hex Path and Ranking]] and [[Redo3 Hex Platform PCG]].
2. **2026-10-10 and 10-11: the first merges.** The minimap, grapple swing, platform activation, swing animation and beam impact branches were merged on Talal's PC, in nine merge commits from `367eef8` to `720c0e4`. Between them, the minimap thread committed Talal's remaining local work as five commits at 11:28 (`ab6e9c4`..`b9a224f`): the `GA_Boost` ground-only check, GA_BPGrappleSwing2 and the mech Blueprints, the PCG graphs, the graffiti menu and StartupMap.
3. **2026-10-12 to 10-22: mostly straight on `redo3`.** The PCG reorganisation and the wooden bridge were committed on `redo3` (and also pushed to `6oj0y2`). Tile props v1 came in through a merge (`e71e986`). Tile props 2 and the stone bridges (nine commits on 10-17, `6e7c02a`..`19f78da`) were pushed to the "Overlapping Geometry Collections" thread's branch `2426yz`. On 10-18 the "Unpushed commits count" thread put those nine on `redo3` unchanged, added eight topic commits of Talal's local work at 11:59 and the `.gitignore` change `cedd511` at 12:02, and pushed. The hard landing (`afc2918`) and the bridge collapse (`8d98fd7`) were committed on Talal's PC on 10-22; only `afc2918` reached GitHub's `redo3` that day.
4. **2026-11-15 morning: three old branches merged.** The "Push local changes to GitHub" thread first merged MainMenu3 (`a22e41b`, PR #2), tile props 3 (`8874616`) and the outward-facing pillars (`69cdf95`), so their files were not committed twice.
5. **2026-11-15 14:18: the batch.** 31 topic commits (`9dd0d5d`..`32a308e`) put about 440 changed files from the PC on GitHub, then `1e23b9d` added the glacier ice textures once Talal agreed. `redo3` was fast-forwarded to `1e23b9d`, which is why GitHub shows PR #2 as merged at 15:10.
6. **2026-11-15 evening to 11-21: pull requests.** PRs #3, #4 and #5 were merged within ten minutes of each other, then PR #6 the next morning and PR #7 on 11-21. The "sentinel swarm waves" thread merged all five, including the respawn and bottom pillar PRs from other threads.
7. **2026-11-21 and 11-22: the Burrower.** Five commits on top of `21ba7cc`, made in the cloud and in a separate copy of the project on Talal's PC. On 11-22 the Burrower thread merged the new `redo3` (with PR #7) into the branch as `dacbbda` with no conflicts, rebuilt, passed its 9 PIE checks again, added the harness fix `dbdf818` and merged PR #8 as `2c7d311` at 06:48. At Talal's request it then fast-forwarded Talal's local AuraRedo3 to the new `redo3`, keeping the uncommitted changes.
8. **2026-11-22: sentinel, jump and Burrower PRs.** The "sentinel swarm waves" thread put its next work on a new branch, `claude/project-thread-8slvix`, and merged it as four small PRs: damage numbers through the Niagara data channel (#9, 07:51), gun damage from `GE_GunShootDamage` (#10, 08:19), kill XP (#11, 08:29) and the orbit with bullets (#12, 16:20). The double jump (#13, `claude/project-thread-6ykoxm`) merged at 16:53 after the branch took in `redo3` (`3879095`). The Burrower's death motion (#14) merged at 18:11 after `229e9dd` brought `redo3` into the Burrower branch.
9. **2026-11-23 to 11-25: collapse order, the airship and beam damage.** PR #15 (`claude/project-thread-8j5n1r`: collapse behind the leader, the same finish for every size, nearest first) merged at 07:06 on 11-23. The airship thread's branch `claude/project-thread-0emzt1` brought the drivable airship and its four control schemes as PR #16 (12:35), and the air jump follow-up came as PR #17 (14:14). The beam thread's `claude/project-thread-3mmyku` merged the beam's area damage as PR #18 at 00:14 on 11-25.
10. **2026-11-28 and 11-29: airship rounds, the lobby, the Burrower orbit and the beam splash.** On `0emzt1` the airship thread merged round 2 part A (turrets, gunners, crew damage, walkable deck) as PR #19 (11-28 07:21), part B (lanes, teams, ship lives, in-level lobby) as PR #20 (20:09) after merging PR B's own work into the branch (`e5ba6a5`), and the round 3 detailed ship as PR #22 (11-29 07:32). The swarm thread merged PR #21 (lanes skip segments between sentinel waves, per-wave kill XP) at 23:35 on 11-28. The Burrower thread merged PR #23 (orbit around players and ships, bridge touch collapse) at 11:49 on 11-29, and the beam thread the splash cue and its follow-up as PRs #24 (12:34) and #25 (15:55). `redo3` ends at `9085161`.
11. **Not merged.** `059571e` (11-29 11:51) on `0emzt1` follows PR #23 in the airship harness and notes: Burrowers target ship-borne players in matches by default. It has no pull request.

## Branches

All branches are on `origin` under `claude/project-thread-<id>`. Commits are the ones the branch added; merges are the commits that brought it into `redo3`.

| Branch | Thread | Commits | How it reached redo3 |
|---|---|---|---|
| `claude/project-thread-6klx6h` | [[Redo3 Threads#platform and bridge system uptill hex radius scale\|platform and bridge system uptill hex radius scale]] | `a7bd059`, `5bec016`, `55f9c66` | Committed on `redo3` and also pushed to this branch, 10-07 |
| `claude/project-thread-8o9mos` | [[Redo3 Threads#Platform activation logic fix\|Platform activation logic fix]] | `cbd8c04`, `3c75a1c` | Merged as `dc10778`, 10-10 |
| `claude/project-thread-13pepw` | [[Redo3 Threads#Hex platform and bridge minimap\|Hex platform and bridge minimap]] | `a3513e0` | Merged as `367eef8`, 10-10 |
| `claude/project-thread-gbr4lv` | [[Redo3 Threads#Hex platform and bridge minimap\|Hex platform and bridge minimap]] | `0325be0`, `0f9d516` | Same commits are on `redo3` (minimap placement fixes), 10-10 |
| `claude/project-thread-9166ug` | [[Redo3 Threads#Spider-Man grapple swing ability\|Spider-Man grapple swing ability]] | 14, `157aa06`..`e038cc3` | Merged as `bcf1566` and `40bc15c`, 10-10 |
| `claude/project-thread-99vjzu` | [[Redo3 Threads#Spider-Man grapple swing ability\|Spider-Man grapple swing ability]] | `3a3b09f`, `22c482e`, `0fae26e`, `2a8abed`, `c3cb456` | Merged as `146bc6e`, `173a497`, `8142c94`, 10-10 and 10-11 |
| `claude/project-thread-dii6qf` | [[Redo3 Threads#Beam hit impact effect\|Beam hit impact effect]] | `9bfaf86`, `39fd2f5`, `cc0e80c`, `eca7bb6` | Came in with the 8c5juy merge |
| `claude/project-thread-8c5juy` | [[Redo3 Threads#Beam hit impact effect\|Beam hit impact effect]] | dii6qf plus `ece19a8`, `7b77a84` | Merged as `8b23a51` and `720c0e4`, 10-11 |
| `claude/project-thread-6oj0y2` | [[Redo3 Threads#platform and bridge system uptill hex radius scale\|platform and bridge system uptill hex radius scale]] | `620b1fe`, `4c227a0` | Same commits are on `redo3` (PCG reorganisation, wooden PCG_Bridge), 10-12 and 10-13 |
| `claude/project-thread-pca24g` | [[Redo3 Threads#Rocks and ruins on hex tiles\|Rocks and ruins on hex tiles]] | `379dc3b`, `ab708f7`, `ca33354`, `7f31267`, then `79bed11`, `f415ce4` | Merged as `e71e986` (10-16) and `8874616` (11-15) |
| `claude/project-thread-er95f6` | [[Redo3 Threads#Hex grid instances face outward\|Hex grid instances face outward]] | `6a10353` | Merged as `69cdf95`, 11-15 |
| `claude/project-thread-rbw5mj` | [[Redo3 Threads#Collapsing bridges\|Collapsing bridges]] | `8d98fd7` | Committed on Talal's local `redo3` and pushed only to this branch, 10-22; GitHub's `redo3` got it when the push thread pushed on 11-15 |
| `claude/project-thread-q3b3hx` | [[Redo3 Threads#Hard landing montage\|Hard landing montage]] | `dc82566` | Not merged. PR #1 was closed; the same change is on `redo3` as `afc2918` |
| `claude/project-thread-hlg7ft` | [[Redo3 Threads#Build full main menu system\|Build full main menu system]] | `c4b51bd`, `14ed4e1`, `f2ddd92`, `477dba4` | PR #2, merged on the PC as `a22e41b`, 11-15 |
| `claude/project-thread-weyt5l` | [[Redo3 Threads#Push local changes to GitHub\|Push local changes to GitHub]] | 31 topic commits `9dd0d5d`..`32a308e`, then `1e23b9d` | `redo3` fast-forwarded to `1e23b9d`, 11-15 |
| `claude/project-thread-mwyd6w` | [[Redo3 Threads#sentinel swarm waves\|sentinel swarm waves]] | 32 in three rounds, then `6ddfaab` | PR #3 `dc0567d`, PR #6 `21ba7cc`, PR #7 `68dd9e7`, PR #21 `f25622e` (11-28) |
| `claude/project-thread-dq7p8s` | [[Redo3 Threads#Respawn players ahead of leader\|Respawn players ahead of leader]] | `b3b02ac` | PR #4, merged as `098c3ca`, 11-15 |
| `claude/project-thread-2426yz` | [[Redo3 Threads#Overlapping Geometry Collections\|Overlapping Geometry Collections]] | Nine on 10-17, `6e7c02a`..`19f78da`, then `005aca9`, `3e4c700`, `37fe470` | The 10-17 commits reached `redo3` unchanged through the "Unpushed commits count" thread, 10-18; PR #5, merged as `25efc1e`, 11-15 |
| `claude/project-thread-78otz4` | [[Redo3 Threads#Model, rig and export the burrower creature\|Model, rig and export the burrower creature]] | `7fa2585`, `a414ca9`, `5d5f2bc`, `a52a516`, `9727f1d`, then `dbdf818`; six more for PR #14 (`bcaf45d`..`4c724ee`); eight for PR #23 (`738e235`..`b100b60`) | Started at `21ba7cc`; `redo3` merged in as `dacbbda`, then PR #8 `2c7d311` (11-22 06:48), PR #14 `ff9d9b9` (11-22 18:11, after `229e9dd`), PR #23 `efceb90` (11-29) |
| `claude/project-thread-8slvix` | [[Redo3 Threads#sentinel swarm waves\|sentinel swarm waves]] | `72e821e`, `9cbedcf`, `acc9404`, `80bc769`, `75039ee` | PRs #9 to #12, merged as `22f9a62`, `9d5367a`, `96ce1fe`, `4c3b9ef`, 11-22 |
| `claude/project-thread-6ykoxm` | [[Redo3 Threads#Add double jump before hover mode\|Add double jump before hover mode]] | `a362a55`, `4358489`, then `d935af6` | PR #13 `3e0a7ac` (11-22, after `3879095`), PR #17 `53198d0` (11-23) |
| `claude/project-thread-8j5n1r` | [[Redo3 Threads#Tune platform collapse and build order\|Tune platform collapse and build order]] | `f98d37d`, `2398005`, `231bf9f` | PR #15 `7e9b39b`, 11-23 |
| `claude/project-thread-0emzt1` | [[Redo3 Threads#Set up Blender MCP and model airship\|Set up Blender MCP and model airship]] | 13 for PR #16 (`ec329ad`..`637edda`), 11 and a merge for PR #19 (`d670ae1`..`1a1379e`), 6 and two merges for PR #20, 2 and a merge for PR #22, then `059571e` | PR #16 `615ab3a` (11-23), PR #19 `5d178bf`, PR #20 `88ce97f` (11-28), PR #22 `493e584` (11-29). `059571e` is **not merged** |
| `claude/project-thread-3mmyku` | [[Redo3 Threads#Add beam splash damage and effects\|Add beam splash damage and effects]] | `d416ce8`, `c952bb1`, `58c99c0`; then `f95690a`..`b06b7e9`; then `a378f06`..`7098715` | PR #18 `930c54f` (11-25), PR #24 `7afd3a3` and PR #25 `9085161` (11-29) |

## Pull requests

All 25 pull requests target `redo3`. Times are UTC+8.

| PR | Title | Branch | Opened | Result | Page |
|---|---|---|---|---|---|
| [#1](https://github.com/talal-jpg/AuraRedo2/pull/1) | MyCharPlayer: play the fall-to-roll montage on a hard landing after flying | q3b3hx | 10-22 12:18 | Closed without merging at 12:56. The change went onto `redo3` as `afc2918` | [[Redo3 Mech Character]] |
| [#2](https://github.com/talal-jpg/AuraRedo2/pull/2) | Add MainMenu3: Far Far West style main menu, options and pause menu | hlg7ft | 10-30 15:18 | Merged 11-15 15:10 (local merge `a22e41b`, shown as merged when `redo3` was pushed) | [[Redo3 Menus and Settings]] |
| [#3](https://github.com/talal-jpg/AuraRedo2/pull/3) | Mech Sentinel swarm: Mass entities with GAS combat, replication, wave spawner and Niagara tentacles | mwyd6w | 11-15 14:21 | Merged 11-15 19:37 as `dc0567d` | [[MechSentinel Index]] |
| [#4](https://github.com/talal-jpg/AuraRedo2/pull/4) | Respawn dead players ahead of the lead after a fixed delay | dq7p8s | 11-15 14:52 | Merged 11-15 19:45 as `098c3ca` | [[Redo3 Mech Character]] |
| [#5](https://github.com/talal-jpg/AuraRedo2/pull/5) | Hex platforms: bottom pillars break into a Geometry Collection | 2426yz | 11-15 15:05 | Merged 11-15 19:45 as `25efc1e` | [[Redo3 Hex Pillars and Breaking]] |
| [#6](https://github.com/talal-jpg/AuraRedo2/pull/6) | Mech Sentinel: listen server crash fix, gun damage on sentinels, flowing tentacles | mwyd6w | 11-16 02:43 | Merged 11-16 07:38 as `21ba7cc` | [[MechSentinel Index]] |
| [#7](https://github.com/talal-jpg/AuraRedo2/pull/7) | Mech Sentinel: a wave per path segment, wave curves, damage link, self-buffs, platform avoidance, StartupMap setup | mwyd6w | 11-21 16:41 | Merged 11-21 20:32 as `68dd9e7` | [[MechSentinel Index]] |
| [#8](https://github.com/talal-jpg/AuraRedo2/pull/8) | Burrower: per-player chaser with Control Rig wave, rotor tile cutting and ragdoll | 78otz4 | 11-22 06:47 | Merged 11-22 06:48 as `2c7d311` | [[Redo3 Burrower]] |
| [#9](https://github.com/talal-jpg/AuraRedo2/pull/9) | Mech Sentinel damage numbers through the Niagara data channel | 8slvix | 11-22 07:32 | Merged 11-22 07:51 as `22f9a62` | [[Redo3 Mech Sentinel Updates]] |
| [#10](https://github.com/talal-jpg/AuraRedo2/pull/10) | Sentinel gun damage from GE_GunShootDamage | 8slvix | 11-22 08:19 | Merged 11-22 08:19 as `9d5367a` | [[Redo3 Mech Sentinel Updates]] |
| [#11](https://github.com/talal-jpg/AuraRedo2/pull/11) | Mech Sentinels grant XP to the killer | 8slvix | 11-22 08:29 | Merged 11-22 08:29 as `96ce1fe` | [[Redo3 Mech Sentinel Updates]] |
| [#12](https://github.com/talal-jpg/AuraRedo2/pull/12) | Mech Sentinels circle their player and fire bullets from range | 8slvix | 11-22 15:53 | Merged 11-22 16:20 as `4c3b9ef` | [[Redo3 Mech Sentinel Updates]] |
| [#13](https://github.com/talal-jpg/AuraRedo2/pull/13) | GA_JumpHover: double jump with an air jump toward the input, hover on the third press | 6ykoxm | 11-22 16:52 | Merged 11-22 16:53 as `3e0a7ac` | [[Redo3 Double Jump and Hover]] |
| [#14](https://github.com/talal-jpg/AuraRedo2/pull/14) | Burrower: ragdoll keeps its travel velocity, body follows the head's path, corpse lands on tiles | 78otz4 | 11-22 18:10 | Merged 11-22 18:11 as `ff9d9b9` | [[Redo3 Burrower]] |
| [#15](https://github.com/talal-jpg/AuraRedo2/pull/15) | Hex platforms: collapse behind the leader, same finish for every size, nearest first | 8j5n1r | 11-22 19:21 | Merged 11-23 07:06 as `7e9b39b` | [[Redo3 Hex Pillars and Breaking]] |
| [#16](https://github.com/talal-jpg/AuraRedo2/pull/16) | Drivable rigged airship with four control schemes (Point & Fly default) | 0emzt1 | 11-23 01:33 | Merged 11-23 12:35 as `615ab3a` | [[Redo3 Airship Flight and Controls]] |
| [#17](https://github.com/talal-jpg/AuraRedo2/pull/17) | Air jump: comes back on a grapple swing, plays the AirJump montage | 6ykoxm | 11-23 14:14 | Merged 11-23 14:14 as `53198d0` | [[Redo3 Double Jump and Hover]] |
| [#18](https://github.com/talal-jpg/AuraRedo2/pull/18) | Beam: damage the hit enemy and every enemy around it, sentinels included | 3mmyku | 11-24 20:14 | Merged 11-25 00:14 as `930c54f` | [[Redo3 Beam Splash]] |
| [#19](https://github.com/talal-jpg/AuraRedo2/pull/19) | Airship round 2: turrets, gunner stations, crew and swarm damage, walkable deck | 0emzt1 | 11-28 07:16 | Merged 11-28 07:21 as `5d178bf` | [[Redo3 Airship Turrets and Crew]] |
| [#20](https://github.com/talal-jpg/AuraRedo2/pull/20) | Airship round 2 part B: lanes, teams, ship lives, in-level lobby | 0emzt1 | 11-28 19:53 | Merged 11-28 20:09 as `88ce97f` | [[Redo3 Matches and Lobby]] |
| [#21](https://github.com/talal-jpg/AuraRedo2/pull/21) | Sentinel waves: segment interval on path lanes, per-wave kill XP | mwyd6w | 11-28 23:24 | Merged 11-28 23:35 as `f25622e` | [[Redo3 Mech Sentinel Updates]] |
| [#22](https://github.com/talal-jpg/AuraRedo2/pull/22) | Airship round 3: detailed yellow-and-rust ship, stairs, open fan backs | 0emzt1 | 11-29 04:41 | Merged 11-29 07:32 as `493e584` | [[Redo3 Airship Model and Rig]] |
| [#23](https://github.com/talal-jpg/AuraRedo2/pull/23) | Burrower circles players and ships; touching a bridge collapses it whole | 78otz4 | 11-29 10:29 | Merged 11-29 11:49 as `efceb90` | [[Redo3 Burrower]] |
| [#24](https://github.com/talal-jpg/AuraRedo2/pull/24) | Beam splash: radius grows with the hold, splash cue (arcs + zone sphere), charge preview | 3mmyku | 11-29 12:01 | Merged 11-29 12:34 as `7afd3a3` | [[Redo3 Beam Splash]] |
| [#25](https://github.com/talal-jpg/AuraRedo2/pull/25) | Beam splash: arcs from the first target, charge preview on sentinels against the sky | 3mmyku | 11-29 15:23 | Merged 11-29 15:55 as `9085161` | [[Redo3 Beam Splash]] |

## Merge commits on redo3

| Time | Commit | What it merged |
|---|---|---|
| 10-10 10:51 | `367eef8` | 13pepw, the minimap |
| 10-10 10:51 | `bcf1566` | 9166ug, GA_GrappleSwing and GA_GrappleSwing2 |
| 10-10 10:51 | `dc10778` | 8o9mos, platform activation |
| 10-10 10:53 | `40bc15c` | 9166ug again, the look-direction docs `e038cc3` |
| 10-10 14:36 | `146bc6e` | 99vjzu, Event.Swing and bIsSwinging |
| 10-11 08:08 | `173a497` | 99vjzu, CR_Mech swing notes and GetGrappleSwing2Phase |
| 10-11 08:52 | `8142c94` | 99vjzu, the rescaled GetGrappleSwing2Phase |
| 10-11 14:00 | `8b23a51` | 8c5juy, beam cast and hit impacts |
| 10-11 14:11 | `720c0e4` | 8c5juy, the impact client gate |
| 10-16 09:10 | `e71e986` | pca24g, hex tile rocks and ruins |
| 11-15 10:23 | `a22e41b` | hlg7ft, MainMenu3 (PR #2) |
| 11-15 10:23 | `8874616` | pca24g, tile props 3 ice shard crown |
| 11-15 10:23 | `69cdf95` | er95f6, outward-facing pillars |
| 11-15 18:12 | `9f55fa9` | `redo3` into the respawn branch (on dq7p8s, before PR #4) |
| 11-15 19:32 | `62a3ac2` | `redo3` into the Mech Sentinel branch (on mwyd6w, before PR #3) |
| 11-15 19:37 | `dc0567d` | PR #3 |
| 11-15 19:45 | `098c3ca` | PR #4 |
| 11-15 19:45 | `25efc1e` | PR #5 |
| 11-16 07:38 | `21ba7cc` | PR #6 |
| 11-21 20:32 | `68dd9e7` | PR #7 |
| 11-22 06:36 | `dacbbda` | `redo3` into the Burrower branch (on 78otz4, before PR #8) |
| 11-22 06:48 | `2c7d311` | PR #8 |
| 11-22 07:51 | `22f9a62` | PR #9 |
| 11-22 08:19 | `9d5367a` | PR #10 |
| 11-22 08:29 | `96ce1fe` | PR #11 |
| 11-22 16:20 | `4c3b9ef` | PR #12 |
| 11-22 16:51 | `3879095` | `redo3` into the double jump branch (on 6ykoxm, before PR #13) |
| 11-22 16:53 | `3e0a7ac` | PR #13 |
| 11-22 17:35 | `229e9dd` | `redo3` into the Burrower branch (on 78otz4, before PR #14) |
| 11-22 18:11 | `ff9d9b9` | PR #14 |
| 11-23 07:06 | `7e9b39b` | PR #15 |
| 11-23 12:35 | `615ab3a` | PR #16 |
| 11-23 14:14 | `53198d0` | PR #17 |
| 11-25 00:14 | `930c54f` | PR #18 |
| 11-25 01:30 | `8c7e599` | `redo3` into the airship branch (on 0emzt1, before PR #19) |
| 11-28 07:21 | `5d178bf` | PR #19 |
| 11-28 09:16 | `e9636cc` | `redo3` into PR B's work (before PR #20) |
| 11-28 16:33 | `e5ba6a5` | PR B's work into the airship branch for the editor stage |
| 11-28 20:09 | `88ce97f` | PR #20 |
| 11-28 23:35 | `f25622e` | PR #21 |
| 11-28 23:38 | `0f47178` | `redo3` into the airship branch (on 0emzt1, before PR #22) |
| 11-29 07:32 | `493e584` | PR #22 |
| 11-29 11:49 | `efceb90` | PR #23 |
| 11-29 12:34 | `7afd3a3` | PR #24 |
| 11-29 15:36 | `a1f1cc2` | the pushed `3mmyku` into the local copy of the same branch (before PR #25) |
| 11-29 15:55 | `9085161` | PR #25 |

## The burrower branch

`claude/project-thread-78otz4` holds the whole Burrower enemy: the UE skeletal mesh FBX (`7fa2585`), the C++ character, per-player spawner, rotor tile cutting and anim instance (`a414ca9`), then the imported assets (`5d5f2bc`), the Control Rig, Anim Blueprint and Blueprint (`a52a516`) and the PIE-tested setup with the Control Rig ragdoll on (`9727f1d`). It was built in a separate copy of the project (`_BurrowerWork`) so Talal's working copy was not touched. It branched from `21ba7cc`, before PR #7, so the thread merged the new `redo3` into it first (`dacbbda`). The only files both sides changed were `MyHexPlatform.h` and `.cpp`, with independent additions: the swarm's `RefreshSentinelObstacle` and the Burrower's `ActivateTilesInWorldBox`. After the harness fix `dbdf818` it went into `redo3` as PR #8 (`2c7d311`). The branch stayed in use: PR #14 (death motion, path follow and the landing run) and PR #23 (orbit around a player or an airship, bridge touch collapse) were merged from it too. See [[Redo3 Burrower]] and [[Redo3 Artifact - Burrower in Unreal - build report]].

## The airship branch

`claude/project-thread-0emzt1` is the airship thread's branch ("Set up Blender MCP and model airship"). It carried four pull requests: the rig contract, the drivable pawn and the control schemes (PR #16), round 2 part A with the turrets, gunner stations, crew damage and walkable deck (PR #19), part B with lanes, teams, ship lives and the in-level lobby (PR #20, whose work was built on its own and merged into the branch as `e5ba6a5`), and the round 3 detailed ship (PR #22). The round 3 zone 1 sample `8b4fa29` was already on the branch when PR #20 merged, so it went into `redo3` with PR #20, not PR #22. The last commit, `059571e`, is not merged. See [[Redo3 Airship Flight and Controls]], [[Redo3 Airship Turrets and Crew]], [[Redo3 Airship Model and Rig]] and [[Redo3 Matches and Lobby]].

## Open items

- `059571e` on `claude/project-thread-0emzt1` (airship harness and notes follow PR #23) is not merged and has no pull request. It was not run in PIE.
- `claude/project-thread-q3b3hx` (PR #1) is closed and can be deleted; its change is on `redo3` as `afc2918`.
- The merged Claude branches are still on `origin`. They are safe to delete, since everything on them is in `redo3`. The Burrower's working copy `_BurrowerWork` and the backup `_AuraRedo3_backup_20261121T224938Z` on Talal's PC can go too once Talal is happy with the merge.
- `main` is still at `8136fa2` from 2026-04-21. Nothing in this run touched it.

## Related

- [[Redo3 Timeline]]: every commit by day, with the merges.
- [[Redo3 Threads]]: what each branch's thread asked for and did.
- [[ProjectCreationAndVersionControll]]: Talal's note on project setup and version control with git.

[[Redo3 Timeline]] ← → [[Redo3 Threads]]
