Next steps will allow you to open url, provided in [custom payload](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Custom-message-payload).

1. Register notification tapped receiver, for example in main activity and implement callback to open url in new activity:
```java
public class MainActivity extends AppCompatActivity {
 
    private boolean isReceiverRegistered;
    private final BroadcastReceiver notificationTappedReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            //processing message on tap:
            Message message = Message.createFrom(intent.getExtras());
            String body = message.getBody();
            JSONObject customPayload = message.getCustomPayload();
            String url = customPayload != null ? customPayload.optString("url") : "";
 
            if (!url.isEmpty()) {
                openWebView(url); //if in custom payload field "url" was provided, we will open web view with the value of the field
            }
        }
    };
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        registerReceiver();
    }
 
    protected void onResume() {
        super.onResume();
        registerReceiver();
    }
 
    protected void onPause() {
        LocalBroadcastManager.getInstance(this).unregisterReceiver(notificationTappedReceiver);
        isReceiverRegistered = false;
        super.onPause();
    }
 
    private void registerReceiver() {
        if (isReceiverRegistered) {
            return;
        }
        LocalBroadcastManager.getInstance(this).registerReceiver(notificationTappedReceiver,
        new IntentFilter(Event.NOTIFICATION_TAPPED.getKey()));
        isReceiverRegistered = true;
    }
 
    private void openWebView(String url) {
        Intent webViewIntent = new Intent(this, WebViewActivity.class); //We will open provided url in new activity
        webViewIntent.putExtra(WebViewActivity.EXTRA_URL, url);
        startActivity(webViewIntent);
    }
}
```

2. Implement web view in new application activity. See details on [official documentation](https://developer.android.com/guide/webapps/webview.html).
Add new activity layout activity_webview.xml:
```xml
<?xml version="1.0" encoding="utf-8"?>
<WebView  xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/webview"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
/>
```
Implement new activity class WebViewAcitivity.java and load provided url:
```java

public class WebViewActivity extends AppCompatActivity {
    public static final String EXTRA_URL = "url";
    private WebView webView;
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_webview);
        Intent webViewIntent = getIntent();
        String url = webViewIntent.getStringExtra(EXTRA_URL);
        webView = (WebView) findViewById(R.id.webview);
        webView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                return false;
            }
        });
        WebSettings webSettings = webView.getSettings();
        webSettings.setJavaScriptEnabled(true);
        webView.loadUrl(url);
    }
}
```
3. Now you can send push message with custom payload and "url" field through [api](https://dev.infobip.com/docs/send-push-notifications) or [portal](https://portal.infobip.com/push)
```javascript
"customPayload":{
   "url": "http://infobip.com/"
}
```
And on tap of this notification WebView with provided url will be opened.

The complete implementation with UI and all other details you can find in our [example application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application), provided with SDK.