# Installation & Setup

## Requirements

| Requirement | Version | Notes |
|---|---|---|
| Minecraft Server | Paper / Purpur 1.21+ | Spigot may work but is untested |
| Java | 17+ | Required to run the JAR |
| [Citizens](https://www.spigotmc.org/resources/citizens.13811/) | 2.x (latest) | **Hard dependency** — server won't load without it |
| [WorldEdit](https://dev.bukkit.org/projects/worldedit) | 7.3+ | Soft dependency — required for building & schematics |
| WorldGuard | Latest | Soft dependency — optional, for region protection |
| AI API key | — | At least one: OpenAI, Claude, Grok, or Gemini — OR a local Ollama install |

---

## Installation Steps

### Step 1 — Install Citizens

Download Citizens from [SpigotMC](https://www.spigotmc.org/resources/citizens.13811/) or [ci.citizensnpcs.co](https://ci.citizensnpcs.co/job/citizens2/) and place `Citizens.jar` in your `plugins/` folder.

> **Important:** Jarvis will refuse to load if Citizens is missing. You will see an error in console like `[Jarvis] Citizens not found. Disabling plugin.`

### Step 2 — Install WorldEdit (optional but recommended)

Download WorldEdit from [dev.bukkit.org](https://dev.bukkit.org/projects/worldedit/files) and place it in `plugins/`. This is required if you want to use the building system or paste schematics.

### Step 3 — Install Jarvis

Place `jarvis-X.X.X.jar` in your `plugins/` folder.

### Step 4 — First Start

Start your server. Jarvis will generate its configuration files:

```
plugins/
└── Jarvis/
    ├── config.yml       ← main configuration
    ├── databases.yml    ← database settings (rarely needs editing)
    ├── database.db      ← SQLite database (auto-created)
    └── schematics/      ← place .schem files here for schematic pasting
```

You'll see a message like `[Jarvis] No AI provider configured. Please add an API key.`

### Step 5 — Add Your API Key

Stop the server. Open `plugins/Jarvis/config.yml` and add your API key under the appropriate provider:

```yaml
ai:
  provider: auto   # or: openai | claude | grok | gemini | ollama
  openai:
    api-key: "sk-..."
  claude:
    api-key: "sk-ant-..."
  grok:
    api-key: "..."
  gemini:
    api-key: "..."
```

See [AI Providers](AI-Providers) for provider-specific setup details.

### Step 6 — Restart and Test

Restart the server. Then in-game:

```
/jarvis summon
```

Jarvis should appear next to you. Try talking to him:

```
jarvis, follow me
jarvis, mine some diamonds
jarvis, build me a small house
```

---

## Building from Source

If you want to compile Jarvis yourself:

**Requirements:** Java 17+, Maven 3.9+

```bash
git clone https://github.com/iamgadgetman/jarvis.git
cd jarvis
mvn clean package -DskipTests
```

The compiled JAR will be at `target/jarvis-X.X.X.jar`.

---

## Updating Jarvis

1. Stop your server
2. Replace the old `jarvis-X.X.X.jar` with the new one in `plugins/`
3. Start the server — Jarvis will migrate any config/database changes automatically

Your `config.yml` and `database.db` are preserved between updates.

---

## Permissions Setup

By default:
- `jarvis.use` — granted to all players (`default: true`)
- `jarvis.admin` — granted to ops (`default: op`)
- `jarvis.menu.use` — granted to all players (`default: true`)

To use a permissions plugin like LuckPerms:

```bash
# Grant jarvis.use to a group
lp group default permission set jarvis.use true

# Grant jarvis.admin to a group
lp group admin permission set jarvis.admin true
```

See [Commands & Permissions](Commands-and-Permissions) for the full list.
