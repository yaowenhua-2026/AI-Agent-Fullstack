# Week 09：Spring 核心进阶

## 学习时间

2026-05-20 ~ 2026-05-26

## 本周概览

| 日期 | 学习内容 | 产出 |
| --- | --- | --- |
| 周一 | Spring Boot 启动流程 | 启动流程与关键阶段笔记 |
| 周二 | 自动配置原理与自定义 Starter | 手写 Hello Starter |
| 周三 | 条件注解 `@Conditional` | 常用条件注解整理 |
| 周四 | Bean 生命周期与 BeanPostProcessor | Bean 监控示例 |
| 周五 | Spring 事件机制 | 用户注册事件监听 |
| 周六 | LeetCode 图算法 | 岛屿数量、腐烂的橘子 |

## 专题笔记

- [Spring Boot 启动流程](<notes/Spring Boot 启动流程.md>)
- [自动配置原理与自定义 Starter](<notes/自动配置原理与自定义Starter.md>)
- [条件注解](notes/条件注解.md)
- [Bean 生命周期](notes/Bean生命周期.md)
- [Spring 事件机制](notes/Spring事件机制.md)
- [LeetCode 练习汇总](leetcode/leetcode.txt)

## 一、Spring Boot 启动流程

整体可以概括为：

```text
创建 SpringApplication
→ 执行 run()
→ 准备环境与监听器
→ 创建 ApplicationContext
→ 刷新容器
→ 执行 Runner
```

`refresh()` 是容器初始化的核心阶段，涉及 BeanFactory 准备、BeanPostProcessor 注册、事件广播器初始化、单例 Bean 实例化以及 Web 服务器启动等工作。

## 二、自动配置与自定义 Starter

一个简单 Starter 通常包含：

| 组件 | 作用 |
| --- | --- |
| `HelloProperties` | 绑定配置文件中的属性 |
| `HelloService` | 提供具体能力 |
| `HelloAutoConfiguration` | 根据条件创建并装配 Bean |

Spring Boot 3.x 通常通过 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 声明自动配置类。

## 三、常用条件注解

| 注解 | 作用 | 记忆方式 |
| --- | --- | --- |
| `@ConditionalOnMissingBean` | 容器中没有指定 Bean 时才创建 | “用户没提供，我提供默认实现” |
| `@ConditionalOnProperty` | 配置项满足条件时生效 | “听配置的” |
| `@ConditionalOnClass` | 类路径存在指定类时生效 | “有这个类才生效” |

## 四、Bean 生命周期

常见主线为：

```text
实例化
→ 属性注入
→ Aware 接口回调
→ BeanPostProcessor 前置处理
→ 初始化方法
→ BeanPostProcessor 后置处理
→ Bean 可用
→ 销毁回调
```

初始化回调可能涉及 `@PostConstruct`、`InitializingBean#afterPropertiesSet` 和自定义 `init-method`；销毁阶段对应 `@PreDestroy`、`DisposableBean#destroy` 和自定义 `destroy-method`。

## 五、Spring 事件机制

```text
事件 Event
→ 发布器 ApplicationEventPublisher
→ 事件广播器 ApplicationEventMulticaster
→ 监听器 ApplicationListener / @EventListener
```

事件机制体现了观察者模式，可用于解耦注册成功后的通知、积分等扩展动作。需要注意同步事件与异步事件的异常、事务边界差异。

## 六、代码示例

### 6.1 自动配置类

```java
@Configuration
@EnableConfigurationProperties(HelloProperties.class)
@ConditionalOnClass(HelloService.class)
public class HelloAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public HelloService helloService(HelloProperties properties) {
        return new HelloService(properties.getPrefix(), properties.getSuffix());
    }
}
```

### 6.2 配置开关

```java
@ConditionalOnProperty(
    prefix = "monitor",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = false
)
```

### 6.3 BeanPostProcessor

```java
@Component
public class MyBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        System.out.println("初始化前: " + beanName);
        return bean;
    }
}
```

### 6.4 事件监听

```java
@Component
public class UserRegisterListener {
    @EventListener
    public void handleSendEmail(UserRegisterEvent event) {
        System.out.println("发送邮件给: " + event.getEmail());
    }
}
```

## 七、LeetCode 图算法

| 题目 | 核心算法 |
| --- | --- |
| 200. 岛屿数量 | DFS / BFS 遍历 |
| 994. 腐烂的橘子 | 多源 BFS |

## 八、面试速答

| 问题 | 答案 |
| --- | --- |
| Spring Boot 启动流程？ | 创建应用对象、准备环境、创建并刷新容器、执行 Runner 等阶段 |
| `refresh()` 做了哪些重要事情？ | 注册后置处理器、初始化事件机制、实例化单例 Bean、启动 Web 容器等 |
| 如何编写一个 Starter？ | 准备属性类、业务类、自动配置类和自动配置声明文件 |
| `@ConditionalOnMissingBean` 的作用？ | 允许使用者覆盖或自定义默认 Bean |
| BeanPostProcessor 的作用？ | 在 Bean 初始化前后插入自定义处理逻辑 |
| Spring 事件机制是什么？ | 基于观察者模式实现事件发布与监听，降低业务耦合 |
