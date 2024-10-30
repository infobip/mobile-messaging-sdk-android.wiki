Supported on Android since version [4.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.4.0)

Manual displaying of Mirror push notifications at a specific time and screen could be done for 2 different use cases in your application: 
1. including default MM SDK's behaviour (with or without MM SDK's notification builder)
2. dismissing default MM SDK's Mirror push notification displaying on the first opened screen while using default MM SDK's notification builder


## Case 1: Include default MM SDK's behaviour

Manually display modal Mirror push notification for MM SDK's Message object:

```kotlin
MobileInteractive.getInstance(context).displayInAppDialogFor(message);
```
<details><summary>expand to see Java code</summary>
<p>

```java
MobileInteractive.getInstance(context).displayInAppDialogFor(message);
```

</p>
</details>

## Case 2: Dismiss Mirror push notification displaying on the first opened screen

Full implementation can be checked in [CustomInApp Example](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-demo/src/customInApp)

a. Disable automatic modal Mirror push notification displaying. It can be done as described in [Notification Settings](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#modal-mirror-push-notifications)

b. Register broadcast receiver at application level to get [MODAL_IN_APP_NOTIFICATION_IS_READY_TO_DISPLAY Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#modal_in_app_notification_is_ready_to_display) and `Message` from it:

```kotlin
override fun onReceive(context: Context?, intent: Intent) {
    val message = Message.createFrom(intent.extras)
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    Message message = Message.createFrom(intent.getExtras());
}
```

</p>
</details>

c. Display modal Mirror push notification for message you received in previous step:

```kotlin
MobileInteractive.getInstance(context).displayInAppDialogFor(message);
```
<details><summary>expand to see Java code</summary>
<p>

```java
MobileInteractive.getInstance(context).displayInAppDialogFor(message);
```

</p>
</details>
