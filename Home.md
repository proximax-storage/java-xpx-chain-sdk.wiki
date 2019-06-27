Official ProximaX Sirius Blockchain SDK Library in Java.

The ProximaX Sirius Catapult Chain Java SDK is a Java library for interacting with the Sirius Blockchain. It provides a complete library set coverage, and supports synchronous and asynchronous requests. This SDK can be used with JVM-based languages like Java, Kotlin, Scala and in Android applications.

Current version of the library is <b>0.3.1</b>

## Use the library ##

This library requires use of Java8. Releases are published to 
* releases are published to [Maven Central](https://mvnrepository.com/artifact/io.proximax/java-xpx-chain-sdk) 
* snapshots of master branch are published to [sonatype snapshot repository](https://oss.sonatype.org/content/repositories/snapshots).

Library is supported also on Android, see [[Android support]] wiki for details.

Documentation is available here

* [[SDK reference section|SDK reference]] provides walk-through of the SDK use
* Check [integration tests](https://github.com/proximax-storage/java-xpx-chain-sdk/tree/master/src/e2e/java/io/proximax/sdk) for working examples how to use the library
* Latest JavaDoc is published [here](https://proximax-storage.github.io/java-xpx-chain-sdk/javadoc/) but you can also use JavaDoc jar from specific [release](https://github.com/proximax-storage/java-xpx-chain-sdk/releases)

To include library and its dependencies, add following to your build script:

### Maven ###

```xml
<dependency>
    <groupId>io.proximax</groupId>
    <artifactId>java-xpx-chain-sdk</artifactId>
    <version>${javaXpxVersion}</version>
</dependency>
```

### Gradle ###

```gradle
compile "io.proximax:java-xpx-chain-sdk:${javaXpxVersion}"
```

## Contribution ##

We'd love to get more people involved in the project. Please feel free to [raise issue](https://github.com/proximax-storage/java-xpx-chain-sdk/issues/new) or PR and we'll review your contribution. 

See [[Development]] page for details on how to build the library and verify that your changes meet requirements.

## License ##

Project is licensed under Apache License Version 2.0. See [LICENSE](https://github.com/proximax-storage/java-xpx-chain-sdk/blob/master/LICENSE) file for details.

<p align="right"><i><sub>Copyright (c) 2019 ProximaX Limited</sub></i></p>