Transaction builders are created by a factory retrieved by `BlockchainApi#transact()` call. Factory provides means to initialize defaults for transaction attributes which usually are used with default values
* transaction deadline millis - no default. Specifies number of milliseconds after builder `build()` method invocation as a transaction deadline
* network type - default retrieved from `BlockchainApi`. Network type is constant for used network
* fee calculation strategy - default is `MEDIUM`. Fee calculation strategy defines cost of a byte of transaction

## accountLink

## accountPropAddress, accountPropEntityType, accountPropMosaic

## aggregateBonded, aggregateComplete

## aliasAddress, aliasMosaic

## blockchainConfig

## blockchainUpgrade

## lockFunds

## modifyContract

## modifyMetadata

## mosaicDefinition

## mosaicSupplyChange

## multisigModification

## registerNamespace

## secretLock

## secretProof

## transfer
