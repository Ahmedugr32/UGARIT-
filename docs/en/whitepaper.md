# UGARIT (UGR)
## Institutional Whitepaper - Version 1.0
### Proposal for a hybrid, regulated digital payment and settlement infrastructure

**Date:** 21 December 2026  
**Document status:** Institutional design proposal for preliminary consultation with public authorities and independent experts  
**Project name:** UGARIT  
**Proposed unit symbol:** UGR

---

> **Legal-status notice:** This paper is a design proposal. It is not a licence, regulatory approval, legal opinion, application dossier complete for any particular jurisdiction, or offer to the public. As of this document date, no licensed issuer, reserve pool, custody account, central-bank or governmental approval, or verified banking partnership has been established. UGR must not be issued, sold, publicly accepted, or described as guaranteed before the launch jurisdiction and reference currency are selected, the legal issuer is established, all required permissions are obtained, and the reserve and operating arrangements are independently verified.

## Executive statement

UGARIT proposes a private digital payment and settlement instrument, not sovereign money and not a central bank digital currency. The design is a redeemable digital unit denominated in one official reference currency to be selected before licensing. It is fully reserve-backed, with legal and operational segregation of holder assets, no lending or leverage against reserves, no rehypothecation, and issuance only after funds have been finally received and reconciled.

The model deliberately avoids an algorithmic peg that attempts to stabilise price through market incentives, fractional reserves, or short-term borrowing to fund longer-term assets. The core rule is that every UGR unit must correspond to a defined monetary liability and verifiable eligible reserves, while holder rights must be enforceable under the selected local law.

For the initial pilot, the proposed reserve would consist solely of cash and on-demand balances denominated in the reference currency, held at a central bank where legally accessible or at regulated, supervised banking institutions. Exposures should be diversified across independent banking groups. Treasury bills or other investment assets are excluded from the initial pilot reserve and may be considered later only with legal permission, regulatory approval where required, and independent evidence that liquidity and redemption capacity remain sound under stress.

UGARIT does not claim to prevent financial crises. Full reserves do not eliminate custodian-bank failure, legal restrictions, cyber incidents, loss of confidence, or payment-network outages. The proposal instead imposes constraints intended to reduce shock amplification: no fractional reserve, no credit creation from holder assets, no maturity transformation, transparent reconciliation and assurance, stress testing, and an orderly wind-down plan.

## Contents

1. Identity, purpose, and scope  
2. Problem statement  
3. Legal nature of UGR and holder rights  
4. Monetary model and issuance rules  
5. Reserves, custody, and segregation  
6. Redemption, liquidity, and crisis management  
7. Accounting, disclosure, and assurance  
8. Governance and separation of powers  
9. Technology architecture and interoperability  
10. Compliance, financial crime prevention, and privacy  
11. User protection and market integrity  
12. Legal framework and licensing path  
13. Business model and operational sustainability  
14. Implementation phases and decision gates  
15. Risk register and stress tests  
16. No-launch criteria, recovery, and exit  
17. Performance and supervisory indicators  
18. Decisions required before formal application  
Appendices: equations, illustrative balance-sheet example, glossary, regulatory meeting checklist, and references.

## 1. Identity, purpose, and scope

### 1.1 Name and symbol

The approved project name in this specification is **UGARIT** and the proposed technical unit symbol is **UGR**. These are project identifiers only. Trademark, company-name, domain-name, and financial-symbol availability have not been established. A formal clearance search should be completed before commercial use.

### 1.2 Purpose

The purpose is to provide a digital payment and settlement layer that could, subject to authorisation, integrate with licensed financial institutions, payment providers, merchants, and technology platforms. The project is not intended to replace sovereign currency, monetary policy, or national payment systems, and it is not intended to create a shadow bank or parallel credit market.

### 1.3 What the project is - and is not

- **Proposed function:** a private, single-currency-denominated, fully backed digital payment instrument issued by a legal entity authorised or otherwise eligible under the selected jurisdiction.
- **Not sovereign money:** not legal tender, not a central bank digital currency, and not backed by a state guarantee.
- **Not an investment product:** not designed to provide yield, profit participation, or appreciation.
- **Not algorithmic:** no algorithmic stabilisation, fractional reserves, lending, or leverage in the base model.
- **Not authorised:** inclusion in this paper does not establish a licence or regulatory approval.

### 1.4 Initial scope

