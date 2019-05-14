Official ProximaX Sirius Blockchain SDK Library in Java.

The ProximaX Sirius Catapult Chain Java SDK is a Java library for interacting with the Sirius Blockchain. It provides a complete library set coverage, and supports synchronous and asynchronous requests. This SDK can be used with JVM-based languages like Java, Kotlin, Scala.

## Use the library ##

This library requires use of Java8. SDK is published to [Maven Central](https://search.maven.org/). 

[[Examples section|Examples]] provides walkthrough of the SDK use. Check [integration tests](https://github.com/proximax-storage/java-xpx-catapult-sdk/tree/master/src/integration-test/java/io/proximax/sdk) for working examples how to use the library.

To include library and its dependencies, add following to your build script:

### Maven ###

```xml
<dependency>
    <groupId>io.proximax</groupId>
    <artifactId>java-xpx-catapult-sdk</artifactId>
    <version>0.1.0</version>
</dependency>
```

### Gradle ###

```gradle
compile 'io.proximax:java-xpx-catapult-sdk:0.1.0'
```

## Contribution ##

We'd love to get more people involved in the project. Please feel free to [raise issue](https://github.com/proximax-storage/java-xpx-catapult-sdk/issues/new) or PR and we'll review your contribution. All jUnit tests and all integration tests need to pass for pull requests.

### Build from source code ###

1. clone repository https://github.com/proximax-storage/java-xpx-catapult-sdk and `cd` to the working tree
2. set variable `JAVA_HOME` to the location of Java8 JDK
3. run build and jUnit tests `./gradlew build`
4. find the SDK jar in `build/jars`

### Run integration tests ###

Integration tests are not executed during build by default because they use actual network and burn tokens. To run integration tests you need to do following

1. set environment variable `SEED_ACCOUNT_PRIVATE_KEY` to private key of account that has some network currency (20 should be enough). Tests try to recover the funds back to the seed account but can fail
2. run integration tests `./gradlew integrationTest`

## License ##

Project is licensed under Apache License Version 2.0. See [LICENSE](https://github.com/proximax-storage/java-xpx-catapult-sdk/blob/master/LICENSE) file for details.

<p align="right"><i><sub>Copyright (c) 2019 ProximaX Limited</sub></i></p>