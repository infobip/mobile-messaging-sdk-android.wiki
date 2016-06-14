Any message sent to the end user has a seen status. Message can be either seen or not seen (default). You can change the default status in order to collect additional analytics for your campaigns. 
To mark a particular message as seen, call `setMessagesSeen()` method of `MobileMessaging` with an array containing IDs of messages that you want to mark as seen:

```java
MobileMessaging.getInstance(MainActivity.this).setMessagesSeen("messageId1", "messageId2");
```

Mobile Messaging SDK will automatically deliver the status change to the server.