[DDC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01B-Houdini快捷键速查.md)

# 03 · Volume、VDB 与地形基础

[原生 Volume vs OpenVDB 与四大 VDB 类型](#s-8f3f7d2dc) · [四大可视化节点与关键避坑](#s-7c0851c14) · [Volume Wrangle 铁律与 10 大实战 VEX 配方（原 VDB && VOLUME-LY 精华）](#s-7e29bfd8f) · [核心 VDB 节点参数精要与 6 大实战工作流](#s-7442c8178) · [HeightField（高度场）地形全流程](#s-76b81c1bb)

> [!NOTE]
> **本章定位**
> 全面整合原生 Volume 与 OpenVDB 四大类型、体素场 Group 选择与矢量场双向转换暗坑、可视化避坑、**Volume Wrangle 内置变量与 10 大 VEX 代码配方**、核心 VDB/Volume 节点深层参数（含 `Volume Deform`、`Volume Noise Fog` 双层制云、`VDB Vector From Scalar`）、**6 大 VDB 实战工作流**，以及完整的 **HeightField** 地形与 Copernicus 联动流。烟火解算与 Gas 微解算器进阶详见 **[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)**。

---

<a name="s-8f3f7d2dc"></a>

## 一、原生 Volume vs OpenVDB 与四大 VDB 类型

**看图**　看表面之前先看体素。窄带 SDF 的零等值面定义边界，Fog 的数值表示密度，二者不能共用相同的阈值判断。

| VDB 与 Volume | 粒子生成 VDB |
| :---: | :---: |
| ![VDB 与 Volume](../media/a1c7b6de35057d.png) | ![粒子生成 VDB](../media/93164100926b72.png) |

| 特性 | 原生 Volume | OpenVDB (VDB) |
| :--- | :--- | :--- |
| **底层结构** | 规则 3D 立方体稠密阵列，空白区域同样占内存 | **稀疏树状结构**，只激活并存储有值体素（**即使 Fog VDB 也仅激活内部，非整块立方体**） |
| **矢量场存储** | 仅存 float，Vector Volume 实为 3 个独立 float prim（`vel.x/y/z`） | 原生支持 float 与 **`VDB Vector`**（单 prim 存储 3D 向量） |
| **适用场景** | HeightField 2D 地形、旧式节点；**注意 DOP 内绝大多数微解算器底层仍基于原生 Volume**（传入 VDB 会自动转换） | **所有现代 3D 体积工作流首选**（云、SDF 碰撞、布尔、FLIP 出网、Pyro 源） |

> [!WARNING]
> **两大基础必踩暗坑：选场语法 & 矢量场双向转换**
> 1. **在 SOP Group 栏选中指定体积场**：Volume / VDB 场**不是 Group**，而是带有 `s@name` 属性的 Primitive；因此选择特定场必须写 **`@name=density`**（或通配 **`@name=vel.*`**），直接填 `density` 无效！
> 2. **Volume ↔ VDB 矢量场转换不对称**：`Convert VDB` 把 **VDB → Volume** 时，矢量场 `vel` 会自动拆为 3 个标量场 `vel.x`/`vel.y`/`vel.z`；但反过来 **Volume → VDB 不会自动合并**，必须手动接 **`VDB Vector From Scalar`**（旧名 `VDB Vector Merge`）才能重新合为单个 Vector VDB！

<a name="s-6e830ca5d"></a>

### VDB 四大分类与激活规则
1. **SDF (`surface`)**：仅内外 Band（默认 3 层体素）激活；表面 = `0`，外部 = **正**，内部 = **负**。正负体素共同决定零等值面——**若偏移过大导致全正或全负，表面会直接消失！**（需全空间距离场可勾 `Fill Interior`）。
2. **Fog VDB (`density`)**：物体内部全激活，值从表面 `0` 过渡到内部 `1`；`Interior Band Voxels` 决定向内多少个体素达到 `1`（`Exterior Band` 对 Fog 无意义）。
3. **Attribute VDB（float / vector）**：把模型表面属性（如 `@N`、`@v`、`@Cd`）按 SDF Band 方式稀疏烤进体素场。
4. **Vector VDB (`gradient` / `vel`)**：**视口默认完全不可见**，必须配合 `Volume Trail` / `VDB Visualize Tree` / `Volume Slice` / `addpoint` 观察。

> [!TIP]
> **检查有符号距离场的窄带**
> 标准 SDF 外部为正，表面为零，内部为负。窄带以外的值可能保持常数。需要从梯度取得可靠方向时，把采样点放在有效带内。合并 VDB 前先对齐变换与采样尺度。

> [体积采样、VDB 与可视化](topics/03-1-体积采样、VDB与可视化.md) · [体积变形、云层与噪波](topics/03-2-体积变形、云层与噪波.md)

---

<a name="s-7c0851c14"></a>

## 二、四大可视化节点与关键避坑

| 可视化节点 | 适用类型 | 关键避坑与进阶用法 |
| :--- | :--- | :--- |
| **`VDB Visualize Tree`** | **SDF**、Vector VDB | **对 Fog VDB 显示错误**（看 Fog 改用 `Volume Slice`）；选 `Active Voxels → Points with Values` 可把体素值（含 Vector）转点属性，`Points with Index Coordinates` 写 `v@VDB_ijk` |
| **`Volume Slice`** | **Fog VDB**、原生 Volume、Vector | **对 SDF 显示错误**（看 SDF 改用 `VDB Visualize Tree`）；默认红=1、紫=0；`Mesh/Points` 模式可生成点并写入体素值（支持查看 Pyro **负温度场**） |
| **`Volume Visualization`** | 所有密度/温度场 | 仅重映射视口显示与阴影，**不修改真实体素数值** |
| **`Volume Trail`** | **Vector Volume / Vector VDB** | 输入点云 + 速度场 `vel`，画出流体涡旋 3D 流线 |

- **视口外框与紧贴包围盒小技**：查看原生 Volume 外框打开视口右侧工具栏 **`Display Hulls`**；获取非空体素的紧贴包围盒可用 **`Scatter`（在密度内散点）→ `Bound`**。

---

<a name="s-7e29bfd8f"></a>

## 三、Volume Wrangle 要点与 10 大实战 VEX 配方（原 `VDB && VOLUME-LY` 精华）

<a name="s-97ef23c8c"></a>

### 核心要点
1. **必须先声明目标体积名**（如 `@surface;`、`v@curveu;`），且即使只声明一个也会遍历 Input0 所有 prim（注：在 Volume Wrangle 里根据体素位置创建点时，**必须存在场的调用**如 `@density = @density;`，否则无法创建点）。
2. **不可修改 `@P`**；写入点属性必须用 `addpoint(0, @P)` + `setpointattrib()`。
3. **核心函数**：`volumesample` / `volumesamplev` / `volumesmoothsample`、`volumegradient`、`volumeres`、`volumepostoindex` / `volumeindextopos`、`volumeindex` / `volumeindexv`、`volumevoxeldiameter`（完整函数速查见 [VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md)）。
4. **Volume Wrangle 增量内置属性速查**：

| 内置变量 | 类型 | 含义与实战用途 |
| :--- | :---: | :--- |
| `v@P` / `v@center` | `vector` | 当前体素的世界坐标 / 所在体积盒的中心世界坐标 |
| `v@dPdx` / `v@dPdy` / `v@dPdz` | `vector` | 体素沿局部 X/Y/Z 步进 1 格对应的**世界空间位置增量**（体素尺寸与旋转基向量；单轴体素边长即 `length(v@dPdx)`，亦可配合 `volumevoxeldiameter()` 或 `v@voxelsize` 读取体素尺度） |
| `i@ix` / `i@iy` / `i@iz` | `int` | 密集 Volume 当前体素的 3D 整型网格索引 |
| `i@resx` / `i@resy` / `i@resz` | `int` | 密集 Volume 三轴总分辨率（体素数） |
| `i@primnum` | `int` | 当前处理的体积图元编号（可用于筛选特定场或传给 `volumesample(0, @primnum, ...)`） |

<a name="s-dc91f5ba0"></a>

### 10 大高频 Volume VEX 配方
```c
// 1) 采样 SDF 并加点可视化外部正体素
@surface;
float dist = volumesample(0, 0, @P);
if (dist > 0) {
    int pt = addpoint(0, @P);
    setpointattrib(0, "dis", pt, dist);
}

// 2) Vector VDB 采样加点（必须带 v@ 前缀！）
v@curveu;
int pt = addpoint(0, @P);
vector val = volumesamplev(0, 0, @P);
setpointattrib(0, "curveu", pt, val);

// 3) 精确计算单个体素尺寸
@surface;
vector bbox_size = getbbox_size(1);
vector vres = volumeres(0, 0);
float voxel_size = bbox_size.x / vres.x;
setpointattrib(0, "size", 0, voxel_size);

// 4) 手写等效 Lattice From Volume（生成 Volume Deform 所需的 rest + ix/iy/iz）
@density;
int pt = addpoint(0, @P);
setpointattrib(0, "rest", pt, @P);
vector res = volumepostoindex(0, 0, @P);
setpointattrib(0, "ix", pt, res.x);
setpointattrib(0, "iy", pt, res.y);
setpointattrib(0, "iz", pt, res.z);

// 5) SDF 噪波凹陷 / 表面偏移（偏移量不可超出 Band 范围否则表面消失）
@surface -= 0.1;
float n = noise(@P);
@surface += fit(n, 0.5, 1, 0, 1);

// 6) 计算梯度并按 SDF 正负（内外）着色
@surface;
int pt = addpoint(0, @P);
float dist = volumesample(0, 0, @P);
vector grad = volumegradient(0, 0, @P);
setpointattrib(0, "dist", pt, dist);
setpointattrib(0, "gradient", pt, grad);
setpointattrib(0, "Cd", pt, (@surface > 0) ? {1,0,0} : {1,1,1});

// 7) 制作「夹击梯度场」（将内外粒子牢牢死锁吸回 SDF 零等值面）
@surface;
v@gradient *= 0.05;
if (@surface > 0) v@gradient *= -1;

// 8) 双叉乘构造严格贴合表面的切向流场（Point Wrangle）
vector dir = normalize(cross(@N, @v));
v@dirok = cross(@N, dir);

// 9) 自定义空间牵引场 v@dir（按相对高度混合表面最近点与中心点）
v@dir;
vector p_surf = minpos(1, @P);
vector p_center = point(1, "P", 0);
vector dir0 = normalize(p_surf - @P);
vector dir1 = normalize(p_center - @P);
float mix_w = chramp("mix", relpointbbox(1, @P).y);
v@dir = lerp(dir1, dir0, mix_w);

// 10) VDB Morph SDF 双模型颜色平滑混合
vector newcolor = point(1, "Cd", @ptnum);
@Cd = lerp(@Cd, newcolor, chf("mix"));
```

---

<a name="s-7442c8178"></a>

## 四、核心 VDB 节点参数精要与 6 大实战工作流

<a name="s-651dfa65e"></a>

### 1. 节点细节与避坑
* **`VDB From Polygons`**：Input2 可接入参考 VDB 自动对齐 `Voxel Size` 与朝向；原生 Volume 值为零的区域转出 VDB 分辨率为零。
* **`VDB From Particles`**：粒子半径 = `@pscale * Point Radius Scale`（无 `@pscale` 默认 1），**半径至少达到 `1.5 * Voxel Size` 才会生成体素**；`Particle Footprint` 切 `Velocity Trail` 可按速度拉拖尾；两个易忽略参数：**`Minimum Radius in Voxel`** 自动过滤半径过小的孤立粒子防闪烁噪点，当粒子半径 $\le$ `Half-Band Voxels` 时球体内部会被全激活为 Active Voxels。
* **`Convert VDB`**：Input2 控制拓扑布线与属性传递；**✨ 隐藏神技：Input3 接入 Fog VDB Mask 可直接对输出的 Polygon 做布尔交集！** `Isovalue` 可偏移等值面，`Adaptivity`（`0.01~0.05`）自适应降面。
* **`VDB Combine` & `VDB Merge`**：`VDB Combine` 把两路合并为**单个 VDB prim**（多流体框合并用 `VDB Combine` 开 `Flatten All A` + `Add`），分 Fog 类（Add/Sub/Mul/Max/Min）、SDF 类（Union/Intersection/Difference）、Activity 类；多 VDB 合并用 **`VDB Merge`**，注意 `Collation`（`name` 按同名合并 vs `all` 全部合并）与 `Merge Operation`。
* **支持第 2 口 Mask 遮罩输入的 6 大 VDB 节点**：`VDB Combine`、`Convert VDB`、`VDB Clip`、`VDB Analysis`、`VDB Morph SDF`、`VDB Reshape SDF`。
* **`VDB Reshape SDF` & `VDB Smooth SDF`**：前者膨胀（`Dilate`）/收缩（`Erode`）/开闭（`Open/Close`）并自动保持 Band 宽度（Input2 遮罩用 Fog VDB）；平滑 SDF 必用 `VDB Smooth SDF`，非 SDF 用 `VDB Smooth`。
* **`VDB` 空节点 + `VDB Activate`（视锥剔除神技）**：空 VDB 不可直接赋值，须用 `VDB Activate`（Position / Expand / Fill SDF / Reference）激活；**实用技巧**：建一个按相机视锥（`Camera Frustum`）生成的 VDB，配合 `Group → Keep in Bounding Regions (Bounding Volume)` + `Blast` 一键剔除镜头外不可见面，大幅省内存！
* **`Volume Merge` / `Volume Mix` / `Attribute from Volume` 避坑**：
  - `Volume Merge` 的 Input 0 接一个设定好目标体素尺寸的空 `Volume`，可直接把 Input 1 的旧体积重采样到目标分辨率；多层密度叠加优先用 **`Maximum`** 防止叠爆 `> 1`。
  - `Volume Mix` 设为 `User` 模式可用 `$V`（当前体素）与 `$V2` 写表达式混合。
  - **`Attribute from Volume` 矢量场坑**：将速度等矢量场采回几何体点属性前，**必须先用 `VDB Vector From Scalar`（旧名 `VDB Vector Merge`）合并为单个 Vector VDB**，否则无法正确采样三轴矢量！
* **`Volume Deform` + `Lattice From Volume`（H19+ 解算后零重算形变流）**：替代 H19 前在 DOP 里用 `Gas Curve Force` 重算引导的老流程——用 **`VDB Resample`（可选降采样提速）→ `Lattice From Volume` → `Bend` / `Point Deform` / 点噪波动画 → `Volume Deform`**（`Volume Rasterize Lattice` 为底层进阶版），模拟结束后即可自由艺术定向！
* **`Volume Noise Fog`（H19+ 双层快速制云与消硬边）**：现代制云无需手连复杂 `Volume VOP`——叠两层 **`Volume Noise Fog`**（第二层混合模式设为 **`Multiply`**）实现「大轮廓云团 × 高频碎细节」分层可控，密度不足接 `Volume Mix` 放大；算体素距包围盒边界的距离重映射 `0..1` 乘 `density` 即可消除 Box 侧面平切硬边。
* **`Volume Rasterize` 家族 7 节点区分**：**`Volume Rasterize Attributes`**（现代万能主力，支持运动模糊与 `pscale`，Pyro 发射源标配）、`Volume Rasterize`（VEX 即时逐体素评估）、`Volume Rasterize Curve`（读 `pscale`+`density` 扫线）、`Volume Rasterize Hair`、`Volume Rasterize Particles`、`Volume Rasterize Points`、`Volume Rasterize Lattice`。
* **原生 Volume 常用专项节点索引**：`Volume Compress`、`Volume Optical Flow`（光流场）、`Volume FFT`（频域）、`Volume Velocity from Curves` / `Surface`、`Volume Feather`、`Volume Sharpen`、`Volume Arrival Time`（最短到达时间场）。

> [!TIP]
> **Pyro 烟火体积实战延伸**
> 关于 `Volume Rasterize Attributes` 的 `Coverage` 黑边坑、`Source Attribute` 隔离、Sparse 稀疏解算、视口 `Limit Resolution` 调优以及 15+ 个 `Gas` 体积微解算器源码解析，请直达 **[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)**。

<a name="s-24d31ad74"></a>

### 2. 六大 VDB 经典实战工作流
1. **无破面布尔圆角 / 曲线雕刻**：球体 A 与曲线粒子 VDB B → `VDB Reshape SDF` 扩缩 → `VDB Combine`（Union→Intersection→Difference）→ `VDB Smooth SDF` → `Convert VDB` → `Measure` 曲率着色。
2. **破损面片修补**：`bad VDB - 原始 VDB` 得实体补丁 → 原始模型 `Peak` 后转 Fog VDB 接入 `Convert VDB` Input3 截出贴合表皮 → `Mask Along Geometry` + `@Alpha = @mask;` 边缘淡出。
3. **SDF 表面生长动画（防终点凹洞）**：`Solver` 内串联 **`VDB Analysis`（必须在 Solver 内，否则扩到 Band 边界即停）** → `Volume VOP` 将 `gradient` 与 `curlnoise` 混合 → `VDB Advect` → `VDB Combine` 与目标 SDF 取交集。*防凹洞*：在 `Volume VOP` Input2 采样目标 SDF，用 `fit(min, 0 → 0, 1)` 作权重再和纯 `gradient` 混一次。
4. **粒子沿模型表面滑行**：一路做“夹击梯度场”吸向表面，一路做 `Point Velocity` + 双叉乘切向流场转 VDB → 在 `Solver` 用两级 `VDB Advect Points`（或在 `POPNet` 用两级 `POP Advect by Volumes`，梯度场为主导 + `POP Grain` 防穿插）。
5. **圆润碎片重构**：`Voronoi Fracture` → `For-Each Connected Piece` 内转 VDB+Smooth+Convert；或在 `Solver` 内用 `VDB Advect` 膨胀内部球体填满容器后 `Pack` + `AttribTransfer` 还原颜色。
6. **螺旋域引导力场**：在 `Volume VOP` 融合 `tangentu`（+curlnoise）、`-normalize(gradient)`（*turbnoise）、`surface`、`curveu`（fit+ramp）与自定义牵引场 `v@dir`，经叉乘与三级 Mix 输出丝滑引导场。

---

<a name="s-76b81c1bb"></a>

## 五、HeightField（高度场）地形全流程

HeightField 本质是**一组同分辨率的 2D Volume 图层**（`height`、`mask`、`flow`、`sediment`、`bedrock`、`debris`）：
1. **起形**：`HeightField`（前期 `Grid Spacing = 2`，出图改 `0.5`）→ `HeightField Noise` → `HeightField Distort by Noise` → **`HeightField Project`**（将任意 3D 资产压印进地形）。
2. **遮罩**：`HeightField Mask by Feature`（按 Slope 坡度 / Height 高度 / Curvature 曲率 / Occlusion 遮挡生成 `mask`）+ `HeightField Paint` / `Mask Blur`。
3. **物理侵蚀**：**`HeightField Erode`**（水力 Hydro 冲沟 + 热力 Thermal 碎石坡；跑 20~50 帧满意后务必 `TimeShift` 定格并 **`File Cache`** 存盘）。
4. **散布与导出**：`HeightField Scatter`（按 mask 自动避障撒树/石，生成 `orient`/`pscale`）→ `Convert HeightField` 转网格，或直接接入 **[COP · Copernicus与图像处理](06-COP-Copernicus与图像处理.md)** 生成 8K PBR 贴图！

## 相关专题

- [体积采样、VDB 与可视化](topics/03-1-体积采样、VDB与可视化.md)
- [体积变形、云层与噪波](topics/03-2-体积变形、云层与噪波.md)

---

[← SOP几何体与程序化建模](02-SOP几何体与程序化建模.md) · [VOP与VEX核心编程 →](04-VOP与VEX核心编程.md) · [Houdini 目录](README.md) · [DDC](../README.md)
