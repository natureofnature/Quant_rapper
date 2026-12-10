# RFC-007: A 30-Session Forecast Horizon for the Stock Gates

* **Status**: Draft, revision 1. Nothing registered, no ticket issued.
* **Date**: 2026-12-10
* **Repository**: `Quant_rapper`
* **Depends on**: the tree model, drawdown label and gate of RFC-005, and the shadow-ticket loop and review rules of RFC-006.
* **Scope**: one change to the stock gates, the forecast horizon, from 20 trading sessions to 30, for eight subjects: SOXX, QQQ, TSM, MU, NVDA, AMD, GOOGL and MSFT. This document records what a local backtest of that change showed and proposes a forward comparison of the two horizons. No backtest here decides anything.

---

## 1. Why this RFC exists

The stock gates score, each day, the chance that a subject's next few weeks fall into its worst 15% of drawdowns, and step exposure down to 50% or 0% when that score is high. "Next few weeks" has been 20 trading sessions since RFC-005, about one calendar month.

Two local explorations in December 2026 changed that gate, one setting at a time:

| Date | Change | Folder (local, not registered) |
| --- | --- | --- |
| 2026-12-02 | Training window: all history replaced by the most recent 1,260 matured decisions (five years) | `run/rolling_five_year_check_2026_12_02`, `run/gate_2000_rolling_2026-12-02` |
| 2026-12-10 | Horizon: 20 sessions against 10, 25, 30, 35 and 40, on the five-year window | `run/horizon_check_2026_12_10` |

In the second, 30 sessions ended with more equity than 20 on six of the eight subjects. This RFC writes that result down with its limits, and proposes the only test that can still settle it: both horizons issued forward, side by side.

**30 sessions is about six calendar weeks.** One calendar month is about 21 sessions, so the current 20 is the one-month horizon; 30 is roughly 1.4 months.

## 2. The gate, and the one thing that changes

Unchanged, as on the local Stock Gate Curves page after 2026-12-02:

| Part | Setting |
| --- | --- |
| Inputs | The 22 that the technology_platforms prior points at, built through the point-in-time panel at a 17:00 New York decision. An input joins a month's model once it has a value on 750 training decisions; missing stays missing |
| Model | RFC-005's depth-2 boosted trees on a binary label, refitted at each month's start, seeds 0 to 6, the seven daily scores averaged |
| Training window | The most recent 1,260 decisions whose outcome matured before the month began; at least 750 to start, at least 20 in the labelled tail |
| Label | Outcome below the 15% quantile of that window's outcomes |
| Gate | Score against the 70% and 85% quantiles of the previous 504 scores (at least 252); exposure 100%, 50%, 0%; steps down at once, back up after three calmer sessions; no floor on the score |
| Trading | Decided at 17:00, traded at the next open, 5 basis points of the amount traded |

Changed: the horizon *H*, from 20 to 30. It sets two things, which must move together:

* **The outcome**: the lowest close of sessions *t*+1 to *t*+*H* over the open of *t*+1, minus one.
* **The purge**: a month's model trains only on decisions *t* ≤ *T* − *H* − 1, where *T* is the month's first session. With *H* = 30 that is *t* ≤ *T* − 31.

Nothing else differs between the two gates. The label is still the worst 15%, so a longer horizon makes it a deeper fall: for December 2026 the cutoff moves from −12.1% to −14.3% on SOXX and from −17.3% to −20.6% on AMD (section 3.4).

## 3. What the local exploration found

Run on 2026-12-10 in `run/horizon_check_2026_12_10`, from the inputs and prices of `run/gate_2000_2026-12-01` (data to the 2026-12-01 close). Local only, not registered.

* **Checked against an earlier, separate run** (`run/horizon_30_vs_20_2026_12_10`, `run/horizon_30_other_subjects_2026_12_10`): the 30-session scores are identical for all eight subjects, every seed and every session, and that run's equity figures are reproduced to the digits it printed when its cash series is used.
* **Accounting in the tables below**: dividend-adjusted prices (Yahoo adjusted close, the open scaled by the same factor), cash at the 13-week Treasury bill rate (`^IRX`, simple accrual over calendar days on a 360-day year), 5 basis points of the amount traded. Both gates and buy and hold start at the same open, the first after both gates have a state, and not before 2000-01-03.
* Cells are **final equity as a multiple of starting capital / worst fall from a running high**.

### 3.1 Whole backtest, to 2026-12-01

