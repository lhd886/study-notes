# MySQL SQL优化

## 一、插入优化

> 性能影响因素：
>
> - 主键 顺序高于乱序

### 1. 多条数据插入

```sql
# 原始数据
insert into tb_test values(1,'tom');
insert into tb_test values(2,'cat');
insert into tb_test values(3,'jerry');
.....
```

- 优化方案一：批量插入数据

```sql
# 插入数据
Insert into tb_test values(1,'Tom'),(2,'Cat'),(3,'Jerry');
```

- 优化方案二：手动控制事务

```sql
start transaction;

insert into tb_test values(1,'Tom'),(2,'Cat'),(3,'Jerry');
insert into tb_test values(4,'Tom'),(5,'Cat'),(6,'Jerry');
insert into tb_test values(7,'Tom'),(8,'Cat'),(9,'Jerry');

commit;
```





### 2. 大批量数据的插入

> 使用MySQL数据库提供的load指令进行插入,
>
> 主键顺序插入性能高于乱序插入

```sql
-- 客户端连接服务端时，加上参数 -–local-infile
mysql --local-infile -uroot -proot

--  设置全局参数local_infile为1，开启从本地加载文件导入数据的开关
set global local_infile = 1;

-- 执行load指令将准备好的数据，加载到表结构中
load data local infile '/root/sql1.log' into table tb_user fields terminated by ',' lines terminated by '\n' ;
```



## 二、主键优化

### 1. 数据组织方式

> 在InnoDB存储引擎中，表数据都是根据**主键顺序组织存放**的，这种存储方式的表称为**索引组织表**

![image-20230826134727439](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_1rx1p1.png)

> **行数据**，都是存储在聚集索引的**叶子节点**上的。而我们之前也讲解过InnoDB的逻辑结构图

![image-20230826134828377](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_q91tj1.png)

> 在InnoDB引擎中，数据行是记录在逻辑结构 page 页中的，而每一个*页的大小是固定的*，默认16K。那也就意味着， 一个页中所存储的行也是有限的，如果插入的数据行row在该页存储不小，将会存储到下一个页中，页与页之间会通过指针连接。



### 2. 页分裂

> 页可以为空，也可以填充一半，也可以填充100%。每个页包含了2-N行数据(如果一行数据过大，会行溢出)，根据主键排列



- **A. 主键顺序插入效果**

①. 从磁盘中申请页， 主键顺序插入

![image-20230826135416192](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_uxv6wp.png)

②. 第一个页没有满，继续往第一页插入

 ![img](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_r4qbld.jpg) 

③. 当第一个也写满之后，再写入第二个页，页与页之间会通过指针连接

![img](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_lij3ex.jpeg)

④. 当第二页写满了，再往第三页写入

  ![img](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_09q9av.jpg)

- **B. 主键乱序插入效果**

①. 加入1#,2#页都已经写满了，存放了如图所示的数据

![image-20230826135641133](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_tb7wk5.png)

②. 此时再插入id为50的记录，我们来看看会发生

> 什么现象会再次开启一个页，写入新的页中吗？

![image-20230826140057356](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_30r5xj.png)

> 不会。因为，索引结构的叶子节点是有顺序的。按照顺序，应该存储在47之后。

![image-20230826140124650](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_j1labi.png)

> 但是47所在的1#页，已经写满了，存储不了50对应的数据了。 那么此时会开辟一个新的页 3#。

![image-20230826140153852](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_5b6vr9.png)

> 但是并不会直接将50存入3#页，而是会将1#页后一半的数据，移动到3#页，然后在3#页，插入50。

![image-20230826140247195](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_c8emnu.png)

![image-20230826140253701](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_f7syi4.png)

> 移动数据，并插入id为50的数据之后，那么此时，这三个页之间的数据顺序是有问题的。 1#的下一个页，应该是3#， 3#的下一个页是2#。 所以，此时，需要重新设置链表指针。

![image-20230826140745957](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_0b1szd.png)

> 上述的这种现象，称之为 "页分裂"，是比较耗费性能的操作。



### 3. 页合并

> 

![image-20230826140845293](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_ao112h.png)

> 当我们对已有数据进行删除时，具体的效果如下:

> 当删除一行记录时，实际上记录并没有被物理删除，只是记录被标记（flaged）为删除并且它的空间变得允许被其他记录声明使用。

![image-20230826140917554](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_xdzf4e.png)

> 当我们继续删除2#的数据记录

