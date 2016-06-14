By using Custom Payload you can send custom content together with regular push messages from [New Campaign page](https://portal.ioinfobip.com/push/campaigns/new). The custom payload can be made of key-value pairs:

<center><img src="Images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/></center>

or plain JSON:

<center><img src="Images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/></center>


You will receive it in the bundle of the MESSAGE_RECEIVED event
```java
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = new Message(intent.getExtras());
        String body = message.getCustomData();
    }
}
```