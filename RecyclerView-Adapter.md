Die Bibliothek stellt zwei Adapter für Photos und Kommentare zur Verfügung. Diese Adapter können mit einer <a target="_blank" href="http://developer.android.com/training/material/lists-cards.html">RecyclerView</a> verwendet werden.

* BasePhotoAdapter
* BaseCommentAdapter

Für detailliertere Beispiele zu den Adaptern bitte das Beispielprojekt <a href="https://github.com/aschattney/photostream-tools/tree/master/examples" target="_blank">Examples</a> anschauen

### BasePhotoAdapter

Dieser Adapter kann verwendet werden um Photos in einer RecyclerView anzuzeigen.
Um diese Klasse verwenden zu können, müssen Sie von dieser Klasse erben.

Beispiel:

```java
public class PhotoAdapter extends BasePhotoAdapter<PhotoAdapter.PhotoViewHolder> {

    private static final float BEGIN_SCALE = 0.5f, BEGIN_ALPHA = 0.1f, MAX = 1.0f;
    private static final int DURATION_IN_MILLIS = 500;

    public PhotoAdapter(){
        super();
    }

    public PhotoAdapter(int cacheSizeInMegaByte) {
        super(cacheSizeInMegaByte);
    }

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
        loadBitmapIntoImageViewAsync(holder, holder.imageView, photo);
    }

    @Override
    protected void onBitmapLoadedIntoImageView(ImageView imageView) {
        // Bild ist in der ImageView gesetzt.
        // Jetzt kann man zum Beispiel noch eine Animation durchführen
        imageView.setScaleX(BEGIN_SCALE);
        imageView.setScaleY(BEGIN_SCALE);
        imageView.setAlpha(BEGIN_ALPHA);
        imageView.animate().scaleX(MAX).scaleY(MAX).alpha(MAX).setDuration(DURATION_IN_MILLIS).start();
    }

    @Override
    public void onViewRecycled(PhotoViewHolder holder) {
        super.onViewRecycled(holder);
        BitmapUtils.recycleBitmapFromImageView(holder.imageView);
    }

}

```

### BaseCommentAdapter

Dieser Adapter kann verwendet werden um Kommentare in einer RecyclerView anzuzeigen.
Um diese Klasse verwenden zu können, müssen Sie von dieser Klasse erben.

Beispiel:

```java
public class CommentAdapter extends BaseCommentAdapter<CommentAdapter.CommentViewHolder> {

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

    static final class CommentViewHolder extends RecyclerView.ViewHolder{

        public TextView commentTextView;

        public CommentViewHolder(View itemView) {
            super(itemView);
            commentTextView = (TextView) itemView.findViewById(R.id.textView);
        }
    }
}
```

### Methoden

<a target="_blank" href="http://aschattney.github.io/photostream-tools-javadoc/hochschuledarmstadt/photostream_tools/adapter/package-summary.html">Javadoc</a>