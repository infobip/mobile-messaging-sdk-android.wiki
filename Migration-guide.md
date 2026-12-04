* [Changes in documentation](#changes-in-documentation)
* [Migration from `16.7.x` to `16.8.x`](#migration-from-167x-to-168x)
* [Migration from `16.2.x` to `16.3.x`](#migration-from-162x-to-163x)
* [Migration from `16.1.x` to `16.2.x`](#migration-from-161x-to-162x)
* [Migration from `15.x.x` to `16.x.x`](#migration-from-15xx-to-16xx)
* [Migration from `14.16.x` to `15.x.x`](#migration-from-1416x-to-15xx)
* [Migration from `14.15.x` to `14.16.x`](#migration-from-1415x-to-1416x)
* [Migration from `14.14.x` to `14.15.x`](#migration-from-1414x-to-1415x)
* [Migration from `14.13.x` to `14.14.x`](#migration-from-1413x-to-1414x)
* [Migration from `14.12.x` to `14.13.x`](#migration-from-1412x-to-1413x)
* [Migration from `14.11.x` to `14.12.x`](#migration-from-1411x-to-1412x)
* [Migration from `14.10.x` to `14.11.x`](#migration-from-1410x-to-1411x)
* [Migration from `14.9.x` to `14.10.x`](#migration-from-149x-to-1410x)
* [Migration from `14.3.x` to `14.4.x`](#migration-from-143x-to-144x)
* [Migration from `13.22.x` to `14.x.x`](#migration-from-1322x-to-14xx)
* [Migration from `13.21.x` to `13.22.x`](#migration-from-1321x-to-1322x)
* [Migration from `13.18.x` to `13.19.x`](#migration-from-1318x-to-1319x)
* [Migration from `13.9.x` to `13.10.x`](#migration-from-139x-to-1310x)
* [Migration from `13.8.x` to `13.9.x`](#migration-from-138x-to-139x)
* [Migration from `12.x.x` to `13.x.x`](#migration-from-12xx-to-13xx)
* [Migration from `12.3.x` to `12.4.x`](#migration-from-123x-to-124x)
* [Migration from `11.x` to `12.x`](#migration-from-11x-to-12x)
* [Migration from `11.0.x` to `11.1.x`](#migration-from-110x-to-111x)
* [Migration from `10.x` to `11.x`](#migration-from-10x-to-11x)
* [Migration from `9.x` to `10.x`](#migration-from-9x-to-10x)
* [Migration from `8.x` to `9.x`](#migration-from-8x-to-9x)
* [Migration from `7.x` to `8.x`](#migration-from-7x-to-8x)
* [Migration from `6.x` to `7.x`](#migration-from-6x-to-7x)
* [Migration from `5.x` to `6.x`](#migration-from-5x-to-6x)
* [Migration to Maven Central Repository - 5.2.0 version](#migration-to-maven-central-repository---520-version)
* [Migration from `4.x` to `5.x`](#migration-from-4x-to-5x)
* [Migration from `3.x` to `4.x`](#migration-from-3x-to-4x)
* [Migration from `2.x` to `3.x`](#migration-from-2x-to-3x)
* [Migration from `1.x` to `2.x`](#migration-from-1x-to-2x)

## Changes in documentation

`Basic In-App notifications` renamed to [Mirror Push notifications](Mirror-push-notifications), `Full featured in-app notifications` renamed to [In-App messages](In-App-messages).

## Migration from '16.7.x' to '16.8.x'
Since this version, you can pause the display of [In-App messages](In-App-messages) and allow it again while the app is running, for example to show them only after the user has logged in. Use `.withFullFeaturedInAppDisplayEnabled(boolean)` on the builder for the initial value, and `MobileMessaging.getInstance(context).setFullFeaturedInAppDisplayEnabled(boolean)` / `isFullFeaturedInAppDisplayEnabled()` at runtime. While paused, only the most recent In-App message (by send time) is kept, in memory, and it is shown once the display is allowed again. No changes are needed if you don't use it: the display is allowed by default.

Other changes to In-App messages:
- An In-App message that arrives while the app is in the background is kept in memory only, so it is no longer shown after the app process was killed.
- A pop-up or fullscreen In-App message closed by tapping outside it no longer blocks In-App messages and Mirror push notifications that are waiting to be shown.

## Migration from '16.2.x' to '16.3.x'
Since this version, it is possible to disable FCM token handling in case your application is doing it by itself. Read more about it in [FCM token handling on depersonalization](FCM-token-handling-on-depersonalization)

## Migration from '16.1.x' to '16.2.x'
Since this version, it is possible to override default notification channel names through strings resources. To learn more, read about it on [Notification Channel Names](Notification-channel-names) 

## Migration from '15.x.x' to '16.x.x'

### Introduction of Android 17
Since this version, we provide support for Android 17:
* compileSdkVersion was changed from 36 to 37
* targetSdkVersion was changed from 36 to 37

- If your app uses Mobile Messaging notification flows, in-app chat, or Infobip RTC calls, validate the upgrade on Android 17 devices and review any permission or lifecycle assumptions in your app code.

## Migration from '14.16.x' to '15.x.x'

You can mark installation as primary at the same time as personalizing it by setting the setDeviceAsPrimary parameter to true. This is equivalent to calling saveInstallation with isPrimaryDevice = true after personalization, but does it in a single request.

## Migration from '14.15.x' to '14.16.x'

In-app chat lets you intercept URL clicks that occur inside the chat widget.

## Migration from '14.14.x' to '14.15.x'

The SDK previously had `android:allowBackup="false"` set in its manifest, which disabled Android's backup mechanism entirely. This has been removed so that backup and restore now works as expected — the SDK handles any data inconsistencies after a restore automatically through its new reconciliation logic.

What changed

- Removed explicit backup rule XML files (`backup_rules.xml`, `data_backup_rules.xml`) from the SDK.
- Replaced the old backup/restore detection (based on device-specific encryption keys) with a simpler registration-state check.
- If you define your own backup rules in your app's manifest, the SDK no longer ships its own — your rules take full effect.
- If your app defines its own backup rules (via `android:fullBackupContent` or `android:dataExtractionRules` in your manifest), be aware that the SDK no longer ships its own rules or sets `android:allowBackup="false"`. This means the
  SDK's data will now follow whatever backup rules your app defines. Make sure your rules account for the SDK's SharedPreferences file (`MobileMessagingSDK.xml`) and database (`mm_infobip_database.db`) — include them if you want user data to survive a backup/restore cycle, or exclude them if you prefer a clean slate after restore (the SDK will re-register automatically either way).
- if `mm_infobip_database.db` is included in backup, old messages will be there and fully readable after the update. If excluded, the user starts with an empty message store — onCreate() creates a fresh table.

## Migration from '14.13.x' to '14.14.x'

Improved handling user profiling requests to ignore identical invocations within 1 second window.

## Migration from '14.12.x' to '14.13.x'

Layout direction is now by default switched for Right-to-left languages. Read [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#changing-localization) how to disable.

## Migration from '14.11.x' to '14.12.x'

Provided mirroring UI for RTL languages

## Migration from '14.10.x' to '14.11.x'

See [migration-14.10.x-to-14.11.x](migration-14.10.x-to-14.11.x)

## Migration from '14.9.x' to '14.10.x'

### Changes for the in-app chat

Version [14.10.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/14.10.0) onwards introduces following changes:

#### Deprecated:

The following attributes are deprecated and will be removed in a future major version. They remain functional but are replaced by more consistently named alternatives:

| Deprecated Attribute                               | Replacement                                           | Migration                      |
|----------------------------------------------------|-------------------------------------------------------|--------------------------------|
| `ibChatNetworkConnectionErrorLabelBackgroundColor` | `ibChatNetworkConnectionErrorBackgroundColor`         | Simple rename in XML theme     |
| `InAppChatStyle.networkConnectionText`             | `InAppChatStyle.networkConnectionErrorText`           | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextRes`          | `InAppChatStyle.networkConnectionErrorTextRes`        | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextAppearance`   | `InAppChatStyle.networkConnectionErrorTextAppearance` | Simple property rename in code |
| `InAppChatStyle.networkConnectionTextColor`        | `InAppChatStyle.networkConnectionErrorTextColor`      | Simple property rename in code |

#### Migration Examples:

**XML Theme Migration:**

Before:
```xml
<style name="MyChat" parent="IB.Chat">
    <item name="ibChatNetworkConnectionErrorLabelBackgroundColor">@color/error_red</item>
</style>
```

After:
```xml
<style name="MyChat" parent="IB.Chat">
    <item name="ibChatNetworkConnectionErrorBackgroundColor">@color/error_red</item>
</style>
```

**Kotlin Programmatic Migration:**

Before:
```kotlin
val style = InAppChatStyle(
    networkConnectionText = "No internet connection.",
    networkConnectionTextColor = Color.WHITE,
    // ... other properties
)
InAppChat.getInstance(context).setTheme(
    InAppChatTheme(chatStyle = style, /* ... */)
)
```

After:
```kotlin
val style = InAppChatStyle(
    networkConnectionErrorText = "No internet connection.",
    networkConnectionErrorTextColor = Color.WHITE,
    networkConnectionErrorBackgroundColor = Color.parseColor("#CF182E"),
    networkConnectionErrorIcon = R.drawable.ic_network_error,
    networkConnectionErrorIconVisible = true,
    // ... other properties
)
InAppChat.getInstance(context).setTheme(
    InAppChatTheme(chatStyle = style, /* ... */)
)
```

<details>
<summary>Java</summary>

Before:
```java
InAppChatStyle style = new InAppChatStyle();
style.setNetworkConnectionText("No internet connection.");
style.setNetworkConnectionTextColor(Color.WHITE);
// ... other setters

InAppChat.getInstance(context).setTheme(
    new InAppChatTheme(/* ... */, style, /* ... */)
);
```

After:
```java
InAppChatStyle style = new InAppChatStyle();
style.setNetworkConnectionErrorText("No internet connection.");
style.setNetworkConnectionErrorTextColor(Color.WHITE);
style.setNetworkConnectionErrorBackgroundColor(Color.parseColor("#CF182E"));
style.setNetworkConnectionErrorIcon(R.drawable.ic_network_error);
style.setNetworkConnectionErrorIconVisible(true);
// ... other setters

InAppChat.getInstance(context).setTheme(
    new InAppChatTheme(/* ... */, style, /* ... */)
);
```
</details>

## Migration from '14.3.x' to '14.4.x'

### Changes for the in-app chat

Version [14.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/14.4.0) onwards introduces following changes:

#### Removed:

| Removed API                                                                                                                                                                                                              | Replacement                                                                                                                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| function `LivechatWidgetApi.sendMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                                | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetApi.sendMessage(message: String) = sendMessage(message = message, attachment = null)`                                                                                                            | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetApi.sendDraft(draft: String)`                                                                                                                                                                    | function `LivechatWidgetApi.send(payload: MessagePayload)`                                                                                                        |
| function `LivechatWidgetEventsListener.onMessageSent(result: LivechatWidgetResult<String?>)`                                                                                                                             | function `LivechatWidgetEventsListener.onSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                              |
| function `LivechatWidgetEventsListener.onDraftSent(result: LivechatWidgetResult<String?>)`                                                                                                                               | function `LivechatWidgetEventsListener.onSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                              |
| function `InAppChat.showInAppChatFragment(FragmentManager fragmentManager, int containerId)`                                                                                                                             | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)       |
| function `InAppChat.hideInAppChatFragment(FragmentManager fragmentManager)`                                                                                                                                              | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)       |
| function `InAppChat.hideInAppChatFragment(FragmentManager fragmentManager, Boolean disconnectChatWhenHidden)`                                                                                                            | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)       |
| function `InAppChat.showThreadsList() `                                                                                                                                                                                  | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)       |
| function `InAppChat.setLanguage(String language)`                                                                                                                                                                        | function `InAppChat.setLanguage(@NonNull LivechatWidgetLanguage language)`                                                                                        |
| function `InAppChat.setLanguage(String language, MobileMessaging.ResultListener<String> resultListener)`                                                                                                                 | function `InAppChat.setLanguage(@NonNull LivechatWidgetLanguage language, @Nullable MobileMessaging.ResultListener<LivechatWidgetLanguage> resultListener)`       |                                                                                                                                                                                                                                   |
| function `InAppChat.sendContextualData(@Nullable String data, @Nullable Boolean allMultiThreadStrategy)`                                                                                                                 | function `InAppChat.sendContextualData(@Nullable String data, @Nullable MultithreadStrategy flag)`                                                                |
| function `InAppChat.sendContextualData(@Nullable String data, @Nullable Boolean allMultiThreadStrategy, @Nullable MobileMessaging.ResultListener<Void> resultListener)`                                                  | function `InAppChat.sendContextualData(@Nullable String data, @Nullable MultithreadStrategy flag, @Nullable MobileMessaging.ResultListener<Void> resultListener)` |
| function `InAppChat.setActivitiesToStartOnMessageTap(Class<?>... activityClasses)`                                                                                                                                       | function `InAppChat.setNotificationInteractionHandler(@Nullable InAppChatNotificationInteractionHandler notificationTapHandler)`                                  |
| function `InAppChatFragment.sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                            | function `InAppChatFragment.send(payload: MessagePayload, threadId: String? = null)`                                                                              |
| function `InAppChatFragment.sendChatMessageDraft(draft: String)`                                                                                                                                                         | function `InAppChatFragment.send(payload: MessagePayload, threadId: String? = null)`                                                                              |
| function `InAppChatFragment.sendContextualData(data: String, allMultiThreadStrategy: Boolean)`                                                                                                                           | function `InAppChatFragment.sendContextualData(data: String, flag: MultithreadStrategy)`                                                                          |
| function `InAppChatFragment.setLanguage(locale: Locale)`                                                                                                                                                                 | function `InAppChatFragment.setLanguage(language: LivechatWidgetLanguage)`                                                                                        |
| function `InAppChatFragment.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`                                                                                            | function `InAppChatFragment.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`                                 |
| function `InAppChatView.stopConnection()`                                                                                                                                                                                | function `InAppChatView.pauseChatConnection()`                                                                                                                    |
| function `InAppChatView.restartConnection()`                                                                                                                                                                             | function `InAppChatView.resumeChatConnection()`                                                                                                                   |
| function `InAppChatView.sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)`                                                                                                                | function `InAppChatView.send(payload: MessagePayload, threadId: String? = null)`                                                                                  |
| function `InAppChatView.sendChatMessageDraft(draft: String)`                                                                                                                                                             | function `InAppChatView.send(payload: MessagePayload, threadId: String? = null)`                                                                                  |
| function `InAppChatView.sendContextualData(data: String, allMultiThreadStrategy: Boolean)`                                                                                                                               | function `InAppChatView.sendContextualData(data: String, flag: MultithreadStrategy)`                                                                              |
| function `InAppChatView.setLanguage(locale: Locale)`                                                                                                                                                                     | function `InAppChatView.setLanguage(language: LivechatWidgetLanguage)`                                                                                            |
| function `InAppChatView.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                                                                                                         | function `InAppChatView.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                                              |
| function `onChatLoaded(controlsEnabled: Boolean)`                                                                                                                                                                        | function `InAppChatEventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                                                      |
| function `InAppChatEventsListener.onChatDisconnected()`                                                                                                                                            <br/>                 | function `InAppChatEventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                                                     |
| function `InAppChatEventsListener.onChatReconnected()`                                                                                                                                             <br/>                 | function `InAppChatEventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                                                    |
| function `InAppChatEventsListener.onChatMessageSent(result: LivechatWidgetResult<String?>)`                                                                                                        <br/>                 | function `InAppChatEventsListener.onChatSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                               |
| function `InAppChatEventsListener.onChatDraftSent(result: LivechatWidgetResult<String?>)`                                                                                                          <br/>                 | function `InAppChatEventsListener.onChatSent(result: LivechatWidgetResult<LivechatWidgetMessage?>)`                                                               |
| function `InAppChatEventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                                                                                               <br/>                 | function `InAppChatEventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                                                |
| function `InAppChatEventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                                                                                              <br/>                 | function `InAppChatEventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                                                              |
| class `InAppChatMobileAttachment `                                                                                                                                                                                       | class `InAppChatMobileAttachment `                                                                                                                                |
| function `InAppChatAttachmentHelper.makeAttachment(final FragmentActivity context, final Intent data, final Uri capturedMediaStoreUri, final InAppChatAttachmentHelper.<br/>InAppChatAttachmentHelperListener listener)` | function `InAppChatAttachment.makeAttachment(context: Context, uri: Uri, maxBytesSize: Int)`                                                                      |
| class `InAppChatAttachmentHelperListener `                                                                                                                                                         <br/><br/>            | Not needed, use new function `InAppChatAttachment.makeAttachment(context: Context, uri: Uri, maxBytesSize: Int)`                                                  |
| class `InAppChatActionBarProvider`                                                                                                                                                                                       | See how to display [InAppChatFragment](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-an-in-app-chat-as-fragment)       |
| enum `InAppChatWidgetView`                                                                                                                                                                         <br/>                 | enum `LivechatWidgetView`                                                                                                                                         |
| field `WidgetInfo.maxUploadContentSize`                                                                                                                                                                                  | field `WidgetInfo.attachmentConfig.maxSize`                                                                                                                       |

## Migration from '13.22.x' to '14.x.x'

### Introduction of Android 16
Since this version, we provide support for Android 16:
* compileSdkVersion was changed from 35 to 36
* targetSdkVersion was changed from 35 to 36

## Migration from '13.21.x' to '13.22.x'

### Changes for the JWT error codes

From this version, the JWT error codes are remapped from `20013` and `20014` to `JWT_TOKEN_STRUCTURE_INVALID` and `JWT_TOKEN_EXPIRED`, accordingly.

**Current Inbox APIs:** the string `"20013"` is reused for `InternalSdkError.INBOX_INVALID_PARAMETERS` (invalid Inbox input). This does not change the JWT migration above: current JWT structure/expiration checks still return `"JWT_TOKEN_STRUCTURE_INVALID"` / `"JWT_TOKEN_EXPIRED"`. Do not interpret every `"20013"` as a JWT error when supporting multiple SDK versions; consider the SDK version and operation. See the [current local SDK error reference](Server-errors#local-sdk-errors-used-by-inbox) and [historical JWT codes](Server-errors#historical-jwt-codes).

## Migration from '13.18.x' to '13.19.x'

### Changes for the privacy settings

Since this version we provided possibility to remove and not to store sensitive installation information by calling `withoutStoringInstallationData()` on Mobile Messaging Builder. See more in [Privacy-settings](Privacy-settings).

## Migration from '13.9.x' to '13.10.x'

### MobileMessagingCloudService changed from Service to Worker

Starting from version [13.10.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.10.0), `MobileMessagingCloudService` was refactored from a `JobIntentService` (which extends `android.app.Service`) to an `androidx.work.Worker`.

**If your app's `AndroidManifest.xml` contains a manual `<service>` declaration for `MobileMessagingCloudService`, you must remove it.** Keeping the old declaration will cause a crash on startup:

```
Fatal Exception: java.lang.RuntimeException: Unable to instantiate service
org.infobip.mobile.messaging.cloud.MobileMessagingCloudService:
java.lang.InstantiationException: has no zero argument constructor
```

Remove the following from your `AndroidManifest.xml` if present:

```xml
<!-- REMOVE THIS — MobileMessagingCloudService is no longer an Android Service -->
<service
    android:name="org.infobip.mobile.messaging.cloud.MobileMessagingCloudService"
    android:permission="android.permission.BIND_JOB_SERVICE"
    android:exported="false" >
</service>
```

If you use manifest merger (the default for Android projects), no manual manifest entries for SDK components should be needed. If manifest merger is disabled, update your manifest entries to match the SDK's current [Android-Manifest-components](Android-Manifest-components).

## Migration from '13.8.x' to '13.9.x'

### Changes for the in-app chat

Version [13.9.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.9.0) onwards introduces following changes:

#### Deprecated:

- function `InAppChat.showInAppChatFragment(fragmentManager: FragmentManager, containerId: Int)`
- function `InAppChat.hideInAppChatFragment(fragmentManager: FragmentManager)`
- function `InAppChat.hideInAppChatFragment(fragmentManager: FragmentManager, disconnectChatWhenHidden: Bolean)`
- function `InAppChat.showThreadsList()`

#### Changed:

| Deprecated API                                                                                                                | New API                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| enum `InAppChatWidgetView`                                                                                                    | enum `LivechatWidgetView`                                                                                                                  |
| interface `InAppChat.JwtProvider`                                                                                             | interface `JwtProvider`                                                                                                                    |
| function `InAppChat.setJwtProvider(jwtProvider: InAppChat.JwtProvider)`                                                       | function `InAppChat.setWidgetJwtProvider(jwtProvider: JwtProvider)`                                                                        |
| function `InAppChat.getJwtProvider(): InAppChat.JwtProvider`                                                                  | function `InAppChat.getWidgetJwtProvider(): JwtProvider`                                                                                   |
| function `InAppChat.setLanguage(language: String)`                                                                            | function `InAppChat.setLanguage(language: LivechatWidgetLanguage)`                                                                         |
| function `InAppChat.setLanguage(language: String, resultListener: MobileMessaging.ResultListener<String>)`                    | function `InAppChat.setLanguage(language: LivechatWidgetLanguage, resultListener: MobileMessaging.ResultListener<LivechatWidgetLanguage>)` |
| function `InAppChatView.setLanguage(locale: Locale)`                                                                          | function `InAppChatView.setLanguage(language: LivechatWidgetLanguage)`                                                                     |
| function `InAppChatView.stopConnection()`                                                                                     | function `InAppChatView.pauseChatConnection()`                                                                                             |
| function `InAppChatView.restartConnection()`                                                                                  | function `InAppChatView.resumeChatConnection()`                                                                                            |
| function `InAppChatView.EventsListener.onChatLoaded(controlsEnabled: Boolean)`                                                | function `InAppChatView.EventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                          |
| function `InAppChatView.EventsListener.onChatDisconnected()`                                                                  | function `InAppChatView.EventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                         |
| function `InAppChatView.EventsListener.onChatReconnected()`                                                                   | function `InAppChatView.EventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                        |
| function `InAppChatView.EventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                     | function `InAppChatView.EventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                    |
| function `InAppChatView.EventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                    | function `InAppChatView.EventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                                  |
| function `InAppChatView.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`              | function `InAppChatView.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?)`                       |
| function `InAppChatFragment.setLanguage(locale: Locale)`                                                                      | function `InAppChatFragment.setLanguage(language: LivechatWidgetLanguage)`                                                                 |
| function `InAppChatFragment.EventsListener.onChatLoaded(controlsEnabled: Boolean)`                                            | function `InAppChatFragment.EventsListener.onChatLoadingFinished(result: LivechatWidgetResult<Unit>)`                                      |
| function `InAppChatFragment.EventsListener.onChatDisconnected()`                                                              | function `InAppChatFragment.EventsListener.onChatConnectionPaused(result: LivechatWidgetResult<Unit>)`                                     |
| function `InAppChatFragment.EventsListener.onChatReconnected()`                                                               | function `InAppChatFragment.EventsListener.onChatConnectionResumed(result: LivechatWidgetResult<Unit>)`                                    |
| function `InAppChatFragment.EventsListener.onChatWidgetThemeChanged(widgetThemeName: String)`                                 | function `InAppChatFragment.EventsListener.onChatWidgetThemeChanged(result: LivechatWidgetResult<String?>)`                                |
| function `InAppChatFragment.EventsListener.onChatViewChanged(widgetView: InAppChatWidgetView)`                                | function `InAppChatFragment.EventsListener.onChatViewChanged(widgetView: LivechatWidgetView)`                                              |
| function `InAppChatFragment.EventsListener.onAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean` | function `InAppChatFragment.EventsListener.onChatAttachmentPreviewOpened(url: String?, type: String?, caption: String?): Boolean`          |

## Migration from '12.x.x' to '13.x.x'

### Introduction of Android 15
Since this version, we provide support for Android 15:
* compileSdkVersion was changed from 34 to 35
* targetSdkVersion was changed from 34 to 35

### Deprecated Geofencing feature
> ### **Notice!**
> Geofencing feature is **DEPRECATED** and not supported from SDK version [13.0.3](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.0.3) onwards.

Since Geofencing feature is deprecated, you might have geo messages table remain on devices database (if you used this feature). To remove the table, you can implement the following code:
```SQL
    SQLiteDatabase db = this.getWritableDatabase();
    db.execSQL("DROP TABLE IF EXISTS geo_messages");
```

Scheduled jobs for Geofencing are removed from the system and no longer supported:
* GEO_TRANSITION_JOB_ID
* GEO_CONSISTENCY_JOB_ID

## Migration from '12.3.x' to '12.4.x'

### Changes for the in-app chat

Version [12.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/12.4.0) onwards introduces following changes:

- added public function `InAppChatView.EventsListener.onChatWidgetThemeChanged(widgetThemeName)` to detect when Livechat widget theme is changed
- added public variable `WidgetInfo.themeNames`
- added public variable `WidgetInfo.multiChannelConversationEnabled`
- renamed public variable `WidgetInfo.callsAvailable` to `WidgetInfo.callsEnabled`
- removed public variable `WidgetInfo.language`
- removed public variable `InAppChatStyle.isIbDefaultTheme`
- removed public variable `InAppChatToolbarStyle.isIbDefaultTheme`

## Migration from '11.x' to '12.x'

Since this version, minimum supported API Level is 21 (Android 5.0 - Lollipop)

To comply with security recommendations the following changes have been made to the backup policy:

Only shared preferences related to the SDK are being backed up to the cloud, along with the database. Device to device transfer is disabled to avoid registration's data processing issues. These rules can be overridden at the application level. For more information check this [Backup-rules page](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Backup-rules).

[`usesCleartextTraffic`](https://developer.android.com/privacy-and-security/security-config#CleartextTrafficPermitted) is now disabled by default: deeplinks, web views and images should utilize https protocol. In case http needs to be enabled, in your application's AndroidManifest file override the value as following:
```xml
<application
    android:usesCleartextTraffic="true"
    tools:replace="android:usesCleartextTraffic"
    tools:targetApi="m" />
```

## Migration from '11.0.x' to '11.1.x'

### Changes for the in-app chat

Version [11.1.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/11.1.0) onwards introduces following changes:

- added public function `InAppChatView.EventsListener.onChatReconnected()` to detect when chat is reconnected
- removed public variable `InAppChatView.isChatLoaded`.

## Migration from '10.x' to '11.x'

Added support for the Android 14. If your app uses gallery permissions (for example, includes in-app chat or RTC modules), then you must use `READ_MEDIA_VISUAL_USER_SELECTED` permission, otherwise it would run in [compatibility mode](https://developer.android.com/about/versions/14/changes/partial-photo-video-access#compatibility-mode).

## Migration from `9.x` to `10.x`

### Changes to the InfobipRtcUi

Because of the major release of the [Infobip WebRTC SDK 2.0](https://github.com/infobip/infobip-rtc-android), content and setup exclusive of the [Infobip WebRTC SDK 1.x](https://www.infobip.com/docs/voice-and-video/webrtc#set-up-web-and-in-app-calls) will be deprecated on 31/10/2023. The previous WebRTC application you used must be replaced with two new separate models: [CPaaS X Application](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) and WebRTC Push Configuration.

To enable calls, you need to set up [WebRTC Push `configurationId`](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Infobip-RTC-calls-and-UI#quick-start-guide) and pass it to
`InfobipRtcUi.Builder` instead of deprecated `applicationId`.
```java
//old
new InfobipRtcUi.Builder(context).applicationId("Your application id");
//new
new InfobipRtcUi.Builder(context).withConfigurationId("Your push configuration id");
```

Version [10.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/10.0.0) onwards introduces following changes:

- added public functions:
  - `InfobipRtcUi.Builder().withConfigurationId(configurationId)`
  - `InfobipRtcUi.Builder().withCalls(successListener, errorListener)`
  - `InfobipRtcUi.Builder().withCalls(identity, listenType, successListener, errorListener)`
- renamed public functions:
  - `InfobipRtcUi.Builder().customActivity()` -> `InfobipRtcUi.Builder().withCustomActivity()`
  - `InfobipRtcUi.Builder().autoDeclineOnMissingNotificationPermission()` -> `InfobipRtcUi.Builder().withAutoDeclineOnMissingNotificationPermission()`
  - `InfobipRtcUi.Builder().enableInAppCalls()` -> `InfobipRtcUi.Builder().withInAppChatCalls()`
  - `InfobipRtcUi.enableInAppCalls()` -> `InfobipRtcUi.enableInAppChatCalls()`
- deprecated public function:
  - `InfobipRtcUi.Builder().applicationId()` This function has no effect anymore.

## Migration from `8.x` to `9.x`

Added support for the [In-App messages](In-App-messages). This feature is disabled by default, check [Enabling In-App messages](In-app-messages#enabling-in-app-messages).
> **Notice:**  If you enabled the In-App messages feature, JavaScript will be enabled for the webView.

### Changes to the in-app notifications

- Original `InAppView` was renamed to `InAppNativeView`.
```java
//old
void buttonPressedFor(@NonNull InAppView inAppView, @NonNull Message message, NotificationCategory category, @NonNull NotificationAction action);

//new
void buttonPressedFor(@NonNull InAppNativeView inAppView, @NonNull Message message, NotificationCategory category, @NonNull NotificationAction action);
```

## Migration from `7.x` to `8.x`
Starting from [8.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/8.0.0) version, we introduced new possibilities in `InAppChat` integration and customization. Also few dependencies are needed, if you do not have them already, when you include library as @aar:
```
dependencies {
    ...
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:+'
    implementation 'androidx.databinding:viewbinding:+'
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:+'
}
```
### Changes for the in-app chat

- Original `InAppChatView` was renamed to `InAppChatScreen`
```java
//old
InAppChat.getInstance(context).inAppChatView().show()
//new
InAppChat.getInstance(context).inAppChatScreen().show()
```

- We introduced new [`InAppChatView` android View](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#display-in-app-chat-as-view) which you can embed into your Activity or Fragment

### Changes for the in-app chat customizations

We introduced [new approach to customize In-app chat](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#customize-in-app-chat), where we added many new attributes to be customized. Simultaneously we have deprecated old customization approach, while there is still fallback to the old customization attributes when the new ones are not present.

Deprecated approach:
```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- DEPRECATED | color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- DEPRECATED | color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- DEPRECATED | color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- DEPRECATED | color of toolbar title text -->
    </style>
</resources>
```

```xml
<resources>
    <style name="IB_AppTheme.ChatAttach">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- DEPRECATED | color of toolbar background -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- DEPRECATED | color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- DEPRECATED | color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- DEPRECATED | color of toolbar title text -->
    </style>
</resources>
```

is equals to new approach

```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="ibChatToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat toolbar style -->
        <item name="ibChatAttachmentToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat attachment preview toolbar style -->
    </style>

    <style name="Demo"/>

    <style name="InAppChat.Demo.Toolbar" parent="Demo">
        <item name="ibChatToolbarBackgroundColor">@color/colorPrimary</item> <!-- color of toolbar background and send chat button tint -->
        <item name="ibChatStatusBarBackgroundColor">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="ibChatNavigationIconTint">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="ibChatTitleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

## Migration from `6.x` to `7.x`

Starting from 7.0.0 version of the Mobile Messaging SDK Android 13 is supported, so user will be automatically asked for POST_NOTIFICATIONS permission, it is possible to trigger permission request later, for more details check [Android 13 notification permission handling](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Android-13-Notification-Permission-Handling).
Merged manifest should have this permission automatically added:
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

### Changes in Android SDK versions:
* compileSdkVersion was changed from 31 to 33
* targetSdkVersion was changed from 31 to 33

### Changes for the Geofencing feature
[Android 13 battery resource optimization](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Geofencing-API#android-13-battery-resource-optimization)

### Changes for the in-app chat feature (Sending attachments)
New granular permissions for reading the different media types were introduced starting from Android 13, so they should be added, [check the In-app chat docs](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#notice)

## Migration from `5.x` to `6.x`

Starting from 6.0.0 version we've migrated library to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.google.firebase:firebase-messaging` to `22.0.0` version which has some breaking changes, changed `com.google.android.gms:play-services-location` version to `18.0.0`.

### Changes in Android SDK versions:
 * minSdkVersion was changed from 14 to 16
 * compileSdkVersion was changed from 29 to 31
 * targetSdkVersion was changed from 29 to 31

### Changes in registering for push notifications in Firebase:

If previously Google Services Gradle Plugin was used, you don't need to change this part. For other ways check [Registration for push notifications in Firebase Documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Applying-Firebase-configuration-in-MobileMessaging-SDK)

### Security improvements

* We have removed deprecated ECB cryptor from our SDK, so if you have installations of the application with MobileMessaging SDK version < [5.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/5.0.0), follow [this article](https://github.com/infobip/mobile-messaging-sdk-android/wiki/ECB-Cryptor-migration) to migrate encrypted data using the new cryptor.

* Private shared preferences are now used by default (instead of public ones) for all MM SDK's fields, no changes in code required.


## Migration to Maven Central Repository - 5.2.0 version

Due to [jCenter deprecation](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/) we moved our library to [Maven Central Repository](https://mvnrepository.com/artifact/com.infobip).
For using MobileMessaging libraries you will need make change in your `build.gradle` files:

Before it was looking similar to this:
```
repositories {
    jcenter()
    ...
}
...
dependencies {
    def mm_sdk_version = '5.0.1'
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-chat-sdk:$mm_sdk_version@aar"
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-geo-sdk:$mm_sdk_version@aar"
    implementation "org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-resources:$mm_sdk_version@aar"
    implementation("org.infobip.mobile.messaging.api:infobip-mobile-messaging-android-sdk:$mm_sdk_version@aar") {
        transitive = true
    }
```
And now should be changed to this:
```
repositories {
    mavenCentral()
    ...
}
...
dependencies {
    def mm_sdk_version = '5.2.0'
    implementation "com.infobip:infobip-mobile-messaging-android-chat-sdk:$mm_sdk_version@aar"
    implementation "com.infobip:infobip-mobile-messaging-android-geo-sdk:$mm_sdk_version@aar"
    implementation "com.infobip:infobip-mobile-messaging-android-resources:$mm_sdk_version@aar"
    implementation("com.infobip:infobip-mobile-messaging-android-sdk:$mm_sdk_version@aar") {
        transitive = true
    }
```

> **Notice:** For the case if the updating of the Mobile Messaging SDK version doesn't suits you, we've released the most popular old versions of Mobile Messaging SDK to [Maven Central Repository](https://mvnrepository.com/artifact/com.infobip). If you are using some other version and doesn't want to update - contact our support.
Anyway, after February 1st 2022, versions from jCenter will not be available, so you need to use Maven Central Repository.


## Migration from `4.x` to `5.x`

Encryption algorithm changed to CBC, because ECB encryption mode should not be used per Google's recommendation. Nothing needs to be changed in code, just do not downgrade from this version, or registration will be recreated.


## Migration from `3.x` to `4.x`

If you used previously in-app chat module, method for activation of chat service should be called before opening chat screen. It will start chat service, without it chat configuration will not be updated properly. Detailed instructions in [wiki](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#intro)


## Migration from `2.x` to `3.x`

- Reimport classes `MobileMessagingError` and `Result` (package name changed):
  * old: `import org.infobip.mobile.messaging.mobile.MobileMessagingError;`, new: `import org.infobip.mobile.messaging.mobileapi.MobileMessagingError;`
  * old: `import org.infobip.mobile.messaging.mobile.Result;`, new: `import org.infobip.mobile.messaging.mobileapi.Result;`
- If you used previous chat module, it's completely rewritten and if used should be newly implemented by following guidelines provided [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat)


## Migration from `1.x` to `2.x`

New versions of the SDK introduced breaking changes in API. New APIs were implemented to provide support for new features as well as to imrove overall parity between the SDK, Infobip Portal and the platform. Below you should find a list of changes you will need to do in order to have same features available on the new version of the SDK.

## API changes
#### Events API
| Old name | New name |
| --- | --- |
| `REGISTRATION_CREATED` | [`REGISTRATION_CREATED`](Events#registration_created) *event parameters changed* |
| `USER_DATA_REPORTED` | [`USER_UPDATED`](Events#user_updated) |
| `USER_DATA_ACQUIRED` | Obsolete, use [`USER_UPDATED`](Events#user_updated) or [`MobileMessaging.fetchUser(...)`](Users-and-installations#user) |
| `USER_LOGGED_OUT` | [`DEPERSONALIZED`](Events#depersonalized) |

#### MobileMessaging API
| Old API | New API |
| --- | --- |
| `mobileMessaging.enablePushRegistration()` <br> `mobileMessaging.disablePushRegistration()` <br> `mobileMessaging.isPushRegistrationEnabled()` | configure new value via `installation.setPushRegistrationEnabled(...)` and save installation. Get the setting via `installation.isPushRegistrationEnabled()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.getPushRegistrationId()` | Get the setting via `installation.isPushRegistrationEnabled()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.isPrimaryDevice` <br> `mobileMessaging.setAsPrimaryDevice()` <br> `mobileMessaging.getPrimaryDeviceSetting()`| set new value via `installation.setPrimaryDevice(...)` and save installation. Get the value via `installation.isPrimaryDevice()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.logout(...)` | `mobileMessaging.depersonalize(...)`, for more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.syncUserData(...)` | Logic was decoupled into `mobileMessaging.saveUser(...)` and `mobileMessaging.personalize(...)` methods to avoid potential problems with person merging and to clarify the intent of explicitly attaching existing device to the person, for more details see [here](Users-and-installations#user) |
| `mobileMessaging.fetchUserData(...)` <br> `mobileMessaging.getUserData()` | `mobileMessaging.fetchUser(...)`, `mobileMessaging.getUser(...)` for more details see [Users and installations](Users-and-installations) |

#### User API
| Old API | New API |
| --- | --- |
| `UserData` class | `User` class |
| `userData.getMsisdn()` (returns `String`) | `user.getPhones()` (returns `Set<String>`) |
| `userData.getEmail()` (returns `String`) | `user.getEmails()` (returns `Set<String>`) |
| `userData.getBirthdate()` | `user.getBirthday()` |
| `userData.getPredefinedUserData()` | Obsolete, use `User` properties |
| `userData.setCustomUserData(...)` <br> `userData.getCustomUserData(...)` <br> `userData.setCustomUserDataElement(...)` <br> `userData.getCustomUserDataValue(...)` <br> `userData.removeCustomUserDataElement(...)` | This same functionality is now covered by custom attributes within `Installation`. Historically, the custom data was stored on the server within Destination model which is not the case now. We highly encourage you to use now custom attributes both at `User` and `Installation` level. For more details see [Users and installations](Users-and-installations) |
