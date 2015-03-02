AppVirality providing API feature to pull the reward details and redeem the rewards. AppVirality will take care of reward distribution in case if the reward type as coupons(provided coupon availability in AppVirality Dashboard), other than coupon case( i.e In-store Credits or Other) App owner has to take care of reward distribution and AppVirality will provide the reward details and available balance.

Check Referrer Rewards
----------------------

 Get the list of referrer rewards
http://api.appvirality.com/AVAuthService.svc/getreferrerrewards

Sample Input:
{
"apikey":"763502957c424314b613d42400ac7a7e",
"privatekey":"8a433343ee6241a10419212415496559",
"pagenum":"1",
"fromdate":null,
"todate":"2-FEB-2015",
"status":"EligibleForReward"
}

Input parameter description:

apikey: APIkey for your App, you can get this from dashboard.
privatekey:
pagenum:
fromdate:
todate:
status:

Sample Output:

[
{
"participantid":"76608",
"emailid":"referrer@email.com",
"name":"referrer name",
"storeuserid":null,
"campaignid":"64",
"campaignname":"MyTest Campaign",
"rewardid":"3238",
"reward_type":"Coupon",
"rewarded_date":"1-Jan-2015",
"amount":"60",
"reward_unit":"$",
"couponcode":"RXVYZYT",
"expires":"14-May-2015",
"rewarddetails":[
{
"rewarddtlid":"87887",
"amount":"20",
"rewarded_date":"1-Jan-2015",
"eventname":"Signup"
},
{
"rewarddtlid":"87897",
"amount":"20",
"rewarded_date":"1-Jan-2015",
"eventname":"Signup"
},
{
"rewarddtlid":"87877",
"amount":"20",
"rewarded_date":"1-Jan-2015",
"eventname":"Signup"
}
]
},
{
"participantid":"76609",
"emailid":"referrer@email.com",
"name":"referrer name",
"storeuserid":null,
"campaignid":"67",
"campaignname":"MyTest2 Campaign",
"rewardid":"3239",
"reward_type":"InStoreCredits",
"rewarded_date":"10-Jan-2015",
"amount":"50",
"reward_unit":"$",
"couponcode":null,
"expires":null,
"rewarddetails":[
{
"rewarddtlid":"97887",
"amount":"10",
"rewarded_date":"4-Jan-2015",
"eventname":"Signup"
},
{
"rewarddtlid":"97897",
"amount":"20",
"rewarded_date":"5-Jan-2015",
"eventname":"Transaction"
},
{
"rewarddtlid":"97877",
"amount":"20",
"rewarded_date":"6-Jan-2015",
"eventname":"Transaction"
}
]
},
{
"participantid":"76610",
"emailid":"referrer@email.com",
"name":"referrer name",
"storeuserid":null,
"campaignid":"67",
"campaignname":"MyTest2 Campaign",
"rewardid":null,
"reward_type":"InStoreCredits",
"rewarded_date":null,
"amount":"30",
"reward_unit":"$",
"couponcode":null,
"expires":null,
"rewarddetails":[
{
"rewarddtlid":"77887",
"amount":"10",
"rewarded_date":"4-Jan-2015",
"eventname":"Signup"
},
{
"rewarddtlid":"77897",
"amount":"20",
"rewarded_date":"5-Jan-2015",
"eventname":"Transaction"
}
]
}
]