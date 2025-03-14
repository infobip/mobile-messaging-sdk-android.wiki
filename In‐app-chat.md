**Find out more about the Live chat product in the [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Requirements](#requirements)
- [Permissions](#permissions)
- [Quick-start guide](#quick-start-guide)
- [Example application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application-guide)
- [Display an In-app chat screen](#display-an-in-app-chat-screen)
- [Customer's Chat History](#customers-chat-history)
- [Advanced](#advanced)
   - [Display an in-app chat as fragment](#display-an-in-app-chat-as-fragment)
   - [Display an in-app chat as view](#display-an-in-app-chat-as-view)
- [Customize an In-app chat](#customize-an-in-app-chat)
   - [Android theme](#android-theme)
   - [Livechat widget theme](#livechat-widget-theme)
- [Customize notifications](#customize-notifications)
- [Handle notification taps](#handle-notification-taps)
- [In-app chat events](#in-app-chat-events)
    - [Chat runtime events](#chat-runtime-events)
    - [Broadcast events](#broadcast-events)
- [Attachments](#attachments)
    - [Sending](#sending)
    - [Supported types](#supported-types)
    - [Preview](#preview)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)
- [Changing localization](#changing-localization)
- [Sending Contextual Data / Metadata](#sending-contextual-data--metadata)
- [Multiple chat threads](#multiple-chat-threads)
- [Authenticated chat](#authenticated-chat)
- [Troubleshooting](#troubleshooting)

# Intro

In-app chat is a mobile component for connecting and interacting with the [Infobip's LiveChat](https://www.infobip.com/docs/live-chat) product. In-app chat is built on top of the [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-android) and that's why Mobile Messaging should be included in your application and properly configured.

# Requirements

- Android Studio
- Supported API Levels: 21 (Android 5.0 - Lollipop) - 34 (Android 14.0 - Upside Down Cake)
- <a href="https://developer.android.com/jetpack/androidx/migrate" target="_blank">AndroidX</a>
- In-app chat SDK source and target compatibility set to Java 8
- <a href="https://www.infobip.com/signup" target="_blank">Infobip account</a>

# Permissions

The In-app chat SDK declares the following as [`dangerous`](https://developer.android.com/guide/topics/permissions/overview#runtime) permissions:
- [`WRITE_EXTERNAL_STORAGE`](https://developer.android.com/reference/android/Manifest.permission#WRITE_EXTERNAL_STORAGE)
- [`CAMERA`](https://developer.android.com/reference/android/Manifest.permission#CAMERA)
- [`READ_MEDIA_IMAGES`](https://developer.android.com/reference/android/Manifest.permission#READ_MEDIA_IMAGES) - required up to version [13.8.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.8.0)
- [`READ_MEDIA_VIDEO`](https://developer.android.com/reference/android/Manifest.permission#READ_MEDIA_VIDEO) - required up to version [13.8.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.8.0)
- [`READ_MEDIA_AUDIO`](https://developer.android.com/reference/android/Manifest.permission#READ_MEDIA_AUDIO) - required up to version [13.8.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/13.8.0)

Runtime check and request for all dangerous permissions is handled by library UI components. There is also one more `normal` permission [`ACCESS_NETWORK_STATE`](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE) declared in library.

# Quick-start guide

In-app chat requires from you a careful setup, both in your mobile app and in your [Infobip account](https://portal.infobip.com/login). The following steps must be prepared in order to ensure the chat communication:

1. Include and set up the [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-android) in your application. If you haven't already, follow its [Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android#quick-start-guide) carefully. Only by being able to receive a [`pushRegistrationId`](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-do-I-get-Infobip's-unique-(push-registration)-ID%3F) in your device, you'll be able to successfully connect to the In-app chat, which we explain in the next steps.


2. Create a [LiveChat Widget](https://www.infobip.com/docs/live-chat/getting-started#web-widget) and [connect](https://www.infobip.com/docs/live-chat/getting-started#installation-mobile-in-app-chat) it with the [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) you've created in step 1 to the widget configuration.


3. Add dependencies to your app's `build.gradle` file:

```groovy
dependencies {
    ...
    implementation "com.infobip:infobip-mobile-messaging-android-chat-sdk:12.+@aar"
    implementation 'androidx.exifinterface:exifinterface:1.1.0'  // can be any 1.+ version, 1.1.0 is an example
   
    //since version 8.0.0 you need to add following depencies (if you do not have them already)
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:+'
    implementation 'androidx.databinding:viewbinding:+'
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:+'
}
```

Version [4.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.0.0) onwards requires you to call the method that activates an in-app chat service **after** initializing the MobileMessaging SDK.

```kotlin
    InAppChat.getInstance(context).activate()
```
<details><summary>expand to see Java code</summary>
<p>

```java
   InAppChat.getInstance(context).activate();
```

</p>
</details>

Now, you can start sending messages.

# Display an In-app chat screen

The In-app chat SDK provides a built-in chat view which you can quickly embed into your own application. You can initialize a chat view with just one line of code:

```kotlin
InAppChat.getInstance(context).inAppChatScreen().show()
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).inAppChatScreen().show();
```

</p>
</details>

It will immediately open a chat activity on top of a current activity. It is quick and simple to integrate full screen end-to-end chat solution.

In-app chat SDK provides also another more flexible and customizable ways to show chat. To prepare tailor-made chat read [Advanced](#advanced) section. Together with chat [customization options](#customize-an-in-app-chat) you can integrate In-app chat to perfectly fit all your design needs.

# Customer's Chat History

Once your app is installed, it is assigned a set of IDs for receiving push notifications and connecting to LiveChat. Additionally, a mostly empty "person" entity is automatically created on the Infobip side as part of the installation. For more details, see another page explaining [users and installations terminology](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations).

While having an anonymous customer/person fits some use cases, most likely you'll have an authenticated customer you can/want to identify (for example, by their email, phone number, or some other unique ID). To do so, use the [Personalize feature](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) of the Mobile messaging SDK. You can link your customer to your app installation and also you'll be able to recover a chat history with that customer.

Once your app has received the push registration, [personalize your customer](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers). Next time the chat shows up, previously sent messages will be present, recovering the open conversation.

There is also an option to [depersonalize](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations#depersonalization) a customer. This reverts the customer to its original, anonymous state emptying the chat history. This is a common/suggested practice for log-out flows.

# Advanced

In-app chat screen consists of a 3 UI components: **navigation toolbar**, **messages list** and **message input**. In-app chat SDK provides 3 approaches to display a chat. Every approach allows you different level of difficulty to integrate and control over the chat. It is up to you to choose the approach matching your needs:

1. `InAppChatScreen` - It is easiest and fastest way how to integrate and show chat. It shows activity - full screen chat with all 3 UI components. You don't need to handle anything. All UI components works together smoothly. To show the activity see [Display an In-app chat screen](#display-an-in-app-chat-screen) section.
2. `InAppChatFragment` - If you want to show chat in own activity, you can embed the chat fragment. The fragment shows chat with all 3 UI components by default. There is an option to hide default navigation toolbar or message input and implement own one. To integrate the fragment see [Display an in-app chat as fragment](#display-an-in-app-chat-as-fragment) section.
3. `InAppChatView` - It is just messages list UI component, without navigation toolbar and message input. It is Android view, you can place it in a screen as you wish. You have full control over the chat. To integrate the view see [Display an in-app chat as view](#display-an-in-app-chat-as-view) section.

## Display an in-app chat as fragment

There are 2 options how to show `InAppChatFragment`:

1. Assisted approach - Fragment instance is created and managed by In-app chat SDK. You can only show and hide fragment. It is similar solution as `InAppChatScreen`, only difference is you can embed fragment into your custom activity. Fragment shows navigation toolbar with logic for internal navigation in [chat with multiple thread](#multiple-chat-threads). Fragment shows also message input with logic required to send messages and attachments, including permissions requests. You have no option hide UI components. To show fragment see [assisted approach](#assisted-approach) section. 
2. Full ownership - You create and show instance of `InAppChatFragment`. Fragment offers many public properties and functions what provides you significant flexibility. You can control visibility of chat UI components. To show fragment see [Full ownership](#full-ownership) section.

### Assisted approach

It is supported from version [4.3.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/4.3.0) onwards.

To set up your Activity for using `InAppChatFragment` follow the steps below. Full code can be checked in the [ChatExample](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/chat/java/org/infobip/mobile/messaging/demo/MainActivity.java)).

1. Create a layout in your `activity.xml` to use it as a container for the fragment.
   For `MainActivity` from the ChatExample we used `FrameLayout` - [activity_main.xml](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/chat/res/layout/activity_main.xml)
```xml
<android.support.design.widget.CoordinatorLayout>
...
    <FrameLayout
        android:id="@+id/fragmentContainer"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</android.support.design.widget.CoordinatorLayout>
```
2. Use the following method to show an in-app chat as Fragment.
   `containerId` - ID of the fragment container which was added in the previous step;
   `fragmentManager` - `FragmentManager` an instance to make interaction with Fragment. You can get it from activity, calling `getSupportFragmentManager()`;

```java
InAppChat.getInstance(context).showInAppChatFragment(fragmentManager, containerId);
```

3. Implement the `InAppChatFragment.InAppChatActionBarProvider` interface in your Activity.

```kotlin
class MainActivity: AppCompatActivity(), InAppChatFragment.InAppChatActionBarProvider {

    /* InAppChatActionBarProvider */

    /**
     * Provide the original ActionBar to give the in-app chat ability to hide it and use its own ActionBar.
     * It will be hidden when an in-app Chat fragment is shown and returned back when an in-app Chat fragment hidden.
     */
    override val originalSupportActionBar: ActionBar?
        get() = supportActionBar

    /**
     * Implement a back button behaviour.
     * Call the following method with a corresponding parameter:
     * {@link InAppChat#hideInAppChatFragment(FragmentManager)}
     */
    override fun onInAppChatBackPressed() {
        InAppChat.getInstance(this).hideInAppChatFragment(supportFragmentManager)
        //you can pass "true" as second argument to disconnect chat when fragment is hidden to receive push notifications
        //InAppChat.getInstance(this).hideInAppChatFragment(supportFragmentManager, true)
    }
...
}
```

<details><summary>expand to see Java code</summary>
<p>

```java
public class MainActivity extends AppCompatActivity implements InAppChatFragment.InAppChatActionBarProvider {

    /* InAppChatActionBarProvider */

    /**
     * Provide the original ActionBar to give the in-app chat ability to hide it and use its own ActionBar.
     * It will be hidden when an in-app Chat fragment is shown and returned back when an in-app Chat fragment hidden.
     */
    @Nullable
    @Override
    public ActionBar getOriginalSupportActionBar() {
        return getSupportActionBar();
    }

    /**
     * Implement a back button behaviour.
     * Call the following method with a corresponding parameter:
     * {@link InAppChat#hideInAppChatFragment(FragmentManager)}
     */
    @Override
    public void onInAppChatBackPressed() {
        InAppChat.getInstance(MainActivity.this).hideInAppChatFragment(getSupportFragmentManager());
        //you can pass "true" as second argument to disconnect chat when fragment is hidden to receive push notifications
        //InAppChat.getInstance(this).hideInAppChatFragment(supportFragmentManager, true);
    }
...
}
```

</p>
</details>

### Full ownership

Full code of example integration of `InAppChatFragment` can be checked in the [ChatExample application](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/chatCommon/java/org/infobip/mobile/messaging/demo/InAppChatFragmentDemoFragment.java).

Version [12.8.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/12.8.0) onwards introduces many new public properties and functions in `InAppChatFragment` class.
You can control visibility of navigation toolbar and message input. You can decide to hide it if you want to implement custom replacement. Although you have a full control over the chat screen 
content, there are steps we recommend you to follow:

1. Create instance `InAppChatFragment` instance and set UI components visibility.
2. Set `InAppChatFragment.EventsListener` chat events listener. Interface provides various useful callbacks. It is required when you implement custom navigation toolbar, and you want to support [multiple chat threads](#multiple-chat-threads) feature.
3. Handle InAppChat's errors on your own by implementing the `InAppChatFragment.ErrorsHandler` interface. The `InAppChatFragment.defaultErrorHandler` property exposes its default error handler.

```kotlin
class MainActivity: AppCompatActivity() {

    lateinit var fragment: InAppChatFragment

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        //1. Create instance and set UI components visibility
        fragment = InAppChatFragment()
        fragment.withInput = false
        fragment.withToolbar = true
        
        //2. Set events listener
        fragment.eventsListener = object : InAppChatFragment.EventsListener {

            /**
             * Called once chat has been loaded and connection established.
             *
             * @param controlsEnabled true if chat is loaded and connected without errors, false otherwise
             */
            override fun onChatLoaded(controlsEnabled: Boolean) {}

            /**
             * Chat connection has been stopped.
             */
            override fun onChatDisconnected() {}

            /**
             * Chat connection has been re-established.
             */
            override fun onChatReconnected() {}

            /**
             * Chat controls visibility has changed.
             *
             * @param isVisible true if controls are visible, false otherwise
             */
            override fun onChatControlsVisibilityChanged(isVisible: Boolean) {}

            /**
             * Chat view has changed.
             *
             * @param widgetView current chat view
             */
            override fun onChatViewChanged(widgetView: InAppChatWidgetView) {}

            /**
             * Chat [WidgetInfo] has been updated.
             *
             * @param widgetInfo updated widget info
             */
            override fun onChatWidgetInfoUpdated(widgetInfo: WidgetInfo) {}

            /**
             * Chat theme has changed.
             *
             * @param widgetThemeName name of the applied theme
             */
            override fun onChatWidgetThemeChanged(widgetThemeName: String) {}

            /**
             * Chat message has been received.
             *
             * @param rawMessage raw message received by the chat
             */
            override fun onChatRawMessageReceived(rawMessage: String) {}

            /**
             * Called when attachment from chat has been interacted.
             *
             * It allows you to handle attachment preview on your own. Return true if you handled attachment preview.
             * Return false to let [InAppChatFragment] handle attachment preview.
             *
             * @param url attachment url
             * @param type attachment type
             * @param caption attachment caption
             * @return true if attachment preview has been handled, false otherwise
             */
            override fun onAttachmentPreviewOpened(
                url: String?,
                type: String?,
                caption: String?
            ): Boolean {
                return false
            }

            /**
             * Called by default InAppChat's Toolbar back navigation logic to exit chat. You are supposed to hide/remove [InAppChatFragment].
             */
            override fun onExitChatPressed() {
                supportFragmentManager
                    .beginTransaction()
                    .remove(fragment)
                    .commit()
            }
        }

        //3. Set errors handler
        fragment.errorsHandler = object : InAppChatFragment.ErrorsHandler {
            override fun handlerError(error: String) {
                //Your custom handling of general error or use a default handler
                fragment.defaultErrorsHandler.handlerError(error)
            }

            override fun handlerWidgetError(error: String) {
                //Your custom handling of Livechat widget error or use default handler
                fragment.defaultErrorsHandler.handlerWidgetError(error)
            }

            override fun handlerNoInternetConnectionError(hasConnection: Boolean) {
                //Your custom handling of missing network connection error or use default handler
                fragment.defaultErrorsHandler.handlerNoInternetConnectionError(hasConnection)
            }

        }
        
        //4. Add fragment to your activity
        supportFragmentManager
            .beginTransaction()
            .replace(R.id.yourFragmentContainer, fragment, "chatFragmentTag")
            .commit()
    }

}
```

<details><summary>expand to see Java code</summary>
<p>

```java
class MainActivity extends AppCompatActivity {

    private InAppChatFragment fragment = null;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //1. Create instance and set UI components visibility
        fragment = new InAppChatFragment();
        fragment.setWithToolbar(true);
        fragment.setWithInput(false);

        //2. Set events listener
        fragment.setEventsListener(new InAppChatFragment.EventsListener() {

            /**
             * Called once chat has been loaded and connection established.
             *
             * @param controlsEnabled true if chat is loaded and connected without errors, false otherwise
             */
            @Override
            public void onChatLoaded(boolean controlsEnabled) {}

            /**
             * Chat connection has been stopped.
             */
            @Override
            public void onChatDisconnected() {}

            /**
             * Chat connection has been re-established.
             */
            @Override
            public void onChatReconnected() {}

            /**
             * Chat controls visibility has changed.
             *
             * @param isVisible true if controls are visible, false otherwise
             */
            @Override
            public void onChatControlsVisibilityChanged(boolean isVisible) {}

            /**
             * Chat view has changed.
             *
             * @param widgetView current chat view
             */
            @Override
            public void onChatViewChanged(@NonNull InAppChatWidgetView widgetView) {}

            /**
             * Chat [WidgetInfo] has been updated.
             *
             * @param widgetInfo updated widget info
             */
            @Override
            public void onChatWidgetInfoUpdated(@NonNull WidgetInfo widgetInfo) {}

            /**
             * Chat theme has changed.
             *
             * @param widgetThemeName name of the applied theme
             */
            @Override
            public void onChatWidgetThemeChanged(@NonNull String widgetThemeName) {}

            /**
             * Chat message has been received.
             *
             * @param rawMessage raw message received by the chat
             */
            @Override
            public void onChatRawMessageReceived(@NonNull String rawMessage) {}

            /**
             * Called when attachment from chat has been interacted.
             *
             * It allows you to handle attachment preview on your own. Return true if you handled attachment preview.
             * Return false to let [InAppChatFragment] handle attachment preview.
             *
             * @param url attachment url
             * @param type attachment type
             * @param caption attachment caption
             * @return true if attachment preview has been handled, false otherwise
             */
            @Override
            public boolean onAttachmentPreviewOpened(@Nullable String url, @Nullable String type, @Nullable String caption) {
                return false;
            }

            /**
             * Called by default InAppChat's Toolbar back navigation logic to exit chat. You are supposed to hide/remove [InAppChatFragment].
             */
            @Override
            public void onExitChatPressed() {
                getSupportFragmentManager()
                        .beginTransaction()
                        .remove(fragment)
                        .commit();
            }
        });

        //3. Set errors handler
        fragment.setErrorsHandler(new InAppChatFragment.ErrorsHandler() {
            @Override
            public void handlerError(@NonNull String error) {
                //Your custom handling of general error or use a default handler
                fragment.getDefaultErrorsHandler().handlerError(error);
            }

            @Override
            public void handlerWidgetError(@NonNull String error) {
                //Your custom handling of Livechat widget error or use default handler
                fragment.getDefaultErrorsHandler().handlerWidgetError(error);
            }

            @Override
            public void handlerNoInternetConnectionError(boolean hasConnection) {
                //Your custom handling of missing network connection error or use default handler
                fragment.getDefaultErrorsHandler().handlerNoInternetConnectionError(hasConnection);
            }
        });

        //4. Add fragment to your activity
        getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.yourFragmentContainer, fragment, "chatFragmentTag")
                .commit();
    }
}
```

</p>
</details>

### InAppChatFragment public functions

```kotlin
class InAppChatFragment {

    /**
     * Returns true if chat is loaded and multithread feature is enabled, otherwise returns false.
     */
    val isMultiThread: Boolean

    /**
     * [InAppChatFragment] events listener allows you to listen to chat related events.
     * Your in-app chat events listener set using [InAppChat.setEventsListener] is used as initial default value.
     */
    var eventsListener: InAppChatFragment.EventsListener? = InAppChat.getInstance(context).eventsListener

    /**
     * Allows you to set custom [InAppChatFragment.ErrorsHandler] handler to process chat errors on your own.
     */
    var errorsHandler: InAppChatFragment.ErrorsHandler
    val defaultErrorHandler: InAppChatFragment.ErrorsHandler

    /**
     * Allows you to control presence of InAppChatFragment's Toolbar.
     * If you want to use your own Toolbar, set it to false. Default value is true.
     *
     * When you use own Toolbar it is up to you to handle back navigation logic.
     * You can use [InAppChatFragment.navigateBackOrCloseChat] for default back navigation logic,
     * what handles internal multithread widget navigation together with android native navigation.
     * In case you want to handle back navigation on your own, there is [InAppChatFragment.showThreadList]
     * to navigate from [InAppChatWidgetView.THREAD] back to [InAppChatWidgetView.THREAD_LIST] in multithread widget.
     */
    var withToolbar: Boolean = true

    /**
     * Allows you to control presence of InAppChatFragment's message input.
     * If you want to use your own message input, set it to false. Default value is true.
     *
     * When you use own message input it is up to you to handle message and attachment sending logic
     * including request Android permissions for attachment picker.
     * You can reuse provided [InAppChatInputView] or create custom UI.
     * Use [InAppChatFragment.sendChatMessage] to send message.
     * Use [InAppChatFragment.sendChatMessageDraft] to send draft message.
     */
    var withInput: Boolean = true

    /**
     * Allows to stop chat connection when fragment is hidden.
     * Chat is reconnected automatically once fragment is shown again.
     * Default value is false.
     *
     * By chat connection you can control push notifications.
     * Push notifications are active only when chat connection is not active.
     *
     * It calls [InAppChatView.stopConnection] when fragment is hidden and [InAppChatView.restartConnection] once fragment is visible again.
     */
    var disconnectChatWhenHidden: Boolean = false

    /**
     * Allows to enable/disable back press handling logic.
     * If true, it triggers default back navigation logic [navigateBackOrCloseChat], useful especially for multithread widgets.
     * If false, back press events are not handled.
     * It does not affect ActionBar back button.
     *
     * Default value is true.
     */
    var handleBackPress: Boolean = true

    /**
     * Set the language of the Livechat Widget.
     *
     * It does nothing if [InAppChatFragment] is not attached.
     *
     * @param locale locale's language is used by Livechat Widget and native parts
     */
    fun setLanguage(locale: Locale)

    /**
     * Set contextual data of the Livechat Widget.
     *
     * If the function is called when [InAppChatFragment] is attached and the chat is loaded,
     * data will be sent immediately, otherwise they will be sent to the chat once it is loaded.
     *
     * Every function invocation will overwrite the previous contextual data.
     *
     *
     * @param data                   contextual data in the form of JSON string
     * @param allMultiThreadStrategy multithread strategy flag, true -> ALL, false -> ACTIVE
     * @see [InAppChatFragment.EventsListener.onChatLoaded] to detect if chat is loaded
     */
    @Deprecated(message = "Use sendContextualData(@Nullable String data, @Nullable MultithreadStrategy flag) instead")
    fun sendContextualData(data: String, allMultiThreadStrategy: Boolean)

    /**
     * Set contextual data of the Livechat Widget.
     *
     * If the function is called when [InAppChatFragment] is attached and the chat is loaded,
     * data will be sent immediately, otherwise they will be sent to the chat once it is loaded.
     *
     * Every function invocation will overwrite the previous contextual data.
     *
     * @param data contextual data in the form of JSON string
     * @param flag multithread strategy [MultithreadStrategy]
     * @see [InAppChatFragment.EventsListener.onChatLoaded] to detect if chat is loaded
     */
    fun sendContextualData(data: String, strategy: MultithreadStrategy)
    
    /**
     * Navigates Livechat widget from [InAppChatWidgetView.THREAD] back to [InAppChatWidgetView.THREAD_LIST]
     * destination in multithread widget. It does nothing if widget is not multithread.
     *
     * It does nothing if [InAppChatFragment] is not attached.
     */
    fun showThreadList()

    /**
     * Sends draft message to be show in chat to peer's chat.
     *
     * It does nothing if [InAppChatFragment] is not attached.
     *
     * @param draft message
     */
    fun sendChatMessageDraft(draft: String)

    /**
     * Sends message to the chat with optional [InAppChatMobileAttachment].
     *
     * It does nothing if [InAppChatFragment] is not attached.
     *
     * @param message message to be send, max length allowed is 4096 characters
     * @param attachment to create attachment use [InAppChatMobileAttachment]'s constructor where you provide attachment's mimeType, base64 and filename
     */
    fun sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)

    /**
     * Set the theme of the Livechat Widget.
     * You can define widget themes in <a href="https://portal.infobip.com/apps/livechat/widgets">Live chat widget setup page</a> in Infobip Portal, section `Advanced customization`.
     * Please check widget <a href="https://www.infobip.com/docs/live-chat/widget-customization">documentation</a> for more details.
     *
     * Function allows to change widget theme while chat is shown - in runtime.
     * If you set widget theme before [InAppChatFragment] is shown the theme will be used once chat is loaded.
     *
     * It does nothing if [InAppChatFragment] is not attached.
     *
     * @param widgetThemeName unique theme name, empty or blank value is ignored
     */
    fun setWidgetTheme(widgetThemeName: String)

    /**
     * Executes back navigation. In multithread widget it handles internal navigation
     * from [InAppChatWidgetView.THREAD] back to [InAppChatWidgetView.THREAD_LIST] using
     * [InAppChatFragment.showThreadList], otherwise it triggers [InAppChatFragment.EventsListener.onExitChatPressed] event
     * and [InAppChatFragment.InAppChatActionBarProvider.onInAppChatBackPressed].
     *
     * It is default InAppChatFragment back navigation logic.
     */
    fun navigateBackOrCloseChat()
}
```

<details><summary>expand to see Java code</summary>
<p>

```java
public class InAppChatFragment {

    public boolean isMultiThread();
    public void setEventListener(@Nullable InAppChatFragment.EventListener eventListener);
    @Nullable public InAppChatFragment.EventListener getEventListener();
    public void setErrorsHandler(@NotNull InAppChatFragment.ErrorsHandler errorsHandler);
    @NotNull public InAppChatFragment.ErrorsHandler getErrorsHandler();
    @NotNull public InAppChatFragment.ErrorsHandler getDefaultErrorsHandler();
    public void setWithToolbar(@NotNull Boolean withToolbar);
    @NotNull public Boolean getWithToolbar();
    public void setWithInput(@NotNull Boolean withInput);
    @NotNull public Boolean getWithInput();
    public void setDisconnectChatWhenHidden(@NotNull Boolean disconnect);
    @NotNull public Boolean getDisconnectChatWhenHidden();
    public void setHandleBackPress(@NotNull Boolean handleBackPress);
    @NotNull public Boolean getHandleBackPress();
    public void setLanguage(@NotNull Locale locale);
    @Deprecated public void sendContextualData(@NotNull String data, @NotNull Boolean allMultiThreadStrategy);
    public void sendContextualData(@NotNull String data, @NotNull MultithreadStrategy flag);
    public void showThreadList();
    public void sendChatMessageDraft(@NotNull String draft);
    public void sendChatMessage(@Nullable String message);
    public void sendChatMessage(@Nullable String message, @Nullable InAppChatMobileAttachment attachment);
    public void setWidgetTheme(@NotNull String widgetThemeName);
    public void navigateBackOrCloseChat();
}
```

</p>
</details>

## Display an in-app chat as view

Full code of example integration of `InAppChatView` can be checked in the [ChatExample application](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/chatCommon/java/org/infobip/mobile/messaging/demo/InAppChatViewDemoFragment.java).

Version [8.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/8.0.0) onwards introduces an `InAppChatView` which you can embed into your Activity or Fragment. It allows you to use the InAppChat with your custom-made toolbar, message input, and whatever you wish to have in the chat screen. To customize the `InAppChatView` see the [chat style](#chat-style) section. Although you have a full control over the chat screen content, there are mandatory set-up steps you have to follow:

1. Add the `InAppChatView` into your layout.
```xml
<androidx.constraintlayout.widget.ConstraintLayout>
  ...
  <org.infobip.mobile.messaging.chat.view.InAppChatView
          android:id="@+id/inAppChatView"
          android:layout_width="match_parent"
          android:layout_height="match_parent"/>
  ...
</androidx.constraintlayout.widget.ConstraintLayout>
```
2. Inject Activity/Fragment's `Lifecycle` into `InAppChatView`.
> ### Note:
> - To get Activity's Lifecycle, call `getLifecycle()`
> - To get Fragment's Lifecycle, call `getViewLifecycleOwner().getLifecycle()`
3. To support [multiple chat threads](#multiple-chat-threads) feature, implement the `InAppChatView.EventsListener` interface where you will obtain multiple useful callbacks, except another `void onChatViewChanged(InAppChatWidgetView widgetView)` one important for handling the InAppChat internal navigation.
4. (Optional) Handle InAppChat's errors on your own by implementing the `InAppChatView.ErrorsHandler` interface. The `InAppChatView` exposes its default error handler by calling `inAppChatView.getDefaultErrorsHandler()`.

```kotlin
class MainActivity: AppCompatActivity() {
  
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    //1. Injects activity's lifecycle
    val inAppChatView: InAppChatView = findViewById(R.id.inAppChatView)
    inAppChatView.init(lifecycle)

    //2. Sets InAppChatView.EventsListener to handle multithread internal navigation
    inAppChatView.eventsListener = object : InAppChatView.EventsListener {
      override fun onChatLoaded(controlsEnabled: Boolean) {
        //Chat was loaded, if controlsEnabled = true there was no error
      }

      override fun onChatDisconnected() {
        //Chat connection was stopped
      }

      override fun onChatReconnected() {
        //Chat connection was re-established
      }

      override fun onChatControlsVisibilityChanged(isVisible: Boolean) {
        //Handles chat controls visibility change, you can show/hide input based on isVisible value
      }

      override fun onAttachmentPreviewOpened(url: String?, type: String?, caption: String?) {
        //Handles attachment preview
      }

      override fun onChatViewChanged(widgetView: InAppChatWidgetView) {
        //Handles navigation in multithread livechat widget
        when (widgetView) {
          InAppChatWidgetView.LOADING,
          InAppChatWidgetView.THREAD_LIST,
          InAppChatWidgetView.SINGLE_MODE_THREAD -> {
            //no need to handle internal navigation
          }
          InAppChatWidgetView.LOADING_THREAD,
          InAppChatWidgetView.THREAD,
          InAppChatWidgetView.CLOSED_THREAD -> {
            //to navigate back to THREAD_LIST, use inAppChatView.showThreadList();
          }
        }
        //Handles message input in multithread livechat widget
        when (widgetView) {
          InAppChatWidgetView.LOADING,
          InAppChatWidgetView.THREAD_LIST,
          InAppChatWidgetView.LOADING_THREAD,
          InAppChatWidgetView.CLOSED_THREAD -> {
            //it is prohibited to send messages
          }
          InAppChatWidgetView.SINGLE_MODE_THREAD,
          InAppChatWidgetView.THREAD -> {
            //you can send messages
          }
        }
      }

      override fun onChatWidgetInfoUpdated(widgetInfo: WidgetInfo) {
        //Useful livechat widget information
      }

      override fun onChatWidgetThemeChanged(widgetThemeName: String) {
        //Applied widget theme name
      }

      override fun onChatRawMessageReceived(rawMessage: String) { 
        //You can use raw message for further processing on your side
      }

    }

    //3. Sets InAppChatView.ErrorsHandler to handle InAppChatView errors on your own
    inAppChatView.errorsHandler = object : InAppChatView.ErrorsHandler {
      override fun handlerError(error: String) {
        //Your custom handling of general error or use a default handler
        inAppChatView.defaultErrorsHandler.handlerError(error);
      }

      override fun handlerWidgetError(error: String) {
        //Your custom handling of Livechat widget error or use default handler
        inAppChatView.defaultErrorsHandler.handlerWidgetError(error);
      }

      override fun handlerNoInternetConnectionError(hasConnection: Boolean) {
        //Your custom handling of missing network connection error or use default handler
        inAppChatView.defaultErrorsHandler.handlerNoInternetConnectionError(hasConnection);
      }

    }
    
  }

}
```

<details><summary>expand to see Java code</summary>
<p>

```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      //1. Injects activity's lifecycle
      InAppChatView inAppChatView = findViewById(R.id.inAppChatView);
      inAppChatView.init(getLifecycle());
      
      //2. Set InAppChatView.EventsListener to handle multithread internal navigation
      inAppChatView.setEventsListener(new InAppChatView.EventsListener() {

        @Override
        public void onChatLoaded(boolean controlsEnabled) {
          //Chat was loaded, if controlsEnabled = true there was no error
        }

        @Override
        public void onChatDisconnected() {
          //Chat connection was stopped
        }

        @Override
        public void onChatReconnected() {
          //Chat connection was reestablished
        }
        
        @Override
        public void onChatControlsVisibilityChanged(boolean isVisible) {
          //Handles chat controls visibility change, you can show/hide input based on isVisible value
        }

        @Override
        public void onAttachmentPreviewOpened(@Nullable String url, @Nullable String type, @Nullable String caption) {
          //Handles attachment preview
        }

        @Override
        public void onChatViewChanged(@NonNull InAppChatWidgetView widgetView) {
          //Handles navigation in multithread livechat widget
          switch (widgetView) {
            case LOADING:
            case THREAD_LIST:
            case SINGLE_MODE_THREAD:
              //no need to handle internal navigation
              break;
            case LOADING_THREAD:
            case THREAD:
            case CLOSED_THREAD:
              //to navigate back to THREAD_LIST use inAppChatView.showThreadList();
              break;
          }
          //Handles message input in multithread livechat widget
          switch (widgetView) {
            case LOADING:
            case THREAD_LIST:
            case LOADING_THREAD:
            case CLOSED_THREAD:
              //it is prohibited to send messages
              break;
            case SINGLE_MODE_THREAD:
            case THREAD:
              //you can send messages
              break;
          }
        }

        @Override
        public void onChatWidgetInfoUpdated(@NonNull WidgetInfo widgetInfo) {
          //Useful livechat widget information
        }

        @Override
        public void onChatWidgetThemeChanged(@NonNull String widgetThemeName) {
            //Applied widget theme name
        }

        @Override
        public void onChatRawMessageReceived(@NonNull String rawMessage) {
            //You can use raw message for further processing on your side
        }
        
      });

      //3. Sets your own InAppChatView.ErrorsHandler to handle InAppChatView errors
      inAppChatView.setErrorsHandler(new InAppChatView.ErrorsHandler() {
        @Override
        public void handlerError(@NonNull String error) {
          //Your custom handling of general error or use default handler
          inAppChatView.getDefaultErrorsHandler().handlerError(error);
        }

        @Override
        public void handlerWidgetError(@NonNull String error) {
          //Your custom handling of Livechat widget error or use default handler
          inAppChatView.getDefaultErrorsHandler().handlerWidgetError(error);
        }

        @Override
        public void handlerNoInternetConnectionError(@NonNull Boolean hasConnection) {
          //Your custom handling of missing network connection error or use default handler
          inAppChatView.getDefaultErrorsHandler().handlerNoInternetConnectionError(hasConnection);
        }
      });
    }

}
```

</p>
</details>

### InAppChatView public functions

The `InAppChatView` provides you with options to set a language, create a message with an attachment, send a message draft, send contextual data, execute internal chat navigation in case you use multiple chat threads and much more.

```kotlin
class InAppChatView {

    /**
     * Returns true if a chat is synchronized and multithread feature is enabled; otherwise returns false
     */
    val isMultiThread: Boolean
    
    /**
     * [InAppChatView] event listener to listen to Livechat widget events.
     */
    var eventsListener: EventsListener?

    /**
     * Sets a custom [InAppChatView.ErrorsHandler] handler to process [InAppChatView] errors on your own.
     */
    var errorsHandler: ErrorsHandler
    val defaultErrorsHandler: ErrorsHandler

    /**
     * Initialize [InAppChatView] with enclosing android component [Lifecycle].
     *
     * Loads chat and establish connection to be able to receive real time updates - new messages.
     * Chat connection is established and stopped based on provided [Lifecycle].
     * Chat connection is active only when [Lifecycle.State] is at least [Lifecycle.State.STARTED].
     *
     * @param lifecycle lifecycle of android Activity or Fragment
     */
    fun init(lifecycle: Lifecycle)

    /**
     * Use it to re-establish chat connection when you previously called [stopConnection].
     *
     * It is not needed to use it in most cases as chat connection is established and stopped based on [Lifecycle] provided in [init].
     * Chat connection is active only when [Lifecycle.State] is at least [Lifecycle.State.STARTED].
     *
     * By chat connection you can control push notifications.
     * Push notifications are suppressed while the chat connection is active.
     *
     * To detect if chat connection was re-established use [EventsListener.onChatReconnected] event from [EventsListener].
     */
    fun restartConnection()

    /**
     * Stops chat connection.
     *
     * It is not needed to use it in most cases as chat connection is established and stopped based on [Lifecycle] provided in [init].
     * Chat connection is stopped when [Lifecycle.State] is below [Lifecycle.State.STARTED].
     *
     * By chat connection you can control push notifications.
     * Push notifications are active only when chat connection is not active.
     *
     * Can be used to enable chat's push notifications when [InAppChatView] is not visible.
     * Use [restartConnection] to reestablish chat connection.
     *
     * To detect if chat connection is stopped use [EventsListener.onChatDisconnected] event from [EventsListener].
     */
    fun stopConnection()

    /**
     * Sets the language of a Livechat Widget
     * @param locale locale's language is used by Livechat Widget and native parts
     */
    fun setLanguage(locale: Locale)

    /**
     * Set contextual data of the Livechat Widget.
     *
     * If the function is called when the chat is loaded,
     * data will be sent immediately, otherwise they will be sent to the chat once it is loaded.
     *
     * Every function invocation will overwrite the previous contextual data.
     *
     * @param data                   contextual data in the form of JSON string
     * @param allMultiThreadStrategy multithread strategy flag, true -> ALL, false -> ACTIVE
     * @see [InAppChatView.EventsListener.onChatLoaded] to detect if chat is loaded
     */
    @Deprecated("Use sendContextualData(data: String, strategy: MultithreadStrategy) instead")
    fun sendContextualData(data: String, allMultiThreadStrategy: Boolean)

    /**
     * Set contextual data of the Livechat Widget.
     *
     * If the function is called when the chat is loaded,
     * data will be sent immediately, otherwise they will be sent to the chat once it is loaded.
     *
     * Every function invocation will overwrite the previous contextual data.
     *
     * @param data contextual data in the form of JSON string
     * @param flag multithread strategy [MultithreadStrategy]
     * @see [InAppChatView.EventsListener.onChatLoaded] to detect if chat is loaded
     */
    fun sendContextualData(data: String, strategy: MultithreadStrategy)
    
    /**
     * Navigates a Livechat widget from thread detail back to thread's list destination only in multithread widgets.
     */
    fun showThreadList()

    /**
     * Sends draft message to be show in chat to peer's chat.
     * @param draft message
     */
    fun sendChatMessageDraft(draft: String)

    /**
     * Sends a message to the chat with optional [InAppChatMobileAttachment].
     * @param message message to be send
     * @param attachment to create an attachment, use [InAppChatMobileAttachment]'s constructor where you provide attachment's mimeType, base64, and filename
     */
    fun sendChatMessage(message: String?, attachment: InAppChatMobileAttachment? = null)

    /**
     * Set the theme of the Livechat Widget.
     * You can define widget themes in <a href="https://portal.infobip.com/apps/livechat/widgets">Live chat widget setup page</a> in Infobip Portal, section `Advanced customization`.
     * Please check widget <a href="https://www.infobip.com/docs/live-chat/widget-customization">documentation</a> for more details.
     *
     * Function allows to change widget theme while chat is shown - in runtime.
     * If you set widget theme before chat is initialized by [InAppChatView.init] the theme will be used once chat is loaded.
     *
     * @param widgetThemeName unique theme name, empty or blank value is ignored
     */
    fun setWidgetTheme(widgetThemeName: String) 
}
```

<details><summary>expand to see Java code</summary>
<p>

```java
public class InAppChatView {
    
    public void init(@NotNull Lifecycle lifecycle);
    public void restartConnection();
    public void stopConnection();
    public void setLanguage(@NotNull Locale locale);
    @Deprecated public void sendContextualData(@NotNull String data, @NotNull Boolean allMultiThreadStrategy);
    public void sendContextualData(@NotNull String data, @NotNull MultithreadStrategy flag);
    public void showThreadList();
    public void sendChatMessageDraft(@NotNull String draft);
    public void sendChatMessage(@Nullable String message);
    public void sendChatMessage(@Nullable String message, @Nullable InAppChatMobileAttachment attachment);
    public boolean isMultiThread();
    public void setEventListener(@Nullable InAppChatView.EventListener eventListener);
    @Nullable public InAppChatView.EventListener getEventListener();
    public void setErrorsHandler(@NotNull InAppChatView.ErrorsHandler errorsHandler);
    @NotNull public InAppChatView.ErrorsHandler getErrorsHandler();
    @NotNull public InAppChatView.ErrorsHandler getDefaultErrorsHandler();
    public void setWidgetTheme(@NotNull String widgetThemeName);
}
```

</p>
</details>

# Customize an In-app chat

In-app chat consists of native Android views and Livechat widget presented in `WebView`. Navigation toolbar and chat input are done using native Android views. Livechat widget shows messages list. You can customize native Android views and Livechat widget separately. To customize native parts of In-app chat you must provide [Android theme](#android-theme). Read more about Livechat widget customization options in [Livechat widget theme](#livechat-widget-theme) section. Using combination of both, Android theme and Livechat widget theme, you can fully customize In-app chat.

> ### Note:
> For higher integration flexibility over In-app chat, you can display [In-app chat as view](#display-an-in-app-chat-as-view) and avoid all not necessary native Android views and use only Livechat widget.

## Android theme

Version [8.0.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/8.0.0) onwards introduces a new approach to customize the In-app chat with new attributes. Simultaneously, we have deprecated old customization approach while there is still fallback to the old customization attributes if the new ones are not present.

Final value for every customizable attribute is resolved from multiple source-by-source priority. The source with the highest priority defines a final attribute value. If source does not define an attribute value, there is fallback to the source with lower priority.

Sources by priority:
1. `InAppChatTheme` provided in runtime
2. New-approach `IB_AppTheme.Chat` android theme attribute defined in xml, with items `ibChatToolbarStyle`, `ibChatAttachmentToolbarStyle`, `ibChatInputStyle` and `ibChatStyle`
3. Old-approach `IB_AppTheme.Chat` android theme attribute defined in xml, with items `colorPrimary`, `colorPrimaryDark`, `colorControlNormal` and `titleTextColor`
4. [LiveChat widget theme](https://www.infobip.com/docs/live-chat/widget-customization#theme-settings) 
5. [In-app chat default theme](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/res/values/styles.xml)

To customize the In-app chat you have to define your own custom theme. There are two ways to do that:
1. In application's `styles.xml` with name `IB_AppTheme.Chat`. The In-app chat offers 4 theme attributes, each to customize separate part/view of the In-app chat screen.
```xml
<resources>
  <style name="IB_AppTheme.Chat">
    <item name="ibChatToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat toolbar style -->
    <item name="ibChatAttachmentToolbarStyle">@style/InAppChat.Demo.Toolbar</item> <!-- In-app chat attachment preview toolbar style -->
    <item name="ibChatInputStyle">@style/InAppChat.Demo.Input</item> <!-- In-app chat message input style -->
    <item name="ibChatStyle">@style/InAppChat.Demo.Chat</item> <!-- In-app chat style -->
  </style>
  <style name="Demo"/>
</resources>
```
2. In code, you can pass `InAppChatTheme` to `InAppChat.setTheme()`, which provides same customization as the xml approach.
```kotlin
InAppChat.getInstance(context).setTheme(
    InAppChatTheme(
        InAppChatToolbarStyle(), //chat toolbar
        InAppChatToolbarStyle(), //attachment toolbar
        InAppChatStyle(),
        InAppChatInputViewStyle()
    )
)
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).setTheme(
    new InAppChatTheme(
        new InAppChatToolbarStyle(), //chat toolbar
        new InAppChatToolbarStyle(), //attachment toolbar
        new InAppChatStyle(),
        new InAppChatInputViewStyle()
    )
);
```

</p>
</details>

### Toolbar style

Both theme attributes `ibChatToolbarStyle` and `ibChatAttachmentToolbarStyle` support same toolbar style attributes. See also a [list of supported attributes](#textappearance-attributes) for 
`TextAppearance`.

```xml
<style name="InAppChat.Demo.Toolbar" parent="Demo">
    <item name="ibChatToolbarBackgroundColor">@android:color/black</item>
    <item name="ibChatStatusBarBackgroundColor">@android:color/black</item>
    <item name="ibChatStatusBarIconsColorMode">light</item> <!-- Values light or dark, supported only for API >= 23 -->
    <item name="ibChatNavigationIcon">@drawable/ic_chat_arrow_back</item>
    <item name="ibChatNavigationIconTint">@android:color/white</item>
    <item name="ibChatSaveAttachmentMenuItemIcon">@drawable/ic_chat_save</item> <!-- ibChatAttachmentToolbarStyle only -->
    <item name="ibChatMenuItemsIconTint">@android:color/white</item>
    <item name="ibChatTitleTextAppearance">@style/TextAppearance.MaterialComponents.Headline6</item>
    <item name="ibChatTitleTextColor">@android:color/white</item>
    <item name="ibChatTitleText">@null</item>
    <item name="ibChatTitleCentered">false</item>
    <item name="ibChatSubtitleTextAppearance">@null</item>
    <item name="ibChatSubtitleTextColor">@android:color/white</item>
    <item name="ibChatSubtitleText">@null</item>
    <item name="ibChatSubtitleCentered">false</item>
</style>
```

> ### Note:
> `ibChatTitleTextColor` value takes precedence over `ibChatTitleTextAppearance`'s `textColor` attribute value. Same applies to `ibChatSubtitleTextColor` and `ibChatSubtitleTextAppearance`.

### Chat style

Theme attribute `ibChatStyle` supports the following chat style attributes. See also a [list of supported attributes](#textappearance-attributes) for `TextAppearance`.

```xml
<style name="InAppChat.Demo.Chat" parent="Demo">
    <item name="ibChatBackgroundColor">@android:color/white</item>
    <item name="ibChatProgressBarColor">@android:color/black</item>
    <item name="ibChatNetworkConnectionErrorText">Your custom network connection error message</item>
    <item name="ibChatNetworkConnectionErrorTextColor">@android:color/black</item>
    <item name="ibChatNetworkConnectionErrorTextAppearance">@style/TextAppearance.MaterialComponents.Subtitle1</item>
    <item name="ibChatNetworkConnectionErrorLabelBackgroundColor">@android:color/gray</item>
</style>
```

> ### Note:
> `ibChatNetworkConnectionErrorTextColor` value takes precedence over `ibChatNetworkConnectionErrorTextAppearance`'s `textColor` attribute value.

### Chat input style

Theme attribute `ibChatInputStyle` supports the following chat input style attributes. See also a [list of supported attributes](#textappearance-attributes) for `TextAppearance`.

```xml
<style name="InAppChat.Demo.Input" parent="Demo">
    <item name="ibChatInputTextAppearance">@style/TextAppearance.MaterialComponents.Body1</item>
    <item name="ibChatInputTextColor">@android:color/black</item>
    <item name="ibChatInputBackgroundColor">@android:color/white</item>
    <item name="ibChatInputHintText">Your custom hint</item>
    <item name="ibChatInputHintTextColor">@android:color/darker_gray</item>
    <item name="ibChatInputAttachmentBackgroundColor">@android:color/white</item>
    <item name="ibChatInputAttachmentBackgroundDrawable">@null</item>
    <item name="ibChatInputAttachmentIcon">@null</item>
    <item name="ibChatInputAttachmentIconTint">@android:color/black</item>
    <item name="ibChatInputSendBackgroundColor">@android:color/white</item>
    <item name="ibChatInputSendBackgroundDrawable">@null</item>
    <item name="ibChatInputSendIcon">@null</item>
    <item name="ibChatInputSendIconTint">@android:color/black</item>
    <item name="ibChatInputSeparatorLineColor">@android:color/darker_gray</item>
    <item name="ibChatInputSeparatorLineVisible">true</item>
    <item name="ibChatInputCursorColor">@android:color/black</item>
</style>
```

> ### Note:
> `ibChatInputTextColor` value takes precedense over `ibChatInputTextAppearance`'s `textColor` attribute value. `ibChatInputAttachmentIconTint` and `ibChatInputSendIconTint` support [color state list](https://developer.android.com/guide/topics/resources/color-list-resource) resource type.

### TextAppearance attributes

List of supported attributes for `TextAppearance`:
```xml
<attr name="textColor" />
<attr name="textSize" />
<attr name="textStyle" />
<attr name="typeface" />
<attr name="fontFamily" />
<attr name="textColorHighlight" />
<attr name="textColorHint" />
<attr name="textColorLink" />
<attr name="textAllCaps" format="boolean" />
<attr name="shadowColor" format="color" />
<attr name="shadowDx" format="float" />
<attr name="shadowDy" format="float" />
<attr name="shadowRadius" format="float" />
<attr name="elegantTextHeight" format="boolean" />
<attr name="letterSpacing" format="float" />
<attr name="fontFeatureSettings" format="string" />
```

<details><summary><b>Quick migration to a new <a href="https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/8.0.0">8.0.0</a> customization approach</b></summary>
<p>

If you want to preserve the current color setup and migrate to a new customization approach, follow the section.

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

is equals to a new approach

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

</p>
</details>

<details><summary><b>Customization approach before version <a href="https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/8.0.0">8.0.0</a></b></summary>
<p>

Certain attributes of a built-in chat view are customizable through resources.

### Title

You can supply your custom title for chat activity via `ib_chat_view_title` string in `strings.xml`:

```xml
<resources>
    <string name="ib_chat_view_title">My Chat</string>
</resources>
```

### Theme

You can define your own custom theme for the chat view in `styles.xml` and change action bar/toolbar and notification bar colors, `colorPrimary` and `colorPrimaryDark` respectively. Use `IB_AppTheme.Chat` name for a chat view theme and `IB_AppTheme.ChatAttach` name for a chat attachments preview theme.


```xml
<resources>
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

```xml
<resources>
    <style name="IB_AppTheme.ChatAttach">
        <item name="colorPrimary">@color/colorPrimary</item> <!-- color of toolbar background -->
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@android:color/white</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@android:color/white</item> <!-- color of toolbar title text -->
    </style>
</resources>
```

</p>
</details>

## Livechat widget theme

Version [12.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/12.4.0) onwards introduces a new option to set Livechat widget theme. Livechat widget themes are defined on the [Live chat widget setup page](https://portal.infobip.com/apps/livechat/widgets) on Infobip Portal. You can define multiple custom themes and customize various widget attributes, read [Livechat documentation](https://www.infobip.com/docs/live-chat/widget-customization) to get information about all possible widget customization options.

To set Livechat theme in In-app chat you must:
1. Define the name and values of your theme(s) in a JSON format, under widget section _Theme_ -> _Advance Customisation_, in Infobip Portal.
2. Once you know the names of your themes, you can use following function in runtime, and the customisation will automatically be applied:

```kotlin
InAppChat.getInstance(context).setWidgetTheme("myThemeName")
```

<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).setWidgetTheme("myThemeName");
```

</p>
</details>

# Customize notifications

Set title and message body in in-app chat notifications and override default values.
Default value for title is `Chat message`.
Default value for body is original message content from push notification.
To use default values again you have to set `setChatPushTitle(null)` and `setChatPushBody(null)`.


```kotlin
InAppChat.getInstance(context).setChatPushTitle("Custom chat push title")
InAppChat.getInstance(context).setChatPushBody("Custom chat push body")
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).setChatPushTitle("Custom chat push title");
InAppChat.getInstance(context).setChatPushBody("Custom chat push body");
```
</p>
</details>

# Handle notification taps

Mobile Messaging SDK triggers the [`NOTIFICATION_TAPPED`](#events) event when a user taps on a chat message notification. 
Note that chat messages may be recognized by the `Message.isChatMessage()` attribute:

You can register broadcast receiver for this event and process the corresponding message:

```kotlin
val tapReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        val message = Message.createFrom(intent)
        if (message.isChatMessage()) {
            // process message
        }
    }
}
LocalBroadcastManager.getInstance(context).registerReceiver(tapReceiver, IntentFilter(Event.NOTIFICATION_TAPPED.key))
```
<details><summary>expand to see Java code</summary>
<p>

```java
private final BroadcastReceiver tapReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent);
        
        if (message.isChatMessage()) {
            // process message
        }
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(tapReceiver, new IntentFilter(Event.NOTIFICATION_TAPPED.getKey()));
```

</p>
</details>

## Tap behavior

The default behavior of the Mobile Messaging SDK is to open a default launcher activity when a user taps on a chat message notification. You can also specify your own activity stack to use:

```kotlin
InAppChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity::class.java, SecondActivity::class.java)
```
<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).setActivitiesToStartOnMessageTap(FirstActivity.class, SecondActivity.class);
```

</p>
</details>

In this case, the library will create a stack of activities in the order specified in the method call: `SecondActivity` will be on the top and then `FirstActivity`. Each activity will receive an intent with a `Message` inside:

```kotlin
val message: Message = Message.createFrom(intent)
```
<details><summary>expand to see Java code</summary>
<p>

```java
Message message = Message.createFrom(intent);
```

</p>
</details>

# In-app chat events

## Chat runtime events

In-app chat SDK provides you multiple useful chat related events. Based on the approach you use to display a chat, there are different ways to subscribe for chat events. 
If you display chat:
- as [`InAppChatScreen`](#display-an-in-app-chat-screen) or `InAppChatFragment` with [assisted approach](#assisted-approach), you can observe the events using [`InAppChatEventsListener`](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/java/org/infobip/mobile/messaging/chat/view/InAppChatEventsListener.kt) interface:
  ```kotlin
  InAppChat.getInstance(context).setEventsListener(InAppChatEventsListener)
  ```
- as `InAppChatFragment` with [full ownership approach](#full-ownership), you can observe the events using [`InAppChatFragment.EventsListener`](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/java/org/infobip/mobile/messaging/chat/view/InAppChatFragment.kt#L83-L105) interface:
  ```kotlin
  InAppChatFragment.eventsListener = object : InAppChatFragment.EventsListener {
    //TODO override interface callbacks
  }
  ```
- as [`InAppChatView`](#display-an-in-app-chat-as-view), you can observe the events using [`InAppChatView.EventsListener`](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-chat-sdk/src/main/java/org/infobip/mobile/messaging/chat/view/InAppChatView.kt#L53-L58) interface:
  ```kotlin
  InAppChatView.eventsListener = object : InAppChatView.EventsListener {
    //TODO override interface callbacks
  }
  ```
  
## Broadcast events

The In-app chat library supports all [core SDK library events](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events) plus the following chat-specific events, which you can 
receive with intents in broadcast receivers:

| Event | Parameters | Description |
| --- | --- | --- |
| [`CHAT_CONFIGURATION_SYNCED`](#chat_configuration_synced) | | Triggered when chat configuration is synchronized. |
| [`UNREAD_MESSAGES_COUNTER_UPDATED`](#unread_messages_counter_updated) | Unread messages count | Triggered when the number of unread messages is changed. |
| [`CHAT_VIEW_CHANGED`](#chat_view_changed) | InAppChat view name | Triggered when the view in the InAppChat is changed. |
| [`LIVECHAT_REGISTRATION_ID_UPDATED`](#livechat_registration_id_updated) | Livechat registration id | Triggered when livechat registration id is updated. |
| [`CHAT_AVAILABILITY_UPDATED`](#chat_availability_updated) | Boolean telling if chat is available | Triggered when chat availability is updated.|

You will need to register a receiver for each event of interest. In your receiver, you will be able to process parameters according to the table above, for example:

```kotlin
private val eventReceiver = object: BroadcastReceiver() {
    override fun onReceive(context:Context, intent: Intent) {
        // process event occurrence
    }
}
LocalBroadcastManager.getInstance(context).registerReceiver(eventReceiver, IntentFilter(InAppChatEvent.CHAT_CONFIGURATION_SYNCED.key))
```
<details><summary>expand to see Java code</summary>
<p>

```java
private final BroadcastReceiver eventReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        // process event occurrence
    }
};

LocalBroadcastManager.getInstance(context).registerReceiver(eventReceiver, new IntentFilter(InAppChatEvent.CHAT_CONFIGURATION_SYNCED.getKey()));
```

</p>
</details>

### Examples

#### CHAT_CONFIGURATION_SYNCED

Action name to subscribe to: `org.infobip.mobile.messaging.chat.CHAT_CONFIGURATION_SYNCED`.

#### UNREAD_MESSAGES_COUNTER_UPDATED

Action name to subscribe to: `org.infobip.mobile.messaging.chat.UNREAD_MESSAGES_COUNTER_UPDATED`. Receiving event data in BroadcastReceiver:

```kotlin
override fun onReceive(context: Context, intent: Intent) {
    val unreadMessagesCount = intent.getIntExtra(BroadcastParameter.EXTRA_UNREAD_CHAT_MESSAGES_COUNT)
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    int unreadMessagesCount = intent.getIntExtra(BroadcastParameter.EXTRA_UNREAD_CHAT_MESSAGES_COUNT);
}
```

</p>
</details>

#### CHAT_VIEW_CHANGED

Action name to subscribe to: `org.infobip.mobile.messaging.chat.CHAT_VIEW_CHANGED`. Receiving event data in BroadcastReceiver:

```kotlin
override fun onReceive(context: Context, intent: Intent) {
    val view = intent.getStringExtra(BroadcastParameter.EXTRA_CHAT_VIEW)
    val inAppChatWidgetView = InAppChatWidgetView.valueOf(view)
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    String view = intent.getStringExtra(BroadcastParameter.EXTRA_CHAT_VIEW);
    InAppChatWidgetView inAppChatWidgetView = InAppChatWidgetView.valueOf(view);
}
```

</p>
</details>

Supported InAppChat `view` values:
```js
LOADING, THREAD_LIST, LOADING_THREAD, THREAD, CLOSED_THREAD, SINGLE_MODE_THREAD
```

#### LIVECHAT_REGISTRATION_ID_UPDATED

Action name to subscribe to: `org.infobip.mobile.messaging.chat.LIVECHAT_REGISTRATION_ID_UPDATED`. Receiving event data in BroadcastReceiver:

```kotlin
override fun onReceive(context: Context, intent: Intent) {
    val livechatRegistrationId = intent.getStringExtra(BroadcastParameter.EXTRA_LIVECHAT_REGISTRATION_ID)
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    String livechatRegistrationId = intent.getStringExtra(BroadcastParameter.EXTRA_LIVECHAT_REGISTRATION_ID);
}
```

</p>
</details>

#### CHAT_AVAILABILITY_UPDATED

Action name to subscribe to: `org.infobip.mobile.messaging.chat.CHAT_AVAILABILITY_UPDATED`. Receiving event data in BroadcastReceiver:

```kotlin
override fun onReceive(context: Context, intent: Intent) {
    val isChatAvailable = intent.getStringExtra(BroadcastParameter.EXTRA_IS_CHAT_AVAILABLE)
}
```
<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    String isChatAvailable = intent.getStringExtra(BroadcastParameter.EXTRA_IS_CHAT_AVAILABLE);
}
```

</p>
</details>

# Attachments

## Sending

Version [3.1.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/3.1.0) onwards adds a feature to send attachments.
In order to capture a photo and a video you must declare permissions in `Manifest.xml`. Add `CAMERA` and `WRITE_EXTERNAL_STORAGE` permission inside the <manifest> tag.

```
<manifest ...>
...
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
...
```

> ### Note:
> Android 13 onwards introduces new granular permissions: `READ_MEDIA_AUDIO`, `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`, so they must be added inside the <manifest> tag:

>```
><manifest ...>
>...
>   <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
>   <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
>   <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
>...
>```

> ### Note:
> Android 14 onwards introduces another permission: `READ_MEDIA_VISUAL_USER_SELECTED`, it must be added inside the <manifest> tag:

>```
><manifest ...>
>...
>   <uses-permission android:name="android.permission.READ_MEDIA_VISUAL_USER_SELECTED" />
>...
>```

> ### Note:
> Add `requestLegacyExternalStorage="true"` to `AndroidManifest.xml` to prevent issues with capturing attachments from the camera for Android 10+ devices.
>```
><manifest ... >
>  <application android:requestLegacyExternalStorage="true" ... >
>    ...
>  </application>
></manifest>
>```

> ### Note:
> Images captured from the camera are saved to the `/Pictures/<Your app name>/InAppChat` folder and the following applies
> from [5.2.4 version](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/5.2.4) onwards:
> 1. If the size is more than 5MB, image quality will be set to 80%.
> 2. If the size is more than 10MB, the image will be scaled down to decrease the size by 2x.

## Supported types

| Media type | File size | File format |
| --- | --- | --- |
|image|10MB|JPG, JPEG, PNG|
|video|10MB|MP4|

## Preview

Version [3.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/3.4.0) onwards introduces a new feature, attachments preview.
In order to save an attachment you must declare permission in `Manifest.xml`. Add the `WRITE_EXTERNAL_STORAGE` permission inside the <manifest> tag, if it hasn't been previously added.

```
<manifest ...>
...
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
...
```

# Unread chat push messages counter

Version [5.3.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/5.3.0) onwards includes a new API to get and reset current unread chat push messages counter. The counter increments each time the application receives a chat push message. This usually happens when a chat screen is inactive or the application is in the background/terminated state. To get a current counter value use the following API.
```kotlin
val messageCounter = InAppChat.getInstance(context).messageCounter
// use the count the way that suits you
```
<details><summary>expand to see Java code</summary>
<p>

```java
int unreadChatMessagesCount = InAppChat.getInstance(context).getMessageCounter();
// use the count the way that suits you
```

</p>
</details>

The MobileMessaging SDK automatically resets the counter to 0 whenever a user opens the chat screen. However, use the following API in case you need to manually reset the counter.
```kotlin
InAppChat.getInstance(context).resetMessageCounter()
```

<details><summary>expand to see Java code</summary>
<p>

```java
InAppChat.getInstance(context).resetMessageCounter();
```

</p>
</details>

You can set up a broadcast receiver for `InAppChatEvent.UNREAD_MESSAGES_COUNTER_UPDATED` with an extra broadcast parameter `BroadcastParameter.EXTRA_UNREAD_CHAT_MESSAGES_COUNT` of `int` value, in order to get updates about the counter in runtime, for example:
```xml
<receiver android:name=".UnreadMessagesCounterReceiver" android:exported="false">
    <intent-filter>
        <action android:name="org.infobip.mobile.messaging.chat.UNREAD_MESSAGES_COUNTER_UPDATED"/>
    </intent-filter>
</receiver>
```

Receiver code:
```kotlin
override fun onReceive(context: Context?, intent: Intent) {
    val unreadChatMessagesCounter = intent.getIntExtra(BroadcastParameter.EXTRA_UNREAD_CHAT_MESSAGES_COUNT)
}
```

<details><summary>expand to see Java code</summary>
<p>

```java
@Override
public void onReceive(Context context, Intent intent) {
    int unreadChatMessagesCounter = intent.getIntExtra(BroadcastParameter.EXTRA_UNREAD_CHAT_MESSAGES_COUNT);
}
```

</p>
</details>

#  Changing localization
Predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompts) by default are localized using the system locale setting, but can be changed by providing your locale string with the following formats: "es_ES", "es-ES", "es".

```java
InAppChat.getInstance(context).setLanguage("es-ES");
```

#  Sending Contextual Data / Metadata
It is possible to send contextual data / metadata to Infobip’s Conversations via the In-App chat SDK. Data can be sent several times but only last sent data are stored in conversation. Every sent 
data will overwrite the previously sent contextual data.

There are two possible scenarios:

1. Contextual data is sent **before chat is present and loaded**. In-app chat SDK stores the data and automatically sends it once the chat is loaded.
2. Contextual data is sent when **chat is present and loaded**. In a single thread, the data will be sent to an open conversation. In [multi-thread](#multiple-chat-threads), LiveChat widget tracks a list of open conversations, and based on the strategy, it will either send it to a currently `ACTIVE` conversation or `ALL` conversations.

### Multi-thread strategy
In-app chat supports having [multiple conversations](#multiple-chat-threads) between an agent and a customer. Considering this, In-app chat needs to know to which conversations send contextual data:
- `ACTIVE` - sends metadata to a currently active conversation
- `ALL` - sends metadata to all conversations between an agent and a customer (This field has no impact in case of a single-thread LiveChat widget.)
- `ALL_PLUS_NEW` - Sends metadata to all non-closed conversations for the widget and to any newly created conversations within the current session. If you send an event of a different type in the same session after using `ALL_PLUS_NEW`, it will override the previous metadata settings, and newly created chats will no longer receive metadata from the earlier usage of `ALL_PLUS_NEW`.

In-app chat SDK function to send contextual data has two parameters:
1. The mandatory data, sent as string, in a format of JavaScript objects and values (for guidance, it must be accepted by JSON.stringify())
2. Mandatory multithread strategy enum `MultithreadStrategy` flag. Possible values ACTIVE, ALL or ALL_PLUS_NEW.

Usage:

```java
InAppChat chat = InAppChat.getInstance(context);
// Present and wait till the chat is loaded and ready, then simply call
chat.sendContextualData("{name: 'Robert'}");
// or with multithread flag
chat.sendContextualData("{name: 'Robert'}", ACTIVE);
```

> ### Note:
> If you use [InAppChat as View](#display-an-in-app-chat-as-view) you must use `InAppChatView` [public function](#inappchatview-public-functions) to send contextual data.
> If you use [InAppChat as Fragment](#display-an-in-app-chat-as-fragment) you must use `InAppChatFragment` [public function](#inappchatfragment-public-functions) to send contextual data.

# Multiple chat threads

A default LiveChat widget takes the name of a channel InAppChat uses in the backend and works with single chat threads: one customer can only have one conversation opened. You can customize this behavior and configure a LiveChat widget to allow for multiple chat threads.

<center><img src="images/InAppChatMultithread.png" alt="Multithread setting" width="400"></center>

When the [setting](https://www.infobip.com/docs/live-chat/getting-started#multithreading-web-widget) above is enabled, the InAppChat UI will automatically offer in mobile:

- A list (initially empty) of all unsolved conversation threads the user has opened.
- A button to "Start new chat" thread.
- Navigation to each conversation thread a user can open with a tap.

<center><img src="images/InAppChatThreadsList.png" alt="Threads list" height="400"></center>

The functionality for multiple chat threads works out of the box. There is no need for extra implementation on the mobile integrator side. But there is something you may need to consider regarding navigation bar and the back button:

InAppChat, when multiple threads are in use, needs to take control over the back button to allow for a return to the threads list. In other words, InAppChat will handle the internal back navigation logic.
For this reason, if you show [InAppChat as a fragment](#display-an-in-app-chat-as-fragment), it is mandatory to implement `InAppChatFragment.InAppChatActionBarProvider` in your UI component, as shown in the example below.
If you show InAppChat as an activity, ignore this setup.

```kotlin
class MainActivity: AppCompatActivity(), InAppChatFragment.InAppChatActionBarProvider {

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    //Shows in-app chat as Fragment
    InAppChat.getInstance(applicationContext).showInAppChatFragment(supportFragmentManager, R.id.fragmentContainer)
  }

  override fun getOriginalSupportActionBar(): ActionBar? = supportActionBar

  override fun onInAppChatBackPressed() {
    InAppChat.getInstance(this).hideInAppChatFragment(supportFragmentManager)
    //you can pass "true" as second argument to disconnect chat when fragment is hidden to receive push notifications
    //InAppChat.getInstance(this).hideInAppChatFragment(supportFragmentManager, true)
  }
  
}
```

<details><summary>expand to see Java code</summary>
<p>

```java
public class MainActivity extends AppCompatActivity implements InAppChatFragment.InAppChatActionBarProvider {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //Shows in-app chat as Fragment
        InAppChat.getInstance(getApplicationContext()).showInAppChatFragment(getSupportFragmentManager(), R.id.fragmentContainer);
    }
    
    @Nullable
    @Override
    public ActionBar getOriginalSupportActionBar() {
        return getSupportActionBar();
    }

    @Override
    public void onInAppChatBackPressed() {
        InAppChat.getInstance(MainActivity.this).hideInAppChatFragment(getSupportFragmentManager());
        //you can pass "true" as second argument to disconnect chat when fragment is hidden to receive push notifications
        //InAppChat.getInstance(MainActivity.this).hideInAppChatFragment(getSupportFragmentManager());
    }
}
```

</p>
</details>

# Authenticated chat

It is possible to authenticate a user before accesing InAppChat. To do so, you'll need to enable the following feature in a LiveChat widget.
<center><img src="images/InAppChatJwt.png" alt="Livechat widget JWT authentication setup" width="400"></center>

The authentication is accomplished by combining the Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/users-and-installations) method with a JWT (JSON Web Token). The token needs to be generated at your end. For more details, see the [instructions](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers).

Authentication will use a unique identifier for your user, such as an email address, a phone number, or an external identifier. It is crucial that the identifier is valid and matches the identity defined in the `UserIdentity` you've passed in the Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/users-and-installations) call. Otherwise, you'll end up with an authentication error.

InAppChat contains a `JwtProvider` interface to give InAppChat ability to authenticate. Implement the interface and pass the instance into InAppChat. The `JwtProvider.provideJwt()` function can be 
triggered multiple times during the InAppChat's lifetime due to various events like screen orientation change, internet re-connection, etc. If you can ensure JWT expiration time is more than the
InAppChat's lifetime, you can return a cached token. Otherwise, it is important to provide a <b>fresh new token for each invocation.</b>

```kotlin
/*
1 - A user authenticates in your system and you recognize their unique identifier.
2 - You call the `personalize()` function, pass in the unique identifier, and optionally, other attributes, such as first name, second name, etc.
3 - You can now display a chat as authenticated by doing the following:
*/

InAppChat.getInstance(context).jwtProvider = InAppChat.JwtProvider {
    //every invocation creates and returns a fresh token
    "your JWT"
}
InAppChat.getInstance(context).inAppChatScreen().show()
```

<details><summary>expand to see Java code</summary>
<p>

```java
/*
1 - A user authenticates in your system and you recognize their unique identifier.
2 - Your call is personalized with the unique identifier, and optionally, with other attributes, such as first name, second name, etc.
3 - You can now display a chat as authenticated by doing the following:
*/

InAppChat.getInstance(context).setJwtProvider(new InAppChat.JwtProvider() {
    @Override
    public String provideJwt() {
        //every invocation creates and returns a fresh token
        return "your JWT";
    }
});
InAppChat.getInstance(context).inAppChatScreen().show();
```

</p>
</details>

An InAppChat [demo application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application-guide) provided within the Mobile Messaging SDK offers a functional interface for
testing the authentication use case. For it to work, you need to set your `WIDGET_ID` and `WIDGET_SECRET_KEY_JSON` values in the `MainActivity.java` - `chat` flavour.

# Troubleshooting

If you face any issue using the InAppChat, specially on the first time integration, we encourage to try your [Example application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application-guide), as this may give you a hint of potential mistakes. An example of the most common issues our integrators face:

1. The chat content appears blank, and the text input fields is disabled.

InAppChat should only be presented once it is activated using `InAppChat.getInstance(context).activate()` and valid [`pushRegistrationId`](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-do-I-get-Infobip's-unique-(push-registration)-ID%3F) is obtained. If you try to present it otherwise, the connection won't be established, and chat will be blank. There are also another reasons why InAppChat is not loaded, from incorrect/missing `infobip_application_code` or [Firebase setup](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Applying-Firebase-configuration-in-MobileMessaging-SDK), to badly defined Livechat widget in Infobip's web portal. Usually, the logs from Logcat will give you a hint of the issue, and re-checking this guide, or comparing with our Example application, should be enough to successfully integrate InAppChat. But if the issue continues, don't hesitate to contact our support or ask for help here in our repository's [Issues section](https://github.com/infobip/mobile-messaging-sdk-android/issues).

2. My InAppChat is activated and I have `pushRegistrationId`, but the chat keeps appearing blank.

If your [Livechat widget](https://portal.infobip.com/apps/livechat/widgets/) setup in _Installation and Security_ tab has enabled _Authenticate users on mobile using JSON Web Token_, make sure you [provided to InAppChat a correct JSON Web Token](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#authenticated-chat). If you enabled it by mistake, disable it.

3. I get in the logs an error about no `pushRegistrationId`.

Please re-check the [quick start guide](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#quick-start-guide) and the steps mentioned above.

4. When a chat push notification is tapped, the app is invoked, and remains wherever it previously was - but I want it to display the chat related to the push notification I tapped.

InAppChat cannot present itself: if needs the parent application (your app) to present it. So, when a push notification is tapped, your app needs to recognise that event, and present the chat if you wish so. You can detect when a push notification is tapped, its nature and content, by listening to our [library-events](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events). For this case, the event you are looking for is called [`NOTIFICATION_TAPPED`](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Library-events#notification_tapped).
