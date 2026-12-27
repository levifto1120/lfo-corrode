# lfo-corrode

Corrode utility - ESP, loot ESP, aimbot, spider climb, freecam, and FPS optimizer.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-corrode/main/corrode.lua"))()
```

## Features

- Aim tab: Aimbot with Aim Key (click the row, then press any key or mouse button), Target Bone, Target Priority, Downed Targets, FOV Radius, Filled FOV Circle, FOV Fill Opacity, Smoothness, Reaction Delay, Sticky Aimbot (stays locked even if the target leaves the FOV while Aim Key is held), No Recoil (replaces `Shared.Recoil` kick functions with zero), Visibility Check, FOV Circle, Target Tracer (color / thickness), Target NPCs, Ignore Teammates
- ESP tab: Players, NPCs, Boxes, Names, Health Bars, Distance, Tracers, Held Item Tags, Target Loadout HUD + Loadout HUD Size, Closest First, Max Distance, Radar, Radar Range, ESP Color, Box / Tracer Thickness
- Movement tab: Spider Climb (walk into or jump onto any wall and hold Climb Key / W to climb it, LeftControl / S to climb down), Climb Key (click the row, then press any key or mouse button; default Space), Auto Stick (grab walls without holding Climb Key), Ledge Mantle (vault over the top edge), Climb Speed, Wall Reach
- Freecam tab: Freecam toggle + Freecam Key (click the row, then press any key or mouse button to toggle Freecam) + Fly Speed slider (WASD move, Space/E up, Q down, LeftShift boost)
- Loot tab: Loot ESP with Tool Cupboards, Crates & Boxes, Bags & Corpses, Hemp, Ore Nodes (Stone / Iron / Sulfur), Distance, Max Distance, Loot Color
- FPS tab: FPS Helper (lowers graphics quality), World Optimizer toggles (Remove Leaves & Plants, Remove Particles & Beams, Disable Shadows, Remove Decals & Textures, Remove Post Effects), Rescan World
- Settings tab: Config Name, Auto Load Config, Saved Configs dropdown, Save / Load / Delete / Refresh, Unload Script
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
- Spider Climb - walk into a wall and hold Climb Key (default Space) or W to climb; hold LeftControl or S to climb down; release Climb Key/W to hang, release all or move away to drop off
- Sticky Aimbot - while Aim Key is held, the current target stays locked even after leaving the FOV circle
