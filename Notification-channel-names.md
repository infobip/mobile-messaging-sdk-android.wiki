# Notification channel names

On Android 8.0 (API 26) and above, the Mobile Messaging SDK creates several notification channels. Users see these channels in **Settings → Apps → *Your app* → Notifications**. By default, each channel name is your app name plus a short English description, for example *"MyApp High Priority"*.

You can rename the channels or translate them into any language your app supports. To do so, override the SDK's string resources in your application.

## Default channels

The SDK always creates these channels.

| String resource | Default value | Used for |
|---|---|---|
| `mm_notification_channel_default` | `%1$s` | Notifications with sound and vibration |
| `mm_notification_channel_vibration` | `%1$s Vibration` | Notifications with vibration only (no sound) |
| `mm_notification_channel_sound` | `%1$s Sound` | Notifications with sound only (no vibration) |
| `mm_notification_channel_quiet` | `%1$s Quiet` | Notifications with no sound and no vibration |

## High priority (heads-up) channels


| String resource | Default value | Used for |
|---|---|---|
| `mm_notification_channel_high_priority` | `%1$s High Priority` | Heads-up notifications with sound and vibration |
| `mm_notification_channel_high_priority_vibration` | `%1$s High Priority, Vibration` | Heads-up notifications with vibration only |
| `mm_notification_channel_high_priority_sound` | `%1$s High Priority, Sound` | Heads-up notifications with sound only |
| `mm_notification_channel_high_priority_quiet` | `%1$s High Priority, Quiet` | Heads-up notifications with no sound and no vibration |

## Custom sound channels

These channels are created only if you set a custom channel with `MobileMessaging.Builder.withCustomNotificationChannel(channelId, channelName, notificationAudio)`. They're used for messages that play your custom sound.

For these resources, `%1$s` is replaced with your app name followed by the `channelName` you passed, for example *"MyApp Promotions"*.

| String resource | Default value | Used for |
|---|---|---|
| `mm_notification_channel_custom` | `%1$s` | Custom sound, no vibration |
| `mm_notification_channel_custom_vibration` | `%1$s Vibration` | Custom sound with vibration |
| `mm_notification_channel_custom_high_priority` | `%1$s High Priority` | Custom sound, heads-up, no vibration (only if heads-up is enabled) |
| `mm_notification_channel_custom_high_priority_vibration` | `%1$s High Priority, Vibration` | Custom sound, heads-up, with vibration (only if heads-up is enabled) |

## The `%1$s` placeholder

`%1$s` is replaced with your app name (for custom sound channels, your app name followed by your channel name). You can:

- put it anywhere in the string, which helps in languages with a different word order, or
- leave it out, so the channel name doesn't include the app name.

## How to override

Add the strings you want to change to your app's `strings.xml`. You only need to include the ones you change. Any string you leave out keeps the SDK default.

```xml
<!-- app/src/main/res/values/strings.xml (default / English) -->
<resources>
    <string name="mm_notification_channel_default">General notifications</string>
    <string name="mm_notification_channel_high_priority">Important notifications</string>
</resources>
```

```xml
<!-- app/src/main/res/values-de/strings.xml (German) -->
<resources>
    <string name="mm_notification_channel_default">Allgemeine Benachrichtigungen</string>
    <string name="mm_notification_channel_vibration">%1$s – Vibration</string>
    <string name="mm_notification_channel_sound">%1$s – Ton</string>
    <string name="mm_notification_channel_quiet">%1$s – Lautlos</string>
    <string name="mm_notification_channel_high_priority">Wichtige Benachrichtigungen</string>
    <string name="mm_notification_channel_high_priority_vibration">%1$s – Wichtig, Vibration</string>
    <string name="mm_notification_channel_high_priority_sound">%1$s – Wichtig, Ton</string>
    <string name="mm_notification_channel_high_priority_quiet">%1$s – Wichtig, lautlos</string>
</resources>
```

## Notes

- **When names update:** the SDK applies channel names when it starts. After you change a string, or the user changes the device language, the new names appear the next time the app starts.
- **User settings are kept:** renaming a channel doesn't reset what the user chose for it, such as sound, importance or whether it's blocked. Channel IDs never change.
- **Formatting:** only use the `%1$s` placeholder. Any other format specifier (for example `%2$s` or `%d`) makes formatting fail. If that happens, the SDK uses the plain app name as the channel name and logs an error. Escape apostrophes as `\'`, as in any Android string resource.
