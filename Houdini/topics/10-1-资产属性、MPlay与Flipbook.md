[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# 资产属性、MPlay 与 Flipbook

本专题整理 Houdini 数字资产（HDA）参数接口的编辑入口与引用规则，并系统梳理 MPlay 图像查看器的快捷键、工具栏控件、图像调试技巧及 Flipbook 拍屏防覆盖方案。

[一、Asset Properties 参数设置](#s-da7259e6d) · [二、MPlay 图像查看器与快捷键](#s-cccd46158) · [三、MPlay 工具栏控件参考](#s-f960b8148) · [四、图像调试与通道分析](#s-b6aad0bbd) · [五、Flipbook 拍屏与防覆盖方案](#s-40f071988)

---

<a name="s-da7259e6d"></a>

## 一、Asset Properties 参数设置

进入资产属性编辑界面的三种常用方式：
- 顶部菜单：**Asset -> Edit Asset Properties**
- 节点右键菜单：底部选择 **Type Properties**
- 参数面板右上角齿轮图标：**Edit Parameter Interface**

<a name="s-aa2c96dac"></a>

### 1. Basic 选项卡

![Asset Properties Basic 界面](../../media/1f50ab544c1677.png)

*Type Properties 中的 Basic 基础属性配置面板*

<a name="s-a975eea30"></a>

### 2. Parameters 选项卡

- **本质是参数调用**：即使从左侧控件栏拖入 `Float` 参数到中间面板，本质上也是先在节点参数面板添加该参数，再将其暴露并调用到当前接口。
- **作用域限制**：只能调用本节点自身或内部子网络节点的参数。
- **关键字段**：
  - **Name**：在当前 Parameter Interface 中唯一的内部引用名。
  - **Label**：界面显示名称，允许不同参数重名。
  - **Channels**：用于追溯和查看该参数链接的内部引用路径。

![Asset Properties Parameters 界面](../../media/7beee6e39ce9b7.png)

*Parameters 选项卡中的参数组织与通道引用关系*

---

<a name="s-cccd46158"></a>

## 二、MPlay 图像查看器与快捷键

MPlay 可用于查看和保存单张图像（PNG、EXR 等）或图像序列（不支持直接播放或保存视频文件），并可实时监听来自 Houdini 的渲染与 Flipbook 拍屏输出。

- 官方参考：[Image Viewer 参考](https://www.sidefx.com/docs/houdini/ref/views/imgview.html) · [MPlay 菜单说明](https://www.sidefx.com/docs/houdini/mplay/mplay_menus.html)

<a name="s-153042ed9"></a>

### 1. 常用快捷键

| 快捷键 / 操作 | 功能说明 |
| :--- | :--- |
| `Shift + LMB` 拖拽 | 框选激活局部区域（`Shift + 单击图像外部` 取消激活） |
| `Ctrl + P` | 显示预览窗口 |
| `D` | 打开显示选项（Display Options） |
| `H` / `Shift + H` | 图像缩放至 100% / 适配到视口大小 |
| `G` / `Shift + G` | 以光标起始位置为中心缩放至 100% / 适配视口 |
| `R` / `Shift + R` | 恢复默认像素范围 / 自动适应当前图像像素范围 |
| `I` | 开启/关闭像素检查器（Pixel Inspector） |
| `Ctrl + D` | 图像对比模式 |
| `Shift + [` / `]` | 切换 EXR 多通道切片（Plane） |
| `V` | 链接多视口（Layout）间的颜色校正与组件控件 |
| `S` | 链接多视口（Layout）间的缩放与平移 |
| `F` / `Ctrl + F` | 窗口尺寸适配图像 / 切换全屏 |
| `B` | 最大化当前 Layout 子视口 |

<a name="s-e5badf90e"></a>

### 2. 序列加载与连接状态控制

| 功能 | 说明 |
| :--- | :--- |
| **合并（Merge）** | 打开一个新序列，同时保留现有序列 |
| **前置序列（Prepend Sequence）** | 加载新序列并插入到当前第一帧之前 |
| **附加序列（Append Sequence）** | 加载新序列并插入到当前最后一帧之后 |
| **监听渲染（Listen for Renders）** | 连接 Houdini，在 Houdini 点击渲染图标时自动显示测试渲染 |
| **监听 Flipbooks（Listen for Flipbooks）** | 连接 Houdini，在 Houdini 点击拍屏图标时自动接收 Flipbook |
| **新序列（New Sequence）** | 清空先前渲染帧，从 Houdini 接收的下一帧重新记为第 1 帧 |
| **停止当前渲染 / 停止所有渲染** | 终止当前视口或全部活动渲染（其他独立渲染不受影响） |
| **断开 / 已断开连接（Disconnect）** | 与 Houdini 断开连接，不再接收渲染或 Flipbook；断开后右侧连接状态按钮随之隐藏 |

| 连接状态（显示右侧控制按钮） | 断开连接后（右侧控制按钮消失） |
| :---: | :---: |
| ![MPlay 连接状态栏](../../media/cb83797e85c03d.png) | ![MPlay 断开连接后状态栏](../../media/c98d5a387afa26.png) |

<a name="s-972ad8d8a"></a>

### 3. Layout 多视口与背景图像

- **多视口布局**：在查看器主工具栏的 **Layout** 菜单中选择视口行列数（例如 `2×2`）。若当前源图像不足以填满所有格子，Houdini 默认隐藏多余行列；如需显示全部格子，可在 Layout 弹出菜单底部关闭 **Hide Empty Viewports（隐藏空白视口）**。
- **背景图像**：

> [!TIP]
> 在查看器中加载背景图像有助于**直观判断 Alpha 通道的不透明度**。

1. 在右侧工具栏点击 **Display Options（显示选项）** 按钮打开设置窗口。
2. 在 **Background（背景）** 选项卡加载背景图像，系统会自动启用透明度与双缓冲（防止闪烁）。
3. 如需关闭背景图像，可在显示工具栏取消激活 **背景图像** 按钮，或在显示选项中清空文件名。

---

<a name="s-f960b8148"></a>

## 三、MPlay 工具栏控件参考

<a name="s-7ab2f4605"></a>

### 1. 主工具栏

| 图标 | 控件与功能说明 |
| :--- | :--- |
| ![图像模式](../../media/02f55491603fd2.svg) ![时间线模式](../../media/608f66cb273b45.svg) ![图形模式](../../media/341fb791c932bf.svg) | 在 **图像（Image）**、**时间线（Timeline）** 与 **图形/直方图（Graph）** 查看模式之间切换 |
| ![Plane 通道选择器](../../media/8551ab9657bc02.png) | 切换 EXR 的通道切片（Plane） |
| ![放大](../../media/ac2ffe4afc0627.svg) ![缩小](../../media/04c74eded24217.svg) | 放大或缩小一级（2x 倍率） |
| ![缩放至 100%](../../media/6ff9255445dd34.svg) | 将图像重置为 100% 显示；按住 `Shift` 单击可适配视口 |
| ![适配窗口](../../media/1555fb63444b46.svg) | 自动使图像适配当前视口尺寸（手动平移图像后自动关闭） |
| ![应用到当前视口](../../media/1d7367c7d38043.svg) ![应用到全部视口](../../media/3f45bb9bb02a0f.svg) | 切换颜色校正与组件控件仅作用于当前视口，还是链接全部视口 |
| ![链接视口滚动与缩放](../../media/8a13bd90d2712e.svg) | 链接多视口之间的缩放与平移操作 |

<a name="s-3d8c9818d"></a>

### 2. 显示工具栏

| 图标 | 功能说明 |
| :--- | :--- |
| ![显示选项](../../media/172634dd0a2bb7.png) | 打开或隐藏“显示选项（Display Options）”窗口 |
| ![视口刷新开关](../../media/d40b8717caf135.png) | 关闭后禁用视口刷新（视口显示纯黑），可用于加速复杂后台操作 |
| ![显示信息标签](../../media/9f942f07aba068.svg) | 在视口左上角显示图像信息标签 |
| ![显示所有句柄](../../media/bfd2d70aa0e820.png) | 显示所有交互句柄（Handles） |
| ![显示色域与边框](../../media/020a35d1368c48.svg) | 显示色域辅助线与图像边框轮廓 |
| ![显示小预览窗](../../media/c20eff19f0bf45.svg) | 在左下角显示整图缩略预览；在 MPlay 中 `LMB` 点击可快速平移，`MMB` 拖拽可框选查看区域 |
| ![显示标尺](../../media/333220ca65cbfc.svg) | 在查看器边缘显示像素标尺，便于测量尺寸与距离 |
| ![显示 Alpha 透明度](../../media/b1e3eaa71c14b6.svg) | 显示图像的 Alpha 透明通道，搭配背景图像使用时最为直观 |
| ![显示背景图像](../../media/469914e109bb80.svg) | 在当前帧后方显示设定的背景图（仅当透明度开启时可见） |
| ![保持像素宽高比](../../media/fd60ffb5501e73.svg) | 缩放时保持图像的原始像素宽高比 |
| ![10 倍放大镜](../../media/ac2ffe4afc0627.svg) | 切换鼠标悬停 10 倍局部放大窗口，同时显示像素检查与 HSV 数值 |

<a name="s-9dc596fa1"></a>

### 3. 校正工具栏

校正工具栏用于切换颜色通道平面并实时调整显示曝光、对比度与黑白点（按 `R` 可重置全部色彩校正控件）。

- **颜色平面开关**（默认快捷键分别为 `~`、`1`、`2`、`3`、`4`）：分别控制全通道显示以及红、绿、蓝、Alpha / 第 4 分量平面的独立开关。

![红色通道](../../media/192fe4545c8af4.svg) ![绿色通道](../../media/7d35b7d53b0a05.svg) ![蓝色通道](../../media/e166232be205e0.svg) ![Alpha 通道](../../media/d691d6ea0fbfd3.svg)

*通道开关按钮（Red / Green / Blue / Alpha）*

- **模式切换按钮**：在“亮度/对比度”模式与“黑点/白点”模式之间切换。

| 亮度 / 对比度模式 | 黑点 / 白点模式 |
| :---: | :---: |
| ![亮度对比度模式](../../media/4e57a3d575f5dc.png) | ![黑白点模式](../../media/52553fddd849e8.png) |

| 图标 | 控件与调节说明 |
| :--- | :--- |
| ![Brightness](../../media/86a4cbb02fe59b.svg) | **Brightness（亮度）**：点击图标重置为 `1`；可输入数值或 `MMB` 拖拽滑块（非默认值时输入框变黄） |
| ![Contrast](../../media/38e6a4c97017de.svg) | **Contrast（对比度）**：点击图标重置为 `1`；可输入数值或 `MMB` 拖拽滑块（非默认值时输入框变黄） |
| ![Bright Shift](../../media/335f3c316f3464.svg) | **Bright Shift（亮度偏移）**：向所有像素叠加固定偏移量，便于检查不同强度切片 |
| ![Blackpoint](../../media/57d332f1604b29.svg) | **Blackpoint（黑点）**：默认为 `0`，在图像自身黑点之后生效，保证 `0` 始终映射为纯黑 |
| ![Whitepoint](../../media/b77f44d0683c7a.svg) | **Whitepoint（白点）**：默认为 `1`，在图像自身白点之后生效，保证 `1` 始终映射为纯白 |
| ![Gamma](../../media/79e9f482270d53.svg) | **Gamma（伽玛）**：点击重置为显示选项中的默认值；`MMB` 可调出滑块 |
| ![Adapt Pixel Range](../../media/2db65b23e4b1f9.svg) | **Adapt Pixel Range（自适应像素范围）**：自动将黑点与白点拉伸至当前图像的最小与最大像素值 |

---

<a name="s-b6aad0bbd"></a>

## 四、图像调试与通道分析

图像查看器内置多种调试手段，可用于排查量化断层、过曝裁切与通道异常等问题。

<a name="s-a906897b1"></a>

### 1. 检查颜色范围（阴影、高光与 HDR）

在控制工具栏点击亮度/对比度旁的圆形切换按钮，进入备用**黑/白点控件**：
- **观察阴影细节**：保持黑点为 `0`，将白点调小（如 `0.1` 或 `0.2`），高于白点的像素显示为纯白，暗部渐变细节将被放大。
- **观察高光细节**：保持白点为 `1`，将黑点调高（如 `0.9` 左右）。
- **HDR 高动态图像**：可直接点击控制工具栏最右侧的 ![Adapt Pixel Range](../../media/2db65b23e4b1f9.svg) **Adapt Pixel Range** 按钮，将黑白点一键扩展到图像的真实极值，再逐步收窄排查区间。

<a name="s-49a600f7c"></a>

### 2. 检查单个像素

在查看器中右键开启 **Inspect（检查）**，或直接按快捷键 `I` 启用浮动检查框，指针移动时即可实时读取光标下方像素的通道数值。

<a name="s-30189189f"></a>

### 3. 直方图分析

切换至主工具栏的 **图形模式（Graph View）**，即可查看整幅图像的像素值分布直方图。

---

<a name="s-40f071988"></a>

## 五、Flipbook 拍屏与防覆盖方案

Flipbook 用于快速预览视口动画并输出至 MPlay。若需中途中断拍屏，可在 MPlay 中按 `Esc` 或点击菜单栏的“停止渲染”按钮。

- 参考资料：[知乎专栏：Flipbook 详解](https://zhuanlan.zhihu.com/p/516310101?utm_id=0) · [Creating a flipbook animation](https://www.sidefx.com/docs/houdini/render/flipbook.html) · [Flipbook previews and blocking](https://www.sidefx.com/docs/houdini/anim/flipbook.html) · [MPlay Render Menu](https://www.sidefx.com/docs/houdini/mplay/mplay_menus.html#render-menu)

![Flipbook 拍屏设置界面](../../media/b9ec6cff7b15ce.png)

*Houdini Flipbook 导出配置面板*

<a name="s-2e878437b"></a>

### 1. 解决 Flipbook 覆盖旧拍屏的三种方法

默认情况下，新的 Flipbook 拍屏会直接覆盖同一个 MPlay 窗口。如需保留历史拍屏结果进行对比，可采用以下三种方式：

<a name="s-40dd00d1b"></a>

#### 方法一：Start New Sequence

默认配置下，从 Houdini 渲染的新帧会附加或覆盖当前序列。在 MPlay 中每次拍屏前点击 **Start New Sequence**，下一次拍屏就会新开一个独立的 MPlay 窗口。

![Start New Sequence 按钮](../../media/a734156ca95acd.png)

*点击 Start New Sequence 防止新拍屏写入当前窗口*

<a name="s-3c80c7d16"></a>

#### 方法二：Disconnect

点击 MPlay 窗口中的 **Disconnect** 按钮将其与 Houdini 断开连接。此后该窗口内容将被锁定不再刷新，下次拍屏时会自动启动新的 MPlay 窗口。

![Disconnect 按钮](../../media/37726a8cf5c9a6.png)

*断开连接后当前 MPlay 窗口不再接收新拍屏*

<a name="s-b75e5003c"></a>

#### 方法三：Flipbook Session Label

每个处于连接状态的 MPlay 都对应一个唯一的 Session。在 Flipbook 设置面板中指定不同的 **Session Label**，即可同时开启并定向刷新多个保持连接状态的 MPlay 窗口：

- 拍屏 A 设 `Session Label = 1` -> 打开窗口 1；
- 拍屏 B 设 `Session Label = 2` -> 打开窗口 2；
- 再次以 `Session Label = 1` 拍屏 -> 仅刷新窗口 1，窗口 2 保留不变。

> [!TIP]
> **多开 Houdini 防串窗技巧**：在 **Session Label** 的下拉菜单中选择按进程 PID 区分的预设表达式（通常为第一项），即可让多个 `untitled` 工程或同时打开的多个 `.hip` 实例各自拥有独立的 Flipbook 窗口，互不覆盖。

![Flipbook Session Label 下拉选项](../../media/96dcede9f3f776.png)

*通过 Session Label 预设表达式区分多开工程的拍屏窗口*

返回主章：[HDA数字资产、MPlay与常见问题](../10-HDA数字资产、MPlay与常见问题.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
