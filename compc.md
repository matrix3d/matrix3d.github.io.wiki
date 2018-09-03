```
D:\sdk\airsdk30\bin>compc -help list details advanced
Adobe SWC Component Compiler (compc)
Version 2.0.0 build 354207
Copyright 2004-2012 Adobe Systems Incorporated. All rights reserved.

-advanced-telemetry
-advanced-telemetry-password <string>
     (高级)
-compiler.accessible
    别名 -accessible
    生成可访问的 SWF (仅限 Flex)
-compiler.actionscript-file-encoding <string>
    别名 -actionscript-file-encoding
    指定 Actionscript 文件编码。如果 AS3 源文件中没有 BOM，则编译器将使用此文件编码。
-compiler.allow-source-path-overlap
    别名 -allow-source-path-overlap
    检查源路径条目是否是其它源路径条目的子目录。这有助于明确 MXML 组件的数据包名称。 (高级)
-compiler.as3
    别名 -as3
    使用基于 ActionScript 3
    类的对象模型可以获得更高的性能和更出色的错误报告功能。在基于类的对象模型中，大多数内置函数是作为类的固定方法执行的。 (高级)
-compiler.compress
    别名 -compress
    启用或禁用 SWF 文件压缩
-compiler.context-root <context-path>
    别名 -context-root
    用于替换服务通道端点的 {context.root} 标记的路径 (仅限 Flex)
-compiler.debug
    别名 -debug
    生成适于进行调试的电影
-compiler.defaults-css-files [filename] [...]
    别名 -defaults-css-files
     (高级, 可重复, 仅限 Flex)
-compiler.defaults-css-url <string>
    别名 -defaults-css-url
    定义默认样式表的位置。设置此选项可重写 framework.swc 文件中 defaults.css 样式表的隐式使用。 (高级, 仅限
    Flex)
-compiler.define <name> <value>
    别名 -define
    定义全局 AS3 条件编译定义，例如 -define=CONFIG::debugging,true 或
    -define+=CONFIG::debugging,true（以追加到 flex-config.xml 中的现有定义） (高级,
    可重复)
-compiler.enable-runtime-design-layers
    别名 -enable-runtime-design-layers
     (仅限 Flex)
-compiler.es
    别名 -es
    使用基于 ECMAScript 版本 3
    原型的对象模型以允许动态重写原型属性。在基于原型的对象模型中，内置函数是作为原型对象的动态属性执行的。 (高级)
-compiler.external-library-path [path-element] [...]
    别名 -external-library-path
    要进行编译但忽略链接的 SWC 文件或目录列表 (可重复)
-compiler.fonts.advanced-anti-aliasing
    别名 -advanced-anti-aliasing
    为嵌入字体启用高级消除锯齿，该功能可为小字体提供更高的清晰度。 (仅限 Flex)
-compiler.fonts.languages.language-range <lang> <range>
    别名 -language-range
    限制嵌入 SWF 中的字体字形数的范围 (高级, 可重复, 仅限 Flex)
-compiler.fonts.local-font-paths [path-element] [...]
    别名 -local-font-paths
     (仅限 Flex)
-compiler.fonts.local-fonts-snapshot <string>
    别名 -local-fonts-snapshot
    包含由 flex2.tools.FontSnapshot 生成的系统字体数据的文件。 (仅限 Flex)
-compiler.fonts.managers [manager-class] [...]
    别名 -managers
    编译器字体管理器类，以策略解析排序 (高级, 仅限 Flex)
-compiler.fonts.max-cached-fonts <string>
    别名 -max-cached-fonts
    设置在服务器缓存中保留的字体的最大数目。默认值为 20。 (仅限 Flex)
-compiler.fonts.max-glyphs-per-face <string>
    别名 -max-glyphs-per-face
    设置在服务器缓存中为每种字体保留的字符字形轮廓的最大数目。默认值为 1000。 (仅限 Flex)
-compiler.headless-server
    别名 -headless-server
    当 Flex 在没有显示器的服务器上运行时要设置的标志 (高级, 仅限 Flex)
-compiler.include-libraries [library] [...]
    别名 -include-libraries
    要完全包括在 SWF 中的库 (SWC) 列表 (可重复)
-compiler.inline
    别名 -inline
    启用函数内嵌 (高级)
-compiler.isolate-styles
    别名 -isolate-styles
    使已编译的应用程序或模块可以设置仅影响其自身和其子代的样式 (高级, 仅限 Flex)
-compiler.keep-all-type-selectors
    别名 -keep-all-type-selectors
    停用删除未使用的 CSS 类型选择器 (高级, 仅限 Flex)
-compiler.keep-as3-metadata [name] [...]
    别名 -keep-as3-metadata
    在 SWF 中保留指定的元数据 (高级, 可重复)
-compiler.library-path [path-element] [...]
    别名 -library-path
    SWC 文件或包含 SWC 文件的目录的列表 (可重复)
-compiler.locale [locale-element] [...]
    别名 -locale
    指定国际化的区域 (可重复, 仅限 Flex)
-compiler.minimum-supported-version <string>
     (仅限 Flex)
-compiler.mobile
    别名 -mobile
    指定目标运行时为手机设备
-compiler.mxml.compatibility-version <version>
    别名 -compatibility-version
    指定兼容性版本，例如 -compatibility-version=2.0.1 (仅限 Flex)
-compiler.mxml.minimum-supported-version <string>
    别名 -minimum-supported-version
     (仅限 Flex)
-compiler.namespaces.namespace [uri] [manifest] [...]
    别名 -namespace
    指定要与用作 MXML 元素的组件的清单关联的 URI (可重复, 仅限 Flex)
-compiler.omit-trace-statements
    别名 -omit-trace-statements
    切换是否忽略 trace 语句
-compiler.optimize
    别名 -optimize
    启用链接后 SWF 优化
-compiler.preloader <string>
    别名 -preloader
    指定应用程序预加载器属性的默认值。如果未指定，则默认的预加载器值为
    mx.preloaders.SparkDownloadProgressBar（-compatibility-version >= 4.0
    时）和 mx.preloaders.DownloadProgressBar（-compatibility-version < 4.0
    时）。 (仅限 Flex)
-compiler.remove-dead-code
    别名 -remove-dead-code
     (高级)
-compiler.report-invalid-styles-as-warnings
    别名 -report-invalid-styles-as-warnings
    将无效样式报告为警告 (仅限 Flex)
-compiler.report-missing-required-skin-parts-as-warnings
    别名 -report-missing-required-skin-parts-as-warnings
    使用此选项可在检测到缺少所需的外观部件时生成警告，而不是生成错误。 (高级, 仅限 Flex)
-compiler.services <filename>
    别名 -services
    到 Flex Data Services 配置文件的路径 (仅限 Flex)
-compiler.show-actionscript-warnings
    别名 -show-actionscript-warnings
    在检测合法但可能不正确的代码的模式下运行 AS3 编译器
-compiler.show-binding-warnings
    别名 -show-binding-warnings
    切换是否显示数据绑定代码生成的警告
-compiler.show-invalid-css-property-warnings
    别名 -show-invalid-css-property-warnings
    切换是否报告无效 css 属性警告 (仅限 Flex)
-compiler.show-multiple-definition-warnings
    别名 -show-multiple-definition-warnings
-compiler.show-shadowed-device-font-warnings
    别名 -show-shadowed-device-font-warnings
    切换是否在嵌入字体名称覆盖设备字体名称时显示警告 (仅限 Flex)
-compiler.show-unused-type-selector-warnings
    别名 -show-unused-type-selector-warnings
    切换是否显示未使用的 CSS 类型选择器生成的警告 (仅限 Flex)
-compiler.source-path [path-element] [...]
    别名 -source-path
    构成 ActionScript 类层次根的路径元素列表 (可重复)
-compiler.strict
    别名 -strict
    在严格检查错误的模式下运行 AS3 编译器。
-compiler.theme [filename] [...]
    别名 -theme
    要应用为主题的 CSS 或 SWC 文件的列表 (可重复, 仅限 Flex)
-compiler.verbose-stacktraces
    别名 -verbose-stacktraces
    将调用堆栈信息保存为 SWF 以供调试
-compiler.warn-array-tostring-changes
    别名 -warn-array-tostring-changes
    Array.toString() 格式已更改。 (高级)
-compiler.warn-assignment-within-conditional
    别名 -warn-assignment-within-conditional
    条件内赋值。 (高级)
-compiler.warn-bad-array-cast
    别名 -warn-bad-array-cast
    可能有无效的数组转换运算。 (高级)
-compiler.warn-bad-bool-assignment
    别名 -warn-bad-bool-assignment
    在应当使用布尔值的位置使用了非布尔值。 (高级)
-compiler.warn-bad-date-cast
    别名 -warn-bad-date-cast
    Date 转换操作无效。 (高级)
-compiler.warn-bad-es3-type-method
    别名 -warn-bad-es3-type-method
    未知的方法。 (高级)
-compiler.warn-bad-es3-type-prop
    别名 -warn-bad-es3-type-prop
    未知的属性。 (高级)
-compiler.warn-bad-nan-comparison
    别名 -warn-bad-nan-comparison
    与 NaN 比较无意义。任何涉及到 NaN 的比较运算结果都将为 false，因为 NaN != NaN。 (高级)
-compiler.warn-bad-null-assignment
    别名 -warn-bad-null-assignment
    不能指定为 null。 (高级)
-compiler.warn-bad-null-comparison
    别名 -warn-bad-null-comparison
    与 null 的比较不合逻辑。 (高级)
-compiler.warn-bad-undefined-comparison
    别名 -warn-bad-undefined-comparison
    与 undefined 的比较不合逻辑。只有无类型的变量（或 * 类型的变量）可以是 undefined 的。 (高级)
-compiler.warn-boolean-constructor-with-no-args
    别名 -warn-boolean-constructor-with-no-args
    不带参数的 Boolean() 在 ActionScript 3.0 中返回 false。Boolean() 在 ActionScript
    2.0 中返回 undefined。 (高级)
-compiler.warn-changes-in-resolve
    别名 -warn-changes-in-resolve
    __resolve 不再受支持。 (高级)
-compiler.warn-class-is-sealed
    别名 -warn-class-is-sealed
    类是封装的。它无法让成员动态添加到其中。 (高级)
-compiler.warn-const-not-initialized
    别名 -warn-const-not-initialized
    常量未初始化。 (高级)
-compiler.warn-constructor-returns-value
    别名 -warn-constructor-returns-value
    在新表达式中使用的函数返回了一个值。结果将是该函数返回的值，而不是该函数的新实例。 (高级)
-compiler.warn-deprecated-event-handler-error
    别名 -warn-deprecated-event-handler-error
    EventHandler 未添加为侦听器。 (高级)
-compiler.warn-deprecated-function-error
    别名 -warn-deprecated-function-error
    不支持的 ActionScript 2.0 函数。 (高级)
-compiler.warn-deprecated-property-error
    别名 -warn-deprecated-property-error
    不支持的 ActionScript 2.0 属性。 (高级)
-compiler.warn-duplicate-argument-names
    别名 -warn-duplicate-argument-names
    多个参数具有相同名称。 (高级)
-compiler.warn-duplicate-variable-def
    别名 -warn-duplicate-variable-def
    变量定义重复  (高级)
-compiler.warn-for-var-in-changes
    别名 -warn-for-var-in-changes
    ActionScript 3.0 将会以随机顺序循环访问“for x in target”语句中的对象属性。 (高级)
-compiler.warn-import-hides-class
    别名 -warn-import-hides-class
    使用与当前类相同的名称导入包将会在此作用域中隐藏该类标识符。 (高级)
-compiler.warn-instance-of-changes
    别名 -warn-instance-of-changes
    使用 instanceof 运算符。 (高级)
-compiler.warn-internal-error
    别名 -warn-internal-error
    编译器中有内部错误。 (高级)
-compiler.warn-level-not-supported
    别名 -warn-level-not-supported
    _level 不再受支持。有关更多信息，请参见 flash.display 包。 (高级)
-compiler.warn-missing-namespace-decl
    别名 -warn-missing-namespace-decl
    缺少命名空间声明（例如，变量没有定义为 public、private，等等）。 (高级)
-compiler.warn-negative-uint-literal
    别名 -warn-negative-uint-literal
    将负值赋给 uint 数据类型时，该负值将变为一个很大的正值。 (高级)
-compiler.warn-no-constructor
    别名 -warn-no-constructor
    缺少构造函数。 (高级)
-compiler.warn-no-explicit-super-call-in-constructor
    别名 -warn-no-explicit-super-call-in-constructor
    在构造函数内没有调用 super() 语句。 (高级)
-compiler.warn-no-type-decl
    别名 -warn-no-type-decl
    缺少类型声明。 (高级)
-compiler.warn-number-from-string-changes
    别名 -warn-number-from-string-changes
    在 ActionScript 3.0 中，空格将被忽略且 '' 返回 0。在 ActionScript 2.0 中，当参数是 ''
    或包含空格时，Number() 将返回 NaN。 (高级)
-compiler.warn-scoping-change-in-this
    别名 -warn-scoping-change-in-this
    更改了 this 关键字的作用范围。从类的某个实例提取的类方法会始终将 this 解析回该实例。在 ActionScript 2.0
    中，系统是基于调用方法的位置动态查找 this 的。 (高级)
-compiler.warn-slow-text-field-addition
    别名 -warn-slow-text-field-addition
    对文本域使用 += 无效。 (高级)
-compiler.warn-unlikely-function-value
    别名 -warn-unlikely-function-value
    可能缺少括号。 (高级)
-compiler.warn-xml-class-has-changed
    别名 -warn-xml-class-has-changed
    可能使用了 ActionScript 2.0 XML 类。 (高级)
-debug-password <string>
    要包含在可调试的 SWF 中的口令 (高级)
-default-background-color <int>
    默认背景颜色（应用程序代码可以重写该值） (高级)
-default-frame-rate <int>
    要在 SWF 中使用的默认帧频。 (高级)
-default-script-limits <max-recursion-depth> <max-execution-time>
    默认脚本执行限制（root 属性可以重写该值） (高级)
-default-size <width> <height>
    默认应用程序大小（应用程序中的 root 属性可以重写该值） (高级)
-dependency-graph <filename>
     (高级)
-directory
    将库输出为开放式目录而非 SWC 文件
-dump-config <filename>
    编写一份文件，包含所有当前设置的配置值，格式要适合于作为 flex config 文件使用 (高级)
-error-problems [class] [...]
    指定应当报告为错误的编译器问题的完全限定类名称。 (可重复)
-externs [symbol] [...]
    构建 SWF 时要从链接中删掉的符号列表 (高级, 可重复)
-frames.frame [label] [classname] [...]
    别名 -frame
    带有将被链接到帧上的类名称序列的 SWF 帧标签。 (高级, 可重复)
-help [keyword] [...]
    关键字为“syntax”、“list”、“advanced”、“aliases”、“details”或一个搜索条目
-ignore-problems [class] [...]
    指定不应当报告的编译器问题的完全限定类名称。 (可重复)
-include-classes [class] [...]
    要包含在输出 SWC 中的类列表 (可重复)
-include-file [name] [path] [...]
    要包含在输出 SWC 中的命名文件列表 (可重复)
-include-inheritance-dependencies-only
    仅包括使用 include-classes 指定的类的继承依赖项 (高级)
-include-lookup-only
    若为 true，则具有 lookupOnly=true 的清单项将包含在 SWC 目录中。默认值为 false。 (高级, 仅限
    Flex)
-include-namespaces [uri] [...]
    列出的命名空间中的所有类都包含在输出 SWC 中 (可重复, 仅限 Flex)
-include-resource-bundles [bundle] [...]
    要包含在输出 SWC 中的资源束列表 (可重复, 仅限 Flex)
-include-sources [path-element] [...]
    要包含在输出 SWC 中的目录和源文件列表 (可重复)
-include-stylesheet [name] [path] [...]
    要包含在输出 SWC 中的命名样式表资源列表 (可重复, 仅限 Flex)
-includes [symbol] [...]
    构建 SWF 时总是链接的符号列表 (高级, 可重复)
-link-report <filename>
    输出所有链接到应用程序的定义的 XML 格式报告。 (高级)
-load-config <filename>
    加载包含配置选项的文件 (可重复)
-load-externs <filename>
    XML 文件，其中包含构建 SWF 时，要从链接中删除的 <def>、<pre> 和 <ext> 符号  (高级, 可重复)
-metadata.contributor <name>
    别名 -contributor
    要存储在 SWF 元数据中的参与者的名字 (可重复)
-metadata.creator <name>
    别名 -creator
    要存储在 SWF 元数据中的作者的名字 (可重复)
-metadata.date <text>
    别名 -date
    要存储在 SWF 元数据中的创建日期
-metadata.description <text>
    别名 -description
    要存储在 SWF 元数据中的默认说明
-metadata.language <code>
    别名 -language
    要存储在 SWF 元数据中的语言（例如 EN、FR） (可重复)
-metadata.localized-description <text> <lang>
    别名 -localized-description
    要存储在 SWF 元数据中的本地化的 RDF/XMP 说明 (可重复)
-metadata.localized-title <title> <lang>
    别名 -localized-title
    要存储在 SWF 元数据中的本地化的 RDF/XMP 标题 (可重复)
-metadata.publisher <name>
    别名 -publisher
    要存储在 SWF 元数据中的发布人的名字 (可重复)
-metadata.title <text>
    别名 -title
    要存储在 SWF 元数据中的默认标题
-output <filename>
    别名 -o
    要创建的 SWF 电影的文件名
-raw-metadata <text>
    要存储在 SWF 元数据中的 XML 文本（重写 metadata.* 配置） (高级)
-remove-unused-rsls
    删除应用程序未使用的 RSL (高级, 仅限 Flex)
-resource-bundle-list <filename>
    将资源束列表打印到文件，以便输入到 compc 编译器以创建资源束 SWC 文件。 (高级, 仅限 Flex)
-runtime-shared-libraries [url] [...]
    别名 -rsl
    要在应用程序启动之前加载的运行时共享库 URL 列表 (可重复, 仅限 Flex)
-runtime-shared-library-path [path-element] [rsl-url] [policy-file-url] [rsl-url] [policy-file-url]
    别名 -rslp
    指定链接所依赖的 SWC，以及要加载的 RSL URL（带有可选策略文件 URL 和可选故障转移 URL） (可重复)
-runtime-shared-library-settings.application-domain [path-element] [application-domain-target] [...]
    别名 -application-domain
    重写加载 RSL 的应用程序域。支持的值为“current”、“default”、“parent”或“top-level”。 (高级,
    可重复, 仅限 Flex)
-runtime-shared-library-settings.force-rsls [path-element] [...]
    别名 -force-rsls
    强制加载 RSL，覆盖使用 remove-unused-rsls 选项导致的删除 (高级, 可重复, 仅限 Flex)
-single-thread
     (高级)
-size-report <filename>
    输出 XML 格式的报告，其中详细列出了链接至应用程序的所有代码和数据的大小。 (高级)
-static-link-runtime-shared-libraries
    别名 -static-rsls
    静态链接由“-runtime-shared-libraries-path”选项指定的库。 (仅限 Flex)
-swf-version <int>
    指定编译的 SWF 文件版本。
-target-player <version>
    指定应用程序所针对的播放器版本。需要更高版本的功能将不会编译到应用程序中。支持的最小值是“9.0.0”。
-tools-locale <string>
    指定编译器在报告错误和警告时使用的区域设置。
-use-direct-blit
    使用硬件加速来将图形传送到可以加速的屏幕中。
-use-gpu
    在可以加速的情况下绘制图形时，使用 GPU 合成功能。
-use-network
    切换是否将 SWF 标记为可以访问网络资源
-verify-digests
    验证运行时加载的库是否正确。 (高级, 仅限 Flex)
-version
    显示程序的内部版本号
-warning-problems [class] [...]
    指定应当报告为警告的编译器问题的完全限定类名称。 (可重复)
-warnings
    切换显示/不显示警告
```