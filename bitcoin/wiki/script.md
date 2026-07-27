# Script

**Summary:** Bitcoin's stack-based scripting language used to define spending conditions for transaction outputs.

**Explanation:** Bitcoin Script is a Forth-like, stack-based programming language embedded in transactions. Every transaction output contains a script (the output script or `scriptPubKey`) that sets the conditions for spending it. A spending transaction provides an input script (`scriptSig`) or witness data that satisfies those conditions. Full nodes validate transactions by executing both scripts together — if the result is TRUE, the spend is authorized.

Script is deliberately **Turing-incomplete** — it has no loops or complex flow control, ensuring predictable execution and preventing denial-of-service attacks. It is also **stateless** — no state persists between script executions, ensuring deterministic validation across all nodes.

Common script patterns include:
- **P2PKH:** `OP_DUP OP_HASH160 <Key Hash> OP_EQUALVERIFY OP_CHECKSIG` — requires a signature and public key matching the hash.
- **P2SH:** Allows payments to the hash of a redeem script, enabling complex conditions like multisignature.
- **Multisignature:** Uses `OP_CHECKMULTISIG` to require M-of-N signatures.
- **OP_RETURN:** Records arbitrary data on the blockchain without spendable outputs.
- **Conditional clauses:** `OP_IF`/`OP_ELSE`/`OP_ENDIF` enable different spending paths based on conditions.

Script opcodes include cryptographic operations (`OP_CHECKSIG`, `OP_HASH160`), timelock enforcement (`OP_CHECKLOCKTIMEVERIFY`, `OP_CHECKSEQUENCEVERIFY`), and arithmetic operators.

Modern upgrades have extended Script's capabilities. [[Segregated Witness]] introduced a separate witness structure and versioned scripts. [[Taproot]] uses [[Taproot|Tapscript]] with Schnorr signatures and `OP_CHECKSIGADD`, enabling complex contracts that look like simple payments when spent cooperatively.

**Related:** [[Transactions]], [[Digital Signatures]], [[Segregated Witness]], [[Taproot]], [[Timelocks]], [[Keys and Addresses]], [[Bitcoin Wallet and Recovery]]
