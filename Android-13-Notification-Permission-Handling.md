Starting from Android 13, Google requires to ask user for notification permission. More information can be found on [official Android documentation](https://developer.android.com/develop/ui/views/notifications/notification-permission).

MobileMessaging SDK will automatically ask user for Push Notification Permission starting from Android 13+. It is possible to disable this default behaviour. This might be needed in case your app should support other push notifications vendors in addition to (or instead of) Infobip's one, or you want to have a more flexible approach of when and where the user will be prompted to allow receiving Push Notifications.

In order to not ask automatically Push Notification Permission, it is possible to use `withoutRegisteringForRemoteNotifications()` method:

  ```kotlin
    MobileMessaging
             .Builder(application)
             .withoutRegisteringForRemoteNotifications()
             .build()
  ``` 

<details>
  <summary>expand to see Java code</summary>

  ```java
     new MobileMessaging
             .Builder(getApplication())
             .withoutRegisteringForRemoteNotifications()
             .build();
  ``` 
</details>

To trigger notification permission request at any time, the following code should be invoked:

  ```kotlin
    MobileMessaging.getInstance(context).registerForRemoteNotifications()
```

<details>
  <summary>expand to see Java code</summary>

  ```java
    MobileMessaging.getInstance(context).registerForRemoteNotifications();
```
</details>

> ### Notice:
> If user does not accept Notification Permission Request, he won't be able to receive push notifications. In order to enable push notifications, user needs to be redirected to the Phone Settings and needs to enable Notifications permission.
