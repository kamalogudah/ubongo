# Taproot

**Summary:** A 2021 soft fork upgrade that improves Bitcoin's privacy, efficiency, and smart contract flexibility by combining Schnorr signatures, Merklized Alternative Script Trees (MAST), and the Tapscript scripting language.

**Explanation:** Taproot (activated November 2021 via BIP341/BIP342) is a major protocol upgrade that introduces three interrelated technologies:

**Schnorr Signatures (BIP340):** A new signature algorithm replacing ECDSA for SegWit v1 outputs. Schnorr signatures offer key advantages:
- **Linearity:** Multiple signatures can be combined into a single signature, enabling efficient multisignature setups indistinguishable from single-signer transactions.
- **Batch validation:** Multiple Schnorr signatures can be verified simultaneously, roughly doubling verification throughput.
- **Smaller size:** Schnorr signatures are 64–65 bytes vs. ECDSA's 70–73 bytes.

**MAST (Merklized Alternative Script Trees):** Complex spending conditions are encoded as a Merkle tree of scripts. Only the executed script branch is revealed on-chain, not the entire contract, improving privacy and reducing transaction size.

**Tapscript:** A slightly modified version of Bitcoin [[Script]] used with Taproot. It removes `OP_CHECKMULTISIG`/`OP_CHECKMULTISIGVERIFY` in favor of the new `OP_CHECKSIGADD` opcode, and all signatures use the Schnorr algorithm.

Taproot enables two spending modes:
- **Keypath spend:** A single signature from all participants, indistinguishable from a regular payment — the most efficient and private path.
- **Scriptpath spend:** Revealing a specific script from the MAST tree plus the Taproot internal key.

The upgrade makes complex contracts (like [[Lightning Network]] channels and multisignature wallets) more private, cheaper, and indistinguishable from simple payments on-chain.

**Related:** [[Digital Signatures]], [[Script]], [[Segregated Witness]], [[Keys and Addresses]], [[Consensus]], [[Hard Forks and Soft Forks]]
