# Blockchain

**Summary:** An immutable, distributed ledger of transactions organized into a chain of blocks linked by cryptographic hashes.

**Explanation:** The blockchain is the core data structure of [[Bitcoin]]. It consists of a chain of blocks, where each block contains a batch of transactions, a timestamp, a reference (hash) to the previous block, and a [[Proof-of-Work]] nonce. This chaining mechanism means that altering any historical block would require redoing the proof-of-work for that block and all subsequent blocks, making the ledger practically immutable. The longest chain — the one with the most accumulated proof-of-work — is considered the canonical version by the network. Nodes can leave and rejoin the network at will, accepting the longest proof-of-work chain as proof of what happened while they were gone. The blockchain grows at a predictable rate of roughly one block every 10 minutes, with the [[Mining|mining difficulty]] adjusting periodically to maintain this rate.

**Block structure.** Each block contains an 80-byte header followed by its transactions. The header includes the previous block hash, a [[Merkle Tree|Merkle root]], timestamp, difficulty bits, and nonce — fields that together anchor the block's place in the chain and its [[Proof-of-Work]]. See [[Block Header and Blockchain Structure]] for a detailed breakdown.

**Related:** [[Bitcoin]], [[Proof-of-Work]], [[Mining]], [[Consensus]], [[Merkle Tree]], [[Timestamp Server]], [[Block Header and Blockchain Structure]]
