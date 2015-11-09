AppVirality SDK Integration Steps
=======================

<H3>Introduction:</H3>
AppVirality is a Plug and Play Growth Hacking Toolkit for Mobile Apps.

It helps app developers to identify and implement the right growth hacks, within seconds, without any coding. We provide easy to integrate SDK's for various platforms that include Android, iOS and Windows Phone.

AppVirality Android SDK supports from Android (API level 8) and higher.

Throughout the document, invitation sender will be called as "Referrer" and receiver will be called as "Friend".

# Using Gradle

This applies for Gradle based projects. Add the following dependency to your <b>build.gradle</b> file: 

```java
dependencies {

    compile 'com.appvirality:AppviralityUI:1.1.17+'

}
```

##### Download SDK:
AppVirality SDK source for Android Studio can be downloaded from [here](https://github.com/appvirality/AppVirality-Android-SDK/archive/master.zip) , this includes test App.

NOTE: Please Continue integration steps from [STEP 4](https://github.com/appvirality/appvirality-sdk-android/wiki/Personalized-In-App-Referrals#step-4---set-up-your-appvirality-keys)

# Using Eclipse

<H4>STEP 1 - Getting Started:</H4>

##### Download SDK:
1) Download the latest AppVirality SDK from [here](https://github.com/appvirality/AppVirality-Android-SDK/archive/master.zip) and unzip the archive into your workspace.

2) We have provided the SDK in the form of a <b>Library Project</b>. Simply import the project <b>AppViralityUI</b> using the option 

<b>File -> Import -> Existing Android Code into Workspace</b>

NOTE: If your IDE complains that the project already exists, select the 'Copy projects into workspace' option while importing the library.

<H4>STEP 2 - Adding AppVirality Library Project Reference to your application project</H4>

1) Right click on your project and select Properties.

2) Add the <b>AppViralityUI</b> Android library project to your application project.

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/pr_Addreference.jpg?raw=true "Add AppViralityUI Library Project to your Application")

<H4>STEP 3 - Configure Your Application Project Properties</H4>

1) Open the file named <b>project.properties</b> under your application project.

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/pr-ProjectProperties1_with_border.jpg?raw=true "Add AppViralityUI Library Project to your Application")

2) Add the property <b>manifestmerger.enabled=true</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/pr-ProjectProperties2_with_border.jpg?raw=true "Add AppViralityUI Library Project to your Application")

<H4>STEP 4 - Set up your AppVirality Keys</H4>

1) Once you've registered with Appvirality.com and add a new app, you will be given an App key.

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/App-key-obtaining.jpg?raw=true)

2) Create a configuration file in the <b>assets</b> path of your project called <b>appvirality.properties</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/setup-av-keys.jpg?raw=true)

   Within this file, enter your AppVirality App key:
   
<pre><code>
#Appvirality App Key
appvirality.appkey = 02e1r5e99b94f56t69f42a32a00d2e7ff
</code></pre>

NOTE: Don't forget to replace the key "02e1r5e99b94f56t69f42a32a00d2e7ff" with your App Key.

<H4>STEP 5 - Configure your AndroidManifest.xml</H4>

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

Add the following code block in your manifest file Application Tag.

```java
<receiver android:name="com.appvirality.android.AppviralityInstallReferrerReceiver" android:exported="true">
   			<intent-filter>
       			<action android:name="com.android.vending.INSTALL_REFERRER" />
   			</intent-filter>
		</receiver>
```
NOTE: If you want to have multiple install receiver in your App, please go through the documentation [here](https://github.com/appvirality/appvirality-sdk-android/wiki/Using-Multiple-Android-Install-Referrers). 
<H4>STEP 6 - Initializing the Appvirality SDK</H4>

1) IMP: Before start using AppVirality features, Initialize the AppVirality SDK by calling <b>AppviralityAPI.init</b> in <b>onCreate()</b> method of your application Splash Activity class.  
  (preferably in your Splash Activity or Main Activity, so that your campaigns will be ready in the background by the time your app gets loaded. This ensures smooth user experience). This method will initialize the process of getting campaigns from server asynchronously, without effecting the user experience.

```java
AppviralityAPI.init(getApplicationContext());
```


Use the following block to get the userkey and hasReferrer values

```java
 AppviralityAPI.getInstance(getApplicationContext(), new AppviralityAPI.UserInstance() {
            @Override
            public void onInstance(AppviralityAPI instance) {
                String userkey = instance.getUserKey();
                boolean isReferrer = instance.hasReferrer();
            }
        });
```

NOTE: For better user experience, please call this method in very first page i.e. before showing your app initial screen. This will not effect your app launch time since the initialization process takes place in background.

