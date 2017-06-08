Mobile messaging platform enables you to attach an image URL to notification since MM SDK version 1.6.4.

## Send rich notification

In order to receive images through Push within Notification Centre, you need to create a [New Campaign](https://portal.infobip.com/push/campaigns/new) on Customer portal or [send a message](https://dev.infobip.com/docs/send-push-notifications) through Push API with `contentUrl` parameter.

Creating campaign on Customer Portal:

<center><img src="images/RichNotifCUP.png?raw=true" alt="Rich notification - CUP"/></center>

## Receive it on device

Provided image will be displayed in the notification drawer where default rich notification’s design correlates with OS version. As of API 16 - Jelly Bean, image downloaded from provided URL will be displayed not only in normal view, but also in expanded, big view. 


<table class="image">
<tr>
<td><img src="images/RichNotifAndroid7_1.gif?raw=true" alt="Rich notification - Android 7.1"/></td>
<td><img src="images/RichNotifAndroid4_4.gif?raw=true" alt="Rich notification - Android 4.4"/></td>
</tr>
<caption align="bottom"><b>Preview of rich notifications on Android 7.1 and Android 4.4</b></caption>
</table>

The following example shows how you can retrieve the content url from within your application by [subscribing to message received Event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events):

```java
// declare message receiver
private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent.getExtras());
        final String myImage = message.getContentUrl();
	
	// your additional code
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