Mobile Messaging supports configuration of Notifications provided by the library. Different Notification settings are available via [NotificationSettings.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/NotificationSettings.java).

## Configure Notification Settings
### Callback Activity
It is possible to define custom callback activity to open when user taps on notification. By default the library will use default activity for the application package.
```java
new NotificationSettings.Builder(context)
.withCallbackActivity(MyActivity.class)
.build();
```

### Notification Title
Default notification title is application name (_R.string.app_name_). However custom notification title can also be used in notifications.
```java
new NotificationSettings.Builder(this)
    .withDefaultTitle("MyCustomNotificationTitle")
    .build();
```

### Notification Icon
Default notification icon is launcher icon (_R.mipmap.ic_launcher_). Custom icon resource id can also be supplied to overwrite default behavior. If supplied, the icon should follow guidelines described here (under `Size and Format` section): https://developer.android.com/guide/practices/ui_guidelines/icon_design_status_bar.html
```java
new NotificationSettings.Builder(this)
    .withDefaultIcon(R.drawable.ic_my_notification_icon)
    .build();
```

### Notification accent color
Option for setting notification [accent color](https://developer.android.com/reference/android/app/Notification.html#color) is available since Android 6, API level 23.
```java
new NotificationSettings.Builder(this)
    .withColor(ContextCompat.getColor(this, R.color.red))
    .build();
```

### Multiple notifications
It is possible to show multiple notifications in status bar through `NotificationSettings.Builder`. By default, when new notification arrives, it shows single notification which is overwritten by the new one.
```java
new NotificationSettings.Builder(this)
.withMultipleNotifications()
.build();
```

### Intent Flags
It is possible to configure notification intent flags. Provided flags are delegated to [Intent.addFlags()](https://developer.android.com/reference/android/content/Intent.html#addFlags(int)). Default flags are [Intent.FLAG_ACTIVITY_CLEAR_TOP](https://developer.android.com/reference/android/content/Intent.html#FLAG_ACTIVITY_CLEAR_TOP) | [Intent.FLAG_ACTIVITY_SINGLE_TOP](https://developer.android.com/reference/android/content/Intent.html#FLAG_ACTIVITY_SINGLE_TOP).
```java
new NotificationSettings.Builder(this)
.withIntentFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
.build();
```

### Pending Intent Flags
It is also possible to set pending intent flags. The flags are delegated to [PendingIntent.getActivity()](https://developer.android.com/reference/android/app/PendingIntent.html#getActivity(android.content.Context,%20int,%20android.content.Intent,%20int)). Default flag is [PendingIntent.FLAG_CANCEL_CURRENT](https://developer.android.com/reference/android/app/PendingIntent.html#FLAG_CANCEL_CURRENT).
```java
new NotificationSettings.Builder(this)
.withPendingIntentFlags(0)
.build();
```

### Notification Auto-cancel
Notification auto-cancel parameter can be set via Notification Settings by calling an appropriate Builder method. The default value of auto-cancel is _true_. This parameter is forwarded to [NotificationCompat.Builder.setAutoCancel()](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Builder.html#setAutoCancel(boolean)).
```java
new NotificationSettings.Builder(this)
.withNotificationAutoCancel()
.build();

...

new NotificationSettings.Builder(this)
.withoutNotificationAutoCancel()
.build();
```

### Foreground Notifications
It is possible to configure library to not show notifications when your application is running in foreground. By default the library will show notifications always.
```java
new NotificationSettings.Builder(this)
.withoutForegroundNotification()
.build();
```

### Heads-up notifications
By default SDK will show [Heads-up notifications](https://developer.android.com/guide/topics/ui/notifiers/notifications.html#Heads-up) on devices running Android 5.0+. Such notifications will only be shown when the app is in background or killed. You can disable heads-up notifications using method described below.
```java
new NotificationSettings.Builder(this)
.withoutHeadsUpNotifications()
.build();
```

## Set Notification Settings
Constructed Notification Settings can be applied via [MobileMessaging.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java).
```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(application)
                .withDisplayNotification(new NotificationSettings.Builder(application)
                    .withoutNotificationAutoCancel()
                    .withoutForegroundNotification()
                    .build())
                .build();
```
Mobile Messaging library can also be configured to work without notifications.
```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(application)
                .withoutDisplayNotification()
                .build();
```