The initial scope is limited to payments, transfers, and settlement among eligible users and institutions. The first phase excludes lending, borrowing against UGR, leveraged trading, derivatives, yield farming, investment pools, and open integration with decentralised finance protocols. Any later exception requires separate legal and independent risk assessment and the required prior regulatory approval.

## 2. Problem statement

### 2.1 Risks addressed by the design

Digital payment and financial arrangements can face maturity mismatch, leverage, custody concentration, unclear customer rights in insolvency, insufficient liquidity under stress, weak reserve disclosure, conflicts between issuance and custody, and excessive dependency on technology or banking providers.

Digital infrastructure may improve transfer speed and reconciliation, but it can also accelerate runs, misinformation, and operational failures. Technology is not a substitute for regulation, governance, capital, and supervision.

### 2.2 Measurable design objectives

1. Define each unit's monetary obligation by reference to one official currency.
2. Ensure outstanding UGR never exceeds eligible funding actually received and reconciled.
3. Maintain eligible reserve coverage of at least 100% of redeemable liabilities under a published valuation methodology.
4. Legally and operationally segregate holder reserves from operating assets.
5. Provide holders with clear, enforceable redemption rights.
6. Prohibit lending, pledging, and rehypothecation of holder reserves.
7. Make issuance, redemption, and administrative changes auditable and subject to segregation of duties.
8. Establish recovery and orderly-exit plans before public funds are accepted.

### 2.3 What cannot be guaranteed

No system can guarantee that a crisis or loss will never occur. A 100% reserve ratio does not necessarily mean cash is immediately accessible; it does not guarantee the safety of a custodian bank, prevent legal freezes, or fix key loss, ledger failure, or confidence shocks. Claims such as “risk-free”, “crisis-proof”, or “cannot collapse” must not be used.

## 3. Legal nature of UGR and holder rights

### 3.1 Proposed classification

The intended function is a **private digital payment instrument redeemable at par**. The relevant authority and local counsel must determine whether the instrument is legally e-money, a payment token, an asset-referenced token, or another regulated category. A technical or marketing label does not decide legal classification.

### 3.2 Reference-value rule

One UGR is proposed to represent a nominal claim equal to one unit of a single official reference currency, represented here by **C**:

**1 UGR = 1 C**

No currency - including the US dollar or euro - is selected automatically. C must be chosen with regard to the issuer's jurisdiction, the banking and settlement arrangements available, target users, and the competent authority's requirements. The first issue must not combine several currencies in one reserve pool or claim to track a currency basket. A later series denominated in another currency would require separate reserves, accounts, and ledgers.

### 3.3 Holder claim

A launch condition is that the legal terms establish a clear right for a UGR holder to claim redemption from the issuer at par in currency C. The terms must specify direct redemption eligibility, verification requirements, settlement timelines, objections, and remediation. Local counsel must confirm that the claim is enforceable and that the reserve structure protects holders, to the extent permitted by local law, if the issuer becomes insolvent.

If an enforceable holder claim cannot be established, or the reserves cannot be legally insulated from the issuer's general creditors, the project must not launch as a stable redeemable instrument.

### 3.4 No sovereign guarantee

Redemption is an obligation of the issuer under the applicable terms and law, not a sovereign or central-bank guarantee. Logos, seals, or wording suggesting that a government or central bank issues or guarantees UGR must not be used unless express written approval exists.

## 4. Monetary model and issuance rules

### 4.1 Single-currency, fully prefunded model

The base model uses fully prefunded issuance, not credit creation. A unit may be issued only after funds have actually arrived in designated accounts, reached final settlement, and passed source-of-funds and legal checks. A transfer notice, expected deposit, uncleared cheque, or illiquid guarantee is not sufficient funding.

### 4.2 Issuance equation

Let:
- **S(t):** total outstanding UGR liabilities at time t.
- **R(t):** conservatively valued eligible reserves, excluding encumbered, inaccessible, or unverifiable assets.
- **CR(t):** reserve coverage ratio.

**CR(t) = R(t) / S(t)**

Design requirement: **CR(t) >= 1.00**. Eligible reserves must therefore be at least 100% of outstanding liabilities. This is a coverage ratio, not a yield or return.

The issuance limit is:

**New issuance <= net eligible funding finally received and added to reserves**

After deducting refunds, fees, unsettled transfers, legally restricted amounts, and any reserve shortfall. Units must not be issued against expected inflows, volatile cryptoassets, or uncollected collateral.

