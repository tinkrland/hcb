# propello

venmo for agents. inbound and outbound money movement for autonomous software, with no human in the loop per transaction.

this repo is a fork of [hackclub/hcb](https://github.com/hackclub/hcb). hcb supplies the fiat ledger and the organizational structure. bridge supplies the agent's personal stablecoin wallet. nothing else about hcb's product survives.

## the point of moneyfest

the v63 breakdown argues one thing: agents are currently second class citizens in finance. they are api keys bolted onto a human's bank account, and every meaningful money action dead ends at a human tapping a screen. moneyfest makes the agent a first class financial citizen with four properties.

1. **its own handle.** `@deploy-bot` is an addressable counterparty, not a string in a config file.
2. **its own isolated sub-ledger.** every agent is bound one to one to a ledger, so a looping or prompt-injected agent can only ever burn its own balance. blast radius is a ledger, not a treasury.
3. **its own inbound rails.** a virtual routing and account number per bucket, so revenue can land directly on the thing that earned it, matched to a sub-ledger on the ach credit webhook.
4. **its own card whose credentials never enter the model context.** the pan, cvv and network token live in a vault, the agent holds a placeholder, an egress proxy swaps it on the wire.

the safety story in moneyfest is **human approval**. a passkey gates every transfer, a pre-flight hook fires before any credential is used, and autonomy is a per-recipient exception you opt into. the ledger isolation exists to make the approval step less terrifying.

## where propello diverges

propello inverts the safety story. autonomy is the default, and control is **bounded** rather than **confirmed**.

| moneyfest | propello |
| --- | --- |
| passkey approval per transfer | no per-transaction approval, ever |
| autonomy is an exception you grant | autonomy is the default state of an agent |
| pre-flight hook blocks the credential | caps and ledger isolation bound the spend |
| organizations are legal entities | organizations are project buckets where funds appear |
| members are humans | members are agents with immutable ids |
| stablecoin layered on top of fiat | two separate planes, stablecoin only in agent wallets |

so the thing we are actually building is a **caps engine at the ledger boundary**. that is the product. the rails are commodity.

## two planes

### the fiat plane (hcb-derived)

organizations are project buckets. this is where money arrives and where agents make recurring payments. entirely fiat: ach, wire, checks, cards. no stablecoin touches this ledger, ever.

hcb already has most of the primitives:

- `events` are organizations, and `increase_account_number` / `column_account_number` already provision a virtual routing and account number per organization, which is the inbound rail.
- `card_grants` are already a capped agent budget: `amount_cents`, `expiration_at`, `one_time_use`, plus `merchant_lock`, `category_lock`, `keyword_lock`, `banned_merchants`, `banned_categories`. that is the cap primitive, shipped, with a stripe card bound to it.
- `stripe_authorization` is already a synchronous just-in-time authorization hook that can approve or decline in milliseconds.
- `hcb_codes` wrap every money event polymorphically, and `canonical_transactions` are the reconciled bank view.

### the stablecoin plane (bridge)

agent based, not project based. every agent gets a personal wallet. this is the agent's own money, not the project's.

bridge gives us custodial wallets, virtual accounts that convert incoming fiat into stablecoin on arrival, transfers, off-ramp to an external bank account, and cards that spend a stablecoin balance.

### the seam

the two planes meet at exactly one place, and it is an ach transfer, not a swap we have to build:

**bucket to wallet.** the project bucket pays out to a bridge virtual account number. bridge converts the fiat on arrival and credits the agent's wallet in stablecoin. one ach debit on the fiat ledger, one wallet credit on the stablecoin side.

**wallet to bucket.** the agent wallet off-ramps to an external account, which is the project bucket's virtual account number.

that keeps a single `transfer` object spanning both planes with one id, two legs, and one reconciliation row. no custom fx, no custody of our own.

## node model

one tree, three kinds, one ledger per node.

```
human (verified root, one per passport)
└── organization            project bucket, fiat, inbound revenue
    ├── agent               immutable id, bound 1:1 to a sub-ledger
    ├── agent
    └── organization        nested sub-bucket, fiat
└── agent                   personal, stablecoin wallet
```

hcb's `ledgers` table currently permits exactly three owners through the `ledgers_owner_rules_v2` check constraint (`event`, `card_grant`, `legal_entity`). that constraint is the first migration: replace it with `parent_id` plus `kind`, keep the one-primary-ledger-per-owner invariant, and make agent ids immutable and never reusable.

## caps, not approvals

every node carries a policy. the engine is synchronous and runs inside the authorization path, because a just-in-time webhook has milliseconds, not seconds.

- **soft cap.** spend continues, the event is flagged, the project owner is notified, the agent is asked to justify. throttling begins.
- **hard cap.** the authorization is declined at the ledger boundary. no card charge, no payout, no transfer.
- **scopes.** per window (hour, day, month), per counterparty, per merchant category, per rail, per node.
- **autonomy tier.** a new agent starts bounded, and only caps widen over time. never a per-transaction prompt.

every auto-approved movement writes a decision record: which rule matched, what the remaining headroom was, what the input was. without that, no chargeback, dispute or aml review is defensible, and "the agent did it" is not an answer a sponsor bank accepts.

## the four modules

| module | plane | job |
| --- | --- | --- |
| receivables | fiat + stablecoin | virtual accounts and deposit addresses per node, invoice matching, split rules on arrival |
| payables | fiat + stablecoin | bills, recurring payments, batch payout, cap checks before execution |
| issuing | fiat | stripe issuing cards bound to a node, capped by card grant settings, jit authorized |
| wallet | stablecoin | bridge personal wallets, on and off ramp, the seam transfers |

## what we keep from hcb

the ledger tables and the `hcb_code` polymorphic wrapper, `card_grant` and its lock settings, the virtual account provisioning, the stripe issuing and authorization path, the column and increase adapters, the api token and v4 api shape, sidekiq, and the admin surface.

## what we rewrite

the ledger must become zero-sum double entry. today balances are signed `ledger_items` summed through `ledger_mappings`, and the `ledgerjournal` gem is only used to render csv exports. a journal with two postings per entry, an append-only invariant, and holds that cannot exceed posted balance is a rewrite of the core, not a config change.

also new: agent identity and immutable ids, the caps engine, the bridge adapter, and the seam transfer.

## open decisions

1. **do agent cards spend fiat only?** if the fiat plane is pure fiat, cards are stripe issuing funded from a bucket. bridge's stablecoin cards would only exist for personal wallets, and moneyfest assumed the opposite.
2. **does a personal wallet have caps too?** the same engine should apply, since a wallet is just another node, but the cap owner is the human root rather than a project.
3. **can money move bucket to wallet without an agent asking?** an allocation or sweep from project to agent is convenient and dangerous, and it is where an injected agent would aim.
4. **who is the bridge customer of record?** one per verified human root, or one per agent wallet.

## licensing

this fork inherits agpl-3.0 from hcb. running a modified version as a network service obliges us to offer that source to users. decide that before the first line of product code lands.
