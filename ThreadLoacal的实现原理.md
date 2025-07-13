## ThreadLocal 概述

每个线程都持有一个 ThreadLocalMap, ThreadLocalMap 是一个位于 ThreadLocal 中的静态内部类。与 HashMap 类似，ThreadLocalMap 也是基于哈希表实现，与 HashMap 不同的是，ThreadLocalMap 是使用线性探测再散列法处理的哈希冲突使。ThreadLocalMap 有一个 Entry 数组，Entry  继承自 WeakReference<ThreadLocal<?>>，内部有一个 Object 的成员变量 value。也就是说它的 key 是 ThreadLocal，value是我们通过 ThreadLocal 的 set 设置的值。

ThreadLocal 的 set 方法会首先获取到当前线程，并从线程中获取到 ThreadLocalMap,然后通过 ThreadLocalMap 的 set 方法将 ThreadLocal 与值设置到 ThreadLocalMap 中。ThreadLocalMap  的 set 方法就是一个插入到哈希表的过程。set  方法首先获取到 ThreadLocal 的哈希值，通过一个哈希函数获取到其在 ThreadLocalMap 中的存储位置,如果没有哈希冲突则直接将这个 Entry 放入该位置，如果出现哈希冲突，则通过线性探测再散列法探测空闲的位置进行插入操作。同时还会涉及到扩容问题，这里不再赘述。

ThreadLocal 的 get 方法同样会先获取到当前线程，然后从线程中取出 ThreadLocalMap 并调用它的 getEntry(ThreadLocal<?> key), getEntry 方法则是从哈希表中查找值的过程，通过同样的哈希运算找到 Entry 的存储位置，如果当前位置刚好是要查找的 Entry 则直接返回，如果不是要查找的 Entry，则说明出现了哈希冲突。使用线性探测法查找 Entry 的存储位置，直到找到为止。

可以看到，ThreadLocal 的 set 与 get 方法都是获取到当前的线程，然后从当前线程中的 ThreadLocalMap 进行插入或查找数据的。因此，如果调用 set 与 调用 get 方法不是同一个线程，那 get 方法肯定查找不到 set 的数据。由此，ThreadLocal 实现了线程级别的数据存储功能。


## ThreadLoacal是什么？

ThreadLocal是一个线程内部的数据存储类，通过它可以在指定的线程中存储数据，且存储的数据只有在该线程中才能获取的到，其他线程无法获取。

### 1.ThreadLocal的基本使用：
```
    public static void main(String[] args) throws InterruptedException {

        ThreadLocal<Boolean> threadLocal=new ThreadLocal<>();

        new Thread(){
            @Override
            public void run() {
                super.run();
                threadLocal.set(true);
                System.out.println("在子线程中获得threadLocal中的值："+threadLocal.get());
            }
        }.start();
        Thread.sleep(100);

        System.out.println("在主线程中获得threadLocal中的值："+threadLocal.get());

    }
```
输出结果：

```
 在子线程中获得threadLocal中的值：true
 在主线程中获得threadLocal中的值：null
```

## ThreadLocal的实现原理

ThreadLocal是一个泛型类。它的重点是有一个ThreadLocalMap的静态内部类和两个核心方法，get和set。

### 1.ThreadLocalMap
ThreadLocalMap是一个存储(key,value)键值对的类，它的实现与HashMap有些类似，这里不再详细赘述。它比较特别的地方是它内部的节点Entry：

```

static class Entry extends WeakReference<ThreadLocal<?>> {
            /** The value associated with this ThreadLocal. */
            Object value;

            Entry(ThreadLocal<?> k, Object v) {
                super(k);
                value = v;
            }
        }
```
Entry是位于ThreadLocalMap中的静态内部类，表示Map的节点(key，value),并且它继承了WeakReference,WeakReference泛型为ThreadLocal。看Entry的构造方法有两个参数ThreadLocal与一个Object，分别表示key和value。这里注意，在构造方法中将ThreadLocal作为参数调用了父类的构造方法，也就是ThreadLocalMap的key是一个弱引用，而value是一个强引用。意味着，当没有引用指向key时，key会在下一次垃圾回收时被JVM回收。

那ThreadLocalMap在哪里使用了呢？其实就在线程Thread类中：
```
class Thread implements Runnable {
    ThreadLocal.ThreadLocalMap threadLocals = null;
}
```
可以看到Thread类中维护了一个ThreadLocalMap的成员变量。


### 2.ThreadLocal的set方法分析

set方法的源码如下：
```
public void set(T value) {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        map.set(this, value);
    } else {
        createMap(t, value);
    }
}
// 获取当前线程的ThreadLocalMap
ThreadLocalMap getMap(Thread t) {
    return t.threadLocals;
}

// 为线程t创建ThreadLocalMap
void createMap(Thread t, T firstValue) {
    t.threadLocals = new ThreadLocalMap(this, firstValue);
}
```
set方法的源码很简单，就是以当前的ThreadLocal作为key将value放到ThreadLocalMap中，ThreadLocalMap是位于ThreadLocal中的一个静态内部类。


### 3.为什么要将ThreadLocalMap的key声明成弱引用呢？

这么做其实是为了有利于垃圾回收。想一下如果没有将ThreadLocal的key声明为弱引用会有什么问题？当使用完了ThreaLocal之后，解除了对它的引用，希望它能够被回收，但是此时JVM发现ThreadLocal无法被回收，因为在ThreadLocalMap中，ThreadLocal还作为key被引用，虽然ThreadLocal已经不再使用，但是仍然无法被回收。而如果将ThreadLocalMap的key声明为弱引用就不会存在无法回收ThreadLocal的问题。


### 4.ThreadLocal的get方法分析

get方法就是从ThreadLocal中取值，它的源码如下：

```
 public T get() {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);
        if (map != null) {
            ThreadLocalMap.Entry e = map.getEntry(this);
            if (e != null) {
                @SuppressWarnings("unchecked")
                T result = (T)e.value;
                return result;
            }
        }
        return setInitialValue();
    }
```
可以看到get方法的源码也不难，就是拿到当前线程中的ThreadLocalMap,然后将当前ThreadLocal作为key查找set进去的值。

了解了ThreadLocal的内部实现后，我们通过开篇的例题来分析以下ThreadLoca的存储过程：
- （1）threadLoca在子线程(称为threadA)中通过threadLocal的set方法将值设置为了true。在set方法中会首先获得threadA线程，然后拿到threadA中的ThreadLocalMap,并将threadLocal作为key，将true作为value存储到了ThreadLocalMap中；

- （2）当在threadA线程中调用threadLocal的get方法时，get方法同样会先获取到threadA，然后拿到threadA中的ThreadLocalMap，接着以threadLocal作为key来获取ThreadLocalMap中对应的值，此时的ThreadLocalMap与第（1）不中的ThreadLocalMap是同一个，且key都是threadLocal。因此，在threadLocal中拿到的值为true；

- （3）在主线程中调用threadLocal的get操作，此时get方法会首先获取到当前线程为主线程，然后拿到了主线程中的ThreadLocalMap，接着以threadLocal作为key来获取主线程的ThreadLocalMap中对应的值，此时的ThreadLocalMap与(1)步中的ThreadLocalMap并非同一个。因此，主线程中获取到的值是null。

ThreadLocal的示意图如下：
![](https://gitee.com/zhpanvip/images/raw/master/project/article/thread/threadlocal.png)


[Java并发系列番外篇：ThreadLocal原理其实很简单](https://juejin.cn/post/6986301941269659656)
