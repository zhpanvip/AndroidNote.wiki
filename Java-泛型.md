### 什么是泛型？泛型的作用？

泛型，英文为Generics，其本质是参数化类型，也就是将具体的数据类型指定为一个参数，这种参数类型可以用在类、接口和方法的创建中，分别称为泛型类、泛型接口和泛型方法。
简单来说，泛型允许程序员在编写代码时不指定具体的数据类型，而是在使用时才指定类型。这使得同一段代码可以适用于多种数据类型，而不需要为每种类型都编写重复的代码

**泛型的主要作用**

1. 类型安全性


泛型的核心作用是提供编译时类型安全检查，避免运行时的ClassCastException异常。


在没有泛型之前，集合类如List、Set等只能存储Object类型的元素，这就导致在取出元素时必须进行显式的类型转换，容易出错：

```java
// 没有泛型的情况
List list = new ArrayList();
list.add("Hello");
list.add(100); // 可以添加任何类型
String str = (String)list.get(0); // 需要强制转换
Integer num = (Integer)list.get(1); // 运行时可能抛出ClassCastException
```
使用泛型后，可以在编译时就限制集合中元素的类型：

```java
// 使用泛型
List<String> stringList = new ArrayList<>();
stringList.add("Hello");
// stringList.add(100); // 编译错误，无法添加非String类型
String str = stringList.get(0); // 无需强制转换
```
通过这种方式，泛型将运行时可能出现的类型错误转移到了编译时，大大提高了程序的可靠性。

2. 消除强制类型转换
泛型消除了源代码中的许多强制类型转换，使代码更加简洁易读。

非泛型代码示例：

```java
List list = new ArrayList();
list.add("Hello");
String str = (String) list.get(0); // 需要强制转换
```
泛型代码示例：

```java
List<String> list = new ArrayList<>();
list.add("Hello");
String str = list.get(0); // 无需强制转换
```
3. 提高代码复用性
泛型使得可以编写通用的代码模板，适用于不同类型的对象，而不需要为每种类型都编写重复的代码。

例如，一个简单的泛型Box类可以存储任何类型的值：

```java
public class Box<T> {
    private T value;
    
    public void set(T value) {
        this.value = value;
    }
    
    public T get() {
        return value;
    }
}
// 使用示例
Box<Integer> intBox = new Box<>();
intBox.set(10);
Integer intValue = intBox.get();

Box<String> strBox = new Box<>();
strBox.set("Hello");
String strValue = strBox.get();
```
同样的Box类可以用于存储Integer、String或其他任何类型的对象，无需为每种类型创建单独的类。

4. 性能优化
虽然泛型的主要优势不在于性能，但它确实可以带来一些性能上的好处：

避免了装箱(boxing)和拆箱(unboxing)操作：当使用泛型而非Object类型时，对于基本数据类型的包装类(如Integer、Double等)，可以避免不必要的装箱和拆箱操作。
减少了类型检查的开销：由于类型在编译时就已经确定，运行时不需要额外的类型检查

### 泛型的使用方式有哪几种？
1. 泛型类
泛型类是在类定义时声明类型参数的类，允许在实例化类时指定具体的类型。

定义语法：

```java
修饰符 class 类名<类型变量, 类型变量, ...> {
    // 类体
}
```
示例：

```java

public class Box<T> {
    private T content;
    
    public void setContent(T content) {
        this.content = content;
    }
    
    public T getContent() {
        return content;
    }
}

// 使用示例
Box<String> stringBox = new Box<>();
stringBox.setContent("Hello");
String content = stringBox.getContent();
```
2. 泛型接口
泛型接口是在接口定义时声明类型参数的接口，允许在实现接口时指定具体的类型。

定义语法：

```java
修饰符 interface 接口名<类型变量, 类型变量, ...> {
    // 接口方法
}
示例：

java
public interface Processor<T> {
    T process(T input);
}

// 实现泛型接口
public class StringProcessor implements Processor<String> {
    @Override
    public String process(String input) {
        return input.toUpperCase();
    }
}
```
3. 泛型方法
泛型方法是在方法定义时声明类型参数的方法，允许在调用方法时指定或推断具体的类型。

定义语法：

```java
修饰符 <类型变量, 类型变量, ...> 返回值类型 方法名(形参列表) {
    // 方法体
}
示例：

java
public class Utils {
    // 泛型方法
    public static <T> void swap(T[] array, int i, int j) {
        T temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}

// 使用示例
String[] strings = {"A", "B", "C"};
Utils.swap(strings, 0, 2); // 交换位置0和2的元素
```
需要注意的是，泛型方法与泛型类中使用泛型类型参数的普通方法是不同的。只有声明了类型参数的方法才是泛型方法


### 什么是泛型擦除机制？为什么要擦除?

泛型擦除是Java编译器处理泛型的一种机制，它会在编译期间移除所有泛型类型信息，在运行时JVM并不知道泛型的具体类型。这是Java为了向后兼容而采取的设计决策。

**擦除的具体表现**

- 类型参数被替换：

    - 无界类型参数（如<T>）被替换为Object

    - 有界类型参数（如<T extends Number>）被替换为边界类型（Number）

**类型检查：**

- 类型检查只在编译时进行

- 运行时无法获取泛型的实际类型参数


### Java 的泛型中 super 和 extends 有什么区别？


[详解Java中的泛型（Generics）](https://juejin.cn/post/6918369829900681224)