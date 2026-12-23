↑ [[Notes from Claude v2]]

# v2 PRs and Branches

Which work is in the game, which work still waits, and what each pull request gives you.

## In plain words

`redo3` is the branch that **is** the game. A thread works on its own branch and then opens a [[v2 Words to Know#Pull request|pull request]] (PR): "please put this into `redo3`". Merging it puts it in the game.

- **PRs 2 to 25 are merged.** They are in the game.
- **PRs 26 to 33 are open.** They are not in the game, not compiled and not played, because Talal's PC was off.
- PR 1 was closed. Its change went into `redo3` directly.
- `main` is an old branch from April. Nobody uses it.

## Mind map

```mermaid
mindmap
  root((Pull requests))
    Open, not in the game
      26 Burrower hoses
      27 Ship fuel, pace, crew
      28 Bouncing shots
      29 Ship grows the path
      30 Swarm lag and look
      31 Hex caves
      32 Jetpacks, ship detail
      33 Grapple pull-in
    Merged
      Enemies 3, 6 to 12, 14, 21, 23
      Airship and match 16, 19, 20, 22
      Player 4, 13, 17, 18, 24, 25
      World 5, 15
      Menus 2
```

## Open: waiting for the PC

| PR | What you get | Your action in Unreal | Note |
|---|---|---|---|
| [26](https://github.com/talal-jpg/AuraRedo2/pull/26) draft | The Burrower's hoses live in its physics asset. Looks the same | Scripts and a before and after check | [[v2 Burrower]] |
| [27](https://github.com/talal-jpg/AuraRedo2/pull/27) draft | Slower Point and Fly, 45 s of fuel outside the lane, guns that turn with the gunner, crew only hurt by hits on their own body, ship bodies in the physics asset | Build. Scripts for the bodies | [[v2 Airship]], [[v2 Matches and Lobby]] |
| [28](https://github.com/talal-jpg/AuraRedo2/pull/28) | A gun shot jumps to 3 more enemies | Build | [[v2 Beam and Gun]] |
| [29](https://github.com/talal-jpg/AuraRedo2/pull/29) draft | A ship ahead of everybody makes the path grow | Build | [[v2 Hex Path]] |
| [30](https://github.com/talal-jpg/AuraRedo2/pull/30) draft | Sentinels move smoothly for clients, new head, longer tentacles, comic look for sentinels and Burrower | Build. One import script | [[v2 Mech Sentinels]] |
| [31](https://github.com/talal-jpg/AuraRedo2/pull/31) | Long caves on the path | Build | [[v2 Hex Caves]] |
| [32](https://github.com/talal-jpg/AuraRedo2/pull/32) | Jetpacks for the mech, more detail on the ship | Import scripts, some Blueprint clicks | [[v2 Mech Character]], [[v2 Airship Model]] |
| [33](https://github.com/talal-jpg/AuraRedo2/pull/33) | The grapple pulls you to a target below you | Build | [[v2 Grapple Swing]] |

GitHub shows no conflict for any of them. A trial merge of all eight, one after the other, also went through without conflicts (23 December). The exact steps are in [[v2 Still To Do]].

"Draft" only means the thread wants a test first. You can still merge it.

## Merged: in the game

| PR | Merged | What it brought | Note |
|---|---|---|---|
| 2 | 15 Nov | New main menu, options, Esc menu | [[v2 Menus and Settings]] |
| 3, 6 | 15 to 16 Nov | Sentinel swarm, crash fix for clients, tentacles | [[v2 Mech Sentinels]] |
| 4 | 15 Nov | Come back ahead of the leader after 5 s | [[v2 Mech Character]] |
| 5 | 15 Nov | Lower pillars break into pieces | [[v2 Pillars and Breaking]] |
| 7 | 21 Nov | A sentinel wave on every piece of path, buffs, flying around platforms | [[v2 Mech Sentinels]] |
| 8 | 22 Nov | The Burrower | [[v2 Burrower]] |
| 9 to 12 | 22 Nov | Sentinels: damage numbers, one gun damage, XP, circling and shooting | [[v2 Mech Sentinels]] |
| 13 | 22 Nov | Double jump, hover on the third press | [[v2 Jump and Hover]] |
| 14 | 22 Nov | Burrower corpse keeps its speed, body follows the head | [[v2 Burrower]] |
| 15 | 23 Nov | Platforms collapse behind the leader, nearest built first | [[v2 Pillars and Breaking]] |
| 16 | 23 Nov | The airship flies, four ways to steer | [[v2 Airship]] |
| 17 | 23 Nov | Air jump comes back on the rope | [[v2 Jump and Hover]] |
| 18 | 25 Nov | Beam hurts everything around the target | [[v2 Beam and Gun]] |
| 19 | 28 Nov | Turrets, gunners, a deck to walk on | [[v2 Airship]] |
| 20 | 28 Nov | Teams, ship lives, lanes, lobby | [[v2 Matches and Lobby]] |
| 21 | 28 Nov | Gaps between sentinel waves, XP per wave | [[v2 Mech Sentinels]] |
| 22 | 29 Nov | Detailed ship in yellow and rust | [[v2 Airship Model]] |
| 23 | 29 Nov | Burrower circles players and ships, breaks whole bridges | [[v2 Burrower]] |
| 24, 25 | 29 Nov | Beam circle grows while you hold, arcs, preview | [[v2 Beam and Gun]] |

## Work without a pull request

- **3 to 22 October:** committed on `redo3` directly or merged on the PC: path, platforms, bridges, minimap, grapple, comic frames, tile props.
- **15 November:** 31 commits in one go with everything that was only on the PC: beam and gun effects, death and respawn effects, ice, ink, snow, fog, paving, the speed-up, tile breaking, the first airship model.

## Branches

31 Claude branches are on GitHub, all named `claude/project-thread-` plus six letters.

| Letters | Used for | State |
|---|---|---|
| `78otz4` | Burrower: PRs 8, 14, 23, 26 | PR 26 open |
| `rp0g31` | PR 27 | open |
| `wan0b9` | PR 28 | open |
| `owodkt` | PR 29 | open |
| `wgv7a9` | PR 30 | open |
| `gbtweb` | PR 31 | open |
| `35huv2` | PR 32 | open |
| `ltu7n4` | PR 33 | open |
| `0emzt1` | Airship: PRs 16, 19, 20, 22 | one small commit `059571e` is **not merged** (it updates a test script) |
| `mwyd6w`, `8slvix` | Sentinels: PRs 3, 6, 7, 21 and 9 to 12 | done |
| `3mmyku` | Beam splash: PRs 18, 24, 25 | done |
| `6ykoxm` | Double jump: PRs 13, 17 | done |
| `8j5n1r` | Collapse rule: PR 15 | done |
| `dq7p8s`, `2426yz`, `hlg7ft` | Respawn PR 4, pillars and props PR 5, menu PR 2 | done |
| `weyt5l` | The 31 commits of 15 November | done |
| `6klx6h`, `8o9mos`, `13pepw`, `gbr4lv`, `6oj0y2`, `rbw5mj` | Path, platforms, bridges, minimap, October | done |
| `9166ug`, `99vjzu` | Grapple, October | done |
| `dii6qf`, `8c5juy` | Comic hit frames, October | done |
| `pca24g`, `er95f6` | Tile props, pillars facing out, October | done |
| `q3b3hx` | PR 1, closed | not needed |

The branches marked "done" can be deleted on GitHub. Nothing is lost, everything on them is in `redo3`.

More detail, with every merge commit: [[Redo3 Branches and PRs]] (v1).

---
← [[v2 Threads]] · [[Notes from Claude v2]] · next: [[v2 Still To Do]] →
