### IPhotoStreamClient

Über dieses Interface kann mit dem Server oder der lokalen Datenbank kommuniziert werden.
* Hochladen von Photos
* Abrufen von Photos
* Liken von Photos
* Photos kommentieren
* Kommentare zu einem Photo abrufen
* Senden von Kommentaren
* Suchen von Photos

### Callbacks

Interface | Verwendung
--------- | ------------
<a href="#OnPhotosResultListener">OnPhotosResultListener</div>   | Abrufen des Photostreams
<a href="#OnPhotoLikeListener">OnPhotoLikeListener</div>      | Liken oder Disliken eines Photos
<a href="#OnCommentsResultListener">OnCommentsResultListener</div> | Abrufen von Kommentaren zu einem Photo, Senden von Kommentaren
<a href="#OnPhotoUploadListener">OnPhotoUploadListener</div>    | Veröffentlichen eines Photos
<a href="#OnSearchPhotosResultListener">OnSearchPhotosResultListener</div>   | Suchen im Stream nach Photos

<div id="OnPhotosResultListener"></div>
##### OnPhotosResultListener
Methode | Beschreibung
--------- | ------------
  `void onPhotosReceived(PhotoQueryResult result)` | Wird aufgerufen wenn das Ergebnis zu dem Funktionsaufruf von `IPhotoStreamClient.getPhotos()` geladen wurde
  `void onReceivePhotosFailed(HttpResult httpResult)` | Wird aufgerufen wenn ein Fehler aufgetreten ist
  `void onNewPhotoReceived(Photo photo)` | Wird aufgerufen wenn ein eigenes Photo erfolgreich gesendet wurde, oder ein anderer Nutzer ein neues Photo gesendet hat
  `void onPhotoDeleted(int photoId)` | Wird aufgerufen wenn eigenes Photo erfolgreich gelöscht worden ist oder ein anderer Nutzer sein Photo gelöscht hat
  `void onPhotoDeleteFailed(int photoId, HttpResult httpResult)` | Wird aufgerufen wenn beim Löschen eines Photos ein Fehler aufgetreten ist

<div id="OnPhotoLikeListener"></div>
##### OnPhotoLikeListener
Methode | Beschreibung
--------- | ------------
  `void onPhotoLiked(int photoId)` | Wird aufgerufen wenn ein Photo erfolgreich geliked wurde
  `void onPhotoDisliked(int photoId)` | Wird aufgerufen wenn ein Photo erfolgreich disliked wurde
  `void onPhotoLikeFailed(int photoId, HttpResult httpResult)` | Wird aufgerufen wenn ein like bzw dislike fehlschlägt

<div id="OnCommentsResultListener"></div>
#### OnCommentsResultListener
Methode | Beschreibung
------- | ------------
  `void onGetComments(int photoId, List<Comment> comments)` | Wird aufgerufen wenn Kommentare zu einem Photo geladen wurden
  `void onGetCommentsFailed(int photoId, HttpResult httpResult)` | Wird aufgerufen wenn dabei ein Fehler aufgetreten ist
  `void onCommentDeleted(int commentId)` | Wird aufgerufen wenn eigener Kommentar erfolgreich gelöscht worden ist oder ein anderer Nutzer seinen Kommentar gelöscht hat
  `void onCommentDeleteFailed(int commentId, HttpResult httpResult)` | Wird aufgerufen wenn ein eigener Kommentar nicht gelöscht werden konnte
  `void onNewComment(Comment comment)` | Wird aufgerufen wenn ein eigener Kommentar erfolgreich gesendet wurde, oder ein anderer Nutzer einen neuen Kommentar gesendet hat
  `void onSendCommentFailed(HttpResult httpResult)` | Wird aufgerufen wenn beim Senden eines Kommentars ein Fehler aufgetreten ist

<div id="OnPhotoUploadListener"></div>
#### OnPhotoUploadListener

Methode | Beschreibung
--------- | ------------
  `void onPhotoUploaded(Photo photo)` | Wird aufgerufen wenn ein Photo erfolgreich an den Server gesendet wurde
  `void onPhotoUploadFailed(HttpResult httpResult)` | Wird aufgerufen wenn beim Senden eines Photos an den Server ein Fehler aufgetreten ist
  
<div id="OnSearchPhotosResultListener"></div>
#### OnSearchPhotosResultListener
Methode | Beschreibung
--------- | ------------
  `void onSearchedPhotosReceived(PhotoQueryResult result)` | Wird aufgerufen wenn das Ergebnis zu dem Funktionsaufruf von `IPhotoStreamClient.searchPhotos(String query)` geladen wurde
  `void onReceiveSearchedPhotosFailed(String query, HttpResult httpResult)` | Wird aufgerufen wenn dabei ein Fehler aufgetreten ist
  `void onNewPhotoReceived(Photo photo)` | Wird aufgerufen wenn ein eigenes Photo erfolgreich gesendet wurde, oder ein anderer Nutzer ein neues Photo gesendet hat
  `void onPhotoDeleted(int photoId)` | Wird aufgerufen wenn eigenes Photo erfolgreich gelöscht worden ist oder ein anderer Nutzer sein Photo gelöscht hat
  `void onPhotoDeleteFailed(int photoId, HttpResult httpResult)` | Wird aufgerufen wenn beim Löschen eines Photos ein Fehler aufgetreten ist
