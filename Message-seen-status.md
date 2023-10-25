Any message sent to the end user can have a seen status, it can be either seen or not seen. You can enrich analytics and statistics of sent messages by using `Seen` status in your mobile application. MM SDK will by default mark messages as seen if user taps on notifications.

To manually mark a particular message as seen, call `setMessagesSeen()` method of `MobileMessaging` with an array containing IDs of messages that you want to mark as seen:

```kotlin
var message1: Message
var message2: Message
...

MobileMessaging.getInstance(context).setMessagesSeen(message1.messageId, message2.messageId)
```
<details><summary>expand to see Java code</summary>
<p>

```java
Message message1;
Message message2;
...

MobileMessaging.getInstance(context).setMessagesSeen(message1.getMessageId(), message2.getMessageId());
```

</p>
</details>

Mobile Messaging SDK will automatically deliver the status change to the server.


### Receiving seen reports status

You can receive seen reports status if you register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) for seen status as described in [SEEN_REPORTS_SENT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#seen_reports_sent) event.

### Marking message as seen on notification tap

Mobile Messaging SDK will automatically update delivery status to the server. Library will also mark messages as seen if user taps on such notifications. If you want to disable this behaviour and do not mark messages as seen on notification tap, use "withoutMarkingSeenOnNotificationTap()" method during initialization.

```kotlin
MobileMessaging.Builder(application)
        .withoutMarkingSeenOnNotificationTap()
        .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
new MobileMessaging.Builder(application)
        .withoutMarkingSeenOnNotificationTap()
        .build();
```

</p>
</details>
