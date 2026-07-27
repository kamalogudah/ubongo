# Mining Pools

**Summary:** Groups of miners who combine their computational power to share block rewards more evenly, reducing the variance of individual mining income.

**Explanation:** As Bitcoin's [[Proof-of-Work]] difficulty has grown, individual miners — even those with powerful ASIC hardware — can go months or years without finding a block and earning a reward. Mining pools solve this by having many miners work cooperatively: the pool operator creates a candidate block, distributes low-difficulty "share" targets to miners, and miners submit proofs-of-work meeting these easier targets.

When any pool member finds a valid block for the full network difficulty, the reward (block subsidy plus [[Transaction Fees]]) is distributed among all pool members proportionally to the number of shares they contributed. This provides predictable, steady income for participants.

Pools use different payout methods:
- **Pay Per Share (PPS):** Fixed payment per valid share, regardless of whether the pool finds a block.
- **Proportional (PROP):** Rewards distributed proportionally to shares contributed for the round.
- **FPPS (Full Pay Per Share):** Includes both block subsidy and expected transaction fees.

Mining pools concentrate hashing power, which raises centralization concerns. The largest pools must be trusted to behave honestly, as a pool with majority hash rate could theoretically attempt a double-spend or reorganize the blockchain. However, pool participants can switch pools easily, creating competitive pressure. Some protocols like Stratum V2 aim to decentralize pool operations by allowing miners to construct their own block templates rather than delegating template selection entirely to the pool operator.

**Related:** [[Mining]], [[Proof-of-Work]], [[Bitcoin]], [[Consensus]], [[Transaction Fees]], [[Mining Difficulty and Retargeting]]
