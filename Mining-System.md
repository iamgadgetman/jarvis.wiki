# Mining System

Jarvis can autonomously find, navigate to, and mine ores while collecting the drops into his own inventory. He avoids hazards, handles terrain obstacles, and returns to you when his inventory fills up.

---

## Starting Mining

```
/jarvis mine             — Mine whatever is most valuable nearby
/jarvis mine diamond     — Target diamond ore specifically
/jarvis mine iron        — Target iron ore specifically
/jarvis mine ancient_debris
```

You can also use natural language in chat:

```
jarvis, go mine me some diamonds
jarvis, mine iron and gold
```

---

## How It Works

Mining uses a five-phase state machine:

| Phase | What Jarvis Does |
|---|---|
| **SEARCHING** | Scans a configurable radius for exposed ore (raytrace) or hidden ore in range |
| **MOVING** | Navigates toward the target block using Citizens pathfinding |
| **MINING** | Breaks the block; uses Fortune III by default, Silk Touch for deepslate emerald ore |
| **COLLECTING** | Picks up the drops from the ground |
| **RETURNING** | Travels back to your position when done or inventory is full |

### Ore Detection Priority

Jarvis values ores in this order (highest to lowest):

1. Ancient Debris
2. Emerald
3. Diamond
4. Gold
5. Redstone / Lapis Lazuli
6. Iron
7. Copper
8. Coal

Exposed ore (visible to raytrace from Jarvis's position) is always prioritized over ore hidden inside stone.

---

## Obstacle Handling

### Vertical Climbing
When Jarvis reaches terrain more than `climb-height-threshold` blocks above him, he places a dirt pillar to climb it. The pillar is automatically cleaned up after use.

### Stuck Recovery
If Jarvis hasn't made progress in `stuck-recovery.teleport-threshold` ticks (default 60 = 3 seconds), he teleports directly back to you and stops the current task.

### Hazard Avoidance
- Ore blocks adjacent to lava or water are skipped when `avoid-lava`/`avoid-water` are enabled
- Fire is always avoided

---

## Vein Mining

When `enable-vein-mining: true`, Jarvis mines all connected blocks of the same ore type in one pass. For example, a 6-block diamond vein is collected entirely before moving on.

```yaml
mining:
  enable-vein-mining: true
  max-vein-size: 64    # Safety cap to prevent runaway vein mining
```

---

## Inventory Management

Jarvis carries collected ores in his own NPC inventory. Junk blocks (cobblestone, dirt, gravel) are filtered out automatically — only actual drops are kept.

When inventory reaches `auto-return-threshold` percent full (default 90%), Jarvis stops mining and returns to you.

To retrieve items at any time:
```
/jarvis loot       — Opens Jarvis's inventory GUI
/jarvis clearloot  — Clears everything from his inventory
```

---

## Torch Placement

Jarvis can auto-place torches while mining:

```yaml
mining:
  place-torches: true
  torch-spacing: 8    # One torch placed every 8 blocks
```

Torches must be in his inventory to place them. Disabled by default.

---

## Branch Mining

An experimental branch-mining pattern is available but disabled by default:

```yaml
mining:
  enable-branch-mining: false
```

This digs horizontal tunnels to expose ore in a grid pattern. Enable with caution — it can use a lot of server resources in busy areas.

---

## Tuning Performance

On a busy server, reduce the search radius and increase the stuck threshold to reduce lag:

```yaml
mining:
  search-radius: 10          # Smaller = less scan overhead
  stuck-recovery:
    teleport-threshold: 120  # Give Jarvis more time before teleporting
  debug: false               # Keep false unless actively debugging
```

To investigate why Jarvis isn't finding ores, enable debug mode:

```yaml
mining:
  debug: true
```

This logs the full state machine transitions to console. Filter with:

```bash
tail -f logs/latest.log | grep -i "[Jarvis]"
```
