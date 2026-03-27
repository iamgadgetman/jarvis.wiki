# Configuration

All configuration lives in `plugins/Jarvis/config.yml`. The file is auto-generated on first run with defaults. Stop the server before editing, then restart for changes to take effect.

---

## AI Settings

```yaml
ai:
  # Which provider to use.
  # "auto" tries providers in provider-priority order until one succeeds.
  provider: auto

  # Order to try providers when provider is "auto"
  provider-priority: [claude, openai, grok, gemini, ollama]

  openai:
    api-key: ""
    model: gpt-4o-mini       # or gpt-4o, gpt-4-turbo, etc.
    timeout-seconds: 30

  claude:
    api-key: ""
    model: claude-sonnet-4-20250514
    timeout-seconds: 30

  grok:
    api-key: ""
    model: grok-4
    timeout-seconds: 30

  gemini:
    api-key: ""
    model: gemini-1.5-flash
    timeout-seconds: 30

  ollama:
    endpoint: "http://localhost:11434"
    model: mistral             # any model you have pulled locally
    keep-alive: "5m"
    timeout-seconds: 60        # local models can be slow; increase if needed
```

See [AI Providers](AI-Providers) for API key setup per provider.

---

## NPC Settings

```yaml
npc:
  name: "Jarvis"               # Display name above the NPC
  skin: "Dinnerbone"           # Skin copied from this player's username
  follow-distance: 3.0         # Blocks behind player Jarvis walks
  teleport-distance: 20.0      # If further than this, Jarvis teleports to catch up
```

---

## Mining Settings

```yaml
mining:
  search-radius: 16            # Block radius to scan for ores
  move-speed: 0.25             # NPC movement speed (default Citizens speed)
  reach-distance: 4.5          # How close Jarvis must be to mine a block
  max-depth-below-start: 10    # How far below start Y Jarvis will venture
  hard-bedrock-limit: 10       # Won't mine below Y=10

  climb-height-threshold: 2    # Height difference before using dirt pillar
  max-pillar-height: 8         # Max pillar blocks placed to climb
  use-dirt-pillars: true       # Enable dirt pillar climbing

  enable-vein-mining: true     # Mine connected ore blocks in a vein
  max-vein-size: 64            # Max blocks in a single vein

  enable-branch-mining: false  # Experimental branch-mining pattern
  place-torches: false         # Auto-place torches while mining
  torch-spacing: 8             # Blocks between auto-placed torches

  avoid-lava: true             # Skip ore blocks adjacent to lava
  avoid-water: true            # Skip ore blocks adjacent to water

  stuck-recovery:
    teleport-threshold: 60     # Ticks without progress before teleporting back (60 = 3s)

  auto-return-threshold: 90    # % inventory full before returning to player

  debug: false                 # Log detailed mining state to console
```

---

## Natural Language Settings

```yaml
natural-language:
  enabled: true
  prefix: "jarvis"             # Keyword that triggers Jarvis in chat
  require-prefix: false        # If true, only messages starting with "jarvis" are processed
  cooldown-ms: 2000            # Milliseconds between player NL requests
```

---

## Butler Events

```yaml
butler:
  auto-greet: true             # AI-generated welcome message on player join
  death-commentary: true       # Jarvis comments on player deaths
  tps-warn-threshold: 18.0     # Warn admins in-game if TPS drops below this
```

---

## Confirmation Settings

```yaml
confirmation:
  timeout-seconds: 30          # Seconds before a pending /jarvis confirm expires
```

---

## Discord Integration

```yaml
discord:
  webhook-url: ""              # Paste your Discord webhook URL here for discord_broadcast
```

---

## Building Settings

```yaml
build:
  blocks-per-tick: 50          # How many blocks are placed per server tick
  enable-undo: true            # Allow /jarvis undo after a build
  undo-timeout: 300            # Seconds until undo history expires
  max-ai-blocks: 5000          # Max blocks an AI-generated build can place
```

---

## Quest Settings

```yaml
quests:
  enabled: true
  max-active-per-player: 3     # Concurrent quests per player
  reward-multiplier: 1.0       # Scale all quest rewards (e.g. 2.0 = double rewards)
  scale-to-level: true         # Scale quest difficulty to player XP level
```

---

## Performance Settings

```yaml
performance:
  max-concurrent-builds: 5     # Max simultaneous AI builds running at once
  max-concurrent-ai-calls: 10  # Max simultaneous AI API requests
  cache-ai-responses: true     # Cache identical prompts to reduce API calls
  cache-duration: 3600         # Seconds to keep cached responses
```

---

## Feature Flags

```yaml
features:
  npc-system: true             # Enable the NPC companion
  building-system: true        # Enable AI building and schematic pasting
  quest-system: true           # Enable the quest system
  schematic-system: true       # Enable WorldEdit schematic commands
  multi-npc: false             # (Experimental) Allow multiple Jarvis NPCs
  voice-commands: false        # (Experimental) Voice command support
```

---

## databases.yml

This file controls the SQLite connection pool and is rarely edited:

```yaml
database:
  type: sqlite
  file: database.db
  pool:
    maximum-pool-size: 10
    minimum-idle: 2
    connection-timeout: 30000
    idle-timeout: 600000
    max-lifetime: 1800000
```
