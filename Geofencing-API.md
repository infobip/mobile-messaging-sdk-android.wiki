**Mobile Messaging Geofencing API** is designed and developed to easily enable developers make their application location aware in few steps. Geofencing API will notify the user each time specific geofence area is entered.

To mark a location of interest, you specify its latitude and longitude. To adjust the proximity for the location, you add a radius. The latitude, longitude, and radius define a geofence, creating a circular area, or fence, around the location of interest.


## Add permissions
Add [ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_FINE_LOCATION) permission to your application's Android Manifest in order to use geofencing:
```xml
<manifest>

    <!-- Existing manifest entries -->

    <!-- Mobile Messaging permissions -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

</manifest>
```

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
> ### Notice
> All required manifest components are merged to application manifest automatically by manifest merger. Please include [geo-related components](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Android-Manifest-components#geo) to manifest manually if manifest merger was disabled.

## Handle area entered event
When geofence area is entered, `Event.GEOFENCE_AREA_ENTERED` event is triggered. You can handle geofence area details using [Geo](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/geo/Geo.java) object and campaign details using [Message](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/Message.java) object:
```java
private final BroadcastReceiver geofenceAreaEnteredReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Geo geo = Geo.createFrom(intent.getExtras());
        Message message = Message.createFrom(intent.getExtras());
        // do something...
    }
};
```

Don't forget to register your `BroadcastReceiver` to `GEOFENCE_AREA_ENTERED` event:
```java
LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(this);
localBroadcastManager.registerReceiver(geofenceAreaEnteredReceiver,
        new IntentFilter(Event.GEOFENCE_AREA_ENTERED.getKey()));
```


## Choose the optimal radius for your geofence

> For best results, the minimium radius of the geofence should be set between 100 - 150 meters. When Wi-Fi is available location accuracy is usually between 20 - 50 meters. When indoor location is available, the accuracy range can be as small as 5 meters. Unless you know indoor location is available inside the geofence, assume that Wi-Fi location accuracy is about 50 meters.
> When Wi-Fi location is not available (for example, when you are driving in rural areas) the location accuracy degrades. The accuracy range can be as large as several hundred meters to several kilometers. In cases like this, you should create geofences using a larger radius.

Taken from: https://developer.android.com/training/location/geofencing.html#BestPractices