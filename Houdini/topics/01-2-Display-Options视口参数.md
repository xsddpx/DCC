[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Display Options 视口参数

<a name="s-0f5f32302"></a>

## Display Options (3D viewer)

[显示选项 （3D 查看器） --- Display Options (3D viewer) (sidefx.com)](https://www.sidefx.com/docs/houdini/ref/windows/displayopts_3d.html#:~:text=Current%20Model%20Geometry.%20Display%20options%20for%20the%20selected)

[Viewing the scene (sidefx.com)](https://www.sidefx.com/docs/houdini/basics/view.html)

---

要打开 Display Options 窗口，请将鼠标悬停在视区上时按 D 。

当窗口底部的 Apply operations to all split views 复选框处于启用状态（默认）时，此窗口中的所有更改都将应用于所有拆分视口。

如果您只想在一个视区中更改其他显示选项，请将指针移动到其中一个分割视图上，然后按 N 以使其“活动”（视图的菜单以黄色绘制）。然后打开显示选项窗口并关闭 Apply operations to all split views before make 进行更改。

使用分割视图时，进行特定于视口的更改的最简单方法是使用视口右上角的视口选项菜单。该菜单包含您可能想要更改的大多数与视口相关的设置，例如着色模式。

![Display Options (3D viewer)](../../media/b5745389a95fb6.png)

<a name="s-4abac91de"></a>

#### Markers tab  标记选项卡

![Markers tab  标记选项卡](../../media/480eb6cbfddb45.png)

<a name="s-34b94b010"></a>

###### Set display options for  设置显示选项

- <strong>Scene Geometry</strong>  场景几何体， obj级别下的显示
- <strong>Selected Scene Geometry</strong>  所选场景几何体，obj级别下所选择的显示
- &#8203;

  <strong>Ghost Scene Geometry</strong>当您处于<strong>几何体级别（在 Geometry 对象内）</strong>时，您可以选择将其他对象显示为“重影”（半透明）。这将显示这些重影对象的显示选项。

  ![Set display options for  设置显示选项](../../media/aae42938bce000.png)
  ghost display
- <strong>Display Model Geometry</strong>  显示模型几何体，在几何体级别[^n401-1]，使用 display 标志显示节点输出的选项。
- <strong>Current Model Geometry</strong>  当前模型几何体

  选定几何节点输出的显示选项。在几何体级别[^n401-2]，当您选择没有显示标志的节点时，视图将显示所选节点的输出 （默认情况下，作为线框） 以及网络的输出。这样，您就可以编辑节点并在视图中查看效果。
- <strong>Template Model Geometry</strong>  模板模型几何

  “模板化”几何体的显示选项。您可以在几何体节点上设置 template 标志，以使节点的输出在几何体级别与显示几何体一起可见。

<a name="s-1d4d43cc6"></a>

###### Use

允许您将其他类别的标记设置用于当前类别。要手动设置当前类别的选项，请选择“Unique settings”（唯一设置）。

<a name="s-eeed601de"></a>

###### Link Toolbar  链接工具栏

启用此选项后，显示工具栏（位于视区右侧）上的控件将影响当前类别的设置。

例如，如果您正在编辑“Ghost scene geometry”标记，并且打开了 Link 工具栏，则单击工具栏上的  Display Point Numbers 按钮将打开或关闭 Fhost 场景几何体的点编号。如果关闭 Link 工具栏，则幻影场景几何体将始终使用显示选项中的“Point numbers”设置，而忽略工具栏按钮。

<a name="s-45a5929ba"></a>

##### Marker type visibility menu 标记类型可见性菜单

大多数标记类型在标签右侧都有一个小的可见性图标菜单，允许您为标记类型指定不同的可见性级别。这对于减少视区中的混乱非常有用。单击该图标可显示可见性级别的菜单：

- Always visible    在所有可见零部件上显示标记。
- Only selected components  仅显示选定组件 （点、基本体、顶点） 上的标记。
- Area around pointer  仅显示鼠标指针附近的标记。
- Under pointer only  仅显示鼠标指针下组件 （点、基元、顶点） 上的标记。

<a name="s-f1fbc6547"></a>

##### Points  点

Normals  将点法线方向绘制为从点位置开始的一条小线。您可以使用 Normal scale 选项更改线条长度 参考线 选项卡。如果某个点没有法线属性，Houdini 会以较暗的颜色绘制生成的法线（由视口和 Mantra 使用）。

UV coords  在点位置旁边绘制每个点的 UV 纹理坐标。

XYZ coords  在点位置旁边绘制每个点的 3D 坐标。为每个点绘制三个十进制数字可能会很快使屏幕变得混乱，因此您可能需要为此选项使用可见性菜单。

Trails  从当前点位置绘制一条拖尾线，回到上一帧中的位置。此信息取自点的 v （velocity） 向量属性。您可以使用 Guides（参考线）选项卡上的 Vector scale （向量缩放） 选项缩放轨迹长度。

Coincident  一致	当屏幕上的多个点重叠时，绘制重叠点的数量（例如，如果三个点重叠，则绘制 3）,这是在屏幕空间中，因此当您查看的几何体占据大量查看器时，它最有用。如果几何体很小/很远，你会得到很多无用的重叠读数。不要为场景中的所有几何体启用此选项。它最适合于显示几何体，或仅适用于所选几何体。

<a name="s-0a0f1f705"></a>

##### Primitives  原

“基本体”是多边形面、曲线和 NURBS 曲面（以及更奇特的类型，如变形球、基本体形状和群体代理）。

Hulls  船体	绘制表示 NURBS、Bezier 曲面、曲线和元球限制的线条。当屏幕中大量此类几何体时，显示外壳代替实际几何体可能很有用，以减少混乱并加快显示速度。

Breakpoints  断点 在 NURBS 和 Bezier 曲线/曲面上绘制编辑点。

Profile curves  在 NURBS 曲面上绘制轮廓（修剪）曲线。

Profile numbers  在轮廓 （修剪） 曲线的起点旁边绘制轮廓曲线编号。剖面曲线编号从 0 开始。

Tint Backfaces  着色背面 对背面多边形进行着色，以便于将它们与正面多边形区分开来。

<a name="s-4c243576a"></a>

##### Vertices  顶点

Markers  标记

Draw small boxes showing the vertex locations. Draws the vertices slightly offset inward on the polygon face so you can tell the vertices apart from each other and the point. Unselected vertices are hollow, and selected vertices are filled. 绘制显示顶点位置的小框。在多边形面上绘制略微向内偏移的顶点，以便您可以区分顶点彼此和点。未选定的顶点是空心的，而选定的顶点是填充的。

Numbers  数字

Draw the vertex number next to the vertex location. Draws numbers for vertices of different polygons in slightly different shades, to make them easier to tell apart. 在顶点位置旁边绘制顶点编号。为不同多边形的顶点绘制数字，其阴影略有不同，以便于区分。

Normals  法线

Draw the vertex normal direction (if the vertex has a normal attribute) as a small line from the vertex marker’s location. Draws normals for vertices of different polygons in slightly different shades, to make them easier to tell apart. You can change the line length using the <strong>Normal scale</strong> option on the <strong>Guides</strong> tab. 将顶点法线方向（如果顶点具有法线属性）绘制为从顶点标记位置开始的一条小线。为不同多边形的顶点绘制法线，使其阴影略有不同，以便于区分。您可以使用 Normal scale 选项更改线条长度 参考线 选项卡。

UV coords  UV 坐标

Draw each vertex’s UV texture coordinates next to the vertex marker location. 在顶点标记位置旁边绘制每个顶点的 UV 纹理坐标。

UV Backfaces  UV 背面

In UV viewports, change the fill color of back-facing polygons to make it easy to tell them apart from front-facing polygons. 在 UV 视口中，更改背面多边形的填充颜色，以便于将它们与正面多边形区分开来。

UV Overlap  UV 重叠

In UV viewports, change the fill color of regions where multiple primitives overlap. 在 UV 视口中，更改多个基本体重叠的区域的填充颜色。

<a name="s-f703b1316"></a>

##### Draw  画

此列中的选项控制 Houdini 在当前类别中绘制几何图形的方式。

<strong>Draw  画</strong>

当前类别中曲面的着色模式。例如，可以将场景几何体绘制为平滑着色，将模板化几何体绘制为线框。

<strong>Lock Shading Mode（锁定着色模式）</strong>

忽略当前类别中曲面的视口着色模式控件。

例如，默认情况下，对于模板化几何体，此选项处于启用状态，因此（例如）在着色和线框之间更改视口着色模式不会更改模板化几何体的外观。

<strong>Ghosted  重影</strong>

绘制具有灰色、不太突出外观的曲线/曲面。

<strong>Faded  褪色</strong>

忽略曲线/曲面上的任何颜色 （Cd 属性） 或任何纹理。使用默认线框颜色和默认材质。这通常用于 “模板化” 几何体。您可以在 Material （材质） 选项卡上更改默认值。

<strong>Draw as X-Ray  绘制为 X 射线</strong>

显示隐藏在其他曲面后面的任何几何体的线框。

<strong>Allow Lighting  允许照明</strong>

允许照明影响当前类别中几何体的外观。这将覆盖视口的照明设置。

<a name="s-0d079c368"></a>

##### Boundaries  边界

3D Boundaries  3D 边界

显示网格的边界 （非共享边）。

- Off  关闭

  不要高亮显示开放边缘。
- All Views  所有视图

  高亮显示所有视口类型中的开放边。
- 3D View Only  仅 3D 视图

  在 3D 视口中绘制开放边。
- UV View Only  仅 UV 视图

  在 UV 视口中绘制开放边。

UV Boundaries  UV 边界

显示网格上 UV 纹理坐标的边界（UV 孤岛边）。

- Off  关闭

  不要高亮显示 UV 岛状区域的边缘。
- All Views  所有视图

  在所有视口类型中高亮显示 UV 孤岛的边。
- 3D View Only  仅 3D 视图

  在 3D 视口中绘制 UV 岛的边缘。
- UV View Only  仅 UV 视图

  在 UV 视口中绘制 UV 岛状区的边。

Note 注意

启用 3D 或 UV 边界需要 Houdini 对场景中的几何体进行额外处理。它应该很快翻滚，但可能会减慢动画播放速度。

<a name="s-72d367e67"></a>

##### UV Display  UV 显示

- UV Attribute  UV 属性

  用于 UV 边界和 UV 贴图可视化的几何属性的名称。
- Show UV Map  显示 UV 贴图

  启用后，使用此纹理贴图可视化 UV。这只会影响具有 UV 属性且没有材质分配的几何体（尽管关闭材质将删除分配，并允许看到此纹理可视化）。
- UV Map Scale  UV 贴图比例

  使用 UV Map 可视化 UV 时，按此值缩放 UV 坐标。这不会影响纹理材质。
- Auto Detect UV Attribute Type 自动检测 UV 属性类型

  在 UV 纹理编辑器视口中自动检测属性类型。
- UV Viewport Attribute Type UV 视口属性类型（UV Viewport Attribute Type）

  禁用“自动检测属性类型”（Auto Detect Attribute Type）时 UV 视口的属性类型。

<a name="s-ab9cf3d6b"></a>

#### Render Tab  “渲染”选项卡

<strong>render （渲染） 选项卡仅在查看 LOP 时显示</strong>。您可以在此处找到当前渲染器的设置。每个 Hydra 渲染器都有自己的设置列表。

Crop Render images to Camera Aspect 将渲染图像裁剪到摄像机纵横比

When looking through a camera in LOPs, render delegates can render to the full viewport area or only the area within the camera frustum. If enabled, a fixed resolution applied to the image so that panning and zooming in 2D does not change it or restart the render. 在 LOP 中通过摄像机查看时，渲染代理可以渲染到整个视口区域或仅渲染到摄像机视锥体内的区域。如果启用，则对图像应用固定分辨率，以便在 2D 中平移和缩放不会更改图像或重新启动渲染。

Revert to Renderer Defaults 还原为渲染器默认值

Reset all the renderer settings above to their default values. 将上述所有渲染器设置重置为其默认值。

Image Resolution  图像分辨率

Specify what determines the image resolution when required by <strong>Crop Render Images to Camera Aspect</strong> or the <strong>Image</strong> viewport. Viewport Size 指定 Crop Render Images to Camera Aspect 或 Image 视区需要时确定图像分辨率的内容。视口大小

Resolution of the camera frustum area within the viewport. 视区中摄像机视锥体区域的分辨率。

Render Settings Prim  渲染设置图元

Take the resolution from the current <strong>Render Settings Primitive</strong>. If there isn’t a current primitive, use the <strong>Viewport Size</strong> instead. 从当前 Render Settings Primitive 中获取分辨率。如果没有当前基本体，请改用 Viewport Size （视区大小）。

Fixed Size  固定大小

Specify a resolution in the next parameter. This can only be used in the <strong>Image</strong> viewport. 在下一个参数中指定分辨率。这只能在 Image 视区中使用。

The resolution from any of these sources can then be scaled down by fractions, from full resolution to 1/16. 然后，这些来源中的任何一个的分辨率都可以按分数缩小，从全分辨率到 1/16。

The <strong>Image</strong> viewport displays the renderer output in much the same way as <strong>MPlay</strong> or the <strong>Render View</strong> - as a 2D image with specific resolution. You can zoom in to inspect individual pixels and select an area of interest to speed up rendering (LMB drag in the view state). 3D navigation is not available in this viewport mode, so viewing through cameras is recommended. All 3D handles, guides, grids, and selections are also not displayed for a clear view of the image. Image （图像） 视口以与 MPlay 或 Render View （渲染视图） 大致相同的方式显示渲染器输出 - 作为具有特定分辨率的 2D 图像。你可以放大以检查单个像素，并选择感兴趣的区域以加快渲染速度（LMB 在视图状态中拖动）。3D 导航在此视口模式下不可用，因此建议通过摄像机查看。也不会显示所有 3D 手柄、参考线、网格和选区，以便清晰地查看图像。

<a name="s-974b19632"></a>

#### Guides Tab  Guides 选项卡

![Guides Tab  Guides 选项卡](../../media/c9b5f0cb456191.png)

- Floating gnomon  在视图的左下角绘制一个 Gnomon，显示世界坐标轴的当前方向。
- Origin gnomon 在世界空间原点 （0,0,0） 处绘制一个 Gnomon。（另请参阅如何显示对象的原点/轴。
- Particle gnomon  在每个粒子系统的原点绘制一个小的 Gnomon。如果粒子系统的 Display Particle Axes 选项处于启用状态，并且粒子具有质心属性 （com），则将显示质心。
- View pivot  在世界空间位置绘制一个指示器，当翻滚时视图会围绕该位置旋转。
- Group and attribute list  在查看器的右上角显示组列表。
- Video safe areas  绘制矩形，显示图片和标题的视频“安全区域”。
- Field guides  在视图顶部绘制传统的单元格动画网格叠加层。这样可以更轻松地通过眼睛对齐元素并在帧之间找到参考点。
- Camera view mask  绘制当前摄像机的视图遮罩和叠加层。

  摄像机上用于控制显示遮罩的参数设置为 1.85 纵横比，默认情况下处于隐藏状态。要显示它们，请使用参数编辑器齿轮菜单中的 Edit rendering parameters（编辑渲染参数），然后添加 For rendering ▸ Viewport ▸ View Mask（用于渲染）▸ Viewport ▸ View Mask（视图遮罩）属性。
- XZ, XY, and YZ Reference Planes 绘制一个 20×20 参考网格，该网格以 XZ、XY 和/或 YZ 平面中的原点为中心。
- Node guides  绘制由某些节点创建的“导向几何体”以指示不可见的信息（例如，风向）。
- Node handles  显示交互手柄创建了一些节点（例如，相机手柄）。
- Follow selection mask  自动显示组件以供选择。例如，当此选项处于启用状态并且您转到选择点时，视区将自动显示点标记。
- IK Critical zone  绘制骨骼的 IK 关键区域参考线。
- Object names  在每个对象（例如，lamp）的局部原点绘制节点名称。
- Object paths  在每个对象的本地原点绘制每个对象的完整路径（例如，/obj/subnet1/lamp）。
- Displayed nodes  绘制对象的显示几何图形。
- Current geometry  绘制所选几何图形节点中包含的几何图形（当它与显示节点不同时）。
- Template Geometry  绘制模板化几何图形。
- Selectable templates  在启用可选模板标志的情况下绘制节点。

<a name="s-3614bceed"></a>

##### Additional information  其他信息：

- Draw Time  绘制时间

  在查看器的一角绘制计时信息（每秒帧数 （FPS）、绘制时间和经过时间）。这对于测试场景性能非常有用。在比较播放时间时，您应该使用 FPS 作为动画速度和运行时间的参考。FPS 显示限制为最大 120，以避免显示极高和误导性的值。
- Render Time  渲染时间

  显示当前渲染器报告的渲染时间和进度。仅在 LOP 中受支持。
- Render Stats  渲染统计数据

  显示当前渲染器报告的渲染统计信息，如 usd_renderers.py 中所指定。仅在 LOP 中受支持。
- Geometry information  几何信息

  在查看器的右下角绘制有关当前场景/模型的信息（例如，多边形总数和所选多边形的数量）。

<a name="s-d5122af69"></a>

##### Selection  选择

- Object Selection  对象选择

  使用高亮显示的线框或轮廓绘制选定对象。如果关闭此选项，则选定对象的外观将与未选定对象完全相同。这仅适用于对象级选择。
  - Wire over Shaded  着色上的线

    在所选对象上绘制彩色线框。
  - Outline  大纲

    在所选对象周围绘制轮廓。
- Fill Selections  填充选区

  使用高亮颜色填充所选零部件。例如，选定的面将填充选择颜色。禁用此选项后，Houdini 仅高亮显示线框，从而允许您查看选定面的着色/纹理。此设置会影响所有线缆模式：Wireframe Ghost、Hidden Line Invisible、Hidden Line Ghost、Flat Wire Shaded 和 Smooth Wire Shaded。Pure Wireframe 不受此设置的影响，因为它不显示面，也不显示 Flat Shaded 或 Smooth Shaded，这两者都始终填充面。这仅在查看 SOP 时可用。
- Closure Selections  Closure 选择

  以辅助高亮颜色绘制所选组件“属于”的基元。这对于 NURBS 和 Bezier 曲面可能很有用，因为在这种曲面中，空间中的控制点属于哪个曲面可能不清楚。这仅在查看 SOP 时可用。
  - Hide  不要高亮显示所选组件所属的基元。
  - Hull Geometry Only 仅高亮显示具有选定控制点/外壳线的 NURBS 和 Bezier 曲面。这是默认设置。
  - Show  高亮显示所选组件所属的基元。例如，选择一个多边形点将使用辅助高光绘制共享该点的面。
  - Display style  通过使用纯色填充对所选 LOP 基元进行着色或在它们周围绘制轮廓来指示所选的 LOP 基元。这仅在查看 LOP 时可用。

<a name="s-d45e38ca0"></a>

##### Guide sizes  导轨尺寸

- Auto DPI Scale  自动 DPI 缩放

  根据显示器报告的 DPI 自动缩放所有参考线大小。您可以关闭此选项以手动缩放所有参考线大小（这不会影响参考线字体大小）。
- Scale Normal缩放法线标记的长度。
- Scale Vectors  缩放矢量方向标记 （如速度轨迹） 的长度。
- Point marker size  缩放位置“点”标记（如点）的大小。
- Origin Gnomon size  缩放在世界原点处绘制的 Gnomon 的大小。您可以使用此选项卡上的 Origin gnomon 复选框将其完全关闭。
- Floating Gnomon size  缩放在视图左下角绘制的 Gnomon 的大小。您可以使用此选项卡上的 Floating gnomon 复选框将其完全关闭。
- Guide font  在视图中绘制的标记文本的相对大小，例如点编号。
- Handle highlight  控制鼠标指针位于手柄上时高亮显示的量。“Off” 不会突出显示。“小”在鼠标悬停时使手柄变亮。当鼠标悬停在手柄上时，“Normal” 会在手柄周围绘制一个突出的发光。
- Offset vertex markers  顶点标记和法线嵌入到多边形中，因此当它们是无缝网格的一部分时，可以独立选择它们。禁用后，标记和法线将放置在实际顶点处，可能会重叠。

<a name="s-d17ed45ef"></a>

#### Visualize tab

此选项卡允许您排列和保存常用可视化工具。此对话框的顶部显示常用的可视化工具，底部可以看到场景可视化工具。您可以在每个部分添加或删除可视化工具。您还可以在两个部分之间拖放可视化工具，或在每个部分内重新排列它们。单击 Save As Default 会将常用可视化工具的排列保存为默认常用可视化工具，该可视化工具将在所有场景文件中可用。

虽然此对话框允许您添加、删除、激活和停用常用可视化工具和场景可视化工具，但它主要用于查看和保存常用可视化工具列表。特别是，它不会显示您的 Per-Node 可视化工具。可视化工具菜单（可通过  视区右侧的  图标访问）是访问与场景相关的所有可视化工具的推荐方法。

<a name="s-f12ca0428"></a>

#### Geometry tab  “几何图形”选项卡

![Geometry tab  “几何图形”选项卡](../../media/918e9a3b15fe46.png)

<a name="s-d58c843e7"></a>

##### Tessellation  棋盘形布置

Level of Detail  增加或减少metaballs、NURBS 和 Bezier 曲面的显示分辨率。

Polygon Convexing  通过将凹面分割为三角形来修复凹面，以便它们看起来正确的形状。有两个选项可用于确定何时重做凸面：

- Fast  仅在完全拓扑更改时重做凸。忽略对点位置 （P） 的更改。
- Accurate  在完全拓扑和点属性更改时重做凸面。

Subdivision Polygon Limit 细分多边形限制（Subdivision Polygon Limit）

为该对象启用细分时，细分可以生成的最大多边形计数。如果超过，请尝试向下划分下一个级别，直到生成的多边形计数可接受，这可能根本不是细分。这以数百万个多边形表示。增加此限制可能会导致细分对象的更新时间非常长，绘制时间也较长。

<a name="s-16bcba468"></a>

##### Volumes  卷

- Volume Quality  控制查看器中体积的显示质量。
  - Very Low  沿一个轴将体积绘制为平行切片。这是最快的选项，但当体积在视图中旋转时，会产生视觉弹出。重叠的卷将产生视觉伪影。
  - Low  将体积绘制为平行于视口的切片。这是最快的视图对齐方法，可用于以交互方式处理数十个卷。重叠的体积将正确渲染。
  - Normal  将体积绘制为平行于视口的切片，具有比 “Low” 选项更紧密的切片。平衡质量和性能。
  - High  将体积绘制为平行于视口的切片，其切片的间距甚至比 “Normal” 选项更紧密。最慢但质量最好的选项。向体积采样添加一些随机变化，以分解切片和 3D 纹理采样。

  启用 HDR 渲染 将消除体积中的任何条带伪影。
- Volume Filtering  音量筛选

  控制在绘制雾体积时视口如何插值体积值。
  - Off  视区仅使用三线性插值。这是最快的绘制速度，但低分辨率体积在视口中可能会显示为块状。
  - Non-Interactive  交互时，将使用高阶集成。此模式在翻滚、移动手柄或播放时间轴时回退到三线性。
  - On  视口仅使用高阶 B 样条曲线插值。这是最慢、质量最高的选项。
- Ambient Occlusion  环境光遮蔽

  来自环境光源的雾体积的自阴影强度。此默认值将被 volvis_ambientshadows detail 属性覆盖。请注意，默认前照灯被雾体积视为环境光源。

<a name="s-e16d04d7a"></a>

##### Wireframe  线框

Wire Width  线宽

线框线的粗细 （以像素为单位）。可用值的范围取决于 OpenGL 驱动程序。

Wire Blend

“着色线框”模式下线框的不透明度，从 0（透明）到 1（不透明）。您可能希望将其调低，以保持表面颜色/纹理在密集线框下可见。

Interior Wire Alpha  内部线 Alpha

The visibility of “interior” wireframes (such as inside tetrahedrons), from 0 (not visible) to 1 (drawn the same as exterior wireframe). “内部”线框 （例如内部四面体） 的可见性，从 0 （不可见） 到 1 （与外部线框绘制相同）。

Shade Open Curves  对开放曲线进行着色

Apply lighting to curves. This is useful when using curves to represent hair. 将光照应用于曲线。这在使用曲线表示头发时非常有用。

Select wireframe surfaces as if solid 选择线框曲面，就像实体一样

Lets you select surfaces in wireframe mode by clicking where the surface would be if it was drawn. 允许您通过单击绘制曲面时所在的位置来选择线框模式下的曲面。

Wire over packed geometry 在填充几何体上布线

Show polygon outlines on meshes in packed geometry when drawing a wire-over-shaded mode. Disabling this hides the outlines on packed geometry, making meshes appear as a single shape, which packed geometry technically is. 在绘制 wire-over-shaded 模式时，在紧缩几何体中的网格上显示多边形轮廓。禁用此选项将隐藏紧缩几何体上的轮廓，使网格显示为单个形状，而紧缩几何体在技术上就是这样。

<a name="s-65839c81c"></a>

##### Particles  粒子

Display particles  显示粒子

How Houdini draws particles and disconnected points. Houdini 如何绘制粒子和断开连接的点。

Point  点

Draw points as uniform dots, controlled by <strong>Point Size</strong> (in pixels). In this mode, close and far points are drawn at the same size. 将点绘制为均匀的点，由 Point Size （以像素为单位） 控制。在此模式下，近距离点和远点以相同的大小绘制。

Pixel  像素

Draw points as single pixels. This may be useful for very dense particle simulations. 将点绘制为单个像素。这对于非常密集的粒子模拟可能很有用。

Line  线

Draw particles as streaks. This only affects particles (disconnected points are drawn as dots). 将粒子绘制为条纹。这仅影响粒子（断开连接的点绘制为点）。

Disc  碟片

Draw particles as filled circles, with the radius controlled by <strong>Disc size</strong> (in world space units). In this mode, particles are drawn as actual geometry, so closer particles appear bigger than far particles. This only affects particles (disconnected points are drawn as dots). 将粒子绘制为实心圆，半径由 Disc size（圆盘大小）控制（以世界空间单位为单位）。在此模式下，粒子被绘制为实际几何体，因此较近的粒子看起来比较远的粒子大。这仅影响粒子（断开连接的点绘制为点）。

Lit Spheres  光照球体

Draw particles as spheres which are lit by the lights in the scene and respect material properties. 将粒子绘制为由场景中的灯光照亮的球体，并遵循材质属性。

Display Sprites  显示 Sprite

If particles have sprite attributes (see the [Sprite node](https://www.sidefx.com/docs/houdini/nodes/dop/popsprite.html "A POP node that sets the sprite display for particles.")), draw the sprite image at the particle location. 如果粒子具有 sprite 属性（请参阅 Sprite 节点），请在粒子位置绘制 sprite 图像。

Point Size  磅值

The size (in pixels) of particle and unconnected points, when <strong>Display particles</strong> is “Point”. 当 Display particles （显示粒子） 为 “Point” 时，粒子和未连接点的大小 （以像素为单位）。

Disc Size  光盘尺寸

The size (in Houdini units), of the filled circles, when <strong>Display particles</strong> is “Disc”. 当 Display particles （显示粒子） 为 “Disc” （圆盘） 时，实心圆的大小 （以 Houdini 单位为单位）。

Orient Discs/Sprites to N 将光盘/精灵定向到 N

When <strong>Display particles</strong> is “Disc” or “Sprite”, this orients the discs with the particle’s normal. If the particle doesn’t have a normal, it uses the particle’s velocity. 当 Display particles 为 “Disc” 或 “Sprite” 时，这将使光盘的方向与粒子的法线相符。如果粒子没有法线，则使用粒子的速度。

Sprite Texture Limit  Sprite 纹理限制

The minimum and maximum display size of a [sprite](https://www.sidefx.com/docs/houdini/nodes/pop/sprite.html) texture. Sprite 纹理的最小和最大显示大小。

<a name="s-353c479e4"></a>

##### Instancing  实例化

Point Instancing  点实例化

Use OpenGL point instancing to replace the points of [Instance objects](https://www.sidefx.com/docs/houdini/nodes/obj/instance.html "Instance Objects can instance other geometry, light, or even subnetworks of objects.") (and any other objects with the proper instancing properties) with the instanced geometry in the viewport. See [instancing](https://www.sidefx.com/docs/houdini/copy/instancing.html) for more information. 使用 OpenGL 点实例化将实例对象的点（以及具有适当实例化属性的任何其他对象）替换为视区中的实例化几何体。有关更多信息，请参阅 实例化 。

To increase viewport performance, you can lower the percentage of the total number of points that are replaced with referenced geometry. For example, setting it to `50` will only replace half the points with the instanced geometry. The other half will instance the <strong>Stand-in geometry</strong>. 要提高视口性能，可以降低替换为引用几何体的点总数的百分比。例如，将其设置为 50 只会将一半的点替换为实例化几何体。另一半将实例化 Stand-in 几何体。

Stand-In Geometry  替代几何体

What to draw for points that can’t be replaced with the referenced geometry (when the <strong>Point Instancing</strong> percentage is less than 100, or the number of points to instance exceeds the <strong>Instancing Limit</strong>). “Display off” draws nothing, “Location marker” draws a dot, and “Bounding box” draws the bounding box of the referenced geometry. 为无法替换为引用几何体的点绘制什么（当 Point Instancing 百分比小于 100 或要实例的点数超过 Instancing Limit 时）。“Display off” 不绘制任何内容，“Location marker” 绘制一个点，“Bounding box” 绘制引用几何体的边界框。

<a name="s-86ccb54c8"></a>

##### Normals & Tangents  法线和切线

Auto Generate Normals  自动生成法线

The type of normal to generate when no normals exist on the geometry. 当几何体上不存在法线时要生成的法线类型。

Point Normals  点法线

Normals are generated on points, which is fast but cannot visualize cusps on sharp edges (such as boxes). 法线是在点上生成的，这很快，但无法在锐边（如框）上可视化尖点。

Vertex Normals  顶点法线

Normals are generated on vertices which can visualize sharp edges. The surface will be smoothly shaded as long as the angle between two polygons is less than the cusp angle (below). Vertex normals are slower to generate and display than point normals. 法线是在可以显示锐边的顶点上生成的。只要两个多边形之间的角度小于尖锐角度（下图），表面就会平滑着色。顶点法线的生成和显示速度比点法线慢。

Cusp Angle

The angle, in degrees, at which the surface stops smoothly shading and instead creates a cusp. The angle is measured between neighboring polygons. This has no effect if <strong>Point Normals</strong> are auto-generated. 表面停止平滑着色并创建尖点的角度（以度为单位）。该角度是在相邻多边形之间测量的。如果自动生成 Point Normals，则这不起作用。

Vertex Normal Limit  顶点法线限制

The upper limit, in millions of polygons, where normal auto-generation will switch from <strong>Vertex Normals</strong> to <strong>Point Normals</strong>. Large models often take too long to generate vertex normals and display speed is affected as well. In this case, it is better to use a [Normal SOP](https://www.sidefx.com/docs/houdini/nodes/sop/normal.html "Computes surface normal attribute.") to generate vertex normals on the geometry if vertex normals are desired, rather than have the viewport continually recalculate them. 上限（以数百万个多边形为单位），其中法线自动生成将从 Vertex Normals 切换到 Point Normals。大型模型通常需要很长时间才能生成顶点法线，并且显示速度也会受到影响。在这种情况下，如果需要顶点法线，最好使用 Normal SOP 在几何体上生成顶点法线，而不是让视区不断重新计算它们。

Auto Generate Tangents  自动生成切线

If tangent-space normal maps are used in a material, the viewer requires that tangents are present. It can auto-generate them if they don’t exist in the geometry. The material may have artifacts if the tangents used to generate the tangent space normal map don’t match the tangents generated by the viewer method. 如果在材质中使用切线空间法线贴图，则查看器要求存在切线。如果几何体中不存在它们，它可以自动生成它们。如果用于生成切线空间法线贴图的切线与 viewer 方法生成的切线不匹配，则材质可能存在瑕疵。

MikkT  米克T

Uses the MikkT algorithm to generate a uniform tangent space. This is a good tangent space but is very slow to generate, especially if the geometry is deforming. 使用 MikkT 算法生成均匀的切线空间。这是一个很好的切线空间，但生成速度非常慢，尤其是在几何体变形时。

Fast  快

Uses a fast implementation taken from the Polyframe SOP (Two Edges). 使用从 Polyframe SOP （Two Edges） 获取的快速实现。

Disable  禁用

Don’t generate tangents. Disable normal mapping for tangent space normal maps. 不生成切线。禁用切线空间法线贴图的法线贴图。

<a name="s-bb210a2fc"></a>

#### Scene tab  Scene 选项卡

![Scene tab  Scene 选项卡](../../media/679c5538c885ca.png)

<a name="s-e72377d15"></a>

##### Scene  现场

- Antialiasing Samples  抗锯齿样本

  平滑视区中线条和多边形的边缘。增加此值会增加 Houdini 使用的帧缓冲内存量。如果您的显卡具有 4GB 或更大的 VRAM，请仅使用高于 2× 的模式。高于 16× 的模式明显变慢，并且质量回报递减，因此最好找到一个“足够好”的设置，而不是最大化此值。
- HDR Rendering  HDR 渲染

  生成更高质量的体积和透明度渲染。这将使 Houdini 使用的帧缓冲内存量增加一倍。启用此选项后，翻书将包含 HDR 图像。

  您可以将其与 LUT（在 Color Correction 部分）一起使用，以查看超白值。
- Enable X-Ray Drawing  启用 X 射线绘图

  当对象位于实体表面后面时，使用 X 射线标志（骨骼和 null）将对象绘制为线框。
- X-Ray Strength  X 射线强度

  控制 X 射线线框的强度。小于 1 的值将使线条变暗，大于 1 的值将使线条变宽。
- Enable Object Origins  启用对象原点

  标志在对象的对象原点处绘制轴点和枢轴点。

<a name="s-c19654d94"></a>

##### Information  信息

![Information  信息](../../media/b5745389a95fb6.png)

- Show Name  在视区的右上角显示视区选项菜单（以视区名称命名）。
- Name  视区的名称，例如 persp1 表示透视视区。
- Show Camera Name  Show Camera Name（显示摄像机名称）

  在视区的右上角显示摄像机选项菜单（标题为视图正在通过其的摄像机的名称）。如果视图未锁定到摄像机，则菜单标题为 “no cam”。
- Show State Status  显示状态状态

  显示有关当前状态的其他文本信息（如果有）。
- Show Status Badges  显示状态徽章

  在视区菜单旁边显示图标标记，以指示与用户相关的各种视区设置或状态。

<a name="s-d036ea3bd"></a>

##### Onion Skinning  洋葱皮

![Onion Skinning  洋葱皮](../../media/598e3ae35b5867.jpg)

- Allow Onion Skinning  允许洋葱皮

  如果设置了 Onion Skinning 参数，则使用绘图纸外观绘制几何对象。这是一个全局切换，用于快速禁用场景中的所有洋葱皮，而无需关闭每个单独对象的 Onion Skinning 参数。
- Frames Before  帧前（Frames Before）

  显示当前帧的动作发生之前，未来帧的多个皮肤。这些皮肤可以用色板着色，以区别于过去的帧。
- Frames After  帧后

  显示当前帧的动作发生后，过去帧的多个外观。这些皮肤可以用色样着色，以将它们与未来的帧区分开来。
- Frame Increment  帧增量

  皮肤之间的帧数。帧增量为 1 将显示紧密排列的帧，而较高的增量将跳过帧。帧增量较小时，快速动作更容易看到，而帧增量较大时，慢动作更容易看到。
- Skin Opacity  皮肤不透明度

  每个皮肤都可以使用透明度进行绘制，以便更容易地看到主几何体和其他皮肤。值为 1 时，皮肤不透明，值接近 0 时，皮肤更模糊。

<a name="s-1c2673114"></a>

##### Color Correction  颜色校正

- Gamma  伽马

  将 Gamma 校正应用于视区中的用户几何体。这不会影响参考线、手柄和其他界面元素。
- LUT

  在应用 Gamma 后，将查找表 （LUT） 应用于使用几何体。
- Apply to Background Image 应用于背景图像

  将 Gamma 校正和 LUT 应用于背景图像以及用户几何体。

<a name="s-f5066ead3"></a>

##### Viewport Split  视口分割

多视口布局可以调整其视口的大小。此组包含拆分值的每个布局选项，以总查看器空间的分数表示。也可以通过直接拖动视区中的分隔线来更改这些值。

Reset  将当前视区布局恢复为其默认布局。

<a name="s-86bafaa7c"></a>

#### Camera tab  “摄像机”选项卡

![Camera tab  “摄像机”选项卡](../../media/4082fcef0d9204.png)

此选项卡上的控件适用于 “active” split 视区。要激活拆分视口，请将鼠标指针移动到该视口上，然后按 N 。活动视区的菜单以黄色绘制。

<a name="s-5ee3180ea"></a>

##### Camera  照相机

- View Type  视图类型

  视口显示的视图类型 – “Perspective”（透视）、“UV” 或正交视图方向，如 “Front”（前）。
- Field of View  视野

  设置默认视口摄像机的水平视野（以度为单位）。当视口通过摄像机进行查看时，这不起作用。
- Aspect Ratio  纵横比

  设置宽度除以高度的比率（例如 16：9 为 1.777）。仅当视区未通过摄像机进行观察时，这才有效。
- Crop Offset  裁剪偏移

  设置 0..1 屏幕空间中的裁剪区域的中心。默认值为视区的中心 （0.5， 0.5）。
- Crop Size  裁剪大小

  设置 0..1 屏幕空间中裁剪区域的大小。默认值为 （1,1） - 无比例。
- View Mask Opacity

  蒙版的不透明度，显示视图的哪些区域不会被渲染（通过相机观看时），从 0（完全透明）到 1（完全不透明黑色）。例如，非常低的值将显示透明蒙版;中等值将显示灰色蒙版;高值将显示黑色蒙版。
- Stereo Display Mode  立体显示模式

  MPlay 中立体图像的显示模式。您可以使用被动偏振眼镜在水平隔行模式下查看图像。

<a name="s-29abe6e1b"></a>

##### Clipping  裁剪

- Homing automatically adjusts 归位自动调整

  当您将视区归位时，将自动调整哪些剪切平面。如果您设置了明确的近和/或远裁剪平面，则可以防止它们被归位更改。
- Near/Far Clipping Planes  近/远剪切平面

  到要绘制几何体的视图相机最近的距离和最远的距离。也就是说，在视图中看不到比近剪裁平面更靠近视图相机的几何图形，或者比远剪裁平面更远的几何图形。

  由于 GPU Z 缓冲问题，远/近比不应超过 100 万。如果你选择了更大的范围，Houdini 将简单地将近剪辑平面移出，直到远/近比为 100 万。
- Minimum Home Size  最小房屋面积

  归位时，将小于此大小的几何体视为此大小（以 Houdini 单位为单位）。这可以防止在主控非常小的场景（例如单个点）时出现巨大的摄像机移动。

<a name="s-6dd21eda5"></a>

##### Depth of Field  景深

这些控件仅影响 OpenGL 视图，而不影响渲染器生成的图像。这些效果可用于可视化，或者直接从 OpenGL 生成图像（例如，使用 OpenGL 渲染节点）。

![Depth of Field  景深](../../media/038b53162296eb.jpg)

- Camera Depth of Field  摄像机景深

  启用此选项，并将视图设置为通过摄像机观看，以模拟 OpenGL 场景视图中的景深。您可以使用相机的 F 制光圈参数控制对焦范围（F 制光圈必须为非零才能获得景深）。

  此效果通过模糊 OpenGL 渲染像素来工作，因此它非常快，但可能会在具有大量模糊的区域产生奇怪的结果，因为它是一个只能处理可用像素的后期处理。因此，例如，它无法模拟从对象后面模糊出来的光线。
- Bokeh  散景
- 模拟散景眩光，了解失焦区域中的亮点。仅当 GPU 和操作系统支持 OpenGL 4.4 时，此选项才可用。
  - None  没有

    不要模拟散景。
  - Circular  循环

    圆形或椭圆形散景效果（使用下面的 Bokeh Aspect 创建椭圆形）。
  - From File  从文件

    使用图像文件定义散景形状。明亮和不透明像素定义形状，深色或透明像素定义背景。如果图像不是单色的，则视图使用图像颜色对散景眩光进行着色。
  - From COP  来自 COP

    这与上面的 From File 相同，但从合成节点的输出而不是文件获取图像。散景图像必须位于颜色平面 （C） 中。
- Bokeh Aspect  散景方面

  可选）垂直或水平拉伸散景形状。默认值 1 不会拉伸形状（因此，如果 Bokeh 为 “Circular”，则形状将为圆形）。大于 1 的值将水平拉伸形状。小于 1 的值将垂直拉伸形状。
- Bokeh Boost  散景增强

  人为地增加散景热点的亮度。这也会在场景中产生更多的整体散景。

<a name="s-2e96d5141"></a>

##### Foreground Image  前景图像

- Display Camera Foreground Image 显示摄像机前景图像

  显示当前摄像机的前景图像（如果有）。前景图像被指定为 Camera 对象上的参数，它可以是图像文件或 COP 引用。前景图像显示在常规几何体上。
- Depth Plane  深度平面

  启用后，使用指定的平面调整图像的深度，使其 z 合成到场景中。图像应从同一相机呈现。这可以用作大量对象的替代项，否则这些对象将需要大量内存和时间来绘制。该平面必须在图像文件或 COP 中作为 AOV 找到。
- Depth Style  深度样式

  允许使用深度的多种表示。
  - Linear Depth  单通道深度作为与摄像机的正距离。
  - NDC Depth  NDC 深度

    -1 到 1 范围内（从近到远）的标准化单通道深度。
  - OpenGL Depth  OpenGL 深度

    0 到 1 范围内的标准化单通道深度（从近到远）。
  - Camera Position  XYZ 在相机空间中的位置。
  - World Postiion  在世界空间中的位置。
- Opacity  不透明度

  减少此选项可使前景图像更加透明，以便可以看到其后面的几何体。

<a name="s-05f856047"></a>

#### Lights tab  Lights 选项卡

![Lights tab  Lights 选项卡](../../media/9b686b99d00e6c.png)

如果您的显卡不支持某些控件，Houdini 可能会禁用此选项卡上的某些控件。

<a name="s-4de99b15d"></a>

##### Lighting  照明

![Lighting  照明](../../media/5c938480817696.png)

- Quality  如何在查看器中显示照明。
  - No lighting  忽略场景灯光，以恒定亮度显示对象。
  - Headlight Only  忽略场景灯光，显示对象，就像被以摄像机为中心的单个虚拟阳光照亮一样。您可以在下面设置 Headlight 方向。
  - Normal Lighting  使用场景灯光照亮对象。仅当 OpenGL 是渲染器时，此模式才可用。
  - Full Lighting  使用场景中的所有灯光来照亮几何体。（如果 OpenGL 是渲染器，则称为“高质量照明”）
  - Full Lighting with Shadows 使用完全光照并为投射它们的光照绘制阴影。这样做速度较慢，并且使用更多内存，但会大大提高视图的质量。（如果 OpenGL 是渲染器，则称为“带阴影的高质量照明”）

Houdini 会在光源的位置、方向或投影发生变化时重新计算光源的阴影贴图。您可能希望在编辑灯光时禁用阴影以提高交互性。

- Diffuse  显示直接光照对表面的影响。
- Ambient  显示环境光照对表面的影响。
- Specular  显示镜面反射对曲面的影响。
- Emission  显示曲面的发光（辉光）效果。

仅限 OpenGL：在 High Quality Lighting 模式下，Flat shading 模式不可用。始终使用平滑着色。High Quality Lighting （高质量照明） 模式仅适用于透视视图。正交视图模式将改用正常质量的照明。

- Max Light Count 通过限制使用的光源数量来提高照明的着色性能。使用强度最高的光源。
- Light Sampling  当 Quality （质量） 为 “High Quality” （高质量） 时渲染区域和环境光时要使用的样本数。数字越大，结果越准确，但性能略低。
- Max Light Samples 通过限制所有灯光的灯光样本总数，提高“高质量”照明的着色性能。
- Fast Interactive Sampling 减少 HQ Lighting 中使用的样本数量，以提高与查看器交互时的性能，包括翻滚、移动手柄或播放时间轴。这可能会导致在与观看者交互时光照略有不同。

<a name="s-3abd4220d"></a>

##### Headlight  头灯

- Intensity  强度

  Lighting （照明） 为 “Headlight” （大灯） 时大灯的亮度。
- Direction  方向

  前照灯被视为具有平行光线的遥远光。这将设置前照灯光线相对于摄像机的方向。默认值为 over、behind 和 to right of the camera。
- Specular Highlights  镜面反射高光

  当 Lighting 为 “Headlight” 时，显示由 Headlight 引起的镜面反射高光。禁用此选项后，前照灯仅投射漫射光。
- Headlight Occlusion

  在照明后执行环境光遮蔽通道，以增加局部特征的对比度，并为模型提供更好的深度感。

<a name="s-a2b157247"></a>

##### Shadows  阴影

- Ambient Occlusion  环境光遮蔽

  当 Lighting 为 “High quality” 时，启用屏幕空间环境光遮蔽。这将根据可以到达表面的环境光量对对象进行阴影处理。角落和凹陷区域的区域将被遮挡。打开此选项会降低显示性能。

  该数值可增加遮挡的质量和效果范围，从而柔化整体效果。

  注意：更改场景文件的 Unit Length 选项将更改环境光遮蔽效果的范围。
- Shadow Quality  阴影质量

  控制视图中阴影可视化的质量。较高的级别提供更好的阴影近似值，尤其是对于区域和环境光，但会降低显示性能。
  - Point  点

    所有灯光都像点光源一样进行阴影处理，从而产生硬阴影边缘。这是最低质量设置。
  - Antialiased Point  抗锯齿点

    通过柔化由光照贴图锯齿引起的锯齿状边缘来改善阴影边缘。
  - Area  面积

    区域光使用许多阴影贴图来产生柔和的阴影效果。环境光执行更多采样。这对其他光源类型没有影响（在这些情况下将使用点）。在启用此选项的情况下移动区域光将导致交互性变慢。
  - Antialiased Area  抗锯齿区域

    柔化阴影的锯齿状边缘，从而改善柔和的阴影外观。
- Sensitivity  敏感性

  校正阴影贴图伪影，这些伪影在表面上看起来像摩尔纹或“阴影粉刺”。通常，增加第一个值可修复与灯光边缘相接的曲面上的自阴影瑕疵，增加第二个值可修复垂直于灯光方向的曲面。

  Light Map Size  光照贴图大小

  根据单个灯光对象的设置或对所有灯光使用全局设置来控制阴影贴图的分辨率。增加阴影贴图大小将减少阴影边缘的锯齿状并改善精细的阴影细节。较大的地图可能会影响性能，并且会占用更多的图形内存。
- Override Light Map Size  覆盖光照贴图大小

  忽略灯光对象的阴影贴图大小，并使用指定的分辨率。所有光照贴图都是方形的。
- Use Light Map Size up to 使用光照贴图大小 （Use Light Map Size） 最大

  使用灯光对象的阴影贴图大小，但将其限制为指定的最大分辨率。如果对象的阴影贴图大小不是正方形，则宽度将用于视口阴影贴图的宽度和高度。
- Shadowmap Memory 阴影贴图生成的内存限制。
- Shadowmap Time 生成阴影贴图的时间限制。多个重绘将排队，以便在超过此限制时显示部分更新的场景。

<a name="s-db179528f"></a>

##### Reflections  思考

- Enable Reflections  启用反射

  使用反射立方体贴图启用反射。这将通过将场景渲染到立方体贴图来模拟反射，并在反射对象的质心处删除反射对象。反射对象是指其材质的“GL 反射”参数大于零的对象。
- HDR Reflections  HDR 反射

  使用 FP16 立方体贴图存储高动态范围反射。禁用时，将使用 8b 立方体贴图（标准 0-1 颜色范围）。HDR 反射看起来更亮，但使用的纹理内存是两倍。
- Reflection Map Size  Reflection Map Size（反射贴图大小）

  立方体贴图的方形图像的分辨率（以像素为单位）。较大的贴图会产生更清晰的反射，但代价是反射贴图生成时间和纹理内存使用量增加。
- Minimum Reflect  最小反射

  要求材质的 GL 反射参数至少设置为此值，否则不认为材质是反射的。不会为具有非反射材质的对象生成反射立方体贴图。这可以减少为非常暗淡的材质生成的反射贴图的数量。

<a name="s-8bf4ba240"></a>

#### Material tab  “材质”选项卡

![Material tab  “材质”选项卡](../../media/2e019724e244a2.png)

<a name="s-4b4233d3f"></a>

##### Material Effects  材质效果

Use Materials  使用材质

Color objects in the view using their assigned materials. When this is off, Houdini draws objects using the <strong>Default Diffuse</strong>, <strong>Default Specular</strong>, <strong>Default Ambient</strong>, and <strong>Default Emission</strong> below. 使用指定的材质为视图中的对象着色。关闭此选项后，Houdini 会使用下面的 Default Diffuse、Default Specular、Default Ambient 和 Default Emission 来绘制对象。

Show Geometry Color  显示几何体颜色

The `Cd` attribute on geometry is multiplied into the material color when this is on. 启用此选项后，几何体上的 Cd 属性将乘以材质颜色。

Transparency  透明度

Draw objects with per-pixel alpha, texture maps with alpha, or material transparency using alpha blending. When this is off, Houdini draws any pixels with non-zero alpha as opaque. 使用 Alpha 混合绘制具有逐像素 Alpha 的对象、具有 Alpha 的纹理贴图或使用材质透明度。关闭此选项后，Houdini 会将任何具有非零 Alpha 的像素绘制为不透明像素。

Cutout  剪影

Transparent objects are rendered as opaque if the alpha is greater than zero. This doesn’t require an additional pass or blending, and is well suited to rendering billboards. 如果 Alpha 大于零，则透明对象将呈现为不透明。这不需要额外的通道或混合，非常适合渲染公告板。

Low  低

Transparent objects are only sorted by object order. Overlapping surfaces within an object may be rendered incorrectly, unless objects are sorted manually in the scene hierarchy list or a [Sort SOP](https://www.sidefx.com/docs/houdini/nodes/sop/sort.html "Reorders points and primitives in different ways, including randomly.") is used at the end of the object’s geometry network. 透明对象仅按对象顺序排序。对象中的重叠曲面可能无法正确渲染，除非在场景层次结构列表中手动对对象进行排序，或者在对象的几何体网络末尾使用 Sort SOP。

Medium  中等

Transparent objects are sorted per-pixel, producing a more realistic display of complex transparent objects. 透明对象按像素排序，从而更逼真地显示复杂的透明对象。

High  高

Transparent objects are sorted per-pixel and are shadowed, if shadows are enabled. More render passes are used to resolve transparent layering issues, if they are needed. 透明对象按像素排序，如果启用了阴影，则会产生阴影。如果需要，可以使用更多的渲染过程来解决透明分层问题。

Displacement  位移

Draw geometry with materials that have a displacement map as displaced surfaces using adaptive tessellation. This may cause a reduction in performance, which can be adjusted with the <strong>Level</strong> slider. 使用自适应细分绘制具有置换贴图的材质的几何体作为置换表面。这可能会导致性能降低，这可以通过 Level 滑块进行调整。

OpenGL 4.0 is required for this feature. This option will be disabled if OpenGL 4.0 is not available. 此功能需要 OpenGL 4.0。如果 OpenGL 4.0 不可用，则此选项将被禁用。

Level  水平

Lower values produce fewer tessellated triangles, resulting better performance but lower quality results. Values greater than one produce more triangles than recommended by the adaptive tessellation, up to the OpenGL tessellation limit which is hardware-dependent. 值越低，生成的镶嵌三角形越少，性能越好，但结果质量越低。大于 1 的值生成的三角形数超过自适应分割建议的三角形，最高可达 OpenGL 分割限制，具体取决于硬件。

Tip 提示

Displacement should be turned off when attempting to select edges or polygons on a surface with a displacement material. Selection does not take the displacement into account so it will be difficult to accurately select components with displacement on. 尝试在具有置换材质的曲面上选择边或多边形时，应关闭置换。选择时不考虑位移，因此很难准确选择启用了位移的组件。

<a name="s-47f8dfc11"></a>

##### Default Material  默认材质

Material  材料

Selects the type of material used when the default material is applied to geometry (no material is assigned). Simple 选择将默认材质应用于几何体时使用的材质类型（未分配材质）。简单

An untextured material with variable roughness and color settings for diffuse, specular, emission, and ambient values. 一种无纹理的材质，具有可变的粗糙度和颜色设置，用于漫反射、镜面反射、发射和环境值。

MatCap  垫帽

A material that uses a MatCap texture (Material Capture) to define the lighting and shading of the surface rather than the lights in the scene. 一种材质，它使用 MatCap 纹理 （Material Capture） 来定义表面的照明和着色，而不是场景中的灯光。

Diffuse  弥漫 性

Diffuse color to use for surfaces that have no material. 用于没有材质的表面的漫反射颜色。

Specular  镜面

Specular color to use for surfaces that have no material. 用于没有材质的表面的镜面反射颜色。

Ambient  氛围

Ambient color to use for surfaces that have no material. 用于没有材质的表面的环境光颜色。

Emission  排放

Emission color for surfaces that have no material. This produces a constant shading effect. 没有材质的曲面的发光颜色。这将产生恒定的着色效果。

Diffuse Rough  漫反射粗糙

Diffuse roughness to use for surfaces that have no material. 用于没有材质的表面的漫反射粗糙度。

Specular Rough

Specular roughness to use for surfaces that have no material. 用于没有材质的表面的镜面粗糙度。

MatCap Texture  MatCap 纹理

The file path to a Material Capture (MatCap) texture for the MatCap default material. A MatCap texture encodes lighting and shading information, much like a lat-long environment map. MatCap 默认材质的材质捕获 （MatCap） 纹理的文件路径。MatCap 纹理对光照和着色信息进行编码，这与纬度和环境贴图非常相似。

Intensity  强度

The intensity multiplier for a MatCap texture. MatCap 纹理的强度乘数。

<a name="s-ab56ce02e"></a>

##### Material Assignment  材质分配

Apply Material Stylesheets 应用 Material 样式表

Evaluate and apply material assignments and overrides based on material stylesheets affecting the object and geometry. When disabled, the effects of any stylesheets will not be scene but the scene may update and draw faster. 根据影响对象和几何图形的材料样式表评估和应用材料指定和替代。禁用后，任何样式表的效果都不会是 scene，但 scene 可能会更新和绘制得更快。

Apply Per-primitive Stylesheets Apply Per-primitive 样式表

Allow material stylesheets to be evaluated on a per-primitive basis when applied to geometry. When off, only the object assignment is used. 允许将材质样式表应用于几何图形时，基于每个基元进行评估。关闭时，仅使用对象分配。

Apply Stylesheets to Packed Geometry 将样式表应用于 Packed Geometry

Allow material stylesheets to be applied to portions of geometry that is packed inside a packed primitive. When off, only the packed primitive assignment or object assignment will be used. 允许将材质样式表应用于打包在打包基元内的几何体部分。关闭时，将仅使用打包的 primitive assignment 或 object assignment。

Use Material Overrides  使用材质覆盖

Allow material overrides from material stylesheets or the `material_override` attribute. When off, material overrides are ignored. 允许从材质样式表或 material_override 属性进行材质覆盖。禁用时，将忽略材质覆盖。

Single Object Material Limit 单个对象材质限制

The maximum number of materials and material variants allowed to be assigned to a single object by material stylesheets, overrides, or `shop_materialpath` attribute. When this is exceeded, the remaining primitives will be assigned either the default material, object material, or the packed primitive material. A note is made of this in the viewport information button on the right toolbar. 允许通过材质样式表、覆盖或shop_materialpath属性分配给单个对象的材质和材质变体的最大数量。超过此值时，将为其余基本体分配默认材质、对象材质或打包的基本体材质。在右侧工具栏上的 viewport information 按钮中对此进行了注释。

Material Assignments  材质分配

Limit when material assignments are updated, as this can be expensive. 限制更新材质分配的时间，因为这可能会很昂贵。

Always Update  始终更新

Update whenever material assignments need to be updated. 每当需要更新材质分配时更新。

Disable during Playback  播放期间禁用

Update when material assignments need to be updated unless Houdini is playing or scrubbing. 当需要更新素材分配时更新，除非 Houdini 正在播放或拖动。

Manual  手动

Do not update unless <strong>Update Materials</strong> is manually clicked. 除非手动单击“更新材质”，否则不要更新。

Interactively Update Materials 交互式更新材质

Update materials when they change. When disabled, changes to the materials themselves will not be reflected in the viewport unless <strong>Update Materials</strong> is pressed. 在材质更改时更新材质。禁用后，对材质本身的更改不会反映在视口中，除非按下 Update Materials （更新材质）。

Update Materials  更新材质

Forcibly update all material assignments, stylesheets, and materials. This is useful for stylesheets with external script files when those files change (they are not monitored for changes), or when automatic updates have been disabled. 强制更新所有材料分配、样式表和材料。这对于带有外部脚本文件的样式表非常有用，当这些文件发生更改时（它们不会受到更改的监控），或者当自动更新已被禁用时。

<a name="s-bb205e43d"></a>

#### Fog tab  Fog （雾） 选项卡

![Fog tab  Fog （雾） 选项卡](../../media/44fc09802ef18a.png)

Note 注意

这些控件仅影响 OpenGL 视图，而不影响渲染器生成的图像。这些效果可用于可视化，或者直接从 OpenGL 生成图像（例如，使用 OpenGL 渲染节点）。

<a name="s-42bb8e75c"></a>

##### Uniform Fog  均匀雾

- Uniform Fog  均匀雾

  在视区中绘制简单的大气雾效果，实质上是根据像素与摄像机的距离将色调与每个像素混合。该效果不对应于任何体积对象（它在整个场景空间中是统一的），并且不受光照的影响。

  此效果对 OpenGL 渲染的像素进行后处理，因此速度非常快，并且可以提供更高的深度提示。它最好与较低的 Density 级别一起使用，因为较高的级别可以揭示效果的“虚假性”。

  您还可以模拟太阳在雾中燃烧，这可以创建一种漂亮的朦胧艺术效果。当然，“太阳”实际上并没有为场景提供光线，因为这是一个后期处理效果。
- Fog Color  雾颜色

  对生成的雾进行着色。您可以使用它来使其看起来更像烟雾、阴霾或灰尘。
- Density  密度

  控制均匀雾的可见程度（雾颜色与渲染像素混合的程度）。您应该保持这个小值（低于 50 个），以避免冲刷整个场景。此值与比例相关，因此，如果您正在处理厘米比例的场景，则需要调整此值。
- Opacity  不透明度

  最终雾化结果上的附加比例因子，使其更重（大于 1.0）或更轻（小于 1.0）。
- Depth Range  深度范围

  雾开始和结束的距离，以 Houdini 距离单位表示。超出终点的所有深度都被钳制到终点深度。雾开始之前的任何距离都没有任何雾。
- Height  高度

  雾可以限制为场景中高于或低于标高的区域。雾将从 height 值开始，然后缓慢增加到其在 Height 加上 falloff （或 Height minus Falloff 在 Below 情况下） 的密度。衰减提供从无雾区域到有雾区域的更柔和的过渡。
- Depth Clip  深度剪辑

  超出深度剪辑值的任何内容都不会应用雾。这对于防止天空盒或其他基于图像的背景元素上出现雾气非常有用。
- Sun  太阳
- 根据场景中的平行光启用均匀雾的简单照明。平行光的颜色将使该方向的雾着色。调整滑块以控制围绕太阳的光亮（散射）的大小。非常小的值会产生清晰的太阳圆盘 （0.01），而较大的值将在该方向上对大部分雾进行着色（高于 1）。这需要场景中的遥远光。如果存在多个活动的遥远光，则选择最亮的遥远光。
- Sun Intensity 对于启用了 Sun 的均匀雾，这将为平行光的颜色提供额外的强度调整。

<a name="s-acd1b90ce"></a>

##### Volumetric Fog  体积雾

![Volumetric Fog  体积雾](../../media/8d6939b3e2f5b8.jpg)

Volumetric Fog  体积雾

Simulates volumetric lighting/shadows through a single volume, aligned to the camera frustum. Where uniform fog is a post-processing pixel effect, volumetric fog simulates an actual volume, with the lights and geometry in the scene creating light rays and shadow shafts. 通过单个体积模拟体积光照/阴影，与摄像机视锥体对齐。均匀雾是后处理像素效果，而体积雾是模拟实际体积，场景中的灯光和几何体会产生光线和阴影轴。

You must have [high quality lighting](https://www.sidefx.com/docs/houdini/basics/view.html#display_toolbar) turned on in the viewer to see this effect. 您必须在查看器中打开高质量照明才能看到此效果。

Tip 提示

You can control volumetric fog display using the ![Volumetric Fog  体积雾](../../media/f5e55f194bda33.svg)
RMB menu on the ![Volumetric Fog  体积雾](../../media/e7579494a6961f.svg) High Quality Lighting button on the \[display toolbar||/basics/view#display\_toolbar\] on the right side of the viewer. 您可以使用   \[显示工具栏||/basics/view#display_toolbar\] 的查看器右侧。

This is only available if the GPU and operating system support OpenGL 4.4. 仅当 GPU 和操作系统支持 OpenGL 4.4 时，此选项才可用。

Mac 苹果电脑

The volumetric fog effect is not currently supported on macOS. macOS 目前不支持体积雾效果。

Note 注意

Currently the volume created by this effect does not blend well with, and is not shadowed by, actual volume objects in the scene. This should be improved in a future version of Houdini. 目前，此效果创建的体积不能很好地与场景中的实际体积对象混合，并且不会被它们遮挡。这应该在 Houdini 的未来版本中得到改进。

Fog Color  雾颜色

Tints the volume. You can use this to look it look more like smog, haze, or dust. 为体积着色。您可以使用它来使其看起来更像烟雾、阴霾或灰尘。

Density  密度

Controls how dense the fog volume is. This is not the same as the density setting on a volume object (where `1` would be opaque). Instead it has a similar range to <strong>Density</strong> for uniform fog, generally from `1` to `100` for meter-scale scenes. This value is scale-dependent, so if you are working with, for example, a centimeter-scale scene you will need to adjust this value. 控制雾体积的密度。这与体积对象上的密度设置不同（其中 1 表示不透明）。相反，它与均匀雾的 Density 范围相似，对于米比例的场景，通常从 1 到 100。此值与比例相关，因此，如果您正在处理厘米比例的场景，则需要调整此值。

Quality  质量

This controls the resolution of the volume. Low quality is fast but coarse, Medium is a balance between performance and quality, and High and Very High quality are more accurate but much slower. 这将控制音量的分辨率。“低质量”表示快速但粗糙，“中等”表示性能和质量之间的平衡，“高”和“非常高”质量更准确，但速度要慢得多。

Opacity  不透明度

An additional scale factor on the final fog result to make it heavier (greater than `1.0`) or lighter (less than `1.0`). 最终雾化结果上的附加比例因子，使其更重（大于 1.0）或更轻（小于 1.0）。

Depth Range  深度范围

The portion of the view frustum that will have lit fog, in <em>Houdini distance units from the camera</em>. Set this so the depth range is as tight as possible to the lights you want to light the fog. (This is to avoid wasting precision on areas without lights.) 视图视锥体中将点亮雾的部分，以 Houdini 距离单位表示。设置此选项，使深度范围尽可能紧密地接近要照亮雾的灯光。（这是为了避免在没有灯光的区域上浪费精度。

Light Intensity  光强度

This effect uses the (rendered) light intensity of the scene lights by default. However, physically correct lighting may look too subtle or too blown out in OpenGL. This is a global scale on the intensity of the scene lights. The view will also look for a `gl_fogintensity` property on each light. If that property exists, it is used <em>instead of</em> this value. 默认情况下，此效果使用场景灯光的（渲染的）光强度。但是，在 OpenGL 中，物理上正确的光照可能看起来太微妙或太过夸张。这是场景灯光强度的全局比例。视图还将在每个光源上查找 gl_fogintensity 属性。如果该属性存在，则使用它而不是此值。

The default for this scale is `1`. It may be useful to set this to `0`, so only the lights you specifically add the `gl_fogintensity` property to will affect the fog. 此比例的默认值为 1。将此设置为 0 可能很有用，因此只有您专门添加 gl_fogintensity 属性的灯光才会影响雾。

Light Scattering  光散射

The first value controls the intensity of the lit fog when the light ray is parallel to the viewing direction. The second controls the intensity when the light ray is perpendicular to the viewing direction. 第一个值控制光线平行于观察方向时点亮的雾的强度。第二个选项控制光线垂直于观察方向时的强度。

To reduce bright light blooms while still keeping god rays visible, lower the first value. 要减少明亮的光晕，同时仍保持圣光可见，请降低第一个值。

You can set this value per-light by adding the `gl_fogscattering` property to the light node. 您可以通过将 gl_fogscattering 属性添加到光源节点来按光源设置此值。

<a name="s-94d4e26a3"></a>

##### Bloom  绽放

Bloom  绽放

泛光是一种简单的效果，用于模拟场景中亮点周围的微妙大气效果或镜头效果。调整滑块以修改泛光的半径，该半径最初基于被泛光像素的亮度。这也将影响泛光的强度（较大的泛光会降低泛光的整体强度）。

Bloom Intensity  泛光强度（Bloom Intensity）

Brighten or darken the blooms. 使花朵变亮或变暗。

Bloom Threshold  泛光阈值（Bloom Threshold）

任何比此阈值亮的像素都将开始泛光（白色为 1.0）。增加该值将减少场景中的泛光。

<a name="s-c30b7e3c9"></a>

##### Node Override  节点覆盖

Node  节点

具有覆盖上述设置（Uniform Fog、Volumetric Fog、Bloom）的 Fog Properties 的节点的路径。这样，您就可以在覆盖节点之间切换，以便在不同的外观之间切换。与显示选项不同，还可以对节点参数进行动画处理。如果某个属性不作为节点上的参数存在，则从显示选项中获取该属性。

<a name="s-cc15482cf"></a>

#### Grid tab  “网格”选项卡

![Grid tab  “网格”选项卡](../../media/8c0d00c149bf19.png)

<a name="s-96080605a"></a>

##### 3D Ortho  3D 正射

这些选项控制栅格在正交视口中的显示。要在透视视口中显示网格，请使用 Guides（参考线）选项卡上的 XZ、XY 和 YZ Reference Plane（参考平面）选项。

- Display Ortho Grid  显示正交栅格
- Show a grid in orthographic viewports. 在正交视口中显示栅格。
- Grid Offset  网格偏移

  栅格原点和世界空间原点之间的 X、Y 和 Z 距离。
- Grid Spacing  网格间距

  网格线之间的水平和垂直距离，以 Houdini 单位表示。
- Grid Ruler  网格标尺

  每隔第 n 条网格线画得更粗。将此项设置为 0 将不绘制较粗的线条。

<a name="s-b5f02e20c"></a>

##### Texture Viewport  纹理视口

这些选项控制栅格在 UV 编辑器视口中的显示。

- Display Reference Grid  显示参考栅格
- Show a grid using the given <strong>Grid spacing</strong>. 使用给定的 Grid spacing 显示网格。
- Grid Spacing  网格间距

  网格线之间的距离，以 UV 坐标值表示。
- Display Grid Over Image  在图像上显示网格

  使用 Grid pixel spacing 和 Grid pixel offset 在纹理图像上显示像素网格。
- Grid Pixel Spacing/Grid Pixel Offset 网格像素间距/网格像素偏移

  像素网格的位置和大小（以像素为单位）。您可以使用十进制值，例如偏移量 0.5 来对齐像素中心。
- Clamp Grid to Image  将网格固定到图像

  不要在图像边界之外显示网格。
- Display Tile Boundaries  显示平铺边界

  绘制表示图像 0-1 平铺周围边界的参考线。

<a name="s-a56a0ae0a"></a>

#### Background tab  “背景”选项卡

![Background tab  “背景”选项卡](../../media/a2a6894039a776.png)

- Color Scheme  配色方案
- Display Environment Lights as Backgrounds 将环境光显示为背景

  在所有视口中将环境灯光显示为背景（当环境灯光的 Enable light in viewport 参数处于启用状态时）。
- Display Background Image/Video 显示背景图像/视频

  在视口的背景中显示图像或视频。这对于跟踪图像/视频或在上下文图像/视频前面查看 3D 模型非常有用。

  当视口通过摄像机进行观察时，摄像机的 Background Image 参数指定图像。对于未锁定到摄像机的视口，Houdini 使用以下选项卡中指定的图像。
- Use Texture Filtering  使用纹理筛选

  对背景图像或视频进行过度采样，以便缩放图像或视频看起来平滑和模糊，而不是块状。
- Apply Zoom to Background  将缩放应用于背景

  缩放视区会更改背景图像或视频的大小。关闭此选项后，图像或视频在放大或缩小时保持相同的大小。当 Auto-place image 处于启用状态时，将忽略此选项。
- Disk File/COP Image  磁盘文件/COP 映像

  从文件或合成节点获取图像或视频。单击 chooser 按钮以选择文件/节点。Houdini 使用 OCIO 对磁盘上的图像进行颜色校正。它可能能够根据图像文件名（例如，myimage-srgb.exr）或格式来猜测图像的色彩空间。
- Minimum/Maximum UV  最小/最大 UV

  最小和最大的 UV 值在视口中水平 （U） 和垂直 （V） 显示。

<a name="s-925e5db66"></a>

##### General  常规

- Environment Map  环境地图

  将图像绘制为 360 度环境图，而不是 2D 图像。图像应为纬度地图或 6 面立方体地图。
- Auto-Place Image  自动置入图像

  自动缩放图像以适合视口内的图像（不适用于 UV 视口）。关闭此选项后，可以使用“图像偏移”和“图像缩放”控件手动置入和缩放图像。
- Fit Mode  拟合模式

  控制图像应如何适应视区。当“自动置入图像”处于关闭状态时，将忽略此选项。
- Image Offset/Image Scale  图像偏移/图像缩放

  当 Auto Place Image 处于禁用状态时，手动控制背景图像在视口中的放置和缩放。比例为 1 时，将使用原始图像大小。缩放 0.5 将使图像大小减半。不适用于 UV 视口。
- Opacity  不透明度

  背景图像或视频的透明度强度。较低的值会增加透明度，而较高的值会降低透明度。

  默认值为 1，这会使背景图像或视频完全不透明。
- Brightness  亮度

  背景图像或视频的亮度。较低的值会使图像或视频变暗，而较高的值会使图像或视频变亮。

  默认值为 1，它使用背景图像或视频的原始亮度。
- Image Quality  图像质量

  通过缩小背景图像的保真度来控制背景图像的保真度。值越低，背景图像质量越低，但占用的内存较少。

<a name="s-d98b37088"></a>

##### Video  视频

- Clip Start/End  Clip 开始/结束

  背景视频的第一帧和最后一帧，用于确定视频的范围。点击 修剪 打开视频预览以选择范围。

  默认值为 1， 1。单击 Reset 将此参数重置回其默认值。
- Playback Start Frame  播放开始帧

  当背景视频显示并开始播放时，Playbar 上的帧。

  默认值为 10。
- Playback Speed  播放速度

  播放期间背景视频的播放速度。默认值为 1。
- Frame Rate  帧率

  背景视频的播放速度。该参数将此导入的值或您设置的更新值映射到场景帧速率（在 Global Animation Options （全局动画选项） 窗口中设置的每秒帧数），以便视频以该特定帧速率播放。

  例如，如果此参数为 1 且“全局动画选项”的 FPS 参数为 24，则视频在回放期间每 24 个场景帧前进一帧。同样，如果此参数为 60 且 Global Animation Options 的 FPS 参数为 30，则在播放期间，视频将为每个场景帧前进两帧。

  默认值为 24。单击 Reset 将此参数重置回其默认值。
- Color Space  色彩空间

  要应用于背景视频的色彩空间。默认值为 sRGB - Texture。

<a name="s-fa9d72f66"></a>

#### Texture tab  “纹理”选项卡

![Texture tab  “纹理”选项卡](../../media/4f5af8e2813f8b.png)

##### General  常规

- Display Textures  显示纹理

  在视图中显示表面纹理。关闭此选项可以提高显示性能。
- Multi Texturing  多纹理

  显示多层纹理的所有图层。禁用此选项将仅显示第一个纹理，但可以提高显示性能。
- Projected Textures  投影纹理

  在视图中显示聚光灯投影贴图（请参阅灯光对象上的 Projector map 参数）。这将为场景中的每个聚光灯添加一个绘制过程。即使启用此选项，投影贴图也不会影响透明对象或体积。此选项仅在使用 High Quality 照明时有效。
- Mipmap Textures  Mipmap 纹理

  通过生成 mipmap 以增强筛选来提高显示纹理的质量。关闭此选项后，以较小比例查看时，带纹理的对象将闪烁。此选项会导致纹理在显卡上使用的内存增加 50%。
- Anisotropic Filtering  各向异性过滤

  当表面几乎平行于视图方向时，较高的值会提高纹理对象的质量。增加此值将略微降低显示性能。

![General  常规](../../media/0bf053eb663a25.png)

<a name="s-d0b922d25"></a>

##### Texture Cache  纹理缓存

- Texture Cache Size  纹理缓存大小

  用于纹理 （2D 和 3D） 的最大内存量（以 MB 为单位）。始终将纹理存储在主内存中，并且可能会将它们与显卡交换，因此此设置可能会影响 Houdini 可用的内存量。最大纹理缓存大小在 32 位计算机上受到限制。
  - Clear  从缓存中删除所有当前未使用的纹理，并强制更新所有正在使用的纹理。
  - Reload  重新加载 检查具有文件源的所有纹理，以查看它们是否已更新，如果已更新，则重新加载它们。
- Single Texture Limit  单个纹理限制

  单个纹理可以消耗的最大内存量 （以 MB 为单位）。即使有大量的可用 VRAM，非常大的纹理也可能会出现性能问题。此选项将根据检测到的 VRAM 自动设置（如果可能），范围为 64MB 到 256MB。它不会保存到 .hip 文件中。
- Viewport Texture Use

  显示当前正在使用的纹理缓存量。要刷新缓存，请使用主菜单中的 <strong>Render ▸ Update Textures。</strong>
- Dynamically reduce texture scale 动态减少纹理缩放

  绘制视口时，如果使用的所有纹理的总大小大于纹理缓存大小，则会导致纹理抖动。这会导致严重的性能下降，因为每次重绘时都会不断重新加载和删除纹理。如果启用此选项，Houdini 会检测到这种情况，并在下次重绘时将纹理缩放到适合缓存的大小。
- Reduce 2D textures  减少 2D 纹理

  将动态纹理缩放应用于 2D 纹理。选项旁边的框显示当前的动态缩放。
- Reduce 3D textures  减少 3D 纹理

  将动态纹理缩放应用于 3D 纹理。选项旁边的框显示当前的动态缩放。

<a name="s-654494813"></a>

##### 2D Textures  2D 纹理

- Limit Resolution  限制分辨率

  将 2D 纹理的大小限制为指定大小（如果它小于显卡允许的最大大小）。关闭此选项后，纹理大小将限制为图形卡支持的最大大小。此选项可以减少图形卡内存使用量并提高性能，但代价是会降低大型纹理的显示质量。

  <strong>这只会影响新纹理，不会导致加载的纹理更新（使用主菜单中的 Render ▸ Update Textures（更新纹理）将限制应用于这些纹理）。</strong>

  立方体贴图也受此大小的影响，尽管它适用于其面。阴影贴图的最大大小在 Lights （灯光） 选项卡上进行控制。
- HDR Textures  HDR 纹理

  显示高动态范围纹理图像。当视图中的照明处于打开状态时，使用 HDR 图像将在纹理表面上提供更好的着色。
  - Full HDR  全 HDR

    这会占用最多的图形内存，因为 32 位 HDR 图像使用的 RAM 量是 8 位图像的 4× 倍。这也可能对较旧图形硬件的性能产生负面影响。
  - 16b HDR only  仅限 16b HDR

    仅使用 16 位浮点纹理图像。任何 32 位 HDR 图像都将被缩减采样。这在渲染质量、图形内存使用和性能之间提供了良好的平衡。
  - 8b SDR  8b 特别提款权

    将所有纹理下采样到 8 位（标准动态范围）。任何超白都被限制为 （0,1） （黑，白）。在此模式下，HDR 纹理可能看起来褪色。
  - 8b Compressed  8b 压缩

    通过降低颜色分辨率，将所有纹理压缩到其大小的 1/4 或 1/8。此选项将减少纹理使用的内存，但也会降低纹理的颜色精度。
- Scale Textures  缩放纹理

  将所有 2D 纹理缩放到其原始大小的百分比。如果重绘时卡顿，您可以使用它来快速提高高纹理场景的性能。

  此比例在 Limit Resolution 选项之前应用。

<a name="s-8c7c4b7cc"></a>

##### 3D Textures  3D 纹理

- <strong>Limit Resolution</strong>

  限制 3D 纹理的分辨率，这些纹理通常用于表示体积。

  如果需要更好的质量，请增加限制值。除非您真的知道自己在做什么，<strong>否则不要关闭此功能</strong>。较大的 3D 纹理可以使用大量的显卡 RAM。高分辨率（模拟）卷使用的内存可能远远超过在图形卡上显示的合理内存。（当此选项处于关闭状态时，体积将限制为最大 OpenGL 3D 纹理大小。

  <strong>这仅会影响新的 3D 纹理，也就是已经cook的节点不会改变显示，如果要更改显示需要重新cook，而重新cook的方式就是改变input</strong>
- <strong>Use 2D Texture Settings</strong>

  使用 2D 纹理设置，从 2D 纹理选项中复制 HDR 纹理和缩放纹理设置。禁用此选项后，可以为下面的 3D 纹理指定单独的值。

  3D 纹理不支持 8 位压缩，因此如果 2D 设置为“8b 压缩”，则 3D 纹理将使用 8 位 SDR。
- <strong>HDR Textures  HDR 纹理</strong>

  显示体积和其他 3D 纹理的高动态范围颜色和不透明度。这可以提高卷的质量，但会牺牲性能和图形内存使用。
- <strong>Scale Textures</strong>

  将所有 3D 纹理缩放到其原始大小的百分比。这对于显示非常大的模拟体积非常有用。此缩放在 <strong>Limit Resolution</strong> 选项之前应用。

<a name="s-262d4316d"></a>

#### Optimize tab  “优化”选项卡

![Optimize tab  “优化”选项卡](../../media/050101c2f9c1f3.png)

<a name="s-510f330f9"></a>

##### Culling  淘汰

- Visible Objects  可见对象

  只有与此模式匹配的对象名称才会在视图中可见。
- Remove Backfaces  删除背面

  在着色视图模式下，不要绘制背对摄像机的多边形。这可以提高非常重的多边形几何体的显示速度。

  对于闭合（气密）曲面，背面无论如何都不可见，但开放曲面通常具有可见的背面，当启用此选项时，这些背面将消失。例如，如果创建一个圆柱体（无端盖），并在启用该选项的情况下向下看，则视图中将仅显示圆柱体的前半部分。
- Draw Hulls Only  仅绘制外壳

  绘制某些基元的外壳线，而不是普通几何体。这适用于 NURBS 曲面和曲线、Bezier 曲面和曲线、变形球、体积和 VDB。
- Distance-based Packed Geometry Culling 基于距离的 Packed Geometry Culling

  启用后，如果视图视锥体中所有压缩几何体的多边形总数超过 Scene Polygon Limit （场景多边形限制），则将 Packed Geometry 替换为边界框。远处的紧缩几何体首先被框替换。这样可以保留大型场景文件的视口性能，但会降低视觉质量，从而更轻松地导航场景。
- Scene Polygon Limit  场景多边形限制（Scene Polygon Limit）

  要在场景中绘制的最大多边形数。超过此限制时，一些打包的基元将替换为它们的边界框，直到多边形的总数低于限制。
- Bounding Boxes  边界框

  确定在替换场景中的几何体时是使用线框还是着色边界框，还是完全省略它们。
  - None  没有

    删除几何体，但不在其位置显示任何内容。
  - Wireframe  线框

    始终显示剔除几何体的线框边界框，而不管主视口着色模式如何。
  - Shaded  阴影

    始终显示剔除几何体的着色边界框，而不管主视口着色模式如何。
  - Current Shading Mode  当前着色模式

    Use wireframe bounding boxes when the geometry is being wireframe, or shaded if the geometry is being drawn shaded. 当几何体为线框时，使用线框边界框，如果几何体绘制为阴影，则使用 shanished。
- Optimize Packed Geometry  优化填充几何体

  对打包的几何体执行一系列优化，使其显示速度更快。这样做的缺点是线框表示将不再与原始几何体的拓扑匹配，并且初始处理几何体所需的时间会稍长一些。

<a name="s-a0bdfddb0"></a>

##### Crowd Agents  Crowd 代理

LOD Agent Reduction  LOD 代理减少

启用后，会自动为代理形状生成一系列减少的多边形细节级别，并根据代理与摄像机的距离交换它们。这样做是为了加快远距离代理的显示速度。每个级别的多边形数量是前一个级别的一半。滑块越靠近 Performance 侧，Houdini 生成的低多边形级别就越多。

Shape Point Cutoff  形状点截止

启用 LOD 代理减少 （LOD Agent Reduction） 时，在减少的多边形模型中生成的多边形的最小数量。Houdini 不会生成少于此数量的多边形的任何细节级别。

Max LOD Levels  最大 LOD 级别

启用 LOD Agent Reduction 时生成的最大降低细节级别数。例如，如果代理模型有 100000 个多边形，Max LOD Levels 为 4，则 Houdini 将仅生成多边形计数为 50000、25000、12500 和 6250 的关卡。请注意，如果 Houdini 达到 Shape Point Cutoff （形状点截止），它实际上可能不会生成这么多关卡。

Base LOD Level

用于显示最近的代理的降低细节级别。默认值为 0，它使用原始模型。值为 1 时，即使代理靠近摄像机，也会使用第一个降低的细节级别（多边形数量是原始模型的一半）。这使您可以快速、大幅地减少人群场景的总体多边形数量，以获得更好的显示性能。

Single Bone Deform

选择按所有骨骼权重（最多 4 个）变形代理模型，或者通过仅基于最高权重的骨骼进行变形来优化性能。

Disabled  禁用

Always use full deformation (best quality). 始终使用完全变形 （最佳质量）。

Reduced LOD Agents Only  仅减少 LOD 代理

使用完全变形可获得主要细节级别，使用单个骨骼变形可降低细节级别。

Always Enabled  始终启用

Always use single bone deformation (fastest). 始终使用单骨骼变形 （最快）。

Wireframe Display  线框显示

Agent rigs can be displayed in several ways when in wireframe mode. 在线框模式下，代理远程测试机组 （Agent Rig） 可以通过多种方式显示。

Line  线

Rig joints are connected with a line segment. This can be faster than the <strong>Bone</strong> display, depending on the graphics hardware. 装备关节通过线段连接。这可能比 Bone 显示更快，具体取决于图形硬件。

Bone  骨

Rig joints are connected with shaded bones (default). 装备关节与着色骨骼连接（默认）。

Enable Blend Shapes  启用 Blend Shapes

Turns on blend shape deformation for agent shapes at the primary level of detail. This can be turned off to improve performance. 在主要细节级别为代理形状启用混合变形。可以关闭此选项以提高性能。

<a name="s-66dddf671"></a>

##### APEX Characters  APEX 角色

Enable APEX Character Deformation 启用 APEX 角色变形

启用此选项后，如果显示的几何体包含带有动画的压缩角色场景，则视口将评估场景并显示变形角色的形状。这可用于查看动画角色，而无需进入动画状态或附加 APEX 场景调用 SOP（有关更多信息，请参阅动画工作流程）。

视口还检测仅通过蒙皮变形的几何体（sop：：bonedeform 回调），并对该几何体执行 GPU 加速的蒙皮（在显示几何体时，在 GPU 上运行相当于 sop：：bonedeform）的蒙皮。如果几何体被其他回调修改，则 APEX 图形的输出几何体在发送到 GPU 进行显示之前会对其进行评估。

Note 注意

此显示选项仅支持 Vulkan 视口渲染器。

[^n401-1]: 在 Geometry 对象内

[^n401-2]: 在 Geometry 对象内

返回主章　[界面、快捷键、工程与环境变量](../01-界面、快捷键、工程与环境变量.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
