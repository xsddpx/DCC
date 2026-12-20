[DCC](../README.md) · [Blender 目录](README.md) · [专题](topics/README.md) · [快捷键](01A-Blender快捷键速查.md)

# 06 · 几何节点（Geometry Nodes 详尽版）

[核心架构：几何流、Field 字段与属性域](#s-dbac35255) · [常用节点分类速查表](#s-5022c9a84) · [四大核心区域（Zones）与 Blender 4.3~5.0 新特性](#s-936617d3d) · [5 个必会完整实战模板](#s-1ac38ab18) · [常见翻车排错清单](#s-9a4e17ea3)

> [!TIP]
> **给学过 Houdini 的最佳映射心法**
> Blender 的 **Geometry Nodes（GN）** 就是内置在修改器里的程序化节点系统，与 Houdini SOP 高度同构：
> - `Group Input` = 上游输入节点 + HDA 对外暴露的参数面板；`Group Output` = 最终显示节点。
> - **核心差异**：Houdini 是「先把属性写死到点/面上，再流下去」；Blender GN 默认用 **Field（字段，菱形插口）** 懒求值——节点先组装好数学计算公式，直到连入具体的几何执行节点时才瞬间对每个元素求值。

---

<a name="s-dbac35255"></a>

## 一、核心架构：几何流、Field 字段与属性域

**看图**　节点密集时先整理连线，保持主几何从左向右流动，把选择与权重字段放在支路。

![节点连线外观与偏好设置](../media/b85e2f0fb2ea17.png)

<a name="s-5e138bc91"></a>

### 1. 插口形状与颜色全解
- **插口形状**：
  - **圆形**：单个常量值，或一整份 Geometry 几何体。
  - **菱形（Field，字段）**：按元素动态求值的函数（每个点/面结果不同），例如 `Position`、`Normal`、`Index`、`Noise Texture`。
  - **带点菱形**：既支持单值输入，也支持 Field 输入。
- **常见插口颜色**：
  - 绿 = Geometry（几何体）｜灰 = Float（浮点）｜蓝绿 = Integer（整数）｜粉红 = Boolean（布尔）｜蓝紫 = Vector（三维向量）｜黄 = Color（颜色）｜紫 = Rotation（四元数旋转，4.0+ 独立类型）｜青 = Matrix（4×4 变换矩阵，4.2+）｜浅蓝 = String（字符串）｜橙 = Object / Collection / Material。

<a name="s-d4e6cd47e"></a>

### 2. 六大属性域（Domains）与属性流转机制
| 属性域 | 对应元素 | 典型内置属性 | 注意事项 |
| --- | --- | --- | --- |
| **Point** | 顶点 / 曲线控制点 / 点云点 | `position`、`radius`、`id` | 最常用；变换位置均作用于 Point |
| **Edge** | 网格边 | `crease`、`sharp_edge` | 读边长常用 `Edge Vertices` 算距离 |
| **Face** | 网格面 | `material_index`、`shade_smooth`、`normal` | 筛选顶部/朝上面常在 Face 域读 Normal.Z |
| **Face Corner** | 面角（每个面的每个顶点角） | `UVMap`、顶点色（Color Attributes） | UV 必须存在 Face Corner 域才能被 Shader 正确读取 |
| **Spline** | 整条样条曲线 | `cyclic`、`resolution` | 控制整条曲线是否闭合、采样精度 |
| **Instance** | 实例整体 | Transform 矩阵 | 实例不展开内部点，极其省内存；**实例化后改颜色常在 Instance 域存属性** |

<a name="s-66c19685b"></a>

### 3. 三大属性节点彻底区分（新手最易混）
1. **`Capture Attribute`（捕获属性）**：**匿名快照**。在拓扑发生改变之前（比如 `Curve to Mesh` 之前记录曲线的 `Spline Parameter` 进度 `0~1`），把当下的 Field 值“冻结拍张照”传给下游节点，网格变形后依然能读到原来的进度值。
2. **`Store Named Attribute`（存储命名属性）**：**显式写入持久化属性**。给属性起个名字（如 `mask`、`uv_custom`）存进几何体，可在右侧 Spreadsheet 查看，更可以在 **Shader 材质编辑器用 `Attribute` 节点直接读取**（填相同名字即可驱动材质颜色/粗糙度/发光）。
3. **`Evaluate on Domain`（在指定域求值）**：强制把某个计算（如 `Random Value`）先在 **Face 域**或 **Instance 域**算好再广播到 Point 域，避免同一块砖的四个顶点算出 4 个不同随机数导致撕裂。

<a name="s-ebc7d65c3"></a>

### 4. 调试与性能诊断
- **实时预览**：按 `Ctrl + Shift + 左键` 点击任意节点（自动接入 `Viewer`），同时在 **Spreadsheet（电子表格编辑器）** 选择 `Viewer Node` 即可逐行查看每个点/面/实例的精确数字。
- **节点耗时分析**：GN 编辑器右上角 Overlays → 勾选 **`Timings`（计时）**，每个节点上方会直接显示毫秒耗时（`ms`），一眼揪出性能瓶颈（通常是误加了 `Realize Instances` 或细分过高）。

> [!TIP]
> **同一个点为什么能有两组 UV**
> 共享顶点在相邻面上有不同的面角。UV 或分离法线需要在接缝两边保留差异时，用面角域存储。转成点域会合并同一点上的多个值。查看属性时还要区分几何节点的域和材质的属性读取方式。

> [流形、面角法线与顶点松弛](topics/02-2-流形、面角法线与顶点松弛.md) · [节点接口、属性与纹理采样](topics/05-2-节点接口、属性与纹理采样.md)

---

<a name="s-5022c9a84"></a>

## 二、常用节点分类速查表

| 分类 | 高频核心节点 | 核心作用 |
| --- | --- | --- |
| **网格操作** | `Set Position`、`Extrude Mesh`、`Scale Elements`、`Delete Geometry`、`Merge by Distance`、`Subdivision Surface`、`Set Shade Smooth`、`Dual Mesh`、`Mesh Boolean`、`Triangulate` | 位移、程序挤出、独立缩放面/边、条件删除、焊接、蜂窝对偶网格、节点布尔 |
| **曲线操作** | `Resample Curve`、`Trim Curve`、`Curve to Mesh`、`Mesh to Curve`、`Set Curve Radius`、`Set Curve Tilt`、`Spline Parameter`、`Curve Tangent`、`Fill Curve` | 等距重采样、裁剪生长动画、扫掠成管、曲线转网格、读沿线进度 `0~1` 与切线 |
| **点与实例** | `Distribute Points on Faces`、`Instance on Points`、`Translate/Rotate/Scale Instances`、`Realize Instances`、`Object Info`、`Collection Info`、`Join Geometry` | 撒点、实例化、局部变换实例、实化为真网格、引入外部物体/集合 |
| **空间采样** | `Geometry Proximity`、`Raycast`、`Sample Nearest Surface`、`Sample Index`、`Sample Curve` | 算最近距离、射线投射贴合地面/避障、跨模型采样属性、按索引取值 |
| **数学与旋转** | `Map Range`、`Compare`、`Math`、`Vector Math`、`Align Rotation to Vector`、`Rotate Rotation`、`Random Value`、`Noise / Voronoi Texture`、`Matrix` 矩阵节点（4.2+） | 区间映射、条件筛选 Selection、对齐法线/切线朝向、4×4 矩阵精准组合变换 |
| **流控与工具** | `Switch`、`Index Switch`、`Menu Switch`（4.1+ 下拉菜单切换）、`Bake`（4.1+ 静态烘焙节点缓存加速） | 给自定义资产暴露“风格下拉菜单”与节点中途烘焙缓存 |

---

<a name="s-936617d3d"></a>

## 三、四大核心区域（Zones）与 Blender 4.3~5.0 新特性

<a name="s-36c38d557"></a>

### 1. Repeat Zone（重复循环区，4.0+）
类似编程 `for` 循环，将本次迭代输出的几何体与数值喂回下一次迭代：
- **典型场景**：递归分形树枝、逐层叠加并旋转缩小的螺旋塔、多轮平滑/腐蚀算法、逐步布尔切割。
- **要点**：在 `Repeat Input` 设 `Iterations`（循环次数），把需要累加传递的几何或数值连到 `Repeat Output` 即可自动创建循环通道。

<a name="s-e65c4fddb"></a>

### 2. Simulation Zone（模拟区，4.0+）
每播放一帧，把上一帧 `Simulation Output` 的状态喂回 `Simulation Input`，并输出 `Delta Time`（帧间隔秒数）：
- **典型场景**：简易粒子系统（每帧 `Set Position` 叠加速度向量 `v`、速度再叠加重力 `g * dt`）、藤蔓沿表面生长、足迹/雨滴涟漪扩散、感染蔓延变色。
- **缓存导出**：在物体属性 `Physics` 或修改器 `Bake` 面板点击 **Bake** 把模拟结果写入磁盘缓存，确保渲染农场与拖动时间轴帧帧一致。

<a name="s-64c5dff91"></a>

### 3. For Each Element Zone（遍历元素区，4.3+）
**等价于 Houdini 的 For-Each Primitive / Point 循环**：
- 自动把输入几何体按选定域（Face / Spline / Instance / Point）拆分成一个个独立小块，对每一块独立执行内部节点树（如分别算包围盒中心、分别随机挤出不同高度、分别生成独立边框），结束后自动合并输出。

<a name="s-64f383356"></a>

### 4. Node Tools（节点工具，4.0+）与 4.5~5.0 新能力
- **Node Tools**：在 GN 编辑器顶部把模式从 `Modifier` 切换为 **`Tool`**，保存的节点树会直接出现在 3D 视图编辑/物体模式的菜单栏，像内置命令一样对**当前选中的点/边/面**执行一次性建模操作（如一键把选中面做成带框窗户）。
- **4.5 LTS 新节点**：
  - **`Import OBJ / PLY / STL / CSV`**：直接在节点树内读取外部文件与表格数据驱动可视化，无需手动导入场景。
  - **`Camera Info`**：实时读取活动相机位置、焦距与视锥体，配合 `Raycast` 或向量点积实现**相机视锥剔除（Camera Frustum Culling）**——只生成镜头看得到的草地与树木，大场景内存直降 80%！
  - **`Normalize Mesh`**：一键将任意尺寸的外部资产归一化到标准单位包围盒。
- **5.0 SDF 与体积网格（SDF Grid / Volume）**：
  - 用 `Mesh to SDF Grid` 把多组穿插硬表面转为有向距离场（SDF），做 **SDF 平滑并集/差集（Smooth Union/Difference）** 或 `SDF Grid Mean` 平滑倒角，再 `Grid to Mesh` 转回水密网格——无需传统布尔和雕刻，纯程序化做出极圆润的液态金属/有机机械融合！

---

<a name="s-1ac38ab18"></a>

## 四、5 个必会完整实战模板

<a name="s-d66cfb60f"></a>

### 模板 1：写实自然散布系统（防穿插 + 坡度剔除 + 相机剔除）
1. `Group Input` → `Distribute Points on Faces`（方法选 **`Poisson Disk`**，设 `Distance Min` 控制散布点之间的最小距离；实例可能因尺寸、形状或缩放而仍然相交，须另行检查碰撞或按最大尺寸预留间距）。
2. **坡度剔除**：`Normal` → `Separate XYZ` 取 `Z` → `Compare (Greater Than 0.7)` 连入 `Distribute Points` 的 `Selection` 口（太陡的悬崖不长树）。
3. `Collection Info`（勾选 `Separate Children` 与 `Reset Children`）→ `Instance on Points`（勾选 **`Pick Instance`**）。
4. **自然朝向与缩放**：`Distribute Points` 的 `Rotation` 接 `Rotate Rotation (Local)` 绕 Z 轴加 `Random Value (0 ~ 2*pi)`；`Random Value (Float, 0.7 ~ 1.4)` 接 `Scale`。
5. `Join Geometry` 合并原地形与实例 → 接 `Set Material` 输出。

<a name="s-919d16771"></a>

### 模板 2：程序化可变粗细藤蔓 / 电缆（曲线扫掠）
1. `Group Input (Curve)` → `Resample Curve`（`Length` 均匀采样）→ `Set Position`（叠加 `Noise Texture - 0.5` 做自然弯曲）。
2. `Spline Parameter (Factor)` → `Float Curve`（调成头粗尾细）→ `Set Curve Radius`。
3. `Curve to Mesh`（`Profile Curve` 接 `Curve Circle`，调 `Radius` 与 `Resolution`，勾 `Fill Caps`）→ `Set Shade Smooth` → `Set Material`。
4. **生长动画**：在 `Resample Curve` 前加 `Trim Curve`，K `End` 从 `0 → 1` 即可生长！

<a name="s-d0ea1b611"></a>

### 模板 3：动态地形 / 4D 波浪海面
1. `Grid`（调大 Size 与 Vertices）→ `Set Position`。
2. `Noise Texture` 切 **`4D`**，`Scene Time (Seconds)` × `0.3` 接 `W` 接口。
3. Noise 的 `Fac` → `Math (Subtract 0.5)` → `Math (Multiply 振幅)` → `Combine XYZ (Z)` → 接 `Set Position` 的 **`Offset`** 口。
4. 末尾加 `Set Shade Smooth` 与 `Set Material`。

<a name="s-83ded997d"></a>

### 模板 4：距离感应动态矩阵（Motion Graphics 经典）
1. `Grid` → `Instance on Points`（实例接一个带倒角的小方块）。
2. `Object Info` 引入一个动画空物体（设为 `Relative` 相对坐标）。
3. `Position` 与空物体 `Location` 连入 `Vector Math (Distance)`（或用 `Geometry Proximity` 算到任意网格的距离）。
4. `Map Range`（勾选 `Clamp`：`From 0~4` → `To 1.5~0.1`）接 `Instance on Points` 的 `Scale`，同时把 `0~1` 映射结果用 `Store Named Attribute ("prox")` 存进 `Instance` 域。
5. 材质里用 `Attribute ("prox")`（类型选 **`Instancer`**）接 `ColorRamp` 连 `Emission Strength`，实现空物体扫过哪里、方块就弹起发光！

<a name="s-1d52dc72c"></a>

### 模板 5：Simulation Zone 简易粒子发射器
1. `Simulation Input` 内部：每帧用 `Distribute Points on Faces`（`Seed` 接 `Scene Time (Frame)` 保证每帧随机点不同）生成新点，用 `Store Named Attribute ("vel")` 赋初始速度向量 → `Join Geometry` 合并进上一帧传来的旧点。
2. 对所有点：`Named Attribute ("vel")` + `(0, 0, -9.8) * Delta Time` → 存回 `"vel"` → `Set Position (Offset = vel * Delta Time)`。
3. 寿命销毁：每帧让 `"age"` 属性加 `Delta Time`，`Compare (age > 3.0)` 连入 `Delete Geometry` 自动销毁超龄粒子 → 输出到 `Simulation Output` → 最后 `Instance on Points` 挂上火星球体。

---

<a name="s-9a4e17ea3"></a>

## 五、常见翻车排错清单
1. **实例颜色全是同一个色？** → 在 Shader 里使用 `Attribute` 节点读取实例属性时，必须把 Attribute 节点的 `Type` 下拉从 `Geometry` 改为 **`Instancer`**；或者在 GN 里先 `Realize Instances` 再存属性。
2. **模型变成黑的或没材质？** → GN 里新生成的原始几何体（如 `Cube`、`Curve to Mesh`）不带原物体材质，必须显式加 **`Set Material`**。
3. **用了 `Object Info` 移动空物体没反应？** → 检查 `Object Info` 节点模式是否从 `Original` 切换成了 **`Relative`（相对）**。
4. **场景突然卡爆？** → 检查是否把 10 万个高模实例接进了 **`Realize Instances`**（能用实例就千万别实化；或者用 `Bake` 节点缓存重计算段）。

---

[← UV、材质节点与法线烘焙](05-UV、材质节点与法线烘焙.md) · [动画、骨骼绑定与驱动器 →](07-动画、骨骼绑定与驱动器.md) · [Blender 目录](README.md) · [DCC](../README.md)
