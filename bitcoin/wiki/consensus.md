# Consensus

**Summary:** The mechanism by which distributed nodes in the Bitcoin network agree on the canonical state of the ledger.

**Explanation:** Bitcoin achieves consensus without a central authority through its [[Proof-of-Work]] mechanism. Nodes always consider the longest chain — the one with the greatest accumulated proof-of-work — to be the correct one. They express acceptance of valid blocks by working on extending them, and reject invalid blocks by refusing to work on them. If two nodes broadcast different versions of the next block simultaneously (a fork), each works on the first one received but saves the other branch. The tie is broken when the next proof-of-work is found and one branch becomes longer. Messages are broadcast on a best-effort basis, and nodes can leave and rejoin the network at will. New transaction broadcasts do not need to reach all nodes — as long as they reach many, they will be included in a block. This "vote with CPU power" mechanism ensures that as long as honest nodes control a majority of the hashing power, the system remains secure and the honest chain grows fastest.

Consensus rules evolve over time through two types of upgrades. **Soft forks** tighten rules in a backward-compatible way — old nodes still see new blocks as valid. Examples include [[Segregated Witness]], [[Taproot]], and Timelocks (OP_CLTV, OP_CSV). **Hard forks** introduce incompatible changes requiring all nodes to upgrade or risk chain splits. Activation mechanisms have evolved from miner signaling (BIP9) to speedier methods like Taproot's "speedy trial."

**Related:** [[Bitcoin]], [[Proof-of-Work]], [[Blockchain]], [[Double-Spending]], [[Mining]], [[Hard Forks and Soft Forks]], [[Segregated Witness]], [[Taproot]]
