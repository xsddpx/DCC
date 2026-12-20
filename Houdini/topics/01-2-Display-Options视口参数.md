[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Display Options 视口参数

系统梳理 Houdini 3D 视口 `Display Options`（快捷键 `D`）全部 12 个选项卡的参数含义、可视化排查手段与显存/性能优化要点，涵盖几何标记、参考线、体积与粒子显示、裁剪与景深、灯光阴影、材质样式表、雾效、2D/3D 纹理缓存及大场景剔除。

[入口与多视口控制](#s-0f5f32302) · [标记与显示类别（Markers）](#s-4abac91de) · [参考线、可视化与 LOP 渲染](#s-974b19632) · [几何体、体积与粒子（Geometry）](#s-f12ca0428) · [场景、相机、网格与背景](#s-bb210a2fc) · [灯光、材质与雾效](#s-05f856047) · [纹理缓存与大场景优化](#s-fa9d72f66)

---

<a name="s-0f5f32302"></a>

## 一、入口与多视口控制

- 官方文档：[Display Options (3D viewer) · SideFX](https://www.sidefx.com/docs/houdini/ref/windows/displayopts_3d.html#:~:text=Current%20Model%20Geometry.%20Display%20options%20for%20the%20selected) · [Viewing the scene · SideFX](https://www.sidefx.com/docs/houdini/basics/view.html)

将鼠标悬停在 3D 视口内按 **`D`** 即可打开 **Display Options** 窗口。

- **全局同步（默认）**：窗口底部的 `Apply operations to all split views` 勾选时，所有修改会同步生效到全部拆分视口。
- **单视口独立配置**：将鼠标移到目标分屏视口上按 **`N`** 将其设为活动视口（右上角菜单高亮为黄色），再按 `D` 并取消勾选 `Apply operations to all split views`，即可只修改当前分屏的显示选项。
- **高频快捷入口**：在多视口布局下，着色模式、透视/正交切换等常用设置可直接通过视口右上角的 **Viewport Options** 与 **Camera / Light** 菜单调整，不必每次打开完整窗口。

![视口右上角 Viewport Options 与 Camera/Light 菜单位置](../../media/b5745389a95fb6.png)
*视口右上角的 Viewport Options（如 Persp）与 Camera/Light（如 No cam）快捷菜单*

---

<a name="s-4abac91de"></a>

## 二、标记与显示类别（Markers）

![Markers 选项卡界面](../../media/480eb6cbfddb45.png)
*Display Options → Markers 选项卡界面*

### 1. 显示对象类别与工具栏联动

`Markers` 选项卡顶部允许按 6 类几何显示角色分别定制标记与绘制方式：

| 类别（Set display options for） | 作用范围与说明 |
| :--- | :--- |
| **Scene Geometry** | `/obj` 场景层级中未选中的常规对象显示设置。 |
| **Selected Scene Geometry** | `/obj` 场景层级中当前选中对象的显示设置。 |
| **Ghost Scene Geometry** | 进入 Geometry（SOP）节点内部并开启重影显示（Ghost Other Objects）时，场景中其他外部对象的半透明重影显示设置。 |
| **Display Model Geometry** | Geometry（SOP）层级中，带有 **Display 标志**（蓝色）节点的输出几何体显示设置。 |
| **Current Model Geometry** | Geometry（SOP）层级中，当前选中但**未开启 Display 标志**的节点输出显示设置（默认以线框叠加在显示节点之上，便于编辑时对照预览）。 |
| **Template Model Geometry** | Geometry（SOP）层级中，带有 **Template 标志**（粉色）的模板参考几何体显示设置。 |

![视口外部对象重影显示切换菜单](../../media/aae42938bce000.png)
*进入 SOP 层级后可在视口切换 Show All / Ghost Other / Hide Other Objects*

- **Use**：可直接沿用其他类别的标记配置；如需为当前类别独立配置，选择 `Unique settings`。
- **Link Toolbar**：勾选后，视口右侧显示工具栏上的快捷按钮会联动控制当前类别的设置。例如编辑 `Ghost Scene Geometry` 时若勾选了 `Link Toolbar`，点击右侧工具栏的 `Display Point Numbers` 按钮会同步开关重影几何体的点号；取消勾选后，重影几何体将严格遵循 `Display Options` 里的独立设定，不受右侧工具栏按钮影响。

#### 标记类型可见性菜单（Marker type visibility menu）

多数标记选项右侧都带有可见性图标，可细粒度限制标记范围，避免视口过于杂乱：

| 可见性模式 | 说明 |
| :--- | :--- |
| **Always visible** | 在所有可见几何组件上持续显示标记。 |
| **Only selected components** | 仅在当前选中的组件（点、图元、顶点）上显示标记。 |
| **Area around pointer** | 仅在鼠标指针周边区域内显示标记。 |
| **Under pointer only** | 仅显示鼠标指针正下方单个组件上的标记。 |

### 2. 点、图元与顶点标记（Points / Primitives / Vertices）

#### Points（点）

| 参数 | 说明 |
| :--- | :--- |
| **Normals** | 从点位置绘出法线方向短线（长度由 `Guides` 选项卡的 `Scale Normal` 控制）。若点本身无 `N` 属性，Houdini 会以较暗颜色绘制视口/渲染器自动生成的临时法线。 |
| **UV coords** | 在点位置旁显示该点的 UV 纹理坐标值。 |
| **XYZ coords** | 在点位置旁显示 3D 世界/局部坐标（三组小数极易遮挡画面，建议配合可见性菜单限制范围）。 |
| **Trails** | 读取点的速度向量属性 `v`，从当前点向回绘制至上一帧位置的拖尾线段（长度由 `Guides` 选项卡的 `Scale Vectors` 缩放）。 |
| **Coincident** | 当多个点在**屏幕空间**重叠时，显示重叠点数（如 3 点重合则显示 `3`）。仅适合模型占据视口较大面积时局部排查；模型过远或过小会产生大量无效重叠读数，**切勿对整个场景全局开启**，建议仅用于显示模型或选中对象。 |

#### Primitives（图元）

图元涵盖多边形面、曲线、NURBS 曲面，以及 Metaball、基本体形状和群体代理（Crowd Agents）等类型。

| 参数 | 说明 |
| :--- | :--- |
| **Hulls** | 绘制 NURBS、Bezier 曲面/曲线及 Metaball 的控制外壳线（控制笼）。场景含大量此类几何体时，用外壳代替完整曲面可大幅减轻视觉杂乱并提速。 |
| **Breakpoints** | 在 NURBS 与 Bezier 曲线/曲面上显示断点（编辑点）。 |
| **Profile curves** | 在 NURBS 曲面上绘制修剪轮廓曲线（Profile Curve）。 |
| **Profile numbers** | 在修剪轮廓曲线起点旁标注编号（从 `0` 开始）。 |
| **Tint Backfaces** | 为多边形背面叠加着色，便于快速区分正反面法线朝向。 |

#### Vertices（顶点）

| 参数 | 说明 |
| :--- | :--- |
| **Markers** | 绘制顶点小方块；多边形面上的顶点会略微向面内偏移以区分共享同一点的不同顶点（未选中为空心框，选中为实心框）。 |
| **Numbers** | 在顶点旁显示顶点编号，不同多边形的顶点编号以轻微色差区分。 |
| **Normals** | 绘制顶点法线方向（需存在顶点 `N` 属性），不同面以轻微色差区分；长度由 `Guides → Scale Normal` 控制。 |
| **UV coords** | 在顶点标记旁显示该顶点的 UV 纹理坐标。 |
| **UV Backfaces** | 在 UV 视口中为背面多边形填充特殊提示色，便于排查翻转的 UV 面。 |
| **UV Overlap** | 在 UV 视口中高亮填充多个图元相互重叠的 UV 区域。 |

### 3. 绘制模式、边界与 UV 显示（Draw / Boundaries / UV Display）

#### Draw（绘制模式）

控制当前显示类别下曲面的着色与叠加外观：

| 参数 | 说明 |
| :--- | :--- |
| **Draw** | 为当前类别指定独立的着色模式（例如场景几何体用平滑着色、模板几何体用线框）。 |
| **Lock Shading Mode** | 锁定当前类别的着色模式，使其忽略视口全局着色切换。模板几何体默认勾选此项，切换实体/线框不会改变模板外观。 |
| **Ghosted** | 以灰色弱化样式绘制曲线与曲面。 |
| **Faded** | 淡化显示，忽略几何体上的颜色属性（`Cd`）及贴图，改用默认线框色与默认材质（常用于模板几何体，默认值在 `Material` 选项卡配置）。 |
| **Draw as X-Ray** | 穿透前景表面，以线框形式显示被其他曲面遮挡的几何体。 |
| **Allow Lighting** | 允许灯光作用于当前类别的几何体，可覆写视口的光照设置。 |

#### Boundaries（开放边界与 UV 孤岛边）

`3D Boundaries` 用于高亮网格未共享的开放边，`UV Boundaries` 用于高亮 UV 孤岛接缝边，两者均提供以下 4 种作用域：

| 模式 | 3D Boundaries 效果 | UV Boundaries 效果 |
| :--- | :--- | :--- |
| **Off** | 不高亮开放边。 | 不高亮 UV 孤岛边。 |
| **All Views** | 在所有类型视口中高亮开放边。 | 在所有类型视口中高亮 UV 孤岛边。 |
| **3D View Only** | 仅在 3D 视口中绘制开放边。 | 仅在 3D 视口中绘制 UV 孤岛边。 |
| **UV View Only** | 仅在 UV 视口中绘制开放边。 | 仅在 UV 视口中绘制 UV 孤岛边。 |

> [!NOTE]
> 开启 `3D Boundaries` 或 `UV Boundaries` 会强制 Houdini 对几何体做额外的拓扑边界计算；静止旋转视角时通常较流畅，但可能会明显拖慢时间线动画播放速度。

#### UV Display（UV 可视化）

| 参数 | 说明 |
| :--- | :--- |
| **UV Attribute** | 指定用于 UV 边界高亮与 UV 贴图预览的几何属性名（通常为 `uv`）。 |
| **Show UV Map** | 启用后使用棋盘格/测试贴图可视化 UV。仅对**拥有 UV 属性且未分配材质**的几何体生效（若已赋材质，可临时关闭视口材质显示以查看此预览）。 |
| **UV Map Scale** | 预览 UV 贴图时缩放 UV 坐标比例（不影响真实材质贴图）。 |
| **Auto Detect UV Attribute Type** | 在 UV 编辑器视口中自动识别 UV 属性所属级别（点或顶点）。 |
| **UV Viewport Attribute Type** | 关闭自动识别后，手动指定 UV 视口读取的属性类型。 |

---

<a name="s-974b19632"></a>

## 三、参考线、可视化与 LOP 渲染（Guides / Visualize / Render）

### 1. Guides（参考线与辅助信息）

![Guides 选项卡界面](../../media/c9b5f0cb456191.png)
*Display Options → Guides 选项卡界面*

#### 坐标轴、安全框与对象显示开关

| 参数 | 说明 |
| :--- | :--- |
| **Floating gnomon** | 在视口左下角显示悬浮世界坐标轴（Gnomon）。 |
| **Origin gnomon** | 在世界原点 `(0, 0, 0)` 处绘制坐标轴。 |
| **Particle gnomon** | 在粒子系统原点绘制小坐标轴；若粒子开启 `Display Particle Axes` 且带质心属性 `com`，则同步显示质心。 |
| **View pivot** | 在世界空间中标出当前视口旋转翻滚所围绕的中心支点。 |
| **Group and attribute list** | 在视口右上角显示当前几何体的组与属性列表浮窗。 |
| **Video safe areas** | 叠加画面安全框（Action Safe）与字幕安全框（Title Safe）矩形。 |
| **Field guides** | 叠加传统赛璐珞动画定位网格，便于跨帧肉眼对齐构图与参考点。 |
| **Camera view mask** | 显示当前相机的画幅遮罩与叠层。相机的遮罩控制参数（默认 1.85 纵横比）出厂处于隐藏状态，需在 Camera 参数面板右上角齿轮菜单执行 `Edit Rendering Parameters`，添加 `For rendering ▸ Viewport ▸ View Mask` 后即可调节。 |
| **XZ / XY / YZ Reference Planes** | 在原点处分别绘制 `20 × 20` 的三向参考网格平面。 |
| **Node guides** | 显示节点生成的辅助导向几何（如风场方向箭头）。 |
| **Node handles** | 显示节点创建的交互操控手柄（如相机、灯光或变形手柄）。 |
| **Follow selection mask** | 跟随选择模式自动显现对应组件标记（例如切到选点模式时自动显示点标记）。 |
| **IK Critical zone** | 显示骨骼 IK 解算的关键边界参考线。 |
| **Object names** | 在各对象的局部原点绘制节点名称（如 `lamp`）。 |
| **Object paths** | 在各对象的局部原点绘制完整节点路径（如 `/obj/subnet1/lamp`）。 |
| **Displayed nodes** | 控制是否绘制对象的 Display 显示几何体。 |
| **Current geometry** | 控制是否绘制当前选中但非 Display 节点的几何体。 |
| **Template Geometry** | 控制是否绘制模板（Template）几何体。 |
| **Selectable templates** | 控制是否绘制开启了可选模板标志（Selectable Template）的节点几何体。 |

#### Additional Information（状态与性能叠层）

| 参数 | 说明 |
| :--- | :--- |
| **Draw Time** | 在视口角落显示帧率（FPS）、单帧绘制耗时与累计时间，用于排查视口性能瓶颈。FPS 显示上限锁定在 `120`，避免极高帧率产生误导。 |
| **Render Time** | 显示当前渲染器报告的渲染耗时与进度（**仅 LOP 层级支持**）。 |
| **Render Stats** | 显示由 `usd_renderers.py` 定义的渲染器统计信息（**仅 LOP 层级支持**）。 |
| **Geometry information** | 在视口右下角显示当前场景/模型的拓扑统计（如总面数与当前选中面数）。 |

#### Selection（选区高亮显示）

| 参数 | 选项与说明 |
| :--- | :--- |
| **Object Selection** | 仅作用于 `/obj` 对象级选择，关闭时选中与未选中对象外观一致。提供两种高亮方式：`Wire over Shaded`（叠加彩色线框）与 `Outline`（对象外轮廓描边）。 |
| **Fill Selections** | 仅作用于 SOP 视图。勾选时用高亮色填充选中的面；关闭后仅高亮线框，便于选面时看清表面着色与贴图。影响 `Wireframe Ghost`、`Hidden Line Invisible`、`Hidden Line Ghost`、`Flat Wire Shaded`、`Smooth Wire Shaded`；不影响纯线框（无面）及 `Flat Shaded` / `Smooth Shaded`（始终填充）。 |
| **Closure Selections** | 仅作用于 SOP 视图，用次级高亮色标出所选组件归属的图元（排查 NURBS / Bezier 控制点归属尤为实用）：`Hide`（不显示）、`Hull Geometry Only`（默认，仅高亮含选中控制点的 NURBS/Bezier 曲面）、`Show`（高亮所有关联图元，如选点时连带高亮共享该点的多边形面）。 |
| **Display style** | **仅 LOP 视图可用**，选择使用纯色填充还是外轮廓描边来指示选中的 USD 图元。 |

#### Guide Sizes（参考线与标记尺寸）

| 参数 | 说明 |
| :--- | :--- |
| **Auto DPI Scale** | 按显示器 DPI 自动缩放全部参考线尺寸；取消勾选后可手动缩放（不影响参考线字体大小）。 |
| **Scale Normal** | 缩放点/顶点法线标记的线段长度。 |
| **Scale Vectors** | 缩放速度拖尾等向量方向标记的长度。 |
| **Point marker size** | 缩放点位置标记圆点的大小。 |
| **Origin Gnomon size** | 缩放世界原点坐标轴大小（开关由 `Origin gnomon` 控制）。 |
| **Floating Gnomon size** | 缩放左下角悬浮坐标轴大小（开关由 `Floating gnomon` 控制）。 |
| **Guide font** | 控制点编号等视口文本标记的相对字号。 |
| **Handle highlight** | 鼠标悬停交互手柄时的高亮强度：`Off`（无高亮）、`Small`（微亮）、`Normal`（外围明显发光）。 |
| **Offset vertex markers** | 将顶点标记与顶点法线略微向多边形内侧偏移，避免无缝网格的共享点处重叠而难以单独点选；关闭则精确绘制在顶点实际位置。 |

### 2. Visualize（可视化工具管理）

`Visualize` 选项卡用于集中整理和保存全局常用可视化器（Visualizers）：

- 面板**上半部**列出常用可视化器（Common），**下半部**列出当前场景可视化器（Scene），支持增删、组内排序以及跨区拖拽。
- 点击 `Save As Default` 会将常用可视化器列表保存为全局默认配置，在所有新建和打开的工程文件中可用。
- **使用建议**：该选项卡**不会列出 Per-Node（单节点级）可视化器**，因此日常切换与查看场景全部可视化器时，更推荐使用视口右侧显示工具栏上的 **Visualizers** 快捷图标菜单。

### 3. Render（Solaris / LOP 渲染选项卡）

> [!NOTE]
> **仅在查看 LOP（Solaris）层级时出现**，用于集中呈现当前所选 Hydra 渲染代理（Render Delegate）的专属配置。不同渲染器展示的参数项各有差异。

| 参数 | 说明 |
| :--- | :--- |
| **Crop Render images to Camera Aspect** | 通过相机查看 LOP 场景时，选择渲染整个视口区域或仅渲染相机视锥画幅内区域。开启后图像分辨率锁定，在 2D 视图中平移和缩放画面不会改变输出分辨率，也不会触发渲染器重新开始渲染。 |
| **Revert to Renderer Defaults** | 将当前渲染器的全部参数恢复为出厂默认值。 |
| **Image Resolution** | 指定启用画幅裁剪或使用 `Image` 视口模式时的分辨率来源：`Viewport Size`（取视口内相机视锥区域分辨率）、`Render Settings Prim`（读取当前 Render Settings 图元设置，缺失时回退视口大小）、`Fixed Size`（仅 `Image` 视口可用，手动指定固定宽高）。以上任意来源均可进一步按比例降采样（从全分辨率至 `1/16`）以加速交互预览。 |

- **Image 视口模式特性**：以类似 MPlay / Render View 的 2D 固定分辨率图像呈现渲染输出，支持放大检查单像素，以及在视图状态下直接按住 **LMB 拖拽框选 ROI（感兴趣区域）** 做局部加速渲染；该模式禁用 3D 视口导航并隐藏所有手柄、参考线、网格与选区，建议通过绑定相机观察。

---

<a name="s-f12ca0428"></a>

## 四、几何体、体积与粒子（Geometry）

![Geometry 选项卡界面](../../media/918e9a3b15fe46.png)
*Display Options → Geometry 选项卡界面*

### 1. Tessellation（曲面细分与多边形凸化）

| 参数 | 说明 |
| :--- | :--- |
| **Level of Detail** | 调节 Metaball、NURBS 与 Bezier 曲面在视口中的显示细分精度。 |
| **Polygon Convexing** | 将凹多边形自动三角化以确保形态正确：`Fast`（仅在拓扑完全变化时重算凸化，忽略点位置 `P` 变动）；`Accurate`（拓扑或点属性变动均重算，防止变形凹面闪烁）。 |
| **Subdivision Polygon Limit** | 开启对象视口细分后的最大允许面数（单位：百万多边形）。超限时自动降低细分等级直至达标（极端情况可能完全不细分）；调高此上限会显著拉长细分更新与绘制耗时。 |

### 2. Volumes（体积渲染质量与滤波）

**Volume Quality 切片质量分级**（配合 `Scene → HDR Rendering` 可消除色带断层伪影）：

| 模式 | 切片方式与表现 |
| :--- | :--- |
| **Very Low** | 沿单轴绘制平行切片，速度最快，但旋转视角会出现明显跳变（Pop），重叠体积会产生伪影。 |
| **Low** | 绘制平行于视口平面的切片，兼顾数十个体积的交互流畅度，重叠体积混合正确。 |
| **Normal** | 更密集的视口对齐切片，平衡画质与性能。 |
| **High** | 最密集切片并加入随机抖动采样以打散层状切片与 3D 纹理采样痕迹，质量最高但最慢。 |

**体积插值与阴影参数**：

| 参数 | 选项与说明 |
| :--- | :--- |
| **Volume Filtering** | 控制雾体积体素的插值方式：`Off`（仅三线性插值，最快，但低分辨率体积易显块状）；`Non-Interactive`（静止时用高阶插值，翻滚视图、拖手柄或播时间线时回退三线性）；`On`（全程使用高阶 B-Spline 插值，最平滑但最耗性能）。 |
| **Ambient Occlusion** | 雾体积受环境光照射产生的自阴影强度。此默认值会被几何体上的 Detail 属性 `volvis_ambientshadows` 覆写；注意视口默认头灯（Headlight）也会被雾体积视作环境光源。 |

### 3. Wireframe（线框与开放曲线）

| 参数 | 说明 |
| :--- | :--- |
| **Wire Width** | 线框粗细（单位：像素），可用上限取决于 OpenGL 驱动。 |
| **Wire Blend** | 着色叠加线框（Wire-over-Shaded）模式下线框的不透明度（`0` 透明 ~ `1` 不透明）；高密网格调低该值可避免线框盖住表面材质和贴图。 |
| **Interior Wire Alpha** | 内部线框（如四面体网格内部连线）的可见度（`0` 不可见 ~ `1` 与外表面线框相同）。 |
| **Shade Open Curves** | 对开放曲线应用光照着色，制作毛发曲线时非常实用。 |
| **Select wireframe surfaces as if solid** | 在线框模式下，允许像实体一样直接点击面内部区域选中曲面，而不必精准点中边线。 |
| **Wire over packed geometry** | 在着色叠加线框模式下，是否显示打包几何体（Packed Geometry）内部的网格轮廓；关闭后仅视其为整体不绘多边形线框，大幅减轻密集实例的视觉负担。 |

### 4. Particles（粒子与 Sprite 显示）

**Display particles 绘制模式**：

| 模式 | 说明 |
| :--- | :--- |
| **Point** | 固定屏幕像素大小的圆点（由 `Point Size` 控制），近处与远处绘制尺寸一致。 |
| **Pixel** | 单像素点，适合极高密度粒子模拟。 |
| **Line** | 速度条纹线（仅影响粒子，游离点仍绘作点）。 |
| **Disc** | 按世界空间半径（`Disc Size`）绘制实心圆盘，具有近大远小透视关系（仅影响粒子，游离点仍绘作点）。 |
| **Lit Spheres** | 绘制受场景灯光照亮并遵循材质属性的球体。 |

**粒子尺寸、朝向与 Sprite 参数**：

| 参数 | 说明 |
| :--- | :--- |
| **Display Sprites** | 当粒子带有 `sprite` 属性（参见 Sprite 节点）时，在粒子位置渲染精灵贴图。 |
| **Point Size** | `Point` 模式下粒子与独立点的尺寸（单位：像素）。 |
| **Disc Size** | `Disc` 模式下实心圆盘的半径（Houdini 世界单位）。 |
| **Orient Discs/Sprites to N** | 在 `Disc` 或 `Sprite` 模式下使圆盘/精灵朝向对齐粒子法线 `N`；若无 `N` 则自动回退使用粒子速度 `v`。 |
| **Sprite Texture Limit** | 限制 Sprite 贴图在视口中显示的最小与最大分辨率。 |

### 5. Instancing（点实例化与替代代理）

| 参数 | 说明 |
| :--- | :--- |
| **Point Instancing** | 启用 OpenGL 点实例化，在视口中将实例化点替换为引用的目标几何体。可通过降低百分比数值（如设为 `50`）仅将一半点替换为真实几何体，其余一半以替代代理显示以提升帧率。 |
| **Stand-In Geometry** | 当 `Point Instancing` 低于 100% 或点数超过 `Instancing Limit` 时，未实例化点的替代显示方式：`Display off`（隐藏不画）、`Location marker`（显示定位点）、`Bounding box`（显示引用几何体的边界框）。 |

### 6. Normals & Tangents（自动法线与切线生成）

| 参数 | 选项与说明 |
| :--- | :--- |
| **Auto Generate Normals** | 当几何体本身缺少法线属性时自动生成的法线级别：`Point Normals`（按点生成，速度快，但无法在立方体等锐边处表现硬折角）；`Vertex Normals`（按顶点生成，相邻面夹角小于尖角阈值时平滑着色、超过则折边，生成与显示较慢）。 |
| **Cusp Angle** | 顶点法线停止平滑并产生硬边的相邻多边形夹角阈值（单位：度）；当生成模式为 `Point Normals` 时无效。 |
| **Vertex Normal Limit** | 自动顶点法线的面数上限（单位：百万多边形）。超限时视口会自动降级为点法线以避免大型模型持续重算卡死；大型模型若需锐边，建议直接上游挂 `Normal` SOP 预计算顶点法线。 |
| **Auto Generate Tangents** | 材质使用切线空间法线贴图但几何体无切线属性时的自动生成算法（若生成切线与烘焙贴图所用切线不一致，表面可能出现接缝瑕疵）：`MikkT`（标准算法生成高质量均匀切线空间，但在变形模型上计算极慢）；`Fast`（采用与 `PolyFrame` SOP `Two Edges` 相同的快速算法）；`Disable`（不生成切线，禁用切线空间法线贴图效果）。 |

---

<a name="s-bb210a2fc"></a>

## 五、场景、相机、网格与背景（Scene / Camera / Grid / Background）

### 1. Scene（场景画质、信息栏、洋葱皮与色彩校正）

![Scene 选项卡界面](../../media/679c5538c885ca.png)
*Display Options → Scene 选项卡界面*

#### 基础画质与显示（Scene）

| 参数 | 说明 |
| :--- | :--- |
| **Antialiasing Samples** | 抗锯齿采样数，用于平滑线框与多边形边缘。提高此值会增加帧缓冲显存占用：仅在显卡具备 `4GB+` 显存时建议使用高于 `2×` 的模式；超过 `16×` 后性能骤降且画质收益微弱，够用即可。 |
| **HDR Rendering** | 启用高动态范围视口帧缓冲（显存占用翻倍），显著提升体积与透明度渲染质量并消除色带断层；开启后 Flipbook 拍屏也会保留 HDR 图像数据，可搭配下方 LUT 观察超白值。 |
| **Enable X-Ray Drawing** | 当带有 X-Ray 标志的对象（如骨骼、Null）位于实体表面后方时，以穿透线框形式绘制。 |
| **X-Ray Strength** | 控制 X-Ray 穿透线框的显示强度：小于 `1` 变暗，大于 `1` 线条加粗。 |
| **Enable Object Origins** | 在启用原点显示标志的对象局部原点处绘制轴向与枢轴标记。 |

#### 视口角标与菜单（Information）

| 参数 | 说明 |
| :--- | :--- |
| **Show Name** | 在视口右上角显示以视口名命名的视口选项菜单。 |
| **Name** | 设置当前视口名称（例如透视视口默认 `persp1`）。 |
| **Show Camera Name** | 在视口右上角显示相机选项菜单（显示当前绑定相机名；未绑定相机时显示 `no cam`）。 |
| **Show State Status** | 在视口显示当前交互状态（Viewer State）的附加提示文本。 |
| **Show Status Badges** | 在视口菜单旁显示状态图标徽章，快速指示当前生效的关键视口状态。 |

#### 洋葱皮（Onion Skinning）

![洋葱皮多帧残影显示效果](../../media/598e3ae35b5867.jpg)
*Onion Skinning 在视口中前后帧对比显示效果*

| 参数 | 说明 |
| :--- | :--- |
| **Allow Onion Skinning** | 全局总开关：允许已启用 `Onion Skinning` 参数的几何对象在视口中显示前后帧半透残影，可一键关闭全场景洋葱皮而不必逐个修改对象参数。 |
| **Frames Before** | 显示当前帧之后的未来帧残影数量，可用独立色板着色以区分过去帧。 |
| **Frames After** | 显示当前帧之前的过去帧残影数量，可用独立色板着色以区分未来帧。 |
| **Frame Increment** | 相邻残影之间的帧间隔（`1` 为逐帧紧密排列；快动作适合小间隔，慢动作适合大间隔）。 |
| **Skin Opacity** | 洋葱皮残影的不透明度（`1` 为完全不透明，越接近 `0` 越通透）。 |

#### 色彩校正与分屏布局（Color Correction & Viewport Split）

| 分组 | 参数 | 说明 |
| :--- | :--- | :--- |
| **Color Correction** | **Gamma** | 对视口中的用户几何体应用 Gamma 校正（不影响参考线、手柄等 UI 元素）。 |
| **Color Correction** | **LUT** | 在应用 Gamma 之后，对几何体叠加指定的查找表（LUT）。 |
| **Color Correction** | **Apply to Background Image** | 将 Gamma 与 LUT 校正同步应用到背景图像。 |
| **Viewport Split** | **分屏比例 / Reset** | 以总查看器空间的比例调节多视口分割线位置（也可直接在视口拖拽分隔线）；`Reset` 将当前分屏布局还原为默认比例。 |

### 2. Camera（视口相机、裁剪面、OpenGL 景深与前景合成）

![Camera 选项卡界面](../../media/4082fcef0d9204.png)
*Display Options → Camera 选项卡界面*

> [!NOTE]
> `Camera` 选项卡中的参数**仅作用于当前活动（Active）分屏视口**。将鼠标移到目标分屏按 `N` 即可激活（菜单变黄）。

#### 相机参数与裁剪面（Camera & Clipping）

| 参数 | 说明 |
| :--- | :--- |
| **View Type** | 切换当前视口类型：`Perspective`（透视）、`UV` 或正交方向视图（如 `Front`）。 |
| **Field of View** | 默认视口相机的水平视野角（单位：度）；通过场景相机观看时此项无效。 |
| **Aspect Ratio** | 视口宽高比（如 `16:9` 对应 `1.777`）；仅在未绑定场景相机时生效。 |
| **Crop Offset** | 在 `0..1` 屏幕空间中设定裁剪区域中心，默认为视口中心 `(0.5, 0.5)`。 |
| **Crop Size** | 在 `0..1` 屏幕空间中设定裁剪区域大小，默认为 `(1, 1)`（无缩放）。 |
| **View Mask Opacity** | 通过相机观看时，画面外非渲染区域遮罩的不透明度（`0` 全透明，中等值为半透灰，`1` 纯黑不透明）。 |
| **Stereo Display Mode** | 立体图像的显示模式（如 MPlay / 立体查看；水平隔行模式可配被动偏振眼镜观看）。 |
| **Homing automatically adjusts** | 决定执行视口归位（Home）时是否自动调整近/远裁剪面；若手动设定了精确裁剪值，可关闭以避免被归位改写。 |
| **Near / Far Clipping Planes** | 视口可见几何体的最近与最远距离，超出该范围的几何体会被裁剪隐藏。 |
| **Minimum Home Size** | 执行归位操作时将小于此尺寸的几何体视为该尺寸（Houdini 单位），避免聚焦单点或极小物体时相机贴死或大幅跳变。 |

> [!WARNING]
> **GPU Z-Buffer 裁剪比红线**
> `Far / Near` 裁剪面比值不应超过 **`1,000,000`（一百万）**。若设置范围超过该比值，Houdini 会强制向外推远 `Near` 近裁剪面以维持 `1,000,000` 的上限，防止产生深度缓冲精度不足导致的破面闪烁（Z-Fighting）。

#### 视口景深与散景（Depth of Field）

以下景深参数仅影响 **OpenGL 视口**与 **OpenGL ROP** 输出，不影响 Mantra / Karma 等离线渲染器。

![OpenGL 视口景深与散景效果示意](../../media/038b53162296eb.jpg)
*启用 Camera Depth of Field 后的 OpenGL 视口景深与散景效果*

| 参数 | 说明 |
| :--- | :--- |
| **Camera Depth of Field** | 通过场景相机观看时在 OpenGL 视口中实时模拟景深，焦外范围由相机的 `F-Stop` 参数控制（**`F-Stop` 必须非零**才会产生景深）。该效果属于屏幕后处理模糊，速度极快，但在大面积强模糊区域无法模拟被遮挡物体背后的光线扩散。 |
| **Bokeh** | 为失焦亮点模拟散景光斑（**需要 GPU 与系统支持 OpenGL 4.4+**）：`None`（关闭）、`Circular`（圆形或配合 Aspect 生成椭圆形）、`From File`（用外部图像定义光斑形状，亮且不透明像素决定形状、彩色图会染色）、`From COP`（直接读取合成节点输出，须位于颜色平面 `C`）。 |
| **Bokeh Aspect** | 拉伸散景光斑纵横比：`1` 不拉伸，大于 `1` 水平拉伸，小于 `1` 垂直拉伸。 |
| **Bokeh Boost** | 增强散景高光热点亮度，并在整体画面中产生更多散景光斑。 |

#### 前景图像与深度合成（Foreground Image）

| 参数 | 说明 |
| :--- | :--- |
| **Display Camera Foreground Image** | 显示相机对象上配置的前景图（磁盘图像或 COP 引用），默认叠加在常规几何体前方。 |
| **Depth Plane** | 启用后读取图像文件或 COP 中指定名称的深度 AOV 平面，将前景图与视口 3D 几何体做 Z 深度遮挡合成（前景图需来自同一相机，适合用渲染图替代极高面数场景资产以节省内存与绘制耗时）。 |
| **Depth Style** | 指定深度平面的数值编码格式：`Linear Depth`（单通道正距离）、`NDC Depth`（归一化 `-1..1` 从近到远）、`OpenGL Depth`（归一化 `0..1` 从近到远）、`Camera Position`（相机空间 XYZ）、`World Position`（世界空间 XYZ）。 |
| **Opacity** | 降低前景图不透明度以便透视观察后方几何体。 |

### 3. Grid（正交网格与 UV 纹理网格）

![Grid 选项卡界面](../../media/8c0d00c149bf19.png)
*Display Options → Grid 选项卡界面*

#### 3D 正交网格（3D Ortho）

此处仅控制**正交视口**的网格；透视视口中的网格请前往 `Guides` 选项卡启用 `XZ / XY / YZ Reference Planes`。

| 参数 | 说明 |
| :--- | :--- |
| **Display Ortho Grid** | 控制正交视口是否显示背景网格。 |
| **Grid Offset** | 网格原点相对世界原点的 `X / Y / Z` 偏移量。 |
| **Grid Spacing** | 网格线在水平与垂直方向的间距（Houdini 单位）。 |
| **Grid Ruler** | 每隔 `n` 条网格线绘制一条加粗主标尺线；设为 `0` 关闭加粗。 |

#### UV 编辑器网格（Texture Viewport）

| 参数 | 说明 |
| :--- | :--- |
| **Display Reference Grid** | 按 `Grid Spacing` 显示 UV 参考网格。 |
| **Grid Spacing** | UV 网格线间距（UV 坐标单位）。 |
| **Display Grid Over Image** | 在 UV 背景贴图上方按像素间距与偏移叠加像素网格。 |
| **Grid Pixel Spacing / Grid Pixel Offset** | 像素网格的大小与偏移量（像素单位），支持小数（如偏移 `0.5` 可对齐像素中心）。 |
| **Clamp Grid to Image** | 仅在背景贴图边界范围内绘制网格，不向外延伸。 |
| **Display Tile Boundaries** | 绘制 `0–1` 纹理象限平铺边框线。 |

### 4. Background（配色方案、背景图与参考视频）

![Background 选项卡界面](../../media/a2a6894039a776.png)
*Display Options → Background 选项卡界面*

#### 全局背景设置

| 参数 | 说明 |
| :--- | :--- |
| **Color Scheme** | 切换视口背景配色方案（如深色、浅色、灰色等）。 |
| **Display Environment Lights as Backgrounds** | 在所有视口中将环境灯光贴图显示为背景（需环境灯光自身的 `Enable light in viewport` 处于开启状态）。 |
| **Display Background Image/Video** | 在视口背景显示参考图或视频（适合描图对齐与实拍合成预览）。锁定到相机时自动采用相机的 `Background Image` 参数，未绑定相机时则读取下方设置。 |
| **Use Texture Filtering** | 对背景图/视频启用纹理滤波，放大时呈现平滑过渡而非锯齿像素块。 |
| **Apply Zoom to Background** | 缩放视口时同步缩放背景图/视频（启用 `Auto-Place Image` 时会忽略本项）。 |
| **Disk File / COP Image** | 选择本地文件或 COP 节点作为背景源。Houdini 使用 OCIO 进行色彩管理，并会尝试按文件名（如 `myimage-srgb.exr`）或格式自动推断色彩空间。 |
| **Minimum / Maximum UV** | 设定 UV 视口在水平（U）与垂直（V）方向显示的最小与最大范围。 |

#### 静态图像与环境贴图（General）

| 参数 | 说明 |
| :--- | :--- |
| **Environment Map** | 将背景图作为 360° 环境贴图绘制（需经纬全景图或 6 面立方体贴图），而非 2D 平面图。 |
| **Auto-Place Image** | 自动缩放图像适配视口（不适用于 UV 视口）；关闭后可通过下方偏移与缩放手动定位。 |
| **Fit Mode** | 开启 `Auto-Place Image` 时的视口适配方式；关闭自动置入时忽略。 |
| **Image Offset / Image Scale** | 关闭 `Auto-Place Image` 时手动控制背景位置与比例（`1` 为原图尺寸，`0.5` 为一半大小；不适用于 UV 视口）。 |
| **Opacity** | 背景图/视频的不透明度（默认 `1`，数值越低越透明）。 |
| **Brightness** | 背景图/视频亮度乘数（默认 `1`，小于 `1` 变暗，大于 `1` 提亮）。 |
| **Image Quality** | 通过下采样调节背景图显示保真度；调低可节省显存占用。 |

#### 背景视频播放（Video）

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| **Clip Start / End** | `1, 1` | 背景视频截取的首尾帧范围；点 `Trim`（修剪）可打开预览框选，`Reset` 重置默认值。 |
| **Playback Start Frame** | `10` | 时间轴（Playbar）上开始显示并播放该背景视频的起始帧。 |
| **Playback Speed** | `1` | 播放期间背景视频的倍速系数。 |
| **Frame Rate** | `24` | 将视频自身帧率映射到场景全局 FPS（Global Animation Options）。例如设为 `1` 而全局 FPS 为 `24` 时，场景每走 24 帧视频前进 1 帧；设为 `60` 而全局 FPS 为 `30` 时，场景每走 1 帧视频前进 2 帧。 |
| **Color Space** | `sRGB - Texture` | 应用于背景视频的色彩空间。 |

---

<a name="s-05f856047"></a>

## 六、灯光、材质与雾效（Lights / Material / Fog）

### 1. Lights（照明、头灯、阴影与反射）

![Lights 选项卡完整界面](../../media/9b686b99d00e6c.png)
*Display Options → Lights 选项卡界面（若显卡不支持某些特性，对应控件会自动禁用）*

#### 照明质量与采样（Lighting）

![Lighting 照明与阴影配置区界面](../../media/5c938480817696.png)
*Lights 选项卡中 Lighting、Headlight、Shadows 与 Reflections 四大分区布局*

**Quality 照明模式分级**：

| 模式 | 说明 |
| :--- | :--- |
| **No lighting** | 忽略全部灯光，以恒定亮度显示对象。 |
| **Headlight Only** | 忽略场景灯光，仅使用绑定在相机上的单一平行头灯照亮对象（方向在 `Headlight` 中设定）。 |
| **Normal Lighting** | 使用场景灯光照亮对象（**仅 OpenGL 渲染器可用**）。 |
| **Full Lighting** | 使用场景全部灯光照亮几何体（OpenGL 渲染器中称为 **High Quality Lighting**）。 |
| **Full Lighting with Shadows** | 启用全光照并绘制投射阴影，画质最高但速度更慢、显存占用更高（OpenGL 中称为 **High Quality Lighting with Shadows**）。 |

**光照通道与采样限制**：

| 参数 | 说明 |
| :--- | :--- |
| **Diffuse / Ambient / Specular / Emission** | 分别独立开关表面的直接漫反射、环境光、镜面高光与自发光（辉光）通道。 |
| **Max Light Count** | 限制参与视口着色的最大光源数量以提升帧率，优先保留强度最高的光源。 |
| **Light Sampling** | 高质量照明下渲染面光与环境光的采样数；越大越精准，开销略增。 |
| **Max Light Samples** | 限制所有光源的视口总采样数上限，防止多灯场景拖垮交互帧率。 |
| **Fast Interactive Sampling** | 翻滚视口、拖拽手柄或播放时间线时自动减少高质量照明采样数以保持流畅，交互期间光照观感可能略有变化。 |

> [!NOTE]
> - 灯光位置、方向或投影每次变化都会触发阴影贴图重算，频繁调光时建议暂时关闭阴影以保证交互流畅。
> - **仅限 OpenGL**：`High Quality Lighting` 模式不支持 `Flat Shaded`（强制使用平滑着色），且仅对**透视视图**生效，正交视图会自动回退为普通照明。

#### 默认头灯（Headlight）

| 参数 | 说明 |
| :--- | :--- |
| **Intensity** | `Headlight Only` 模式下默认头灯的亮度强度。 |
| **Direction** | 头灯（平行光）相对于相机的照射方向，默认位于相机右后上方。 |
| **Specular Highlights** | 头灯模式下是否显示镜面高光；关闭后头灯仅产生漫反射照明。 |
| **Headlight Occlusion** | 在头灯照明之后叠加屏幕环境光遮蔽通道，增强结构转折对比度与立体感。 |

#### 阴影与环境光遮蔽（Shadows）

| 参数 | 说明 |
| :--- | :--- |
| **Ambient Occlusion** | 在高质量照明下开启屏幕空间环境光遮蔽（SSAO），压暗拐角与凹陷处（会降低显示性能）。数值同时控制遮蔽质量与作用范围；注意修改场景文件的 `Unit Length` 会改变 AO 实际影响半径。 |
| **Shadow Quality** | `Point`（全灯光按点光源算硬阴影，最低开销）、`Antialiased Point`（柔化硬阴影贴图锯齿）、`Area`（面光使用多张阴影贴图模拟软阴影、环境光加采样，移动面光交互变慢）、`Antialiased Area`（进一步柔化软阴影边缘锯齿）。 |
| **Sensitivity** | 消除表面摩尔纹或“阴影粉刺（Shadow Acne）”的双值偏移：调大**第 1 个值**修复与光线呈掠射角表面的自阴影瑕疵，调大**第 2 个值**修复垂直正对光线表面的瑕疵。 |
| **Light Map Size** | 控制阴影贴图分辨率（越大阴影越锐利精细，显存与计算开销越高）：`Override Light Map Size` 忽略单灯设定强制统一为指定方形分辨率；`Use Light Map Size up to` 沿用各灯设定但限制最大分辨率（非正方形阴影贴图取宽度作为方形边长）。 |
| **Shadowmap Memory / Time** | 限制阴影贴图生成的最大显存（MB）与耗时上限（ms）；超过耗时上限时系统会将剩余重绘排队，分批刷新局部场景。 |

#### 立方体贴图反射（Reflections）

| 参数 | 说明 |
| :--- | :--- |
| **Enable Reflections** | 为材质参数 `GL Reflect > 0` 的反射对象生成环境反射：临时隐藏自身并在其质心处渲染场景为立方体贴图来模拟反射。 |
| **HDR Reflections** | 使用 16 位浮点（FP16）立方体贴图存储高动态范围反射（关闭为 8-bit 0–1 范围）；反射高光更亮但显存消耗翻倍。 |
| **Reflection Map Size** | 立方体贴图单面方形分辨率（像素）；越大越清晰，但生成耗时与显存占用越高。 |
| **Minimum Reflect** | 材质 `GL Reflect` 低于此阈值时视作非反射材质，跳过立方体贴图生成，避免为微弱反射材质浪费算力。 |

### 2. Material（材质效果、默认材质与样式表）

![Material 选项卡界面](../../media/2e019724e244a2.png)
*Display Options → Material 选项卡界面*

#### 材质效果、透明排序与视口置换（Material Effects）

| 参数 | 说明 |
| :--- | :--- |
| **Use Materials** | 启用对象分配的材质着色；关闭后全场景统一使用下方 `Default Material` 着色。 |
| **Show Geometry Color** | 启用后将几何体的 `Cd` 颜色属性与材质颜色相乘。 |
| **Transparency** | 控制带逐像素 Alpha、透明贴图或透明材质的渲染质量，关闭时非零 Alpha 全部按不透明绘制。提供 4 档：`Cutout`（Alpha > 0 即不透明镂空，无额外混合通道，适合广告牌/树叶）、`Low`（仅按对象顺序排序，单对象内部重叠面易穿帮，需手动排对象顺序或在网络末端加 `Sort` SOP）、`Medium`（逐像素深度排序，复杂透明更准确）、`High`（逐像素排序并支持透明阴影，必要时多 Pass 解算多层透明）。 |
| **Displacement & Level** | 使用自适应曲面细分实时绘制置换贴图效果（**需要 OpenGL 4.0**）。`Level` 越低生成三角形越少、帧率越高；大于 `1` 则超出自适应建议密度（受硬件 OpenGL 细分上限约束）。 |

> [!WARNING]
> **视口置换选面错位陷阱**
> 3D 视口在拾取点、边、面时**完全不考虑视口置换带来的位移偏移**。在带置换材质的模型上执行组件选择之前，务必先关闭 `Displacement`。

#### 默认材质与 MatCap（Default Material）

当几何体未分配材质（或关闭 `Use Materials`）时使用以下着色配置：

| 参数 | 说明 |
| :--- | :--- |
| **Material** | `Simple`（无贴图的基础着色器，可调漫反射/高光/环境光/自发光与粗糙度）或 `MatCap`（基于球面材质捕获贴图定义明暗，不受场景灯光影响）。 |
| **Diffuse / Specular / Ambient / Emission** | 无材质表面的默认漫反射色、镜面高光色、环境光色与自发光恒定色。 |
| **Diffuse Rough / Specular Rough** | 无材质表面的默认漫反射粗糙度与镜面高光粗糙度。 |
| **MatCap Texture / Intensity** | `MatCap` 模式下使用的贴图文件路径及其亮度强度乘数。 |

#### 材质样式表与更新策略（Material Assignment）

| 参数 | 说明 |
| :--- | :--- |
| **Apply Material Stylesheets** | 评估并应用作用于对象和几何体的 Material Stylesheets；关闭后样式表不生效但场景更新与绘制更快。 |
| **Apply Per-primitive Stylesheets** | 允许按单个图元级别评估样式表；关闭后仅评估对象级分配。 |
| **Apply Stylesheets to Packed Geometry** | 允许样式表深入作用于打包图元（Packed Primitives）内部的几何子部分；关闭后仅沿用打包图元或对象级分配。 |
| **Use Material Overrides** | 启用来自样式表或 `material_override` 属性的材质参数覆写。 |
| **Single Object Material Limit** | 限制单个对象通过样式表、覆写或 `shop_materialpath` 分配的材质及变体总数上限；超限后的其余图元会回退为默认材质、对象材质或打包图元材质（超限提示可在视口右侧 `Viewport Information` 按钮查看）。 |
| **Material Assignments** | 控制代价较高的材质分配刷新时机：`Always Update`（按需实时更新）、`Disable during Playback`（播放或拖动时间轴时暂停更新以提速）、`Manual`（仅点击 `Update Materials` 时更新）。 |
| **Interactively Update Materials** | 材质参数修改时实时同步到视口；关闭后需手动点击 `Update Materials` 才刷新。 |
| **Update Materials** | 强制重新评估并刷新全部材质、分配与样式表（适合修改了外部样式表脚本文件或关闭自动更新时使用）。 |

### 3. Fog（均匀雾、体积雾、泛光与节点覆盖）

![Fog 选项卡界面](../../media/44fc09802ef18a.png)
*Display Options → Fog 选项卡界面*

> [!NOTE]
> `Fog` 选项卡中的所有雾效与泛光仅影响 **OpenGL 视口**及 **OpenGL ROP** 输出，不会作用于离线渲染器。

#### 均匀雾（Uniform Fog）

通过 OpenGL 后处理按像素深度将雾色混合到画面中，计算极快，不对应真实体积对象且不受普通场景光照影响。建议配合较低 `Density` 增强空间层次感（过高易显得生硬虚假）。

| 参数 | 说明 |
| :--- | :--- |
| **Uniform Fog** | 开关视口后处理均匀大气雾。 |
| **Fog Color** | 设定雾的颜色色调（模拟薄雾、烟气或扬尘）。 |
| **Density** | 控制雾浓度与像素混合比例。与场景尺度强相关（厘米制需相应调整），米制场景建议保持在 `50` 以下避免画面泛白冲毁细节。 |
| **Opacity** | 对最终雾效叠加额外不透明度倍率（`> 1.0` 更浓，`< 1.0` 更淡）。 |
| **Depth Range** | 雾效起止深度（Houdini 距离单位）：起点之前无雾，终点之外深度被钳制到终点浓度。 |
| **Height** | 将雾限制在指定高度之上（Above）或之下（Below），从 `Height` 处开始经 `Falloff` 范围柔和过渡到完整密度。 |
| **Depth Clip** | 超出该深度的像素不再叠加雾气，用于保护天空盒或远景背景图不被雾色盖灰。 |
| **Sun / Sun Intensity** | 读取场景中最亮的平行光（Distant Light）模拟穿透雾层的太阳散射（纯后处理不提供真实照明）：滑块极小值（如 `0.01`）形成锐利日盘，大于 `1` 则在太阳方向大面积染色；`Sun Intensity` 额外调节太阳染色强度。 |

#### 体积雾（Volumetric Fog）

与相机视锥体对齐生成真实体积，能受场景灯光与几何体遮挡产生体积光束（God Rays）与体积阴影。

![OpenGL 视口体积雾光束与阴影效果](../../media/8d6939b3e2f5b8.jpg)
*开启 Volumetric Fog 后灯光与几何体生成的体积光束与阴影效果*

> [!TIP]
> 在视口右侧显示工具栏上，使用 ![鼠标右键图标](../../media/f5e55f194bda33.svg) 右键点击 ![High Quality Lighting 图标](../../media/e7579494a6961f.svg) `High Quality Lighting` 按钮，即可从快捷菜单直接控制体积雾显示。

> [!WARNING]
> **体积雾前提条件与局限**
> 1. 必须在视口开启 `High Quality Lighting`（高质量照明）且 GPU/系统支持 **OpenGL 4.4+**。
> 2. **macOS 平台目前不支持体积雾效果**。
> 3. 当前视口体积雾尚无法与场景中真实的 Volume/VDB 对象完美混合，也不会被真实体积正确遮挡。

| 参数 | 说明 |
| :--- | :--- |
| **Fog Color** | 为雾体积染色（烟、霾、尘埃氛围）。 |
| **Density** | 雾体积密度（与实体 Volume 对象的 `1 = 不透明` 含义不同，类似均匀雾范围，米制场景常用 `1–100`，受场景尺度影响）。 |
| **Quality** | 体积分辨率分级：`Low`（快但粗糙）、`Medium`（画质与性能平衡）、`High` 与 `Very High`（更精细但速度显著变慢）。 |
| **Opacity** | 最终雾结果的额外强度缩放因子（`> 1.0` 加重，`< 1.0` 减轻）。 |
| **Depth Range** | 视锥体内参与照亮体积雾的距离区间（Houdini 单位）；尽量紧贴灯光所在区域，避免在无光空间浪费精度。 |
| **Light Intensity** | 场景灯光照亮体积雾的全局强度倍率（默认 `1`）。若光源存在 `gl_fogintensity` 属性则优先读取该属性；将全局倍率设为 `0` 时，可实现仅让手动添加 `gl_fogintensity` 属性的指定灯光照亮雾气。 |
| **Light Scattering** | 双值散射控制：**第 1 值**控制光线平行视线方向时的亮度，**第 2 值**控制垂直视线方向时的亮度。降低第 1 值可在保留体积光束的同时压暗刺眼光源光晕；可通过给灯光添加 `gl_fogscattering` 属性按灯单独控制。 |

#### 泛光（Bloom）与节点覆盖（Node Override）

| 分组 | 参数 | 说明 |
| :--- | :--- | :--- |
| **Bloom** | **Bloom** | 模拟场景高光亮点周边的柔和大气光晕或镜头泛光，滑块控制基于像素亮度的扩散半径（半径越大整体峰值强度越柔和）。 |
| **Bloom** | **Bloom Intensity** | 增强或减弱泛光亮度。 |
| **Bloom** | **Bloom Threshold** | 触发泛光的亮度阈值（纯白为 `1.0`）；调高该值可减少泛光区域。 |
| **Node Override** | **Node** | 指定带有 Fog Properties 的节点路径来覆写上方 `Uniform Fog`、`Volumetric Fog` 与 `Bloom` 参数。便于在多套氛围预设间一键切换，且**支持对节点参数做关键帧动画**；节点中未包含的属性仍回退读取 Display Options 设置。 |

---

<a name="s-fa9d72f66"></a>

## 七、纹理缓存与大场景优化（Texture / Optimize）

### 1. Texture（纹理渲染、缓存与 2D/3D 显存限制）

![Texture 选项卡界面](../../media/4f5af8e2813f8b.png)
*Display Options → Texture 选项卡界面*

#### 常规过滤开关（General）

| 参数 | 说明 |
| :--- | :--- |
| **Display Textures** | 控制视口是否显示表面贴图；关闭可提升高贴图量场景帧率。 |
| **Multi Texturing** | 显示多层材质的全部贴图层；关闭仅显示第一层贴图以提升性能。 |
| **Projected Textures** | 显示聚光灯投影贴图（见灯光 `Projector map` 参数）。每个聚光灯会增加一次绘制 Pass，仅在 `High Quality` 照明下生效，且不影响透明对象与体积。 |
| **Mipmap Textures** | 生成 Mipmap 多级渐远纹理以消除缩小时的纹理闪烁摩尔纹，**会令纹理显存占用额外增加 50%**。 |
| **Anisotropic Filtering** | 各向异性过滤，改善掠射角（表面几乎平行于视线）贴图的清晰度，调高会略微增加开销。 |

![视口右侧显示工具栏 Material Properties 右键快捷菜单](../../media/0bf053eb663a25.png)
*视口右侧工具栏材质按钮的右键快捷菜单：可一键切换纹理、多纹理、透明、置换、样式表更新、MatCap 与粒子显示样式*

#### 纹理缓存与动态降采样（Texture Cache）

| 参数 | 说明 |
| :--- | :--- |
| **Texture Cache Size** | 2D 与 3D 纹理共享的最大内存缓存上限（MB；纹理始终驻留主内存并与显卡交换，32 位系统有上限限制）。`Clear` 清除所有未用纹理并强制刷新当前在用纹理；`Reload` 检测文件源贴图是否更新并重新加载。 |
| **Single Texture Limit** | 单张纹理允许消耗的最大内存上限（MB），防止超大贴图拖垮性能。默认按显存自动设为 `64–256 MB`，且**不会保存到 `.hip` 文件中**。 |
| **Viewport Texture Use** | 显示当前视口已占用的纹理缓存量；刷新全部缓存可执行主菜单 **`Render ▸ Update Textures`**。 |
| **Dynamically reduce texture scale** | 当视口纹理总量超过缓存上限时，会在每次重绘反复换入换出导致严重卡顿（纹理抖动 Thrashing）。开启后 Houdini 会自动侦测并在下次重绘时动态缩小贴图尺寸以装入缓存。 |
| **Reduce 2D textures / Reduce 3D textures** | 分别控制动态纹理缩放是否作用于 2D 纹理与 3D 纹理，旁边数值框实时显示当前动态缩放比例。 |

#### 2D 纹理分辨率与位深（2D Textures）

| 参数 | 说明 |
| :--- | :--- |
| **Limit Resolution** | 将 2D 贴图（含立方体贴图单面）尺寸限制在指定分辨率内（关闭则以显卡硬件上限为准），降低显存占用但削弱大图清晰度。注意阴影贴图上限在 `Lights` 选项卡单独控制。 |
| **HDR Textures** | 设定贴图色深模式（开启光照时 HDR 贴图着色更准确）：`Full HDR`（32 位浮点，显存为 8 位的 `4×`，旧显卡开销大）、`16b HDR only`（16 位浮点下采样，画质/显存/性能最佳平衡）、`8b SDR`（下采样至 8 位标准动态范围，超白钳制至 `0..1`，HDR 贴图可能显得发灰褪色）、`8b Compressed`（压缩至原体积的 `1/4`–`1/8`，最省显存但损失颜色精度）。 |
| **Scale Textures** | 按百分比全局缩放所有 2D 纹理原始尺寸，重绘卡顿时可快速提速；**该缩放先于 `Limit Resolution` 生效**。 |

> [!NOTE]
> 修改 2D `Limit Resolution` **仅对之后新加载的纹理生效**，不会自动缩小已加载进显存的贴图。须点击主菜单 **`Render ▸ Update Textures`** 将新限制应用到现有贴图。

#### 3D 纹理与体积显存控制（3D Textures）

| 参数 | 说明 |
| :--- | :--- |
| **Limit Resolution** | 限制 3D 纹理（主要用于视口显示 Volume / VDB 体积）的最大体素分辨率。调高上限可提升体积预览清晰度。 |
| **Use 2D Texture Settings** | 复用上方 2D 纹理的 `HDR Textures` 与 `Scale Textures` 配置；关闭后可单独设定。由于 3D 纹理不支持 8 位压缩，当 2D 设为 `8b Compressed` 时 3D 会自动回退为 `8b SDR`。 |
| **HDR Textures** | 为体积与其他 3D 纹理保留高动态范围颜色与不透明度，画质更高但更耗显存和性能。 |
| **Scale Textures** | 按百分比缩放所有 3D 纹理尺寸，适合预览超大体素模拟场；**先于 `Limit Resolution` 应用**。 |

> [!WARNING]
> **3D `Limit Resolution` 双重避坑提示**
> 1. **切勿随意取消勾选**：高分辨率烟火/流体模拟体积的体素量极易远远超出显卡显存承载能力（关闭时仅受 OpenGL 最大 3D 纹理尺寸限制），盲目关闭极易瞬间爆显存。
> 2. **已 Cook 节点不会自动更新显示**：修改 3D 分辨率上限仅作用于之后新生成的 3D 纹理，已经 Cook 完成的体积节点不会立即改变视口清晰度；必须改动该节点或其上游输入触发重新 Cook 才会按新分辨率刷新显示。

### 2. Optimize（几何剔除、群体 LOD 与 APEX 角色变形）

![Optimize 选项卡界面](../../media/050101c2f9c1f3.png)
*Display Options → Optimize 选项卡界面*

#### 几何体剔除与打包优化（Culling）

| 参数 | 说明 |
| :--- | :--- |
| **Visible Objects** | 名称通配模式过滤，仅名称匹配该模式的对象会在视口中可见。 |
| **Remove Backfaces** | 在着色模式下剔除背对相机的多边形，显著加快重面数闭合（气密）模型的绘制速度；注意对无盖圆柱等开放曲面开启时，朝内的背面也会被隐藏消失。 |
| **Draw Hulls Only** | 仅绘制外壳控制线替代实体表面，适用于 NURBS 曲面/曲线、Bezier 曲面/曲线、Metaball、Volume 与 VDB。 |
| **Distance-based Packed Geometry Culling** | 当视锥体内所有打包几何体（Packed Geometry）总面数超过 `Scene Polygon Limit` 时，优先把距离相机最远的打包几何体替换为边界框，保障大场景导航流畅度。 |
| **Scene Polygon Limit** | 触发距离剔除的场景最大多边形总数阈值，超限时持续将打包图元降级为边界框直至低于阈值。 |
| **Bounding Boxes** | 被剔除打包几何体的替代样式：`None`（完全隐藏不画）、`Wireframe`（始终绘制线框边界框）、`Shaded`（始终绘制着色边界框）、`Current Shading Mode`（线框视口画线框框，着色视口画着色框）。 |
| **Optimize Packed Geometry** | 对打包几何体执行显示优化以大幅提速；代价是线框显示不再严格对应原始网格拓扑，且首次预处理耗时略长。 |

#### 群体代理 LOD 优化（Crowd Agents）

| 参数 | 说明 |
| :--- | :--- |
| **LOD Agent Reduction** | 自动为群体代理生成多级减面 LOD 模型并按离相机距离动态切换（每级面数减半）。滑块越靠近 `Performance` 侧，生成的低模级别越多。 |
| **Shape Point Cutoff** | 启用 LOD 减面时允许生成的最低多边形数下限，低于该值不再继续降级。 |
| **Max LOD Levels** | 最大生成的降级 LOD 层数。例如原始代理 `100,000` 面且 `Max LOD Levels = 4` 时，最多生成 `50,000`、`25,000`、`12,500`、`6,250` 四级模型（若提前触达 `Shape Point Cutoff` 则提前停止）。 |
| **Base LOD Level** | 最近距离代理所使用的基础级别（默认 `0` 为原始模型）。设为 `1` 则即使近景代理也强制使用第一级半面模型，可立竿见影地将人群总面数砍半。 |
| **Single Bone Deform** | 控制代理蒙皮骨骼权重计算方式：`Disabled`（始终最多 4 根骨骼完全变形，画质最佳）、`Reduced LOD Agents Only`（主级别完整变形、降级 LOD 改用单骨骼）、`Always Enabled`（始终仅按最大权重单骨骼变形，速度最快）。 |
| **Wireframe Display** | 线框模式下群体代理绑定骨架（Agent Rig）的绘制方式：`Line`（线段连接关节，视硬件可能更快）或 `Bone`（默认着色骨骼连接）。 |
| **Enable Blend Shapes** | 在主细节级别为代理启用混合变形（Blend Shapes）；关闭可进一步提速。 |

#### APEX 角色视口变形（APEX Characters）

| 参数 | 说明 |
| :--- | :--- |
| **Enable APEX Character Deformation** | 当显示几何体包含带动画的打包 APEX 角色场景时，视口直接评估场景并呈现变形后的角色形态，无需进入动画状态或手动附加 APEX Scene Invoke SOP。对仅通过蒙皮变形（`sop::bonedeform` 回调）的几何体，视口会直接执行 GPU 加速蒙皮；若包含其他回调，则先评估 APEX 图输出再送往 GPU 显示。 |

> [!NOTE]
> `Enable APEX Character Deformation` 选项**仅支持 Vulkan 视口渲染器**。

返回主章：[界面、快捷键、工程与环境变量](../01-界面、快捷键、工程与环境变量.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
