# Bitcoin Core

**Summary:** The reference implementation of the Bitcoin protocol, maintained as open-source software that validates transactions, relays blocks, and provides the backbone of the peer-to-peer network.

**Explanation:** Bitcoin Core is the original and most widely used software implementation of the Bitcoin protocol. A node running Bitcoin Core downloads and validates every block and transaction from genesis, enforcing the complete set of consensus rules without trusting any third party. By independently verifying the entire chain, full nodes serve as the network's ultimate arbiters of which transactions and blocks are valid.

Beyond validation, Bitcoin Core performs several critical network functions:
- **Block and transaction relay:** Propagating valid data to peers through the peer-to-peer gossip network.
- **Mempool management:** Holding unconfirmed transactions and evaluating them for inclusion in future blocks.
- **Wallet services:** Managing private keys, constructing transactions, and estimating fees through built-in wallet logic and RPC interfaces.
- **RPC and APIs:** Offering programmatic interfaces (`bitcoind`) for developers, miners, and services to query chain state, broadcast transactions, and manage wallets.

Bitcoin Core development is decentralized and conservative. Changes to consensus rules undergo extensive review, testing, and discussion before release. Because Bitcoin Core nodes enforce the rules everyone else must follow, the software is often described as the network's "root of trust" — not because it is controlled by any single party, but because it embodies the protocol rules the economic majority accepts.

**Related:** [[Bitcoin]], [[Bitcoin Network and Node Types]], [[Mempool and Transaction Relay]], [[Consensus]], [[Transactions]]
