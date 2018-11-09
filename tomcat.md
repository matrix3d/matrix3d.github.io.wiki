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
        <!-- SingleSignOn valve, share authentication between web applications
             Documentation at: /docs/config/valve.html -->
        <!--
        <Valve className="org.apache.catalina.authenticator.SingleSignOn" />
        -->

        <!-- Access log processes all example.
             Documentation at: /docs/config/valve.html
             Note: The pattern used is equivalent to using pattern="common" -->
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />

      </Host>
```

目录浏览

web.xml

listings改成true

