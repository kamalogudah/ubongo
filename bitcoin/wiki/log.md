# Compilation Log

## Session: 27 July 2026

### Source Documents Compiled

| File | Title | Author(s) | Year |
|------|-------|-----------|------|
| `raw/bitcoin.pdf` | Bitcoin: A Peer-to-Peer Electronic Cash System | Satoshi Nakamoto | 2008 |
| `raw/lightning-network-paper.pdf` | The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments | Joseph Poon, Thaddeus Dryja | 2016 |
| `raw/work1049.pdf` | Crypto trading and Bitcoin prices: evidence from a new database of retail adoption (BIS WP No. 1049) | Raphael Auer, Giulio Cornelli, Sebastian Doerr, Jon Frost, Leonardo Gambacorta | 2022/2023 |
| `raw/dokumen.pub_mastering-bitcoin-programming-the-open-blockchain-3nbsped-1098150090-9781098150099.pdf` | Mastering Bitcoin: Programming the Open Blockchain (3rd Ed.) | Andreas M. Antonopoulos, David A. Harding | 2023 |

### Entity Pages Created (10)

**Bitcoin Infrastructure & Development (7):**
- `bitcoin-core.md` — Reference implementation and full-node software
- `bitcoin-network-and-node-types.md` — P2P network, full nodes, SPV clients, and relay
- `bitcoin-wallet-and-recovery.md` — Wallets, HD derivation, and seed-phrase recovery
- `bitcoin-security-and-hardware-signing.md` — Key protection, multisig, and hardware signing
- `bitcoin-improvement-proposals.md` — BIP process and protocol standards
- `testnets.md` — Testnet, Signet, and Regtest development networks
- `mempool-and-transaction-relay.md` — Mempool, orphan pool, and transaction propagation

**Bitcoin Protocol (3):**
- `block-header-and-blockchain-structure.md` — 80-byte block header and chain linking
- `mining-difficulty-and-retargeting.md` — Difficulty target and retargeting algorithm
- `utxo-and-coin-selection.md` — Unspent outputs and wallet coin selection

### Entity Pages Updated (19)

**Bitcoin Protocol (13):**
- `bitcoin.md` — Added history and user onboarding context
- `blockchain.md` — Added block structure overview
- `mining.md` — Added block header, nonce, and difficulty retargeting references
- `consensus.md` — Added independent verification and BIP activation references
- `transactions.md` — Added UTXO model and coin selection
- `script.md` — Added SegWit and Tapscript context
- `digital-signatures.md` — Added SIGHASH flags and Schnorr batch validation
- `transaction-fees.md` — Added mempool dynamics
- `simplified-payment-verification.md` — Added Bloom vs compact block filters
- `merkle-tree.md` — Added block header cross-reference
- `hard-forks-and-soft-forks.md` — Added BIP and Bitcoin Core references
- `mining-pools.md` — Added Stratum V2 note and difficulty cross-reference
- `keys-and-addresses.md` — Added wallet and recovery cross-reference

**Lightning Network (2):**
- `lightning-network.md` — Added channel lifecycle and routing notes
- `payment-channels.md` — Added funding and closing details

**Crypto Economics & User Behavior (4):**
- `privacy-in-bitcoin.md` — Added address reuse and Bloom filter risks
- `consumer-protection.md` — Added demographics and financial literacy
- `crypto-adoption.md` — Added demographic findings
- `whales-and-krill.md` — Added on-chain wallet distribution note

### Housekeeping

- Removed empty duplicate files `Lightning Network.md` and `Segregated Witness.md`; canonical pages are `lightning-network.md` and `segregated-witness.md`.
- Updated `index.md` to list 40 entity pages across four categories: Bitcoin Protocol, Bitcoin Infrastructure & Development, Lightning Network, and Crypto Economics & User Behavior.

---

## Session: 10 June 2026

### Source Documents Compiled

| File | Title | Author(s) | Year |
|------|-------|-----------|------|
| `raw/bitcoin.pdf` | Bitcoin: A Peer-to-Peer Electronic Cash System | Satoshi Nakamoto | 2008 |
| `raw/lightning-network-paper.pdf` | The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments | Joseph Poon, Thaddeus Dryja | 2016 |
| `raw/work1049.pdf` | Crypto carry trades: cheaper funding, higher returns? (BIS WP No. 1049) | Giulio Cornelli, Sebastian Doerr, Jon Frost, Leonardo Gambacorta | 2022 |
| `raw/dokumen.pub_mastering-bitcoin-programming-the-open-blockchain-3nbsped-1098150090-9781098150099.pdf` | Mastering Bitcoin: Programming the Open Blockchain (3rd Ed.) | Andreas M. Antonopoulos, David A. Harding | 2023 |

### Entity Pages Created (30)

**Bitcoin Protocol (20):**
- `bitcoin.md` — Bitcoin overview *(updated)*
- `blockchain.md` — Blockchain data structure
- `proof-of-work.md` — Proof-of-Work consensus
- `double-spending.md` — Double-spending problem
- `mining.md` — Block creation and coin issuance
- `consensus.md` — Distributed agreement mechanism *(updated)*
- `transactions.md` — Value transfer via digital signatures *(updated)*
- `digital-signatures.md` — Cryptographic ownership proofs *(updated)*
- `merkle-tree.md` — Hash tree for verification *(updated)*
- `simplified-payment-verification.md` — Lightweight payment verification
- `timestamp-server.md` — Time-proof mechanism
- `privacy-in-bitcoin.md` — Pseudonymity in the system
- `keys-and-addresses.md` — Private keys, public keys, address formats **(new)**
- `script.md` — Bitcoin Script language **(new)**
- `segregated-witness.md` — SegWit protocol upgrade **(new)**
- `transaction-fees.md` — Fee structure, RBF, CPFP **(new)**
- `timelocks.md` — Lock time, OP_CLTV, OP_CSV **(new)**
- `hard-forks-and-soft-forks.md` — Consensus rule changes **(new)**
- `mining-pools.md` — Pooled mining operations **(new)**
- `taproot.md` — Schnorr signatures, MAST, Tapscript **(new)**

**Lightning Network (6):**
- `lightning-network.md` — Layer-2 scaling protocol
- `payment-channels.md` — Off-chain bidirectional channels
- `hashed-timelock-contract.md` — HTLC conditional payments
- `multi-hop-routing.md` — Trustless multi-channel routing
- `revocable-sequence-maturity-contract.md` — RSMC state revocation
- `transaction-malleability.md` — Malleability issue and fixes

**Crypto Economics (5):**
- `retail-investors.md` — Retail investor behavior
- `whales-and-krill.md` — Large vs small holder dynamics
- `crypto-adoption.md` — Global crypto adoption patterns
- `speculative-investment.md` — Speculative trading behavior
- `consumer-protection.md` — Regulatory and ethical concerns

### Cross-References
Internal links use `[[brackets]]` throughout. Pages cross-reference related concepts for easy navigation.

### New Concepts from Mastering Bitcoin 3rd Edition
The 2023 edition added coverage of Schnorr signatures, Taproot, Tapscript, MAST, SegWit internals, HD wallets (BIP32/BIP39), Script language details, transaction fee mechanics (RBF, CPFP, package relay), timelocks (OP_CLTV, OP_CSV), compact block filters (BIP158), hard fork/soft fork activation, mining pool operations, and test blockchains (testnet, signet, regtest).

---

*Compiled from PDF source documents using pdftotext extraction.*
