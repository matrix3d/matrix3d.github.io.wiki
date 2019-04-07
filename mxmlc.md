```bat
D:\sdk\AIRSDK_Compiler31\bin>mxmlc -help list details aliases
Adobe ActionScript Compiler (mxmlc)
Version 2.0.0 build 354208
Copyright 2004-2012 Adobe Systems Incorporated. All rights reserved.

-accessible
    全名 -compiler.accessible
    生成可访问的 SWF (仅限 Flex)
-actionscript-file-encoding <string>
    全名 -compiler.actionscript-file-encoding
    指定 Actionscript 文件编码。如果 AS3 源文件中没有 BOM，则编译器将使用此文件编码。
-advanced-anti-aliasing
    全名 -compiler.fonts.advanced-anti-aliasing
    为嵌入字体启用高级消除锯齿，该功能可为小字体提供更高的清晰度。 (仅限 Flex)
-advanced-telemetry
-compatibility-version <version>
    全名 -compiler.mxml.compatibility-version
    指定兼容性版本，例如 -compatibility-version=2.0.1 (仅限 Flex)
-compiler.minimum-supported-version <string>
     (仅限 Flex)
-compress
    全名 -compiler.compress
    启用或禁用 SWF 文件压缩
-context-root <context-path>
    全名 -compiler.context-root
    用于替换服务通道端点的 {context.root} 标记的路径 (仅限 Flex)
-contributor <name>
    全名 -metadata.contributor
    要存储在 SWF 元数据中的参与者的名字 (可重复)
-creator <name>
    全名 -metadata.creator
    要存储在 SWF 元数据中的作者的名字 (可重复)
-date <text>
    全名 -metadata.date
    要存储在 SWF 元数据中的创建日期
-debug
    全名 -compiler.debug
    生成适于进行调试的电影
-description <text>
    全名 -metadata.description
    要存储在 SWF 元数据中的默认说明
-enable-runtime-design-layers
    全名 -compiler.enable-runtime-design-layers
     (仅限 Flex)
-error-problems [class] [...]
    指定应当报告为错误的编译器问题的完全限定类名称。 (可重复)
-external-library-path [path-element] [...]
    全名 -compiler.external-library-path
    要进行编译但忽略链接的 SWC 文件或目录列表 (可重复)
-help [keyword] [...]
    关键字为“syntax”、“list”、“advanced”、“aliases”、“details”或一个搜索条目
-ignore-problems [class] [...]
    指定不应当报告的编译器问题的完全限定类名称。 (可重复)
-include-libraries [library] [...]
    全名 -compiler.include-libraries
    要完全包括在 SWF 中的库 (SWC) 列表 (可重复)
-include-resource-bundles [bundle] [...]
    要包含在输出 SWC 中的资源束列表 (可重复, 仅限 Flex)
-language <code>
    全名 -metadata.language
    要存储在 SWF 元数据中的语言（例如 EN、FR） (可重复)
-library-path [path-element] [...]
    全名 -compiler.library-path
    SWC 文件或包含 SWC 文件的目录的列表 (可重复)
-load-config <filename>
    加载包含配置选项的文件 (可重复)
-local-font-paths [path-element] [...]
    全名 -compiler.fonts.local-font-paths
     (仅限 Flex)
-local-fonts-snapshot <string>
    全名 -compiler.fonts.local-fonts-snapshot
    包含由 flex2.tools.FontSnapshot 生成的系统字体数据的文件。 (仅限 Flex)
-locale [locale-element] [...]
    全名 -compiler.locale
    指定国际化的区域 (可重复, 仅限 Flex)
-localized-description <text> <lang>
    全名 -metadata.localized-description
    要存储在 SWF 元数据中的本地化的 RDF/XMP 说明 (可重复)
-localized-title <title> <lang>
    全名 -metadata.localized-title
    要存储在 SWF 元数据中的本地化的 RDF/XMP 标题 (可重复)
-max-cached-fonts <string>
    全名 -compiler.fonts.max-cached-fonts
    设置在服务器缓存中保留的字体的最大数目。默认值为 20。 (仅限 Flex)
-max-glyphs-per-face <string>
    全名 -compiler.fonts.max-glyphs-per-face
    设置在服务器缓存中为每种字体保留的字符字形轮廓的最大数目。默认值为 1000。 (仅限 Flex)
-minimum-supported-version <string>
    全名 -compiler.mxml.minimum-supported-version
     (仅限 Flex)
-mobile
    全名 -compiler.mobile
    指定目标运行时为手机设备
-namespace [uri] [manifest] [...]
    全名 -compiler.namespaces.namespace
    指定要与用作 MXML 元素的组件的清单关联的 URI (可重复, 仅限 Flex)
-o <filename>
    全名 -output
    要创建的 SWF 电影的文件名
-omit-trace-statements
    全名 -compiler.omit-trace-statements
    切换是否忽略 trace 语句
-optimize
    全名 -compiler.optimize
    启用链接后 SWF 优化
-preloader <string>
    全名 -compiler.preloader
    指定应用程序预加载器属性的默认值。如果未指定，则默认的预加载器值为
    mx.preloaders.SparkDownloadProgressBar（-compatibility-version >= 4.0
    时）和 mx.preloaders.DownloadProgressBar（-compatibility-version < 4.0
    时）。 (仅限 Flex)
-publisher <name>
    全名 -metadata.publisher
    要存储在 SWF 元数据中的发布人的名字 (可重复)
-report-invalid-styles-as-warnings
    全名 -compiler.report-invalid-styles-as-warnings
    将无效样式报告为警告 (仅限 Flex)
-rsl [url] [...]
    全名 -runtime-shared-libraries
    要在应用程序启动之前加载的运行时共享库 URL 列表 (可重复, 仅限 Flex)
-rslp [path-element] [rsl-url] [policy-file-url] [rsl-url] [policy-file-url]
    全名 -runtime-shared-library-path
    指定链接所依赖的 SWC，以及要加载的 RSL URL（带有可选策略文件 URL 和可选故障转移 URL） (可重复, 仅限 Flex)
-services <filename>
    全名 -compiler.services
    到 Flex Data Services 配置文件的路径 (仅限 Flex)
-show-actionscript-warnings
    全名 -compiler.show-actionscript-warnings
    在检测合法但可能不正确的代码的模式下运行 AS3 编译器
-show-binding-warnings
    全名 -compiler.show-binding-warnings
    切换是否显示数据绑定代码生成的警告
-show-invalid-css-property-warnings
    全名 -compiler.show-invalid-css-property-warnings
    切换是否报告无效 css 属性警告 (仅限 Flex)
-show-multiple-definition-warnings
    全名 -compiler.show-multiple-definition-warnings
-show-shadowed-device-font-warnings
    全名 -compiler.show-shadowed-device-font-warnings
    切换是否在嵌入字体名称覆盖设备字体名称时显示警告 (仅限 Flex)
-show-unused-type-selector-warnings
    全名 -compiler.show-unused-type-selector-warnings
    切换是否显示未使用的 CSS 类型选择器生成的警告 (仅限 Flex)
-source-path [path-element] [...]
    全名 -compiler.source-path
    构成 ActionScript 类层次根的路径元素列表 (可重复)
-static-rsls
    全名 -static-link-runtime-shared-libraries
    静态链接由“-runtime-shared-libraries-path”选项指定的库。 (仅限 Flex)
-strict
    全名 -compiler.strict
    在严格检查错误的模式下运行 AS3 编译器。
-swf-version <int>
    指定编译的 SWF 文件版本。
-target-player <version>
    指定应用程序所针对的播放器版本。需要更高版本的功能将不会编译到应用程序中。支持的最小值是“9.0.0”。
-theme [filename] [...]
    全名 -compiler.theme
    要应用为主题的 CSS 或 SWC 文件的列表 (可重复, 仅限 Flex)
-title <text>
    全名 -metadata.title
    要存储在 SWF 元数据中的默认标题
-tools-locale <string>
    指定编译器在报告错误和警告时使用的区域设置。
-use-direct-blit
    使用硬件加速来将图形传送到可以加速的屏幕中。
-use-gpu
    在可以加速的情况下绘制图形时，使用 GPU 合成功能。
-use-network
    切换是否将 SWF 标记为可以访问网络资源
-verbose-stacktraces
    全名 -compiler.verbose-stacktraces
    将调用堆栈信息保存为 SWF 以供调试
-version
    显示程序的内部版本号
-warning-problems [class] [...]
    指定应当报告为警告的编译器问题的完全限定类名称。 (可重复)
-warnings
    切换显示/不显示警告
```