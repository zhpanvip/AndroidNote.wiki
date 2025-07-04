
## Java 注解是什么？有哪些使用场景？

Java注解（Annotation）是Java语言提供的一种元数据形式，它为代码提供了一种描述和标记的方式，但注解本身不会直接改变代码的执行逻辑。注解可以被用于类、方法、变量、参数等代码元素上，为它们提供额外的信息或功能。

注解本质上是一种接口，它通过@interface关键字定义。例如：
```java
public @interface MyAnnotation {
    String value(); // 注解的元素
}
```

注解可以应用于类、方法、字段、参数等。例如：
```java
@MyAnnotation(value = "Hello")
public class MyClass {
    @MyAnnotation(value = "World")
    public void myMethod() {
    }
}
```
Java提供了一些元注解，用于定义注解的行为和作用范围：

- @Target：指定注解可以应用的目标元素类型，如ElementType.TYPE（类、接口、枚举）、ElementType.METHOD（方法）、ElementType.FIELD（字段）等。

- @Retention：指定注解的保留策略，如RetentionPolicy.SOURCE（仅在源码阶段保留）、RetentionPolicy.CLASS（在字节码阶段保留）、RetentionPolicy.RUNTIME（在运行时保留）。
- @Documented：用于指定注解是否会被包含在JavaDoc文档中。
- @Inherited：用于指定注解是否会被子类继承。

注解的作用通常需要通过反射机制来实现。在运行时，可以通过Class类或Annotation类的方法获取注解信息。例如：
```java
MyClass myClass = new MyClass();
Class<?> clazz = myClass.getClass();
if (clazz.isAnnotationPresent(MyAnnotation.class)) {
    MyAnnotation annotation = clazz.getAnnotation(MyAnnotation.class);
    System.out.println(annotation.value());
}
```
初次以外，注解还可以结合注解处理器在编译期间来生成代码，详情可参考：[Java编译时注解处理器](https://zhangpan.site/2018/09/10/18.java%20apt/)

## Java 反射

Java 反射（Reflection）是 Java 语言的一种动态机制，允许程序在运行时获取类的内部信息（如字段、方法、构造器等），并动态操作对象属性或调用方法，而无需在编译时确定具体类型。以下是其核心要点：

**1. 反射的核心机制**

- **动态加载类：** 反射通过 Class 对象实现，每个类在 JVM 中加载后会在堆中生成唯一的 Class 对象，包含类的完整结构信息（如字段、方法、构造器等）
。
- **核心类：** 主要依赖 java.lang.reflect 包中的类：
    - Class<T>：  表示类或接口的元数据，是反射的入口。
    - Field： 操作类的成员变量。
    - Method：动态调用方法。
    - Constructor<T>：创建对象实例
    
**2. 获取 Class 对象的方式**

        
- **Class.forName("全限定类名")** ：动态加载类，需处理 ClassNotFoundException。
    
- **类名.class**：直接通过类的静态属性获取。
- **对象.getClass()**：通过实例对象获取。
- **基本类型的包装类 .TYPE**：如 Integer.TYPE 获取 int.class。
    
**3. 反射的核心功能**
    
- 动态创建对象：通过 Constructor.newInstance() 实例化类，支持有参/无参构造。
- 访问私有成员：通过 setAccessible(true) 突破访问限制，操作私有字段或方法
。  
- 方法调用：Method.invoke() 动态调用方法，支持参数传递。
- 类结构分析：获取父类、接口、注解等信息。
    
**4. 应用场景**
    
- 框架开发：如 Spring 的依赖注入、MyBatis 的 ORM 映射。
- 动态代理：结合 Proxy 和 InvocationHandler 实现 AOP。
- 注解处理：运行时解析注解（如 JUnit 的 @Test）。
- 通用工具：如 JSON 序列化/反序列化。
    
5. 优缺点
    
- 优点：灵活性高，支持动态加载和操作类，是框架设计的底层支撑。
- 缺点：
    - 性能开销：反射操作比直接调用慢（但 JIT 优化可缓解）。
    - 破坏封装：可访问私有成员，可能引发安全问题。
    
**总结**
    
Java 反射通过运行时动态解析类信息，实现了高度灵活的程序设计，尤其在框架和工具开发中不可或缺，但需权衡性能与安全性


[Java注解及其实例应用](https://juejin.cn/post/6912683113273540621)

[Java反射](https://zhangpan.site/2021/01/14/36-java-reflection/)

