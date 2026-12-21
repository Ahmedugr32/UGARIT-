# 01 — System context and boundaries

## Why this diagram exists

This map separates the legal issuer, users, reserve banks, payment rails, independent assurance, and the technical record. It also shows that ledger transfer and fiat settlement are related but different events.

```mermaid
flowchart LR
  subgraph USERS[Users and distribution]
    P[ Payer / holder ]
    M[ Merchant / recipient ]
    UI[Approved app or institutional API]
  end
  subgraph ISSUER[Licensed issuer perimeter — proposed]
    ISS[Legal issuer / obligor]
    POL[Policy, limits and compliance controls]
    ORCH[Issuance and redemption orchestrator]
    BOOK[Liability and accounting sub-ledger]
  end
  subgraph RESERVE[Segregated reserve perimeter]
    CUST1[Supervised custodian / bank group A]
    CUST2[Supervised custodian / bank group B]
    RES[Dedicated reserve accounts in currency C]
  end
  subgraph RECORD[Technical record perimeter]
    LED[Permissioned distributed record]
    VAL[Independent validator operators]
    MON[Monitoring and immutable audit events]
  end
  subgraph CONTROL[Independent control and public oversight]
    AUD[External auditor / reserve assurer]
    RISK[Independent risk and compliance oversight]
    REG[Competent regulator — where authorised]
  end
  subgraph RAILS[External payment infrastructure]
    BANK[Bank transfer and payment rails]
  end
  P --> UI
  M --> UI
  UI <--> POL
  UI <--> ORCH
  POL --> ORCH
  ORCH <--> BOOK
  BOOK <--> LED
  VAL <--> LED
  MON --> RISK
  LED --> MON
  ORCH <--> BANK
  BANK <--> CUST1
  BANK <--> CUST2
  CUST1 --> RES
  CUST2 --> RES
  RES --> AUD
  BOOK --> AUD
  LED --> AUD
  RISK --> REG
  AUD --> REG
  LED -->|UGR holder transfer| M
  style ISS fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
  style RES fill:#dcfce7,stroke:#15803d,color:#052e16
  style LED fill:#e0e7ff,stroke:#4338ca,color:#1e1b4b
  style REG fill:#fef3c7,stroke:#b45309,color:#451a03
```

## Boundary notes

1. **Issuer:** owes the contractual redemption obligation if UGR is legally structured as a redeemable claim.
2. **Reserve custodian:** holds the designated currency balances under documented legal arrangements; custody is not the same as issuance.
3. **Distributed record:** records UGR ownership and authorised state changes; it does not manufacture reserve assets.
4. **Validator operators:** verify ledger rules but must not control reserve bank accounts.
5. **Auditor / assurer:** independently reconciles supply, liabilities, and reserve evidence.
6. **Regulator:** has only the access and powers provided by law; the diagram is not a claim of an existing relationship.

**Critical distinction:** a transfer between two UGR holders moves the digital claim between holders. A conversion back to currency C requires a separate redemption and payment-rail process.
