For `5.x` version - [Example Application Guide 5.x](Example-application-guide-5.x)

# How to run example application

## Prepare application configuration in portal
As the first step, you will need to have an Application with Push enabled set up in Infobip Portal for your account. If you already have it, then you can skip this section, otherwise:
1. Prepare your [Cloud Messaging credentials](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging) to get `google-services.json` file and Server API Key.
2. Prepare your Infobip account (https://portal.infobip.com/push/applications) to get your Application Code:
    1. [Create new application](https://www.infobip.com/docs/mobile-app-messaging/create-mobile-application-profile) on Infobip Push portal.
    2. Navigate to your Application where you will get the Application Code.
    3. Mark the "Available on Android" checkbox.
    4. Insert previously obtained FCM Server Key (Server API Key).

    <center><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/FCMAppSetup.png" alt="CUP Settings"/></center>

## Run example application in Android Studio

1. Clone SDK repository and open the project in Android Studio.
2. Go to `infobip-mobile-messaging-android-demo` module and add Application Code from previous step to `strings.xml`:
```xml
<resources>
    <string name="infobip_application_code">YOUR APPLICATION CODE</string>
    ...
</resources>
```
3. Add `google-services.json` file from 1st step to the `infobip-mobile-messaging-android-demo` folder.
4. Uncomment `apply plugin: 'com.google.gms.google-services'` from infobip-mobile-messaging-android-demo/build.gradle`

`infobip-mobile-messaging-android-demo` is an example Android application for Mobile SDK and it has multiple product flavours configured for different use-cases.

| Product flavour | Description |
| --- | --- |
| `push` | application with simple layout which receives messages sent from the portal or through API |
| `deeplink` | application which handles deeplinks in messages as described in: [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F) |
| `web` | application which receives push messages and opens web view on notification tap as described in: [How to open application webView on message tap?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F) |
| `chat` | application with simple chat view layout where you can send messages and receive messages from API |
| `chatWithCalls` | same as `chat` flavour with example usage of [InfobipRtcUi](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Infobip-RTC-calls-and-UI) to support WebRTC calls |
| `cryptorMigration` | application which demonstrates how to [migrate from old ECB cryptor](https://github.com/infobip/mobile-messaging-sdk-android/wiki/ECB-Cryptor-migration)|

In order to run one of the flavours, select `{flavour}Debug` or `{flavour}Release` configuration for `infobip-mobile-messaging-android-demo` in Build Variants menu in Android Studio and run it as Android application on any Android device or [emulator](https://developer.android.com/training/basics/firstapp/running-app.html).

### Running chat example

Use `chatDebug` or `chatRelease` for debug and release configurations accordingly. Once application starts, there is a button that leads you to the chat activity where you'll be able to send and receive messages.
