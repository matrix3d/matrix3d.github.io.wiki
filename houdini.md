# Houdini Digital Asset (HDA) 基础操作指南

## 一、加载与创建
* **安装资产**：菜单栏选择 `Assets` -> `Install Asset Library...` 导入 `.hda` 文件。
* **创建节点**：在 Network Editor 面板（如 `/obj` 或 `/stage` 层级）按 `Tab` 键搜索资产名称创建。
* **拖拽规则**：文件仅可直接拖入 **Network Editor** 面板；若直接拖入 3D 视图，会触发 `Invalid .hip file header` 报错。

## 二、解包与查看
* **解锁编辑**：右键 HDA 节点选择 `Allow Editing of Contents`（节点右下角的小锁图标消失）。
* **进入内部**：双击 HDA 节点或按 `I` 键，即可进入内部网络查看节点逻辑、VEX 脚本或 VOP 架构。
* **黑盒限制**：若 HDA 导出时被标记为 Blackbox 加密，则无法解锁和查看内部结构。

## 三、参数暴露与关联 (Promote)
参数框变绿代表成功建立引用关联（表达式引用）。添加/绑定参数有以下三种方式：

* **方法一（拖拽法）**
  1. 右键 HDA 选择 `Type Properties...` 打开属性窗口。
  2. 进入内部，将内部节点的属性参数直接**左拽**到 `Type Properties` 的 Parameters 列表中。
* **方法二（菜单导出）**
  1. 保持 `Type Properties` 窗口处于打开状态。
  2. 在内部节点参数框上右键，选择 `Export Parameter to Type Properties`（或按快捷键 `Alt + 中键`）。
* **方法三（引用粘贴）**
  1. 在外层参数框右键选择 `Copy Parameter`。
  2. 进入内部，在对应参数框右键选择 `Paste Relative References`（框体变绿即绑定成功）。

## 四、保存与锁定
* **保存更改**：回到外层，右键 HDA 节点选择 `Save Node Type`，将修改写入底层的 `.hda` 文件。
* **恢复锁定**：保存后若想重新恢复为只读状态，可右键 HDA 选择 `Match Definition`。