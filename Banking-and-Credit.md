# Banking & Credit

## Bank Accounts

BCM features a multi-account banking system:

- **Personal Checking** — Your main account for daily transactions
- **Business Accounts** — For commercial operations (locked initially)

All amounts are stored in integer cents for precision. Starting deposit is recorded as "Inheritance".

## Transactions

Every money movement is recorded in a transaction ledger with:
- Amount
- Reason and description
- Timestamp
- Category

### Transaction Categories

vehicle_purchase, vehicle_sale, parts_repair, insurance, income, transfer, fine_penalty, deposit, loan_payment, loan_disbursement, repossession

Rapid transactions within a **1-second window** are coalesced (e.g., vehicle purchase + insurance + plate fees grouped together).

## 30-Day Summary

The bank tracks monthly income vs expenses for financial overview.

## Credit Score

A FICO-inspired scoring system ranging from **300 to 850**. Starting score: **550**.

### Five Factors

| Factor | Weight | Max Points |
|--------|--------|-----------|
| Payment History | 35% | 192 |
| Debt Ratio | 30% | 165 |
| Income Regularity | 15% | 83 |
| Account Age | 10% | 55 |
| Loan Diversity | 10% | 55 |

Score = 300 (base) + all factor points.

### Payment Scoring

- On-time payment: **+5 points**
- Missed payment: **-25 points** (5x penalty)

### Special Rules

- **Pure cash cap**: If you have no loan diversity (diversityScore == 0) and score exceeds 650, it's capped at **650**. You need to take loans to build credit above this.
- **Soft floor**: Below 350, negative impact is reduced to 70%.
- **Decay window**: Negative events decay after **30 in-game days**.

### Score Tiers

| Tier | Range | Max Loan | Interest Rate |
|------|-------|----------|---------------|
| Poor | 300-499 | $10,000 | 25-30% APR |
| Fair | 500-599 | $50,000 | 15-20% APR |
| Good | 600-699 | $150,000 | 10-14% APR |
| Very Good | 700-749 | $300,000 | 7-9% APR |
| Excellent | 750-850 | $500,000 | 5-6% APR |

### Improving Your Score

- Make loan payments on time (biggest factor)
- Maintain regular income
- Keep your debt-to-income ratio low
- Take out at least one loan (needed to break the 650 cap)
- Let your accounts age

## Accessing Banking

- **Phone App** — Quick balance and transactions
- **Website** — Full banking interface via the in-game browser
