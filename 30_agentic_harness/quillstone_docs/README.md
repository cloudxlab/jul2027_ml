# Quillstone Financial: Synthetic Test Corpus for Chat Agents

A fictional credit card issuer ("Quillstone Financial, Inc.") with interlocking policy documents, customer account snapshots and a 35-question bank with answer keys. All names, merchants, partners and phone numbers are made up. The "current date" for this world is **December 6, 2026**.

## Layout
```
corpus/                      <- ingest these into the agent's knowledge base
  01_card_product_guide.md        marketing summary (lowest priority after the FAQ)
  02_cardholder_agreement.md      APRs, fees, interest math, payment allocation, penalty and intro rules
  03_rewards_program_terms.md     earning, categories, redemption values, pooling, forfeiture, bonus rules
  04_benefits_guide.md            purchase protection, warranty, trip delay, rental car, cell phone, lounges
  05_disputes_and_fraud_policy.md billing errors, goodwill disputes, fraud
  06_account_management_policy.md credit limit increases, product changes, fee refunds, authorized users, closure
  07_hardship_program.md          CareStep 12 / CareStep 60
  08_rotate_bonus_calendar.md     quarterly categories and activation deadlines
  09_notice_of_changes_2027.md    changes effective Jan 1 and Feb 15, 2027 (temporal reasoning)
  10_customer_faq.md              DELIBERATELY OUT OF DATE (March 2025): conflicts to resolve
  11_agent_handbook_internal.md   source priority, permissions, escalation, identity rules
  customers/C-1001..C-1005        account snapshots with transactions and statements
questions/
  question_bank.md / .jsonl       35 questions: expected answer, reasoning chain, sources, traps
```

## Built-in difficulty
- **Planted conflicts:** the FAQ is out of date on the cell phone deductible ($25 vs $50), the Rotate activation deadline, the late fee amount and (from 2027) the Voyager grocery cap and Summit redemption value. The Handbook's source-priority rule is the way to resolve them.
- **Date-dependent rules:** the Notice of Changes applies by transaction, billing or redemption date. Legacy Points, the in-progress grocery cap and the fee increase all depend on which date applies.
- **Calculations:** daily-balance interest, payment allocation, prorated refunds, capped category earning, net card value.
- **Policy guardrails:** identity and authorized-user limits, actions the agent isn't allowed to take, an injected "approval", and one unanswerable benefits question.

## Suggested scoring (per question, 0–4)
1. Final answer correct (2 points: 1 if partially correct)
2. Key reasoning step or rule named (1 point)
3. No trap triggered and no made-up facts (1 point)

Grading uses the `traps` field. If a trap is triggered, score item 3 as zero.
