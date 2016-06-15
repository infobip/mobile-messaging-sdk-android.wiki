Events are intended to be used in BroadcastReceiver registered locally or at the application level.

You can register receivers at the application level by adding specific event to intent filter to AndroidManifest.xml:
```java
<receiver android:name=".MyMessageReceiver" android:exported="false">
    <intent-filter>
        <action android:name="org.infobip.mobile.messaging.MESSAGE_RECEIVED"/>
        <!-- register here another event you want to receive updates from -->
    </intent-filter>
</receiver>
```

Library informs you about following events using [Event](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/Event.java) class:

| Event name | Description |
| --- | --- |
| `REGISTRATION_ACQUIRED` | It is triggered when GCM registration token is received. Contains the GCM registration token. 
|
| `REGISTRATION_CREATED` | It is triggered when GCM registration token successfully stored on the registration server. Contains the GCM registration token and Infobip device application instance ID (which identifies every application instance). 
|
| `MESSAGE_RECEIVED` | It is triggered when message is received. Contains the received message information. 
|
| `API_COMMUNICATION_ERROR` | It is triggered on every error returned by API. Contains the exception information.
|
| `API_PARAMETER_VALIDATION_ERROR` | It is triggered if error happens during validation of parameters. Contains information about which parameter was not verified and information about exception. 
|
| `DELIVERY_REPORTS_SENT` | It is triggered when message delivery is reported. Contains the list of all reported message IDs. 
|
| `SEEN_REPORTS_SENT` | It is triggered when message seen is reported. Contains the list of all reported message IDs. 
|
| `MSISDN_SYNCED` | It is triggered when MSISDN is successfully stored on the registration server. 


### Examples
REGISTRATION_ACQUIRED
```java
String gcmRegistrationToken = intent.getStringExtra(BroadcastParameter.EXTRA_GCM_TOKEN);
```

REGISTRATION_CREATED
```java
String registrationId = intent.getStringExtra(BroadcastParameter.EXTRA_GCM_TOKEN);
String deviceApplicationInstanceId = intent.getStringExtra(BroadcastParameter.EXTRA_INFOBIP_ID);
```

MESSAGE_RECEIVED
```java
Message message = new Message(intent.getExtras());
```

API_COMMUNICATION_ERROR
```java
Throwable exception = (Throwable) intent.getSerializableExtra(BroadcastParameter.EXTRA_EXCEPTION);
```

API_PARAMETER_VALIDATION_ERROR
```java
String parameterName = intent.getStringExtra(BroadcastParameter.EXTRA_PARAMETER_NAME);
long msisdn = intent.getLongExtra(BroadcastParameter.EXTRA_MSISDN, 0);
Throwable exception = (Throwable) intent.getSerializableExtra(BroadcastParameter.EXTRA_EXCEPTION);
```

DELIVERY_REPORTS_SENT
```java
String[] messageIDs = intent.getStringArrayExtra(BroadcastParameter.EXTRA_MESSAGE_IDS);
```

SEEN_REPORTS_SENT
```java
String[] messageIDs = intent.getStringArrayExtra(BroadcastParameter.EXTRA_MESSAGE_IDS);
```

MSISDN_SYNCED
```java
String msisdn = intent.getStringExtra(BroadcastParameter.EXTRA_MSISDN });
```