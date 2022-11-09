Starting from 6.0.0 SDK version we've removed deprecated `ECBCryptorImpl` from SDK. If you have installations of the application with MobileMessaging SDK version < [5.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/5.0.0), use `withCryptorMigration` builder method with providing old cryptor, so MobileMessaging SDK will migrate encrypted data using the new cryptor.

Check [Cryptor migration example](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-demo/src/cryptorMigration)

Declare an additional dependency in your application's build.gradle file:

```groovy
dependencies {
    ...
    implementation 'com.infobip:infobip-mobile-messaging-android-cryptor-migration:6.2.0@aar'
}
```

Provide `ECBCryptorImpl` instance to the `MobileMessaging.Builder` :

```kotlin
import org.infobip.mobile.messaging.cryptor.ECBCryptorImpl;
import org.infobip.mobile.messaging.util.DeviceInformation
...

val oldCryptor = ECBCryptorImpl(DeviceInformation.getDeviceID(application))
MobileMessaging.Builder(application)
                .withCryptorMigration(oldCryptor)
                .build()
```

<details><summary>expand to see Java code</summary>
<p>

```java
import org.infobip.mobile.messaging.cryptor.ECBCryptorImpl;
import org.infobip.mobile.messaging.util.DeviceInformation
...

ECBCryptorImpl oldCryptor = new ECBCryptorImpl(DeviceInformation.getDeviceID(getApplication()));
new MobileMessaging.Builder(getApplication())
                .withCryptorMigration(oldCryptor)
                .build();
```
</p>
</details>