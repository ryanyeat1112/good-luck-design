---
name: good-luck-design
description: Framework for hit-driven goals where a few successes pay far more than many cheap failures cost (side projects, open source, content, research outreach, cold emails, applications). Use when the user names 好运设计 / good-luck-design, asks how to turn one big bet into many cheap attempts, wants a project cut down to a shippable MVP, or is stuck polishing instead of shipping (完美主义, 憋大招, 不敢发, 一直在准备). For one-off major choices (which school, which offer), use only when the user asks for this framework by name, and apply it only to the parts that are repeatable bets. Do not use for health, legal, investing or money-management decisions, relationship decisions, crises or burnout, or pure threshold goals (exams, GPA cutoffs, visa paperwork) beyond setting a pass line.
---

# Good Luck Design (好运设计)

Raise the odds of rare, high-payoff outcomes by running many cheap, survivable, visible attempts. This is a lens, not a doctrine: check that it fits first, and make every number an explicit assumption the user can change.

## The model and where it breaks

For N attempts with hit rate p per attempt: P(at least one hit) = 1 − (1 − p)^N. It holds only if attempts are independent and p is known and constant. Check before leaning on it:

- **Correlation.** Attempts by one person share the same profile, skills, audience and taste, so they tend to fail together. Because 1 − (1 − p)^N is concave in p, uncertainty about p always lowers the true odds: treat the formula as an upper bound. Example: if p is 8% or ~0% with equal odds (mean 4%), P(≥1 hit in 60) is about 50%, not 91%.
- **p is a guess.** Without a real base rate, give a low/mid/high range and say which end flips the decision.
- **p and C drift.** New tools, rules and markets move them, sometimes abruptly. Date each estimate, re-price C with today's tools before ruling an option in or out, and read an old failure as evidence about that moment, not a permanent verdict.
- **C is mostly time and attention**, not cash. Count the hours and what they displace (coursework, sleep, relationships).
- **Cheap to try means crowded.** Where attempts are nearly free, many people try, and p drops.
- **Compounding is the real engine.** Attempts that reuse code, audience, skills and contacts raise p over time. Design for reuse, not for independent lottery tickets.
- **Not every domain is hit-driven.** Threshold domains (exams, admission cutoffs, visa rules) reward reaching a line and stopping. Linear domains (pay steps, coursework) reward steady effort. Only power-law domains reward volume of cheap bets.
- **Mean is not typical.** With heavy-tailed payoffs, the expected value is carried by rare large hits; the median person running the strategy gets far less. Say so when quoting expected values.

## Workflow

Scale depth to the question. A quick question gets a short answer, not every step.

1. **Classify and set the floor.** Sort each part of the problem into power-law, threshold or linear. Identify the floor that must not break: money, health, sleep, academic standing, legal or visa status, key relationships. If the floor is unclear, ask one or two questions instead of assuming. Anything that can breach the floor is cut or shrunk, whatever its upside. A closing window can raise a bet's priority; it never lowers the floor.
2. **Price the options.** For each option state C (time, money, attention, what it displaces), R (capped or uncapped, and who has actually received it, how often), and its effect on future attempts: N (frees up or locks in) and p (access to people, tools and early information). Mark every number as an estimate with a range, and flag upside evidence that comes only from survivors. Separate the cheap step (applying, emailing, prototyping) from the costly commitment it may lead to (enrolling, accepting, quitting) and judge them separately. Match the size of the commitment to the kind of upside: do not pay a power-law price (years, heavy tuition, quitting) for a capped or linear option (a fair price for a solid floor is fine), and ask for evidence before accepting that an option is power-law at all.
3. **Shape the barbell.** Floor: protect it, and stop threshold variables at a pass line set per target. Bets: small, visible, reusable. Default split is about 80/20 of discretionary time; adjust to the user's real slack, and drop bets to zero while the floor is shaky. Scope each bet to the smallest artifact that tests its riskiest assumption, on a cycle that fits the domain (software or content: 1–3 weeks; hardware with parts or PCB lead times: 4–8 weeks; research: a milestone about monthly).
4. **Set stop rules at two levels.**
   - Per bet: write the kill line before starting: which leading indicator (replies, users, a working demo), what level, by what date. Judge that, not the final hit.
   - Set the date by how fast the domain gives feedback. Fast (software, content, outreach): flat at the kill line means stop, not extend. Slow (research, hardware, hard skills): judge internal milestones; outside silence is not yet a signal, and quitting early throws away compounding.
   - Stopping is shelving, not deleting. Log what blocked the bet and what would have to change; reopen it only when that changes.
   - Per strategy: a review every ~5 bets or ~2 months. If leading indicators stay flat, lower the estimate of p and change one thing: audience, format, domain, or depth per bet. Continuing needs evidence; it is not the default.
   - If sleep, health, grades or relationships slip, shrink the bets first.

## Output rules

- End with something usable: the floor, the bet or bets, the next deliverable with a date, and the review point.
- Show the key assumptions and one line of sensitivity ("this flips if p < X or if it costs more than Y h/week").
- Never invent statistics, base rates or anecdotes. Cases like Pieter Levels or Amazon are survivor stories: they illustrate the structure, not the odds. Forecasts from people with a stake in them (investors, vendors) enter as assumptions, not base rates.
- Visa, work-permit, fee and admission rules change often. Verify them with a search and give the date; do not rely on numbers written in this skill or in old notes.
- No generic pep talk, and no pressure to keep shipping when the user is exhausted or distressed: the floor comes first.
- Use `references/decision-templates.md` for the fit check, gates, option matrix, odds table, review and shelf-log templates.

## About the name

Shi Tiesheng's essay 《好运设计》 tries to design a perfectly lucky life and ends by placing good luck in the process rather than the outcome. Use that idea to make repeated failure bearable, never to explain away clear negative signal or to keep someone running a strategy that is not working.
