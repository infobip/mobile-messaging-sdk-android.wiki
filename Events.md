The new "Events" feature has been released in Mobile Messaging SDK [version 2.4.0](https://github.com/infobip/mobile-messaging-sdk-android/releases/tag/2.4.0) ([Huawei SDK 1.0.0](https://github.com/infobip/mobile-messaging-sdk-huawei)).
Events are an integration point for our AgentOS engagement platform (formerly Moments). They allow you to track arbitrary user actions and collect arbitrary contextual information represented by event key-value properties. The event data collected on our servers might be later used to:
* build segments of recipients for the Journeys (formerly Flow) message campaigns;
* get insights about user behaviour.

Find more info on [Infobip docs](https://www.infobip.com/docs/people/events).

## Standard events
Standard events are enabled for all the AgentOS users (formerly Moments users) who have Mobile SDK implemented in their mobile app, and you don’t need to perform any additional actions to be able to track them. 
List of standard events:
1. Personalize
2. Depersonalize
3. Install
4. Uninstall
5. App Launch

## Custom events
Custom events are those that you have defined yourself and want to track via Mobile SDK.

### Create event definition
The Event needs to be first defined on the [Portal](https://portal.infobip.com/people/events/definitions). Once defined on Portal side, it can be accepted by Mobile Messaging SDK integrated within your mobile app.
<center><img src="images/EventDefinitionPage.png?raw=true" alt="Event Definition page on Portal"/></center>

### Submit event
According to this event definition, the resulting event can be initialized within your app as follows:
```kotlin
val definitionId = "EventExample"
val properties: MutableMap<String, CustomAttributeValue> = HashMap()
properties["itemCode"] = CustomAttributeValue("I-001")
properties["amount"] = CustomAttributeValue(1500.5)
properties["purchaseDate"] = CustomAttributeValue(Date())
properties["isPremiumUser"] = CustomAttributeValue(true)

val event = CustomEvent(definitionId, properties)
```
<details><summary>expand to see Java code</summary>
<p>

```java
String definitionId = "EventExample";
Map<String, CustomAttributeValue> properties = new HashMap<>();
properties.put("itemCode", new CustomAttributeValue("I-001"));
properties.put("amount", new CustomAttributeValue(1500.5));
properties.put("purchaseDate", new CustomAttributeValue(new Date()));
properties.put("isPremiumUser", new CustomAttributeValue(true));

CustomEvent event = new CustomEvent(definitionId, properties);
```

</p>
</details>

In order to send the event to the server, you have two options to choose from:

1. Using `submitEvent` API with a callback argument in case you need to immediately send an event to the server:
    ```kotlin
    MobileMessaging.getInstance(context).submitEvent(event, object : ResultListener<CustomEvent>() {
           override fun onResult(result: Result<CustomEvent, MobileMessagingError>) {
           if (!result.isSuccess && result.error != null) {
               // handle error
               return
               }
           }
    })
    ```
    <details><summary>expand to see Java code</summary>
    <p>

    ```java
        MobileMessaging.getInstance(context).submitEvent(event, new MobileMessaging.ResultListener<CustomEvent>(){
            @Override
            public void onResult(Result<CustomEvent, MobileMessagingError> result) {
                if (!result.isSuccess() && result.getError() != null) {
                    // handle error
                    return;
                }
            }
        });
    ```
    
    </p>
    </details>
    in this case you have to handle possible connection or server errors, do retries yourself.

2. Using `submitEvent` API without the callback argument:
    ```kotlin
    MobileMessaging.getInstance(context).submitEvent(event)
    ```
    <details><summary>expand to see Java code</summary>
    <p>

    ```java
    MobileMessaging.getInstance(context).submitEvent(event);
    ```
    
    </p>
    </details>
    in this case the Mobile Messaging SDK will eventually send the event to the server, it will also handle possible errors and do retries for you.

After the successful submission, the new event will appear in the Person screen, under the Events tab:
<center><img src="images/EventTabPerson.png?raw=true" alt="Person events"/></center>

> ### Notice
> Please note the "App Launch" and "Install" events on the screenshot above - these events are not custom ones but our **internal standard** events, the Mobile Messaging SDK submits them automatically for you. Full list of standard events is: "App Launch", "Install", "Uninstall", "Personalize", "Depersonalize".