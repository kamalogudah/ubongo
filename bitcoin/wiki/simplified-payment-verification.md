# Simplified Payment Verification

**Summary:** A method for verifying Bitcoin payments without running a full network node, using only block headers and Merkle proofs.

**Explanation:** Simplified Payment Verification (SPV) allows a user to verify that a transaction is included in the [[Blockchain]] without downloading and validating the entire chain. The SPV client only needs to keep block headers of the longest [[Proof-of-Work]] chain (approximately 80 bytes per block, or 4.2MB per year) and obtain the [[Merkle Tree|Merkle branch]] linking the transaction to its block. While the SPV node cannot independently verify transactions, it can confirm that the network has accepted a transaction by observing that subsequent blocks have been built on top of it. SPV verification is reliable as long as honest nodes control the network, but it is more vulnerable if an attacker overpowers the network. One mitigation strategy is to accept alerts from full nodes when they detect an invalid block. Businesses receiving frequent payments typically run their own full nodes for stronger security guarantees and faster verification.

**Related:** [[Bitcoin]], [[Blockchain]], [[Merkle Tree]], [[Proof-of-Work]], [[Consensus]]
