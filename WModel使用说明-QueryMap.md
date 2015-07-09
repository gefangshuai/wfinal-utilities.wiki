承载查询参数[QueryParam](https://github.com/gefangshuai/wfinal-utilities/wiki/QueryParam)，最终拼接sql供model进行查询。

其中封装了两种查询方法：`and 连接查询` 和 `or 连接查询`。

# 使用方法
假如页面查询同时有多个参数: `name(名字)`,`age(年龄)`,`memo(备注)`。现在我们要查询"姓李, 年龄大于18小于25, 并且备注中有`java`关键字"的用户。

查询方法如下：

* 首先用任意参数构造[QueryParam](https://github.com/gefangshuai/wfinal-utilities/wiki/QueryParam)。
```java
QueryParam queryParam = new QueryParam("name", Operator.LK, QueryUtils.getLikeValueRight("李"));
```
* 然后继续构造`QueryMap`
```java
QueryMap queryMap = new QueryMap(queryParam)
```
* 继续拼接参数即可
```java
queryMap.and("age", Operator.GT, "18").and("age", Operator.LT, "25").and("memo", QueryUtils.getLikeValue("java"));
```

当然为了简单可以一步到位：
```java
QueryMap queryMap = new QueryMap(new QueryParam("name", Operator.LK, QueryUtils.getLikeValueRight("李")))
    .and("age", Operator.GT, "18")
    .and("age", Operator.LT, "25")
    .and("memo", QueryUtils.getLikeValue("java"));
```
* 最后将`QueryMap`传递查询即可：
```java
User.dao.findAll(queryMap);
```
**使用起来非常简单，省去了自己写一堆sql**