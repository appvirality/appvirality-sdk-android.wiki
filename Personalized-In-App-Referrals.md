AppVirality SDK Integration Steps
=======================

<H3>Introduction:</H3>
AppVirality is a Plug and Play Growth Hacking Toolkit for Mobile Apps.

It helps app developers to identify and implement the right growth hack, within seconds & without any coding. We provide easy to integrate SDK's for various platforms that include Android & [iOS](https://github.com/appvirality/AppVirality-iOS-SDK).

AppVirality Android SDK supports from Android (API level 8) and higher.

Throughout the document, invitation sender will be called as "Referrer" and receiver will be called as "Friend".

<H4>STEP 1 - Getting Started:</H4>

This applies for Gradle based projects. Add the following dependency to your <b>build.gradle</b> file: 

```java
dependencies {

    compile 'com.appvirality:AppviralityUI:1.1.20+'

}
```

(or)

Please download the SDK source to customise the UI. 

##### Download SDK Source:

AppVirality SDK source for Android Studio can be downloaded from [here](https://github.com/appvirality/AppVirality-Android-SDK/archive/master.zip) , this includes test App.

<H4>STEP 2 - Set up your AppVirality Keys</H4>

1) Once you've registered with AppVirality.com and add a new app, you will be given an App key.

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/App-key-obtaining.jpg?raw=true)

2) Create a configuration file in the <b>assets</b> path of your project called <b>appvirality.properties</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/setup-av-keys.jpg?raw=true)

   Within this file, enter your AppVirality App key:
   
<pre><code>
#Appvirality App Key
appvirality.appkey = 02e1r5e99b94f56t69f42a32a00d2e7ff
</code></pre>

NOTE: Don't forget to replace the key "02e1r5e99b94f56t69f42a32a00d2e7ff" with your App Key.

<H4>STEP 3 - Configure your AndroidManifest.xml</H4>

Add the following lines to your AndroidManifest.xml within the 
<code>&lt;manifest...&gt;</code>

```java
<manifest..>
   <uses-sdk android:minSdkVersion="8" android:targetSdkVersion="19" />

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />  
    <!-- Optional permissions. GET_ACCOUNTS is used to pre-populate customer's email in form fields. -->
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <!-- Optional permissions. WRITE_EXTERNAL_STORAGE is used to improve the performance by storing campaign images. -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <application..>

  </application>

</manifest>
```
#### Adding Install Referrer Receiver

AppVirality Uses Google Install Referrer for attribution as a fallback, In addition to Device finger printing.

Add the following code block if you don't have <b>INSTALL_REFERRER</b> in your manifest file Application Tag.

```java
<receiver android:name="com.appvirality.android.AppviralityInstallReferrerReceiver" android:exported="true">
   			<intent-filter>
       			<action android:name="com.android.vending.INSTALL_REFERRER" />
   			</intent-filter>
		</receiver>
```
(or)

If you already have <b>INSTALL_REFERRER</b> broadcast receiver, use following code block in your onReceive method:

```java
public class AppviralityInstallReferrerReceiver extends BroadcastReceiver {
	@Override
	public void onReceive(Context context, Intent intent) {
		String referrer = intent.getStringExtra("referrer");
		AppviralityAPI.setBroadcastReferrerString(context, referrer);
	}
}
```
(or)

