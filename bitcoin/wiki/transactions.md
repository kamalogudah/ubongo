# Transactions

**Summary:** The basic unit of value transfer in Bitcoin, composed of inputs and outputs that transfer control of coins through digital signatures.

**Explanation:** A Bitcoin transaction transfers value by consuming unspent transaction outputs (UTXOs) as inputs and creating new outputs. Transactions have a structured serialization format including version, inputs, outputs, lock time, and (for SegWit transactions) a witness structure.

**Inputs** reference previous transaction outputs (outpoint) and provide authentication data (signatures or scripts) proving authorization to spend. The **sequence** field in each input enables relative timelocks and RBF signaling.

**Outputs** specify an amount in satoshis and an output script ([[Script|scriptPubKey]]) defining spending conditions. Change outputs return surplus funds to the sender.

**Lock time** restricts when a transaction can be included in a block — either a specific block height or Unix timestamp.

**Coinbase transactions** are special first transactions in each block. Unlike regular transactions, they create new bitcoins from the block subsidy plus [[Transaction Fees]] and do not spend existing UTXOs.

**Weight and vbytes:** Bitcoin uses a weight-based block size limit (4 million weight units). SegWit transactions have lower weight per byte, reducing fees. Fee rates are measured in sat/vbyte or sat/weight.

With [[Segregated Witness]], signature data was moved to a separate witness structure, removing it from the txid calculation and enabling improvements like the [[Lightning Network]].

**Related:** [[Bitcoin]], [[Digital Signatures]], [[Blockchain]], [[Double-Spending]], [[Mining]], [[Segregated Witness]], [[Script]], [[Transaction Fees]], [[Timelocks]], [[Keys and Addresses]]
