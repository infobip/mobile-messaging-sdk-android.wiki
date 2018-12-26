Events are intended to be used in BroadcastReceiver registered locally or at the application level.

You can register receivers at the application level by adding specific event to intent filter to AndroidManifest.xml:
```xml
<receiver android:name=".MyMessageReceiver" android:exported="false">
    <intent-filter>
        <action android:name="org.infobip.mobile.messaging.MESSAGE_RECEIVED"/>
        <!-- register here another event you want to receive updates from -->
    </intent-filter>
</receiver>
```

or register receivers in you Activity by adding:

```java
public class MyActivity extends AppCompatActivity {

    private boolean isReceiverRegistered;
    private BroadcastReceiver messageReceiver = new BroadcastReceiver() {
        public void onReceive(Context context, Intent intent) {
            Message message = Message.createFrom(intent.getExtras());
            //... process your message here
        }
    };

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        registerReceiver();
    }

    protected void onResume() {
        super.onResume();
        registerReceiver();
    }

    protected void onPause() {
        LocalBroadcastManager.getInstance(this).unregisterReceiver(messageReceiver);
        isReceiverRegistered = false;
        super.onPause();
    }

    private void registerReceiver() {
        if (isReceiverRegistered) {
            return;
        }
        LocalBroadcastManager.getInstance(this).registerReceiver(messageReceiver,
        new IntentFilter(Event.MESSAGE_RECEIVED.getKey()));
        isReceiverRegistered = true;
    }
}
```

## Event list
Library informs you about following events using [Event](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/Event.java) ([core module](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-sdk)) class:

