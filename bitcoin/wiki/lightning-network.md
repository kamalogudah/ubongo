# Lightning Network

**Summary:** A second-layer protocol on top of Bitcoin enabling instant, low-cost micropayments through a network of payment channels.

**Explanation:** The Lightning Network is a decentralized system for off-chain transactions that addresses Bitcoin's scalability limitations. It enables two parties to transact without broadcasting every transaction to the [[Blockchain]], only settling the final net result on-chain when the channel closes. This dramatically increases transaction throughput — enabling billions of users with minimal on-chain footprint. The network uses [[Hashed Timelock Contract|Hashed Timelock Contracts (HTLCs)]] to route payments across multiple channels without requiring trust between intermediaries. [[Payment Channels]] allow parties to update balances off-chain through [[Revocable Sequence Maturity Contract|Revocable Sequence Maturity Contracts (RSMCs)]], invalidating old states. Fees on the Lightning Network are expected to be significantly lower than on-chain fees, paid for time-value of locked funds and counterparty risk. The protocol requires fixes to [[Transaction Malleability]] in Bitcoin to function securely.

**Related:** [[Payment Channels]], [[Hashed Timelock Contract]], [[Multi-Hop Routing]], [[Transaction Malleability]], [[Bitcoin]]
