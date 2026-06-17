# Transaction Malleability

**Summary:** A property of Bitcoin transactions where the transaction ID can be altered by third parties before confirmation, breaking dependent transaction chains.

**Explanation:** Transaction malleability is a cryptographic issue in [[Bitcoin]] where the signature data in a transaction does not commit to all parts of the transaction, allowing a third party to modify certain fields (such as the signature itself) and change the transaction ID. This is critical for the [[Lightning Network]] because many transactions reference specific transaction IDs in their construction — if IDs can change, entire contract trees can be invalidated, creating a hostage scenario. The mitigation requires a soft-fork change to Bitcoin introducing new sighash types (such as SIGHASH_NOINPUT) that do not sign input transaction IDs, enabling participants to build outputs before funding transactions exist. This allows building contract states and payout conditions before a transaction is funded. Without a malleability fix, the Lightning Network requires trusted third parties or stop-gap solutions using OP_CHECKSEQUENCEVERIFY.

**Related:** [[Lightning Network]], [[Payment Channels]], [[Bitcoin]], [[Consensus]], [[Transactions]]
