# Week 10：Spring Security 与 JWT

## 学习时间

2026-06-09 ~ 2026-06-15

## 本周概览

| 日期 | 学习内容 | 核心知识点 |
| --- | --- | --- |
| 周一 | Spring Security 认证流程 | UsernamePasswordAuthenticationFilter、ProviderManager、DaoAuthenticationProvider |
| 周二 | Spring Security 授权机制 | URL 权限、方法级权限、`@PreAuthorize`、`@PostFilter` |
| 周三 | JWT 集成 | JWT 工具类、认证过滤器、Token 生成、解析与刷新 |
| 周四 | OAuth2 集成 GitHub 登录 | 授权码模式、OAuth2 Client、第三方登录 |
| 周五 | 自定义认证：手机号 + 验证码 | 自定义 Token、Provider、Filter |
| 周六至周日 | LeetCode 刷题 | 滑动窗口、双指针、二分查找、区间合并、BFS |

## 专题笔记

- [Spring Security 认证流程](<notes/Spring Security 认证流程.md>)
- [Spring Security 授权机制](<notes/Spring Security 授权机制.md>)
- [JWT 集成](<notes/JWT 集成.md>)
- [OAuth2 集成 GitHub 登录](<notes/OAuth2 集成 GitHub 登录.md>)
- [自定义认证：手机号登录 + 验证码](<notes/自定义认证 - 手机号登录 + 验证码.md>)
- [LeetCode 练习汇总](leetcode/leetcode.txt)

## 一、认证流程

```text
请求
→ UsernamePasswordAuthenticationFilter
→ ProviderManager
→ DaoAuthenticationProvider
→ UserDetailsService 加载用户
→ 密码校验
→ SecurityContextHolder 保存认证信息
```

| 组件 | 作用 |
| --- | --- |
| `UsernamePasswordAuthenticationFilter` | 拦截登录请求，提取用户名和密码，创建未认证 Token |
| `ProviderManager` | 遍历认证提供者，选择支持当前 Token 的 Provider |
| `DaoAuthenticationProvider` | 调用 `UserDetailsService` 加载用户并校验密码 |
| `SecurityContextHolder` | 保存当前线程的认证信息 |

## 二、授权机制

### URL 权限控制

通过 `HttpSecurity.authorizeHttpRequests()` 配置：

| 方法 | 作用 |
| --- | --- |
| `permitAll()` | 允许匿名访问 |
| `hasRole("ADMIN")` | 要求拥有 `ROLE_ADMIN` 角色 |
| `hasAuthority("order:read")` | 要求拥有指定权限标识 |

### 方法级权限控制

| 注解 | 作用 |
| --- | --- |
| `@PreAuthorize` | 方法执行前进行权限检查 |
| `@PostFilter` | 方法执行后过滤返回集合中的数据 |

## 三、JWT 集成

```text
登录成功
→ 生成 Access Token / Refresh Token
→ 客户端保存 Token
→ 后续请求携带 Authorization: Bearer <token>
→ 过滤器解析并校验 Token
→ 将认证信息写入 SecurityContext
```

JWT 通常由 Header、Payload 和 Signature 三部分组成。Payload 不应存放密码等敏感信息；生产环境还需要考虑密钥管理、过期时间、刷新策略、注销与 Token 撤销。

## 四、OAuth2 集成 GitHub 登录

授权码模式的主要流程：

```text
用户点击 GitHub 登录
→ 重定向到 GitHub 授权页
→ 用户授权
→ GitHub 回调并携带授权码
→ 后端使用授权码换取 Access Token
→ 获取 GitHub 用户信息
→ 创建本系统登录会话或 JWT
```

配置时需要在 GitHub 注册 OAuth App，并妥善保存 `client-id` 和 `client-secret`，不要把密钥提交到公开仓库。

## 五、自定义手机号认证

扩展 Spring Security 通常需要三个组件：

| 组件 | 作用 |
| --- | --- |
| `SmsCodeAuthenticationToken` | 封装手机号、验证码和认证状态 |
| `SmsCodeAuthenticationProvider` | 校验验证码并加载用户 |
| `SmsCodeAuthenticationFilter` | 拦截 `/login/sms` 等登录请求 |

验证码应设置有效期、使用次数和发送频率限制，避免被爆破或滥用。

## 六、代码示例

### 6.1 方法级权限

```java
@PreAuthorize("hasAuthority('order:read')")
public List<Order> getAllOrders() {
    return orderMapper.findAll();
}

@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
public Order getOrder(Long userId, Long orderId) {
    return orderMapper.findById(orderId);
}
```

### 6.2 JWT 过滤器核心逻辑

```java
String authHeader = request.getHeader("Authorization");
if (authHeader != null && authHeader.startsWith("Bearer ")) {
    String token = authHeader.substring(7);
    if (jwtUtil.validateToken(token)) {
        UsernamePasswordAuthenticationToken authentication =
            new UsernamePasswordAuthenticationToken(
                userDetails, null, userDetails.getAuthorities()
            );
        SecurityContextHolder.getContext().setAuthentication(authentication);
    }
}
```

### 6.3 自定义认证 Provider

```java
@Component
public class SmsCodeAuthenticationProvider implements AuthenticationProvider {
    @Override
    public Authentication authenticate(Authentication authentication) {
        // 1. 校验验证码
        // 2. 加载用户信息
        // 3. 返回已认证 Token
        return null;
    }
}
```

## 七、LeetCode 刷题

| 序号 | 题号 | 题目 | 核心考点 |
| --- | --- | --- | --- |
| 1 | 3 | 无重复字符的最长子串 | 滑动窗口 |
| 2 | 15 | 三数之和 | 双指针与排序 |
| 3 | 33 | 搜索旋转排序数组 | 二分查找 |
| 4 | 56 | 合并区间 | 排序与贪心 |
| 5 | 102 | 二叉树的层序遍历 | BFS / 队列 |

## 八、面试速答

| 问题 | 答案 |
| --- | --- |
| Spring Security 认证流程？ | Filter 提取凭证，ProviderManager 选择 Provider，Provider 通过 UserDetailsService 加载用户并校验 |
| `hasRole` 和 `hasAuthority` 的区别？ | `hasRole` 会按规则添加 `ROLE_` 前缀，`hasAuthority` 使用完整权限标识 |
| JWT 由哪几部分组成？ | Header、Payload、Signature |
| OAuth2 授权码模式的步骤？ | 重定向授权、获取授权码、换取令牌、访问资源 |
| 如何扩展手机号登录？ | 自定义 Token、Provider 和 Filter，并接入验证码与用户服务 |
| `@PostFilter` 的作用？ | 在方法执行后过滤返回结果 |
