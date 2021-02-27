## UI界面及卡顿优化
导致Android界面滑动卡顿主要有两个原因：
*（1）UI线程（main）有耗时操作
（2）视图渲染时间过长，导致卡顿*
Android系统每隔16ms就会发送一个VSYNC信号（VSYNC：vertical synchronization 垂直同步，帧同步），触发对UI进行渲染，如果每次渲染都成功，这样就能够达到流畅的画面所需要的正常帧率：60fps。一旦这时候系统正在做大于16ms的耗时操作，系统就会无法响应VSYNC信号，执行渲染工作，导致发生丢帧现象。
用户容易在UI执行动画、ListView、RecyclerView滑动的时候感知到界面的卡顿与不流畅现象。所以开发者一定要注意在设计布局时不要嵌套太多层，多使用 include方法引入布局。同时不要让动画执行次数太多，导致CPU或者GPU负载过重。
***界面卡顿的主要元凶—— 过度绘制***
过渡绘制是指屏幕上某个像素在同一帧的时间内绘制了多次。在多层次的UI结构里面，如果不可见的UI也在做绘制操作，这就会导致某些像素区域被绘制了多次，这就是很大程度上浪费了CPU和GPU资源。最最常见的过度绘制，就是设置了无用的背景颜色！！！
对于Overdraw这个问题还是很容易发现的，我们可以通过以下步骤打开显示GPU过度绘制（Show GPU Overrdraw）选项

> 设置 -> 开发者选项 -> 调试GPU过度绘制 -> 显示GPU过度绘制

打开以后之后，你会发现屏幕上有各种颜色，此时你可以切换到需要检测的程序与界面，对于各个色块的含义，请看下图：
![这里写图片描述](https://imgconvert.csdnimg.cn/aHR0cDovL3VwbG9hZC1pbWFnZXMuamlhbnNodS5pby91cGxvYWRfaW1hZ2VzLzcyNzc5MC0yNzg4ZjdlOGY4MWQ4ZmI2LnBuZw?x-oss-process=image/format,png)
蓝色，淡绿，淡红，深红代表了4种不同程度的Overdraw情况， 
蓝色： 意味着overdraw 1倍。像素绘制了两次。大片的蓝色还是可以接受的（若整个窗口是蓝色的，可以摆脱一层）。 
绿色： 意味着overdraw 2倍。像素绘制了三次。中等大小的绿色区域是可以接受的但你应该尝试优化、减少它们。 
淡红： 意味着overdraw 3倍。像素绘制了四次，小范围可以接受。 
深红： 意味着overdraw 4倍。像素绘制了五次或者更多。这是错误的，要修复它们。 
我们的目标就是尽量减少红色Overdraw，看到更多的蓝色区域。
**解决问题的工具和方法**
通过Hierarchy Viewer去检测渲染效率，去除不必要的嵌套 
通过Show GPU Overdraw去检测Overdraw，最终可以通过移除不必要的背景。