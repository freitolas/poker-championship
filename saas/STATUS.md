# PokerHost: where it stands (December 2026)

This branch, `pokerhost-saas`, is where the idea of turning the Curupira's Head poker app into a **paid product** restarts. It starts from the April 2026 prototype (branch `claude/poker-saas-platform-T6sJp`, which is kept untouched as an archive) and adds this assessment.

**Status: paused prototype, not usable as a product yet.** It compiles and has a believable skeleton, but:
- results are never saved;
- paying doesn't unlock Pro;
- the home page is the default placeholder;
- its rules are April's, well behind today's app.

The live home-league app on `master` is not affected by anything on this branch.

> How this was checked: every file in `saas/` was read. The project was installed, type-checked and built in a throwaway copy. Items marked *(ran)* were executed; *(read)* were confirmed by reading the code; *(inferred)* are expected but not run. Nothing has been tested against real Supabase, Stripe or AI accounts, because none are set up.

---

## 1. What it is

"PokerHost" is a hosted web app for anyone who runs a home poker night:
1. A host signs up with email or Google and keeps a list of player names.
2. They pick one of 6 ready-made blind structures, or build their own on the paid plan.
3. They run the night on one screen: timer, blinds, eliminations with who knocked whom out, rebuys, add-ons, Rounds of Fire, God Mode and undo.
4. Afterwards there's a results page, an all-time leaderboard and an AI-written "Chronicle" of the night.

- **Plans:** Free, and Pro at £9 a month or £79 a year, paid through Stripe. Smart-home triggers (Philips Hue / Home Assistant) are optional.
- **Not there:** each host account stands alone. There are no clubs, leagues, seasons or player logins, and no way to import existing Google Sheets history.

## 2. Technology

| Part | Choice |
|---|---|
| Web app | Next.js 16 (React 19, TypeScript, Tailwind) |
| Database and sign-in | Supabase (Postgres + Auth), with row-level security |
| Payments | Stripe |
| AI narration | Anthropic Claude API, called directly. The model name is hard-coded |
| Hosting | Vercel assumed, nothing configured. Currency fixed to GBP |

