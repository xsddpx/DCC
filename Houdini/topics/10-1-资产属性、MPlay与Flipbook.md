[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# 资产属性、MPlay 与 Flipbook

[Asset Properties参数设置](#s-da7259e6d) · [Mplay-Image viewer interface](#s-cccd46158) · [Flipbook](#s-40f071988)

<a name="s-da7259e6d"></a>

## Asset Properties参数设置

三种方法进入资产编辑界面

- 菜单Asset-&gt;Edit asset properties
- 右键-底部Type Properties
- parameter齿轮-Edit Parameter interface

---

<a name="s-aa2c96dac"></a>

#### Basic

![Basic](../../media/1f50ab544c1677.png)

<a name="s-a975eea30"></a>

#### Parameters

- 此界面本质就是调用节点参数
  即使从左侧拉动float到中间，也是先添加float到节点参数面板，再调用此float参数
- 只能调用本节点或内部的参数
- name
  本parameter interface唯一的引用名
- label
  显示名，可以重复
- channels参数可以追溯引用路径

![Parameters](../../media/7beee6e39ce9b7.png)

<a name="s-260f7a8cd"></a>

#### Node

<a name="s-249f39739"></a>

#### Input/output

<a name="s-c47ae1537"></a>

#### Help

<a name="s-adac69379"></a>

#### Code

---

<a name="s-cccd46158"></a>

## Mplay-Image viewer interface

- MPlay 可以查看和保存图片（PNG\\EXR等）或序列，视频不行
- MPlay 可以监听来自 Houdini 的渲染和拍屏请求
- [https://www.sidefx.com/docs/houdini/ref/views/imgview.html](https://www.sidefx.com/docs/houdini/ref/views/imgview.html)
- [www.sidefx.com/docs/houdini/mplay/mplay_menus.html](https://www.sidefx.com/docs/houdini/mplay/mplay_menus.html)

---

<a name="s-153042ed9"></a>

#### 概述

- `Shift+LMB`拖拽激活区域（<strong>shift单击图像外部</strong>取消激活）
- `Ctrl + P`显示预览
- `D`显示选项
- `H`图像缩放至 100%
- `SHIFT+H`适配到视图
- `G`所选的起始位置以 100% 为中心
- `SHIFT+G`所选的起始位置为适合视口
- `Shift + R`适应像素范围
- `R`恢复像素范围
- `I`像素检查器
- `Ctrl + D`比较图像
- `Shift + [ ]`切换EXR通道切片Plane
- ` V  `链接Layout视口颜色校正和组件控件
- ` S  `链接Layout视口缩放或平移
- `F`窗口适合图像
- `CTRL+F`全屏
- `B`当前Layout视图最大化

<a name="s-e5badf90e"></a>

###### 合并

打开一个新序列，而不删除任何序列。

<a name="s-75a512114"></a>

###### 前置序列

加载序列并将其插入到当前视口中序列的第一帧之前。

<a name="s-cdd536394"></a>

###### 附加序列

加载序列并将其插入到当前视口中序列的最后一帧之后。

![附加序列](../../media/cb83797e85c03d.png)

![附加序列](../../media/c98d5a387afa26.png)
Disconnect以后右侧按钮就不再存在

<a name="s-1609adcd3"></a>

###### 已断开连接

与胡迪尼断开连接，同时左图右侧按钮消失

<a name="s-94536875c"></a>

###### 监听渲染

MPlay 连接到 Houdini，当您单击 Houdini 中的  渲染图标时，将显示测试渲染。

<a name="s-209db9479"></a>

###### 监听Flipbooks

MPlay 连接到 Houdini，当您单击 Houdini 中的  翻页书图标时，将显示Flipbook

<a name="s-95dfa471c"></a>

###### 新序列

清除先前渲染的帧。从 Houdini 渲染的下一帧将是第 1 帧。

<a name="s-7e157ca24"></a>

###### 停止当前渲染

停止当前显示在视口中的活动渲染。如果还有其他渲染，则不受影响。

<a name="s-9001b21be"></a>

###### 停止所有渲染

停止所有活动渲染。

<a name="s-28fb7cedb"></a>

###### 断开

与胡迪尼断开连接。此 MPlay 将不再显示来自 Houdini 的渲染或翻页书。

<a name="s-972ad8d8a"></a>

###### Layout

在合成查看器的主工具栏上，使用“布局”菜单选择视口的列数和行数（例如“2×2”）。

如果没有足够的源来填充视口，Houdini 将不会显示某些行或列。要显示所有视口，无论它们是否为空白，请关闭布局弹出菜单底部的“隐藏空白视口”选项。

<a name="s-e0a598493"></a>

###### 设置背景图像

> Tip  在查看器中使用背景图像来<strong>帮助判断不透明度</strong>。

1. 在右侧工具栏上，单击  显示选项按钮以打开“显示选项”窗口。
2. 使用“背景”选项卡上的控件加载背景图像。透明度将自动启用，双缓冲也将自动启用（以避免闪烁）。
3. 要关闭背景图像，请打开显示栏并关闭  背景图像按钮，或再次打开显示选项并清除文件名。

<a name="s-f960b8148"></a>

#### 图像查看器工具栏

<a name="s-7ab2f4605"></a>

##### 主工具栏

- ![view_image](../../media/02f55491603fd2.svg)![view_timeline](../../media/608f66cb273b45.svg)![view_histogram](../../media/341fb791c932bf.svg)将查看器设置为  图像、  时间线或  图形模式。
- ![主工具栏](../../media/8551ab9657bc02.png)EXR的通道切片称作Plane
- ![zoom_in](../../media/ac2ffe4afc0627.svg)![zoom_out](../../media/04c74eded24217.svg)放大/缩小一级 (2x)。
- ![home](../../media/6ff9255445dd34.svg)将图像缩放至 100%。按住 ⇧ Shift 并单击以缩放以适合。
- ![fit_to_window](../../media/1555fb63444b46.svg)图像会自动适合视口。如果平移图像，此功能会自动关闭。
- ![display_applyto_current](../../media/1d7367c7d38043.svg) / ![display_applyto_all](../../media/3f45bb9bb02a0f.svg)链接视口颜色校正和组件控件
- ![viewport_linkscrolling](../../media/8a13bd90d2712e.svg)链接视口缩放或平移

<a name="s-3d8c9818d"></a>

##### 显示工具栏

![显示工具栏](../../media/172634dd0a2bb7.png)打开“显示选项”窗口。再次单击可隐藏窗口。

![显示工具栏](../../media/d40b8717caf135.png)关闭此选项可禁用视口更新（视口将显示黑色）。用它来加速复杂的操作。

![view_labels](../../media/9f942f07aba068.svg)在视口的左上角显示信息。

![显示工具栏](../../media/bfd2d70aa0e820.png)显示所有句柄。

![view_guides](../../media/020a35d1368c48.svg)显示色域和图像边框轮廓。

![view_preview](../../media/c20eff19f0bf45.svg)在左下角显示整个图像的小预览。在 MPlay 中，您可以在此预览中单击 LMB 以平移到该位置，然后拖动 MMB 以选择查看区域。

![view_rulers](../../media/333220ca65cbfc.svg)在查看器边缘显示标尺，以便您判断尺寸和距离。

![view_alpha](../../media/b1e3eaa71c14b6.svg)启用后，显示图像的 Alpha 透明度。与背景图像结合使用时最有用。

![view_bgimage](../../media/469914e109bb80.svg)启用后，显示当前帧后面的图像。仅当透明度打开时可见。在显示选项窗口的背景选项卡上设置背景图像。

![view_aspectratio](../../media/fd60ffb5501e73.svg)缩放时保持原始像素长宽比。

![zoom_in](../../media/ac2ffe4afc0627.svg)切换放大窗口，该窗口显示鼠标光标下方的区域放大 10 倍，并包含检查和 HSV 信息。

<a name="s-9dc596fa1"></a>

##### 校正工具栏

校正工具栏包含图像组件和颜色控件。

![components_red](../../media/192fe4545c8af4.svg)![components_green](../../media/7d35b7d53b0a05.svg)![components_blue](../../media/e166232be205e0.svg)![components_alpha](../../media/d691d6ea0fbfd3.svg)

这五个按钮控制要显示的颜色平面。第一个图标显示所有平面（红色、绿色、蓝色、Alpha/分量 4）。接下来的四个打开或关闭各个平面。

Alpha/Component 4 按钮将显示第四个分量平面（如果存在），否则显示 Alpha 通道。

这些按钮的默认热键为 ~ 、 1 、 2 、 3 和 4 。

![校正工具栏](../../media/4e57a3d575f5dc.png)![校正工具栏](../../media/52553fddd849e8.png)菜单按钮，在亮度/对比度控制和黑/白点之间切换。按 R 将所有色彩校正控件重置为其默认值。

![brightness](../../media/86a4cbb02fe59b.svg)单击亮度按钮将亮度重置为 1。在数字字段中输入亮度值，或单击字段中的 MMB 以显示滑块。当亮度不为 1 时，该字段变为黄色。

![contrast](../../media/38e6a4c97017de.svg)单击对比度按钮将对比度重置为 1。在数字字段中输入对比度值，或单击字段中的 MMB 以显示滑块。当对比度不为 1 时，该字段变为黄色。

![bright_shift](../../media/335f3c316f3464.svg)该值被添加到所有像素，有效地向上或向下移动整个图像的亮度。这对于查看图像的强度“切片”非常有用。

![blackpoint](../../media/57d332f1604b29.svg)图像的黑点，通常为 0。这应用于任何图像特定的白点和黑点之后，因此无论图像数据格式如何，0 始终是黑色，1 始终是白色。

![whitepoint](../../media/b77f44d0683c7a.svg)图像的白点，通常为 1。这应用于任何特定于图像的白点和黑点之后，因此无论图像数据格式如何，0 始终为黑色，1 始终为白色。

![gamma](../../media/79e9f482270d53.svg)单击伽玛按钮可将对比度重置为显示选项窗口中设置的默认值。在伽玛数字字段中输入一个值，或单击字段中的 MMB 以显示滑块。当伽玛值未处于默认伽玛值设置时，该字段将变为黄色。

![adaptpixelrange](../../media/2db65b23e4b1f9.svg)调整黑点和白点以适合当前图像的最小和最大像素值。

<a name="s-b6aad0bbd"></a>

#### 在图像查看器中分析图像问题

图像查看器有多种方法来调试常见图像问题，例如量化和剪切。

<a name="s-a906897b1"></a>

##### 检查颜色范围

您可能希望查看图像某个区域的更多细节，例如阴影或高光。

在控制工具栏中，按亮度/对比度控件旁边的圆形箭头按钮。这将切换到备用黑/白点控件。

对于阴影，将黑色保留为 0，并将白色更改为较小的数字，例如 0.1 或 0.2。您应该能够更详细地查看阴影渐变。白点以上的所有颜色都将显示为白色。

对于高光，将白色保留为 1，并将黑色点更改为 0.9 左右。

对于 HDR 图像，您可能需要将黑白点数设置为高于 1。检查范围的最简单方法是单击控制工具栏最右侧的“调整像素范围”按钮![adaptpixelrange](../../media/2db65b23e4b1f9.svg)。这会将黑/白点扩展到图像中的最小值和最大值。从那里，您可以使用黑/白点控件缩小颜色范围。

<a name="s-49a600f7c"></a>

##### 检查单个像素

在查看器中右键单击并打开“检查”，或按 I 启用浮动检查框。当您将指针移到视图上时，该框会显示有关光标下方内容的详细信息。

<a name="s-30189189f"></a>

##### 直方图

使用图像查看器的图形视图查看像素值的直方图。

---

<a name="s-40f071988"></a>

## Flipbook

- [https://zhuanlan.zhihu.com/p/516310101?utm_id=0 - 知乎专栏](https://zhuanlan.zhihu.com/p/516310101?utm_id=0)
- [Creating a flipbook animation](https://www.sidefx.com/docs/houdini/render/flipbook.html)
- [Flipbook animation previews and blocking](https://www.sidefx.com/docs/houdini/anim/flipbook.html)
- [MPlay menus](https://www.sidefx.com/docs/houdini/mplay/mplay_menus.html#render-menu)
- 在MPlay中，按 ⎋ Esc 或单击菜单栏中的停止渲染按钮。

![Flipbook](../../media/b9ec6cff7b15ce.png)

---

MPlay的FLIPBOOK和图片查看功能对比

<a name="s-2e878437b"></a>

### FLIPBook覆盖问题

默认flipbook只会占用同一个Mplay窗口，新的拍屏（flipbook）会覆盖掉上一次的拍屏。

如果不想让上一次的拍屏被覆盖，有三种方法

<a name="s-40dd00d1b"></a>

#### Start new sequence

- 默认情况下，从 Houdini 渲染的新帧会附加到当前序列中。
- 每次拍屏之前点一下这个，下次就会新开一个Mplay窗口进行拍屏

![Start new sequence](../../media/a734156ca95acd.png)

<a name="s-3c80c7d16"></a>

#### D<strong>isconnect</strong>

点击Mplay窗口上的这个按钮，此窗口就不会再被更新。再次拍屏时，会重新开启一个新的Mplay窗口。

![Disconnect](../../media/37726a8cf5c9a6.png)

<a name="s-b75e5003c"></a>

#### Flipbook S<strong>ession Label</strong>

<strong>每个连接状态下的Mplay含有一个unique session。设置不同的session，将开启多个Mplay窗口。和disconnect不同的是，窗口状态是“connected”的，可以再次被设置了相同session label的拍屏刷新。比如：</strong>

<strong>拍屏 1 设置 session 为 1， 打开新窗口1</strong>

<strong>拍屏 2 设置 session 为 2， 打开新窗口2</strong>

<strong>拍屏 3 设置 session 为 1，将会刷新窗口1，拍屏1被覆盖</strong>

<strong>或者设置session为2，将会刷新窗口2，拍屏2被覆盖</strong>

<strong>或者设置session为3，将会打开新窗口3，拍屏1和2不受影响</strong>

<strong>session 一个实用用法是给多开的houdini的flipbook设置不同的session label，这样不同的houdini文件的拍屏不会互相影响。显然sidefx也考虑到了这一点，在session label的下拉选项里有可选的表达式，我一般选择第一个，根据pid来区分，这样两个untitled文件或者同一hip文件被同时打开多次 的拍屏也可以做到互不相干。</strong>

![Flipbook Session Label](../../media/96dcede9f3f776.png)

返回主章　[HDA数字资产、MPlay与常见问题](../10-HDA数字资产、MPlay与常见问题.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
