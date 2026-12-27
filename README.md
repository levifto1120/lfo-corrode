# lfo-corrode

Corrode utility - Visuals (ESP, loot ESP, Fullbright, FOV, Zoom), aimbot, spider climb, freecam, and FPS optimizer.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-corrode/main/corrode.lua"))()
```

## Features

- Aim tab: Aimbot with Aim Key (click the row, then press any key or mouse button), Target Bone, Target Priority, Downed Targets, FOV Radius, Filled FOV Circle, FOV Fill Opacity, Smoothness, Reaction Delay, Sticky Aimbot (stays locked even if the target leaves the FOV while Aim Key is held), No Recoil (replaces `Shared.Recoil` kick functions with zero), Visibility Check, FOV Circle, FOV Arrows toggle + Filled Arrows toggle (solid filled arrowheads, off = hollow outline) + FOV Arrow Size slider 2-40 (default 18, goes tiny) + FOV Arrow Color picker (arrowheads just outside the FOV circle pointing at ESP targets outside the circle, off screen or behind you, closer targets first, up to 32; works even with Aimbot off), Target Tracer (color / thickness), Target NPCs, Ignore Teammates
- Visuals tab: Fullbright toggle (brightens the map locally, rests natural instead of washed out, restores Lighting on unload), FOV Changer toggle + Camera FOV slider 40-120 (gameplay camera FOV, separate from aimbot FOV, restores on disable/unload), Zoom toggle + Zoom Key (click the row, then press any key or mouse button; hold to zoom, default Z) + Zoom Amount slider 1.5x-8x (camera FOV divided by Zoom Amount, smooth release back to full FOV), ESP (Players, NPCs, Boxes, Box Style dropdown - full Boxes or corner brackets-style Corners - Corner Length slider 4-60, Names, Health Bars, Distance, Tracers, Held Item Tags, Target Loadout HUD + Loadout HUD Size, Closest First, Max Distance, Radar, Radar Range, ESP Color, Box / Tracer Thickness), Loot ESP (Tool Cupboards, Crates & Boxes master toggle plus per-box pickers: Military Crate, Drift Crate, Supply Crate, Toolbox, First Aid Case, Elite Crate, Ration Box, Wreck Trunk; Bags & Corpses, Hemp, Ore Nodes, Stone / Iron / Sulfur toggles, Distance, Max Distance, Loot Color)
- Held item tags and the target loadout use proper Rust-style PascalCase item names (e.g. `framing` -> `BuildingPlan`, `stoneaxe` -> `StoneAxe`, `drainpipe` -> `PipeShotgun`, `ak` -> `AssaultRifle`)
- Movement tab: Spider Climb toggle (master switch only - turning it on never starts a climb by itself), Manual Climb toggle (turn wall climbing on/off by hand; off by default, nothing happens near a wall until you flip this on or press Climb Key), Climb Key (click the row, then press any key or mouse button; default Space, press to toggle Manual Climb on/off), Auto Stick toggle (off by default: when on, starts climbing automatically whenever a wall is in reach without needing Manual Climb; turn it off for 100% manual control), Ledge Mantle (vault over the top edge), Climb Speed, Wall Reach; Freecam toggle + Freecam Key (click the row, then press any key or mouse button to toggle Freecam) + Fly Speed slider (WASD move, Space/E up, Q down, LeftShift boost)
- FPS tab: FPS Helper (lowers graphics quality), World Optimizer toggles (Remove Leaves & Plants - hides leaves, crowns, fronds, ferns, grass, bushes and plants while keeping trunks and whole trees, Remove Particles & Beams, Disable Shadows, Remove Decals & Textures, Remove Post Effects), Rescan World
- Settings tab: Config Name, Auto Load Config, Saved Configs dropdown, Save / Load / Delete / Refresh, Unload Script
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
- Spider Climb - turning the master switch on does not climb. Flip Manual Climb on (or press Climb Key, default Space) to start climbing when touching/near a wall; W climbs up, hold S or LeftControl to climb down or drop off; turning Manual Climb off or the master switch off releases the wall. Auto Stick in Spider Settings is the only auto-start mode (off by default)
- Zoom Key (default Z) - hold to zoom the camera in to Zoom Amount; release to return to normal FOV
- FOV Arrows - arrowheads just outside the FOV circle pointing toward ESP players/NPCs outside the aim FOV circle (or off screen / behind you) so you know where they are; toggle Filled Arrows for solid vs hollow, size 2-40 (tiny to huge), color picker; works whenever FOV Arrows is on
- Box Style - switch player ESP between full Boxes or corner brackets (Corners) with adjustable Corner Length
- Sticky Aimbot - while Aim Key is held, the current target stays locked even after leaving the FOV circle
- Freecam Key (default V) - toggle freecam on / off
