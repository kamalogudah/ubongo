# Mempool and Transaction Relay

**Summary:** The mempool is each node's temporary holding area for unconfirmed transactions, governed by fee-based relay policies that propagate valid transactions across the network.

**Explanation:** When a transaction is broadcast, it is not immediately included in a block. Instead, each full node stores it temporarily in its **mempool** (memory pool) — a local data structure of unconfirmed transactions. Miners select transactions from their mempool to include in the next block, typically prioritizing those with the highest fee rate.

Transactions enter the mempool through **relay**. A node receives an inventory announcement from a peer, requests the transaction if it is new, validates it against consensus and local policy rules, and then forwards it to other peers. Relay policy is stricter than consensus rules: for example, a node may refuse to relay transactions below a minimum fee rate or with non-standard scripts, even if the transaction would be valid in a block.

Key mempool concepts:
- **Ancestors and descendants:** Transactions are evaluated as packages. A low-fee "parent" may be accepted if a high-fee "child" makes the package profitable (see [[Transaction Fees|CPFP]]).
- **Package relay:** Allows related transactions to be evaluated and relayed together, improving Layer-2 protocols like the [[Lightning Network]].
- **Transaction pinning:** Occurs when conflicting low-fee transactions prevent a desired fee-bump from entering miners' mempools, delaying confirmation.
- **Orphan pool:** Holds transactions that reference inputs not yet seen, so they can be reconsidered once the parent transaction arrives.

Because each node has its own mempool, there is no single global mempool. However, fee-paying transactions spread quickly across the network, and miners generally share similar selection incentives.

**Related:** [[Transactions]], [[Transaction Fees]], [[Mining]], [[Bitcoin Network and Node Types]], [[Bitcoin Core]], [[Lightning Network]]
