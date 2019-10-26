#### 在安装完mysql之后，系统会自动创建以下几个库：
1. information_schema：主要存储了系统中的一些数据库对象信息。比如用户表信息、列信
息、权限信息、字符集信息、分区信息等。
2. cluster：存储了系统的集群信息。
3. mysql：存储了系统的用户权限信息。
4. test：系统自动创建的测试数据库，任何用户都可以使用。
### DDL
#### 查看表定义信息
desc mytable;
#### 查看表的创建语句
show create table mytable \G;   -- 添加\G是为了使用竖排打印的方式，方便阅读 
#### 修改表字段类型
alter table tablename modify [COLUMN] column_definition [FIRST|AFTER col_name]
alter table mytable modify my_field varchar(200);
#### 修改字段名
alter table tablename change [COLUMN] old_filed_name column_definition [FIRST|AFTER col_name]
alter table mytable change my_old_filed my_new_field varchar(16);
#### 修改字段顺序
在ADD、MODIFY、CHANGE中都有一个可选的选项[FIRST|AFTER col_name]，可以通过这个选项来改变字段的顺序
#### 修改表名
alter table tablename rename [TO] new_tablename

### DML
1. Mysql可以一次插入多条记录：insert into tablename(field1, field2) values ('a', 'b'), ('c', 'd')多条记录之间使用逗号分隔开
2. 删除多个表的数据：delete t1, t2 from t1, t2 [WHERE CONDITION]
3. 查询
SELECT [field1,field2,……fieldn] fun_name  
FROM tablename
[WHERE where_contition]   
[GROUP BY field1,field2,……fieldn
[WITH ROLLUP]] 
[HAVING where_contition] 

   其中：[WITH ROLLUP]]表示是否对分类聚合后的结果进行再汇总
[HAVING where_contition]表示对分类后的结果再进行条件过滤

   having 和 where 的区别在于 having 是对聚合后的结果进行条件的过滤，而 where 是在聚
合前就对记录进行过滤，如果逻辑允许，我们尽可能用 where 先过滤记录，这样因为结果
集减小，将对聚合的效率大大提高，最后再根据逻辑看是否用 having 进行再过滤。

4. 子查询与连接之间的转换：Mysql4.1以前不支持子查询，需要用表连接来实现子查询的功能；连接在很多情况下用于优化子查询

#### DCL语句
用来管理系统中的对象权限时所使用

授权：grant insert,select on db1.* to 'user1'@'localhost' identified by '123456';

收回权限：revoke insert on db1.* to 'user1'@'localhost' 

