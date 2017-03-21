In order to retrieve a message inside your activity, you will first have to provide your activity to the library (only if you want to use a non-default activity), and then you will have to handle the intent from the library.

### Configuring library
When user taps on a library-generated notification, library will open the default launcher activity of your application. If you want any other activity to be opened on notification tap, then you can provide a [callback activity via notification settings](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Notification-settings#callback-activity):
```java
new MobileMessaging.Builder(getApplication())
        .withDisplayNotification(new NotificationSettings.Builder(getApplication())
                .withCallbackActivity(MyActivity.class)
                .build())
        .build();
```

### Handling intent
In order to receive message inside your Activity, you should also override [onNewIntent](https://developer.android.com/reference/android/app/Activity.html#onNewIntent(android.content.Intent)) method:
```java
public class MyActivity extends Activity {

    ...
    @Override
    protected void onNewIntent(Intent intent) {
        Message message = Message.createFrom(intent.getBundleExtra(BroadcastParameter.EXTRA_MESSAGE));

    }
    ...
}
```