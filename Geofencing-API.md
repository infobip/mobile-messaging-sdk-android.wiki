**Mobile Messaging Geofencing API** is designed and developed to easily enable developers make their application location aware in few steps. Geofencing API will notify the user each time specific geofence area is entered.

To mark a location of interest, you specify its latitude and longitude. To adjust the proximity for the location, you add a radius. The latitude, longitude, and radius define a geofence, creating a circular area, or fence, around the location of interest.

## Add permissions and components to AndroidManifest.xml
```xml  
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
  <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>

  <application>
    <!-- Your existing entries -->

    <!-- Service that triggers an event when geofence area is entered -->
    <service android:name="org.infobip.mobile.messaging.geo.GeofenceTransitionsIntentService" />
            
    <!-- Receiver that handles BOOT_COMPLETED broadcast to revise delayed geofencing campaigns -->
    <receiver android:name="org.infobip.mobile.messaging.BootReceiver">
        <intent-filter>
            <action android:name="android.intent.action.BOOT_COMPLETED"/>
        </intent-filter>
    </receiver>
            
    <!-- Alarm receiver that starts delayed geofencing campaigns -->
    <receiver android:name="org.infobip.mobile.messaging.GeofencingAlarmReceiver"/>

  </application>
```
**NOTE:** RECEIVE_BOOT_COMPLETED permission is required in order to properly handle delayed monitoring of geofencing campaigns on a device.

## Add code
Mobile Messaging SDK has geofencing service disabled by default. In order to enable it, add following code when building an instance of MobileMessaging with MobileMessaging.Builder:
```java
new MobileMessaging.Builder(application)
            .withGeofencing()
            .build();
```
**NOTE:** Adding geofences to `LocationServices.GeofencingApi` (which is used under the hood of MobileMessaging library) requires `ACCESS_FINE_LOCATION` ([dangerous](https://developer.android.com/guide/topics/security/permissions.html#normal-dangerous)) permission. This is especially important for Android OS 6.0 and higher, because if user didn't allow your application to use hers/his location, it will be turned off by default and method will throw a [SecurityException](https://developer.android.com/reference/java/lang/SecurityException.html). Mobile Messaging and Builder methods that require ACCESS_FINE_LOCATION are annotated accordingly:
```java
   /**
     * It will enable tracking of geofence areas.
     * <pre>
     * {@code new MobileMessaging.Builder(application)
     *       .withGeofencing()
     *       .build();}
     * </pre>
     *
     * @return {@link Builder}
     */
    @RequiresPermission(Manifest.permission.ACCESS_FINE_LOCATION)
    public Builder withGeofencing() {
        ...
    }
```
```java
   /**
     * Starts tracking geofence areas.
     * @see Geofencing
     */
    @RequiresPermission(Manifest.permission.ACCESS_FINE_LOCATION)
    public void activateGeofencing() {
        ...
    }
```

##Handle area entered event
When geofence area is entered, `Event.GEOFENCE_AREA_ENTERED` event is triggered. You can handle geofence area details using [GeofenceAreas](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/GeofenceAreas.java) object and campaign details using [Message](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/Message.java) object:
```java
private final BroadcastReceiver geofenceAreaEntered = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        GeofenceAreas geofenceAreas = intent.getParcelableExtra(BroadcastParameter.EXTRA_GEOFENCE_AREAS);
        Message message = Message.createFrom(intent.getBundleExtra(BroadcastParameter.EXTRA_MESSAGE));
        // do something...
    }
};
```

Don't forget to register your `BroadcastReceiver` to `GEOFENCE_AREA_ENTERED` event:
```java
LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(this);
localBroadcastManager.registerReceiver(validationErrorReceiver,
        new IntentFilter(Event.GEOFENCE_AREA_ENTERED.getKey()));
```