**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customize In-app chat view](#customize-in-app-chat-view)
- [Handle notification taps](#handle-notification-taps)
- [Library events](#library-events)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)

# Intro

In-app chat SDK is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-android) and that's why Mobile Messaging should be included into your application and properly configured. If you haven't used Mobile Messaging SDK in you application yet, then please follow [Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android#quick-start-guide) to enable it. 

Once Mobile Messaging SDK is up and running, enabling In-app chat SDK is easy. Add dependencies to your app's `build.gradle` file:
```
dependencies {
    ...
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-chat-sdk:4.+@aar"
    implementation 'androidx.exifinterface:exifinterface:1.1.0'  // can be any 1.+ version, 1.1.0 is an example
}
```
Starting from [4.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.0.0) version method for activation of in-app chat service should be called after initializing MobileMessaging SDK:
```kotlin
    InAppChat.getInstance(context).activate()
```
<details><summary>expand to see Java code</summary>
<p>

```java
   InAppChat.getInstance(context).activate();
```

</p>
</details>

Now you can start sending messages.

# Display In-app chat view

Mobile Messaging In-app SDK provides a built-in chat view which you can quickly embed into your own application. You need to start chat view with just one line of code:

```kotlin
InAppChat.getInstance(context).inAppChatView().show()
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).inAppChatView().show();
```

</p>
</details>

It will immediately open chat view activity on top of current activity.

## Customize In-app chat view

Certain attributes of built-in chat view are customizable through resources.

### Title

You can supply your custom title for chat activity via `ib_chat_view_title` string in `strings.xml`:

```xml
<resources>
    <string name="ib_chat_view_title">My Chat</string>
</resources>
```

### Theme

You can define your own custom theme for the chat view in `styles.xml` and change action bar / toolbar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `IB_AppTheme.Chat` name for this chat view theme and `IB_AppTheme.ChatAttach` name for chat attachments preview theme.


```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

```xml
<resources>
    <style name="IB_AppTheme.ChatAttach">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- color of toolbar background -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

## Handle notification taps

Mobile Messaging SDK triggers [`NOTIFICATION_TAPPED`](#events) event when user taps on chat message notification. 
Note that chat messages may be recognized by `Message.isChatMessage()` attribute:

You can register broadcast receiver for this event and process corresponding message:
```kotlin
val tapReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        val message = Message.createFrom(intent)
        if (message.isChatMessage()) {
            // process message
        }
    }
}
LocalBroadcastManager.getInstance(context).registerReceiver(tapReceiver, IntentFilter(Event.NOTIFICATION_TAPPED.key))
```
<details><summary>expand to see Java code</summary>
<p>

```java
private final BroadcastReceiver tapReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent);
        
        if (message.isChatMessage()) {
            // process message
        }
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(tapReceiver, new IntentFilter(Event.NOTIFICATION_TAPPED.getKey()));
```

</p>
</details>

### Tap behavior

The default behavior of Mobile Messaging SDK is to open default launcher activity when user taps on chat message notification. But you can also specify your own activity stack to use:

```kotlin
InAppChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity::class.java, SecondActivity::class.java)
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity.class, SecondActivity.class);
```

</p>
</details>

In this case library will create a stack of activities in the order specified in method call: `SecondActivity` will be on the top and then `FirstActivity`. Each activity will receive an intent with `Message` inside:

```kotlin
val message: Message = Message.createFrom(intent)
```
<details><summary>expand to see Java code</summary>
<p>

```java
Message message = Message.createFrom(intent);
```

</p>
</details>

## Library events

In-app chat library supports following set of [library events](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events) related to messages as core SDK which you can receive with intents in broadcast receivers:

| Event | Parameters | Description |
| --- | --- | --- |
| `MESSAGE_RECEIVED` | `Message.createFrom(intent)` | Triggered when the message is received by the SDK |
| `NOTIFICATION_TAPPED` | `Message.createFrom(intent)` | Triggered when notification for particular message is tapped by user |

You will need to register receiver for each event of interest. In your receiver you will be able to process parameters according to the table above, for example:

```kotlin
private val messageReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        val message = Message.createFrom(intent)
        // process message
    }
}
LocalBroadcastManager.getInstance(context).registerReceiver(messageReceiver, IntentFilter(Event.MESSAGE_RECEIVED.key))
```
<details><summary>expand to see Java code</summary>
<p>

```java
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent);
        
        // process message
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(messageReceiver, new IntentFilter(Event.MESSAGE_RECEIVED.getKey()));
```

</p>
</details>

# Sending attachments

Starting from [3.1.0 SDK version](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/3.1.0), we've added sending attachments feature.
In order to be able to capture photo and video you will need to declare uses-permission in `Manifest.xml`. Add CAMERA and WRITE_EXTERNAL_STORAGE permission inside <manifest> tag.
```
<manifest ...>
...
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
...
```
> ### Notice:
> Images captured from camera are resized to `MAX_HEIGHT = 1280.0f` and `MAX_WIDTH = 720.0f` and saved to `/Pictures/<Your app name>/InAppChat` folder.

# Attachments preview

Starting from [3.4.0 SDK version](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/3.4.0), we added attachments preview feature.
In order to be able to save attachment you will need to declare uses-permission in `Manifest.xml`. Add WRITE_EXTERNAL_STORAGE permission inside <manifest> tag if it's not added on previous step.
```
<manifest ...>
...
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
...
```

# Supported attachment types

| Media type | File size | File format |
| --- | --- | --- |
|image|10MB|JPG, JPEG, PNG|
|video|10MB|MP4|
