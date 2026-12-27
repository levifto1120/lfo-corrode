# lfo-corrode

Corrode utility - Visuals (ESP, loot ESP, Fullbright, FOV, Zoom), aimbot, spider climb, freecam, and FPS optimizer.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-corrode/main/corrode.lua"))()
```

## Features

- Aim tab: Aimbot with Aim Key (click the row, then press any key or mouse button), Target Bone, Target Priority, Downed Targets, FOV Radius, Filled FOV Circle, FOV Fill Opacity, Smoothness, Reaction Delay, Sticky Aimbot (stays locked even if the target leaves the FOV while Aim Key is held), No Recoil (replaces `Shared.Recoil` kick functions with zero), Visibility Check, FOV Circle, FOV Arrows toggle + FOV Arrow Size slider (arrows around the FOV circle pointing at ESP targets outside the circle, off screen or behind you, closer targets first, up to 32), Target Tracer (color / thickness), Target NPCs, Ignore Teammates
- Visuals tab: Fullbright toggle (brightens the map locally, rests natural instead of washed out, restores Lighting on unload), FOV Changer toggle + Camera FOV slider 40-120 (gameplay camera FOV, separate from aimbot FOV, restores on disable/unload), Zoom toggle + Zoom Key (click the row, then press any key or mouse button; hold to zoom, default Z) + Zoom Amount slider 1.5x-8x (camera FOV divided by Zoom Amount, smooth release back to full FOV), ESP (Players, NPCs, Boxes, Names, Health Bars, Distance, Tracers, Held Item Tags, Target Loadout HUD + Loadout HUD Size, Closest First, Max Distance, Radar, Radar Range, ESP Color, Box / Tracer Thickness), Loot ESP (Tool Cupboards, Crates & Boxes, Bags & Corpses, Hemp, Ore Nodes, Stone / Iron / Sulfur toggles, Distance, Max Distance, Loot Color)
- Held item tags and the target loadout use proper Rust-style PascalCase item names (e.g. `framing` -> `BuildingPlan`, `stoneaxe` -> `StoneAxe`, `drainpipe` -> `PipeShotgun`, `ak` -> `AssaultRifle`)
- Movement tab: Spider Climb toggle (master switch; pressing the Climb Key toggles it on/off too; walk into or jump onto a wall to climb it, W to climb up, LeftControl / S to climb down), Climb Key (click the row, then press any key or mouse button; default Space, press to toggle climbing on/off), Auto Stick toggle (off by default: when on, starts climbing automatically whenever a wall is in reach without walking into it; when off you have to walk into the wall to latch on), Ledge Mantle (vault over the top edge), Climb Speed, Wall Reach; Freecam toggle + Freecam Key (click the row, then press any key or mouse button to toggle Freecam) + Fly Speed slider (WASD move, Space/E up, Q down, LeftShift boost)
- FPS tab: FPS Helper (lowers graphics quality), World Optimizer toggles (Remove Leaves & Plants - hides leaves, crowns, fronds, ferns, grass, bushes and plants while keeping trunks and whole trees, Remove Particles & Beams, Disable Shadows, Remove Decals & Textures, Remove Post Effects), Rescan World
- Settings tab: Config Name, Auto Load Config, Saved Configs dropdown, Save / Load / Delete / Refresh, Unload Script
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
- Spider Climb - toggle climbing on/off with Climb Key (default Space); walk into a wall to latch on and climb up (W also climbs), hold S or LeftControl to climb down, move away or turn the toggle off to drop off; turn Auto Stick on to auto-start when touching/near a wall without walking into it
- Zoom Key (default Z) - hold to zoom the camera in to Zoom Amount; release to return to normal FOV
- FOV Arrows - red chevrons on the FOV circle pointing toward ESP players/NPCs outside the aim FOV circle (or off screen / behind you) so you know where they are; adjustable size, color follows ESP Color, requires Aimbot + FOV Circle on
- Sticky Aimbot - while Aim Key is held, the current target stays locked even after leaving the FOV circle
- Freecam Key (default V) - toggle freecam on / off
