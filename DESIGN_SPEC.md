# DEV_CLIENT 26.3 — Feature & UI Specification

## Target
- Minecraft Java Edition 26.3
- Fabric client-side mod
- Visual identity: Red & Black
- Product type: All-in-One utility client

## Main menu
1. HUD
2. Visuals
3. Gameplay
4. Inventory
5. Performance
6. Theme & Profiles

## Requested modules

| Module | Planned controls / display |
|---|---|
| Armor HUD | Helmet, chestplate, leggings and boots; durability percentage |
| FPS + CPS | FPS counter and left/right mouse clicks per second |
| Keystrokes | W, A, S, D, Space, Shift and mouse buttons |
| Custom Crosshair | Presets, color, size, gap and thickness |
| Coordinates | X, Y, Z and optional facing direction |
| Custom GUI | Red/black panels, accent color, scale and opacity |
| Potion Effects | Active effect name, icon/level and remaining time |
| Zoom | Hold/toggle zoom key and adjustable zoom strength |
| Combo Counter | Consecutive-hit counter; reset after a configurable delay |
| Toggle Sprint | Toggle sprint state and configurable keybind |
| Custom Inventory | Client-side inventory presentation and optional armor preview |
| HUD Editor | Move, scale, show/hide and reset HUD elements |
| Performance Settings | Particle/animation controls and supported optimization toggles |

## Default visual theme
- Background: `#101010`
- Panel: `#1B1B1B`
- Accent: `#E32636`
- Main text: `#FFFFFF`
- Secondary text: `#A8A8A8`

## Implementation status

The current starter source has a basic in-game HUD for the client title, FPS, coordinates and armor durability. The JSON file records the requested default theme and module preferences. The remaining modules are design/configuration targets and are **not yet implemented as working features**. In particular, a menu toggle in the config does not mean that a feature is already coded.

## Build environment

The project targets Java 25 and Minecraft 26.3/Fabric. Compile only after installing a compatible Java 25 JDK and a compatible Gradle distribution, then verify the exact Minecraft, Loader, Loom and Fabric API versions for the target release. This source snapshot has not been compiled or tested in-game.