<b>NOTE:</b> If you have multiple install receiver in your App, please go through the documentation [here](https://github.com/appvirality/appvirality-sdk-android/wiki/Using-Multiple-Android-Install-Referrers). 

<H4>STEP 4 - Initialising the AppVirality SDK</H4>

#### 1) <b>IMP: Before start using AppVirality features, initialize the AppVirality SDK by calling <b>AppviralityAPI.init</b> in <b>onCreate()</b> method of your application Splash Activity class.  </b>

  (preferably in your Splash Activity or Main Activity, so that your campaigns will be ready in the background by the time your app gets loaded. This ensures smooth user experience). This method will initialize the process of getting campaigns from server asynchronously, without effecting the user experience.

```java
AppviralityAPI.init(getApplicationContext());
```

NOTE: For better user experience, please call this method in very first page i.e. before showing your app initial screen. This will not effect your app launch time since the initialization process takes place in background.

NOTE: For security reasons, you may want to update details such as <b>user information</b> & <b>user conversion events(like signup/Transaction events)</b> from backend server with the help of API. Userkey is required to perform such operations using API. You can obtain userkey with the help of [init callback](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-Init-Callback) 

#### 2) <b>Set User Details:</b>

Set user identity to recognize the user same as your backend system. Also, it is required to personalize the referral messages and welcome screen, which will be shown to new users upon app installation. (Friends shall be able to see the referrer's name and profile picture to increases conversion). We will also pass these user details through web-hooks to notify you on successful referral or conversion(install,signup or transaction..etc.)

```java
AppviralityAPI.UserDetails.setInstance(getApplicationContext())
                .setUserEmail("emailid")
                .setUserName("name")
                .setUseridInStore("storeId")
                .setProfileImage("userProfileUrl")
                .setCountry("Country")
                .setState("State")
                .setCity("City")
                //.isExistingUser(false)
                //.setPushRegID("User-Push-Registration-ID")
		.Update(new AppviralityAPI.UpdateUserDetailsListner() {		
			@Override
			public void onSuccess(boolean isSuccess) {
				Log.i("AppViralitySDK","Update UserDetails Status : " + isSuccess);
			}
		});
```
* <b>setUserEmail</b> —  email of the user.
* <b>setUserName</b> — First Name of the user, required to personalize the referral messages.
* <b>setUseridInStore</b> — ID of the user in your App(helps to identify users on dashboard as you do in your app).
* <b>setProfileImage</b> — User profile picture URL, required to personalize the referral messages. 
* <b>isExistingUser</b> — Set this as True, if you identify the user as existing user(this is useful if you don't want to reward existing users).

###### Set "isExistingUser" property only on first App launch i.e. only once. On subsequent launches please don't set this property. At any point of time if you set this property to "True" all the existing user rewards will be set to "Rejected" state and also stops reward on future events. Request to use this property carefully.

* <b>setPushRegID</b> — Unique id assigned to the device by your Push Notification Service. Providing this helps AppVirality in sending Push Notifications to Users. Please find the help to [Configure Push Notifications](https://github.com/appvirality/appvirality-sdk-android/wiki/Android-Push-Notification-Configuration) using GCM.

<b>NOTE:</b> Please update user details before sending any conversion event. This will ensure that the correct user details will be used to send reward notification.Upon successful conversion, web-hook will get fired with the provide user details.

<H4>STEP 5 - Launching Growth Hack</H4>

In-App referral growth hack can be launched in 4 different ways. You can use any / all of these 3 options to launch the growth hack.

#### Option 1 - Launch from custom button i.e from "Invite Friends" or "Refer & Earn" button on your App menu

###### Show Custom Button(i.e. "Refer & Earn" button) only on Campaign availability

You can use the following method if you want to show some label or message bar, only if there is any campaign available for the user."CampaignReadyListner" will get called irrespective of campaign availability but if campaign is not available the "onCampaignReady" shall receive "null". This is mainly useful when you want to have some control over the "Invite" or "Share" button visibility.

Use below code block in onCreate of your Activity, this will get the campaign details configured on AppVirality Dashboard.

```java
AppviralityAPI.setCampaignHandler(this, AppviralityAPI.GH.Word_of_Mouth,
 new AppviralityAPI.CampaignReadyListner() {
@Override
public void onCampaignReady(CampaignDetails campaignDetails) {
//campaignDetails will be null if there is no active campaigns.
if(campaignDetails != null) {
//Here you can set your custom button/label visibility
//findViewById(R.id.btnInviteFriend).setVisibility(View.VISIBLE);
//Get the user referralCode
  String myReferralCode =campaignDetails.Shortcode;
// Now campaign details are ready, pass details to the handler
CampaignHandler.setCampaignDetails(campaignDetails);
}
}
});
```
Launch the GrowthHack by calling the below code block on "btnInviteFriend" button click:

```java
// Launch on btnInviteFriend click event
CampaignHandler.showGrowthHack(Home.this, CampaignHandler.getCampiagnDetails());

```
Tip: Let the App users know about referral program by showing mini notification or some banner to achieve great results.

#### Option 2 - Launch the GrowthHack Screen directly by add the following line in custom button click event.
```java
AppviralityUI.showGrowthHack(MainActivity.this, AppviralityUI.GH.Word_of_Mouth);
```

NOTE: This method will check for growth hack campaigns and launches the selected growth hack by showing the loading spinner.

###### Clean Up

Now , Little clean up. Call <b>AppviralityUI.onStop()</b> in your Activity <b>onStop()</b> method. this is required if you are using <b>AppviralityUI.showGrowthHack</b> 
```java
@Override
	protected void onPause() {
	    super.onPause();
	    AppviralityUI.onStop();
	}
```

<h5>Option 3 - Mini notification</h5>

You can launch the GrowthHack from Mini notification. Just add the following line in the activity in which you want to show the mini notification. You can configure the Mini notification style and message from your AppVirality Dashboard. You can control the visibility of this mini notification from dashboard.(i.e. By setting launch conditions like after how many app launches you want to show the notification or after how many days of first install you want to show the notification).

```java
AppviralityUI.showLaunchBar(this, AppviralityUI.GH.Word_of_Mouth);
```

<h5>Option 4 - Launch GrowthHack from Popup</h5>

You can launch the GrowthHack from popup dialog. You can configure the popup dialog message and style from AppVirality Dashboard and you need not update your app every time you make the modifications. 
```java
AppviralityUI.showLaunchPopup(this, AppviralityUI.GH.Word_of_Mouth);
```

###### Clean Up:

Now , Little clean up. Call <b>AppviralityAPI.onStop()</b> in your Activity <b>onStop()</b> method. this is required only if you are using "Option-3" or "Option-4".
```java
@Override
	protected void onStop() {
		super.onStop();
		AppviralityAPI.onStop();
	}
```

<H4>STEP 6 - Register Events</H4>

Registering Events are very important to reward your participants (Referrer/Friend) in case of a successful event. Also to calculate the LTV of participant (Referrer/Friend), Tip: Identify top influencer's and make most of their network.

<H5>Signup Event: </H5>
Please add the following code block after successful Signup i.e. in your Singup button click event

```java
AppviralityAPI.saveConversionEvent("Signup", null, null);
```

(or)

If you want to show reward toast message on signup, you can send the signup conversion event as following:

```java
AppviralityAPI.claimRewardOnSignUp(getApplicationContext(), new AppviralityAPI.RewardClaimed() {    
		     @Override
		     public void OnResponse(boolean isRewarded, String message) {
		    	  if(isRewarded)
		    	  {
		    		  Toast.makeText(getApplicationContext(), "You will receive the reward shortly, please check your email.", Toast.LENGTH_LONG).show();
		    	  }
		    	  else
		    	  {
		    		  Toast.makeText(getApplicationContext(), "Sorry..! Reward is only for new users, But you can earn by referring your friends." , Toast.LENGTH_LONG).show();
		    	  }

		     }
		    });
```

<H5>Transaction Event: </H5>
Please add the following code block after successful transaction

```java
AppviralityAPI.saveConversionEvent("Transaction", String transactionValue, String transactionUnit, JSONObject extraInfo);
```

NOTE: "extraInfo" is useful if you want to save OrderID or any other order related information.

<b>Example: </b>
```java
JSONObject extraInfo = new JSONObject();
extraInfo.put("OrderID", "465");
extraInfo.put("Ordernote", "CashonDelivery");
AppviralityAPI.saveConversionEvent("Transaction", "40", "$", extraInfo);
```

<H5>Custom Event: </H5>
Please add the following code block after successful completion of your Custom Event
<pre><code>
AppviralityAPI.saveConversionEvent("YOUR-CUSTOM-EVENT-NAME", null, null);
</code></pre>

Some example event that you want to track and reward users are:

"Finished_Level_5"<br>
"Clicked_Reorder"<br>
"Completed_Purchase"

<H4>STEP 7 - [Optional] Call Backs on Referrer/Friend Reward</H4>

You will receive call backs on successful conversion(i.e. on successful referral). please follow the integration steps given below to receive the Client-Side(In App) or Server-Side(Webhook) call backs.

This is required if you want to reward the users with in-store credits or Custom Reward.(AppVirality will only handle the coupon distribution and other than coupons, you need to handle the reward distribution).

[Referrer/Friend Rewards and Conversion Notifications](https://github.com/appvirality/appvirality-sdk-android/wiki/Reward-Notifications)


<b>Proguard Configuration:</b>
If you use proguard with your application, there are a set of rules that you will need to include to get AppVirality to work. AppVirality will not function correctly if proguard obfuscates its classes.

```java
-keep class com.appvirality.** { *; }
-dontwarn com.appvirality.**
```

<H4>Finished Integration</H4>

Congratulations!
You have successfully completed the "Personalized-Referral" GrowthHack integration process. 

<H4>Whats Next</H4>

Sitback and watch AppVirality in action by creating the campaigns from <a href="http://growth.appvirality.com/dashboard">AppVirality Dashboard.</a>

<H4>Testing Referral Program</H4>

[How to Add Test Devices & Test Referral Program](https://github.com/appvirality/appvirality-sdk-android/wiki/Testing-Your-Referral-Programs)

<H3>Need more Customization:</H3>

Please have a look at our [Wiki page](https://github.com/appvirality/appvirality-sdk-android/wiki)

1. [Getting Started With AppVirality Android SDK Integration](https://github.com/appvirality/appvirality-sdk-android#integrating-appvirality-into-your-app)
2. [AppVirality API for referral Growth Hack](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-API)
3. [How to Add Test Devices & Test Referral Program](https://github.com/appvirality/appvirality-sdk-android/wiki/Testing-Your-Referral-Programs)
4. [Using Custom Domain](https://github.com/appvirality/appvirality-sdk-android/wiki/Using-Custom-Domain)
5. [Init Callback | hasReferrer | getUserKey](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-Init-Callback)
6. [Using Referral Code & Referral Link](https://github.com/appvirality/appvirality-sdk-android/wiki/Referral-program-with-Referral-code-&-Link)
7. [Optional] [Exclude Premium Users](https://github.com/appvirality/appvirality-sdk-android/wiki/Exclude-Premium-Users)
8. [Optional] [Dynamic Share Message](https://github.com/appvirality/appvirality-sdk-android/wiki/Dynamic-Share-Message)
9. [Optional] [Remind Later Settings](https://github.com/appvirality/appvirality-sdk-android/wiki/Remind-Later-Settings)
10. [Optional] [To Whom and When to Show Growth Hack](https://github.com/appvirality/appvirality-sdk-android/wiki/To-Whom-and-When-to-Show-Growth-Hack)
11. [Optional] [Reward Notifications or Web-hook Configuration](https://github.com/appvirality/appvirality-sdk-android/wiki/Reward-Notifications)
12. [Optional] [Android Push Notification Configuration](https://github.com/appvirality/appvirality-sdk-android/wiki/Android-Push-Notification-Configuration)
13. [Optional] [Personalized Welcome Screen](https://github.com/appvirality/appvirality-sdk-android/wiki/Personalized-Welcome-Screen)
14. [Referral Program on Apps having Login and Logout](https://github.com/appvirality/appvirality-sdk-android/wiki/Referral-Program-on-Apps-having-LogOut-&-LogIn)