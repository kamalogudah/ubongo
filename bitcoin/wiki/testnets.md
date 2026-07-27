# Testnets

**Summary:** Alternative Bitcoin networks used for development and testing without risking real bitcoin or disrupting the main network.

**Explanation:** Bitcoin has several test networks that mimic mainnet behavior while using valueless tokens. These allow developers, wallet authors, and protocol researchers to experiment with transactions, mining, and software upgrades safely.

The main test networks are:
- **Testnet:** The original public test network. Testnet coins are separate from bitcoin and have no monetary value. Testnet uses its own genesis block and occasionally undergoes resets when coins become scarce or the chain becomes unstable.
- **Signet:** A more predictable test network where blocks are signed by one or more trusted signers rather than mined through proof-of-work. Signet eliminates the instability of testnet mining and allows reproducible chain states, making it ideal for application testing.
- **Regtest (Regression Test Mode):** A local, private network mode. A developer runs their own local blockchain and can generate blocks instantly via RPC. Regtest is perfect for automated integration tests because the environment is fully controlled.

All three networks use slightly different address prefixes and network magic bytes so that wallets do not accidentally confuse test transactions with real ones. For example, Testnet uses addresses beginning with "m", "n", or "tb1", while mainnet uses "1", "3", and "bc1".

Testnets are essential for safely developing [[Bitcoin Core]], wallets, [[Lightning Network]] implementations, and other applications before deploying to mainnet.

**Related:** [[Bitcoin]], [[Bitcoin Core]], [[Mining]], [[Lightning Network]], [[Transactions]]
