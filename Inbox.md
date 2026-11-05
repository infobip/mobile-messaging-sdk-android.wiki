Inbox allows you to communicate with all active mobile users without dependency on possible poor push deliverability or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Inbox-authorization)

## Installing Inbox components

Use the same SDK version for the core and Inbox modules. If your application already defines a core SDK version variable, reuse it for the Inbox dependency rather than declaring a separate version.

> **Minimum supported version:** Cursor pagination and Inbox deletion require SDK **16.6.0** or later. Use matching versions of the core and Inbox modules.

```groovy
// Shared core/Inbox version.
def mm_sdk_version = '16.6.0'

dependencies {
    implementation("com.infobip:infobip-mobile-messaging-android-sdk:$mm_sdk_version@aar") {
        transitive = true
    }
    implementation("com.infobip:infobip-mobile-messaging-android-inbox-sdk:$mm_sdk_version@aar") {
        transitive = true
    }
}
```
Check published versions [here](https://github.com/infobip/mobile-messaging-sdk-android/releases).

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is case-sensitive data.

Mobile Messaging Inbox SDK provides API for fetching messages.

This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side ([See how to generate JWT](Inbox-authorization)). In order to enable this API, generate JSON Web Token (JWT) for inbox at App Profile configuration page by navigating to "JWT private keys for mobile app inbox" and press "Generate key".

```kotlin
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    null,  // MobileInboxFilterOptions
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
        }
    })
```
  
<details><summary>expand to see Java code</summary>
<p>

```java
MobileInbox.getInstance(this).fetchInbox(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        null,  // MobileInboxFilterOptions
        new MobileMessaging.ResultListener<Inbox>() {
            @Override
            public void onResult(Result<Inbox, MobileMessagingError> result) {
            }
        });
```

</p>
</details>

For Sandbox App Profiles we also provide API that does not require user to be authenticated (uses application code based authorization):

```kotlin
MobileInbox.getInstance(this).fetchInbox(
    "<# externalUserId - some user Id #>",
    null,  // MobileInboxFilterOptions
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
        }
    })
```

<details><summary>expand to see Java code</summary>
<p>

```java
MobileInbox.getInstance(this).fetchInbox(
        "<# externalUserId - some user Id #>",
        null,  // MobileInboxFilterOptions
        new MobileMessaging.ResultListener<Inbox>() {
            @Override
            public void onResult(Result<Inbox, MobileMessagingError> result) {
            }
        });
```

</p>
</details>

This tokenless API removes the JWT requirement, not SDK initialization or registration requirements, and is intended for testing and demo purposes with Sandbox App Profiles. To enable it, choose "Application code" in "Inbox authorization type" on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

The returned `Inbox` contains messages and message counters. Since SDK **16.6.0**, it also exposes `nextCursor`, an opaque cursor for fetching the next page of messages (see [Pagination with cursor](#pagination-with-cursor)).

### Local SDK validation and readiness errors

`MobileMessagingError.getCode()` returns a string, not an enum name or an HTTP status. For Inbox requests:

- [`"20006"` (`InternalSdkError.NO_VALID_REGISTRATION`)](Server-errors#local-sdk-errors-used-by-inbox) means that no valid local push registration is available. Wait for registration before retrying. It is different from the backend's `"NO_REGISTRATION"` error.
- [`"20013"` (`InternalSdkError.INBOX_INVALID_PARAMETERS`)](Server-errors#local-sdk-errors-used-by-inbox) means invalid Inbox parameters. Inspect `getMessage()` and correct the input. The returned string is `"20013"`, **not** `"INBOX_INVALID_PARAMETERS"`.

These local failures have type `SDK_ERROR`, no HTTP status, and may invoke the listener synchronously. A null, empty or blank supplied JWT or external user ID is rejected locally; a blank JWT never falls back to Application Code authorization.

Historically, `"20013"` was a JWT structure error before Android 13.22.x. Current local JWT checks use `"JWT_TOKEN_STRUCTURE_INVALID"` / `"JWT_TOKEN_EXPIRED"`; Inbox validation reuses `"20013"` for a different purpose. See [error-code history](Server-errors#historical-jwt-codes) and the [migration guide](Migration-guide#changes-for-the-jwt-error-codes).

### Possible error responses

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization. 

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case the expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occurred or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:

```kotlin
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    MobileInboxFilterOptions(),  // filtering options or null
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            if (result.error.code == "UNAUTHORIZED") {
                //TODO: I'm pretty sure the JWT token payload is correct here,
                // it's just the token got expired,
                // I will call my backend to reissue the fresh token for me and try again.
            }
        }
    })
```

<details><summary>expand to see Java code</summary>
<p>

```java
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    new MobileInboxFilterOptions(),  // filtering options or null
    new MobileMessaging.ResultListener<Inbox>() {
        @Override
        public void onResult(Result<Inbox, MobileMessagingError> result) {
            if ("UNAUTHORIZED".equals(result.getError().getCode())) {
                //TODO: I'm pretty sure the JWT token payload is correct here,
                // it's just the token got expired,
                // I will call my backend to reissue the fresh token for me and try again.
            }
        }
    }
);
```

</p>
</details>

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `MobileInbox.getInstance(this).fetchInbox(token:externalUserId:options:object:)` instead of `MobileInbox.getInstance(this).fetchInbox(externalUserId:options:object:)`.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MobileInboxFilterOptions.fromDateTime` and less than `MobileInboxFilterOptions.toDateTime`. By default or in case of `null`, filter by date/time is not applied. For example the following `fetchInbox` call would return Inbox messages sent for current day:
 
```kotlin
val now = Date()
val calendar = Calendar.getInstance()
calendar.set(Calendar.HOUR_OF_DAY, 0)
calendar.set(Calendar.MINUTE, 0)
calendar.set(Calendar.SECOND, 0)
calendar.set(Calendar.MILLISECOND, 0)
val startTime = calendar.time
val todaysMessagesFilter = MobileInboxFilterOptions(startTime, now, null, null)
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    todaysMessagesFilter,
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            val inbox = result.data
            // handle error or get inbox data:
            Log.d("inbox", "Total number of messages ${inbox?.countTotal}")
            Log.d("inbox", "Total number of unread messages ${inbox?.countUnread}")
            Log.d("inbox", "Total number of filtered messages ${inbox?.countTotalFiltered}")
            Log.d("inbox", "Total number of unread filtered messages ${inbox?.countUnreadFiltered}")
            Log.d("inbox", "Fetched messages ${inbox?.messages}")
        }})
```

<details><summary>expand to see Java code</summary>
<p>

```java
Date now = new Date();
Calendar calendar = Calendar.getInstance();
calendar.set(Calendar.HOUR_OF_DAY, 0);
calendar.set(Calendar.MINUTE, 0);
calendar.set(Calendar.SECOND, 0);
calendar.set(Calendar.MILLISECOND, 0);
Date startTime = calendar.getTime();
MobileInboxFilterOptions todaysMessagesFilter = new MobileInboxFilterOptions(startTime, now, null, null);
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    todaysMessagesFilter,
    new MobileMessaging.ResultListener<Inbox>() {
        @Override
        public void onResult(Result<Inbox, MobileMessagingError> result) {
            Inbox inbox = result.getData();
            // handle error or get inbox data:
            Log.d("inbox", "Total number of messages " + (inbox != null ? inbox.getCountTotal() : 0));
            Log.d("inbox", "Total number of unread messages " + (inbox != null ? inbox.getCountUnread() : 0));
            Log.d("inbox", "Total number of filtered messages " + (inbox != null ? inbox.getCountTotalFiltered() : 0));
            Log.d("inbox", "Total number of unread filtered messages " + (inbox != null ? inbox.getCountUnreadFiltered() : 0));
            Log.d("inbox", "Fetched messages " + inbox.getMessages());
        }
    }
);
```

</p>
</details>

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. The singular `topic` option filters on the backend and supports cursor pagination starting with **16.6.0**. By default, or in case of `null`, filter by topic is not applied.

```kotlin
val promoMessagesFilter = MobileInboxFilterOptions(null, null, "myPromoTopic", null)
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    promoMessagesFilter,
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            // get messages, message counters from `inbox` or handle `error`
        }})
