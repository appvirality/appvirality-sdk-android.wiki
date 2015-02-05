AppVirality SDK Integration Steps
=======================

<H3>Introduction:</H3>
AppVirality is a Plug and Play Growth Hacking Toolkit for Mobile Apps.

It helps app developers to identify and implement the right growth hacks, within seconds, without any coding. We provide easy to integrate SDK's for various platforms that include Android, iOS (coming soon) and Windows Phone (coming soon).

AppVirality Android SDK supports from Android (API level 8) and higher.

Through out the document, invitation sender will be called as "Referrer" and Receiver will be called as "Friend".

Integrating AppVirality with your App
-------------------------------------

<H4>STEP 1 - Getting Started:</H4>

1) Download the latest AppVirality SDK from http://www.appvirality.com and unzip the archive into your workspace.<br/>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/download-SDK.jpg?raw=true "You can see this in AppVirality Dashboard")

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

<pre><code>
&lt;manifest...&gt;

   &lt;uses-sdk android:minSdkVersion="8" android:targetSdkVersion="19" /&gt;

    &lt;uses-permission android:name="android.permission.INTERNET" /&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /&gt;  
    &lt;!-- Optional permissions. GET_ACCOUNTS is used to pre-populate customer's email in form fields. --&gt;
    &lt;uses-permission android:name="android.permission.GET_ACCOUNTS" /&gt;
    &lt;!-- Optional permissions. WRITE_EXTERNAL_STORAGE is used to improve the performance by storing campaign images. --&gt;
    &lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt;
    
     <application.../&gt;

&lt;/manifest&gt;
</code></pre>

<H4>STEP 6 - Initializing the Appvirality SDK</H4>

1) IMP: Before start using AppVirality features, Initialize the AppVirality SDK by calling <b>AppviralityAPI.init</b> in <b>onCreate()</b> method of your application Splash Activity class.  
  (preferably in your Splash Activity or Main Activity, so that your campaigns will be ready in the background by the time your app gets loaded. This ensures smooth user experience). This method will initialize the process of getting campaigns from server asynchronously, without effecting the user experience.

<pre><code>
AppviralityAPI.init(getApplicationContext());
</code></pre>

NOTE: Please call this method in very first page i.e before showing your app initial screen for better user experience. This will not effect your app launch time since the initialization process takes place in the background.

2) <b>Identify User:</b>

Set user identity to recognize the user same as your back end system. It is required to personalize the referral messages and welcome screen, which will be shown to new users upon app installation. (Friends shall be able to see the referrer's name and profile picture, which increases conversions). We will also pass these user details through web-hooks to notify you on successful referral or conversion(install,signup or transaction..etc.)

AppviralityAPI.UserDetails.setUserEmail("email")
          .setUserName("name")
          .setStoreId("storeId")
          .setProfileImage("userProfileUrl")
          .Update();

* <b>setUserEmail</b> —  email of the user.
* <b>setUserName</b> — First Name of the user, required to personalize the referral messages.
* <b>setStoreId</b> — ID of the user in your App(helps to identify users on dashboard as you do in your app).
* <b>setProfileImage</b> — User profile picture URL, required to personalize the referral messages. 

<H4>STEP 7 - Personalized Welcome Screen</H4>

Personalized welcome screen will be shown to new users (Friend / receiver). You can have a welcome message that includes referrer photograph, reward amount and claim options (such as SignUp or Email Gating etc). By default AppVirality generates a compelling welcome message, based on your campaign configuration settings on Dashboard. You can change this default welcome message any time in your AppVirality dashboard.

<pre><code>
AppviralityUI.showWelcomeScreen(MyActivity.this);
</code></pre>

NOTE: Replace "MyActivity" with your Activity Class Name.

<b>Example:</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/welcome-activity.jpg?raw=true)
<H4>STEP 8 - Launching Growth Hack</H4>

