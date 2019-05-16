#### public static Bitmap transformBitmap(Bitmap origin, IShapeRender shapeRender)
1. 作用 : 提供Bitmap形状变化  
2. 参数 origin 原图  shapeRender 绘制需要裁剪的形状
3. 示例:
```
接口
public interface IShapeRender {

    Bitmap createBitmap(Bitmap origin);

    void drawDst(Canvas canvas);

}

实例化
public class DefaultShapeRender implements IShapeRender {

    @Override
    public Bitmap createBitmap(Bitmap origin) {
        return Bitmap.createBitmap(origin.getWidth(), origin.getHeight(), Bitmap.Config.ARGB_8888);
    }

    @Override
    public void drawDst(Canvas canvas) {
        int width = canvas.getWidth();
        int height = canvas.getHeight();
        Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
        Rect rect = new Rect(0, 0, width, height);
        canvas.drawRect(rect, paint);
    }
}

调用
Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.ic_blue);
mIntroIv.setImageBitmap(BitmapU.transformBitmap(bitmap, new PathShapeRender()));

```