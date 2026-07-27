# Mining

**Summary:** The process by which new bitcoins are created and transactions are confirmed through computational work.

**Explanation:** Mining is the process where network nodes (miners) collect pending transactions into a block and compete to find a valid [[Proof-of-Work]] for it. The first miner to find a valid proof-of-work broadcasts the block to the network and is rewarded with newly created bitcoins (the block subsidy) plus any [[Transactions|transaction fees]]. This serves two purposes: it introduces new coins into circulation in a decentralized manner, analogous to gold miners expending resources to add gold to circulation, and it secures the network. By convention, the first transaction in a block is a special coinbase transaction that creates new coins owned by the block creator. Once a predetermined number of coins have entered circulation, the block subsidy will transition entirely to transaction fees, making Bitcoin inflation-free. Mining also incentivizes honest behavior — a rational attacker with more CPU power would find it more profitable to generate new coins than to attack the system and undermine the value of their own holdings.

The [[Block Header and Blockchain Structure|block header]] includes the previous block hash, Merkle root, timestamp, compact difficulty target, and nonce. Miners vary the nonce and other fields to produce a hash below the current target. Because the nonce field is only 32 bits, modern miners also roll an extra nonce inside the coinbase transaction to generate additional hash attempts.

**Difficulty adjustment.** Every 2016 blocks (approximately two weeks), the network retargets the proof-of-work difficulty based on the actual time taken for those blocks, keeping the average block interval near ten minutes. See [[Mining Difficulty and Retargeting]] for the full algorithm.

**Related:** [[Bitcoin]], [[Proof-of-Work]], [[Blockchain]], [[Consensus]], [[Transactions]], [[Mining Difficulty and Retargeting]], [[Mining Pools]], [[Block Header and Blockchain Structure]]
