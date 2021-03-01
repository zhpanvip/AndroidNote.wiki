
## 1.Android界面滑动卡顿主要有两个原因

- （1）UI线程（main）有耗时操作

- （2）视图渲染时间过长，导致卡顿

Android系统每隔16ms就会发送一个VSYNC信号（VSYNC：vertical synchronization 垂直同步，帧同步），触发对UI进行渲染，如果每次渲染都成功，这样就能够达到流畅的画面所需要的正常帧率：60fps。一旦这时候系统正在做大于16ms的耗时操作，系统就会无法响应VSYNC信号，执行渲染工作，导致发生丢帧现象。

关于Android屏幕刷新机制可以参考[Android屏幕刷新机制](https://github.com/zhpanvip/AndroidNote/wiki/%E5%B1%8F%E5%B9%95%E5%88%B7%E6%96%B0%E6%9C%BA%E5%88%B6)

用户容易在UI执行动画、ListView、RecyclerView滑动的时候感知到界面的卡顿与不流畅现象。所以开发者一定要注意在设计布局时不要嵌套太多层，多使用 include方法引入布局。同时不要让动画执行次数太多，导致CPU或者GPU负载过重。

## 2.UI优化的两个方向

### （1）布局优化
- 减少View的嵌套层级
   - LayoutInflater这个类会通过Pull解析器取解析xml文件，然后通过反射的方式来生成对应的View。而解析xml与反射都是一个相对消耗性能的操作。因此，在复杂的页面中，应该尽可能的减少View的嵌套层级，以此较少解析xml的性能消耗。
   - 使用merge减少一层嵌套
- 使用new来实例化View
对于简单的布局，比如只有一个View的情况，可以考虑直接使用new来实例化View，以此较少解析xml和反射带来的性能损耗

### （2）异步加载布局

对于布局特别复杂的页面，可以采用异步加载布局的方式来优化提升加载效率。Android为我们提供了 Asynclayoutinflater 把耗时的加载操作在异步线程中完成，最后把加载结果再回调给主线程。

```
dependencies { implementation "androidx.asynclayoutinflater:asynclayoutinflater:1.0.0" }
```

```
new AsyncLayoutInflater(this)
     .inflate(R.layout.activity_main, null, new AsyncLayoutInflater.OnInflateFinishedListener() { 
        @Override 
        public void onInflateFinished(@NonNull View view, int resid, @Nullable ViewGroup parent) { 
            setContentView(view); 
            //...... 
       } 
});
```
**需要注意：**

- 1、使用异步 inflate，那么需要这个 layout 的 parent 的 generateLayoutParams 函数是线程安全的；
- 2、所有构建的 View 中必须不能创建 Handler 或者是调用 Looper.myLooper；（因为是在异步线程中加载的，异步线程默认没有调用 Looper.prepare ）；
- 3、AsyncLayoutInflater 不支持设置 LayoutInflater.Factory 或者 LayoutInflater.Factory2； 
- 4、不支持加载包含 Fragment 的 layout；
- 5、如果 AsyncLayoutInflater 失败，那么会自动回退到UI线程来加载布局。

### （3）避免过度绘制

过渡绘制是指屏幕上某个像素在同一帧的时间内绘制了多次。在多层次的UI结构里面，如果不可见的UI也在做绘制操作，这就会导致某些像素区域被绘制了多次，这就是很大程度上浪费了CPU和GPU资源。最最常见的过度绘制，就是设置了无用的背景颜色！！！

对于Overdraw这个问题还是很容易发现的，我们可以通过以下步骤打开显示GPU过度绘制（Show GPU Overrdraw）选项

> 设置 -> 开发者选项 -> 调试GPU过度绘制 -> 显示GPU过度绘制

打开以后之后，你会发现屏幕上有各种颜色，此时你可以切换到需要检测的程序与界面，对于各个色块的含义，请看下图：
![这里写图片描述](https://imgconvert.csdnimg.cn/aHR0cDovL3VwbG9hZC1pbWFnZXMuamlhbnNodS5pby91cGxvYWRfaW1hZ2VzLzcyNzc5MC0yNzg4ZjdlOGY4MWQ4ZmI2LnBuZw?x-oss-process=image/format,png)

蓝色，淡绿，淡红，深红代表了4种不同程度的Overdraw情况：

- **蓝色**： 意味着overdraw 1倍。像素绘制了两次。大片的蓝色还是可以接受的（若整个窗口是蓝色的，可以摆脱一层）。 
- **绿色**： 意味着overdraw 2倍。像素绘制了三次。中等大小的绿色区域是可以接受的但你应该尝试优化、减少它们。 
- **淡红**： 意味着overdraw 3倍。像素绘制了四次，小范围可以接受。 
- **深红**： 意味着overdraw 4倍。像素绘制了五次或者更多。这是错误的，要修复它们。 

我们的目标就是尽量减少红色Overdraw，看到更多的蓝色区域。

#### OverDraw的解决方案

- 通过Show GPU Overdraw去检测Overdraw，最终可以通过移除不必要的背景。
- 通过Hierarchy Viewer去检测渲染效率，去除不必要的嵌套 

