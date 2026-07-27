# Mining Difficulty and Retargeting

**Summary:** The algorithm that adjusts the proof-of-work target every 2016 blocks to keep Bitcoin's block interval near ten minutes despite changing hash rate.

**Explanation:** Bitcoin's [[Proof-of-Work]] requires miners to find a block hash below a network-wide target. The **difficulty** is a human-readable scaling of that target: higher difficulty means a smaller target and more work required to find a valid block. Bitcoin aims for an average block time of approximately ten minutes.

Because the total mining hash rate changes over time — as new hardware joins, old hardware leaves, or electricity prices shift — the protocol adjusts the difficulty every 2016 blocks (roughly two weeks). The retargeting formula compares the actual time taken for the last 2016 blocks to the expected two weeks and scales the target accordingly:
- If blocks came too fast, difficulty increases.
- If blocks came too slow, difficulty decreases.

The adjustment is bounded by a factor of 4 in either direction per retargeting period to prevent extreme oscillations.

Several details keep retargeting stable and fair:
- **Median Time Past (MTP):** Each block's timestamp must be greater than the median of the previous 11 block timestamps, limiting timestamp manipulation.
- **Target representation:** The target is encoded in the block header's 4-byte "bits" field in compact form.
- **Extra nonce:** As ASICs exhausted the 32-bit nonce field in the block header, miners began rolling an extra nonce in the coinbase transaction to generate additional hash attempts.

Difficulty retargeting is what makes Bitcoin's issuance schedule predictable and its block time stable over the long term, regardless of how much computational power enters or leaves the network.

**Related:** [[Mining]], [[Proof-of-Work]], [[Blockchain]], [[Block Header and Blockchain Structure]], [[Consensus]]
