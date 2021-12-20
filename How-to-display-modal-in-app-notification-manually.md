Supported on Android since version [4.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.4.0)

Full implementation can be checked in [CustomInApp Example](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-demo/src/customInApp)

1. Disable automatic modal in-app displaying. It can be done as described in [Notification Settings](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#modal-in-app-notifications)

2. Register broadcast receiver at application level to get [MODAL_IN_APP_NOTIFICATION_IS_READY_TO_DISPLAY Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#modal_in_app_notification_is_ready_to_display) and `Message` from it:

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

3. Display modal in-app notification for message you received in previous step:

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
