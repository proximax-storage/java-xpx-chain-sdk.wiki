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

Many of the builders offer convenience methods which simplify use and to some extent provide checked API for builder use. It is possible to combine the use of convenience methods and standard setters (i.e. lock funds for aggregate and then change the mosaic). Always check JavaDoc for given builder when using it.

### accountLink

```java
AccountLinkTransaction unlink = transact.accountLink().unlink(publicAccount).build();
AccountLinkTransaction link = transact.accountLink().link(publicAccount).build();
```

### accountPropAddress, accountPropEntityType, accountPropMosaic

Account properties (or account restrictions) provide means to allow or block specified addresses, entity (transaction) types or mosaics. 

```java
      // add address to list of blocked addresses
      ModifyAccountPropertyTransaction<Address> trans = transact.accountPropAddress()
            .blocked(Arrays.asList(AccountPropertyModification.add(blocked.getAddress())))
            .build();
      // add mosaic to allowed. NOTE this blacklists everything else
      ModifyAccountPropertyTransaction<UInt64Id> trans = transact.accountPropMosaic()
            .allowed(Arrays.asList(AccountPropertyModification.add(allowedMosaic))).build();
      // add entity type to allowed. NOTE this blacklists everything else
      ModifyAccountPropertyTransaction<EntityType> trans = transact.accountPropEntityType()
            .allowed(Arrays.asList(AccountPropertyModification.add(allowedTransType))).build();
```

### Aggregate transactions

#### aggregateComplete

Aggregate complete transaction allows several inner transactions to be announced as single transaction to the network. Aggregate complete transaction requires all co-signatures to be available at the time of announcement to the network. It is not required to lock funds prior to the announcement.

```java
      // wrap aliceToBob and bobToAlice to aggregate transaction. Both will need to cosign the aggregate transaction before announcement
      AggregateTransaction escrow = transact.aggregateComplete()
            .innerTransactions(aliceToBob.toAggregate(alice.getPublicAccount()),
                  bobToAlice.toAggregate(bob.getPublicAccount()))
            .build();
```

#### aggregateBonded

Aggregate bonded transaction allows several inner transactions to be announced as single transaction to the network. Aggregate bonded transaction assumes that cosignatories will provide their co-signatures after transaction announcement. It is required to lock funds for this transaction before transaction announcement.

```java
      AggregateTransaction escrow = transact.aggregateBonded()
            .innerTransactions(aliceToBob.toAggregate(alice.getPublicAccount()),
                  bobToAlice.toAggregate(bob.getPublicAccount()))
            .build();
```

#### Inner transactions

Inner transactions require signer to be specified (that identifies for example which account is the transfer made from). This can be done either via `toAggregate` method call as shown in examples above or you can use transaction builders and specify `signer` directly when transaction is instantiated.

```java
      TransactionBuilderFactory fac = api.transact();

      AggregateTransaction aggregateTx = fac.aggregateComplete().innerTransactions(
            // set signer directly
            fac.transfer().mosaics(amount).to(alice).signer(bob).build(),
            // use toAggregate
            fac.transfer().mosaics(amount).to(bob).signer(alice).build()
          ).build();
```

### lockFunds

Lock funds is mandatory for aggregate bonded transaction. Example below uses convenience method `forAggregate` which locks 10 network currency for specified `signedTransaction` for aggregate transaction.

```java
      LockFundsTransaction lock = transact.lockFunds()
            .forAggregate(BigInteger.valueOf(480), signedTransaction).build();
```
When non-default netowrk currency is used then specify the mosaic factory for the network currency

```java
      LockFundsTransaction lock = transact.lockFunds()
            .forAggregate(NetworkCurrencyMosaic.FACTORY, BigInteger.valueOf(480), signedTransaction).build();
```

It is also possible to manually define the lock

```java
      LockFundsTransaction lock = transact.lockFunds().mosaic(NetworkCurrencyMosaic.TEN)
            .duration(BigInteger.valueOf(480)).signedTransaction(signedTransaction).build();
```

### aliasAddress, aliasMosaic

