
Google requires to ask user for notification permission due to updates from Android 13+. More information can be found on official Android documentation:
[Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission)

MobileMessaging will automatically ask user for Notification Permission from Android 13+.

In order to delay notification permission request, it is possible to use `withoutRegisteringForRemoteNotifications()` method:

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

In order to trigger notification permission request at any time, it can be invoked by following code:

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
> If user does not accept Notification Permission Request, he wont be able to receive push notifications. In order to enable push notifications, user needs to be redirected to the Phone Settings and needs to enable Notifications permission.
