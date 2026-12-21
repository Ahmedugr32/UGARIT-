# 06 — Governance and separation of powers

## Control objective

No single employee, vendor, board member, validator, or technology administrator may unilaterally issue UGR, move reserve funds, alter holder rights, and certify that the system is safe.

```mermaid
flowchart TB
  BOARD[Board / accountable governing body]
  RISK[Independent risk committee]
  AUDIT[Audit committee]
  ISSUER[Issuer operations]
  FIN[Finance and reserve accounting]
  COMP[Compliance and financial-crime function]
  TECH[Technology operations]
  CUST[Independent bank custodian]
  VAL[Independent validator operators]
  EXT[External auditor / assurer]
  REG[Competent regulator — statutory oversight]
  BOARD --> RISK
  BOARD --> AUDIT
  RISK --> ISSUER
  RISK --> COMP
  AUDIT --> FIN
  AUDIT --> EXT
  ISSUER -->|Mint / burn request only| TECH
  COMP -->|Eligibility decision| ISSUER
  FIN -->|Reserve evidence| ISSUER
  TECH -->|Ledger proposal| VAL
  VAL -->|Independent validation| TECH
  CUST -->|Bank confirmations| FIN
  EXT -->|Independent findings| AUDIT
  EXT -->|Required reporting| REG
  COMP -->|Required reporting| REG
  style CUST fill:#dcfce7,stroke:#15803d,color:#052e16
  style EXT fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
  style REG fill:#fef3c7,stroke:#b45309,color:#451a03
```

## Dual-control matrix

| High-impact action | Initiator | Independent approval | Evidence retained |
|---|---|---|---|
| Mint UGR | Issuance operations | Finance confirmation + compliance clearance + second authorised approver | Cleared funding, screening, reconciliation, signatures |
| Burn UGR | Redemption operations | Payment confirmation + independent control | Bank payment proof, lock/burn record, liability release |
| Move reserve funds | Finance/treasury request | Two authorised signers under custodian mandate | Purpose, beneficiary, approval, bank confirmation |
| Change reserve policy | Management proposal | Board + risk committee; regulator approval where required | Impact analysis, legal review, public version record |
| Change ledger software | Technology proposal | Security review + change board + multi-party release | Tests, code review, release signature, rollback plan |
| Emergency pause | Named incident commander | Pre-authorised multi-party protocol; retrospective independent review | Trigger, scope, duration, communications, review |

Validators verify technical rules; they do not certify reserves. Auditors verify evidence; they do not operate the issuer. Regulators exercise only powers conferred by law.
