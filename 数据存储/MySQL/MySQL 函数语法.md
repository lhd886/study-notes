# MySQL 函数语法

## 数据库内置函数

### 一. 数字函数

```sql
1 abs(x); 取x的绝对值
2 round(x,n)：将x四舍五入到n位
3 sqrt(x)：对x进行开平方
4 mod(m,n)：返回m除以n的余数
5 ceiling(X)：返回不小于X的最小整数值
```

### 二.字符串函数

```sql
1 lower/upper(x)
-- 转小/大写

2 initcap(x)
-- 将每个单词的首字母大写

3 CONCAT(str1,str2,…)
-- 返回来自于参数连结的字符串
-- 如果任何参数是NULL，返回NULL。可以有超过2个的参数。一个数字参数被变换为等价的字符串形式。

4 substr(x,m,n);
-- 从m位置对x字符串进行n个长度的截取

5 REPLACE(x,c1,c2);
-- 将x字符串中的c1字符串换成c2字符串

6 LTRIM(str)/RTRIM(str)
-- 去掉字符串str左或右侧的空格

7 REVERSE(str)
-- 返回颠倒字符顺序的字符串str

8 len(str)
-- 获取字符串str长度

9 find_in_set(x,list)
-- 返回x在list中的位置

10 ASCII(str)
-- 返回字符串str的最左面字符的ASCII代码值
-- 如果str是空字符串，返回0
-- 如果str是NULL，返回NULL

11 LENGTH(str) 
-- 返回字符串str的长度

12 LOCATE(substr,str)
-- 返回子串substr在字符串str第一个出现的位置，如果substr不是在str里面，返回0

13 INSTR(str,substr)
-- 返回子串substr在字符串str中的第一个出现的位置。
-- eg: select INSTR(‘foobarbar’, ‘bar’);

14 LEFT(str,len)
-- 返回字符串str的最左面len个字符

15 RIGHT(str,len)
-- 返回字符串str的最右面len个字符

16 SUBSTRING(str,pos)
-- 从字符串str的起始位置pos返回一个子串
-- eg: select SUBSTRING(‘Quadratically’,5);

17 TRIM(str)
-- 返回字符串str，所有左右空格被删除了

18 REPEAT(str,count)
-- 返回由重复countTimes次的字符串str组成的一个字符串
-- 如果count <= 0，返回一个空字符串
-- 如果str或count是NULL，返回NULL。

19 INSERT(str,pos,len,newstr)
-- 返回字符串str，在位置pos起始的子串且len个字符长的子串由字符串newstr代替
-- eg: select INSERT(‘whatareyou’, 5, 3, ‘is’);
```

### 三. 日期函数

```sql
1 DAYOFWEEK(date)
-- 返回日期date的星期索引(1=星期天，2=星期一, …7=星期六)
-- eg: select DAYOFWEEK(‘1998-02-03’)

2 WEEKDAY(date)
-- 返回date的星期索引(0=星期一，1=星期二, ……6= 星期天)

3 DAYOFMONTH(date)
-- 返回date的月份中的日期，在1到31范围内

4 DAYOFYEAR(date)
-- 返回date在一年中的日数, 在1到366范围内

5 MONTH(date)
-- 返回date的月份，范围1到12

6 DAYNAME(date)
-- 返回date的星期名字

7 MONTHNAME(date) 
-- 返回date的月份名字

8 QUARTER(date)
-- 返回date一年中的季度，范围1到4

9 WEEK(date,first)
-- 对于星期天是一周的第一天的地方，有一个单个参数，返回date的周数，范围在0到52。
-- 2个参数形式WEEK()允许你指定星期是否开始于星期天或星期一
-- first=0，星期从星期天开始，first=1，从星期一开始
-- eg : WEEK(‘2009-02-20’,0) WEEK(‘2009-02-20’,1)

10 YEAR(date)
-- 返回date的年份，范围在1000到9999

11 HOUR(time)
-- 返回time的小时，范围是0到23

12 MINUTE(time)
-- 返回time的分钟，范围是0到59

13 SECOND(time)
-- 回来time的秒数，范围是0到59

14 DATE_ADD(date,INTERVAL expr type)
-- 进行日期增加的操作，可以精确到秒

15 DATE_SUB(date,INTERVAL expr type)
-- 进行日期减少的操作，可以精确到秒

16 CURDATE()
-- 以‘YYYY-MM-DD’或YYYYMMDD格式返回今天日期值，取决于函数在一个字符串还是数字上下文被使用

17 CURTIME()
-- 以‘HH:MM:SS’或HHMMSS格式返回当前时间值

18 NOW()
-- 以‘YYYY-MM-DD HH:MM:SS’或YYYYMMDDHHMMSS格式返回当前的日期和时间运用
```

