## mongoose
MongoDBのクライアントは有名なのが２つあって、  
mongodb と  
mongoose です。  
まず、 mongooseクライアントから使い方を説明します。  
適当なディレクトリを作り、その中で  
npm install mongoose でインストールします。  
そして index2.js ファイルを作り、その中に  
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