| Event name | Description |
| --- | --- |
| [`REGISTRATION_ACQUIRED`](#registration_acquired) | Triggered by core module when GCM registration token is received (invoked each time library checks for token changes). Contains the GCM registration token. | 
| [`INSTALLATION_CREATED`](#installation_created) | Triggered by core module when GCM registration token successfully stored on the registration server and the installation is created on a server. |
| [`INSTALLATION_UPDATED`](#installation_updated) | Triggered by core module when installation is updated on a server. |
| [`MESSAGE_RECEIVED`](#message_received) | Triggered by core module when message is received. Contains the received message information. |
| [`MESSAGES_SENT`](#messages_sent) | Triggered by core module when messages are sent to MO service. Contains information and about each sent message. |
| [`API_COMMUNICATION_ERROR`](#api_communication_error) | Triggered by core module on every error returned by API. Contains the exception information. |
| [`API_PARAMETER_VALIDATION_ERROR`](#api_parameter_validation_error) | Triggered by code module if error happens during validation of parameters. Contains information about which parameter was not verified and information about exception. |
| [`DELIVERY_REPORTS_SENT`](#delivery_reports_sent) | Triggered by core module when message delivery is reported. Contains the list of all reported message IDs. |
| [`SEEN_REPORTS_SENT`](#seen_reports_sent) | Triggered by core module when message seen is reported. Contains the list of all reported message IDs. |
| [`USER_DATA_REPORTED`](#user_data_reported) | Triggered by core module when user data is successfully reported. |
| [`USER_DATA_ACQUIRED`](#user_data_acquired) | Triggered by core module when user data is fetched from the server. |
| [`NOTIFICATION_TAPPED`](#notification_tapped) | Triggered by core module when notification is tapped. |
| [`USER_LOGGED_OUT`](#user_logged_out) | Triggered by core module when user is logged out. |
| [`GOOGLE_PLAY_SERVICES_ERROR`](#google_play_services_error) | Triggered when google play services are unavailable on the device. |
| [`PRIMARY_CHANGED`](#primary_changed) | Triggered when the primary setting is changed on server for the current device. |


Following interactive events are being reported using [InteractiveEvent](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-interactive-sdk/src/main/java/org/infobip/mobile/messaging/interactive/InteractiveEvent.java) ([interactive module](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-interactive-sdk)) class:

| InteractiveEvent name | Description |
| --- | --- |
| [`NOTIFICATION_ACTION_TAPPED`](#notification_action_tapped) | Triggered by core module when notification action is tapped. |


Following geo events are being reported using [GeoEvent](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-geo-sdk/src/main/java/org/infobip/mobile/messaging/geo/GeoEvent.java) ([geo module](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-geo-sdk)) class:

| GeoEvent name | Description |
| --- | --- |
| [`GEOFENCE_AREA_ENTERED`](#geofence_area_entered) | Triggered by geo module when monitored geo area is entered. |
| [`GEOFENCE_EVENTS_REPORTED`](#geofence_events_reported) | Triggered by geo module when geofence events are reported to the server. |


Following chat events are being reported using [ChatEvent](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/java/org/infobip/mobile/messaging/chat/ChatEvent.java) ([chat module](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-chat-sdk)) class:

| ChatEvent name | Parameters | Description |
| --- | --- | --- |
| `CHAT_MESSAGE_RECEIVED` | `ChatMessage.createFrom(intent)` | Triggered by chat module when the message is received by the SDK. |
| `CHAT_MESSAGE_SENT` | `ChatMessage.createFrom(intent)` | Triggered by chat module when the message is sent by the SDK. |
| `CHAT_MESSAGE_TAPPED` | `ChatMessage.createFrom(intent)` | Triggered by chat module when notification for particular message is tapped by user. |
| `CHAT_MESSAGE_VIEW_ACTION_TAPPED` | `ChatMessage.createFrom(intent)`, `intent.getStringExtra(EXTRA_ACTION_ID)` | Triggered by chat module when user presses a button on a particular message inside chat view. |
| `CHAT_USER_INFO_SYNCHRONIZED` | `n/a` | Triggered by chat module when user profile is synchronized with servers. |


## Examples

### REGISTRATION_ACQUIRED

Action name to subscribe to: `org.infobip.mobile.messaging.REGISTRATION_ACQUIRED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    String gcmRegistrationToken = intent.getStringExtra(BroadcastParameter.EXTRA_GCM_TOKEN);
}
```

### INSTALLATION_CREATED

Action name to subscribe to: `org.infobip.mobile.messaging.INSTALLATION_CREATED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    Installation installation = Installation.createFrom(intent.getExtras());
}
```

### INSTALLATION_UPDATED

Action name to subscribe to: `org.infobip.mobile.messaging.INSTALLATION_UPDATED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    Installation installation = Installation.createFrom(intent.getExtras());
}
```

### MESSAGE_RECEIVED

Action name to subscribe to: `org.infobip.mobile.messaging.MESSAGE_RECEIVED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    Message message = Message.createFrom(intent.getExtras());
    JSONObject customPayload = message.getCustomPayload();
}
```

### MESSAGES_SENT

Action name to subscribe to: `org.infobip.mobile.messaging.MESSAGES_SENT`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    List<Message> messages = Message.createFrom(intent.<Bundle>getParcelableArrayListExtra(BroadcastParameter.EXTRA_MESSAGES));
    for (Message message : messages) {
        // ... process message here
    }
}
```

### API_COMMUNICATION_ERROR

Action name to subscribe to: `org.infobip.mobile.messaging.API_COMMUNICATION_ERROR`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    MobileMessagingError mobileMessagingError = (MobileMessagingError) intent.getSerializableExtra(BroadcastParameter.EXTRA_EXCEPTION);
    String errorCode = mobileMessagingError.getCode();
    String errorMessage = mobileMessagingError.getMessage();
}
```

### API_PARAMETER_VALIDATION_ERROR

Action name to subscribe to: `org.infobip.mobile.messaging.API_PARAMETER_VALIDATION_ERROR`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    String parameterName = intent.getStringExtra(BroadcastParameter.EXTRA_PARAMETER_NAME);
    long msisdn = intent.getLongExtra(BroadcastParameter.EXTRA_MSISDN, 0);
    MobileMessagingError mobileMessagingError = (MobileMessagingError) intent.getSerializableExtra(BroadcastParameter.EXTRA_EXCEPTION);
}
```

### DELIVERY_REPORTS_SENT

Action name to subscribe to: `org.infobip.mobile.messaging.DELIVERY_REPORTS_SENT`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    String[] messageIDs = intent.getStringArrayExtra(BroadcastParameter.EXTRA_MESSAGE_IDS);
}
```

### SEEN_REPORTS_SENT

Action name to subscribe to: `org.infobip.mobile.messaging.SEEN_REPORTS_SENT`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    String[] messageIDs = intent.getStringArrayExtra(BroadcastParameter.EXTRA_MESSAGE_IDS);
}
```

### USER_DATA_REPORTED

Action name to subscribe to: `org.infobip.mobile.messaging.USER_DATA_REPORTED`. Receiving event data in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    UserData userData = UserData.createFrom(intent.getExtras());
}
```

### USER_DATA_ACQUIRED

Action name to subscribe to: `org.infobip.mobile.messaging.USER_DATA_ACQUIRED`. Receiving event data in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    UserData userData = UserData.createFrom(intent.getExtras());
}
```

### GOOGLE_PLAY_SERVICES_ERROR

Action name to subscribe to: `org.infobip.mobile.messaging.GOOGLE_PLAY_SERVICES_ERROR`. Receiving event data in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    int playServicesErrorCode = intent.getIntExtra(BroadcastParameter.EXTRA_PLAY_SERVICES_ERROR_CODE);
}
```
You will be able to use this error code to build and error dialog for the error. For more details refer to: https://developers.google.com/android/reference/com/google/android/gms/common/GoogleApiAvailability.html#isUserResolvableError(int)

### PRIMARY_CHANGED

Action name to subscribe to: `org.infobip.mobile.messaging.PRIMARY_CHANGED`. Receiving event data in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    boolean isPrimary = intent.getBooleanExtra(BroadcastParameter.EXTRA_IS_PRIMARY);
}
```

### NOTIFICATION_TAPPED

Action name to subscribe to: `org.infobip.mobile.messaging.NOTIFICATION_TAPPED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    Message message = Message.createFrom(intent.getExtras());
}
```

### USER_LOGGED_OUT

Action name to subscribe to: `org.infobip.mobile.messaging.USER_LOGGED_OUT`. Event bundle isn't forwarded to BroadcastReceiver, but you can implement it:

```java
@Override
public void onReceive(Context context, Intent intent) {
    // no extras provided within this event
    // implement your own actions here
}
```

### NOTIFICATION_ACTION_TAPPED

Action name to subscribe to: `org.infobip.mobile.messaging.interactive.NOTIFICATION_ACTION_TAPPED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    Message message = Message.createFrom(intent.getExtras());
    NotificationAction notificationAction = NotificationAction.createFrom(intent.getExtras());
    NotificationCategory notificationCategory = NotificationCategory.createFrom(intent.getExtras());
}
```

### GEOFENCE_AREA_ENTERED

Action name to subscribe to: `org.infobip.mobile.messaging.geo.GEOFENCE_AREA_ENTERED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    GeoMessage geoMessage = GeoMessage.createFrom(intent.getExtras());
    Geo geo = geoMessage.getGeo();
}
```

### GEOFENCE_EVENTS_REPORTED

Action name to subscribe to: `org.infobip.mobile.messaging.geo.GEOFENCE_EVENTS_REPORTED`. Receiving event bundle in BroadcastReceiver:

```java
@Override
public void onReceive(Context context, Intent intent) {
    List<GeoReport> geoReports = GeoReport.createFrom(intent.getExtras());
}
```