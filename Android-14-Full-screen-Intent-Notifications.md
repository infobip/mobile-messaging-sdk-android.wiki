Starting from Android 14, Google checks if applications are allowed to use the [`USE_FULL_SCREEN_INTENT`](https://developer.android.com/reference/android/Manifest.permission#USE_FULL_SCREEN_INTENT) 
permission and possibly revokes the permission. More information can be found on [official Android documentation](https://developer.android.com/about/versions/14/behavior-changes-all#secure-fsi).

The InfobipRtcUi library uses Full-screen intent notifications for incoming calls. We recommend to check if your application has the permission. You can use the new API [`NotificationManager.canUseFullScreenIntent`](https://developer.android.com/reference/android/app/NotificationManager#canUseFullScreenIntent()) to check if your app has 
the permission; if not, your app can use the new intent [`ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT`](https://developer.android.com/reference/android/provider/Settings#ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT) to launch the settings page where users can grant the permission.

> ### Notice:
> Without [`USE_FULL_SCREEN_INTENT`](https://developer.android.com/reference/android/Manifest.permission#USE_FULL_SCREEN_INTENT) permission, normal intent is used for incoming call notification, what can lead to missing a call if the phone is locked.