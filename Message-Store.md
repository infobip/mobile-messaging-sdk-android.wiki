Developers have an option to supply an implementation of Message Store to the Mobile Messaging library during initialization. In this case the library will save all received Push messages to the supplied Message Store. Library can also be initialized without message store. In this case developer has to deal with messages himself.

### Message Store Example Implementation
Implement [MessageStore](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/storage/MessageStore.java) interface to have your messages stored there by Mobile Messaging library
(there is also an example implementation of Message Store based on shared preferences, see [SharedPreferencesMessageStore](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/storage/SharedPreferencesMessageStore.java)).

```java
public class MyMessageStore implements MessageStore {

    private static List<Message> messages = new ArrayList<>();

    @Override
    public List<Message> bind(Context context) {
        return messages;
    }

    @Override
    public List<Message> findAll(Context context) {
        return new ArrayList<>(messages);
    }

    @Override
    public long countAll(Context context) {
        return messages.size();
    }

    @Override
    public synchronized void save(Context context, Message message) {
        for (Message m : findAll(context)) {
            if (m.getMessageId().equals(message.getMessageId())) {
                messages.remove(m);
            }
        }
        messages.add(message);
    }

    @Override
    public synchronized void deleteAll(Context context) {
        messages.clear();
    }
}
```

### Initializing Library with Message Store
Supply your Message Store implementation to the library during initialization.
```java
MobileMessaging mobileMessaging = new MobileMessaging.Builder(context)
                .withMessageStore(MyMessageStore.class)
                .build();
```