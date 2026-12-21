# Monetary Model and Accounting Constraints

**Status:** Open design specification. No issuance parameters have been approved.

## 1. Define the instrument first
Before selecting a peg, basket, algorithm, or supply schedule, the project must define the legal and economic nature of one UGR. Candidate categories include a redeemable claim on an issuer, a fully reserved payment instrument, a fund-like interest, or a non-redeemable digital unit. These categories are not interchangeable and may trigger different laws, capital requirements, disclosures, and holder rights. No category is selected here.

## 2. Balance-sheet identity
For an issuer that owes redemption:

**Assets = Liabilities + Equity**

A reserve coverage ratio may be defined as:

**Coverage = Eligible Reserve Assets at conservative valuation / Outstanding Redeemable Liabilities**

A ratio at or above 1.0 is necessary for full asset coverage under the chosen valuation method, but it does not prove liquidity, legal availability, absence of encumbrances, or operational ability to pay. Haircuts, settlement delays, legal restrictions, and concentration must be modelled separately.

## 3. Liquidity is not solvency
- Solvency asks whether asset value exceeds liabilities under a defined valuation basis.
- Liquidity asks whether assets can be converted into settlement funds in time to meet obligations.

A solvent entity can fail through a liquidity run. A liquid entity can still be insolvent. Reporting must show both dimensions across defined time horizons.

## 4. Issuance control
If the final model includes redeemable liabilities, issuance should be constrained by cleared receipt of eligible assets and completed reconciliation.

**New issuance must not exceed verified net eligible funding.**

The operational definition must deduct fees, unsettled transfers, encumbrances, valuation haircuts, and reserve shortfalls. No issuance against expected deposits or unconfirmed collateral should be permitted in the conservative baseline.

## 5. Reserve eligibility
Assess every proposed asset for credit quality, market and duration risk, stressed liquidity, currency and jurisdiction mismatch, custody and legal title, liens and insolvency remoteness, settlement dependencies, valuation frequency, and concentration by issuer, custodian, instrument, and jurisdiction.

No asset allocation is approved. Cash equivalents are not automatically risk-free; bank deposits expose the system to bank, jurisdiction, and access risk.

## 6. Baseline exclusions
Do not assume fractional reserves, maturity transformation, rehypothecation, guaranteed yield, implicit state support, or perpetual market liquidity. Any later proposal to introduce such features requires separate legal and prudential review.

## 7. Required model outputs
The eventual model must publish outstanding units; gross and eligible reserves; haircuts; coverage; unencumbered same-day liquidity; maturity ladder; concentration; realised and unrealised gains/losses; fees; redemption queue; and reconciliation exceptions. Definitions and timestamps must be reproducible.

## 8. Blocking questions
1. What enforceable legal claim, if any, does a holder possess?
2. Who is the obligor and in which jurisdiction?
3. Is redemption mandatory, discretionary, or unavailable?
4. What is the value objective and who maintains it?
5. Which assets qualify and who holds legal title?
6. How are insolvency, resolution, and shortfall allocated?
7. What capital and liquidity buffers are required?

Until these questions are answered, selecting a supply cap, peg, reserve percentage, or redemption fee would be false precision.
