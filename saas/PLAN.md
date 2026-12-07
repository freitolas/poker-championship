# PokerHost: the build plan

**Status: draft for Rafa's approval.** No code gets written until he approves it.

This plan builds what `saas/DECISIONS.md` agreed, in four stages. Each stage ends with something Rafa can try on his phone, and doesn't start until he's happy with the one before.

"PokerHost" is the working name until the real one is chosen (favourite: *Poker League Chronicles*).

---

## Before Stage 1: three decisions and some set-up

### Decision A: move PokerHost to its own private repository (recommended)

**The problem:** this repository is **public**. It has to be, because GitHub Pages only publishes public repositories on a free account. So anyone can read everything on this branch: the code, the prices, the plan. For a product people pay for, that means anyone could copy it.

**The recommendation:** create a new **private** GitHub repository just for PokerHost. Private repositories are free on GitHub. Netlify can publish from a private one, also free.
- The home league app stays exactly where it is.
- This branch (`pokerhost-saas`) stays as the record of how the decisions were made. New work happens in the new repository.
- **Cost:** £0. I can create the repository myself once Rafa says yes. It then needs connecting to the Claude sessions, which is one click for Rafa.

### Decision B: browser tasks on HP-Claude

**Rafa's wish:** use the HP-Claude computer for tasks done in Chrome, such as setting up the Neon project or the Netlify site.

**The blocker:** right now, cloud sessions can't use HP-Claude. Its Remote Control folder ("Claude Sessions RC") is listed, but the computer doesn't offer it to cloud sessions. The usual fixes, on HP-Claude itself:
1. Update the Claude desktop app to the latest version.
2. In the Claude app, go to **Settings → Claude Code → Remote Control** and check that cloud sessions are allowed to use that folder.
3. If the folder is inside a hidden folder (a name starting with a dot), choose a normal folder instead, such as `Documents\Claude Sessions RC`.

None of these is guaranteed to be the cause. Until it works, Rafa does the browser steps himself, with step-by-step instructions at each stage.

### Decision C: approve this plan

That includes the stage order, what's in and out, and the costs below.

### Set-up checklist (all free)

| # | Task | Who | Notes |
|---|---|---|---|
| 1 | Create the private repository | Claude, after Rafa's yes | |
| 2 | Connect it to Claude sessions | Rafa | One click when asked |
| 3 | Create the Neon project in **Frankfurt** | Rafa, or Claude through the Neon connector or HP-Claude | Free plan. **The region can't be changed later.** |
| 4 | Create the Netlify site, linked to the new repository | Rafa (step-by-step instructions provided) | Free plan. Gives a free `….netlify.app` address |
| 5 | Put the Neon connection details into Netlify's settings | Rafa | Pasted into Netlify only, **never into the code or the chat** |

---

## Stage 1: run a night

**Goal:** Rafa sets up a pretend league on his phone, runs a full tournament night on it, and the results are saved correctly.

**Built:**
- Sign-in with email or Google.
- Create a league and add players. Players are proper records, not just names, so renaming someone keeps their history.
- Blind structures: the 6 ready-made ones, plus the Curupira's Head structure.
- The night screen:
  - timer, blinds and round-end sound;
  - rebuys, add-ons and the short-stack rebuy;
  - Rounds of Fire and the break;
  - knockouts (who knocked out whom), with a final-table alert at 9 players;
  - God Mode, and an undo that works. The prototype's undo grew out of control.
- Prize pot and prizes, calculated today's way: house fee first, 2nd gets 20% of the rest, 1st gets what's left.
- At the end of the night, everything is saved: places, prizes, knockouts and the full log of events.

**Safety net from day one:** automatic tests for the money and the knockouts. Every change also gets a Netlify preview link that Rafa tries before it goes live.

**Reused from the prototype** (where it holds up): the timer and blind display, the blind structures, the screen layout ideas.
**Not reused:** the Supabase wiring, the payment code, the undo, the scoring.

**Rafa tries:** a full pretend night with about 8 made-up players: rebuys, a knockout, a God Mode revive, an undo, through to a winner. Then he checks the results page.

---

## Stage 2: the league

**Goal:** the league table works with the organiser's own rules, and players can follow the night on their phones.

**Built:**
- **The rules engine**, built from `docs/RULES.md` on `master`:
  - **amounts:** buy-in, rebuy, add-on, house fee, prize split;
  - **switches:** Killer Bonus, Majors double points, bigger-nights bonus, bounty nights, Rounds of Fire, short-stack rebuy;
  - **points per place:** editable;
  - the **"Curupira's Head rules"** preset.
