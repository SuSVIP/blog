---
title: SpringBoot02：运行原理初探
date: 2026-11-29T19:18:31+08:00
draft: false
categories: 
  - 后端             #分类
tags:                       #标签
  - Java
  - SpringBoot
---
# SpringBoot02：运行原理初探

## 运行原理探究

我们之前写的 HelloSpringBoot，到底是怎么运行的呢，Maven 项目，我们一般从 pom.xml 文件探究起。

### pom.xml

#### 父依赖

其中它主要是依赖一个父项目，主要是管理项目的资源过滤及插件！

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.2.5.RELEASE</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
```

点进去，发现还有一个父依赖：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-dependencies</artifactId>
    <version>2.2.5.RELEASE</version>
    <relativePath>../../spring-boot-dependencies</relativePath>
</parent>
```

这里才是真正管理 SpringBoot 应用里面所有依赖版本的地方，SpringBoot 的版本控制中心；

以后我们导入依赖默认是不需要写版本；但是如果导入的包没有在依赖中管理着就需要手动配置版本了。

#### 启动器 spring-boot-starter

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

springboot-boot-starter-xxx：就是 spring-boot 的场景启动器。

spring-boot-starter-web：帮我们导入了 web 模块正常运行所依赖的组件。

SpringBoot 将所有的功能场景都抽取出来，做成一个个的 starter（启动器），只需要在项目中引入这些 starter 即可，所有相关的依赖都会导入进来，我们要用什么功能就导入什么样的场景启动器即可；我们未来也可以自己自定义 starter。

### 主启动类

分析完了 pom.xml 来看看这个启动类。

#### 默认的主启动类

```java
// @SpringBootApplication 来标注一个主程序类，说明这是一个 Spring Boot 应用
@SpringBootApplication
public class SpringbootApplication {
    public static void main(String[] args) {
        // 以为是启动了一个方法，没想到启动了一个服务
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

但是一个简单的启动类并不简单！我们来分析一下这些注解都干了什么。

#### @SpringBootApplication

作用：标注在某个类上说明这个类是 SpringBoot 的主配置类，SpringBoot 就应该运行这个类的 main 方法来启动 SpringBoot 应用。

进入这个注解：可以看到上面还有很多其他注解！

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(
    excludeFilters = {
        @Filter(type = FilterType.CUSTOM, classes = {TypeExcludeFilter.class}),
        @Filter(type = FilterType.CUSTOM, classes = {AutoConfigurationExcludeFilter.class})
    }
)
public @interface SpringBootApplication {
    // ......
}
```

#### @ComponentScan

这个注解在 Spring 中很重要，它对应 XML 配置中的元素。

作用：自动扫描并加载符合条件的组件或者 bean，将这个 bean 定义加载到 IOC 容器中。

#### @SpringBootConfiguration

作用：SpringBoot 的配置类，标注在某个类上，表示这是一个 SpringBoot 的配置类。

我们继续进去这个注解查看：

```java
// 点进去得到下面的 @Component
@Configuration
public @interface SpringBootConfiguration {
}

@Component
public @interface Configuration {
}
```

这里的 `@Configuration`，说明这是一个配置类，配置类就是对应 Spring 的 xml 配置文件；

里面的 `@Component` 这就说明，启动类本身也是 Spring 中的一个组件而已，负责启动应用！

我们回到 SpringBootApplication 注解中继续看。

#### @EnableAutoConfiguration

`@EnableAutoConfiguration`：开启自动配置功能。

以前我们需要自己配置的东西，而现在 SpringBoot 可以自动帮我们配置；`@EnableAutoConfiguration` 告诉 SpringBoot 开启自动配置功能，这样自动配置才能生效。

点进注解接续查看：

`@AutoConfigurationPackage`：自动配置包。

```java
@Import({Registrar.class})
public @interface AutoConfigurationPackage {
}
```

`@import`：Spring 底层注解 `@import`，给容器中导入一个组件。

`Registrar.class` 作用：将主启动类的所在包及包下面所有子包里面的所有组件扫描到 Spring 容器。

这个分析完了，退到上一步，继续看：

`@Import({AutoConfigurationImportSelector.class})`：给容器导入组件。

AutoConfigurationImportSelector：自动配置导入选择器，那么它会导入哪些组件的选择器呢？我们点击去这个类看源码：

1. 这个类中有一个这样的方法：

