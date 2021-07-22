Android 系统启动的过程，大致有以下几部分：


1. 启动电源以及系统启动

当电源按下时引导芯片代码从预定义的地方开始执行。加载引导程序 BootLoader 到 RAM，然后执行。

2. 引导程序 BootLoader

引导程序 BootLoader 是在 Android 操作系统开始运行前的一个小程序，它的主要作用是把系统 OS 拉起来运行。

3. Linux 内核启动

当内核启动时，设置缓存、存储器、计划列表、加载驱动。当内核完成系统设置时，它首先在系统文件中寻找 init.rc 文件，并启动 init 进程。

4. init 进程启动

初始化和启动属性服务，并且启动 Zygote 进程。

5. Zygote 进程启动

创建 Java 虚拟机并为 Java 虚拟机注册 JNI 方法，创建服务端 Socket，启动 SystemServer 进程。

6. SystemServer 进程启动

启动 Binder 线程池和 SystemServiceManager，并且启动各种系统服务。

7. Launcher 启动

被 SystemServer 进程启动的 AMS 会启动 Launcher，Launcher 启动后会将已安装的应用的快捷图标显示在界面上。

![](https://camo.githubusercontent.com/e30dad1128b7dad0e64f04ce844780bf08a6d6c78f6542857415d6efaa70bd4c/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30342f32332f356362653561366362623131342e706e67)