### 四. 系统信息函数

```sql
1 VERSION()
-- 函数返回数据库的版本号

2 CONNECTION_ID()
-- 函数返回服务器的连接数，也就是到现在为止MySQL服务的连接次数

3 DATABASE() SCHEMA()
-- 返回当前数据库名

4 USER() SYSTEM_USER() SESSION_USER() CURRENT_USER() CURRENT_USER
-- 可以返回当前用户的名称

5 CHARSET(str)
-- 返回字符串str的字符集，一般情况这个字符集就是系统的默认字符集
-- 获取字符串的字符集的函数

6 COLLATION(str)
-- 返回字符串str的字符排列方式
-- 获取字符串的排序方式的函数

7 LAST_INSERT_ID()
-- 返回最后生成的AUTO_INCREMENT值
-- 获取最后一个自动生成的ID值的函数
```

### 五. 加密函数

```sql
1 PASSWORD(str)
-- PASSWORD(str)函数可以对字符串str进行加密。一般情况下，PASSWORD(str)函数主要是用来给用户的密码加密的。下面使用PASSWORD(str)函数为字符串“abcd”加密

2 MD5(str)
-- MD5(str)函数可以对字符串str进行加密。MD5(str)函数主要对普通的数据进行加密。下面使用MD5(str)函数为字符串“abcd”加密。

3 ENCODE(str,pswd_str)
-- ENCODE(str,pswd_str)函数可以使用字符串pswd_str来加密字符串str。加密的结果是一个二进制数，必须使用BLOB类型的字段来保存它

4 DECODE(crypt_str,pswd_str)
-- DECODE(crypt_str,pswd_str)函数可以使用字符串pswd_str来为crypt_str解密。crypt_str是通过ENCODE(str,pswd_str)加密后的二进制数据。字符串pswd_str应该与加密时的字符串pswd_str是相同的。下面使用DECODE(crypt_str,pswd_str)为ENCODE(str,pswd_str)加密的数据解密
```

### 六. 其他函数

```sql
1 格式化函数FORMAT(x,n)
-- FORMAT(x,n)函数可以将数字x进行格式化，将x保留到小数点后n位。这个过程需要进行四舍五入。例如FORMAT(2.356,2)返回的结果将会是2.36；FORMAT(2.353,2)返回的结果将会是2.35。下面使用FORMAT(x,n)函数来讲235.3456和235.3454进行格式化，都保留到小数点后3位。

2 不同进制的数字进行转换的函数
-- ASCII(s)返回字符串s的第一个字符的ASCII码；BIN(x)返回x的二进制编码；HEX(x)返回x的十六进制编码；OCT(x)返回x的八进制编码；CONV(x,f1,f2)将x从f1进制数变成f2进制数。

3 IP地址与数字相互转换的函数
-- INET_ATON(IP)函数可以将IP地址转换为数字表示；INET_NTOA(n)函数可以将数字n转换成IP的形式。其中，INET_ATON(IP)函数中IP值需要加上引号。这两个函数互为反函数。

4 加锁函数和解锁函数
-- GET_LOCT(name,time)函数定义一个名称为nam、持续时间长度为time秒的锁。如果锁定成功，返回1；如果尝试超时，返回0；如果遇到错误，返回NULL。RELEASE_LOCK(name)函数解除名称为name的锁。如果解锁成功，返回1；如果尝试超时，返回0；如果解锁失败，返回NULL；IS_FREE_LOCK(name)函数判断是否使用名为name的锁。如果使用，返回0；否则，返回1。

5 重复执行指定操作的函数
-- BENCHMARK(count,expr)函数将表达式expr重复执行count次，然后返回执行时间。该函数可以用来判断MySQL处理表达式的速度。

6 改变字符集的函数
-- CONVERT(s USING cs)函数将字符串s的字符集变成cs
-- CAST(x AS type)和CONVERT(x,type)这两个函数将x变成type类型。这两个函数只对BINARY、CHAR、DATE、DATETIME、TIME、SIGNED INTEGER、UNSIGNED INTEGER这些类型起作用。但两种方法只是改变了输出值的数据类型，并没有改变表中字段的类型。
```

### 七. 类型转换

```sql
1 cast(value as type);
2 convert(value,type); 

# 可以转换的type
BINARY[(N)] ：二进制字符串，转换后长度小于N个字节（ 不足长度N则尾部补上0x00 ）
CHAR[(N)] ：字符串，转换后长度小于N个字符
DATE ：日期
DATETIME ：日期时间
DECIMAL[(M[,N])] ：浮点数，M为数字总位数(包括整数部分和小数部分)，N为小数点后的位数
SIGNED [INTEGER] ：有符号整数
TIME ：时间
UNSIGNED [INTEGER] ：无符号整数
```



