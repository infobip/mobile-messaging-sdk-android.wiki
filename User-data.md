You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and other nice features.
Library supports set of predefined parameters as well as custom ones.

### Predefined user data
It is possible to set following user details:
* First name
* Last name
* Gender
* Birth date
* MSISDN
* Email
 
```java
UserData userData = new UserData();
userData.setFirstName("John");
userData.setLastName("Smith");
userData.setGender("Male");
userData.setBirthdata("1970-12-31");
userData.setMsisdn("79210000000");
userData.setEmail("john.smith@email.com");

MobileMessaging.getInstance(context).syncUserData(userData);
```

### Custom user data
It is possible to set custom parameters as part of user data.

```java
Map<String, Object> customData = new HashMap<>();
customData.put("myCustomKey1", "myCustomValue1");
customData.put("myCustomKey2", "myCustomValue2");

UserData userData = new UserData();
userData.setCustomUserData(customData);

MobileMessaging.getInstance(context).syncUserData(userData);
```