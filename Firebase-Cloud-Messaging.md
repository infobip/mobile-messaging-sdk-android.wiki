***

**This documentation refers to the legacy FCM API which was deprecated on June 20, 2023 and will be [removed by Google in June 2024](https://firebase.google.com/docs/cloud-messaging/migrate-v1). For newer FCM HTTP API v1 see [this document](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging-(FCM-HTTP-v1-API)).**

***

This document applies to Firebase Cloud Messaging version 6. For FCM version 5.x see this documentation: [Firebase Cloud Messaging 5.x](Firebase-Cloud-Messaging-5.x)

### Configuring your application for Push Notifications over Firebase Cloud Messaging

Firebase Cloud Messaging is a cross-platform cloud messaging service which allows Infobip to send Push Messages from the Infobip server to your users’ Android-powered devices. You will need to create and configure a project in the Firebase Console to enable Push Notifications for your Android applications.

1. Go to [Firebase Console](https://console.firebase.google.com/) and start creating a new project.
<center><img src="images/FirebaseFlow_0.png" alt="Create new project"/></center>

2. Choose the name of your new project, then press "Continue".
<center><img src="images/FirebaseFlow_1.png" alt="Choose the name of your new project"/></center>

3. Choose your Google Analytics preferences and then press "Create Project". Analytics are not used in MM SDK.
<center><img src="images/FirebaseFlow_2.png" alt="Choose your Google Analytics preferences"/></center>

4. After the new project is created, add Firebase to your Android app by selecting the Android icon on the overview screen.
<center><img src="images/FirebaseFlow_3.png" alt="Add Firebase to your Android app"/></center>

5. Enter the package name of your Android application and press "Register app".
<center><img src="images/FirebaseFlow_4.png" alt="Enter Android project details"/></center>

6. Now your Android app is added to Firebase Console, you can download the `google-services.json` file here.
<center><img src="images/FirebaseFlow_5.png" alt="Android app is added to the Firebase Console"/></center>

7. Here you can select "Next". *This code is already integrated in the SDK, no need for implementation.
<center><img src="images/FirebaseFlow_6.png" alt="This code is already integrated in the SDK"/></center>

8. At this step you can select "Continue to Console", and you should be redirected to the main Firebase Console screen. 
<center><img src="images/FirebaseFlow_7.png" alt="Redirect to the main Firebase Console screen"/></center>

9. On the main Console screen, click on the Android project you just created. 
<center><img src="images/FirebaseFlow_8.png" alt="Select created Android project"/></center>

10. Once clicked, you will be presented with the "Settings" icon. Click on the icon.
<center><img src="images/FirebaseFlow_9.png" alt="Select the Settings icon"/></center>

11. When project settings are opened, select "Cloud Messaging" from the tab menu.
<center><img src="images/FirebaseFlow_10.png" alt="Select Cloud Messaging"/></center>

12. To enable the Cloud Messaging API, select three-dot menu. 
<center><img src="images/FirebaseFlow_11.png" alt="Select three-dot menu"/></center>

13. When clicked, you will be prompted to: "Manage API in Google Cloud Console". Select that option.
<center><img src="images/FirebaseFlow_12.png" alt="Manage API in Google Cloud Console"/></center>

14. When Google Cloud Console is opened, you should select "Enable" for your project. Once the Messaging API is enabled, you can go back to the Settings tab of your Firebase project. Refresh the screen to retrieve the keys.
<center><img src="images/FirebaseFlow_13.png" alt="Select Enable for your project"/></center>

15. Next, you to need go to the Cloud Messaging settings of your Firebase project and find the Server API key.
<center><img src="images/FirebaseFlow_14.png" alt="Find the Server API key"/></center>

### Obtaining Firebase Cloud Messaging credentials for an existing project

If you already have your project set up in the [Firebase Console](https://console.firebase.google.com/), then you can go directly to you project's Cloud Messaging settings and find the Server API key there.
<center><img src="images/FirebaseConsoleMessagingCredentials.png" alt="Cloud Messaging credentials"/></center>

To download the `google-services.json` file, go to your project's General settings.
<center><img src="images/FirebaseConsoleGoogleServicesFile.png" alt="Cloud Messaging credentials"/></center>