<b>NOTICE</b> This page will eventually provide walk-through examples of complete feature-set. For now please refer to [integration tests](https://github.com/proximax-storage/java-xpx-catapult-sdk/tree/master/src/e2e/java/io/proximax/sdk) for working examples how to use the library.

## Central blockchain interface ##

SDK provides notion of `BlockchainAPI` which is then used to create instances of all the services provided by the blockchain.

Here is example how to create some of the services
```java
// create instance of the API
BlockchainApi api = new BlockchainApi(new URL("http://localhost:3000"));
// create instances of the services to access the network
BlockchainRepository blockchainRepo = api.createBlockchainRepository();
NetworkRepository networkRepo = api.createNetworkRepository();
AccountRepository accountRepo = api.createAccountRepository();
TransactionRepository transactionRepo = api.createTransactionRepository();
// prepare listener
Listener listener = api.createListener();
```

It is also possible to create instance directly specifying the `NetworkType` and then make sure it matches network type declared by the network as follows (using Apache `commons-lang3`)
```java
BlockchainApi api = new BlockchainApi(new URL("http://localhost:3000"), NetworkType.MAIN_NET);
Validate.isTrue(api.isNetworkTypeValid());
```
Note that the `isNetworkTypeValid()` method also loads the network type if it was not already lazy-loaded or specified in constructor.

## Transactions

`TransactionHttp` allows caller to announce signed transactions to the network via method `announce`. This is how all transactions are submitted.

See [E2ETransferTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ETransferTest.java#L148) or any other test that submits requests to change something.

## Accounts

`AccountHttp` allows caller to query for

* account information
* incoming and outgoing transactions

See [E2EAccountTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EAccountTest.java#L41)

## Alias

It is possible to create Namespace aliases for Accounts and Mosaics. Once alias is created it is possible to use the Namespace and aliased object interchangeably.

See [E2EAliasTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EAliasTest.java#L58)

## Blockchain

`BlockchainHttp` allows caller to query for

* block information
* block transactions
* block height
* blockchain score
* blockchain storage

See [E2EBlockchainTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EBlockchainTest.java#L32)

## Metadata

Metadata allow tagging of Accounts, Mosaics and Namespaces with a key-value pairs of data. This can be used for purposes like blacklisting. 

`MetadataHttp` allows caller to query for metadata associated with account, mosaic or namespace

Metadata have following limitations

* maximum `key` length is 128 characters
* maximum `value` length is 1024 characters
* maximum number of metadata key-value pairs is 10

See [E2EMetadataTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMetadataTest.java#L58)

## Mosaics

Mosaics represent tokens on the network.

`MosaicHttp` allows caller to query for

* mosaic information by mosaic ID
* mosaic names defined as aliases for the mosaic

See [E2EMosaicTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMosaicTest.java#L52)

## Multi-signature accounts

Multi-signature account requires or allows multiple signatories to make transfers from the account.

See [E2EMultisigTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2EMultisigTest.java#L49)

## Namespaces

Namespaces are similar to domain names. Root namespace (similar to top-level domain) can be declared with several sub-namespaces.

`NamespaceHttp` allow caller to query for namespace information. Namespaces are used to create aliases to mosaics and accounts.

See [E2ENamespaceTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ENamespaceTest.java#L51)

## Secret lock and Proof

Secret Lock and Proof allow exchange of secret between parties. This can be used for cross-chain swaps.

See [E2ESecretTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ESecretTest.java#L49)

## Transfers

Transfer transaction can deliver specified amount of mosaic and message to recipient account. Message can be plain-text or secure. Secure message can be decoded only with knowledge of recipient's private key.


See [E2ETransferTest](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/src/e2e/java/io/proximax/sdk/E2ETransferTest.java#L53)

<p align="right"><i><sub>Copyright (c) 2019 ProximaX Limited</sub></i></p>