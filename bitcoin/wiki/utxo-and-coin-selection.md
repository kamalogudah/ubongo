# UTXO and Coin Selection

**Summary:** The unspent transaction output (UTXO) model tracks bitcoin ownership, with wallets selecting which outputs to spend when constructing a transaction.

**Explanation:** Bitcoin uses the UTXO model rather than account balances. Every transaction consumes one or more existing UTXOs as inputs and creates new UTXOs as outputs. A UTXO is simply an amount of bitcoin locked by a spending condition; once spent, it cannot be spent again. A user's "balance" is therefore the sum of all UTXOs their keys can unlock.

When constructing a payment, a wallet must choose which UTXOs to use. This **coin selection** problem affects transaction size, fees, and privacy:
- **Transaction size:** More inputs generally mean a larger transaction and higher fees.
- **Privacy:** Combining many small UTXOs can link previously unrelated payments to the same owner.
- **Change:** If the selected inputs exceed the payment amount, the wallet creates a change output returning the difference to itself.

Wallets use various selection strategies. **Bitcoin Core** historically used a branch-and-bound algorithm to find input sets that minimize change, while newer strategies also aim to produce smaller transactions and consolidate UTXOs opportunistically during low-fee periods.

Outputs commonly include a payment output and a change output. Because all inputs in a transaction are visible on-chain, multi-input transactions reveal that the same wallet controlled those UTXOs, a privacy trade-off inherent to the model.

**Related:** [[Transactions]], [[Keys and Addresses]], [[Transaction Fees]], [[Privacy in Bitcoin]], [[Bitcoin]]
