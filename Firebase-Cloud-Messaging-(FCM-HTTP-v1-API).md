### Configuring your application for Push Notifications over Firebase Cloud Messaging

Firebase Cloud Messaging is a cross-platform cloud messaging service which allows Infobip to send Push Messages from the Infobip server to your users’ Android-powered devices. You will need to create and configure project at Firebase Console to enable Push Notifications for your Android applications.

1. Go to [Firebase Console](https://console.firebase.google.com/) and start creating new project.
<center><img src="images/FirebaseFlow_0.png" alt="Create new project"/></center>

2. Choose name for your new project, then press "Continue".
<center><img src="images/FirebaseFlow_1.png" alt="Choose name for your new project"/></center>

3. Choose your Google Analytics preferences and then press "Create Project". Analytics are not used in MM SDK.
<center><img src="images/FirebaseFlow_2.png" alt="Choose your Google Analytics preferences"/></center>

4. Once new project is created, add Firebase to your Android app by selecting Android icon on the overview screen.
<center><img src="images/FirebaseFlow_3.png" alt="Add Firebase to your Android app"/></center>

5. Enter package name of your Android application and press "Register app".
<center><img src="images/FirebaseFlow_4.png" alt="Enter Android project details"/></center>

6. Now your Android app is added to Firebase Console, you can download `google-services.json` file here.
<center><img src="images/FirebaseFlow_5.png" alt="Android app is added to Firebase Console"/></center>

7. Here you can select "Next". *This code is already integrated in SDK, no need for implementation.
<center><img src="images/FirebaseFlow_6.png" alt="This code is already integrated in SDK"/></center>

8. On this step you can select "Continue to Console", and you should be redirected to Firebase main Console screen. 
<center><img src="images/FirebaseFlow_7.png" alt="Redirect to Firebase main Console screen"/></center>

### Obtaining the Private Key JSON file for Infobip Mobile Application profile

1. On main Console screen, click on Android project you just created. 
<center><img src="images/FirebaseFlow_8.png" alt="Select created Android project"/></center>

2. When clicked, you will be prompted with "Settings" icon. Click on the icon.
<center><img src="images/FirebaseFlow_9.png" alt="Select on the Settings icon"/></center>

3. When project settings are opened, select "Service Accounts" from the tab menu and click on "Generate new private key" button
<center><img src="images/FirebaseFlow_10.png" alt="Click on Generate new private key button"/></center>

4. Confirm by clicking on "Generate key" button. The Private Key JSON file will be downloaded right away.
<center><img src="images/FirebaseFlow_11.png" alt="Click on Generate key button"/></center>

### Obtaining Firebase Cloud Messaging credentials for an existing Android project

If you already have your project set up in [Firebase Console](https://console.firebase.google.com/), then you can go directly to Cloud Messaging settings of your project and find Server API key there.
<center><img src="images/FirebaseConsoleMessagingCredentials.png" alt="Cloud Messaging credentials"/></center>

To download `google-services.json` file go to the General settings of your project
<center><img src="images/FirebaseConsoleGoogleServicesFile.png" alt="Cloud Messaging credentials"/></center>