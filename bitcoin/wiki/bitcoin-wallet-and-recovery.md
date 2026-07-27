# Bitcoin Wallet and Recovery

**Summary:** Software or hardware that manages private keys, enabling users to receive, store, and spend bitcoin, with modern wallets deriving all keys from a single recoverable seed phrase.

**Explanation:** A Bitcoin wallet does not store coins directly — coins exist as entries on the [[Blockchain]]. Instead, a wallet stores the private keys that authorize spending. Wallets range from simple mobile apps to sophisticated hardware devices, but all must solve the same problems: key generation, secure storage, transaction construction, and backup.

Modern wallets use **Hierarchical Deterministic (HD)** key generation standardized in **BIP32**. From a single master seed, a wallet can derive an unlimited tree of child private and public keys. This means a user only needs to back up the seed once; all future addresses are recoverable from it.

To make seeds human-readable, wallets encode them as recovery codes or **seed phrases** using **BIP39**. A BIP39 mnemonic is typically 12 or 24 English words generated from 128–256 bits of entropy. The mnemonic is run through a key-stretching function (PBKDF2) to produce the master seed. Because the seed phrase can restore all derived keys, it must be kept secret and offline.

HD wallets also support **extended public keys** (xpub/ypub/zpub), which allow a watch-only wallet to generate receiving addresses and monitor balances without exposing any private keys. This is useful for point-of-sale systems, accounting, and multisignature coordination.

Wallet types include:
- **Software wallets:** Convenient but exposed to the host device's security risks.
- **Hardware signing devices:** Store keys in dedicated secure hardware and never expose them to the internet.
- **Paper wallets:** A physical record of keys, now largely superseded by seed phrases.
- **Multisignature wallets:** Require M-of-N keys to spend, distributing trust and improving survivability.

The principle "your keys, your coins" means that whoever controls the private keys — or the seed that generates them — controls the bitcoin.

**Related:** [[Keys and Addresses]], [[Bitcoin Security and Hardware Signing]], [[Digital Signatures]], [[Transactions]], [[Script]]
