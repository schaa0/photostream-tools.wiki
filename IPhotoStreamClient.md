### IPhotoStreamClient

Eine Instanz dieses Typs wird von der Klasse `PhotoStreamService` gekapselt.

Über dieses Interface kann mit dem Server oder der lokalen Datenbank kommuniziert werden.
* Hochladen von Photos
* Abrufen von Photos
* Liken von Photos
* Photos kommentieren
* Kommentare zu einem Photo abrufen
* Senden von Kommentaren
* Suchen von Photos

### Methods

```java
void addOnPhotoLikeListener(OnPhotoLikeListener onPhotoLikeListener)
```
Registriert einen Listener, der aufgerufen wird, wenn ein Photo von dem Nutzer geliked oder disliked wird
```java
void removeOnPhotoLikeListener(OnPhotoLikeListener onPhotoLikeListener)
```
Entfernt den registrierten Listener
```java
void addOnGetCommentsResultListener(OnCommentsResultListener onCommentsResultListener)
```
Registriert einen Listener, der aufgerufen wird wenn Requests abgeschlossen sind, die Kommentare betreffen
```java
void removeOnGetCommentsResultListener(OnCommentsResultListener onCommentsResultListener)
```
Entfernt den registrierten Listener
```java
void addOnPhotosResultListener(OnPhotosResultListener onPhotosResultListener)
```
Registriert einen Listener, der aufgerufen wird wenn Requests abgeschlossen sind, die Photos betreffen
```java
void removeOnPhotosResultListener(OnPhotosResultListener onPhotosResultListener)
```
Entfernt den registrierten Listener
```java
void addOnSearchPhotosResultListener(OnSearchPhotosResultListener onSearchPhotosResultListener)
```
Registriert einen Listener, der aufgerufen wird wenn Requests abgeschlossen sind, die das Suchen nach Photos betreffen
```java
void removeOnSearchPhotosResultListener(OnSearchPhotosResultListener onSearchPhotosResultListener)
```
Entfernt den registrierten Listener
```java
void addOnPhotoUploadListener(OnPhotoUploadListener onPhotoUploadListener)
```
Registriert einen Listener, der aufgerufen wird wenn ein Photo an den Server gesendet wurde
```java
void removeOnPhotoUploadListener(OnPhotoUploadListener onPhotoUploadListener)
```
Entfernt den registrierten Listener
```java
boolean uploadPhoto(byte[] imageBytes, String description) throws IOException, JSONException
```
Sendet ein Photo an den Server mit der angegebenen Beschreibung
```java
void loadPhotos(boolean photosDisplayedInStream)
```
Lädt die erste Seite des Photostreams. `true` übergeben für `photosDisplayedInStream` wenn Photos im lokalen Stream vorhanden sind, ansonsten `false`
```java
void loadMorePhotos()
```
Lädt die nächste Seite des Photostreams
```java
void searchPhotos(String query)
```
Sucht Photos im Stream anhand der Photobeschreibung. Es wird die erste Seite von Photos des Ergebnisses geliefert.
```java
void searchMorePhotos()
```
Lädt Photos der nächsten Seite 
```java
void deletePhoto(Photo photo)
```
Löscht ein Photo aus dem Stream
```java
void likePhoto(int photoId)
```
Liked ein Photo im Stream
```java
void resetLikeForPhoto(int photoId)
```
Entfernt den Like von dem Photo
```java
boolean hasUserLikedPhoto(int photoId)
```
Gibt `true` zurück wenn das Photo aktuell vom Nutzer geliked ist.
```java
void loadComments(int photoId)
```
Startet des Laden von Kommentaren zu einem Photo(anhand der `photoId`) aus dem Stream
```java
void uploadComment(int photoId, String comment)
```
Startet das Senden eines Kommentars an den Server. Der Kommentar wird dem Photo mit der `photoId` zugeordnet.
```java
void deleteComment(Comment comment)
```
Löscht einen Kommentar aus dem Stream
```java
boolean hasOpenRequestsOfType(RequestType requestType)
```
Gibt `true` zurück, wenn momentan ein Request des angegebenen `requestType` noch verarbeitet wird.

### Callbacks

Interface | Verwendung
--------- | ------------
<a href="#onphotoslistener">OnPhotosListener</div>   | Abrufen des Photostreams
<a href="#onphotolikelistener">OnPhotoLikeListener</div>      | Liken oder Disliken eines Photos
<a href="#oncommentslistener">OnCommentsListener</div> | Abrufen von Kommentaren zu einem Photo, Senden von Kommentaren
<a href="#onphotouploadlistener">OnPhotoUploadListener</div>    | Veröffentlichen eines Photos
<a href="#onsearchphotoslistener">OnSearchPhotosListener</div>   | Suchen im Stream nach Photos

<div id="OnPhotosListener"></div>
##### OnPhotosListener
Methode | Beschreibung
--------- | ------------
  `void onPhotosReceived(PhotoQueryResult result)` | Wird aufgerufen wenn das Ergebnis zu dem Funktionsaufruf von `IPhotoStreamClient.getPhotos()` geladen wurde
  `void onReceivePhotosFailed(HttpResult httpResult)` | Wird aufgerufen wenn ein Fehler aufgetreten ist
  `void onNoNewPhotosAvailable()` | Wird aufgerufen wenn keine neuen Photos im Stream enthalten sind nach dem Funktionsaufruf von `IPhotoStreamClient.getPhotos()`.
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

<div id="OnCommentsListener"></div>
#### OnCommentsListener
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
  
<div id="OnSearchPhotosListener"></div>
#### OnSearchPhotosListener
Methode | Beschreibung
--------- | ------------
  `void onSearchedPhotosReceived(PhotoQueryResult result)` | Wird aufgerufen wenn das Ergebnis zu dem Funktionsaufruf von `IPhotoStreamClient.searchPhotos(String query)` geladen wurde
  `void onReceiveSearchedPhotosFailed(String query, HttpResult httpResult)` | Wird aufgerufen wenn dabei ein Fehler aufgetreten ist
  `void onNewPhotoReceived(Photo photo)` | Wird aufgerufen wenn ein eigenes Photo erfolgreich gesendet wurde, oder ein anderer Nutzer ein neues Photo gesendet hat
  `void onPhotoDeleted(int photoId)` | Wird aufgerufen wenn eigenes Photo erfolgreich gelöscht worden ist oder ein anderer Nutzer sein Photo gelöscht hat
  `void onPhotoDeleteFailed(int photoId, HttpResult httpResult)` | Wird aufgerufen wenn beim Löschen eines Photos ein Fehler aufgetreten ist
