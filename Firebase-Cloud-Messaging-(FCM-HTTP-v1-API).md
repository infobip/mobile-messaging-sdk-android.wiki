- [Configuring your application for Push Notifications over Firebase Cloud Messaging](#configuring-your-application-for-push-notifications-over-firebase-cloud-messaging)
- [Obtaining the Private Key JSON file for Infobip Mobile Application profile](#obtaining-the-private-key-json-file-for-infobip-mobile-application-profile)
- [Obtaining Firebase Cloud Messaging credentials for an existing Android project](#obtaining-firebase-cloud-messaging-credentials-for-an-existing-android-project)

---

## Configuring your application for Push Notifications over Firebase Cloud Messaging

Firebase Cloud Messaging is a cross-platform cloud messaging service which allows Infobip to send Push Messages from the Infobip server to your users’ Android-powered devices. You will need to create and configure a project in the Firebase Console to enable Push Notifications for your Android applications.

1. Go to [Firebase Console](https://console.firebase.google.com/) and start creating a new project.
<img src="images/fcmapiv1/FirebaseFlow_0.png" alt="Create new project" width="700"/>

2. Choose the name of your new project, then press "Continue".
<img src="images/fcmapiv1/FirebaseFlow_1.png" alt="Choose name for your new project" width="700"/>

3. Choose your Google Analytics preferences and then press "Create Project". Analytics are not used in MM SDK.
<img src="images/fcmapiv1/FirebaseFlow_2.png" alt="Choose your Google Analytics preferences" width="700"/>

4. After the new project is created, add Firebase to your Android app by selecting the Android icon on the overview screen.
<img src="images/fcmapiv1/FirebaseFlow_3.png" alt="Add Firebase to your Android app" width="700"/>

5. Enter the package name of your Android application and press "Register app".
<img src="images/fcmapiv1/FirebaseFlow_4.png" alt="Enter Android project details" width="700"/>

6. Now your Android app is added to Firebase Console, you can download the `google-services.json` file here.
<img src="images/fcmapiv1/FirebaseFlow_5.png" alt="Android app is added to the Firebase Console" width="700"/>

7. Here you can select "Next". *This code is already integrated in the SDK, no need for implementation.
<img src="images/fcmapiv1/FirebaseFlow_6.png" alt="This code is already integrated in the SDK" width="700"/>

8. At this step you can select "Continue to Console", and you should be redirected to the main Firebase Console screen.
<img src="images/fcmapiv1/FirebaseFlow_7.png" alt="Redirect to the Firebase main Console screen" width="700"/>

---

## Obtaining the Private Key JSON file for Infobip Mobile Application profile

1. On the main Console screen, click on the Android project you just created.
<img src="images/fcmapiv1/FirebaseFlow_8.png" alt="Select created Android project" width="700"/>

2. Once clicked, you will be presented with the "Settings" icon. Click on the icon.
<img src="images/fcmapiv1/FirebaseFlow_9.png" alt="Select on the Settings icon" width="700"/>

3. When project settings are opened, select "Service Accounts" from the tab menu and click on the "Generate new private key" button.
<img src="images/fcmapiv1/FirebaseFlow_10.png" alt="Click on the Generate new private key button" width="700"/>

4. Confirm by clicking the "Generate key" button. The Private Key JSON file will be downloaded immediately.
<img src="images/fcmapiv1/FirebaseFlow_11.png" alt="Click the Generate key button" width="700"/>

---

## Obtaining Firebase Cloud Messaging credentials for an existing Android project

To download the `google-services.json` file, go to your project's General settings.
<img src="images/FirebaseConsoleGoogleServicesFile.png" alt="Cloud Messaging credentials" width="700"/>
