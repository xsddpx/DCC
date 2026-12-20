[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# C4D、Alembic 与 FBX 互通

本专题整理 Cinema 4D / Blender 与 Houdini 跨软件互通时的单位与帧率换算规则、内外 IO 节点选型，以及 FBX 与 Alembic（`.abc`）的导入导出完整工作流。

[一、跨软件单位、帧率与 IO 节点总览](#s-1c283ce78) · [二、FBX 场景与角色导入导出](#s-acb59507b) · [三、Alembic（.abc）对象级导入](#s-8c760b8a7) · [四、Alembic SOP 几何体加载与过滤](#s-b6383d404) · [五、ROP Alembic Output 导出与属性规范](#s-d6f0186fc)

---

<a name="s-1c283ce78"></a>

## 一、跨软件单位、帧率与 IO 节点总览

- 官方参考：[Filmbox FBX (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/out/filmboxfbx.html) · [Import and export (sidefx.com)](https://www.sidefx.com/docs/houdini/io/index.html)

<a name="s-b900b29d3"></a>

### 1. 单位与帧率换算规则

> [!NOTE]
> Cinema 4D 默认使用厘米（`cm`）作为单位，Houdini 与 Blender 默认使用米（`m`）作为单位。

| 格式 | 是否存储单位 | 跨软件缩放（C4D <-> Houdini） | 跨软件缩放（Blender <-> Houdini） | 帧率与时间处理 |
| --- | --- | --- | --- | --- |
| ABC / OBJ | 否 | C4D -> Houdini 需缩放 `0.01` | 无需缩放 | 不存单位，但**存储秒数**：例如 30 FPS 保存 30 帧（1 秒），导入 60 FPS 的 C4D 会变为 60 帧，导入 15 FPS 的 C4D 会变为 15 帧（参见 [ROP Alembic Output](#s-d6f0186fc)） |
| FBX | 是 | 按文件内嵌单位自动换算（必要时检查导入缩放） | 按文件内嵌单位自动换算 | 支持存储场景动画、骨骼与摄像机 |

<a name="s-43bb4266a"></a>
<a name="s-bc6b00720"></a>
<a name="s-583d324fc"></a>

### 2. [外部 IO 节点总览](11-1-工程格式、缓存写入与ROP.md#p-f5748c7ec5)

| 方向 | 节点 / 工具 | 说明与用途 |
| --- | --- | --- |
| 导出 / 写入 | [File](11-1-工程格式、缓存写入与ROP.md#s-2c3cafa4d) | 在 SOP 或 DOP 读写 `.geo`/`.vdb`，支持序列帧，可读 `.sim` |
| 导出 / 写入 | [ROP Geometry Output](11-1-工程格式、缓存写入与ROP.md#s-e30826f7b) | 在 SOP 导出几何体，支持序列帧与后台输出 |
| 导出 / 写入 | [File Cache](11-1-工程格式、缓存写入与ROP.md#s-41adfa3a6) | 复合节点，封装 ROP Geometry Output 与 File，读写 `.geo`/`.vdb` |
| 导出 / 写入 | [Cache](11-1-工程格式、缓存写入与ROP.md#s-08bded981) | 在 SOP 快速缓存到内存，便于清除 |
| 导出 / 写入 | [Labs File Cache](11-1-工程格式、缓存写入与ROP.md#s-af8e51595) | 复合节点，封装 ROP Geometry Output 与 File，功能更全面 |
| 导出 / 写入 | Labs / KineFX 专项导出 | [Scene Character Export](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--scenecharacterexport.html)、[Labs Export UV Wireframe](https://www.sidefx.com/docs/houdini/nodes/sop/labs--export_uv_wireframe.html)、Labs Static Fracture Export、Labs Terrain Layer Export、Labs UnrealGroom Export、Labs Vector Field Export、Labs VolumeTexture Export、Labs Sketchfab Output |
| 导入 / 读取 | 通用读取节点 | [File](11-1-工程格式、缓存写入与ROP.md#s-2c3cafa4d)、[File Cache](11-1-工程格式、缓存写入与ROP.md#s-41adfa3a6)、[Cache](11-1-工程格式、缓存写入与ROP.md#s-08bded981) |
| 导入 / 读取 | 专项导入节点 | [Scene Character Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--scenecharacterimport.html)、[Labs Multi File](https://www.sidefx.com/docs/houdini/nodes/sop/labs--multi_file.html)、[Labs OBJ Importer](https://www.sidefx.com/docs/houdini/nodes/sop/labs--obj_importer.html)、LOP Import、Lidar Import、Mocap Import |

<a name="s-ecf64010b"></a>

### 3. [内部 IO 方式](11-1-工程格式、缓存写入与ROP.md#p-f5748c7ec5)

| 节点 | 说明 |
| --- | --- |
| [DOP I/O](https://www.sidefx.com/docs/houdini/nodes/sop/dopio.html) | 等同于 **DOP Import Fields** + **File Cache** |
| [DOP Import](https://www.sidefx.com/docs/houdini/nodes/sop/dopimport.html) | 从 DOP 模拟导入几何体或变换 |
| [DOP Import Fields](https://www.sidefx.com/docs/houdini/nodes/sop/dopimportfield.html) | 在 SOP 中从 DOP 导入标量场或矢量场（封装 DOP Import），旨在简化将流体模拟多场导入 SOP 的常见操作；必须至少指定一个 `Fields to Import`，若为空默认代表几何体 |
| [DOP Import Records](https://www.sidefx.com/docs/houdini/nodes/sop/dopimportrecords.html) | 从 DOP 导入模拟记录 |
| [Object Merge](https://www.sidefx.com/docs/houdini/nodes/sop/object_merge.html) | 在 SOP 跨对象引用并合并几何体 |
| Vellum I/O | Vellum 模拟结果读写与缓存节点 |

<a name="s-166984253"></a>

### 4. 特殊交换格式与节点速查

- **glTF 格式**：[GLTF 格式文档 (sidefx.com)](https://www.sidefx.com/docs/houdini/io/gltf.html)，对应节点包括 [GLTF Hierarchy Object](https://www.sidefx.com/docs/houdini/nodes/obj/gltf_hierarchy.html)、[GLTF SOP](https://www.sidefx.com/docs/houdini/nodes/sop/gltf.html)、[ROP GLTF SOP](https://www.sidefx.com/docs/houdini/nodes/sop/rop_gltf.html)、[ROP GLTF Character Output SOP](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--rop_gltfcharacteroutput.html "Export a skinned character with a geometry-based skeleton to a glTF or glb (binary) file.")、[GLTF Character ROP](https://www.sidefx.com/docs/houdini/nodes/out/kinefx--gltfcharacter.html)、[GLTF ROP](https://www.sidefx.com/docs/houdini/nodes/out/gltf.html)。
- **ABC 格式**：[Alembic SOP](#p-1636239233)（在 SOP 读取几何体）、[Alembic Archive](#p-5bac24d331)（在 OBJ 读取 Alembic 场景）、[Alembic Xform](#p-129064a287)（在 OBJ 或 Alembic Archive 读取变换）、[Alembic Import Window](../节点与术语速查.md#p-ec543fd5cf)（Alembic Archive 的浮窗形式）、[ROP Alembic Output](#s-d6f0186fc)（导出 `.abc`），以及 [Alembic Group](https://www.sidefx.com/docs/houdini/nodes/sop/alembicgroup.html)、[Alembic Primitive](https://www.sidefx.com/docs/houdini/nodes/sop/alembicprimitive.html)。
- **[FBX 格式](#s-acb59507b)**：[ROP FBX Output](https://www.sidefx.com/docs/houdini/nodes/top/ropfbx.html)、[Labs FBX Archive Import](https://www.sidefx.com/docs/houdini/nodes/sop/labs--fbx_archive_import.html)、[FBX Animation Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxanimimport.html)、[FBX Character Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxcharacterimport.html)、[FBX Skin Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxskinimport.html)。
- **USD 格式**：[USD Import](https://www.sidefx.com/docs/houdini/nodes/sop/usdimport.html)、[USD Animation Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdanimimport.html)、[USD Character Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdcharacterimport.html)、[USD Skin Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdskinimport.html)。

<a name="s-fa2923159"></a>

### 5. Import / Export 菜单入口

| Import 菜单项 | Export 菜单项 |
| --- | --- |
| ![Houdini File Import 菜单项](../../media/17f4b3d1f5c38b.png) | ![Houdini File Export 菜单项](../../media/cae161b95df133.png) |

---

<a name="s-acb59507b"></a>

## 二、FBX 场景与角色导入导出

- 视频参考：[FBX 导入 Houdini 的 4 种方法 | Import FBX Characters into Houdini](https://www.bilibili.com/video/BV1GP411Z7G2)
- 官方文档：[Reading and writing Filmbox (FBX) files (sidefx.com)](https://www.sidefx.com/docs/houdini/io/fbx.html)

**Filmbox（FBX）** 是完整场景交换格式，可同时存储多个对象、骨骼、蒙皮、灯光与摄像机。由于它包含整个场景而非单一几何体，导入 Houdini 后通常会映射为多个 OBJ 对象和 `File` 节点（不同于 `.geo` 等单节点几何格式）。若需程序化导入单个对象几何体，可使用 `File` 节点；在脚本化工作流中也可使用 `fbximport` 命令合并加载。

<a name="s-a2a847e32"></a>

### 1. 导入 FBX 的常用方式

| 导入方式 | 节点结构 | 材质与动画支持 | 适用场景 |
| --- | --- | --- | --- |
| `File` > `Import` > `Filmbox (FBX)`（等同直接拖拽） | 自动生成对应多个灯光、摄像机及含 `File` 节点的 Geometry 容器，带骨骼时节点较多 | 包含材质与动画 | 完整场景或带贴图/摄像机的整包导入 |
| `File` SOP 节点 | 单个 SOP 节点 | 无材质、无动画 | 仅程序化读取静态几何体 |
| `FBX Character Import` + `Bone Deform` | KineFX 骨架与蒙皮流 | 无材质、保留骨骼动画 | 在 SOP/KineFX 中重绑定或编辑角色动画 |

<a name="s-78a57110f"></a>

#### 方式 A：`File` > `Import` > `Filmbox (FBX)`（直接拖拽）

该命令会根据 FBX 文件内容在 OBJ 层级创建对应的灯光对象、摄像机对象及包含 `File` 节点的 Geometry 容器对象，带骨骼时节点数量较多，但能保留材质与动画。

![通过 File Import Filmbox FBX 导入产生的节点结构](../../media/1dcf7f6e0106c7.png)

*图注：`File` > `Import` > `Filmbox (FBX)` 导入后的 OBJ 层级结构*

<a name="s-4415063e3"></a>

#### 方式 B：`File` SOP 节点

在 Geometry 内部直接用 `File` 节点读取 `.fbx`，仅生成一个节点，适合程序化取模型，但不带材质和动画。

<a name="s-8fa0ca418"></a>

#### 方式 C：`FBX Character Import` 配合 `Bone Deform`

在 SOP 使用 KineFX 节点链导入角色：无材质，但完整保留骨骼与蒙皮动画，便于在 SOP 中直接做变形、重定向或二次绑定。

![FBX Character Import 配合 Bone Deform 节点连接](../../media/5f1276c17f7f5e.png)

*图注：`FBX Character Import` 与 `Bone Deform` 配合导入带动画角色*

<a name="s-5a8c41db0"></a>

### 2. 导出 FBX

使用菜单 **File > Export > Filmbox (FBX)** 可将当前 Houdini 场景导出为 `.fbx` 文件。

---

<a name="s-8c760b8a7"></a>
<a name="s-c6f154065"></a>

## 三、Alembic（.abc）对象级导入

- 官方文档：[Alembic Archive (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/obj/alembicarchive.html) · [Alembic Xform (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/obj/alembicxform.html) · [Alembic SOP (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/alembic.html) · [Alembic Import Window (sidefx.com)](https://www.sidefx.com/docs/houdini/ref/windows/import_alembic.html)

<a name="p-5bac24d331"></a>
<a name="s-ca669f769"></a>

### 1. Alembic Archive

`Alembic Archive` 是创建在 **OBJ 层级** 的节点，用于将 `.abc` 场景存档加载到对象级别。其内部由 [Alembic Xform](#p-19d428afd8) 节点组成，Xform 内部再通过 Geometry 中的 `Alembic` SOP 提取几何信息；菜单中的 `Alembic Import Window` 本质上也是通过创建该节点来执行导入。

![Alembic Archive 节点参数面板](../../media/c50dcd943d7ee3.png)

*图注：`Alembic Archive` 节点在 OBJ 层级的参数设置面板*

#### 层级构建与重载参数

| 参数 | 作用说明 |
| --- | --- |
| **Build or Update Hierarchy** | 生成或更新层次结构；会重新构建目录结构，并**重置参数** |
| **Build Hierarchy Using Subnetworks** | 使用子网络嵌套方式组织 Alembic 对象；**取消勾选**有利于获得扁平化层级目录 |
| **Build Hierarchy With Channel References** <a name="p-36d6c1fd17"></a> | 将 `Alembic Archive` 的参数更改自动同步到内部的 `Alembic Xform` 上[^n356-1] |
| **Push Parameters To Children** | 未勾选 `Build Hierarchy With Channel References` 时，可用此按钮手动将参数更改推送至内部 `Alembic Xform` |
| **Load Hierarchy As One Single Geometry** | 将所有几何体合并为单个 Geometry（仅保留 GEO 与相机两支），优点是结构极简，缺点是不便于单独选择不同对象 |
| **Flatten Visibility Evaluation** | 扁平化可见性评估 |
| **Reload Geometry** <a name="p-9c2889e765"></a> | 清除 Alembic 缓存并重新加载所有形状的新几何体，不重建或更新存档层次结构（**不会重置参数**） |

#### 文件路径、时间与属性映射参数

| 参数 | 作用说明 |
| --- | --- |
| **Number of Layers** <a name="p-c1679b654c"></a> | 加载多个 `.abc` 图层 |
| **File name** <a name="p-5661be9bf6"></a> | Alembic 存档（`.abc`）文件路径 |
| **Object Path** <a name="p-2707135ee4"></a> | 仅加载指定对象及其子对象；默认为空，表示加载存档中的全部几何体 |
| **Frame** <a name="p-bdc720c6b7"></a> | Alembic 采样的起始帧，即帧偏移（Frame Offset） |
| **Frames per second** <a name="p-ae2fd92673"></a> | 用于将 Alembic 中**基于时间的动画部分**换算为 Houdini 帧 |
| **User Properties** <a name="p-6a362d6bc2"></a> | 用户属性加载模式：`Do Not Load`（不加载）；`Load Values Only`（将属性值作为 JSON 字典加载到基元字符串属性）；`Load Values and Metadata`（值与用于解释/处理值的元数据分别作为 JSON 字典加载到独立基元字符串属性） |
| **Remap attributes** <a name="p-93359ebcef"></a> | 通过 Multiparm 将 Alembic 点、顶点或基元属性重命名为 Houdini 等效属性并可选修改类型（例如将 `MyColor` 重映射为 `Cd` 漫反射颜色），点击 `+` 添加新映射 |

<a name="p-a01ce3aa69"></a>

#### Load As 与 Display As 模式

[Load 的本质是将部分或全部数据加载到内存中以供调用](11-1-工程格式、缓存写入与ROP.md#p-1edb66541d)，`Load As` 决定进入内存的数据形式，而 `Display As` 决定视口中的显示形态：

- **Load As 内存加载模式**：
  - `Alembic Delayed Load Primitives`：延迟加载的 Alembic 打包基元
  - `Unpack Alembic Delayed Load Primitives`：解包延迟加载基元
  - `Load Houdini Geometry`：转换 Alembic 基元为原生 Houdini 几何体
  - `Houdini Point Cloud`：仅将 Alembic 基元的 `P` 属性加载为 Houdini 点云，不加载其他属性
  - `Bounding Boxes`：仅加载 Alembic 基元的边界框

<a name="p-7e36f46815"></a>

- **Display As 视口显示模式**：
  - `Full Geometry`：完整几何体
  - `Point Cloud`：仅显示点云
  - `Bounding Box`：仅显示几何边界框
  - `Centroid`：仅显示几何质心
  - `Hidden`：不显示几何体

<a name="s-086204b1c"></a>

### 2. Alembic Import Window

通过菜单 **File > Import > Alembic Scene** 打开 `Alembic Import Window`，本质上用于向 OBJ 导入 `.abc` 并创建 [Alembic Archive](#p-5bac24d331) 节点。

| 窗口选项 | 说明 |
| --- | --- |
| **Scene Mode**（Load full object hierarchy） | 选择将 Alembic 导入为完整 OBJ 对象层次结构，还是将几何体加载到单个 SOP 节点中 |
| **[Build Hierarchy With Channel References](#p-36d6c1fd17)** | 将 `Alembic Archive` 参数更改同步到内部 `Alembic Xform` |
| **其他常用字段** | 对应 [Object Path](#p-2707135ee4)、[Start Frame](#p-bdc720c6b7)、[Frames per second](#p-ae2fd92673)、[Load As](#p-a01ce3aa69) |

![Alembic Import Window 导入设置窗口](../../media/da1e1de52f9603.png)

*图注：`Alembic Import Window` 导入选项窗口*

<a name="p-129064a287"></a>
<a name="s-b7f7de2b6"></a>

### 3. Alembic Xform

`Alembic Xform` 仅从 Alembic 场景归档中加载对象的变换矩阵（Transform）。

![Alembic Xform 节点参数面板](../../media/877567feed5147.png)

*图注：`Alembic Xform` 节点面板*

<a name="p-19d428afd8"></a>

> [!NOTE]
> **如何理解 `Alembic Xform` 中的 Transform？**
> `Alembic Xform` 专门用于**仅提取对象的变换数据**（平移、旋转、缩放），而不加载其几何体或其他属性。在复杂场景中，当你只需要对象的位置与朝向信息（例如绑定代理、空对象或摄像机运动参考）时，只读取变换数据可以显著节省内存并加快场景计算速度。

---

<a name="p-1636239233"></a>
<a name="s-b6383d404"></a>

## 四、Alembic SOP 几何体加载与过滤

`Alembic` SOP 节点用于将 `.abc` 存档中的几何体直接加载到 SOP 几何体网络中。基础文件与时间参数包含 [Reload Geometry](#p-9c2889e765)、[Number of Layers](#p-c1679b654c)、[File name](#p-5661be9bf6)、[Frame](#p-bdc720c6b7)、[Frames per second](#p-ae2fd92673)，以及 **Missing File**：当磁盘上不存在指定文件或文件无效时默认报错；在需要容错恢复的流程中，可将其改为 `No Geometry`，仅发出警告而不中断网络。

![Alembic SOP 节点参数面板](../../media/574ef998057354.png)

*图注：`Alembic` SOP 节点参数面板*

### 1. Geometry 几何体加载与显示

| 参数 | 选项与作用说明 |
| --- | --- |
| **Create Primitives For** | 决定为哪些节点创建打包基元：`Shape Nodes Only`（默认，仅形状节点）、`Shapes and Transforms`（形状和变换）、`Transform Nodes Only`（仅变换节点） |
| **[Load As](#p-a01ce3aa69)** / **[Display As](#p-7e36f46815)** | 控制内存加载方式与视口显示方式（同 `Alembic Archive`） |
| **Points Mode** | 加载 Alembic Delayed Load Primitives 时，可为每个基元创建唯一点（位于原点或质心），或让所有基元共享一个点 |
| **Poly Soup Primitives** | 加载 Houdini 几何体时，是否将多边形网格转为更省内存与渲染资源的 Houdini Poly Soup[^n356-3] 基元：`No Poly Soup Primitives`（每个面为独立多边形基元）、`Use Poly Soups For Polygon Meshes`（存在统一属性或面集时不转换）、`Use Poly Soups Wherever Possible`（尽可能使用 Poly Soup） |
| **Transform Geometry To World Space** | 将各对象相对于存档根节点的空间变换直接烘焙到对象基元中 |
| **Use Visibility** | 根据 Alembic 文件内定义的可见性设置决定是否加载几何体；若与 Alembic 延迟加载基元共用，隐藏基元仍会被加载，可能产生额外开销 |
| **Set Zero Time for Static Geometry** | 忽略当前帧，强制将静态几何体采样时间设为 `0`；在存在大量相同静态形状实例时可提升 Mantra 加载速度 |
| **Primitive Groups** | 按对象创建大量互不相交的组；**实际工程中推荐使用属性方式替代** |
| **Subdivision Group** | 加载 Houdini 几何体时，将 Alembic 文件中的所有细分形状节点加入该组 |

### 2. Selection 过滤方式

| 参数 | 作用说明 |
| --- | --- |
| **[Object Path](#p-2707135ee4)** | 按明确路径指定加载对象 |
| **Object Exclude** | 排除不加载的指定对象 |
| **Object Pattern** | 按通配模式匹配加载对象，比 `Object Path` 更通用灵活 |
| **Animating Objects** | 按动画状态过滤：`Include All Primitives`（默认，全部）、`Only Static Primitives`（仅静态）、`Only Deforming Primitives`（仅变形）、`Only Transforming Primitives`（仅变换）、`Only Deforming or Transforming Primitives`（仅变形或变换） |
| **几何类型开关** | `Load Polygons`（多边形）、`Load Curves`（曲线）、`Load NURBS`（NURBS）、`Load Points`（点）、`Load Subdivision Surfaces`（细分曲面）、`Load Maya Locator`（Maya 定位器） |
| **Box Culling** | 按边界框空间过滤：`No spatial filtering`（默认，无过滤）、`Load Objects Entirely Inside Box`（完全在框内）、`Load Objects Partially Inside Box`（与框相交）、`Load Objects Entirely Outside Box`（完全在框外）、`Load Objects Partially Outside Box`（未完全包含在框内） |
| **Use First Input To Specify Box** / **Box Size/Center** / **Size Compare** | 使用第一输入端边界框或手动指定尺寸中心，并按尺寸条件进一步筛选 |

### 3. Attributes 属性过滤与创建

| 参数 | 作用说明 |
| --- | --- |
| **Point / Vertex / Primitive / Detail / Faceset Attributes** | 仅加载与给定模式匹配的各类属性；无论是否匹配，Alembic 节点上的固有属性（Intrinsic Attributes）都会被创建 |
| **[User Properties](#p-6a362d6bc2)** | 控制是否加载 JSON 格式的用户属性与元数据 |
| **Add Path Attribute** / **Path Attribute** | 添加并命名记录 Alembic 层级路径的 `path` 属性 |
| **Add Filename Attribute** / **Filename Attribute** | 添加并命名记录源文件路径的属性 |
| **[Remap attributes](#p-93359ebcef)** | 重命名并转换导入属性名称与类型 |

[^n356-1]: 勾选后内部 `Alembic Xform` 会创建对 `Alembic Archive` 的通道引用，使 `File name`、`FPS`、`Frame`、`Load As`、`Display As` 等参数变更自动同步到所有内部 `Alembic Xform`。

[^n356-3]: `Poly Soup` 将多个面压缩为 1 个 primitive，保留 point 与 vertex；而 `Pack` 则会压缩掉所有 prim、point 与 vertex（作者：傲娇二元水，出处：https://www.bilibili.com/read/cv36815177/）。

---

<a name="s-d6f0186fc"></a>

## 五、ROP Alembic Output 导出与属性规范

- 官方文档：[Alembic ROP (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/out/alembic.html)

`ROP Alembic Output` 用于将场景或几何体动画导出为 `.abc` 存档。Alembic 存储的是**秒数**而非绝对帧率，因此在 30 FPS 下保存的 30 帧动画导入 60 FPS 的 C4D 中会变成 60 帧，导入 15 FPS 的 C4D 中则会变成 15 帧。

![ROP Alembic Output 节点参数面板](../../media/38bb9cd65158e1.png)

*图注：`ROP Alembic Output` 导出参数面板*

> [!WARNING]
> **特殊属性与路径/省略控制注意事项**：
> 1. **特殊属性自动转换**：对于多边形网格，Alembic 库对位置 `P`、法线 `N`、纹理坐标 `uv` 和速度 `v` 的处理方式与普通属性不同。例如顶点属性（Vertex Attribute）`v` 在导出时会被强制写出为点属性（Point Attribute）。若必须保留原始层级且避免被改写，请改用其他名称（如 `v2` 或 `vv`）。
> 2. **跳过导出对象**：为某对象添加名为 `abc_collapse` 的备用参数（Spare Parameter）且值不为 `0` 时，该节点会跳过该对象并将其从存档中省略（另请参阅 `Collapse` 参数）。
> 3. **自动建目录**：勾选 [Create intermediate directories](11-1-工程格式、缓存写入与ROP.md#p-df05949f21) 可在输出路径包含不存在的文件夹时自动创建中间目录。

返回主章：[跨软件互通(C4D、Alembic、FBX)与缓存体系](../11-跨软件互通-C4D-Alembic-FBX与缓存体系.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
