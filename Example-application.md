# How to run example application

## Prepare application configuration in portal
As the first step, you will need to have an Application with Push enabled set up in Infobip Portal for your account. If you already have it, then you can skip this section, otherwise:
1. Prepare your [Cloud Messaging credentials](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging) to get Sender ID and Server API Key.
2. Prepare your Infobip account (https://portal.infobip.com/push/applications) to get your Application Code:
    1. [Create new application](https://dev.infobip.com/push-messaging/create-application) on Infobip Push portal.
    2. Navigate to your Application where you will get the Application Code.
    3. Mark the "Available on Android" checkbox.
    4. Insert previously obtained GCM Server Key (Server API Key).

    <center><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/GCMAppSetup.png" alt="CUP Settings"/></center>

## Run example application in Android Studio

Clone SDK repository and open the project in Android Studio. Go to `infobip-mobile-messaging-android-demo` module and add Cloud Sender ID and Application Code from previous step to `strings.xml`:
```xml
<resources>
    <string name="google_app_id">YOUR GCM SENDER</string>
    <string name="infobip_application_code">YOUR APPLICATION CODE</string>
    ...
</resources>
```

`infobip-mobile-messaging-android-demo` is an example Android application for Mobile SDK and it has multiple product flavours configured for different use-cases.

| Product flavour | Description |
| --- | --- |
| `push` | application with simple layout which receives messages sent from the portal or through API |
| `deeplink` | application which handles deeplinks in messages as described in: [How can I use "deeplink" from custom payload to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-can-I-use-%22deeplink%22-from-custom-payload-to-land-user-to-a-particular-app-page%3F) |
| `web` | application which receives push messages and opens web view on notification tap as described in: [How to open application webView on message tap?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F) |
| `chat` | application with simple chat view layout where you can send messages and receive messages from API |

In order to run one of the flavours, select `{flavour}Debug` or `{flavour}Release` configuration for `infobip-mobile-messaging-android-demo` in Build Variants menu in Android Studio and run it as Android application on any Android device or [emulator](https://developer.android.com/training/basics/firstapp/running-app.html).

### Running chat example

Use `chatDebug` or `chatRelease` for debug and release configurations accordingly. Once application starts, you will be able to send and receive messages.

<img src="images/ExampleScreen.png" alt="Mobile Chat Example" width="300px"/>

You can use Chat HTTP APIs to [receive messages](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Receive-chat-message) in your backend and [send messages](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Send-chat-message) from your backend. Use copy button at the top right corner of the application to copy Push Registration ID to clipboard and to use it for targeting this device. All communication between your backend and this device will be stored on device. 