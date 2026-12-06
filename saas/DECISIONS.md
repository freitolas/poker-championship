# PokerHost: decisions

The business and product decisions for PokerHost, agreed with Rafa one at a time. They answer the open questions in `saas/STATUS.md` §7. Nothing gets built until the direction below is agreed.

Each entry says what was decided, why, and when. If a decision changes later, don't delete it: mark it "Replaced" and add the new one underneath.

| # | Question | Status |
|---|---|---|
| 1 | Who is the customer? | **Decided** (6 Dec 2026) |
| 2 | What is being sold? | **Decided** (6 Dec 2026) |
| 3 | House rules: built in or configurable? | Open, being discussed |
| 4 | Players on their own phones? | Open, being discussed |
| 5 | Price, and how AI narration is charged | Open (part agreed under #2) |
| 6 | Name and brand | Open |
| 7 | Legal (real-money pots, GDPR, VAT) | Open |
| 8 | Who handles customer support? | Open |
| 9 | Does Curupira's Head move onto PokerHost? | Open |
| 10 | Restart from the prototype or rebuild from today's app? | Open |
| 11 | Hosting, database, payments, AI services | Open |
| 12 | Who maintains it? | Open |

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
