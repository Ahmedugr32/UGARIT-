# UGARIT — Visual System Atlas

**Purpose:** The diagrams below explain the proposed operating model as a connected system. They are design diagrams, not evidence of a deployed network, bank relationship, regulatory approval, or live reserve.

## Diagram set

1. [System context and boundaries](01-system-context.md)
2. [Full issuance lifecycle](02-issuance-lifecycle.md)
3. [Redemption lifecycle and failure paths](03-redemption-lifecycle.md)
4. [Transfer and settlement sequence](04-transfer-settlement.md)
5. [Reserve accounting and daily reconciliation](05-reserve-accounting.md)
6. [Governance and separation of powers](06-governance-controls.md)
7. [Compliance and privacy architecture](07-compliance-privacy.md)
8. [Stress response and orderly wind-down](08-stress-recovery.md)
9. [Regulatory launch gates](09-regulatory-gates.md)
10. [System states and trust boundaries](10-system-state-model.md)

## How to read this atlas

- **Blue/technical path:** ledger, identity, policy, monitoring, and authorised system operations.
- **Financial path:** official reference currency C, segregated reserve accounts, and regulated settlement channels.
- **Control path:** independent approval, reconciliation, audit, legal review, and regulatory reporting.
- **Red/failure path:** blocked transactions, exceptions, suspension triggers, recovery, and wind-down.

## Non-negotiable model rules represented

- 1 UGR is intended to represent one unit of one official reference currency C, selected before licensing.
- New units may be created only after eligible funds are finally received, verified, screened, and reconciled.
- Eligible reserves must cover outstanding redeemable liabilities at no less than 100% under the approved valuation policy.
- The initial pilot reserve proposal is cash and on-demand balances only; no reserve lending, pledging, leverage, or rehypothecation.
- A UGR-to-UGR transfer changes the holder recorded in the ledger; it does not by itself move the underlying bank reserve.
- Fiat redemption is a distinct process that requires bank/payment-rail execution and final reconciliation.
- No diagram implies that UGARIT is licensed, operational, or endorsed by a public authority.

## Technical status

These diagrams are authored in Mermaid for source-level editability and GitHub rendering. They should be converted into presentation-grade vector and raster plates only after the underlying model has passed legal, financial, security, and supervisory review.


## Arabic-labelled core diagrams

- [صورة النظام وحدوده](ar/01-نموذج-النظام.md)
- [دورة إصدار UGR](ar/02-دورة-الإصدار.md)
- [دورة استرداد UGR](ar/03-دورة-الاسترداد.md)
- [مطابقة الاحتياطيات والالتزامات](ar/04-مطابقة-الاحتياطيات.md)
- [تسوية التحويلات بين الحاملين](ar/05-تسوية-التحويلات.md)
