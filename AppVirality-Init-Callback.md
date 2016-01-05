How to get the AppVirality UserKey of an App User?

Know if the App user has a Referrer?

The above two can be achieved using AppVirality API init callback. 

Use the following block to get the userkey and hasReferrer values. userkey is required to use [AppVirality API](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-API) calls from your backend server.

```java
        AppviralityAPI.getInstance(getApplicationContext(), new AppviralityAPI.UserInstance() {
            @Override
            public void onInstance(AppviralityAPI instance) {
                String userkey = instance.getUserKey();
                boolean hasReferrer = instance.hasReferrer();
                String referralCode = AppviralityAPI.getFriendReferralCode();
            }
        });
```

hasReferrer -  Returns bool value True, if the user has a Referrer.

getUserKey - Returns UserKey as string.

NOTE: [Initialize](https://github.com/appvirality/appvirality-sdk-android/wiki/Personalized-In-App-Referrals#1-imp-before-start-using-appvirality-features-initialize-the-appvirality-sdk-by-calling-appviralityapiinit-in-oncreate-method-of-your-application-splash-activity-class--) the AppVirality SDK before using the above callback.
