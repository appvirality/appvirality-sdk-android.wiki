AppVirality providing API feature to pull the reward details and redeem the rewards. AppVirality will take care of reward distribution in case if the reward type as coupons(provided coupon availability in AppVirality Dashboard), other than coupon case( i.e In-store Credits or Other) App owner has to take care of reward distribution and AppVirality will provide the reward details and available balance.

Check Referrer Rewards
----------------------

 Get the list of referrer rewards
http://api.appvirality.com/AVAuthService.svc/getreferrerrewards

<b>Sample Input:</b>

{<br/>
"apikey":"763502957c424314b613d42400ac7a7e",<br/>
"privatekey":"8a433343ee6241a10419212415496559",<br/>
"pagenum":"1",<br/>
"fromdate":null,<br/>
"todate":"2-FEB-2015",<br/>
"status":"EligibleForReward"<br/>
}<br/>

<b>Input parameter description:</b>

apikey: APIkey for your App, you can get this from dashboard.
privatekey:
pagenum:
fromdate:
todate:
status:

<b>Sample Response:</b>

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
]},<br/>
{<br/>
"participantid":"76609",<br/>
"emailid":"referrer@email.com",<br/>
"name":"referrer name",<br/>
"storeuserid":null,<br/>
"campaignid":"67",<br/>
"campaignname":"MyTest2 Campaign",<br/>
"rewardid":"3239",<br/>
"reward_type":"InStoreCredits",<br/>
"rewarded_date":"10-Jan-2015",<br/>
"amount":"50",<br/>
"reward_unit":"$",<br/>
"couponcode":null,<br/>
"expires":null,<br/>
"rewarddetails":[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"97887",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"4-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Signup"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"97897",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"5-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Transaction"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"97877",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"6-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Transaction"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}]<br/>
},<br/>
{<br/>
"participantid":"76610",<br/>
"emailid":"referrer@email.com",<br/>
"name":"referrer name",<br/>
"storeuserid":null,<br/>
"campaignid":"67",<br/>
"campaignname":"MyTest2 Campaign",<br/>
"rewardid":null,<br/>
"reward_type":"InStoreCredits",<br/>
"rewarded_date":null,<br/>
"amount":"30",<br/>
"reward_unit":"$",<br/>
"couponcode":null,<br/>
"expires":null,<br/>
"rewarddetails":[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"77887",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"10",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"4-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Signup"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarddtlid":"77897",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"amount":"20",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"rewarded_date":"5-Jan-2015",<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"eventname":"Transaction"<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>
]<br/>
}]