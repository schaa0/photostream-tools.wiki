### Photo

Repräsentiert ein Photo aus dem Photostream

Methode | Beschreibung
--------- | ------------
`String getId()`   | Eindeutige Id des Photos
`String getDescription()` | Beschreibung zu dem Photo
`boolean isLiked()` | Liefert zurück ob das Photo vom Nutzer geliked wurde
`boolean isDeletable()` | Wenn der Nutzer der Urheber des Photos ist, dann kann er das Photo löschen
`int getCommentCount()` | Liefert die Anzahl der Kommentare zu dem Photo zurück
`String getImageFilePath()`| Liefert den absoluten Dateipfad zurück unter dem das Photo auf dem Gerät abgespeichert ist

### Comment

Repräsentiert einen Kommentar zu einem Photo

Methode | Beschreibung
--------- | ------------
`String getId()` | Eindeutige Id des Kommentars
`String getPhotoId()` | Liefert die zum Kommentar zugehörige Photo Id
`String getMessage()` | Liefert den Inhalt des Kommentars
`boolean isDeletable()` | Wenn der Nutzer der Urheber des Kommentars ist, dann kann er diesen Kommentar löschen

## QueryResult

### PhotoQueryResult

Repräsentiert eine Seite von Photos aus dem Photostream

Methode | Beschreibung
--------- | ------------
`int getPage()` | Gibt die aktuelle Seite des Streams zurück
`List<Photo> getPhotos()` | Gibt die eine List von Photos zurück, die in der Seite des Streams enthalten sind

### CommentQueryResult

Repräsentiert alle Kommentare zu einem Photo aus dem PhotoStream

Methode | Beschreibung
--------- | ------------
`int getPhotoId()` | Gibt die Photo Id zurück, für die Kommentare abgerufen wurden
`List<Photo> getComments()` | Gibt die Liste von Kommentaren zurück, die zu einem Photo gehören

### HttpResult

Repräsentiert einen Fehler der während eines Http Requests auftreten kann.

Methode | Beschreibung
--------- | ------------
`int getResponseCode()` | Gibt den HTTP Status Code des Fehlers zurück
`String getMessage()` | Fehlernachricht vom Server oder Client