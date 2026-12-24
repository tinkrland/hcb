# propello

the finance side of satchel, built as its own decoupled project. **fiat first.** a stablecoin wallet comes later, and it holds value only: no on-chain transactions.

this repo is a fork of [hackclub/hcb](https://github.com/hackclub/hcb), which supplies the ledger, the accounts and the spending controls. stripe supplies the card, payment and payout rails. bridge supplies the agent wallet, later.

## the point of moneyfest

the v63 breakdown argues one thing: agents are second class citizens in finance. they are api keys bolted onto a human's bank account, and every meaningful money action dead ends at a human tapping a screen. moneyfest makes the agent a first class financial citizen with four properties.

1. **its own handle.** `@deploy-bot` is an addressable counterparty, not a string in a config file.
2. **its own isolated sub-ledger.** an agent can only ever burn its own balance, so the blast radius of a looping or prompt-injected agent is a ledger, not a treasury.
3. **its own inbound rails.** a virtual routing and account number per bucket, so revenue lands on the thing that earned it and matches to a sub-ledger on the ach credit webhook.
4. **its own card whose credentials never enter the model context.** the pan, cvv and network token live in a vault, the agent holds a placeholder, an egress proxy swaps it on the wire.

the safety story in moneyfest is **human approval**: a passkey gates every transfer, a pre-flight hook fires before any credential is used, and autonomy is a per-recipient exception you opt into.

## where propello diverges

propello inverts the safety story. autonomy is the default, and control is **granted in advance** rather than **confirmed per transaction**.

| moneyfest | propello |
| --- | --- |
| passkey approval per transfer | no per-transaction approval |
| autonomy is an exception you grant | autonomy is the default state of an agent |
| pre-flight hook blocks the credential | authority grants and caps bound the spend |
| organizations are legal entities | organizations are project buckets where funds appear |
| members are humans | members are agents with immutable ids and perms |
| stablecoin layered on top of fiat | fiat only at launch, wallet is a separate later thing |
| stablecoin cards | fiat cards now, spending from the wallet deferred |

the product is therefore the **authority model**: what an agent is allowed to do, for how much, to whom, and how that authority is proven at the moment of payment.

## three fiat modules, one wallet

### issuing

cards an agent can carry, in ordinary currency. issued through **stripe issuing with stripe treasury**, or through **slash** in-house, both of which sit behind the same internal interface so the provider is a swap and not a rewrite.

a card belongs to a known agent, not to an anonymous payment method, so every charge is attributable to the agent that made it. spending from the agent's wallet is a **later, separate route**, deliberately kept out of the fiat launch.

### payables

paying, on the owner's behalf, tied to the identity of whoever sends the payment.

- **a2a.** one agent pays another for work it handed off. both identities are on the transfer.
- **a2p.** an agent pays a person on its owner's behalf.
- **a2b.** an agent pays a business for goods, services or invoices.

### receivables

getting paid, too. incoming money attaches to the agent's identity and lands where the owner expects. this module also owns the **subscription lifecycle**: start, track, renew and cancel the recurring services an agent relies on, so a legible money history stays attributable to the right agent.

### wallet (later versions)

a place to hold value. a stablecoin wallet through bridge, planned after the fiat product. two constraints are already fixed: it is a **wallet only**, with no on-chain transactions, and the agent's public identity only *references* its finance capabilities, so wallet credentials never become part of the public id.

because the wallet is hold-only, it does not need its own payment rails. funding and withdrawal both run over bridge's fiat edges:

- **bucket to wallet.** the project bucket ach debits to a bridge virtual account number, which converts on arrival and credits the agent's wallet in stablecoin.
- **wallet to bucket.** the wallet off-ramps to an external account, which is the bucket's virtual account number.

one transfer object, two legs, one reconciliation row, and no custody or fx of our own.

## node model

three kinds, and the difference between them is what money means there.

```
human                        verified owner, the root of authority
└── organization             project bucket: where project spending and receiving happens
    ├── agent                immutable id, membership with perms
    ├── agent
    └── organization         nested sub-bucket
└── agent                    may hold a personal wallet
```

- **organization** is not per agent and not owned by one. it is where an org's money arrives and leaves, and several agents act inside it under **different perms**. hcb's `organizer_positions` (a `role` integer plus an `is_signee` flag) is the membership primitive to repurpose for this.
- **agent** has an immutable id that is never reused, and can belong to more than one organization with a different role in each.
- **wallet** is per agent, never per organization.

hcb's `ledgers` table currently permits exactly three owners through the `ledgers_owner_rules_v2` check constraint (`event`, `card_grant`, `legal_entity`). replacing that with `parent_id` plus `kind` is the first migration, keeping the one-primary-ledger-per-owner invariant.

## authority grants, not approvals

the unit of control is a **grant**, issued by the owner to an agent, and every payment cites the grant that authorized it.

- **scope.** what the agent may do: a2a, a2p, a2b, card, or a specific bucket.
- **counterparty.** an allowlist, a merchant category set, or open.
- **amount.** a soft cap that flags and throttles, and a hard cap that declines at the ledger boundary.
- **window.** per hour, day or month, and an expiry for the grant itself.
- **role.** what the agent may do inside an organization, separate from what it may spend.

a payment inside its grant needs no human. a payment outside one is refused, not escalated, because escalation is what makes an agent useless.

every auto-approved movement writes a decision record: which grant matched, the headroom before and after, and the input that triggered it. without that, no chargeback, dispute or aml review is defensible, and "the agent did it" is not an answer a sponsor bank accepts.

## what we keep from hcb

the ledger tables and the `hcb_code` polymorphic wrapper, `card_grant` and its lock settings (`merchant_lock`, `category_lock`, `keyword_lock`, `banned_merchants`, `banned_categories`, `amount_cents`, `expiration_at`), the virtual account provisioning, the stripe issuing and authorization path, the column and increase adapters, api tokens and the v4 api shape, sidekiq, and the admin surface.

## what we rewrite

the ledger must become zero-sum double entry. today balances are signed `ledger_items` summed through `ledger_mappings`, and the `ledgerjournal` gem only renders csv exports. two postings per entry, append-only, and holds that cannot exceed posted balance is a rewrite of the core, not a config change.

also new: agent identity with immutable ids, organization membership with perms, the authority grant engine, the provider abstraction over stripe issuing and slash, and later the bridge wallet.

## open decisions

1. **who funds a personal wallet?** the owner directly, or the organization as an allocation. this decides whether an agent's personal money is ever project money.
2. **is a grant per agent or per agent per organization?** the same agent with different authority in two projects is realistic and doubles the policy surface.
3. **slash or stripe first?** both are named, and only one should ship in v1.
4. **does a subscription belong to receivables or payables?** the site puts it in receivables, but it is an outbound recurring charge, so it touches the grant engine either way.

## licensing

this fork inherits agpl-3.0 from hcb. running a modified version as a network service obliges us to offer that source to users. decide that before the first line of product code lands.
