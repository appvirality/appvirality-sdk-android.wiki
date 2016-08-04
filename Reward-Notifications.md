### Check for Referrer/Friend Rewards and Conversion Notifications

Campaign Rewards can be configured in the AppVirality Dashboard to be reported as either a client-side or server-side callbacks.

<h3>Option 1 - Server-side Callbacks(Webhooks)</h3>

Reward notifications through Web hooks are user-defined HTTP post backs which are triggered on pre-defined events to receive the reward/event information. Each web hook expects a HTTP URL to deliver payload (web hook data). To configure the Web hook URLs navigate to "Notifications" by clicking on left menu and then "Web Hooks" tab.

<b>NOTE:</b> Web hook call expects HTTP <b>200 OK</b> Status Code as response. In case of any failure, the re-send call attempt is made for a maximum of 5 times.

![Alt Webhook Configuration](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/Webhook_Config.png?raw=true)

<b>Secure Key</b> – This is a key parameter that is set by you to identify AppVirality as an authorized server to call the web hook.

#### 1) <b>On Conversion Success (Conversion Event URL) </b> 

This callback is received when a successful Conversion Event is triggered. The payload contains information regarding the rewards received by Referrer and Friend.

NOTE: Conversion webhook will get fired immediately on successful conversion. Fraud check will not happen by the time this webhook get's fired. Please use [Check Reward status](https://github.com/appvirality/AppVirality-API#10-check-reward-status) API before rewarding the users.

<pre><code>Method POST
Content-Type application/json</code></pre>

#####<b>Payload Parameters:</b>
* <b>securekey</b> —  Secure Key which is set for the Campaign post backs, get this from Dashboard > Edit Campaign
* <b>campaignid</b> — Unique Campaign ID
* <b>campaignname</b> — Name of the Campaign
* <b>eventname</b> —  Install, Signup, Transaction & Any defined Custom Events
* <b>extrainfo</b> —  Info provided during the Conversion Event. Data will be Uri encoded.
* <b>friend</b> — Object that consists Friend details along with his reward information 
  * <b>participantid</b> —  Campaign Participant ID of Friend
  * <b>emailid</b> — Email of the Friend
  * <b>name</b> — Name of the Friend
  * <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
  * <b>rewardid</b> — Reward ID, to Track the Reward and Distribution
  * <b>rewarddtlid</b> — Reward detail ID
  * <b>reward_type</b> — Type of Reward (Coupon, InstoreCredits,Other)
  * <b>rewarded_date</b> — Reward Initiated Date (eg: 27-Mar-2015)
  * <b>amount</b> — amount of money to reward (null when non-monetary incentive is used)
  * <b>reward_unit</b> — Currency Unit of the Reward
  * <b>reward_description</b> — Description provided for reward in case of reward type Other.
  * <b>couponcode</b> — Coupon code dispatched to Friend as a reward. Only when the Reward type is coupon.
  * <b>expires</b> — Coupon expiry date.
  * <b>platform</b> — User platform (Android, iOS, Android, Web, Unknown).
* <b>referrer</b> — Object that consists Referrer details along with his reward information 
  * <b>participantid</b> —  Campaign Participant ID of Referrer
  * <b>emailid</b> — Email of the Referrer
  * <b>name</b> — Name of the Referrer
  * <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
  * <b>rewarddtlid</b> — Reward detail ID
  * <b>rewarded_date</b> — Reward Initiated Date (eg: 27-Mar-2015)
  * <b>amount</b> — amount of reward
  * <b>reward_unit</b> — Currency Unit of the Reward
  * <b>reward_description</b> — Description provided for reward in case of reward type Other.
  * <b>reviewperiod</b> — No of days set as Review Period for Campaign.
  * <b>platform</b> — User platform (Android, iOS, Android, Web, Unknown).

#####<b>Sample Payload</b>
```json
{
 "securekey":"samplessecurekey",
 "success":true,
 "campaignid":"285",
 "campaignname":"iReff",
 "eventname":"Install",
 "extraInfo":null,
 "friend":{
    "participantid":"195644",
    "emailid":"frnd.rj990@gmail.com",
    "name":null,
    "storeuserid":null,
    "rewardid":"47",
    "rewarddtlid":"9340",
    "reward_type":"InstoreCredits",
    "rewarded_date":"27-Mar-2015",
    "amount":"20",
    "reward_unit":"Rs",
    "reward_description":null,
    "couponcode":null,
    "expires":null,
    "platform":"Android"},
 "referrer":{
    "participantid":"195640",
    "emailid":"ref.rj@hotmail.com",
    "name":null,
    "storeuserid":null,
    "rewarddtlid":"9339",
    "rewarded_date":"27-Mar-2015",
    "amount":"10",
    "reward_unit":"Rs",
    "reward_description":null,
    "reviewperiod":"0",
    "platform":"iOS"},
 "message":null
}
```

