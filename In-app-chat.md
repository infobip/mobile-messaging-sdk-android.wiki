- [Intro](#intro)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customizing chat view](#customizing-chat-view)
  * [Title](#title)
  * [Theme](#theme)
- [Handling notification taps](#handling-notification-taps)
  * [Tap behavior](#tap-behavior)
- [Events](#events)

# Intro

In-app chat SDK is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-android) and that's why Mobile Messaging should be included into your application and properly configured. If you haven't used Mobile Messaging SDK in you application yet, then please follow [Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android#quick-start-guide) to enable it. 

Once Mobile Messaging SDK is up and running, enabling Mobile Chat SDK is easy. Add dependency to your app's `build.gradle` file:
```
dependencies {
    ...
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-chat-sdk:3.+@aar"
}
```
Now you can start sending messages.

# Display In-app chat view

Mobile Messaging In-app SDK provides a built-in chat view which you can quickly embed into your own application. You can start chat view with just one line of code:

```java
InAppChat.getInstance(context).inAppChatView().show();
```

It will immediately open chat view activity on top of current activity:

<img src="images/ChatView.png?raw=true" alt="Chat View in Android" width="300px"/>

## Customizing in-app chat view

Certain attributes of built-in chat view are customizable through resources.

### Title

You can supply your custom title for chat activity via `mm_in_app_chat_view_title` string in `strings.xml`:

```xml
<resources>
    <string name="mm_in_app_chat_view_title">My Chat</string>
</resources>
```

### Theme

You can define your own custom theme for the chat view in `styles.xml` and change action bar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `mm_in_app_chat_view_theme` name for this theme.


```xml
<resources>
    <style name="mm_in_app_chat_view_theme" parent="Theme.AppCompat.Light.NoActionBar">
        <item name="colorPrimary">#DF531B</item>
        <item name="colorPrimaryDark">#D84315</item>

        <!-- Lines below are needed for compatibility and won't be necessary for future releases -->
        <item name="actionMenuTextColor">@android:color/white</item>
        <item name="windowActionModeOverlay">true</item>
    </style>
</resources>
```

 Note that `actionMenuTextColor` and `windowActionModeOverlay` should be defined inside this theme for compatibility. This requirement will be removed in future release.

### Handling message actions

In order to handle button taps for chat messages, you should create your broadcast receiver:

```java
private final BroadcastReceiver actionReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        ChatMessage message = ChatMessage.createFrom(intent);
        String actionId = intent.getStringExtra(MobileChat.EXTRA_ACTION_ID);
        
        // process tapped action
    }
};

```

And don't forget to register it for `"org.infobip.mobile.messaging.chat.CHAT_MESSAGE_VIEW_ACTION_TAPPED"` action 

```java
LocalBroadcastManager.getInstance(context).registerReceiver(actionReceiver, new IntentFilter(Event.CHAT_MESSAGE_VIEW_ACTION_TAPPED.getKey()));
```

Note that you can also register receiver at context level or inside your `AndroidManifest.xml`.

## Handling notification taps

Mobile Messaging SDK triggers [`CHAT_MESSAGE_TAPPED`](#events) event when user taps on chat message notification. You can register broadcast receiver for this event and process corresponding message:
```java
private final BroadcastReceiver tapReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        ChatMessage message = ChatMessage.createFrom(intent);
        
        // process message
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(tapReceiver, new IntentFilter(Event.CHAT_MESSAGE_TAPPED.getKey()));
```

### Tap behavior

The default behavior of Mobile Messaging SDK is to open default launcher activity when user taps on chat message notification. But you can also specify your own activity stack to use:

```java
InAppChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity.class, SecondActivity.class);
```

In this case library will create a stack of activities in the order specified in method call: `SecondActivity` will be on the top and then `FirstActivity`. Each activity will receive an intent with `ChatMessage` inside:

```java
ChatMessage message = ChatMessage.createFrom(intent);
```

## Events

Mobile Chat library supports a set of [events](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/java/org/infobip/mobile/messaging/chat/ChatEvent.java) which you can receive with intents in broadcast receivers:

| Event | Parameters | Description |
| --- | --- | --- |
| `CHAT_MESSAGE_RECEIVED` | `ChatMessage.createFrom(intent)` | Triggered when the message is received by the SDK |
| `CHAT_MESSAGE_SENT` | `ChatMessage.createFrom(intent)` | Triggered when the message is sent by the SDK |
| `CHAT_MESSAGE_TAPPED` | `ChatMessage.createFrom(intent)` | Triggered when notification for particular message is tapped by user |
| `CHAT_MESSAGE_VIEW_ACTION_TAPPED` | `ChatMessage.createFrom(intent)`, `intent.getStringExtra(EXTRA_ACTION_ID)` | Triggered when user presses a button on a particular message inside chat view |
| `CHAT_USER_INFO_SYNCHRONIZED` | `n/a` | Triggered when user profile is synchronized with servers |

You will need to register receiver for each event of interest. In your receiver you will be able to process parameters according to the table above, for example:

```java
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        ChatMessage message = ChatMessage.createFrom(intent);
        
        // process message
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(messageReceiver, new IntentFilter(Event.CHAT_MESSAGE_RECEIVED.getKey()));
```