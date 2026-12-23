↑ [[Notes from Claude v2]]

# v2 Beam and Gun

The mech's two weapons: how they hit, how much they hurt, and what you see.

## In plain words

**Gun** (left mouse): one shot, one hit. It damages characters, ships and sentinels.

**Beam** (right mouse): hold to charge, let go to fire. The first enemy in line takes 150. Every other enemy around it takes 75. The longer you held it, the bigger that circle: 60 cm for a tap, 6 m after 2.5 s. Lightning jumps from the first enemy to the others.

Damage is always decided on the server. What you see (muzzle flash, beam, lightning, numbers) is drawn on each machine.

## Mind map

```mermaid
mindmap
  root((Beam and gun))
    Beam
      Hold to charge
      150 on the first
      75 around it
      Circle 0.6 to 6 m
    What you see of it
      Charge glow and rings
      Comic frames on screen
      Lightning arcs
      Blue sphere
    Gun
      One hit per shot
      Muzzle flash and smoke
      Hits sentinels too
      Bounce in PR 28
    Damage numbers
      Drawn by Niagara
      White, orange crit
```

## The beam, step by step

```mermaid
flowchart TD
  A["Hold right mouse"] --> B["Charge effect; only you see a faint sphere where it would land"]
  B --> C["Let go: your machine sends where you aim"]
  C --> D["Server draws its own line and checks your hit"]
  D --> E{"First enemy on the line?"}
  E -- "none" --> F["No splash"]
  E -- "found" --> G["150 damage"]
  G --> H["75 damage to every other enemy in the circle"]
  H --> I["Every machine: blue sphere and one lightning arc per enemy"]
  C --> J["Your screen: comic frames, zoom and shake"]
```

- The server never trusts the client's hit blindly. It checks that the enemy is near its own line and not behind a wall.
- Damage waits for the next moment (the next [[v2 Words to Know#Tick|tick]]), because sentinels cannot be changed while their own system is working.
- The person who fires sees blue comic frames (`M_PP_CastFrames`); a player who gets hit should see black and white ones (`M_PP_ImpactFrames`).

![[redo3_bs_zone_600cm_arc.jpg]]

A full charge: the 6 m zone and one arc.

## The gun, step by step

1. The ability sends your crosshair hit to the server.
2. Characters and ships: the server applies `GE_GunShootDamage`.
3. Sentinels: the server checks the shot against their hit shapes, because a sentinel is not a normal actor ([[v2 Mech Sentinels]]).
4. The look: one entry per shot in the Niagara data channel `NDC_GunShootHit`, which plays the flash at the muzzle and at the hit.

> [!warning] Not in your game yet: bouncing shots (PR 28)
> After a hit the shot jumps to the nearest enemy that was not hit yet, up to 3 times, within 8 m, with 70%, 49% and 34% of the damage. "Bounce" here means from enemy to enemy, not off walls. Settings are in `GA_GunShootBP` > Class Defaults > **Bounce** (`MaxBounces` 0 turns it off). Players are only jumped to in a match, and only the other team. Not compiled or tried yet. Test plan: `Docs/GunBounce/README.md`.

## Classes

```mermaid
classDiagram
  class UMyGameplayAbility {
    OnServerMouseCursorData()
  }
  class UGA_Beam {
    HitDamage
    SplashDamage
    ApplyBeamDamage()
  }
  class UGA_GunShoot {
    DamageEffectClass
  }
  class UMySplashDamageLibrary {
    ApplySplashDamage()
    GetEnemiesInRadius()
  }
  class AMyBeamSplashCueRelay {
    tells every machine
  }
  class UGCN_BeamSplash {
    arcs and sphere
  }
  UMyGameplayAbility <|-- UGA_Beam
  UMyGameplayAbility <|-- UGA_GunShoot
  UGA_Beam --> UMySplashDamageLibrary : damage around a point
  UGA_Beam --> AMyBeamSplashCueRelay : show it
  AMyBeamSplashCueRelay --> UGCN_BeamSplash : plays
```

| Class or asset | What it does |
|---|---|
| `UGA_Beam` / `GA_BeamBP` | The beam: charge time, damage, screen effects |
| `UGA_GunShoot` / `GA_GunShootBP` | The gun |
| `UMySplashDamageLibrary` | "Hurt every enemy around this point", usable from Blueprints (`ApplySplashDamage`) |
| `AMyBeamSplashCueRelay` | A short-lived actor that brings the splash to every machine |
| `GC_BeamSplash` | Draws the arcs (`NS_BeamSplashArc`) and the zone sphere |
| `GC_BeamChargingLooping`, `GC_Beam` | Charge effect and beam effect |
| `AMyPlayerController2` | Plays the comic frames and writes the damage numbers |
| `NDC_DamageNumbers`, `NS_DamageNumbers` | Damage numbers drawn by [[v2 Words to Know#Niagara\|Niagara]], no widgets |

## What you can change

In the Class Defaults of `GA_BeamBP`:

| Setting | Default | What it does |
|---|---|---|
| `HitDamage` / `SplashDamage` | 150 / 75 | Damage on the first enemy / around it |
| `Splash.Radius` | 600 (6 m) | Circle at full charge |
| `Splash.EdgeDamageScale` | 1 | Below 1 makes the damage weaker towards the edge |
| `FullChargeTime`, `MinChargeSplashScale` | 2.5 s, 0.1 | How the circle grows |
| `MaxSplashArcs` | 24 | Most lightning arcs |
| `bShowChargePreview` | on | The faint sphere while you charge |
| `bSplashOnlyOnEnemyHit` | on | Off: hitting the ground splashes too |
| `CastFOVOffset`, `CastImpactDuration` | -8, 0.9 s | The zoom and length of your screen effect |

**Gun damage:** `GE_GunShootDamage`. In git it is **1**; Talal's 1000 is only a local change. It counts for sentinels too.

**Damage numbers:** colours and size are on the player controller, category **DamageNumbers**.

## Good to know

- Outside a match the beam's splash also hurts other players. In a match, teammates are safe unless friendly fire is on.
- To use the splash elsewhere, for example for a grenade, call `ApplySplashDamage` on the server, one tick later if it starts from input.
- A killing hit on another player shows no damage number.

## How it got here

- **4 to 5 October:** muzzle smoke and Niagara damage numbers.
- **10 to 11 October:** the comic frames (thread "Beam hit impact effect").
- **13 to 23 October:** beam and gun effects after a reference video, eight versions of the beam (thread "Beam and gunshot Niagara effects").
- **24 to 29 November:** splash damage, charge circle, arcs and preview (thread "Add beam splash damage and effects", PRs 18, 24, 25). All test runs passed, without network delay.
- **13 December:** bouncing shots (thread "Add bounce damage to gunshot ability", PR 28, open).

## Still open

- Decide the real gun damage and commit it (`GE_GunShootDamage` is 1 in git).
- It is not recorded that `GA_BeamBP` calls the frames for the player who gets hit.
- The damage numbers were not confirmed in a multiplayer game after the last fix.
- The comic frames cover the start of the blue sphere on your own screen; a longer `ZoneHoldTime` on `GC_BeamSplash` would help.

More detail: [[Redo3 Beam and Gun FX]], [[Redo3 Beam Splash]] (v1).

---
← [[v2 Mech Character]] · [[Notes from Claude v2]] · next: [[v2 Ability System]] →
