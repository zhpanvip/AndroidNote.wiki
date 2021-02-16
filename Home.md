## Java基础

### [1.面向对象与Java基础知识](https://github.com/zhpanvip/AndroidNote/wiki/%E9%9D%A2%E5%90%91%E5%AF%B9%E8%B1%A1%E4%B8%8EJava%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86)

### [2.Java集合框架](https://github.com/zhpanvip/AndroidNote/wiki/Java%E9%9B%86%E5%90%88%E6%A1%86%E6%9E%B6)

### [3.JVM](https://github.com/zhpanvip/AndroidNote/wiki/JVM)

### [多线程与并发](https://github.com/zhpanvip/AndroidNote/wiki/%E5%A4%9A%E7%BA%BF%E7%A8%8B%E4%B8%8E%E5%B9%B6%E5%8F%91)

## Android

### Android消息机制

#### [1.简述Handler的实现原理](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#1%E7%AE%80%E8%BF%B0handler%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)
#### [2.一个线程有几个Handler？一个线程有几个Looper？如何保证？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#2%E4%B8%80%E4%B8%AA%E7%BA%BF%E7%A8%8B%E6%9C%89%E5%87%A0%E4%B8%AAhandler%E4%B8%80%E4%B8%AA%E7%BA%BF%E7%A8%8B%E6%9C%89%E5%87%A0%E4%B8%AAlooper%E5%A6%82%E4%BD%95%E4%BF%9D%E8%AF%81)

#### [3.Handler线程是如何切换的？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#3handler%E7%BA%BF%E7%A8%8B%E6%98%AF%E5%A6%82%E4%BD%95%E5%88%87%E6%8D%A2%E7%9A%84)
#### [4.Handler内存泄漏的原因是什么？如何解决?](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#4handler%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F%E7%9A%84%E5%8E%9F%E5%9B%A0%E6%98%AF%E4%BB%80%E4%B9%88%E5%A6%82%E4%BD%95%E8%A7%A3%E5%86%B3)

#### [5.子线程中使用Looper应该注意什么？有什么用？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#5%E5%AD%90%E7%BA%BF%E7%A8%8B%E4%B8%AD%E4%BD%BF%E7%94%A8looper%E5%BA%94%E8%AF%A5%E6%B3%A8%E6%84%8F%E4%BB%80%E4%B9%88%E6%9C%89%E4%BB%80%E4%B9%88%E7%94%A8)

#### [6.MessageQueue是如何保证线程安全的？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#6messagequeue%E6%98%AF%E5%A6%82%E4%BD%95%E4%BF%9D%E8%AF%81%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%E7%9A%84)

#### [7.我们使用Message的时候如何创建它？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#7%E6%88%91%E4%BB%AC%E4%BD%BF%E7%94%A8message%E7%9A%84%E6%97%B6%E5%80%99%E5%A6%82%E4%BD%95%E5%88%9B%E5%BB%BA%E5%AE%83)

#### [8.Looper死循环为什么不会导致应用卡死？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#8looper%E6%AD%BB%E5%BE%AA%E7%8E%AF%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E4%BC%9A%E5%AF%BC%E8%87%B4%E5%BA%94%E7%94%A8%E5%8D%A1%E6%AD%BB)

#### [9.能不能让一个Message被加急处理？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#9%E8%83%BD%E4%B8%8D%E8%83%BD%E8%AE%A9%E4%B8%80%E4%B8%AAmessage%E8%A2%AB%E5%8A%A0%E6%80%A5%E5%A4%84%E7%90%86)

#### [10.Handler的同步屏障是什么？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#10handler%E7%9A%84%E5%90%8C%E6%AD%A5%E5%B1%8F%E9%9A%9C%E6%98%AF%E4%BB%80%E4%B9%88)

#### [11.Handler的阻塞唤醒机制是什么？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#11handler%E7%9A%84%E9%98%BB%E5%A1%9E%E5%94%A4%E9%86%92%E6%9C%BA%E5%88%B6%E6%98%AF%E4%BB%80%E4%B9%88)

#### [12.了解ThreadLocal的实现原理吗？](https://github.com/zhpanvip/AndroidNote/wiki/Handler%E7%9B%B8%E5%85%B3#12%E4%BA%86%E8%A7%A3threadlocal%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86%E5%90%97)

### [View事件体系](https://github.com/zhpanvip/AndroidNote/wiki/View%E4%BA%8B%E4%BB%B6%E4%BD%93%E7%B3%BB)

### [性能优化](https://github.com/zhpanvip/AndroidNote/wiki/%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96)

### 第三方框架实现原理
 
[1.Glide实现原理](https://github.com/zhpanvip/AndroidNote/wiki/Glide%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)

[2.Retrofit实现原理](https://github.com/zhpanvip/AndroidNote/wiki/Retrofit%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)

[3.RxJava实现原理](https://github.com/zhpanvip/AndroidNote/wiki/RxJava%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)

[4.Butterknife实现原理](https://github.com/zhpanvip/AndroidNote/wiki/Butterknife%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)

[5.ARouter实现原理](https://github.com/zhpanvip/AndroidNote/wiki/ARouter%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)

### [计算机网络](https://github.com/zhpanvip/AndroidNote/wiki/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C)