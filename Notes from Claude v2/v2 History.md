↑ [[Notes from Claude v2]]

# v2 History

What happened, in order, from Talal's commit "before start using claude" on 3 October to 23 December 2026.

## In plain words

Before October the game was Talal's own: the ability system, the mech, the goblins, the first spell menu and a path of hex platforms.

In **October** the hex world grew up: a path without an end, bridges, a grapple, stones, ice and snow. In **November** the enemies, the airship and team matches came. In **December** Talal's PC was mostly off, so new work was written in the cloud and waits in open pull requests.

272 commits are in the game since that day. 22 more wait in eight open pull requests.

## The whole run

```mermaid
timeline
  title From 3 October to 23 December 2026
  section October
    3 to 7 Oct : Endless hex path : Bridge planner : Spell menu fixed
    8 to 13 Oct : Grapple swing : Minimap : Comic hit frames
    16 to 23 Oct : Rocks, ruins, ice : Beam and gun effects : Bridges collapse
    24 to 31 Oct : Graphics time halved : Paved paths : Ice and ink look : New main menu
  section November
    1 to 12 Nov : Snow and glacier pillars : Burrower modelled
    15 to 16 Nov : Everything pushed to GitHub : Sentinel swarm : Respawn ahead
    21 to 23 Nov : Burrower in the game : Double jump : Flying airship
    24 to 29 Nov : Beam splash : Turrets and crew : Team matches and lobby
  section December
    13 Dec : Bouncing shots : Ship fuel and pace : Swarm lag fix
    15 to 17 Dec : Hex caves : Mech jetpacks : More ship detail
    15 to 23 Dec : Six menu looks : Comic look for enemies : Grapple pull-in
```

## October: the world

**3 to 7 October, the start.** Two things came from the very first Claude session: the spell menu asks the server, and the path grows by itself. Then platforms learned how far along the path they are, so the game knows who leads. Bridges got a planner, and the whole layout scales with one number.
→ [[v2 Hex Path]], [[v2 Hex Platforms]], [[v2 Hex Bridges]], [[v2 Menus and Settings]]

**8 to 13 October, moving and seeing.** The Spider-Man swing, first and second version. The minimap in the corner. The comic picture frames when a beam hits.
→ [[v2 Grapple Swing]], [[v2 Minimap]], [[v2 Beam and Gun]]

**16 to 23 October, dressing the platforms.** Rocks and ruins, then ice cliffs and a crown of ice shards, all breaking with their tile. Stone bridges on the lower chain, falling from the broken end. New beam and gun effects, and the mech falls apart into cubes when it dies. Two speed measurements found what makes the game slow.
→ [[v2 Tile Props]], [[v2 Hex Bridges]], [[v2 Mech Character]], [[v2 Tools and Testing]]

**24 to 31 October, faster and prettier.** The graphics time was cut in half. Paths of flat stones with a plaza in the middle. The ice look with hand-drawn ink lines. The complete new main menu. The first airship, still a model that does not move.
→ [[v2 Pillars and Breaking]], [[v2 Path Paving]], [[v2 Look and Atmosphere]], [[v2 Menus and Settings]], [[v2 Airship Model]]

## November: enemies, ships and matches

**1 to 12 November, snow and a creature.** Hex rock pillars with glacier sides, soft snow on top, fog that hides the pillar ends. The Burrower was modelled and rigged from Talal's note.
→ [[v2 Look and Atmosphere]], [[v2 Burrower]]

**15 to 16 November, the big push.** Until now a lot of work was only on Talal's PC. 31 commits brought it to GitHub on one day. So a commit from "15 November" is often older work. The same weekend: the sentinel swarm, players who come back ahead of the leader, and lower pillars that break.
→ [[v2 Mech Sentinels]], [[v2 Mech Character]], [[v2 Pillars and Breaking]]

**21 to 23 November, everything moves.** Sentinel waves on every piece of path. The Burrower hunts players. Sentinels circle and shoot. Double jump, then hover. Platforms collapse behind the leader. The airship flies.
→ [[v2 Mech Sentinels]], [[v2 Burrower]], [[v2 Jump and Hover]], [[v2 Airship]]

**24 to 29 November, a real match.** The beam hurts everything around its target. The ship got turrets, gunners and a deck to walk on. Two teams, ship lives, lanes, and a lobby. A new detailed ship in yellow and rust. The Burrower circles players and ships and breaks whole bridges. And Talal's VFX showreel.
→ [[v2 Beam and Gun]], [[v2 Airship]], [[v2 Matches and Lobby]], [[v2 Airship Model]]

## December: written, not tried yet

The PC was off, so nothing here has been compiled or played. It all waits in pull requests 26 to 33.

| Date | What | Pull request | Note |
|---|---|---|---|
| 13 December | The Burrower's hoses move into its physics asset | 26 | [[v2 Burrower]] |
| 13 December | Ship: slower flying, fuel outside the lane, guns that turn with the gunner, crew no longer hurt by ship hits | 27 | [[v2 Airship]] |
| 13 December | Gun shots jump to more enemies | 28 | [[v2 Beam and Gun]] |
| 13 December | A ship ahead of everyone makes the path grow | 29 | [[v2 Hex Path]] |
| 13 to 22 December | Sentinels: lag fix, new head, comic look, also for the Burrower | 30 | [[v2 Mech Sentinels]] |
| 15 December | Long caves on the path | 31 | [[v2 Hex Caves]] |
| 15 December | A report with 13 ways to make the game faster | none | [[v2 Pillars and Breaking]] |
| 16 to 17 December | Jetpacks for the mech, more detail on the ship | 32 | [[v2 Mech Character]], [[v2 Airship Model]] |
| 15 to 23 December | Five new main menu looks to choose from | none yet | [[v2 Menus and Settings]] |
| 23 December | Grapple pulls you to a target below you | 33 | [[v2 Grapple Swing]] |
| 23 December | One script for all waiting PC work, and these v2 notes | none | [[v2 Tools and Testing]] |

## Good to know

- Dates are Talal's local time (UTC+8).
- Every single commit with its time: [[Redo3 Timeline]] (v1).

---
← [[v2 Words to Know]] · [[Notes from Claude v2]] · next: [[v2 Threads]] →
