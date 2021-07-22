## 概述

操作系统与用户的交互依赖于系统的输入事件，无论是键盘的输入，鼠标的点击，还是触摸屏事件都属于系统输入事件。在Android系统中，输入事件分为KeyEventhe和MotionEvent，且它们都有一个统一的抽象接口InputEvent。

Linux内核驱动会对硬件源产生的原始数据进行收集，然后对事件进行处理和转化，然后由WMS进行分配。

WMS是窗口的大主管，也是InputEvent的派发者。因为WMS记录了当前系统中所有窗口的完整信息，所以只有它能判断应该把事件投递给哪一个程序来处理。WMS的派发过程是由IMS负责的。

SystemServer启动时会创建IMS与WMS，如下：

```java
// SystemServer
public void run() {
    inputManager = new InputManagerService(context, wmHandler);
    wm = WindowManagerService.main(context, inputManager, ...);
    ServiceManager.addService(Context.WINDOW_SERVICE, wm);
    ServiceManager.addService(Context.Input_SERVICE, inputManager);
    inputManager.setWindowManagerCallbacks(wm.getInputMonitor);
    inputManager.start();
}
```
WMS持有IMS。IMS在Native层会创建两个新线程，分别为InputReaderThread和InputDispatcherThread。前者负责从驱动节点读取事件，后者负责分发事件。

InputReaderThread的核心实现是InputReader类，在InputReader中通过EventHub来访问设备节点。EventHub通过读取/dev/input下的文件来判断是否有新事件，并通知InputReader。

InputDispatcherThread在创建时会将自身实例传递给InputReaderThread，这样便可以接受到事件进行分发。

分发时通过findFocusedWindowTargetsLocked方法来找到投递目标。通过InputMonitor找到最前端的窗口即可。InputMonitor是WMS提供的，而IMS实现了WindowManagerCallbacks接口，并把InputMonitor作为参数传递进去。

在获知InputTarget后，InputDispatcher就会通过InputChannel和窗口建立连接，这是一个跨进程通信，采用的是Unix Domain Socket实现进程间通信。

在Java层，InputEventReceiver对InputChannel进行包装，它是一个抽象类，唯一实现类WindowInputEventReceiver在ViewRootImpl中，这样事件就交给了ViewRootImpl。

在ViewRootImpl中一旦获知InputEvent，就会进行入队操作。如果是紧急事件直接调用doProcessInputEvent处理。如果不是紧急事件就会把这个Input事件推送到消息队列。然后按顺序处理。