| Subject | From | Buy and hold | 20 sessions | 30 sessions | Annualised, 20 / 30 | Average exposure, 20 / 30 | Position changes, 20 / 30 | Sessions with a different position |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SOXX | 2005-09-01 | 27.12× / −66.8% | 28.15× / −31.5% | 44.90× / −37.4% | 17.0% / 19.6% | 67% / 68% | 378 / 328 | 25% |
| QQQ | 2003-05-02 | 28.83× / −53.4% | 21.91× / −19.5% | 23.63× / −30.9% | 14.0% / 14.3% | 67% / 69% | 397 / 354 | 25% |
| TSM | 2001-12-10 | 62.30× / −71.6% | 58.26× / −36.1% | 173.90× / −39.9% | 17.7% / 22.9% | 69% / 70% | 406 / 378 | 24% |
| MU | 2000-01-04 | 20.08× / −98.2% | 13.69× / −97.0% | 105.43× / −93.2% | 10.2% / 18.9% | 68% / 72% | 431 / 393 | 27% |
| NVDA | 2003-03-04 | 1650.90× / −85.1% | 967.45× / −61.3% | 1638.86× / −59.1% | 33.6% / 36.6% | 71% / 70% | 369 / 333 | 21% |
| AMD | 2000-01-04 | 30.66× / −96.6% | 27.02× / −96.7% | 17.53× / −92.4% | 13.0% / 11.2% | 69% / 70% | 498 / 494 | 32% |
| GOOGL | 2008-10-01 | 29.43× / −44.3% | 33.56× / −31.4% | 28.05× / −30.2% | 21.3% / 20.1% | 67% / 68% | 364 / 297 | 27% |
| MSFT | 2000-01-04 | 13.82× / −68.4% | 5.56× / −57.0% | 12.00× / −41.9% | 6.6% / 9.7% | 69% / 69% | 465 / 424 | 23% |

* **Equity**: 30 sessions ends higher than 20 on six of eight. AMD and GOOGL end lower.
* **Worst fall**: shallower on five, deeper on three: SOXX, QQQ and TSM, by 4 to 11 points.
* **Against buy and hold**: the 30-session gate ends above it on three (SOXX, TSM, MU) and within 1% of it on NVDA; the 20-session gate on two (SOXX, GOOGL).
* **The two gates are invested about as much** and differ on about a quarter of sessions. The 30-session gate trades a little less often. The difference is in which days are held, not how many.

### 3.2 Before 2020 and from 2020

| Subject | To 2019-12-31: buy and hold | 20 sessions | 30 sessions | From 2020-01-02: buy and hold | 20 sessions | 30 sessions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SOXX | 4.94× / −66.8% | 3.15× / −29.7% | 3.96× / −37.4% | 5.48× / −45.8% | 8.95× / −31.5% | 11.33× / −34.3% |
| QQQ | 8.80× / −53.4% | 6.39× / −19.0% | 5.62× / −30.9% | 3.28× / −35.1% | 3.43× / −19.5% | 4.20× / −28.6% |
| TSM | 8.50× / −71.6% | 4.36× / −36.1% | 8.25× / −39.9% | 7.33× / −56.5% | 13.38× / −33.2% | 21.08× / −26.5% |
| MU | 1.44× / −98.2% | 1.44× / −97.0% | 4.51× / −93.2% | 13.95× / −57.6% | 9.50× / −55.7% | 23.38× / −43.7% |
| NVDA | 61.57× / −85.1% | 13.75× / −61.3% | 19.35× / −59.1% | 26.81× / −66.3% | 70.36× / −37.6% | 84.71× / −37.6% |
| AMD | 3.03× / −96.6% | 2.54× / −96.7% | 2.72× / −92.4% | 10.11× / −65.4% | 10.62× / −46.7% | 6.44× / −48.3% |
| GOOGL | 6.51× / −37.5% | 6.58× / −29.0% | 4.52× / −30.2% | 4.52× / −44.3% | 5.10× / −31.4% | 6.20× / −26.8% |
| MSFT | 4.32× / −68.4% | 2.42× / −57.0% | 4.82× / −41.9% | 3.20× / −37.1% | 2.30× / −31.6% | 2.49× / −29.1% |

The 30-session gate has more equity than the 20-session one on six of eight before 2020 and on seven of eight after. The lead is not confined to one period.

### 3.3 Inside each sell-off

Worst fall inside the window, in percent: **buy and hold / 20 sessions / 30 sessions**. A window that began before the subject's backtest is left blank.

