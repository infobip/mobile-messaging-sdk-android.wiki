Events are intended to be used in BroadcastReceiver registered locally or at the application level.

You can register receivers at the application level by adding specific event to intent filter to AndroidManifest.xml:
```java
<receiver android:name=".MyMessageReceiver" android:exported="false">
    <intent-filter>
        <action android:name="org.infobip.mobile.messaging.MESSAGE_RECEIVED"/>
    </intent-filter>
</receiver>
```

Library informs you about following events using Event class:

| Event name | Description |
| --- | --- |
| `REGISTRATION_ACQUIRED` | It is triggered when GCM registration token is received. Contains the GCM registration token. 
```java
String gcmRegistrationToken = intent.getStringExtra({@link BroadcastParameter#EXTRA_GCM_TOKEN});
```
|
| `REGISTRATION_CREATED` | It is triggered when GCM registration token successfully stored on the registration server. Contains the GCM registration token and Infobip device application instance ID (which identifies every application instance). 
|
| `MESSAGE_RECEIVED` | It is triggered when message is received. Contains the received message information. 
|
