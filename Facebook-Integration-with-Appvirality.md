Integrating Facebook with Appvirality helps to maximize the exposure and promotion of your app.

To add Facebook authentication, you’ll need a Facebook App ID. If you already have a Facebook app, you can verify the process once again.

## Creating Facebook Application

If you do not already have a Facebook app just follow these simple steps:

1. First create a Facebook app. Go to [https://developers.facebook.com/apps](https://developers.facebook.com/apps) and create a new app:
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB1.jpg)

2. Your newly created Facebook app will have an ID, which is the ID used in Appvirality and can be found on your Facebook Developer page:
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB2.jpg)

3. Add the Android “platform”:
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB3.jpg)
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB4.jpg)
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB5.jpg)

4. Export the hash key from your Android keystore. All Android apps are required to be signed prior to running on a device and you will already have created a keystore while building your Android app.<br/>
Your keystore contains a public key which Facebook needs to identify your Android app.<br/>
On your development machine (where you are building your Android app), run the following command to generate a key hash:
<pre>keytool -exportcert -alias myReleasekey -keystore “C:\Users\location-of-your-release-key\keyname” | “c:\openssl\bin\openssl” sha1 -binary | “c:\openssl\bin\openssl” base64</pre>

5. Next add your key hash to your Facebook app.

Paste your key into the “key hash” section of your Facebook app.
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/FB6.jpg)

**NOTE:** Ensure Android Native Deep Linking is **DISABLED** and Enable **Single Sign On**.

Generally it makes sense to add BOTH your **debug** and your **release** keys to Facebook to avoid problems during development and testing.

<b>Make sure you use the correct key store to generate the hash.</b> 
For more help visit [How to Get Android Hash Key?](http://techpep.com/2014/04/facebook-release-key-hashes-for-android-app/)

And finally Don't forget to make your facebook app LIVE by clicking on left side menu link "Status & Review".
![](https://github.com/appvirality/appvirality-sdk-android/raw/master/images/Facebook_App_Live.jpg)

## Configuring Facebook in Appvirality

Once you have a facebook application, simply add your Facebook app Id your **appvirality.properties** file:

<pre>
#facebook
graph.facebook.com.consumer_key = 296405310528001
</pre>

##Finished

You've successfully completed the setup for Facebook. 

<b>NOTE: :+1: 1)  Sometimes you may get error "Facebook key hash does not match any stored key hashes" while posting on Facebook.</b> There are many reasons for this issue please go through the following link
http://stackoverflow.com/questions/20506658/android-facebook-sdk-key-hash-does-not-match-any-stored-key-hashes-when-uploadi/23753734#23753734 
<br/><br/> 
2) Executing this line Log.d("KeyHash:", Base64.encodeToString(md.digest(), Base64.DEFAULT)); more than once will give you different keys, only consider first key.