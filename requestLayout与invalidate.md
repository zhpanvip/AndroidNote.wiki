## requestLayout 与 invalidate执行效果

自定义CustomEmptyView，并在相关方法中打印日志，如下；

```java
public class CustomEmptyView extends View {
    public CustomEmptyView(Context context) {
        super(context);
    }
		public CustomEmptyView(Context context, @Nullable AttributeSet attrs) {
        super(context, attrs);
    }

    public CustomEmptyView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        super.onMeasure(widthMeasureSpec, heightMeasureSpec);
        Log.i("CustomEmptyView", "onMeasure");
    }

    @Override
    protected void onLayout(boolean changed, int left, int top, int right, int bottom) {
        super.onLayout(changed, left, top, right, bottom);
        Log.i("CustomEmptyView", "onLayout");
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        Log.i("CustomEmptyView", "onDraw");
    }
}    
```

调用CustomEmptyView的invalidate()方法，打印日志如下：

> 2019-03-26 17:32:34.739 8075-8075/com.example.myapplication I/CustomEmptyView: onDraw

调用CustomEmptyView的requestLayout()方法，打印日志如下：

> 2019-03-26 17:33:13.497 8075-8075/com.example.myapplication I/CustomEmptyView: onMeasure
> 2019-03-26 17:33:13.501 8075-8075/com.example.myapplication I/CustomEmptyView: onLayout
> 2019-03-26 17:33:13.503 8075-8075/com.example.myapplication I/CustomEmptyView: onDraw

从打印日志可以看出，调用invalidate方法只会执行View的onDraw方法，而调用requestLayout则会重新走View的绘制流程。

## requestLayout()原理分析

```java
@CallSuper
public void requestLayout() {
    if (mMeasureCache != null) mMeasureCache.clear();
		// 如果此时View的还处于layout之前的阶段，则直接调用ViewRootImpl的
    // requestLayoutDuringLayout方法将当前View进行传递
    if (mAttachInfo != null && mAttachInfo.mViewRequestingLayout == null) {
        ViewRootImpl viewRoot = getViewRootImpl();
        if (viewRoot != null && viewRoot.isInLayout()) {
            if (!viewRoot.requestLayoutDuringLayout(this)) {
                return;
            }
        }
        mAttachInfo.mViewRequestingLayout = this;
    }
		// 更新 mPrivateFlags 变量
    mPrivateFlags |= PFLAG_FORCE_LAYOUT;
    mPrivateFlags |= PFLAG_INVALIDATED;
    
    // 向上递归调用 Parent 的 requestLayout方法，
    if (mParent != null && !mParent.isLayoutRequested()) {
        mParent.requestLayout();
    }
    if (mAttachInfo != null && mAttachInfo.mViewRequestingLayout == this) {
        mAttachInfo.mViewRequestingLayout = null;
    }
}
```

mParent.requestLayout()方法会一层一层的向上递归调用，最终调用ViewRootImpl的requestLayout，代码如下：

```java 
// ViewRootImpl
@Override
public void requestLayout() {
    if (!mHandlingLayoutInLayoutRequest) {\
        // 检查线程，如果不是UI线程则直接抛出异常
        checkThread();
        // 设置mLayoutRequested为true                                  
        mLayoutRequested = true;
        // 调用这个方法，准备开始遍历View树                                  
        scheduleTraversals();
    }
}
```

scheduleTraversals代码多次见到了，比较熟悉。

```java
@UnsupportedAppUsage
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        // mTraversalScheduled 设置为 true
        mTraversalScheduled = true;
        // 通过Handler 发送同步屏障，阻塞非异步消息
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
        // 通过 mChoreographer post一个mTraversalRunnable，等待VSync信号的到来
        mChoreographer.postCallback(
                Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
        notifyRendererOfFramePending();
        pokeDrawLockIfNeeded();
    }
}
```

当收到Vsync信号后则会执行mTraversalRunnable的run方法：

```java
final class TraversalRunnable implements Runnable {
    @Override
    public void run() {
        // 遍历View树
        doTraversal();
    }
}
```





```
void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        // 移除同步屏障
        mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);

				// ...

        //  开启View的绘制流程
        performTraversals();

        if (mProfile) {
            Debug.stopMethodTracing();
            mProfile = false;
        }
    }
}
```

在performTraversals方法中会一次调用performMeasure、performLayout、performDraw。进而调用View的measure、layout和draw方法。

在View的measure方法中，有如下代码：



```java
public final void measure(int widthMeasureSpec, int heightMeasureSpec) {
    // ...
    final boolean forceLayout = (mPrivateFlags & PFLAG_FORCE_LAYOUT) == PFLAG_FORCE_LAYOUT;

		// ...

    if (forceLayout || needsLayout) {
        // first clears the measured dimension flag
        mPrivateFlags &= ~PFLAG_MEASURED_DIMENSION_SET;

        resolveRtlPropertiesIfNeeded();

        int cacheIndex = forceLayout ? -1 : mMeasureCache.indexOfKey(key);
        if (cacheIndex < 0 || sIgnoreMeasureCache) {
            // measure ourselves, this should set the measured dimension flag back
            onMeasure(widthMeasureSpec, heightMeasureSpec);
            mPrivateFlags3 &= ~PFLAG3_MEASURE_NEEDED_BEFORE_LAYOUT;
        } else {
            long value = mMeasureCache.valueAt(cacheIndex);
            // Casting a long to int drops the high 32 bits, no mask needed
            setMeasuredDimensionRaw((int) (value >> 32), (int) value);
            mPrivateFlags3 |= PFLAG3_MEASURE_NEEDED_BEFORE_LAYOUT;
        }
        // ...
        mPrivateFlags |= PFLAG_LAYOUT_REQUIRED;
    }
```

上述代码中通过mPrivateFlags & PFLAG_FORCE_LAYOUT来判断是否要强制布局，在调用requestLayout的时候，有这样一句代码：mPrivateFlags |= PFLAG_FORCE_LAYOUT; 因此，此时forceLayout为true。上述代码的最后一行  mPrivateFlags |= PFLAG_LAYOUT_REQUIRED; 标记了需要layout。

看下layout的代码：

```java
public void layout(int l, int t, int r, int b) {

    // ...
    // 布局是否发生改变
    boolean changed = isLayoutModeOptical(mParent) ? setOpticalFrame(l, t, r, b) : setFrame(l, t, r, b);
    // 发生改变或者标记了PFLAG_LAYOUT_REQUIRED才会走onLayout
    if (changed || (mPrivateFlags & PFLAG_LAYOUT_REQUIRED) == PFLAG_LAYOUT_REQUIRED) {
        onLayout(changed, l, t, r, b);
        // ...
    }
    // ...
}
```



## invalidate()原理分析





参考：https://www.jianshu.com/p/ce30f200209e

https://juejin.cn/post/6844903808594624525


requestLayout()：该方法会递归调用父窗口的requestLayout()方法，直到触发ViewRootImpl的performTraversals()方法，此时mLayoutRequestede为true，会触发onMesaure()与onLayout()方法，不一定会触发onDraw()方法。

invalidate()：该方法递归调用父View的invalidateChildInParent()方法，直到调用ViewRootImpl的invalidateChildInParent()方法，最终触发ViewRootImpl的performTraversals()方法，此时mLayoutRequestede为false，不会触发onMesaure()与onLayout()方法，当时会触发onDraw()方法。

postInvalidate()：该方法功能和invalidate()一样，只是它可以在非UI线程中调用。一般说来需要重新布局就调用requestLayout()方法，需要重新绘制就调用invalidate()方法。