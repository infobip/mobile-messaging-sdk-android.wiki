Mobile Messaging library provides the ability to send inbound messages from mobile device, also known as [Mobile Originated (MO) messages](http://www.infobip.com/en/glossary/mo-mobile-originated).

MO messages sent from users' smartphone can be: 
* [forwarded by](https://dev.infobip.com/) our system to your own server or
* [pulled from](https://dev.infobip.com/) our system by your own server

Once your server receives an MO message, it’s up to its' logic to identify the message recipient (destination identifier) and what to do with data received from mobile devices. Destination identifier might be any string you choose to define as the wanted destination of your MO message.
> NOTE: Please, follow the instructions linked above for configuring MO forward or pull action. Without this configuration you won't be able to receive MO messages on your server

## Sending messages - mobile implementation

### Sending messages with custom payload

Use following API to send messages from mobile device:
```java
Message message = new Message();
message.setDestination("jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl");
message.setBody("This is my mobile-originated message!");

JSONObject customPayload = new JSONObject();
customPayload.put("order_name", "pizza_capriciossa");
customPayload.put("rushed_delivery", true);
customPayload.put("coupon_number", 44869320);
message.setCustomPayload(customPayload);

MobileMessaging.getInstance(context).sendMessages(message);
```

### Receiving sent message status

You can receive message status using two methods:

1. supply ResultListener of [MobileMessaging](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java); 
2. register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) in order to receive status information about each sent message as described in [MESSAGES_SENT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#messages_sent) event.

## Receiving messages - server implementation

After you've configured desired MO actions your server is able to receive sent inbound messages. Complete payload received from mobile devices is described on [forward method](https://dev.infobip.com/) and [pull method](https://dev.infobip.com/) pages.

Here's an example of the received MO message (partial payload):
```java
{  
   "data":{  
      "record":[  
         {  
            "sender": "gbh-rerw4UHyx5my3KNKLd-JJLKdsLndso",
            "receiver": "jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl",
            "text": "This is my mobile-originated message!",
            "payload": {
               "order_name": "pizza_capriciossa",
               "rushed_delivery": true,
               "coupon_number": 44869320,
            },
            ...
         }
      ]
   }
}
```

These four properties taken out of the complete payload are important for our example of dispatching push messages to the desired receiver/destination.

You can dispatch received data to your receiver/destination using Infobips' [Push API](https://dev.infobip.com/docs/send-single-push) where:
- "from" relates to "sender", 
- "to" relates to "receiver", 
- "text" to "text" and 
- "customPayload" to "payload" attribute.