Supported on Android since version [4.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.4.0)

Manual displaying of in-app notifications at a specific time and screen could be done for 2 different use cases in your application: 
1. including default MM SDK's behaviour (with or without MM SDK's notification builder)
2. dismissing default MM SDK's in-app displaying on the first opened screen while using default MM SDK's notification builder


## Case 1: Include default MM SDK's behaviour

Manually display modal in-app notification for MM SDK's Message object:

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

## Case 2: Dismiss in-app displaying on the first opened screen

Full implementation can be checked in [CustomInApp Example](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-demo/src/customInApp)

a. Disable automatic modal in-app displaying. It can be done as described in [Notification Settings](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#modal-in-app-notifications)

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

c. Display modal in-app notification for message you received in previous step:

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