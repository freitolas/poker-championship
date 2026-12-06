# Automations (backups)

The automations themselves run in **Make.com**, not in this repository. These files are backups, so they're versioned and can be rebuilt if something is deleted or broken. How they fit together is in `docs/SYSTEMS.md` §3.

| File | What it is |
|---|---|
| `narrator-prompt.md` | The narrator's instructions to Gemini: cast, running jokes, banned phrases, format. **Edit this first**, then paste the same text into Make |
| `make/narrative-bot.blueprint.json` | Full blueprint of the "Curupiras Poker Narrative Bot" scenario |
| `make/live-notes.blueprint.json` | Full blueprint of the "Curupiras Poker Live Notes (Telegram → Sheet)" scenario |

**Personal IDs are replaced by placeholders** (`<RAFA_TELEGRAM_USER_ID>`, `<GROUP_CHAT_ID>`, `<email removed>`) because this repository is public. The real values are in the live scenarios in Make.

**To restore a scenario:**
1. In Make, create a new scenario and choose **Import blueprint**.
2. Pick the file.
3. Re-select each connection.
4. Put the real IDs back in place of the placeholders.
5. For Live Notes, pick the webhook and re-point the Telegram bot to it (see `docs/SYSTEMS.md` §4).

**Keep them current:** whenever a scenario is changed, re-export it here. A Claude session can do this with the Make tools.
