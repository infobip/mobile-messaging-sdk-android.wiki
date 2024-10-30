Mobile Messaging library provides the ability to send inbound messages from mobile device, also known as [Mobile Originated (MO) messages](http://www.infobip.com/en/glossary/mo-mobile-originated).

MO messages sent from users' smartphone can be **forwarded** by our system to your own server. To activate the service please follow the [configuration setup](https://www.infobip.com/docs/mobile-app-messaging/receive-mobile-app-users-responses-over-api#configuration) and [action setup](https://www.infobip.com/docs/mobile-app-messaging/receive-mobile-app-users-responses-over-api#setup-action).

Once your server receives an MO message, it’s up to its' logic to identify the message recipient (destination identifier) and what to do with data received from mobile devices. Destination identifier might be any string you choose to define as the wanted destination of your MO message.
> NOTE: Please, follow the instructions linked above for configuring MO forward action. Without this configuration you won't be able to receive MO messages on your server

## Sending messages - mobile implementation

### Sending messages with custom payload

Following example code shows how you can send MO messages from mobile device:
```kotlin
val message = Message()
message.destination = "jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl"
message.body = "This is my mobile-originated message!"

val customPayload = JSONObject()
customPayload.put("order_name", "pizza_capriciossa")
customPayload.put("rushed_delivery", true)
customPayload.put("coupon_number", 44869320)
message.customPayload = customPayload

MobileMessaging.getInstance(context).sendMessages(message)
```
<details><summary>expand to see Java code</summary>
<p>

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

</p>
</details>

### Receiving sent message status

You can receive message status using two methods:

1. supply ResultListener of [MobileMessaging](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java); 
2. register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) in order to receive status information about each sent message, as described in [MESSAGES_SENT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#messages_sent) event.

## Receiving messages - server implementation

After you've configured desired MO actions your server is able to [receive sent inbound messages](https://www.infobip.com/docs/mobile-app-messaging/receive-mobile-app-users-responses-over-api).

## Troubleshooting

An error "Push MO route is not available for your account. Please contact your account manager." (HTTP status code 403) may be received in response to attempt to send a message from mobile device. Contact your account manager to address the issue.