| Subject | Dot-com bust | Financial crisis | 2011 downgrade | 2015–16 sell-off | Late 2018 | Covid crash | 2022 bear market | 2025 tariff shock |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SOXX | – | −66 / −14 / −26 | −22 / −20 / −21 | −19 / −17 / −17 | −22 / −16 / −19 | −34 / −32 / −34 | −46 / −15 / −20 | −33 / −8 / −11 |
| QQQ | – | −53 / −17 / −28 | −16 / −14 / −8 | −16 / −13 / −12 | −23 / −9 / −21 | −29 / −20 / −29 | −35 / −18 / −15 | −23 / −8 / −6 |
| TSM | – | −48 / −32 / −22 | −16 / −16 / −16 | −15 / −12 / −13 | −21 / −13 / −14 | −23 / −23 / −23 | −56 / −14 / −13 | −30 / −26 / −12 |
| MU | −88 / −87 / −82 | −86 / −67 / −63 | −46 / −40 / −37 | −49 / −22 / −25 | −37 / −1 / −1 | −43 / −43 / −38 | −50 / −32 / −28 | −39 / −4 / −4 |
| NVDA | – | −85 / −36 / −27 | −27 / −27 / −19 | −25 / −8 / −13 | −56 / −32 / −43 | −38 / −38 / −38 | −63 / −20 / −11 | −33 / −13 / −14 |
| AMD | −93 / −92 / −88 | −88 / −81 / −74 | −42 / −46 / −26 | −40 / −29 / −24 | −47 / −43 / −47 | −34 / −30 / −34 | −63 / −31 / −38 | −32 / −23 / −12 |
| GOOGL | – | – | −21 / −8 / −5 | −12 / −10 / −10 | −19 / −9 / −16 | −31 / −24 / −27 | −44 / −17 / −11 | −22 / −20 / −15 |
| MSFT | −63 / −49 / −42 | −58 / −33 / −18 | −14 / −9 / −6 | −14 / −5 / −3 | −18 / −11 / −12 | −28 / −28 / −19 | −36 / −18 / −14 | −15 / −10 / −9 |
| 30 shallower / deeper than 20, by 2 points or more | 3 / 0 of 3 | 5 / 2 of 7 | 6 / 0 of 8 | 2 / 2 of 8 | 0 / 5 of 8 | 2 / 4 of 8 | 5 / 2 of 8 | 4 / 1 of 8 |

Windows: 2000-03-01 to 2002-10-31; 2007-10-01 to 2009-03-31; 2011-07-01 to 2011-10-31; 2015-08-01 to 2016-02-29; 2018-10-01 to 2018-12-31; 2020-02-19 to 2020-04-30; 2022-01-03 to 2022-12-30; 2025-02-19 to 2025-04-30.

* **Across all 58 subject-windows** the 30-session gate's worst fall is shallower by two points or more in 27 and deeper in 16.
* **It is worse in the two fastest sell-offs.** In late 2018 it is deeper on five of eight and better on none; in the Covid crash deeper on four and better on two. On QQQ it gave almost no protection in either: −21% against −9% for the 20-session gate in late 2018, and −29% against −20% in the Covid crash.
* **Neither gate handled the Covid crash well.** Both are trained on the five years to January 2020, a calm stretch; TSM and NVDA took the whole fall under both.
* **Against buy and hold**, each gate cut the worst fall by five points or more in about the same number of windows after 2003: 36 of 55 for 20 sessions, 38 of 55 for 30.

### 3.4 The December 2026 model and the state after the 2026-12-01 close

| Subject | Trained on, 20 sessions | Trained on, 30 sessions | Tail cutoff, 20 | Tail cutoff, 30 | Score and state, 20 | Score and state, 30 |
| --- | --- | --- | ---: | ---: | --- | --- |
| SOXX | 2021-10-25 to 2026-10-30 | 2021-10-11 to 2026-10-16 | −12.1% | −14.3% | 0.490, RED | 0.513, RED |
| QQQ | same | same | −7.9% | −9.9% | 0.464, RED | 0.400, RED |
| TSM | same | same | −11.6% | −14.6% | 0.327, RED | 0.400, RED |
| MU | same | same | −16.6% | −19.3% | 0.345, RED | 0.375, RED |
| NVDA | same | same | −15.3% | −17.9% | 0.449, RED | 0.302, RED |
| AMD | same | same | −17.3% | −20.6% | 0.454, RED | 0.418, RED |
| GOOGL | same | same | −10.5% | −12.9% | 0.353, RED | 0.258, YELLOW |
| MSFT | same | same | −8.9% | −10.9% | 0.173, GREEN | 0.173, GREEN |

