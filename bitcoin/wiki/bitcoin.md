# Bitcoin

**Summary:** A peer-to-peer electronic cash system proposed by Satoshi Nakamoto in 2008 that enables online payments between two parties without a trusted third party.

**Explanation:** Bitcoin is a decentralized digital currency that uses cryptographic proof instead of trust to secure transactions. It solves the double-spending problem through a distributed timestamp server and proof-of-work consensus. Transactions are verified by network nodes and recorded in a public, immutable ledger called the [[Blockchain]]. New coins are created through [[Mining]], where nodes compete to solve computationally intensive puzzles. The system is secured by the collective hashing power of honest nodes — as long as they control a majority of CPU power, the network remains secure against attackers. Bitcoin enables pseudonymous transactions where public keys are used in place of identities, with a new key pair recommended for each transaction to preserve [[Privacy in Bitcoin|privacy]].

Bitcoin network participants include **full nodes** (which validate all transactions and can serve data to other programs), **lightweight clients** (SPV wallets that verify transactions through block headers and Merkle proofs), and **third-party API clients** (which trust a remote server for transaction data). The principle of "your keys, your coins" is central: users who control their own [[Keys and Addresses|private keys]] have full control over their funds, while those relying on custodians delegate that control.

Protocol upgrades such as [[Segregated Witness]] and [[Taproot]] have expanded Bitcoin's capabilities, fixing [[Transaction Malleability]], improving privacy, and enabling advanced smart contracts through [[Script]].

**History and user journey.** Bitcoin was introduced in 2008 by Satoshi Nakamoto and launched in January 2009 with the mining of the genesis block. New users typically start by choosing a [[Bitcoin Wallet and Recovery|wallet]], receiving a small amount of bitcoin to an address, and learning to send and receive transactions. Because the system is permissionless, anyone can run a full node, mine, or develop applications without obtaining approval.

**Related:** [[Blockchain]], [[Proof-of-Work]], [[Double-Spending]], [[Mining]], [[Merkle Tree]], [[Consensus]], [[Digital Signatures]], [[Simplified Payment Verification]], [[Keys and Addresses]], [[Script]], [[Segregated Witness]], [[Taproot]], [[Bitcoin Core]], [[Bitcoin Wallet and Recovery]]
