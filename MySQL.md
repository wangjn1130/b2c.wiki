unique Key是唯一键，而Primary key是主键
Primary key 与Unique Key都是唯一性约束。但二者有很大的区别：

1、Primary key的1个或多个列 必须为NOT NULL，如果列为NULL，在增加PRIMARY KEY时，列自动更改为NOT NULL。而UNIQUE KEY 对列没有此要求。
 
2、一个表只能有一个PRIMARY KEY，但可以有多个UNIQUE KEY。