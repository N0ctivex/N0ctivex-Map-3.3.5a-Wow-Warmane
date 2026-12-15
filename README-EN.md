# N0ctivex

**World atlas and encounter guide for World of Warcraft: Wrath of the Lich King 3.3.5a**

Version 2.2 · Build 12340 · Interface 30300 · Lua 5.1

Press **M** to find a dungeon or raid entrance, add it to your route, and check your role before the pull. N0ctivex also includes a customizable minimap, saved locations, and a searchable NPC directory.

**Language support** — Search in English or Spanish. The encounter guides and some controls are in Spanish. This README pairs Spanish button labels with English instructions.

## Installation

1. Close WoW and extract the ZIP.
2. Copy the [N0ctivex folder](N0ctivex/) into `World of Warcraft/Interface/AddOns/`. When updating, replace the old addon folder and keep your `WTF` folder.
3. Check that the file path ends in `Interface/AddOns/N0ctivex/N0ctivex.toc`. If you see two nested N0ctivex folders, move the inner one up a level.
4. Enable **N0ctivex** in the **AddOns** menu on the character selection screen. Log in and press **M**.

The addon runs directly from the included files. You only need the development tools to test or package it.

## Quick start — Icecrown Citadel

1. Press **M**, search for **ICC**, and select the entrance.
2. Click **Ir al punto** (Go to waypoint) to display the direction arrow.
3. Open **Jefes y mecánicas** (Bosses and mechanics) and select **Libramorte Colmillosauro** (Deathbringer Saurfang).
4. Click **Elegir clase y rama** (Choose class and specialization). Select **Paladín → Protección → Usar este perfil** (Use this profile).

The Protection Paladin guide explains when to taunt after Rune of Blood and which abilities to avoid when Blood Beasts spawn. To go straight to the raid guide next time, type `/azboss ICC`.

## Map controls

| Action | Control |
| --- | --- |
| Open or close the atlas | Press **M** or click the minimap compass |
| Enter a zone or zoom in | Left-click |
| Go up one map level | Right-click |
| Zoom and pan | Scroll and drag over the terrain |
| Move the window | Drag the title or the upper-left grip when the panels are hidden |
| Resize proportionally | Drag the bottom-right corner |
| Hide or restore panels | Click **Ocultar** (Hide). An X means the panels are hidden. Click the same box to bring them back |
| Create a waypoint and add it to your route | Shift + right-click the terrain on a zone map |
| Append an existing destination | Shift + left-click a marker or list entry with coordinates |
| Adjust visibility, scale, colors, and minimap settings | Click the gear icon |

## Character profiles and encounter guides

Click the minimap skull to open the featured raids, or select a dungeon in the atlas to browse its encounters. WoW saves your guide profile per character. Choosing a profile leaves your in-game talents unchanged.

- **10 classes, 30 talent trees, 34 profiles.** Feral Druids can choose Bear or Cat. Each Death Knight tree supports tank or melee DPS guidance.
- **434 encounter entries.** The featured raids cover 60 base encounters plus five heroic Trial of the Grand Crusader variants. Each has separate instructions for tanks, healers, melee DPS, and ranged DPS.
- **Specialization advice.** The guide combines encounter mechanics with your role and specialization priorities. Selected encounters include extra tips for specific builds. Other encounters use general role advice.

| Shortcut | Raid |
| --- | --- |
| `/azboss NAXX` | Naxxramas |
| `/azboss OS` | The Obsidian Sanctum |
| `/azboss EOE` | The Eye of Eternity |
| `/azboss VOA` | Vault of Archavon |
| `/azboss ULDUAR` | Ulduar |
| `/azboss TOC` | Trial of the Crusader |
| `/azboss TOGC` | Trial of the Grand Crusader — heroic changes from TOC |
| `/azboss ONY` | Onyxia’s Lair |
| `/azboss ICC` | Icecrown Citadel |
| `/azboss RS` | The Ruby Sanctum |

## Commands and troubleshooting

Enter the commands exactly as shown, even on an English client.

| Command | Action |
| --- | --- |
| `/n0 ajustes` | Open settings |
| `/n0 here` | Return to your current location |
| `/mapa cerca` | Sort nearby destinations by distance |
| `/mapa siguiente` | Advance to the next waypoint |
| `/mapa parar` | Clear the active route and keep saved markers |
| `/n0 icons` | Reset minimap button positions |
| `/n0 wow` | Open the built-in WoW map |
| `/mapa original` | Restore the previous M key binding |
| `/mapa` | Reassign M to N0ctivex if the addon is loaded |
| `/mapa estado` and `/n0 debug` | Check the key binding and addon status |

If M opens another map, check for competing map addons and run `/mapa` outside combat. If WoW does not recognize the command, check the installation path and confirm that the addon is enabled.

## Development

The [TOC manifest](N0ctivex/N0ctivex.toc) sets the load order. Modules share the `NX335` table. WoW stores per-character settings in `N0ctivexDB`.

| Files | Purpose |
| --- | --- |
| [Core.lua](N0ctivex/Core.lua) | Events, key bindings, navigation, filters, and routes |
| [Interface.lua](N0ctivex/Interface.lua) and [Icons/](N0ctivex/Icons/) | Window controls, settings, minimap, and TGA textures |
| [Maps.lua](N0ctivex/Maps.lua) and [Terrain.lua](N0ctivex/Terrain.lua) | Zones and map tiles |
| [Routes.lua](N0ctivex/Routes.lua) and [People.lua](N0ctivex/People.lua) | Route and NPC data |
| [Instances.lua](N0ctivex/Instances.lua) | Instances, encounters, and reference loot |
| [Guia.lua](N0ctivex/Guia.lua) | Guide menus, profile selection, and encounter strategies |
| [Bandas.lua](N0ctivex/Bandas.lua) | Featured raids and role assignments |
| [Ramas.lua](N0ctivex/Ramas.lua) | Specialization profiles and recommendations |

### Testing and packaging

Run these commands from the repository root with Lua 5.1 and Python 3.8 or later. If your Lua 5.1 executable is named `lua`, use that name instead of `lua5.1`.

```sh
lua5.1 tests/smoke.lua
lua5.1 tests/smoke.lua upgrade
python tools/package.py
```

The [smoke tests](tests/smoke.lua) simulate a fresh installation and an upgrade with saved preferences. Both deliberately trigger an error near the end to test key binding recovery. The expected final line is `PASS automatic fallback /mapa`.

The [packaging script](tools/package.py) checks the modules listed in the manifest and writes an installable ZIP to `dist/`.

## Compatibility and limitations

- Tests passed under Lua 5.1.5 with a simulated WoW interface. Layout and controls still need verification in the Warmane client.
- The atlas covers outdoor areas. Use `/n0 wow` for interior maps and native quest tracking. Labels embedded in map textures remain visible when panels are hidden.
- The arrow points straight toward your destination. It cannot account for obstacles, elevation, or transport connections.
- The guides provide reference material without live combat alerts. Locations, loot, and mechanics may vary by server.

When reporting a bug, include your client build, language, steps to reproduce the issue, and the full error message.

## Credits and licensing

The [Spanish manual and source list](N0ctivex/LEEME.txt) document the use of AzerothCore, Astrolabe, pfQuest, Mapster, and WoW interface references. N0ctivex is an independent project unaffiliated with Blizzard Entertainment or Warmane.

The project has no distribution license yet. Third-party materials remain subject to their respective terms.
