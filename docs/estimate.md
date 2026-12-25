# Effort model · 25 December 2026

Planning assumptions, not measured throughput or a procurement quote. One operator directs coding, tests, independent AI review and corrections. Reserve 20 hours/week for IT, 6 for a planner and 3 for coordination and acceptance. Work overlaps. No dedicated cover. Weeks and human hours are cumulative.

| Outcome | Weeks | IT hours | Planner hours | Coordination hours | Total hours |
|---|---:|---:|---:|---:|---:|
| First increment and feasibility checks | 2–3 | 40–60 | 12–18 | 6–9 | 58–87 |
| Manual roster for one group | 6–9 | 120–180 | 36–54 | 18–27 | 174–261 |
| Two-interface synthetic MVP | 12–18 | 240–360 | 72–108 | 36–54 | 348–522 |
| Ready for controlled shadow comparison | 20–30 | 400–600 | 120–180 | 60–90 | 580–870 |
| Conditional one-group rollout | 32–46 | 640–920 | 192–276 | 96–138 | 928–1,334 |
| Broader programme including optional modules | 60–90 | 1,200–1,800 | 360–540 | 180–270 | 1,740–2,610 |

The [week-one target](demo.md) uses the first 20 IT and 6 planner hours within the 2–3 week discovery allowance. The remaining time covers broader UX and model checks, review and correction. Count the initial code once.

How the estimate builds up. Allow 2–3 weeks for discovery, 4–6 more for foundation and manual scheduling, 6–9 for rules and employee access, then 4–6 for optimization and 4–6 for integrations. Allow another 12–16 for two monthly comparisons, fixes, independent clearance, recovery and training. Additional modules have the widest uncertainty. These assume timely answers, reusable file formats and test infrastructure. Delays in approvals, unavailability or exceptional rework extend elapsed time. At 10 IT hours/week the shadow build alone needs 40–60 weeks if IT stays on the critical path.

Within the shadow budget, allocate planner time to source and exception inventory (20–30 h), correcting AI-prepared rule cards (40–60), adjudicating boundary cases (30–45) and comparing outputs (30–45). IT includes writing and reviewing changes, debugging, harnesses and integration. Multiply each role by its loaded hourly rate. At an illustrative blended EUR 50/hour shadow readiness costs EUR 29,000–43,500 in staff capacity. Add specialist time, independent external assessment, hosting, support, licences and AI separately. Existing infrastructure is assumed available.

## AI budget

One operator, synthetic work only. Compare subscriptions and API as alternatives. [ChatGPT Pro 100](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers) plus [Claude Max](https://support.claude.com/en/articles/11049741-what-is-the-max-plan) at USD 100 each per month would cost USD 1,000–1,400 over 5–7 billing months if allowances suffice. Check local taxes, actual billing dates, permitted use and rate limits. No guaranteed conversion to tokens.

Metered example uses equal token shares at standard short-context [GPT-5.4](https://developers.openai.com/api/docs/models/gpt-5.4) and [Sonnet 4.6](https://claude.com/pricing) rates. Per million uncached input tokens use USD 2.50 and 3 respectively, output USD 15 each. No cache discount, premium mode, tool fees or long-context surcharge modeled.

Assume 10–30 combined build, review and correction sessions per week averaging 200k cumulative input and 20k billed output per session over multiple calls. Weekly cost = 2–6 million input × 2.75 plus 0.2–0.6 million output × 15 = USD 8.50–25.50. Shadow range 40–180 million input and 4–18 million output, USD 170–765. Triple traffic at unchanged rates gives USD 510–2,295. Session sizes are hypotheses. Context replay can dominate.

After the first two weeks record actual provider, model, input, cache reads and writes, billed output, spend, throttled time, operator and planner hours, review rounds and accepted scenarios. Reforecast by work type. Include failed attempts. Use short handovers and focused rechecks, retain all required release checks.