```

- filtering by a `topics` list can be handy if you want to show messages from several topics together. **Any nonempty `topics` list, including a single item such as `["Offers"]`, retains legacy client-side filtering:** the SDK fetches up to 1,000 messages, filters them locally, and applies a positive `limit` to the matching results. A `null`, zero, or negative limit does not truncate those local matches. This mode does **not** support cursor pagination and does not automatically fetch beyond that batch. Use singular `topic` for backend filtering and pagination. A missing, `null`, or empty `topics` list applies no topic filter; in **16.6.0**, an empty list also honors the requested backend page limit.

```kotlin
val promoMessagesFilter = MobileInboxFilterOptions(null, null, Arrays.asList("myPromoTopic", "myOfferTopic"), null)
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    promoMessagesFilter,
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            // get messages, message counters from `inbox` or handle `error`
        }})
```
<details><summary>expand to see Java code</summary>
<p>

```java
MobileInboxFilterOptions promoMessagesFilter = new MobileInboxFilterOptions(
        null, null, Arrays.asList("myPromoTopic", "myOfferTopic"), null);
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    promoMessagesFilter,
    new MobileMessaging.ResultListener<Inbox>() {
        @Override
        public void onResult(Result<Inbox, MobileMessagingError> result) {
            // get messages, message counters from `inbox` or handle `error`
        }
    }
);
```

</p>
</details>

- limiting the number of returned messages. With no topic filter, an empty `topics` list, or singular `topic`, the SDK sends `limit` to the backend as the requested page size. By default, or when `limit` is `null`, the server returns at most 20 messages. With a nonempty `topics` list, the SDK instead applies a positive `limit` **after** client-side filtering of the fetched batch, as described above. A positive limit is a maximum, not a guarantee that enough matching messages exist.

### Pagination with cursor

> **Available since:** 16.6.0.

Pagination is supported with no topic filter or singular `topic`. A nonblank cursor combined with any nonempty `topics` list, including a single-element list, is rejected locally with `getCode()` returning `"20013"` ([`InternalSdkError.INBOX_INVALID_PARAMETERS`](Server-errors#local-sdk-errors-used-by-inbox)). A missing, `null`, empty, or whitespace-only cursor requests the first page; nonblank cursors are passed through unchanged.

Each fetched `Inbox` contains `nextCursor`. To fetch the next page, pass it as `cursor` in `MobileInboxFilterOptions` together with the **same** `topic`, `fromDateTime` and `toDateTime` used for the previous page. `limit` may change between pages. When `nextCursor` is `null`, there is no further page to fetch.

For a complete implementation that resets pagination when filters change, ignores stale responses and loads additional pages while scrolling, see [`InboxActivity` in the Android example application](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/inbox/java/org/infobip/mobile/messaging/demo/InboxActivity.java).

First page:

```kotlin
val messages = mutableListOf<InboxMessage>()
var nextCursor: String? = null

