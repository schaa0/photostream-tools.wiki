Die Bibliothek stellt in der Klasse `BitmapUtils` drei Methoden bereit:

```java 
void recycleBitmapFromImageViewIfNecessary(ImageView imageView)
```

```java 
Bitmap decodeBitmapFromUri(Context context, Uri uri)
```

```java 
byte[] bitmapToBytes(Bitmap bitmap)
```

### recycleBitmapFromImageViewIfNecessary(...)

Mit dieser Methode kann der belegte Speicherplatz für ein nicht mehr verwendetes Bild in einer ImageView freigegeben werden.

### decodeBitmapFromUri(...)

Hiermit kann anhand einer Uri das entsprechende Bild geladen werden.

### bitmapToBytes(...)

Mit dieser Methode kann eine Instanz der Klasse Bitmap in ein Byte Array konvertiert werden. Dies wird beim Senden eines Photos an den Server benötigt.