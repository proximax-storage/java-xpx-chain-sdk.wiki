Transaction builders are created by a factory retrieved by `BlockchainApi#transact()` call. Factory provides means to initialize defaults for transaction attributes which usually are used with default values
* transaction deadline millis - no default. Specifies number of milliseconds after builder `build()` method invocation as a transaction deadline
* network type - default retrieved from `BlockchainApi`. Network type is constant for used network
* fee calculation strategy - default is `MEDIUM`. Fee calculation strategy defines cost of a byte of transaction

## Transaction builders

Following are examples of use of transaction builders. Paragraph title matches method name on the `TransactionBuilderFactory` represented as transact object which is initialized for default deadline.

```java
// retrieve builder factory from BlockchainApi
TransactionRepository transact = api.transact();
// set default transaction deadline
transact.setDeadlineMillis(DEFAULT_DEADLINE_DURATION);
// in our examples we will b setting ZERO fee calcuation strategy - i.e. no fees
transact.setFeeCalculationStrategy(FeeCalculationStrategy.ZERO);
```

### accountLink

```java
AccountLinkTransaction unlink = transact.accountLink().unlink(publicAccount).build();
AccountLinkTransaction link = transact.accountLink().link(publicAccount).build();
```

### accountPropAddress, accountPropEntityType, accountPropMosaic

```java
      ModifyAccountPropertyTransaction<Address> trans = transact.accountPropAddress()
            .propertyType(AccountPropertyType.BLOCK_ADDRESS)
            .modifications(Arrays
                  .asList(new AccountPropertyModification<>(AccountPropertyModificationType.ADD, blocked.getAddress())))
            .build();
      ModifyAccountPropertyTransaction<UInt64Id> trans = transact.accountPropMosaic()
            .propertyType(AccountPropertyType.ALLOW_MOSAIC)
            .modifications(Arrays.asList(AccountPropertyModification.add(allowedMosaic))).build();
      ModifyAccountPropertyTransaction<EntityType> trans = transact.accountPropEntityType()
            .propertyType(AccountPropertyType.ALLOW_TRANSACTION)
            .modifications(Arrays.asList(AccountPropertyModification.add(allowedTransType))).build();

```

### aggregateBonded, aggregateComplete

```java
      AggregateTransaction escrow = transact.aggregateBonded()
            .innerTransactions(aliceToBob.toAggregate(alice.getPublicAccount()),
                  bobToAlice.toAggregate(bob.getPublicAccount()))
            .build();
      AggregateTransaction escrow = transact.aggregateComplete()
            .innerTransactions(aliceToBob.toAggregate(alice.getPublicAccount()),
                  bobToAlice.toAggregate(bob.getPublicAccount()))
            .build();

```

### aliasAddress, aliasMosaic

```java
      AliasTransaction alias = transact.aliasMosaic().link(mosaicId).namespaceId(mosaNamespaceId).build();
      AliasTransaction alias = transact.aliasAddress().link(account.getAddress()).namespaceId(accNamespaceId).build();
```

### blockchainConfig

```java
      // prepare transaction
      BlockchainConfigTransaction trans = transact.blockchainConfig().applyHeightDelta(BigInteger.valueOf(3))
            .blockchainConfig(conf).supportedEntityVersions(entities).build();
```

### blockchainUpgrade

```java
      BlockchainUpgradeTransaction trans = transact.blockchainUpgrade().upgradePeriod(upgradePeriod).newVersion(version)
            .build();
```

### lockFunds

```java
      LockFundsTransaction lock = transact.lockFunds().mosaic(NetworkCurrencyMosaic.TEN)
            .duration(BigInteger.valueOf(480)).signedTransaction(signedEscrow).build();
```

### modifyContract

```java

```

### modifyMetadata

```java

```

### mosaicDefinition

```java

```

### mosaicSupplyChange

```java

```

### multisigModification

```java

```

### registerNamespace

```java

```

### secretLock

```java

```

### secretProof

```java

```

### transfer

```java

```
