↑ [[Notes from Claude v2]]

# v2 Look and Atmosphere

Why the world looks like blue ice with ink lines, where the fog and snow come from, and where to change each colour.

## In plain words

The look is a comic style blue night: ice pillars with dark, hand drawn **ink lines**, snow on the edges, blue mist, and a dense fog floor under the lower platforms. The lower pillars and the stone bridges fade into that fog, so you never see where they end.

All of it is only for show. Every machine draws it for itself. The server sends only two kinds of fog: the fog wall at the end of the path and the mist the path segments place.

The materials need to know where a tile sits, for example "is this side open?" or "how far am I from the edge?". The platform writes that into two small numbers on every tile when it builds itself, and the materials read them.

## Mind map

```mermaid
mindmap
  root((Look and atmosphere))
    Ink lines
      Outline of shapes
      Open hex edges
      Fade out at 1 km
    Ice and snow
      Ice tops
      Glacier sides
      Snow from the edge inwards
    Fog
      Fog floor below
      Pillars fade into it
      Fog wall at the path end
    Around the platforms
      Variant A, B or C
      Mist, flakes, gusts
      Clouds, switched off
    One colour source
      MPC_HexAtmosphere
```

![[redo3_top_snow_off_on.jpg]]

Top snow on the pillars, off and on.

## How it works

**On the platforms:**

```mermaid
flowchart TD
  A["Platform builds its tiles"] --> B["Writes two numbers per tile: open sides and rings from the edge, distance to a path"]
  B --> C["Pillar materials: ice, ink, snow, fade into fog"]
  D["MPC_HexAtmosphere: the fog colours"] --> C
  D --> E["Fog cards, mist, fog walls"]
```

**Around them:**

```mermaid
flowchart TD
  F["Path spawner starts"] --> G["Picks the atmosphere variant, C by default"]
  F --> J["Server: fog wall at the end of the path"]
  G --> H["Effects that follow your camera: snowfall, haze"]
  G --> I["Every platform runs the variant's graph: mist, flakes, dust"]
  J --> K["6 s after the path grows, it glides to the new end"]
```

1. **Pillars.** Upper pillars use `MI_Pillar2_V2_1` (material `M_Pillar2`). Lower pillars use `MI_SmallPillar_HexRock` (material `M_SmallPillarLines`). Both do the same in order: surface, ink, snow, fade into fog.
2. **Ink** is calculated inside the material from the view angle, the creases and the open hex edges. Lines get wider with distance (from 30 m), fade from 500 m and are gone at 1 km.
3. **Fade into fog.** The lowest part of a pillar turns into exactly the fog colour. That is much cheaper than see-through materials.
4. **Atmosphere variants.** The path spawner holds a list of three layouts (A, B, C). Each has a graph for the platforms, effects that follow the camera, and can change the level's fog.
5. The **fog wall** at the path end hides new platforms while they appear.

## Classes and assets

```mermaid
classDiagram
  class AMyHexPathSpawner {
    AtmosphereVariants
    AtmosphereVariant
    PathEndFogSystem
    WindYaw
  }
  class AMyHexAtmosphereFX {
    System
    bFitToPlatform
    GustAmount
  }
  class AMyHexAtmosphereFXNet {
    sent by the server
  }
  class AMyHexPlatform {
    AtmospherePCG
    tile numbers for materials
  }
  AMyHexPathSpawner --> AMyHexAtmosphereFX : camera effects
  AMyHexPathSpawner --> AMyHexAtmosphereFXNet : fog wall
  AMyHexPlatform --> AMyHexAtmosphereFX : mist and flakes
  AMyHexAtmosphereFX <|-- AMyHexAtmosphereFXNet
```

| Piece | What it does |
|---|---|
| `AMyHexAtmosphereFX` | One actor holding one [[v2 Words to Know#Niagara\|Niagara]] effect; can fit itself to a platform and blow with the wind |
| `AMyHexAtmosphereFXNet` | The same, spawned by the server and sent to clients |
| `MPC_HexAtmosphere` | The one place for `FogColor` and `FogFadeColor` |
| `BP_HexFogFadeSync` | Placed in StartupMap; keeps the fade colour equal to the fog |
| `M_Pillar2`, `M_SmallPillarLines` | Pillar materials with ink, snow and fade |
| `PCG_HexAtmo_A / B / C` | The three platform layouts of mist and flakes |
| `BP_MyHexPlatform` | Keeps one cloud bank per lower platform |

## Where to change what

| You want to change | Go to |
|---|---|
| Fog and mist colour | `FogColor` in `MPC_HexAtmosphere` (the level's height fog is separate, change it in the level) |
| Ink colour, width, wobble | `InkColor`, `EdgeWidthPx`, `SilhouetteWidth`, `InkWobbleAmount` in the pillar material instances |
| Snow on the edges | The snow settings in `MI_Pillar2_V2_1` and `MI_SmallPillar_HexRock` |
| Which atmosphere runs | `AtmosphereVariant` on `BP_MyHexPathSpawner` (2 = C), or `Aura.AtmosphereVariant 0`, `1`, `2` before Play |
| Wind direction | `WindYaw` on the path spawner (30) |
| The fog wall | **Hex Path > Fog** on the path spawner |
| Clouds around the lower platforms | In `PCG_HexAtmo_C`, node "Lower-chain clouds": set `CloudDensity` to 1 |

## Good to know

- Clouds were built and then saved switched off (`CloudDensity` 0). That is on purpose, not a bug.
- The bridge torches keep their light but have no fire, because 126 fires cost 3 to 4 ms.
- The ink on a tile edge does not appear on new edges when neighbours fall. Talal chose that on 14 October.

## How it got here

- **14 to 16 October:** edge mask in the pillar material (thread "Hex edge mask in material").
- **20 October:** fog on the platform edges through a [[v2 Words to Know#RVT|virtual texture]] (thread "Fog on platform edges").
- **24 to 26 October:** three fog and snow variants, then the ice look in three rounds; V2.1 won (thread "Fix and extend the hex ink lines" went on with the ink).
- **30 October to 1 November:** fade into fog, clouds, and a cheaper atmosphere (thread "Optimize the hex atmosphere effects").
- **5 to 6 November:** snow drifts, ink that works with [[v2 Words to Know#Nanite|Nanite]], ink on lower pillars and bridges.
- **15 November:** all of it pushed.

## Still open

- **The edge fog cannot be seen.** The cube on `BP_MyCharMech` that should draw it (`EdgeFogVolume`) has no mesh.
- The fog fade on the lower pillars uses a length of 487.69 but the pillar is 1000 long (`MeshLengthLocal` on `MI_SmallPillar_HexRock`).
- Far platform edges have little ink. A screen-wide outline would fix it.
- The unused `M_HexIce` can be deleted.

More detail: [[Redo3 Hex Look and Atmosphere]] (v1).

---
← [[v2 Pillars and Breaking]] · [[Notes from Claude v2]] · next: [[v2 Hex Caves]] →
