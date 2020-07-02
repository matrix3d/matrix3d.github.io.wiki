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

第二个坑！

```cmd
compile-binaries-task:

before:
    [mkdir] Created dir: F:\proj\redtamarin\bin-debug-32\release
     [echo] release32 flags:
     [echo] --target=i386-windows
     [exec] Traceback (most recent call last):
     [exec]   File "../../src/configure.py", line 131, in <module>
     [exec]     sourcefile = 'core/avmplus.h')
     [exec]   File "F:\proj\redtamarin\src\build\configuration.py", line 90, in __init__
     [exec]     self._host = _configGuess(options)
     [exec]   File "F:\proj\redtamarin\src\build\configuration.py", line 36, in _configGuess
     [exec]     cputest = build.process.run_for_output(['uname', '-m'])
     [exec]   File "F:\proj\redtamarin\src\build\process.py", line 17, in run_for_output
     [exec]     raise Exception("Command failed: '" + cmd + "'")
     [exec] Exception: Command failed: 'uname -m'
```

研究了半边无解。因为执行 uname -r .是linux命令。win没这个命令。编译个c++程序tmd咋就这么苦呢。能不能搞的稳定点！

又研究了下，需要直接把cpu设置成x86 64即可 def _configGuess(options):

```py
configuration.py    

ostest = sys.platform
    cputest = "x86_64"#build.process.run_for_output(['uname', '-m'])
    return _configSub(ostest, cputest, options)
```

安装win gun make解决。但是又出现新的错误

```cmd
before:
   [delete] Deleting directory F:\proj\redtamarin\bin-debug-32\release
    [mkdir] Created dir: F:\proj\redtamarin\bin-debug-32\release
     [echo] release32 flags:
     [echo] --target=i386-windows
     [exec] AVMPLUS_DESC is not supported on windows via cygwin make.  Ignoring description.
     [exec] Generating F:\proj\redtamarin\bin-debug-32\release/Makefile...
```

看来直接用win编译不了，重新还原刚才改过的东西用linux编译，还是报错！

```
compile:
     [exec] Building shell.thing.pp
     [exec] Building avmplus.thing.pp
     [exec] Building MMgc.thing.pp
     [exec] ../../src/build/rules.mk:30: zlib.thing.pp: No such file or directory
     [exec] ../../src/build/rules.mk:30: lzma.thing.pp: No such file or directory
     [exec] ../../src/build/rules.mk:30: vmbase.thing.pp: No such file or directory
     [exec] ../../src/build/rules.mk:30: MMgc.thing.pp: No such file or directory
     [exec] ../../src/build/rules.mk:30: avmplus.thing.pp: No such file or directory
     [exec] ../../src/build/rules.mk:30: shell.thing.pp: No such file or directory
     [exec] Writing shell.thing.pp: doesn't exist
     [exec] Writing avmplus.thing.pp: doesn't exist
     [exec] Writing MMgc.thing.pp: doesn't exist
     [exec] Building vmbase.thing.pp
     [exec] Building lzma.thing.pp
     [exec] Building zlib.thing.pp
     [exec] Writing vmbase.thing.pp: doesn't exist
     [exec] Writing lzma.thing.pp: doesn't exist
     [exec] Writing zlib.thing.pp: doesn't exist
```

然后换成cygwin编译，代码又诡异的跑到了xcode判断里报错
```
before:
   [delete] Deleting directory F:\proj\redtamarin\bin-debug-32\debugger
    [mkdir] Created dir: F:\proj\redtamarin\bin-debug-32\debugger
     [echo] debugger32 flags:
     [echo] --target=i386-windows
     [echo] --enable-debug
     [echo] --enable-debugger
     [exec]   File "../../src/configure.py", line 89
     [exec]     print'Unknown SDK version -> %s. Expected values are 104u, 105,
106, 107, 108, 109, 1010 or 1011.' % sdk_version
     [exec]
                                 ^
     [exec] SyntaxError: invalid syntax

```

这个bug是因为用了py3，需要改成py2，执行以下命令

```export PATH="/cygdrive/C/python27-x64/":$PATH```

然后又重复了这个问题
```
before:
   [delete] Deleting directory F:\proj\redtamarin\bin-debug-32\debugger
    [mkdir] Created dir: F:\proj\redtamarin\bin-debug-32\debugger
     [echo] debugger32 flags:
     [echo] --target=i386-windows
     [echo] --enable-debug
     [echo] --enable-debugger
     [exec] AVMPLUS_DESC is not supported on windows via cygwin make.  Ignoring description.
     [exec] Generating F:\proj\redtamarin\bin-debug-32\debugger/Makefile...

compile:

BUILD FAILED
F:\proj\redtamarin\build.xml:495: The following error occurred while executing this line:
F:\proj\redtamarin\build.xml:693: The following error occurred while executing this line:
F:\proj\redtamarin\build\targets\debugger32.xml:95: exec returned: -1073741515

```

看来cygwin用的make也是win系统我装的那个，需要想办法用cygwin内部的make

