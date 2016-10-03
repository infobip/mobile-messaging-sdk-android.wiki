## How to display messages when app is running in the foreground?
MobileMessaging library provides ```NotificationSettings``` configuration class which configures how notification will look like if the library is displaying it. To display messages when app is running in the foreground, you have to:

1. Disable displaying foreground notifications by calling ```withoutForegroundNotification()``` method:
    ```java
    new MobileMessaging.Builder(application)
            .withMessageStore(SharedPreferencesMessageStore.class)
            .withDisplayNotification(new NotificationSettings.Builder(this)
                    .withoutForegroundNotification()
                    .build())
            .build();
    ```

2. Create ```BroadcastReceiever``` to handle push message: 
    ```java
    private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            Message message = Message.createFrom(intent.getExtras());
            displayMyForegroundNotification(message);
        }
    };
    ```

Before that, you need to register ```BroadcastReceiver``` for ```MESSAGE_RECEIVED``` event:
```java
localBroadcastManager.registerReceiver(messageReceiver, new IntentFilter(Event.MESSAGE_RECEIVED.getKey()));
```
and unregister it afterwards (e.g. in ```onDestroy()``` method):
```java
localBroadcastManager.unregisterReceiver(messageReceiver);
```