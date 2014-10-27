Google Play Store will only deliver referrer information to a single receiver. If your app has multiple install referrer in AndroidManifest.xml file, it is very likely that your referrer won’t get called upon app installation. This is a known issue with multiple install referrers, but there is a nice workaround - you can call all of your trackers individually using your own "parent" tracker. 

You'll want to include a class like this in your application
<pre><code>
public class ManyInstallReferrerReceiver extends BroadcastReceiver {
  @Override
   public void onReceive(Context context, Intent intent) {

     new com.appvirality.android.AppviralityInstallReferrerReceiver().onReceive(context, intent);
     // Now you can pass the same intent on to other services
     new com.google.analytics.tracking.android.CampaignTrackingReceiver().onReceive(context, intent);
   }
}
</code></pre>
<script src="https://gist.github.com/RamPapineni/eeffa414f39323ce7180.js"></script>
Then, in your AndroidManifest.xml, you can refer to this class instead of Appvirality install referrer:

<pre><code>
&lt;receiver
  android:name="YourPackageName.ManyInstallReferrerReceiver"
  android:exported="true"&gt;
  &lt;intent-filter&gt;
    &lt;action
     android:name="com.android.vending.INSTALL_REFERRER" /&gt;
  &lt;/intent-filter&gt;
&lt;/receiver&gt;
</code></pre>