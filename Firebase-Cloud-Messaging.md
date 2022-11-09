For `5.x` version - [Firebase Cloud Messaging 5.x](Firebase-Cloud-Messaging-5.x)

### Configuring your application for Push Notifications over Firebase Cloud Messaging

Firebase Cloud Messaging is a cross-platform cloud messaging service which allows Infobip to send Push Messages from the Infobip server to your users’ Android-powered devices. You will need to create and configure project at Firebase Console to enable Push Notifications for your Android applications.

1. Go to [Firebase Console](https://console.firebase.google.com/) and start creating new project.
<center><img src="images/FirebaseConsoleNewProject.png?raw=true" alt="Create new project"/></center>

2. Choose name for your new project and country/region, then press "Create project".
<center><img src="images/FirebaseConsoleProjectDetails.png?raw=true" alt="Enter project details"/></center>

3. Once new project is created, choose "Add Firebase to your Android app" on the overview screen.
<center><img src="images/FirebaseConsoleChooseAndroid.png?raw=true" alt="Choose Android"/></center>

4. Enter package name of your Android application and press "Register app".
<center><img src="images/FirebaseConsoleAndroidDetails.png?raw=true" alt="Enter Android project details"/></center>

5. Now your Android app is added to Firebase Console, you can download `google-services.json` file here.
<center><img src="images/FirebaseConsoleSkipNextSteps.png?raw=true" alt="Enter Android project details"/></center>

6. Next you need go to Cloud Messaging settings of your Firebase project and find Server API key.
<center><img src="images/FirebaseConsoleMessagingCredentials.png?raw=true" alt="Cloud Messaging credentials"/></center>

### Obtaining Firebase Cloud Messaging credentials for an existing project

If you already have your project set up in [Firebase Console](https://console.firebase.google.com/), then you can go directly to Cloud Messaging settings of your project and find Server API key there.
<center><img src="images/FirebaseConsoleMessagingCredentials.png?raw=true" alt="Cloud Messaging credentials"/></center>

To download `google-services.json` file go to the General settings of your project
<center><img src="images/FirebaseConsoleGoogleServicesFile.png?raw=true" alt="Cloud Messaging credentials"/></center>