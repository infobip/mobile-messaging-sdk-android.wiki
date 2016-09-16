Mobile Messaging library provides the ability to send inbound messages from mobile device, also known as [Mobile Originated (MO) messages](http://www.infobip.com/en/glossary/mo-mobile-originated).

MO messages sent from users' smartphone can be 
* [forwarded by](https://dev.infobip.com/) our system to your own server or
* [pulled from](https://dev.infobip.com/) our system to your own server

Once your server receives an MO message, it’s up to its' logic to identify the message recipient (destination identifier) and what to do with data received from mobile devices. Destination identifier might be any string you choose to define as the wanted destination of your MO message.
> NOTE: Please, follow the instructions linked above for configuring MO forward or pull action. Without this configuration you won't be able to receive MO messages on your server

##Sending messages - mobile implementation

###Sending messages with custom payload

Use following API to send messages from mobile device:
```java
Message message = new Message();
message.setDestination("jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl");
message.setBody("This is my mobile-originated message!");

JSONObject customPayload = new JSONObject();
customPayload.put("custom_key_1_string", "string_value");
customPayload.put("custom_key_2_number", 1);
customPayload.put("custom_key_3_boolean", true);
message.setCustomPayload(customPayload);

MobileMessaging.getInstance(context).sendMessages(message);
```

###Receiving sent message status

Register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) in order to receive status information about each sent message as described in [MESSAGES_SENT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#messages_sent) event.

##Receiving messages - server implementation

After you've configured desired MO actions your server is able to receive sent inbound messages. Complete payload received from mobile devices is described on [forward method](https://dev.infobip.com/) and [pull method](https://dev.infobip.com/) pages.

Here's an example of the received MO message (partial payload):
```java
{  
   "data":{  
      "record":[  
         {  
            "receiver": "jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl",
            "text": "This is my mobile-originated message!",
            "payload": {
               "custom_key_1_string": "string_value",
               "custom_key_2_number": 1,
               "custom_key_3_boolean": true
            },
            ...
         }
      ]
   }
}
```

These three properties taken out of the complete payload are important for our example of dispatching push messages to the desired receiver/destination.

To dispatch received data to your mobile application using Infobip's' [Push API](https://dev.infobip.com/v1/docs/send-multiple-push) you can implement something like this (incomplete example):
```java
MoMessage moMessage = gson.fromJson(req.getReader(), MoMessage.class);
PushMessagesBody pushMessagesBody = new PushMessagesBody(moMessage.getReceiver(), moMessage.getText(), moMessage.getPayload());
postMessage(pushMessagesBody);
```