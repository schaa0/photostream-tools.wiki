Die Bibliothek stellt zwei Adapter für Photos und Kommentare zur Verfügung

* SimplePhotoAdapter
* SimpleCommentAdapter

Für detailliertere Beispiele zu den Adaptern bitte das Beispielprojekt (examples) anschauen

### SimplePhotoAdapter

Dieser Adapter kann verwendet werden um Photos in einer RecyclerView anzuzeigen.
Um diese Klasse verwenden zu können, müssen Sie von dieser Klasse erben.

Beispiel:

```java
public class PhotoAdapter extends SimplePhotoAdapter<PhotoAdapter.PhotoViewHolder> {

    public PhotoAdapter() { }

    static final class PhotoViewHolder extends RecyclerView.ViewHolder {

        public ImageView imageView;

        public PhotoViewHolder(View itemView) {
            super(itemView);
            imageView = (ImageView) itemView.findViewById(R.id.imageView);
        }
    }

    @Override
    public PhotoViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater layoutInflater = LayoutInflater.from(parent.getContext());
        View itemView = layoutInflater.inflate(R.layout.photo_stream_item, parent, false);
        return new PhotoViewHolder(itemView);
    }

    @Override
    public void onBindViewHolder(PhotoViewHolder holder, int position) {
        Photo photo = getItemAtPosition(position);
        BitmapUtils.recycleBitmapFromImageViewIfNecessary(holder.imageView);
        try {
            Bitmap bitmap = BitmapFactory.decodeStream(new FileInputStream(photo.getImageFilePath()));
            holder.imageView.setImageBitmap(bitmap);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onViewRecycled(PhotoViewHolder holder) {
        super.onViewRecycled(holder);
        BitmapUtils.recycleBitmapFromImageViewIfNecessary(holder.imageView);
    }

}

```

### SimpleCommentAdapter

Dieser Adapter kann verwendet werden um Kommentare in einer RecyclerView anzuzeigen.
Um diese Klasse verwenden zu können, müssen Sie von dieser Klasse erben.

Beispiel:

```java
public class CommentAdapter extends SimpleCommentAdapter<CommentAdapter.CommentViewHolder> {

    public CommentAdapter() { }
	
    @Override
    public CommentViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater layoutInflater = LayoutInflater.from(parent.getContext());
        return new CommentViewHolder(layoutInflater.inflate(R.layout.comment_item, parent, false));
    }

    @Override
    public void onBindViewHolder(CommentViewHolder holder, int position) {
        Comment comment = getItemAtPosition(position);
        holder.commentTextView.setText(comment.getMessage());
    }

    public static final class CommentViewHolder extends RecyclerView.ViewHolder{

        public TextView commentTextView;

        public CommentViewHolder(View itemView) {
            super(itemView);
            commentTextView = (TextView) itemView.findViewById(R.id.textView);
        }
    }
}
```

### Zusätzliche Methoden
Die in den folgenden Methoden verwendete Klasse `Item` ist als Platzhalter für die Klassen `Photo` und `Comment` zu verstehen.

```java
public Item getItemAtPosition(int position);
```
Gibt das Item(Photo oder Kommentar) an der entsprechenden Position zurück.
```java
public void prepend(Item item);
```
Fügt ein Item an den Anfang der Liste hinzu.
```java
public void append(Item item);
```
Hängt ein Item an das Ende der Liste an
```java
public void append(Collection<Item> items);
```
Hängt mehrere Items an das Ende der Liste an
```java
public void set(Collection<Item> items);
```
Ersetzt die aktuelle Liste durch `items`
```java
public void remove(int id);
```
Entfernt das Item in der Liste mit der gleichen `id`
```java
public int getItemCount();
```
Gibt die Anzahl der Elemente in der Liste zurück
```java
public Bundle saveInstanceState();
```
Speichert die Liste in ein `Bundle`
```java
public void restoreInstanceState(Bundle bundle);
```
Stellt die Liste aus einem `Bundle` wieder her