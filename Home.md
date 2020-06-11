Welcome to the XHR wiki!

# ASI基本使用
- 学习res对象当中的内容与方法

```js
var fs = require('fs');
var server = http.createServer(function (req, res) {
    if(req.url !== '/favicon.ico'){
        var out = fs.createWriteStream('./request.log');
        out.write('客户端请求所用的方法为：'+req.method+'\r\n');
        out.write('客户端请求所用的url字符串为：'+req.url+'\r\n');
        out.write('客户端请求头对象为：'+JSON.stringify(req.headers)+'\r\n');
        out.end('客户端请求所用的HTTP版本为：'+req.httpVersion);
    }
    res.end();
```