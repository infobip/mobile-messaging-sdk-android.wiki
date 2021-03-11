Let's assume that you use FCM to process push from native backend and you don't want to migrate all the code to use Infobip - there's still some use case where you want to send notifications directly to Firebase. In that case you have your own service that extends `FirebaseMessagingService`. Infobip's SDK also extends the same service and if your service is registered in manifest, Infobip's service won't be used for message handling (won't be able to receive notifications). 

To solve this issue implement the following code in your Firebase messaging service:

```kotlin
override fun onMessageReceived(remoteMessage: RemoteMessage) {
    // checking if received message is sent by Infobip and let it be processed
    if (MobileMessagingFirebaseService.onMessageReceived(this, remoteMessage)) {
        return
    }
    // process non-Infobip notifications here
    // TODO your code
}

override fun onNewToken(token: String) {
    // forwarding necessary Firebase token to Infobip's SDK
    MobileMessagingFirebaseService.onNewToken(this, token)
    // process Firebase token here
    // TODO your code
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onMessageReceived(RemoteMessage remoteMessage) {
    // checking if received message is sent by Infobip and let it be processed
    if (MobileMessagingFirebaseService.onMessageReceived(this, remoteMessage)) {
        return;
    }
    // process non-Infobip notifications here
    // TODO your code
}

@Override
public void onNewToken(String token) {
    // forwarding necessary Firebase token to Infobip's SDK
    MobileMessagingFirebaseService.onNewToken(this, token);
    // process Firebase token here
    // TODO your code
}
```

</p>
</details>