# Building System

Jarvis can build structures two ways: AI-generated builds from a text description, or pasting pre-made WorldEdit schematics by name.

---

## AI-Generated Builds

Ask Jarvis to build something in plain text:

```
/jarvis build a small stone cottage with a wooden roof
/jarvis build a 5x5 cobblestone tower
/jarvis build a garden with flowers and a fountain
```

Or via natural language in chat:

```
jarvis, build me a house
jarvis, can you make a small farm
```

### How It Works

1. Your description is sent to the AI backend
2. The AI returns a JSON block layout (coordinates and block types)
3. Jarvis places blocks progressively at `build.blocks-per-tick` per server tick (default 50)
4. A confirmation prompt is shown before placing begins

### Limits

```yaml
build:
  blocks-per-tick: 50        # Raise for faster builds, lower to reduce lag
  max-ai-blocks: 5000        # AI builds cannot exceed this many blocks
```

> **Tip:** Keep descriptions simple and specific. "A 7x7 stone house with a flat roof and two windows" works better than vague requests like "a big cool base".

---

## Schematic Pasting

Jarvis supports pasting WorldEdit `.schem` files using fuzzy name matching — you don't need to remember the exact filename.

### Setup

1. Place `.schem` files in `plugins/Jarvis/schematics/`
2. Restart the server (or run `/jarvis schematics scan` to reload without restarting)

### Usage

```
/jarvis paste my_house
/jarvis paste the castle schematic
```

Or in chat:

```
jarvis, paste the castle
jarvis, paste the market
```

Jarvis matches your description against available schematic names using fuzzy matching — typos and partial names are handled gracefully.

### Getting Schematics

You can source schematics from:
- [Minecraft Schematics](https://www.minecraftschematics.net/)
- [Planet Minecraft](https://www.planetminecraft.com/resources/data-packs/) (filter by schematic)
- Built yourself with WorldEdit (`//copy` then `//schem save <name>`)

### Paste Preview

Before confirming a schematic paste, Jarvis shows a preview using glass blocks so you can see the footprint. Confirm with `/jarvis confirm` or cancel with `/jarvis cancel`.

---

## Build Undo

After an AI build or schematic paste, you can undo it:

```
/jarvis undo
```

Undo history expires after `build.undo-timeout` seconds (default 300 = 5 minutes).

```yaml
build:
  enable-undo: true
  undo-timeout: 300
```

> **Note:** Undo only works for the most recent build. It cannot chain multiple undos.

---

## WorldGuard Integration

If WorldGuard is installed, Jarvis respects region protections. Attempting to build in a protected region will result in an error message and no blocks will be placed.

---

## Troubleshooting Builds

| Problem | Fix |
|---|---|
| "WorldEdit not found" | Install WorldEdit 7.3+ and restart |
| Schematic not found | Run `/jarvis schematics scan` after adding files; try a shorter name |
| Build cancelled — protected region | WorldGuard is blocking the area; build in an unprotected zone |
| AI build looks wrong | Try a more specific description; reduce `max-ai-blocks` for simpler structures |
| Build is very slow | Increase `blocks-per-tick` (may cause brief lag spikes on large builds) |
