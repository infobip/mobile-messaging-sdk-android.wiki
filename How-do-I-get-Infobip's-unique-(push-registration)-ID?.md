In order to get Infobip's unique push registration identifier issued by the server you need to implement the following code:

```java
String pushRegistrationId = MobileMessaging.getInstance(Context).getInstallation().getPushRegistrationId();
```

This identifier:
- matches one to one with FCM(GCM) cloud token of the particular application installation
- is only available after [REGISTRATION_CREATED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#registration_created) event
- does not change for the whole lifetime of the application installation