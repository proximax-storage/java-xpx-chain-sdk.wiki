<b>NOTICE</b> This page will eventually provide walk-through examples of complete feature-set. For now please refer to [integration tests](https://github.com/proximax-storage/java-xpx-chain-sdk/tree/master/src/e2e/java/io/proximax/sdk) for working examples how to use the library.

See also [JavaDoc](https://proximax-storage.github.io/java-xpx-chain-sdk/javadoc/) for SDK documentation and [Azul Documentation](https://docs.azul.com/core/#).

## Central blockchain interface ##

SDK provides notion of `BlockchainAPI` which is then used to create instances of all the services provided by the blockchain.

### Sample service retrieval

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

### Explicit network type
It is also possible to create instance directly specifying the `NetworkType` and then make sure it matches network type declared by the network as follows (using Apache `commons-lang3`)
```java
BlockchainApi api = new BlockchainApi(new URL("http://localhost:3000"), NetworkType.MAIN_NET);
Validate.isTrue(api.isNetworkTypeValid());
```
Note that the `isNetworkTypeValid()` method also loads the network type if it was not already lazy-loaded or specified in constructor.

### Network and Harvesting currencies

When working with network currency or harvest currency use MosaicFactory instances provided by the API
```java
      api.networkCurrencyMosaic().create(BigDecimal.valueOf(1.5));
      api.networkCurrencyMosaic().createAbsolute(BigInteger.valueOf(1500000));
      api.networkHarvestMosaic().create(BigDecimal.valueOf(1.5));
      api.networkHarvestMosaic().createAbsolute(BigInteger.valueOf(1500));
```
It is possible to specify non-default Mosaic Factory in BlockchainApi constructor
```java
BlockchainApi api = new BlockchainApi(new URL("http://localhost:3000"), NetworkType.MAIN_NET, currencyFactory, harvestFactory);
```

## Transaction builders

BlockchainApi provides `transact()` method which returns instance of `TransactionBuilderFactory`. See [[Transaction builders]] for complete reference.

## Data repositories

Retrieval and submission of data from/to the blockchain is realized via several repositories. See [[Data repositories]] for reference.

<p align="right"><i><sub>Copyright (c) 2019 ProximaX Limited</sub></i></p>