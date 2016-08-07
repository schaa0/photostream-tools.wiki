## PhotoStreamService und BroadcastReceiver

Ist die App im Hintergrund (also nicht beendet) und ein anderer Nutzer sendet ein neues Photo an den Server, dann sendet der PhotoStreamService einen Intent mit der Action:

`hochschuledarmstadt.photostream_tools.intent.NEW_PHOTO`

(auch als Konstante definiert in dem Interface <a href="http://aschattney.github.io/photostream-tools-javadoc/hochschuledarmstadt/photostream_tools/IPhotoStreamClient.html#INTENT_ACTION_NEW_PHOTO_AVAILABLE">IPhotoStreamClient</a>)

Über einen <a target="_blank" href="http://codetheory.in/android-broadcast-receivers/">Broadcast Receiver</a> kann dieser Intent empfangen werden.

## Auszug aus dem Beispielprojekt

### Anlegen des BroadcastReceivers

```java
public class NotificationBroadcastReceiver extends BroadcastReceiver{
    @Override
    public void onReceive(Context context, Intent intent) {
        if (isNewPhotoIntent(intent)){
            // Das empfangene Photo ist im Intent enthalten
            Photo receivedPhoto = intent.getParcelableExtra(IPhotoStreamClient.INTENT_KEY_PHOTO);
            Toast.makeText(context, "Intent empfangen im BroadcastReceiver!", Toast.LENGTH_SHORT).show();
        }
    }

    private boolean isNewPhotoIntent(Intent intent) {
        return intent.getAction().equals(IPhotoStreamClient.INTENT_ACTION_NEW_PHOTO_AVAILABLE);
    }
}
```

### Aktivieren des BroadcastReceivers im Android Manifest
```xml
<application ...>
        ...
        <receiver android:name=".notification.NotificationBroadcastReceiver">
            <intent-filter>
                <action android:name="hochschuledarmstadt.photostream_tools.intent.NEW_PHOTO"/>
            </intent-filter>
        </receiver>
</application>
```