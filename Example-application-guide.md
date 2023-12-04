For `5.x` version - [Example Application Guide 5.x](Example-application-guide-5.x)

# How to run example application

## Prepare application configuration in portal
As the first step, you will need to have a [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) set up in [Infobip Portal](https://portal.infobip.com/push/applications) for your account with push registration enabled. If you already have it, then you can skip this section, otherwise:
1. Prepare your [Firebase Cloud Messaging](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging-(FCM-HTTP-v1-API)) to get `google-services.json` file and Server API Key.
2. Prepare your Infobip account to get your `application code`:
    1. [Create new application](https://www.infobip.com/docs/mobile-app-messaging/create-mobile-application-profile) on Infobip portal.
    2. Navigate to your Application where you will get the `application code`.
    3. Mark the "Available on Android" checkbox.
    4. Upload previously obtained Google Private Key JSON file.

    <center><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/FCMAppSetupPrivateKeyJson.png" alt="MAM Profile"/></center>

## Run example application in Android Studio

1. Clone Mobile Messaging SDK repository and open the project in Android Studio.
2. Go to `infobip-mobile-messaging-android-demo` module and add `application code` from previous step to `strings.xml`:
```xml
<resources>
    <string name="infobip_application_code">YOUR APPLICATION CODE</string>
    ...
</resources>
```
3. Add `google-services.json` you obtained in previous step to the `infobip-mobile-messaging-android-demo` folder.
4. Uncomment `apply plugin: 'com.google.gms.google-services'` from `infobip-mobile-messaging-android-demo/build.gradle` in order to apply [Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin).

`infobip-mobile-messaging-android-demo` is an example Android application for Mobile Messaging SDK and it has multiple product flavours configured for different use-cases.

| Product flavour | Description |
| --- | --- |
| `push` | application with simple layout which receives messages sent from the portal or through API |
| `deeplink` | application which handles deeplinks in messages as described in: [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F) |
| `web` | application which receives push messages and opens web view on notification tap as described in: [How to open application webView on message tap?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F) |
| `chat` | application with [In-app chat](https://www.infobip.com/docs/live-chat/getting-started#mobile-in-app-chat) where you can send and receive messages from [Livechat Widget](https://www.infobip.com/docs/live-chat/getting-started#mobile-in-app-chat) |
| `chatWithCalls` | same as `chat` flavour with example usage of [InfobipRtcUi](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Infobip-RTC-calls-and-UI) to support WebRTC calls in In-app chat|
| `cryptorMigration` | application which demonstrates how to [migrate from old ECB cryptor](https://github.com/infobip/mobile-messaging-sdk-android/wiki/ECB-Cryptor-migration)|

In order to run one of the flavours, select `{flavour}Debug` or `{flavour}Release` configuration for `infobip-mobile-messaging-android-demo` in Build Variants menu in Android Studio and run it as Android application on any Android device or [emulator](https://developer.android.com/training/basics/firstapp/running-app.html).

### Running chat example

Within the example application we offer the `chat` flavour for testing all available In-app chat features first-hand, and for comparing its source code with yours, in case you are facing any issue in your implementation.

In order to test the In-app chat in example application follow instructions in In-app chat [quick start guide](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#quick-start-guide).

Our `chat` flavour has different list of options, from the basic ways of presenting the In-app chat (as Activity, Fragment or View), to customising the chat, not forgetting the change of language for the UI, setting light or dark mode, etc. We invite you to play with it and discover everything Livechat has to offer.
