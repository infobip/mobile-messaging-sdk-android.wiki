Interactive notifications are push notifications that provide an option for end user to interact with notification through button tap action. This interaction can be accomplished by using our [predefined categories](#predefined-categories) or [creating your own](#custom-categories). 

Feature is provided since MM SDK version 1.6.16.

Each category has its own ID and actions with their IDs. `mm_` prefix is reserved for all predefined IDs and cannot be used for custom actions. Actions may bring app to foreground or leave it in the background. 

Starting in Android N, actions are shown without icons in order to accommodate more text. An icon should still be provided because devices with earlier versions of the OS continue to rely on it, as will Android Wear and Android Auto devices.

## Configure project to use interactive notifications

1. [Subscribe to NOTIFICATION_ACTION_TAPPED event](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Events#notification_action_tapped) and you're all set up to test predefined categories. In the event you've subscribed to you can check which action has been chosen and act upon it:

```java
// declare action tapped message receiver
private final BroadcastReceiver actionTappedMessageReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent.getExtras());
        String actionId = intent.getStringExtra(BroadcastParameter.EXTRA_TAPPED_ACTION_ID);
        Bundle categoryBundle = intent.getBundleExtra(BroadcastParameter.EXTRA_TAPPED_CATEGORY);
        NotificationCategory notificationCategory = NotificationCategory.createFrom(categoryBundle);

        if ("mm_accept".equals(actionId)) {
            // TODO
        }
    }
}

@Override
protected void onResume() {
    super.onResume();
    // subscribe to NOTIFICATION_ACTION_TAPPED event
    LocalBroadcastManager localBroadcastManager = LocalBroadcastManager.getInstance(this);
    localBroadcastManager.registerReceiver(actionTappedMessageReceiver, new IntentFilter(Event.NOTIFICATION_ACTION_TAPPED.getKey()));
}
```

2. Use `withInteractiveNotificationCategories` method to [subscribe to custom categories](#custom-categories)

## Send interactive notification

Interactive notifications can be tested through our [Single PUSH message](https://dev.infobip.com/docs/send-push-notifications) and [Multiple PUSH messages](https://dev.infobip.com/docs/send-bulk-push-notifications) APIs by using `category` parameter. 

## Predefined categories

Mobile Messaging SDK provides one predefined interactive category for now, but this list will be extended.

Display of predefined categories in notification center can be tested without any additional implementation on SDK side through Push API. Action handling needs to be implemented as described [here](#configure-project-to-use-interactive-notifications).

> A1 = first action; A2 = second action

| Category ID | A1 - ID | A1 - title | A1 - foreground | A2 - ID | A2 - title | A2 - foreground |
| --- | --- | --- | --- | --- | --- | --- | 
| mm_accept_decline | mm_accept | Accept | true | mm_decline | Decline | false | 


> ### Note
> Mobile Messaging SDK provides localization for action button titles of predefined categories. Titles are localized for the following languages: Arabic, Czech, Danish, German, English, Spanish (Latin America), Spanish, Finnish, French, Hebrew, Croatian, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Dutch, Polish, Portuguese (Portugal), Portuguese, Romanian, Russian, Slovak, Swedish, Thai, Turkish, Vietnamese, Chinese (Simplified), Chinese (Traditional), Hindi.

## Custom categories

Setting up custom categories enables you to configure interactive notification categories along with their actions. 

Maximum of three (3) actions are shown in the default notification layout. Actions are displayed in the order they've been set (in current example, "cancel" action will be on the left, "share" action will be on the right).

```java
NotificationAction cancelAction = new NotificationAction.Builder()
        .withId("cancel")
        .withTitleResourceId(R.string.cancel)
        .withIcon(R.drawable.cancel)
        .build();
          
NotificationAction shareAction = new NotificationAction.Builder()
        .withId("share")
        .withTitleResourceId(R.string.share)
        .withIcon(R.drawable.share)
        .withBringingAppToForeground(true)
        .build();
          
NotificationCategory notificationCategory = new NotificationCategory("category_share", cancelAction, shareAction);
new MobileMessaging.Builder(application)
        .withInteractiveNotificationCategories(notificationCategory)
        .build();
```