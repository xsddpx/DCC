[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Vellum 求解、质量与后处理

系统梳理 Vellum 基于 XPBD 的三流工作框架、解算器核心与高级参数、可视化排错方式，以及三角化、质量分层、厚度保护、阻力设定与后处理管线。

[一、Vellum 基础工作流程](#s-ee90cf85b) · [二、Vellum 解算器核心参数](#s-1fa5914e1) · [三、解算器高级参数](#s-47dfcbe7a) · [四、解算器可视化](#s-8cb3ceb09) · [五、几何三角化](#s-6b3ef1599) · [六、质量与分层](#s-9a31a2a3c) · [七、厚度与阻力](#s-58b629764) · [八、后处理](#s-0a5d47d62)

> [!NOTE]
> 本专题附 18 个工程或缓存文件，可前往 [按内容查找文件](../工程与缓存索引.md#s-327576be8) 索引检索。

---

<a name="s-ee90cf85b"></a>

## 一、Vellum 基础工作流程

<a name="s-96c381db7"></a>
<a name="s-cbe8f7bbe"></a>
<a name="s-20c1aac1b"></a>

### 1. 核心概念与工作流搭建

Vellum 是一个基于 [XPBD](../节点与术语速查.md#p-0d4e387231)（扩展的基于位置动力学，Extended Position Based Dynamics）的统一模拟框架，可用于模拟布料、毛发、软体、气球、流体与沙粒，并支持不同材质间的双向耦合。基于位置解算的核心优势在于**高可控性、数值稳定性以及快速收敛能力**。

搭建 Vellum 模拟主要有两种工作流：

1. **经典 OBJ / DOP 流程**：选中对象并使用工具架预设，自动生成 OBJ 层级的 DOP 网络（包含模拟对象、源与解算器）、用于输出预览的 Geometry 对象以及原层级约束节点。缺点是设置参数时需要在 DOP 与 SOP 环境间频繁切换。
2. **纯 SOP 流程（推荐）**：将关键节点全部集中在同一个 Geometry（SOP）层级内串联处理，工作流更直观，后续所有案例均采用此方式。

无论采用哪种流程，底层都遵循同一套“**三节点 + 三数据流**”核心架构：

- **配置约束**（[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)）→ **动态解算**（[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)）→ **几何后处理**（[Vellum Post Process](../节点与术语速查.md#p-219c653f0a)，可选）。
- 三个核心节点均包含三个对应的输入输出端口：第 1 端口为**模拟几何（Geometry）**，第 2 端口为**约束几何（Constraints）**，第 3 端口为**碰撞几何（Collision）**。

![Vellum 三节点与三数据流标准管线](../../media/3ea531459bba10.png)

*图注：Vellum 标准三端口数据流架构（Constraints → Solver → Post Process）*

<a name="s-da92b7600"></a>

#### Vellum Constraints SOP

该节点会在各数据流上写入解算所需的属性（各属性含义详见 [Vellum 中的重要属性](05B-5-Vellum属性表与课程笔记.md#s-ba8a560e1)）：

- **模拟几何数据流**：属性主要写入在**点（Point）**上，用于描述点作为物理粒子的质量、厚度、阻力等行为。
- **约束几何数据流**：属性主要写入在**图元（Primitive）**上，用于描述相连粒子之间的拉伸、弯曲、缝合等约束关系。
- **碰撞几何数据流**：仅在解算时提供碰撞参考，几乎不创建专有属性，因此可以在解算前的任意节点位置接入。

<a name="s-5ca133e7d"></a>

#### Vellum Solver SOP

[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 读取上游配置好的数据流并执行动态模拟。双击该节点可进入内部的 DOP 动力学层级；由于 Vellum 基于 XPBD 粒子体系，可以直接在内部使用 POP 类节点施加风力、速度场等外部力。

> [!TIP]
> 若只想让风力等 POP 节点作用于特定对象，需先在外部 SOP 层级为目标几何体创建**点组（Point Group）**，再进入解算器内部在 POP 节点的 Group 栏位指定该点组（必须为点组）。

<a name="s-535815464"></a>

#### Vellum Post Process

解算输出可送入 [Vellum Post Process](../节点与术语速查.md#p-219c653f0a) 执行后处理，主要提供焊接融合、平滑细分、碰撞解缠绕（Detangle）以及按厚度挤压实体等功能。

<a name="s-a32f748e1"></a>
<a name="s-a154d86a3"></a>

### 2. 模拟几何优化与多输入处理

为获得更稳定的解算与更平滑的形变，输入几何应注意以下两点：

- **优先使用三角面**：Vellum 的拉伸与弯曲约束基于三角形构建，三角面对约束分布和褶皱平滑度更友好。
- **控制点面密度**：点面数量直接决定约束规模与内存、算力开销。

当需要向同一个 [Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 输入多个模拟对象并分别配置属性时，为避免数据流混淆，通常采用以下三种接法：

<a name="s-d17012c86"></a>
<a name="s-b4a495998"></a>
<a name="s-8233944b1"></a>

- **方式一（分组隔离）**：先为各模拟几何打组，再串联多个约束节点，分别指定约束仅作用于对应分组。
- **方式二（分别配置后按端口合并）**：各分支独立配置约束后，将第 1、2 端口分别用 Merge 合并再接入解算器（实际项目与教程中较常见，但合并不同属性结构时易出现黄色属性不匹配警告）。
- **方式三（Pack 打包合并，推荐）**：各自配置后使用 Vellum Pack 打包为单流再 Merge，接入解算器前用 Vellum Unpack 拆包。逻辑与方式二等价，但连线更整洁且可消除黄色警告。

| 方式一：分组隔离配置 | 方式二：分流 Merge 合并 | 方式三：Pack 打包合并（推荐） |
| :---: | :---: | :---: |
| ![方式一：分组隔离配置](../../media/f2c4d87f90cbf0.png) | ![方式二：分流 Merge 合并](../../media/8c0b948e8d895a.png) | ![方式三：Pack 打包合并](../../media/5dda8a697c5ea6.png) |

---

<a name="s-1fa5914e1"></a>

## 二、Vellum 解算器核心参数

<a name="s-397e2211b"></a>
<a name="s-34b6cec30"></a>

### 1. 迭代与子步数（Iterations and Substeps）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Time Scale` | 时间缩放 | 缩放模拟时间流速。设为 `2` 时下落速度加倍；设为 `0.1` 可制作类似“子弹时间”的十分之一慢放效果。 |
| `Global Substeps` | 全局子步数 | 在模拟级控制整个 DOP 的全局子步数（而非仅针对 Vellum），开启后会显著增加内存占用。 |
| `Substeps` | 子步数 | 专用于 Vellum 解算的子步切分数量。面对**高速运动、骤变外力或极高弹性**场景时应提高此值。 |
| `Constraint Iterations` | 约束迭代 | 每个子步内执行的约束求解次数。默认采用收敛较快的 Gauss-Seidel 法；**刚度越高越难收敛，需同步提高约束迭代次数**。 |
| `Smoothing Iterations` | 平滑迭代 | 采用收敛较慢但能均摊误差的 Jacobi 法。默认值 `10` 可消除局部误差；当总约束迭代非常高时可适当上调。 |

<a name="s-611b00983"></a>
<a name="s-acc951b01"></a>

### 2. 力与摩擦（Forces & Friction）

#### 力（Force）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Gravity` | 重力 | 全局重力加速度设置。 |
| `Wind` | 风力 | 通过设定目标速度 `v@targetv` 驱动粒子运动。风速为 `{0, 0, 0}` 时相当于静止空气使物体减速；风速较大时布料会趋近该目标速度。 |
| `Wind Drag` | 风阻力 | 空气阻力强度，决定物体趋近 `Wind` 目标速度的快慢；会乘以 [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9) 上指定的 [切向和法向阻力](#s-da8868d7c) 以实现各向异性阻力。 |
| `Velocity Damping` | 速度衰减 | 直接按比例衰减粒子速度，能比空气阻力更迅速地抑制突发运动并让物体静止。 |

#### 摩擦力（Friction）

| 参数名 | 中文含义 | 说明 |
| :--- | :--- | :--- |
| `Static Threshold` | 静态阈值 | 静摩擦力的触发阈值。 |
| `Dynamic Scale` | 动态缩放 | 动摩擦力的缩放系数。 |
| `Enable External` | 启用外部摩擦 | 控制对象与外部碰撞体之间是否计算摩擦。 |
| `Enable Self` | 启用自摩擦 | 控制对象自身折叠接触时是否计算摩擦。 |
| `Ground Static Scale` | 地面静摩擦缩放 | 地平面的静摩擦系数缩放。 |
| `Ground Dynamic Scale` | 地面动摩擦缩放 | 地平面的动摩擦系数缩放。 |

<a name="s-a0c1824c7"></a>

### 3. 碰撞（Collisions）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Enable Collisions` | 启用碰撞 | 全局碰撞检测总开关。 |
| `Self Collisions` | 自碰撞 | 是否检测模拟几何自身点面之间的穿插碰撞。 |
| `Ground Position` | 地面位置 | 地平面的中心坐标。 |
| `Collision Passes` | 碰撞处理次数 | 求解过程中的碰撞检测迭代次数。 |
| `Post Collision Passes` | 后碰撞处理次数 | 在所有约束求解完毕后、进入下一帧前追加的一轮碰撞修正。 |
| `Polish Passes` | 优化次数 | 碰撞后的位置平滑优化次数。 |
| `Layer Shock` | 层冲击 | 用于多层布料防穿插的质量倍率缩放，详见 [多层布料分层（Layer）](#s-48028ac1f)。 |

<a name="s-c86e75a70"></a>

### 4. 模拟与缓存控制（Simulation）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Cache Enabled` | 启用缓存 | 控制是否将解算结果缓存在内存中。 |
| `Cache Memory (MB)` | 高速缓存上限 | 内存缓存允许占用的最大容量（MB）。 |
| `Enable Automatic Resimulation` | 启用自动重模拟 | 开启后，当 DOP 参数或外部引用节点改动时，缓存标为无效并在回到第 0 帧或推进时间轴时自动清理并重算；关闭后缓存虽标为无效但不会自动清空，需手动点击 **Reset Simulation** 按钮重置。 |
| `Simulation Type` | 仿真类型 | **Dynamic（动态）**：每帧基于上一帧解算，输入仅作用于第一帧；**Quasistatic（准静态）**：每一帧均从当前输入重新向前滚算指定帧数作为该帧输出，帧间无连续动力学状态。 |
| `Quasistatic Frames` | 准静态帧数 | 选择 Quasistatic 模式时，每一帧向前滚算的步数。 |
| `Clear Dynamics` | 清除动态 | 从输出中移除速度等动力学状态，便于在完成预悬垂（Draping）后以干净状态开启后续模拟。 |

---

<a name="s-47dfcbe7a"></a>

## 三、解算器高级参数（Advanced）

<a name="s-4cf1b54b0"></a>
<a name="s-e2fb3fdae"></a>
<a name="s-d65bda231"></a>

### 1. 基础设置与次级约束通道

#### Base 基础参数

| 参数名 | 中文含义 | 说明 |
| :--- | :--- | :--- |
| `Target` / `Target Path` | 目标几何与路径 | 指定钉固（Pin）或附加约束跟踪的目标几何。默认使用第 1 输入端口，也可改用 `Target Path` 手动指定外部路径。 |
| `Integration` | 积分方式 | 选择一阶积分或二阶积分用于粒子位置更新。 |
| `Default Thickness` | 默认厚度 | 当几何体未设置 `f@pscale` 属性时采用的全局默认厚度值。 |

#### Secondary Constraint Pass（次级约束通道）

启用 `Enable Secondary Constraint Pass` 后，由 `Constraint Group`（支持 [组语法 Group syntax](02-1-点、顶点与图元类型.md#p-02a42fd86f)）指定的约束将被隔离到独立通道中，以 `Solve Frequency` 设定的频率进行求解（`1` 表示与主约束同频；`0.25` 表示每解算 4 次主约束才解算 1 次次级约束）。主要适用于以下两类场景：

1. **降低高开销次要约束的计算频次**：例如对高分辨率丝绸或棉布模拟时，拉伸（Distance）约束必须在每个子步都完整求解以防止布料被拉长，而抗弯曲刚度很低的弯曲（Bend）约束计算昂贵且无需高频求解。将其放入次级通道并降低 `Solve Frequency` 可显著提速（不适用于皮革等硬质布料）。
2. **消除动态拓扑变化导致的抖动**：例如四面体软体通过可滑动的 Stitch 约束连接时，滑动会不断改变约束拓扑，导致解算器重新排序并引起四面体抖动。将 `Constraint Group` 设为 `@type=ptprim` 且 `Solve Frequency` 保持 `1`，即可在保持相同刚度的同时把缝合约束隔离到独立通道，消除顺序变化带来的抖动。

<a name="s-653acb97c"></a>
<a name="s-e040db2b7"></a>
<a name="s-dd43b59ee"></a>

### 2. 多次求解、运动限制与自动休眠

#### Multi-Pass Solve（多次求解）

| 参数名 | 中文含义 | 说明 |
| :--- | :--- | :--- |
| `Enable Multi-Pass` | 启用多次求解 | 允许重复执行子步骤直至满足设定条件，主要用于解决部分点被禁用后卡住几何体、导致未禁用点产生异常拉伸的问题。 |
| `Maximum Passes` | 最大求解次数 | 重复子步骤的次数上限。 |
| `Disable Stretch Ratio` | 禁用拉伸比 | 触发条件控制的拉伸比阈值。 |

#### Motion（运动限制与稳定性）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Max Acceleration` | 最大加速度 | 限制单个时间步的加速度上限，防止极端非现实外力（如高速甩动的披风）产生能量尖峰而炸飞。 |
| `Fallback to First Order Integration on Collision` | 碰撞时回退一阶积分 | 碰撞发生时降级为一阶积分以增强稳定性。 |
| `Limit Acceleration in velocity Update` | 速度更新时限制加速度 | 在速度更新阶段施加加速度限制。 |
| `Limit Displacement on Collision` | 碰撞时限制位移 | 限制碰撞修正时的单步最大位移量。 |
| `Disable Broken Welds` | 禁用断裂焊缝自碰撞 | 焊缝断裂分离出两个相邻新点时，若未自然分开易触发剧烈自碰撞弹开。开启后会在去焊点自动设置 `i@disableself` 屏蔽自碰撞（注意可能引发局部自穿插）。 |
| `Normalize Stress` | 归一化应力 | 随时间归一化应力计算，使结果在不同 `Substeps` 设置下保持可预测性。 |
| `Sliding Method` | 滑动定位方式 | 滑动附加到几何体或缝合点约束时搜索最近目标点的方法，具体模式见下表对比。 |

`Sliding Method` 三种滑动定位方式对比：

| 模式 | 原理与优缺点 |
| :--- | :--- |
| `Closest Point` | 直接选取目标几何上离投影位置最近的点。计算最快，但在凹面结构处容易错误跳面。 |
| `Traverse Polygons` | 从当前目标图元出发向外遍历相邻图元寻找最近点。开销较高，但能正确处理凹形目标。 |
| `Traverse Triangles (optimized)` | 在遍历思想上使用专用三角形距离函数，兼具凹面准确性与多倍速度提升；要求目标必须为纯三角面（非三角面可先用 **Divide** 节点三角化）。 |

> [!NOTE]
> 上表 `Sliding Method` 在不同目标拓扑下性能差异显著，若使用 `Traverse Triangles (optimized)` 请务必确保碰撞/目标几何已三角化。

#### Sleeping（自动休眠）

| 参数名 | 中文含义 | 说明 |
| :--- | :--- | :--- |
| `Enable Auto Sleep` | 启用自动休眠 | 当粒子速度低于 `Velocity Threshold` 且持续超过 `Sleep Delay` 时，自动进入休眠（将 `i@stopped` 设为 `1`）。 |
| `Velocity Threshold` | 速度阈值 | 判定静止的速度上限。 |
| `Sleep Delay` | 睡眠延时 | 满足速度阈值后进入休眠前的等待时间。 |

<a name="s-3c480429f"></a>

### 3. 颗粒碰撞（Grain Collisions）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Search Scale` | 搜寻缩放 | 缩放潜在碰撞粒子的搜索半径（基于两粒子 `f@pscale` 均值放大，用于提前囊括迭代过程中可能发生接触的粒子）。在结块模拟中，提高此值会扩大引力捕获范围，减少孤立散落粒子并形成更大结块。 |
| `Max Neighbors` | 最大邻居 | 仅在关闭 `OpenCL / OpenCL Neighbor Search` 时生效，限制单子步内参与搜索的最大邻近粒子数。降低此值可限制大结块生成并提升计算速度；若开启 OpenCL 邻居搜索，则半径内全部邻居都会参与计算。 |
| `Assume Uniform Radius` | 假设均匀半径 | 默认勾选。当所有粒子的 `f@pscale` 相同时可大幅降低寻邻开销；若场景中粒子半径各异且仍勾选此项，会导致不可预料的碰撞错误。 |
| `Ignore Neighbors with Same Name or Piece` | 忽略同部件邻居 | 忽略具有相同 `name` 或 `piece` 属性的邻近粒子碰撞。 |
| `Repulsion weight` | 斥力权重 | 全局颗粒斥力权重。 |
| `Attraction Weight` | 引力权重 | 全局颗粒引力权重。 |

| Search Scale 结块捕获范围对比（[MP4 · 4.6 MB](../../media/c0b25b4d12b5cd.mp4)） | Max Neighbors 最大邻居数限制对比（[MP4 · 2.3 MB](../../media/9b2137db6ae8d7.mp4)） |
| :---: | :---: |
| [![Search Scale 结块捕获范围对比](../../media/c0b25b4d12b5cd.jpg)](../../media/c0b25b4d12b5cd.mp4) | [![Max Neighbors 最大邻居数限制对比](../../media/9b2137db6ae8d7.jpg)](../../media/9b2137db6ae8d7.mp4) |

工程附件：[解算器-高级Advanced · 工程 1 (.hip)](../../media/05B-1-解算器-高级Advanced-01.hip) · [解算器-高级Advanced · 工程 2 (.hip)](../../media/05B-1-解算器-高级Advanced-02.hip)

<a name="s-1d49667d1"></a>
<a name="s-19cf53370"></a>

### 4. 流体（Fluids）与 OpenCL 加速

#### Fluids（流体参数）

| 参数名 | 中文含义 | 作用与调节说明 |
| :--- | :--- | :--- |
| `Kernel Radius Scale` | 核半径缩放 | 缩放解算时对邻近流体粒子的搜索半径。宏观上影响表面张力聚拢形成的液滴大小（值越大液滴越大、飞溅越少）。过高会暴增内存与耗时，通常建议保持在 `3`–`5` 之间，远低于 `3` 或高于 `5` 容易失稳。 |
| `Viscosity` | 黏性 | 全局流体黏性值。 |
| `Surface Tension` | 表面张力 | 全局表面张力值。 |
| `Spatial Sort Interval` | 空间排序间隔 | 按指定帧间隔对三维空间中相邻的粒子进行内存重排，可大幅加速高黏度流体的邻域查找。**注意**：排序会改变点序号（ptnum），建议模拟前先生成稳定的 `i@id` 属性以便后期追踪。 |

[![Kernel Radius Scale 对液滴聚拢与稳定性的影响](../../media/fd6d50a367cb46.jpg)](../../media/fd6d50a367cb46.mp4)

*图注：不同 `Kernel Radius Scale` 下的流体聚拢效果对比（[查看 MP4 · 7.5 MB](../../media/fd6d50a367cb46.mp4) · [解算器-高级Advanced · 工程 3 (.hip)](../../media/05B-1-解算器-高级Advanced-03.hip)）*

#### OpenCL（GPU 加速选项）

| 参数名 | 中文含义 | 说明 |
| :--- | :--- | :--- |
| `OpenCL Graph Coloring` | OpenCL 图形着色 | 使用并行 OpenCL 算法加速约束图着色，但内存开销可能高达顺序求解的 10 倍；显存吃紧（尤其是四面体网格）时可关闭以回退为顺序着色、腾出显存。 |
| `OpenCL Neighbor Search` | OpenCL 邻居搜索 | 使用 OpenCL 执行颗粒与流体的邻居搜索，计算速度快于 CPU，但会占用更多显存。 |

---

<a name="s-8cb3ceb09"></a>

## 四、解算器可视化（Visualize）

<a name="s-077fe9c54"></a>
<a name="s-9d1226717"></a>
<a name="s-52e68a873"></a>

### 1. 基础、几何与约束可视化

| 分类 | 参数名 | 中文含义 | 可视化内容与用途 |
| :--- | :--- | :--- | :--- |
| **Base** | `Show Collision` | 显示碰撞 | 将地面等碰撞几何体显示为蓝色线框。 |
| **Base** | `Show Guide Geometry` | 显示引导几何 | 显示解算器内部的其他辅助引导几何体。 |
| **Geometry** | `Thickness` | 厚度 | 按 `f@pscale` 绘制碰撞球体。若解算已生成 `f@overlap_self` 属性，则以**青色**标出实际有效厚度，便于排查初始厚度过高导致的自碰撞减速问题。 |
| **Geometry** | `Extrude` | 拉伸 | 以正反双侧偏移薄片的方式（而非球体）预览厚度形态。 |
| **Geometry** | `Failed Self Collision` | 失败的自碰撞 | 将失败的自碰撞点标示为**红色球体**。 |
| **Geometry** | `Failed External Collision` | 失败的外部碰撞 | 将失败的外部碰撞点标示为**橙色球体**。 |
| **Geometry** | `Welds` | 焊缝 | 高亮显示发生焊接的点。 |
| **Geometry** | `Radius Scale` | 半径缩放 | 缩放几何可视化球体的显示尺寸，方便观察极小厚度的点。 |
| **Constraints** | `Group` | 组 | 隔离并仅可视化特定名称的约束组。 |
| **Constraints** | `Pin to Target` | 固定到目标 | 在钉固到目标动画的点上绘制球体。 |
| **Constraints** | `Stitch Points` | 缝合点 | 绘制缝合约束连线。 |
| **Constraints** | `Attach to Geometry` | 附加到几何体 | 绘制附加到外部几何体的约束连线。 |
| **Constraints** | `Radius` | 半径 | 独立缩放约束可视化元素的尺寸（不受物体厚度影响）。 |

<a name="s-d175985b8"></a>

### 2. 伪色应力与形变可视化（False Color Mode）

开启 `Display Visualization Geometry` 后，可通过 `False Color Mode` 使用从蓝到红的红外伪色谱可视化各类约束受力与形变程度，并配合对应的 `Max ...` 阈值参数校准着色上限：

| False Color Mode 模式 | 中文含义 | 对应着色依据 | 对应上限阈值参数 |
| :--- | :--- | :--- | :--- |
| `None` | 无 | 不应用伪色，保留几何原色 | — |
| `Stretch Stress` | 拉伸应力 | 约束施加的最大拉伸力 | `Max Stretch Stress` |
| `Bend Stress` | 弯曲应力 | 约束施加的最大弯曲力 | `Max Bend Stress` |
| `Stretch Distance` | 拉伸距离 | 约束实际被拉伸的长度 | `Max Stretch Distance` |
| `Stretch Ratio` | 拉伸比 | 当前拉伸长度与静止长度的比值 | `Max Stretch Ratio` |
| `Bend Angle` | 弯曲角度 | 弯曲角度偏离静止状态的度数 | `Max Bend Angle` |
| `Stretch Plastic Flow` | 拉伸塑性形变 | 触发拉伸塑性流动的程度 | `Max Stretch Plastic Flow` |
| `Bend Plastic Flow` | 弯曲塑性形变 | 触发弯曲塑性流动的程度 | `Max Bend Plastic Flow` |
| `Volume Stress` | 体积应力 | 约束施加的最大体积力 | `Max Volume Stress` |
| `Volume Distance` | 体积距离 | 体积约束相对静止状态的膨胀量 | `Max Volume Distance` |
| `Volume Ratio` | 体积比 | 当前体积与静止体积的比值 | `Max Volume Ratio` |

---

<a name="s-6b3ef1599"></a>

## 五、几何三角化（Triangulation）

<a name="s-c695277e3"></a>

### 1. 为什么需要约束三角化

Vellum 的拉伸与弯曲约束通常构建在三角形网格上，因此输入模拟几何应尽量为三角面。除了在上游手动使用 [Remesh](../节点与术语速查.md#p-674c33e7e6) 节点三角化之外，[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9) 本身也内置了 `Triangulation` 参数，可在生成约束时自动切分四边面并建立对角线约束。

| 三种模式对几何的切分方式 | 三种模式下生成的约束分布 |
| :---: | :---: |
| ![Triangulation 三种模式的几何切分方式](../../media/3f6907444b25c5.png) | ![Triangulation 三种模式生成的约束对比](../../media/3037f76e9f98ed.png) |

### 2. 三种三角化模式对比

| 模式 | 切分方式 | 各向异性与模拟表现 |
| :--- | :--- | :--- |
| `None` | 不执行三角切分 | 在所有对角线方向上均无法维持良好约束形态，易出现剪切垮塌。 |
| `Regular` | 按统一方向规则切分三角形 | 仅在某一条对角线方向上保持良好抗拉/抗折形态，另一对角线方向偏软。 |
| `Alternating` | 交替反转相邻三角面的切分方向 | 在任意对角线方向上都能保持均匀稳定的约束形态，推荐用于四边面布料。 |

| None：无分割（[MP4 · 4.6 MB](../../media/2e126e77d8e504.mp4)） | Regular：规则三角化（[MP4 · 11.0 MB](../../media/94d8dc4fc7a0d8.mp4)） | Alternating：交替三角化（[MP4 · 10.6 MB](../../media/d32f3c718bcb24.mp4)） |
| :---: | :---: | :---: |
| [![None 无分割模拟效果](../../media/2e126e77d8e504.jpg)](../../media/2e126e77d8e504.mp4) | [![Regular 规则三角化模拟效果](../../media/94d8dc4fc7a0d8.jpg)](../../media/94d8dc4fc7a0d8.mp4) | [![Alternating 交替三角化模拟效果](../../media/d32f3c718bcb24.jpg)](../../media/d32f3c718bcb24.mp4) |

工程附件：[三角化Triangulation · 工程 1 (.hip)](../../media/05B-1-三角化Triangulation-01.hip) · [三角化Triangulation · 工程 2 (.hip)](../../media/05B-1-三角化Triangulation-02.hip) · [三角化Triangulation · 工程 3 (.hip)](../../media/05B-1-三角化Triangulation-03.hip)

---

<a name="s-9a31a2a3c"></a>

## 六、质量（Mass）与分层（Layer）

### 1. 质量的作用与 `f@mass` 属性

质量（Mass）在 Vellum 中至关重要，直接决定粒子所受重力与外力大小、不同对象间的动量交互以及约束的相对强度。质量过小时受重力影响弱；质量增大时布料自重增加，悬垂拉伸也更明显。点属性 `f@mass` 也可手动创建或覆盖，但需留意特殊值 `0`（无穷大质量/固定不动）与 `-1`（沿用默认/未指定行为）的含义。

[![不同质量下布料受重力拉伸的表现对比](../../media/9e85122f02898f.jpg)](../../media/9e85122f02898f.mp4)

*图注：不同 `f@mass` 设定下布料在重力下的拉伸表现（[查看 MP4 · 2.0 MB](../../media/9e85122f02898f.mp4)）*

<a name="s-e7bf175b2"></a>

### 2. 测定质量的四种方法

| 模式 | 计算方式 | 适用场景与局限 |
| :--- | :--- | :--- |
| `Unchanged` | 不创建也不修改上游已有的 `f@mass` | 适合上游已用 VEX/Attribute 自定义精确质量的情况。 |
| `Set Uniform` | 将每个点的 `f@mass` 统一设为指定常量 | 仅适合粒子分布完全一致的场景；相同面积下分辨率越高总质量越大。 |
| `Calculate Uniform` | 按部件总面积 × `Density` 计算总质量，再平均分摊给各点 | 分辨率变化时总质量恒定，但面对**拓扑密度不均**的面片时密集区仍会偏重。 |
| `Calculate Varying` | 累加每个点所属多边形的面积份额 × `Density` | 密集区单点质量小、稀疏区单点质量大，能给出最准确的物理结果。 |

#### Set Uniform（统一设置）

所有点赋予相同单点质量，存在一个明显缺陷：在相同面积下，网格细分越密（点数越多），总质量会线性增大，导致高分辨率布料被明显拉长。

[![Set Uniform 模式下不同分辨率布料的拉伸对比](../../media/8ca5719d7a23d3.jpg)](../../media/8ca5719d7a23d3.mp4)

*图注：`Set Uniform` 模式下同面积不同分辨率布料的重力拉伸对比（[查看 MP4 · 1.9 MB](../../media/8ca5719d7a23d3.mp4) · [质量Mass · 工程 1 (.hip)](../../media/05B-1-质量Mass-01.hip)）*

#### Calculate Uniform（均匀计算）

按部件（Piece）计算总面积并乘以 `Density` 密度参数得到总质量，再平均分给该部件的每一个点。因此总质量仅取决于面积与密度，不受分辨率变化影响。但若单个部件内部**拓扑分布不均匀**，虽然每个点质量相同，大量顶点聚集在密集区域仍会导致该区域整体重量偏大。

| 均匀拓扑下的质量表现（[MP4 · 1.9 MB](../../media/855ae0913912c0.mp4)） | 不均匀拓扑下的质量偏移（[MP4 · 1.4 MB](../../media/39387cf164797d.mp4)） |
| :---: | :---: |
| [![Calculate Uniform 均匀拓扑测试](../../media/855ae0913912c0.jpg)](../../media/855ae0913912c0.mp4) | [![Calculate Uniform 不均匀拓扑测试](../../media/39387cf164797d.jpg)](../../media/39387cf164797d.mp4) |

工程附件：[质量Mass · 工程 2 (.hip)](../../media/05B-1-质量Mass-02.hip) · [质量Mass · 工程 3 (.hip)](../../media/05B-1-质量Mass-03.hip)

此外，`Calculate Uniform` 会以部件为单位独立统计总面积与点数。部件划分由 `Define Pieces` 控制，默认按连通性（`From Connectivity`）自动拆分，也可切换为按属性（`From Attribute`）拆分：

| 按连通性分部件计算示例 1 | 按连通性分部件计算示例 2 |
| :---: | :---: |
| ![按连通性分部件计算示例 1](../../media/4971615f9a9e19.png) | ![按连通性分部件计算示例 2](../../media/ab02552fb2672b.jpg) |

工程附件：[质量Mass · 工程 4 (.hip)](../../media/05B-1-质量Mass-04.hip)

#### Calculate Varying（按面积份额计算）

每个点累积其所属多边形的面积份额后再乘以 `Density`。在拓扑不均匀的布料上，密集区三角面小、单点分摊质量小；稀疏区单点分摊质量大，从而使质量在物理空间上保持均匀分布（若网格密度跨度极大，可适当提高 `Substeps` 辅助收敛）。

![Calculate Varying 在不均匀拓扑下的稳定表现](../../media/94ad262fcfac9b.webp)

*图注：`Calculate Varying` 在不均匀拓扑布料下的质量分布表现（[质量Mass · 工程 5 (.hip)](../../media/05B-1-质量Mass-05.hip)）*

<a name="s-48028ac1f"></a>

### 3. 多层布料分层（Layer）

多层布料叠加模拟时，若单纯靠大幅提高碰撞迭代次数来防止穿插，计算成本极高。穿插往往源自上层布料冲击过强或质量偏大——通过减轻上层质量（或相对加重下层质量）即可显著缓解。

**Layer（分层）**机制通过点属性 `i@layer` 标识层级（层号越小表示越靠下层，质量倍率越大），并由 [Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 中的 `Collisions / Layer Shock` 参数控制层间质量缩放倍数（默认值 `4` 代表当前层质量在碰撞解算时按下一层的 4 倍对待）。

> [!NOTE]
> `Layer Shock` 的质量倍率调整仅作用于层间碰撞解算，不会改变重力、风力等其他动力学计算所使用的正常 `f@mass` 值。此外，[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9) 上的 `Layer` 参数只能为单次输入指定统一层号；若将多层布料一次性合并输入，需在外部手动写入各层的 `i@layer` 属性。

| 未处理穿插 | 大量提高碰撞迭代 | 少量提高迭代 + Layer 分层 |
| :---: | :---: | :---: |
| ![未处理穿插的严重渗透表现](../../media/06ec438f28f7db.webp) | ![大量提高碰撞迭代的表现](../../media/7a6f2a40c1a8a5.gif) | ![少量提高迭代结合 Layer 分层的表现](../../media/2a41c6ed00e5a2.webp) |

*图注：多层布料穿插处理方式对比，红色部分为穿插检测可视化（[质量Mass · 工程 6 (.hip)](../../media/05B-1-质量Mass-06.hip)）*

---

<a name="s-58b629764"></a>

## 七、厚度（Thickness）与阻力（Drag）

<a name="s-1c31ec522"></a>

### 1. 厚度（Thickness）与 `f@pscale` 保护机制

厚度存储在点属性 `f@pscale` 中，决定了粒子的碰撞半径、曲线粗细以及三角面的有效厚度，主要发挥三方面作用：

1. **碰撞距离判定**：在模拟过程中定义粒子与面片间的最小安全间距，防止自碰撞与外部穿透。
2. **后处理挤出基准**：在 [Vellum Post Process](../节点与术语速查.md#p-219c653f0a) 中启用 `Extrude by Thickness` 时，直接决定最终生成实体布料的厚薄。
3. **视图预览**：[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)（`Visualize Thickness`）与 [Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 均可直接预览厚度球体，后者还可通过 `Extrude` 预览最终薄片挤出效果。

#### 测定厚度的四种模式

| 模式 | 计算方式与特点 |
| :--- | :--- |
| `Unchanged` | 保留上游已有的 `f@pscale` 属性值不变。 |
| `Set Uniform` | 将所有点的 `f@pscale` 统一设置为指定数值。 |
| `Calculate Uniform` | **默认模式**。按 `Define Pieces` 区分部件，以所有边总长除以边数得到平均边长，再乘以 `Edge Length Scale` 作为统一点厚度。能保持整块布料厚薄一致且平滑。 |
| `Calculate Varying` | 基于每个点自身相连边的平均长度乘以 `Edge Length Scale` 计算差异化厚度。适合多分辨率混合几何，但厚度本身不均匀。 |

![Calculate Uniform 模式下不同厚度设定的碰撞距离对比](../../media/1b97273ea1309d.webp)

*图注：`Calculate Uniform` 模式下不同 `Edge Length Scale` 的厚度表现（[厚度Thickness · 工程 1 (.hip)](../../media/05B-1-厚度Thickness-01.hip)）*

> [!WARNING]
> 在 `Calculate Uniform` 模式下，`Edge Length Scale` 设为 `2` 时 `f@pscale` 会接近平均边长（均等拓扑下等于边长），极易造成相邻点球体直接重叠而引发自相交。建议该值**不要超过 `2`**，保险起见控制在 **`1` 以内**更稳妥。

#### 自相交保护与渐进回调机制

即便设置过大的 `Edge Length Scale` 导致首帧发生自相交，Vellum 也内置了一套**自动保护与恢复机制**：

- **首帧缩小保护**：在解算第 1 帧检测到自相交的瞬间，自动记录最初距离并将局部 `f@pscale` 缩小到安全值，防止模型因初始重叠而炸飞。
- **分离后渐进回调**：当折叠或转角部位在后续帧逐渐展开、自相交解除后，解算器会把被临时缩小的 `f@pscale` 逐步回调至设定的 `Edge Length Scale`，既避免靠得过近又真实还原布料折叠叠层效果。

| 首帧自相交自动缩小保护（[MP4 · 3.2 MB](../../media/73fb839d7a043b.mp4)） | 折叠分离后厚度渐进恢复（[MP4 · 2.9 MB](../../media/f8d743af42e295.mp4)） |
| :---: | :---: |
| [![首帧自相交缩小保护演示](../../media/73fb839d7a043b.jpg)](../../media/73fb839d7a043b.mp4) | [![折叠分离后厚度渐进恢复演示](../../media/f8d743af42e295.jpg)](../../media/f8d743af42e295.mp4) |

工程附件：[厚度Thickness · 工程 2 (.hip)](../../media/05B-1-厚度Thickness-02.hip) · [厚度Thickness · 工程 3 (.hip)](../../media/05B-1-厚度Thickness-03.hip)

<a name="s-da8868d7c"></a>

### 2. 阻力（Drag）：全局风阻与法向/切向阻力

Vellum 中的空气阻力由解算器全局参数与约束局部属性共同配合：

- **全局风阻（`Wind Drag`）**：位于 [Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 的 `Force` 面板下。`Wind` 设定目标风速（如 `{2, 0, 0}`），粒子在运动中会不断逼近该目标速度；`Wind Drag` 则决定了粒子趋近该目标速度的快慢（例如 `Wind` 为 `{0, 0, 0}` 时，`0.2` 比 `0.1` 更快让布料静止）。
- **局部各向异性阻力**：部分 [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9) 预设提供 `Drag` 面板，用于按方向缩放风阻力：
  - `Normal Drag`：创建点属性 `f@dragnormal`，缩放沿表面法线（或垂直于曲线）方向的空气阻力。
  - `Tangent Drag`：创建点属性 `f@dragtangent`，缩放沿表面切线（或沿曲线切向）方向的空气阻力。

![无风环境下不同阻力值的对比测试](../../media/d54dde36d45175.webp)

*图注：无风环境下不同阻力参数对摆动衰减的影响（[阻力Drag · 工程 1 (.hipnc)](../../media/05B-1-阻力Drag-01.hipnc)）*

[![有风环境下不同阻力配置的旗帜飘动测试](../../media/75e368baf0fceb.jpg)](../../media/75e368baf0fceb.mp4)

*图注：有风环境下测试对比，默认 `10 / 0.1` 组合最符合真实旗帜受力动态（[查看 MP4 · 8.5 MB](../../media/75e368baf0fceb.mp4) · [阻力Drag · 工程 2 (.hipnc)](../../media/05B-1-阻力Drag-02.hipnc)）*

![法向阻力与切向阻力的方向性差异对比](../../media/0db0132987a63a.webp)

*图注：法向阻力 `f@dragnormal` 与切向阻力 `f@dragtangent` 单独作用的效果对比（[阻力Drag · 工程 3 (.hipnc)](../../media/05B-1-阻力Drag-03.hipnc)）*

---

<a name="s-0a5d47d62"></a>

## 八、后处理（Vellum Post Process）

[Vellum Post Process](../节点与术语速查.md#p-219c653f0a) 为解算结果提供一站式后处理管线，可将隐式焊缝融合为共享点、执行空间平滑与曲面细分、修正碰撞穿插并按厚度挤出实体。

<a name="s-a1fdaa6b2"></a>
<a name="s-842e501ed"></a>
<a name="s-a69d1a060"></a>
<a name="s-36c545ac2"></a>

### 1. 焊接、平滑、细分与碰撞修正

#### Base（基础焊接）

| 参数名 | 中文含义 | 作用与说明 |
| :--- | :--- | :--- |
| `Apply Welds` | 应用焊接 | 将所有通过 `i@weld` 与 `i@branchweld` 隐式焊接的点真正合并为共享点（相当于 Fuse）。可修复分片布料在大角度弯曲或复杂褶皱处因法线断裂导致的平滑着色接缝。 |

#### Smooth（平滑与细分）

| 参数名 | 中文含义 | 作用与说明 |
| :--- | :--- | :--- |
| `Blur Group` | 模糊组 | 指定需要应用空间模糊平滑的点组。 |
| `Spatial Blur` | 空间模糊 | 根据邻近点平均位置移动顶点，用于消除不自然的生硬折痕或硬过渡。 |
| `Subdivision` | 细分算法 | 对低分辨率解算结果进行平滑细分（非流形面片会在细分前自动分割以防产生间隙）：`None`（不细分）、`Catmull-Clark`（最适合四边形）、`Loop`（最适合三角形）。 |
| `Subdivision Depth` | 细分深度 | 执行细分的迭代层级次数。 |

#### Collision Correction（碰撞修正 / 解缠绕）

| 参数名 | 中文含义 | 作用与说明 |
| :--- | :--- | :--- |
| `Detangle` | 解缠绕 | 平滑或细分后可能重新引入轻微穿插，开启后通过独立移动点位置消除碰撞（注意幅度过大可能使局部几何走形）。 |
| `Self Collisions` | 自碰撞 | 在解缠绕阶段检测并修正自碰撞。 |
| `Passes` | 次数 | 解缠绕执行的迭代次数。 |
| `Default Thickness` | 默认厚度 | 几何体缺失 `f@pscale` 时采用的默认碰撞厚度。 |
| `Shape Match Rigidity` | 形状匹配刚度 | 混合指定比例的刚性运动，确保带有 Shape Match 约束的几何保持刚性形态。 |

#### Thicken（加厚挤出）

| 参数名 | 中文含义 | 作用与说明 |
| :--- | :--- | :--- |
| `Extrude by Thickness` | 按厚度挤压 | 将单层布片沿正反双方向挤出实体厚度，同时也可将曲线（毛发/线材）加厚为管状几何。 |
| `Thickness Scale` | 厚度缩放 | 基于 `f@pscale` 的挤出量乘数。 |
| `Wire Divisions` | 线材细分 | 将线材加厚为管状时圆周截面的分段数。 |

<a name="s-20fe12b03"></a>
<a name="s-2ae73baee"></a>

### 2. 可视化与输出属性

`Visualize` 选项卡的参数与 [Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a) 的 [解算器可视化（Visualize）](#s-8cb3ceb09) 完全一致，可直接用于后处理阶段的穿插与应力检视。

启用输出属性后，节点会写入以下常用诊断属性：

| 属性名 | 说明 |
| :--- | :--- |
| `f@stretch_stress` | 拉伸应力，约束施加的拉伸力大小。 |
| `f@bend_stress` | 弯曲应力，约束施加的弯曲力大小。 |
| `f@stretch_distance` | 拉伸距离，约束实际延伸的长度量。 |
| `f@stretch_ratio` | 拉伸比，当前拉伸长度与静止长度之间的比率。 |
| `f@bend_angle` | 弯曲角度，当前弯曲角度偏离静止角度的度数。 |
| `f@stretch_plasticflow` | 拉伸塑性变形，已触发的拉伸塑性形变量。 |
| `f@bend_plasticflow` | 弯曲塑性变形，已触发的弯曲塑性形变量。 |
| `f@volume_stress` | 体积应力，约束施加的体积力大小。 |
| `f@volume_distance` | 体积距离，体积约束相对静止状态的膨胀距离。 |
| `f@volume_ratio` | 体积比，当前体积与静止状态之间的比率。 |

---

返回主章：[Vellum解算器与全约束百科](../05B-Vellum解算器与全约束百科.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
