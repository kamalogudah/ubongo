# Bitcoin Security and Hardware Signing

**Summary:** Security practices and tools that protect private keys, with hardware signing devices providing strong isolation between keys and internet-connected computers.

**Explanation:** Bitcoin security ultimately reduces to protecting private keys. Anyone who obtains a private key can spend the associated bitcoin, and lost keys are generally irrecoverable. Security therefore spans key generation, storage, transaction signing, backup, and recovery.

Best practices include:
- **Never reuse addresses:** A new receiving address for each transaction limits on-chain linking.
- **Keep backups offline:** Seed phrases should be written on durable media and stored in secure, geographically separated locations.
- **Use multisignature for large holdings:** Requiring M-of-N keys reduces the impact of any single key compromise.
- **Verify addresses and transaction details:** Malware can alter paste buffers or display screens.

**Hardware signing devices** (often called hardware wallets) are dedicated devices that generate and store private keys in isolated secure elements. They sign transactions internally and only export the signature, never the private key. Even if the connected computer is compromised, the keys remain protected. These devices typically display transaction amounts and recipient addresses on their own screens for user confirmation.

Bitcoin's security model also depends on network-level decentralization. An individual user secures their own keys, while the network as a whole is secured by the economic incentives of [[Mining]] and the verification work of full nodes. The system has no central point of failure and can continue operating as long as honest participants collectively control a majority of hash power and economic nodes enforce the rules.

**Related:** [[Keys and Addresses]], [[Bitcoin Wallet and Recovery]], [[Digital Signatures]], [[Mining]], [[Bitcoin Core]], [[Privacy in Bitcoin]]
