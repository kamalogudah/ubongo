# Revocable Sequence Maturity Contract

**Summary:** A mechanism that enables off-chain balance updates by making old channel states punishable if broadcast to the blockchain.

**Explanation:** Revocable Sequence Maturity Contracts (RSMCs) are the mechanism that makes [[Payment Channels]] secure. When two parties update their channel balance with a new Commitment Transaction, they exchange private keys that would allow the counterparty to claim all channel funds if an old state were broadcast. This provides a strong disincentive against cheating — attempting to cheat guarantees losing everything. RSMCs use a structure with two outputs per party: one encumbered by a 1000-block relative timelock (OP_CHECKSEQUENCEVERIFY) and one without. The timelocked output can be superseded by the counterparty using the disclosed private keys. This enables both parties to safely update balances off-chain an unlimited number of times, knowing that only the latest state can be broadcast without penalty. RSMCs are foundational to making the [[Lightning Network]] trustless.

**Related:** [[Lightning Network]], [[Payment Channels]], [[Hashed Timelock Contract]], [[Consensus]], [[Transactions]]