```java
// 获得候选的配置
protected List<String> getCandidateConfigurations(AnnotationMetadata metadata, AnnotationAttributes attributes) {
    // 这里的 getSpringFactoriesLoaderFactoryClass() 方法
    // 返回的就是我们最开始看的启动自动导入配置文件的注解类：EnableAutoConfiguration
    List<String> configurations = SpringFactoriesLoader.loadFactoryNames(
        this.getSpringFactoriesLoaderFactoryClass(), this.getBeanClassLoader());
    Assert.notEmpty(configurations,
        "No auto configuration classes found in META-INF/spring.factories. " +
        "If you are using a custom packaging, make sure that file is correct.");
    return configurations;
}
```

2. 这个方法又调用了 SpringFactoriesLoader 类的静态方法！我们进入 SpringFactoriesLoader 类 `loadFactoryNames()` 方法：

```java
public static List<String> loadFactoryNames(Class<?> factoryClass, @Nullable ClassLoader classLoader) {
    String factoryClassName = factoryClass.getName();
    // 这里它又调用了 loadSpringFactories 方法
    return (List) loadSpringFactories(classLoader)
        .getOrDefault(factoryClassName, Collections.emptyList());
}
```

3. 我们继续点击查看 `loadSpringFactories` 方法：

```java
private static Map<String, List<String>> loadSpringFactories(@Nullable ClassLoader classLoader) {
    // 获得 classLoader，我们返回可以看到这里得到的就是 EnableAutoConfiguration 标注的类本身
    MultiValueMap<String, String> result = (MultiValueMap) cache.get(classLoader);
    if (result != null) {
        return result;
    } else {
        try {
            // 去获取一个资源 "META-INF/spring.factories"
            Enumeration<URL> urls = classLoader != null
                ? classLoader.getResources("META-INF/spring.factories")
                : ClassLoader.getSystemResources("META-INF/spring.factories");
            LinkedMultiValueMap result = new LinkedMultiValueMap();

            // 将读取到的资源遍历，封装成为一个 Properties
            while (urls.hasMoreElements()) {
                URL url = (URL) urls.nextElement();
                UrlResource resource = new UrlResource(url);
                Properties properties = PropertiesLoaderUtils.loadProperties(resource);
                Iterator var6 = properties.entrySet().iterator();

                while (var6.hasNext()) {
                    Entry<?, ?> entry = (Entry) var6.next();
                    String factoryClassName = ((String) entry.getKey()).trim();
                    String[] var9 = StringUtils.commaDelimitedListToStringArray((String) entry.getValue());
                    int var10 = var9.length;

                    for (int var11 = 0; var11 < var10; ++var11) {
                        String factoryName = var9[var11];
                        result.add(factoryClassName, factoryName.trim());
                    }
                }
            }

            cache.put(classLoader, result);
            return result;
        } catch (IOException var13) {
            throw new IllegalArgumentException(
                "Unable to load factories from location [META-INF/spring.factories]", var13);
        }
    }
}
```

4. 发现一个多次出现的文件：spring.factories，全局搜索它。

#### spring.factories

我们根据源头打开 spring.factories，看到了很多自动配置的文件；这就是自动配置根源所在！

#### WebMvcAutoConfiguration

我们在上面的自动配置类随便找一个打开看看，比如：WebMvcAutoConfiguration。

可以看到这些一个个的都是 JavaConfig 配置类，而且都注入了一些 Bean，可以找一些自己认识的类，看着熟悉一下！

所以，自动配置真正实现是从 classpath 中搜寻所有的 `META-INF/spring.factories` 配置文件，并将其中对应的 `org.springframework.boot.autoconfigure` 包下的配置项，通过反射实例化为对应标注了 `@Configuration` 的 JavaConfig 形式的 IOC 容器配置类，然后将这些都汇总成为一个实例并加载到 IOC 容器中。

**结论：**

- SpringBoot 在启动的时候从类路径下的 `META-INF/spring.factories` 中获取 EnableAutoConfiguration 指定的值；
- 将这些值作为自动配置类导入容器，自动配置类就生效，帮我们进行自动配置工作；
- 整个 J2EE 的整体解决方案和自动配置都在 springboot-autoconfigure 的 jar 包中；
- 它会给容器中导入非常多的自动配置类（xxxAutoConfiguration），就是给容器中导入这个场景需要的所有组件，并配置好这些组件；
- 有了自动配置类，免去了我们手动编写配置注入功能组件等的工作。

