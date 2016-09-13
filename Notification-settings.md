Mobile Messaging supports configuration of Notifications provided by the library. Different Notification settings are available via [NotificationSettings.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/NotificationSettings.java).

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
Default notification icon is launcher icon (_R.mipmap.ic_launcher_). Custom icon resource id can also be supplied to overwrite default behavior.
```java
new NotificationSettings.Builder(this)
.withDefaultIcon(R.drawable.ic_my_notification_icon)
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
It is also possible to set pending intent flags. The flags are delegated to [PendingIntent.getActivity()](https://developer.android.com/reference/android/app/PendingIntent.html#getActivity(android.content.Context, int, android.content.Intent, int)). Default flag is [PendingIntent.FLAG_CANCEL_CURRENT](https://developer.android.com/reference/android/app/PendingIntent.html#FLAG_CANCEL_CURRENT).
```java
new NotificationSettings.Builder(this)
.withPendingIntentFlags(0)
.build();
```

### Notification Defaults
Custom notification defaults can be provided to the Builder to be delegated to [NotificationCompat.Builder.setDefaults()](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Builder.html#setDefaults(int)). Default setting is [Notification.DEFAULT_ALL](https://developer.android.com/reference/android/app/Notification.html#DEFAULT_ALL).
```java
new NotificationSettings.Builder(this)
.withNotificationDefaults(Notification.DEFAULT_VIBRATE)
.build();
```

### Notification Sound
Default notification sound can be provided to the Builder to be delegated to [NotificationCompat.Builder.setSound()](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Builder.html#setSound(android.net.Uri)). 
```java
new NotificationSettings.Builder(this)
.withDefaultNotificationSound(notificationSoundUri)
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

### Set Notification Settings
Constructed Notification Settings can be applied via [MobileMessaging.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java).
```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(context)
                .withDisplayNotification(new NotificationSettings.Builder(context)
                    .withoutNotificationAutoCancel()
                    .withoutForegroundNotification()
                    .build())
                .build();
```
Mobile Messaging library can also be configured to work without notifications.
```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(context)
                .withoutDisplayNotification()
                .build();
```