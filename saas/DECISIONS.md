# PokerHost: decisions

The business and product decisions for PokerHost, agreed with Rafa one at a time. They answer the open questions in `saas/STATUS.md` §7. Nothing gets built until the direction below is agreed.

Each entry says what was decided, why, and when. If a decision changes later, don't delete it: mark it "Replaced" and add the new one underneath.

| # | Question | Status |
|---|---|---|
| 1 | Who is the customer? | **Decided** (6 Dec 2026) |
| 2 | What is being sold? | **Decided** (6 Dec 2026) |
| 3 | House rules: built in or configurable? | **Decided** (7 Dec 2026) |
| 4 | Players on their own phones? | **Decided** (7 Dec 2026) |
| 5 | Price, and how AI narration is charged | **Decided** (7 Dec 2026), numbers to confirm before launch |
| 6 | Name and brand | Brief agreed; favourite: "Poker League Chronicles" (not final) |
| 7 | Legal (real-money pots, GDPR, VAT) | **Decided** (7 Dec 2026) |
| 8 | Who handles customer support? | **Decided** (7 Dec 2026) |
| 9 | Does Curupira's Head move onto PokerHost? | **Decided: no, it stays on its own app** (7 Dec 2026, replaces earlier answer) |
| 10 | Restart from the prototype or rebuild from today's app? | **Decided** (7 Dec 2026) |
| 11 | Hosting, database, payments, AI services | **Decided** for the test (7 Dec 2026); payments later |
| 12 | Who maintains it? | **Decided** (7 Dec 2026) |

---

## Decisions

### 1. The customer: people who run a regular league

*Decided 6 December 2026.*

PokerHost is for **organisers of a regular poker league**: a group of roughly 8 to 20 people who play every month or so, at home or in a pub, and care about the season table. Rafa is the model customer.

