# Instructions for Claude sessions on this repository

Read this first, every session. Then read `README.md`, `docs/RULES.md` and `docs/SYSTEMS.md` before changing anything. They exist because earlier sessions lost track of how things work.

## Who you're working for

- **Rafa** is the host of the league and the owner of this repo. He is **not a developer**.
  - Explain in plain English.
  - When something is a task for him, give clear step-by-step instructions: which app, which button, what he should see.
- **Before spending money or credits on any paid service** (ElevenLabs narration, image or video generation, anything that bills), stop and ask. Say which service and why, the alternatives, how many items and the rough cost, then wait for his yes.

## Publishing: the most important rule

- The live app is **GitHub Pages from `master`**: https://freitolas.github.io/poker-championship/
- **Nothing is live until it is merged into `master` and pushed.** A session branch is invisible to players.
- When Rafa has approved an app change, **in the same session**:
  1. merge it into `master` (`git merge --no-ff`, with a message starting `Merge:`);
  2. push;
  3. add a line to `CHANGELOG.md`;
  4. ask him to refresh the live link and check.
- Never leave approved app changes sitting on a branch. In late 2026, 20 changes sat unpublished for five weeks because of this.
- It is **not on Netlify.** The `curupiras-head` Netlify site is the pub's website.

## Rules of the code

- `index.html` is the whole app: plain HTML/CSS/JS, no build step, no framework. Keep it that way unless Rafa decides otherwise.
- **Never rescore a past season.** New scoring rules start from a named year (see `BIG_NIGHT_FROM_YEAR`). After any points change, check that 2026 still comes out as Rafa 99, Elton 67, James 60, Graham 52, Andre 42, Malzo 42.
- The sheet's PlayerResults column order is relied on everywhere (`r[0]`–`r[17]`). Only ever **add** columns at the end.
- Season = the calendar year of the game's date. Don't hard-code a year.
- Before committing, syntax-check the inline scripts. For example, extract the `<script>` blocks to a file and run `node --check` on it.
- Keep `docs/RULES.md` in step with the code. A rule change means changing both.

## Things outside the repo (details in `docs/SYSTEMS.md`)

- **Google Sheet** "Championship Database": the database. The Google Sheets tools can read and write it.
- **Make.com**: "Narrative Bot" (5530378) and "Live Notes" (8747205). If you change a scenario, also update its backup in `automations/make/`. If you change the narrator's prompt, update `automations/narrator-prompt.md` too.
- **Telegram:** the bot must stay an admin of the group, and its webhook must keep `message_reaction` in `allowed_updates`, or Rafa's 👎 veto stops working.

## Privacy: this repository is public

Never commit API keys, tokens, webhook URLs, email addresses, phone numbers or Telegram user/chat IDs. Use placeholders and say where the real value is kept.

## Branches

- `master`: the live app.
- `claude/poker-saas-platform-T6sJp`: the April 2026 PokerHost (paid version) prototype. Archive only; never merge into `master`.
- `pokerhost-saas`: where PokerHost work continues. Start from `saas/STATUS.md` on that branch.
