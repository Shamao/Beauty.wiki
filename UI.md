### [UITitleBar](https://github.com/Shamao/Beauty/blob/master/baseui/src/main/java/cc/hiy/baseui/titlebar/UITitleBar.java)
xml 布局  
```<cc.hiy.baseui.titlebar.UITitleBar
        android:id="@+id/title_bar"
        android:layout_width="match_parent"
        android:layout_height="48dp"/>
```

java 代码
```
  mTitleBar = findViewById(R.id.title_bar);
        TitleViewProvider provider = new TitleViewProvider(this);
        provider.setText("习惯广场");
        mTitleBar.updateCenterViewProvider(provider);

        DividerViewProvider dividerViewProvider = new DividerViewProvider(this);
        mTitleBar.updateBottomViewProvider(dividerViewProvider);
```
各View的实现
```
public class TitleViewProvider extends IViewProvider<TextView> {
    @ColorInt
    public static final  int COLOR_333 = 0xFF333333;
    public static final  int DP_16 = 16;

    public TitleViewProvider(Context context) {
        super(context);
    }

    @Override
    TextView onCreateView(Context context) {
        TextView tv = new TextView(context);
        tv.setTextSize(DP_16);
        tv.setTextColor(COLOR_333);
        tv.setGravity(Gravity.CENTER);
        return tv;
    }


    public void setText(CharSequence charSequence) {
        view.setText(charSequence);
    }

    public void setTextSize(int dp) {
        view.setTextSize(dp);
    }

    public void setTextColor(int color) {
        view.setTextColor(color);
    }
}
```
#### 支持功能
1. 动态设置左 右 中 下 四处View， 灵活性较高， 内部仅实现了布局的功能， 具体样式需要外部传入（上 View 个人觉得没有实际的生产环境）
2. 缺点， 没有设置默认的样式 ， 目前没有想到好的实现方式， 不想在TitleBar去设置各View的样式， Titlebar代码会臃肿。 需要在每个activity动态设置  