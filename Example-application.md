# Getting started with Example application

This guide will help you get up and running with the example application provided with the Mobile Messaging SDK for Android.

1. Download latest version of [Mobile Messaging SDK for Android](https://github.com/infobip/mobile-messaging-sdk-android/archive/master.zip).
2. Prepare your Google Cloud Messaging credentials as described in [Google Cloud Messaging Guide](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Google-Cloud-Messaging-guide).
3. Prepare your [Infobip account](https://portal.infobip.com/push/) to get your Application Code:
    1. [Create new application](https://dev.infobip.com/v1/docs/push-introduction-create-app) on Infobip Push portal.
    2. Navigate to your Application where you will get the Application Code.
    3. Mark the "Available on Android" checkbox.
    4. Insert previously obtained GCM Server Key.
    <center><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/GCMAppSetup.png" alt="CUP Settings"/></center>
4. Add GCM Sender ID, obtained in step 2, and Infobip Application Code, obtained in step 3, to values/strings.xml resource file.

        <resources>
            ...
            <string name="google_app_id">YOUR GCM SENDER</string>
            <string name="infobip_application_code">YOUR APPLICATION CODE</string>
            ...
        </resources>

5. Build **infobip-mobile-messaging-android-demo** application from the Mobile Messaging SDK project and [run on your device or emulator](https://developer.android.com/training/basics/firstapp/running-app.html).

Now you should be able to launch Push campaigns in the portal and receive Push messages in your application.