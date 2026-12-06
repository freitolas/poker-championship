# Curupira's Head Poker Championship

The app that runs the home poker league at **Curupira's Head**, Rafa's home pub in Hersham Village, Surrey. It runs the tournament on the night (timer, blinds, rebuys, knockouts, prize pot, bounty nights), saves each game to a Google Sheet, and shows the season league table, titles, stats and the AI-narrated story of every night.

**Live app:** https://freitolas.github.io/poker-championship/

## How it is published (read this before changing anything)

The app is published with **GitHub Pages from the `master` branch**. Whatever is on `master` is what everyone sees at the link above, usually about a minute after a push.

- It is **not** on Netlify. The `curupiras-head` Netlify site is the pub's own website (beer mats etc.), a different project.
- A change is **not live** until it is merged into `master`. Work done on any other branch (for example a Claude session branch) is invisible to players until then.

### How a change goes live

1. Make and test the change on a working branch.
2. Rafa approves it.
3. Merge the branch into `master` and push. GitHub Pages republishes automatically.
4. Add one line to [`CHANGELOG.md`](CHANGELOG.md).
5. Rafa opens the live link on his phone and refreshes to check.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The whole app: one page, plain HTML/CSS/JavaScript, no build step |
| `logo.png`, `character.png`, `background.svg`, `alarm.mp3` | Images and the round-end alarm used by the app |
| `docs/RULES.md` | **The rulebook**: points, Majors, Killer Bonus, bounty nights, tie-break, titles, by season |
| `docs/SYSTEMS.md` | **The map of everything outside this repo**: the Google Sheet, the Make automations, Telegram, the narrator voice, the calendar |
| `automations/` | Backups of the Make.com automations and the narrator's prompt |
| `ceremony/2026/` | The 2026 closing ceremony: script, swipeable cue cards, narrations and audio |
| `CHANGELOG.md` | What changed in the live app, and when |
| `CLAUDE.md` | Standing instructions for Claude sessions working on this repo |

## Other branches

| Branch | What it is |
|---|---|
| `master` | The live app. Protected by habit: only merge approved work |
| `claude/poker-saas-platform-T6sJp` | April 2026 prototype of **PokerHost**, a paid, multi-club version of the app. Kept as an archive; do not merge into `master` |
| `pokerhost-saas` | Where the PokerHost project restarts: starts from the prototype and adds `saas/STATUS.md`, an assessment of what exists and the open questions |

## Important: this repository is public

The repository is public (on a free GitHub account, GitHub Pages only works for public repositories), so **anyone can read everything here**: the code, the ceremony scripts and the narrations. So:

- Never commit passwords, API keys, bot tokens, webhook URLs, email addresses or phone numbers.
- The Google Sheet ID and the Google sign-in client ID in `index.html` are safe to be public: nobody can read or change the sheet without being signed in with an account that has access to it.