Each model has 1,260 training rows and all 22 inputs. The longer purge moves the 30-session window ten sessions earlier. The two gates agree today on seven of eight subjects.

### 3.5 Neighbouring horizons

Final equity / worst fall on the dates common to all six horizons, so some start dates are a month later than in 3.1.

| Subject | 10 | 20 | 25 | 30 | 35 | 40 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SOXX | 16.7× / −38.8% | 27.6× / −31.5% | 49.5× / −34.3% | 44.0× / −37.4% | 57.0× / −39.7% | 43.9× / −47.5% |
| QQQ | 10.5× / −22.2% | 21.9× / −19.5% | 20.7× / −25.9% | 23.6× / −30.9% | 17.1× / −28.6% | 16.8× / −28.6% |
| TSM | 13.0× / −59.6% | 58.3× / −36.1% | 146.5× / −35.6% | 173.9× / −39.9% | 55.3× / −39.6% | 86.4× / −36.9% |
| MU | 7.8× / −91.6% | 13.7× / −97.0% | 24.1× / −96.5% | 105.4× / −93.2% | 30.3× / −96.3% | 147.7× / −95.8% |
| NVDA | 681× / −60.9% | 1041× / −61.3% | 2267× / −62.7% | 1753× / −59.1% | 561× / −60.0% | 161× / −63.5% |
| AMD | 20.1× / −91.9% | 27.0× / −96.7% | 7.0× / −96.5% | 17.5× / −92.4% | 14.0× / −94.3% | 25.6× / −92.2% |
| GOOGL | 19.3× / −40.3% | 39.5× / −31.4% | 30.2× / −29.9% | 29.9× / −30.2% | 21.5× / −35.0% | 17.9× / −37.2% |
| MSFT | 7.7× / −60.1% | 5.6× / −57.0% | 7.2× / −49.6% | 12.0× / −41.9% | 7.4× / −44.6% | 9.0× / −49.6% |

| Horizon | Final equity over the 20-session gate's, geometric mean of eight | Ends above buy and hold | Yearly return less the 20-session gate's, equal weight of the eight from 2008-11 (t) |
| ---: | ---: | ---: | ---: |
| 10 | 0.58 | 0 of 8 | −4.2 points (−3.0) |
| 20 | 1.00 | 2 of 8 | |
| 25 | 1.19 | 4 of 8 | +0.4 points (0.4) |
| 30 | 1.70 | 4 of 8 | +0.8 points (0.5) |
| 35 | 0.95 | 2 of 8 | −1.1 points (−0.7) |
| 40 | 1.10 | 3 of 8 | −1.2 points (−0.7) |

The t-values come from a block bootstrap of the daily return difference, in blocks of 60 sessions.

* **10 sessions is worse than 20 by more than chance.**
* **25 and 30 lean better than 20**, by about one to two points a year averaged over the subjects' own histories and by under one point on the equal-weight basket since 2008. Neither is distinguishable from zero. Subject by subject, the only positive t-values of about 2 are TSM's (at 25 and 30) and MU's (at 30 and 40), and among forty comparisons that many are expected by chance.
* **There is no plateau.** 35 is slightly below 20, and single subjects swing several-fold between neighbours: MU ends at 24×, 105×, 30× and 148× at 25, 30, 35 and 40. A few trades landing differently account for that.
* **The large gaps in final equity are a small yearly edge compounded** over 18 to 27 years.

## 4. What this does and does not show

* **It shows** that a 30-session horizon, on this history, would have given somewhat more return than 20 on most of these subjects, with shallower falls in the slow bear markets (2008 for most, 2011, 2022) and deeper ones in the fast sell-offs (late 2018, Covid).
* **It does not show that 30 is the better setting.**
  * 30 was picked from six horizons after their backtests were seen.
  * It was picked on the same history that had just been used to choose the five-year window, so two settings in a row are now fitted to results already seen.
  * The eight subjects are not eight tests. They are all technology or semiconductor names, share 21 of their 22 inputs and fall in the same months.
* **It is not a registered result.** RFC-005's stopping rule forbids a further variant on 2020–2026 for SOXX and QQQ deciding anything, and RFC-006 section 10 puts any deciding comparison on history to 2026-11-20 out of scope. This backtest is a description.
* **Data shortcuts**: the 2026-12-01 snapshot used here is a local copy in which one value, the VXN close of that day, was taken by hand from Cboe because the evening download lacked it.

