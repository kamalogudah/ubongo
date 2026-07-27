# Block Header and Blockchain Structure

**Summary:** The 80-byte block header contains the metadata linking blocks together and anchoring proof-of-work, transactions, and timestamps.

**Explanation:** A Bitcoin block consists of a fixed-size header followed by a variable-length list of transactions. The **block header** is exactly 80 bytes and contains six fields:

1. **Version (4 bytes):** Signals block-format rules and miner preferences.
2. **Previous Block Hash (32 bytes):** The hash of the preceding block's header, creating the chain.
3. **Merkle Root (32 bytes):** The root hash of the [[Merkle Tree]] committing to all transactions in the block.
4. **Timestamp (4 bytes):** The miner's claimed Unix time for the block.
5. **Difficulty Bits (4 bytes):** The compact encoding of the current proof-of-work target.
6. **Nonce (4 bytes):** A value miners increment while searching for a valid hash.

The **block hash** is the double SHA-256 of the header. For a block to be valid, this hash must be below the current difficulty target. Because each header includes the previous block's hash, changing any historical block would change its hash and break every subsequent link, making the chain immutable without redoing all the proof-of-work.

**Block height** is the number of blocks between a given block and the **genesis block** (height 0), mined by Satoshi Nakamoto on 3 January 2009. Height is a simple count; it does not depend on accumulated work, whereas the "longest chain" rule actually selects the chain with the most cumulative proof-of-work.

The blockchain grows roughly every ten minutes. Its structure enables efficient pruning and lightweight verification: a node can verify a block's integrity using only the header and Merkle branch, without storing every transaction forever.

**Related:** [[Blockchain]], [[Merkle Tree]], [[Mining]], [[Proof-of-Work]], [[Mining Difficulty and Retargeting]], [[Transactions]]