Settings it needs to run (names only; the values would be secrets kept in the hosting service, never in the repo): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRO_MONTHLY_PRICE_ID`, `STRIPE_PRO_ANNUAL_PRICE_ID`, `NEXT_PUBLIC_STRIPE_PRO_MONTHLY_PRICE_ID`, `NEXT_PUBLIC_STRIPE_PRO_ANNUAL_PRICE_ID`, `ANTHROPIC_API_KEY`, `NEXT_PUBLIC_APP_URL`.

Plus manual setup: run the database migration and seed, switch on Google sign-in in Supabase, and register the Stripe webhook.

## 3. What exists

| Area | Status | Main files |
|---|---|---|
| Sign-in (email, Google) | Built | `app/(auth)/*`, `proxy.ts`, `lib/supabase/*` |
| Clubs / leagues / seasons / player accounts | **Missing** | — |
| Player list | Built (names only) | `app/(app)/players/*` |
| Blind structures (6 ready-made + builder) | Built (reordering is ▲▼ buttons, not drag) | `supabase/seed.sql`, `components/templates/TemplateBuilderForm.tsx` |
| Live tournament screen | Built, one device only | `components/tournament/*`, `store/tournament.ts`, `lib/tournament-engine.ts` |
| Saving results (places, prizes, knockouts, event log) | **Missing** | — |
| Points and leaderboard | Partial, rules wrong | `app/(app)/stats/page.tsx` |
| Results page | Partial (prize split hard-coded at 72% / 18% of the gross pot) | `app/(app)/tournaments/[id]/results` |
| AI narration | Built, but gets almost no data and nothing is stored | `app/api/narration`, `lib/narration.ts` |
| Billing and plan limits | Partial, broken | `app/api/checkout`, `app/api/stripe/webhook`, `app/api/billing/portal`, `lib/subscription.ts` |
| Smart home | Partial | `lib/smart-home.ts`, `app/(app)/settings/smart-home` |
| Landing and pricing pages | Built, but the landing page can't be reached | `app/(marketing)/*` |
| Admin, round-end sound, TV / player view, setup guide | Missing | — |

### Data model, in short

- `profiles`: one per user (plan, Stripe IDs, free-narration flag).
- Each user owns:
  - `players` (names);
  - `templates` + `template_rounds` (the blind structures; `is_system` marks the 6 shared ones);
  - `tournaments` (the whole live game stored as one JSON blob, with `tournament_players` and `tournament_events` hanging off it);
  - `smart_home_configs`.
- Players are free-text names, so renaming someone breaks their history.

## 4. Does it run?

- *(ran)* Dependencies install; the TypeScript check finds 0 errors.
- *(ran)* The build fails unless the Stripe setting is present. With dummy values it builds all 22 pages.

Blocking problems:
1. *(ran)* The home page `/` shows "To get started, edit the page.tsx file". A leftover `app/page.tsx` hides the real landing page.
2. *(read)* During play only the game blob is saved. Places, prizes and the knockout log are never written, so:
   - results pages are empty;
   - the leaderboard gives everyone 1 point;
   - the AI narrator only ever sees "the game started".
3. *(ran)* **Undo grows out of control.** Each action copies the whole undo history into itself, so the saved game doubles in size each time: 4 actions = 39 KB, 12 = 10 MB, about 18 = crash. It only resets when the round changes, so a busy Rounds of Fire would freeze the browser.
4. *(read)* **Paying doesn't make you Pro.** The Stripe webhook updates the database without the permissions it needs, so the update silently does nothing.
5. *(read)* The "use this template" link from the Templates page is ignored.
6. *(inferred)* The "manage billing" button probably fails (the form is re-posted to Stripe after a redirect).
7. *(inferred)* Philips Hue calls use `http://` from an `https://` page, which browsers block.

## 5. How far behind today's app it is

| Rule / feature | Today's app (`master`) | PokerHost |
|---|---|---|
| Bounty nights / Bounty Boss | Full | None |
| Killer Bonus | One clear winner only, finishing 3rd or worse; God Mode / Split Pot kills excluded | 2nd place can win it, ties go to whoever's first; the leaderboard gives +2 to anyone with a kill |
| Majors double points | Yes | Yes (but knockouts are never saved) |
| 2027 "bigger nights" bonus | Yes | None |
| Tie-break (most wins, then 2nds) | Yes | Points only |
| Short-stack rebuy in the break | Yes | None (rebuys blocked in the break) |
| God Mode revive | Also undoes the kill and the bounty | Only clears the elimination |
| Rounds of Fire | Yes | Yes, roughly the same |
| Narration | NarrativeEvents → Make → Gemini → ElevenLabs voice; Stories tab | Direct AI call, text not stored, no Stories |
| Curupira's Commentators (Telegram table talk) | Yes | None |
| Seasons | Calendar seasons with a picker | All-time totals only |
| Also missing | Split Pot, 9-player final-table alert, season titles, Shark % / Cash %, today's prize maths (2nd = 20% of the pot after the fee, 1st the rest), the ceremony | — |

The rules today are written up in `docs/RULES.md` on `master`. Any restart should take its rules from there, not from this April code.

## 6. Risks found

- **Anyone could give themselves Pro for free** *(read)*: the database rule lets a user edit every field of their own profile, including their plan and the free-narration flag. That means unlimited AI use at the owner's cost.
- **The shared blind structures can be wrecked** *(read)*: any signed-in user can edit or delete the 6 built-in templates.
- **Other security gaps** *(read)*: Home Assistant tokens are stored in the database and used from the browser; checkout accepts any Stripe price sent by the browser.
- **Out-of-date packages** *(ran)*: `npm audit` reports 8 known vulnerabilities (1 critical in Next.js, 5 high). The packages are about 8 months old.
- **No secrets committed** *(read)*: `.env` files are excluded. Good.
- **Real league names** (Lachy, Roberto) appear in the landing page's sample text.
- **No safety net:** no tests, no setup guide (the README is the Next.js default), no licence.

## 7. Open questions: the conversation to have first

These are business decisions the code can't answer, and they decide what gets built.

### The product
1. **Who is the customer?** Hosts of home games like Rafa, pubs and clubs running leagues, or charity nights? If it's leagues, then leagues, seasons and player logins are core, and they're all missing.
2. **What is being sold?** The timer alone (plenty of free ones exist), or the **league + storytelling** (seasons, titles, the AI narrator with a real voice, the ceremony)? The second is what makes Curupira's Head special.
3. **House rules:** built in (Rounds of Fire, Killer Bonus, Majors, bigger nights), or configurable per club?
4. **Players on their phones:** should players see the clock and table live on their own phones, or is one host screen enough?

### The business
5. **Price:** is £9/month or £79/year deliberate? Is AI narration with a voice a paid extra, included, or charged per night (each voiced story costs real money)?
6. **Name and brand:** "PokerHost" (is `pokerhost.app` owned?) or something carrying the Curupira's Head identity?
7. **Legal:** real-money pots, GDPR (data export and deletion, privacy policy, terms), and VAT on subscriptions.
8. **Support:** who answers customers' questions?
9. **Rafa's own league:** would Curupira's Head move onto PokerHost (migrating the Sheets history), or stay on the current app?

### The technology
10. **Restart from this code, or rebuild from today's app?** Either way, today's rules must be brought across.
11. **Hosting** (Vercel or other), **database** (Supabase, or keep Google Sheets, which is cheap but fragile across many customers), **payments** (Stripe, or a service such as Paddle or Lemon Squeezy that handles VAT for you), **AI** (call it directly, or keep Make + Gemini + ElevenLabs).
12. **Who maintains it** once it has paying customers?

## 8. Suggested next steps (once the questions above have answers)

1. Decide the customer and what's being sold (questions 1–2). Everything else follows from that.
2. Choose: restart from this prototype or rebuild.
3. If restarting from this code, fix the blockers first:
   - the security rules (plan and template editing);
   - saving results;
   - the undo explosion;
   - the Stripe webhook;
   - the placeholder home page;
   - package updates.
4. Bring across today's rules from `docs/RULES.md`, with each club able to turn house rules on or off.
5. Set up test accounts (Supabase, Stripe test mode) and run a real game end to end before anything is sold.
