In order to get Infobip's unique push registration identifier issued by the server you need to implement the following code:

```kotlin
val pushRegistrationId = MobileMessaging.getInstance(context).installation.pushRegistrationId
```
<details><summary>expand to see Java code</summary>
<p>

```java
String pushRegistrationId = MobileMessaging.getInstance(Context).getInstallation().getPushRegistrationId();
```

</p>
</details>

This identifier:
- matches one to one with FCM(HMS) cloud token of the particular application installation
- is only available after [REGISTRATION_CREATED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-Events#registration_created) event
- does not change for the whole lifetime of the application installation