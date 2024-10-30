- [Intro](#intro)
- [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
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

## Send notification
After Mobile Messaging SDK is integrated into your app, you just need to create a Flow in [Infobip Customer Portal](https://portal.infobip.com/communications/flow/create?createdFrom=0), choose "Send In-app message" element and select "New Message", In-App message Editor will be opened, where you can create In-App message according to your preferences.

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
