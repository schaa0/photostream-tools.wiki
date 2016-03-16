Jede Activity, die mit dem Server kommunizieren soll, muss von der Klasse `PhotoStreamActivity` erben. Die Klasse `PhotoStreamActivity`verlangt die Implementierung von zwei Methoden:

* `void onPhotoStreamServiceConnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState)`
* `void onPhotoStreamServiceDisconnected(IPhotoStreamClient photoStreamClient)`

In der Methode `onPhotoStreamServiceConnected(...)` können Callbacks registriert werden.
Beispiel:
```
void onPhotoStreamServiceConnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState){
    photoStreamClient.addOnPhotoLikeListener(this);
}
```

In der Methode `onPhotoStreamServiceDisconnected(...)` **müssen ** registrierte Callbacks wieder entfernt werden.
Beispiel:
```
void onPhotoStreamServiceConnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState){
    photoStreamClient.removeOnPhotoLikeListener(this);
}
```