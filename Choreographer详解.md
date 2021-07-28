在Android 4.1版本之前，由于屏幕的绘制没有一个良好的绘制周期和缓冲，丢帧和屏幕撕裂的问题非常严重。Android4.1版本之后引入了Vsync、TripleBuffer和Choreographer来优化显示性能。

Choreographer与Vsync配合，为上层APP的渲染提供一个稳定的Message处理时机。目前大部分手机都是60Hz的刷新率，即16.6ms刷新一次。系统为了配合屏幕的刷新频率，将Vsync的周期也设置为16.6ms。每隔16.6ms，Vsync信号就会唤醒Chroeographer来执行APP的绘制操作。



Choreographer 扮演 Android 渲染链路中承上启下的角色：

- **承上** 负责接收和处理APP的各种更新消息和回调，等到Vsync到来时统一处理。比如集中处理Input事件、Animation、Traversal(measure、layout、draw)，判断卡顿掉帧情况，记录Callback耗时等。

- **启下** 负责请求和接收Vsync信号。

 **Choreographer + SurfaceFlinger + Vsync + TripleBuffer** 这一套从上到下的机制，保证了 Android App 可以以一个稳定的帧率运行，减少帧率波动带来的不适感.



## Choreographer 的初始化



Choreographer的初始化是使用ThreadLocal，可以看到，在ThreadLocal的初始化值时候实例化了Choreographer

```java
// Thread local storage for the choreographer.
private static final ThreadLocal<Choreographer> sThreadInstance =
        new ThreadLocal<Choreographer>() {
    @Override
    protected Choreographer initialValue() {
        // 获取当前线程Looper
        Looper looper = Looper.myLooper();
        if (looper == null) {
            throw new IllegalStateException("The current thread must have a looper!");
        }
        // 实例化Choreographer
        return new Choreographer(looper);
    }
};
```

从上述代码可以看到，每个Looper都有自己的Choreographer，其他线程发送的回调只能运行在对应的Choreographer所属的Looper线程上。



可以通过Choreographer的getInstance方法从ThreadLocal中获取Choreographer

```java
public static Choreographer getInstance() {
    return sThreadInstance.get();
}
```

在ViewRootImpl的构造方法中就有此代码：

```java
public ViewRootImpl(Context context, Display display) {
    ...
    mChoreographer = Choreographer.getInstance();

}
```

Choreographer的构造方法如下：

```java
private Choreographer(Looper looper) {
    mLooper = looper;
    // 初始化FrameHandler
    mHandler = new FrameHandler(looper);
    // 根据是否使用了VSYNC来创建一个FrameDisplayEventReceiver
    mDisplayEventReceiver = USE_VSYNC ? new FrameDisplayEventReceiver(looper) : null;
    mLastFrameTimeNanos = Long.MIN_VALUE;

    mFrameIntervalNanos = (long)(1000000000 / getRefreshRate());
    // CALLBACK_LAST + 1 = 4，创建一个容量为4的CallbackQueue数组，用来存放4种不同的Callback
    mCallbackQueues = new CallbackQueue[CALLBACK_LAST + 1];
    for (int i = 0; i <= CALLBACK_LAST; i++) {
        mCallbackQueues[i] = new CallbackQueue();
    }
}
```

上述代码中先创建了一个Handler，接着使用USE_VSYNC查看是否使用了Vsync同步机制。如果是，则创建一个FrameDisplayEventReceiver对象用来请求并接受Vsync事件。

接着，创建了一个大小为4的数组，用于保存不同类型的Callback,有如下四种：



```java
    /**
     *输入Callback类型，Runs first.
     */
    public static final int CALLBACK_INPUT = 0; 

    /**
     * 动画Callback类型，Runs before traversals.
     */
    public static final int CALLBACK_ANIMATION = 1;

    /**
     * View绘制Callback类型，处理layout和draw.  Runsafter all other 
     * asynchronous messages have been handled.
     */
    public static final int CALLBACK_TRAVERSAL = 2;

    /**
     * 提交Callback类型.  Handles post-draw operations for the frame.
     * Runs after traversal completes.  
     */
    public static final int CALLBACK_COMMIT = 3;
```



Vsync的注册、申请、接收都是通过FrameDisplayEventReceiver实现的。 FrameDisplayEventReceiver 继承 DisplayEventReceiver ， 有三个比较重要的方法，代码如下：



```java
private final class FrameDisplayEventReceiver extends DisplayEventReceiver
        implements Runnable {
    private boolean mHavePendingVsync;
    private long mTimestampNanos;
    private int mFrame;

    public FrameDisplayEventReceiver(Looper looper) {
        super(looper);
    }

    // Vsync信号回调
    @Override
    public void onVsync(long timestampNanos, int builtInDisplayId, int frame) {

        if (builtInDisplayId != SurfaceControl.BUILT_IN_DISPLAY_ID_MAIN) {
            // 请求Vsync信号
            scheduleVsync();
            return;
        }

        long now = System.nanoTime();
        if (timestampNanos > now) {
            Log.w(TAG, "Frame time is " + ((timestampNanos - now) * 0.000001f)
                    + " ms in the future!  Check that graphics HAL is generating vsync "
                    + "timestamps using the correct timebase.");
            timestampNanos = now;
        }

        if (mHavePendingVsync) {
            Log.w(TAG, "Already have a pending vsync event.  There should only be "
                    + "one at a time.");
        } else {
            mHavePendingVsync = true;
        }

        mTimestampNanos = timestampNanos;
        mFrame = frame;
        Message msg = Message.obtain(mHandler, this);
        msg.setAsynchronous(true);
        mHandler.sendMessageAtTime(msg, timestampNanos / TimeUtils.NANOS_PER_MS);
    }
    // scheduleVsync方法位于DisplayEventReceiver中，用来请求Vsync信号,如下
    // public void scheduleVsync() {
    //    ...
    //    nativeScheduleVsync(mReceiverPtr);
    // }  

    // 执行doFrame
    @Override
    public void run() {
        mHavePendingVsync = false;
        doFrame(mTimestampNanos, mFrame);
    }
}
```

## Choreographer的执行



https://androidperformance.com/2019/10/22/Android-Choreographer/