## 5. Proposal: issue both horizons forward

### 5.1 What is issued

After each US session, for each of the eight subjects, two shadow tickets from the gate of section 2: one with *H* = 20 and one with *H* = 30. They use the same snapshot, inputs, seeds and code commit, and differ in the horizon only. Issuance, missed tickets, held exposure and immutability follow RFC-006 sections 3.2 to 3.4 unchanged.

A shadow ticket decides nothing. It vetoes no ticket and moves no exposure.

### 5.2 The clock and the review

* **The clock** starts at the first session for which both gates have a live ticket for all eight subjects, and counts sessions whose 30-session outcome has matured, the longer of the two, so both gates are judged on the same sessions.
* **Review at 250 sessions** on that clock. If buy and hold's own worst fall for a subject over the review sessions is smaller than 10%, that subject is recorded as uninformative and reviewed once more after a further 125 sessions, as in RFC-006 section 5.3.
* **Per subject, 30 against 20** over the same live sessions at base cost: worst fall, final equity, average exposure, position changes, and each against buy and hold.
* **Reading rule, fixed now.** The 30-session gate is preferred for a subject if its final equity is at least the 20-session gate's and its worst fall is no more than 2 points deeper. If that holds for at least six of the informative subjects, 30 becomes eligible to replace 20 as the stock gates' horizon. Otherwise 20 stays.
* **Eligible is not adopted.** Replacing the horizon needs a separate decision by the owner, recorded with its reasons. One year will hold few sell-offs, and the subjects move together, so six of eight is weaker evidence than it sounds.
* **Before the review** no summary of one horizon against the other is computed, and neither gate is changed.

### 5.3 What stays as it is meanwhile

The 20-session gate remains the stock gates' reference: it is the horizon RFC-005 registered before any of these results existed. The local page may show the 30-session line beside it, labelled as chosen after its backtest was seen.

## 6. Deliverables

1. The gate of section 2 in the packages, not only in `run/` scripts: inputs joining at 750 values, the 1,260-decision window, and the horizon as one parameter that sets the outcome and the purge together.
2. Invariant tests:
   * with horizon *H*, no training row's outcome uses a close on or after the month's first session;
   * the label quantile is taken over that month's training rows only;
   * an input with fewer than 750 values in the window is not offered to that month's model;
   * the *H* = 20 scores equal those of `run/gate_2000_rolling_2026-12-02` on its inputs.
3. Catalogue bindings for MU, NVDA, AMD, GOOGL and MSFT prices. The local runs borrowed TSM's binding for them.
4. A registration, `artifacts/forward/stock_gates_horizon/`, committed and pushed before the first ticket, pinning the code commit, the 22 inputs, both horizons, the review rule of section 5.2, and sections 3 and 4 of this document as what was known beforehand.
5. Both gates added to the daily job of RFC-006, and a maturity job that scores a ticket once its own horizon is in the data.
6. A synthetic rehearsal and one dry run on two machines with matching score digests before the first live ticket.

## 7. Acceptance criteria

* The registration predates the first ticket it covers and states that 30 was chosen after six horizons were backtested.
* The first live tickets exist for all eight subjects at both horizons, each with its decision cutoff and an issuance time before the next open.
* The two gates' tickets for a session name the same snapshot hash and code commit.
* The review rule cannot be changed without an amendment recorded before the review date.

## 8. Open choices for the owner

| Choice | Default in this draft | Alternative |
| --- | --- | --- |
| What goes forward | 20 and 30 side by side | Add a third gate that averages the scores of the 20-, 25- and 30-session models, which does not depend on one horizon being right |
| The page's main line meanwhile | 20 sessions, with 30 beside it | 30 sessions now, with 20 beside it |
| Subjects | All eight | SOXX, QQQ and TSM only, matching RFC-006, with the other five on the page but not in the record |
| Reading rule | Equity at least equal and worst fall no more than 2 points deeper, on six of the informative subjects | Judge on worst fall alone, since the gate exists to cut drawdowns |
| Training window in the forward record | Five years for both | All history for both, the setting before 2026-12-02 |
| Relation to RFC-006 | A separate registration and clock | Folded into RFC-006 as a Part C, on Part A's schedule |

## 9. Out of scope

* Any further horizon, window or threshold tried on history to 2026-12-01.
* Changing the label's 15%, the tree settings or the gate quantiles.
* A floor under the red threshold, which was explored separately and is not part of this gate.
* Replacing the frozen rule, or any gate of RFC-006.
* Trading real money on any ticket.
