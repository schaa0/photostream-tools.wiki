## PhotoStreamService

Ist die App im Hintergrund oder beendet und ein anderer Nutzer sendet ein neues Photo an den Server, dann sendet der PhotoStreamService einen Intent mit der Action:

`hochschuledarmstadt.photostream_tools.intent.NEW_PHOTO`

(auch als Konstante definiert in dem Interface <a href="http://aschattney.github.io/photostream-tools-javadoc/hochschuledarmstadt/photostream_tools/IPhotoStreamClient.html#INTENT_ACTION_NEW_PHOTO_AVAILABLE">IPhotoStreamClient</a>)

Über einen <a target="_blank" href="http://codetheory.in/android-broadcast-receivers/">Broadcast Receiver</a> kann dieser Intent empfangen werden.