# Timestamp Server

**Summary:** A system that proves that data existed at a particular time by hashing items into a chain of timestamps.

**Explanation:** The timestamp server is the foundational idea behind [[Bitcoin]]'s [[Blockchain]]. It works by taking a hash of a block of items and widely publishing the hash, proving that the data existed at that time. Each timestamp includes the previous timestamp in its hash, forming a chain where each additional timestamp reinforces the ones before it. In Bitcoin, this concept is implemented in a decentralized way using [[Proof-of-Work]] — rather than publishing hashes in a newspaper or Usenet post, nodes compete to find a valid hash that satisfies the difficulty target. The timestamp proves that the data must have existed at that time, and the chronological order of transactions is computationally established.

**Related:** [[Bitcoin]], [[Blockchain]], [[Proof-of-Work]], [[Consensus]], [[Double-Spending]]
