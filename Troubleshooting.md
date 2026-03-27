# Troubleshooting

---

## Plugin Won't Load

### "Citizens not found. Disabling plugin."
Citizens is a hard dependency. The plugin will not load without it.

**Fix:**
1. Download Citizens from [SpigotMC](https://www.spigotmc.org/resources/citizens.13811/) or [ci.citizensnpcs.co](https://ci.citizensnpcs.co/job/citizens2/)
2. Place `Citizens.jar` in `plugins/`
3. Restart

### "Could not load 'plugins/jarvis-X.X.X.jar'"
Java version mismatch or corrupt JAR.

**Fix:**
- Confirm you're running Java 17+: `java -version`
- Re-download the JAR from the releases page
- Confirm Paper/Purpur 1.21+ is being used (Spigot may have compatibility issues)

---

## Jarvis Won't Respond to AI Commands

### Jarvis ignores chat messages
Check `natural-language.enabled: true` in config. Also check `require-prefix` — if it's `true`, messages must start with "jarvis".

### "AI not configured" or no response
1. Open `plugins/Jarvis/config.yml`
2. Verify your API key is filled in under the correct provider section
3. Confirm `ai.provider` is set to `auto` or the provider you configured

### AI responds slowly or times out
- Increase `timeout-seconds` for that provider
- For Ollama: increase to 120+ seconds for large local models
- Check if your server can reach the API endpoint (firewalls, outbound HTTPS)

### Test your API key manually
OpenAI:
```bash
curl https://api.openai.com/v1/models -H "Authorization: Bearer sk-..."
```
Claude:
```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: sk-ant-..." \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-haiku-4-5-20251001","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}'
```
A 200 response means the key is valid.

---

## NPC Issues

### Right-click menu doesn't open
This was fixed in v0.0.9 (switched to `NPCRightClickEvent`). Update to v0.0.9+.

### Jarvis won't summon
- Check Citizens is working: `/npc list`
- Check you have `jarvis.use` permission
- Check for errors in console when running `/jarvis summon`

### Jarvis teleports randomly or disappears
This is expected behavior — Jarvis teleports to catch up when he gets too far from you, or teleports back when stuck. Adjust:
```yaml
npc:
  teleport-distance: 20.0       # Increase to let him wander further before teleporting
mining:
  stuck-recovery:
    teleport-threshold: 120     # Give more time before stuck-recovery triggers
```

---

## Mining Issues

### Jarvis doesn't find any ores
1. Enable debug mode: `mining.debug: true`, restart, and check console logs
2. Make sure there are ores within `search-radius` blocks
3. Check `hard-bedrock-limit` — Jarvis won't mine below this Y level

### Jarvis gets stuck while mining
Stuck recovery should auto-teleport him back within `stuck-recovery.teleport-threshold` ticks (default 60 = 3 seconds). If it's not working:
- Lower the threshold: `teleport-threshold: 30`
- Enable debug logging to see what state he's in

### Jarvis picks up cobblestone / dirt
Fixed in v0.0.9. Update to the latest version. The inventory filter now only keeps actual ore drops.

### Mining is too slow / Jarvis moves sluggishly
Try increasing move speed (Citizens pathfinding speed):
```yaml
mining:
  move-speed: 0.35
```
Note: Very high speeds can cause pathfinding issues.

---

## Building Issues

### "WorldEdit not found"
Install WorldEdit 7.3+ and restart. WorldEdit is required for the building and schematic system.

### Schematic not found after adding .schem file
Run `/jarvis schematics scan` to reload the schematic index without restarting, then try again with a partial name.

### Build is cancelled — protected region
WorldGuard is blocking building in that area. Move to an unprotected region, or temporarily remove the WorldGuard restriction.

### AI-generated build looks wrong or incomplete
- Use more specific descriptions: "a 5x7 stone brick house with a wooden plank roof and glass windows" rather than "a house"
- Very large or complex builds may exceed `max-ai-blocks` — adjust in config
- Try a different AI model (e.g. switch from flash/mini to a more capable model)

---

## Quest Issues

### Quests aren't tracking progress
- Verify `quests.enabled: true` in config
- Verify the database file is writable: check file permissions on `plugins/Jarvis/`
- Check console for database errors on startup

### Quest objectives reset after restart
This should not happen — progress is persisted in SQLite. If it does:
- Check disk space: `df -h`
- Check that no other process is locking `database.db`

---

## Database Issues

### "Database initialization error" in console
1. Check file permissions on `plugins/Jarvis/` — the server process must be able to write there
2. Check disk space: `df -h`
3. If the database is corrupted, stop the server, delete `database.db`, and restart — the DB will be recreated (quest data will be lost)

---

## General Debugging

### `/jarvis debug`
Run this command in-game to get a system status summary:
- Active AI provider
- API key status (present / missing)
- Active NPC count
- Active task count
- Subsystem status (building, quests, schematics, etc.)

### Console log filtering
```bash
tail -f logs/latest.log | grep "\[Jarvis\]"
```

### Enable verbose mining logs
```yaml
mining:
  debug: true
```
Restart the server, reproduce the issue, then check the log.