## 自定义函数

### 一.基本语法

#### 1. 创建自定义函数

```sql
 CREATE  FUNCTION  函数名（
    变量名称 类型，
    变量名称 类型
 ）
 RETURNS 类型
 BEGIN 
 
 	-- 声明语句（要完成的功能逻辑）
 RETURN 变量
 END;
-- 作用如下
-- 提高SQL语句的重用性，共享性和可移植性；
-- 减少重复代码的编写，提高程序的可读性；
-- 能够实现较快的执行速度，减少网络流量，提高程序编译和运行效率。

```

#### 2. 删除自定义函数

```sql
DROP FUNCTION [ IF EXISTS ] <自定义函数名>

-- <自定义函数名>：指定要删除的自定义函数的名称。
-- IF EXISTS：指定关键字，用于防止因误删除不存在的自定义函数而引发错误。
```

#### 3. 修改默认的结束符

```sql
DELIMITER // 
-- 意思是修改默认的结束符";"为"//",以后的SQL语句都要以"//"作为结尾
```

#### 4. 局部变量

```sql
# 定义局部变量
DECLARE var_name[,varname]...date_type [DEFAULT VALUE];
DECLARE 变量1[,变量2,... ]变量类型 [DEFAULT 默认值]

-- DECLARE 变量名 变量类型 [默认值];
```

```sql
# 局部变量赋值
SET parameter_name = value[,parameter_name = value...]

SELECT INTO parameter_name
-- eg： SELECT COUNT(id) FROM tdb_name INTO x;

```

#### 5. 用户变量

```sql
# 定义用户变量（自定义变量）

SET @param_name = value
-- eg：SET @allParam = 100;

SELECT @sum:=(a + b) as sum, @dif:=(a - b) as dif;
-- 当使用select语句对用户变量进行赋值时，只能使用”:=”方式，因为在select语句中，”=”号被看作是比较操作符。

-- 注意：用户变量可以作用于当前整个连接，但是当当前连接断开后，其所定义的用户变量都会消失
```

#### 6. 系统全局变量

```sql
# 定义会话变量
set session var_name = value;
set @@session.var_name = value;
set var_name = value;

# 查看会话变量
select @@var_name;
select @@session.var_name;
show session variables like “%var%”;

-- 注意： 会话变量的作用域与用户变量一样，仅限于当前连接。当当前连接断开后，其设置的所有会话变量均失效。


# 定义全局变量
set global var_name = value; 
set @@global.var_name = value; 
-- 注意：此处的global不能省略。根据手册，set命令设置变量时若不指定GLOBAL、SESSION或者LOCAL，默认使用SESSION

# 查看全局变量
select @@global.var_name;
show global variables like “%var%”;
```



#### 7. 调用函数

```sql
SELECT 函数名(参数)
```



### 二.函数简单实例

#### 1. 不带参函数

```sql
	-- 如果存在删除该函数
	DROP FUNCTION IF EXISTS getCount; 
	-- 定义函数
	CREATE  FUNCTION getCount()
	RETURNS INT -- 返回值类型
	BEGIN
		RETURN (SELECT COUNT(*) FROM 表名);
	END;


```

#### 2. 带参函数

```sql
	DROP FUNCTION IF EXIST getAge; -- 删除同名表，并重写
	CREATE FUNCTION getAge()  -- 建表
	RETURNS INT  --返回值
	BEGIN 
		DECLARE age INT --定义变量
		SET age = (SELECT age from person where person.id=id)
		IF(ISNULL(age)) THEN -- 查询结果不存在
			RETURN 0;
		ELSE
			RETURN age;
		END IF
	END; 	

```

### 三. 流程控制语句语法

#### 1. IF语句

```sql
## IF语句用来进行条件判断。根据是否满足条件，将执行不同的语句。

-- 语法如下
IF search_condition THEN statement_list 
[ELSEIF search_condition THEN statement_list] ... 
[ELSE statement_list] 
END IF 

-- search_condition 参数表示条件判断语句
-- statement_list 参数表示不同条件的执行语句
-- 注意：MYSQL还有一个IF()函数，他不同于这里描述的IF语句
```

```sql
# IF语句示例
IF age>20 THEN SET @count1=@count1+1;  
ELSEIF age=20 THEN SET @count2=@count2+1;  
ELSE SET @count3=@count3+1;  
END IF; 

-- IF语句都需要使用END IF来结束
```

#### 2. CASE语句

