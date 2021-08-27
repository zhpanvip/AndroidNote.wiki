## 概述

一般情况下，操作系统会接受各种各样的输入操作，如键盘输入、鼠标输入、触摸输入等，系统驱动会从各个输入设备采集原始数据，并对数据进行处理和转化 ，然交给系统处理。对于Android系统而言输入事件主要包括触摸与按键输入，分别对应了MotionEvent和KeyEvent，同时它们有一个统一的抽象接口InputEvent。


InputManagerService（以下简称IMS）是Android为了处理各种用户输入而抽象的一个系统服务。IMS自身是一个Binder服务，在SystemServer进程启动时被实例化，并注册到ServiceManager中。

IMS的职责有两个

- 通过InputReaderThread不断捕获驱动采集的各种输入事件，并通知InputDispatcherThread
- InputDispatcherThread收到通知后再进行事件派发。

IMS会通过InputManager创建一个EventHub和一个InputReaderThread线程来读取事件。EventHub利用Linux的inotify和epoll机制来监听dev/input目录下的各个输入设备。而InputReaderThread线程则通过loop开启一个循环获取EventHub监听到的输入事件。IMS还会创建一个InputDispatcherThread线程负责派发InputReaderThread捕获到的输入事件。

派发事件的首要任务是找到目标窗口，是由WindowManagerService（简称WMS）完成的。SystemServer在初始化WMS时会将IMS传入到WMS中，WMS主要负责管理窗口。Android系统能够同时支持多个屏幕，每块屏幕被抽象成一个DisplayContent，它内部维护了一个WindowList，用来记录当前屏幕的所有窗口。DisplayContent持有所有窗口的信息，因此可以根据触摸事件位置及窗口属性来确定将事件发送到哪个窗口。

找到目标窗口后就需要将事件交给目标窗口了，由于当前IMS和WMS都是位于SystemServer进程中，而目标窗口则位于APP端的用户进程。所以需要用到进程间通信，Input事件的处理不是使用的Binder，而是使用的Socket（低版本使用的Pipe管道方式）进行进程间通信。最终事件会调用InputChannel的sendMessage函数，通过Socket发送到APP端。

APP端监听消息的手段是将Socket添加到Looper线程的epoll数组中取，一有消息到来Looper就会被唤醒并获取事件。通信信道的打开是伴随WindowInputEventReceiver的创建来完成的。事件到来Looper会找到对应的监听器NativeInputEventReceiver，并调用handleEvent处理事件。之后进一步读取事件并封装成Java对象InputEvent传递个Java层。


## IMS

IMS是Android为了处理各种用户操作而抽象的一个服务，自身是一个Binder服务实体，在SystemServer进程启动时被初始化并注册到ServiceManager中。这个服务主要是用来提供一些输入设备信息的作用，作为Binder服务的作用比较小

```java
private void startOtherServices() {
        ...
        // 实例化IMS  
        inputManager = new InputManagerService(context);
        // 实例化WMS，并将IMS与WMS关联
        wm = WindowManagerService.main(context, inputManager,
                mFactoryTestMode != FactoryTest.FACTORY_TEST_LOW_LEVEL,
                !mFirstBoot, mOnlyCore);
        // WMS注册到ServiceManager
        ServiceManager.addService(Context.WINDOW_SERVICE, wm);
        // IMS注册到ServiceManager
        ServiceManager.addService(Context.INPUT_SERVICE, inputManager);
       ...
       }
```

 InputManagerService与WIndowManagerService几乎同时被添加，触摸事件的处理也涉及到了这两个服务。WMS持有IMS的引用，IMS负责触摸事件的采集，WMS负责找到目录窗口。

### 捕获触摸事件



IMS中会单独开一个线程专门读取触摸事件

```cpp
NativeInputManager::NativeInputManager(jobject contextObj,
        jobject serviceObj, const sp<Looper>& looper) :
        mLooper(looper), mInteractive(true) {
     ...
    sp<EventHub> eventHub = new EventHub();
    mInputManager = new InputManager(eventHub, this, this);
}
```

