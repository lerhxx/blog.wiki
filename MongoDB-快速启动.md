# Quick Start
# 快速启动
This guide will show you how to set up a simple application using Node.js and MongoDB. Its scope is only how to set up the driver and perform the simple CRUD operations. For more in-depth coverage, see the tutorials.

本指南将教你如何使用 Node.js 和 MongoDB 建立一个简单的应用程序。仅涉及如何设置驱动程序和 CRUD 操作。对于更深入的，[请看教程][1]。

Create the package.json file
First, create a directory where your application will live.

首先在你的应用所在文件夹中创建 package,json 文件。
```
mkdir myproject
cd myproject
```
Enter the following command and answer the questions to create the initial structure for your new project:

输入以下命令并回答问题，为你的新项目创建初始的结构：
```
npm init
```
Next, install the driver dependency.

下一步，安装驱动程序依赖。
```
npm install mongodb --save
```
You should see NPM download a lot of files. Once it’s done you’ll find all the downloaded packages under the node_modules directory.

你应该会看到 NPM 下载了许多文件。一旦它们下载完成，你可以在 node_modules 目录下找到这些软件包。

## Start a MongoDB Server
## 启动一个 MongoDB Server

For complete MongoDB installation instructions, see the manual.
1. Download the right MongoDB version from [MongoDB][3]
2. Create a database directory (in this case under **/data**).
3. Install and start a mongod process.

完整的MongoDB安装说明，请[参阅手册][2]
1. 从 [MongoDB][3] 下载正确的版本
2. 创建一个数据库目录（本实例创建在 **/data** 下）
3. 安装并启动 mongod 进程
```
mongod --dbpath=/data
```
You should see the mongod process start up and print some status information.

你会看到　mongod　进程启动并输出一些状态信息。

## Connect to MongoDB
## 连接到 MongoDB
Create a new app.js file and add the following code to try out some basic CRUD operations using the MongoDB driver.

创建一个新的 app.js 文件，以下代码是使用 MongoDB 的一些基本操作。

Add code to connect to the server and the database myproject:

添加连接服务器和 myproject 数据库的代码：
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
// 需要连接的 URL
var url = 'mongodb://localhost:27017/myproject';

// Use connect method to connect to the server
// 使用 connect 方法连接到服务器
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  db.close();
});
```
Run your app from the command line with:

在命令行中运行你的应用程序：
```
node app.js
```
The application should print **Connected successfully to server** to the console.

应用程序会在命令行中输出 **Connected successfully to server** 。

## Insert a Document
## 插入一个 Document

Add to **app.js** the following function which uses the **insertMany** method to add three documents to the **documents** collection.

在 **app.js** 中添加以下方法，使用 **insertMany*** 方法将 3 个**文档** 添加到**文档**集合 中。
```
var insertDocuments = function(db, callback) {
  // Get the documents collection
  // 获取 documents 集合
  var collection = db.collection('documents');
  // Insert some documents
  // 插入文档
  collection.insertMany([
    {a : 1}, {a : 2}, {a : 3}
  ], function(err, result) {
    assert.equal(err, null);
    assert.equal(3, result.result.n);
    assert.equal(3, result.ops.length);
    console.log("Inserted 3 documents into the collection");
    callback(result);
  });
}
```
The insert command returns an object with the following fields:
* **result** Contains the result document from MongoDB
* **ops** Contains the documents inserted with added **_id** fields
* **connection** Contains the connection used to perform the insert

插入命令返回一个带有以下字段的对象
* **result** 包含 MongoDB 中的结果文档
* **ops** 包含带有 **_id** 字段的插入文档
* **connection** 包含用于执行插入的连接

Add the following code to call the insertDocuments function:

添加以下调用 insertDocuments 方法的代码：
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
// 需要连接的 URL
var url = 'mongodb://localhost:27017/myproject';
// Use connect method to connect to the server
// 执行连接服务器的方法
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  insertDocuments(db, function() {
    db.close();
  });
});
```
Run the updated app.js file:

运行更新后的 **app.js** 文件：
```
node app.js
```
The operation returns the following output:

该操作返回以下输出：
```
Connected successfully to server
Inserted 3 documents into the collection
```

## Find All Documents
## 查询所有的文档

Add a query that returns all the documents.

