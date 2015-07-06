# 介绍
`wfinal-core` 是基于jfinal极速开发框架的一个扩展，集成了`jfinal`相关依赖、`druid`连接池、`wincn-commons工具类集合`、`servlet-api`及`jstl`，所以引用此扩展后不需要在额外引入上述依赖。本扩展会同步保持jfinal最新版，体验极速开发最新特性！
# 使用方法
首先在pom文件中添加[仓库信息](https://github.com/gefangshuai/maven)：
```xml
<repositories>
    <repository>
        <id>haoch-maven-snapshot-repository</id>
        <name>haoch-maven-snapshot-repository</name>
        <url>https://raw.github.com/gefangshuai/maven/master/</url>
    </repository>
</repositories>
```
然后添加依赖
```xml
<dependency>
    <groupId>io.github.gefangshuai</groupId>
    <artifactId>wfinal-core</artifactId>
    <version>2.0</version>
</dependency>
```
# API说明
1. [MenuMapperPlugin使用说明](MenuMapperPlugin使用说明)