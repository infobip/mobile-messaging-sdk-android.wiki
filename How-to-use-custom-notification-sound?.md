For playing custom sounds, make sure you have [sound file in your application project](#add-sound-file-to-the-application-project) to be able to target it by [sending a message](#send-message). 

[Check the cases](#why-dont-i-hear-my-custom-sound) when your custom sound won't be played.

## Add sound file to the application project
Place custom sound files in your project in `res/raw` directory. If the folder does not exist, create it. Make sure that your file is in one of the [supported audio formats](https://developer.android.com/guide/topics/media/media-formats.html#audio-formats).

## Initialize Custom Channel
Use `.withCustomNotificationChannel()` method with your channel name and channel id:

```kotlin
MobileMessaging.Builder(application)
    .withCustomNotificationChannel("your-channel-id", "Your Channel Name", "your-audio-file")
    .withDisplayNotification(NotificationSettings.Builder(this)
        .withMultipleNotifications()
        .build())
    .build()
```

<details>
  <summary>expand to see Java code</summary>
```java
 new MobileMessaging.Builder(this)
                .withCustomNotificationChannel("your-channel-id", "Your Channel Name", "your-audio-file")
                .withDisplayNotification(new NotificationSettings.Builder(this)
                        .withMultipleNotifications()
                        .build())
                .build();
```
</details>

## Send message
In order for custom notification sound to be played by the OS, you need to [send message by API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) with the name of the sound (with or without extension) by using `soundName` parameter in `notificationOptions`, or [Portal](https://portal.infobip.com/) by filling `Sound name` field in Advanced Settings -> Notification Settings -> Standard -> Play Sound on Device .

## Why don't I hear my custom sound?

MM SDK builds notification in notification centre by using default device sound. Default sound is played if:
- custom sound name isn't set

Sound will not be played if:
- sound file is not found by the provided name (valid name: `my_sound.wav`)
- sound file is not valid - file is of wrong extension
- on Android 8.0 and later, the notification is posted to a channel other than your custom sound channel. This happens when the SDK's default channels are disabled, because `withCustomNotificationChannel()` is then ignored, or when the custom-payload key or a mapping of a [notification channel configuration](Notification-channels#custom-sound-channels) selects another channel. The notification then plays that channel's sound.

> NOTE: Prerequisite for playing any sound is that sound is enabled for device and for your application.
