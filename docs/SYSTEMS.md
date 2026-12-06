# Systems map: everything outside this repository

The app is one file, but the championship runs on several services around it. This page says what each one is, where it lives and how the pieces connect.

No passwords, keys, tokens, webhook URLs or personal contact details go in this file, because the repository is public. Where one exists, this page says **where** it is kept.

## The big picture

```
 GAME NIGHT                                   AFTER THE GAME
 ──────────                                   ──────────────
 Poker app (GitHub Pages)  ── "Save to Sheets" ──►  Google Sheet "Championship Database"
   timer, rebuys, KOs, pot                           PlayerResults   (every result)
                                                     NarrativeEvents (the night's story facts)
 Players' phones                                          │
   Telegram group "Curupira's Commentators"               │ Saturday 01:00
        │ every message / Rafa's 👎                       ▼
        ▼                                            Make: Narrative Bot
 Make: Live Notes ──────────────►  LiveNotes tab ──►   Gemini writes the story
                                                       ElevenLabs reads it aloud
                                                         │
                                       Narratives tab ◄──┤──► Telegram: audio to Rafa
                                       (app's Stories tab)
```

## 1. The app and where it's published

| What | Where |
|---|---|
| Code | This repository, `index.html` |
| Live site | https://freitolas.github.io/poker-championship/ (GitHub Pages, from `master`) |
| Who can save games | Anyone who signs in with a Google account that can edit the sheet (in practice, Rafa) |
| Google sign-in | A Google Cloud OAuth client (the `CLIENT_ID` in `index.html`) belonging to Rafa's Google account |

