Um mit einem Fragment auf das Objekt des Typs `IPhotoStreamClient` zugreifen zu können, muss die zu dem Fragment übergeordnete Activity von `PhotoStreamFragmentActivity` erben und das Fragment selbst von `PhotoStreamFragment` erben.

Beispiel zu `PhotoStreamFragmentActivity`:
```java
public class ExampleActivity extends PhotoStreamFragmentActivity {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        if (savedInstanceState == null) {
            FragmentManager fm = getSupportFragmentManager();
            fm.beginTransaction()
              .replace(R.id.container, new ExampleFragment(), ExampleFragment.TAG)
              .commit();
        }

    // Optional
    @Override
    protected void onPhotoStreamServiceConnected(IPhotoStreamClient photoStreamClient, Bundle savedInstanceState) {
        super.onPhotoStreamServiceConnected(photoStreamClient, savedInstanceState);
    }

    // Optional
    @Override
    protected void onPhotoStreamServiceDisconnected(IPhotoStreamClient photoStreamClient) {
        super.onPhotoStreamServiceDisconnected(photoStreamClient);
    }

}
```

Beispiel zu PhotoStreamFragment:
```java
public class ExampleFragment extends PhotoStreamFragment{
   
    public static final String TAG = ExampleFragment.class.getName();

    @Override
    protected void onPhotoStreamServiceConnected(IPhotoStreamClient service, Bundle savedInstanceState) {

    }

    @Override
    protected void onPhotoStreamServiceDisconnected(IPhotoStreamClient service) {

    }

}
```