# Changelog

## v0.0.9
- **Admin actions:** Added `console_command` / `console_commands`, `clear_mobs`, `clear_drops`, `save_world`, `set_difficulty`, `announce_all`, `schedule_broadcast`, `lp_group_add`, `lp_group_remove`, `discord_broadcast`
- **Player request system:** Players can ask Jarvis for items; admins approve/deny with `/jarvis requests`, `/jarvis approve`, `/jarvis deny`
- **Butler events:** Auto-greet on player join, death commentary, TPS monitoring with admin in-game alerts
- **Mining:** Fixed ore targeting logic; inventory cleanup now filters junk (cobblestone, dirt, gravel)
- **Schematics:** Fuzzy name matching — no need for exact filenames
- **NPC:** Fixed right-click menu using `NPCRightClickEvent`

## v0.0.8 — Initial Public Release
- WorldGuard integration for region protection
- Fixed Citizens NPC right-click event handling
- General stability improvements

## v0.0.7
- Ollama support (local AI, no API key required)
- Lava, water, and fire avoidance while mining
- Safety settings for dangerous admin actions
- Improved NPC movement and pathfinding
- Multi-AI provider failover

## v0.0.6
- Vein mining (mine full connected ore veins)
- Branch mining pattern (experimental, disabled by default)
- Build undo support with configurable timeout
- Schematic paste preview using glass blocks
- Statistics tracking
- Quest templates for all quest types

## v0.0.5
- Exposed ore priority via raytrace detection
- Dirt-pillar climbing system (replaced broken scaffolding)
- Code quality improvements and constants
- Mining debug mode (`mining.debug: true`)

## v0.0.2
- Fixed scaffolding system (removed; now uses Citizens native pathfinding)
- Fixed ore priority order (was reversed)
- Silk Touch auto-selection for deepslate emerald ore

## v0.0.1
- Initial release
