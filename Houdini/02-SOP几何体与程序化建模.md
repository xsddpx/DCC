[DDC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01B-Houdini快捷键速查.md)

# 02 · SOP 几何体、相似节点与程序化建模

[OBJ 与 SOP 边界、4 层级数据结构](#s-c998fa69f) · [4 种 Pack 机制与相似节点深度对比](#s-f45bf076a) · [Group（组）节点、通配符与选集规范](#s-7f18567af) · [Copy to Points、ForEach 与 Compiled Blocks](#s-9837b5e92) · [SOP Solver 8 大经典程序化动画配方（SOP-LY）](#s-a061a9189) · [UV、Time、Velocity、Ray 与 Camera Frustum 专题](#s-06d3dd7bc) · [KineFX 骨骼矩阵原理、Bone Deform 点云蒙皮与 APEX](#s-e0c679862)

[SOP-LY 图解与参数](topics/02-6-SOP节点与建模笔记.md#s-a35699a97) · [复制与循环](topics/02-4-复制朝向、区域打包与循环.md) · [附着与局部变换](topics/02-5-骨骼捕获、局部变换与矩阵附着.md)

> [!NOTE]
> **本章定位**
> 全面覆盖 OBJ/SOP 边界、4 层级数据结构与属性跨面插值要点、4 种 Pack / `Polygon Soup` 机制、**SOP 曲线与线框（Wire）7 大核心节点专题**、Group 选集语法、`Copy to Points` 官方矩阵合成公式、For-Each 与 `Compiled Blocks` 限制、**SOP Solver 8 大经典动画配方**、完整 UV 工作流、Time/Velocity/Ray/`fromNDC` 工具链，以及 **KineFX 矩阵原理与 `Bone Deform` 点云蒙皮专题**。

---

<a name="s-c998fa69f"></a>

## 一、OBJ 与 SOP 边界、4 层级数据结构

**看图**　反转图元顶点顺序会改变面朝向。Sort 可以只重排点号，用点号做匹配的下游节点需要重新检查。

| Reverse 对照 | Sort 的重排选项 |
| :---: | :---: |
| ![Reverse 对照](../media/de1384a9314f92.png) | ![Sort 的重排选项](../media/3e348bc22d3b01.png) |

<a name="s-dc026eb01"></a>

### 1. OBJ vs SOP 变换
- OBJ 的变换不会直接改写内部 SOP 点的局部位置。Object Merge 要在目标对象空间还原源对象的世界位置时，选择 Into This Object。
- **坐标精度**　单精度浮点数可分辨的间隔随坐标绝对值增大。远离原点处理微小细节时，先在局部空间完成运算，再恢复整体变换。需要时检查各节点的精度支持。

<a name="s-179f56d2a"></a>

### 2. 几何体 4 层级与拓扑公式
| 层级 | 关键字 | 核心特点与实战意义 |
| :--- | :--- | :--- |
| **Point** | `@ptnum` | 空间坐标载体（`v@P`），可脱离面独立存在 |
| **Vertex** | `@vtxnum` | 面的角点（四边面 `numvertex = numprim * 4`，三角面 `* 3`）；**`uv` 和硬边 `N` 常存在 Vertex 层** |
| **Primitive** | `@primnum` | 面、曲线、解析球、Volume、VDB、Packed；面朝向由 **Vertex 绕序**决定（`Reverse` 反转绕序翻法线）；存 `s@name`、`s@shop_materialpath`、`s@path`（跨软件层级） |
| **Detail** | `detail()` | 全局单份数据（如循环 `iteration`、总面积）；**注意**：将矢量（如 `@N`）Promote 到 Detail 后，它会随物体旋转而变化 |

<a name="s-0dd4a4721"></a>

### 3. 图元类型与属性跨面插值要点
- **`Polygon` / `Polygon Mesh` vs `Mesh`**：前两者本质仍是多个独立的多边形 Primitive；而 **`Mesh`** 类型把整张网格作为**单个 Primitive** 存储（转为 NURBS 时为完整单一曲面而非零散多片）。
- **二次图元（Quadratic Primitives）**：`Primitive` 类型的 `Circle` / `Sphere` / `Tube` 仅有 1 个中心点，具备矢量级数学解析精度与极低内存开销，极适合代理碰撞体与控制器。
- **Geometry Spreadsheet Vertex 记法**：如 `0:2 | 4` 表示 **`Prim 0` 的第 `2` 号 Vertex，绑定在 `Point 4` 上**。
- **属性放置层级的跨面插值要点**：
  - **Point 层**：属性在共享点处跨面插值——`@N` 产生平滑着色；**`@uv` 若放 Point 层会导致相邻 UV 岛强行缝合拉伸错乱**。
  - **Vertex 层**：每张面各自独立存储顶点值——可实现**硬边法线（Cusped Normals）与干净的 UV 接缝**。
  - **Primitive 层 `@N` 全黑坑**：若将 `@N` 放在 Primitive 层，3D 视口会渲染为**全黑**，且 Mantra 渲染器直接忽略 Prim 层 `@N`！

> [!TIP]
> **点、顶点和图元不能按数量互推**
> 一个共享点能对应多个面角。统计曲线、开放多边形或三角面与四边面混合的网格时，按每个图元实际拥有的顶点数求和。处理 UV 接缝时保留顶点级差异，避免过早升到点级。

> [点、顶点与图元类型](topics/02-1-点、顶点与图元类型.md) · [SOP 节点与建模笔记](topics/02-6-SOP节点与建模笔记.md)

---

<a name="s-f45bf076a"></a>

## 二、4 种 Pack 机制与相似节点深度对比

**看图**　曲线接缝先核对两段的起点和终点。连接后再做等距重采样，避免 Sweep 在接缝处突然扭转。

| 路径连接 | 连接结果 |
| :---: | :---: |
| ![路径连接](../media/2ad6c9b6d1ab4a.png) | ![连接结果](../media/a4dcbf8a7ff5fe.png) |

<a name="s-a42dbe302"></a>

### 1. 四种 Pack 类型对比与选型大坑
| Pack 类型 | 创建方式 | 内部原理与优缺点 |
| :--- | :--- | :--- |
| **In-memory Packed Primitives** | `Pack` SOP | 仅存内存指针；同一部件复制千份内存几乎不增，但复制体不能有独立属性（仅 `material`/`vel` 例外） |
| **Packed Disk Primitives** | `File` → `Load = Packed Disk Primitive` | 仅存磁盘文件路径，内存零拷贝 |
| **Packed Disk Sequence (PDS)** | `File` → `Load = Packed Disk Sequence` | 引用磁盘序列 + 帧索引 |
| **Packed Fragments** | `Pack`（`Pack By Name` + `Create Packed Fragments`）或 `Assemble` | 共享原始几何体引用并按 `name` 划分子集，允许每块独立属性。<br>**大坑 1（内存泄漏）**：若后续删掉大量碎片，**整份原始大模型仍常驻内存**，剩少量碎片时必须 `Unpack`！<br>**大坑 2（不支持 Cryptomatte）**：`Assemble` 默认开启 `Create Packed Fragments` 时缺乏独立对象层级，渲染器**无法输出逐块 Cryptomatte** → 修复：取消勾选（或右键 `Allow Editing of Contents` 改用标准 `Packed Geos`） |

- **选型要点**：大量**唯一**碎块用 `Packed Fragments`（需逐块 Cryptomatte 时改标准 `Packed Geos`）；同一资产**多份重复复制**用 `Packed Geometry`；静态超大高模省内存用 **`Polygon Soup`**。
- **`Polygon Soup` 性能原理与 2 大反向坑**：
  - *原理*：多个节点共享同一份不变的只读拓扑，免去每节点拷贝拓扑开销（适合高面数流体网格、Alembic 资产）。
  - **坑 1（低模反向变慢）**：低面数模型强转 `Polygon Soup` 反而更慢（管理开销大于收益）。
  - **坑 2（转换与节点限制）**：频繁在 `Polygon` ↔ `Polygon Soup` 间转换远不如全程 `Polygon`；仅支持不改拓扑的节点（`Edit`/`Transform`/`Mountain`），不支持 `PolyExtrude`/`PolySplit` 等改拓扑 SOP。
- **`Assemble` 内部本质** = `Attribute Create(name)` + `Primitive Split` + `Facet` + `Pack`（关闭 `Connect Inside Edges` 可在破碎前假装未裂开；`Path Attribute` 默认 `opfullpath('.')`）。
- **`Pack` 属性规则**：默认记第一个点属性，需透传给 pack 级属性/组在 `Transfer Attributes / Groups` 中显式填写；`Merge` 合并属性缺失时自动补 `0`（`@Cd` 补 `1,1,1`）。

<a name="s-2cd739e6b"></a>

### 2. 易混 SOP 节点精准对比表
| 功能领域 | 节点对比与精准分工 |
| :--- | :--- |
| **分类编号** | **`Connectivity`**：按拓扑连通性生 `class`；**`Cluster` / `Cluster Points`**：按空间位置或属性聚类生 `cluster` |
| **命名/转组** | **`Name`** 坑：默认 Group 空代表全选，会**覆写清空所有已有 `name`**（勾 `Name from Group` 可把组转 name）；`Groups from Name`、`Group Copy`（按 ID 传组）、`Group Transfer`（按空间传组） |
| **拆点/断边** | `Edge Cusp`、`Point/Prim/Vertex Split`、`Facet`（`Unique Points` / 按夹角 `Cusp Polygons`）；删面留点：`Add` = `Extract All Points`；`Clean` 封装了 `Fuse`+`Delete`+`Facet` |
| **边与线面** | 合并成整面用 `Dissolve`，焊成一点用 `Edge Collapse`，边界圆化用 `Circle from Edges`，切循环边用 `PolySplit`，均化边长用 `Edge Equalize`；面转线用 `Curve from Edges`（≈`Convert Line`）；打开面用 `Ends`；修剪曲线用 `Carve`；多线合一用 `Join`（Polygon 用 `PolyPath`）；交点打断用 `Intersection Analysis` + `Intersection Stitch` |
| **放样/扫掠** | `Cross Section` / `Skin`（NURBS）/ `PolyLoft`（Polygon）/ 现代 **`Sweep`**（内置半径 Ramp、Twist 与自动 UV） |
| **平滑/法线** | **`Attribute Blur`** 比 `Smooth` 更强，支持 `Weight Attribute` 权重控制，且可直接均化法线 |
| **矩阵归中复用** | `Transform` / `MatchSize` 开 **`Stash Transform`** 存 `xform` 矩阵 → 归原点做 Boolean/Ray → **`Restore Transform`**（或 `Transform by Attribute`）原样送回原位！ |

<a name="s-564b7d6e4"></a>

### 3. SOP 曲线与线框（Wire）7 大核心节点专题

> **曲线与线框 4 条通用法则**：
> 1. **Bezier 点数公式**（默认 `Order = 4`）：建议控制点总数满足 $N = (\text{Order} - 1)k + 1 = 3k + 1$，以形成完整光滑段。
> 2. **粗细属性优先级**：同层级 `f@width` 覆写 `f@pscale`；跨层级 **Point 层覆写 Prim 层**；`Copy to Points` 只认 `pscale` 不认 `width`。
> 3. **两种 `curveu` 渐变**：索引等分 `float(@ptnum) / (@numpt - 1)` vs 按真实物理弧长用 `UV Texture (Texture Type = Arc Length Spline)` 写入 `v@uv.x`。
> 4. **最快可渲染多边形线框**：`Ends (Close U = Unroll)` 将闭环拆开成独立折线 + 赋 `f@width` 直接渲染。

| 节点 | 核心定位 | 关键机制、参数与避坑 |
| :--- | :--- | :--- |
| **`Convert Line`** | 面/网格/曲线 → 分段 Polygon 线 | • 支持 Polygon / Mesh / NURBS 输入，**不保留原有属性与组**。<br>• **`Compute Length`**：自动为每条输出线段写入 `f@restlength`。<br>• **`Connect Path`**：点仅被单个 Prim 引用（无分支）时不打断，将无分支折线合并为整段单一 Prim（面转线、线转线均生效）。<br>• **`Make Isolated Loops Closed`**：对无外连分支的孤立闭合环路自动封回闭合多边形。 |
| **`Ends`** | 控制曲线/曲面首尾开合与夹紧 | • **`Close U/V` 6 模式关键辨析**：<br>&nbsp;&nbsp;1. `Open`：打开闭合面为线，**丢弃最后一条闭合边**；<br>&nbsp;&nbsp;2. `Unroll with New Points`：生成最后一段边，首尾点重合但不共享（独立新点）；<br>&nbsp;&nbsp;3. `Unroll with Shared Points`：生成最后一段边且首尾共享点；<br>&nbsp;&nbsp;4. `Close Straight` vs `Close Rounded`：对 Polygon 效果相同（直线闭合），**仅对 NURBS/Bezier 有区别**（`Preserve Shape U/V` 仅在 NURBS + `Close Rounded` 下保持端点切向曲率）。<br>• **`Clamp U/V`**（`No change`/`Clamp`/`Unclamp`）：控制 NURBS 端点是否吸附在首尾控制点原位（对 Polygon 无效）。 |
| **`Join` vs `Stitch` vs `Fillet`** | 三大曲线/曲面连接节点精准选型 | • **`Join`**（N 合 1）：合并为**单个 Prim**，继承属性；混合类型自动升阶（如 Poly + NURBS → NURBS）；3 种连序：`Connect Closest Ends`（默认最近端）/ 取消勾选按 Merge 顺序首尾连 / `Only Connected`（仅连重合端）；`Blend`（`Tolerance`/`Bias`/`Multiplicity` 尖角）主用于 NURBS。<br>• **`Stitch`**（拉扯缝合）：拉近首尾端点叠合，**会改变原形状、不新增线段、Prim 数量与编号保持不变**。<br>• **`Fillet`**（圆角桥接）：在端点间**新增过渡圆角 Prim**（总 Prim 数增加），**不破坏原曲线形态**（`Cut Primitives` 可裁掉过大转角）。`Fillet Type = Circular` 强制正圆并锁定 `LR Scale`；`Left/Right UV`、`LR Width/Scale/Offset` 精调起止位与张力；`Match input to fillets` 统一输出类型。<br>• *通用分组连法*（`Join` / `Fillet` 共有）：`All primitives` / `Groups of N`（每 N 条一组） / `Skip every Nth`（隔 N 条跨连）+ `Wrap Last to First`。 |
| **`PolyCut`** | 按点/边或属性阈值精准切割曲线 | • **4 种模式**（`Type = Points / Edges` × `Strategy = Remove / Cut`）：`Points + Cut` 将指定点裂为两个重叠点；`Edges + Remove` 删边。<br>• ** 核心隐藏神器（`Edges + Cut` → `Detect Edge Changes`）**：<br>&nbsp;&nbsp;1. **`Cut At Attribute Crossing`**：以世界空间等值面切割（如 `Cut Attribute = @P.x`、`Cut Value = 0.2` 即沿 $x=0.2$ 平面一刀切）；<br>&nbsp;&nbsp;2. **`Cut At Attribute Change`**：按属性累计变化量 `Cut Threshold` 沿顶点顺序多次分段（如 1m 边设阈值 `0.4` 在 `0.4` 与 `0.8` 处连切两刀，也支持对单轴 `@P.x` 差值切割）。<br>• **`Keep Polygons Closed`**：**仅对原本闭合的多边形有效**，开放曲线勾选无作用。 |
| **`PolyWire`** | Polygon 曲线生成平滑多边形管道（适合 L-System） | • 仅支持 Polygon / Polygon Mesh（不同于 `Wireframe`，生成平滑弯折与交叉多边形）。<br>• **属性驱动体系**：<br>&nbsp;&nbsp;- 粗细：`Wire Radius * Scale Attrib`（**相乘**）；接头防畸变：`Prevent Joint Buckling` + `Max Joint Scale`；<br>&nbsp;&nbsp;- 连续与封口：`Smooth Point`（`0`=中点断开/端点敞口，`1`=中点连贯/端点封盖），被 **`Smooth Attrib`**（`<0.5` 断开/敞口）与 **`Max Valence`**（连接分支数 `>= N` 的节点强制断开/敞口）覆写；<br>&nbsp;&nbsp;- 截面与路径细分：`Divisions`/`Div Attrib`、`Segments`/`Segs Attrib`（按边两端点属性**均值**决定段数）；<br>&nbsp;&nbsp;- **`Segment Scales` 与 `$NSEG` 刷新坑**：默认表达式 `1.0/$NSEG` 与 `1.0-1.0/$NSEG` 控制首尾切刀分布范围；修改 `Segments` 后若 `$NSEG` 未刷新，需切换节点 Bypass/重算一次。 |
| **`Sweep`** | 沿脊线扫掠横截面生成曲面/管状 | • **底层本质 = `Copy to Points` + `Skin`**：将 Input 2 截面（**务必在 XY 平面世界原点附近建模**，而非脊线起点）复制到 Input 1 脊线点上蒙皮；截面 `+Z` 默认对齐脊线切线（脊线有 `v@N` 时对齐 `@N`），`+Y` 对齐 `v@up`，且 **`f@pscale` 直接生效**！<br>• 输入为面时自动转线；无 Input 2 可用 `Surface Shape` 内置圆/方/线截面；多脊线分别扫掠、多截面由 `Cross Section Order` 控序。<br>• **关键参数**：`Stretch Around Turns / Max Stretch` 修正急弯变扁；`Reverse Cross Sections` 翻法线；**`End Cap Type = Side Single Polygon`** 专治“脊线闭合 + 截面开放”时两侧开口封盖；`Apply Scale Along Curve`（Ramp 变径）+ `Rotation`（沿脊线拧麻花）。 |

<a name="s-b2d8b19db"></a>

### 4. 高频建模隐藏用法与 VEX 实用配方
- **`Add` SOP 重建删面后的多边形防 Z 字扭曲**：删面留点直接用 `Add` 重连常因点号错序扭成 Z 字，先记录面内顶点顺序再排序即可无损重建：
  ```c
  // Run over: Vertices（随后删面留点 -> Sort 按 sort 排序 -> Add: Polygons By Group, By Attribute = primid）
  int ptorder[] = primpoints(0, @primnum);
  i@sort = find(ptorder, @ptnum);
  i@primid = @primnum;
  ```
- **VEX 缩放单个 Primitive**（模拟 `Primitive` SOP 底层）：`Facet(Unique Points)` 拆点 → `AttribPromote` 将 `P` 升至 Prim（`Average`，改名 `Pavg`）→ 再降回 Point → Wrangle 写 `@P += (v@Pavg - @P) * chf('scale');`。
- **`For-Each Feedback + Intersection Analysis` 无穿插随机拷贝**：Feedback 循环内将新拷贝与上一轮合并结果接进 `Intersection Analysis`，若交点数 `npoints(1) > 0` 则用 `Switch` 丢弃本次拷贝，否则并入总集合。
- **高频建模节点隐藏细节速查**：
  - `Carve`：`Second U` 写 `1 - ch("firstu")` 双向对称裁切；勾 `Cut at all internal U breakpoints` 按折点切独立 Prim。
  - `Refine`：`Unrefine` 模式按曲率自动简模减点；`Facet`：`Remove Inline Points` 清理共线多余点；**`Metaball`** 转多边形前接 `Facet` 精确法线可获解析级平滑（`Better metaball shading`），并支持搭 `Bulge`/`Magnet`/`POP Metaball Force`。
  - `Divide`：`Compute Dual` 将三角网转蜂窝对偶网；`Bricker Polygons` 网格切砖。
  - `Fuse`：仅勾 `Remove Repeated Vertices and Degenerate Primitives` 可清理退化面同时保留原始预设法线。
  - `Delete`：首尾索引直接写 `0` 和 `$N`；`Transform`：涉及缩放+居中时拆成两节点，防 `Transform Order` 破坏 `$ZMIN` 贴地表达式；`Reverse`：用 `Shift`（U/V Offset）移动闭合曲线/面的起点缝。
  - `Sort`：`Spatial Locality`（空间局部性排序提速点云与缓存）、`By Vertex Order`、`Optimize Internal Vertex Order`；**避坑**：`Random` 模式不支持仅作用于 Group，`By Expression` 为单线程极慢，务必先算属性再用 `By Attribute`。
  - **散点/对齐/着色实用工具**：`Mask From Geometry` 3 模式（Outside / Inside / Surface）；`Scatter and Align` 3 模式；`Scatter` 勾 `Override Prim Area` 按自定义密度权重散点；`Match Axis` 底层等价 `dihedral(A, B)`；`Point Relax` 支持 2D/3D 且降迭代更平滑；`Pack → Color → Unpack` 一键给碎块整体赋同色。*(更多拓扑与 VEX 代码模板见 [VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md))*

> [!TIP]
> **多个不相连的零件要打成同一个包**
> 先用 Connectivity 给连通块编号，分块打包后以代表点做 Cluster。检查簇的数量和空间分界，把分组结果写成图元级 `name`，再按名称打包。只有点数相等、点序连续且稳定时，才能直接按点号整除分组。

> [复制朝向、区域打包与循环](topics/02-4-复制朝向、区域打包与循环.md)

---

<a name="s-7f18567af"></a>

## 三、Group（组）节点、通配符与选集规范

* **有序组 vs 无序组 & 边组查看**：逐个点击选择生成保持顺序的 Ordered Group，框选为无序组；`Edge Group` 在 Geometry Spreadsheet 中**不可见**，须通过视口右侧 **`Display Group and Attribute List`** 独立高亮检查。
* **空组防 `Group Combine` 报错**：在 `Group` 的 `Base Group` 填 **`!*`**，或在 VEX 写 `@group_xxx;`（不赋值）预先创建空组。
* **手动选集、步进范围与 Edge Group 4 种写法**：
  - Point/Prim 步进跳选：**`n-m:keep,step`**（如 `0-100:2` 隔 2 选 1；**`1-100:2,3`** 每 3 个取前 2 个，即 `1,2,4,5,7,8...`）。
  - Vertex 写 **`5v1`**（5 号面第 1 顶点）。
  - **Edge Group 专属 4 种写法**：`n`（第 `n` 号面所有边）、`pn`（连到 `n` 号点的所有边）、`nem`（`n` 号面第 `m` 半边，如 `1e2`）、`pa-b`（点 `a` 到 `b` 的边，支持折线 `p5-8-7`）。
* **通配符与内联属性语法**：
  - 下拉框会同时显示 Group 名和 **Prim 字符串属性**（如 `@name`、`@type`）。
  - `*` 任意多字符、`?` 任意单字符（如 `?*`）、`[ABCD]` 字符集（**不支持 `[a-z]` 区间**）、`^` 排除、大括号组并/差 **`{arm* ^arm3*}`**。
  - **属性过滤要点**：直接写进 Group 栏时**不加类型前缀、比较符两边不留空格**（正确：`@P.y>0`；错误：`f@P.y > 0`）；支持离散与区间枚举（`@id=1,2,90,120`、`@id=5-10`、`@id="0-4 78"`）及内置属性过滤（`@intrinsic:indexorder<100`）。
* **核心 Group 节点与 VEX 技巧**：
  - `Group`：`Initial Merge → Union with Existing` 合并同名组；`Keep by Normals` 铺雪；`Include by Edges`（按锐角选硬边倒角、`Unshared Edges` 选开放边界并勾 `Boundary Groups` 自动拆 `group1_0/1`）。
  - `Group Expression`：右侧下拉自带常用预设（三角面 `@numvtx==3`、五边及以上多边形等）；VEX 中 `setpointgroup()` 第 4 参数除 `"set"` 外还支持 **`"toggle"`** 翻转状态。
  - `Group by Range`：`Relative to Start/End` 剔首尾、`Equal Partitions` 等分、`Range Filter` 隔 N 选 M。
  - `Group Expand`：外扩/内缩，`Flood Fill` 选拓扑连通面。
  - `Group Promote`：勾 `Include Only Elements on the Boundary` 提取面组外轮廓边；勾 `Output as Integer Attribute` 直接转整型属性。
  - `Group Paint`（滚轮调大小、中键橡皮）；`Group Delete`（勾 `Delete Unused Groups` 清空组）。

---

<a name="s-9837b5e92"></a>

## 四、`Copy to Points`、ForEach 与 Compiled Blocks

**看图**　把原型接到 Copy to Points 第一输入，把散点接到第二输入。先看散点的位置和方向，确认无误后再打开实例预览。

![Scatter and Align 的三种布点方式](../media/b955cd3a4870c1.png)

<a name="s-87159a207"></a>

### 1. `Copy to Points` 朝向优先级、官方矩阵公式与参数坑
1. **`3@transform` / `4@transform`**（旋转+缩放，**覆写 `orient`/`N`/`pscale`/`scale`**，仅保留 `pivot`/`trans`/`P`）
2. **`p@orient`**（四元数仅旋转，**最推荐**，可继续叠加 `f@pscale`、`v@scale`、`p@rot`、`v@trans`、`v@pivot`）
3. **`v@N` (+Z) + `v@up` (+Y)**
4. **`v@v`**（无 N 时作 +Z）

* **官方底层变换矩阵合成伪代码**：
  ```c
  // X = 平移(-pivot) | O = orient 旋转阵 | S = scale * pscale 缩放阵
  // L = 对齐阵（优先 N+up -> N -> v+up -> v）| R = rot 附加旋转 | T = trans + P | M = 3@transform / 4@transform

  if (has(N) && has(up) && up != {0,0,0})      L = mlookatup(N, 0, up);
  else if (has(N))                             L = dihedral({0,0,1}, N);
  else if (has(v) && has(up) && up != {0,0,0}) L = mlookatup(v, 0, up);
  else if (has(v))                             L = dihedral({0,0,1}, v);

  if (has(transform))     Transform = X * M * T;          // 覆写 orient/N/scale/pscale
  else if (has(orient))   Transform = X * S * (O * R) * T;
  else                    Transform = X * S * L * R * T;
  ```
* **两大高频参数坑**：
  - **`Pack and Instance` 生效前提**：**仅当 `Source Group` 为空时生效**；一旦填了源组，该选项静默失效！
  - **`Attributes from Target` 混合细则**：单条目标点属性只能 `Apply to` 一种输出层级（Point/Vertex/Prim）；`by` 支持 `Copy / Multiply / Add / Subtract / Nothing`（覆写前一行）。数值型源属性缺失时，`Multiply`/`Add` 退化为复制，`Subtract` 复制为负值；**对 Group 而言，`Multiply` = 交集、`Add` = 并集、`Subtract` = 差集**。
* **多变体复制（Piece Attribute）**：给 N 个模型分别写 `i@variant = 0..N-1` 后 `Merge` 进 Input1 → 目标点随机 `i@variant` → 勾 `Piece Attribute = variant` + **`Pack and Instance`**。
* **带动形变物体撒点两法**：① `TimeShift` 静帧撒点 + `Point Deform`；② `Scatter` 输出 `sourceprim`/`sourceprimuv` + **`Attribute Interpolate`**。
* **按空间位置分区域 Pack**：
  - *方案 1（多组件分散字母/建筑）*：先按连通性第一次 Pack（压成聚集点）→ `Cluster` 按位置聚类生 `name` → `Attribute Promote` 到 **Prim 层** → 按 `name` 第二次 Pack。
  - *方案 2（每组等点数 `zong`）*：`i@fen = floor(@ptnum / zong); s@name = itoa(i@fen);`。

<a name="s-4610748ae"></a>

### 2. ForEach 与 Compiled Blocks 多线程提速
- 性能阶梯：**能不用 For-Each 就不用，能用 For-Each 就不用已废弃的 Copy Stamp**；普通重型 SOP 链也建议用 `Compile Block` 提速并实测对比。
- **`For-Each` 4 模式与调试**：`Connected Piece`、`Named Primitive`、`Point`、`Number`（开 `Fetch Feedback` 模拟 VEX 递归）。在 Begin 点 `Create Meta Import Node` 读 `i@iteration` / `i@numiterations`；调试善用 **`Reset Cached Pass`**（改上游不刷缓存时重置）、**`Single Pass`** 单步排查，注意 `Block End` 的 `Auto Detect from Inputs` 模式规则。
- **`Compiled Blocks` 优势与 5 大硬限制**：
  - *优势*：不仅 CPU 多线程并行，还能让支持 OpenCL 的 GPU 节点驻留显存免去反复 CPU↔GPU 拷贝。
  - *硬限制*：① 内部禁止跨边界 `ch("../外部")`，须通过齿轮菜单 **`Add Spare Input`** 以 `-1` 索引读取（`ch("-1/param")`、`point(-1, ...)`）；② **Display Flag 必须在 `Block End` 上或下游**；③ 节点右上角带齿轮徽章表示不可编译；④ **不支持 For-Each 的 `Stop Condition`**，且 Begin 与 End 节点必须数量一一对应；⑤ **嵌套编译循环仅应对最外层勾选 `Multithread when compiled`**。

---

<a name="s-a061a9189"></a>

## 五、SOP Solver 8 大经典程序化动画配方（原 `SOP-LY` 精华）

**看图**　Solver 的反馈支路保留上一帧。脚印适合累计最大值，湿痕适合逐步衰减。用相同的遮罩输入就能比较两种结果。

| 脚印累积 | 湿痕消退 |
| :---: | :---: |
| ![脚印累积](../media/20c588d8ffc34c.png) | ![湿痕消退](../media/9a9cd8c600832a.png) |

> 通用范式：Input1 存跨帧状态，Input2 传驱动源；增加 `Substeps` 防跳跃断层；累加组设 `Group → Union with Existing`；累加属性写 `@collection += @opinput1_mask;`。

1. **打湿贴图 / 拖尾衰减**：每帧 `@Cd *= 0.9;` + `Attribute Blur`。
2. **无限扩张**：Solver 内 `Attrib Adjust Float`（动态 Noise `mask`，`Set Always`）→ `SoftPeak` 沿 `mask` 扩张 → `VDB from Polygons` + `Convert VDB` 重构网格。
3. **雪地脚印**：存档 Input2 `@Cd` → `@mask = @Cd.x;` → `Attribute Blur`（加 `Weight Attribute` 造细节）→ 曲线映射 → `SoftPeak`。
4. **无限分裂**：`Sort`（随机 seed=`$FF`）→ `Split`（配合 `Measure` 限制 `@area > min` 防切过小）→ `For-Each` 内 `MatchSize(Stash) → Boolean(Shatter) → Exploded View → MatchSize(Restore)` → `Merge` → 按 `@area` `PolyExtrude`。
5. **万能生长 & 避障**：Solver 内循环 `Attribute Blur`（接 Noise `blur` 到 `Weight Attribute` 控变速）+ `Attrib Adjust Float` 曲线提亮；避障写 `@mask = clamp(@mask - point(1, "barrier", @ptnum), 0, 1);`。
6. **反应扩散（Reaction Diffusion）**：在生长基础上再并行一组更大的 `Attribute Blur 2` + 压暗曲线 → Wrangle `@mask -= point(1, "mask", @ptnum);` → 拉高对比度，即出自然珊瑚/斑马纹！
7. **生长边缘波纹**：`Blast` 删 `@mask<0.2` → 提取边界点 → VDB 重构+平滑 → `Group Transfer` 传边缘组 → `Mask Along Geometry` 生 `@ripple` → `@dist = @ripple; @ripple = abs(sin(@ripple * 4)) * @dist;` → `SoftPeak`。
8. **表面粒子运动与 Resample+Relax 矛盾生长**：
   - *表面粒子防穿插*：`Scatter(@pscale)` 进 Input1，带 `Point Velocity(Curl)` 的模型进 Input2 → `Attribute Transfer` 传 `@v` → `@P += v@v * @TimeInc;` → **`Point Relax`** 投射回 Input2（无第二输入时按设置选择法线、指定方向或三维松弛）。
   - *线条自卷曲 / 细胞分裂*：Circle 进 Solver → `Resample(Max Segment Length)` 不断插点 + `Point Relax` 不断推开（3D 表面连 Input2 贴面）→ 形成珊瑚褶皱曲线或细胞多边形分裂！

---

<a name="s-06d3dd7bc"></a>

## 六、UV、Time、Velocity、Ray 与 Camera Frustum 专题

**看图**　需要保持间距且不离开表面时，用第二输入提供约束面。在模板点上设 pscale，检查松弛后是否还存在点簇。

| Point Relax 参数 | 表面约束结果 |
| :---: | :---: |
| ![Point Relax 参数](../media/fab2ff68066f3a.png) | ![表面约束结果](../media/6eca58328ae041.png) |

<a name="s-82ccaef31"></a>

### 1. UV 节点完整流程
- **创建与进阶细节**：
  - **`UV Texture`（10 种投射模式）**：除 `Orthographic`（正交）、`Polar`（极）、`Cylindrical`（柱）、`Face`、`Row & Columns` 外，还包含 **`Perspective From Camera`**（指定 `Camera` 路径按相机视角投影 UV）以及 **`Uniform / Average / Arc Length Spline`**（专用于曲线/曲面按弧长或参数生成 UV）；支持 `Attribute Class` 手动切换 `Point` / `Vertex` / `Auto Select`。
  - **`UV Unwrap`（自动切块进阶）**：默认沿 ±X/±Y/±Z 6 向平面投射，亦可**在 Input 2 接入自定义平面模型**并用 `Plane Group` 指定任意投影朝向；`Layout` 可选 `Strip`（条状）或 `Square`（方形）；`Scale` 分 `None`（保留世界尺寸，可能超 0–1）、`Uniform`（等比缩至某轴贴满 0–1）、`Stretch`（非等比拉满 0–1）；`Spacing` 控制 UV 岛间距百分比。
  - 其余常用：`UV Project`（规则投影）、**`UV Flatten`**（选切缝 + Pin，有机体首选）、`UV Pelt`（服装拉伸）。
- **编辑与布局**：`UV Edit`（`Soft Radius`）、`UV Fuse`（缝合 UV 岛边界）、`UV Brush`（松弛+开 `Distortion Display`）、**`UV Layout`**（设 `Padding`、统一像素密度 `Correct Area Proportions`、`UDIM` 1011/1012）、`UV Transform`、`UV Quick Shade`（棋盘格质检）。
- **角色标准流**：`UV Flatten` → `UV Fuse` → `UV Layout` → `UV Quick Shade`（跨模传属性可用 `Attribute Transfer(by UV)`）。

<a name="s-57ffcb2e2"></a>

### 2. Time、`Point Velocity` & `Trail`、`Ray`、`fromNDC`
- **Time 节点**：`TimeShift`（定格/变速，升格会丢帧）；**`Retime`**（勾选 `Interpolate Between Input Frames` 插值防丢帧）；`Labs Simple Retime`。
- **`Point Velocity` & `Trail` 细节与坑**：
  - `Point Velocity`：支持 4 种初始化模式（含 `Compute from Deformation`、`Keep Incoming` 保留既有速度累加）、叠 `Curl Noise`，并可勾 **`Calculate Speed`** 输出标量速率 `f@speed`。
  - `Trail`：`Velocity Scale` 内部已自动乘以 `$FPS`；勾选 **`Evaluate Within Frame Range`** 避免首尾帧越界突变；`Velocity Approximation` 选 `Central Difference` 最准；**坑 1**：`Compute Acceleration` 仅在 `Central Difference` 下非零；**坑 2**：`Compute Angular Velocity(w)` 必须有 `@N` 否则全零；拓扑变化时用 `Match by Attribute (id)`。
- **`Ray` 节点**：小曲面投到大曲面效果最好；分 `Project Rays`（沿法线投射，`Ray Tolerance` 防漏、`Bias` 防自相交穿刺偏移、`Intersect Farthest Surface`）和 `Minimum Distance`（最近点收缩包裹）；支持 `Lift`、`Scale`、内置距离属性 `f@dist` 以及 `Sample + Jitter Scale + Ray Combiner`（**注意插值向量属性后不会自动归一化！**）；要插值点法线须勾 `Import Attributes from Hits` 导入 `N`（`Point Intersection Normal` 给的是面法线）；输出 `Prim Num` + `Prim UVW` 可配合 `Attribute Interpolate` 粘附动画体。
- **`fromNDC` 相机视锥**：`fromNDC('/obj/cam1', set(x, y, z))` 将屏幕 NDC 坐标（左→右 `0..1`、下→上 `0..1`、后→前 `0..n`）转到目标空间（相机路径或 `"space:world"`/`"space:camera"` 等），用来做精准镜头内撒点与视锥剔除。

> [!TIP]
> **扫掠扭转和拖尾断裂分开检查**
> 曲线先核对点序、开闭和切线方向，再检查 Sweep 使用的朝向。速度从前后帧差分时，点的对应关系要稳定。若会发射或删点，先按 `id` 匹配，再用位移除以时间间隔。

> [曲线切分、连接与扫掠](topics/02-2-曲线切分、连接与扫掠.md) · [UV、射线投射、速度与时间](topics/02-3-UV、射线投射、速度与时间.md)

---

<a name="s-e0c679862"></a>

## 七、KineFX 骨骼矩阵原理、`Bone Deform` 点云蒙皮与 APEX

<a name="s-a15f0f79f"></a>

### 1. KineFX 骨架矩阵原理与手动还原坑
- **KineFX 骨架本质**：SOP 中带有 `s@name`、`3@transform`（世界空间 3x3）和 `4@localtransform`（相对父关节 4x4）的点线；Houdini 关节约定 **Z 轴朝向下级关节**。
- **`Rig Doctor` 与 `Rig Pose` 细节**：`Rig Doctor` 初始化 `transform` 并计算 `localtransform`；加 `Rig Pose` 后 `localtransform` 会消失，下游接一个空的 `Rig Attribute Wrangle` 即可重新算回 `localtransform`。
- **手动将 `localtransform` 累乘还原为全局矩阵三大坑**：
  1. **必须倒序累乘（`reverse`）**：自身先乘父级、再乘爷级……一路乘到根关节。
  2. **轴向校正必须左乘**：`Rig Doctor` 将 Z 对原 Y、-Y 对原 Z，校正矩阵 `m1 = set({1,0,0,0}, {0,0,-1,0}, {0,1,0,0}, {0,0,0,0})` 必须 **`loc_m = m1 * loc_m;`（左乘）**，右乘结果错误。
  3. 填入位置行后用 `setprimintrinsic(0, "transform", @primnum, glo_m, "set")` 驱动 Packed 几何体。

<a name="s-57212c64c"></a>

### 2. `Bone Deform` 点云蒙皮专题与 `Cloth Deform` 关键选型对比
- **Houdini 18.0+ 点云直驱机制**：`Bone Deform` 的 Input 2（静止骨骼）与 Input 3（运动骨骼）**无需传统 OBJ Bone 对象，可直接输入点云**！节点根据 Input 1 上的 `boneCapture` 权重路径匹配 Input 2/3 上唯一的点属性 **`s@name`**，并直接读取各点的 **`v@P` 与 `3@transform`**（`matrix3`）完成蒙皮变形。
- **快速生成唯一 `s@name` 三法**：① **`Rig Doctor`**（一键同时生成 `s@name` + `3@transform`）；② Wrangle 写 `s@name = itoa(@ptnum);`；③ `Name` SOP。
- **常用权重捕获搭配**：`Bone Capture Proximity`（支持直接通过 `transform` + `name` 驱动）与 `Bone Capture Biharmonic`（四面体双调和光滑权重）。
- ** 关键选型区别（`Bone Deform` vs `Cloth Deform`）**：`Cloth Capture` / `Cloth Deform` **只能用于 Polygon 多边形，不能用于曲线/样条（Spline）**；而 **`Bone Deform` 无此限制，完美支持曲线、毛发导向线与样条的蒙皮变形！**

<a name="s-d4cb75443"></a>

### 3. APEX 与 Houdini Engine（Unity / Unreal）实操要点
- **APEX（Houdini 20/21+）**：新一代基于抽象图的模块化绑定与动画框架，配合 **Vulkan 视口**支持 GPU 实时角色蒙皮变形。
- **Houdini Engine 避坑备忘**：
  - Unity 实例化预制体使用 `s@unity_instance`，在 HDA String 参数的 Tag 中加 `heuassetpath` 可支持直接拖拽 Unity Prefab；`unity_houdini.env` 自定义路径环境变量必以 **`HEU_ENVPATH_`** 开头；Unity 地形高度图分辨率中心采样为 $2^n + 1$、角点采样为 $2^n$。
  - Unreal 点云 `Merge` 时注意输入顺序错位导致属性/实例化索引偏移。

> [!TIP]
> **用披风驱动独立的项链零件**
> 刚性零件先按名称配对静止和动画模板，用 Transform Pieces 传递变换。只有附着点时，用切线和法线构造稳定方向，再传给 Copy to Points。已经提供完整 `transform` 时避免又在下游叠加一次旋转或位移。

> [骨骼捕获、局部变换与矩阵附着](topics/02-5-骨骼捕获、局部变换与矩阵附着.md) · [矩阵、四元数与点朝向](topics/04-8-矩阵、四元数与点朝向.md)

## 相关专题

- [点、顶点与图元类型](topics/02-1-点、顶点与图元类型.md)
- [曲线切分、连接与扫掠](topics/02-2-曲线切分、连接与扫掠.md)
- [UV、射线投射、速度与时间](topics/02-3-UV、射线投射、速度与时间.md)
- [复制朝向、区域打包与循环](topics/02-4-复制朝向、区域打包与循环.md)
- [骨骼捕获、局部变换与矩阵附着](topics/02-5-骨骼捕获、局部变换与矩阵附着.md)
- [SOP 节点与建模笔记](topics/02-6-SOP节点与建模笔记.md)

---

[← 快捷键速查](01B-Houdini快捷键速查.md) · [Volume、VDB与地形基础 →](03-Volume、VDB与地形基础.md) · [Houdini 目录](README.md) · [DDC](../README.md)
