# DEV_CLIENT — Minecraft Java 26.3 (Fabric)

A client-side Fabric starter project for the **DEV_CLIENT** All-in-One client concept.

## Your selected design
- Theme: **Red & Black**
- Use: **All-in-One**
- Requested modules: Armor HUD, FPS + CPS, Keystrokes, Custom Crosshair, Coordinates, Custom GUI, Potion Effects, Zoom, Combo Counter, Toggle Sprint, Custom Inventory, HUD Editor and Performance Settings.

## Current implementation status
The current Java source includes a basic HUD and a simple module overview screen. Press **Right Shift** in-game to open the menu; press **Escape** to close it. The menu currently lists planned modules and is not yet a full interactive settings editor. The HUD includes:
- DEV_CLIENT label
- FPS counter
- Player XYZ coordinates
- Armor durability percentage and remaining durability

The requested additional modules are documented as the target feature set in `DESIGN_SPEC.md` and their default preferences are recorded in `src/main/resources/config/dev_client.json`. Most listed modules are **not yet implemented as working in-game features**; the menu is currently an overview only.

## Requirements to build
- Minecraft Java Edition 26.3
- Java 25 JDK
- A compatible Gradle installation
- Fabric Loader and Fabric API versions compatible with Minecraft 26.3

The project has not been compiled or tested in a live Minecraft instance. The current environment only has Java 21 and does not have Gradle installed, so this package is source code, **not an installable `.jar`**.

## Build (on a compatible PC)
From this folder, run:

```bash
gradle build
```

If the build succeeds, the mod jar will be placed in `build/libs/`.

## Install (after a successful build)
1. Install Fabric for Minecraft 26.3.
2. Install the matching Fabric API.
3. Put the compiled DEV_CLIENT jar and Fabric API jar in `.minecraft/mods`.
4. Start the Fabric 26.3 profile.

See `DESIGN_SPEC.md` for the requested menu and feature plan.
