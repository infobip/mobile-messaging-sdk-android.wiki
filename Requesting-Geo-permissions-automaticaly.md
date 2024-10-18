> ### **Notice!**
> Geofencing feature is **DEPRECATED** and not supported from SDK version [13.0.3](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.0.3) onwards.


## DEPRECATED
Starting from [6.1.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/6.1.0) version process of requesting permissions for Geofencing feature could be easier. Mobile Messaging SDK could request permissions automatically for you.

## How it works

Following permissions needs to be requested ([Requesting Location Permissions](https://developer.android.com/training/location/permissions)):
- For API > 29 (Android > 10), `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` needs to be requested and if granted then also `ACCESS_BACKGROUND_LOCATION`
- For API 29 (Android 10) `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` needs to be requested
- For API < 29 (Android < 10) only `ACCESS_FINE_LOCATION` is required.

<table class="image">
<tr>
<td>Example of requesting permissions on Android 12</td>
</tr>
<tr>
<td><img src="images/RequestingGeoPermissions.gif?raw=true" alt="RequestingGeoPermissions"/></td>
</tr>
</table>

## Implementation 
Full implementation can be checked in [Geofencing Example](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-demo/src/geofencing)

1. Provide activity or fragment which will be used for requesting permissions. 
> ### Note:
> Call `setContextForRequestingPermissions` method before your fragment or activity is created, for example inside `onCreate` call of the activity. Because this method will call [`registerForActivityResult`](https://developer.android.com/training/basics/intents/result) method which is safe to call before your fragment or activity is created.

```java
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        MobileGeo.getInstance(this).setContextForRequestingPermissions(this);
        ...
    }
```

2. Call `activateGeofencingWithAutomaticPermissionsRequest` when you want to start process of requesting the permissions. when all required permissions are granted, geofencing will be activated.

> ### Note:
> Do not call it until the fragment or activity's Lifecycle has reached CREATED, it's per [google recommendation for calling `ActivityResultLauncher`](https://developer.android.com/training/basics/intents/result))

Boolean parameter`shouldShowPermissionsNotGrantedDialogIfShownOnce` is indicating whether you want to repeat displaying "Permissions not granted" dialog constantly or show it just once:
- If you are asking for permissions by button tap, better to return true, so user will be informed why an action can't be done, if the user didn't grant the permissions.
- If you are asking for permissions on the application start, better to return false not to disturb the user constantly.


```java
   MobileGeo.getInstance(MainActivity.this).activateGeofencingWithAutomaticPermissionsRequest(false);
```

> ### Note: 
> Google is requiring displaying of [prominent disclosure dialog](https://support.google.com/googleplay/android-developer/answer/9799150), before asking for geo permissions, you'll need to implement it by yourself.


## Customization

1. **"Update location settings"** dialog's title and message can be customized by changing following strings in your resources:
```xml
   <string name="geofencing_update_location_settings_title">Custom title</string>
   <string name="geofencing_update_location_settings_message">Custom message</string>
```

2. **"Permissions not granted"** dialog's title and message can be customized by changing following strings in your resources:
```xml
   <string name="geofencing_permissions_not_granted_title">Custom title</string>
   <string name="geofencing_permissions_not_granted_message">Custom message</string>
```
> ### Note:
> This Dialog appears per google requirements before asking for "ACCESS_BACKGROUND_LOCATION" permission, for Android versions > 10
