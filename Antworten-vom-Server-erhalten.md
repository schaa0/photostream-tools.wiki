Jede Activity, die mit dem Server kommunizieren soll, muss von der Klasse `PhotoStreamActivity` erben. Die Klasse `PhotoStreamActivity` verlangt die Implementierung von zwei Methoden:

```java
void onPhotoStreamServiceConnected(IPhotoStreamClient ...)
```
```java
void onPhotoStreamServiceDisconnected(IPhotoStreamClient ...)
```

### Activity Lebenszyklus

#### Starten der Activity
```java
onCreate()
onStart()
onResume()
onPhotoStreamServiceConnected()
```
#### Wechseln des Orientierungsmodus (Portrait => Landscape || Landscape => Portrait)
```java
onPause()
onSaveInstanceState()
onStop()
onPhotoStreamServiceDisconnected()
onDestroy()
--------------------------------------
onCreate()
onStart()
onResume()
onPhotoStreamServiceConnected()
```

#### Beenden der Activity (Back Button)
```java
onPause()
onStop()
onPhotoStreamServiceDisconnected()
onDestroy()
```

Die Verbindung zu dem Service wird erst getrennt, wenn die Activity tatsächlich beendet wird. Wird die Activity nur in den Hintergrund gebracht (z.B. durch Home-Button oder Starten einer neuen Activity), dann bleibt in der pausierten Activity die Verbindung zu dem Service erhalten!

In der Methode `onPhotoStreamServiceConnected(...)` können Callbacks/Listener registriert werden.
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

In der Methode `onPhotoStreamServiceDisconnected(...)` **müssen** registrierte Callbacks wieder entfernt werden. Wird dies nicht durchgeführt, entsteht ein Memory Leak. Das bedeutet, dass die Instanz des Callbacks(hier die Activity) in dem Fall vom Garbage Collector nicht aus dem Speicher entfernt werden kann, weil der Service eine längere Lebenszeit besitzt und noch eine Referenz auf die Activity hält.

Entfernen des Callbacks vom Service:
```java
public ExampleActivity extends PhotoStreamActivity implements OnPhotoLikeListener {

    ...

    @Override
    public void onPhotoStreamServiceDisconnected(IPhotoStreamClient photoStreamClient){
        photoStreamClient.removeOnPhotoLikeListener(this);
    }

    ...

}
```

### Weitere Methoden
<a target="_blank" href="http://aschattney.github.io/photostream-tools-javadoc/hochschuledarmstadt/photostream_tools/package-summary.html">Javadoc</a>