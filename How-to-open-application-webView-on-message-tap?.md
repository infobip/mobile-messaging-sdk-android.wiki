Next steps will allow you to open url, provided in [custom payload](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Custom-message-payload).

1. Create a broadcast receiver that will open web view when user taps notification:

```java
public class WebContentReceiver extends BroadcastReceiver {

    @Override
    public void onReceive(Context context, Intent intent) {
        Message message = Message.createFrom(intent.getExtras());
        JSONObject customPayload = message.getCustomPayload();
        String url = customPayload != null ? customPayload.optString("url") : "";
        if (!url.isEmpty()) {
            openWebView(context, url);
        }
    }

    private void openWebView(Context context, String url) {
        Intent webViewIntent = new Intent(context, WebViewActivity.class);
        webViewIntent.putExtra(WebViewActivity.EXTRA_URL, url);
        webViewIntent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        context.startActivity(webViewIntent);
    }
}
```

And register this receiver in `AndroidManifest.xml` for `org.infobip.mobile.messaging.NOTIFICATION_TAPPED` event:
```xml
    <application>
       
        ...

        <receiver android:name=".WebContentReceiver" android:exported="false">
            <intent-filter>
                <action android:name="org.infobip.mobile.messaging.NOTIFICATION_TAPPED" />
            </intent-filter>
        </receiver>
  
        ...

    </application>
```

2. Implement web view in new application activity. See details on [official documentation](https://developer.android.com/guide/webapps/webview.html).
Add new activity layout activity_webview.xml:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:baselineAligned="false"
    android:orientation="vertical"
    tools:context=".WebViewActivity">

    <include layout="@layout/toolbar" />

    <WebView
        android:id="@+id/webview"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</LinearLayout>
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
3. Now you can send push message with custom payload and "url" field through [api](https://dev.infobip.com/docs/send-push-notifications) or [portal](https://portal.infobip.com/broadcast)
```javascript
"customPayload":{
   "url": "http://infobip.com/"
}
```
And on tap of this notification WebView with provided url will be opened.

The complete implementation with UI and all other details you can find in our [example application](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Example-application), provided with SDK.