↑ [[Notes from Claude v2]]

# v2 Minimap

The round map in the top right corner: platforms, bridges, you and the other players.

## In plain words

The map is one picture (1024 x 1024 pixels, 40 cm per pixel) that your machine paints by itself. When a platform or bridge appears, or a tile falls, only that small part of the picture is painted again. When you walk, only the strip that comes into view is painted. The material on the screen then just shows the round piece around you. That is why it costs almost nothing.

Brightness shows height: tiles above you are brighter. You are an arrow, others are dots.

Nothing is sent over the network for it. Every machine already has the platforms and bridges.

## Mind map

```mermaid
mindmap
  root((Minimap))
    Painted picture
      1024 x 1024
      Only changed parts
      At most 10 times a second
    Shows
      Tiles and height
      Bridges
      You as an arrow
      Four other players
    Does not show
      Burrowers
      Ships
      Caves
    Where
      Top right in the HUD
```

## How it works

```mermaid
flowchart TD
  A["Platform or bridge appears"] --> C["Minimap subsystem marks that area"]
  B["A tile falls"] --> C
  D["You walk"] --> E["Marks the new strip"]
  C --> F["Paint the marked areas, at most every 0.1 s"]
  E --> F
  F --> G["The widget shows the round part around you"]
```

## Classes

```mermaid
classDiagram
  class UMyHexMinimapSubsystem {
    RegisterPlatform()
    RegisterBridge()
    GetMinimapTexture()
  }
  class UMyHexMinimapWidget {
    ViewRadius
    bRotateWithCamera
  }
  class UMyHexMinimapSettings {
    CmPerPixel
    HeightMin
    HeightMax
  }
  class AMyHUD {
    InitOverlay()
  }
  AMyHUD --> UMyHexMinimapWidget : creates
  UMyHexMinimapWidget --> UMyHexMinimapSubsystem : shows its picture
  UMyHexMinimapSubsystem --> UMyHexMinimapSettings : reads
```

| Class | What it does |
|---|---|
| `UMyHexMinimapSubsystem` | Paints the picture on every machine that draws a screen |
| `UMyHexMinimapWidget` | The round image; gives the material the picture, your place and the other players |
| `UMyHexMinimapSettings` | Project Settings > Game > Hex Minimap |
| `M_HexMinimap` | The material that draws it |
| `AMyHUD` | Puts the widget in the corner |

## What you can change

- **On the widget:** `ViewRadius` (60 m from the middle to the rim), `bRotateWithCamera` (on; off = north is up), `MinimapSize` (256).
- **In Project Settings > Game > Hex Minimap:** `CmPerPixel` (40), `BridgeWidthInHexRadii` (0.8), `HeightMin` / `HeightMax` (-20 m to 40 m, the range the brightness covers).

Distances double at HexRadius 200, like everything else.

## Good to know

- Place it only with the one viewport slot in `AMyHUD::InitOverlay`. The first version was off the screen because two later calls reset its corner.
- Only four other players fit in the material.
- The first platform decides the scale; a later platform with another HexRadius does not change it.

## How it got here

- **9 to 10 October** (thread "Hex platform and bridge minimap"): built, then moved into view, then tiles above you made brighter.

## Still open

- Never tested with two players, as far as the threads say.
- Burrowers, ships and caves are not on the map (a player who flies a ship still shows as a dot).

More detail: [[Redo3 Hex Minimap]] (v1).

---
← [[v2 Hex Caves]] · [[Notes from Claude v2]] · next: [[v2 Grapple Swing]] →
