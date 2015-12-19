How to get the AppVirality UserKey of an App User?

Know if the App user has a Referrer?

The above two can be achieved using AppVirality API init callback. 

Use the following block to get the userkey and hasReferrer values to user [AppVirality API](https://github.com/appvirality/appvirality-sdk-android/wiki/AppVirality-API) calls from your server.

<pre><code>
        AppviralityAPI.getInstance(getApplicationContext(), new AppviralityAPI.UserInstance() {
            @Override
            public void onInstance(AppviralityAPI instance) {
                String userkey = instance.getUserKey();
                boolean hasReferrer = instance.hasReferrer();
            }
        });
</code></pre> 

hasReferrer -  Returns bool value True, if the user has a Referrer.

getUserKey - Returns UserKey as string.

NOTE:  Available from AppVirality SDK V1.1.7