### 4.3 Redemption and cancellation

For a valid redemption, the system verifies the balance, identity, and compliance status; locks the units against double spending; cancels them on the ledger; and pays the holder from the reserve account through an authorised settlement channel. Cancelled units, extinguished liabilities, and actual payments must reconcile. Reserves must not be released before payment is completed or a legally defined payment obligation is recorded.

### 4.4 Supply

No fixed maximum supply is proposed at this stage. Supply should respond only to funded demand and completed redemptions. It must not expand through inflationary rewards or mining. Any pilot or aggregate cap must be approved by the competent authority and supported by capital, liquidity, and operational-capacity analysis.

### 4.5 Prohibited base-model practices

- Fractional reserves.
- Lending or rehypothecation of reserve assets.
- Short-term borrowing to fund longer-term assets.
- Using UGR as collateral for leverage issued by the operator or affiliates.
- Algorithmic supply expansion or contraction intended to defend market price outside the funding and redemption rule.
- Paying yield to UGR holders from reserve assets.
- Using holder reserves for payroll, marketing, operating expenses, or purchase of company assets.

## 5. Reserves, custody, and segregation

### 5.1 Initial pilot reserve policy

For the first controlled pilot, reserves should consist only of cash and on-demand balances denominated in currency C, held in designated accounts at a central bank where legally available, or at licensed and effectively supervised banks. Government securities, treasury bills, commercial paper, term deposits, cryptoassets, repos, loans, and derivatives are excluded from the initial pilot reserve.

This policy reduces market-price and maturity risk but does not remove bank-custody, sovereign, or asset-freeze risk. Banking balances must not be treated as risk-free.

### 5.2 Diversification and concentration

An initial internal design limit is proposed: exposure to one independent commercial banking group should not exceed 25% of total reserves. Central-bank balances may be treated separately if legally available. Any exception requires written regulatory approval and analysis of sovereign, legal, and operational risk. This is a proposed internal risk limit, not a universal legal rule; it must be calibrated to the issuer's size and eligible market infrastructure.

The issuer must maintain alternative custody arrangements and a tested transfer plan. Two accounts within the same banking group do not constitute independent counterparties.

### 5.3 Legal and operational segregation

Holder reserves must be separated from the issuer's own assets, operating cash, and shareholder capital. Custody contracts and the legal structure must prohibit pledging the reserves or using them as collateral for the issuer's debt, and must explain how assets are treated in insolvency or liquidation. Merely labelling an account “trust” or “safeguarding” is insufficient unless that status has enforceable effect under local law.

### 5.4 Operating capital

The issuer's operating capital must come from shareholders or other lawful financing sources separate from reserves. It must fund technology, staff, audit, compliance, insurance, continuity, and recovery costs under an independent budget and stress tests. Holder reserves must not be counted as issuer capital or used to absorb operating losses.

### 5.5 Future reserve assets

Treasury bills or other assets may be considered only after legal review, required regulatory approval, credit/market/liquidity/concentration analysis, proof of custody and title, and stress testing of liquidation under market pressure. Mentioning this possibility is not current approval to include such assets.

## 6. Redemption, liquidity, and crisis management

### 6.1 Redemption right

The redemption process must be published, understandable, and operationally testable. It must specify direct redemption eligibility, customer due diligence, beneficiary account requirements, working hours, operational limits, settlement time, and procedures for delayed or rejected requests. The base model proposes no issuer-imposed redemption fee. Any third-party costs must be legally permitted, disclosed in advance, and must not undermine par value.

The project must not advertise instant redemption under all conditions unless banking arrangements and stress tests demonstrate this capability. The issuer must not have unrestricted discretionary power to delay or cancel redemptions.

### 6.2 Solvency versus liquidity

Solvency asks whether legally available assets exceed liabilities under a known valuation basis. Liquidity asks whether those assets can be converted into settlement funds when obligations fall due. A solvent issuer can fail through lack of timely cash; a liquid issuer can still be insolvent after liabilities and losses are counted.

Reserve coverage alone is therefore insufficient. Reporting must also disclose liquidity by horizon, custody concentration, encumbered or restricted assets, settlement timing, and outstanding redemption requests.

### 6.3 Proposed liquidity stress tests

The design phase uses the following initial internal stress assumptions. They are not presented as legally binding international standards.

