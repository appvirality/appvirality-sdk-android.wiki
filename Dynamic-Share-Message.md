In case of M-Commerce Apps , Dynamic share message is much required to compel all the people who are following the person tweets/shares about their just bought product.

User Replacement Token in your Tweet or Share Message/Title while you are creating the Campaign at Appvirality Dashboard.

**Replacement Tokens :** #ProductName# , #StoreName#.

**For Example :** If you want your Campaign Share message to be post on users time line as <b>"Just bought awesome **Flora Bangles** at **XYZ** Store, you must have a look" </b>

Your Campaign Share message should be something like <b>"Just bought awesome #ProductName# at #StoreName# Store, you must have a look"</b>

### What you should do to Make this Happen?

1. Just configure your campaign Share message as stated above.
2. Just let our SDK know the **product name** that your customer just bought from your store.Do this before calling <code>showLaunchBar</code> by using **AppviralityAPI.productName** property.
3. Use **AppviralityAPI.productImageURL** to set the Product Image URL, which will go along with shared message.

**Example:**

<pre><code>
AppviralityAPI.productName = "Your Product Name";
AppviralityAPI.productImageURL = "http://www.mywebsite.com/images/shareimage.jpg";
AppviralityAPI.productURL = "http://www.mywebsite.com/products/10";
AppviralityAPI.storeName = "Your Store Name";
</code></pre>
