↑ [[Notes from Claude v2]]

# v2 Still To Do

Everything that is open, in one place: what only Talal can decide, what to do on the PC, what was never tested, and the known bugs.

## In plain words

Nothing here is lost work. It is code that waits for the PC, questions that wait for an answer, and small bugs that nobody has fixed yet. You can tick the boxes in Obsidian.

If you only do three things: **pick a menu look**, **set the real gun damage**, and **say go for the PC script**.

## Mind map

```mermaid
mindmap
  root((To do))
    Decide
      Menu look
      Gun damage
      Balance
      Keep XP after a match
    On the PC
      Eight open PRs
      One script is coming
    Never tested
      Two machines on Steam
      2v2 and time limit
    Known bugs
      No visible rope
      Edge fog missing
      XP paid twice
    Speed
      13 ideas, 4 quick ones
```

## 1. Decide

- [ ] **Main menu look**, one of six. The chosen one gets built in Unreal. → [[v2 Menus and Settings]]
- [ ] **Gun damage.** `GE_GunShootDamage` is 1 in git and 1000 only on the PC. With 1, the gun hardly hurts sentinels. → [[v2 Beam and Gun]]
- [ ] **Balance.** Twelve sentinels killed the mech in about 8 s. All ship numbers are first guesses. → [[v2 Mech Sentinels]], [[v2 Airship]]
- [ ] **Level and XP after a match:** keep them, or start again as now? → [[v2 Matches and Lobby]]
- [ ] **Ship outlines** on or off, and whether you play with global illumination on High. → [[v2 Airship Model]]
- [ ] **XP paid twice** when a dying enemy is hit again. The fix is one check, but it touches every enemy. → [[v2 Ability System]]
- [ ] **Seams on the upper pillars.** The top texture jumps at tile borders. Three fixes were offered. → [[v2 Pillars and Breaking]]
- [ ] **Ramps between the lower and the upper chain:** wanted or not? → [[v2 Hex Bridges]]
- [ ] **Speed:** which of the 13 savings to build. Quick wins: 1, 2, 4 and 9. → [[v2 Pillars and Breaking#Making it faster|the list]]

## 2. On the PC: the open pull requests

> [!tip] A script will do most of this
> The thread "Script all pending desktop PC work" is writing one script that merges all eight PRs in a separate copy of the project, builds, imports and tests. Talal starts it when the PC is reachable. The list below is for doing it by hand, and for the look afterwards.

**Before anything:** close Unreal, run `git status` in `AuraRedo3` and commit or back up what is not saved yet, and work on a test branch or a test copy. None of this code has been compiled, so expect a few build errors on the first try. Send them to the PR's thread.

**Code only.** Merge, build, play:

- [ ] **PR 28, bouncing shots.** Shoot into a dense wave, at one sentinel alone, with a platform in between, and with your partner standing in the swarm (they must not be hurt). Plan: `Docs/GunBounce/README.md`.
- [ ] **PR 29, ship grows the path.** Start a match, get on your ship, leave nobody on the ground. The ship must fly past the old end. If empty ships should not do that, set *Ship Path Growth* to `Crewed`.
- [ ] **PR 31, caves.** Four steps on [[v2 Hex Caves]].
- [ ] **PR 33, grapple pull-in.** Aim at a floor below you, at a floor at your height, let go half way, switch it off. → [[v2 Grapple Swing]]
- [ ] **PR 27, the code part.** A manned turret turns all the way round. The ship is slower (`Aura.Airship.PFPace 0` to `3` to compare). A FUEL row shows, and an empty tank brings the ship home (`Aura.Lane.Fuel 0.2`). Hits on the ship leave pilot and gunners alone. Checks: `Docs/Airship/CPP_NOTES.md`, parts 17 to 20.

**Code and import scripts:**

- [ ] **PR 30, sentinels and new look**
  1. Before you build: play host and client with a big swarm until it stutters, then type `net.DisableBandwithThrottling 1` on the host. If it turns smooth, the cause is confirmed.
  2. Merge, `git lfs pull`, build.
  3. Stop Play and run `SourceArt/EnemyInk/ue_enemy_ink.py`. The log ends with "EnemyInk: done".
  4. If the tentacle setting `PointsPerTentacle` still says 12, set it to 23.
  5. Look at a sentinel and the Burrower from near and far. `mech.Swarm.NetBudgetLog 1` prints the network traffic.
- [ ] **PR 32, jetpacks and ship detail**
  1. Merge, `git lfs pull`.
  2. Jetpacks: run `SourceArt/MechJetpack/ue_import_mech_jetpack.py`, then the Blueprint steps in the README next to it.
  3. Ship: run `as_90`, `as_91`, `as_91b`, restart Unreal, run `as_93`. `AIRSHIP_SET = 'r3'` brings the old ship back.
- [ ] **PR 27, the ship's bodies:** `as_15a`, `as_15`, `as_12`, `as_15a` again, `as_13`, commit, `as_93`. Guide: `Docs/Airship/RIG_PHYSICS_ASSET.md`.
- [ ] **PR 26, the Burrower's hoses:** first the source checks in part 0 of the guide, then `bw_04b`, `bw_03`, `bw_03b`, `bw_03c`, `bw_04`, `bw_04b` again. The hoses may differ by 1.5 cm at most. Guide: `Docs/Burrower/HOSES_FROM_PA_PC_CHECKS.md`.

PRs 26 and 30 both change the Burrower, and PRs 27 and 32 both change the ship. Test the first one before you run the scripts of the second.

## 3. Built, but never tested

- [ ] The whole way on **two machines with Steam**: menu, host, lobby, match, back to the lobby
- [ ] 2v1 and 2v2, the time limit, the Easy setting, a ship sunk by real fire, the host leaving during a match
- [ ] The ship hook, and the grapple with a host and a client
- [ ] The minimap with two players
- [ ] Collapsing and deleting platforms with two players
- [ ] Air jump and hover on a flying deck, for a client with delay
- [ ] The hard landing, and XP from a real Burrower kill
- [ ] The ship's look in motion, from far away, and in a packaged build

## 4. Known bugs

| Where | What is wrong | Note |
|---|---|---|
| Grapple | The rope is invisible: `GameplayCue.GrappleRope` has no effect | [[v2 Grapple Swing]] |
| Grapple | The swing phase is printed on screen every frame | [[v2 Grapple Swing]] |
| Fog | The edge fog does not show: `EdgeFogVolume` on `BP_MyCharMech` has no mesh | [[v2 Look and Atmosphere]] |
| Fog | Lower pillars do not fade right: `MeshLengthLocal` is 487.69, the pillar is 1000 long | [[v2 Look and Atmosphere]] |
| Props | Small ice flakes never appear: `Jitter_Flake` is not connected | [[v2 Tile Props]] |
| Breaking | Far pillars and props vanish instead of falling: the baked meshes from Houdini are missing | [[v2 Pillars and Breaking]] |
| Bridges | Torch light is too yellow and bright. Falling stones do not fade into fog | [[v2 Hex Bridges]] |
| Paving | The plaza lamp is still a cube. Hexagon plazas look busy | [[v2 Path Paving]] |
| Mech | Gun, beam and Shift still work while you are dead | [[v2 Mech Character]] |
| Mech | A second player may not spawn once platforms cover the PlayerStart | [[v2 Mech Character]] |
| XP | XP earned while you fly a ship is lost | [[v2 Mech Character]] |
| Attributes | `MoveSpeed` never reaches clients | [[v2 Ability System]] |
| Enemies | They crash a dedicated server, because of their health bar | [[v2 Ability System]] |
| Ship | The rails do not hold you. It shakes a little on a slow connection | [[v2 Airship]] |
| Menu | Four small layout bugs. *Render Scale* shows 0%. The quality settings for bounced light and reflections probably do nothing | [[v2 Menus and Settings]] |

## 5. Small clean-ups

- [ ] Delete the finished branches: [[v2 PRs and Branches]]
- [ ] Decide on commit `059571e` (a test script for the airship match), the only finished commit that is not in the game
- [ ] Delete the four `(copy)` source files, `M_HexIce`, and the wide bridge meshes `SM_Bridge2_*_W`
- [ ] Delete the test copies and backups on the PC once you are happy with everything

Talal's own lists: [[CurrentTODOs]], [[TODOs7]], [[TODOsCave]].

---
← [[v2 PRs and Branches]] · [[Notes from Claude v2]] · next: [[v2 Hex Path]] →
