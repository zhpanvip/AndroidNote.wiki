ViewRootImpl是一个Android视图层次结构的顶部，是View和WindowManager的桥梁。ViewRootImpl与Choreographer协同完成View的绘制，也负责接收底层的触摸事件和对触摸事件的中转分发。

## ViewRootImpl与窗口的添加

在WMS中提到WindowManager在添加窗口的时候会调用WindowManagerGlobal代理的addView方法来添加View。

```java
// WindowManagerGlobal
public void addView(View view, ViewGroup.LayoutParams params,
            Display display, Window parentWindow) {
        ...
        ViewRootImpl root;
        View panelParentView = null;
        
        ...
        // 实例化ViewRootImpl    
        root = new ViewRootImpl(view.getContext(), display);
        view.setLayoutParams(wparams);
        mViews.add(view);
        mRoots.add(root);
        mParams.add(wparams);
        //将View添加到ViewRootImpl,开始绘制view
        root.setView(view, wparams, panelParentView);
        ...
    }
```

WindowManagerGlobal的addView、removeView、UpdateView都是通过ViewRootImpl来执行的。

调用的顺序为 WindowManagerImpl -> WindowManagerGlobal -> ViewRootImpl

而ViewRootImpl的setView如下：



```java
    // ViewRootImpl 
    public void setView(View view, WindowManager.LayoutParams attrs, View panelParentView) {
                ...
                // 添加到Window前先调用requestLayout进行布局，确定收到任何系统事件后重新布局。  
                // requestLayout方法会完成View的绘制流程 
                requestLayout();
                ...
                try {
                    ...
                    // 通过WindowSession完成Window的添加
                    res = mWindowSession.addToDisplay(mWindow, mSeq, mWindowAttributes,
                            getHostVisibility(), mDisplay.getDisplayId(),
                            mAttachInfo.mContentInsets, mAttachInfo.mStableInsets,
                            mAttachInfo.mOutsets, mInputChannel);
                } 
    }
```

mWindowSession类型是IWindowSession，它是一个Binder对象，真正的实现类是Session，也就是说这其实是一次IPC过程，远程调用了Session中的addToDisPlay方法。

```java
    @Override
    public int addToDisplay(IWindow window, int seq, WindowManager.LayoutParams attrs,
            int viewVisibility, int displayId, Rect outContentInsets, Rect outStableInsets,
            Rect outOutsets, InputChannel outInputChannel) {
        return mService.addWindow(this, window, seq, attrs, viewVisibility, displayId,
                outContentInsets, outStableInsets, outOutsets, outInputChannel);
    }
```

这里的mService就是WindowManagerService，也就是说Window的添加请求，最终是通过WindowManagerService来添加的。



### Activity中的Window与ViewRootImpl

Activity的setContentView被调用时窗口还未被添加到WindowManager中，也就是此时的View不会开启测量绘制流程。当Activity的handleResumeActivity方法被调用时才会将DecorView添加到WindowManager。而在windowManager.addView方法中调用到windowManagerGlobal.addView，开始创建初始化ViewRootImpl。也就是上面添加Window的过程。



## ViewRootImpl与View的绘制

ViewRootImpl的requestLayout开启View的绘制流程：



```java
@Override
public void requestLayout() {
    if (!mHandlingLayoutInLayoutRequest) {
        // 检查线程是不是主线程，不是主线程则抛出异常
        checkThread();
        mLayoutRequested = true;
        // 开启绘制流程
        scheduleTraversals();
    }
}
```





```java
    void scheduleTraversals() {
        if (!mTraversalScheduled) {
            mTraversalScheduled = true;
          	// 通过Handler发送同步屏障消息
            mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
            // 通过Choreographer发送一个Runnable，Choreographer接收到Vsync信号后通过异步消息执行Runnable
            mChoreographer.postCallback(
                    Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
            ...
    }
```



```java
    final class TraversalRunnable implements Runnable {
        @Override
        public void run() {
            // 调用doTraversal开启View的绘制
            doTraversal();
        }
    }
```



```java
void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        // 移除同步屏障，让非异步消息能够执行
        mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);
				// 在这里开启View的测量、布局、绘制三大流程
        performTraversals();

       ...
    }
}
```





```java
private void performTraversals() {  
        // 测量  
        performMeasure(childWidthMeasureSpec, childHeightMeasureSpec);
        // 布局
        performLayout(lp, desiredWindowWidth, desiredWindowHeight);
        // 绘制
        performDraw();
        }
        ...
    }  
```





https://www.jianshu.com/p/9da7bfe18374