| Scenario | Test assumption | Proposed pass criterion |
|---|---|---|
| Rapid outflow | 20% of units redeemed within 24 hours | Meet the outflow from available liquidity without forced asset sales or commingling |
| Short stress | 50% redeemed within five business days | Complete payments within published timelines with no reserve deficit |
| Full run | 100% redeemed within 30 days | Execute an orderly redemption plan without assuming unlimited market liquidity or bailout funding |
| Custodian outage | Largest commercial banking group becomes inaccessible | Preserve records and transfer alternative balances under a tested plan |
| Payment outage | Main banking rail unavailable for several days | Preserve requests and ledger integrity, prevent duplicates, and inform users accurately |

Scenarios must be tested both individually and in combination. Results must show actual liquidity, completion times, haircuts, and common dependencies between institutions.

### 6.4 Emergency policy

Emergency powers must be narrow, published, and must not conceal reserve shortfalls. New issuance may be paused if reconciliation, reserve, or security failures are detected. Suspension or restriction of redemptions must not be a unilateral commercial decision; it may occur only as authorised by applicable law, a competent authority, or a defined statutory resolution process. Interventions must be logged and reported as required.

## 7. Accounting, disclosure, and assurance

### 7.1 Double records and reconciliation

A financial accounting ledger separate from the digital transfer record is required. At least daily reconciliation must compare outstanding UGR, booked liabilities, banking balances, issuance and redemption requests, pending transactions, fees, and settlement differences. The technical ledger must not be the sole source of financial truth.

### 7.2 Proposed disclosure baseline

- **Daily dashboard:** total outstanding UGR, total eligible reserves, coverage ratio, timestamp, and material pending transactions.
- **Monthly report:** reserve composition by asset and custodian, concentration, liquidity ladder, and supply-to-reserve reconciliation.
- **Periodic independent assurance:** sample testing of custody balances and liability reconciliation, with scope, limitations, and methodology disclosed.
- **Annual independent financial audit** under standards accepted in the selected jurisdiction.
- **Material incident disclosure:** to the authority and affected users within applicable legal timelines.

A limited-scope assurance statement must not be described as a full audit. Each report must identify its scope, date, provider, and qualifications.

### 7.3 Verifiability

An auditor and competent authority must be able to reproduce the coverage calculation from source data, rather than from marketing materials. Issuance, redemption, permission changes, and corrections must be retained for the period required by law.

## 8. Governance and separation of powers

### 8.1 Functional separation

As far as legally and operationally practicable, the following functions should be separated:
- issuer and party responsible for the redemption obligation;
- reserve owner and manager;
- bank custodian(s);
- technology operator;
- compliance and financial-crime function;
- risk management and independent risk committee;
- internal audit and external audit;
- board and user-complaint function.

The same person or unit must not approve issuance, transfer reserves, and review those transactions. Material administrative powers require multiple independent approvals, permanent logs, and post-action review.

### 8.2 Board and committees

A board should include financial, legal, technology, risk, and compliance expertise, supported by independent risk and audit committees. Beneficial ownership, related parties, conflicts, compensation, and incentives must be disclosed. Monetary policy and holder-right changes should not be controlled solely by token-holder voting.

### 8.3 Change management

Every material change requires a documented proposal, financial/legal/security impact assessment, independent review, notices where required, approval under defined authority, rollback plan, and execution record. No single party should silently change supply or redemption terms.

## 9. Technology architecture and interoperability

### 9.1 Permissioned hybrid design

The initial design proposes a permissioned distributed ledger or equivalent distributed-record architecture, with identifiable validators and auditable state changes. Independent validation nodes should participate. Public disclosures may include aggregate data and suitable proofs without exposing personal information or bank-account details.

The system is not fully decentralised: the issuer remains legally accountable, while compliance, custody, and redemption depend on regulated off-ledger entities. The model is therefore **hybrid**: distributed technical verification combined with a clear legal obligor and institutional accountability.

### 9.2 Technology decisions left open

No specific network, consensus algorithm, programming language, smart-contract platform, or cloud provider is selected in this paper. Selection requires documented comparison of security, privacy, performance, cost, legal flexibility, and interoperability, followed by independent review. A public-chain token is not required in the first phase.

### 9.3 Settlement finality

The rules must distinguish technical acceptance, confirmation, technical finality, and legal discharge of an obligation. They must define when a transfer becomes final and how errors, fraud, court orders, sanctions, and disputes are handled without silently rewriting history. Any corrective event must be new, reasoned, authorised, signed, and auditable.

