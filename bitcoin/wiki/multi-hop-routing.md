# Multi-Hop Routing

**Summary:** The process of routing payments across multiple interconnected payment channels in the Lightning Network without trusting intermediaries.

**Explanation:** Multi-hop routing enables a sender to pay any recipient in the [[Lightning Network]] even without a direct [[Payment Channels|payment channel]] between them. Using [[Hashed Timelock Contract|Hashed Timelock Contracts (HTLCs)]] with decrementing timelocks, payment is relayed through intermediary nodes. Each intermediary assumes the obligation to deliver funds to the next hop, with the time to completion decreasing with each hop. This ensures each participant can claim funds from upstream before their obligation to downstream expires. If a node becomes unresponsive, only that node's channels are closed on-chain — the rest of the network continues to novate off-chain. Route discovery can happen through observing 2-of-2 multisig outputs on the [[Blockchain]] or via third-party routing services. The network is expected to resemble the Tier-1 ISP model, with well-connected core nodes routing most traffic while edge users connect intermittently.

**Related:** [[Lightning Network]], [[Hashed Timelock Contract]], [[Payment Channels]], [[Consensus]]
