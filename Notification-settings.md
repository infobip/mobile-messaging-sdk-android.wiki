Mobile Messaging supports configuration of Notifications provided by the library. Different Notification settings are available via [NotificationSettings.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/NotificationSettings.java).

## Configure Notification Settings
### Callback Activity
It is possible to define custom callback activity to open when user taps on notification. By default the library will use default activity for the application package.
```kotlin
NotificationSettings.Builder(context)
.withCallbackActivity(MyActivity::class.java)
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(context)
.withCallbackActivity(MyActivity.class)
.build();
```

</p>
</details>

### Notification Title
Default notification title is application name (_R.string.app_name_). However custom notification title can also be used in notifications.
```kotlin
NotificationSettings.Builder(this)
    .withDefaultTitle("MyCustomNotificationTitle")
    .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
    .withDefaultTitle("MyCustomNotificationTitle")
    .build();
```
</p>
</details>

> ### Note:
> To force custom title and message body for In-App chat notifications please read [Customize in-app chat message push notifications](In‐app-chat#customize-in-app-chat-message-push-notifications)


### Notification Icon
Default notification icon is launcher icon (_R.mipmap.ic_launcher_). Custom icon resource id can also be supplied to overwrite default behavior. If supplied, the icon should follow guidelines described here: https://m2.material.io/design/iconography/system-icons.html#design-principles
```kotlin
NotificationSettings.Builder(this)
    .withDefaultIcon(R.drawable.ic_my_notification_icon)
    .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
    .withDefaultIcon(R.drawable.ic_my_notification_icon)
    .build();
```

</p>
</details>

### Notification accent color
Option for setting notification [accent color](https://developer.android.com/reference/android/app/Notification.html#color) is available since Android 6, API level 23.
```kotlin
NotificationSettings.Builder(this)
    .withColor(ContextCompat.getColor(this, R.color.red))
    .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
    .withColor(ContextCompat.getColor(this, R.color.red))
    .build();
```

</p>
</details>

### Multiple notifications
It is possible to show multiple notifications in status bar through `NotificationSettings.Builder`. By default, when new notification arrives, it shows single notification which is overwritten by the new one.
```kotlin
NotificationSettings.Builder(this)
.withMultipleNotifications()
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withMultipleNotifications()
.build();
```

</p>
</details>

### Intent Flags
It is possible to configure notification intent flags. Provided flags are delegated to [Intent.addFlags()](https://developer.android.com/reference/android/content/Intent.html#addFlags(int)). Default flags are [Intent.FLAG_ACTIVITY_CLEAR_TOP](https://developer.android.com/reference/android/content/Intent.html#FLAG_ACTIVITY_CLEAR_TOP) | [Intent.FLAG_ACTIVITY_SINGLE_TOP](https://developer.android.com/reference/android/content/Intent.html#FLAG_ACTIVITY_SINGLE_TOP).
```kotlin
NotificationSettings.Builder(this)
.withIntentFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withIntentFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
.build();
```

</p>
</details>

### Pending Intent Flags
It is also possible to set pending intent flags. The flags are delegated to [PendingIntent.getActivity()](https://developer.android.com/reference/android/app/PendingIntent.html#getActivity(android.content.Context,%20int,%20android.content.Intent,%20int)). Default flag is [PendingIntent.FLAG_CANCEL_CURRENT](https://developer.android.com/reference/android/app/PendingIntent.html#FLAG_CANCEL_CURRENT).
```kotlin
NotificationSettings.Builder(this)
.withPendingIntentFlags(0)
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withPendingIntentFlags(0)
.build();
```

</p>
</details>

### Notification Auto-cancel
Notification auto-cancel parameter can be set via Notification Settings by calling an appropriate Builder method. The default value of auto-cancel is _true_. This parameter is forwarded to [NotificationCompat.Builder.setAutoCancel()](https://developer.android.com/reference/android/support/v4/app/NotificationCompat.Builder.html#setAutoCancel(boolean)).
```kotlin
NotificationSettings.Builder(this)
.withNotificationAutoCancel()
.build()

...

NotificationSettings.Builder(this)
.withoutNotificationAutoCancel()
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withNotificationAutoCancel()
.build();

...

new NotificationSettings.Builder(this)
.withoutNotificationAutoCancel()
.build();
```

</p>
</details>

### Foreground Notifications
It is possible to configure library to not show notifications when your application is running in foreground. By default the library will show notifications always.
```kotlin
NotificationSettings.Builder(this)
.withoutForegroundNotification()
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withoutForegroundNotification()
.build();
```

</p>
</details>

### Heads-up notifications
By default SDK will show [Heads-up notifications](https://developer.android.com/guide/topics/ui/notifiers/notifications.html#Heads-up) on devices running Android 5.0+. Such notifications are shown when the app is in background or killed, and in the foreground for messages with the `BANNER` in-app style or when `withBannerForegroundNotifications()` is used. You can disable heads-up notifications using method described below.
```kotlin
NotificationSettings.Builder(this)
.withoutHeadsUpNotifications()
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withoutHeadsUpNotifications()
.build();
```

</p>
</details>

### Modal mirror push notifications
By default SDK will show [Modal mirror push notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Mirror-push-notifications#modal). You can disable modal mirror push notifications using method described below.
```kotlin
NotificationSettings.Builder(this)
.withoutModalInAppNotifications()
.build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new NotificationSettings.Builder(this)
.withoutModalInAppNotifications()
.build();
```

</p>
</details>

## Set Notification Settings
Constructed Notification Settings can be applied via [MobileMessaging.Builder](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java).
```kotlin
val mobileMessaging = MobileMessaging.Builder(application)
                .withDisplayNotification(NotificationSettings.Builder(application)
                    .withoutNotificationAutoCancel()
                    .withoutForegroundNotification()
                    .build())
                .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(application)
                .withDisplayNotification(new NotificationSettings.Builder(application)
                    .withoutNotificationAutoCancel()
                    .withoutForegroundNotification()
                    .build())
                .build();
```

</p>
</details>
Mobile Messaging library can also be configured to work without notifications.

```kotlin
val mobileMessaging = MobileMessaging.Builder(application)
                .withoutDisplayNotification()
                .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(application)
                .withoutDisplayNotification()
                .build();
```

</p>
</details>
