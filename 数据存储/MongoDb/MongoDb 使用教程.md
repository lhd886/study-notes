# MongoDb 使用教程

## 一、Mongo shell 的使用

| 命令                            | 说明                             |
| ------------------------------- | -------------------------------- |
| show dbs \| show databases      | 显示数据库列表                   |
| use 数据库名                    | 切换数据库，如果不存在创建数据库 |
| db.dropDatabase()               | 删除数据库                       |
| show collections \| show tables | 显示当前数据库的集合列表         |
| db.集合名.stats()               | 查看集合详情                     |
| db.集合名.drop()                | 删除集合                         |
| show users                      | 显示当前数据库的用户列表         |
| show roles                      | 显示当前数据库的角色列表         |
| show profile                    | 显示最近发生的操作               |
| load("xxx.js")                  | 执行一个JavaScript脚本文件       |
| exit \| quit()                  | 退出当前shell                    |
| help                            | 查看mongodb支持哪些命令          |
| db.help()                       | 查询当前数据库支持的方法         |
| db.集合名.help()                | 显示集合的帮助信息               |
| db.version()                    | 查看数据库版本                   |

**数据库操作**

```shell
#查看所有库
show dbs

# 切换到指定数据库，不存在则创建
use test

# 删除当前数据库
db.dropDatabase()
```

**集合操作**

```shell
#查看集合
show collections

#创建集合  
db.createCollection("emp")

#删除集合
db.emp.drop()
```

**创建集合**

```shell

db.createCollection(name, options)

```

| 字段   | 类型  | 描述                                                         |
| ------ | ----- | ------------------------------------------------------------ |
| capped | 布 尔 | （可选）如果为true，则创建固定集合。固定集合是指有着固定大小的集合， 当达到最大值时，它会自动覆盖最早的文档。 |
| size   | 数 值 | （可选）为固定集合指定一个最大值（以字节计）。如果 capped 为 true，也 需要指定该字段。 |
| max    | 数 值 | （可选）指定固定集合中包含文档的最大数量。                   |

## 二、安全认证

### 1. 创建管理员账号

```shell
# 设置管理员用户名密码需要切换到admin库
use admin

#创建管理员 roles是权限列表
db.createUser({user:"fox",pwd:"fox",roles:["root"]})

# 查看所有用户信息
show users

#删除用户
db.dropUser("fox")
```

### 2. 常用权限

| 权限名               | 描述                                                         |
| -------------------- | ------------------------------------------------------------ |
| read                 | 允许用户读取指定数据库                                       |
| readWrite            | 允许用户读写指定数据库                                       |
| dbAdmin              | 允许用户在指定数据库中执行管理函数，如索引创建、删除，查看统 计或访问system.profile |
| dbOwner              | 允许用户在指定数据库中执行任意操作，增、删、改、查等         |
| userAdmin            | 允许用户向system.users集合写入，可以在指定数据库里创建、删 除和管理用户 |
| clusterAdmin         | 只在admin数据库中可用，赋予用户所有分片和复制集相关函数的管 理权限 |
| readAnyDatabase      | 只在admin数据库中可用，赋予用户所有数据库的读权限            |
| readWriteAnyDatabase | 只在admin数据库中可用，赋予用户所有数据库的读写权限          |
| userAdminAnyDatabase | 只在admin数据库中可用，赋予用户所有数据库的userAdmin权限     |
| dbAdminAnyDatabase   | 只在admin数据库中可用，赋予用户所有数据库的dbAdmin权限       |
| root                 | 只在admin数据库中可用。超级账号，超级权限                    |

**给数据库创建用户**

```js
use appdb
db.createUser({user:"appdb",pwd:"fox",roles:["dbOwner"]})

```

默认情况下，MongoDB不会启用鉴权，以鉴权模式启动MongoDB

```shell
mongod -f /mongodb/conf/mongo.conf --auth
```

启用鉴权之后，连接MongoDB的相关操作都需要提供身份认证。

```
mongo 192.168.65.174:27017 -u fox -p fox --authenticationDatabase=admin
```



## 三、MongoDb的文档操作

### 1. 插入文档

#### （1）插入单个文档

- **insertOne**: 	支持writeConcern

```js
db.collection.insertOne(
    <document>,
    {
    writeConcern: <document>
    }
)
```

> writeConcern 决定一个写操作落到多少个节点上才算成功。writeConcern 的取值包括：
>
> 0：发起写操作，不关心是否成功；
>
> 1~ 集群最大数据节点数：写操作需要被复制到指定节点数才算成功；
>
> majority：写操作需要被复制到大多数节点上才算成功

- **insert:** 	若插入的数据主键已经存在，则会抛 DuplicateKeyException 异常，提示主键重复，不保 存当前数据。

- **save:** 	如果 _id 主键存在则更新数据，如果不存在就插入数据。

#### （2）批量插入文档

- **insertMany:**	向指定集合中插入多条文档数据

```js
db.collection.insertMany(
	[ <document 1> , <document 2>, ... ],
    {
    	writeConcern: <document>,
    	ordered: <boolean>
    }
)

```

> **writeConcern**：写入策略，默认为 1，即要求确认写操作，0 是不要求。
>
> **ordered**：指定是否按顺序写入，默认 true，按顺序写入。

