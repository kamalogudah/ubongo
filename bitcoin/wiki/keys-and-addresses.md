# Keys and Addresses

**Summary:** Cryptographic keys and derived addresses form the basis of ownership and transaction authorization in Bitcoin.

**Explanation:** A Bitcoin private key is a randomly generated 256-bit number that grants control over the associated bitcoins. From this private key, a public key is derived using elliptic curve cryptography (secp256k1). Bitcoin addresses are human-readable representations derived from public keys or scripts, enabling users to receive funds.

Addresses have evolved through several formats:
- **P2PK (Pay to Public Key):** The original Bitcoin address format, using a raw public key directly.
- **P2PKH (Pay to Public Key Hash):** Legacy address format starting with "1", created by hashing the public key.
- **P2SH (Pay to Script Hash):** Addresses starting with "3", allowing payments to arbitrary scripts.
- **Bech32 (SegWit v0):** Native SegWit addresses starting with "bc1", offering lower fees and improved features.
- **Bech32m (SegWit v1):** Taproot addresses also starting with "bc1", supporting Taproot spending conditions.

The principle of "your keys, your coins" is fundamental: whoever controls the private keys controls the funds. Modern wallets use Hierarchical Deterministic (HD) key generation (BIP32) with recovery codes (BIP39) so that all keys can be derived from a single seed phrase, simplifying backup and recovery. See [[Bitcoin Wallet and Recovery]] for a deeper discussion of HD wallets, seed phrases, and extended public keys.

**Related:** [[Bitcoin]], [[Digital Signatures]], [[Transactions]], [[Script]], [[Segregated Witness]], [[Taproot]], [[Bitcoin Wallet and Recovery]]
