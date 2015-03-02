AppVirality providing API feature to pull the reward details and redeem the rewards. AppVirality will take care of reward distribution in case if the reward type as coupons(provided coupon availability in AppVirality Dashboard), other than coupon case( i.e In-store Credits or Other) App owner has to take care of reward distribution and AppVirality will provide the reward details and available balance.

Check Referrer Rewards
----------------------

 Get the list of referrer rewards

<b>Route</b>
<pre><code>
POST /v1/getreferrerrewards
</code></pre>

#####<b>Sample Input:</b>

{<br/>
"apikey":"763502957c424314b613d42400ac7a7e",<br/>
"privatekey":"8a433343ee6241a10419212415496559",<br/>
"pagenum":"1",<br/>
"fromdate":null,<br/>
"todate":"2-FEB-2015",<br/>
"status":"EligibleForReward"<br/>
}<br/>

#####<b>Input parameter description:</b>

#####<b>Input Parameters:</b>

* <b>apikey</b> —  This will be true, If there is a reward
* <b>privatekey</b> — Email of the User
* <b>pagenum</b> — Name of the User
* <b>fromdate</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>todate</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>status</b> — This is the ID with which you recognize the user uniquely in your store.

#####<b>Sample Response:</b>

[{<br/>
"participantid":"76608",<br/>
"emailid":"referrer@email.com",<br/>
"name":"referrer name",<br/>
"storeuserid":null,<br/>
"campaignid":"64",<br/>
"campaignname":"MyTest Campaign",<br/>
"rewardid":"3238",<br/>
"reward_type":"Coupon",<br/>
"rewarded_date":"1-Jan-2015",<br/>
"amount":"60",<br/>
"reward_unit":"$",<br/>
"couponcode":"RXVYZYT",<br/>
"expires":"14-May-2015",<br/>
"rewarddetails":[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"87887",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Signup"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"87897",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Signup"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"87877",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"1-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Signup"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
]<br/>
}]

#####<b>RewardDetails JSON Object Parameters:</b>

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