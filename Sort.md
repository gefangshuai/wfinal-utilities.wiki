Sort主要用于排序的封装，两个参数：
* String columnName: 列名
* Direction direction: 排序方向，`Direction.ASC` 和 `Direction.DESC`。很好理解。

使用过程中直接创建即可:
```java
Sort sort = new Sort("createDate", Direction.ASC);
```
