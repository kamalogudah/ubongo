# Privacy in Bitcoin

**Summary:** Bitcoin provides pseudonymity rather than full anonymity, with privacy achieved through the use of anonymous public keys.

**Explanation:** Unlike traditional banking where access to information is limited to involved parties and the trusted third party, Bitcoin requires all transactions to be announced publicly. Privacy is maintained by keeping public keys anonymous — the public can see that someone is sending an amount to someone else, but without information linking the transaction to real-world identities. This is similar to stock exchanges where trade time and size are public but party identities are not. As an additional privacy measure, a new key pair should be used for each transaction to prevent linking them to a common owner. However, multi-input transactions necessarily reveal that all inputs were owned by the same owner, creating a linking risk. If a key owner is identified, all transactions associated with that key become linkable. Address reuse and the use of Bloom filters in older SPV wallets can also weaken privacy by allowing observers to correlate transactions with a single wallet.

**Related:** [[Bitcoin]], [[Transactions]], [[Digital Signatures]], [[Consensus]], [[Simplified Payment Verification]], [[Keys and Addresses]]
