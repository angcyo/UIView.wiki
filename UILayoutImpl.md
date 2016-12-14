# UILayoutImpl

核心容器, 用来控制IView. 加载IVew 和 IView的生命周期回调.

## 启动 [IView](https://github.com/angcyo/UIView/wiki/IView)
```java
@Override
    public View startIView(final IView iView, boolean needAnim) {

        hideSoftInput();

        //1:inflateContentView, 会返回对应IView的RootLayout
        View rawView = loadViewInternal(iView);
        //2:loadContentView
        iView.loadContentView(rawView);

        final ViewPattern oldViewPattern = getLastViewPattern();
        final ViewPattern newViewPattern = new ViewPattern(iView, rawView);
        mAttachViews.push(newViewPattern);

        startIViewAnim(oldViewPattern, newViewPattern, needAnim);

        return rawView;
    }

    @Override
    public View startIView(IView iView) {
        return startIView(iView, true);
    }
```

## 结束 IVIew
```java
 @Override
    public void finishIView(final View view, boolean needAnim) {
        finishIViewInner(findViewPatternByView(view), needAnim);
    }

    private void finishIViewInner(ViewPattern viewPattern, boolean needAnim) {
        ViewPattern lastViewPattern = findLastShowViewPattern();

        if (viewPattern.isAnimToEnd || isFinishing) {
            return;
        }

        isFinishing = true;

        /*对话框的处理*/
        if (viewPattern.mIView.isDialog() &&
                !viewPattern.mIView.canCancel()) {
            return;
        }

        if (needAnim) {
            viewPattern.isAnimToEnd = true;
            //startViewPatternAnim(viewPattern, lastViewPattern, true, true);
            //startViewPatternAnim(viewPattern, lastViewPattern, false, false);
            topViewFinish(viewPattern, needAnim);
            bottomViewStart(lastViewPattern, viewPattern, needAnim);
        } else {
            if (lastViewPattern != null) {
                lastViewPattern.mIView.onViewShow();

                if (lastViewPattern.mView instanceof ILifecycle) {
                    ((ILifecycle) lastViewPattern.mView).onViewShow();
                }
            }
            removeViewPattern(viewPattern);
        }
        mLastShowViewPattern = lastViewPattern;
    }

    @Override
    public void finishIView(View view) {
        finishIView(view, true);
    }

    @Override
    public void finishIView(IView iview) {
        finishIView(iview, true);
    }

    @Override
    public void finishIView(IView iview, boolean needAnim) {
        finishIViewInner(findViewPatternByIView(iview), needAnim);
    }
```

## 隐藏和显示 IView
```java
 @Override
    public void showIView(final View view, final boolean needAnim) {
        final ViewPattern viewPattern = findViewPatternByView(view);
        if (viewPattern == null) {
            return;
        }

        if (viewPattern == mLastShowViewPattern) {
            return;
        }

        if (!isAttachedToWindow) {
            post(new Runnable() {
                @Override
                public void run() {
                    showIView(view, needAnim);
                }
            });
            return;
        }

        //viewPattern.mView.setVisibility(VISIBLE);
        viewPattern.mView.bringToFront();
        mLastShowViewPattern = viewPattern;

        mAttachViews.remove(viewPattern);
        mAttachViews.push(viewPattern);

        if (viewPattern.mIView.isDialog()) {
            startDialogAnim(viewPattern, needAnim ? viewPattern.mIView.loadShowAnimation() : null, new Runnable() {
                @Override
                public void run() {
                    viewPattern.mIView.onViewShow();
                }
            });
        } else {
            if (mLastShowViewPattern != null) {
                final ViewPattern lastShowViewPattern = mLastShowViewPattern;
                safeStartAnim(lastShowViewPattern.mView, needAnim ? viewPattern.mIView.loadOtherHideAnimation() : null, new Runnable() {
                    @Override
                    public void run() {
                        //lastShowViewPattern.mView.setVisibility(INVISIBLE);
                        lastShowViewPattern.mIView.onViewHide();
                    }
                });
            }
            safeStartAnim(viewPattern.mView, needAnim ? viewPattern.mIView.loadShowAnimation() : null, new Runnable() {
                @Override
                public void run() {
                    viewPattern.mIView.onViewShow();
                }
            });
        }
    }

    @Override
    public void showIView(View view) {
        showIView(view, true);
    }

    @Override
    public void hideIView(final View view, boolean needAnim) {
        final ViewPattern viewPattern = findViewPatternByView(view);
        if (viewPattern.mIView.isDialog()) {
            finishDialogAnim(viewPattern, needAnim ? viewPattern.mIView.loadHideAnimation() : null, new Runnable() {
                @Override
                public void run() {
                    //viewPattern.mView.setVisibility(INVISIBLE);
                    viewPattern.mIView.onViewHide();
                }
            });
        } else {
            //隐藏的时候, 会错乱!!! 找不到之前显示的View, 慎用隐藏...
            safeStartAnim(view, needAnim ? viewPattern.mIView.loadHideAnimation() : null, new Runnable() {
                @Override
                public void run() {
                    //viewPattern.mView.setVisibility(INVISIBLE);
                    viewPattern.mIView.onViewHide();
                }
            });
        }
    }

    @Override
    public void hideIView(View view) {
        hideIView(view, true);
    }
```

## 替换 IView
```java
  @Override
    public void replaceIView(IView iView, boolean needAnim) {
        if (mLastShowViewPattern != null) {
            safeStartAnim(mLastShowViewPattern.mView, needAnim ? mLastShowViewPattern.mIView.loadFinishAnimation() : null, new Runnable() {
                @Override
                public void run() {
                    mLastShowViewPattern.mIView.onViewHide();
                    mLastShowViewPattern.mIView.onViewUnload();
                    removeView(mLastShowViewPattern.mView);
                    mAttachViews.remove(mLastShowViewPattern);
                }
            });
        }

        View rawView = loadViewInternal(iView);
        final ViewPattern newViewPattern = new ViewPattern(iView, rawView);
        mAttachViews.push(newViewPattern);
        mLastShowViewPattern = newViewPattern;

        mLastShowViewPattern.mIView.onViewLoad();
        safeStartAnim(mLastShowViewPattern.mView, needAnim ? mLastShowViewPattern.mIView.loadStartAnimation() : null, new Runnable() {
            @Override
            public void run() {
                mLastShowViewPattern.mIView.onViewShow();
                mLastShowViewPattern.mView.bringToFront();
            }
        });
    }

    @Override
    public void replaceIView(IView iView) {
        replaceIView(iView, true);
    }
```