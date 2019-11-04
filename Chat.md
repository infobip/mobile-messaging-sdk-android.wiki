- [Intro](#intro)
- [Built-in Chat UI](#built-in-chat-ui)
  * [Customizing chat view](#customizing-chat-view)
    + [Title](#title)
    + [Empty state text](#empty-state-text)
    + [Theme](#theme)
  * [Using actionable chat messages](#using-actionable-chat-messages)
    + [Sending messages with categories from your server](#sending-messages-with-categories-from-your-server)
    + [Registering categories for chat view](#registering-categories-for-chat-view)
    + [Handling message actions](#handling-message-actions)
- [Mobile Chat Android APIs](#mobile-chat-android-apis)
  * [Sending messages](#sending-messages)
  * [Displaying messages](#displaying-messages)
  * [Changing user profile](#changing-user-profile)
  * [Handling notification taps](#handling-notification-taps)
    + [Tap behavior](#tap-behavior)
  * [Events](#events)
  * [Message storage](#message-storage)
    + [Registering for changes](#registering-for-changes)

# Intro

Mobile Chat SDK is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-android) and that's why Mobile Messaging should be included into your application and properly configured. If you haven't used Mobile Messaging SDK in you application yet, then please follow [Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android#quick-start-guide) to enable it. 

Once Mobile Messaging SDK is up and running, enabling Mobile Chat SDK is easy. Add dependency to your app's `build.gradle` file:
```
dependencies {
    ...
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-chat-sdk:1.12.+@aar"
}
```
Now you can start sending messages: 
``` java
MobileChat.getInstance(context).sendMessage("Hello there!");
```

# Built-in Chat UI

Mobile Messaging Chat SDK provides a built-in chat view which you can quickly embed into your own application. You can start chat view with just one line of code:

```java
MobileChat.getInstance(context).chatView().show();
```

It will immediately open chat view activity on top of current activity:

<img src="images/ChatView.png?raw=true" alt="Chat View in Android" width="300px"/>

## Customizing chat view

Certain attributes of built-in chat view are customizable through resources.

### Title

You can supply your custom title for chat activity via `mm_chat_view_title` string in `strings.xml`:

```xml
<resources>
    <string name="mm_chat_view_title">My Chat</string>
</resources>
```

### Empty state text

You can set custom empty state text for the message list. In-text hyperlinks and app links are supported and once user taps on such link, SDK will try to open the link in a suitable application.

```xml
<resources>
    <string name="mm_chat_view_empty_state_text">You have no messages. \nVisit <![CDATA[<a href="https://example.com/docs">Website</a>]]> for more details.</string>
</resources>
```

Note `CDATA` syntax of url inside string resource. This is needed to properly render it inside view.

### Theme

You can define your own custom theme for the chat view in `styles.xml` and change action bar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `mm_chat_view_theme` name for this theme.


```xml
<resources>
    <style name="mm_chat_view_theme" parent="Theme.AppCompat.Light.NoActionBar">
        <item name="colorPrimary">#DF531B</item>
        <item name="colorPrimaryDark">#D84315</item>

        <!-- Lines below are needed for compatibility and won't be necessary for future releases -->
        <item name="actionMenuTextColor">@android:color/white</item>
        <item name="windowActionModeOverlay">true</item>
    </style>
</resources>
```

 Note that `actionMenuTextColor` and `windowActionModeOverlay` should be defined inside this theme for compatibility. This requirement will be removed in future release.

## Using actionable chat messages

You will need to register custom actions for chat view in order to be able to use messages with action buttons and to be able to handle button clicks for such.

### Registering categories for chat view

You can register [custom notification categories](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Interactive-notifications#custom-categories) for incoming chat messages. 

```java
NotificationCategory inviteCategory = new NotificationCategory("category_offer",
        new NotificationAction.Builder()
                .withId("action_try_for_free")
                .withTitleResourceId(R.string.notification_action_try_for_free)
                .build());

MobileChat.getInstance(context).chatView()
        .withActionCategories(inviteCategory)
        .show();

```

Message that contains any of categories will be rendered into message with buttons in chat view with maximum of 2 buttons. Below is the example for custom category to offer your product to a user:

<img src="images/MessageWithAction.png?raw=true" alt="Chat View in Android" width="300px"/>

### Sending messages with categories from your server

You can send messages with categories using [Chat HTTP API](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Send-chat-message). You will have to provide `notificationOptions` inside request body with `category` set to the one you've registered in SDK:

``` json
POST /push/1/applications/{applicationCode}/chat/message HTTP/1.1
Host: api.infobip.com
Authorization: Basic your-base64-creds
Content-Type: application/json
{
    "to": {
        "pushRegistrationId": "ef0571a3-1760-49c5-9f9b-548651b4847b"
    },
    "text": "Would you like to try our new product?",
    "notificationOptions": {
        "category": "category_offer"
    },
    "author": {
        "firstName": "FooBar"
    }
}
```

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

# Mobile Chat Android APIs

Mobile Chat library provides set of APIs to send and receive messages and manage user profile.

## Sending messages

Sending messages is simple:

```java
MobileChat.getInstance(context).sendMessage("Hello, World!");
```

Apart from sending text-only messages, you can also add a json object with custom data to each message:

```java
JSONObject json = new JSONObject();
json.put("key", "value");

MobileChat.getInstance(context).sendMessage("Hello, World!", json);
```

Sending is asynchronous, so if you want to understand whether sending was successful or if it failed, then you will need to also handle the result via callback:

```java
MobileChat.getInstance(context).sendMessage("Hello, World!", json, new MobileMessaging.ResultListener<ChatMessage>() {
    @Override
    public void onResult(ChatMessage message) {
        // handle success
    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error
    }
});
```

Note that you can also handle result via `"org.infobip.mobile.messaging.chat.CHAT_MESSAGE_SENT"`, refer to [Events](#events) for details.

## Displaying messages

The easiest way to display list of chat messages in your message screen is to [register for changes](#registering-for-changes) and to update your message list whenever there's a change in message store. You can use set of different callbacks to update or clear your message list:

```java
void onNew(ChatMessage message);
void onUpdated(ChatMessage message);
void onDeleted(String messageId);
void onAllDeleted();
```

Data in message store is automatically updated by the library, so the library will trigger appropriate callback when necessary.

## Changing user profile

Each chat message has an author, and each author has following properties:
- id
- first name
- last name
- middle name
- email
- gsm
- custom data

You will be able to get information about author of each incoming message via:

```java
ChatMessage chatMessage;
...
ChatParticipant author = chatMessage.getAuthor();
```

In order for other users to receive your details, you should fill your user profile:

```java
ChatParticipant user = MobileChat.getInstance(context).getUserInfo();

user.setFirstName("Boris");
user.setLastName("Yurinov");
user.setGsm("385989000000");

MobileChat.getInstance(context).setUserInfo(user);
```

Note that you can also provide your own `id` of a user which will identify same user across different devices:

```java
ChatParticipant user;
...
user.setId("my-own-unique-user-id");
```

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
MobileChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity.class, SecondActivity.class);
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

## Message storage

Mobile Chat SDK provides a built-in message storage which will store all incoming and outgoing messages. This storage is used by built-in chat view and it also has a set of comprehensive APIs which you can use in your custom message views.

```java
ChatMessageStorage storage = MobileChat.getInstance(context).getChatMessageStorage();
```
 
You can get all messages as well as single message: 

```java
List<ChatMessage> messages = storage.findAllMessages();
ChatMessage message = storage.findMessage("unique-message-id");
```

count all messages and unread messages separately:

```java
long numOfMessages = storage.countAllMessages();
long numOfUnreadMessages = storage.countAllUnreadMessages(); 
```

save messages to storage:

```java
ChatMessage newMessage = new ChatMessage();
newMessage.setBody("This is generated message");

storage.save(newMessage);
```

and delete one message or all of them:

```java
storage.delete("unique-message-id");
storage.deleteAll();
```

### Registering for changes

You can register a listener and your listener will be notified about any changes withing the storage:

```java
ChatMessageStorage.Listener myListener = new ChatMessageStorage.Listener() {
    @Override
    public void onNew(ChatMessage message) {
        // handle new message
    }

    @Override
    public void onUpdated(ChatMessage message) {
        // message changed
    }

    @Override
    public void onDeleted(String messageId) {
        // message deleted
    }

    @Override
    public void onAllDeleted() {
        // all messages deleted
    }
};

storage.registerListener(myListener);
```

Don't forget to unregister your listener when it is no longer needed with `storage.unregisterListener(myListener)`.