# SDK Technical Decisions

This section documents the implementation decisions, technical
rationale, and key references behind **xrpl_flutter_sdk**, the first
native Flutter/Dart SDK for the XRP Ledger.

Every decision documented here is grounded in official XRPL sources
(xrpl.org, the `xrpl-keypairs` and `ripple-address-codec` reference
implementations, and RippleX documentation). Where relevant,
implementation code and test vectors are included to make each
decision fully verifiable.

## Why This Documentation Exists

Building a production-quality SDK for XRPL requires making decisions
that are not always obvious - which cryptographic library to use, why
a specific encoding standard was chosen, how an algorithm was
verified against the official specification.

This documentation answers those questions for:

- **Contributors** who want to understand the rationale before
  submitting a pull request
- **Developers** who want to verify that the SDK follows official
  XRPL standards
- **Auditors** who need a clear trail from specification to
  implementation

## Structure

```
docs-sdk/
  README.md          <- You are here
  phase-1/            <- Cryptographic Fundamentals
  phase-2/            <- Addresses
  phase-3/            <- Connection Layer
  phase-4/            <- Core Transactions
  phase-5/            <- DEX & Cross-Currency
  phase-6/            <- Conditionals & Channels
  phase-7/            <- Tokenization
  phase-8/            <- Account Security & Compliance
```

## Phase 1 - Cryptographic Fundamentals

| Feature | Description | Status |
|---------|--------------|--------|
| [Entropy](phase-1/entropy/README.md) | Secure random entropy generation for XRPL seeds (16 bytes) | ✅ Done |
| [Base58 Codec](phase-1/base58-codec/README.md) | XRPL's own base58 alphabet, encode/decode, Base58Check-style checksum | ✅ Done |
| [Family Seed Encoding](phase-1/family-seed-encoding/README.md) | Combining entropy + codec into an XRPL seed (`s...` prefix) | ✅ Done |
| [secp256k1 Key Derivation](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-1/key-derivation/README.md) | Root key, intermediate key, curve point derivation | ✅ Done |
| [Ed25519 Key Derivation](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-1/key-derivation/README.md) | Curve derivation, `0xED` public key prefix | ✅ Done |
| [XrplWallet Unified API](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-1/wallet/README.md) | Public API unifying both algorithms | ✅ Done |
| [Error Handling & Validation](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-1/error-handling/README.md) | Cryptographic exception design across the SDK | ✅ Done |
| [Test Suite & Official Vectors](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-1/test-suite-audit/README.md) | Full Phase 1 suite validated against reference vectors | ✅ Done |

## Phase 2 - Addresses

| Feature | Description | Status |
|---------|--------------|--------|
| [Classic Address](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-2/classic-address/README.md) | SHA-256 + RIPEMD160 derivation, `r...` format | ✅ Done |
| [X-Address](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-2/x-address/README.md) | Network prefix + destination tag (optional) + address encoding (account id) | ✅ Done |
| [XrplWallet Integration](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-2/wallet-address-integration/README.md) | Add address to XrplWallet | ✅ Done |
| [Test Suite & Official Vectors](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-2/closing-audit/README.md) | Full Phase 2 suite validated against reference vectors | ✅ Done |

## Phase 3 - Connection Layer

| Feature | Description | Status |
|---------|--------------|--------|
| [Connection Lifecycle](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-3/connection-lifecycle/README.md) | XrplEndpoint, XrplConnection, XrplConnectionException | ✅ Done |
| [JSON-RPC Requests & Account/Ledger Queries](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-3/requests-and-queries/README.md) | Generic request(), account_info, server_info | ✅ Done |
| [Subscribe Streams](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-3/subscription-streams/README.md) | Real-time ledger/transaction events, reconnection | ✅ Done |
| [Phase 3 Closing Audit](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-3/closing-audit/README.md) | Error handling review, test consolidation | ✅ Done |

## Phase 4 - Core Transactions

| Feature | Description | Status |
|---------|--------------|--------|
| [Transaction Model](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-4/transaction-model/README.md) | Payment, TrustSet structure and autofill | ✅ Done |
| [Signing](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-4/signing/README.md) | Single-signing flow, `SigningPubKey`/`TxnSignature` | ✅ Done |
| [Submission](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-4/submission/README.md) | `submit`, `submitAndWait`, `sendPayment`, validation lifecycle | ✅ Done |
| [Phase 4 Closing Audit](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-4/closing-audit/README.md) | Error handling review, test consolidation | ✅ Done |


## Phase 5 - DEX & Cross-Currency

| Feature | Description | Status |
|---------|--------------|--------|
| [OfferCreate/OfferCancel](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/offer-create-offer-cancel/README.md) | Order book mechanics | ✅ Done |
| [Path Finding](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/path-finding/README.md) | Cross-currency payment routing | ✅ Done |
| [AMM Create](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-create/README.md) | AMMCreate & amm_info | ✅ Done |
| [AMM Deposit](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-deposit/README.md) | AMMDeposit & XrplAmmDeposit | ✅ Done |
| [AMM Withdraw](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-withdraw/README.md) | AMMWithdraw & XrplAmmWithdraw | ✅ Done |
| [AMM Vote](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-vote/README.md) | AMMVote & XrplAmmVote | ✅ Done |
| [AMM Bid](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/amm-bid/README.md) | AMMBid & XrplAmmBid | ✅ Done |
| [Phase 5 Closing Audit](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/docs-sdk/phase-5/closing-audit/README.md) | Error handling review, test consolidation | ✅ Done |

## Phase 6 - Conditionals & Channels

| Feature | Description | Status |
|---------|--------------|--------|
| Escrow | Create/Finish/Cancel, crypto-conditions | 🔄 Next  |
| Payment Channels | Create/Fund/Claim | ⏳ Pending |
| Checks | Create/Cash/Cancel | ⏳ Pending |
| Phase 6 Closing Audit | Error handling review, test consolidation | ⏳ Pending |


## Phase 7 - Tokenization

| Feature | Description | Status |
|---------|--------------|--------|
| NFTs | Mint/Burn/CreateOffer/AcceptOffer/CancelOffer | ⏳ Pending |
| Multi-Purpose Tokens (MPT) | Issuance and transfer model | ⏳ Pending |
| Clawback | Issuer recovery mechanics | ⏳ Pending |
| Phase 7 Closing Audit | Error handling review, test consolidation | ⏳ Pending |


## Phase 8 - Account Security & Compliance

| Feature | Description | Status |
|---------|--------------|--------|
| Multi-Signing | SignerListSet, quorum model | ⏳ Pending |
| Regular Key | Key rotation without changing the address | ⏳ Pending |
| Tickets | TicketCreate, out-of-order sequencing | ⏳ Pending |
| DepositPreauth / Credentials | Compliance-oriented access control | ⏳ Pending |
| Phase 8 Closing Audit | Error handling review, test consolidation | ⏳ Pending |


## Related

- [xrpl_flutter_sdk](https://github.com/nemorixgroup/xrpl-flutter-sdk) - the SDK itself
- [XRPL Knowledge Base](https://github.com/nemorixgroup/XRPL-Knowledge-Base/blob/main/README.md) - official source documentation
