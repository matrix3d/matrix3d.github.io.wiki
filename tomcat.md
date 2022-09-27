防火墙

http://www.hangge.com/blog/cache/detail_994.html

虚拟目录

server.xml host 

```
<Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
			<Context path="test" docBase="D:\Program Files (x86)\nginx-1.15.5\html"></Context>
			<Context path="apk" docBase="E:\proj\packet2\测试"></Context>
			<Context path="u3d" docBase="F:\New Unity Project (2)\Assets\AssetBundles"></Context>
      </Host>
```
以上方法10版本已经不推荐
用一下新方法
https://blog.csdn.net/ITBigGod/article/details/83750825

目录浏览

web.xml

listings改成true

