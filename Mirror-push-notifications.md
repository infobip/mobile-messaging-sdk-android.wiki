- [Mirror push notifications](#mirror-push-notifications)
    * [Usage](#usage)
        * [Send notification](#send-notification)
    * [Modal](#modal)
        * [Customize button text color](#customize-button-text-color)
        * [Handle pressed actions](#handle-pressed-actions)
    * [Banner](#banner)
- [Disable Mirror push notifications](#disable-mirror-push-notifications)

# Mirror push notifications

> #### Notice
> Previously known as `Basic In-App notifications`, check [public documentation](https://www.infobip.com/docs/mobile-app-messaging/push-notification#mirror-push-notifications).

In addition to showing a push notification, you can show the notification within the app. When the end user is using the app, the notification is displayed as a pop-up within the app and overlaps a part of the screen. Use this feature for scenarios when you want to get the full attention of the end user and ask them to do something.

- If the end user misses a push notification, they can get the notification within their app.
- Mirrored push notifications are triggered within the app even if the end user has opted out from push notifications.

Mirror push notifications are alerts shown in foreground when user opens the app. [Modal](#modal) supported since 1.13.0. [Banner](#banner) supported since 2.0.0, [Huawei SDK 1.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei).

## Usage
Default displaying of mirror push notifications is available by using of our SDK and sending a mirror push notification. If you want to opt out and create your own mirror push notifications use [this](Notification-settings#modal-mirror-push-notifications) setting.

> #### Security Notice
> For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-domains-security) for more information.

### Send notification
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-single-push-notification), [multiple](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) or [OMNI](https://www.infobip.com/docs/api/channels/omni-failover/send-omni-failover-message) API providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

## Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the Mirror push notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal Mirror push notification is supported for silent push notifications as well as for cases when the end user opted out from push notifications at OS level, so that mobile users can be targeted with Mirror push notification waiting them in the application and not get disturbed with notification on lock screen.

Modal Mirror push notification displays only the most recently received message with Mirror push notification enabled. In case of non-interactive messages, modal Mirror push alert will have default actions: "Cancel" and "Open".

<img src="images/InAppDefaultActionsAndroid.png?raw=true" alt="Mirror push dialog with default actions in Android" width="300px"/>

For [interactive notifications](Interactive-notifications), actions defined for category will be displayed.

<img src="images/InAppPredefinedActionsAndroid.png?raw=true" alt="Mirror push dialog with predefined actions (interactive) in Android" width="300px"/>

### Customize button text color
Button text color on Mirror push dialog can be defined in a style named `InAppDialog`, such as:
```xml
<style name="InAppDialog" parent="Theme.AppCompat.Light.Dialog.Alert">
    <item name="buttonBarButtonStyle">@style/DialogButtonStyle</item>
</style>

<style name="DialogButtonStyle" parent="Widget.AppCompat.Button.ButtonBar.AlertDialog">
<item name="android:textColor">@android:color/black</item>
</style>
```

### Handle pressed actions
[Subscribe to NOTIFICATION_ACTION_TAPPED event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#notification_action_tapped) and you're all set up to test pressed actions.
If the sent notification didn’t have any category, Mirror push alert will be shown with default actions (localized texts):

| Action | Action ID | Foreground |
| --- | --- | --- |
| `Cancel` | `mm_cancel` | false |
| `Open` | `mm_open` | true |

As already mentioned, for interactive notifications actions defined for category will be used.

In the event, you've subscribed to, you can check which action has been chosen and act upon it:

```kotlin
private val actionTappedMessageReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        val message = Message.createFrom(intent.extras)
        val action = NotificationAction.createFrom(intent.extras)
        if (action?.id == "mm_open") {
            // TODO my business logic
        }
    }
}
    
override fun onResume() {
    super.onResume()
    // subscribe to NOTIFICATION_ACTION_TAPPED event
    val localBroadcastManager = LocalBroadcastManager.getInstance(this)
    localBroadcastManager.registerReceiver(actionTappedMessageReceiver, IntentFilter(InteractiveEvent.NOTIFICATION_ACTION_TAPPED.key))
} 
```
<details><summary>expand to see Java code</summary>
<p>

```java
// declare action tapped message receiver
private final BroadcastReceiver actionTappedMessageReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent.getExtras());
        NotificationAction action = NotificationAction.createFrom(intent.getExtras());

        if (action != null && "mm_open".equals(action.getId())) {
            // TODO my business logic
        }
    }
};

@Override
protected void onResume() {
    super.onResume();
    // subscribe to NOTIFICATION_ACTION_TAPPED event
    LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(this);
    localBroadcastManager.registerReceiver(actionTappedMessageReceiver, new IntentFilter(InteractiveEvent.NOTIFICATION_ACTION_TAPPED.getKey()));
}
```

</p>
</details>

## Banner
Temporary banners will simply appear at the top of your screen and then disappear after few seconds. When `inAppStyle` notification option is set to `BANNER` for API call or in Portal campaign settings, the Mirror push notification will be shown up in the following cases:
- notification is received when application is in foreground state.

<img src="images/InAppBanner.png?raw=true" alt="Mirror push banner in Android" width="300px"/>

# Disable Mirror push notifications

It's possible to disable In-App messages and Mirror push notifications, for further details check this page - [Disable In-App notifications](Notification-settings#modal-mirror-push-notifications).