EventHub利用Linux的inotify和epoll机制监听设备事件。包括设备插拔以及各种触摸事件、点击事件。可看做一个不同的设备的集线器，主要面向/dev/Input目录下的设备节点，如/dev/input/event0上的事件就是输入事件。通过EventHub的getEvents就可以监听并获取该事件。

![](https://upload-images.jianshu.io/upload_images/1460468-b6d934a08d75bdfc.jpg?imageMogr2/auto-orient/strip|imageView2/2/w/893/format/webp)



InputManager实例化的时候回创建一个InputReader对象，以及InputReaderThread Loop线程。loop线程作用是通过EventHub的getEvents获取Input事件。

![](https://upload-images.jianshu.io/upload_images/1460468-57833de14e98f7f0.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)



```cpp
InputManager::InputManager(
        const sp<EventHubInterface>& eventHub,
        const sp<InputReaderPolicyInterface>& readerPolicy,
        const sp<InputDispatcherPolicyInterface>& dispatcherPolicy) {
    <!--事件分发执行类-->
    mDispatcher = new InputDispatcher(dispatcherPolicy);
    <!--事件读取执行类-->
    mReader = new InputReader(eventHub, readerPolicy, mDispatcher);
    initialize();
}

void InputManager::initialize() {
    mReaderThread = new InputReaderThread(mReader);
    mDispatcherThread = new InputDispatcherThread(mDispatcher);
}

bool InputReaderThread::threadLoop() {
    mReader->loopOnce();
    return true;
}

void InputReader::loopOnce() {
        int32_t oldGeneration;
        int32_t timeoutMillis;
        bool inputDevicesChanged = false;
        Vector<InputDeviceInfo> inputDevices;
        {  
      ...<!--监听事件-->
        size_t count = mEventHub->getEvents(timeoutMillis, mEventBuffer, EVENT_BUFFER_SIZE);
       ....<!--处理事件-->
           processEventsLocked(mEventBuffer, count);
       ...
       <!--通知派发-->
        mQueuedListener->flush();
    }
```

通过上面的流程，输入事件就可以被读取，经过processEventsLocked初步封装成RawEvent，最后发通知，请求派发消息。

### 事件派发

在InputManager初始化的时候还会创建一个事件派发线程。在事件读取完毕后向派发线程发送一个通知，请派发线程去处理。



![](https://upload-images.jianshu.io/upload_images/1460468-5692afaef6fdc134.jpg?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)

InputReader中的mQueueListener是一个InputDispatcher对象，所以mQueuedListener->flush就是通知InputDispatcher事件读取完毕。可以派发事件了。InputDispatcherThead是一个Looper，基于native的Looper实现了Handler消息处理模型。如果有Input事件到来，就唤醒处理事件，处理完毕继续睡眠等待。

```cpp
bool InputDispatcherThread::threadLoop() {
    mDispatcher->dispatchOnce();
    return true;
}

void InputDispatcher::dispatchOnce() {
    nsecs_t nextWakeupTime = LONG_LONG_MAX;
    {  
      <!--被唤醒 ，处理Input消息-->
        if (!haveCommandsLocked()) {
            dispatchOnceInnerLocked(&nextWakeupTime);
        }
       ...
    } 
    nsecs_t currentTime = now();
    int timeoutMillis = toMillisecondTimeoutDelay(currentTime, nextWakeupTime);
    <!--睡眠等待input事件-->
    mLooper->pollOnce(timeoutMillis);
}
```



dispatchOnceInnerLocked是具体的派发处理逻辑，看其中的一个分支：

```cpp
void InputDispatcher::dispatchOnceInnerLocked(nsecs_t* nextWakeupTime) {
        ...
    case EventEntry::TYPE_MOTION: {
        MotionEntry* typedEntry = static_cast<MotionEntry*>(mPendingEvent);
        ...
        done = dispatchMotionLocked(currentTime, typedEntry,
                &dropReason, nextWakeupTime);
        break;
    }

bool InputDispatcher::dispatchMotionLocked(
        nsecs_t currentTime, MotionEntry* entry, DropReason* dropReason, nsecs_t* nextWakeupTime) {
    ...     
    Vector<InputTarget> inputTargets;
    bool conflictingPointerActions = false;
    int32_t injectionResult;
    if (isPointerEvent) {
    <!--关键点1 找到目标Window-->
        injectionResult = findTouchedWindowTargetsLocked(currentTime,
                entry, inputTargets, nextWakeupTime, &conflictingPointerActions);
    } else {
        injectionResult = findFocusedWindowTargetsLocked(currentTime,
                entry, inputTargets, nextWakeupTime);
    }
    ...
    <!--关键点2  派发-->
    dispatchEventLocked(currentTime, entry, inputTargets);
    return true;
}
```

触摸事件会通过findTouchedWindowTargetsLocked找到目标Window，进而通过dispatchEventLocked将消息发送到目标窗口。

### 查找触摸事件目标窗口

Android系统能够同时支持多块屏幕。每块屏幕都会被抽象成一个DisplayContent，内部维护了一个WindowList列表。用于记录当前屏幕的所有窗口，包括状态栏、导航栏、应用窗口、子窗口等。

如何确定触摸事件对应的窗口是状态栏、导航栏还是应用窗口呢？DisplayContent持有所有窗口信息，因此可以根据触摸事件的位置以及窗口的属性来确定将事件发送到哪个窗口。查找目标窗口的这个过程还跟窗口的状态、透明、分屏等信息有关系：

```cpp
int32_t InputDispatcher::findTouchedWindowTargetsLocked(nsecs_t currentTime,
        const MotionEntry* entry, Vector<InputTarget>& inputTargets, nsecs_t* nextWakeupTime,
        bool* outConflictingPointerActions) {
        ...
        sp<InputWindowHandle> newTouchedWindowHandle;
        bool isTouchModal = false;
        <!--遍历所有窗口-->
        size_t numWindows = mWindowHandles.size();
        for (size_t i = 0; i < numWindows; i++) {
            sp<InputWindowHandle> windowHandle = mWindowHandles.itemAt(i);
            const InputWindowInfo* windowInfo = windowHandle->getInfo();
            if (windowInfo->displayId != displayId) {
                continue; // wrong display
            }
            int32_t flags = windowInfo->layoutParamsFlags;
            if (windowInfo->visible) {
                if (! (flags & InputWindowInfo::FLAG_NOT_TOUCHABLE)) {
                    isTouchModal = (flags & (InputWindowInfo::FLAG_NOT_FOCUSABLE
                            | InputWindowInfo::FLAG_NOT_TOUCH_MODAL)) == 0;
         <!--找到目标窗口-->
                    if (isTouchModal || windowInfo->touchableRegionContainsPoint(x, y)) {
                        newTouchedWindowHandle = windowHandle;
                        break; // found touched window, exit window loop
                    }
                }
              ...
```



这个方法会根据点击位置、窗口z-order等特性从mWindowHandles中找到目标窗口。mWindowHandles是怎么来的？mWindowHandles会在InputDispatcher::setInputWindows中设置的。



```cpp
void InputDispatcher::setInputWindows(const Vector<sp<InputWindowHandle> >& inputWindowHandles) {
        ...
        mWindowHandles = inputWindowHandles;
       ...
}        
```

WindowManagerService中的InputMonitor会调用setInputWindows。这个时机主要跟窗口增、改、删除等逻辑相关。如下图：

![](https://upload-images.jianshu.io/upload_images/1460468-aaf6043e34fc61ec.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200/format/webp)

从上面流程可以理解为什么说WindowManagerService跟InputManagerService是相辅相成的了。


























[事件在ViewRootImpl的传递过程](https://github.com/zhpanvip/AndroidNote/wiki/ViewRootImpl#%E4%B8%89viewrootimpl%E4%B8%8E%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91)


## 参考

[十分钟了解Android触摸事件原理（InputManagerService）](https://www.jianshu.com/p/f05d6b05ba17)


