# 04 — UGR transfer and settlement sequence

## What happens when UGR moves between holders

An internal UGR transfer generally changes who holds the claim. It does not itself move fiat cash between reserve banks. This distinction prevents the transaction ledger from being confused with the reserve ledger.

```mermaid
sequenceDiagram
  autonumber
  actor Sender as Sender
  participant App as Approved channel
  participant Risk as Compliance and policy engine
  participant Ledger as UGR transaction ledger
  participant V as Independent validators
  participant Books as Issuer liability sub-ledger
  actor Receiver as Receiver
  Sender->>App: Submit transfer request
  App->>Risk: Identity, limits, sanctions and fraud checks
  Risk-->>App: Pass / hold / reject
  alt Rejected or held
    App-->>Sender: Status and review reference
  else Cleared
    App->>Ledger: Submit signed transfer
    Ledger->>V: Validate signatures, balance and rules
    V-->>Ledger: Quorum / validation result
    Ledger->>Ledger: Commit transfer and finality event
    Ledger->>Books: Emit auditable ownership / liability event
    Books->>Books: Reconcile total units; aggregate liability unchanged
    Ledger-->>App: Finality proof / transaction ID
    App-->>Receiver: Notify credited UGR
    App-->>Sender: Receipt and final status
  end
```

## Settlement layers

| Layer | What settles | What it does not mean |
|---|---|---|
| Ledger transfer | Change in recorded UGR holder | Not a bank transfer of reserve cash |
| Legal finality | Contractual/legal effect under applicable law | Not a substitute for statutory settlement law |
| Fiat redemption | UGR is exchanged for currency C via bank/payment rail | Not complete until payout and reconciliation are confirmed |

## Finality controls

The system must publish confirmation rules, quorum requirements, outage behaviour, correction authority, and the point at which a transfer is legally final. A reversal or correction must be a separately authorised, logged event; the record must not be silently rewritten.
