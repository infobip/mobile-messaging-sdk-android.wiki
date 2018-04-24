By using Custom Payload you can send custom data together with broadcast push messages from [New Broadcast campaign page](https://portal.infobip.com/communications/broadcast/create) on Portal. The custom payload can be made of key-value pairs:

<center><img src="images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/></center>

or plain JSON:

<center><img src="images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/></center>

It is also possible to send Custom Payload using [Single PUSH message](https://dev.infobip.com/docs/send-push-notifications) and [Multiple PUSH messages](https://dev.infobip.com/docs/send-bulk-push-notifications) APIs.

The following example code shows how you can retrieve the custom payload bundle from within your application by [subscribing to message received Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events):

```java
// declare message receiver
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent.getExtras());

        // extract your custom data
        JSONObject customPayload = message.getCustomPayload();
        if (customPayload != null) {
            final String url = customPayload.optString("url", "");
            final String dish = customPayload.optString("dish", "");

            Log.d("CustomPayload", String.format("dish is: %s, url is: %s", url, dish));
        }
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