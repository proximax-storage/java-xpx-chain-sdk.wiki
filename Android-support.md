Android support is currently experimental

Android API level 26 and up is directly supported by the library. Simply add it as a dependency to your application `build.gradle` file as follows and you can work with it as in any other java application.

```gradle
implementation "io.proximax:java-xpx-catapult-sdk:${javaXpxVersion}"
```
## Support for older Android API levels ##

Android API level 19 and up is supported. All that needs to be done is
1. add following dependency to your application build
```gradle
implementation 'org.threeten:threetenbp:1.4.0'
```
2. when you need to declare `TransactionDeadline` use class `DeadlineBP` instead of `Deadline`. DeadlineBP does not rely on `java.time` api and instead uses the backport library.

## Multi-dex support ##

Android has limit on maximum number of methods. You can get past this by including multidex library as dependency

```gradle
    implementation 'com.android.support:multidex:1.0.3'
```

You will then need to enable it by setting following property in application `build.gradle`

```gradle
android {
    defaultConfig {
        multiDexEnabled true
    }
}
```

## Why experimental ##

There are no automated tests written to test the functionality on Android. Listener has not been tested at all with Android.