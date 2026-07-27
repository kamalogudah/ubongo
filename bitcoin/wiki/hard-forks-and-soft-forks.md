# Hard Forks and Soft Forks

**Summary:** Two types of consensus rule changes that enable Bitcoin protocol evolution, differing in backward compatibility and activation requirements.

**Explanation:** Bitcoin's consensus rules determine which blocks and transactions are valid. Changing these rules requires network-wide coordination and comes in two forms:

**Hard forks** introduce new rules that are incompatible with older nodes. Blocks valid under the new rules may be invalid under the old rules, causing nodes that do not upgrade to follow a separate chain. Hard forks require near-unanimous consent from the economic majority to avoid a persistent chain split. Examples include Bitcoin Cash (increasing block size) and Bitcoin's own block size limit increase that never activated.

**Soft forks** introduce new rules that tighten existing constraints, making previously valid blocks invalid under the new rules. Crucially, old nodes still see all new blocks as valid (since old nodes are more permissive). Soft forks require only a majority of miners to signal readiness, plus broad economic support to prevent reorgs. Examples include:
- **Pay to Script Hash (P2SH):** enabled complex scripts via short addresses
- **Segregated Witness (SegWit):** fixed malleability and increased capacity
- **OP_CHECKLOCKTIMEVERIFY (BIP65):** enabled absolute timelocks in scripts
- **OP_CHECKSEQUENCEVERIFY (BIP112):** enabled relative timelocks
- **Taproot (BIP341):** improved privacy and smart contract flexibility

Activation mechanisms have evolved from miner signaling (BIP9) to the "speedy trial" approach used for Taproot, where miners signal readiness during a predefined period. This ensures the upgrade has both hash rate and economic support before activating. These mechanisms are documented through the [[Bitcoin Improvement Proposals|BIP process]] and implemented in [[Bitcoin Core]] and other node software.

**Related:** [[Consensus]], [[Segregated Witness]], [[Taproot]], [[Mining]], [[Bitcoin]], [[Timelocks]], [[Bitcoin Improvement Proposals]], [[Bitcoin Core]]