- **The proof it scores correctly:** the 2026 Curupira's Head results, entered into the tests, must come out **Rafa 99, Elton 67, James 60, Graham 52, Andre 42, Malzo 42**. The tie-break (most wins, then most 2nds) is tested too.
- **Seasons:** one per calendar year, with a season picker.
- **The league table**, with each player's wins, 2nds, knockouts and points.
- **The live link for players' phones.** It needs no account and can't change anything. It shows the clock, the blinds, who's still in and the league table, refreshing every few seconds.
- **Currency setting:** £ or R$.

**Rafa tries:**
- three or four pretend nights, checking the table;
- switching a rule off and on;
- opening the live link on a second phone during a pretend night.

---

## Stage 3: the story of the night

**Goal:** after each night, a voiced story of what happened, which the organiser can read and listen to before sharing.

**Built:**
- After the night is saved, the story is written by **Gemini** from the full event log: knockouts, rebuys, the comeback, the bubble. It's then voiced by **ElevenLabs**, and the audio is stored in Neon's file storage.
- The **organiser reads it first** and can regenerate it, change nicknames, or simply not share it.
- **Stories in the league's language:** English or Portuguese.
- **First story free:** one per league. After that, stories need the League plan. Until Stage 4 the plan is simply switched on by hand for testers.
- **Spending caps** set on ElevenLabs and Gemini, so a bug can't run up a bill.

**Costs (Rafa's yes needed before this stage starts):**

| Service | Why | Alternatives | Rough cost during the test |
|---|---|---|---|
| **ElevenLabs** (existing account) | Same voice quality as today's narrator | Other voice services, which sound worse | About 20p to 50p a story, so about **£5 to £10** for around 20 test stories, probably within the existing plan |
| **Gemini** (Google AI Studio key) | Already writes today's stories through Make | The Claude API | **Pennies.** The free key lets Google use what's sent to improve its AI, so the paid key (pennies) is better once real testers' names are in the stories |

**Rafa tries:** the story of one of his pretend nights, in English and in Portuguese.

---

## Stage 4: ready for testers

**Goal:** safe to hand to the Brazil group and 2 or 3 other organisers.

**Built:**
- **First-use set-up:** create a league, invite players, choose a rules preset, all on a phone.
- **A short privacy notice**, a **"this is a test" banner**, and a line saying the app records money but never handles it.
- **A help page** of questions and answers, which the support bot will later answer from.
- **Error and uptime alerts** emailed to Rafa (free plans).
- **Weekly backup** of the database, kept outside Neon.
- **A "what to do if it's broken" page** for Rafa, including how to go back to the last working version.
- **The monthly check-up:** a scheduled session that reports security updates and AI-model changes to Rafa, and changes nothing without his yes.

**Then:** the testers use it for a month or two. We collect what they say, fix what matters, and decide what's needed before charging.

---

## Not in the test version (later)

| Feature | When |
|---|---|
| Payments (Paddle), the full legal set (terms, privacy policy, ICO fee, trademark search), sole-trader registration | Before charging anyone |
| Smart Home (IFTTT lights and sounds), round-end phone alerts | Phase 2 paid extras |
| Season titles page, stats (Shark %, Cash %), the closing ceremony | After the test, by demand |
| Telegram table talk (Curupira's Commentators) | Later; proven in the home league first |
| Support triage bot | After the test, once we know what people ask |
| Player accounts and personal stats pages | Later |
| The final name and web address | Once the name is chosen (domain check pending) |
| The app's menus in Portuguese | Only if testers ask; the Brazil group is fine with English |

---

## How the work runs

- **Small steps.** Each change is tried on a Netlify preview link before it goes live, and goes live only after Rafa's OK.
- **At the end of each stage:** a plain-English summary of what changed, what to try, and anything Rafa needs to do, step by step.
- **The rulebook stays in step.** When the home league tries a new rule and it works, it's brought into PokerHost as a switch or as an update to the preset.
- **Money:** £0 until Stage 3. Nothing paid is started or signed up for without Rafa's yes.
- **Rough pace:** each stage takes several working sessions, depending on how quickly Rafa can try things. These are rough estimates, not promises:
  - Stages 1 and 2 are the biggest;
  - Stages 3 and 4 are smaller.

## Technical notes (for future sessions)

- **Stack:** Next.js + TypeScript + Tailwind, on Netlify. Neon (Postgres) in `aws-eu-central-1`, with Neon's managed Better Auth and Neon Object Storage.
- **Scoring:** one pure, fully tested scoring module, kept separate from the screens. The rules are settings on each league, not hard-coded.
- **Tests:** run against an in-memory Postgres (PGlite) or a Neon test branch, never against live data. The 2026 Curupira's Head results are a test case.
- **Undo:** keep the night as a log of events and rebuild the current state from it. Don't copy the whole history into every step, which is what made the prototype's undo grow out of control.
- **No secrets in the repository.** Connection details and API keys live only in Netlify's settings, Neon, or the cloud environment's saved keys.
- **The AI model name** lives in one setting, so a retired model is a one-line change.