#### 2) <b>On Rewarding Friend (Friend Reward WebHook URL) </b> 

Triggered when a friend is rewarded. The web hook data includes details of friend who was rewarded along with referrer details (whom he/she is referred by). Input parameters received are same as on Conversion.
<pre><code>Method POST
Content-Type application/json
</code></pre>

#####<b>Sample Payload</b>
```json
{
 "securekey":"samplessecurekey",
 "success":true,
 "campaignid":"285",
 "campaignname":"iReff",
 "eventname":"Install",
 "extraInfo":null,
 "friend":{
    "participantid":"195644",
    "emailid":"frnd.rj990@gmail.com",
    "name":null,
    "storeuserid":null,
    "rewardid":"47",
    "rewarddtlid":"9340",
    "reward_type":"InstoreCredits",
    "rewarded_date":"27-Mar-2015",
    "amount":"20",
    "reward_unit":"Rs",
    "reward_description":null,
    "couponcode":null,
    "expires":null,
    "platform":"Android"},
 "referrer":{
    "participantid":"195640",
    "emailid":"ref.rj@hotmail.com",
    "name":null,
    "storeuserid":null,
    "rewarddtlid":"9339",
    "rewarded_date":"27-Mar-2015",
    "amount":"10",
    "reward_unit":"Rs",
    "reward_description":null,
    "reviewperiod":"0",
    "platform":"iOS"},
 "message":null
}
```

#### 3) <b>On Rewarding Referrer (Referrer Reward WebHook URL) </b> 

Triggers on referrer meeting the eligibility criteria, but for Coupons case it is triggered after rewarding the user. The payload contains reward details which is sent to the referrer.

<b>NOTE</b>: This webhook gets called with a delay of 5 minutes, as the background service checks the user rewards against the redemption cap for every 5 minutes. This web-hook get's triggered only if the referrer balance >= to redemption cap in case of "Instore Credits".

<pre><code>Method POST
Content-Type application/json
</code></pre>

#####<b>Payload Parameters:</b>
* <b>securekey</b> —  Secure Key which is set for the Campaign post backs, get this from Dashboard > Edit Campaign
* <b>emailid</b> — Email of the Referrer
* <b>name</b> — Name of the Referrer
* <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>campaignid</b> — Unique Campaign ID
* <b>campaignname</b> — Name of the Campaign
* <b>participantid</b> —  Campaign Participant ID of Referrer
* <b>rewardid</b> — Reward ID, to Track the Reward and Distribution
* <b>reward_type</b> — Type of Reward (Coupon, InstoreCredits,Other)
* <b>rewarded_date</b> — Reward Distributed Date (eg: 27-Mar-2015)
* <b>amount</b> — amount of money to reward (null when non-monetary incentive is used)
* <b>reward_unit</b> — Currency Unit of the Reward
* <b>reward_description</b> — Description provided for reward in case of reward type Other.
* <b>couponcode</b> — Coupon code dispatched to Friend as a reward. Only when the Reward type is coupon.
* <b>expires</b> — Coupon expiry date.
* <b>platform</b> — User platform (Android, iOS, Android, Web, Unknown).
* <b>rewarddetails</b> —  Rewards break down
  * <b>rewarddtlid</b> — Reward detail ID
  * <b>amount</b> — amount of reward
  * <b>rewarded_date</b> — Reward Initiated Date (eg: 27-Mar-2015)
  
#####<b>Sample Payload</b>
```json
{
 "securekey":"samplessecurekey",
 "emailid":"ref.rj@hotmail.com",
 "name":null,
 "storeuserid":null,
 "campaignid":"285",
 "campaignname":"iReff",
 "participantid":"195640",
 "rewardid":"48",
 "reward_type":"InstoreCredits",
 "rewarded_date":"27-Mar-2015",
 "amount":"10",
 "reward_unit":"Rs",
 "reward_description":null,
 "couponcode":null,
 "expires":null,
 "platform":"iOS",
 "rewarddetails":[{
     "rewarddtlid":"9339",
     "amount":"5",
     "rewarded_date":"27-Mar-2015"},
     {
     "rewarddtlid":"9340",
     "amount":"5",
     "rewarded_date":"27-Mar-2015"}]
}
```

###### Setup and Testing web-hook calls
* Visit http://requestb.in/ and click Create a RequestBin.
* Copy the URL you are given.
* Open AppVirality Dashboard and navigate to Add/Edit Campaign Page 2nd Step.
* Select "Server Side (Webhook URL's)" in "Reward Notifications" section.
* Paste your RequestBin URL and save.
* Now you will receive the expected payload Conversion Event.
* After finishing the implementation on your site change RequestBin URL to the live URL on your site.

