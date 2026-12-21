# 10 — System states and trust boundaries

## Operating states

```mermaid
stateDiagram-v2
  [*] --> DesignOnly
  DesignOnly --> LicencePreparation: jurisdiction and instrument defined
  LicencePreparation --> AuthorisedTest: required written permission obtained
  AuthorisedTest --> LimitedPilot: independent test passed and pilot scope approved
  LimitedPilot --> ControlledOperation: authority approves expansion
  ControlledOperation --> Recovery: trigger / incident
  Recovery --> ControlledOperation: controls restored and approval obtained
  Recovery --> WindDown: recovery not viable or authority directs
  DesignOnly --> Terminated: legal or economic model rejected
  LicencePreparation --> Terminated: no viable lawful pathway
  AuthorisedTest --> WindDown: test failure or permission withdrawn
  LimitedPilot --> WindDown: breach / permission withdrawn
  ControlledOperation --> WindDown: insolvency / resolution / strategic exit
  WindDown --> [*]
```

## Trust boundary matrix

| Component | Must be trusted for | Must not be trusted for | Independent check |
|---|---|---|---|
| Legal issuer | Holder obligation and policy execution | Self-certifying reserve sufficiency | Bank confirmations and external assurance |
| Bank custodian | Safekeeping / account records under contract | Deciding how many UGR are legally outstanding | Issuer ledger and auditor reconciliation |
| Permissioned ledger | Ordered and validated state transitions | Proving off-ledger assets exist | Independent validators and reserve audit |
| Validator operators | Applying published technical rules | Moving reserve cash or approving compliance cases | Multi-operator governance and monitoring |
| Compliance provider | Screening within contracted scope | Unreviewable account freezes or changing holder rights | Case review, audit, complaint and legal process |
| External auditor | Independent testing and findings | Operating the system or guaranteeing future solvency | Audit committee and regulator access |
| Regulator | Statutory supervision and enforcement | Commercial operation of issuer | Legal mandate and public regulatory record |

## Core design insight

UGARIT is a multi-ledger, multi-party arrangement. It must reconcile legal claims, digital ownership, issuer accounting, and bank-held reserves. No single ledger or organisation proves all four.
