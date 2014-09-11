<H3>[Optional]Exclude Premium Users</H3>

Premium app users can be excluded from showing growth hacks. At the time of initializing the Appvirality SDK, you can set the property <code>isPremiumUser</code>

<pre><code>
<s>AppviralityAPI.init(getApplicationContext());</s>
AppviralityAPI.isPremiumUser = Premium.Yes;
</code></pre>