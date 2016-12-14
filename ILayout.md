# ILayout

用来管理IView, 提供IView的生命周期.

唯一实现类 '[UILayoutImpl](https://github.com/angcyo/UIView/wiki/UILayoutImpl)'

```java
public interface ILayout {

    /**
     * 开始一个IView, 返回创建的View, 执行动画
     */
    View startIView(IView iView, boolean needAnim);

    View startIView(IView iView);

    /**
     * 移除View
     */
    void finishIView(View view, boolean needAnim);

    void finishIView(View view);

    void finishIView(IView iview, boolean needAnim);//2016-12-14

    void finishIView(IView iview);//2016-12-14

    /**
     * 显示一个View
     */
    void showIView(View view, boolean needAnim);

    void showIView(View view);

    /**
     * 替换一个View
     */
    void replaceIView(IView iView, boolean needAnim);

    void replaceIView(IView iView);

    /**
     * 隐藏一个View
     */
    void hideIView(View view, boolean needAnim);

    void hideIView(View view);

    /**
     * 返回Layout
     */
    View getLayout();

    /**
     * 请求返回
     */
    boolean requestBackPressed();
}
```