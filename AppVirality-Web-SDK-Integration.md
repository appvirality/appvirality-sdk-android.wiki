Implement the below given steps to run the referral program on Web.In order to run the same referral program on both web & mobile, please use same APPKEY for all the platforms. Referral program on web purely run on user Email ID. In order to refer, user must have already signed up. If the user is not signed up, please prompt him to signup to start referring his friends.

<b>Base URL :</b> http://api.appvirality.com

<H4>STEP 1 - Generating Referral Link:</H4>

When a user clicks on "Invite & Earn" button on web, please check that if the user is already Signed Up or not. If not prompt him to get signed up and start referring.

Once user EmailID is available, please call AppVirality API to generate his referral link.


<b>Route</b>
<pre><code>POST /v1/getreferrerrewards

Content-Type application/json
</code></pre>

#####<b>Input Parameters:</b>

* <b>apikey</b> —  API Key of the App, get this from Dashboard > App Details
* <b>privatekey</b> — Private key for API requests, get this from Dashboard > App Details > Change Settings > Advanced Settings
* <b>pagenum</b> — Number of the Page. 50 records per page.
* <b>fromdate</b> — Start date. Date format should be <b>d-MMM-yyyy H:m</b>, Timezone UTC±00 (Eg. 2-Feb-2015 2:13).
* <b>todate</b> — End date to filter rewards (Eg. 2-Feb-2015 14:3).
* <b>status</b> — This can be used to filter the Rewards. You can use "EligibleForReward" / "Rewarded" / "All" / "Suspicious" / "Rejected" / "Approved" / "UnderReview".

<b>Status:</b>

<b>UnderReview</b> — Rewards which does not met the review period.

<b>EligibleForReward</b> — Referrers list with Approved Rewards (i.e met with review period and redemption cap).

<b>Rewarded</b> — Rewards which are dispatched i.e. with the status "Rewarded".

<b>Suspicious</b> — Rewards marked as Suspicious i.e detected by fraud detection system.

<b>Rejected</b> — Rejected rewards i.e Suspicious rewards can be rejected.

<b>Approved</b> — Rewards Approved but not yet Rewarded.

<b>All</b> — Rewards with all the above status.

#####<b>Sample Input:</b>

{<br/>
"apikey":"763502957c434314b613d42400ac7a7f",<br/>
"privatekey":"8a433343ee8241a10419212415496579",<br/>
"pagenum":"1",<br/>
"fromdate":null,<br/>
"todate":"2-Feb-2015 2:13",<br/>
"status":"EligibleForReward"<br/>
}<br/>
   

#####<b>Response Parameters:</b>

* <b>participantid</b> —  Campaign Participant ID
* <b>emailid</b> — Email of the Referrer
* <b>name</b> — Name of the Referrer
* <b>userkey</b> — Unique key to identify App User
* <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>campaignid</b> — Unique Campaign ID
* <b>campaignname</b> — Name of the Campaign
* <b>rewardid</b> — Reward ID, to Track the Reward and Distribution
* <b>reward_type</b> — Type of Reward (Coupon, InstoreCredits,Other)
* <b>rewarded_date</b> — Reward Initiated Date
* <b>amount</b> — amount of money to reward (null when non-monetary incentive is used)
* <b>reward_unit</b> — Currency Unit of the Reward
* <b>couponcode</b> — Coupon code dispatched to Referrer, as a reward. Only when the Reward type is coupon.
* <b>expires</b> — Coupon expiry date.
* <b>rewarddetails</b> — Rewards break down 
  * <b>rewarddtlid</b> — Reward detail ID
  * <b>amount</b> — amount of money to reward (null when non-monetary incentive is used)
  * <b>rewarded_date</b> — Reward Initiated Date
  * <b>status</b> — Status mentioned in the Query
  * <b>eventname</b> —  Install, Signup, Transaction & Any defined Custom Events
  * <b>friendEmail</b> —  Friend Email 
  * <b>friendStoreId</b> —  This is unique store user ID of friend
  * <b>extrainfo</b> —  Info provided during the Conversion Event. Data will be Uri encoded.
  * <b>status</b> —  Status of the reward.
* <b>totalrecords</b> —  The total number of records(individual rewards) available in the given date time range.

#####<b>Sample Response:</b>

{<br/>
"rewards":[<br/>
{<br/>
"participantid":"93700",<br/>
"emailid":"refr4@gmail.com",<br/>
"name":"refr4name",<br/>
"userkey":"a4953b1e65744732b999d1af1815bf7e",<br/>
"storeuserid":null,<br/>
"campaignid":"216",<br/>
"campaignname":"MySample",<br/>
"eventname":null,<br/>
"rewardid":"3325",<br/>
"reward_type":"Coupon",<br/>
"rewarded_date":"2-Mar-2015 0:2:29",<br/>
"status":"All",<br/>
"amount":"20",<br/>
"reward_unit":"%24",<br/>
"couponcode":"REFERRER10",<br/>
"expires":"31-Mar-2015",<br/>
"rewarddetails":[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"790",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Mar-2015 10:25:13",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Install"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendEmail":"frnd1@gmail.com"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendStoreId":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"extrainfo":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"status":"UnderReview"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"788",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Mar-2015 8:13:34",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Install"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendEmail":"frnd2@gmail.com"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendStoreId":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"extrainfo":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"status":"UnderReview"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br/>
},<br/>
{<br/>
"participantid":"93701",<br/>
"emailid":"refr2@gmail.com",<br/>
"name":"refr2name",<br/>
"userkey":"114589373a2f458198bc617fc3d1f434",<br/>
"storeuserid":null,<br/>
"campaignid":"216",<br/>
"campaignname":"MySample",<br/>
"eventname":null,<br/>
"rewardid":"0",<br/>
"reward_type":"Coupon",<br/>
"rewarded_date":null,<br/>
"status":"All",<br/>
"amount":"10",<br/>
"reward_unit":"%24",<br/>
"couponcode":null,<br/>
"expires":null,<br/>
"rewarddetails":[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"789",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Mar-2015 10:18:49",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Install"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendEmail":"frnd3@gmail.com"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"friendStoreId":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"extrainfo":null<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"status":"UnderReview"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br/>
}<br/>
],<br/>
"totalrecords":"2",<br/>
"pagenum":"1"<br/>
}<br/>

