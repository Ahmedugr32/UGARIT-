# 02 — Full issuance lifecycle

## Issuance rule

UGR cannot be minted merely because a user submits a deposit instruction. The funding must be finally received in the designated reserve arrangement, legally eligible, screened, reconciled, and approved under dual control.

```mermaid
flowchart TD
  A([User or institution requests UGR]) --> B[Create funding reference and identify customer]
  B --> C[Customer sends currency C through an approved bank rail]
  C --> D{Funds finally credited?}
  D -- No --> E[Pending state — no UGR created]
  E --> F{Funds rejected, returned or still pending?}
  F -- Pending --> E
  F -- Returned --> X[Close request and record return]
  D -- Yes --> G[Verify source, payer, sanctions and AML risk]
  G --> H{Compliance cleared?}
  H -- No --> I[Hold / reject / report as law requires]
  H -- Yes --> J[Confirm account is an eligible segregated reserve account]
  J --> K[Reconcile bank confirmation, reserve ledger and customer funding record]
  K --> L{Reconciliation exact and no unresolved exception?}
  L -- No --> M[Exception queue — freeze mint authority for request]
  M --> N[Independent operations and finance investigation]
  N --> K
  L -- Yes --> O[Calculate mint limit after fees and unavailable funds]
  O --> P[Dual authorisation: operations + independent control]
  P --> Q[Mint UGR on permissioned ledger]
  Q --> R[Post equal liability to issuer sub-ledger]
  R --> S[Three-way reconciliation: units = liability = eligible reserve]
  S --> T{Coverage at least 100%?}
  T -- No --> U[Pause new issuance and escalate]
  T -- Yes --> V([Credit user wallet / institutional account])
  style E fill:#fef3c7,stroke:#b45309,color:#451a03
  style I fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style M fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style U fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style V fill:#dcfce7,stroke:#15803d,color:#052e16
```

## Accounting invariant

`New UGR issued <= finally cleared eligible funding in C - refunds - fees - unavailable or encumbered amounts`

Every successful mint creates an equal recorded redemption liability. A bank payment notification or uncleared incoming transfer is not sufficient evidence for minting.

## Mandatory audit events

- request identifier and customer reference;
- bank transaction reference and final-credit timestamp;
- screening decision and decision owner;
- reserve account identifier (masked in public reporting);
- reconciliation result and exception resolution;
- mint transaction identifier and dual approval;
- post-mint liability and coverage calculation.
