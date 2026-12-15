# CoordsOnScreen

A client-side Fabric mod for Minecraft that renders colored coordinates on the HUD.

Supported Minecraft versions: **26.4**, 26.3, 26.2 and 26.1.2. Each Minecraft version gets its own build, named `coordsonscreen-mc<mc_version>_<mod_version>.jar`. This branch targets 26.4; older targets live on the `mc26.3`, `mc26.2` and `mc26.1.2` branches.

- Shows your current position, color-coded by dimension (Overworld green, Nether red, End purple).
- In the Overworld/Nether it also shows the equivalent coordinates in the other dimension.
- Optional biome line (colored to match the biome) and structure line (singleplayer only).
- Configurable corner, padding, text size and per-line toggles, via `config/coordsonscreen.json` or an in-game Cloth Config screen (opened through ModMenu).

## Building

Run `./gradlew build`; the mod jar is produced in `build/libs/`.

## Dependencies

- Fabric API (required)
- Cloth Config and ModMenu (optional — only needed for the in-game settings screen)

## License

Available under the MIT license.
