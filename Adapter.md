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
```java
public H getItemAtPosition(int position);
```
```java
public void prepend(Item item);
```
```java
public void append(Item item);
```
```java
public void append(Collection<Item> items);
```
```java
public void set(Collection<Item> items);
```
```java
public void remove(int id);
```
```java
public int getItemCount();
```
```java
protected boolean itemHasEqualId(int id, Item item);
```
```java
public Bundle saveInstanceState();
```
```java
public void restoreInstanceState(Bundle bundle);
```