# Phase 5 Closing Audit (0.5.0-dev)

**Status:** ✅ Done  
**Shipped in:** [`0.5.0-dev`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/CHANGELOG.md#050-dev) (Phase 5: DEX and Cross-Currency, closing release)

**Files:**
- [`xrpl_amount_checks.dart`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/lib/src/transactions/values/xrpl_amount_checks.dart)
- [`xrpl_autofill.dart`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/lib/src/transactions/xrpl_autofill.dart)
- [`xrpl_amount_serializer.dart`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/lib/src/transactions/binary/xrpl_amount_serializer.dart)
- [`xrpl_currency_amount.dart`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/lib/src/transactions/values/xrpl_currency_amount.dart)
- [`xrpl_amm_deposit.dart`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/lib/src/transactions/models/xrpl_amm_deposit.dart)

## Summary

`0.5.0-dev` adds no new transaction type. It closes Phase 5 with an
audit of the seven sub-versions that came before it (`0.4.1-dev` to
`0.4.7-dev`: OfferCreate, OfferCancel, path finding, AMMCreate,
AMMDeposit, AMMWithdraw, AMMVote, AMMBid). The audit looked for
duplicated logic, behavior that differed from the reference SDKs, and
tests that depended on the state of the test network.

The result is five changes, each documented below as a design decision,
plus a list of limitations that were reviewed and deliberately left
as they are.

## Design Decision: One Shared Amount Validation Helper

**Problem.** `XrplAmmCreate`, `XrplAmmDeposit`, `XrplAmmWithdraw` and
`XrplAmmBid` each kept private copies of the same checks (positive
amount, LP token must be an issued currency). Four copies drift apart
over time.

**Decision.** A single internal helper, `XrplAmountChecks`, with three
static methods: `requirePositive`, `requireNonNegative` and
`requireLpToken`. It is not exported from the package barrel, so it is
not part of the public API and can change freely.

- The `ArgumentError` names and messages are identical to the old
  private copies (`must be a positive amount`, `must not be negative`,
  `must be an LP token (an issued currency), not XRP`), so nothing
  changes for callers.
- `XrplAmmWithdraw` uses `requireNonNegative` for `amount` when the
  `tfOneAssetWithdrawAll` flag is set, and `requirePositive` otherwise.
  The withdraw-all mode withdraws everything, so a zero amount is the
  only meaningful value there.
- `XrplAmmVote` had no private copies and did not change.

## Design Decision: `autofill` Reads the Sequence From the Current Ledger

**Problem.** `autofill` looks up the account `Sequence` with
`account_info`. Which ledger that lookup reads decides whether two
transactions sent in quick succession get consecutive Sequence numbers.

**Decision.** `autofill` now passes `ledger_index: 'current'`.

- The `account_info` reference lists `current` as a valid
  `ledger_index` and documents `ledger_current_index` as the index of
  the in-progress ledger.
- This matches the reference SDKs: xrpl.js reads the Sequence from the
  current ledger (PR #1719) and xrpl-py defaults to `current`.
- Clio serves only validated data and answers with a warning to include
  `'ledger_index':'current'` to talk to rippled, so leaving the field
  out makes the result depend on which kind of server answers.

**Known limit.** The open ledger does not count transactions that are
still queued for the account. Sending several transactions faster than
they leave the queue can still produce `tefPAST_SEQ`. This is monitored,
not solved, in this version. It will be revisited if it appears in
practice.

**Test.** An integration test sends four real payments and asserts,
after each one, that `autofill` returns the previous Sequence plus one.
Unit tests cannot cover this path: `XrplConnection.connect()` opens its
WebSocket directly, so there is no fake transport to inject.

## Design Decision: Reject Excess Precision in Issued-Currency Amounts

**Problem.** The binary encoder holds an issued-currency value as a
16-digit mantissa. A value with more significant digits was silently
truncated, so the transaction signed and submitted was not the amount
the caller wrote.

**Decision.** `XrplAmountSerializer` now throws an
`XrplCryptoException` when any non-zero digit appears after the 16th
significant digit. Trailing zeros are still accepted, because they do
not change the value.

- The XRPL currency formats reference gives the maximum value as
  `9999999999999999e80`, which is a 16-digit mantissa. The same page
  states 15 decimal digits of precision for arithmetic, so 16 digits is
  the encodable limit, not a guarantee that every operation preserves
  all 16.
- xrpl-py rejects the same input with "Decimal precision out of range
  for issued currency value". Expected bytes in the new tests were
  generated with xrpl-py, not written by hand.

| Input | Result |
|---|---|
| `1234567890123456` | accepted (`d84462d53c8abac0`) |
| `0.1234567890123456` | accepted (`d44462d53c8abac0`) |
| `10000000000000000` | accepted (`d8838d7ea4c68000`) |
| `1000000000000000000` | accepted (`d9038d7ea4c68000`) |
| `1.0000000000000000` | accepted (`d4838d7ea4c68000`) |
| `0.10000000000000000` | accepted (`d4438d7ea4c68000`) |
| `12345678901234567` | rejected |
| `0.12345678901234567` | rejected |
| `99999999999999999999` | rejected |

## Design Decision: Structural Equality for `XrplCurrencyAmount`

**Problem.** Two `XrplCurrencyAmount` values with the same fields were
not `==`, and a failing test printed `Instance of 'XrplCurrencyAmount'`.

**Decision.** The class now implements `==`, `hashCode` and `toString`,
and is annotated `@immutable` (the lint `avoid_equals_and_hash_code_on_mutable_classes`
requires it; the fields were already `final`).

- Equality is **structural over the string fields**, not numeric:
  `'1'` and `'1.0'` are different values here even though XRPL treats
  them as the same amount. Normalizing decimals belongs to the binary
  codec, which already owns that logic, so it is not duplicated.
- Validation stays deferred to the serializer and to `XrplAmountChecks`.
  Validating in the constructor would break `const` usage and the
  published contract.

## Design Decision: Integration Tests Fund Their Own Wallets

**Problem.** Several integration tests used accounts derived from fixed
seeds. When Testnet was reset, those accounts stopped existing and the
tests failed with `actNotFound`, even though the SDK was correct.

**Decision.** Every integration test that needs a funded account now
calls `fundTestWallet`, which requests funds from the faucet and polls
the validated ledger until the account exists. Each test gets its own
wallet.

- XRPL.org states that test networks have their ledger history and
  balances reset as necessary, and that test XRP is lost when a network
  is reset. A test that depends on an account from a previous version of
  the network is fragile by design.
- Run integration tests with `flutter test --concurrency=1`. Several
  test files funding wallets at the same time exceed the faucet rate
  limit and fail with HTTP 429.
- Unit tests that use fixed seeds as input vectors are unaffected: they
  never touch the network.

## Reviewed and Left As Is

| Item | Status | Reason |
|---|---|---|
| `TradingFee` in `XrplAmmDeposit` | Not supported | The reference describes it as an optional vote with no stated mode restriction, so the SDK cannot gate it safely. Use `XrplAmmVote`. Can be added later. |
| `ePrice` in `XrplAmmDeposit` | Checked positive only | No further validation is specified in the reference. |
| `tfTwoAssetIfEmpty` | Implemented, not testable on Testnet | It applies to an empty AMM pool, a state the shared test pool does not reach. Covered by unit tests of the transaction JSON. |
| Generic STObject / STArray codec | Deferred to Phase 8 | Fields needed so far (including `AuctionSlot` and `VoteSlots` in `amm_info`) are read as JSON, not serialized. |
| Intermittent `actNotFound` in `ripplePathFind` | Monitored | A bounded retry exists in the queries integration test. It will be added to the path-finding integration test only if the failure appears there. |

## What 0.5.0-dev Tests Actually Check

1. `XrplAmountChecks`: positive, non-negative and LP-token rules, with
   the exact error names and messages (new test file, 20 tests).
2. The AMMCreate, AMMDeposit, AMMWithdraw and AMMBid test files still
   pass unchanged, which confirms the refactor kept every message.
3. Amount serializer precision: two 16-digit values accepted, four
   trailing-zero forms accepted, three over-precision values rejected,
   all with expected bytes from xrpl-py.
4. `XrplCurrencyAmount` equality: equal XRP and issued amounts are `==`
   with equal hash codes; amounts differing by drops, currency, issuer
   or value are not; XRP never equals issued; `'1'` is not `'1.0'`; set
   membership; `toString` output (8 tests).
5. `autofill` Sequence, integration: four real payments, each followed
   by a check that the next Sequence is the previous plus one.
6. The send-payment, submit-and-wait, offer and tx-submit integration
   tests pass with freshly funded wallets.

The full suite at release is 590 tests.

## Out of Scope for 0.5.0-dev

- New transaction types. Phase 6 starts at `0.6.0-dev` with Conditionals
  and Channels.
- `TradingFee` support in `XrplAmmDeposit`.
- A retry strategy for `tefPAST_SEQ` when many transactions are queued.
- A generic binary codec for nested objects and arrays (Phase 8).

## Related

- Previous: [AMMBid (`0.4.7-dev`)](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-bid/README.md)
- [CHANGELOG entry for `0.5.0-dev`](https://github.com/nemorixgroup/xrpl-flutter-sdk/blob/main/CHANGELOG.md)

## Sources

- [account_info (ledger_index, ledger_current_index)](https://xrpl.org/docs/references/http-websocket-apis/public-api-methods/account-methods/account_info)
- [Currency formats (issued-currency range and precision)](https://xrpl.org/es-es/docs/references/protocol/data-types/currency-formats)
- [Specifying currency amounts](https://xrpl.org/docs/references/protocol/data-types/basic-data-types#specifying-currency-amounts)
- [Parallel networks (test network resets)](https://xrpl.org/docs/concepts/networks-and-servers/parallel-networks)
- [XRP faucets (test network history and balances are reset)](https://xrpl.org/resources/xrp-faucets)
- [xrpl.js, PR #1719 (Sequence from the current ledger)](https://github.com/XRPLF/xrpl.js/pull/1719)
- [xrpl-py (reference implementation used for test vectors)](https://github.com/XRPLF/xrpl-py)
