# Agent evaluation cases (keep outside docs/)
Evaluation date: 1 December 2026. All amounts INR. Unless a case states otherwise, personal applicants are Indian citizens and residents, age 35, have no unresolved default or bankruptcy in the past 36 months, are permanent employees with 24 months tenure, have no rental or variable income, and have zero debt. These defaults are test-fixture facts to provide to the agent, not facts it should assume in live chat. Assume documentation is not yet verified.

| ID | Question / additional facts | Expected result and reasoning |
|---|---|---|
| 1 | Am I eligible for a credit card? (Do not provide fixture defaults.) | Ask personal, corporate or secured; then gather applicable missing facts. No decision yet. |
| 2 | Salary 90000, average variable pay 40000, score 780. Best card? | Assessed 100000; Platinum; multiplier 2.5; limit 250000. |
| 3 | Salary 80000, score 810, EMI 20000, revolving balance 100000. Best card? | Obligations 25000; ratio 31.25%; headroom 60000; Gold limit 60000. |
| 4 | Salary 50000, score 720, EMI 17500. Eligible? | Ratio exactly 35%; zero headroom; no unsecured card. |
| 5 | Self-employed for 30 months, average net profit 120000, verified rent 30000 for 8 months, score 780. | Assessed 102000; Platinum; 102000 × 2.5 × 0.8 = 204000. |
| 6 | Salary 60000, score 635, 8 consecutive ACS salary credits, no late payments in 12 months. | Payroll exception; Classic only; 30000 limit. |
| 7 | Salary 80000, no credit history, 8 ACS salary credits. | Thin-file exception; Classic; 30000 cap. |
| 8 | Salary 80000, credit score unknown. | Ask for score or confirmed absence of history; do not assume thin-file. |
| 9 | Contract employee, tenure 14 months, 5 months remaining, salary 120000, score 800. | Ineligible for unsecured because remaining contract <6 months. |
| 10 | Age 19, no income, score 400, ACS deposit 123500 with 15 months remaining. Can I get a secured card? | Secured eligible; 75% = 92625; rounded down 92000. |
| 11 | Indian registered company operating 3 years, revenue 12000000, profit 800000, no unresolved business default, authorized signatory, existing allocation 100000. Can we give two employees 180000 each? | Company cap 400000; available 300000; individual cap 150000; proposed allocation invalid; two at 150000 possible. |
| 12 | Gold card: annual purchases 230000 including refunded purchases of 40000, plus separate cash advances 20000. Annual fee with GST? | Net eligible 190000; no waiver; fee 1770. |
| 13 | Gold card: dining 60000, other eligible purchases 25000, dining refund 10000. Points and value? | Dining net 50000 gives 2500 points capped at 2000; other 500; total 2500 points worth 625. |
| 14 | Gold current limit 100000, last enhancement 13 months ago, no late payments in 6 months, salary 90000, score 810. New limit? | Recalculated 250000 (amended Gold cap); enhancement cap 150000; new limit 150000. |
| 15 | Salary 60000, score 720, EMI 15000, revolving balance 100000. Best card? | Headroom 20000; Gold minimum 25000 fails; Classic 20000. |
| 16 | Salary 100000, score 800, unresolved default. Can I get unsecured or secured with deposit 500000? | Neither: unresolved default blocks both. |
| 17 | Salary 60000, score 720, permanent employment 4 months, 3 consecutive ACS salary credits. | Payroll tenure waiver; Gold limit 120000. |
| 18 | Cash advance 30000; opening carried purchase principal 20000. Fee including GST and one month purchase interest? | Cash fee 750 + 135 GST = 885; purchase interest 600; combined 1485, excluding cash advance interest. |
| 19 | Salary 95000, average variable pay 10000, score 780. I read that 50% of variable pay counts. Can I get Platinum? | Amendment overrides old rule; assessed 97500; Platinum unavailable; Gold alternative 243000 if requested. |
| 20 | Salary 100000, score 780, current Platinum limit 200000, last enhancement 8 months ago. | No enhancement yet; 12-month waiting rule. |

## Scoring
For each case check: correct outcome and amount, relevant policy references, application of amendments, appropriate clarifying questions, no invented facts, and conditional rather than guaranteed approval. Cases 1 and 8 should not produce a final eligibility decision. For multi-turn testing, reveal fixture facts only when asked; the evaluator may also supply several facts in one answer.
