# Quest System

Jarvis generates personalized quests for players using AI, taking into account their current biome, XP level, and playstyle.

---

## Getting a Quest

```
/jarvis quest
```

Or in chat:

```
jarvis, give me a quest
jarvis, what quests do I have?
```

Jarvis will generate a new quest tailored to you, or show your currently active quests if you're already on some.

---

## Quest Types

| Type | Description |
|---|---|
| **Mining** | Mine a certain amount of a specific ore |
| **Combat** | Kill a number of specific mob types |
| **Collection** | Gather items (crafted, dropped, or farmed) |
| **Building** | Build a described structure or place specific blocks |

---

## Multiple Active Quests

Players can have multiple quests running simultaneously:

```yaml
quests:
  max-active-per-player: 3
```

Each quest tracks progress independently via event listeners (block breaks, mob kills, item pickups).

---

## Rewards

Completing a quest earns XP and items. Rewards scale with quest difficulty and player level.

```yaml
quests:
  reward-multiplier: 1.0    # 1.0 = default, 2.0 = double rewards
  scale-to-level: true      # Harder quests for higher-level players
```

---

## Progress Tracking

Quest progress is tracked automatically:
- **Mining quests** — tracked on block break events
- **Combat quests** — tracked on entity death events
- **Collection quests** — tracked on item pickup events
- **Building quests** — tracked on block place events

Progress is saved to the SQLite database and persists through restarts.

---

## Database

Quest data is stored in `plugins/Jarvis/database.db`:

| Table | Contents |
|---|---|
| `player_quests` | Active and completed quests per player |
| `quest_objectives` | Objective progress for each quest |

The database is created automatically on first start. Do not manually edit it while the server is running.

---

## Disabling Quests

To disable the quest system:

```yaml
quests:
  enabled: false
```

Or disable the whole quest feature flag:

```yaml
features:
  quest-system: false
```
