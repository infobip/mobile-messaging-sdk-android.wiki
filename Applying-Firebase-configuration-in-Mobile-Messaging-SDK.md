MobileMessaging SDK supports following ways of applying Firebase configuration:

1. [Preferable] Add a Firebase configuration file as described in [Firebase documentation](https://firebase.google.com/docs/cloud-messaging/android/client#add_a_firebase_configuration_file)

> ### Notice: 
> If you want to switch between types of configuration clean your project first, otherwise you can receive "Duplicate resources" errors.

2. Add key/values from `google-services.json` to resource strings (`strings.xml`). [Documentation of the Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin) gives the details of how to get these values from `google-services.json` file.

```xml
<resources>
    ...
    <! -- Required -->
    <string name="google_app_id" translatable="false">1:1035469437089:android:73a4fb8297b2cd4f</string>
    <string name="google_api_key" translatable="false">AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8</string>
    <string name="project_id" translatable="false">mydemoapp</string>

    <! -- Optional -->
    <string name="gcm_defaultSenderId" translatable="false">1035469437089</string>
    <string name="default_web_client_id" translatable="false">337894902146-e4uksm38sne0bqrj6uvkbo4oiu4hvigl.apps.googleusercontent.com</string>
    <string name="ga_trackingId" translatable="false">UA-65557217-3</string>
    <string name="firebase_database_url" translatable="false">https://example-url.firebaseio.com</string>
    <string name="google_crash_reporting_api_key" translatable="false">AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8</string>

</resources>
```
> ### Notice:
> `apply plugin: 'com.google.gms.google-services'` line should be removed from the build.gradle file, if it was added

3. Initialize [FirebaseOptions](https://firebase.google.com/docs/reference/android/com/google/firebase/FirebaseOptions) object and provide it to MobileMessaging.Builder#withFirebaseOptions(FirebaseOptions) method. [Documentation of the Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin) gives the details of how to get these values from `google-services.json` file.

```kotlin
        val firebaseOptions = FirebaseOptions.Builder() 
                //required parameters
                .setApiKey("AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8")
                .setApplicationId("1:1035469437089:android:73a4fb8297b2cd4f")
                .setProjectId("mydemoapp")
                .build()
        MobileMessaging.Builder(getApplication())
                .withFirebaseOptions(firebaseOptions)
                .build()
```
<details><summary>expand to see Java code</summary>
<p>

```java
        FirebaseOptions firebaseOptions = new FirebaseOptions.Builder()
                //required parameters
                .setApiKey("AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8")
                .setApplicationId("1:1035469437089:android:73a4fb8297b2cd4f")
                .setProjectId("mydemoapp")
                .build();

        new MobileMessaging.Builder(getApplication())
                .withFirebaseOptions(firebaseOptions)
                .build();
```
</p>
</details>

> ### Notice:
> `apply plugin: 'com.google.gms.google-services'` line should be removed from the build.gradle file, if it was added
