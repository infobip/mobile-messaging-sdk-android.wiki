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

## Behaviour
In-app alert is displayed only for the last received message with in-app enabled. If the sent notification didn’t have any category, in-app alert will be shown with default actions: “Cancel”, “Open”. For [interactive notifications](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Interactive-notifications), actions defined for category will be displayed.

### In-app with default actions
<img src="images/InAppDefaultActionsAndroid.png?raw=true" alt="In app dialog with default actions in Android" width="300px"/>


### In-app for interactive notifications (predefined/custom categories)
<img src="images/InAppPredefinedActionsAndroid.png?raw=true" alt="In app dialog with predefined actions (interactive) in Android" width="300px"/>