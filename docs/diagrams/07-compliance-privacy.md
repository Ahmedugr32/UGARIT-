# 07 — Compliance and privacy architecture

## Separation principle

Financial-crime controls require risk-based identity and transaction information. Public transaction transparency must not expose identity documents, addresses, or bank account details. Compliance records should be held in a controlled environment with role-based access and lawful retention limits.

```mermaid
flowchart LR
  subgraph USER[User side]
    U[Customer / business]
    CH[Approved wallet or institutional channel]
  end
  subgraph DATA[Restricted identity and compliance domain]
    ID[Identity verification provider]
    KYC[KYC / KYB record store]
    AML[AML, sanctions and risk screening]
    CASE[Case management and lawful reporting]
  end
  subgraph POLICY[Issuer policy domain]
    LIMIT[Transaction limits and eligibility]
    DEC{Approve / hold / reject}
  end
  subgraph LEDGER[Ledger domain]
    TX[Signed transaction and pseudonymous identifier]
    AUD[Auditable state change]
  end
  U --> CH
  CH --> ID
  ID --> KYC
  KYC --> AML
  AML --> CASE
  AML --> LIMIT
  LIMIT --> DEC
  DEC -- Approved --> TX
  DEC -- Hold / reject --> CH
  TX --> AUD
  AUD --> CH
  style DATA fill:#fef3c7,stroke:#b45309,color:#451a03
  style LEDGER fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
```

## Data handling rules

- Store only data necessary for a stated lawful purpose.
- Keep identity documents and bank details outside the public ledger.
- Use role-based access, encryption, audit logs, and retention/deletion schedules.
- Restrict disclosures to legal obligation, consent, or another valid legal basis.
- Provide correction and complaint channels, subject to lawful retention and investigation holds.
- Assess unhosted wallets and peer-to-peer transfer controls under the rules of the selected jurisdiction; do not presume a universal treatment.
- Keep compliance decisions reviewable and document false-positive handling.

## Privacy is not anonymity by default

UGARIT is not designed to promise untraceable transfers. Its privacy model must be approved against applicable data protection, financial-crime, sanctions, and due-process requirements.
