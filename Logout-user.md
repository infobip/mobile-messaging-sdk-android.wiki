[User Data](https://github.com/infobip/mobile-messaging-sdk-android/wiki/User-data) synced over MobileMessaging SDK is by default associated with a push registration stored on our server. The SDK gives you ability to log out your user with

```java
MobileMessaging.getInstance(context).logoutUser();
```

method, meaning that the push registration along with device specific data will remain, but user's data (such as MSISDN, first name, Custom Data, etc.) will be wiped out on both mobile device and server sides.

If you log out some user, there is no mechanism and no need to login him again since he's always subscribed for broadcast notifications from your app, but you might want to sync new user data to target messages for this user differently.

### Receiving user logged out status

You can receive logged out status using two methods:

1. supply ResultListener of [MobileMessaging](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-sdk/src/main/java/org/infobip/mobile/messaging/MobileMessaging.java) to logout method;
2. register [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) in order to receive information about user logged out status as described in [USER_LOGGED_OUT](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#user_logged_out) event.

## When should I log out my users?

Application users can (and probably should) be logged out if the app meets all the foolowing conditions: 
* you leverage [User Data](https://github.com/infobip/mobile-messaging-sdk-android/wiki/User-data) functionality
* your application has "logout"/"signing off" feature
* you don't want a newly logged in user to be targeted by other user's data (such as MSISDN, first name, Custom Data, etc.) and receive personalized messages
* you want logged out user to still receive broadcast notifications (if not, you need to [disable push registration](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-completely-stop-or-start-receiving-push-messages#disabling-the-push-registration))