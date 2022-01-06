## Transactions

`TransactionHttp` allows caller to announce signed transactions to the network via method `announce`. This is how all transactions are submitted.

See [E2ETransferTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ETransferTest.java#L148) or any other test that submits requests to change something.

## Accounts

`AccountHttp` allows caller to query for

* get account information for an account. 
* get account information for multiple accounts.
* get account names for multiple accounts.
* get account properties for an account.
* get account properties for multiple accounts. 
* get confirmed transactions information. 
* get incoming transactions information.
* get outgoing transactions information. 
* get partial transactions information.
* get unconfirmed transactions information.
* get multisig account information.
* get multisig account graph information.

See [AccountHttpTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EAccountTest.java#L41)

## Blockchain

`BlockchainHttp` allows caller to query for

* get block information by block height.
* get block transactions by block height.
* get block information by block height.
* get block receipts by block height.
* get block storage information.
* get receipt merkle path by block height and receipt hash.
* get transaction merkle path by block height and transaction hash.
* get block height with limit by block height and block limit.

See [BlockchainHttpTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EBlockchainTest.java#L32)

## Metadata

Metadata allow tagging of Accounts, Mosaics and Namespaces with a key-value pairs of data. This can be used for purposes like blacklisting. 

`MetadataHttp` allows caller to query for metadata associated with account, mosaic or namespace

* get metadata information by composite hash
* get metadata information by list of composite hash
* Search metadata information by query params

See [MetadataHttpTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMetadataTest.java#L58)

## Mosaics

Mosaics represent tokens on the network.

`MosaicHttp` allows caller to query for

* mosaic information by mosaic ID
* mosaic names defined as aliases for the mosaic

See [E2EMosaicTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMosaicTest.java#L52)

## Multi-signature accounts

Multi-signature account requires or allows multiple signatories to make transfers from the account.

See [E2EMultisigTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMultisigTest.java#L49)

## Namespaces

Namespaces are similar to domain names. Root namespace (similar to top-level domain) can be declared with several sub-namespaces.

`NamespaceHttp` allow caller to query for namespace information. Namespaces are used to create aliases to mosaics and accounts.

See [E2ENamespaceTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ENamespaceTest.java#L51)

## Secret lock and Proof

Secret Lock and Proof allow exchange of secret between parties. This can be used for cross-chain swaps.

See [E2ESecretTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ESecretTest.java#L49)

## Transfers

Transfer transaction can deliver specified amount of mosaic and message to recipient account. Message can be plain-text or secure. Secure message can be decoded only with knowledge of recipient's private key.


See [E2ETransferTest](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ETransferTest.java#L53)

<p align="right"><i><sub>Copyright (c) 2019 ProximaX Limited</sub></i></p>