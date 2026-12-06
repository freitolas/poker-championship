# Changelog

What changed in the live app and the project, newest first. "Live" means merged into `master`, which is what GitHub Pages publishes.

Add one line per change when it goes live.

## 2026

### 6 December
- **Project organisation:** added `README.md`, `CLAUDE.md`, `docs/RULES.md` and `docs/SYSTEMS.md`, plus backups of the Make automations and the narrator prompt in `automations/`. Moved the ceremony files to `ceremony/2026/`. Deleted the old `claude/great-sagan-q7ewts` branch (already merged). Opened the `pokerhost-saas` branch for the paid-version project.
- **Live:** 2027 rules. On regular nights with more than 6 players, the top 3 get +1 point per 2 players above 6 (max +4). The leaderboard follows the season year, with a Season picker and a "Big-night pts" column. The narrator is told when a night earned the bonus.
- **Live (published late: done 23 Nov – 5 Dec, merged 6 Dec):**
  - the Stories tab with each night's narration;
  - the narrator gets the results and league table;
  - league tie-break: most wins, then most 2nds;
  - the Curupira's Commentators card on the Titles tab (50% attendance, rounded down);
  - a wider, resizable timer column and a bigger Live Feed;
  - fix: a regular game could be called a Major in the narrator's league table;
  - the May Major renamed to The Beer Garden Open.
- Telegram Live Notes: Rafa's 👎 reaction now removes a message from the narration (Make change, not app).

### 4–5 December
- The Grand Finale. 2026 champion: Rafa (99 points). The ceremony script, cue cards and night narration are in `ceremony/2026/`.

### 30 October
- Short-stack rebuy during the break (under 500 chips, once per player).

### 22 October
- God Mode revive undoes the kill and says so in the Live Feed.
- The tournament format is frozen at the start, so saving can't change it.

### September
- Shark % needs 50% attendance (was diluted instead of excluded).
- Warning before saving the same game to the sheet twice.
- Bounty settlement tally; Killer Bonus back to 2 points (4 on Majors).

### 31 August – 2 September
- Bounty Championship engine: heads, split knockouts, Bounty Boss tracker, God Mode bounty fixes.
- Fix: The Equinox All-In never registered as a Major.

### June
- System notifications for round ends; fixes to the corner buttons and the background timer alarm.

### May
- Fixes: Major rebuy cost drift; rebuy window kept open through the break.
- Killer rule: the 2nd-place finisher is also excluded from the Killer Bonus.
- Host excluded from Permanent Fixture; backup downloaded automatically at the end of a game.
- Export hardening: missing tabs are created automatically, and duplicate saves are warned about.

### April
- Recovery: import a backup, guard against changes after the end, clearer export errors.
- Design pass: new logo, winner overlay, timer pulse, Live Feed animation, Split Pot.

### January – March
- The 2026 version of the app, edited directly on GitHub ("Update index.html" commits).