### 9.4 Security and resilience

Requirements include least privilege, multi-party approval for sensitive operations, secure signing-key management, software supply-chain review, independent penetration tests, vulnerability management, tested backups and recovery, incident response, tamper-resistant logs where feasible, and periodic resilience exercises. A one-time security audit cannot guarantee ongoing safety.

### 9.5 Interoperability

Connections to banks, payment rails, and external systems must use documented interfaces, contracts, reconciliation, and monitoring. Bridges, oracles, identity providers, and cloud services are separate risk sources. Open integration with lending and derivative protocols is excluded from the pilot.

## 10. Compliance, financial crime prevention, and privacy

### 10.1 Functional compliance principle

Activities should be regulated according to their substance, not their chosen label. The project adopts “same activity, same risk, same proportionate regulation” as a design principle while recognising that each authority defines its own remit.

### 10.2 AML/CFT/CPF

Before operation, the issuer must implement a risk-based programme for customer and beneficial-owner identification, sanctions screening, transaction monitoring, recordkeeping, suspicious-activity reporting, country and counterparty risk, and controls for hosted and unhosted wallets as required by law. Where the FATF Travel Rule applies, originator and beneficiary information must be accurate, secure, and transmissible to authorised counterparties.

Screening and freezing tools must not be used without a legal or contractual basis. A process to correct errors and challenge decisions must exist within legal limits.

### 10.3 Privacy

UGARIT should minimise data, define purpose and retention, restrict access, separate identity data from transaction records where feasible, encrypt data in transit and at rest, and log access. Reserve transparency does not require publishing users' identities or individual balances.

### 10.4 Service providers

Custodians, cloud providers, identity services, analytics vendors, fraud controls, and security providers must be assessed under a third-party risk framework. Contracts must address data location, audit rights, incident notifications, continuity, and exit/portability.

## 11. User protection and market integrity

Before use, customers must receive clear disclosure of UGR's nature, rights, loss-of-access risks, timelines, fees, issuer responsibility, reserve custody, complaints process, and applicable authorities. Marketing must not promise profit, price appreciation, or guaranteed yield.

Fees must be published and applied consistently under applicable law. Users should receive transaction notices and have access to procedures for erroneous or fraudulent payments. Platform and wallet-provider responsibilities must be clear. UGR must not be marketed as a speculative investment opportunity.

## 12. Legal framework and licensing path

### 12.1 No global licence

Classification varies by jurisdiction and depends on the obligation, issuer, holder rights, distribution, custody, and transfer activity. This paper does not create an exemption or authorise cross-border activity. The issuer's home jurisdiction and target market must be selected before a formal application.

### 12.2 Activity classification

Local counsel must assess whether activities constitute e-money issuance, payment services, money remittance, payment-system operation, custody, securities issuance, collective investment, deposit-taking, or virtual-asset services. Insolvency, client-asset protection, privacy, tax, sanctions, outsourcing, and competition law must also be assessed.

### 12.3 EU MiCA as a comparator, not a project licence

Under Regulation (EU) 2023/1114 (MiCA), requirements differ by token classification. As a general rule, an e-money-token issuer must be authorised as a credit institution or electronic money institution, and must notify and publish a crypto-asset white paper under the relevant provisions. Article 49 establishes a holder claim and par redemption requirements for e-money tokens. Asset-referenced tokens are subject to reserve and segregation requirements, including Article 36, and redemption requirements including Article 39. UGR cannot assume its classification or apply one category's rules to another.

### 12.4 United States position at the end of 2026

The GENIUS Act was enacted in the United States on 18 July 2025. The OCC announced that its final rule for entities under its jurisdiction becomes effective on **18 January 2027**, and on 14 December 2026 announced that it was accepting licence applications and waiver requests. As this paper is dated 21 December 2026, the effective date is still 28 days in the future. Any UGR activity targeting the United States must not begin without specialist legal advice and satisfaction of the permitted-issuer and related requirements.

### 12.5 International reference principles

The design draws on the Financial Stability Board's recommendations for comprehensive, proportionate regulation and supervision of cryptoasset activities and stablecoin arrangements; CPMI-IOSCO Principles for Financial Market Infrastructures where settlement functions fall within scope; and FATF standards concerning virtual-asset service providers and the specific risks of stablecoins and unhosted wallets. These are reference standards, not a licence or replacement for national law.

