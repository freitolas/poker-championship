# The rulebook

The rules of the Curupira's Head Poker Championship, as the app applies them. If this file and the app disagree, the app is what actually happened on the night. Fix whichever one is wrong, and say so in `CHANGELOG.md`.

**Golden rule for changes:** a new rule starts from a named season and never rescores a past one. For example, the "bigger nights" bonus only applies from 2027, and the 2026 table stays Rafa 99, Elton 67, James 60.

---

## 1. The season

- A season is a **calendar year**: every game saved with a date in that year.
- It ends with **The Grand Finale** in December, followed by the closing ceremony.
- In January the app's leaderboard keeps showing last season until the first game of the new season is saved. After that, the Season dropdown switches between years.

## 2. Money on the night

| | Regular night | Major | Bounty Major |
|---|---|---|---|
| Buy-in, each rebuy | £5 | £10 | £15 (£10 to the prize pot, £5 is your "head") |
| Add-on (during the break) | £5 | £10 | £10 (no head) |

- **House fee:** 10% of the prize pot (on bounty nights, of the main pot only), rounded to the nearest £5.
- **Prizes:** 2nd gets 20% of what's left (rounded to £5); 1st gets the rest.
- **Rebuys** are allowed from the start until the break ends. The break is also the add-on window.
- **Short-stack rebuy:** during the break, after the third Round of Fire, a player still in but holding under 500 chips (a quarter of a starting stack) may rebuy without busting. It's one per player per game; God Mode can grant another. On bounty nights the extra £5 goes onto their existing head.

## 3. The structure of a night

- 20-minute rounds. Blinds start at 5/10 and double roughly every round.
- After Round 4 come the **Rounds of Fire** (three of them, played one after another), then a **30-minute break** with add-ons.
- **Final table** alert when 9 players are left: collapse the tables and reseat.
- **God Mode** (host only) can fix mistakes: revive a player (which also undoes the kill), adjust bounties, grant an extra short-stack rebuy, re-fire the final table alert.

## 4. League points

| | Regular night | Major |
|---|---|---|
| Turning up | 1 | 2 |
| 1st | +10 | +20 |
| 2nd | +7 | +14 |
| 3rd | +4 | +8 |
| Killer Bonus | +2 | +4 |

### Killer Bonus

- Goes to the player with the **most knockouts** among those who **finished 3rd or worse**, so the winner and runner-up can't take it.
- It must be a **clear winner**: if two eligible players tie on knockouts, nobody gets it that night.
- Knockouts marked "N/A" or "Split Pot" don't count.

### Bigger nights, bigger points (from 2027)

On a **regular** night with more than 6 players, 1st, 2nd and 3rd **each** get extra points:

| Players | Extra points each |
|---|---|
| 6–7 | none |
| 8–9 | +1 |
| 10–11 | +2 |
| 12–13 | +3 |
| 14 or more | +4 (the maximum) |

Majors don't get it, because they're already double. So the best regular-night win is 15 points (1 + 10 + 4) and a Major win is 22 (2 + 20), or more with the Killer Bonus. It doesn't apply to 2026 or earlier.

### Tie-break for the season title

If two players finish level on points: **most wins**, then **most 2nd places**. (Agreed before the 2026 Grand Finale.)

## 5. Majors

Majors are **double points**, with a £10 buy-in. A tournament is a Major if it is one of the named Majors in the app's tournament list.

| 2027 Major | Date |
|---|---|
| The Dry Jan Finishers Cup | Fri 29 January |
| The Beer Garden Open (was "The Equinox All-In" in 2026) | Fri 14 May |
| Back to School Bounty Championship | Fri 10 September (after Surrey state schools go back) |
| The Grand Finale & Awards Ceremony | Fri 3 December |

All are at 19:00 at Curupira's Head and are in the public Google Calendar (see `docs/SYSTEMS.md`).

### Bounty night (Back to School Bounty Championship)

- Switched on by the word **"Bounty"** in the tournament name, never by the Major switch alone.
- Every buy-in or rebuy carries a £5 **head**. Knock someone out and you collect their head on the spot. If several players share a knockout, the head is split between them.
- **Bounty Boss** (the night's title, worth no league points): most knockouts, then most bounty cash, then best finishing place. Everyone is eligible, including the winner.

## 6. Season titles (Titles tab and the closing ceremony)

| Title | Goes to |
|---|---|
| 👑 The Champion | Most wins |
| 🥈 The Runner-up | Most 2nd places |
| 💰 Elon Musk | Most profit (prizes minus everything paid in). **Bounty winnings aren't included.** |
| 🏠 Permanent Fixture | Most games played, **the host excluded** |
| 💀 The Killer | Most knockouts |
| 🦅 Early Bird | Most times first out |
| 🔥 The Phoenix | Most rebuys |
| 🫧 Bubble Boy | Most 3rd places (just missing the money) |

The league champion, the overall winner on points, is crowned with the medals at the ceremony.

### Stats on the Detailed Stats tab

- **Shark %** = wins ÷ games played. You need to have played at least **half the season's nights, rounded up**, otherwise it shows "—".
- **Cash %** = (wins + 2nds) ÷ games played.

## 7. Curupira's Commentators (from 2027)

- Players who played at least **half of a season's nights, rounded down** (2026: 7 of 15), get a seat in the private Telegram group for the **next** season.
- Their live table talk during a game is fed to the narrator, who uses the best bits in the story of the night.
- Rafa can veto any message by reacting 👎 to it (see `docs/SYSTEMS.md`).
- **2027 founding members:** Rafa, Elton, James, Andre, Luciano, Lachy, Malzo, Roberto, Craig and Nick.

## 8. Season history

| Season | Champion | Runner-up | Third |
|---|---|---|---|
| 2025 | Elton | Rafa | — |
| 2026 | Rafa (99 pts, 4 wins) | Elton (67) | James (60) |

2025 results are in the `2025` tab of the sheet, in an older format.
