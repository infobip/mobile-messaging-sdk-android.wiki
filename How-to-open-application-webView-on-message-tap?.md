It's possible to provide URL, that will be opened on the webView, on notification tap or on [Mirror push notification](Mirror-push-notifications) primary button tap automatically by MobileMessaging SDK.

To provide WebView URL via [Broadcast](https://portal.infobip.com/broadcast) or [Journeys (formerly Flow)](https://portal.infobip.com/journeys) choose "Mobile Push" channel and specify action button properties:
- Action: "Open URL within webView"
- WebView URL: "your URL"

Also, you can provide WebView URL for push or [Mirror push notification](Mirror-push-notifications) using [API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) by specifying `notificationOptions.primaryButtonAction` as follows:
```json
"notificationOptions": {
    "primaryButtonAction": {
        "resource": "http://someurl.com",
        "type": "WEB_VIEW_URL"
    }
}
```

No additional coding is needed, but you could [customize web view appearance](#customize-web-view-appearance).

> #### Security Notice
> For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-domains-security) for more information.

### Customize web view appearance

You can define your own custom **theme** for the webView in `styles.xml` and change action bar / toolbar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `IB_AppTheme.WebView` name.


```xml
<resources>
    <style name="IB_AppTheme.WebView">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- color of toolbar background -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

Theme usage example you can find in our [Firebase example application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application) and [Huawei example application](https://github.com/infobip/mobile-messaging-sdk-huawei/wiki/Example-application), provided with SDK.

> ### Notice: 
> From version 12.x onwards, HTTP is disabled by default for security reasons, see [migration guide](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Migration-guide) for more information.
