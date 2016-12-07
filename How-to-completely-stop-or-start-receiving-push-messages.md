### Disabling the push registration
In order to disable the current user from receiving push messages, you have to change his push registration status. Here are the steps:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
```java
MobileMessaging.getInstance(this).disablePushRegistration();
```
### Enabling the push registration
In order to enable current user back to receiving push messages, you need to enable user's push registration:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
```java
MobileMessaging.getInstance(this).enablePushRegistration();
```

### Retrieving the current push registration status
In order to get the current registration status, use the following code:
```java
boolean isPushRegistrationEnabled = MobileMessaging.getInstance(this).isPushRegistrationEnabled();