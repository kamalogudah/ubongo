# Digital Signatures

**Summary:** Cryptographic primitives used in Bitcoin to prove ownership of coins and authorize transactions.

**Explanation:** In [[Bitcoin]], an electronic coin is defined as a chain of digital signatures. Each owner transfers the coin by digitally signing a hash of the previous transaction and the public key of the next owner. Digital signatures provide strong control of ownership — only the holder of the private key corresponding to a given public key can authorize spending from that address.

Two signature algorithms are used in Bitcoin:
- **ECDSA (Elliptic Curve Digital Signature Algorithm):** The original signature scheme, using the secp256k1 curve. Signatures are serialized in DER format (70–73 bytes). ECDSA requires high-quality randomness — a reused nonce reveals the private key.
- **Schnorr Signatures (BIP340):** A modern signature scheme added with [[Taproot]]. Schnorr signatures offer linearity, meaning multiple signatures can be combined into a single signature (aggregation). They support batch validation (verifying many signatures simultaneously) and produce smaller signatures (64–65 bytes). Schnorr's linearity enables scriptless multisignatures and threshold signatures that are indistinguishable from single-signer transactions on-chain.

Each signature includes a **SIGHASH flag** indicating which parts of the transaction the signature commits to: `SIGHASH_ALL` (all inputs and outputs), `SIGHASH_NONE` (no outputs), `SIGHASH_SINGLE` (only the corresponding output), and `SIGHASH_ANYONECANPAY` (only this input). Combinations such as `SINGLE | ANYONECANPAY` enable crowdfunding and complex multi-party protocols like the [[Lightning Network]].

Schnorr signatures also support **batch validation**, allowing a verifier to check many signatures almost as fast as a single one, and their **linearity** enables scriptless multisignatures and threshold signatures that are indistinguishable from single-signer transactions.

Digital signatures are part of the solution to electronic cash but are insufficient alone to prevent [[Double-Spending]] — hence the need for the [[Blockchain]] and [[Proof-of-Work]]. For [[Privacy in Bitcoin|privacy]], a new key pair should be used for each transaction to prevent linking transactions to a common owner.

**Related:** [[Bitcoin]], [[Transactions]], [[Double-Spending]], [[Privacy in Bitcoin]], [[Taproot]], [[Keys and Addresses]], [[Bitcoin Wallet and Recovery]]
