### 一、`Java Agent`
`Java`从`1.5`提供了`java.lang.instrument`包，用于给`JVM`植入`java`编程语言编写的`Instrumentation`，这种通过`java.lang.instrument`实现工具被称为`java agent`。`java agent`可以在`JVM`加载`class`时候修改目标字节码，或者修改已经加载的`class`的信息（已经加载的`class`不会再次初始化，可以调整方法体，但是不能添加/删除/重命名字段或方法，不能修改方法的签名或者更改继承）。

目前`java agent`支持两种模式加载，启动时加载，通过在`JVM`启动时配置`-javaagent:jarpath[=options]`，还有一种通过`Attach API`动态加载`java agent`。

目前基于`java agent`实现应用的工具有很多，例如`SkyWalking（APM）`，`Arthas`（诊断），`ChaosBlade`（混沌注入），`JaCoCo`（代码覆盖率）等等。

`JVM`命令行启动配置模式：

    首先命令行需要增加`-javaagent:jarpath[=options]`参数，`jarpath`为`java agent Jar`包的路径，`agent Jar`中的`manifest`文件必须包含`Premain-Class`属性，属性值为`agent class`，该类必须包含`premain`方法，`premain`方法可以有两种形式：

                    `public static void premain(String agentArgs, Instrumentation inst)`; （两个方法同时出现时，该方法优先级较高）

                    `public static void premain(String agentArgs)`;

   `java agent`由`system class loader`负责加载`（ClassLoader.getSystemClassLoader）`，所以在`premain`阶段，很多时候是看不到当前目标程序引用的资源的。通过`agentArgs`可以获取到`Agent`配置的`options`，具体参数的解析需要由`Agent`自身解析。

    `JVM`启动后`Attach`模式：

    在目标`JVM`启动后`attach`上去，`agent Jar`中的`manifest`文件必须包含`Agent-Class`属性，属性值为`agent class`，该类必须包含`agentmain`方法，`agentmain`方法可以有两种形式：

                   `public static void agentmain(String agentArgs, Instrumentation inst);` （两个方法同时出现时，该方法优先级较高）

                    `public static void agentmain(String agentArgs);`

    `attach`模式`java agent`也是由`system class loader`负责加载`（ClassLoader.getSystemClassLoader）`。
