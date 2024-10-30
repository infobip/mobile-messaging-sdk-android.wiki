By using Custom Payload you can send custom data together with broadcast push messages from [New Broadcast campaign page](https://portal.infobip.com/communications/broadcast/create) on Portal. The custom payload can be made of key-value pairs or plain JSON:

| Key-value pairs | Plain JSON |
| --------------- | --------------- |
| <img src="images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/> | <img src="images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/> |

It is also possible to send Custom Payload using [Single PUSH message](https://www.infobip.com/docs/api/channels/mobile-app-messagings) and [Multiple PUSH messages](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) APIs.

The following example code shows how you can retrieve the custom payload bundle from within your application by [subscribing to message received Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events):

```kotlin
// declare message receiver
private val messageReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        val message = Message.createFrom(intent.extras)
        // extract your custom data
        val customPayload = message.customPayload
        if (customPayload != null) {
            val url = customPayload.optString("url", "")
            val dish = customPayload.optString("dish", "")
            Log.d("CustomPayload", String.format("dish is: %s, url is: %s", url, dish))
        }
    }
}

override fun onResume() {
    super.onResume()
    // subscribe to MESSAGE_RECEIVED event
    val localBroadcastManager = LocalBroadcastManager.getInstance(this)
    localBroadcastManager.registerReceiver(messageReceiver, IntentFilter(Event.MESSAGE_RECEIVED.key))
}
```
<details><summary>expand to see Java code</summary>
<p>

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

</p>
</details>
