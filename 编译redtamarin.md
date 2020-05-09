svn https://github.com/Corsaair/redtamarin/trunk

修改 common.properties 配置 修改flexsdk路径

根目录执行ant

第一个坑

```bat
F:\proj\redtamarin\build.xml:208: Execute failed: java.io.IOException: Cannot run program "which" (in directory "F:\proj\redtamarin"): CreateProcess error=2, 系统找不到指定的文件。
```

发现报错原因是根本不存在which程序，所以把报错的build.xml对应的行数改成

```xml
<!-- special case for Windows, 'python' will not work under Cygwin,
                 we need the real exe eg. 'python2.7.exe' -->

            <!-- <exec executable="which" outputProperty="winpython_path" failonerror="false">
                <arg line="python" />
            </exec>
            <exec executable="realpath" outputProperty="winpython_realpath" failonerror="false">
                <arg line="${winpython_path}" />
            </exec>
            <exec executable="basename" outputProperty="winpython_base" failonerror="false">
                <arg line="${winpython_realpath}" />
            </exec>

            <property name="PYTHON_EXE" value="${winpython_base}"/> -->
			<property name="PYTHON_EXE" value="D:/Python33/python.exe"/>
```