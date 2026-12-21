# UGARIT (UGR)

**Institutional design proposal | Whitepaper v1.0 | 21 December 2026**

UGARIT is a proposed private digital payment and settlement instrument, designed as a fully prefunded, redeemable unit in one official reference currency C, subject to authorisation in a selected jurisdiction.

> No licensed issuer, reserve pool, custody account, regulatory approval, or central-bank/government partnership is currently established. This repository is a design proposal, not a live financial service or public offer.

## Start here
- [Arabic institutional whitepaper](docs/ar/whitepaper.md)
- [English institutional whitepaper](docs/en/whitepaper.md)
- **[Visual system atlas — 10 operating diagrams](docs/diagrams/00-diagram-atlas.md)**

## Visual explanations
1. [System context and boundaries](docs/diagrams/01-system-context.md)
2. [Full issuance lifecycle](docs/diagrams/02-issuance-lifecycle.md)
3. [Redemption lifecycle and failure paths](docs/diagrams/03-redemption-lifecycle.md)
4. [UGR transfer and settlement sequence](docs/diagrams/04-transfer-settlement.md)
5. [Reserve accounting and daily reconciliation](docs/diagrams/05-reserve-accounting.md)
6. [Governance and separation of powers](docs/diagrams/06-governance-controls.md)
7. [Compliance and privacy architecture](docs/diagrams/07-compliance-privacy.md)
8. [Stress response and orderly wind-down](docs/diagrams/08-stress-recovery.md)
9. [Regulatory launch gates](docs/diagrams/09-regulatory-gates.md)
10. [System states and trust boundaries](docs/diagrams/10-system-state-model.md)

## Core design constraints
- Proposed parity: 1 UGR = 1 unit of one official reference currency C, to be selected before licensing.
- Minimum eligible reserve coverage: 100% of outstanding redeemable liabilities.
- Minting only after cleared, eligible, reconciled funds are received.
- No fractional reserve, reserve lending, leverage, or rehypothecation.
- Initial pilot reserves limited to cash and on-demand balances, subject to legal and supervisory approval.
- Holder redemption rights must be enforceable under applicable law.
- Issuer operating capital remains separate from holder reserves.

The model is intended to reduce selected sources of fragility, not to guarantee that crises, losses, bank failures, cyber incidents, or legal restrictions cannot occur.

## Research and control documents
- [Monetary model](docs/economics/monetary-model.md)
- [Financial stability framework](docs/risk/financial-stability-framework.md)
- [Legal and regulatory framework](docs/legal/regulatory-framework.md)
- [System architecture](docs/technology/system-architecture.md)
- [Governance](docs/governance/governance.md)
- [Security threat model](docs/security/threat-model.md)
- [Assumptions and open decisions](docs/research/assumptions-and-open-questions.md)
- [Disclaimer](DISCLAIMER.md)


## المخططات باللغة العربية

- [الأطلس البصري الكامل](docs/diagrams/00-diagram-atlas.md)
- [صورة النظام وحدوده](docs/diagrams/ar/01-نموذج-النظام.md)
- [دورة إصدار UGR](docs/diagrams/ar/02-دورة-الإصدار.md)
- [دورة استرداد UGR](docs/diagrams/ar/03-دورة-الاسترداد.md)
- [مطابقة الاحتياطيات](docs/diagrams/ar/04-مطابقة-الاحتياطيات.md)
- [تحويل UGR بين الحاملين](docs/diagrams/ar/05-تسوية-التحويلات.md)


## Final institutional document package

See [Final institutional design package](docs/final-delivery.md) for the release scope, integrated document editions, and the explicit pre-launch approval gates. The diagram source atlas is [here](docs/diagrams/00-diagram-atlas.md).
