# BucketViewHolder extends BaseViewHolder;

## ` @BindView(R.id.bucket_layout) View bucketLayout;
    @BindView(R.id.bucket_name) TextView bucketName;
    @BindView(R.id.bucket_shot_count) TextView bucketShotCount;
    @BindView(R.id.bucket_shot_chosen) ImageView bucketChosen;


    public BucketViewHolder(View itemView) {
        super(itemView);`

# SpaceItemDecoration extends RecyclerView.ItemDecoration 


## `public void getItemOffsets(Rect outRect, View view, RecyclerView parent, RecyclerView.State state) {
        outRect.left = space;
        outRect.right = space;
        outRect.bottom = space;

        // Add top margin only for the first item to avoid double space between items
        if (parent. getChildAdapterPosition(view) == 0) {
            outRect.top = space;
        }
    }`

# BucketListAdapter extends RecyclerView.Adapter;

## ` // 0 -> 0 shot
        // 1 -> 1 shot;  if 0 or 1, "shot"; if 2+, "shots"
        // 2 -> 2 shots
        String bucketShotCountString = MessageFormat.format(
                holder.itemView.getContext().getResources().getString(R.string.shot_count),
                bucket.shots_count);`
## message format pattern:  <string name="shot_count">{0,choice,0#0 shot|1#1 shot|1&lt;{0} shots}</string>

# BucketListFragment extends Fragment

## ` public static BucketListFragment newInstance() { return new BucketListFragment(); }

    @Nullable
    @Override
    public View onCreateView(LayoutInflater inflater,
                             @Nullable ViewGroup container,
                             @Nullable Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.fragment_fab_recycler_view, container, false);
        ButterKnife.bind(this, view);
        return view;
    }

    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        recyclerView.setLayoutManager(new LinearLayoutManager(getContext()));
        recyclerView.addItemDecoration(new SpaceItemDecoration(
                getResources().getDimensionPixelSize(R.dimen.spacing_medium)));

        BucketListAdapter adapter = new BucketListAdapter(fakeData());
        recyclerView.setAdapter(adapter);

        fab.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View v) {
                // Try replacing the root layout of R.layout.fragment_fab_recycler_view with
                // FragmentLayout to see what Snackbar looks like
                Snackbar.make(v, "Fab clicked", Snackbar.LENGTH_LONG).show();
            }
        });
    }
`