In-App referral growth hack can be launched in 3 different ways. You can use any / all of these 3 options to launch the growth hack.

<h5>Option 1 - Launch from custom button i.e from "Invite Friends" or "Refer & Earn" button on your App menu</h5>

Add the following line in your custom button click to launch the GrowthHack.
<pre><code>
AppviralityUI.showGrowthHack(MainActivity.this, AppviralityUI.GH.Word_of_Mouth);
</code></pre>

NOTE: This method will check for growth hack campaigns and launches the selected growth hack.

[OR]

You can use the following method if you want to show some label or message bar, only if there is any campaign available for that user. Since we have user targetting , "CampaignReadyListner" will only be called if the user is eligible to see the campaign. This is mainly useful when you want to have some control over the "Invite" or "Share" button visibility.

<pre><code>
AppviralityAPI.setCampaignHandler(this, AppviralityAPI.GH.Word_of_Mouth, new AppviralityAPI.CampaignReadyListner() {
				@Override
				public void onCampaignReady(CampaignDetails campaignDetails) {
					
					//Here you can set your custom button/label visibility
                                        //findViewById(R.id.btnInviteFriend).setVisibility(View.VISIBLE);

                                        // Now campaign details are ready, pass details to the handler
					CampaignHandler.setCampaignDetails(campaignDetails);

                                        // Launch the Growth Hack  
                                        CampaignHandler.showGrowthHack(Home.this, CampaignHandler.getCampiagnDetails());
				}
			});
</code></pre>

Tip: Showing labels with good message will improve the conversion rather than adding "Refer" button in menu.

<b>Example:</b>

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/personalized-referrals.jpg?raw=true)

<h5>Option 2 - Mini notification</h5>

You can launch the GrowthHack from Mini notification. Just add the following line in the activity in which you want to show the mini notification. You can configure the Mini notification style and message on your AppVirality Dashboard itself. You don't need to update your app every time you make modifications.

<pre><code>
AppviralityUI.showLaunchBar(this, AppviralityUI.GH.Word_of_Mouth);
</code></pre>

<h5>Option 3 - Launch GrowthHack from Popup</h5>

You can launch the GrowthHack from popup dialog. You can configure the popup dialog message and style from AppVirality Dashboard and you need not update your app every time you make the modifications. 
<pre><code>
AppviralityUI.showLaunchPopup(this, AppviralityUI.GH.Word_of_Mouth);
</code></pre>

<b>Clean Up:</b>

Now , Little clean up. Call <b>AppviralityAPI.onStop()</b> in your Activity <b>onStop()</b> method. this is required only if you are using "Option-2" or "Option-3" in<b> STEP-8</b>
<pre><code>
@Override
	protected void onStop() {
		super.onStop();
		AppviralityAPI.onStop();
	}
</code></pre>

<H4>STEP 9 - Check for Referrer/Friend Rewards and Conversion Notifications</H4>

Campaign Rewards can be configured in the AppVirality Dashboard to be reported as either a client-side or server-side callbacks. If configured for client-side callbacks, code similar to the following can be added in your Application.

<h5>Option 1 - client-side callbacks</h5>

This is typically done by extending Android’s Application class.Please extend the <b>Application</b> class in your App.

<b>Example:</b>

<pre><code>
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
    //Add Referrer/Friend Rewards Notifications logic here
</code></pre>

<b>NOTE:</b> Make sure to add the fully qualified name of the Application sub-class to the <b>android:name</b> attribute in the applications manifest.

 1) <b>Check for Referrer Reward :</b> Add the following code block in your Application class <b>onCreate()</b> method to get notified as on when a Referrer is eligible for reward disbursement(i.e if the referrer reward balance is equal to "Redemption Cap" limit.)

