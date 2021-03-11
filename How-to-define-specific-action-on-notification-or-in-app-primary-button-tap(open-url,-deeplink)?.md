Supported on Android since version [3.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/3.4.0)

Available actions:
*  Opening of the external web content in webView
*  Opening of the external web content in device browser
*  Opening of particular mobile app screen over deeplink

To define which action to perform on notification tap or on in-app notification primary button tap you can use [API](https://www.infobip.com/docs/api#programmable-communications/mobile-app-messaging/send-single-push-notification) (`notificationOptions.primaryButtonAction parameter`) or [Infobip portal](https://portal.infobip.com/broadcast).

## Implementation of action handling within the application

### Opening of the external web content in webView

WebView will be opened automatically without additional coding, but theme could be customized as described in [How to open application webView on message tap?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F)

### Opening of the external web content in device browser

Will be opened automatically without additional coding.

### Opening of particular mobile app screen over deeplink

Example can be found by the link - [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

## `Message` object

`Message` object can contain following fields, depending on action, which is used.

```kotlin
val webViewUrl: String = message.webViewUrl // URL, url to display in webView
val browserUrl: String = message.browserUrl // URL, url to open in browser
val deepLink: String = message.deeplink // URL, deeplink url
```
<details><summary>expand to see Java code</summary>
<p>

```java
String webViewUrl = message.getWebViewUrl(); // URL, url to display in webView
String browserUrl = message.getBrowserUrl(); // URL, url to open in browser
String deepLink = message.getDeeplink(); // URL, deeplink url
```

</p>
</details>