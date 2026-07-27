# Wiki Index

This wiki compiles key concepts from four source documents:

- **Bitcoin: A Peer-to-Peer Electronic Cash System** — Satoshi Nakamoto (2008)
- **The Bitcoin Lightning Network** — Joseph Poon & Thaddeus Dryja (2016)
- **Crypto trading and Bitcoin prices: evidence from a new database of retail adoption (BIS Working Paper 1049)** — Auer, Cornelli, Doerr, Frost & Gambacorta (2022/2023)
- **Mastering Bitcoin: Programming the Open Blockchain (3rd Ed.)** — Antonopoulos & Harding (2023)

## Bitcoin Protocol

| Entity | Description |
|--------|-------------|
| [[Bitcoin]] | A peer-to-peer electronic cash system without trusted third parties |
| [[Blockchain]] | An immutable chain of timestamped blocks linked by cryptographic hashes |
| [[Block Header and Blockchain Structure]] | The 80-byte header and fields that link blocks and anchor proof-of-work |
| [[Proof-of-Work]] | Consensus mechanism requiring computational effort to create blocks |
| [[Mining Difficulty and Retargeting]] | Difficulty target adjustment that keeps block times near ten minutes |
| [[Double-Spending]] | The fundamental problem of digital cash that Bitcoin solves |
| [[Mining]] | The process of creating new blocks and issuing new coins |
| [[Consensus]] | How distributed nodes agree on the canonical state of the ledger |
| [[Transactions]] | Value transfers authorized through digital signatures |
| [[UTXO and Coin Selection]] | Unspent outputs, change, and wallet input-selection algorithms |
| [[Digital Signatures]] | Cryptographic proof of ownership used in transaction authorization |
| [[Merkle Tree]] | A hash tree enabling efficient transaction verification |
| [[Simplified Payment Verification]] | Lightweight verification using only block headers |
| [[Timestamp Server]] | Mechanism proving data existed at a given time |
| [[Privacy in Bitcoin]] | Pseudonymity through anonymous public keys |
| [[Keys and Addresses]] | Private keys, public keys, and address formats for receiving funds |
| [[Script]] | Bitcoin's stack-based scripting language for spending conditions |
| [[Segregated Witness]] | Protocol upgrade separating signatures from transaction IDs |
| [[Transaction Fees]] | Fee-rate auction mechanism for block space allocation |
| [[Timelocks]] | Time-constrained spending conditions (lock time, CLTV, CSV) |
| [[Hard Forks and Soft Forks]] | Consensus rule change mechanisms for protocol upgrades |
| [[Mining Pools]] | Cooperative groups smoothing mining income variance |
| [[Taproot]] | Upgrade adding Schnorr signatures, MAST, and Tapscript |

## Bitcoin Infrastructure & Development

| Entity | Description |
|--------|-------------|
| [[Bitcoin Core]] | The reference implementation and full-node software of the Bitcoin protocol |
| [[Bitcoin Network and Node Types]] | Peer-to-peer gossip network, full nodes, SPV clients, and relay |
| [[Bitcoin Wallet and Recovery]] | Wallets, HD key derivation (BIP32), and seed-phrase recovery (BIP39) |
| [[Bitcoin Security and Hardware Signing]] | Key protection, multisig, and hardware signing devices |
| [[Bitcoin Improvement Proposals]] | Design-document process for protocol standards and upgrades |
| [[Testnets]] | Testnet, Signet, and Regtest networks for safe development |
| [[Mempool and Transaction Relay]] | Temporary holding of unconfirmed transactions and network propagation |

## Lightning Network

| Entity | Description |
|--------|-------------|
| [[Lightning Network]] | A second-layer scaling protocol for instant, low-cost Bitcoin payments |
| [[Payment Channels]] | Off-chain bidirectional payment mechanism between two parties |
| [[Hashed Timelock Contract]] | Conditional payments using hash and time locks |
| [[Multi-Hop Routing]] | Trustless payment routing across multiple channels |
| [[Revocable Sequence Maturity Contract]] | Secure off-chain state updates with penalty for cheating |
| [[Transaction Malleability]] | Cryptographic weakness enabling transaction ID alteration |

## Crypto Economics & User Behavior

| Entity | Description |
|--------|-------------|
| [[Retail Investors]] | Non-professional investors driving crypto market adoption |
| [[Whales and Krill]] | Large vs small holder dynamics during market fluctuations |
| [[Crypto Adoption]] | Global uptake driven by speculation and mobile app access |
| [[Speculative Investment]] | Price-chasing behavior as the dominant crypto use case |
| [[Consumer Protection]] | Regulatory concerns around retail investor losses |

---

**Total: 40 entity pages**
