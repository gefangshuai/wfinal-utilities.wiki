wfinal-security 是一套基于jfinal轻量的安全框架，实现的基本功能有：
- 托管用户登录验证管理
  - 用户登录验证
  - 登录成功返回到之前访问的界面(未实现)
  - 记住密码(未实现)
  - 特定请求登录权限的验证 
- 角色对应功能访问控制管理(未实现)
- 更细粒度的权限验证(未实现)

# 基本原理
通过构造`SecurityPlugin`及`SecurityInterceptor`，将框架集成到app中。
通过核心类的调用，完成验证。

# 关键类
## `SecurityConst`：
保存常量信息，如用户信息在session中的key

## `Subject`
登录用户的信息，一个登录用户对应一个subject，subject中描述用户是否登录及登录信息（登录信息具体存什么开发者自己决定）

## `SecurityKit`
安全认证类。这个验证的调用都是来自这个类，此类中封装了校验的规则。

# 使用方法
首先集成到jfinal中：
```java
// 插件集成
MenuMapperPlugin menuMapperPlugin = new MenuMapperPlugin("headerMenu");
me.add(menuMapperPlugin);
me.add(new SecurityPlugin("/signin", true, "subject"));

// 全局拦截器集成
me.add(new SecurityInterceptor());
```