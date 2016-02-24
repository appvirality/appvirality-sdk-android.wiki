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
                // The status of isExistingUser will not be changed until user un-install and re-install the App again
				boolean isExistingUser = instance.isExistingUser();
				Log.i("AV isExisting User: ",""+ isExistingUser);
            }
        });
```

hasReferrer -  Returns bool value True, if the user has a Referrer.

getUserKey - Returns UserKey as string.

isExistingUser - Returns True if the user is an existing user. The status of isExistingUser will not be changed until user un-install and re-install the App again. If you are planing to use this property, please maintain it's value in shared preferences and update the value of shared Preference variable to "True" after showing welcome screen.  

NOTE: [Initialize](https://github.com/appvirality/appvirality-sdk-android/wiki/Personalized-In-App-Referrals#1-imp-before-start-using-appvirality-features-initialize-the-appvirality-sdk-by-calling-appviralityapiinit-in-oncreate-method-of-your-application-splash-activity-class--) the AppVirality SDK before using the above callback.