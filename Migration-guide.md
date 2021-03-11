* [Migration from `3.x` to `4.x`](#migration-from-3x-to-4x)
* [Migration from `2.x` to `3.x`](#migration-from-2x-to-3x)
* [Migration from `1.x` to `2.x`](#migration-from-1x-to-2x)


## Migration from `3.x` to `4.x`

If you used previously in-app chat module, method for activation of chat service should be called before opening chat screen. It will start chat service, without it chat configuration will not be updated properly. Detailed instructions in [wiki](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#intro)


## Migration from `2.x` to `3.x`

- Reimport classes `MobileMessagingError` and `Result` (package name changed):
  * old: `import org.infobip.mobile.messaging.mobile.MobileMessagingError;`, new: `import org.infobip.mobile.messaging.mobileapi.MobileMessagingError;`
  * old: `import org.infobip.mobile.messaging.mobile.Result;`, new: `import org.infobip.mobile.messaging.mobileapi.Result;`
- If you used previous chat module, it's completely rewritten and if used should be newly implemented by following guidelines provided [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat)


## Migration from `1.x` to `2.x`

New versions of the SDK introduced breaking changes in API. New APIs were implemented to provide support for new features as well as to imrove overall parity between the SDK, Infobip Portal and the platform. Below you should find a list of changes you will need to do in order to have same features available on the new version of the SDK.

## API changes
#### Events API
| Old name | New name |
| --- | --- |
| `REGISTRATION_CREATED` | [`REGISTRATION_CREATED`](Events#registration_created) *event parameters changed* |
| `USER_DATA_REPORTED` | [`USER_UPDATED`](Events#user_updated) |
| `USER_DATA_ACQUIRED` | Obsolete, use [`USER_UPDATED`](Events#user_updated) or [`MobileMessaging.fetchUser(...)`](Users-and-installations#user) |
| `USER_LOGGED_OUT` | [`DEPERSONALIZED`](Events#depersonalized) |

#### MobileMessaging API
| Old API | New API |
| --- | --- |
| `mobileMessaging.enablePushRegistration()` <br> `mobileMessaging.disablePushRegistration()` <br> `mobileMessaging.isPushRegistrationEnabled()` | configure new value via `installation.setPushRegistrationEnabled(...)` and save installation. Get the setting via `installation.isPushRegistrationEnabled()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.getPushRegistrationId()` | Get the setting via `installation.isPushRegistrationEnabled()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.isPrimaryDevice` <br> `mobileMessaging.setAsPrimaryDevice()` <br> `mobileMessaging.getPrimaryDeviceSetting()`| set new value via `installation.setPrimaryDevice(...)` and save installation. Get the value via `installation.isPrimaryDevice()`. For more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.logout(...)` | `mobileMessaging.depersonalize(...)`, for more details see [Users and installations](Users-and-installations) |
| `mobileMessaging.syncUserData(...)` | Logic was decoupled into `mobileMessaging.saveUser(...)` and `mobileMessaging.personalize(...)` methods to avoid potential problems with person merging and to clarify the intent of explicitly attaching existing device to the person, for more details see [here](Users-and-installations#user) |
| `mobileMessaging.fetchUserData(...)` <br> `mobileMessaging.getUserData()` | `mobileMessaging.fetchUser(...)`, `mobileMessaging.getUser(...)` for more details see [Users and installations](Users-and-installations) |

#### User API
| Old API | New API |
| --- | --- |
| `UserData` class | `User` class |
| `userData.getMsisdn()` (returns `String`) | `user.getPhones()` (returns `Set<String>`) |
| `userData.getEmail()` (returns `String`) | `user.getEmails()` (returns `Set<String>`) |
| `userData.getBirthdate()` | `user.getBirthday()` |
| `userData.getPredefinedUserData()` | Obsolete, use `User` properties |
| `userData.setCustomUserData(...)` <br> `userData.getCustomUserData(...)` <br> `userData.setCustomUserDataElement(...)` <br> `userData.getCustomUserDataValue(...)` <br> `userData.removeCustomUserDataElement(...)` | This same functionality is now covered by custom attributes within `Installation`. Historically, the custom data was stored on the server within Destination model which is not the case now. We highly encourage you to use now custom attributes both at `User` and `Installation` level. For more details see [Users and installations](Users-and-installations) |