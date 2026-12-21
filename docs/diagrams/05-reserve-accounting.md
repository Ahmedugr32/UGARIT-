# 05 — Reserve accounting and daily reconciliation

## Reserve and liability are different ledgers

UGARIT requires at least three independently reconcilable views: (1) total UGR units on the transaction ledger, (2) the issuer's legal liability sub-ledger, and (3) independently confirmed eligible reserve balances. A matching token count alone cannot prove that the backing assets exist or are available.

```mermaid
flowchart TB
  subgraph DIGITAL[Digital liability side]
    L1[Ledger: UGR outstanding units]
    L2[Issuer sub-ledger: redeemable liability in C]
  end
  subgraph BANKING[Reserve asset side]
    B1[Bank / central-bank confirmations]
    B2[Custodian statements and title evidence]
    B3[Encumbrance, lien and availability checks]
  end
  subgraph CONTROL[Independent control side]
    REC[Reconciliation engine]
    EX[Exception register]
    ASS[Independent assurance / audit]
  end
  L1 --> REC
  L2 --> REC
  B1 --> REC
  B2 --> REC
  B3 --> REC
  REC --> OK{All values and rights reconcile?}
  OK -- Yes --> REP[Publish approved aggregate reserve and liability report]
  OK -- No --> EX
  EX --> HOLD[Pause new issuance; investigate and escalate]
  HOLD --> REC
  ASS --> L1
  ASS --> L2
  ASS --> B1
  ASS --> B2
  style OK fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
  style HOLD fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style REP fill:#dcfce7,stroke:#15803d,color:#052e16
```

## Daily control equations

- `Outstanding UGR = cumulative valid issuance - cumulative completed redemptions`
- `Eligible reserve coverage = eligible, unencumbered reserve value / outstanding redeemable liability`
- `Coverage must be >= 100%` under the approved policy.
- `Issuer operating capital is not holder reserve assets`.

## Daily reconciliation checklist

1. Obtain direct bank/custodian confirmations, not solely issuer-prepared spreadsheets.
2. Confirm legal ownership, account designation, restrictions, liens, and availability.
3. Reconcile beginning balance + inflows - outflows = ending reserve balance.
4. Reconcile minted units - burned units = outstanding units.
5. Match outstanding units to legal liabilities in currency C.
6. Apply any required valuation haircut and exclude inaccessible/encumbered balances.
7. Investigate every variance; no unexplained difference may be carried forward as acceptable.
8. Escalate a coverage shortfall immediately; halt new issuance and follow the regulator-notification plan.

Public reporting must show aggregate figures and methodology without exposing customer identities or sensitive account credentials.
