HDA (Houdini Digital Asset) 基础操作指南

加载与创建

安装文件：通过菜单 Assets -> Install Asset Library... 导入 .hda 文件。

创建节点：在 Network Editor（如 /obj 或 /stage）按 Tab 搜索名称创建。

直接拖拽：仅可将 .hda 拖入 Network Editor 面板；拖入 3D 视图会触发 Invalid .hip file header 报错。

解包与编辑

解锁编辑：右键 HDA 节点选择 Allow Editing of Contents（节点小锁图标消失）。

进入内部：双击节点或按 I 键查看内部节点网络与 VEX/VOP 逻辑。

加密限制：若 HDA 被作者标记为 Blackbox，则无法解锁和查看内部结构。

参数暴露与关联 (Promote)

打开属性窗口：右键 HDA 选择 Type Properties...（需保持窗口打开）。

方法一（拖拽法）：将内部节点参数直接左拽至 Type Properties 的 Parameters 树中。

方法二（菜单导出）：在内部节点参数上右键，选择 Export Parameter to Type Properties（或快捷键 Alt + 中键）。

方法三（引用粘贴）：在外层参数右键 Copy Parameter，内部参数右键 Paste Relative References（参数框变绿即成功绑定）。

保存资产

保存更改：在外层右键 HDA 节点选择 Save Node Type，将修改写入 .hda 文件。

重新锁定：修改完成后可右键选择 Match Definition 恢复只读锁定。