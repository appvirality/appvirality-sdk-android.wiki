# Sending Android Push Notifications from AppVirality

This guide will show you how to configure an Android app to send and receive push notifications. If you are already using push notifications, you should be having user push registration ID which is required to send the push notification. Send the user push registration ID to AppVirality using the following code.

```java
AppviralityAPI.UserDetails.setInstance(getApplicationContext())
.setPushRegID("User-Push-Registration-ID")
.Update(); 
```



