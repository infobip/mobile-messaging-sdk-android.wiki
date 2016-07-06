By using Custom Payload you can send custom data together with regular push messages from [New Campaign page](https://portal.infobip.com/push/campaigns/new) on Customer portal. The custom payload can be made of key-value pairs:

<center><img src="images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/></center>

or plain JSON:

<center><img src="images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/></center>

It is also possible to send Custom Payload using [Single PUSH message](https://dev.infobip.com/v1/docs/send-single-push) and [Multiple PUSH messages](https://dev.infobip.com/v1/docs/send-multiple-push) APIs.

The following example code shows how you can retrieve the custom payload bundle from within your application by [subscribing to message received Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events):

```java
// declare message receiver
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = new Message(intent.getExtras());

        // extract your custom data
        JSONObject customPayloadJson = message.getCustomPayload();

        final String uri = customPayloadJson.optString("uri", "");
        final String dish = customPayloadJson.optString("dish", "");

        Log.d("CustomPayload", String.format("dish is: %s, uri is: %s", uri, dish));
    }
}

@Override
protected void onResume() {
    super.onResume();
    // subscribe to MESSAGE_RECEIVED event
    LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(this);
    localBroadcastManager.registerReceiver(messageReceiver, new IntentFilter(Event.MESSAGE_RECEIVED.getKey()));
}
```