添加返回所有文档的查询。
```
var findDocuments = function(db, callback) {
  // Get the documents collection
  // 获取 documents 集合
  var collection = db.collection('documents');
  // Find some documents
  // 查询文档
  collection.find({}).toArray(function(err, docs) {
    assert.equal(err, null);
    console.log("Found the following records");
    console.log(docs)
    callback(docs);
  });
}
```
This query returns all the documents in the **documents** collection. Add the **findDocument** method to the **MongoClient.connect** callback:

此查询将返回 documents 集合中的所有文档。添加 findDocument 方法到 MongoClient.connect 的回调函数中：
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:27017/myproject';
// Use connect method to connect to the server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server");

  insertDocuments(db, function() {
    findDocuments(db, function() {
      db.close();
    });
  });
});
```

## Find Documents with a Query Filter
## 使用查询过滤器查找文档

Add a query filter to find only documents which meet the query criteria.

添加查询筛选器，以查找符合查询条件的文档。
```
var findDocuments = function(db, callback) {
  // Get the documents collection
  var collection = db.collection('documents');
  // Find some documents
  collection.find({'a': 3}).toArray(function(err, docs) {
    assert.equal(err, null);
    console.log("Found the following records");
    console.log(docs);
    callback(docs);
  });      
}
```
Only the documents which match 'a' : 3 should be returned.

只有匹配 “a”：3 的文档被返回。

## Update a document
## 更新文档

The following operation updates a document in the **documents** collection.

以下操作是更新 **documents** 集合中的一个文档。
```
var updateDocument = function(db, callback) {
  // Get the documents collection
  // 获取 documents 文档
  var collection = db.collection('documents');
  // Update document where a is 2, set b equal to 1
  // 将 a 为 2 的文档更新为 1
  collection.updateOne({ a : 2 }
    , { $set: { b : 1 } }, function(err, result) {
    assert.equal(err, null);
    assert.equal(1, result.result.n);
    console.log("Updated the document with the field a equal to 2");
    callback(result);
  });  
}
```
The method updates the first document where the field **a** is equal to **2** by adding a new field **b** to the document set to **1**. Next, update the callback function from **MongoClient.connect** to include the update method.

这个方法将 **a** 为 **2** 的字段通过添加新字段 **b** 到文档中， 将值设置为 **1** 更新字段，接着，将 update 方法添加到 **MongoClient.connect** 的回调函数中。
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
// 需要连接的 URL
var url = 'mongodb://localhost:27017/myproject';
// Use connect method to connect to the server
// 执行连接服务器的方法
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  insertDocuments(db, function() {
    updateDocument(db, function() {
      db.close();
    });
  });
});
```

## Remove a document
## 删除文档那个

Remove the document where the field **a** is equal to **3**.

删除字段 **a** 为 **3** 的文档。
```
var removeDocument = function(db, callback) {
  // Get the documents collection
  var collection = db.collection('documents');
  // Insert some documents
  collection.deleteOne({ a : 3 }, function(err, result) {
    assert.equal(err, null);
    assert.equal(1, result.result.n);
    console.log("Removed the document with the field a equal to 3");
    callback(result);
  });    
}
```
Add the new method to the **MongoClient.connect** callback function.

将新方法添加到 **MongoClient.connect** 的回调函数中。
```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:27017/myproject';
// Use connect method to connect to the server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  insertDocuments(db, function() {
    updateDocument(db, function() {
      removeDocument(db, function() {
        db.close();
      });
    });
  });
});
```
## Index a Collection
## 索引文档

**Indexes** can improve your application’s performance. The following function creates an index on the **a** field in the **documents** collection.

索引能够提高你应用程序的性能。以下函数在 documents 集合中为 **a** 字段创建一个索引

```
var indexCollection = function(db, callback) {
  db.collection('documents').createIndex(
    { "a": 1 },
      null,
      function(err, results) {
        console.log(results);
        callback();
    }
  );
};
```
Add the `indexCollection` method to your app:

添加 `indexCollection` 方法到应用程序中：

```
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL
var url = 'mongodb://localhost:27017/myproject';
// Use connect method to connect to the server
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected successfully to server");

  insertDocuments(db, function() {
    indexCollection(db, function() {
      db.close();
    });
  });
});
```
For more detailed information, see the tutorials.

更多的细节请看[教程][1]

[1]: http://mongodb.github.io/node-mongodb-native/2.2/reference/
[2]: https://docs.mongodb.com/manual/installation/
[3]: https://www.mongodb.com/download-center