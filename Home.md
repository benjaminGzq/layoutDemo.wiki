Welcome to the layoutDemo wiki!
#  自定义view

  何时可以获取到全部子view？

##  通过xml布局加载自定义view


  在onFinishInflate方法里能够获取到所有的子view;

This be called after all child view hava been added; they should always be sure to call the super method, so that Android will get call.

```
 @Override
    protected void onFinishInflate() {
        super.onFinishInflate();
        Log.e(TAG, "onFinishInflate: ");
    }
```

##  通过java代码添加自定义view
  添加后就可以获取子view；而无需监听；

```
 public MyRelativeLayout(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        Log.e(TAG, "MyRelativeLayout: ");
        MyTextView myTextView = new MyTextView(context);
        addView(myTextView);
    }
```

  