### 12.6 Proposed licensing package

Depending on the authority's requirements, the package should include a detailed business plan, ownership and beneficial-ownership structure, management biographies, legal opinions, product and holder-rights description, reserve and custody policy, issuance/redemption processes, capital and liquidity analysis, risk management, AML and sanctions programme, cybersecurity, outsourcing, continuity and recovery plans, consumer protection, audit arrangements, and orderly wind-down plan.

## 13. Business model and operational sustainability

The project should not depend on UGR price appreciation, speculation, or investment of customer reserves. Revenue should come from disclosed and proportionate service fees, such as institutional processing, integration, or settlement services, and clearly described commercial subscriptions. Holders receive no yield, and reserves do not fund operating expenses.

A separate budget must cover regulatory capital, compliance, staff, audit, insurance, infrastructure, continuity, fraud prevention, and customer support. Sustainability must be tested under lower transaction volumes and lower fee income; it must not assume rapid supply growth.

## 14. Implementation phases and decision gates

| Phase | Deliverables | Gate to proceed |
|---|---|---|
| 0 - Jurisdiction selection | Choose issuer country and currency C; preliminary activity classification | Preliminary legal opinion and no fundamental legal blocker |
| 1 - Pre-licensing | Proposed legal entity, ownership, product pack, documented regulatory engagement | Written, clear licensing path or preliminary approval where applicable |
| 2 - Design and controls | Custody contracts, accounting ledger, risk model, technology design, privacy review | Independent legal and security control readiness |
| 3 - Closed testing | No-public-funds environment, then limited pilot if authorised | Passing stress tests and written permission |
| 4 - Limited launch | Supply, user, and transaction caps set by the authority | Independent reports and no material breach |
| 5 - Controlled expansion | Additional partners, markets, or reserve assets only under approved changes | Periodic review and prior approval for material changes |

UGARIT must not progress automatically from one phase to the next. The authority may reject, suspend, or limit any phase.

## 15. Risk register and stress testing

| Risk | Potential impact | Primary control | Early-warning signal |
|---|---|---|---|
| Reserve deficit | Inability to redeem | Prefunded issuance and daily reconciliation | Coverage below 100% or unexplained break |
| Custodian failure | Inaccessible reserves | Diversified custody, legal segregation, transfer plan | Deteriorating custodian condition or withdrawal limits |
| Liquidity run | Growing redemption queue | Liquidity ladder and stress-tested redemption plan | Net outflows exceed stress thresholds |
| Key compromise | Unauthorised issuance or transfer | Multi-party key controls and penetration tests | Abnormal access or signing activity |
| Ledger failure | Duplicate or lost entries | Independent replicas and accounting reconciliation | Ledger-to-book mismatch |
| Legal risk | Prohibition or asset freeze | Local legal opinion and prior licence | Regulatory notice or legal change |
| Financial crime | Sanctions and legal liability | Risk-based AML/CFT programme | Unresolved alerts or failed due diligence |
| Provider concentration | Service interruption | Multiple providers and exit plan | Concentration-limit breach |
| Governance failure | Abuse of powers | Segregation of duties and independent audit | Privilege escalation or undisclosed conflict |

Reverse stress tests must identify the point at which performance of obligations becomes impossible. Every test must document assumptions, methodology, results, and limitations. A simulation is not a guarantee of future performance.

## 16. No-launch criteria, recovery, and exit

Launch must be blocked, or new issuance stopped, if any of the following occurs:
1. The issuer or holder rights are legally unclear.
2. Required licence, exemption, or written legal basis is absent.
3. Reserve segregation and insolvency protection cannot be demonstrated.
4. Coverage falls below 100% or a financial break remains unexplained.
5. Available liquidity is insufficient for approved stress tests.
6. The arrangement depends materially on one custodian or provider without an effective alternative.
7. Critical cyber vulnerabilities remain or recovery tests fail.
8. AML/CFT or privacy controls are materially deficient.
9. Independent assurance is missing or records cannot be reconciled.

The exit plan must cover issuance cessation, preservation of records and keys, notifications to authorities and users, payment priorities under law, cancellation of redeemed units, settlement of obligations, complaint handling, and lawful transfer of reserves and records. Reserves must not be used to pay shareholders' losses or issuer wind-down costs unless expressly authorised by law and only after holder rights are protected.

## 17. Performance and supervisory indicators