Namespace can be used instead of address or mosaic when there is alias defined accordingly.

```java
      // create alias for mosaicId using mosaNamespaceId
      AliasTransaction alias = transact.aliasMosaic().link(mosaicId).namespaceId(mosaNamespaceId).build();
      // create alias for account address using accNamespaceId
      AliasTransaction alias = transact.aliasAddress().link(account.getAddress()).namespaceId(accNamespaceId).build();
```

### blockchainConfig

Blockchain configuration can be changed when signed by the nemesis account.

```java
      // prepare transaction
      BlockchainConfigTransaction trans = transact.blockchainConfig().applyHeightDelta(BigInteger.valueOf(3))
            .blockchainConfig(conf).supportedEntityVersions(entities).build();
```

### blockchainUpgrade

Blockchain upgrade defines which node version can participate in harvesting.

```java
      BlockchainUpgradeTransaction trans = transact.blockchainUpgrade().upgradePeriod(upgradePeriod).newVersion(version)
            .build();
```

### modifyContract

Contracts are defined by their content hash and duration. Contract binds 3 groups of accounts
* customers
* executors
* verifiers

```java
      ModifyContractTransaction trans = transact.contract()
            .init(contentHash, BigInteger.valueOf(100l))
            .customersModifications(MultisigCosignatoryModification.add(customer.getPublicAccount()))
            .executorsModifications(MultisigCosignatoryModification.add(executor1.getPublicAccount()),
                  MultisigCosignatoryModification.add(executor2.getPublicAccount()))
            .verifiersModifications(MultisigCosignatoryModification.add(validator1.getPublicAccount()),
                  MultisigCosignatoryModification.add(validator2.getPublicAccount()))
            .build();
```

### modifyMetadata

Metadata allow key-value pairs to be added to mosaics, namespaces and addresses.

```java
      // add metaKey->metaValue pair to the address metadata
      ModifyMetadataTransaction addToAddress = transact.modifyMetadata()
            .forAddress(address)
            .modifications(MetadataModification.add("metaKey", "metaValue"))
            .build();
      // add metaKey->metaValue pair to the namespace metadata
      ModifyMetadataTransaction addToNamespace = transact.modifyMetadata()
            .forNamespace(namespaceId)
            .modifications(MetadataModification.add("metaKey", "metaValue"))
            .build();
      // add metaKey->metaValue pair to the mosaic metadata
      ModifyMetadataTransaction addToMosaic = transact.modifyMetadata()
            .forMosaic(id)
            .modifications(MetadataModification.add("metaKey", "metaValue"))
            .build();
```

### mosaicDefinition

Create transaction to create new mosaic.

```java
      // use convenience init method to make sure all information was provided
      MosaicDefinitionTransaction trans = transact.mosaicDefinition()
            .init(nonce, id, new MosaicProperties(true, true, 6, Optional.of(BigInteger.valueOf(20))))
            .build()
```

### mosaicSupplyChange

Change supply of a mosaic. Use convenicence methods `increase` and `decrease`

```java
      // increase supply change by 10. Using convenience method increase
      MosaicSupplyChangeTransaction increaseSupply = transact.mosaicSupplyChange()
            .increase(mosaicId, BigInteger.TEN)
            .build()
      // decrease supply change by 10. Using convenience method decrease
      MosaicSupplyChangeTransaction decreaseSupply = transact.mosaicSupplyChange()
            .decrease(mosaicId, BigInteger.TEN)
            .build()
```

### multisigModification

```java
      // add 1 required approval for transactions
      ModifyMultisigAccountTransaction changeTo2of2 = transact.multisigModification().minApprovalDelta(1).build();
      // add cosig3 account as cosignatory
      ModifyMultisigAccountTransaction addCosig3 = transact.multisigModification()
            .modifications(MultisigCosignatoryModification.add(cosig3.getPublicAccount())).build();
      // make several changes to multisig account
      ModifyMultisigAccountTransaction changeToMultisig = transact.multisigModification()
            // increase minimum cosignatories for transaction approval by 1
            .minApprovalDelta(1)
            // increase minimum cosignatures for cosignatory removal by 1
            .minRemovalDelta(1)
            // add 2 cosignatories to the account
            .modifications(
                  MultisigCosignatoryModification.add(cosig1.getPublicAccount()),
                  MultisigCosignatoryModification.add(multisigAccount.getPublicAccount()))
            .build();
```

