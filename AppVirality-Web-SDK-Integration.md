Implement the below given steps to run the referral program on Web.In order to run the same referral program on both web & mobile, please use same APPKEY for all the platforms. Referral program on web purely run on user Email ID. In order to refer, user must have already signed up. If the user is not signed up, please prompt him to signup to start referring his friends.

<b>Base URL :</b> http://api.appvirality.com

<H4>STEP 1 - Generating Referral Link:</H4>

When a user clicks on "Invite & Earn" button on web, please check that if the user is already Signed Up or not. If not prompt him to get signed up and start referring.

Once user EmailID is available, please call AppVirality API to generate his referral link.


<b>Route</b>
<pre><code>POST /v1/registerwebuser

Content-Type application/json
</code></pre>

#####<b>Input Parameters:</b>

* <b>apikey</b> —  API Key of the App, get this from Dashboard > App Details
* <b>privatekey</b> — Private key for API requests, get this from Dashboard > App Details > Change Settings > Advanced Settings
* <b>avClick</b> — Query string paramter "avclk" value, this will be available if a user visits your website by clicking on referral link.
* <b>EmailId</b> — User Email Address, with which he has signed up.
* <b>AppUserName</b> — Name of the User
* <b>UserIdInstore</b> — This is the ID with which you recognize the user uniquely in your store.
* <b>ProfileImage</b> — User profile picture URL, required to personalize the referral messages.
* <b>Phone</b> — User mobile Number
* <b>city</b> — User current City
* <b>state</b> — User current State
* <b>country</b> — User current Country

#####<b>Sample Input:</b>

{<br/>
"apikey":"763502957c434314b613d42400ac7a7f",<br/>
"privatekey":"8a433343ee8241a10419212415496579",<br/>
"avClick":"ae5751d8f7cc2f87c75ab7fb52eb21cd4d977bf184956a15522339c55eb1713d",<br/>
"EmailId":"myemail@domain.com",<br/>
"AppUserName":"Myname",<br/>
"UserIdInstore":"HYD78890"<br/>
"ProfileImage":"http://mywebsite.com/images/profile.png"<br/>
"Phone":"000-000-0000"<br/>
"city":"Hyderabad"<br/>
"state":"Telangana"<br/>
"country":"India"<br/>
}<br/>
   

<b>NOTE - </b> Query string parameter "avClick" will be available if the user visited the website by clicking on referral link. This click ID is used to identify the referrer for this user. 

#####<b>Response Parameters:</b>

* <b>userkey</b> —  User key for the App, it is required to make the API calls
* <b>shareurl</b> — Email of the Referrer
* <b>shortcode</b> — Name of the Referrer
* <b>isExistingUser</b> —  Set this as True, if you identify the user as existing user(this is useful if you don't want to reward existing users)
* <b>hasReferrer</b> — This will be "True" is the user has a referrer.
* <b>successcode</b> — status of the API call, 0 -  Fail & 1 - Success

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
