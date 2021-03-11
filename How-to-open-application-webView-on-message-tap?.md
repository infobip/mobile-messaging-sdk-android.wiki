To provide url, which should be opened on notification tap or on in-app notification primary button tap, you can use [API](https://www.infobip.com/docs/api#programmable-communications/mobile-app-messaging/send-single-push-notification) (notificationOptions.primaryButtonAction parameter, action type will be "WEB_VIEW_URL") or [Infobip portal](https://portal.infobip.com/broadcast).

No additional coding is needed, but you could customize webView [theme](#theme).

### Theme

You can define your own custom theme for the webView in `styles.xml` and change action bar / toolbar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `IB_AppTheme.WebView` name.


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