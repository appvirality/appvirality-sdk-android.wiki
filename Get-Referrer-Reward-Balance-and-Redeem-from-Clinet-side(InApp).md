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