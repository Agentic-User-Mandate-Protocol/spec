# UCP and AP2 Binding

UCP and AP2 own checkout, payment, cart, order, and AP2 Checkout and Payment
Mandate semantics.
AUMP composes with them as an upstream representation mandate.

## Placement

UCP payloads SHOULD reference an AUMP mandate in the protocol metadata envelope:

```json
{
  "meta": {
    "ucp-agent": {
      "profile": "https://platform.example/profiles/shopping-agent.json"
    },
    "aump": {
      "mandate_id": "aump_mnd_shop_001",
      "mandate_hash": "sha256-example",
      "version": "0.1.0"
    }
  },
  "checkout": {
    "id": "checkout_123",
    "status": "incomplete"
  }
}
```

For UCP over MCP, this is the UCP `arguments.meta` object, not MCP request
`params._meta`. For UCP over A2A, the same AUMP reference SHOULD be carried in
extension-scoped A2A metadata and any UCP data part SHOULD avoid duplicating
private mandate fields.

The full private AUMP mandate SHOULD NOT be sent to merchants, PSPs, networks,
or credential providers unless disclosure policy explicitly allows it.

## AP2 Relationship

This section targets the Agent Payments Protocol (AP2) version 0.2, released
2026-04-28. It was checked against the AP2 repository at commit `e1ea56d` and
<https://ap2-protocol.org/ap2/specification/> on 2026-12-13. AP2 0.2 replaced
the version 0.1 intent, cart and payment mandates with two mandate types:

- the **Checkout Mandate** (`vct` `mandate.checkout.1` closed,
  `mandate.checkout.open.1` open), verified by the merchant and bound to the
  merchant-signed checkout through `checkout_hash`;
- the **Payment Mandate** (`vct` `mandate.payment.1` closed,
  `mandate.payment.open.1` open), verified by the credential provider, the
  network and the merchant payment processor, and bound to the same checkout.

AP2 mandates prove transaction authorization. AUMP proves upstream
representation authority and preference constraints. MCP and A2A stay the
connection layer that carries the AUMP evaluation and the AP2 messages.
AUMP fields MUST NOT be placed under AP2's `ap2` object or inside AP2 mandate
content. AP2's namespace is reserved for AP2 merchant authorization, checkout
mandates, payment mandates, and AP2-defined error semantics.

### Handoff Sequence

Where the store supports AP2 0.2, the payment steps hand off to it:

```text
AUMP mandate
  -> AUMP evaluate_action (create_ap2_checkout_mandate, create_ap2_payment_mandate)
  -> AP2 Checkout Mandate + Payment Mandate, bound to one merchant-signed checkout
  -> AP2 Checkout Receipt + Payment Receipt
  -> AUMP evidence
```

The AP2 mode follows the AUMP authority:

| AUMP mandate | AP2 mode | What the user signs |
| --- | --- | --- |
| `supervised`, or `requires_trusted_ui_for_commitment: true` | Human Present (direct) | The closed Checkout and Payment Mandates, on a Trusted Surface |
| `delegated` with `requires_trusted_ui_for_commitment: false` | Human Not Present (autonomous) | Open Checkout and Payment Mandates, once; the agent then signs closed mandates with its key |
| `advisory` | none | Nothing: an advisory mandate cannot reach the AP2 handoff |

Evaluators MUST treat `create_ap2_checkout_mandate` and
`create_ap2_payment_mandate` as commitment actions. The agent MUST evaluate
the AUMP action before it creates or presents either closed mandate. If AUMP
returns `requires_escalation`, the agent MUST complete trusted user review
before creating or submitting the AP2 mandate. A store without AP2 support
keeps the UCP checkout path below, with trusted review at checkout.

### What Maps to AP2 0.2

When the agent requests open mandates, it SHOULD derive their constraints from
the AUMP mandate as follows. Only these rules have an AP2 0.2 counterpart:

| AUMP rule | AP2 0.2 constraint or claim |
| --- | --- |
| `authority.budget.currency` and `max_total_minor`, per order | `payment.amount_range` with `currency` and `max` (integer minor units) |
| `budget.reset_interval: never`, the lifetime cap | `payment.budget` together with `payment.agent_recurrence` |
| `purpose.allowed_counterparties`, when they name merchants | `checkout.allowed_merchants` and `payment.allowed_payees` |
| The items the agent may buy, resolved to merchant item IDs | `checkout.line_items` |
| `expires_at` | `exp` on each open mandate, no later than `expires_at` |

AP2 verifiers MUST treat unknown constraints as failing, so the agent MUST
NOT add AUMP-specific constraint types to AP2 mandates.

### What Stays Enforced by AUMP

AP2 0.2 has no counterpart for the rules below, so the AUMP side MUST keep
enforcing them before every AP2 handoff. The evaluator checks the caps, the
interval budget, disclosure and escalation from `evaluate_action`; the
runtime MUST supply the complete spending history and enforce counterparty
and category scope and revocation itself, because the evaluator does not check
them:

- `max_item_minor` and `max_shipping_minor`: `checkout.line_items`
  constrains item IDs and quantities, not prices;
