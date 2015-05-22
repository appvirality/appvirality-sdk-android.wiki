# Sending Android Push Notifications from AppVirality

This guide will show you how to configure an Android app to send and receive push notifications. If you are already using push notifications, you should be having user push registration ID which is required to send the push notification. Send the user push registration ID to AppVirality using the following code.

```java
AppviralityAPI.UserDetails.setInstance(getApplicationContext())
.setPushRegID("User-Push-Registration-ID")
.Update(); 
```
If you are not already using the Android push notifications, please follow these steps to set up your App ready to receive and send push notifications.

### Enabling Google Cloud Messaging in your Google API Console

####  turn on the Google Cloud Messaging Services

To start with, turn on the Google Cloud Messaging Services from [Google's API Console Page](https://console.developers.google.com)

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/create-project_with_border.jpg?raw=true "Create Project")

Click on "Create Project" to create new project.Once you have created a new project (or if you already have an existing project), you will be taken to the console's dashboard. Take note of the project number near the top of the page. This 12 digit number will be your Google Sender ID, which you will need to use in your code to register your application for push notifications.

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/create-project2.jpg?raw=true "Create Project")

