# 09 — Regulatory launch gates

## No stage is automatic

The project advances only when the evidence package for the next stage is complete and the relevant authority has granted the required permission. A sandbox, meeting, or informal discussion does not itself authorise public issuance.

```mermaid
flowchart TD
  A([Stage 0: Define use case and users]) --> B[Choose issuer jurisdiction and reference currency C]
  B --> C[Obtain local legal classification and activity map]
  C --> D{Is there a lawful licensing pathway?}
  D -- No --> X([Stop, redesign or select another jurisdiction])
  D -- Yes --> E[Incorporate proposed issuer and disclose ownership / governance]
  E --> F[Prepare licence dossier: capital, reserves, custody, AML, privacy, security, consumer protection]
  F --> G[Submit to competent authority and respond to review]
  G --> H{Written authorisation / lawful basis obtained?}
  H -- No --> Y([No public issuance or customer funds])
  H -- Yes --> I[Build closed test environment with no public funds]
  I --> J[Independent legal, financial, operational and cyber assurance]
  J --> K{All critical findings closed and pilot permitted?}
  K -- No --> F
  K -- Yes --> L[Limited supervised pilot with approved cap and monitoring]
  L --> M[Periodic reporting, stress tests and independent audit]
  M --> N{Authority approves next scope?}
  N -- No --> O[Remain limited, remediate or wind down]
  N -- Yes --> P([Controlled expansion within permission])
  style X fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style Y fill:#fee2e2,stroke:#b91c1c,color:#450a0a
  style P fill:#dcfce7,stroke:#15803d,color:#052e16
```

## Evidence required at each gate

| Gate | Minimum evidence | Decision owner |
|---|---|---|
| Jurisdiction selection | Legal classification, target-customer map, cross-border analysis | Board with local counsel |
| Licence dossier | Capital, governance, reserve, redemption, AML/CFT, privacy, security, continuity | Competent regulator |
| Closed test | Test plan, threat model, no-real-funds controls, independent review | Project control committee |
| Pilot | Written permissions, user protections, exposure cap, reporting cadence, exit plan | Competent regulator and issuer governance |
| Expansion | Audit, stress results, incident record, capital/liquidity metrics, permission variation if required | Competent regulator |
