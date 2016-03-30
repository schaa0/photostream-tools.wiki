Jede Activity, die mit dem Server kommunizieren soll, muss von der Klasse `PhotoStreamActivity` erben. Die Klasse `PhotoStreamActivity` verlangt die Implementierung von zwei Methoden:

```java
void onPhotoStreamServiceConnected(IPhotoStreamClient ...)
```
```java
void onPhotoStreamServiceDisconnected(IPhotoStreamClient ...)
```

### onPhotoStreamServiceConnected(...)

In der Methode `onPhotoStreamServiceConnected(...)` können Callbacks registriert werden.
Beispiel:
```java
public ExampleActivity extends PhotoStreamActivity implements OnPhotoLikeListener {

    ...

    @Override
    public void onPhotoStreamServiceConnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState){
        photoStreamClient.addOnPhotoLikeListener(this);
    }

    ...

}
```

### onPhotoStreamServiceDisconnected(...)
In der Methode `onPhotoStreamServiceDisconnected(...)` **müssen** registrierte Callbacks wieder entfernt werden.
Beispiel:
```java
public ExampleActivity extends PhotoStreamActivity implements OnPhotoLikeListener {

    ...

    @Override
    public void onPhotoStreamServiceDisconnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState){
        photoStreamClient.removeOnPhotoLikeListener(this);
    }

    ...

}
```

### Zusätzliche Methoden

Methode | Beschreibung
-------------------- | ------------
`boolean isConnectedToService()` | Liefert `true` zurück, wenn die Activity mit dem Service verbunden ist
`IPhotoStreamClient getPhotoStreamClient()` | Liefert die Instanz des Clients zurück wenn der Service verbunden ist, ansonsten `null`