安装好后，还是报错，这回和linux的错误差不多.感觉要放弃了

```
compile-binaries-task:

before:
   [delete] Deleting directory F:\proj\redtamarin\bin-debug-32\debugger
    [mkdir] Created dir: F:\proj\redtamarin\bin-debug-32\debugger
     [echo] debugger32 flags:
     [echo] --target=i386-windows
     [echo] --enable-debug
     [echo] --enable-debugger
     [exec] AVMPLUS_DESC is not supported on windows via cygwin make.  Ignoring
description.
     [exec] Generating F:\proj\redtamarin\bin-debug-32\debugger/Makefile...

compile:
     [exec] Makefile:52: /F/proj/redtamarin/src/build/rules.mk: No such file or
directory
     [exec] make: *** 娌℃湁瑙勫垯鍙埗浣滅洰鏍団??/F/proj/redtamarin/src/build/r
ules.mk鈥濄?? 鍋滄銆?

BUILD FAILED
F:\proj\redtamarin\build.xml:495: The following error occurred while executing t
his line:
F:\proj\redtamarin\build.xml:693: The following error occurred while executing t
his line:
F:\proj\redtamarin\build\targets\debugger32.xml:95: exec returned: 2

Total time: 0 seconds

```

再次尝试，把java ant make py等的全部通过cygdrive安装

错误依旧！

```
     [exec] Building shell.thing.pp
     [exec] Building MMgc.thing.pp
     [exec] Building avmplus.thing.pp
     [exec] Writing shell.thing.pp: doesn't exist
     [exec] Writing MMgc.thing.pp: doesn't exist
     [exec] Writing avmplus.thing.pp: doesn't exist
     [exec] Building vmbase.thing.pp
     [exec] Writing vmbase.thing.pp: doesn't exist
     [exec] Writing lzma.thing.pp: doesn't exist
     [exec] Writing zlib.thing.pp: doesn't exist
     [exec] Building lzma.thing.pp
     [exec] Building zlib.thing.pp
     [exec] true "Preprocessing other-licenses/zlib/adler32"
     [exec] true "Preprocessing other-licenses/zlib/crc32"
     [exec] true "Preprocessing other-licenses/zlib/compress"
     [exec] /cygdrive/f/proj/redtamarin/src/build/cygwin-wrapper.sh: 绗? 78 琛?:
exec: cl.exe: 鏈壘鍒?
     [exec] make: *** [/cygdrive/f/proj/redtamarin/src/build/rules.mk:32锛歰ther
-licenses/zlib/adler32.i] 閿欒 127
     [exec] make: *** 姝ｅ湪鍒犻櫎鏂囦欢鈥渙ther-licenses/zlib/adler32.i鈥?
     [exec] make: *** 姝ｅ湪绛夊緟鏈畬鎴愮殑浠诲姟....
     [exec] /cygdrive/f/proj/redtamarin/src/build/cygwin-wrapper.sh: 绗? 78 琛?:
exec: cl.exe: 鏈壘鍒?
     [exec] make: *** [/cygdrive/f/proj/redtamarin/src/build/rules.mk:32锛歰ther
-licenses/zlib/crc32.i] 閿欒 127
     [exec] make: *** 姝ｅ湪鍒犻櫎鏂囦欢鈥渙ther-licenses/zlib/crc32.i鈥?
     [exec] /cygdrive/f/proj/redtamarin/src/build/cygwin-wrapper.sh: 绗? 78 琛?:
exec: cl.exe: 鏈壘鍒?
     [exec] make: *** [/cygdrive/f/proj/redtamarin/src/build/rules.mk:32锛歰ther
-licenses/zlib/compress.i] 閿欒 127
     [exec] make: *** 姝ｅ湪鍒犻櫎鏂囦欢鈥渙ther-licenses/zlib/compress.i鈥?

BUILD FAILED
F:\proj\redtamarin\build.xml:495: The following error occurred while executing t
his line:
F:\proj\redtamarin\build.xml:693: The following error occurred while executing t
his line:
F:\proj\redtamarin\build\targets\debugger32.xml:95: exec returned: 2

Total time: 1 second

```

好吧，官方说window要用这个教程

https://github.com/Corsaair/redtamarin/wiki/WindowsSetup

再试试。

他提供了一个安装cygwin的脚本，我运行了下，报错。所以手动把脚本提供的几个包安装一下

安装玩cygwin需要安装apt-cyg报错

```
$ bash.exe -c 'wget -P /bin https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg'
--2020-05-11 10:55:28--  https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg
正在解析主机 raw.githubusercontent.com (raw.githubusercontent.com)... 151.101.0.133, 151.101.64.133, 151.101.128.133, ...
正在连接 raw.githubusercontent.com (raw.githubusercontent.com)|151.101.0.133|:443... 已连接。
GnuTLS: Error in the pull function.
无法建立 SSL 连接。

```

去 apt-cyg官网看了下，他用的是lynx安装的，所以有安装了lynx

还是不行，github被墙了

2020年7月2日 11:22:32，用了一个电脑翻墙工具，解决了这个报错，继续编译

