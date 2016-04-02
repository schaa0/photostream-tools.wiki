## PhotoStreamService

Ist die App im Hintergrund oder beendet und ein anderer Nutzer sendet ein neues Photo an den Server, dann sendet der PhotoStreamService einen Intent:

`hochschuledarmstadt.photostream_tools.intent.NEW_PHOTO`

Über einen <a target="_blank" href="http://codetheory.in/android-broadcast-receivers/">Broadcast Receiver</a> kann dieser Intent empfangen werden.