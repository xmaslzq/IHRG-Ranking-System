# IHRG AY25/26 Draw Evaluation

This branch accompanies Section 4.7, *Round-by-Round Draw Evaluation*, of the IHRG Ranking System final-year project report. It covers the AY25/26 preliminary draws for Othello, Darts, Chinese Chess and I-Chess.

## Find the results by game

Use the game and round to locate the corresponding scorecards, standings and draw exports. The report references below identify the comparison that uses each set of records.

| Game | Draws evaluated | Report reference | What to check |
| --- | --- | --- | --- |
| Othello | Rounds 2–6 | §4.7.1, Tables 4.10–4.12 | Recorded and generated pairings, forecast balance, and same-score counts under Replay Points and Published Round Points. |
| Darts | Rounds 2–6 | §4.7.2, Tables 4.13–4.17 | Wins, byes and walkovers, draw alignment under both scoring rules, final replay standings and tie-break differences. |
| Chinese Chess (C-Chess) | Rounds 2–6 | §4.7.3.1, Tables 4.18–4.19 | Draw alignment, forecast balance and the reconciliation of cumulative Board Points. |
| I-Chess | Rounds 3, 4 and 6 | §4.7.3.2, Tables 4.20–4.23 | Verified Game Points, draw alignment and the Round 6 trade-off between same-score pairings and the largest points gap. Rounds 2 and 5 are recorded-only in Table 4.21. |

Table 4.25 summarises the comparisons across all four games.

## How to read the comparisons

- **Recorded draw.** The organisers’ pairings and bye for that round, shown in "Round x pair"
- **Generated draw.** The alternative pairings and bye proposed by the engine using the state available before the round, shown in "Round x pair gen"
- **Replay Points.** Cumulative match points recalculated from recorded results and awards under the replay rules, shown in "Round x result gen"
- **Published Round Points.** Cumulative match points in the organisers’ published standings, shown in "Round x result"

The replay starts with the recorded Round 1 draw. For each later comparison, use the standings and opponent history through the preceding round to evaluate both draws. Use a common points baseline for the two draws, then count how many fixtures pair halls with equal points and sum the absolute points gaps. Count byes separately. Recorded match results and awards advance the replay to the next round.

For Darts, the published rule awards two points for a played win and one for a bye or credited walkover. The replay comparison also reports the equal-credit rule, which awards one point for each. The two baselines can place the same halls in different score groups.

## Worked example

Appendix B of the report follows Hall 2 through Othello Round 2. Its recorded opponent was Crescent Hall and its generated opponent was Hall 13. All three halls entered the round on zero Replay Points. Both draws gave Hall 14 the bye and paired all 11 fixtures within their score groups.

For each fixture, the expected score is the win probability plus half the draw probability. The forecast balance cost sums the absolute deviations from 0.50. In Table 4.10, the total cost was 0.6615 for the recorded draw and 0.2637 for the generated draw. Dividing each cost by 11 and multiplying by 100 gives mean deviations of **6.01** and **2.40 percentage points**, respectively.
