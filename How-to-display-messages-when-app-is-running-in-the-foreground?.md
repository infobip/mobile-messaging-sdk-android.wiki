## Using built-in Mirror push notification feature
Mobile Messaging SDK has a built-in logic to display Mirror push notifications with a minimum development effort, more details here: [Mirror push notifications](Mirror-push-notifications)

## Using withBannerForegroundNotifications

From the SDK version 14.1.1 onwards, a feature to always display Push notifications as `Banner` was introduced.

```kotlin
   MobileMessaging.Builder(application)
        .withBannerForegroundNotifications()
        .build()
```

<details><summary>expand to see Java code</summary>
<p>

```java
   new MobileMessaging.Builder(application)
        .withBannerForegroundNotifications()
        .build();
```
</p>
</details>

Using this parameter together with sending `MODAL` mirror in-app notifications will result in showing both `MODAL` and `BANNER` notifications simultaneously.

## Writing custom handler
MobileMessaging library provides ```NotificationSettings``` configuration class which configures how notification will look like if the library is displaying it. To display messages when app is running in the foreground, you have to:

1. Disable displaying foreground notifications by calling ```withoutForegroundNotification()``` method:
   ```kotlin
    MobileMessaging.Builder(application)
            .withMessageStore(SharedPreferencesMessageStore::class.java)
            .withDisplayNotification(NotificationSettings.Builder(this)
                    .withoutForegroundNotification()
                    .build())
            .build()
   ``` 
   <details><summary>expand to see Java code</summary>
   <p>

   ```java
    new MobileMessaging.Builder(application)
            .withMessageStore(SharedPreferencesMessageStore.class)
            .withDisplayNotification(new NotificationSettings.Builder(this)
                    .withoutForegroundNotification()
                    .build())
            .build();
    ```

   </p>
   </details>

2. Create ```BroadcastReceiever``` to handle push message: 
    ```kotlin
    private val messageReceiver: BroadcastReceiver = object: BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            val message: Message = Message.createFrom(intent.extras)
            displayMyForegroundNotification(message)
        }
    }
    ```
    <details><summary>expand to see Java code</summary>
    <p>

    ```java
    private final BroadcastReceiver messageReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            Message message = Message.createFrom(intent.getExtras());
            displayMyForegroundNotification(message);
        }
    };
    ```
    
    </p>
    </details>

Before that, you need to register ```BroadcastReceiver``` for ```MESSAGE_RECEIVED``` event:
```kotlin
localBroadcastManager.registerReceiver(messageReceiver, IntentFilter(Event.MESSAGE_RECEIVED.key))
```
<details><summary>expand to see Java code</summary>
<p>

```java
localBroadcastManager.registerReceiver(messageReceiver, new IntentFilter(Event.MESSAGE_RECEIVED.getKey()));
```

</p>
</details>
and unregister it afterwards (e.g. in ```onDestroy()``` method):

```kotlin
localBroadcastManager.unregisterReceiver(messageReceiver)
```
<details><summary>expand to see Java code</summary>
<p>

```java
localBroadcastManager.unregisterReceiver(messageReceiver);
```

</p>
</details>
