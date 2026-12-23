# Good Luck Design — Templates

Pick only the templates the question needs.

## 1. Fit check (run first)

- **Domain type** for each part: power-law / threshold / linear.
  - Threshold → set the pass line for the actual target, reach it, stop.
  - Linear → steady effort; this framework adds little.
  - Power-law → continue below.
- **Floor**: what must not break? (money, health, sleep, academic standing, legal or visa status, key relationships)
- **Slack**: hours per week genuinely free after the floor is covered. If close to zero, the answer is "protect the floor first", not a bet.

## 2. Five gates for a single bet

1. **Survivability** — If it fails completely, is the floor intact? *No → shrink or reject.*
2. **Asymmetry** — Is the downside capped and the upside large relative to the full cost, time and attention included? Who has actually received that upside, and is the evidence only survivors? *No → treat it as maintenance, not a breakthrough bet.*
3. **Exposure** — Will the result reach people who can respond (users, reviewers, professors, employers)? Public by default; keep it private when it must be (unpublished research, IP, NDA, course rules).
4. **Cycle time** — Can the riskiest assumption be tested within the domain's cycle (software 1–3 weeks, hardware 4–8 weeks, research about a month per milestone)? *No → cut scope.*
5. **Reuse** — If it fails, what carries into the next attempt (code, skills, audience, contacts, data)? Prefer bets that compound.

## 3. Option matrix

Fill every cell with a range and mark it as data (with source and date) or assumption.

| Option | Cost to try | Cost to commit | Upside: capped or uncapped, and evidence | Effect on future attempts | Threshold variables and pass line | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | | | | frees up / locks in; raises p (people, tools, early information)? | | Floor / Bet / Drop |
| B | | | | | | |

Price check: is each option's cost to commit in proportion to its kind of upside? Large commitment with capped upside → drop it or find a cheaper version, unless it is what buys the floor and the price is fair for that.

Policy facts (visas, work permits, fees, program rules): note the date checked.

## 4. Assumptions and sensitivity

- **p**: low / mid / high, and what each is based on.
- **Correlation**: would these attempts fail together (same profile, same pitch, same audience)? If yes, read the table below as a ceiling.
- **Date**: when was each estimate made, and what would make it stale (new tool, new rule, market shift)?
- **Full cost per attempt**: hours, money, what it displaces.
- **Break-even**: the conclusion flips if ___.

P(at least one hit) = 1 − (1 − p)^N, assuming independent attempts (upper bound otherwise):

| p \ N | 10 | 20 | 40 | 60 |
| :--- | :--- | :--- | :--- | :--- |
| 1% | 9.6% | 18.2% | 33.1% | 45.3% |
| 2% | 18.3% | 33.2% | 55.4% | 70.2% |
| 5% | 40.1% | 64.2% | 87.1% | 95.4% |
| 10% | 65.1% | 87.8% | 98.5% | 99.8% |

## 5. Ship loop (adjust lengths to the domain)

- **Kill line, written first.** Stop if [indicator] is below [level] by [date]. Fast-feedback domains: weeks. Slow-feedback domains: use internal milestones instead of outside response.
- **Phase 1 — riskiest proof.** Build only the part most likely to fail. Hardware: order parts in the first days, then bench-test.
- **Phase 2 — minimal artifact.** README plus a short demo video, a live URL, or a one-page write-up.
- **Ship date.** Fixed in advance.
- **After shipping.** Record the leading indicator, then choose: double down / one more iteration with a new kill line (only if the indicator is rising) / shelve (section 8).

## 6. Strategy review (every ~5 bets or ~2 months)

- Leading indicators across bets: rising / flat / falling.
- Actual hours vs. planned; is the floor intact?
- Flat for two reviews → change one variable: audience, format, domain, or depth per bet (sometimes the fix is fewer, deeper bets).
- Shelf check: has the blocker on any shelved bet changed? If not, leave it.
- Burnout check: sleep, health, grades, relationships. If any is slipping, shrink the bets first.

## 7. Barbell allocation

- **Floor** (about 80% of discretionary effort; more when the floor is shaky): core degree or job, health, key relationships, threshold variables up to their pass line, and deep skills that later bets reuse.
- **Bets** (about 20%; zero while the floor is at risk): small, visible, reusable attempts such as open-source tools, research demos, targeted outreach, micro-products.
- **Avoid**: costly commitments justified only by prestige, polishing with no outside feedback, and grinding a threshold variable past its pass line.

## 8. Shelf log

One row per stopped bet, so that stopping early is cheap and reversible.

| Bet | Shelved on | Result vs. kill line | What blocked it (skill, tool, cost, timing, no demand) | Reopen when | What carries over |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | | |

If the blocker is "no demand", the default is to leave it shelved.
