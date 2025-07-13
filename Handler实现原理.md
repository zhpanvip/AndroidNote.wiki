
### Handler 机制原理概述

Android Handler 机制是一个标准的**“生产者-消费者”**模式。Handler 是“生产者-消费者”模型中的生产者，Looper 是“生产者-消费者”模型中的消费者。而 MessageQueue 则为“生产者-消费者”的缓冲队列。Handler 通过 postXxx() 方法发送出 Message，并将 Message 存入 MessageQueue 中，Message 通过 target 持有了Handler。在插入MessapgeQueue之后通过 nativeWake 方法唤醒消费者。

Looper 作为消费者，它的职责是从缓冲队列 MessageQueue 中不断的取出 Message，并通过 Message.target 回调给 Handler。

MessapgeQueue 作为缓冲队列，它的职责是存放 Looper 来不及处理的消息。在 Android 的消息机制中，MessapgeQueue 是一个具有优先级的缓冲队列。在插入消息时，MessapgeQueue 会根据消息的优先级对消息进行排序，优先级高的先执行，优先级低的后执行。消息的优先级可以分为三个等级。

- 异步消息，异步消息拥有最高的优先级。通过 setAsynchronous(true) 可以将消息变成异步消息。异步消息的执行依赖了 MessageQueue#postSyncBarrier() 方法。postSyncBarrier 方法会在 MessageQueue 中插入一个 target 为空的 Message。Looper 在读取到这个消息后就会停止执行普通消息，通过遍历 MessageQueue 找到异步消息并进行消费。
- 普通消息，普通消息的优先级低于异步消息。
- 延迟消息，延迟消息是给Message设置了一个执行时间，MessageQueue 会根据延迟时间，对这个消息就行排序，延迟越长的消息，就越会被放置在MessageQueue的尾部。

除了以上几种优先级的消息外，Handler 机制还提供了一种更低的优先级“消息”: IdleHandler。实际上，IdleHandler 并不是存储在 MessageQueue 中的 Message。而是存储在 MessageQueue 的一个 List 集合中，只有当 MessageQueue 中没有消息时，才会遍历这个集合去执行 IdleHandler。因此，可以将它认为时一种最低优先级的消息。

### Handler 机制源码分析

Android 应用是通过消息驱动运行的，在 Android 中一切皆消息，包括触摸事件，视图的绘制、显示和刷新等等都是消息。Handler 是消息机制的上层接口，平时开发中我们只会接触到 Handler 和 Message，内部还有 MessageQueue 和 Looper 两大助手共同实现消息循环系统。
**（1）Handler**
通过Handler的sendXXX或者postXXX来发送一个消息，这里要注意post(Runnable r)方法也会将Runnable包装成一个Message，代码如下：

```java
    public final boolean post(Runnable r){
    	return  sendMessageDelayed(getPostMessage(r), 0);
    }
    public final boolean postDelayed(Runnable r, long delayMillis){
    	return sendMessageDelayed(getPostMessage(r), delayMillis);
    }
private static Message getPostMessage(Runnable r) {
        Message m = Message.obtain();
        m.callback = r;
        return m;
    }

```
从代码中可以看到将Runnable赋值给了Message.callback了。最终sendXXX和postXXX都会调用到sendMessageAtTime，代码如下：

```java
 public boolean sendMessageAtTime(Message msg, long uptimeMillis) {
        MessageQueue queue = mQueue;
        if (queue == null) {
            RuntimeException e = new RuntimeException(
                    this + " sendMessageAtTime() called with no mQueue");
            Log.w("Looper", e.getMessage(), e);
            return false;
        }
        return enqueueMessage(queue, msg, uptimeMillis);
    }
```
在这个方法中最终调用了enqueueMessage方法，这里注意将this赋值给了Message.target，而此处this就是Handler。

```java
private boolean enqueueMessage(MessageQueue queue, Message msg, long uptimeMillis) {
        msg.target = this;
        if (mAsynchronous) {
            msg.setAsynchronous(true);
        }
        //转到 MessageQueue 的 enqueueMessage 方法
        return queue.enqueueMessage(msg, uptimeMillis);
    }

```
enqueueMessage方法最终调用了MessageQueue的enqueueMessage方法，将消息放入队列。
**（2）MessageQueue**
MessageQueue是一个优先级队列，核心方法是enqueueMessage和next方法，也就是将插入队列，将消息取出队列的操作。
之所以说MessageQueue是一个优先级队列是因为enqueueMessage方法中会根据Message的执行时间来对消息插入，这样越晚执行的消息会被插入到队列的后边。

而next方法是一个死循环，如果队列中有消息，则next方法会将Message移除队列并返回该Message，如果队列中没有消息该方法则会处于阻塞状态。

**（3）Looper**
Looper可以理解为一个消息泵，Looper的核心方法是loop。注意loop方法的第一行会首先通过myLooper来得到当前线程的Looper,接着拿到Looper中的MessageQueue，然后开启一个死循环，它会不断的通过MessageQueue的next方法将消息取出来，并执行。代码如下：

```java
public static void loop() {
        final Looper me = myLooper();// 这里要特别注意，是从ThreadLocal中拿到当前线程的Looper。
        if (me == null) {
            throw new RuntimeException("No Looper; Looper.prepare() wasn't called on this thread.");
        }
        final MessageQueue queue = me.mQueue;

        for (;;) {
            //从 MessageQueue 中取消息
            Message msg = queue.next(); // might block
            if (msg == null) {
                // No message indicates that the message queue is quitting.
                return;
            }
			//通过 Handler 分发消息
            msg.target.dispatchMessage(msg);
            //回收消息
            msg.recycleUnchecked();
        }
    }
```
可以看到在取出Message后则会调用Message.target调用dispatchMessage方法，这里target就是Handler，它是在Handler的enqueueMessage时赋值的。紧接着将Message进行了回收。
接下来再回到Handler看dispatchMessage，代码如下：

```java
	public void dispatchMessage(Message msg) {
        if (msg.callback != null) {
            //通过 handler.postXxx 形式传入的 Runnable
            handleCallback(msg);
        } else {
            if (mCallback != null) {
                //以 Handler(Handler.Callback) 写法
                if (mCallback.handleMessage(msg)) {
                    return;
                }
            }
            //以 Handler(){} 内存泄露写法
            handleMessage(msg);
        }
    }
```
可以看到，这里最终会调用到我们自己的实现方法。