- **Not the first target:** one-off home games (free timers exist, and they won't pay monthly) and charity nights (once a year).
- **Later, maybe:** pubs and clubs. It's a real market, but it comes with legal limits on stakes and prizes and higher support expectations.
- **What follows:** leagues, seasons and player profiles are the core of the product. The prototype has none of them yet.

### 2. What's sold: the league and the storytelling, not the timer

*Decided 6 December 2026.*

- **The timer is free.** It's the way in. It can't be sold on its own because good free ones exist.
- **What's paid for** is the league: the season table, titles, stats and the AI-narrated story of each night.
- **The narration is voiced, not just written.** Rafa: "text is not good enough". The voiced story is part of the paid product from the first version, not a later extra.
- **Each new league gets its first voiced story free**, as a taster. After that, stories need the paid plan.
- **Still to settle (under #5):** each voiced story costs real money to make, so the price has to cover it. We also need to decide whether "first one free" counts per league or per account, so people can't create new leagues to keep getting free stories.
- **Later, as extras:** the Telegram table-talk feature and the closing ceremony.


### 3. House rules: a standard set plus simple switches

*Decided 7 December 2026.*

- Every league starts from a **sensible standard set of rules**. There is **no full rule-builder**, which would be expensive to build, confusing to set up and harder to keep free of scoring bugs.
- **Amounts the organiser can change:** buy-in, rebuy and add-on, house fee, prize split.
- **On/off switches:** Killer Bonus, Majors double points, bigger-nights bonus, bounty nights, Rounds of Fire, short-stack rebuy.
- **Points per place** are editable, starting from the Curupira's Head table.
- **"Curupira's Head rules"** is offered as a ready-made preset (the rules in `docs/RULES.md` on `master`). It doubles as a selling point.

### 4. Players' phones: a view-only live link

*Decided 7 December 2026.*

- Each night gets a **shareable link** that players open on their own phones. It shows the clock, the blinds, who's still in and the league table.
- Players can **look but not change anything**, and they **don't need an account**. The host's screen stays the only one that controls the game.
- **Why:** it's free advertising, because every player at every table sees the app and some of them run games of their own. It's also much cheaper to build than player accounts.
- **Later:** player accounts, for things like a personal stats page.

### 5. Price: Free and a League plan, yearly first

*Decided 7 December 2026. The numbers are starting points, to be confirmed before launch.*

| | Free | League plan |
|---|---|---|
| Price | £0 | about £5 a month or **£39 a year** (the main offer) |
| Timer and live player link | Yes | Yes |
| League table for the current season | Yes | Yes |
| Voiced story | First one only (per league; see #2) | One per game night |
| Past seasons, titles, stats | No | Yes |

- **Why lower than the prototype's £9 a month:** the person paying is a friend running a league, not a business. £39 a year shared across about 12 players is about £3 each.
- **Cost per league (rough estimate):** a voiced story of about 2 minutes costs roughly 20p to 50p. About 15 nights a year comes to roughly £3 to £8, so the plan covers it.
- **Before launch:** check the real voice-service prices, and ask a few league organisers what they'd pay.
- **Later, maybe:** extra re-tellings of a night as a paid add-on.

### 6. Name: says "league + story"; working favourite "Poker League Chronicles"

*Brief agreed 7 December 2026. The name is not final.*

- **The brief:** a name that says "league + story". Not the generic "PokerHost", and not "Curupira", which is hard for UK customers to spell, say or search for.
- **The story behind it:** Curupira's Head is the founding league in the marketing ("built for a real pub league").
- **Rafa's favourite:** **Poker League Chronicles**.
- **Before it's final:** check the web addresses (.com, .co.uk, .app) are free and that no one else trades under the name. Nothing gets bought without Rafa's yes.
- **Until then:** "PokerHost" stays as the working name in the code.

### 11 (part). Database, sign-in and file storage: Neon, in Frankfurt

*Decided 7 December 2026.*

- **Neon** replaces the prototype's Supabase. It covers:
  - the database (Postgres);
  - sign-in (Managed Better Auth);
  - file storage for the story audio (Object Storage);
  - live updates (Realtime, still in testing at Neon).
- **Why:** cheaper than Supabase once past the free plan (charged by use, not a flat fee). The free plan doesn't need waking by hand after a week idle. And it costs little to switch, because PokerHost is getting a fresh build anyway.
- **Region: Frankfurt (`aws-eu-central-1`).** It keeps customer data in the EU, and it's the only European Neon location that has every service, file storage included. London has no file storage yet. **A project's region can't be changed later**, so it must be created in Frankfurt.
- **Players' phone link:** it refreshes every few seconds, so it doesn't depend on Neon's live updates while those are still in testing.
- **Cost during the test:** £0 (free plan). Check the prices again before launch.
- **The prototype's Supabase code** (`lib/supabase/*`, `supabase/`) is not carried forward.
- **Clean up Supabase afterwards** (Rafa's request), once the Neon project works. Three separate steps, each checked with Rafa first:
  1. Remove the Supabase code and settings from this branch.
  2. Remove the Supabase site and its saved key from the Default cloud environment.
  3. Delete or pause the Supabase project itself, **but only after confirming nothing else uses it.** Deleting it can't be undone.

### 9. ~~Curupira's Head: test it, then move onto it~~ (Replaced, see below)

*Decided 7 December 2026, replaced later the same day.*

- Curupira's Head is **test league number one**. Once a test night works, the league **moves onto PokerHost and keeps going**. No long period of running both apps side by side.
- **Until it moves:** the current app on `master` stays live and untouched. It's the safety net for the first real nights.
- **Before it moves:**
  - import the 2025 and 2026 seasons from the Google Sheet, with past seasons never rescored (2026 must still come out Rafa 99, Elton 67, James 60, Graham 52, Andre 42, Malzo 42);
  - check which of today's features the move would lose. Curupira's Commentators (Telegram) and the bounty-night rules are used in 2027.

### 9 (new). Curupira's Head stays on its own app

*Decided 7 December 2026. Replaces the answer above.*

- **Curupira's Head stays on today's app** (`master`, GitHub Pages) and does **not** move onto PokerHost.
- **Why (Rafa):** it's more flexible. Rules can change and new ideas can be tried on the home league without any risk of breaking a product that paying customers rely on.
- **How the two relate:** the home app is the **testing ground**. Ideas are tried there first, and the ones that work are later brought into PokerHost, for example as a new switch or as an update to the "Curupira's Head rules" preset.
- **What follows:**
  - there's no need to import the 2025 and 2026 history into PokerHost;
  - nothing on `master` changes because of PokerHost;
  - PokerHost needs testers from outside the league (see Testers). Rafa can still run pretend nights on it himself.

### 10. A fresh build

*Decided 7 December 2026.*

- PokerHost is **built fresh**. The April prototype is a reference: pieces like the timer screen and the blind structures are reused only where they hold up.
- **The rules come from `docs/RULES.md` on `master`**, not the April code, and are checked against the real 2026 results.

### 11. Services for the test

*Decided 7 December 2026.*

| Job | Service | Cost during the test |
|---|---|---|
| Hosting | Netlify (Rafa's existing account) | £0 |
| Database, sign-in, files | Neon, Frankfurt (see above) | £0 |
| Story voice | ElevenLabs (already used for the narrator) | a few pounds, probably within the existing plan |
| Story text | Gemini (already used through Make) | pennies |
| Payments | none yet; testers use it free | £0 |
| Web address | none yet; a free `.netlify.app` address | £0 |

- **Minimum legal for the test:** testers are told it's a test; a short privacy notice; a line saying the app records money but never handles it.

### Testers

- **Rafa** runs pretend nights himself first.

- **Brazil:** Rafa may know a league organiser in Brazil. That means building in, from the start:
  - a currency setting (R$ as well as £);
  - stories in the league's own language;
  - care with Brazil's data protection law (LGPD).
- **Language:** the Brazil group is happy with the app's buttons and menus **in English**. Only the stories need to be in their language, so translating the app can wait.

### 8. Customer support: Rafa, with a bot doing the first sort

*Decided 7 December 2026.*

- **Rafa answers customers.** A bot does the first sort:
  - answers common questions from a help page;
  - collects bug reports with the details needed (league, night, what happened, screenshot);
  - passes anything else to Rafa.
- **Needed for this:** a short help page (questions and answers) written alongside the build. The bot comes after the test, once we know which questions people actually ask.

### Paid extras, phase 2: smart home and phone alerts

*Agreed 7 December 2026.*

- Today's app already has:
  - **Smart Home**: IFTTT links that set off lights and sounds on knockouts, round ends, breaks and the winner;
  - **Notify**: a phone or computer notification when a round ends.
- These become **paid extras in phase 2**, after the test version. They are not in the first build.
- **Build note:** the links should be set off by the server, not the browser. That avoids the prototype's "blocked by the browser" problem with Philips Hue and keeps each league's links private.

### 7. Legal and the business

*Decided 7 December 2026. This is a checklist to confirm, not legal advice.*

- **Business:** Rafa sells as a **sole trader**, registered with HMRC for Self Assessment.
- **Payments: Paddle.** It sells on Rafa's behalf, so it handles VAT and sales tax in every country (UK, EU, Brazil). It's cheaper than Lemon Squeezy for this customer base, because:
  - both charge about 5% plus 50 US cents (roughly 40p) a sale;
  - Lemon Squeezy is reported to add about 1.5% on non-US cards, which would be nearly all our customers;
  - Lemon Squeezy's future under Stripe is unclear.
  Check Paddle's own pricing page when setting it up.
- **Before the test:**
  - a short privacy notice;
  - testers told it's a test;
  - organisers can read a story before sharing it, and use nicknames.
- **Before charging anyone:**
  - terms of service, including that organisers are responsible for following local gambling laws;
  - a full privacy policy (UK GDPR and Brazil's LGPD), with no tracking tools, so no cookie banner;
  - the ICO data protection fee (about £50 a year);
  - a UK trademark search for the final name.
- **Gambling rules:** check with someone who knows UK gaming law before advertising a "house fee" feature or selling to pubs.

### 12. Maintenance: Claude sessions do the work, Rafa approves

*Decided 7 December 2026.*

- Claude sessions make the changes. Nothing goes live without Rafa's OK, as with today's app. The safety nets:
  - **automatic scoring tests** on every change, checked against real results;
  - **Netlify preview links**, so every change is tried before it goes live;
  - **error and uptime alerts** by email;
  - **backups:** Neon's restore-to-a-point, plus a weekly copy kept elsewhere;
  - **monthly spending caps** on ElevenLabs and Gemini;
  - a **monthly check-up** session for security updates and AI model changes. It reports to Rafa and changes nothing without his yes;
  - a plain-English **"what to do if it's broken"** page, including a one-click return to the last working version.
- **Rafa's time:** about 1 to 2 hours a month, plus support.
- **Later:** a freelance developer on call for emergencies, once there are paying customers.

---

**All 12 questions in `saas/STATUS.md` §7 are now answered.** Next: the build plan, `saas/PLAN.md`, which Rafa approves before any code is written.
