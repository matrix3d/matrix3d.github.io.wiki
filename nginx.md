* 虚拟目录

更改nginx.conf
```js
location /wx {
    alias D:/proj/wwwproj/weixingame/test6/bin/h5;
}
```
* 目录浏览
```js
nginx.conf   #编辑配置文件，在http {下面添加以下内容：

autoindex on;   #开启nginx目录浏览功能

autoindex_exact_size off;   #文件大小从KB开始显示

autoindex_localtime on;   #显示文件修改时间为服务器本地时间
```

* 系统托盘

https://github.com/nginxtray/nginxtray/releases

* 汉字

需要在这个链接替换文件

https://xilixili.net/2020/01/02/win32-nginx-autoindex-support-chinese/
