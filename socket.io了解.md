今天看nodejs，了解到了socketIO，什么是sockeIO，什么是WebSocket。
###什么是WebSocket？
websocket是一个通信协议，是一个新协议，跟HTTP协议基本没有关系，只是为了兼容现有浏览器的握手规范而已，也就是说它是HTTP协议上的一种补充

![关系图](https://pic1.zhimg.com/6651f2f811ec133b0e6d7e6d0e194b4c_b.jpg)

Websocket是一个持久化的协议，相对于HTTP这种非持久的协议来说。
###什么是socket.io
socket是nodejs的一个模块，主要用来实现websocket协议。

在express4.x中实现socket.io步骤：
```javascript
//Server端
var app = express();
//socket.IO
var server = require('http').Server(app);
var io = require('socket.io')(server);

//socket链接
io.on('connection', function( socket ){
  socket.emit('news', { hello: 'world'})
});
server.listen(3000,function(){
  console.log('listening in port 3000')
})

//Client
<script src="/socket.io/socket.io.js"></script>
<script>
  var socket = io.connect('http://localhost');
  socket.on('news', function (data) {
    console.log(data);
    socket.emit('my other event', { my: 'data' });
  });
</script>
```

就类似于上面这样咯；

socket.emit  向连接中的客户端发送消息或者数据；
客户端需要做的就是监听该数据名:
```javascript
socket.on('news', function(data){
  console.log(data);
})
```

参考资料：

http://socket.io/docs/

https://www.zhihu.com/question/20215561