### registerNamespace

Transaction to register new namespace. Namespaces are either root or sub-namespaces creating hierarchy. Root namespace requires duration to be specified. Sub-namespaces are valid as long as root namespace is valid.

```java
      // create new namespace with namespaceName as name and validity duration of 100 blocks
      RegisterNamespaceTransaction registerNamespaceTransaction = transact.registerNamespace()
            .rootNamespace(rootName)
            .duration(BigInteger.valueOf(100))
            .build();
      // create new sub-namespace for parent namespace parentNsId with name childName
      RegisterNamespaceTransaction registerNamespaceTransaction = transact.registerNamespace()
            .subNamespace(parentNsId, childName)
            .build();
```

### secretLock, secretProof

Secret lock and secret proof are typically used for cross-chain swaps. Cross-chain swap is realized by 2 lock-proof pairs. Be careful to set up lock durations so that both parties have time to provide proofs.

```java
      // lock funds as specified
      SecretLockTransaction secretLocktx = transact.secretLock()
            // lock 10 network currency
            .mosaic(NetworkCurrencyMosaic.ONE)
            // lock will expire after 10 blocks
            .duration(BigInteger.valueOf(10))
            // lock can be released by secret that has given hash
            .secret(hashType, secretHash)
            // locked funds will be transferred to specified address
            .recipient(recipientAddress)
            .build();
      // release locked funds to recipient by providing the proof
      SecretProofTransaction secretProoftx = transact.secretProof()
            .secret(hashType, secretHash)
            .proof(secret)
            .recipient(Recipient.from(recipientAddress))
            .build();
```

### transfer

Trasfer mosaic and/or a message (see below details for plain-text and secure message) to recipient account.

```java
      TransferTransaction transfer = transact.transfer().mosaics(amount).to(recipient).message(message).build();
```

#### plaintext message

```java
     PlainMessage message = new PlainMessage("java SDK plain message test");
```

#### secure message

Secure message is encrypted by private key of sender and public key of recipient

```java
      SecureMessage message = SecureMessage.create(senderAccount.getKeyPair().getPrivateKey(),
            recipientAccount.getKeyPair().getPublicKey(),
            "java SDK secure message");
```

### exchangeAdd, exchangeRemove, exchangeOffer

Exchange functionality is based on adding offer and then other people making offers to fulfill the standing offer. it is also possible to remove the offer.

**NOTICE** that amount and cost are specified in the absolute values (e.g. 1 token with divisibility 6 is represented as `1_000_000`)

```java
         // try to purchase 1000 of EXCHANGED_MOSAIC_ID for 500 XPX
         AddExchangeOffer addOffer = new AddExchangeOffer(EXCHANGED_MOSAIC_ID, BigInteger.valueOf(1000),
               BigInteger.valueOf(500), ExchangeOfferType.BUY, BigInteger.valueOf(1000));
         ExchangeOfferAddTransaction addTrans = transact.exchangeAdd().offers(addOffer).build();

         // offer for 500 of EXCHANGED_MOSAIC_ID does not fulfill the standing offer
         ExchangeOffer offer = new ExchangeOffer(EXCHANGED_MOSAIC_ID, BigInteger.valueOf(500),
               BigInteger.valueOf(250), ExchangeOfferType.BUY, simpleAccount.getPublicAccount());
         ExchangeOfferTransaction offerTrans = transact.exchangeOffer().offers(offer).build();

         // remove the offer
         RemoveExchangeOffer removeOffer = new RemoveExchangeOffer(EXCHANGED_MOSAIC_ID, ExchangeOfferType.BUY);
         ExchangeOfferRemoveTransaction removeTrans = transact.exchangeRemove().offers(removeOffer).build();
```