#### 2) <b>Identify User:</b>

Set user identity to recognize the user same as your back end system. It is required to personalize the referral messages and welcome screen, which will be shown to new users upon app installation. (Friends shall be able to see the referrer's name and profile picture, which increases conversions). We will also pass these user details through web-hooks to notify you on successful referral or conversion(install,signup or transaction..etc.)

```java
AppviralityAPI.UserDetails.setInstance(getApplicationContext())
.setUserEmail("emailid")
.setUserName("name")
.setUseridInStore("storeId")
.setProfileImage("userProfileUrl")
.setCountry("Country")
.setState("State")
.setCity("City")
.isExistingUser(false)
.setPushRegID("User-Push-Registration-ID")
.Update();

```

(OR)

```java
AppviralityAPI.UserDetails.setInstance(getApplicationContext())
		.setUserEmail("test@gmail.com")
		.isExistingUser(false)
		.Update(new AppviralityAPI.UpdateUserDetailsListner() {		
			@Override
			public void onSuccess(boolean isSuccess) {
				Log.i("AppViralitySDK","Update UserDetails Status : " + isSuccess);
			}
		});
```
Use above callback method if you are looking for updateuserDetails response.



* <b>setUserEmail</b> —  email of the user.
* <b>setUserName</b> — First Name of the user, required to personalize the referral messages.
* <b>setUseridInStore</b> — ID of the user in your App(helps to identify users on dashboard as you do in your app).
* <b>setProfileImage</b> — User profile picture URL, required to personalize the referral messages. 
* <b>isExistingUser</b> — Set this as True, if you identify the user as existing user(this is useful if you don't want to reward existing users).

<b> NOTE: Set "isExistingUser" property only on first App launch i.e. only once. On subsequent launches please don't set this property. At any point of time if you set this property to "True" all the existing user rewards will be set to "Rejected" state.Hence please use this property carefully.</b>

* <b>setPushRegID</b> — Provide user push registration id, if you have already registered for push notifications with GCM. If don't have the push registration id you can use "com.appvirality.GCMRegistration.registerGCM(getApplicationContext())" to register now, this method will obtain the push registration id and also updates Appvirality with the details required to send the push notification.

NOTE: Please update user details before sending any conversion events. This will ensure that the correct user email will be used to send reward notification.

<H4>STEP 7 - [Optional] Personalized Welcome Screen</H4>

Personalized welcome screen will be shown to new users (Friend / receiver). You can have a welcome message that includes referrer photograph, reward amount and claim options (such as SignUp or Email Gating etc). By default AppVirality generates a compelling welcome message, based on your campaign configuration settings on Dashboard. You can change this default welcome message any time in your AppVirality dashboard(i.e Left side menu > Landing Pages > textbox under the label "Welcome Intent Configuration Message").

```java
AppviralityUI.showWelcomeScreen(MyActivity.this);
```

NOTE: Replace "MyActivity" with your Activity Class Name.

<b>Example:</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/welcome-activity.jpg?raw=true)
<H4>STEP 8 - Launching Growth Hack</H4>

In-App referral growth hack can be launched in 3 different ways. You can use any / all of these 3 options to launch the growth hack.

<h5>Option 1 - Launch from custom button i.e from "Invite Friends" or "Refer & Earn" button on your App menu</h5>

Add the following line in your custom button click to launch the GrowthHack.
```java
AppviralityUI.showGrowthHack(MainActivity.this, AppviralityUI.GH.Word_of_Mouth);
```

NOTE: This method will check for growth hack campaigns and launches the selected growth hack by showing the loading spinner.

#### Clean Up

Now , Little clean up. Call <b>AppviralityUI.onStop()</b> in your Activity <b>onStop()</b> method. this is required if you are using <b>AppviralityUI.showGrowthHack</b> 
```java
@Override
	protected void onPause() {
	    super.onPause();
	    AppviralityUI.onStop();
	}
```

[OR]

###### Show Custom Button(i.e. "Refer & Earn" button) only on Campaign availability

You can use the following method if you want to show some label or message bar, only if there is any campaign available for the user."CampaignReadyListner" will get irrespective of campaign availability but if campaign is not available the "onCampaignReady" shall receive "null". This is mainly useful when you want to have some control over the "Invite" or "Share" button visibility.

```java
AppviralityAPI.setCampaignHandler(this, AppviralityAPI.GH.Word_of_Mouth,
 new AppviralityAPI.CampaignReadyListner() {
@Override
public void onCampaignReady(CampaignDetails campaignDetails) {
//campaignDetails will be null if there is no active campaigns.
if(campaignDetails != null) {
//Here you can set your custom button/label visibility
//findViewById(R.id.btnInviteFriend).setVisibility(View.VISIBLE);

// Now campaign details are ready, pass details to the handler
CampaignHandler.setCampaignDetails(campaignDetails);

// Launch the Growth Hack directly or you can launch on btnInviteFriend click event
CampaignHandler.showGrowthHack(Home.this, CampaignHandler.getCampiagnDetails());
}
}
});
```

Tip: Let the App users know about referral program by showing mini notification or some banner to achieve great results.

<b>Example:</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/personalized-referrals.jpg?raw=true)

