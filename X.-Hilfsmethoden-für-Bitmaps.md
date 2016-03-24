Die Bibliothek stellt mit der Klasse `BitmapUtils` folgende Methoden bereit:

```java 
void recycleBitmapFromImageViewIfNecessary(ImageView imageView)
```
Mit dieser Methode kann der belegte Speicherplatz für ein nicht mehr verwendetes Bild in einer ImageView freigegeben werden.

```java 
Bitmap decodeBitmapFromUri(Context context, Uri uri)
```
Anhand einer `uri` wird das entsprechende Bild geladen.

```java
Bitmap decodeBitmapFromAssetFile(Context context, String assetFileName);
```
Anhand des Dateinamens `assetFileName` wird das entsprechende Bild aus dem 'assets' Ordner geladen.

```java
Bitmap decodeBitmapFromFile(Context context, File file)
```
Anhand einer Datei `file` wird das entsprechende Bild geladen.

```java 
byte[] bitmapToBytes(Bitmap bitmap)
```
Mit dieser Methode kann eine Instanz der Klasse Bitmap in ein Byte Array konvertiert werden. Dies wird beim Senden eines Photos an den Server benötigt.