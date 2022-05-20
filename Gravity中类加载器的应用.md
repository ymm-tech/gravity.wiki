# Gravity类加载器的发展历程
简述一下在Gravity建设过程中有关类加载器的使用
## 本地开发
agent本身是由AppClassLoader加载([The agent class will be loaded by the system class loader](https://docs.oracle.com/javase/8/docs/api/java/lang/instrument/package-summary.html#package.description))，为了加载插件定义，我们定义了AgentPluginClassLoader，该类加载器用于加载插件的定义，插件的拦截器等。所以一开始的设计如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169434319-252e0f23-05f9-41ca-9f89-22634ee81fd7.png)<br>（图1：AgentPluginClassLoader设计的初始方案）<br>
在此阶段，都处于本地开发阶段，字节码织入在本地开发模式下都按照预期的情况植入与生效
## 部署至环境
项目在本地正常开发，运行，但是当应用部署至环境时，字节码是正常植入了，目标实体也成功初始化了，但是切面真正运行时使用到业务class的地方都出现了NoClassDefFoundError，经过定位发现，以spring boot项目举例，如下：<br>
![image](https://user-images.githubusercontent.com/20350733/169436361-ed124b54-a84e-4d8b-a188-c1f582098419.png)<br>（图2：项目在环境部署中实际类加载器的架构）<br><br>
spring boot项目的类加载器可能还会因为引入web而类加载器还略有不同，但是不影响问题描述，就不画图赘述。

为什么本地正常运行，但是到了环境失败呢，这是因为运行时，类加载器层面的不同，首先观察图1，大家在本地开发spring boot项目时候，肯定都是使用main方法启动的，这时候业务的所有class都是由AppClassLoader加载，而我们的拦截器是由AgentPluginClassLoader加载的，当我们的拦截器代码中，声明要使用业务class时候，JVM会使用当前类加载器，也就是AgentPlugnClassLoader尝试加载的，当然因为双亲委托的原因，最后业务class肯定是由AppClassLoader加载的，这时候能保证找到想要的目标业务类，所以是没问题的。

但是发到环境后，如图2，业务class是由spring boot提供的LaunchedURLClassLoader负责加载的，这时候当我们的拦截器声明要使用业务class的时候，也是委托AgentPlugnClassLoader尝试加载，但是这时候AgentPlugnClassLoader以及所有的parent classLoader都没有业务class，所以这时候底层JVM会抛出NoClassDefFoundError。

所以问题未能复现的原因，是本地开发与环境上部署的类加载器层面上行为不一致，其实这个问题可以及早发现，比如早注意spring boot项目特殊的打包方式，要提供spring-boot-maven-plugin，还有打包解压后，特殊的文件目录格式，或者测试tomcat项目，tomcat项目的整体类加载器架构与spring boot类似，只不过在LunchedURLClassLoader层面纵向加了多层级，底层Webapp ClassLoader平行且相互间隔离。当然这是马后炮(大笑)。

**为什么实体成功初始化，但是执行时才出现了NoClassDefFoundError,可以参考：**<br>
[When and how a Java class is loaded and initialized?](https://www.programcreek.com/2013/01/when-and-how-a-java-class-is-loaded-and-initialized)<br>
[When does the JVM load classes?](https://stackoverflow.com/questions/7560721/when-does-the-jvm-load-classes?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)