Core indicators should include reserve coverage and composition; same-day cash and liquidity at one-, five-, and 30-day horizons; custody concentration; issuance and redemption volumes and delayed requests; reconciliation breaks; transaction confirmation and finality times; failed settlements; cyber incidents and open vulnerabilities; complaints and resolution rates; AML alerts and remediation quality; and operating-capital runway.

Not all numerical thresholds can be finalised before the jurisdiction, issuer, and scale are chosen. Competent authorities set binding limits; management must disclose internal risk thresholds and their rationale.

## 18. Decisions required before formal application

Despite the defined operating model, a formal application cannot be completed without:

1. **Issuer jurisdiction:** determines the regulator, issuance law, and reserve protections.
2. **Reference currency C:** must be selected in light of the jurisdiction, eligible accounts, and authority requirements.
3. **Legal issuer:** entity name, ownership, management, capital, and domicile.
4. **Custody structure:** eligible banks, contracts, legal title, and insolvency treatment.
5. **Target users and markets:** retail, corporate, institutional, or remittance; and permitted/prohibited countries.
6. **Pilot limits:** user count, issuance ceiling, and transaction limits approved by the authority.
7. **Final technology:** selected after comparative analysis, audit, and interoperability tests.
8. **Final legal terms:** redemption, complaints, privacy, lawful freezes, and insolvency treatment.

These are foundational requirements, not gaps to hide in a presentation. Assigning a specific currency or claiming a banking partner or licence before those decisions are complete would be misleading.

## Conclusion

UGARIT proposes a private digital payment and settlement instrument based on one UGR equalling one unit of one official reference currency, with full reserve backing, legal segregation, no leverage or lending from holder reserves, par redemption, auditable records, separation of powers, and jurisdiction-specific regulatory oversight.

The project's value does not lie in claiming it will prevent another financial crisis. It lies in designing against known crisis amplifiers: fractional reserves, maturity mismatch, rehypothecation, conflicts between issuer and custodian, weak disclosure, and uncertain redemption. Counterparty, liquidity, operational, cyber, and legal risks remain and must be actively managed and disclosed.

The request to a competent authority should not be for symbolic approval of the name or ticker. It should be for an assessment of the legal, economic, and operational model and guidance on a licensing or supervised-pilot pathway with safeguards for users and financial stability.

---

# Appendix A - Core accounting equations

**Reserve coverage:** `CR = Eligible Reserves / Outstanding UGR Liabilities`  
UGARIT design requirement: `CR >= 1.00`.

**Issuance limit:** `New UGR Issuance <= Cleared Eligible Funding - Refunds - Unavailable Amounts`.

**Outstanding supply:** `Outstanding UGR = Cumulative Valid Issuance - Cumulative Completed Redemptions`.

**Capital separation:** `Issuer Operating Capital != Holder Reserve Assets`.

# Appendix B - Illustrative, non-predictive example

For accounting illustration only, assume 10,000,000 UGR outstanding and currency C as the reference unit. Eligible reserves must be at least 10,000,000 C. If eligible accessible balances are only 9,950,000 C, coverage is 99.5% and the issuance rule is breached. New issuance must stop immediately while the shortfall is investigated and reported under law and the recovery plan. The gap must not be filled by issuing new units or double-counting shareholder capital.

If holders request redemption of 2,000,000 UGR, 2,000,000 C of payable liquidity must be available within the published timelines. Units must be cancelled and payment reconciled to the ledger and accounts. This example does not forecast demand or market size.

# Appendix C - Short glossary

- **Issuer:** legal entity responsible for the UGR redemption obligation.
- **Reference currency C:** the single official currency defining the redemption claim.
- **Eligible reserves:** assets meeting eligibility, ownership, liquidity, segregation, and valuation rules.
- **Coverage ratio:** eligible reserve value divided by outstanding liabilities.
- **Par redemption:** exchange of one UGR for one unit of C under enforceable terms.
- **Legal segregation:** enforceable arrangement intended to protect reserves from the issuer's general creditors under applicable law.
- **Operational segregation:** actual separation of accounts, books, staff, permissions, and processes.
- **Settlement finality:** point at which a transfer is final under system rules and law.
- **Stress test:** severe scenario analysis of the system's ability to meet obligations and continue or exit orderly.

# Appendix D - Regulatory meeting checklist

