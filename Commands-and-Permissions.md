# Commands & Permissions

## Commands

All commands use `/jarvis` as the base. You can also speak to Jarvis in chat naturally — see [AI Providers](AI-Providers) and the `natural-language` config section.

### Player Commands (`jarvis.use`)

| Command | Description |
|---|---|
| `/jarvis summon` | Spawn Jarvis next to you |
| `/jarvis dismiss` | Despawn Jarvis |
| `/jarvis follow` | Call Jarvis back to follow you |
| `/jarvis stop` | Stop the current task (mining, building, etc.) |
| `/jarvis mine` | Start mining — Jarvis finds the best nearby ores automatically |
| `/jarvis mine <ore>` | Mine a specific ore type (e.g. `diamond`, `iron`, `ancient_debris`) |
| `/jarvis attack` | Attack nearby hostile mobs |
| `/jarvis loot` | Open Jarvis's inventory to retrieve collected items |
| `/jarvis clearloot` | Clear everything from Jarvis's inventory |
| `/jarvis heal` | Request a heal (AI confirms if authorized) |
| `/jarvis feed` | Request food (AI confirms if authorized) |
| `/jarvis build <description>` | AI generates and places a structure from your description |
| `/jarvis quest` | View active quests or ask for a new one |
| `/jarvis confirm` | Confirm a pending dangerous action |
| `/jarvis cancel` | Cancel a pending dangerous action |
| `/jarvis <anything>` | Natural language fallback — Jarvis tries to understand and act |

### Admin Commands (`jarvis.admin`)

| Command | Description |
|---|---|
| `/jarvis time <day\|night>` | Set the world time |
| `/jarvis weather <clear\|rain\|storm>` | Set the weather |
| `/jarvis requests` | List all pending player item requests |
| `/jarvis approve <id>` | Approve a player's item request |
| `/jarvis deny <id>` | Deny a player's item request |
| `/jarvis debug` | Show system info: AI provider, active NPCs, active tasks, subsystem status |

---

## Permissions

| Permission | Default | Description |
|---|---|---|
| `jarvis.use` | `true` (all players) | Access to all standard player commands |
| `jarvis.admin` | `op` | Access to admin commands and dangerous butler actions |
| `jarvis.menu.use` | `true` (all players) | Right-click the Jarvis NPC to open the GUI menu |

### Granting Permissions with LuckPerms

```bash
# Give a player jarvis.use
lp user <player> permission set jarvis.use true

# Give a group jarvis.admin
lp group admin permission set jarvis.admin true

# Revoke jarvis.use from a player
lp user <player> permission unset jarvis.use
```

---

## Dangerous Actions & Confirmation

Some butler actions are considered dangerous and always require player confirmation before executing:

- `give_item`, `enchant`, `potion_effect`
- `heal`, `feed`, `set_gamemode`
- `teleport`, `set_time`, `set_weather`
- `set_gamerule`, `set_difficulty`
- `broadcast` / `announce_all`, `schedule_broadcast`
- `clear_mobs`, `clear_drops`, `save_world`
- `console_command` / `console_commands`
- `warp`, `paste_schematic`
- `discord_broadcast`
- `lp_group_add` / `lp_group_remove`

When Jarvis wants to perform one of these, he'll describe what he's about to do and prompt you:

```
Jarvis: I'm about to give you 64 diamonds. Type /jarvis confirm to proceed or /jarvis cancel to abort.
```

The confirmation window expires after `confirmation.timeout-seconds` (default 30 seconds).

> **Note:** `console_command` always requires `jarvis.admin` and is always confirmation-gated by design.

---

## Right-Click GUI Menu

Players with `jarvis.menu.use` can right-click the Jarvis NPC to open a GUI menu with common actions (summon, dismiss, loot, stop, etc.) without typing commands. This uses a controller bell item and is available by default.
