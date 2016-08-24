Mobile Messaging library provides the ability to send upstream messages from mobile device, also known as Mobile Originated (MO) messages.

MO messages sent from users' smartphone are forwarded to your own server. Once your server receives an MO message, it’s up to its' logic to identify the message recipient (destination identifier) and what to do with data received from mobile devices. Destination identifier might be any string you choose to define as the wanted destination of your MO message.

**Prerequisites**
* exposed server URL,
* create MO action as described [here](https://dev.infobip.com/),
* mobile application to send upstream messages.

**Server side**

First, it's important to know how will data you receive look like. You will receive something like this:
```java
{
  "receiver": "jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl",
    "text": "Howdy",
    "payload": {
      "key": "value"
    }
   ...
}
```
This three properties are important to us to dispatch push messages, you can see the complete payload here(some link to complete payload).

Next, you need to process received data and dispatch it to your mobile application using Infobip's' [Push API](https://dev.infobip.com/v1/docs/send-multiple-push).
You can do something like this:
```java
MoMessage moMessage = gson.fromJson(req.getReader(), MoMessage.class);
PushMessagesBody pushMessagesBody = new PushMessagesBody(moMessage.getReceiver(), moMessage.getText(), moMessage.getPayload());
postMessage(pushMessagesBody);
```

###Sending messages with custom payload

Use following API to send messages from mobile device:
```java
MoMessage message = new MoMessage();
message.setDestination("destination_identifier");
message.setText("This is my mobile-originated message!");

Map<String, Object> customPayload = new HashMap<>();
customPayload.put("custom_key_1_string", "string_value");
customPayload.put("custom_key_2_number", 1);
customPayload.put("custom_key_3_boolean", true);
message.setCustomPayload(customPayload);

MobileMessaging.getInstance(context).sendMessages(message);
```

###Receiving sent message status

Register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) in order to receive status information about each sent message as described in [MESSAGES_SENT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#messages_sent) event.