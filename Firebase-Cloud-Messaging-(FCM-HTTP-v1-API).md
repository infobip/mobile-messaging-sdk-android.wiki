<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Configuring your application for Push Notifications over Firebase Cloud Messaging](#configuring-your-application-for-push-notifications-over-firebase-cloud-messaging)
- [Obtaining the Private Key JSON file for Infobip Mobile Application profile](#obtaining-the-private-key-json-file-for-infobip-mobile-application-profile)
- [Obtaining Firebase Cloud Messaging credentials for an existing Android project](#obtaining-firebase-cloud-messaging-credentials-for-an-existing-android-project)

<!-- TOC end -->

## Configuring your application for Push Notifications over Firebase Cloud Messaging

Firebase Cloud Messaging is a cross-platform cloud messaging service which allows Infobip to send Push Messages from the Infobip server to your users’ Android-powered devices. You will need to create and configure project at Firebase Console to enable Push Notifications for your Android applications.

1. Go to [Firebase Console](https://console.firebase.google.com/) and start creating new project.
<img src="images/fcmapiv1/FirebaseFlow_0.png" alt="Create new project" width="700"/>

2. Choose name for your new project, then press "Continue".
<img src="images/fcmapiv1/FirebaseFlow_1.png" alt="Choose name for your new project" width="700"/>

3. Choose your Google Analytics preferences and then press "Create Project". Analytics are not used in MM SDK.
<img src="images/fcmapiv1/FirebaseFlow_2.png" alt="Choose your Google Analytics preferences" width="700"/>

4. Once new project is created, add Firebase to your Android app by selecting Android icon on the overview screen.
<img src="images/fcmapiv1/FirebaseFlow_3.png" alt="Add Firebase to your Android app" width="700"/>

5. Enter package name of your Android application and press "Register app".
<img src="images/fcmapiv1/FirebaseFlow_4.png" alt="Enter Android project details" width="700"/>

6. Now your Android app is added to Firebase Console, you can download `google-services.json` file here.
<img src="images/fcmapiv1/FirebaseFlow_5.png" alt="Android app is added to Firebase Console" width="700"/>

7. Here you can select "Next". *This code is already integrated in SDK, no need for implementation.
<img src="images/fcmapiv1/FirebaseFlow_6.png" alt="This code is already integrated in SDK" width="700"/>

8. On this step you can select "Continue to Console", and you should be redirected to Firebase main Console screen. 
<img src="images/fcmapiv1/FirebaseFlow_7.png" alt="Redirect to Firebase main Console screen" width="700"/>

## Obtaining the Private Key JSON file for Infobip Mobile Application profile

1. On main Console screen, click on Android project you just created. 
<img src="images/fcmapiv1/FirebaseFlow_8.png" alt="Select created Android project" width="700"/>

2. When clicked, you will be prompted with "Settings" icon. Click on the icon.
<img src="images/fcmapiv1/FirebaseFlow_9.png" alt="Select on the Settings icon" width="700"/>

3. When project settings are opened, select "Service Accounts" from the tab menu and click on "Generate new private key" button
<img src="images/fcmapiv1/FirebaseFlow_10.png" alt="Click on Generate new private key button" width="700"/>

4. Confirm by clicking on "Generate key" button. The Private Key JSON file will be downloaded right away.
<img src="images/fcmapiv1/FirebaseFlow_11.png" alt="Click on Generate key button" width="700"/>

## Obtaining Firebase Cloud Messaging credentials for an existing Android project

To download `google-services.json` file go to the General settings of your project
<img src="images/FirebaseConsoleGoogleServicesFile.png" alt="Cloud Messaging credentials" width="700"/>
