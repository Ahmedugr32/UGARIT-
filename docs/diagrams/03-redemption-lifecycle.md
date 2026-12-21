# 03 — Redemption lifecycle and failure paths

## Redemption principle

A holder may request to redeem UGR for currency C under enforceable terms. The system must not cancel the holder's claim prematurely if the fiat payout fails. The safe sequence is lock, validate, reserve liquidity, initiate payment, confirm final payment, then burn and reconcile.

```mermaid
flowchart TD
  A([Holder requests redemption]) --> B[Authenticate holder and verify eligible balance]
  B --> C[AML, sanctions, fraud and legal restriction screening]
  C --> D{Request legally and operationally eligible?}
  D -- No --> E[Reject or hold with reason and review route]
  D -- Yes --> F[Lock requested UGR — not yet burned]
  F --> G[Check available reserve liquidity and settlement route]
  G --> H{Funds and lawful payout route available?}
  H -- No --> I[Exception / liquidity queue; notify holder and escalate]
  I --> J{Can request proceed within published lawful window?}
  J -- No --> K[Recovery or orderly wind-down process under law]
  J -- Yes --> G
  H -- Yes --> L[Dual approval of redemption instruction]
  L --> M[Send payout instruction through licensed bank / payment rail]
  M --> N{Final payout confirmed?}
  N -- No --> O[Keep UGR locked; investigate bank status]
  O --> P{Payment definitively failed?}
  P -- No --> O
  P -- Yes --> Q[Cancel payout instruction and unlock UGR after reconciliation]
  Q --> R([Return to holder balance])
  N -- Yes --> S[Burn locked UGR on ledger]
  S --> T[Reduce recorded redemption liability]
  T --> U[Reconcile bank debit, burn event and updated supply]
  U --> V([Close request and issue receipt])
  style E fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style I fill:#fef3c7,stroke:#b45309,color:#451a03
  style K fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style V fill:#dcfce7,stroke:#15803d,color:#052e16
```

## Redemption state model

```mermaid
stateDiagram-v2
  [*] --> Submitted
  Submitted --> Screened
  Screened --> Rejected: ineligible / legal hold
  Screened --> Locked: eligible
  Locked --> PayoutPending
  PayoutPending --> Paid: bank confirms final payment
  PayoutPending --> PayoutFailed: definitive failure
  PayoutFailed --> Locked: retry after correction
  PayoutFailed --> Available: unlock only after reconciliation
  Paid --> Burned
  Burned --> Reconciled
  Reconciled --> [*]
  Rejected --> Review: appeal or correction
  Review --> Screened: cleared for reassessment
```

## Controls

- No double-spend during the payout window: locked UGR cannot be transferred or redeemed twice.
- No premature burn: final payout confirmation precedes cancellation of the holder's claim.
- No silent queue: every delayed request has a status, reason code, owner, and escalation deadline.
- No discretionary confiscation: freezes or restrictions require a lawful basis, logged authorisation, and due-process handling where applicable.