![image-20230826140949325](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_i3wtlt.png)

> 当页中删除的记录达到 MERGE_THRESHOLD（默认为页的50%），InnoDB会开始寻找最靠近的页（前或后）看看是否可以将两个页合并以优化空间使用。

![image-20230826141216773](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_fuyj4q.png)

![image-20230826141226851](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_q2ep6d.png)

> 删除数据，并将页合并之后，再次插入新的数据21，则直接插入3#页

![image-20230826141246530](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_nlnzk4.png)

> 这个里面所发生的合并页的这个现象，就称之为 "**页合并**"。

```sql
知识小贴士：
MERGE_THRESHOLD：合并页的阈值，可以自己设置，在创建表或者创建索引时指定。
```



### 4. 索引设计原则

> - 满足业务需求的情况下，尽量降低主键的长度。
>
> - 插入数据时，尽量选择顺序插入，选择使用AUTO_INCREMENT自增主键。

> 尽量不要使用UUID做主键或者是其他自然主键，如身份证号。业务操作时，避免对主键的修改

![image-20230826142236545](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_ipeww7.png)





## 三、order by优化

MySQL的排序，有两种方式：

**Using filesort** : 通过表的索引或全表扫描，读取满足条件的数据行，然后在排序缓冲区sort buffer中完成排序操作，所有不是通过索引直接返回排序结果的排序都叫 FileSort 排序。

**Using index** : 通过有序索引顺序扫描直接返回有序数据，这种情况即为 using index，不需要额外排序，操作效率高。

对于以上的两种排序方式，Using index的性能高，而Using filesort的性能低，我们在优化排序操作时，尽量要优化为 Using index。



order by优化原则:

A. 根据排序字段建立合适的索引，多字段排序时，也遵循最左前缀法则。

B. 尽量使用覆盖索引。

C. 多字段排序, 一个升序一个降序，此时需要注意联合索引在创建时的规则（ASC/DESC）。

D. 如果不可避免的出现filesort，大数据量排序时，可以适当增大排序缓冲区大小

sort_buffer_size(默认256k)。





## 四、group by优化

所以，在分组操作中，我们需要通过以下两点进行优化，以提升性能：

A. 在分组操作时，可以通过索引来提高效率。

B. 分组操作时，索引的使用也是满足最左前缀法则的。





## 五、limit 优化

在数据量比较大时，如果进行limit分页查询，在查询时，越往后，分页查询效率越低。



我们一起来看看执行limit分页查询耗时对比：

