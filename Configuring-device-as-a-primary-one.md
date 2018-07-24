Single user profile on Infobip Portal can have one or more mobile devices with the application installed. You might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.

Feature is provided since MM SDK version [1.14.5](https://github.com/infobip/mobile-messaging-sdk-android/releases).

### Setting device as primary
Set primary to **true** or **false** for the current device:
```java
MobileMessaging.getInstance(context).setAsPrimaryDevice(true);
```

Or if you care about the result of operation, you can use a method with a callback:
```java
MobileMessaging.getInstance(context).setAsPrimaryDevice(isPrimary, new ResultListener<Void>() {
    @Override
    public void onResult(Void result) {
        // setting is updated on server
    }
});
```

### Getting current setting
Retrieving current value of the primary setting is also possible through API:
```java
boolean isPrimary = MobileMessaging.getInstance(context).isPrimaryDevice();
```

### Handling changes on server
SDK will trigger an event whenever the setting changes on a server: [PRIMARY_CHANGED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#primary_changed).

It is also possible to force re-sync with server if you want to reflect the most recent changes in UI. In this case you will have to first call following method:
```java
MobileMessaging.getInstance(context).syncPrimaryDeviceSettingWithServer();
```
And then wait for the corresponding [PRIMARY_CHANGED](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#primary_changed) event and update UI accordingly.

> Note that multiple calls to re-sync API will not necessarily result in multiple calls to the server. SDK will internally throttle multiple invocations if they were done in a short period of time. Number of calls to the server will also be potentially reduced.