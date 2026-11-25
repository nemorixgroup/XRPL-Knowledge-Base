# AMMBid (0.4.7-dev)

**Status:** ✅ Done.  
**Shipped in:** [0.4.7-dev](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/CHANGELOG.md#047-dev).  

**Files:**

- `lib/src/transactions/models/xrpl_amm_bid.dart` (new)
- `lib/src/transactions/binary/xrpl_field_definitions.dart` (changed)
- `lib/src/transactions/binary/xrpl_transaction_serializer.dart` (changed)
- `scripts/regenerate_field_definitions.dart` (changed)
- `lib/xrpl_flutter_sdk.dart` (changed: new export)
- `test/transactions/binary/xrpl_transaction_serializer_test.dart` (changed)
- `test/transactions/models/xrpl_amm_bid_test.dart` (new)
- `test/src/transactions/models/xrpl_amm_bid_integration_test.dart` (new)
- `example/phase5/amm_example.dart` (changed: `bidAmmExample`)

## Summary

`AMMBid` bids LP tokens for the auction slot of an AMM pool. The winner
trades against the pool at a discounted fee for 24 hours, or until
someone outbids it, and can authorize up to four more accounts to trade
at that fee. The price is paid in the pool's own LP tokens, and what is
paid leaves circulation.

This sub-version adds `XrplAmmBid` and the binary codec support it needs.
The codec part is the real novelty: `AuthAccounts` is the first **array
of objects** the SDK serializes, so it needed the object and array end
markers, which no earlier transaction used.

### Fields

| Field | Type | Required | Meaning |
|---|---|---|---|
| `Asset`, `Asset2` | Issue | yes | The two assets of the pool |
| `BidMin` | Amount | no | Pay at least this many LP tokens. If omitted, the sender pays the minimum needed to win |
| `BidMax` | Amount | no | Pay at most this many LP tokens. If winning costs more, the transaction fails |
| `AuthAccounts` | Array | no | Up to 4 more accounts that trade at the discounted fee; cannot include the sender |

Each element of `AuthAccounts` has the shape
`{"AuthAccount": {"Account": "r..."}}`. The official page documents no
flags for this transaction.

### How the price works (official page)

- The minimum price is `M = L * F / 25`, where `L` is the LP tokens in
  circulation and `F` the pool's trading fee as a decimal.
- If the slot is empty, expired or in its last interval, the price is `M`.
- Otherwise the price to outbid the current holder is
  `P = B * 1.05 * (1 - t^60) + M` (and `B * 1.05 + M` in the first
  interval), where `B` is the current bid and `t` is the fraction of the
  24 hours elapsed, rounded down to a multiple of 0.05. The slot has 20
  intervals of 72 minutes.
- The holder that gets outbid is refunded `B * (1 - t)`, which is zero in
  the last interval.

The official page also notes an amendment (`fixCleanup3_4_0`) that
changes how the minimum is computed when the trading fee is zero. The
SDK does not compute prices, so it is not affected, but it is recorded
here.

### Result codes

`tecAMM_EMPTY`, `tecAMM_FAILED` (the bid cannot win: not enough LP
tokens, or the price is above `BidMax`), `tecAMM_INVALID_TOKENS` (the
sender does not hold enough LP tokens), `temBAD_AMM_TOKENS` (`BidMin` or
`BidMax` are not this pool's LP tokens), `temDISABLED`, `temMALFORMED`
(for example too many `AuthAccounts`), `terNO_ACCOUNT` (an authorized
account does not exist) and `terNO_AMM`.

## Design decisions

### One constructor, no flags

AMMBid has no modes, so, like `XrplAmmVote`, `XrplAmmBid` has a single
public constructor. Every field except the account and the pool assets
is optional. No `Flags` field is ever sent.

### What is validated locally, and what is left to the server

The constructor throws an `ArgumentError` for the rules the official
page states and that need no ledger state:

- `asset` and `asset2` must be different assets.
- `bidMin` and `bidMax` must be LP tokens (an issued currency, never XRP)
  and positive.
- `authAccounts` must have at most `XrplAmmBid.maxAuthAccounts` (4)
  accounts and must not include the sending account.

Everything else is left to the server and surfaces as its result code.
That includes four points the documentation does not settle, which the
SDK deliberately does not forbid:

- Whether `BidMin` and `BidMax` may be sent together. An older version
  of the official page said "You cannot specify both BidMin and BidMax";
  the current page does not say. The Testnet accepts both (see below).
- Whether an account may repeat in `AuthAccounts`.
- Whether `AuthAccounts` may be empty.
- Whether `BidMin` may be above `BidMax`.

The rule of thumb is the same as in the earlier AMM transactions: a rule
is only validated locally when the official documentation states it.
Inventing a rule that the server does not have would make the SDK reject
transactions the network accepts.

### `authAccounts` is a list of addresses, copied and unmodifiable

`authAccounts` is a `List<String>` of classic addresses; the model wraps
each one as `{"AuthAccount": {"Account": ...}}` in `toJson`, which is
the shape the codec expects. The constructor keeps its own unmodifiable
copy, so changing the original list afterwards cannot alter a transaction
that was already built. Address checksums are validated when the
transaction is serialized, as for every other address in the SDK.

### Bids are positive LP tokens, checked like `lpTokenIn`

`bidMin` and `bidMax` follow the same rule `XrplAmmWithdraw` applies to
`lpTokenIn`: an issued currency, never XRP, and a positive finite value.
Their currency is the pool's LP token code and their issuer is the AMM
account, both reported by `ammInfo` as `lpToken`. The examples and tests
read them from `ammInfo` and never build them by hand.

The positivity check is duplicated from `XrplAmmWithdraw` for now; unifying
the amount checks across the AMM models is on the `0.5.0-dev` audit list.

### The codec: a targeted encoder, not a generic one

The new fields were taken from a live `server_definitions` response with
`scripts/regenerate_field_definitions.dart`, which also compares them
with known-good values read from xrpl-py:

| Field | Type | Field ID bytes |
|---|---|---|
| `BidMin` | Amount (6), nth 12 | `0x6C` |
| `BidMax` | Amount (6), nth 13 | `0x6D` |
| `AuthAccounts` | STArray (15), nth 25 | `0xF0 0x19` |
| `AuthAccount` | STObject (14), nth 27 | `0xE0 0x1B` |
| object end marker | STObject (14), nth 1 | `0xE1` |
| array end marker | STArray (15), nth 1 | `0xF1` |

The transaction type `AMMBid` is 39. The end markers were added to the
generation script as well, so the live server confirms them too, and the
official binary format page agrees: an object ends with an "Object end"
Field ID of `0xE1` with no contents, and an array ends with a Field ID of
`0xF1`.

Each element of `AuthAccounts` is serialized as the `AuthAccount` Field
ID, then its `Account` field (Field ID `0x81`, length prefix `0x14` and the
20 account bytes), then `0xE1`. The whole array ends with `0xF1`.

Two rules are worth remembering:

- **Array elements keep their order.** Unlike the members of an object,
  which are sorted canonically, the elements of an array are not
  re-sorted. A test checks this on purpose: the first account encodes to
  bytes starting with `0xDD` and the second to bytes starting with
  `0x88`, so the order is not ascending, and the output still follows
  the order given.
- **The array sorts by type code.** `AuthAccounts` has type code 15, so
  canonical order places it after the `Account` field (type 8) and before
  `Asset` and `Asset2` (type 24, `Issue`).

The encoder is deliberately limited to what AMMBid needs: a list of
`AuthAccount` wrappers that each hold only `Account`. Anything else (a
wrapper with another key, an extra field inside `AuthAccount`, an
element that is not a map, an `Account` that is not a string) throws an
`XrplCryptoException` with a message naming the position. A generic
`STObject`/`STArray` codec is left for Phase 8, which needs nested
objects for multi-signing, instead of being designed now without a second
user.

`BidMin` and `BidMax` reuse the issued-currency encoder, because they are
always LP tokens. A plain XRP string is rejected, as for `LPTokenOut` and
`LPTokenIn`.

### The slot is read with `ammInfo`

Checking a bid needs the auction slot. `ammInfo` already exposes it as
`auctionSlot` (account, authorized accounts, discounted fee, price,
expiration and interval), along with `voteSlots`, so the integration
tests and the example use it directly and no raw `amm_info` request was
needed. This also removes the "expose `auction_slot` and `vote_slots`"
item from the `0.5.0-dev` audit list.

### The discounted fee is one tenth of the trading fee

The official sources disagree. The current AMM ledger entry page, the
`amm_info` page and the field definition in XLS-30 say the discounted fee
is one tenth of the trading fee. The archived concept page and the XLS-30
abstract say the slot holder pays no fee. The current pages are newer and
agree with each other, so they are treated as correct, and the Testnet
confirmed it: a pool with a trading fee of 500 shows a discounted fee of
50.

### AMMBid pays the normal transaction cost

The official page states no special cost. Unlike `AMMCreate`, which must
destroy the owner reserve, `AMMBid` pays the normal cost, so it does not
implement `XrplOwnerReserveCostTransaction`. The integration test checks
that the fee `autofill` picks is below the owner reserve, and the Testnet
charged 10 drops.

## How the integration tests exercise a real pool

The tests reuse `test/support/xrpl_amm_test_pool.dart`: an issuer, a
holder that owns the token, and a pool of 5 XRP and 50 TST at a 0.5%
trading fee, in which the holder is the only liquidity provider.

A bid changes the pool's slot, so every test that wins a slot builds a
pool of its own and the tests do not depend on their order. The two tests
that never win a slot (a bid that fails, and an account without LP
tokens) share one pool, because a failed bid leaves the slot untouched.

The tests never assume what the slot holds before the first bid. They
compare what it shows after each bid, with ranges wherever the value
depends on rounding or on time.

## Observed on Testnet

- **A new pool's slot already belongs to its creator.** Right after
  `AMMCreate`, `ammInfo` reports the creator as the slot holder, with a
  price of 0, a discounted fee of 50 (for a trading fee of 500) and no
  authorized accounts. The first bid therefore pays the minimum price over
  that empty bid.
- **The first bid pays exactly `L * F / 25`.** With 15811.38830084189 LP
  tokens in circulation and a fee of 0.005, the price was
  3.162277660168378.
- **What is paid leaves circulation.** The LP tokens in circulation went
  from 15811.38830084189 to 15808.22602318173, a drop equal to the price
  paid.
- **The authorized account is recorded.** The slot lists it after the
  bid.
- **The transaction cost is 10 drops**, the normal cost.
- **`BidMin` and `BidMax` together are accepted.** A bid with
  `BidMin` 4 and `BidMax` 10 won the slot with a price between the two,
  so the rule in the older version of the page is not enforced.
- **A second provider can outbid the holder.** It paid 6.783043832741697
  LP tokens, more than 105% of the first price, and became the slot
  holder. The new holder's authorized accounts replaced the old list
  (here, empty).
- **The outbid holder is refunded.** Outbid within the first interval,
  the holder's LP token balance grew.
- **`tecAMM_FAILED`** for a `BidMax` of 1 LP token against a minimum
  price of about 3.16.
- **`tecAMM_INVALID_TOKENS`** for an account that holds no LP tokens.
- **`sendTransaction` returns the validated result** for these `tec`
  codes, so the tests read the code from the result instead of expecting
  an exception.

## What the tests check

46 tests: 16 binary codec tests, 25 model tests and 5 Testnet
integration tests.

**Binary codec (16).** Eight vectors produced by xrpl-py, not by this SDK:
`BidMin` only, `BidMax` only, both, one authorized account, two accounts
in a non-ascending order, four accounts with `BidMax`, an empty
`AuthAccounts`, and a pool of two issued assets with `BidMin` and an
authorized account. Eight error cases: `BidMin` as a String, `BidMax`
without an issuer, `AuthAccounts` that is not a list, an element that is
not a map, an element without the `AuthAccount` key, an `AuthAccount`
with more than `Account`, an `Account` that is not a String, and an
invalid address.

**Model (25).**

- `toJson`: a bare bid, the bid amounts, the wrapped authorized accounts,
  no `Flags`, and optional transaction fields only when set.
- `copyWith`: it fills the transaction fields, keeps the rest and does not
  mutate the original.
- Validation: `maxAuthAccounts` is 4, equal assets are rejected, a pool of
  two issued assets is accepted, `BidMin` and `BidMax` in XRP, at zero,
  negative or not a number are rejected, both bids together are accepted,
  more than four authorized accounts are rejected, exactly four are
  accepted, the sender among them is rejected, an empty list is accepted,
  the list is copied, and the copy cannot be modified.
- Serialization through the model: three of the xrpl-py vectors, reached
  from `XrplAmmBid.toJson()` instead of from a hand-built map.

**Testnet (5).** Winning the slot at the minimum price with an authorized
account (slot holder, authorized account, discounted fee 50, price close
to `L * F / 25`, LP tokens in circulation reduced by the price, and a
normal fee); `BidMin` and `BidMax` together; a second provider outbidding
the first and the first being refunded; `tecAMM_FAILED`; and
`tecAMM_INVALID_TOKENS`.

## Out of scope

- Prices after the first 72-minute interval, the refund after a long hold
  and the last interval: they depend on elapsed time, and a Testnet run
  cannot wait hours.
- An expired slot and `tecAMM_EMPTY`.
- `temBAD_AMM_TOKENS` and `terNO_ACCOUNT`, which need bids in another
  pool's LP tokens or an account that does not exist.
- Too many authorized accounts reaching the server (`temMALFORMED`): the
  model rejects it before sending.
- The `fixCleanup3_4_0` change to the minimum price with a zero fee.
- A generic `STObject`/`STArray` codec (Phase 8).

## Related

- [AMMVote](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-vote/README.md): the other transaction that changes a
  pool's fees; the slot's discounted fee follows the trading fee that
  votes set.
- [AMMWithdraw](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-withdraw/README.md): the LP token checks `AMMBid`
  reuses.
- [Transaction signing](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-4/signing/README.md): why Field IDs
  are fixed and how canonical field order works.

## Sources

- [AMMBid](https://xrpl.org/docs/references/protocol/transactions/types/ammbid)
- [AMMBid (older version of the page)](https://www.xrpl.org/ammbid.html)
- [AMM ledger entry](https://xrpl.org/docs/references/protocol/ledger-data/ledger-entry-types/amm)
- [amm_info](https://xrpl.org/docs/references/http-websocket-apis/public-api-methods/path-and-order-book-methods/amm_info)
- [XLS-30 Automated Market Maker](https://xls.xrpl.org/xls/XLS-0030-automated-market-maker.html)
- [Binary format](https://xrpl.org/docs/references/protocol/binary-format)
- [Use the AMM auction slot for lower fees](https://xrpl.org/docs/tutorials/defi/dex/use-amm-auction-slot-for-lower-fees)
- [xrpl-py transaction models](https://xrpl-py.readthedocs.io/en/stable/source/xrpl.models.transactions.html)