val firstPageFilter = MobileInboxFilterOptions(null, null, "myPromoTopic", 10)
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    firstPageFilter,
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            if (result.isSuccess) {
                result.data?.let { inbox ->
                    messages.clear()
                    messages.addAll(inbox.messages)
                    nextCursor = inbox.nextCursor
                }
            }
        }
    })
```

Next page:

```kotlin
val cursor = nextCursor ?: return // no more messages
// Keep topic and date filters exactly the same as for the first page.
val nextPageFilter = MobileInboxFilterOptions(null, null, "myPromoTopic", 10, cursor)
MobileInbox.getInstance(this).fetchInbox(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    nextPageFilter,
    object : MobileMessaging.ResultListener<Inbox>() {
        override fun onResult(result: Result<Inbox, MobileMessagingError>) {
            if (result.isSuccess) {
                result.data?.let { inbox ->
                    messages.addAll(inbox.messages)
                    nextCursor = inbox.nextCursor
                }
            } else if (result.error?.code == "INVALID_CURSOR") {
                nextCursor = null
                // The cursor is malformed or does not belong to these filters.
                // Reset pagination and fetch the first page again.
            }
        }
    })
```

<details><summary>expand to see Java code</summary>
<p>

```java
private final List<InboxMessage> messages = new ArrayList<>();
private String nextCursor;

