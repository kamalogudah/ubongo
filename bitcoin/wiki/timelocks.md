# Timelocks

**Summary:** Mechanisms in Bitcoin that restrict when a transaction can be included in a block or when funds can be spent.

**Explanation:** Timelocks are a fundamental building block for Bitcoin contracts, enabling time-restricted spending conditions. They come in two varieties: absolute and relative.

**Absolute timelocks** specify a concrete point in time (block height or Unix epoch time) before which a transaction cannot be mined:
- **Transaction lock time:** A field in every transaction that restricts when the transaction can be included in a block. Values below 500,000,000 represent block height; values above represent Unix epoch time.
- **OP_CHECKLOCKTIMEVERIFY (OP_CLTV):** A script opcode (BIP65) that enforces an absolute timelock on a specific output, preventing it from being spent before a specified time.

**Relative timelocks** specify an elapsed time from the confirmation of the UTXO being spent:
- **Sequence number (BIP68):** A per-input field that enforces a relative timelock based on the age of the referenced output.
- **OP_CHECKSEQUENCEVERIFY (OP_CSV):** A script opcode (BIP112) enforcing relative timelocks in scripts, commonly used in [[Payment Channels]] and the [[Lightning Network]] to ensure old commitment transactions cannot be broadcast immediately.

Timelocks are essential for [[Hashed Timelock Contract|HTLCs]], [[Revocable Sequence Maturity Contract|RSMCs]], and bidirectional payment channels, where they ensure that funds are eventually returned if a counterparty fails to fulfill their obligations.

**Related:** [[Script]], [[Transactions]], [[Lightning Network]], [[Payment Channels]], [[Hashed Timelock Contract]], [[Revocable Sequence Maturity Contract]]
