Die Klassen `Photo` und `Comment` implementieren das Parcelable Interface. Dadurch können Objekte in Android performant in ein Format verpackt und entpackt werden (Marshalling bzw. Demarshalling). 

<a href="http://www.developerphil.com/parcelable-vs-serializable/">Performance: Parcelable vs Serializable</a>

Jedenfalls können dadurch Java Objekte über Intents übermittelt werden. Wenn man also eine neue Activity starten und dieser Activity zusätzlich ein Photo Objekt übergeben möchte:

```java
int position = 0;
Photo photo = adapter.getItemAtPosition(position);
Intent intent = new Intent(this, SecondActivity.class);
intent.putExtra("key_photo", photo);
startActivity(intent);
```

In der SecondActivity:

```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Intent intent = getIntent();
        Photo photo = intent.getParcelableExtra("key_photo");
    }
```