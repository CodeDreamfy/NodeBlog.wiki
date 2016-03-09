**启动**
```shell
   mongod --dbpath 指定目录
```
**使用命令行查询数据**
```shell
   mongo 
```
**使用命令行查询数据**
```shell
   mongo 
```
在使用node的时候有时候有文件的变化页面不能及时更新，必须重启*node：npm start*后才能显示出文件变化，现在推荐两个npm插件都不错：

*  supervisor 每当我们保存修改的文件时，supervisor 都会自动帮我们重启应用
```shell
   supervisor app.js 
```
* nodemon 
```shell
   nodemon app.js 
```

生成出来的app.js里面没有监听事件，需要手动加上：
```javascript
app.listen(3000,function(){
  console.log('listening in port 3000')
})
```
mongoose只需要在app.js连接一次就好：
```javascript
var mongoose = require('mongoose');
mongoose.connect(config.mongodb);
var db = mongoose.connection;
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', function() {
  console.log('db open success');
});
```
中间mongoose.connection是为了绑定事件，连接数据库只需要第一步就好了connect。

Schema生成Model，Model创造Entity，Model和Entity都可对数据库操作造成影响，但Model比Entity更具操作性。
关系: Schema->Model->Entity

数据库地址一般是：mongodb://localhost:27017/数据库名称
创建数据的方式一般是：
```javascript
//相当于创建了一个表，定义了一个骨架，这里省略了一部，直接将Schema生成出来放入model
var user = mongoose.model('User', mongoose.Schema({
  username: String,
  password: String,
  email: String,
  date: Date
}));
//将创建的实体可以保存好数据，然后使用save方法存进去数据库
var users = new User({
    username: obj.name,
    password: obj.password,
    email: obj.email,
    data: new Date()
  })
  users.save(function(e,r){
   if(r) console.log('success for reg');
})
//查询的时候使用model去查询
user.find(function(err,user){})
user.findOne(function(err,user){})
```
一点一点学习，争取早日弄懂nodejs