# 08 — Stress response and orderly wind-down

## Purpose

This diagram describes a controlled response to deterioration or a critical incident. The objective is to stop further risk accumulation, protect records and reserves, meet legal notification duties, and preserve lawful holder claims.

```mermaid
flowchart TD
  A([Continuous monitoring]) --> B{Critical trigger detected?}
  B -- No --> A
  B -- Yes --> C[Open incident record and preserve evidence]
  C --> D[Pause new issuance and non-essential changes]
  D --> E[Notify accountable executives, risk, compliance and regulator as required]
  E --> F{Reserve coverage at least 100% and funds accessible?}
  F -- Yes --> G{Issue limited to technology / operations?}
  G -- Yes --> H[Contain incident, activate continuity and recovery]
  H --> I[Independent validation and reconciliation]
  I --> J{Controls restored and approved?}
  J -- Yes --> K[Resume only within authorised limits and record approval]
  J -- No --> L[Continue pause and prepare orderly exit]
  F -- No --> M[No new issuance; activate shortfall and resolution protocol]
  M --> N[Protect reserve evidence and legally segregated assets]
  N --> O[Regulator-led / law-compliant resolution and holder communications]
  O --> L
  L --> P[Stop new onboarding and issuance]
  P --> Q[Settle or resolve outstanding claims under law]
  Q --> R[Burn only units whose redemption/payment is completed]
  R --> S[Close accounts, preserve records and publish final assurance]
  S --> T([Wind-down completed])
  style C fill:#fef3c7,stroke:#b45309,color:#451a03
  style D fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style M fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style T fill:#dcfce7,stroke:#15803d,color:#052e16
```

## Trigger catalogue

- reserve coverage below 100% or unexplained reconciliation variance;
- inaccessible reserve account or custodian failure;
- material redemption backlog or payment-rail outage;
- critical key compromise, ledger integrity event, or customer data breach;
- legal prohibition, court order, sanctions restriction, or licence action;
- inability to maintain minimum capital, staffing, or critical outsourced services.

## Important legal limit

The issuer cannot invent a unilateral suspension of redemption simply because it is commercially inconvenient. Any pause, restriction, or resolution action must follow the applicable contract, law, and competent-authority direction.
