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
## 框架集成
首先集成到jfinal中：
```java
// 插件集成
MenuMapperPlugin menuMapperPlugin = new MenuMapperPlugin("headerMenu");
me.add(menuMapperPlugin);
me.add(new SecurityPlugin("/signin", true, "subject"));

// 全局拦截器集成
me.add(new SecurityInterceptor());
```

## 登录验证
登录验证的主动权完全交由框架使用者，本框架仅需要来处理校验结果，校验方式如下：
在Controller的检查登录对应的Action方法中，调用`SecurityKit.login()`完成校验：
```java
boolean isLogin = SecurityKit.login(new LoginValidateProxy() {
    @Override
    public Subject loginCheck() {
        if (HashKit.md5(password).equals(dbUser.getStr("password"))) {
            return new Subject(dbUser, true);
        }
        return null;
    }
}, getSession());
```
如果校验成功，则自行构造`Subject`对象返回，如果失败，不需处理。
然后拿到`isLogin`变量，如果为`true`，则代表登录成功，如果为`false`，则代表登录失败。剩下的开发者自行处理即可！
完整示例代码如下：
```java
/**
 * 用户登录检查
 */
public void checkLogin() {
    final String username = getPara("username");
    final String password = getPara("password");
    final User dbUser = User.dao.findByUsername(username);

    boolean isLogin = SecurityKit.login(new LoginValidateProxy() {
        @Override
        public Subject loginCheck() {
            if (HashKit.md5(password).equals(dbUser.getStr("password"))) {
                return new Subject(dbUser, true);
            }
            return null;
        }
    }, getSession());

    if (isLogin) {
        FlashMessageUtils.redirectSuccessMessage(this, "/", "登录成功，欢迎访问！");
    }else{
        FlashMessageUtils.redirectErrorMessage(this, "/signin", "登录失败，请重新登录！");
    }
}
```

## 开启登录权限：
如果某个或某些请求需要登录后才能操作，则通过注解`@LoginRequired`即可使其生效，`@LoginRequired`注解支持类级别及方法级别。

## 视图变量使用
`SecurityPlugin`插件有两个构造方法
- public SecurityPlugin(String loginUrl, boolean backToLoginPage): 
  - loginUrl： 登录地址
  - backToLoginPage：登录失败是否跳转回登陆页面
- public SecurityPlugin(String loginUrl, boolean backToLoginPage, String subjectKey)
  - loginUrl： 登录地址
  - backToLoginPage：登录失败是否跳转回登陆页面
  - subjectKey：登录信息则session中存储的key。
上面的`subjectKey`是关键，如果用第一个构造方法，也就是不传subjectKey，系统默认key为`SecurityConst.SECURITY_SESSION_SUBJECT_KEY`的值，也就是`security_session_subject_key`。

前台只需要通过el表达式`${subjectKey}`即可获取整个信息，通过`${subjectKey.get()}`获取登录时自己存入的“T”对象信息