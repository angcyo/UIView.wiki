# UIIViewImpl

实现了试图最基本的功能, 生命周期.

## 生命周期
```java
    @Override
    public void onViewCreate() {
        //创建IView的时候, 执行一次
    }

    @Override
    public void onViewLoad() {
        //创建IView后, 执行一次
    }

    @Override
    public void onViewShow() {
        //IView,最前显示的时候, 就会执行. 多次; 比如:startIView之后, showIView之后, 都会执行此方法.
    }

    @Override
    public void onViewHide() {
        //IView隐藏的时候, 就会执行. 多次. 比如:finishIView之后, hideIView之后, 都会执行.
    }

    @Override
    public void onViewUnload() {
        //IView卸载之后, 从ViewGroup中remove之后, 会执行一次.
    }
```

## 进场动画
以下动画, 默认实现. 直接覆盖, 即可重写. 返回null , 表示没有动画. 不执行动画. 

_注意:伴随动画作用在下一层的IView上_
```java
@Override
    public Animation loadStartAnimation() {
        L.d(this.getClass().getSimpleName(), "loadStartAnimation: ");
        TranslateAnimation translateAnimation = new TranslateAnimation(Animation.RELATIVE_TO_SELF, 1f, Animation.RELATIVE_TO_SELF, 0,
                Animation.RELATIVE_TO_SELF, 0f, Animation.RELATIVE_TO_SELF, 0f);
        setDefaultConfig(translateAnimation);
        return translateAnimation;
    }

    @Override
    public Animation loadFinishAnimation() {
        L.d(this.getClass().getSimpleName(), "loadFinishAnimation: ");
        TranslateAnimation translateAnimation = new TranslateAnimation(Animation.RELATIVE_TO_SELF, 0, Animation.RELATIVE_TO_SELF, 1f,
                Animation.RELATIVE_TO_SELF, 0f, Animation.RELATIVE_TO_SELF, 0f);
        setDefaultConfig(translateAnimation);
        return translateAnimation;
    }

    @Override
    public Animation loadShowAnimation() {
        L.d(this.getClass().getSimpleName(), "loadShowAnimation: ");
        return loadStartAnimation();
    }

    @Override
    public Animation loadHideAnimation() {
        L.d(this.getClass().getSimpleName(), "loadHideAnimation: ");
        return loadFinishAnimation();
    }

    @Override
    public Animation loadOtherExitAnimation() {
        L.d(this.getClass().getSimpleName(), "loadOtherExitAnimation: ");
        TranslateAnimation translateAnimation = new TranslateAnimation(Animation.RELATIVE_TO_SELF, 0, Animation.RELATIVE_TO_SELF, -1f,
                Animation.RELATIVE_TO_SELF, 0f, Animation.RELATIVE_TO_SELF, 0f);
        setDefaultConfig(translateAnimation);
        return translateAnimation;
    }

    @Override
    public Animation loadOtherEnterAnimation() {
        L.d(this.getClass().getSimpleName(), "loadOtherEnterAnimation: ");
        TranslateAnimation translateAnimation = new TranslateAnimation(Animation.RELATIVE_TO_SELF, -1f, Animation.RELATIVE_TO_SELF, 0,
                Animation.RELATIVE_TO_SELF, 0f, Animation.RELATIVE_TO_SELF, 0f);
        setDefaultConfig(translateAnimation);
        return translateAnimation;
    }

    @Override
    public Animation loadOtherHideAnimation() {
        return loadOtherExitAnimation();
    }

    @Override
    public Animation loadOtherShowAnimation() {
        return loadOtherEnterAnimation();
    }

    @Override
    public Animation loadLayoutAnimation() {
        L.d(this.getClass().getSimpleName(), "loadLayoutAnimation: ");
        TranslateAnimation translateAnimation = new TranslateAnimation(Animation.RELATIVE_TO_PARENT, -1f,
                Animation.RELATIVE_TO_PARENT, 0f,
                Animation.RELATIVE_TO_PARENT, 0f, Animation.RELATIVE_TO_PARENT, 0f);
        setDefaultConfig(translateAnimation);
        return translateAnimation;
    }

```

### 对话框的支持
对话框是一个特殊的IView, 需要特殊的属性. 并且背景是一个可以变暗的ViewGroup, 可以点击.可以变暗等.
```java

    @Override
    public boolean isDialog() {
        return false;
    }

    @Override
    public boolean isDimBehind() {
        return true;
    }

    @Override
    public boolean canCanceledOnOutside() {
        return true;
    }

    @Override
    public boolean canTouchOnOutside() {
        return true;
    }

    @Override
    public boolean canCancel() {
        return true;
    }
```

### 对 [UIViewPager](https://github.com/angcyo/UIView/wiki/UIViewPager) 的支持
当你使用UIViewPager之后, 并且Item使用了IView.
那么,你可以使用以下2个生命周期,准确的控制Item的显示和隐藏.

```java
    /**
     * 此方法只在UIVIewPager中会调用, 当前IView显示时
     */
    @Override
    public void onShowInPager(UIViewPager viewPager) {

    }

    /**
     * 此方法只在UIVIewPager中会调, 当前IView隐藏时
     */
    @Override
    public void onHideInPager(UIViewPager viewPager) {

    }
```

## 对 onActivityResult 的支持
直接从写此方法,即可得到回调. 
```java
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {

    }
```
