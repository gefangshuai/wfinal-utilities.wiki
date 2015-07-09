PageRequest主要用于接受页面参数，封装page信息供model进行查询。
* int page: 当前页号
* int size: 每页数据条数

使用方法：
```java
int pageSize = 10;
PageRequest pageRequest = new PageRequest(getParaToInt("page", 1), pageSize);
```
**注意PageRequest中的page属性从1开始！**