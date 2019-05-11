### [UIFLexBoxLayout](https://github.com/Shamao/Beauty/blob/master/baseui/src/main/java/cc/hiy/baseui/UIFLexBoxLayout.java)
xml 布局  
```<cc.hiy.baseui.flexbox.UIFlexBoxView
        android:id="@+id/ad_flex"
        app:alignItems="center"
        app:alignContent="center"
        app:justifyContent="space_around"
        app:showDivider="middle"
        app:flexWrap="wrap"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:visibility="gone"/>
```

java 代码
1. 创建ViewHolder
```
public class MainAdViewHolder extends FlexBoxViewHolder {

    public MainAdViewHolder(View view) {
        super(view);
        view.setBackgroundColor(Color.RED);
    }

}
```
2. 创建adapter
```
public class MainAdAdapter extends FlexBoxAdapter<MainAdViewHolder> {


    @Override
    public MainAdViewHolder onCreateViewHolder(ViewGroup parent) {
        View view = new View(parent.getContext());
        int size = DisplayUtils.dip2px(parent.getContext(), 40);
        ViewGroup.LayoutParams lp = new ViewGroup.LayoutParams(size,size);
        view.setLayoutParams(lp);
        return new MainAdViewHolder(view);
    }

    @Override
    public void onLayoutView(View itemView, int spanCount, int position) {
        if (position == 5) {
            FlexboxLayout.LayoutParams lp = (FlexboxLayout.LayoutParams) itemView.getLayoutParams();
            lp.setWrapBefore(true);
            itemView.setLayoutParams(lp);
        }
    }

    @Override
    public void onBindViewHolder(MainAdViewHolder holder, int position) {

    }

    @Override
    public int getCount() {
        return 10;
    }
}

```
3. 关联adapter

```
       mAdFlex = findViewById(R.id.ad_flex);
       mAdFlex.setAdapter(new MainAdAdapter());
```
#### 支持功能
1. 该类单纯封装了flexBoxLayout，完全集成了其全部的功能， 简化addView()的操作
2. 缺点: 目前展示还没有支持局部刷新 还未支持duo