- `reset_interval` values other than `never`: `payment.budget` is
  cumulative over the open mandate's whole life and never resets, and
  `payment.agent_recurrence.frequency` spaces occurrences without resetting a
  balance. An agent MAY approximate an interval cap by requesting a new open
  Payment Mandate for each interval, with `exp` at the interval end and
  `payment.budget` set to that interval's cap; AUMP still checks the
  interval spending;
- `purpose.excluded_counterparties` and `allowed_categories`: AP2 has
  allow lists of merchants and item IDs only;
- negotiation, disclosure and escalation policy, including protected fields
  and recipient-scoped disclosure rules. AP2 selective disclosure decides
  which mandate claims a verifier sees; it does not decide what the agent may
  say during negotiation;
- revocation of the AUMP mandate. AP2 0.2 defines no revocation of open
  mandates; the agent MUST stop presenting AP2 mandates derived from a revoked
  AUMP mandate;
- evidence for negotiation and escalation, which AP2 receipts do not cover.

### AP2 Rules the Agent Must Respect

- An open Checkout Mandate cannot be split across several checkouts.
- In the autonomous mode, the agent MUST NOT present another open Checkout or
  Payment Mandate until it holds a rejection receipt for the previous one.
- The agent MUST present only the disclosures from the open mandates needed to
  evaluate the closed ones, which also serves AUMP disclosure policy.
- An `unresolved_constraint` receipt error SHOULD be treated as the AUMP
  escalation condition `ap2_unresolved_constraint`: the agent falls back to
  the Human Present mode with trusted user review.

### Uncertain in AP2 0.2

- `payment.budget.max` is typed `number` and its example shows
  `1000.00`, while `payment.amount_range` and `payment_amount` use integer
  minor units. Until AP2 settles the unit, the agent SHOULD confirm with the
  verifier before mapping a lifetime cap to `payment.budget`.
- How a verifier tracks successive closed Payment Mandates against one open
  mandate for `payment.budget` is left to the verifier.

### Handoff Check

Before presenting AP2 mandates, an AUMP runtime SHOULD check the decoded
mandate content it is about to send. The conformance suite calls this bridge
type `ap2_mandates`:

```json
{
  "aump": {
    "mandate_id": "aump_mnd_shop_ap2_001",
    "mandate_hash": "sha256-example",
    "version": "0.1.0"
  },
  "ap2_version": "0.2",
  "mandates": [
    {
      "vct": "mandate.checkout.1",
      "checkout_jwt": "eyJ...",
      "checkout_hash": "NivWhuqfzcvZNapvIEJ2-3tsdQLkiuIcye2g46WVgX8"
    },
    {
      "vct": "mandate.payment.1",
      "transaction_id": "NivWhuqfzcvZNapvIEJ2-3tsdQLkiuIcye2g46WVgX8",
      "payee": { "id": "merchant_1", "name": "Demo Merchant" },
      "payment_amount": { "amount": 14500, "currency": "USD" },
      "payment_instrument": { "id": "stub", "type": "card" }
    }
  ]
}
```

The check passes when:

- `aump` carries `mandate_id`, `mandate_hash` and `version`, and no
  full `mandate`;
- `ap2_version` is `0.2` and `mandates` is a non-empty array;
- every mandate has one of the four AP2 0.2 `vct` values and the claims AP2
  0.2 requires for it: `checkout_jwt` and `checkout_hash` for
  `mandate.checkout.1`; `transaction_id`, `payee`, `payment_amount` and
  `payment_instrument` for `mandate.payment.1`; `constraints` and
  `cnf` for the open types;
- no mandate carries an `aump` claim;
- every open mandate uses only the AP2 0.2 constraint types for its kind and
  includes the one AP2 requires: `checkout.line_items` for an open Checkout
  Mandate, `payment.reference` for an open Payment Mandate.

A version 0.1 intent or cart mandate has no AP2 0.2 `vct` and fails the
check.

## UCP Relationship

UCP checkout contexts MAY include non-sensitive AUMP-derived intent summaries.
They MUST NOT include protected fields such as reservation price, urgency, or
private constraints unless disclosure policy allows it.

State-changing UCP operations SHOULD preserve UCP idempotency requirements
independently from AUMP evidence identifiers. AUMP evidence SHOULD record the
UCP idempotency key when one exists, but it does not replace that key.

## Escalation

If UCP returns a checkout state requiring buyer review, if AP2 requires a
trusted user signature (the Human Present mode), or if an AP2 verifier returns
`unresolved_constraint`, the AUMP agent MUST treat that as an escalation
event unless the mandate already required trusted UI review for that exact
action.

## Evidence

When a UCP checkout or AP2 mandate is created from an AUMP mandate, the agent
SHOULD append evidence containing:

- AUMP mandate ID and hash;
- downstream protocol and object ID;
- action summary;
- timestamp;
- result status;
- hash of the downstream payload when available;
- for AP2, the `checkout_hash`, the Payment Mandate `transaction_id` and
  the Checkout and Payment Receipt references.

A committed AP2 payment SHOULD also become a `context.spending_history`
entry for later evaluations under the same AUMP mandate.
