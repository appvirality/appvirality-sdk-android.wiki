AppVirality providing API feature to pull the reward details and redeem the rewards. AppVirality will take care of reward distribution in case if the reward type as coupons(provided coupon availability in AppVirality Dashboard), other than coupon case( i.e In-store Credits or Other) App owner has to take care of reward distribution and AppVirality will provide the reward details and available balance.

Check Referrer Rewards
----------------------

 Get the list of referrer rewards

<b>Route</b>
<pre><code>
POST /v1/getreferrerrewards
</code></pre>

#####<b>Input Parameters:</b>

* <b>apikey</b> —  API Key of the App, get this from Dashboard > App Details
* <b>privatekey</b> — Private key for API requests, get this from Dashboard > App Details > Change Settings > Advanced Settings
* <b>pagenum</b> — Number of the Page. 50 records per page.
* <b>fromdate</b> — starting Rewarded Date .
* <b>todate</b> — Ending Rewarded Date.
* <b>status</b> — This is used to filter the Rewards.You can use "EligibleForReward" / "Claimed" / "All"

<b>Status:</b>

<b>EligibleForReward</b> — Approved Rewards which completed the review period and met the redemption cap.

<b>Claimed</b> — Rewards which are dispatched i.e. with the status "Rewarded".

<b>All</b> — Rewards with reward status "Rejected", "Suspicious", "Under review" , "Approved" and "Rewarded".

#####<b>Sample Input:</b>

{<br/>
"apikey":"763502957c434314b613d42400ac7a7f",<br/>
"privatekey":"8a433343ee8241a10419212415496579",<br/>
"pagenum":"1",<br/>
"fromdate":null,<br/>
"todate":"2-FEB-2015",<br/>
"status":"EligibleForReward"<br/>
}<br/>
   

#####<b>Response Parameters:</b>

* <b>participantid</b> —  This will be true, If there is a reward
* <b>emailid</b> — Email of the User
* <b>name</b> — Name of the User
* <b>storeuserid</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>campaignid</b> — Rewards Array
* <b>campaignname</b> — Rewards Array
* <b>rewardid</b> — Rewards Array
* <b>reward_type</b> — Rewards Array
* <b>rewarded_date</b> — Rewards Array
* <b>amount</b> — Rewards Array
* <b>reward_unit</b> — Rewards Array
* <b>couponcode</b> — Rewards Array
* <b>expires</b> — Rewards Array
* <b>rewarddetails</b> — Rewards Array
  * <b>rewarddtlid</b> — Unique Campaign ID
  * <b>amount</b> — Name of the Campaign
  * <b>rewarded_date</b> — Campaign Participant ID
  * <b>eventname</b> — Reward ID , to Track the Reward and Distribution

#####<b>Sample Response:</b>

{<br/>
"rewards":[<br/>
{<br/>
"participantid":"93700",<br/>
"emailid":"frnd4@gmail.com",<br/>
"name":"frnd4name",<br/>
"storeuserid":null,<br/>
"campaignid":"216",<br/>
"campaignname":"MySample",<br/>
"eventname":null,<br/>
"rewardid":"3325",<br/>
"reward_type":"Coupon",<br/>
"rewarded_date":"2-Mar-2015 0:2:29",<br/>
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"788",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Mar-2015 8:13:34",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Install"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br/>
},<br/>
{<br/>
"participantid":"93701",<br/>
"emailid":"frnd4@gmail.com",<br/>
"name":"frnd4name",<br/>
"storeuserid":null,<br/>
"campaignid":"216",<br/>
"campaignname":"MySample",<br/>
"eventname":null,<br/>
"rewardid":"0",<br/>
"reward_type":"Coupon",<br/>
"rewarded_date":null,<br/>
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br/>
}<br/>
],<br/>
"totalrecords":"3",<br/>
"pagenum":"1"<br/>
}<br/>
