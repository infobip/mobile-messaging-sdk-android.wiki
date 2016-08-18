**Mobile Messaging Geofencing API** is designed and developed to easily enable developers make their application location aware in few steps. Geofencing API will notify the user each time specific geofence area is entered.

To mark a location of interest, you specify its latitude and longitude. To adjust the proximity for the location, you add a radius. The latitude, longitude, and radius define a geofence, creating a circular area, or fence, around the location of interest.

## Add permission and service to AndroidManifest.xml
```xml  
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

  <application>
    <!-- Your existing entries -->

    <service android:name="org.infobip.mobile.messaging.geo.GeofenceTransitionsIntentService" />

  </application>
```
## Add code to MainActivity#onCreate
```java
public class MainActivity extends AppCompatActivity {
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate();
 
        new MobileMessaging.Builder(this)
            .build();
    }

    // do something...

}
```
MobileMessaging SDK has geofencing service enabled by default. In order to opt-out the service, add the following code:
```java
new MobileMessaging.Builder(this)
            .withoutGeofencing()
            .build();
```
**NOTE:** it is important to initialize MobileMessaging library in `Activity` class, not in `Application` class if you want Geofencing to work. The reason is that MobileMessaging library is handling runtime permission for location services by itself. To make runtime permission work, it is mandatory to have `Activity` context to call the method which will later invoke permission dialog from the system.

##Runtime permission
Adding geofences to `LocationServices.GeofencingApi` (which is used under the hood of MobileMessaging library) requires `ACCESS_FINE_LOCATION` ([dangerous](https://developer.android.com/guide/topics/security/permissions.html#normal-dangerous)) permission. This is especially important for Android OS 6.0 and higher, because if user didn't allow your application to use hers/his location, it will be turned off by default and method will throw a [SecurityException](https://developer.android.com/reference/java/lang/SecurityException.html).
"Real life" example:
```java
@Override
public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
    MobileMessaging.getInstance(this).onRequestPermissionsResult(requestCode, permissions, grantResults);
}
 ```
##Handle area entered event
When geofence area is entered, `Event.GEOFENCE_AREA_ENTERED` event is triggered. You can handle geofence data by yourself, using [GeofenceAreas](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/GeofenceAreas.java) object:
```java
private final BroadcastReceiver geofenceAreaEntered = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        GeofenceAreas geofenceAreas = intent.getParcelableExtra(BroadcastParameter.EXTRA_GEOFENCE_AREAS);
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