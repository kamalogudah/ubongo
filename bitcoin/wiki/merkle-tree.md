# Merkle Tree

**Summary:** A binary hash tree data structure used to efficiently verify the integrity of transactions in a block.

**Explanation:** The Merkle Tree is a crucial data structure in [[Bitcoin]] that enables efficient verification of transactions without requiring the full block data. Transactions are hashed in pairs, and those hashes are combined and hashed again, recursively, until a single root hash remains — the Merkle Root, which is stored in the [[Blockchain|block header]]. This allows for Simplified Payment Verification ([[Simplified Payment Verification|SPV]]): a lightweight client can verify that a transaction is included in a block by only downloading the block headers and the Merkle branch linking the transaction to the root, rather than the entire block. The Merkle Tree also enables efficient pruning of old blocks — once transactions are deeply buried under enough blocks, spent transactions can be discarded (stubbing off branches of the tree) while preserving the block's hash integrity. A block header without transactions is approximately 80 bytes, enabling lightweight verification for mobile and embedded devices.

Merkle trees also underpin **compact block filters** (BIP158), which use Golomb-Rice Coded Sets to provide lightweight clients with efficient privacy-preserving block data. Each block filter commits to all output scripts in the block, allowing wallets to detect relevant transactions without downloading entire blocks. These filters replace the earlier Bloom filter approach, offering better privacy and bandwidth efficiency.

**Related:** [[Bitcoin]], [[Blockchain]], [[Simplified Payment Verification]], [[Transactions]], [[Privacy in Bitcoin]], [[Block Header and Blockchain Structure]]
