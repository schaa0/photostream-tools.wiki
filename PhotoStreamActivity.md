Jede Activity, die mit dem Server kommunizieren soll, muss von der Klasse `PhotoStreamActivity` erben. Die Klasse `PhotoStreamActivity` verlangt die Implementierung von zwei Methoden:

```java
void onPhotoStreamServiceConnected(IPhotoStreamClient ...)
```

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

```java
void onPhotoStreamServiceDisconnected(IPhotoStreamClient ...)
```

In der Methode `onPhotoStreamServiceDisconnected(...)` **müssen** registrierte Callbacks wieder entfernt werden. Wird dies nicht durchgeführt, entsteht ein Memory Leak. Das bedeutet, dass die Instanz des Callbacks(hier die Activity) vom Garbage Collector nicht aus dem Speicher entfernt werden kann, weil `photoStreamClient` noch eine Referenz auf die Activity hält.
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