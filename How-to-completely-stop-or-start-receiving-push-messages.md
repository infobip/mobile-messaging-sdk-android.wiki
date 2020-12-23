> ### Important
> Push registration is **enabled** by default, that means that you *don't need* to use method for enabling it. **Disabled** push registration is the one that will *completely stop* receiving push notifications. 
> Disabling push registration is needed to be used only if you want to opt out of receiving notifications. 
> If you just don't want notifications to be displayed in the notification center, send silent campaign, or [use method .withoutDisplayNotification()](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#set-notification-settings).


### Disabling the push registration
In order to disable the current user from receiving push messages, you have to change his push registration status. Here are the steps:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
```kotlin
val installation = Installation()
installation.isPushRegistrationEnabled = false
MobileMessaging.getInstance(context).saveInstallation(installation, object : ResultListener<Installation>() {
    override fun onResult(result: Result<Installation, MobileMessagingError>) {
        // process result here
    }
})
```
<details><summary>expand to see Java code</summary>
<p>

```java
Installation installation = new Installation();
installation.setPushRegistrationEnabled(false);
MobileMessaging.getInstance(context).saveInstallation(installation, new ResultListener<Installation>() {
    @Override
    public void onResult(Result<Installation, MobileMessagingError> result) {
        // process result here
    }
});
```

</p>
</details>
### Enabling the push registration
In order to enable current user back to receiving push messages, you need to enable user's push registration:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
```kotlin
val installation = Installation()
installation.isPushRegistrationEnabled = true
MobileMessaging.getInstance(context).saveInstallation(installation, object : ResultListener<Installation>() {
    override fun onResult(result: Result<Installation, MobileMessagingError>) {
        // process result here
    }
})
```
<details><summary>expand to see Java code</summary>
<p>

```java
Installation installation = new Installation();
installation.setPushRegistrationEnabled(true);
MobileMessaging.getInstance(context).saveInstallation(installation, new ResultListener<Installation>() {
    @Override
    public void onResult(Result<Installation, MobileMessagingError> result) {
        // process result here
    }
});
```

</p>
</details>

### Retrieving the current push registration status
In order to get the current registration status, use the following code:
```kotlin
var isPushRegistrationEnabled = MobileMessaging.getInstance(this).installation.isPushRegistrationEnabled
```
<details><summary>expand to see Java code</summary>
<p>

```java
boolean isPushRegistrationEnabled = MobileMessaging.getInstance(this).getInstallation().isPushRegistrationEnabled();
```

</p>
</details>
```

</p>
</details>
