# Double-Spending

**Summary:** The risk that a digital currency can be spent more than once, which Bitcoin solves without a trusted third party.

**Explanation:** Double-spending is the fundamental problem that [[Bitcoin]] solves. In digital cash systems, a user could potentially spend the same digital token multiple times because digital information can be copied. Before Bitcoin, the standard solution was to introduce a trusted central authority (a mint or bank) that checked every transaction. Bitcoin eliminates the need for this trusted party by using a peer-to-peer network where all transactions are publicly announced, and participants collectively agree on a single history of transaction order through the [[Proof-of-Work]] mechanism. Nodes will not accept a block containing double-spent transactions, and the longest [[Blockchain]] serves as proof of which transaction came first. The probability of a successful double-spend attack decreases exponentially as confirmations accumulate.

**Related:** [[Bitcoin]], [[Blockchain]], [[Proof-of-Work]], [[Consensus]], [[Transactions]]
