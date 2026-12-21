# Financial Stability and Stress-Testing Framework

## 1. Purpose
This framework defines minimum risk disciplines before any pilot involving real users or funds. It aims to reduce fragility and improve loss containment. It cannot guarantee crisis prevention.

## 2. Risk taxonomy
| Risk | Failure mechanism | Minimum control or evidence |
|---|---|---|
| Credit | Issuer, bank, or counterparty fails | Exposure limits and recovery assumptions |
| Market | Reserve assets lose value | Conservative valuation and haircuts |
| Liquidity | Assets cannot be monetised in time | Time-bucketed liquidity ladder |
| Concentration | One custodian, issuer, or jurisdiction dominates | Granular caps and correlated-failure analysis |
| Operational | Human or process error interrupts service | Dual control and reconciliation |
| Cyber | Key compromise, intrusion, or data breach | Threat model and incident response |
| Legal | Claims or assets are unenforceable or restricted | Jurisdiction-specific legal opinions |
| Governance | Conflicts or emergency powers are abused | Separation of duties and review |
| Conduct | Users misunderstand risks or are treated unfairly | Plain-language terms and complaints |
| Systemic | Stress propagates through shared dependencies | Dependency mapping and orderly exit |

## 3. Minimum stress scenarios
1. Redemption shock: one-day and one-week outflows exceed normal assumptions.
2. Custodian failure: a material custodian becomes inaccessible during a resolution event.
3. Asset shock: simultaneous price decline, spread widening, and reduced market depth.
4. Settlement interruption: banking or payment rails unavailable for multiple business days.
5. Technology outage: primary infrastructure and a critical cloud provider fail together.
6. Key compromise: privileged credentials or signing authority are compromised.
7. Confidence contagion: negative information triggers correlated withdrawals.
8. Legal freeze: court, regulator, or sanctions action restricts a material asset or operation.
9. Data integrity incident: ledger and accounting records diverge or an oracle supplies incorrect information.
10. Combined severe scenario: correlated events occur together.

## 4. Test methodology
Each scenario must record baseline date, balance-sheet perimeter, assumptions, shock size and duration, correlations, liquidity haircuts, behavioural responses, management actions, legal constraints, loss allocation, and residual shortfall. Results must be reproducible, version-controlled, and independently reviewed.

Reverse stress testing should identify the combination of events that causes inability to meet obligations, breach of legal requirements, or loss of critical operations. Risk appetite must be defined only after the liability and operating model are selected.

## 5. Early-warning indicators
Candidate indicators include reserve coverage deterioration, unencumbered liquidity by horizon, redemption concentration, custodian exposure, settlement delays, reconciliation breaks, failed transactions, privileged-access anomalies, unresolved vulnerabilities, complaints, and counterparty limit breaches. Each indicator needs an owner, threshold rationale, escalation owner, and documented response.

## 6. Recovery and orderly exit
A recovery plan must specify who can pause new issuance, restrict non-essential functions, notify users and authorities, preserve records, secure keys, reconcile liabilities, and execute legally permitted redemptions or wind-down. Emergency powers must be narrow, time-limited, logged, reviewable, and independently assessed after an incident.

## 7. Risk acceptance
Material exceptions require written rationale, quantified exposure, expiry date, accountable approver, and independent challenge. Commercial growth targets must never override legal or safety gates.
