1. Implement Mobile Messaging library following [Mobile App Messaging quick start](https://www.infobip.com/docs/mobile-app-messaging/mobile-app-quick-start)
> #### Notice
> In Step 3 of [Android Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/README.md#quick-start-guide) **don't add** `<string name="google_app_id">SENDER ID</string>` to `values/strings.xml` because it will be read from your `google-services.json` file by [Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin)
2. Implement WebRTC library following [WebRTC quick start](https://www.infobip.com/docs/voice-and-video/webrtc#getting-started)
3. Resulting app/build.gradle file should have following Infobip dependencies:
```Gradle
dependencies {
    ...
    implementation ('com.infobip:infobip-mobile-messaging-android-sdk:+@aar') {
        transitive = true
    }
    implementation ('com.infobip:infobip-rtc:+@aar') {
            transitive = true
    }
}
```
4. To set up the the WebRTC library's Firebase, you need to create your own `FcmService` class which extends the `FirebaseMessagingService`. Follow [this article](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-integrate-the-Infobip-Mobile-Messaging-SDK-with-another-push-notifications-provider-using-a-custom-FirebaseMessagingService%3F) for Mobile Messaging library for processing push messages.

