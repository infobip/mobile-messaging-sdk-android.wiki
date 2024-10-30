- [Intro](#intro)
- [Full-featured In-App notifications](#full-featured-in-app-notifications)
    * [Enabling Full-featured In-Apps](#enabling-full-featured-in-apps)
    * [Send notification](#send-notification)
    * [Handling tap on In-App notification](#handling-tap-on-in-app-notification)
    * [Additional notes](#additional-notes)
- [Basic In-App notifications](#basic-in-app-notifications)
    * [Usage](#usage)
        * [Send notification](#send-notification-1)
    * [Modal](#modal)
        * [Customize button text color](#customize-button-text-color)
        * [Handle pressed actions](#handle-pressed-actions)
    * [Banner](#banner)
- [Disable In-App notifications](#disable-in-app-notifications)

# Intro
In-app messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

# Full-featured In-App notifications
Feature is available since [9.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/9.0.0) version, [Huawei SDK 6.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/6.0.0)

## Enabling Full-featured In-Apps

Full-featured In-App notifications are disabled by default. To enable them, you need to call `.withFullFeaturedInApps()`. Without calling this method, Full-featured In-App notifications will trigger the [MESSAGE_RECEIVED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#message_received) broadcast event but will not be displayed within the WebView.
>### Notice
>Enabling this feature also enables JavaScript execution on the webView for the feature proper work

```kotlin
    MobileMessaging.Builder(application)
        .withFullFeaturedInApps()
        .build()
```

<details><summary>expand to see Java code</summary>
<p>

```java
new MobileMessaging.Builder(application)
        .withFullFeaturedInApps()
        .build();
```

</p>
</details>

## Send notification
After Mobile Messaging SDK is integrated into your app, you just need to create a Flow in [Infobip Customer Portal](https://portal.infobip.com/communications/flow/create?createdFrom=0), choose "Send Push or In-App notification" element and select "In-App notification", In-app notification Editor will be opened, where you can create In-app notification according to your preferences.

<table class="image">
<caption align="top"><b>In-app notification types</b></caption>
<tr>
<td>Banner</td>
<td>Pop-up</td>
<td>Fullscreen</td>
</tr>
<tr>
<td><img width=330 src="images/FullFeaturedInApp/Banner.jpg?raw=true" alt="Banner"/></td>
<td><img width=330 src="images/FullFeaturedInApp/Popup.jpg?raw=true" alt="Popup"/></td>
<td><img width=330 src="images/FullFeaturedInApp/Fullscreen.jpg?raw=true" alt="Fullscreen"/></td>
</tr>
</table>

## Handling tap on In-App Notification
Following on-tap actions are supported for the Banner and for the action buttons of other In-App notification types:
- Open URL in browser
- [Open URL within the webView](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F)
- [Open page in mobile app](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F)

Additionally, MobileMessaging SDK will trigger:
- [notificationTapped](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#notification_tapped) event if user tapped the banner In-App notification
- [notificationActionTapped](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#notification_action_tapped) event if user tapped an action button of the Pop-up or Fullscreen notification


## Additional notes

- If you do not enable the feature or use older versions of the Mobile Messaging SDK without this feature support, the messages will be received, but will not be displayed. The Broadcast event [MESSAGE_RECEIVED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#message_received) will be triggered.


- For Full-featured In-App messages, the `Message` object in the field `body` contains text "In-App" for technical reasons, but this field won't be involved in the process of displaying an In-App notification in the WebView.


- For Full-featured In-App messages, the `Message` object in the field `silent` will always be set to "true".

# Basic In-App notifications
In-app notifications are alerts shown in foreground when user opens the app. [Modal](#modal) supported since 1.13.0. [Banner](#banner) supported since 2.0.0, [Huawei SDK 1.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei).

## Usage
Default displaying of in-app notifications is available by using of our SDK and sending an in-app message. If you want to opt out and create your own in-app notifications use [this](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#modal-in-app-notifications) setting.

### Send notification
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-single-push-notification), [multiple](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) or [OMNI](https://www.infobip.com/docs/api/channels/omni-failover/send-omni-failover-message) API or Portal providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

## Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal In-app notification is supported for silent push notifications as well as for cases when the end user opted out from push notifications at OS level, so that mobile users can be targeted with in-app message waiting them in the application and not get disturbed with notification on lock screen.

Modal In-app notification displays only the most recently received message with in-app enabled. In case of non-interactive messages, modal in-app alert will have default actions: "Cancel" and "Open".

<img src="images/InAppDefaultActionsAndroid.png?raw=true" alt="In app dialog with default actions in Android" width="300px"/>

For [interactive notifications](#interactive-notifications), actions defined for category will be displayed.

<img src="images/InAppPredefinedActionsAndroid.png?raw=true" alt="In app dialog with predefined actions (interactive) in Android" width="300px"/>

### Customize button text color
Button text color on in-app dialog can be defined in a style named `InAppDialog`, such as:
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
If the sent notification didn’t have any category, in-app alert will be shown with default actions (localized texts): 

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

        if (action != null && "mm_open".equals(action.getId()) {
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
Temporary banners will simply appear at the top of your screen and then disappear after few seconds. When `inAppStyle` notification option is set to `BANNER` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received when application is in foreground state.

<img src="images/InAppBanner.png?raw=true" alt="In app banner in Android" width="300px"/>

# Disable In-App notifications

It's possible to disable the Basic Modal In-App and Full-Featured In-Apps, for further details check this page - [Disable In-App notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#modal-in-app-notifications).