- insert和save也可以实现批量插入

#### （3）通过js加载数据

```js
var tags = ["nosql","mongodb","document","developer","popular"];
var types = ["technology","sociality","travel","novel","literature"];
var books=[];
for(var i=0;i<50;i++){
    var typeIdx = Math.floor(Math.random()*types.length);
    var tagIdx = Math.floor(Math.random()*tags.length);
    var favCount = Math.floor(Math.random()*100);
    var book = {
        title: "book-"+i,
        type: types[typeIdx],
        tag: tags[tagIdx],
        favCount: favCount,
        author: "xxx"+i
    };
    books.push(book)
}
db.books.insertMany(books);
```

进入mongo shell中执行

```shell
load("books.js")
```

### 2. 更新文档

#### （1）更新操作符

官网参考：

| 操作符    | 格式                                            | 描述                                            |
| --------- | ----------------------------------------------- | ----------------------------------------------- |
| $set      | {$set:{field:value}}                            | 指定一个键并更新值，若键不存在则创 建           |
| $unset    | {$unset : {field : 1 }}                         | 删除一个键                                      |
| $inc      | {$inc : {field : value } }                      | 对数值类型进行增减                              |
| $rename   | {$rename : {old_field_name : new_field_name } } | 修改字段名称                                    |
| $push     | { $push : {field : value } }                    | 将数值追加到数组中，若数组不存在则 会进行初始化 |
| $pushAll  | {$pushAll : {field : value_array }}             | 追加多个值到一个数组字段内                      |
| $pull     | {$pull : {field : _value } }                    | 从数组中删除指定的元素                          |
| $addToSet | {$addToSet : {field : value } }                 | 添加元素到数组中，具有排重功能                  |
| $pop      | {$pop : {field : 1 }}                           | 删除数组的第一个或最后一个元素                  |

#### （2）更新操作

- **update命令格式**

```js
db.collection.update(query,update,options)
```

> - **query**：描述更新的查询条件；
> - **update**：描述更新的动作及新的内容
> - **options**：描述更新的选项
>   - **upsert**: 可选，如果不存在update的记录，是否插入新的记录。默认false，不插入
>   - **multi**: 可选，是否按条件查询出的多条记录全部更新。 默认false,只更新找到的第一条记录
>   - **writeConcern** :可选，决定一个写操作落到多少个节点上才算成功。

> **返回结果WriteResult**
>
> ​	nMatched: 是否匹配
>
> ​	nModified：是否更新
>
> ​	nUpserted：是否插入，执行了upsert动作

示例

```js
// 更新单个文件
db.books.update({_id:ObjectId("61caa09ee0782536660494d9")},{$inc:{favCount:1}})

// 更新多个文件
db.books.update({type:"novel"},{$set:{publishedDate:new Date()}},{"multi":true})
```

> - **updateOne**：更新单个文档。
> - **updateMany**：更新多个文档。
> - **replaceOne**：替换单个文档。

- findAndModify命令：兼容了查询和修改指定文档的功能，只能更新单个文档

```js
//将某个book文档的收藏数（favCount）加1 返回更新前的数据
db.books.findAndModify({
    query:{_id:ObjectId("61caa09ee0782536660494dd")},
    update:{$inc:{favCount:1}}
})

//   指定new选项 返回更新后的数据
db.books.findAndModify({
    query:{_id:ObjectId("61caa09ee0782536660494dd")},
    update:{$inc:{favCount:1}},
    new: true
})
```

> 与findAndModify语义相近的命令如下：
>
> 	- findOneAndUpdate：更新单个文档并返回更新前（或更新后）的文档。
> 	- findOneAndReplace：替换单个文档并返回替换前（或替换后）的文档。

### 3. 删除文档

- **remove**：（已经过时，可以用）删除匹配条件的全部文档

```js
db.user.remove({age:28})// 删除age 等于28的记录
db.user.remove({age:{$lt:25}}) // 删除age 小于25的记录
db.user.remove( { } ) // 删除所有记录
db.user.remove() //报错

// db.collection.remove(query,justOne)  定只删除一个文档
db.books.remove({type:"novel"},true)
```

-  **deleteOne** 和 **deleteMany** 方法删除文档

```js
db.books.deleteMany ({}) //删除集合下全部文档
db.books.deleteMany ({ type:"novel" }) //删除 type等于 novel 的全部文档
db.books.deleteOne ({ type:"novel" }) //删除 type等于novel 的一个文档
```

- **findOneAndDelete**:	删除文档并返回被删除文档的信息

```js
db.books.findOneAndDelete({type:"novel"})
// 定义被删除的顺序
db.books.findOneAndDelete({type:"novel"},{sort:{favCount:1}})
```



### 4. 查询文档

#### （1）命令格式

```js
// 查询文档
db.collection.find(query, projection)

// 查询单个文档
db.collection.findOne(query, projection)
```

- query ：可选，使用查询操作符指定查询条件
- projection ：可选，使用投影操作符指定返回的键。查询时返回文档中所有键值， 只需省略该参 数即可（默认省略）。投影时，id为1的时候，其他字段必须是1；id是0的时候，其他字段可以是 0；如果没有_id字段约束，多个其他字段必须同为0或同为1。

