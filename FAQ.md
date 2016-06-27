## How can I disable displaying notifications when application is in foreground?
MobileMessaging library provides ```java NotificationSettings``` configuration class which configures how notification will look like if the library is displaying it. You can disable displaying foreground notifications by calling ```java withoutForegroundNotification()``` method:

```java
new MobileMessaging.Builder(getApplication())
                .withMessageStore(SharedPreferencesMessageStore.class)
                .withDisplayNotification(new NotificationSettings.Builder(this)
                        .withoutForegroundNotification()
                        .build())
                .build();
```