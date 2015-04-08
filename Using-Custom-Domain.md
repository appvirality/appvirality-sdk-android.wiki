<H3>[Optional]Custom Domain for Share Link</H3>

Landing page URL can be customized with your brand domain name. Add CNAME record in your domain DNS settings to show your custom domain name in social action share URL(i.e. Landing page URL). 

To achieve this you have to do the following 2 steps

1) Point your CNAME record to "r.appvirality.com"

Example: if your domain is "example.com" you want to see your Appvirality landing page or share url starting with this domain "r.example.com" , then add CNAME record with host name as "r" and point to "r.appvirality.com"

2) Let us know that you are using custom domain for landing page(i.e share link) using your Appvirality dashboard. Enter your custom URL(domain) in your app settings page.

a) Go to your app settings in AppVirality Dashboard

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/App-settings_custom_domain.jpg?raw=true "App settings")

b) Click on Advanced settings to enter your custom domain

![Alt text](https://github.com/appvirality/appvirality-sdk-android/blob/master/images/Advance-settings-customdomain.jpg?raw=true "Advanced settings")

Example: In this case you have to enter "r.example.com"

That's it. All your social action url will use this custom domain.
