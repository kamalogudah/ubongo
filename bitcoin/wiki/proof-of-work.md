# Proof-of-Work

**Summary:** A consensus mechanism requiring participants to expend computational effort to create new blocks, providing security and Sybil resistance.

**Explanation:** Proof-of-work (PoW) is the mechanism that underpins [[Bitcoin]]'s security. It involves scanning for a nonce value such that when the block header is hashed with SHA-256, the resulting hash begins with a specific number of zero bits. The average work required is exponential in the number of zero bits, while verification requires only a single hash computation. This asymmetry makes it easy to validate blocks but extremely difficult to create them. PoW also solves the representation problem in majority decision-making: instead of one-IP-address-one-vote (which can be subverted), it implements one-CPU-one-vote. The proof-of-work difficulty adjusts periodically based on a moving average targeting an average of one block every 10 minutes, compensating for changes in hardware speed and network participation.

**Related:** [[Bitcoin]], [[Blockchain]], [[Mining]], [[Consensus]], [[Double-Spending]]
