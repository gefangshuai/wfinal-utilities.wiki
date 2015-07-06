MenuMapperPlugin使用说明
----
# 项目配置
MenuMapperPlugin是基于`wfinal-core`插件，所以首先需要在项目中引入：
```xml
<dependency>
    <groupId>io.github.gefangshuai</groupId>
    <artifactId>wfinal-core</artifactId>
    <version>2.0.0</version>
</dependency>
```
然后在项目自定义config中添加插件
```java
@Override
public void configPlugin(Plugins me) {
    MenuMapperPlugin menuMapperPlugin = new MenuMapperPlugin();
    me.add(menuMapperPlugin);
}
```
继续在config中添加拦截器
```
@Override
public void configInterceptor(Interceptors me) {
    me.add(new MenuMapperInterceptor());
}
```
配置完成！
# 使用说明
