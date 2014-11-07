<H3>[Optional]Custom UI & Launch Growth Hack on Custom Event</H3>

Instead of calling <code>showLaunchBar</code> method, you can implement custom UI(i.e button) to launch the growth Hack. You can simply call showGrowthHackScreen() method to launch GrowthHack screen.But before calling this method, you have to implement the <b>CampaignHandlerInterface</b>. The interface method "onCampaignReady()" actually checks if the campaign is ready to show or not(i.e whether campaign details & images are downloaded successfully or not) and user eligibility to see the campaign and records the analytics such as campaign impressions etc.

Growth Hack will not be shown until unless all the campaign details and images are downloaded from server. These details get downloaded asynchronously without affecting your main UI thread. Campaign details may not be ready as soon as you initialize the Appvirality SDK. Hence make your custom UI visible by implementing the <code>CampaignHandlerInterface</code> interface and setting event listener call back using <code>setHandlerListener</code>.

Event listener will get notified as soon as the campaign details are ready.

Follow the given code snippet:

<pre><code>
AppviralityAPI.setHandlerListener(new AppviralityAPI.CampaignHandlerInterface() {
            @Override
            public void onCampaignReady() {
            	//make your custom UI visible on campaign ready
            	myCustomButton.setText(AppviralityAPI.getLaunchMessage());
            	myCustomButton.setVisibility(View.VISIBLE);
            	remindLaterButton.setVisibility(View.VISIBLE);
            }
        });
</code></pre>
 
After completing the above step, you have to launch the Growth Hack. Let's say, if you want to Launch GrowthHack screen on button click , use following code

<pre><code>
// Handle onClick event of your custom UI to launch the Growth Hack screen       
myCustomButton.setOnClickListener(new OnClickListener()
{
    @Override
    public void onClick(View view)
    {
        AppviralityAPI.showGrowthHackScreen(MyActivity.this); 
        //Hide your custom UI to make sure it will not be shown again to the same user.
        myCustomButton.setVisibility(View.GONE);
        remindLaterButton.setVisibility(View.GONE);
    }
}
);
</code></pre>
