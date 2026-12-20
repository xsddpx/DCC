[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# C4D、Alembic 与 FBX 互通

[HOUDINI && C4D](#s-1c283ce78) · [FBX导入Houdini的4种方法](#s-acb59507b) · [Alembic（abc） 导入导出](#s-8c760b8a7) · [ROP Alembic Output](#s-d6f0186fc)

<a name="s-1c283ce78"></a>

## HOUDINI && C4D

- [Filmbox FBX --- 胶片盒 FBX (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/out/filmboxfbx.html)
- [Import and export --- 导入和导出 (sidefx.com)](https://www.sidefx.com/docs/houdini/io/index.html)

---

<a name="s-b900b29d3"></a>

#### 单位

> C4D使用CM作为单位，HOUDINI和BLENDER使用M作为单位

- ABC和OBJ
  不存储单位，[但存储秒数，也就是30FPS保存30F，如果放到60FPS的C4D里就会变成60F，放到15FPS的C4D里就会变成15F](#s-d6f0186fc)
  - C4D--&gt;HOUDINI，需要缩小场景0.01
  - BLENDER&lt;--&gt;HOUDINI，无需缩放
- FBX

  存储单位

<a name="s-43bb4266a"></a>

#### [外部IO方式](11-1-工程格式、缓存写入与ROP.md#p-f5748c7ec5)

<a name="s-bc6b00720"></a>

##### 导出/写

- [File](11-1-工程格式、缓存写入与ROP.md#s-2c3cafa4d)
  在 SOP 或 DOP读写geo/vdb，可序列帧，可读`.sim`
- [ROP Geometry Output](11-1-工程格式、缓存写入与ROP.md#s-e30826f7b)
  在 SOP 导出geo，可序列帧，可后台
- [File Cache](11-1-工程格式、缓存写入与ROP.md#s-41adfa3a6)
  复合节点，读写geo/vdb，封装ROP Geo output和 File, 功能更强大
- [Cache](11-1-工程格式、缓存写入与ROP.md#s-08bded981)
  在SOP快速缓存到内存中，方便清除
- [Labs File Cache](11-1-工程格式、缓存写入与ROP.md#s-af8e51595)
  复合节点，读写geo/vdb，封装ROP Geo output和 File, 功能更强大

- [Scene Character Export](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--scenecharacterexport.html)
- [Labs Export UV Wireframe](https://www.sidefx.com/docs/houdini/nodes/sop/labs--export_uv_wireframe.html)
- Labs Static Fracture Export
- Labs Terrain Layer Export
- Labs UnrealGroom Export
- Labs Vector Field Export
- Labs VolumeTexture Export
- Labs Sketchfab Output

<a name="s-583d324fc"></a>

##### 导入/读

- [File](11-1-工程格式、缓存写入与ROP.md#s-2c3cafa4d)
- [File Cache](11-1-工程格式、缓存写入与ROP.md#s-41adfa3a6)
- [Cache](11-1-工程格式、缓存写入与ROP.md#s-08bded981)

- [Scene Character lmport](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--scenecharacterimport.html)
- [Labs Multi File](https://www.sidefx.com/docs/houdini/nodes/sop/labs--multi_file.html)
- [Labs OBJ Importer](https://www.sidefx.com/docs/houdini/nodes/sop/labs--obj_importer.html)
- LOP Import
- Lidar Import
- Mocap Import

---

<a name="s-ecf64010b"></a>

#### [内部IO方式](11-1-工程格式、缓存写入与ROP.md#p-f5748c7ec5)

- [DOP I/O](https://www.sidefx.com/docs/houdini/nodes/sop/dopio.html)(= <strong>DOP Import Field</strong> + <strong>File Cache</strong> )
- [DOP Import](https://www.sidefx.com/docs/houdini/nodes/sop/dopimport.html)
  从 DOP 模拟导入几何图形或变换
- [DOP Import Fields](https://www.sidefx.com/docs/houdini/nodes/sop/dopimportfield.html)
  在SOP中从DOP导入标量场或矢量场，封装<strong>DOP Import</strong>节点
  旨在简化将流体模拟中的多个场导入 SOP 的常见操作

  必须至少有一个fields to import，如果field为空默认代表geometry
- [DOP Import Records](https://www.sidefx.com/docs/houdini/nodes/sop/dopimportrecords.html)
- [Object Merge](https://www.sidefx.com/docs/houdini/nodes/sop/object_merge.html)
- Vellum I/O

---

<a name="s-166984253"></a>

#### 特殊格式

- [GLTF格式](https://www.sidefx.com/docs/houdini/io/gltf.html)
  在Houdini中导入和导出GLTF文件
  - [GLTF Hierarchy Object](https://www.sidefx.com/docs/houdini/nodes/obj/gltf_hierarchy.html) node
  - [GLTF SOP](https://www.sidefx.com/docs/houdini/nodes/sop/gltf.html) node
  - [ROP GLTF SOP](https://www.sidefx.com/docs/houdini/nodes/sop/rop_gltf.html) node
  - [ROP GLTF Character Output SOP](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--rop_gltfcharacteroutput.html "Export a skinned character with a geometry-based skeleton to a glTF or glb (binary) file.") node
  - [GLTF Character ROP](https://www.sidefx.com/docs/houdini/nodes/out/kinefx--gltfcharacter.html) node
  - [GLTF ROP](https://www.sidefx.com/docs/houdini/nodes/out/gltf.html) node
- ABC格式
  - [Alembic](#p-1636239233)
    在SOP读geo
  - [Alembic Archive](#p-5bac24d331)
    在OBJ读Alembic Scene
  - [Alembic Xform](#p-129064a287)
    在OBJ或Alembic Archive读转换
  - [Alembic Import Window](../节点与术语速查.md#p-ec543fd5cf)
    Alembic Archive  的浮窗形式
  - [ROP Alembic Output](#s-d6f0186fc)
    用于输出abc格式
  - [Alembic Group](https://www.sidefx.com/docs/houdini/nodes/sop/alembicgroup.html)
  - [Alembic Primitive](https://www.sidefx.com/docs/houdini/nodes/sop/alembicprimitive.html)
- [FBX格式](#s-acb59507b)
  - [ROP FBX Output](https://www.sidefx.com/docs/houdini/nodes/top/ropfbx.html)
  - [Labs FBX Archive Import](https://www.sidefx.com/docs/houdini/nodes/sop/labs--fbx_archive_import.html)
  - [FBX Animation Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxanimimport.html)
  - [FBX Character lmport](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxcharacterimport.html)
  - [FBX Skin Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--fbxskinimport.html)
- USD
  - [USD Import](https://www.sidefx.com/docs/houdini/nodes/sop/usdimport.html)
  - [USD Animation lmport](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdanimimport.html)
  - [USD Character lmport](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdcharacterimport.html)
  - [USD Skin Import](https://www.sidefx.com/docs/houdini/nodes/sop/kinefx--usdskinimport.html)

---

<a name="s-fa2923159"></a>

#### Menu items  菜单项

![Menu items  菜单项](../../media/17f4b3d1f5c38b.png)
import

![Menu items  菜单项](../../media/cae161b95df133.png)
export

---

<a name="s-acb59507b"></a>

## FBX导入Houdini的4种方法

- [FBX导入Houdini的4种方法Import FBX Characters into Houdini | 4 Methods You Need to Know](https://www.bilibili.com/video/BV1GP411Z7G2)
- [Reading and writing Filmbox (FBX) files --- 读取和写入 Filmbox （FBX） 文件 (sidefx.com)](https://www.sidefx.com/docs/houdini/io/fbx.html)
- <strong>Filmbox（通常称为 FBX）</strong>是整个场景的交换格式。它存储了大量的 3D 动画软件信息，包括多个对象、骨骼、蒙皮、灯光和相机。

---

由于 FBX 文件包含整个场景，因此它通常映射到 Houdini 场景中的多个对象和 File 节点，这与纯几何格式（如 `.geo` ）不同，在纯几何格式中，一个 File 节点处理几何图形

由于 FBX 包含许多不同类型的场景数据，因此以程序方式导入可能有点困难。但是，您可以使用“文件”节点以程序方式从 FBX 文件导入单个对象几何图形，并且可以使用 fbximport 命令将 FBX 加载合并到脚本化工作流中。

<a name="s-a2a847e32"></a>

#### Importing FBX  导入 FBX

<a name="s-78a57110f"></a>

##### <strong>File ▸ Import ▸ Filmbox (FBX)</strong>(等同于<strong>直接拖拽</strong>)

> 带骨骼的话节点较多，包含材质和动画

此命令可能会创建多个灯光对象、摄像机对象、包含 File 节点的 Geometry 容器对象等，这些对象对应于 FBX 文件中的对象

![File ▸ Import ▸ Filmbox (FBX)(等同于直接拖拽)](../../media/1dcf7f6e0106c7.png)

---

<a name="s-4415063e3"></a>

##### <strong>file节点</strong>

> 一个节点，无材质和动画

---

<a name="s-8fa0ca418"></a>

##### fbxcharacter import 配合bonedeform

> 无材质，有动画

![fbxcharacter import 配合bonedeform](../../media/5f1276c17f7f5e.png)

<a name="s-5a8c41db0"></a>

#### Exporting FBX  导出 FBX

Use <strong>File ▸ Export ▸ Filmbox (FBX)</strong> to export the current scene to an FBX file.使用文件 ▸ 导出 ▸ 胶片盒 （FBX） 将当前场景导出为 FBX 文件。

---

<a name="s-8c760b8a7"></a>

## Alembic（abc） 导入导出

- [Alembic Archive --- Alembic 档案 (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/obj/alembicarchive.html)
- [Alembic Xform (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/obj/alembicxform.html)
- [Alembic --- abc (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/alembic.html)
- [Alembic Import Window --- Alembic 导入窗口 (sidefx.com)](https://www.sidefx.com/docs/houdini/ref/windows/import_alembic.html)

---

<a name="s-c6f154065"></a>

### 🚗导入

<a name="p-5bac24d331"></a>

<a name="s-ca669f769"></a>

#### Alembic Archive

将对象从 Alembic 场景存档 （.abc） 文档加载到对象级别

> - 在OBJ层级下创建的节点
> - Alembic Archive内部由[Alembic Xform](#p-19d428afd8)组成
> - Alembic Xform之后是由Geometry-Alembic提取几何信息
> - Alembic Import Window也是通过创建此节点执行操作

![Alembic Archive](../../media/c50dcd943d7ee3.png)

- <strong>Build or update hierarchy</strong>
  生成或更新层次结构
  重新构建目录结构，并<strong>重置参数</strong>
- <strong>Build Hierarchy Using Subnetworks</strong>
  使用嵌套的方式来组织alembic对象（<strong>取消勾选</strong>有利于扁平化文件目录）
- <strong>Build Hierarchy With Channel References</strong>Alembic Archive 参数更改同步到内部的Alembic Xform上[^n356-1] <a name="p-36d6c1fd17"></a>
  - <strong>Push Parameters To Children</strong>
    在没有勾选Build Hierarchy With Channel References情况下，可以使用“将参数推送到子对象”将参数更改同步到内部的Alembic Xform上
- <strong>Load Hierarchy As One Single Geometry</strong>
  <strong>合并所有几何体为一个geometry alembic，仅保留两股分别是GEO和相机，但是不方便选择不同对象</strong>
- <strong>Flatten Visibility Evaluation</strong>
  扁平化可见性评估
- <strong>Reload Geometry</strong>
<a name="p-9c2889e765"></a>

  清除 Alembic 缓存并重新加载所有形状的新几何图形，而无需重新构建或更新存档层次结构（<strong>不会重置参数</strong>）

- <strong>Number of Layers</strong>
<a name="p-c1679b654c"></a>

  加载多个ABC
- <strong>File name</strong>
<a name="p-5661be9bf6"></a>

  Alembic 存档 （ `.abc` ） 文件的路径
- <strong>Object Path</strong>
<a name="p-2707135ee4"></a>

  仅加载指定的对象及其子对象。默认值为空，这意味着加载存档中的所有几何图形。
- <strong>Frame</strong>
<a name="p-bdc720c6b7"></a>

  Alembic 起始帧在何处采样，也就是Frame offset
- <strong>Frames per second</strong>
<a name="p-ae2fd92673"></a>

  用于将 Alembic 的<strong>基于时间的动画部分</strong>转换为 Houdini 帧

- <strong>Load As</strong> <a name="p-a01ce3aa69"></a>

  [参阅 load的本质就是把一些数据加载到内存中以供调用，以下就是选择把什么放入内存中](11-1-工程格式、缓存写入与ROP.md#p-1edb66541d)
  - Alembic Delayed Load Primitives
    延迟加载基元的Alembic
  - Unpack Alembic Delayed Load Primitives
    解包：延迟加载基元的Alembic
  - Load Houdini Geometry
    转换 Alembic 基元以使用原生 Houdini 几何图形
  - Houdini Point Cloud
    将 Alembic 基元中的 `P` 属性加载为 Houdini 点云。除 了`P`不会加载任何属性
  - Bounding Boxes
    仅加载 Alembic 基元的边界框
- <strong>Display As</strong> <a name="p-7e36f46815"></a>
  - Full Geometry  全几何形状
  - Point Cloud 点云
    仅显示点
  - Bounding Box  边界框
    仅显示几何边界框
  - Centroid  质心
    仅显示几何质心
  - Hidden  隐藏
    不显示几何图形
- <strong>User Properties 用户属性</strong> <a name="p-6a362d6bc2"></a>
  - Do Not Load  不加载
  - Load Values Only  仅加载值
    用户属性值作为 JSON 字典加载到基元字符串属性中
  - Load Values and Metadata
    用户属性值作为 JSON 字典加载到基元字符串属性中。用户属性元数据（用于解释和处理值）作为 JSON 字典加载到单独的基元字符串属性中。
- <strong>Remap attributes</strong>
<a name="p-93359ebcef"></a>

  使用此 multiparm 将 Alembic 点、顶点和/或基元属性重命名为其 Houdini 等效属性，并可选择更改其类型信息。例如，重新映射 `MyColor` 到 `Cd` （漫反射颜色）。单击该 + 按钮以添加新映射。

---

<a name="s-086204b1c"></a>

#### Alembic Import Window

> File▸import▸Alembic Scene▸Alembic Import Window▸[Alembic Archive](#p-5bac24d331)

从 Alembic Archive （ `.abc` ）导入到OBJ

- Scene Mode- load full object hierarchy
  是将 Alembic 导入为完整的对象层次结构，还是将几何图形加载到单个 SOP 节点中。
- [Build Hierarchy With Channel References](#p-36d6c1fd17)
  Alembic Archive 参数更改同步到内部的Alembic Xform上
- [Object Path](#p-2707135ee4)
- [Start Frame](#p-bdc720c6b7)
- [Frames per second](#p-ae2fd92673)
- [Load As](#p-a01ce3aa69)

![Alembic Import Window](../../media/da1e1de52f9603.png)

---

<a name="p-129064a287"></a>

<a name="s-b7f7de2b6"></a>

#### Alembic Xform

Loads only the transform from an object or objects in an Alembic scene archive

![Alembic Xform](../../media/877567feed5147.png)

<a name="p-19d428afd8"></a>

> <strong>如何理解Alembic Xform中的transform？</strong>

> "Alembic Xform"指的是在导入Alembic场景存档时<strong>仅加载对象的变换信息</strong>。它是Alembic格式中的一种节点或功能，专门用于仅导入对象的变换数据而不加载其几何或其他属性。这个功能通常用于只需对象的位置、旋转和缩放信息而无需几何细节的情况。

> 在Houdini或其他3D软件中，当你使用Alembic Xform功能时，它仅提取对象的变换信息，例如对象的平移、旋转和缩放。这意味着你可以在场景中使用这些转换信息，而无需加载和处理对象的几何细节，从而节省内存和加快处理速度。

> 例如，在一个复杂的场景中，你可能只对对象的位置和方向感兴趣，而不需要其详细的几何信息。使用"Alembic Xform"功能可以让你仅导入所需的变换数据，而不必加载整个几何信息，从而更高效地处理场景或动画数据。

> 备注

---

<a name="p-1636239233"></a>

<a name="s-b6383d404"></a>

#### Alembic

将几何体从 Alembic Scene存档 （.abc） 文档加载到几何体网络中

- [Reload Geometry](#p-9c2889e765)
- <strong>[Number of Layers](#p-c1679b654c)</strong>
- <strong>[File name](#p-5661be9bf6)</strong>
- <strong>[Frame](#p-bdc720c6b7)</strong>
- <strong>[Frames per second](#p-ae2fd92673)</strong>
- <strong>Missing File</strong>
  如果磁盘上不存在指定的文件，应采取什么措施。默认情况下，如果缺少或无效的 Alembic 存档，则 SOP 将出错。在可以从错误中恢复的网络中，这可能会很麻烦。在这些情况下，可以将行为设置为“无几何”，以便仅发布警告。

![Alembic](../../media/574ef998057354.png)

- ### 🍎<strong>Geometry GEO的加载与显示</strong>
  - <strong>Create Primitives For</strong>
    形状或变换可以创建打包基元。默认情况下，仅为形状创建打包基元。
    - Shape Nodes Only  仅形状节点
    - Shapes and Transforms  形状和转换
    - Transform Nodes Only  仅转换节点
  - <strong>[Load As](#p-a01ce3aa69)</strong>
  - <strong>[Display As](#p-7e36f46815)</strong>
  - <strong>Points Mode</strong>
    加载 Alembic Delayed Load Primitives 时，可以为每个基元创建一个唯一的点，或者所有 Alembic 基元可以共享一个点。唯一点可以全部位于原点，也可以位于基元的质心处
  - <strong>Poly Soup Primitives</strong>
    加载 Houdini 几何体时，此选项确定是否将 Alembic Polygon 网格转换为 Houdini Poly Soup[^n356-3] 基元。Houdini Poly Soup 基元使用较少的资源来存储和渲染。
    - No Poly Soup Primitives 没有Poly Soups
      不会创建多边形汤基元。网格中的每个面都有一个唯一的 Houdini 多边形基元
    - Use Poly Soups For Polygon Meshes 将 Poly Soups 用于多边形网格
      在可能的情况下，为 Alembic Polygon Meshes 创建polygon soup。如果网格上有统一的属性或面集，则当前不会执行此操作
    - Use Poly Soups Wherever Possible 尽可能使用Poly Soups
  - <strong>Transform Geometry To World Space</strong>
    将每个对象的世界空间转换（相对于存档的根）烘焙到对象的基元中
  - <strong>Use Visibility</strong>
    使用 Alembic 文件中定义的可见性设置来确定是否加载几何图形。加载 Alembic 延迟加载基元时，仍会加载隐藏的基元，但不会创建任何可见的几何图形。将可见性与 Alembic 延迟加载基元一起使用可能会产生额外的成本。
  - <strong>Set Zero Time for Static Geometry</strong>
    将静态几何体的时间/帧设置为 0，而不考虑指定的帧。这是一项优化，当同一形状节点有多个实例时，可以让 mantra 加载静态几何体的速度稍快一些。
  - <strong>Primitive Groups</strong>
    此选项可以创建大量不相交的组，推荐使用属性方式
  - <strong>Subdivision Group</strong>
    加载 Houdini 几何图形时，Alembic 文件中的所有细分形状节点都将添加到此组中

- ### <strong>🍎Selection 过滤方式</strong>
  - <strong>[Object Path 对象路径](#p-2707135ee4)</strong>
  - <strong>Object Exclude 对象排除</strong>
    不加载此处指定的对象
  - <strong>Object Pattern 对象模式</strong>
    只有与此模式匹配的对象才会被加载。这是一种比对象路径更通用且可能更简单的指定要加载的对象的方法。
  - <strong>Animating Objects 过滤动画对象</strong>
    - Include All Primitives (default)
    - Only Static Primitives  仅加载静态基元
    - Only Deforming Primitives仅加载变形基元
    - Only Transforming Primitives仅加载转换基元
    - Only Deforming or Transforming Primitives仅加载变形或变换基元
  - <strong>Load Polygons 加载多边形
    Load Curves 负载曲线
    Load NURBS 加载 NURBS
    Load Points 负载点
    Load Subdivision Surfaces
    Load Maya Locater</strong>
  - <strong>Box Culling 箱式剔除</strong>
    根据边界框加载基元
    - No spatial filtering (default)无空间过滤（加载所有基元）
    - Load Objects Entirely Inside Box
      仅加载完全包含在指定边界框内的对象
    - Load Objects Partially Inside Bo
      仅加载其边界框与指定边界框相交的对象
    - Load Objects Entirely Outside Box
      仅加载完全超出指定边界框的对象
    - Load Objects Partially Outside Box
      仅加载其边界框未完全包含在指定边界框中的对象
  - <strong>Use First Input To Specify Box</strong>
    使用input 的边界框
  - <strong>Box Size/Center 边界框尺寸</strong>
  - <strong>Size Compare 尺寸比较</strong>

- ### <strong>🍎Attributes 属性的过滤与创建</strong>
  - <strong>Point Vertex Primitive Detail Faceset Attributes</strong>
    仅加载与给定模式匹配的Point Vertex Primitive Detail Faceset属性

    > 无论是否匹配，都将创建 Alembic 节点上的固有属性
  - <strong>[User Properties 用户属性](#p-6a362d6bc2)</strong>
  - <strong>Add Path Attribute 添加路径属性</strong>
  - <strong>Path Attribute Path属性</strong>
  - <strong>Add Filename Attribute 添加文件名属性</strong>
  - <strong>Filename Attribute filename属性</strong>
  - <strong>[Remap attributes 重新映射属性](#p-93359ebcef)</strong>

[^n356-1]: 内部的Alembic Xform，创建对Alembic Archive的通道引用。这意味着对 Alembic Archive 参数所做的任何更改都会同步到内部的Alembic Xform上，例如File Name,FPS, FRAME OFFSET,load as, display as等等

[^n356-3]: polysoup：把面压缩为1个primitive，保留point和vertex。如果是pack的话，则会压缩掉所有的prim、point、vertex <br>作者：傲娇二元水 https://www.bilibili.com/read/cv36815177/ 出处：bilibili

---

<a name="s-d6f0186fc"></a>

## ROP Alembic Output

- [Alembic (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/out/alembic.html)
- 将场景导出到 Alembic 存档。Alembic 是一种常见的交换格式，用于在不同的 3D 软件包之间移动几何图形和动画。
- 但存储秒数，也就是30FPS保存30F，如果放到60FPS的C4D里就会变成60F，放到15FPS的C4D里就会变成15F

![ROP Alembic Output](../../media/38bb9cd65158e1.png)

---

- 如果将备用参数添加到名为 `abc_collapse` 该对象且其值不为零的对象，则此节点将跳过该对象并将其从存档中省略。另请参阅 Collapse 参数。
- 对于多边形网格，Alembic 库对位置 （ `P`）、法线 （  `N` ）、纹理坐标 （ `uv`） 和速度 （ `v` ） 的处理方式与其他属性不同。此节点尝试以 Alembic 库预期的形式表示几何图形，以便更好地与其他应用程序兼容

  例如，如果您具有 `v` 顶点属性，则此节点会将其写出为点属性

  为避免这种篡改，请使用与“特殊”属性之一不同的名称。例如，如果确实需要导出顶点速度，请将属性命名为不同的名称，例如 `v2` 或 `vv`

[Create intermediate directories](11-1-工程格式、缓存写入与ROP.md#p-df05949f21):可以创建不存在的目录

返回主章　[跨软件互通(C4D、Alembic、FBX)与缓存体系](../11-跨软件互通-C4D-Alembic-FBX与缓存体系.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
