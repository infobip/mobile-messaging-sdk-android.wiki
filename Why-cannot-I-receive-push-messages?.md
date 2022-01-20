For `6.0.x-rc` version - [Why cannot I receive push messages? [RC]](Why-cannot-I-receive-push-messages%3F-[RC])

### Check your Firebase sender id
Firebase sender id is a string identifier which is used by the SDK in order to obtain token information from the cloud. It should be from the same Firebase project as the server key configured at Infobip Portal. Usually you will specify sender id in `string.xml` file of your application together with application code:
```xml
<resources>
    <string name="google_app_id">YOUR FIREBASE SENDER ID</string>
    <string name="infobip_application_code">YOUR APPLICATION CODE</string>
    ...
</resources>
```
Sometimes you might already have Firebase configured for your project. Usually SDK manages such configurations automatically. If your device does not register on the platform, you cannot receive messages or you have conflicts in resources while building your application due to `google_app_id` identifier, then you can try to specify sender id via the builder of `MobileMessaging` API when initializing the library:
```kotlin
MobileMessaging.Builder()
    .withSenderId("YOUR FIREBASE SENDER ID")
    .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new MobileMessaging.Builder()
    .withSenderId("YOUR FIREBASE SENDER ID")
    .build()
```

</p>
</details>