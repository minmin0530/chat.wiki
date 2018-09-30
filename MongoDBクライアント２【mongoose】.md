## mongoose
MongoDBのクライアントは有名なのが２つあって、  
mongodb と  
mongoose です。  
今回は、 mongooseクライアントの使い方を説明します。  
適当なディレクトリを作り、その中で  
`npm install mongoose` でインストールします。  
そして **index2.js** ファイルを作り、その中に  
```
const mongoose = require('mongoose');
const con = mongoose.connect('mongodb://localhost/login');
const Schema = mongoose.Schema;

const testSchema = new Schema({
    name: String,
    num: Number
});
const Test = mongoose.model('testDocument', testSchema);
const testModel = new Test();

async function saveTest() {
  testModel.name = "xyz";
  testModel.num = 789;
  await testModel.save(function(err){if(err){console.log(err); throw err;} });

  await Test.find({}, (err, docs) => {
    if (!docs) {
    console.log(err);
    } else {
      for (const doc of docs) {
        console.log(doc);
      }
    }
  });
};

saveTest();
```
このように書きます。  
別ターミナルを開いて、 `mongod` でMongoDBを走らせます。  
そして、 **index2.js** を作った方のターミナルで `node index2.js` を実行すると num: 789, name: ‘xyz’ が表示されると思います。

***

mongodbクライアントと違う点はasync awaitを使っている箇所です。  
async await を使うと処理が完全に終わるのを待ってくれます。  
mongoose の save は少し処理が終わるのが遅いので、先に find が走ってしまいます、それを防ぐためにasync awaitを使っています。  
これは非同期で保存処理をしているためで、非同期な部分を同期的に書けるようにしてくれるのがasync awaitの特徴です。