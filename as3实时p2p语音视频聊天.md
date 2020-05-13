rtmp 基于tcp

rtmfp 基于udp，防火墙限制可回退tcp

服务器 http://www.monaserver.ovh/

官方提供的下载地址失效，可以下载这个https://sourceforge.net/projects/monaserver/postdownload

启动服务器 根据常见问题 http://www.monaserver.ovh/faq.html 设置ini脚本，添加main.lua,启动服务器

简单照着 MonaVideo 例子做了下，可以完美运行，但是这个例子只支持2个人通话

这个文章很好
https://www.adobe.com/devnet/adobe-media-server/articles/real-time-collaboration.html

把meeting源代码 删删减减终于可以正常运行了。发现主要代码就是有个timer，如果长时间连接不上，就回退rtmp协议。

下一步可以测试编译linux和luajit

聊天转文字，监控？

html flash互通聊天