#### [Download sample project on Web-hook Implementation using RESTful WCF service with C#](https://github.com/appvirality/appvirality-sdk-android/blob/master/AVSampleWebhooks.zip?raw=true) 


<h3>Option 2 - client-side callbacks(In App Notification)</h3>

If configured for client-side callbacks, code similar to the following can be added in your Application. This is typically done by extending Android’s Application class.Please extend the <b>Application</b> class in your App.

<b>Example:</b>

<pre><code>
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
    //Add Referrer/Friend Rewards Notifications logic here
</code></pre>

<b>NOTE:</b> Make sure to add the fully qualified name of the Application sub-class to the <b>android:name</b> attribute in the applications manifest.


  

#### 1) <b>Check for Friend Reward :</b> 

Add the following code block in your Application class <code>onCreate()</code> method to get notified when a friend converts (Conversion could be Install / Signup / Purchase etc according to reward rules configured in your campaign).
<pre><code>
        
      		//Check for FriendReward, Listner will get called if there is any Friend Reward.
		AppviralityAPI.checkFriendReward(getApplicationContext(), new AppviralityAPI.FriendRewardListner() {			
			@Override
			public void onFriendReward(JSONObject friendRewardListner) {
				try {
					//Use the following code block 
					//to mark the friend reward as Distributed if the reward type is in-store credits
					//to approve the dynamic coupon if the reward type is Dynamic Coupon.
					//Example: You will call this method after rewarding the user with In-store credits(wallet balance).
					/*JSONObject acceptedList = new JSONObject();
					acceptedList.put("rewardid", friendRewardListner.getString("rewardid"));
					acceptedList.put("reward_type", friendRewardListner.getString("reward_type"));	
					acceptedList.put("status", "Distribute");				
					// add this call after accepting the reward to confirm.
					AppviralityAPI.acceptReward(new JSONObject().put("rewards", new JSONArray().put(acceptedList)));*/
					Log.d("AppviralityAPI", "Friend Reward Details : " + friendRewardListner);
				}
				catch(Exception e) {
					e.printStackTrace();
				}					
			}
		});
</code></pre>

#####<b>Sample Payload:</b>
<pre><code>
{"participantid":"76608","rewardid":"3238","emailid":"user@email.com","name":null,"storeuserid":null,"reward_type":"Coupon","rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"couponcode":"XRVC45T","expires":"14-May-2015"}
</code></pre>

#### 2) <b>Conversion Success Notification :</b>

 Add the following code block in your Application class <code>onCreate()</code> method to get notified on reward conversion event success.

<pre><code>
        
        AppviralityAPI.onSuccessfullConversion(getApplicationContext(), new ConversionEventListner() {			
			@Override
			public void onConversionEventSuccess(JSONObject postdata) {
				Log.d("", "user SaveConversionEvent result : " + postdata);				
			}
		});

</code></pre>

#####<b>RewardDetails JSON Object Parameters:</b>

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
```json
{
   "success":true,
   "emailid":null,
   "name":null,
   "storeuserid":null,
   "rewards":[
      {
         "campaignid":"64",
         "campaignname":"campaign",
         "participantid":"76607",
         "rewardid":"3239",
         "reward_type":"Coupon",
         "rewarded_date":"10-Jan-2015",
         "amount":"50",
         "reward_unit":"Rs",
         "reward_description":null,
         "couponcode":"frdesfced",
         "expires":"5-Mar-2015"
      }
   ]
}
```

<b>Reward Types: </b>

<b>InstoreCredits</b> — monetary reward, certain amount of money will be added to customers account. Payment should be handled by the merchants’ payment systems.

<b>Coupon</b> — discount coupon is issued to customer. This type of incentives is handled by AppVirality.

<b>Other</b> — used when a campaign has a non-monetary reward like “Free T-shirt” or “One Month Free”. This should be handled on the merchant’s side. More information on the reward is specified in reward_description.


#####<b>Sample Payload:</b>

```json
{"success":true,"campaignid":"64","campaignname":"campaign","eventname":"Install",
"friend":{"participantid":"76608","rewardid":"3238","emailid":"friend@email.com","name":null,"storeuserid":null,"reward_type":"Coupon","rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"couponcode":"RXVYZYT","expires":"14-May-2015"},"referrer":{"rewardid":"3238","participantid":"76607","emailid":"referrer@email.com","name":"referrer name","storeuserid":null,"rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"reviewperiod":"0"}}
```

<H3>Help on other topics:</H3>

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