### Check for Referrer/Friend Rewards and Conversion Notifications

Campaign Rewards can be configured in the AppVirality Dashboard to be reported as either a client-side or server-side callbacks. If configured for client-side callbacks, code similar to the following can be added in your Application.

#### Get Referrer Reward Balance and Redeem:

 Use "checkReferrerReward" to get the Referrer Reward balance. if the referrer reward balance is eligible for redemption then distribute the reward and call redeem method to reduce the referrer balance.(i.e if the referrer reward balance is equal to "Redemption Cap" limit.)

You need to do this in case if you are rewarding users with other than coupons i.e In-store credits or other. Coupons distribution will be handled by AppVirality and other than coupons you have to handle the reward distrution and call the Redeem to reduce the referrer balance.

<b>Redemption Cap</b> - Minimum balance that Referrer should have to redeem his Credits.
<pre><code>
//Check for Referrer Reward
		AppviralityAPI.checkReferrerReward(getApplicationContext(), new AppviralityAPI.ReferrerRewardListner() {			
			@Override
			public void onReferrerReward(JSONObject referrerReward) {
				try {
					JSONArray rewards = referrerReward.getJSONArray("userpoints");
					JSONArray acceptedList = new JSONArray();
					for(int i = 0; i < rewards.length(); i++)
					{
						long redeemable_balance = Long.parseLong(rewards.getJSONObject(i).getString("redeemable_balance"));
						long redemptionThreshold = Long.parseLong(rewards.getJSONObject(i).getString("redemptionthreshold"));
						
						if(redeemable_balance != 0 && redeemable_balance >= redemptionThreshold)
						{
							JSONObject reward = new JSONObject();
							reward.put("participantid", rewards.getJSONObject(i).getString("participantid"));
							reward.put("amount", rewards.getJSONObject(i).getString("redeemable_balance"));
							acceptedList.put(reward);	
						}
					}
					JSONObject redeemRewards = new JSONObject();
					redeemRewards.put("rewards",acceptedList);
					
					// add this call to redeem user points
					AppviralityAPI.Redeem(redeemRewards, new RedeemListner() {						
						@Override
						public void onRedeemResponse(boolean isSuccess) {
							Log.d("AppviralityAPI", "reedemption status " + isSuccess);
						}
					});
					Log.d("AppviralityAPI", "ReferrerReward result : " + referrerReward);
				}
				catch(Exception e) {
					e.printStackTrace();
				}			
			}
		});
</code></pre>

<h5>Option 1 - client-side callbacks(In App Notification)</h5>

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


  

#### 1) <b>Check for Friend Reward :</b> 

Add the following code block in your Application class <code>onCreate()</code> method to get notified when a friend converts (Conversion could be Install / Signup / Purchase etc according to reward rules configured in your campaign).
<pre><code>
        
       //Check for FriendReward, Listner will get called if there is any Friend Reward.
		AppviralityAPI.checkFriendReward(getApplicationContext(), new AppviralityAPI.FriendRewardListner() {			
			@Override
			public void onFriendReward(JSONObject friendRewardListner) {
				try {
					JSONObject acceptedList = new JSONObject();
					acceptedList.put("rewardid", friendRewardListner.getString("rewardid"));
					acceptedList.put("reward_type", friendRewardListner.getString("reward_type"));					
					// add this call after accepting the reward to confirm.
					AppviralityAPI.acceptReward(new JSONObject().put("rewards", new JSONArray().put(acceptedList)));
					Log.d("", "user checkFriendReward result : " + friendRewardListner);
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


#####<b>Sample Payload:</b>

<pre><code>
{"success":true,"campaignid":"64","campaignname":"campaign","eventname":"Install",
"friend":{"participantid":"76608","rewardid":"3238","emailid":"friend@email.com","name":null,"storeuserid":null,"reward_type":"Coupon","rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"couponcode":"RXVYZYT","expires":"14-May-2015"},"referrer":{"rewardid":"3238","participantid":"76607","emailid":"referrer@email.com","name":"referrer name","storeuserid":null,"rewarded_date":"10-Jan-2015","amount":"50","reward_unit":"Rs","reward_description":null,"reviewperiod":"0"}}
</code></pre>

<h5>Option 2 - Server-side callbacks(Webhooks)</h5>

Reward notifications through Webhook involves development effort. You can configure the Webhook URLs during the campaign creation(2nd step).

![Alt Webhook Configuration](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/Webhook_Config.jpg?raw=true)