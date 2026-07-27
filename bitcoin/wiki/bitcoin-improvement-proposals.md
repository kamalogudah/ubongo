# Bitcoin Improvement Proposals

**Summary:** The design-document process through which new features, standards, and protocol changes are proposed, discussed, and documented for Bitcoin.

**Explanation:** Bitcoin Improvement Proposals (BIPs) are the standard mechanism for proposing changes to Bitcoin. A BIP is a design document that explains a new feature, protocol change, or best practice. While BIPs are not binding, they provide a common reference that developers, researchers, and the community use to coordinate implementation.

BIPs are categorized by type:
- **Standards Track BIPs:** Affect the protocol, consensus rules, or interoperability. Examples include BIP32 (HD wallets), BIP39 (mnemonic seed phrases), BIP141 (Segregated Witness), and BIP341 (Taproot).
- **Informational BIPs:** Provide guidelines or information without proposing a protocol change.
- **Process BIPs:** Describe changes to the BIP process itself.

For consensus changes, BIPs typically specify the exact rules, activation mechanism, and rationale. Activation has evolved over time:
- **BIP9:** Miner signaling over a retargeting period, requiring a supermajority to activate.
- **Speedy trial:** A shorter signaling window with a fallback to user-activated soft fork (UASF) logic, used for Taproot activation.

The BIP process encourages public review before code is merged into [[Bitcoin Core]] or other implementations. It separates technical specification from implementation politics, giving the ecosystem a shared language for evaluating upgrades.

**Related:** [[Bitcoin Core]], [[Hard Forks and Soft Forks]], [[Segregated Witness]], [[Taproot]], [[Bitcoin Wallet and Recovery]], [[Timelocks]]
