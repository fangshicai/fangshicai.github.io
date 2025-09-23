# ubuntu安装mongoDB



## 1. 确保权限

/var/lib/mongodb

```shell
sudo mkdir -p /var/lib/mongodb
sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chmod 700 /var/lib/mongodb
sudo mkdir -p /var/log/mongodb
sudo chown -R mongodb:mongodb /var/log/mongodb
sudo chmod 755 /var/log/mongodb

```



## 2. 官网按照

按照官方网站，社区版MongoDB安装

https://www.mongodb.com/zh-cn/docs/manual/tutorial/install-mongodb-on-ubuntu/

默认端口：27017 



启动

```shell
sudo mongod --config /etc/mongod.conf
```



查看状态

```shell
sudo systemctl status mongod
```



停止

```shell
sudo systemctl stop mongod
```



## 3. 连接工具

mongosh 连接工具安装

https://www.mongodb.com/zh-cn/docs/mongodb-shell/install/



mongosh使用

https://www.mongodb.com/zh-cn/docs/mongodb-shell/connect/#std-label-mdb-shell-connect



MongoDB for VS Code 使用

1. 安装VS Code

2. VS Code安装插件以及使用

3. 输入用户名和密码

   ![image-20250815110021885](images/Snipaste_2025-08-15_11-04-19.png)



# 连接

## 1.允许远程访问

**默认只能本机使用**

```shell
vim /etc/mongod.conf
```

修改为

```shell
net:
  port: 27017
  bindIp: 0.0.0.0
```

重启

```shell
sudo mongod --config /etc/mongod.conf
```



开放阿里云安全组，开放服务器防火墙。

连接命令，可以用`mongosh、MongoDB Compass Download (GUI)、vsCode（插件MongoDB for VS Code）`工具进行连接

```shell
mongosh.exe mongodb:ip:27017
```

**修改配置文件后，其他主机都可以访问mangoDB数据库，且不需要认证（不安全），有风险。**

修改后的配置文件

```shell
# mongod.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
#  engine:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0


# how the process runs
processManagement:
  timeZoneInfo: /usr/share/zoneinfo

security:
  authorization: enabled


#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

```







## 2.用户名密码访问

见安全性网站：https://www.mongodb.com/zh-cn/docs/manual/security/

> Salted 质询响应身份验证机制 (SCRAM) 是 MongoDB 的默认身份验证机制。
>
> 当用户对自己[进行身份验证](https://www.mongodb.com/zh-cn/docs/manual/tutorial/authenticate-a-user/#std-label-authentication-auth-as-user)时，MongoDB 会使用 SCRAM 针对用户的 [`name`](https://www.mongodb.com/zh-cn/docs/manual/reference/system-users-collection/#mongodb-data-admin.system.users.user)、[`password`](https://www.mongodb.com/zh-cn/docs/manual/reference/system-users-collection/#mongodb-data-admin.system.users.credentials) 和 [`authentication database`](https://www.mongodb.com/zh-cn/docs/manual/reference/system-users-collection/#mongodb-data-admin.system.users.db) 来验证所提供的用户凭证。



### 数据库被攻击

所有数据库莫名其妙没了，查看日志：

```shell
tail -n 50 /var/log/mongodb/mongod.log
```

输出

```shell
{"t":{"$date":"2025-08-27T11:30:34.351+08:00"},"s":"I",  "c":"COMMAND",  "id":20337,   "ctx":"conn258","msg":"dropDatabase - starting","attr":{"db":"READ__ME_TO_RECOVER_YOUR_DATA"}}
{"t":{"$date":"2025-08-27T11:30:34.351+08:00"},"s":"I",  "c":"COMMAND",  "id":20338,   "ctx":"conn258","msg":"dropDatabase - dropping collection","attr":{"db":"READ__ME_TO_RECOVER_YOUR_DATA","namespace":"READ__ME_TO_RECOVER_YOUR_DATA.README"}}
```

**因为不用账号和密码就可以连接，被攻击了....**



**READ__ME_TO_RECOVER_YOUR_DATA**

- 这是典型的 MongoDB 勒索病毒/挖矿木马攻击。常见行为：
  攻击者扫描公网暴露的 MongoDB（未开启认证、未做防火墙限制）。
- 删除原有数据库（这里 syd 也被 drop 了）。
- 新建一个 READ__ME_TO_RECOVER_YOUR_DATA 数据库/集合，提示你要“联系恢复数据”。
- 有时还会顺便删掉 local 数据库里的日志，降低你恢复的机会。



### 认证登录（SCRAM 官方默认）

[使用 SCRAM 对自管理部署上的客户端进行身份验证 - 数据库手册 - MongoDB Docs](https://www.mongodb.com/zh-cn/docs/manual/tutorial/configure-scram-client-authentication/#std-label-scram-client-authentication)



1.   创建用户admin

   在服务器上使用`mongosh`登录，默认是不需要密码的。
   
   ```shell
   mongosh
   ```
   
   使用admin数据库，作为认证用的库
   
   ```shell
   use admin
   ```
   
   创建admin用户，**root为最高权限（权限很大）**
   
   ```shell
   db.createUser(
     {
       user: "admin",
       pwd: "syd123456", // or cleartext password
       roles: [
         { role: "root", db: "admin" }
       ]
     }
   )
   ```
   
   

2.   修改配置文件

```shell
vim /etc/mongod.conf

security:
  authorization: enabled
```

重启 MongoDB

```shell
sudo mongod --config /etc/mongod.conf
```

**注意：重启后只能用账号名密码访问，不然即使登录进去了也操作不了**



3. 只创建指定数据库权限的用户syd

使用admin登录

```shell
mongosh -u admin -p --authenticationDatabase admin
```

创建syd用户

```shell

use admin

db.createUser({
  user: "syd",
  pwd: "syd123456",
  roles: [ { role: "readWrite", db: "syd_app" } ]
})
```

退出后执行

```
sudo mongod --config /etc/mongod.conf
```

或者重启

```
systemctl restart mongod.service
```



4. 连接

```shell
mongosh -u admin -p --authenticationDatabase admin
# 查看所有用户
use admin
db.getUsers()
```



5.创建用户js总脚本 initUser.js

```javascript
db = db.getSiblingDB("admin");

if (!db.getUser("admin")) {
  db.createUser({
    user: "admin",
    pwd: "syd123456",
    roles: [{ role: "root", db: "admin" }]
  });
}

if (!db.getUser("syd")) {
  db.createUser({
    user: "syd",
    pwd: "syd123456",
    roles: [{ role: "readWrite", db: "syd_app" }]
  });
}

print("✅ 用户 admin 和 syd 已存在或已创建完成");

```

执行

```
mongosh initUsers.js
```



## 3.生产环境

建议把`/etc/mongod.conf`修改为只允许本机连接，`security`注释掉。

```
# 只允许本机连接
net:
  port: 27017
  bindIp: 127.0.0.1
#security:
#  authorization: enabled  # 启用认证

```



# MongoDB for VS Code操作

**密码需要手动输入**

这里使用**vsCode（插件MongoDB for VS Code）**进行操作

**注意**：使用`mongosh `工具进行操作时，`use("syd_app")`需要修改为`syd_app`，具体看官方数据库手册文档吧。



概念

- 数据库：如果数据库不存在，MongoDB 会在您首次向该数据库存储数据时创建该数据库。因此，可以切换到一个不存在的数据库。

- 集合：MongoDB 将文档存储在集合中。集合类似于关系数据库中的表。如果集合不存在，MongoDB 会在您首次存储该集合的数据时创建该集合。

- 文档：MongoDB 中的记录是一个文档，它是由字段和值对组成的数据结构。MongoDB 文档类似于 JSON 对象。字段值可以包含其他文档、数组和文档数组。




创建集合

> 需求：50 万台设备，1 天新增 1.44 亿数据，必须对表建立索引, 对 device_id 和create_timestamp 建立索引，提高查询性能.

- 需要创建索引，目前创建复合索引。

```java
// MongoDB Playground
// Use Ctrl+Space inside a snippet or a string literal to trigger completions.

// The current database to use.
use("syd_app");
db.dropDatabase();
const database = "syd_app";
//  Create a new database.
use(database);

// 创建集合（表），并插入一条数据，
// 如果文档未指定 _id 字段，MongoDB 会将具有 ObjectId 值的 _id 字段添加到新文档中。
db.device_data.insertOne({
  device_id: '34CDB06B20DE',
  payload:'1204000000640000000500000000000000000000000000000000000001F400000000000000000000000000000000000000000000000000000000000000000000000000002F800000000000000000040331A200000000000000000000000000000000000300000000000000000000000000000000000000000000000000000467000000FFFFFF00000000051C00000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000000000000000000000000019080C0F2C2C0E6A',
  create_timestamp: Long(1) //使用Long() 构造函数可用于显式指定 64 位整数。
});

// 创建复合索引 
// 根据前缀索引规则 
// 支持 device_id 单独查询
// 支持 device_id + create_timestamp 联合查询
// 不支持 只用 create_timestamp 查询（会退化成全表扫描），若有高频的全局时间范围查询（如不指定 device_id 查全表数据），此时需额外创建
db.device_data.createIndex({ 
  device_id: 1,          // 升序（等值查询字段放前面）
  create_timestamp: -1   // 降序（时间范围+倒序排序）
})

// 全局清理历史数据
// 由于删除大量的04数据，峰值最多每小时600万，根据时间删除，所以创建时间索引
db.device_data.createIndex({ 
  create_timestamp: -1   // 降序（时间范围+倒序排序）
})

// 删除所有文档
db.device_data.deleteMany({})
```



删除索引其他方案：TTL删除

```javascript
// TTL索引需要单独创建
db.device_data.createIndex(
  { "create_timestamp": 1 }, 
  { expireAfterSeconds: 86400 }  // 24小时后自动删除
)
```



删除集合

```shell
use("syd_app");
db.dropDatabase();
```



插入一条文档

```javascript
// 创建集合（表），并插入一条数据，
// 如果文档未指定 _id 字段，MongoDB 会将具有 ObjectId 值的 _id 字段添加到新文档中。
db.device_data.insertOne({
  device_id: '34CDB06B20DE',
  payload:'1204000000640000000500000000000000000000000000000000000001F400000000000000000000000000000000000000000000000000000000000000000000000000002F800000000000000000040331A200000000000000000000000000000000000300000000000000000000000000000000000000000000000000000467000000FFFFFF00000000051C00000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000000000000000000000000000019080C0F2C2C0E6A',
  create_timestamp: Long(1) //使用Long() 构造函数可用于显式指定 64 位整数。
});
```



删除所有文档

```javascript
// 删除所有文档
db.device_data.deleteMany({})
```



统计个数

```
db.device_data.distinct("device_id").length
```



查看mongoDB状态

```javascript
use("syd_app");

db.device_data.stats()
```



重复查询

```javascript
use("syd_app");
db.dropDatabase();
const database = "syd_app";
use(database);

db.device_data.aggregate([
  {
    $group: {
      _id: { device_id: "$device_id", create_timestamp: "$create_timestamp" },
      count: { $sum: 1 },
      docs: { $push: "$_id" }  // 把所有重复文档的 _id 收集起来
    }
  },
  {
    $match: {
      count: { $gt: 1 } // 只要出现超过 1 次的
    }
  }
])

```



去重查询

```javascript
use("syd_app");
db.device_data.aggregate([
  { $group: { _id: "$device_id" } },
  { $count: "uniqueDeviceCount" }
])
```



# java使用连接mongoDB

```yaml
spring:
  data:
    mongodb:
#      uri: mongodb://admin:syd123456@ip:27017/syd_app?authSource=admin
      host: ip
      database: syd_app
      authentication-database: admin
      username: syd
      password: syd123456
```



# mongosh+bash初始化脚本（*）

## 1. 初始化数据库

initMongoDB.js

写入以下内容

```javascript
// 切换到 syd_app 数据库
db = db.getSiblingDB("syd_app");
const num =2000;
const TABLE_PREFIX = "device_data";
// ----------------------------
// 1. 创建 2000 张集合 device_data1 ~ device_data2000
// ----------------------------
for (let i = 1; i <= num; i++) {
  const tableName = TABLE_PREFIX + i;

  // 如果集合不存在才创建
  let exists = db.getCollectionInfos({ name: tableName }).length > 0;
  if (!exists) {
    db.createCollection(tableName);
  }

  // 添加复合索引: device_id ASC + create_timestamp DESC
  db[tableName].createIndex(
    { device_id: 1, create_timestamp: -1 },
    { name: "device_id_1_create_timestamp_-1" }
  );

  // 添加 create_timestamp 单列索引
  db[tableName].createIndex(
    { create_timestamp: -1 },
    { name: "create_timestamp_-1" }
  );
}

// ----------------------------
// 2. 初始化 device_num_per_table 集合
// ----------------------------
const deviceNumPerTable = "device_num_per_table";

// 如果集合不存在则创建
let exists = db.getCollectionInfos({ name: deviceNumPerTable }).length > 0;
if (!exists) {
  db.createCollection(deviceNumPerTable);
}

// 删除旧索引（避免冲突）
db[deviceNumPerTable].dropIndexes();

// 添加唯一索引：table_name
db[deviceNumPerTable].createIndex(
  { table_name: 1 },
  { unique: true, name: "table_name_unique" }
);

// 插入 1000 条初始化数据 { table_name: "tableX", num: 0 }
let bulkOps = [];
for (let i = 1; i <= num; i++) {
  bulkOps.push({
    insertOne: {
      document: { table_name: TABLE_PREFIX + i, num: 0 }
    }
  });
}

// 批量插入，避免一条条慢
if (bulkOps.length > 0) {
  db[deviceNumPerTable].bulkWrite(bulkOps);
}

// ----------------------------
// 3. 初始化 device_table_map 集合
// ----------------------------
// 集合名
const collectionName = "device_table_map";

// 如果集合不存在则创建
let existsMap = db.getCollectionInfos({ name: collectionName }).length > 0;
if (!existsMap) {
  db.createCollection(collectionName);
}

// 在 device_id 上创建唯一索引
db[collectionName].createIndex(
  { device_id: 1 },
    
    
  { unique: true, name: "device_id_unique" }
);

// ----------------------------
// 4. 初始化 device_table_map 集合
// ----------------------------
// 集合名
const deviceOldestDataTimeName = "device_oldest_data_time";

// 如果集合不存在则创建
let existsMapOldest = db.getCollectionInfos({ name:  deviceOldestDataTimeName}).length > 0;
if (!existsMapOldest) {
  db.createCollection(deviceOldestDataTimeName);
}

// 在 device_id 上创建唯一索引
db[deviceOldestDataTimeName].createIndex(
  { table_name: 1 },
  { unique: true, name: "table_name_unique" }
);

print("✅ 初始化完成：创建 " + num + "  张表。创建device_table_map。初始化 device_num_per_table。创建device_oldest_data_time。");

```

执行

```
mongosh "mongodb://syd:syd123456@localhost:27017/syd_app?authSource=admin" initMongoDB.js
```

## 2. 删除数据库

删除脚本：deleteMongoDB.js

```javascript
// 切换到 syd_app 数据库
db = db.getSiblingDB("syd_app");
const num = 2000; // 这里要和初始化脚本的数量保持一致
const TABLE_PREFIX = "device_data";
// ----------------------------
// 1. 删除 table0 ~ tableN
// ----------------------------
for (let i = 1; i <= num; i++) {
  const tableName = TABLE_PREFIX + i;
  if (db.getCollectionInfos({ name: tableName }).length > 0) {
    db[tableName].drop();
    print("❌ 已删除集合: " + tableName);
  }
}

// ----------------------------
// 2. 删除 device_num_per_table
// ----------------------------
const deviceNumPerTable = "device_num_per_table";
if (db.getCollectionInfos({ name: deviceNumPerTable }).length > 0) {
  db[deviceNumPerTable].drop();
  print("❌ 已删除集合: " + deviceNumPerTable);
}

// ----------------------------
// 3. 删除 device_table_map
// ----------------------------
const collectionName = "device_table_map";
if (db.getCollectionInfos({ name: collectionName }).length > 0) {
  db[collectionName].drop();
  print("❌ 已删除集合: " + collectionName);
}

// ----------------------------
// 4. 删除 device_oldest_data_time
// ----------------------------
const deviceOldestDataTimeName = "device_oldest_data_time";
if (db.getCollectionInfos({ name: deviceOldestDataTimeName }).length > 0) {
  db[deviceOldestDataTimeName].drop();
  print("❌ 已删除集合: " + deviceOldestDataTimeName);
}

print("✅ 删除完成：清理 " + num + " 张表、device_num_per_table 、 device_table_map和device_oldest_data_time。");
```

执行

```
mongosh "mongodb://syd:syd123456@localhost:27017/syd_app?authSource=admin" deleteMongoDB.js
```

## 3.bash脚本 

start.sh

```bash

#!/bin/bash

# 数据库连接信息
MONGO_URI="mongodb://syd:syd123456@localhost:27017/syd_app?authSource=admin"

# 脚本路径（和当前 bash 脚本同目录的话可以直接写相对路径）
DELETE_SCRIPT="deleteMongoDB.js"
INIT_SCRIPT="initMongoDB.js"

# 1. 删除集合
echo "🚮 开始执行删除脚本: $DELETE_SCRIPT"
mongosh "$MONGO_URI" "$DELETE_SCRIPT"
if [ $? -ne 0 ]; then
  echo "❌ 删除脚本执行失败，退出。"
  exit 1
fi

# 2. 初始化集合
echo "⚙️  开始执行初始化脚本: $INIT_SCRIPT"
mongosh "$MONGO_URI" "$INIT_SCRIPT"
if [ $? -ne 0 ]; then
  echo "❌ 初始化脚本执行失败，退出。"
  exit 1
fi

echo "✅ MongoDB 删除 + 初始化完成！"
```

## 4. 初始化登录用户

```shell
db = db.getSiblingDB("admin");

if (!db.getUser("admin")) {
  db.createUser({
    user: "admin",
    pwd: "syd123456",
    roles: [{ role: "root", db: "admin" }]
  });
}

if (!db.getUser("syd")) {
  db.createUser({
    user: "syd",
    pwd: "syd123456",
    roles: [{ role: "readWrite", db: "syd_app" }]
  });
}

print("✅ 用户 admin 和 syd 已存在或已创建完成");


```



```
use admin
db.createUser({
  user: "syd_app_user",
  pwd: "syd123456",
  roles: [{role: "readWrite", db: "syd_app"}]
})
```





# 磁盘空间以及内存

**统计磁盘空间**

详细解释见以下链接

https://www.mongodb.com/zh-cn/docs/manual/reference/method/db.collection.stats/

```
db.device_data.stats()
```

查询出的一部分结果如下所示

```shell
  "sharded": false,
  "size": 27673988000,// 逻辑数据大小  25.8 GB
  "count": 49684000,
  "numOrphanDocs": 0,
  "storageSize": 2825949184, // 数据存储空间 2.63 GB
  "totalIndexSize": 2641104896, // 索引存储空间 2.46 GB
  "totalSize": 5467054080, // 总磁盘空间占用 5.09 GB
  "indexSizes": {
    "_id_": 769077248,
    "device_id_1_create_timestamp_-1": 2934345728 
  },
```

由此可见即使有了压缩，也要考虑**数据和索引**所占用的存储空间。



**压缩**

存储文档时存储引擎（WiredTiger）会默认启用压缩

> 利用 WiredTiger，MongoDB 能够支持对所有集合和索引进行压缩。压缩能够最大限度减少存储使用量，但会消耗额外的 CPU 资源。

- 默认情况下，WiredTiger 对所有集合使用 **Snappy 区块压缩**
- 对所有索引使用**前缀压缩**
- WiredTiger **不会主动把已经分配的空间还给操作系统**。
  - 删除数据后，只是把这部分空间标记为 **可复用**。
  - 新写入的数据会复用这部分“空洞”，所以从 MongoDB 内部角度看，空间是被回收的。



**内存使用**

借助 WiredTiger，MongoDB 可同时利用 WiredTiger 内部缓存和文件系统缓存。

默认 WiredTiger 内部缓存大小为以下两者中的较大者：

- （RAM 大小 - 1 GB）的 50%，或
- 256 MB.

例如，在总 RAM 为 4GB 的系统上，WiredTiger 缓存使用 1.5GB RAM (`0.5 * (4 GB - 1 GB) = 1.5 GB`)。相反，在总 RAM 为 1.25GB 的系统上，WiredTiger 为 WiredTiger 缓存分配了 256 MB，因为这大于总 RAM 的一半减去 1 GB (`0.5 * (1.25 GB - 1 GB) = 128 MB < 256 MB`)。



# 问题排查

## 重启失败排除

启动失败

```shell
root@iZwz9fh86qytc9uotx7wucZ:/tmp# sudo systemctl status mongod
● mongod.service - MongoDB Database Server
     Loaded: loaded (/lib/systemd/system/mongod.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Thu 2025-08-28 17:23:24 CST; 3s ago
       Docs: https://docs.mongodb.org/manual
    Process: 825347 ExecStart=/usr/bin/mongod --config /etc/mongod.conf (code=exited, status=14)
   Main PID: 825347 (code=exited, status=14)
```

查看日志，报错为没有`mongodb-27017.sock`这个的权限

```shell
sudo tail -n 50 /var/log/mongodb/mongod.log

{"t":{"$date":"2025-08-28T17:22:04.557+08:00"},"s":"E",  "c":"NETWORK",  "id":23024,   "ctx":"initandlisten","msg":"Failed to unlink socket file","attr":{"path":"/tmp/mongodb-27017.sock","error":"Operation not permitted"}}
{"t":{"$date":"2025-08-28T17:22:04.557+08:00"},"s":"F",  "c":"ASSERT",   "id":23091,   "ctx":"initandlisten","msg":"Fatal assertion","attr":{"msgid":40486,"file":"src/mongo/transport/asio/asio_transport_layer.cpp","line":1050}}
{"t":{"$date":"2025-08-28T17:22:04.557+08:00"},"s":"F",  "c":"ASSERT",   "id":23092,   "ctx":"initandlisten","msg":"\n\n***aborting after fassert() failure\n\n"}
```

修改权限

```shelll
ps -ef | grep mongod
#确认没有僵尸进程占用 27017
sudo kill -9 <PID>

sudo chmod 1777 /tmp/mongodb-27017.sock
```

修改后还是启动失败

最后，删掉`mongodb-27017.sock`才启动成功。



## 无法启动排除

权限问题

```
sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chown -R mongodb:mongodb /var/log/mongodb
sudo systemctl start mongod
```



数据文件损坏，**注意：这将清空所有剩余数据！**

```
sudo systemctl stop mongod
sudo rm -rf /var/lib/mongodb/*
sudo systemctl start mongod
```



# mongodb存储磁盘满

## 1. 清理日志

```shell
cd /var/log/mongodb
ls -lh
> mongod.log   # 清空日志文件
```



## 2. 删除临时大文件

WiredTiger 会写很多数据文件（.wt），不能随便删，但 journal 可以先移走：

```shell
cd /var/lib/mongodb
rm -f journal/*
```



## 3. 使用logrotate管理日志文件

logrotate是一个linux系统日志的管理工具。可以对单个日志文件或者某个目录下的文件按时间/大小进行切割，压缩操作；指定日志保存数量；还可以在切割之后运行自定义命令。



### 1. 配置定期日志滚动（优先）

修改配置文件

```shell
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true   # 启用追加模式
  logRotate: rename # 或 reopen（与 logAppend=true 配合使用）:cite[4]
  verbosity: 0   # 只记录错误和警告
```

logAppend:当为 true 时，mongos 或 mongod 会在 mongos 或 mongod 实例重新启动时将新条目附加到现有日志文件的末尾。 

logRotate:日志回转，防止一个日志文件特别大。默认值rename，重命名日志文件。可选值reopen，使用Linux日志rotate特性，关闭并重新打开次日志文件，可以避免日志丢失，但是logAppend必须为true。

```shell
/var/log/mongodb/mongod.log {
    daily        # 每天轮转一次
    rotate 7     # 保留最近7个归档日志
    compress     # 压缩归档的日志以节省空间
    delaycompress # 延迟压缩，下次轮转时再压缩上一次的归档
    missingok    # 如果日志文件不存在，不报错
    notifempty   # 如果日志文件为空，则不进行轮转
    create 0640 mongodb mongodb # 轮转后创建新日志文件并设置权限
    sharedscripts
    postrotate
        # 发送信号通知 MongoDB 重新打开日志文件
        /bin/kill -SIGUSR1 $(cat /var/run/mongodb/mongod.pid 2>/dev/null) 2>/dev/null || true
    endscript
}
```



慢查询日志记录方法（可选），日志记录可能不全

- 配置文件添加，永久生效。

```shell
operationProfiling:
  mode: slowOp  # 启用慢查询分析，可选值 off/slowOp/all
  slowOpThresholdMs: 1000  # 将慢查询阈值设置为 1000 毫秒
  slowOpSampleRate: 1.0    # 采样率，1.0 表示记录所有慢查询，可设置为 0.5 等
```

重启

```shell
sudo systemctl restart mongod
```



- 临时添加



### 2. mongosh触发滚动日志

```javascript
# mongosh 未认证版
mongosh -u admin -p --authenticationDatabase admin
use admin
db.runCommand({ logRotate: 1 })
```

如图所示

![image-20250815110021885](images/Snipaste_2025-09-16_09-18-06.png)

### 3. Linux 信号触发日志滚动

```shell
ps -ef | grep mongod
kill -SIGUSR1 <mongod_process_id>
```



# 连接池配置

官方网站信息

https://www.mongodb.com/zh-cn/docs/manual/administration/connection-pool-overview/

调整连接池配置

https://www.mongodb.com/zh-cn/docs/manual/tutorial/connection-pool-performance-tuning/
