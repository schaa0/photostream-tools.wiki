## PhotoStreamService

Ist die App beendet und ein anderer Nutzer sendet ein neues Photo an den Server, dann sendet der PhotoStreamService einen Intent:

`hochschuledarmstadt.photostream_tools.intent.NEW_PHOTO`

Über einen Broadcast Receiver kann dieser Intent empfangen werden.