# Bitcoin Network and Node Types

**Summary:** The peer-to-peer gossip network that propagates transactions and blocks among nodes running the Bitcoin protocol.

**Explanation:** The Bitcoin network is a decentralized, permissionless peer-to-peer system. Nodes discover each other through DNS seeds, hard-coded seed nodes, and peer exchange messages. Once connected, nodes gossip transactions and blocks, validate them against consensus rules, and relay only valid data to their peers.

Several node types participate in the network:
- **Full nodes:** Download and validate every block and transaction from genesis. They enforce consensus rules independently and represent the strongest security model. [[Bitcoin Core]] is the most common full-node implementation.
- **Lightweight / SPV clients:** Verify only block headers and use [[Merkle Tree|Merkle proofs]] to confirm transaction inclusion. They rely on full nodes for transaction data, trading some security for lower resource usage.
- **Mining nodes:** Specialized full nodes that assemble candidate blocks and perform [[Proof-of-Work]].
- **Pruned nodes:** Full nodes that discard older block data after validation to save disk space while still enforcing all rules.
- **Archive nodes:** Full nodes that retain the entire historical blockchain for bootstrapping other nodes.

Transactions propagate through an **inventory** (inv) system: a node announces the hash of a new transaction or block to peers, and peers request the full data only if they do not already have it. This prevents redundant bandwidth usage.

Lightweight clients originally used **Bloom filters** to request relevant transactions from full nodes, but this leaked privacy. Modern lightweight clients increasingly use **compact block filters** (BIP158), where full nodes build filters for each block and clients download only the filters and matching blocks.

**Related:** [[Bitcoin]], [[Bitcoin Core]], [[Simplified Payment Verification]], [[Mempool and Transaction Relay]], [[Mining]], [[Merkle Tree]]