1. Is UGR classified as e-money, a payment token, or another category?
2. Which entity may issue it, and what authorisation is required?
3. What capital, liquidity, governance, and insurance requirements apply?
4. Which assets are eligible reserves and how must they be segregated?
5. Is central-bank or commercial-bank custody permitted and what concentration limits apply?
6. What are holder rights in redemption, insolvency, and liquidation?
7. What audit and recurring disclosure requirements apply?
8. What rules apply to unhosted wallets, transaction monitoring, and the Travel Rule?
9. Does operating the ledger or settlement function require separate FMI authorisation?
10. What conditions apply to a limited pilot or regulatory sandbox?
11. What data-protection, localisation, and incident-reporting rules apply?
12. What marketing and cross-border distribution restrictions apply?

# Regulatory and technical references

1. Financial Stability Board (FSB), *High-level Recommendations for the Regulation, Supervision and Oversight of Global Stablecoin Arrangements: Final Report*, 17 July 2023. https://www.fsb.org/2023/07/high-level-recommendations-for-the-regulation-supervision-and-oversight-of-global-stablecoin-arrangements-final-report/
2. Financial Stability Board (FSB), *Global Regulatory Framework for Crypto-asset Activities*, 17 July 2023. https://www.fsb.org/2023/07/fsb-global-regulatory-framework-for-crypto-asset-activities/
3. CPMI-IOSCO, *Application of the Principles for Financial Market Infrastructures to stablecoin arrangements (final version)*, 13 July 2022. https://www.bis.org/publications/application-principles-financial-market-infrastructures-stablecoin-arrangements-final-version
4. Regulation (EU) 2023/1114 on Markets in Crypto-assets (MiCA), especially Articles 36-39 and 48-50. https://eur-lex.europa.eu/eli/reg/2023/1114/oj/eng
5. European Securities and Markets Authority (ESMA), MiCA Article 48 and Article 39 interactive single rulebook. https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mica/article-48-requirements-offer-public-or
6. Financial Action Task Force (FATF), *Targeted report on Stablecoins and Unhosted Wallets - Peer-to-Peer Transactions*, 2026. https://www.fatf-gafi.org/en/publications/Virtualassets/targeted-report-stablecoins-unhosted-wallets.html
7. Office of the Comptroller of the Currency (OCC), *GENIUS Act Regulations: Final Rule*, 21 October 2026; effective 18 January 2027. https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html
8. Office of the Comptroller of the Currency (OCC), *GENIUS Act: OCC Signals Readiness to Accept Applications and Waiver Requests*, 14 December 2026. https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-65.html
9. Bank for International Settlements (BIS), *Annual Economic Report 2026*, discussion of stablecoin design and the monetary and financial system. https://www.bis.org/publications/aer-2026.htm

**Reference note:** These sources are regulatory and technical benchmarks. Their inclusion does not mean that any listed authority reviewed or approved UGARIT. Legal analysis must be updated after the issuer's jurisdiction is selected because laws and implementing rules change.

---

## 19. Reference operating diagrams

The accompanying diagram atlas explains how requests, funds, liabilities, technical records, and supervisory decisions move between users, the issuer, reserve custodians, validators, independent assurance, and the competent authority. These are operating specifications, not decorative illustrations.

**Diagram index:** [Complete visual atlas — 10 diagrams](../diagrams/00-diagram-atlas.md)

- [System context and trust boundaries](../diagrams/01-system-context.md)
- [Issuance lifecycle](../diagrams/02-issuance-lifecycle.md)
- [Redemption lifecycle and failed-payment paths](../diagrams/03-redemption-lifecycle.md)
- [Transfer and settlement sequence](../diagrams/04-transfer-settlement.md)
- [Reserve accounting and daily reconciliation](../diagrams/05-reserve-accounting.md)
- [Governance and separation of powers](../diagrams/06-governance-controls.md)
- [Compliance and privacy architecture](../diagrams/07-compliance-privacy.md)
- [Stress response and orderly wind-down](../diagrams/08-stress-recovery.md)
- [Regulatory launch gates](../diagrams/09-regulatory-gates.md)
- [System states and trust boundaries](../diagrams/10-system-state-model.md)

The diagrams distinguish a **UGR transfer between holders**, which changes recorded ownership, from **redemption into reference currency C**, which requires a separate bank/payment-rail payout and final reconciliation. They also make explicit that minting follows receipt of eligible cleared funds and that issuance, custody, validation, and assurance are separate responsibilities.