<b>Redemption Cap</b> - Minimum balance that Referrer should have to redeem his Credits.
<pre><code>
        // Check for Referrer Reward and accept the reward 
        AppviralityAPI.checkReferrerReward(getApplicationContext(), new AppviralityAPI.ReferrerRewardListner() {			
			@Override
			public void onReferrerReward(JSONObject referrerRewardDetails) {
				
				// Accept referrer reward
				AppviralityAPI.acceptReward(referrerRewardDetails);
				Log.d("", "user checkReferrerReward result : " + postdata);				
			}
		});
</code></pre>

If the referrer rewards are available, you will receive the RewardDetails JSON Object with Array of Rewards. Based on the Reward type, merchant have to reward the referrer and let the AppVirality know that you have rewarded the referrer successfully by calling <code>AppviralityAPI.acceptReward</code> method by sending the list of Rewards JSON object.

NOTE: AppVirality will handle the reward distribution if the "reward_type" is "Coupon". Other than Coupon type, merchant has to reward the user.

Here is the example Rewards object format that you have to send in the method <b>acceptReward</b> : 
<pre><code>
 {"rewards":[{"rewardid":"3239","reward_type":"Coupon"},{"rewardid":"3239","reward_type":"Coupon"}]}
</code></pre>

<b>RewardDetails JSON Object Parameters:</b>

* <b>success</b> —  This will be true, If there is a reward
* <b>emailid</b> — Email of the User
* <b>name</b> — Name of the User
* <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>rewards</b> — Rewards Array
  * <b>campaignid</b> — Unique Campaign ID
  * <b>campaignname</b> — Name of the Campaign
  * <b>participantid</b> — Campaign Participant ID
  * <b>rewardid</b> — Reward ID , to Track the Reward and Distribution
  * <b>reward_type</b> — Type of Reward (Coupon, InstoreCredits,Other)
  * <b>rewarded_date</b> — Reward Initiated Date
  * <b>amount</b> — amount of money to reward (null when non-monetary incentive is used)
  * <b>reward_unit</b> — Currency Unit of the Reward
  * <b>reward_description</b> — Verbal Reward description in the case of Reward type – Other.
  * <b>couponcode</b> — Coupon code received by Referrer as a reward. Only in case when Reward equals to coupon.
  * <b>expires</b> — Coupon expiry date.

<b>Sample Referrer Reward Payload:</b>

{<br/>
"success": true,<br/>
"emailid": null,<br/>
"name": null,<br/>
"storeuserid": null,<br/>
"rewards": [<br/>
{<br/>
"campaignid": "64",<br/>
"campaignname": "campaign"<br/>
"participantid": "76607",<br/>
"rewardid": "3239",<br/>
"reward_type": "Coupon",<br/>
"rewarded_date": "10-Jan-2015",<br/>
"amount": "50",<br/>
"reward_unit": "Rs",<br/>
"reward_description": null,<br/>
"couponcode": "frdesfced",<br/>
"expires": "5-Mar-2015",<br/>
}<br/>
]}

<b>Reward Types: </b>

<b>InstoreCredits</b> — monetary reward, certain amount of money will be added to customers account. Payment should be handled by the merchants’ payment systems.

<b>Coupon</b> — discount coupon is issued to customer. This type of incentives is handled by AppVirality.

<b>Other</b> — used when a campaign has a non-monetary reward like “Free T-shirt” or “One Month Free”. This should be handled on the merchant’s side. More information on the reward is specified in reward_description.

 2) <b>Check for Friend Reward :</b> Add the following code block in your Application class <code>onCreate()</code> method to get notified when a friend converts (Conversion could be Install / Signup / Purchase etc according to reward rules configured in your campaign).
<pre><code>
        
        AppviralityAPI.checkFriendReward(getApplicationContext(), new AppviralityAPI.FriendRewardListner() {			
			@Override
			public void onFriendReward(JSONObject postdata) {
                               //Accept Friend Reward
				AppviralityAPI.acceptReward(postdata);
				Log.d("", "user checkFriendReward result : " + postdata);				
			}
		});
