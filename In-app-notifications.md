In-app notifications are alerts shown in foreground when user opens the app. 
Supported since 1.13.0.

## Usage
### Include interactive module
In-app notifications are part of the interactive module of Mobile Messaging SDK. In order to start using In-App notifications, you should first make sure that interactive module is listed in dependencies in your application's `build.gradle` file:
```
dependencies {
    ...
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-interactive-sdk:1.13.+@aar"
}
```
### Send message
After that, you just need to send a message using HTTP API or Portal and turn on in-app notification within notification settings of the message. Then the library will automatically display this message when user opens the app.

### Handle pressed actions
[Subscribe to NOTIFICATION_ACTION_TAPPED event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#notification_action_tapped) and you're all set up to test pressed actions.
If the sent notification didn’t have any category, in-app alert will be shown with default actions (localized texts): 

| Action | Action ID | Foreground |
| --- | --- | --- |
| `Cancel` | `mm_cancel` | false |
| `Open` | `mm_open` | true |

For [interactive notifications](#interactive-notifications), actions defined for category will be used.

In the event you've subscribed to you can check which action has been chosen and act upon it:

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

## Behaviour
When "showInApp" parameter added in API call or option added in Portal campaign a default in-app notification is triggered for the following cases:
- when application is opened not through notification tap after the message is received to the application. 
- when application is in foreground when notification is received
- for the message with interactive buttons in-app notification will be triggered if push notification tap happened but none of buttons is pressed

In-app notification is supported with silent push notifications as well or when end user opted-out from push notification at OS level, so that mobile users can be targeted with in-app message waiting them in the application and not get disturbed with notification on lock screen.

In-app alert is displayed only for the last received message with in-app enabled. If the sent notification didn’t have any category, in-app alert will be shown with default actions: “Cancel”, “Open”. For [interactive notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Interactive-notifications), actions defined for category will be displayed.

Button text color on in-app dialog is managed by style attribute `colorAccent`, such as:
```xml
<style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
    <item name="colorAccent">@color/colorAccent</item>
</style>
```

### In-app with default actions
<img src="images/InAppDefaultActionsAndroid.png?raw=true" alt="In app dialog with default actions in Android" width="300px"/>


### In-app for interactive notifications (predefined/custom categories)
<img src="images/InAppPredefinedActionsAndroid.png?raw=true" alt="In app dialog with predefined actions (interactive) in Android" width="300px"/>