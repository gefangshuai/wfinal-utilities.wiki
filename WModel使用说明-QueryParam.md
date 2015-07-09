对查询参数进行封装，有三个属性

* String column: 列名
* Operator operator: 操作符，`EQ("=")`, `NE("<>")`, `LT("<")`, `LE("<=")`, `GT(">")`, `GE(">=")`, `LK("like")`;
* Object value: 具体的查询值

这个类相对简单，就是对一组查询进行封装