private void fetchFirstPage() {
    MobileInboxFilterOptions options =
            new MobileInboxFilterOptions(null, null, "myPromoTopic", 10);
    MobileInbox.getInstance(this).fetchInbox(
            "<# token - your JWT in Base64 #>",
            "<# externalUserId - some user Id #>",
            options,
            new MobileMessaging.ResultListener<Inbox>() {
                @Override
                public void onResult(Result<Inbox, MobileMessagingError> result) {
                    if (result.isSuccess()) {
                        Inbox inbox = result.getData();
                        messages.clear();
                        messages.addAll(inbox.getMessages());
                        nextCursor = inbox.getNextCursor();
                    }
                }
            });
}

// Call this later, for example when the user scrolls to the end of the list.
private void fetchNextPage() {
    if (nextCursor == null) {
        return;
    }
    MobileInboxFilterOptions options =
            new MobileInboxFilterOptions(null, null, "myPromoTopic", 10, nextCursor);
    MobileInbox.getInstance(this).fetchInbox(
            "<# token - your JWT in Base64 #>",
            "<# externalUserId - some user Id #>",
            options,
            new MobileMessaging.ResultListener<Inbox>() {
                @Override
                public void onResult(Result<Inbox, MobileMessagingError> result) {
                    if (result.isSuccess()) {
                        Inbox inbox = result.getData();
                        messages.addAll(inbox.getMessages());
                        nextCursor = inbox.getNextCursor();
                    } else if (result.getError() != null &&
                            "INVALID_CURSOR".equals(result.getError().getCode())) {
                        nextCursor = null;
                        // The cursor is malformed or does not belong to these filters.
                        // Reset pagination and fetch the first page again.
                    }
                }
            });
}
```

</p>
</details>

Things to keep in mind:

- Treat the cursor as an opaque string. Do not parse it or construct it yourself.
- A cursor belongs to the filters that produced it. A malformed cursor or one reused with a different `topic`, `fromDateTime` or `toDateTime` fails with `MobileMessagingError.code == "INVALID_CURSOR"`. Reset pagination and fetch the first page without a cursor when this error is received.
- The cursor marks a position in the current Inbox; it is not a frozen snapshot. Messages may expire and counters may change between pages.
- `countTotal`, `countUnread`, `countTotalFiltered` and `countUnreadFiltered` describe the complete Inbox or filtered result, not only the current page. They do not depend on the cursor or page limit.
- `nextCursor` is `null` on the last page. It is also `null` for **any nonempty `topics` list, including one item**, because this mode uses client-side filtering without pagination. Use a positive backend page limit when paginating; `limit: 0` does not provide a continuation cursor.

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```kotlin
val messageIds : List<String> = listOf("<# list of message Ids that you consider as seen by the end user #>")
MobileInbox.getInstance(this).setSeen(
    "<# externalUserId - some user Id #>",
    messageIds,
    object : ResultListener<Array<String>>() {
        override fun onResult(result: Result<Array<String>, MobileMessagingError>) {
            if (!result.isSuccess) {
                // retry the call if error occurs
            }}})