**Stored only on the device running the app** (the browser's local storage, not in the repo or the sheet):
- the game in progress (auto-saved, so a refresh doesn't lose the night);
- the timer column width and the round-end notification setting;
- the **Smart Home webhooks** (IFTTT links for lights and sounds on knockouts, round ends, breaks and the winner). Use the app's **Backup 💾** button to download them as `poker_settings.json`. Keep that file private and never commit it.

## 2. The Google Sheet: "Championship Database"

ID: `1fZWOlbf95Xqg4AnsEm9ga8x1ENrZ_K_0EEF3sEZGz2Y` (also in `index.html`). It lives in Rafa's Google Drive under *1. Projects / Poker Championship*.

### PlayerResults: one row per result, written by the app

| Col | Header | Meaning |
|---|---|---|
| A | Date | Game date (YYYY-MM-DD). **The season is the year of this date** |
| B | Time | Time the game was saved |
| C | TournamentID | `date_time`, the same for every row of one game |
| D | PlayerName | |
| E | FinishPosition | 1 = winner. **0 = a rebuy row**: one per bust-and-rebuy, recording who knocked them out |
| F | FieldSize | Number of players that night |
| G | AmountPaid | Total £ paid in (buy-in, rebuys, add-on) |
| H | Earnings | Prize won (bounty cash is in column P, not here) |
| I | Rebuys | |
| J | Addons | |
| K | ROI | % return |
| L | EliminatedBy | Who knocked them out: a name, `N/A` or `Split Pot` |
| M | Notes | Tournament name (e.g. "Regular Game", "The Grand Finale") |
| N | IS MAJOR | TRUE/FALSE, fixed when the game starts |
| O–R | *(no header)* | Bounty nights only: bounty paid in, bounty earned, knockout count, Bounty Boss (1/0) |

### Other tabs

| Tab | Written by | Read by | What it holds |
|---|---|---|---|
| NarrativeEvents | App, on save | Narrative Bot | The night as events: START, ELIM, REBUY, ADDON, FIRE, BREAK, WIN, RESULT, STANDINGS, SEASON. Columns: tournId, tournamentName, isMajor, eventType, text, time, isoTimestamp, elapsedMins |
| Narratives | Narrative Bot | App (Stories tab), Narrative Bot | One story per game: tournId, tournamentName, date, narrativeText. **Row 2 is not a story**: it's the players' background, starting "Gemini." The Stories tab hides it, but the bot reads it as context |
| LiveNotes | Live Notes automation | Narrative Bot | Telegram table talk: A gameNight, B time, C from, D note, E approved (TRUE/FALSE), F receivedAt, G messageId, H fromId, I spare (used for debugging). **Row 2 ("ALWAYS") must stay**: the bot needs it |
| 2025 | By hand | Nobody | The 2025 season, in an older format |

## 3. Make.com automations

Two scenarios, in Rafa's Make account (EU1 region, team 837107). Backups of both are in `automations/make/`. **The narrator's prompt is backed up in `automations/narrator-prompt.md`.** Change that file first, then paste the same text into Make.

### Narrative Bot (scenario 5530378)

- **When:** every **Saturday at 01:00** (UK). It picks up any new WIN rows in NarrativeEvents since its last run.
  - Games are normally saved on Friday night before 1am. A game saved **after** 01:00 on Saturday gets its story a week later, unless the scenario is run by hand in Make ("Run once").
- **What it does:**
  1. Reads the night's events.
  2. Reads the last five stories, for continuity, and the table talk.
  3. Gemini writes the story.
  4. ElevenLabs turns it into audio.
  5. It saves the text to the Narratives tab and sends the audio to Rafa's private chat with the Telegram bot.
- **Which table talk it uses:** LiveNotes rows whose game night matches the game and are still approved (TRUE), plus the ALWAYS row.

### Live Notes (scenario 8747205)

- **When:** instantly, whenever Telegram sends it something. It uses a **custom Make webhook** (hook 4241612); the URL is kept in Make only.
- **Route 1, new message:** a text message in the group (or one starting `/note`) becomes a LiveNotes row, marked approved.
  - **Game night = the message's UK time minus 12 hours**, so notes from noon on game day until 11:59 the next morning belong to that night.
- **Route 2, Rafa's 👎:** if **Rafa** (and only Rafa) reacts 👎 to a message, that note's row is set to FALSE and the narrator ignores it. Removing the 👎 sets it back to TRUE. Other people's reactions do nothing.

### Connections used (they live in Make; re-select them if a scenario is ever re-imported)

Google (the sheet), Telegram bot, Gemini (connection "Second Brain"), ElevenLabs (connection "poker 2").

## 4. Telegram

- **The bot:** connected to Make. It posts the narration audio to Rafa and receives the group's messages.
- **The group:** "Curupira's Commentators", the members-only table-talk group (see `docs/RULES.md` §7).
- **Two settings that must stay as they are, or reactions silently stop working:**
  1. The bot is an **admin** of the group. Telegram only tells bots about reactions if they're admins.
  2. The bot's webhook points to the Live Notes custom webhook with `allowed_updates` = `message`, `edited_message`, `message_reaction`. Telegram's default leaves reactions out.
     - Make's ready-made "Telegram: Watch updates" trigger drops reactions entirely, so don't switch Live Notes back to it.
     - To re-set the webhook: in Make, run a one-off scenario with the Telegram module "Make an API call", method `setWebhook`, with that URL and that list.

## 5. The narrator's voice and brain

| Part | Setting |
|---|---|
| Writer | Google Gemini, model "gemini-flash-latest", via Make |
| Voice | ElevenLabs voice "Marshal – Friendly, Funny Professor" (voice ID `nzeAacJi50IvxcyDnMXa`), model `eleven_v3` |
| Cost | Each narration uses ElevenLabs credits. Recordings made by hand for special nights cost about 1,800–2,800 credits each, so **ask Rafa before any extra recording** |

## 6. Calendar and invitations

- **Google Calendar "Curupira's Poker Championship"** is **public**. It holds every Major (19:00–23:55 at Curupira's Head).
  - Calendar ID: `ed308bae4aba88bc23145e5fa050298344e677146908fc32d2ffe0f24a51265a@group.calendar.google.com`
  - People can subscribe from Google Calendar or Outlook using the calendar's public address (Google Calendar → Settings → this calendar → "Public address in iCal format").
- **tap2cal** "add to calendar" pages for each 2027 Major, shared on WhatsApp. **They're deleted 90 days after each event.** The tap2cal API key is stored as a secret in the Claude cloud environment, not here.

## 7. Communication channels

| Channel | Use |
|---|---|
| WhatsApp group (2027) | Main group: everyone who played at least twice in 2026. Announcements, polls (members are expected to answer polls) |
| WhatsApp group (2026) | Old group, wound down |
| Telegram "Curupira's Commentators" | Live table talk for the narrator (members only) |

## 8. Other places

- **Ceremony cue cards** (2026): also published as a private Claude artifact, so they can be swiped on a phone. The source is `ceremony/2026/ceremony-cards.html`.
- **Netlify:** not used by this project. (Netlify's `curupiras-head` site is the pub's website.)

## 9. Known quirks and lessons learned

- **Elon Musk profit ignores bounty winnings** (the app uses prizes minus money paid in). In 2026 Rafa showed +£315; with bounties it would be +£345. Accepted as is.
- **Make's API doesn't show what a module output.** To debug a scenario, temporarily write the value into the spare cell `LiveNotes!I1`, read it, then clear it.
- **PlayerResults columns O–R have no headers.** The app writes them on bounty nights only.
- **"Saved twice" protection:** the app warns before saving the same game to the sheet twice, because duplicate rows would double-count points.
- **The tournament format is frozen when the game starts**, so changing the dropdown afterwards can't turn a regular game into a Major on save.
