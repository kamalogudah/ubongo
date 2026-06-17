# Hashed Timelock Contract

**Summary:** A conditional payment mechanism that uses cryptographic hashlocks and timelocks to enable trustless atomic payments across multiple hops.

**Explanation:** A Hashed Timelock Contract (HTLC) is the core mechanism enabling multi-hop routing in the [[Lightning Network]]. An HTLC encumbers funds such that the recipient can claim them only by revealing the preimage (R) of a known hash (hash(R)) before a timelock expires. If the preimage is not revealed in time, the funds return to the sender. This enables trustless routing across multiple [[Payment Channels]]: Alice can pay Dave through Bob and Carol by creating a chain of HTLCs with decrementing timelocks (e.g., 3 days → 2 days → 1 day). Each intermediary knows they can pull funds from upstream only if they pass the payment downstream first. When Dave reveals R to claim payment, R propagates back through the chain, settling all contracts. HTLCs ensure that no party can steal funds in transit — the worst case is that funds are temporarily locked until the timelock expires.

**Related:** [[Lightning Network]], [[Payment Channels]], [[Multi-Hop Routing]], [[Transactions]], [[Digital Signatures]]
