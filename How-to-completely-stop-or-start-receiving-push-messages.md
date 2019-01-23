> ### Important
> Push registration is **enabled** by default, that means that you *don't need* to use method for enabling it. **Disabled** push registration is the one that will *completely stop* receiving push notifications. 
> Disabling push registration is needed to be used only if you want to opt out of receiving notifications. 
> If you just don't want notifications to be displayed in the notification center, send silent campaign, or [use method .withoutDisplayNotification()](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#set-notification-settings).


### Disabling the push registration
In order to disable the current user from receiving push messages, you have to change his push registration status. Here are the steps:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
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
### Enabling the push registration
In order to enable current user back to receiving push messages, you need to enable user's push registration:

1. Start MobileMessaging SDK in a way it's described in the [Quick Start Guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md) if it is not started yet.
2. Once the SDK has been successfully initialized and started, do the following:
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

### Retrieving the current push registration status
In order to get the current registration status, use the following code:
```java
boolean isPushRegistrationEnabled = MobileMessaging.getInstance(this).getInstallation().isPushRegistrationEnabled();