```

<details><summary>expand to see Java code</summary>
<p>

```java
List<String> messageIds = Arrays.asList("<# list of message Ids that you consider as seen by the end user #>");
MobileInbox.getInstance(this).setSeen(
    "<# externalUserId - some user Id #>",
    messageIds,
    new ResultListener<String[]>() {
        @Override
        public void onResult(Result<String[], MobileMessagingError> result) {
            if (!result.isSuccess()) {
                // retry the call if error occurs
            }
        }
    }
);
```

</p>
</details>

## Deleting Inbox messages

> **Available since:** 16.6.0.

You can delete one or more Inbox messages for a user. Deletion uses the same authorization as fetching. For production applications, pass the same JWT used by `fetchInbox`; it must be valid for the same External User Id. Obtain a new JWT when it expires.

For a complete UI example with swipe-to-delete, long-press selection and batch deletion, see [`InboxActivity` in the Android example application](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/inbox/java/org/infobip/mobile/messaging/demo/InboxActivity.java) and its [`CustomAdapter`](https://github.com/infobip/mobile-messaging-sdk-android/blob/master/infobip-mobile-messaging-android-demo/src/inbox/java/org/infobip/mobile/messaging/demo/CustomAdapter.java).

```kotlin
val messageIds = arrayOf("<# first message Id #>", "<# second message Id #>")
MobileInbox.getInstance(this).deleteMessages(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    messageIds,
    object : MobileMessaging.ResultListener<Void>() {
        override fun onResult(result: Result<Void, MobileMessagingError>) {
            if (result.isSuccess) {
                // Remove the messages from your UI.
            } else {
                // Handle validation, authentication or request failure.
            }
        }
    })
```

To delete a single message, pass a one-element array to the same `deleteMessages` API:

```kotlin
MobileInbox.getInstance(this).deleteMessages(
    "<# token - your JWT in Base64 #>",
    "<# externalUserId - some user Id #>",
    arrayOf(message.messageId),
    object : MobileMessaging.ResultListener<Void>() {
        override fun onResult(result: Result<Void, MobileMessagingError>) {
            // result.isSuccess means the deletion was accepted.
        }
    })
```

<details><summary>expand to see Java code</summary>
<p>

```java
String[] messageIds = {"<# first message Id #>", "<# second message Id #>"};
MobileInbox.getInstance(this).deleteMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        messageIds,
        new MobileMessaging.ResultListener<Void>() {
            @Override
            public void onResult(Result<Void, MobileMessagingError> result) {
                if (result.isSuccess()) {
                    // Remove the messages from your UI.
                } else {
                    // Handle validation, authentication or request failure.
                }
            }
        });

MobileInbox.getInstance(this).deleteMessages(
        "<# token - your JWT in Base64 #>",
        "<# externalUserId - some user Id #>",
        new String[]{message.getMessageId()},
        new MobileMessaging.ResultListener<Void>() {
            @Override
            public void onResult(Result<Void, MobileMessagingError> result) {
                // result.isSuccess() means the deletion was accepted.
            }
        });
```

</p>
</details>

For Sandbox App Profiles configured with Application Code Inbox authorization, use the overloads without the token:

```kotlin
MobileInbox.getInstance(this).deleteMessages(externalUserId, messageIds, listener)
MobileInbox.getInstance(this).deleteMessages(externalUserId, arrayOf(messageId), listener)
```

### Delete behavior

- **Success**: deletion was accepted. Missing, already deleted and out-of-scope message Ids are also reported as success. Deletion is idempotent, so retrying the same message Ids is safe.
- **Local validation failure**: a blank token or External User Id, an empty message Id array, or any blank message Id is rejected without sending a request. The listener receives an error whose `getCode()` returns `"20013"` ([`InternalSdkError.INBOX_INVALID_PARAMETERS`](Server-errors#local-sdk-errors-used-by-inbox)); inspect `getMessage()` for the invalid parameter.
- **Authentication and authorization failure**: an invalid or expired JWT, a JWT belonging to a different user/application, or an Application Code used for a profile that requires JWT is returned through `MobileMessagingError`.
- **Request or server failure**: inspect `result.getError()` and retry with appropriate backoff. Repeating the same delete request is safe.

> ### Notice
> Deletion is eventually consistent. Shortly after a successful deletion, `fetchInbox` may still return the deleted messages and previous counters. Remove successfully deleted messages from your UI immediately and temporarily filter them out of subsequently fetched pages. Refresh counters from the server rather than permanently decrementing them locally.
