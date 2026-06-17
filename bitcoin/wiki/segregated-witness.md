# Segregated Witness

**Summary:** A soft fork protocol upgrade that separates transaction signatures (witness data) from the transaction ID, fixing transaction malleability and increasing block capacity.

**Explanation:** Segregated Witness (SegWit) activated on the Bitcoin network in August 2017 as a backward-compatible soft fork. Before SegWit, signature data was included in the calculation of a transaction's ID (txid), making it possible for third parties to alter signature data and change the txid before confirmation — a problem known as [[Transaction Malleability]].

SegWit solves this by moving signature data (the "witness") into a separate witness structure that is not included in the txid calculation. This eliminates circular dependencies and both third-party and second-party malleability. Key changes include:
- **Witness program:** A new output script template starting with 0–16 followed by 2–40 bytes of data.
- **Witness structure:** A new transaction field separate from inputs and outputs that contains authentication data.
- **Block weight limit:** Replaced the legacy 1 MB block size limit with a 4 million weight unit (WU) limit, effectively increasing block capacity to approximately 2–4 MB.

SegWit also enabled second-layer protocols like the [[Lightning Network]] by fixing transaction malleability, and introduced the Bech32 address format for native SegWit outputs, which have lower fees and improved error detection.

**Related:** [[Transaction Malleability]], [[Lightning Network]], [[Transactions]], [[Script]], [[Keys and Addresses]], [[Consensus]]