</code></pre>

<b>Sample Payload:</b>
<pre><code>
{"participantid":"76608","rewardid":"3238","emailid":"user@email.com","name":null,"storeuserid":null,"reward_type":"Coupon","rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"couponcode":"XRVC45T","expires":"14-May-2015"}
</code></pre>

 3) <b>Conversion Success Notification :</b> Add the following code block in your Application class <code>onCreate()</code> method to get notified on reward conversion event success.

<pre><code>
        
        AppviralityAPI.onSuccessfullConversion(getApplicationContext(), new ConversionEventListner() {			
			@Override
			public void onConversionEventSuccess(JSONObject postdata) {
				Log.d("", "user SaveConversionEvent result : " + postdata);				
			}
		});

</code></pre>

<b>Sample Payload:</b>

<pre><code>
{"success":true,"campaignid":"64","campaignname":"campaign","eventname":"Install",
"friend":{"participantid":"76608","rewardid":"3238","emailid":"friend@email.com","name":null,"storeuserid":null,"reward_type":"Coupon","rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"couponcode":"RXVYZYT","expires":"14-May-2015"},"referrer":{"rewardid":"3238","participantid":"76607","emailid":"referrer@email.com","name":"referrer name","storeuserid":null,"rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"reviewperiod":"0"}}
</code></pre>

<h5>Option 2 - Server-side callbacks(Webhooks)</h5>

Reward notifications through Webhook involves development effort. You can configure the Webhook URLs during the campaign creation(2nd step).

![Alt Webhook Configuration](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/Webhook_Config.jpg?raw=true)

<H4>STEP 10 - Register Events</H4>

Registering Events are very important to reward your participants (Referrer/Friend) in case a successful event. Also to calculate the LTV of a particular participant (Referrer/Friend), Tip: Identify top influencer's and make most of their network.

<H5>Signup Event: </H5>
Please add the following code block after successful Signup i.e. in your Singup button click event

<pre><code>
AppviralityAPI.saveConversionEvent("Signup", null, null);
</code></pre>

<H5>Transaction Event: </H5>
Please add the following code block after successful transaction

<pre><code>
AppviralityAPI.saveConversionEvent("Transaction", String transactionValue, String transactionUnit);
</code></pre>

<b>Example: </b>
<pre><code>
AppviralityAPI.saveConversionEvent("Transaction", "40","$");
</code></pre>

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

<pre><code>
-keep class com.appvirality.** { *; }
-dontwarn com.appvirality.**
</code></pre>

<H4>Finished Integration</H4>

Congratulations!
You have successfully completed the "Personalized-Referral" GrowthHack integration process. 

<H4>Whats Next</H4>

Sitback and watch Appvirality in action by creating the campaigns from <a href="http://www.appvirality.com/DashBoard">Appvirality Dashboard.</a>

<H3>Need more Customization:</H3>

Please have a look at our [Wiki page](https://github.com/appvirality/appvirality-sdk-android/wiki)

1. [Getting Started With Appvirality Android SDK Integration](https://github.com/appvirality/appvirality-sdk-android#integrating-appvirality-into-your-app)
2. [Optional] [Exclude Premium Users](https://github.com/appvirality/appvirality-sdk-android/wiki/Exclude-Premium-Users)
3. [Optional] [Dynamic Share Message](https://github.com/appvirality/appvirality-sdk-android/wiki/Dynamic-Share-Message)
4. [Optional] [Remind Later Settings](https://github.com/appvirality/appvirality-sdk-android/wiki/Remind-Later-Settings)
5. [Optional] [Using Custom Domain for Landing Page](https://github.com/appvirality/appvirality-sdk-android/wiki/Using-Custom-Domain-for-Landing-Page)
6. [Optional] [To Whom and When to Show Growth Hack](https://github.com/appvirality/appvirality-sdk-android/wiki/To-Whom-and-When-to-Show-Growth-Hack)