现在大家应该大概的了解了下，SpringBoot 的运行原理，后面我们还会深化一次！

## SpringApplication

### 不简单的方法

我最初以为就是运行了一个 main 方法，没想到却开启了一个服务：

```java
@SpringBootApplication
public class SpringbootApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

### SpringApplication.run 分析

分析该方法主要分两部分，一部分是 SpringApplication 的实例化，二是 run 方法的执行。

#### SpringApplication

这个类主要做了以下四件事情：

1. 推断应用的类型是普通的项目还是 Web 项目；
2. 查找并加载所有可用初始化器，设置到 initializers 属性中；
3. 找出所有的应用程序监听器，设置到 listeners 属性中；
4. 推断并设置 main 方法的定义类，找到运行的主类。

查看构造器：

```java
public SpringApplication(ResourceLoader resourceLoader, Class... primarySources) {
    // ......
    this.webApplicationType = WebApplicationType.deduceFromClasspath();
    this.setInitializers(this.getSpringFactoriesInstances());
    this.setListeners(this.getSpringFactoriesInstances(ApplicationListener.class));
    this.mainApplicationClass = this.deduceMainApplicationClass();
}
```

### run 方法流程分析

```mermaid
flowchart TD
    %% ===================== 实例化加载区域 =====================
    subgraph Init["实例化加载区域（黄色）"]
        A1["SpringApplication 启动"] --> A2["new SpringApplication()<br/>1. 构造函数"]
        A2 --> A3["init 加载初始化"]

        A3 --> B1["第一步：推断应用类型是否为 WEB"]
        B1 --> B2["第二步：加载所有可用初始化器"]
        B2 --> B3["第三步：设置所有程序监听器"]
        B3 --> B4["第四步：推断并设置 main 方法的定义类"]

        B4 --> C1["根据传入的类名，得到所需工厂集合的实例<br/>getSpringFactoriesInstances"]
        C1 --> C2["通过类加载器获取 spring.factories 文件"]
        C2 --> C3["获取文件中工厂类的全路径"]
        C3 --> C4["通过工厂类反射，得到工厂的 class 对象，构造方法"]
        C4 --> C5["生成工厂类实例，并返回"]
        C5 -.底层依旧采用 factoriesInstances.-> C1
    end

    %% ===================== run 方法执行区域 =====================
    subgraph Run["run 方法执行区域（红色）"]
        A2 --> D1["2.实例对象.run<br/>开始执行run方法"]

        D1 --> D2["step1：headless 系统属性设置"]
        D1 --> D3["计时器实例并启动<br/>应用监听器开始监听"]

        D2 --> D4["step2：初始化监听器<br/>getRunListeners(args)"]
        D4 --> D5["step3：打印 banner 图案"]
        D4 --> D6["启动已准备好的监听器"]

        D4 --> D7["step4：装配环境参数<br/>DefaultApplicationArguments"]
        D7 --> E1["创建配置环境 web/standard"]
        E1 --> E2["加载属性资源"]
        E2 --> E3["加入预监听集合"]

        D1 --> D8["step5"]
        D8 --> D9["上下文区域"]

        D9 --> D10["step6：根据类型创建<br/>web/standard 上下文"]
        D10 --> D11["step6.1"]

        D11 --> D12["上下文刷新 refreshContext"]
        D12 --> F1["bean 工厂加载"]
        D12 --> F2["通过工厂生产 Bean"]
        D12 --> F3["刷新生命周期"]

        D12 --> D13["step7：准备上下文异常报告器"]
        D13 -.底层依旧采用 factoriesInstances.-> C1

        D12 --> D14["step8：上下文前置处理 prepareContext"]
        D14 --> G1["environment 环境设置"]
        D14 --> G2["initialize 初始化设置，可扩展"]
        D14 --> G3["资源获取并 load"]
        D14 --> G4["配置监听"]

        D12 --> D15["step9"]
        D12 --> D16["step10：上下文后置结束处理 afterRefresh"]

        D16 --> D17["step11：发布应用上下文启动完成"]
        D17 --> D18["step12：执行 Runner 运行器"]
        D18 --> D19["step13：发布应用上下文就绪并返回"]
        D19 --> D20["SpringApplication 启动结束"]

        D3 --> H1["计时器结束监听结束"]
    end
```


跟着源码和这幅图就可以一探究竟了！
