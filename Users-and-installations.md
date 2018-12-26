## Terms
Mobile Messaging SDK employs specific terms in order to address different type of information that you can synchronize towards Infobip Platform. You will see `User` and `Installation` terms in the SDK similarly to what you can see at [People section](https://portal.infobip.com/people/people) at Infobip Portal.

<center><img src="images/UserAndInstallation.png" alt="Seaching for user profile"></center>

* `User` represents a single person profile with has `Standard attributes`, `Custom attributes` and `Tags` which you can set via the SDK.
* `Installation` is a specific installation of your application. You can see it as a `Push` destination under "Destinations" tab of a user profile. A single user can have zero or more installations of different applications. You can change some specific settings of each installation of a user, add `Custom attributes` to it or do a remote `Logout` of a specific installation.

## User
You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and have other nice features. Library supports a set of predefined attributes as well as custom ones.

You can always get current user data from server via the SDK API. The request produce an HTTP call, so make sure to handle failures if any.
```java
MobileMessaging.getInstance(context).fetchUserData(new MobileMessaging.ResultListener<UserData>() {
    @Override
    public void onResult(UserData result) {
        
    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error
    }
});
```

### Phone number, email and external user ID
Each user can have multiple `Phone numbers`, `Emails` or one `External user ID`. These fields are unique identifiers of a user profile on Infobip platform. The platform provides a data grouping functions based on these parameters. For example if multiple installations of an app will try to save same `Phone number`, then both of them will be grouped under one user. `Phone number`, `Email` or `External user ID` are also widely used when targeting users with messages across different channels via Infobip platform.

Following restrictions apply:
* Phone number (string, https://en.wikipedia.org/wiki/E.164, i.e. `"79210000000"`)
* Email (string, format described in https://tools.ietf.org/html/rfc2822, i.e. `"user@mail.com"`)

```java
UserData userData = new UserData();
userData.setPhoneNumbers(Collections.singletonList("79210000000"));
userData.setEmails(Collections.singletonList("paolo.gavocanov@infobip.com"));
userData.setExternalUserId("ExternalId");

MobileMessaging.getInstance(context).saveUserData(userData, new MobileMessaging.ResultListener<UserData>() {
    @Override
    public void onResult(UserData result) {

    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error here
    }
});
```

#### External user ID
You can use an external user ID to uniquely target your user. External user ID is meant to be an ID of a user in an external (non-Infobip) service. It can be any string and can be shared across different instances of your app, so that a user with multiple devices can still be targeted as a single user of your app.

### Standard attributes
You can set different standard attributes of a user, such as `First name`, `Last name`, `Birthday` or others.

```java
UserData userData = new UserData();
userData.setFirstName("Paolo");
userData.setLastName("Gavocanov");
userData.setMiddleName("Bob");
userData.setGender(UserData.Gender.Male);
userData.setBirthday(new SimpleDateFormat("yyyy-MM-dd").parse("1968-02-10"));

MobileMessaging.getInstance(context).saveUserData(userData, new MobileMessaging.ResultListener<UserData>() {
    @Override
    public void onResult(UserData result) {
        
    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error here
    }
});
```

### Custom attributes
Apart from a list of standard attributes, each `User` can have a set of custom ones. This is commonly used to cover any use-cases about targeting and segmentation, which are not covered by the platform out of the box. Custom attributes are key and value pairs, where key is `string` and the value can be any of `string`, `number`, or `date`.

You can easily update custom attributes of a user with the same api:
```java
UserData userData = new UserData();
userData.setCustomUserDataElement("favouriteMeal", new CustomUserDataValue("pizza"));
userData.setCustomUserDataElement("bootSize", new CustomUserDataValue(9));
userData.setCustomUserDataElement("installationDate", new CustomUserDataValue(new Date()));
userData.removeCustomUserDataElement("height");

MobileMessaging.getInstance(context).saveUserData(userData, new MobileMessaging.ResultListener<UserData>() {
    @Override
    public void onResult(UserData result) {

    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error here
    }
});
```

And you can get current values of the custom attributes as well:
```java
String favoriteMeal = userData.getCustomUserDataValue("favoriteMeal").stringValue();
Integer bootSize = userData.getCustomUserDataValue("bootSize").numberValue().intValue();
Date installationDate = userData.getCustomUserDataValue("installationDate").dateValue();
``` 

With this data, you can segment users by using [Segments](https://portal.infobip.com/people/segments) and target them by their custom attribute values:
<center><img src="images/TargetSubscriptions.png" alt="Create a Segment"/></center>

### Tags
You can add or remove `Tags` from users based on their preferences or interests. Using `Tags` you can easily segment users which are interested in any specific topic and send messages only to such users.
```java
Set<String> tags = new HashSet<>();
tags.add("Promotions");
tags.add("Transactions");

UserData userData = new UserData();
userData.setTags(tags);

MobileMessaging.getInstance(context).saveUserData(userData, new MobileMessaging.ResultListener<UserData>() {
    @Override
    public void onResult(UserData result) {

    }

    @Override
    public void onError(MobileMessagingError e) {
        // handle error here
    }
});
```

Afterwards you will see these tags in a user profile and will be able to segment such users when sending targeted messages or campaigns.
<center><img src="images/BroadcastByTag.png" alt="Broadcast by tag"/></center>

### User data storage
By default, user data is stored on a device, so it can be available even when the device is offline. Also, we store unreported user data, so we can automatically retry sending it to our server.
In order to change default behaviour and disable storing user data on device use `withoutStoringUserData()`:
```java
new MobileMessaging.Builder(application)
         .withoutStoringUserData()
         .build();
```
**Note:** when storing user data is disabled, **automatic retries will not be applied**. It should be handled manually using [`MobileMessaging.getInstance(context).syncUserData(userData, listener)`](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java#L136) method, where you can check error in callback and retry accordingly.

## Installation 
`Installation` is a specific installation (or instance) of your application on a user's device. One user can have multiple installations, which can belong to one application or to multiple applications.

You can get current installation details from server:
```java
MobileMessaging.getInstance(context).getInstallationFromServer(new InstallationActionListener() {
    @Override
    public void onSuccess(Installation installation) {
        
    }

    @Override
    public void onError(Throwable error) {

    }
});
```

All installations of current user are also available under user profile:
```java
UserData userData = ...;
List<Installation> installations = userData.getInstallations();
```

### Settings
You can temporarily `disable` your installation if you don't want to receive push notifications anymore:
```java
 MobileMessaging.getInstance(context).disablePushRegistration();
```

You can set your current installation or any other installation of a user as a primary installation to receive push notifications.
```java
MobileMessaging.getInstance(context).setAsPrimaryDevice(installation.getPushRegId(), true, new InstallationActionListener() {
    @Override
    public void onSuccess(Installation installation) {
        
    }

    @Override
    public void onError(Throwable error) {

    }
});
```

### Custom attributes and subscriptions
An `Installation` can have custom attributes in the same way as `User`, so that you would be able to reach only a specific installation of a user, but not all of them.
```java
Installation installation = ...;
installation.setCustomAttributes(Collections.<String, Object>singletonMap("OneTimePasswords", true));
MobileMessaging.getInstance(context).saveInstallation(installation, new InstallationActionListener() {
    @Override
    public void onSuccess(Installation installation) {
        
    }

    @Override
    public void onError(Throwable error) {

    }
});
```
These custom attributes can be seen under push destination card on a portal:
<center><img src="images/InstallationCustomAttributes.png" alt="Custom attributes of an installation"/></center>

### Logout

You can `logout` any installation to detach it from user profile and to not receive push notification when any specific user is targeted:
```java
Installation installation = ...;
MobileMessaging.getInstance(context).logout(installation.getPushRegId(), new MobileMessaging.ResultListener<SuccessPending>() {
    @Override
    public void onResult(SuccessPending result) {
        
    }

    @Override
    public void onError(MobileMessagingError e) {
        super.onError(e);
    }
});
```

You can find more details about the `logout()` method at [Logout](Logout) page.