<h5>Option 2 - Mini notification</h5>

You can launch the GrowthHack from Mini notification. Just add the following line in the activity in which you want to show the mini notification. You can configure the Mini notification style and message from your AppVirality Dashboard. You can control the visibility of this mini notification from dashboard.(i.e. By setting launch conditions like after how many app launches you want to show the notification or after how many days of first install you want to show the notification).

```java
AppviralityUI.showLaunchBar(this, AppviralityUI.GH.Word_of_Mouth);
```

<h5>Option 3 - Launch GrowthHack from Popup</h5>

You can launch the GrowthHack from popup dialog. You can configure the popup dialog message and style from AppVirality Dashboard and you need not update your app every time you make the modifications. 
```java
AppviralityUI.showLaunchPopup(this, AppviralityUI.GH.Word_of_Mouth);
```

<b>Clean Up:</b>

Now , Little clean up. Call <b>AppviralityAPI.onStop()</b> in your Activity <b>onStop()</b> method. this is required only if you are using "Option-2" or "Option-3" in<b> STEP-8</b>
```java
@Override
	protected void onStop() {
		super.onStop();
		AppviralityAPI.onStop();
	}
```

<H4>STEP 9 - [Optional] Call Backs on Referrer/Friend Reward</H4>

You will receive call backs on successful conversion(i.e. on successful referral). please follow the integration steps given below to receive the Client-Side(In App) or Server-Side(Webhook) call backs.

This is required if you want to reward the users with in-store credits or Custom Reward.(AppVirality will only handle the coupon distribution and other than coupons, you need to handle the reward distribution).

[Referrer/Friend Rewards and Conversion Notifications](https://github.com/appvirality/appvirality-sdk-android/wiki/Reward-Notifications)


<H4>STEP 10 - Register Events</H4>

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


<b>Proguard Configuration:</b>
If you use proguard with your application, there are a set of rules that you will need to include to get Appvirality to work. Appvirality will not function correctly if proguard obfuscates its classes.

```java
-keep class com.appvirality.** { *; }
-dontwarn com.appvirality.**
```

<H4>Finished Integration</H4>

Congratulations!
You have successfully completed the "Personalized-Referral" GrowthHack integration process. 

<H4>Whats Next</H4>

Sitback and watch Appvirality in action by creating the campaigns from <a href="http://growth.appvirality.com/dashboard">Appvirality Dashboard.</a>

<H3>Need more Customization:</H3>

Please have a look at our [Wiki page](https://github.com/appvirality/appvirality-sdk-android/wiki)

1. [Getting Started With Appvirality Android SDK Integration](https://github.com/appvirality/appvirality-sdk-android#integrating-appvirality-into-your-app)
2. [AppVirality API for referral Growth Hack](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-API)
3. [How to Add Test Devices & Test Referral Program](https://github.com/appvirality/appvirality-sdk-android/wiki/Testing-Your-Referral-Programs)
4. [Init Callback | hasReferrer | getUserKey](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-Init-Callback)
5. [Optional] [Exclude Premium Users](https://github.com/appvirality/appvirality-sdk-android/wiki/Exclude-Premium-Users)
6. [Optional] [Dynamic Share Message](https://github.com/appvirality/appvirality-sdk-android/wiki/Dynamic-Share-Message)
7. [Optional] [Remind Later Settings](https://github.com/appvirality/appvirality-sdk-android/wiki/Remind-Later-Settings)
8. [Using Custom Domain | Custom Share URL](https://github.com/appvirality/appvirality-sdk-android/wiki/Using-Custom-Domain)
9. [Optional] [To Whom and When to Show Growth Hack](https://github.com/appvirality/appvirality-sdk-android/wiki/To-Whom-and-When-to-Show-Growth-Hack)
10. [Optional] [Reward Notifications or Web-hook Configuration](https://github.com/appvirality/appvirality-sdk-android/wiki/Reward-Notifications)
11. [Optional] [Android Push Notification Configuration](https://github.com/appvirality/appvirality-sdk-android/wiki/Android-Push-Notification-Configuration)