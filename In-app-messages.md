- [Intro](#intro)
- [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
    * [Pausing In-App messages display](#pausing-in-app-messages-display)
    * [Send notification](#send-notification)
    * [Handling tap on In-App message](#handling-tap-on-in-app-messages)
    * [Additional notes](#additional-notes)
    * [Disable In-App messages](#disable-in-app-messages)


# Intro
In-App messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

> ### Notice
> Previously known as `Full-featured In-App notifications`.

# In-App messages
Feature is available since [9.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/9.0.0) version, [Huawei SDK 6.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei/releases/tag/6.0.0)

## Enabling In-App messages

In-App messages are disabled by default. To enable them, you need to call `.withFullFeaturedInApps()`. Without calling this method, In-App messages will trigger the [MESSAGE_RECEIVED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#message_received) broadcast event but will not be displayed within the WebView.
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

## Pausing In-App messages display
Available since [16.8.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/16.8.0) version.

You can pause the display of In-App messages and allow it again later, for example to show In-App messages only after the user has logged in, or not to interrupt onboarding or checkout. The display is allowed by default.

To set the initial value, use `.withFullFeaturedInAppDisplayEnabled(boolean)`. It only controls the display, so you still need to call `.withFullFeaturedInApps()`:

```kotlin
    MobileMessaging.Builder(application)
        .withFullFeaturedInApps()
        .withFullFeaturedInAppDisplayEnabled(false) // pause until login
        .build()
```

To change it while the app is running, for example after login:

```kotlin
    MobileMessaging.getInstance(context).setFullFeaturedInAppDisplayEnabled(true)
    val enabled = MobileMessaging.getInstance(context).isFullFeaturedInAppDisplayEnabled
```

<details><summary>expand to see Java code</summary>
<p>

```java
new MobileMessaging.Builder(application)
        .withFullFeaturedInApps()
        .withFullFeaturedInAppDisplayEnabled(false) // pause until login
        .build();

MobileMessaging.getInstance(context).setFullFeaturedInAppDisplayEnabled(true);
boolean enabled = MobileMessaging.getInstance(context).isFullFeaturedInAppDisplayEnabled();
```

</p>
</details>

How it works:
- While the display is paused, In-App messages are still received, their delivery is reported and the [MESSAGE_RECEIVED](Library-events#message_received) event is triggered. They are just not shown.
- Only the most recent In-App message (by send time) is kept. Older ones are dropped and never shown, even if they arrive later.
- When you allow the display again, the latest message is shown right away if the app is in the foreground and the message hasn't expired. If the app is in the background, it is shown when the app comes to the foreground.
- The kept message is held in memory only. If the app process ends, it is lost. The value set with `setFullFeaturedInAppDisplayEnabled` isn't stored either: each app start uses the value from the builder, so call the setter again after each start (for example, once the user is logged in).
- Pausing doesn't close a message that is already on the screen.
- A message is marked as [seen](Message-seen-status) only when it is actually shown.
- The setting also applies to In-App messages displayed with `MobileInteractive.getInstance(context).displayInAppDialogFor(message)`.
- [Mirror push notifications](Mirror-push-notifications) are not affected.
- [Depersonalization](Users-and-installations#depersonalization) drops the kept message, but doesn't change the setting.

## Send notification
After Mobile Messaging SDK is integrated into your app, you just need to create a Journey (formerly Flow) in [Infobip Customer Portal](https://portal.infobip.com/journeys), choose "Send In-app message" element and select "New Message", In-App message Editor will be opened, where you can create In-App message according to your preferences.

<table class="image">
<caption align="top"><b>In-App message types</b></caption>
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

## Handling tap on In-App messages
Following on-tap actions are supported for the Banner and for the action buttons of other In-App message types:
- Open URL in browser
- [Open URL within the webView](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F)
- [Open page in mobile app](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F)

Additionally, MobileMessaging SDK will trigger:
- [notificationTapped](Library-events#notification_tapped) event if user tapped the banner In-App message
- [notificationActionTapped](Library-events#notification_action_tapped) event if user tapped an action button of the Pop-up or Fullscreen message


## Additional notes

- If you do not enable the feature or use older versions of the Mobile Messaging SDK without this feature support, the messages will be received, but will not be displayed. The Broadcast event [MESSAGE_RECEIVED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#message_received) will be triggered.


- For In-App messages, the `Message` object in the field `body` contains text "In-App" for technical reasons, but this field won't be involved in the process of displaying an In-App message in the WebView.


- For In-App messages, the `Message` object in the field `silent` will always be set to "true".

## Disable In-App messages

It's possible to disable In-App messages and Mirror push notifications, for further details check this page - [Disable In-App notifications](Notification-settings#modal-mirror-push-notifications).