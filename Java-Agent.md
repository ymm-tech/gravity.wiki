一、`Java Agent`
    `Java`从`1.5`提供了`java.lang.instrument`包，用于给`JVM`植入`java`编程语言编写的`Instrumentation`，这种通过`java.lang.instrument`实现工具被称为`java agent`。`java agent`可以在`JVM`加载`class`时候修改目标字节码，或者修改已经加载的`class`的信息（已经加载的`class`不会再次初始化，可以调整方法体，但是不能添加/删除/重命名字段或方法，不能修改方法的签名或者更改继承）。
   
    目前`java agent`支持两种模式加载，启动时加载，通过在`JVM`启动时配置`-javaagent:jarpath[=options]`，还有一种通过`Attach API`动态加载`java agent`。
    
    目前基于`java agent`实现应用的工具有很多，例如`SkyWalking（APM）`，`Arthas`（诊断），`ChaosBlade`（混沌注入），`JaCoCo`（代码覆盖率）等等。
