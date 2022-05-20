# Gravity类加载器的发展历程
简述一下在Gravity建设过程中有关类加载器的使用
### 本地开发
agent本身是由AppClassLoader加载([The agent class will be loaded by the system class loader](https://docs.oracle.com/javase/8/docs/api/java/lang/instrument/package-summary.html#package.description))，为了加载插件定义，我们定义了AgentPluginClassLoader，该类加载器用于加载插件的定义，插件的拦截器等。所以一开始的设计如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169434319-252e0f23-05f9-41ca-9f89-22634ee81fd7.png)<br>（图1：AgentPluginClassLoader设计的初始方案）<br>
在此阶段，都处于本地开发阶段，字节码织入在本地开发模式下都按照预期的情况植入与生效
### 部署至环境
项目在本地正常开发，运行，但是当应用部署至环境时，字节码是正常植入了，目标实体也成功初始化了，但是切面真正运行时使用到业务class的地方都出现了NoClassDefFoundError，经过定位发现，以spring boot项目举例，如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169436361-ed124b54-a84e-4d8b-a188-c1f582098419.png)<br>（图2：项目在环境部署中实际类加载器的架构）<br><br>
spring boot项目的类加载器可能还会因为引入web而类加载器还略有不同，但是不影响问题描述，就不画图赘述。

为什么本地正常运行，但是到了环境失败呢，这是因为运行时，类加载器层面的不同，首先观察图1，大家在本地开发spring boot项目时候，肯定都是使用main方法启动的，这时候业务的所有class都是由AppClassLoader加载，而我们的拦截器是由AgentPluginClassLoader加载的，当我们的拦截器代码中，声明要使用业务class时候，JVM会使用当前类加载器，也就是AgentPlugnClassLoader尝试加载的，当然因为双亲委托的原因，最后业务class肯定是由AppClassLoader加载的，这时候能保证找到想要的目标业务类，所以是没问题的。

但是发到环境后，如图2，业务class是由spring boot提供的LaunchedURLClassLoader负责加载的，这时候当我们的拦截器声明要使用业务class的时候，也是委托AgentPlugnClassLoader尝试加载，但是这时候AgentPlugnClassLoader以及所有的parent classLoader都没有业务class，所以这时候底层JVM会抛出NoClassDefFoundError。

所以问题未能复现的原因，是本地开发与环境上部署的类加载器层面上行为不一致，其实这个问题可以及早发现，比如早注意spring boot项目特殊的打包方式，要提供spring-boot-maven-plugin，还有打包解压后，特殊的文件目录格式，或者测试tomcat项目，tomcat项目的整体类加载器架构与spring boot类似，只不过在LunchedURLClassLoader层面纵向加了多层级，底层Webapp ClassLoader平行且相互间隔离。因为初接类加载器，并未注意到这些问题点。

**为什么实体成功初始化，但是执行时才出现了NoClassDefFoundError,可以参考：**<br>
[When and how a Java class is loaded and initialized?](https://www.programcreek.com/2013/01/when-and-how-a-java-class-is-loaded-and-initialized)<br>
[When does the JVM load classes?](https://stackoverflow.com/questions/7560721/when-does-the-jvm-load-classes?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)

**双亲委托的知识不在赘述，首先解释一下为什么拦截器中使用业务的class，首先是委托由AgentPlugnClassLoader加载，这是因为在运行期中，一个类中所关联的其他类都由当前类的加载器进行加载。由此可以引申出SPI等知识，可以参考：**<br>
[When a class A attempts to load another class B, the ClassLoader that loaded A is the current ClassLoader. ](https://stackoverflow.com/questions/41102617/how-can-i-know-the-current-classloader-in-java)<br>
[SPI为什么要使用ContextClassLoader](https://developer.aliyun.com/article/628336)

### 解决NoClassDefFoundError
为了解决上述问题，我们对类加载器做了调整，如下图：<br>
![image](https://user-images.githubusercontent.com/20350733/169438382-cd5df284-dc00-4786-aa08-9c592bd75a28.png)<br>
（图3：类加载器调整后，以spring boot举例项目在环境部署中实际类加载器的架构）<br><br>
这时候左边的AgentPluginClassLoader负责加载我们插件的定义，而右侧的AgentPluginClassLoader负责加载拦截器，这时候拦截器真正生效的时候，遇到需要加载的业务class，JVM首先委托右侧的AgentPluginClassLoader负责加载，此时虽然AgentPluginClassLoader中没有业务的class，但是根据双亲委托，最终可以委托父classLoader也就是LaunchedURLClassLoader加载到目标业务class,在此阶段初步解决了织入不生效方面的问题。

### 满帮Mesh遇到的问题
至此Gravity已经整体上线稳定半年左右。<br><br>
这时候要搞满帮Mesh(满帮Mesh方案，一站式解决RPC，MQ，Redis，Config等中间件组件无感升级方案，后续即将开源，敬请期待)，在为满帮Mesh评估的时候，想了想类加载器怕是又要改造:smile:，具体原因是从Gravity角度看待出发的话是满帮Mesh是轻SDK，重插件形式，将很多组件会打包到插件中，比如各个驱动，工具包等，这时候会出现一个问题，目前的AgentPluginClassLoader是走正常双亲委托模式，如果业务的ClassLoader中也有我们所需的驱动/工具类，走双亲委托的话，会优先使用业务提供的驱动/工具类，这时候极其容易产生版本的冲突，插件反而受到了业务的ClassLoader的污染。当时想了两个解决方案：

1. 所有插件依赖的驱动/工具包做shade，修改包名。
2. 调整AgentPluginClassLoader的加载顺序，走非双亲委托模式，优先从AgentPluginClassLoader加载，再委托父类加载器加载。
    

大致对比一下两个方案，shade改包名改动及其大，更别提涉及到SPI文件，或者其他一些文本配置文件如何变动，或者代码中，硬编码反射使用字符串类名去加载目标类等等方式，都可能出现各种各样的问题。

于是评估了一下，还是动ClassLoader简单，于是我们的类加载器架构再次调整，如下图：

![image](https://user-images.githubusercontent.com/20350733/169441287-5fd40c71-4c40-4a9b-b8fb-bee264482a63.png)<br>
（图4：类加载器调整后，以spring boot举例项目在环境部署中实际类加载器的架构）

因为类加载器层面实现了隔离，满帮Mesh依赖驱动与目标业务依赖驱动完全隔离，互不影响。

### 满帮Mock遇到的问题
经过上述调整，产生了新的问题，这时候Mock同学找来了，说他们的插件，为什么发到环境上会出现java.lang.ClassCastException: A cannot be cast to A ，明明是相同的class，但是却无法转换的问题。:sweat_smile:




