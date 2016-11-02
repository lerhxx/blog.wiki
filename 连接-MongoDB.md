# Connect to MongoDB
# 连接 MongoDB
```
NOTE
This reference applies to 2.1.11 or higher. For 2.1.10 or earlier, refer to the legacy connection settings. 2.1.11 is backward compatible with the legacy settings as well as the simplified settings.

注意
本文参考应用 2.1.11 或者更高版本。对于 2.1.0 或更低版本的，请参考传统的连接设置。2.1.11 是向后兼容并简化设置的。
```

Use the `MongoClient.connect` method to connect to a running MongoDB deployment.

使用 `MongoClient.connect` 方法连接一个运行着的 MongoDB。

## Connect to a Single MongoDB Instance
## 连接一个 MongoDB 单例

To connect to a single MongoDB instance, specify the URI of the MongoDB instance to connect to.

连接一个 MongoDB 单利，需要指定连接的 MongoDB 实例的 URI。

In the following example, the `URI connection string` specifies connecting to a MongoDB instance that is running on `localhost` using port `27017`. The `myproject` indicates the database to use. If the database is omitted, the `MongoClient` uses the default `test` database:

下面的例子中，`URI connection string` 指定了连接的 MongoDB 实例是运行在端口号为 `27017` 的 `localhost` 中。`myproject` 为要使用的数据库。如果省略了数据库，`MongoClient` 会使用默认的 `test` 数据库。

```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:27017/myproject';

// Use connect method to connect to the server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  db.close();
});
```

For more information on the URI connection string, see [URI Connection String][1] .

关于 URI 连接字符串的更多信息，请看[URI Connection String][1]。

## Connect to a Replica Set
## 连接副本集

To connect to a [replica set][2], include a seedlist of replica set members and the name of the replica set in the [URI connection string][1].

连接[副本][2]，包括副本集成员的 seedlist 和设置在[URI Connection String][1]的副本的名称。

In the following example, the connection string specifies two of the replica set members running on `localhost:27017` and `localhost:27018`, the database to access (`myproject`), and the name of the replica set (`foo`). **When using the 2.0 driver, you must include the replica set name.**

下面的例子中，连接字符串指定了两个分别运行在 `localhost:27017` 和 `localhost:27018` 的副本集成员，访问的数据库（`myproject`），和副本集的名称（`foo`）。**使用 2.0 的驱动器，必须包含副本集名字。**

```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:27017,localhost:27018/myproject?replicaSet=foo';
// Use connect method to connect to the Server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server");

  db.close();
});
```
For more information on the URI connection string, see [URI Connection String][1] .

关于 URI Connection String 的更多信息，请看[URI Connection String][1]。

## Connect to Sharded Cluster
## 连接 Sharded Cluster

To connect to a [sharded cluster][3], specify the `mongos` instance or instances in the [URI connection string][1].

连接 [sharded cluster][3]，需要指定 `mongos` 实例或者 [URI Connection String][1]的实例。

In the following example, the connection string specifies the `mongos` instances running on `localhost:50000` and `localhost:50001` and the database to access (`myproject`).

以下例子中，连接字符串指定 `mongos` 实例运行在 `localhost:50000` 和 `localhost:50001`中，并访问数据库（`myproject`）。
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:50000,localhost:50001/myproject';
// Use connect method to connect to the Server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  db.close();
});
```
For more information on the URI connection string, see [URI Connection String][1].

关于 URI Connection String 的更多信息，请看 [URI Connection String][1]。

## Connection Options
## 连接参数

You can specify various connection settings in the [URI Connection String][1] .

你可以为 [URI Connection String][1] 指定各种连接设置。

For example, you can specify TLS/SSL and authentication setting.

例如，你可以指定 TLS/SSL 和 验证设置。

```
var MongoClient = require('mongodb').MongoClient,
  f = require('util').format,
  assert = require('assert'),
  fs = require('fs');

  // Read the certificate authority
  // 读取授权认证
  var ca = [fs.readFileSync(__dirname + "/ssl/ca.pem")];
  var cert = fs.readFileSync(__dirname + "/ssl/client.pem");

// Connection URL
// 连接 URI
var url = 'mongodb://dave:password@localhost:27017?authMechanism=DEFAULT&authSource=db&ssl=true"';

// Use connect method to connect to the Server passing in
// additional options
// 使用 connect 方法通过附加选项连接服务器
MongoClient.connect(url,  {
  server: {
      sslValidate:true
    , sslCA:ca
    , sslCert:cert
  }
}, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server");

  db.close();
});
```
For more information on connecting with authentication and TSL/SSL, see:
* [Authentication][4]: detailed documentation of the various ways to specify authentication credentials
* [TLS/SSL][5]: Detailed documentation of the various ways to specify the properties of an TLS/SSL connection

关于连接认证和 TSL/SSL 的更多信息，请看：
* [Authentication][4]: 指定身份验证的各种方法的详细的文档
* [TLS/SSL][5]: 指定 TLS/SSL 连接属性的各种方法的详细文档

For more information on the connection options:
* [URI Connection String][1]: MongoDB connection string URI.
* [Connection Settings][6]: Reference on the driver-specific connection settings.

关于连接认证和 TSL/SSL 的更多信息，请看：
* [URI Connection String][1]: MongDB 连接字符串 URI
* [Connection Settings][6]: 关于指定驱动程序连接设置的参考

[1]: https://docs.mongodb.com/manual/reference/connection-string/
[2]: https://docs.mongodb.com/manual/replication/
[3]: https://docs.mongodb.com/manual/core/sharded-cluster-components/
[4]: http://mongodb.github.io/node-mongodb-native/2.2/tutorials/connect/authenticating/
[5]: http://mongodb.github.io/node-mongodb-native/2.2/tutorials/connect/ssl/
[6]: http://mongodb.github.io/node-mongodb-native/2.2/reference/connecting/connection-settings/