![image-20230826180046552](https://minio.opentoolbox.cn/md-images/md/MySQL%20SQL%E4%BC%98%E5%8C%96/2026_05_05_5l59gr.png)

通过测试我们会看到，越往后，分页查询效率越低，这就是分页查询的问题所在。

因为，当在进行分页查询时，如果执行 limit 2000000,10 ，此时需要MySQL排序前2000010 记录，仅仅返回 2000000 - 2000010 的记录，其他记录丢弃，查询排序的代价非常大 。

**优化思路**: 一般分页查询时，通过创建 覆盖索引 能够比较好地提高性能，可以通过覆盖索引加子查询形式进行优化。

> select id from tb_sku order by id limit 2000000,10 看成一张表
>

```sql
explain	select * from tb_sku t , (select id from tb_sku order by id

limit 2000000,10) a where t.id = a.id;
```





## 六、count 优化

```sql
select count(*) from tb_user ;
```

> 测试中，我们发现，在数据量很大，在执行count操作时，是非常耗时的。

- count基本用法

> count() 是一个聚合函数，对于返回的结果集，一行行地判断，如果 count 函数的参数不是
>
> NULL，累计值就加 1，否则不加，最后返回累计值。
>
> 用法：count（*）、count（主键）、count（字段）、count（数字）

```
按照效率排序的话，count(字段) < count(主键 id) < count(1) ≈ count(*)，所以尽量使用 count(*)。
```

| **count用法** | **含义**                                                     |
| ------------- | ------------------------------------------------------------ |
| count(主键)   | InnoDB 引擎会遍历整张表，把每一行的 主键id 值都取出来，返回给服务层。服务层拿到主键后，直接按行进行累加(主键不可能为null) |
| count(字段)   | 没有not null 约束 : InnoDB 引擎会遍历整张表把每一行的字段值都取出来，返回给服务层，服务层判断是否为null，不为null，计数累加。  有not null 约束：InnoDB 引擎会遍历整张表把每一行的字段值都取出来，返回给服务层，直接按行进行累加。 |
| count(数字)   | InnoDB 引擎遍历整张表，但不取值。服务层对于返回的每一行，放一个数字“1”进去，直接按行进行累加。 |
| count(*)      | InnoDB引擎并不会把全部字段取出来，而是专门做了优化，不取值，服务层直接按行进行累加。 |



## 七、update 优化

>  我们主要需要注意一下update语句执行时的注意事项

```sql
update course set name = 'javaEE' where id = 1 ;
```

> 当我们在执行删除的SQL语句时，会锁定id为1这一行的数据，然后事务提交之后，行锁释放。

> 但是当我们在执行如下SQL时。

```sql
update course set name = 'SpringBoot' where name = 'PHP' ;
```

> 当我们开启多个事务，在执行上述的SQL时，我们发现行锁升级为了表锁。 导致该update语句的性能大大降低。
>
> InnoDB的行锁是针对索引加的锁，不是针对记录加的锁 ,并且该索引不能失效，否则会从行锁升级为表锁 。





# MySQL 优化操作

## 一、通过MySQL日志

> MySQL日志记录了数据库的运行状态和操作信息，通过分析日志可以发现性能问题和优化点。

### 1. 慢查询日志

```sql
-- 查看慢查询日志是否开启
show variables like 'slow_query_log';

-- 开启慢查询日志（临时）
set global slow_query_log = 1;

-- 查看慢查询阈值（默认10秒）
show variables like 'long_query_time';

-- 设置慢查询时间为2秒
set global long_query_time = 2;

-- 查看慢查询日志文件位置
show variables like 'slow_query_log_file';

-- 分析慢查询日志（MySQL自带）
mysqldumpslow -s t -t 10 /var/lib/mysql/slow.log
```

### 2. 二进制日志（Binlog）

```sql
-- 查看binlog是否开启
show variables like 'log_bin';

-- 查看binlog文件列表
show binary logs;

-- 查看当前binlog状态
show master status;

-- 清空所有binlog
reset master;
```

> Binlog用途：数据恢复、主从复制、数据同步



## 二、EXPLAIN 执行计划分析

> 使用 EXPLAIN 可以分析SQL语句的执行情况，找出性能瓶颈。

```sql
explain select * from tb_user where id = 1;

-- 详细输出（包含 partitions 和 filtered）
explain analyze select * from tb_user where id > 1;
```

### 关键字段说明

| 字段           | 含义                                                         |
| -------------- | ------------------------------------------------------------ |
| **type**       | 连接类型，效率从高到低：system > const > eq_ref > ref > range > index > all |
| **key**        | 实际使用的索引                                               |
| **rows**       | 预计扫描的行数，越少越好                                      |
| **Extra**      | 额外信息：Using index（覆盖索引）、Using filesort（需额外排序） |



## 三、慢查询优化步骤

1. **开启慢查询日志**，记录超时SQL
2. **使用 EXPLAIN 分析执行计划**，确认是否走了索引
3. **检查索引是否合理**，是否满足最左前缀原则
4. **优化 SQL 语句**：避免 SELECT *、减少函数使用
5. **添加合适索引**：区分度高的列优先



## 四、MySQL 配置参数优化

```ini
# my.ini 或 my.cnf 配置

[mysql]
# 最大连接数
max_connections = 200

[mysqld]
# 缓冲池大小（建议为物理内存的70%）
innodb_buffer_pool_size = 512M

# 缓冲池实例数
innodb_buffer_pool_instances = 4

# 日志文件大小
innodb_log_file_size = 256M

# 慢查询阈值（秒）
long_query_time = 2
```



## 五、索引优化建议

1. **避免全表扫描**，WHERE 字段建立索引
2. **遵循最左前缀原则**，复合索引从左到右使用
3. **区分度高的列放在索引前面**
4. **避免在索引列上使用函数或计算**
5. **覆盖索引**：SELECT 字段都在索引中，减少回表
6. **删除冗余和重复索引**

```sql
-- 查看表的索引
show index from tb_user;

-- 删除冗余索引
drop index idx_name on tb_user;
```



## 六、数据库连接优化

```sql
-- 查看当前连接数
show status like 'Threads_connected';

-- 查看最大连接数
show variables like 'max_connections';

-- 查看正在运行的线程
show processlist;

-- 优化建议
-- 1. 使用连接池复用连接
-- 2. 减少连接建立次数
-- 3. 设置合理的 wait_timeout
```

