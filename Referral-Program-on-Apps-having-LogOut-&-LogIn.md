Running Referral program on Mobile Apps having LogIn and Logout functionality is a challenge.  Sometimes, multiple users by logging in and logging out with different email ids would use a single mobile device.  In such cases handling fraud would be a difficult task. Usually referral programs will be designed by treating the mobile device as personal and which will be tightly linked up with a user until the device reset and all the device parameters will be cross checked before rewarding the user to make sure that existing users should not be treated as new users. 

Where as for App’s having Login & LogOut features and having chance that multiple users can use the same device, we can’t tightly couple the device with single user. Hence we can’t use device parameters for fraud verification. To deal with such situation, we have to use OTP check, to deal with fraud. 

AppVirality handles such situation by providing two SDK methods. These SDK methods need to be executed when a user clicks on LogOut button.
```java
AppviralityAPI.LogOut(getApplicationContext());
 AppviralityAPI.init(getApplicationContext());
```
#### Things to be taken care before running referral program on Apps having Login & LogOut:

1. Having OTP verification in Refer & Earn screen, So that the verification would get completed before users starts referring his friends.
2. Reach out to AppVirality support and ask them for necessary fraud checks to be disabled to allow multiple users to use single device.
3. Implement the following method in logout button click event to allow multiple users to use single device.

```java
AppviralityAPI.LogOut(getApplicationContext());
AppviralityAPI.init(getApplicationContext());
```
