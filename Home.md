## MongoDBクライアント
MongoDBのクライアントは有名なのが２つあって、  
**mongodb** と  
**mongoose** です。  
まず、 mongodbクライアントから使い方を説明します。  
適当なディレクトリを作り、その中で  
`npm install mongodb` でインストールします。  
そして **index.js** ファイルを作り、その中に  
```
const MongoClient = require('mongodb').MongoClient;

const url = 'mongodb://localhost:27017';
const dbName = 'myproject';

const data = {num: 123, name: 'abc'};

MongoClient.connect(url, (err, client) => {
  const db = client.db(dbName);
  const collection = db.collection('testDocument');
  collection.insert(data, (err, result) => {
    if (err) {
      console.log(err);
    }
  });
});

MongoClient.connect(url, (err, client) => {
  const db = client.db(dbName);
  const collection = db.collection('testDocument');
  collection.find({}).toArray( (err, docs) => {
    for (const doc of docs) {
      console.log(doc);
    }
  });
});
```
このように書きます。  
別ターミナルを開いて、 `mongod` でMongoDBを走らせます。  
そして、 `index.js` を作った方のターミナルで `node index.js` を実行すると num: 123, name: ‘abc’ が表示されると思います。