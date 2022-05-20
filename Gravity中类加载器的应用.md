## `Gravity`类加载器的发展历程
简述一下在`Gravity`建设过程中有关类加载器的使用
### 本地开发
`agent`本身是由`AppClassLoader`加载([The agent class will be loaded by the system class loader](https://docs.oracle.com/javase/8/docs/api/java/lang/instrument/package-summary.html#package.description))，为了加载插件定义，我们定义了`AgentPluginClassLoader`，该类加载器用于加载插件的定义，插件的拦截器等。所以一开始的设计如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169434319-252e0f23-05f9-41ca-9f89-22634ee81fd7.png)<br>（图1：`AgentPluginClassLoader`设计的初始方案）<br>
在此阶段，都处于本地开发阶段，字节码织入在本地开发模式下都按照预期的情况植入与生效
### 部署至环境
项目在本地正常开发，运行，但是当应用部署至环境时，字节码是正常植入了，目标实体也成功初始化了，但是切面真正运行时使用到业务`class`的地方都出现了`NoClassDefFoundError`，经过定位发现，以`spring boot`项目举例，如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169436361-ed124b54-a84e-4d8b-a188-c1f582098419.png)<br>（图2：项目在环境部署中实际类加载器的架构）<br><br>
`spring boot`项目的类加载器可能还会因为引入web而类加载器还略有不同，但是不影响问题描述，就不画图赘述。

为什么本地正常运行，但是到了环境失败呢，这是因为运行时，类加载器层面的不同，首先观察图1，大家在本地开发`spring boot`项目时候，肯定都是使用`main`方法启动的，这时候业务的所有`class`都是由`AppClassLoader`加载，而我们的拦截器是由`AgentPluginClassLoader`加载的，当我们的拦截器代码中，声明要使用业务`class`时候，`JVM`会使用当前类加载器，也就是`AgentPlugnClassLoader`尝试加载的，当然因为双亲委托的原因，最后业务class肯定是由AppClassLoader加载的，这时候能保证找到想要的目标业务类，所以是没问题的。

但是发到环境后，如图2，业务`class`是由`spring boot`提供的`LaunchedURLClassLoader`负责加载的，这时候当我们的拦截器声明要使用业务`class`的时候，也是委托`AgentPlugnClassLoader`尝试加载，但是这时候`AgentPlugnClassLoader`以及所有的`parent classLoader`都没有业务`class`，所以这时候底层`JVM`会抛出`NoClassDefFoundError`。

所以问题未能复现的原因，是本地开发与环境上部署的类加载器层面上行为不一致，其实这个问题可以及早发现，比如早注意`spring boot`项目特殊的打包方式，要提供`spring-boot-maven-plugin`，还有打包解压后，特殊的文件目录格式，或者测试`tomcat`项目，`tomcat`项目的整体类加载器架构与`spring boot`类似，只不过在`LunchedURLClassLoader`层面纵向加了多层级，底层`Webapp ClassLoader`平行且相互间隔离。因为初接类加载器，并未注意到这些问题点。

**为什么实体成功初始化，但是执行时才出现了`NoClassDefFoundError`,可以参考：**<br>
[When and how a Java class is loaded and initialized?](https://www.programcreek.com/2013/01/when-and-how-a-java-class-is-loaded-and-initialized)<br>
[When does the JVM load classes?](https://stackoverflow.com/questions/7560721/when-does-the-jvm-load-classes?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)

**双亲委托的知识不在赘述，首先解释一下为什么拦截器中使用业务的`class`，首先是委托由`AgentPlugnClassLoader`加载，这是因为在运行期中，一个类中所关联的其他类都由当前类的加载器进行加载。由此可以引申出`SPI`等知识，可以参考：**<br>
[When a class A attempts to load another class B, the ClassLoader that loaded A is the current ClassLoader. ](https://stackoverflow.com/questions/41102617/how-can-i-know-the-current-classloader-in-java)<br>
[SPI为什么要使用ContextClassLoader](https://developer.aliyun.com/article/628336)

### 解决`NoClassDefFoundError`
为了解决上述问题，我们对类加载器做了调整，如下图：<br>
![image](https://user-images.githubusercontent.com/20350733/169438382-cd5df284-dc00-4786-aa08-9c592bd75a28.png)<br>
（图3：类加载器调整后，以`spring boot`举例项目在环境部署中实际类加载器的架构）<br><br>
这时候左边的`AgentPluginClassLoader`负责加载我们插件的定义，而右侧的`AgentPluginClassLoader`负责加载拦截器，这时候拦截器真正生效的时候，遇到需要加载的业务`class`，JVM首先委托右边的`AgentPluginClassLoader`负责加载，此时虽然`AgentPluginClassLoader`中没有业务的`class`，但是根据双亲委托，最终可以委托父`classLoader`也就是`LaunchedURLClassLoader`加载到目标业务`class`,在此阶段初步解决了织入不生效方面的问题。

### 满帮`Mesh`遇到的问题
至此`Gravity`已经整体上线稳定半年左右。<br><br>
这时候要搞满帮Mesh(满帮`Mesh`方案，一站式解决`RPC`，`MQ`，`Redis`，`Config`等中间件组件无感升级方案，后续即将开源，敬请期待)，在为满帮`Mesh`评估的时候，想了想类加载器怕是又要改造:smile:，具体原因是从`Gravity`角度看待出发的话是满帮`Mesh`是轻`SDK`，重插件形式，将很多组件会打包到插件中，比如各个驱动，工具包等，这时候会出现一个问题，目前的`AgentPluginClassLoader`是走正常双亲委托模式，如果业务的`ClassLoader`中也有我们所需的驱动/工具类，走双亲委托的话，会优先使用业务提供的驱动/工具类，这时候极其容易产生版本的冲突，插件反而受到了业务的`ClassLoader`的污染。当时想了两个解决方案：

1. 所有插件依赖的驱动/工具包做`shade`，修改包名。
2. 调整`AgentPluginClassLoader`的加载顺序，走非双亲委托模式，优先从`AgentPluginClassLoader`加载，再委托父类加载器加载。
    

大致对比一下两个方案，`shade`改包名改动及其大，更别提涉及到SPI文件，或者其他一些文本配置文件如何变动，或者代码中，硬编码反射使用字符串类名去加载目标类等等方式，都可能出现各种各样的问题。

于是评估了一下，还是动`ClassLoader`简单，于是我们的类加载器架构再次调整，如下图：

![image](https://user-images.githubusercontent.com/20350733/169441287-5fd40c71-4c40-4a9b-b8fb-bee264482a63.png)<br>
（图4：类加载器调整后，以`spring boot`举例项目在环境部署中实际类加载器的架构）

因为类加载器层面实现了隔离，满帮`Mesh`依赖驱动与目标业务依赖驱动完全隔离，互不影响。

### 满帮`Mock`遇到的问题
经过上述调整，产生了新的问题，这时候`Mock`同学找来了，说他们的插件，为什么发到环境上会出现`java.lang.ClassCastException: A cannot be cast to A` ，明明是相同的class，但是却无法转换的问题:sweat_smile:。精简一下问题代码，如下：
```java
A a= (A) target;
```
定位了一下，原因是在拦截器中，获取业务的对象我们先叫做`target`，该对象的`class`是 `A`，同时该A刚好是某个驱动的`class`，该`target`的`class A`由业务的`ClassLoader`负责加载的。再看在拦截器中，声明了`A a`，这时候声明的`class A`会在该方法第一次调用时，会委托当前拦截器的`ClassLoader`也就是`AgentPluginClassLoader`加载，因为该驱动刚好因为`Mesh`开发，打到了我们的插件中，而为了`Mesh`的驱动不受用户引入的驱动而影响，做了上图4的改造，`AgentPluginClassLoader`走的非双亲委托模式，所以这个时候`class A`是由`AgentPluginClassLoader`加载的。这就是问题的所在，`target`的确是`class A`，但是这个`class`是由用户类加载器加载的，声明的`A a`，它的`class`是由`AgentPluginClassLoader`加载的，看起来同名的`class`，却是由两个不同`ClassLoader`加载的，根本就是两个`class`对象，自然就无法强转了。

针对这个问题当时想了两个解决方案：

1. 让`Mock`同学改造纯走反射模式，不声明使用任何我们打到插件中的`class`
2. 改造`AgentPluginClassLoader`，插件本身是否走双亲委托各自控制

于是评估了下方案，感觉方案一的确不是那么友好，`Mock`同学反馈感觉改造起来也太痛苦了，同时想了下，如果自己以后新开发的插件遇到`class`冲突也这样，也会很痛苦的。想了下，还是选择方案二，继续改造`AgentPluginClassLoader`，于是调整如下图：<br>
![image](https://user-images.githubusercontent.com/20350733/169442998-c0744d57-aae1-4d58-b155-777d336b510d.png)<br>
（图5：类加载器调整后，以`spring boot`举例项目在环境部署中实际类加载器的架构）

由插件定义(`io.manbang.gravity.plugin.PluginDefine#isDelegated`)告诉我们具体的拦截器到底是否走双亲委托，像`Mock`这种场景，就需要走双亲委托，使用业务提供的`class`，而`Mesh`场景，就需要走非双亲委托，避免被业务的引入的驱动所影响。

### 满帮`APM`遇到的问题
经过上述调整，`Gravity`侧又稳定运行了一段时间。:smile:
这时候开发满帮`APM`插件（`Application Performance Management`）的同学找过来了，他们正准备做一整套打点监控，针对底层驱动进行拦截切入，切用户的驱动肯定是没问题的，但是如果`Mesh`化改造的话，驱动都由插件加载了，他们切不到了，可能就白做功了，具体原因是因为`Gravity`内部有个判断逻辑，如果发现需要增强的目标类是由`AgentPluginClassLoader`加载的话，会跳过增强，其实就是避免插件之间互相拦截，产生切面层面上递归循环问题。

思考了下，提供两个解决方案：
1. 让`APM`开发同学在开发切业务驱动的同时，修改一下我们`Mesh`插件打包的驱动`class`，从源码层面直接植入期望的打点
2. 从`AgentPluginClassLoader`角度出发，提供插件之间互切能力

评估了一下方案，其实Mesh插件的驱动源码是掌握在自己手里的，但是让APM同学重新又为`Mesh`驱动改一套又得重新开发一次，有点麻烦。而且调整驱动源码，修改，重新打包，的确麻烦。
于是还是调整`AgentPluginClassLoader`，让插件支持互切，这一次变动，类加载器架构上没有变动，只是增强字节码的判断有调整，代码片段如下：
```java
private AgentPluginClassLoader getClassLoader(ClassLoader classLoader, String targetClass) {
        AgentPluginClassLoader agentClassLoader;
        if (classLoader instanceof AgentPluginClassLoader) {
            if (pluginDefine.ignoreEnhanceAgentClass()) {
                log.info(String.format("The current classLoader is instanceof AgentPluginClassLoader , pluginDefine: %s is user space, ignore transform: %s", pluginDefine.getName(), targetClass));
                agentClassLoader = null;
            } else {
                log.info(String.format("The current classLoader is instanceof AgentPluginClassLoader , pluginDefine: %s , transform: %s", pluginDefine.getName(), targetClass));
                agentClassLoader = (AgentPluginClassLoader) classLoader;
            }
        } else {
            if (pluginDefine.isDelegated()) {
                log.info(String.format("The current classLoader is %s , pluginDefine: %s is delegated , transform: %s", classLoader, pluginDefine.getName(), targetClass));
                agentClassLoader = CLASS_DELEGATION_LOADER_MAP.computeIfAbsent(classLoader, c -> new AgentPluginClassLoader(c, true));
            } else {
                log.info(String.format("The current classLoader is %s , pluginDefine: %s , transform: %s", classLoader, pluginDefine.getName(), targetClass));
                agentClassLoader = CLASS_LOADER_MAP.computeIfAbsent(classLoader, c -> new AgentPluginClassLoader(c, false));
            }
        }
        return agentClassLoader;
    }
```




