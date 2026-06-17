# Payment Channels

**Summary:** A bidirectional mechanism allowing two parties to conduct multiple off-chain transactions while only recording two on-chain transactions (funding and settlement).

**Explanation:** Payment channels are the foundational building block of the [[Lightning Network]]. Two parties fund a 2-of-2 multisignature address on the [[Blockchain]] (the Funding Transaction), creating a channel. They can then update their balances off-chain through a series of Commitment Transactions, each reflecting the current distribution of funds. Only the latest Commitment Transaction is valid — old states can be revoked using [[Revocable Sequence Maturity Contract|Revocable Sequence Maturity Contracts (RSMCs)]], where if a party broadcasts an old state, the counterparty can claim all channel funds as a penalty. Both parties can cooperatively close the channel at any time by broadcasting the latest Commitment Transaction, settling on-chain. If one party becomes unresponsive, the other can close unilaterally. This mechanism allows an unlimited number of off-chain payments while only requiring two on-chain transactions per channel.

**Related:** [[Lightning Network]], [[Hashed Timelock Contract]], [[Revocable Sequence Maturity Contract]], [[Transactions]], [[Bitcoin]]
