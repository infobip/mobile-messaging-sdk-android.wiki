Infobip platform creates an empty user profile as soon as device registers on the platform. You can enrich this user profile using the SDK APIs. Example below explains how to set `firstName`, `lastName`, `email` and `phoneNumber` using user personalization:

```kotlin
val userIdentity = UserIdentity()
userIdentity.phones = HashSet(listOf("79210000000"))
userIdentity.emails = HashSet(listOf("john.doe@infobip.com"))
            
val userAttributes = UserAttributes()
userAttributes.firstName = "John"
userAttributes.lastName = "Doe"
            
MobileMessaging.getInstance(this).personalize(
        userIdentity,
        userAttributes,
        true,  // forceDepersonalize
        object : MobileMessaging.ResultListener<User>() {
            override fun onResult(result: Result<User, MobileMessagingError>) {
                if (result.isSuccess) {
                    // user personalized
                } else {
                    // handle non null error
                    Log.e("TAG", result.error.code + ", " + result.error.message)
                }
            }
        })
```

<details><summary>expand to see Java code</summary>
<p>

```java
UserIdentity userIdentity = new UserIdentity();
userIdentity.setPhones(new HashSet<>(Arrays.asList("79210000000"));
userIdentity.setEmails(new HashSet<>(Arrays.asList("john.doe@infobip.com"));

UserAttributes userAttributes = new UserAttributes();
userAttributes.setFirstName("John");
userAttributes.setLastName("Doe");

MobileMessaging.getInstance(context).personalize(
        userIdentity,
        userAttributes,
        true,  // forceDepersonalize
        new MobileMessaging.ResultListener<User>() {
            @Override
            public void onResult(Result<User, MobileMessagingError> result) {
                if (result.isSuccess()) {
                    // user personalized
                } else {
                    // handle non null error
                    Log.e(TAG, result.getError().getCode() + ", " + result.getError().getMessage());
                }
            }
        });
```

</p>
</details>

> ### Notice
> Personalizing relates to user login functionality, while saving user data relates to user's app registration process as it requires non-assigned user identity. Read more [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id).

Afterwards you should be able to find this user profile at [Infobip Portal](https://portal.infobip.com/people/people) using for example the `phoneNumber` provided via the SDK:

<center><img src="images/SearchPerson.png" alt="Seaching for user profile"></center>

Then you can click on that user in order to see the user profile. You should see your `firstName` and `lastName` there as well as `phoneNumber` and `email` under destinations tab. Destinations should also contain the device which your application is installed to:

<center><img src="images/UserProfile.png" alt="User profile"></center>

You can then click `START CONVERSATION` button in the user profile and start sending messages to this user.

You can find more details about further profiling and at [Users and installations](Users-and-installations).
