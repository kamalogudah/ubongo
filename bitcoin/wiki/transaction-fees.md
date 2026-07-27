# Transaction Fees

**Summary:** Fees paid to miners for including transactions in a block, determined by a fee-rate auction for limited block space.

**Explanation:** Bitcoin transaction fees are the difference between the sum of transaction inputs and outputs. Miners select transactions with the highest fee rates (measured in satoshis per virtual byte or satoshis per weight unit) to maximize their revenue within the block's weight limit.

Fee rates are estimated based on recent transaction demand. Wallets use fee estimation algorithms (such as Bitcoin Core's `estimatesmartfee` RPC) to suggest appropriate rates. Paying too low a fee rate may result in a transaction never confirming.

**Fee bumping methods:**
- **Replace By Fee (RBF):** The sender creates a new conflicting transaction paying a higher fee rate to replace the original. Opt-in RBF (BIP125) signals replacement willingness; full RBF allows replacing any unconfirmed transaction.
- **Child Pays for Parent (CPFP):** The recipient creates a new transaction spending the low-fee transaction's output, paying a high fee on the child transaction to incentivize miners to include both.
- **Package Relay:** Allows related transactions to be relayed and evaluated together for fee adequacy.
- **Transaction Pinning:** A problem where a low-fee transaction's child or replacement is prevented from confirming due to conflicting versions in the mempool.

Each block's coinbase transaction collects all fees from included transactions. As the block subsidy halves approximately every four years, fees will eventually become the sole miner reward.

**Mempool dynamics.** Fees emerge from competition for limited block space in each node's [[Mempool and Transaction Relay|mempool]]. During high demand, users must bid higher fee rates for inclusion; during low demand, even low-fee transactions confirm quickly. Fee estimators such as Bitcoin Core's `estimatesmartfee` observe recent mempool behavior to suggest rates.

**Related:** [[Transactions]], [[Mining]], [[Mining Pools]], [[Bitcoin]], [[Mempool and Transaction Relay]], [[UTXO and Coin Selection]]
