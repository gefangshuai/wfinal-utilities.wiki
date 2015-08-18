wfinal-security 是一套基于jfinal轻量的安全框架，实现的基本功能有：
- 托管用户登录验证管理
  - 用户登录验证
  - 登录成功返回到之前访问的界面
  - 记住密码(搁置)
  - 特定请求登录权限的验证 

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

# 相关注解及说明
## `@LoginRequired`
登录验证标识

## `@LoginClear`
清除登录验证标识（将请求加入例外）

# 使用方法
## 框架集成
首先集成到jfinal中：
```java
// 插件集成
SecurityPlugin securityPlugin = new SecurityPlugin();
SecurityRule securityRule = new SecurityRule();

SecurityRule.setBackToLoginPage(true); // 设置验证失败是否跳转到登录界面
SecurityRule.setLoginUrl("/signin");  // 登录地址
SecurityRule.setSubjectKey("subject"); // 登录信息存入session的key
// 设置全局的url拦截规则

securityRule.setFilterUrls(new String[]{"/user", "/book"}); // 只要是/user开头或/book开头的连接都拦截
securityPlugin.setSecurityRule(securityRule);
securityRule.setUseAccessActionFilter(true); // 定义了是否开启AccessFilter过滤，@since V2.1.5

me.add(securityPlugin); // 加入到插件列表中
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
}, this);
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
    }, this);

    if (isLogin) {
        FlashMessageUtils.redirectSuccessMessage(this, "/", "登录成功，欢迎访问！");
    }else{
        FlashMessageUtils.redirectErrorMessage(this, "/signin", "登录失败，请重新登录！");
    }
}
```
> **小技巧:** 如果要设置登陆成功后跳转回被拦截的请求地址，可以先通过封装好的工具类`SecurityKit.getUrlBeforeLogin(controller)`拿到这个url，然后再redirect回去。整个过程可以这样实现：
```java
if (isLogin) {
    FlashMessageUtils.redirectSuccessMessage(this, SecurityKit.getUrlBeforeLogin(this), "登录成功，欢迎访问！");
}else{
    FlashMessageUtils.redirectErrorMessage(this, "/signin", "登录失败，请重新登录！");
}
```

### 开启登录权限：
- 如果某个或某些请求需要登录后才能操作，则通过注解`@LoginRequired`即可使其生效，`@LoginRequired`注解支持类级别及方法级别。

- 如果要将特定前缀的请求加入过滤中，可以在插件中设置`SecurityRule`，设置方法可以参考前面的[框架集成](#框架集成)。

以上两种方式是并行的，任意一种方式都会使拦截生效，所以在使用过程中可以择优选择其中一种或者两种结合使用

### 清除登录验证权限
如果要将某个特例的action请求不进行拦截，可以用`@LoginClear`注解，这样类上面的`@LoginRequired`注解或者全局的`SecurityRule`访问此action时都不会生效。

## `AccessFilter`功能说明
`AccessFilter`定义了具体某些请求的验证规则，**此功能结合登录`SecurityKit.login()`使用**，即：只有登录后的`Subject`才具有权限，如果没有登录，则统一返回403错误。

### 使用方法
在判断用户登陆成功后，构造`Subject`时，将当前用户得角色或权限传入：

```java
 boolean isLogin = SecurityKit.login(new LoginValidateProxy() {
    @Override
    public Subject loginCheck() {
        if (HashKit.md5(password).equals(dbUser.getStr("password"))) {
            return new Subject(dbUser, true, new String[]{"admin"});
        }
    }
}, this);
```

结合`@AccessPermissions`注解

如上，同时将`admin`权限授权给当前subject。这个时候请求的Controller或者Method带下面注解是可以正常被请求的(只要包含`admin`)：
- @AccessPermissions({"admin"})
- @AccessPermissions({"admin", "expert"})
- 等任何只要包含`admin`的`@AccessPermissions`

带下面注解的请求是会跳转到403页面的(不包含`admin`)：
- @AccessPermissions({"user"})
- @AccessPermissions({"user", "expert"})
- 等任何只要不包含`admin`的`@AccessPermissions`

### 定义全局的`AccessFilter`

可以直接在项目中定义全局的拦截请求规则，这样如果没有加`@AccessPermissions`，也能起到一个拦截的所用。使用方法就是设置`SecurityRule`中的`accessPermissionMap`属性，将权限或角色标识对应到相应的Controller中，这样访问此Controller中的请求，只要有此标识，就能通过，没有标识就返回403。

```java
accessPermissionMap.put("admin", new Controller[]{UserController.class, BookController.class})
```

### 排除特殊请求（`@AccessClear`）
如果要排除某个(Action级别)或某些(Controller级别)特殊的请求，只需要在controller或者action method上加上`@AccessClear`注解即可。

>注意事项:
如果在Controller上加了@AccessClear，则此Controller中的action method都不会过滤，如果Controller上没加，但是action method上加了@AccessClear，则只有此action method的请求不会过滤。如果Controller和action method都加了@AccessClear，则遵循controller优先，即：**所有的请求都不过滤**！

## `SecurityRule`属性说明
`SecurityRule` 定义了整个框架的自定义信息，属性如下：

- String[] filterUrls;    // 要过滤的url
- String loginUrl;    // 登录url
- boolean backToLoginPage = false;    // 登录失败是否跳转回登陆页面
- boolean useAccessActionFilter = false;  // 是否启用AccessFilter功能验证
- Map<String, Class<? extends Controller>[]> accessPermissionMap;     // 特定权限对应的请求地址前缀，如: <code>accessPermissionMap.put("admin", new Controller[]{new Controller[]{UserController.class, BookController.class})</code>
- String subjectKey = SecurityConst.SECURITY_SESSION_SUBJECT_KEY;     // 前台获取登录信息的key，默认`SecurityConst.SECURITY_SESSION_SUBJECT_KEY`

上面的`subjectKey`是关键，系统默认key为`SecurityConst.SECURITY_SESSION_SUBJECT_KEY`的值，也就是`security_session_subject_key`。

前台只需要通过el表达式`${subjectKey}`即可获取整个信息，通过`${subjectKey.get()}`获取登录时自己存入的“T”对象信息，如默认：
```jsp
当前登录用户为：<a href="#">${security_session_subject_key.get().username}</a>
```