```sql
## CASE语句用来进行比IF语句更复杂的条件判断

# CASE 第一种形式
CASE case_value 
WHEN when_value THEN statement_list 
[WHEN when_value THEN statement_list] ... 
[ELSE statement_list] 
END CASE 

-- case_value参数表示条件判断的变量
-- when_value参数表示变量的取值
-- statement_list参数表示不同when_value值的执行语句

# CASE 第二种形式
CASE 
WHEN search_condition THEN statement_list 
[WHEN search_condition THEN statement_list] ... 
[ELSE statement_list] 
END CASE 

-- search_condition参数表示条件判断语句
-- statement_list参数表示不同条件的执行语句
```

```sql
# CASE 示例

-- 第一种
CASE age 
WHEN 20 THEN SET @count1=@count1+1; 
ELSE SET @count2=@count2+1; 
END CASE ; 

-- 第二种
CASE 
WHEN age=20 THEN SET @count1=@count1+1; 
ELSE SET @count2=@count2+1; 
END CASE ; 

-- 注意：这里的CASE语句和“控制流程函数”里描述的SQL CASE表达式的CASE语句有轻微不同。这里的CASE语句不能有ELSE NULL子句
-- 并且用END CASE替代END来终止！！
```

#### 3. LOOP语句

```sql
## LOOP语句可以使某些特定的语句重复执行，实现一个简单的循环
## 但是LOOP语句本身没有停止循环的语句，必须是遇到LEAVE语句等才能停止循环

-- 语法如下
[begin_label:] LOOP 
statement_list 
END LOOP [end_label] 

-- begin_label参数和end_label参数分别表示循环开始和结束的标志，这两个标志必须相同，而且都可以省略
-- statement_list参数表示需要循环执行的语句

```

```sql
# LOOP 示例
add_num: LOOP  
SET @count=@count+1;  
END LOOP add_num ; 

-- 没有跳出循环的语句，这个循环成了一个死循环
-- LOOP循环都以END LOOP结束
```

#### 4. LEAVE语句

```sql
## LEAVE语句主要用于跳出循环控制（和C++中break类似）

-- 语法如下
LEAVE label 
-- label参数表示循环的标志

# 示例
add_num: LOOP 
SET @count=@count+1; 
IF @count=100 THEN 
LEAVE add_num ; 
END LOOP add_num ; 

-- 该示例循环执行count加1的操作。当count的值等于100时，则LEAVE语句跳出循环
```

#### 5. ITERATE语句

```sql
## ITERATE语句也是用来跳出循环的语句。但是，ITERATE语句是跳出本次循环，然后直接进入下一次循环(和C++中continue类似)
## ITERATE语句只可以出现在LOOP、REPEAT、WHILE语句内

-- 语法如下
ITERATE label
-- label参数表示循环的标志

# 示例
add_num: LOOP 
SET @count=@count+1; 
IF @count=100 THEN 
LEAVE add_num ; 
ELSE IF MOD(@count,3)=0 THEN 
ITERATE add_num; 
SELECT * FROM employee ; 
END LOOP add_num ; 

-- 该示例循环执行count加1的操作，count值为100时结束循环。如果count的值能够整除3，则跳出本次循环，不再执行下面的SELECT语句
-- 说明：LEAVE语句和ITERATE语句都用来跳出循环语句，但两者的功能是不一样的。
-- LEAVE语句是跳出整个循环，然后执行循环后面的程序。而ITERATE语句是跳出本次循环，然后进入下一次循环。使用这两个语句时一定要区分清楚
```

#### 6. REPEAT语句

```sql
## REPEAT语句是有条件控制的循环语句。当满足特定条件时，就会跳出循环语句(do while)

-- 语法如下
[begin_label:] REPEAT 
statement_list 
UNTIL search_condition 
END REPEAT [end_label] 

-- statement_list参数表示循环的执行语句
-- search_condition参数表示结束循环的条件，满足该条件时循环结束

# 示例
REPEAT 
SET @count=@count+1; 
UNTIL @count=100 
END REPEAT ; 

-- 该示例循环执行count加1的操作，count值为100时结束循环，该示例循环执行count加1的操作，count值为100时结束循环
```

#### 7. WHILE语句

```sql
## WHILE语句也是有条件控制的循环语句,WHILE语句是当满足条件时，执行循环内的语句

-- 语法如下
[begin_label:] WHILE search_condition DO 
statement_list 
END WHILE [end_label] 

-- search_condition参数表示循环执行的条件，满足该条件时循环执行
-- statement_list参数表示循环的执行语句

# 示例
WHILE @count<100 DO 
SET @count=@count+1; 
END WHILE ; 

```

