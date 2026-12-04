# ToumPay — DESIGN.md

ToumPay (HolistiCX Pay) lets businesses take and send payments. Users must trust every figure. Every screen follows the Tessera design system (https://claude.ai/artifact/RNTQraMgJ5NaHJmJGBAnEt). Never write a hex value in a component.

## Context: Money

| Setting | Choice |
|---|---|
| Ground | Light by default |
| Density | Comfortable for customers (`row-comfortable`, `control-md`); Compact for back-office reconciliation |
| Display face | `display` for the balance and key amounts (`kpi` style), `sans` elsewhere |
| Data face | `mono` for references, IBANs and transaction IDs |
| Voice layer | Marker: `voice-soft` only for an assistant or fraud hint |
| Motion | State changes only |

## Brand

The HolistiCX Pay logo is in Tessera's *Logos* group (`holisticx-pay.svg`, `holisticx-pay-white.svg` on dark). Brand colour follows the HolistiCX default skin; a client tenant brings its own colour through the white-label rules.

## Rules for this product

- Amounts are the hero: tabular figures, the currency code beside the amount (`1 250,00 MAD`), decimals always shown.
- Credit or debit never by colour alone: a debit carries a minus sign and a word ("Débit").
- One primary action per screen (`brand`, `radius-pill`). Pay, refund and payout open a review step that repeats amount, recipient and fee before the confirm button.
- Status in words with semantic colours: "Payé" (`positive`), "En attente" (`caution`), "Refusé" (`critical`).
- No atmospheric gradients in the product: they hurt figure legibility.

## Screens that define ToumPay

1. Balance: first level shows the available balance (`kpi`), today's incoming and outgoing, and the next payout.
2. Transactions: a table with date, counterpart, reference in `mono`, amount right-aligned; a row opens the detail and its timeline.
3. Send money: amount, recipient, fee, then the review step.
4. Payouts and reconciliation: Compact density, matched / unmatched counts with the list behind each.
5. Disputes: each case with its deadline and the documents asked for.
