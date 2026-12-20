[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Pyro 源、栅格化与后处理

本专题系统梳理 Houdini Pyro 烟火工作流中的关键环节：涵盖源属性生成与蔓延、爆发散射与轨迹、属性栅格化与体积输入、DOP/SOP 求解核心机制、后处理与视图烘焙，以及彩色烟雾、拉丝烟雾与粒子驱动等实战技巧。

[一、基础源创建与蔓延](#s-1177d14e5) · [二、爆发源、散射与拖尾](#s-9c9721253) · [三、属性栅格化与体积输入](#s-e741ab072) · [四、Pyro 解算器与容器机制](#s-3bb56bde6) · [五、后处理、渲染烘焙与视图](#s-88ff45d0f) · [六、Pyro 实战技巧与课程笔记](#s-864aa5316)

> [!NOTE]
> 本专题附 3 个工程或缓存文件。[按内容查找文件](../工程与缓存索引.md#s-eff962cd4)

---

<a name="s-1177d14e5"></a>

## 一、基础源创建与蔓延

<a name="p-64b1dd4dcf"></a>

### 1. Pyro Source（Pyro 源生成）

`Pyro Source` 用于将输入几何体转化为粒子点云，并预置烟火模拟所需的核心点属性（如 `@density`、`@temperature`、`@pscale` 等）。详见 [Pyro Source 的功能（Vellum 笔记对照）](05B-5-Vellum属性表与课程笔记.md#p-cc55e58e0a)。

- **模式与属性继承**：
  - `Surface Scatter` / `Keep Input`：可继承输入几何体上原有的点属性；若目标属性已存在则沿用原值，不存在时才使用 `Default Value`。
  - `Volume Scatter`：类似 `Points from Volume`，不会继承原有的 `@Cd`、`@density` 等属性，所有新增属性均使用 `Default Value`。
- **关键参数**：
  - **Particle Separation（粒子间距）**：控制粒子分布密度，同时直接决定 `@pscale` 的基准大小。值越小，点越密集、体积栅格化后的轮廓越贴近原几何体，但计算开销也越大。
  - **Particle Scale（粒子比例）**：用于统一缩放每个点的 `@pscale`，计算公式为 `@pscale = Particle Scale × Particle Separation`。

<a name="s-171ba551a"></a>

### 2. Pyro Source Spread（源蔓延燃烧）

旧版 Pyro 动力学中的燃烧蔓延机制已被迁移并集成至 SOP 层的 `Pyro Source Spread` 节点中。该步骤现为可选项，且计算速度大幅提升。

![Pyro Source Spread 逻辑图](../../media/9f965964565558.png)
*Pyro Source Spread 燃烧与扩散逻辑示意图*

- **核心运作逻辑**：当 `fuel` 与 `temperature` 接触且温度达到点火阈值（`Ignition Temperature`）时触发燃烧；`Cooling Rate` 使温度随时间衰减，`Diffusion` 则不断模糊并向外扩散温度。`burn` 记录当前正在燃烧的区域，`total_burn` 记录历史上发生过燃烧的区域。
- **源属性准备**：需自定义 `@temperature` 以决定起始点火区域；`@fuel` 可选自定义，用于控制火势可蔓延的范围。

> [!TIP]
> 若使用默认参数观察不到明显蔓延，通常是 **Cooling Rate**（冷却速率）偏高、**Search Radius**（搜寻半径）偏低且 **Ignition Temperature**（点火温度）过高所致，建议优先调整这三项参数。

配套演示工程：[Pyro Source Spread · 工程 1 (.hip)](../../media/05A-5-Pyro-Source-Spread-01.hip)

#### Temperature Change（温度变化）

![Temperature Change 参数面板](../../media/e661f016bf7e2a.png)
*Temperature Change 选项卡参数界面*

| 参数 | 说明 |
| :--- | :--- |
| **Cooling Rate** | 冷却速率，决定温度衰减消失的快慢。 |
| **Diffusion Rate** | 扩散率，决定温度向外扩散的快慢；数值越大触发迭代越多，计算越慢。 |
| **Search Radius** | 温度扩散时的邻域搜寻半径。 |
| **Max Neighbors** | 邻域搜寻时允许查找的最大邻近点数。 |

#### Fuel（燃料）

![Fuel 参数面板](../../media/f781227efd7cee.png)
*Fuel 选项卡参数界面*

| 参数 | 说明 |
| :--- | :--- |
| **Initial Fuel** | 在传入 `fuel` 属性基础上累加初始燃料值，并受 `Injection Noise` 缩放影响。 |
| **Injection Rate** | 决定每步新注入多少燃料。 |
| **Postburn Rate** | 控制燃烧后的燃料保留量，会与噪声结果相乘。 |
| **Maximum** | 限制 `fuel` 属性上限，防止未燃烧区域出现燃料失控堆积。 |

#### Combustion（燃烧）

![Combustion 参数面板](../../media/5e7324f46d7615.png)
*Combustion 选项卡参数界面*

| 参数 | 说明 |
| :--- | :--- |
| **Ignition Temperature** | 点火温度，温度超过该阈值的点将开始消耗自身燃料并燃烧。 |
| **Ignition Frame Attribute** | 若点存在该属性且其值小于当前帧，则触发燃烧，适合为静态关键帧定点点燃。 |
| **Ignite Attribute** | 若点存在该属性且值不为零，则触发燃烧，适合在内嵌 SOP 网络或动画属性中按自定义规则动态点燃。 |
| **Burn Rate** | 燃烧中的点在 1/4 秒内消耗的燃料量；燃料不足时按比例减少燃烧量，过量则保留至下一帧。 |
| **Temperature Output** | 每燃烧单位燃料时为该点增加的温度值。 |
| **Burn Output** | `burn` 属性代表当前消耗燃料与“无限燃料条件下最大可燃量”的比值，并乘以此缩放系数。 |

#### Animation & Simulation（动画与解算）

| 参数面板截图 | 说明 |
| :---: | :---: |
| ![Animation 参数面板](../../media/8301cf1bbd9f62.png) | ![Simulation 参数面板](../../media/3787ce3c96d8f0.png) |

- **Animation**：
  - **Animated Attributes**：每帧从输入端同步拷贝到已求解点上的点属性列表。
  - **Attribute to Match**：将动态输入点匹配对应到当前求解点所依据的属性。
  - **Location Attribute**：噪声计算所依赖的静止参考属性（Rest），避免物体在空间中运动时注入的燃料噪声产生游动滑移。
- **Simulation**：
  - **Substeps**：每帧执行的子步数，将其与 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 的子步设置对齐可保持两者节奏同步。
  - **Allow Caching To Disk**：内存缓存满时是否将模拟数据写入临时磁盘文件（通常比重新计算更慢）。

---

<a name="s-9c9721253"></a>

## 二、爆发源、散射与拖尾

### 1. Pyro Burst Source（爆发源）

`Pyro Burst Source` 根据输入点（无输入时默认在原点创建单个点）生成带拖尾扩散的点簇，并附加 `density`、`temperature` 等模拟源属性。参数详查可参考 [官方文档参数](https://www.sidefx.com/docs/houdini/nodes/sop/pyroburstsource.html#parameters)。

![Pyro Burst Source 节点参数](../../media/b5cbcc79d0e0ff.png)
*Pyro Burst Source 面板结构与 Burst Shape / Components 概览*

- **Burst Type 与形态控制**：
  - 在 `Burst Shape -> Shape -> Burst Type` 中可切换 `Explosion`（爆炸）、`Muzzle Flash`（枪口火焰）、`Shockwave`（冲击波）、`Blast Rings`（爆轰环）；在 `Trailing` 中可自定义原始粒子形态与拖尾形态；`Burst Animation` 控制爆发动画时序。
  - 当 `Burst Type` 为 `Explosion` 或 `Muzzle Flash` 时，输入点决定爆炸中心源位置，点属性可直接驱动或覆盖节点参数。
- **爆发组件（Burst Components）**：每个爆发组件分别承载一种源属性并生成对应颜色的预览点簇。

![Pyro Burst Source 组件色标](../../media/e24dfd3725ad99.svg)
*Burst Components 各源属性对应的默认预览颜色*

| 源属性 | 预览颜色 | 说明 |
| :--- | :--- | :--- |
| `Density` | 灰色 | 烟雾密度源 |
| `Temperature` | 蓝色 | 温度场源 |
| `Divergence` | 橙色 | 膨胀散度源 |
| `Burn` | 黄色 | 燃烧火焰源 |
| `Color` | 自定义 | 颜色属性源 |
| `Alpha` | 紫色 | 透明/遮罩源 |

- **Source Attribute 隔离与速度例外**：
  - 节点会自动生成 `Source Attribute`（默认为 `s@source_name`），确保各组件在进入 [Volume Rasterize Attributes](#s-e741ab072) 时仅对自身对应的属性做栅格化（例如燃烧组件点的 `temperature` 为 0，若不隔离会拉低最终温度场的值）。
  - 速度 `v` 是例外：默认所有点都会参与速度场栅格化；若只想保留单一组件贡献速度，可在快速设置菜单启用 `Cull Velocity`。
- **随机变化与属性覆盖**：
  - 在参数右侧下拉菜单选择 `Set Varying`，可为每个爆发组件生成独立随机值；默认基于 `Point Number` 设种，若将 `Randomization By` 设为 `Seed Attribute`，则即便点序洗牌或增删，只要种子整数属性不变，随机结果就能保持一致。
  - 若选择 `Use Attribute`，则直接读取输入点属性（如 `@pscale`）覆盖全局参数（如 `Initial Size`）；具有与组件同名属性的点还会作为源值的乘数（值为 0 时不生成该分量，可用于屏蔽选定点的密度等分量）。

| 可由点属性覆盖的参数表 | 源属性乘数精确控制示例 |
| :---: | :---: |
| ![点属性控制参数列表](../../media/4957aa49d106ac.png) | ![源属性乘数控制](../../media/216d28fd690f27.png) |

- **常见爆炸布点模式**：

| 单点爆发（Single Burst） | 多点爆破（Multi-point Burst） | 连续多次爆破（Sequential Bursts） |
| :---: | :---: | :---: |
| ![单点爆发](../../media/cd9e35603e3ab2.svg) | ![多点爆破](../../media/6adfa610b3d0fa.svg) | ![连续爆破](../../media/b19e6227d949a8.svg) |
| 使用单个输入点生成单一火球或小型爆炸。 | 推荐 3–4 个近距离分散点，`startframe` 错开几帧，避免同时触发，造型更丰富。 | 以多个 3–4 点的点簇代表每次爆破，簇内 `startframe` 接近，簇间随时间错开（常拆分独立模拟）。 |

<a name="s-d9b8b4924"></a>

### 2. Pyro Scatter from Burst（爆发散射点云）

`Pyro Scatter from Burst` 是面向 Pyro 工具集定制的专用 `Point Replicate` 节点（参见 [官方文档](https://www.sidefx.com/docs/houdini/nodes/sop/pyroscatterfromburst.html)），用于在输入点周围生成向外飞散的点云，作为 `Ballistic Path`、`Pyro Trail Path` 或粒子火花/碎片的发射基础。

> [!TIP]
> 若要直接生成完整的 Pyro 拖尾路径，建议使用更高层级的 `Pyro Trail Path` 节点（内部已封装本节点并提供更完整的轨迹控制）；若需要更精细的碰撞控制，可直接通过本节点的 **Quick Setup** 菜单搭建粒子模拟流程。

#### Quick Setup（快速设置预设）

| 预设项 | 作用 |
| :--- | :--- |
| **Single Input Point** | 创建单点 `Add` 节点，用于快速定位爆发中心。 |
| **Color by Start Frame** | 在上游创建 `Attribute Wrangle` 可视化 `startframe`，便于检查各输入点何时触发。 |
| **Simulated Particles** | 搭建粒子模拟网络，作为火花、碎屑实例化或小粒子渲染的基础。 |
| **Simulated Trails** | 搭建粒子模拟并转为轨迹路径，供 `Pyro Trail Source` 生成拖尾源。 |
| **Simulated Debris** | 搭建包含基础破碎几何体的 RBD 模拟，模拟从爆炸核心飞出的碎块。 |
| **Simulated Sparks** | 搭建粒子模拟并使用 `Particle Trail` 生成火花拖尾。 |
| **Ballistic Sparks** | 使用 `Ballistic Path`（非粒子模拟）快速生成弹道火花。 |

[![Simulated Debris 快速设置效果](../../media/457c8af999e390.jpg)](../../media/457c8af999e390.mp4)
*Simulated Debris 快速预设演示（[查看 MP4 · 0.1 MB](../../media/457c8af999e390.mp4)）*

#### 点属性覆盖映射表

通过将参数右侧菜单设为 `Use Attribute`，可用传入点属性精细控制每个点云的散射特征（点击右侧随机化按钮可自动创建并选择对应的属性调整节点）：

| 参数名称 | 有效范围 | 对应属性名 | 属性类型 |
| :--- | :--- | :--- | :--- |
| Initial Size（初始尺寸） | `0 ~ ∞` | `pscale` | `float` |
| Direction（方向） | `(-1,-1,-1) ~ (1,1,1)` | `N` | `vector` |
| Points per Point（每点点数） | `0 ~ ∞` | `copynum` | `int` |
| Spread Start Angle（扩散起始角） | `0 ~ 180` | `spread_startangle` | `float` |
| Spread Angle（扩散角） | `0 ~ 180` | `spread_angle` | `float` |
| Azimuth Start Angle（方位起始角） | `0 ~ 360` | `azimuth_startangle` | `float` |
| Azimuth Angle（方位角） | `0 ~ 360` | `azimuth_angle` | `float` |
| Line Start（线起点） | `0 ~ ∞` | `line_start` | `float` |
| Line Length（线长度） | `0 ~ ∞` | `line_length` | `float` |
| Velocity Scale（速度缩放） | `0 ~ ∞` | `vscale` | `float` |
| Start Frame（起始帧） | `-∞ ~ +∞` | `startframe` | `float` |

#### 核心参数分组

- **General（常规）**：
  - **Initialization**：`Force Uniform` 强制所有参数由面板统一控制；`Use Attribute` 自动检测并用传入点属性覆盖对应参数。
  - **Other Guides**：填入以空格分隔的 `Pyro Burst Source` 节点路径列表，显示当前节点时可同步预览爆炸体，方便对齐触发时序。
  - **Merge Input Points**：当单次爆炸由多点构成时，可合并输入点再做散射（`None` 不合并、`All in One` 全部合并为单点、`By Attribute` 按整数 `Match Attribute` 分组合并）。合并后 `startframe` 取最小值，`N` 取平均值。
  - **Randomization By / Seed Attribute**：指定使用点号还是自定义整数种子属性控制 `Set Varying` 的随机性。
- **Burst Shape（爆裂形状与点分布）**：

| 参数 | 说明 |
| :--- | :--- |
| **Shape** | `Sphere` 在爆炸中心周围球形发散；`Line` 沿 `Direction` 轴线分布，适合上升蘑菇云拖尾。 |
| **Initial Size / Size Scale** | 散射起始直径（设为 1 约等于 1 单位直径）；选 `Scale Attribute` 时按 `Size Scale` 缩放已有 `pscale`。 |
| **Direction / Shape Offset** | 定义水平面法向及 0° 扩散轴（`Line` 模式下点云沿此轴排列）；`Shape Offset` 改变随机散布形态。 |
| **Points per Point** | 每个输入点生成的散射点数，支持 `Variation` 与 `Seed` 变化控制。 |
| **Spread Start Angle / Spread Angle** | `Sphere` 模式下控制点从 `Direction` 向外张开的最小/最大张角（设为 180° 可覆盖全周；可开启分布参考线预览）。 |
| **Line Start / Line Length / Radius Along Length** | `Line` 模式下设置线条起点距离、长度，以及沿线长方向的径向散射半径渐变（值为 1 时等于 `Initial Size`）。 |
| **Azimuth Start Angle / Azimuth Angle** | 控制绕 `Direction` 轴的方位角范围（0° 默认朝向 `+X`，逆时针增加；360° 为整圈）。 |
| **Trim by Noise** | 按分形噪声（`Size` / `Offset` / `Roughness`）剔除部分散射点，产生不规则斑驳分布（开启后常需提高 `Points per Point` 补偿）。 |

- **Output Attributes（速度、起始帧与输出属性）**：

| 类别 | 参数与功能说明 |
| :--- | :--- |
| **Velocity（速度）** | `Velocity Scale` 控制初速度模长；`Line` 模式下由 `Bottom Spread Angle`（靠近中心）与 `Top Spread Angle`（远离中心，90° 时在顶部水平射出）线性插值初始速度倾角；支持 `Enable Direction Noise`（`Amplitude`/`Size`/`Offset`/`Roughness`）、`Enable Length Noise`（`Min Scale`/`Max Scale`）及 `Limit Length`（`Min Limit`/`Max Limit` 钳制速率上下限）。 |
| **Start Frame（起始帧）** | 预设点触发帧，右侧可视化按钮可将未触发点标灰、已触发点标红；`Shift Forward/Backward` 可按 `Offset` 快速整体平移已有 `startframe`；勾选 `Offset per Point` 可为同源点设置随机或 `Along Direction` 渐进延迟（支持帧数或 `As Time Duration` 时间单位，配合 `Start Frame Over Length` 渐变曲线控制中心先发或外围先发）。 |
| **General Attributes（通用属性）** | `Copy Input Attributes` 按通配符（默认 `*`）拷贝自定义输入属性（忽略内部属性）；输出点索引 `Point Index`、用于固定噪声的 `Rest Position`、`Line` 模式下沿方向的位置属性 `Length Position`，以及供随机化依据使用的整数属性 `Randomization Attribute`（默认 `trailid`）。 |

### 3. Pyro Trail 与 Spark Trail（轨迹与火花）

- **Pyro Trail**：由 `Pyro Trail Path` + `Pyro Trail Source` 组成。前者基于散射点（结合 `Ballistic Path` 或模拟轨迹）生成引导线，后者根据引导线生成带 `density`、`temperature` 等属性的拖尾源点。

![Pyro Trail 效果](../../media/09f5c302a430bf.png)
*Pyro Trail Path 与 Pyro Trail Source 生成的拖尾效果*

- **Spark Trail**：用于模拟高速飞溅的火花拖尾（如高空爆竹/爆炸火花）。

![Spark Trail 效果](../../media/66e8eb480ea1e1.png)
*Spark Trail（aerial_explosion）火花轨迹效果*

---

<a name="s-e741ab072"></a>

## 三、属性栅格化与体积输入

### 1. Volume Rasterize Attributes（点属性栅格化）

`Volume Rasterize Attributes` 负责将粒子点属性采样并栅格化为体积场，其内部封装了 [Volume Rasterize Particles](../节点与术语速查.md#p-4d2c1276e2)。

- **体素精度与粒子尺度**：
  - **Voxel Size**：决定体素尺寸与体积清晰度，值越小细节越锐利。经验上建议设为 `Pyro Source` 中 `Particle Separation` 的 **2 倍**。
  - **Particle Scale**：在 `Pyro Source` 生成的 `f@pscale` 基础上二次缩放，最终体积比例为 `Volume Scale = Particle Scale (Pyro Source) × Particle Scale (Volume Rasterize Attributes)`。增大该值会使体积膨胀并增加体素数量；两者乘积尽量不要小于体素尺寸（过小时体素数量降到下限后将不再继续缩减）。
- **Velocity Blur（运动模糊）**：
  - **Shutter**：运动模糊快门时长（模糊程度）。
  - **Shutter Offset**：控制向前或向后偏移采样。
  - **Blur Samples**：用于计算运动模糊的采样数，越多越精确但计算负担越大。
- **Source Attribute（源隔离）**：
  - 当不同来源的属性点（如分别携带 `@density` 与 `@temperature`）被 `Merge` 到一起时，Houdini 会自动补全缺失属性，从而产生多余的零值污染体积。
  - 两种解法：一是启用 `Source Attribute`（仅当点的 `s@source_name` 与目标场名一致时才参与该场的栅格化）；二是先各自独立栅格化为体积，然后再合并体积。示例工程：[Volume Rasterize Attributes · 工程 2 (.hip)](../../media/05A-5-Volume-Rasterize-Attributes-02.hip)。
- **Visible Volumes**：自定义在视口中可视化显示的体积场。

<a name="p-9e9265"></a>

#### Coverage（遮罩覆盖与平滑控制）

在实际物理中，温度和速度通常依附于烟雾本体存在；但在 SOP 中，我们往往为 `density`、`temperature`、`v` 各自独立添加噪声动画，导致无烟雾处也出现孤立的温度或速度。`Coverage` 下拉菜单通过指定遮罩属性（默认 `density`），在进入解算器前即建立属性间的约束联系与平滑过渡：

- **Coverage Attribute**：指定覆盖遮罩属性；若不存在该属性，则假定每个粒子覆盖率为 1。
- **Coverage Scale**：整体缩放遮罩权重。
- **Normalize by Clamped Coverage**：基于截断后的覆盖范围对属性执行平滑衰减（受 `Attribute Rules` 单独指定规则的属性不受此全局开关影响）。
- **Attributes / Attribute Rules**：可针对单个属性指定采样与平滑策略：

| 模式 | 说明 |
| :--- | :--- |
| **Weighted Average** | 基于 `Coverage Attribute` 与粒子到体素距离的双重权重计算加权平均值。 |
| **Covered Average** | 与 `Weighted Average` 类似，但粒子影响范围之外的区域会被衰减，产生平滑边缘。 |
| **Accumulated** | 累加同一体素内所有重叠粒子的属性值。 |
| **Stochastic** | 从重叠粒子中伪随机选取单个粒子推导该体素值。 |

演示工程：[Volume Rasterize Attributes · 工程 1 (.hip)](../../media/05A-5-Volume-Rasterize-Attributes-01.hip)（图中青色为原始 `@density`，蓝色为处理后 `@density`；红色为原始 `@temperature`，紫色为处理后 `@temperature`）：

| 测试状态 | 图示 1（源与曲线对比） | 图示 2（场分布效果） |
| :--- | :---: | :---: |
| **1. 不启用 Coverage Attribute**（留空） | ![未启用 Coverage 1](../../media/22f74c5001e9fd.png) | ![未启用 Coverage 2](../../media/c90e23122f3c27.png) |
| **2. 默认参数**（`density` 作遮罩，紫色部分被裁切、蓝色被平滑一次） | ![默认 Coverage 1](../../media/5c04415b28eb38.png) | ![默认 Coverage 2](../../media/96a152a745e0ce.png) |
| **3. 开启 Normalize by Clamped Coverage**（被裁切边缘继续平滑衰减，作用于全部属性） | ![Normalize 1](../../media/f87e1cb152aac1.png) | ![Normalize 2](../../media/69f7028a32148d.png) |
| **4. 使用 Attribute Rules 单独指定 `f@temperature`**（仅对指定属性启用平滑衰减） | ![Attribute Rules 1](../../media/bfeccbb888ff31.png) | ![Attribute Rules 2](../../media/24624a6b470d53.png) |

当存在两个以上受影响属性（如同时有 `f@temperature` 与 `v@v`），需要对不同属性差异化处理（例如对 `f@temperature` 平滑、而对 `v@v` 仅裁切）时，可在 `Attribute Rules` 中分别配置：

![多属性差异化 Attribute Rules 设置](../../media/a302b0004f7ba8.png)
*在 Attribute Rules 中分别为 temperature 与 v 设置不同处理策略*

<a name="s-ed8b04d06"></a>
<a name="p-aecc7f5366"></a>

### 2. Volume Source（DOP 体积发射源）

`Volume Source` 用于将 SOP 中生成的体积场导入 DOP 内的 `Smoke Object`，进而送入 `Pyro Solver (Sparse)` 进行解算。

- **Field to Match**：在 DOP 中新建自定义场时，用于指定尺寸对齐的参考场（默认为 `density`），使新建场自动匹配烟雾范围。
- **Enlarge Fields to Contain Sources**：建议始终勾选。开启后会在解算前预先放大各场以覆盖发射源范围，避免前几帧（尤其是发射源远离原点或高速运动时）出现源被截断的问题。

<a name="p-3ca69284bd"></a>

#### Pyro Solver (Sparse) 可识别的标准场

配置 `Source Volume` → `Target Field` 映射时，需注意解算器内置识别的固定场名：

`density` · `temperature` · `vel` · `flame` · `divergence` · `Cd` · `Alpha` · `speed` · `pressure`

#### Volumes -> Operation 混合模式与效果对照

下表汇总各混合操作语义，并附以“输入源 `temperature = 1`”为例在连续解算中的实测变化规律：

| Operation | 逻辑说明 | 以 `temperature = 1` 作 Source 的实测表现 |
| :--- | :--- | :--- |
| **Copy** | 用 `Source Volume` 直接覆盖 `Target Field`。 | 温度始终等于 `1` |
| **Add** | 将 `Source Volume` 累加到 `Target Field`。 | 温度持续升高 |
| **Subtract** | 用 `Target Field` 减去 `Source Volume`（默认开启 `Avoid Negatives` 防止负值）。 | 温度始终等于 `0` |
| **Multiply** | 两者相乘。 | 温度始终等于 `0` |
| **Divide** | `Target Field` 除以 `Source Volume`。 | 温度始终等于 `0` |
| **Maximum** | 取较大值；向量场可勾选 `Use Vector Length` 按模长比较。 | 温度始终等于 `1` |
| **Minimum** | 取较小值。 | 温度始终等于 `0` |
| **Average** | 取均值。 | 温度始终 `< 1` |
| **Pull** | 将 `Target Field` 推向趋近于 `Source Volume`，快慢受 `Acceleration Strength`、`Deceleration Strength` 及 `Direction Strength`（仅向量场）控制。 | 温度始终 `< 1`，但 `> Average` |
| **Blend** | 基于 `Weight` 权重混合两者。 | 需配合另一权重/输入进行混合 |
| **None** | `Target Field` 保持不变。 | 温度始终等于 `0` |

---

<a name="s-3bb56bde6"></a>

## 四、Pyro 解算器与容器机制

### 1. 解算器封装层级与求解模式

在 Houdini 中，Pyro 解算器节点遵循清晰的逐层封装结构：

- `SOP Pyro Solver` 由 `Pyro Solver (Sparse)` 封装而成；
- `Pyro Solver (Sparse)` 由 `Smoke Solver` 封装而成；
- `Smoke Solver` 由 `Multisolver` 封装而成。

SOP 层 `Pyro Solver`（参见 [官方节点文档](https://www.sidefx.com/docs/houdini/nodes/sop/pyrosolver.html)）在 **Setup -> Simulation Type** 中提供三种求解模式：

| 模式 | 工作原理与适用场景 | 核心限制与注意事项 |
| :--- | :--- | :--- |
| **Sparse** | 非活动区域视作真空，两股不相交的烟雾在活动区域合并前互不可见。 | 内存与计算最省，适合绝大多数爆炸、烟柱与大规模场景。 |
| **Dense** | 在整个包围盒域内执行全局求解，多股烟雾会立即感知彼此并相互作用。 | 边界固定域全量计算，内存与耗时较高。 |
| **Minimal OpenCL** | 所有模拟数据驻留显存，支持动画化 `Center` 跟踪世界空间运动（如移动火炬），配合菜单 **Edit -> Live Parameter Display During Playback** 可实时调参预览。 | **边界框不再动态缩放**；Sourcing 强制启用 `Limit Source Range`；**禁用模拟缓存**（不可拖拽时间线回看）；不支持平流反射；仅支持 Dense 模式；不按 CFL 条件动态子步长；内部碰撞需反转 Collision SDF。 |

- **Bounds -> Resizing**：强制将边界框扩展得比当前模拟区域略大，确保高速移动的烟雾不会在单时间步内冲出边界框。

<a name="s-b9948b1cf"></a>

### 2. Smoke Object Sparse（稀疏烟雾容器）

`Smoke Object Sparse` 是 DOP 层中承载所有稀疏体积场与容器边界的核心对象节点：

- **Enable Sparse Solving**：启用稀疏模式模拟。必须同时勾选本节点与 `Pyro Solver Sparse` 节点 `Advanced / Sparsity` 选项卡下的同名参数 `Enable Sparse Solving` 才能生效；两者均取消勾选则退回 Dense 模式。
- **Velocity Voxel Scale**：控制速度场的体素缩放比例。值越大，速度场体素越大、分辨率越低，解算更快但精细细节会减少。
- **Max Size**：限制解算边界上限。虽然 Sparse Solver 会自动追踪活动区域，但画面之外的扩散烟雾仍会消耗算力，可通过此参数人为限制 `Active Region` 范围。
- **Creation -> Solve on Creation Frame**：勾选后可在第 1 帧（创建帧）立即生成并解算烟雾。
- **Guides**：用于在视口检查各类场（`density`、`temperature`、`vel` 等）的实时状态。
- **Fields**：
  - **Create Flame Field**：当模拟涉及火焰时必须勾选，否则会产生错误结果。
  - **Wind Tunnel Direction**：可在容器层面直接提供风力方向。

<a name="p-44ed830754"></a>

### 3. Collision（碰撞设置）

在 `Pyro Solver -> Collision` 中可选择两种碰撞输入方式：

- **Collision Geometry**：使用输入中名为 `collision` 的 SDF（普通 Volume 或 VDB 均可），碰撞体速度读取最近点的点属性 `@v`。可将 [Collision Source SOP](https://www.sidefx.com/docs/houdini/nodes/sop/collisionsource.html) 的两个输出端直接合并后接入。
- **SDF + Volume Velocity**：使用 `collision` SDF 配合名为 `v` 的速度场（Volume 或 VDB）。这是**最快、最干净**的碰撞配置方式。

> [!WARNING]
> 若使用几何体做内部封闭容器碰撞（例如西瓜容器内部烟雾），`Sparse` 与 `Dense` 模式均可直接识别；但在 `Minimal OpenCL` 模式下必须**反转 Collision SDF 的符号值**。

### 4. Simulation 参数与温度/浮力机制

#### 常规模拟与对流控制

- **Calculate Speed Field**：计算并输出速度标量场 `speed`。若下游导出或塑形无需此场，取消勾选可优化性能，需要时再在 SOP 中手动计算临时 `speed`。
- **Time Scale**：缩放整体模拟时间流速，实现升格慢动作或降格加速效果。
- **Viscosity**：黏度系数，值越高流体越黏稠。

| Time Scale（同帧范围不同速率效果） | Viscosity（黏度表现效果） |
| :---: | :---: |
| ![Time Scale 效果](../../media/061d7ae6c4b33f.png) | ![Viscosity 效果](../../media/857d21d2854797.png) |

- **Advection -> Advection Scheme（平流算法）**：

| 算法 | 特点 |
| :--- | :--- |
| **Semi-Lagrangian** | 计算速度最快，数值耗散相对明显。 |
| **BFECC** | 细节保留与视觉效果最好，但计算最慢。 |
| **Modified MacCormack** | 兼顾速度与细节的折中方案。 |

- **Advection-Reflection（平流反射）与 Reflection Amount（反射量）**：通过将压力投影损失的能量重新注入流场以更好保留涡旋。`Reflection Amount` 越接近 1 涡流越饱满，但过高可能导致不稳定。社区实战讨论可参考 [Reddit: When to use Advection-Reflection](https://www.reddit.com/r/Houdini/comments/tmdz7k/when_to_use_advectionreflection/)（部分制作者认为其会令烟雾显蓬松且计算更久，需视需求在增加密度源、`Disturbance` 或 `Gas Vortex Confinement` 之间权衡）。

| Disabled / 模式对比（[MP4 · 2.0 MB](../../media/f53ee47539a3b9.mp4)） | Single-Project 反射量（[MP4 · 2.3 MB](../../media/c331ac3b445149.mp4)） | Double-Project 反射量（[MP4 · 2.5 MB](../../media/ccf73ead452aae.mp4)） |
| :---: | :---: | :---: |
| [![Advection-Reflection 对比](../../media/f53ee47539a3b9.jpg)](../../media/f53ee47539a3b9.mp4) | [![Single-Project 效果](../../media/c331ac3b445149.jpg)](../../media/c331ac3b445149.mp4) | [![Double-Project 效果](../../media/ccf73ead452aae.jpg)](../../media/ccf73ead452aae.mp4) |
| **Disabled** 关闭（涉及 `divergence` 的爆炸最安全）。 | **Single-Project** 开销较低的单次投影反射。 | **Double-Project** 涡旋保持最佳，但子步数翻倍、开销更大。 |

<a name="p-42b5a9a9b1"></a>
<a name="p-fc9345e727"></a>

#### Temperature 与 Buoyancy（温度、冷却与浮力）

- **Temperature Diffusion**：模糊并扩散 `temperature` 场，底层通过微解算器 [Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f) 实现（温度越高扩散越远；蜡烛等小火焰的 Diffusion 通常设置偏大）。

![Temperature Diffusion 动图](../../media/5d173f302dea3b.gif)
*Temperature Diffusion 温度扩散模糊效果示意*

- **Cooling Rate**：**温度趋向于 `0` 的速率（无论正负温度）**。值越高温度归零越快，烟雾爬升高度越低。
- **Emit from Flame**：由火焰额外生成温度，使高温气体上升更快、更高。
- **Ambient Temp (K) 与 Reference Temp (K)**：
  - `Ambient Temp (K)` 为温度场 `@temperature = 0` 对应的现实开尔文温度（环境背景温度）。
  - `Reference Temp (K)` 为温度场 `@temperature = 1` 对应的现实开尔文温度。
  - 温度场值 `T` 对应的实际开尔文温度换算公式为：`Kelvin = Ambient Temp (K) + T * abs(Reference Temp (K) - Ambient Temp (K))`。
  - **关键规律**：浮力取决于两者的**差值倍数**而非绝对数值（例如 `30 / 300` 与 `300 / 3000` 效果完全相同）。若烟雾上升过快，可尝试降低 `Reference Temp (K)` 以缩小温差倍数。
- **Buoyancy Scale、Gravity Acceleration 与 Gravity Direction**：
  - 热胀冷缩使高温气体密度低于环境密度，冷空气下沉（`down force = 密度差 × gravity`）是热气上升的根本原因；由此推导出浮力公式：`up force = scale * (T - Ta) * B * Gravity`（因此温差为 0、`Gravity` 为 0 或 `Buoyancy Scale` 为 0 时均无浮力）。
  - 若场景中无 `temperature` 场，则 `density` 与环境密度一致，浮力选项不生效（参见 [Buoyancy 与 Temperature 机制解析](https://www.bilibili.com/read/cv15445499/) 及 [关于 `@temperature` 转换为 force](12-3-动态云分层与批量模拟.md#p-cca5735c16)）。
  - `Pyro Solver` 并非直接引用外部 `Gravity Force`，而是通过 `Gas Buoyancy` 生成浮力：提高 `Buoyancy Scale` 与 `Gravity Acceleration` 都会同时加快上升与下沉（升得更高、降得更低）；而外部 `Gravity Force` 会让上升变低、下落变低。
  - **Gravity Direction**：热气浮力方向始终与重力方向相反，调节此处即可快速改变烟雾飘散方向。

### 5. Flames、Shape 与 Field Guides

- **Flames（火焰场控制）**：
  - **Flame Lifespan**：火焰寿命（默认 `2` 秒，表示消耗完数值为 `1` 的 `flame` 场需要 2 秒）。因此在 SOP 中通常将 `burn` 场控制在 `0 ~ 1` 之间，以便精准把控火焰持续时间。
  - **Emit from Flame（烟雾 / 温度 / 膨胀）**：基于 `Flame Range` 定义的范围生成对应的烟雾、温度和膨胀，底层原理类似 [Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)。
  - **Flame Expansion**：开启后系统在后台为所有激活区域自动添加 `@divergence = Expansion Rate`，并默认按 `flame` 强度映射（`@flame` 越大 `@divergence` 越大，可通过 `Remap Flame Range` 重映射；也可手动创建 `@divergence` 场以获得更高自由度）。
- **Shape（外形塑形，各模块均可独立开关并配备控制选项卡）**：
  - **Dissipation（消散）**：默认值 `0.1` 表示烟雾**每秒**消散 10%，设为 `1` 会导致烟雾立即消失。
    - **Clamp Below**：直接裁切并清零低于该阈值的极低密度体素，防止肉眼不可见的残余体素持续占用内存并撑大 `Active Region`。
    - **Use Control Field / Control Range**：按指定控制场重映射消散速率（默认设为按温度控制：高温区消散快、低温区消散慢）。例如消散设为 `0.1`、控制场为 `temperature`、范围 `[2, 5]` 时，温度 `>= 5` 处全速消散（`0.1`），`<= 2` 处线性衰减为完全不消散。
  - **Disturbance（扰动）**：在不改变整体大运动轨迹的前提下增加高频细节（默认 `Threshold Field` 为 `density`，`Control Field` 为 `speed`）。
  - **Turbulence（湍流）**：改变流体大尺度运动形态（默认控制场依次参考 `temperature` 与 `speed`）。
  - **Shredding（碎裂）**：为火焰增加拉扯碎裂的高频紊乱细节。新版底层实际使用的是参考 `flame` 场的 [Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)（最终作用于 `vel` 场），而旧版 Pyro 才使用 [Gas Shred](05A-4-Gas微解算器与速度场.md#s-fc18960d3)。
  - **Wind（风场）**：内部在多个 [Gas Advect Field](../节点与术语速查.md#p-fc98cdb750) 节点上直接引用风力参数；此外也可通过 `Smoke Object Sparse` 的 `Wind Tunnel Direction` 或微解算器 [Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25) 施加风场。
  - **Viscosity**：控制流体黏稠度。

<a name="p-33589192c1"></a>
<a name="p-0c77927c86"></a>

> [!TIP]
> **Control Range / Remap Control Field 通用蒙版理解**：在 Shape 各项参数中，可将 `Control Range`（最小~最大）理解为 0 到 1 的蒙版（Mask）映射——区间左侧对应 `0`（无效果）、右侧对应 `1`（全强度），配合 `Remap Control Field` 曲线即可精确调节中间过渡。

- **Field Guides（场可视化参考）**：
  - 可选显示模式包括：`No Guide`、`Density`、`Temperature`、`Flame`、`Velocity`、`Speed`、`Divergence`、`Pressure`、`Collision`、`Voxel Size`、`Bounding Box`、`Active Region`。
  - 红外色标规则：**红色为大、紫色为小**。此视图仅能观察场值为正的区域；若需检查负值（如负散度/负温度），需借助 [dopio](12-3-动态云分层与批量模拟.md#p-7946f0bf4a)。

---

<a name="s-88ff45d0f"></a>

## 五、后处理、渲染烘焙与视图

### 1. Pyro Post Process 与 Output 优化

`Pyro Post Process` 节点与 SOP `Pyro Solver` 的 **Output -> Post Process / Bindings** 选项卡共用相同的体积精简与转换机制，用于在解算后减小缓存体积、准备渲染数据：

<a name="p-5852407029"></a>
<a name="p-6911d9375e"></a>

| 参数 | 功能与优化原理 |
| :--- | :--- |
| **Convert to VDB** | 将 Houdini Volume 转换为稀疏 VDB；零值区域作为非活动区丢弃，矢量分量（`vel.x`/`vel.y`/`vel.z`）合并为单个矢量 VDB。内部等价于 `Convert VDB` 与 [VDB Vector From Scalar](../节点与术语速查.md#p-76afa29c06) 的组合。 |
| **Use 16bit Float** | 标记为 16 位浮点存储（内存减半，处理略慢）。Houdini Volume 在内存和磁盘上均为 16 位，VDB 则在保存磁盘时以 16 位存储。 |
| **Cull Volumes** | 启用后以 `Cull Mask Volume`（默认 `density`）的活动区域作为遮罩，裁剪多余场（默认 `vel`）的无效区域，大幅精简数据并保留核心区信息。 |
| **Resample Volumes** | 按 `Voxel Size Scale` 重采样指定场（以空格分隔、支持通配符；写 `vel` 会同时匹配 `vel.x` 等后缀）。例如 `Voxel Size Scale = 2` 会使体素边长翻倍、分辨率减半、总体素数降为 **1/8**。 |
| **Flame Density** | 用此系数缩放 `flame` 并与 `density` 取最大值。对于无烟纯火区域必不可少（否则渲染器可能直接跳过空密度区）；若需真正零 Alpha 通道，可将烟雾密度设为 `0`。 |
| **Vector VDBs** | 指定需要合并为 3 元组矢量 VDB 的场列表（空格分隔、支持通配符）。标记为矢量类型后可确保速度矢量随变换正确旋转，同时避免误转换颜色场。 |
| **Export Fields** | 选择最终需要输出传递的体积场列表。 |

<a name="s-a0fe04087"></a>

### 2. Pyro Bake Volume 与 Look 视图烘焙

- **Pyro Bake Volume**：
  - 默认绑定了 CPU 材质 `Pyro_Shader`，节点所有外观参数均关联到该材质上，实现视口所见即所得调试，并可直接用于最终渲染。
  - 提供一键创建材质、灯光及 USD 流程的功能；一键生成的材质同时包含用于 CPU 的 `Pyro_Shader` 和用于 XPU 的 `XPU_Pyro_Preview_Shader`（两者参数基本一致）。
- **Pyro Solver -> Look 选项卡与 `pyrolook` 节点**：
  - **仅影响视口可视化预览，不会修改任何解算数据**（主要为了生成体积 `scatter` 供 Karma 材质调用）。
  - **Smoke**：`Smoke Color` 设为白色表示使用烟雾自身颜色；`Shadow Color` 控制阴影透明度（黑透白实）。
  - **Bindings 默认映射**：`Smoke Volume ← density`、`Diffuse Volume ← Cd*`、`Fire Intensity Volume ← flame`、`Fire Color Volume ← flame`。

---

<a name="s-864aa5316"></a>

## 六、Pyro 实战技巧与课程笔记

![Pyro 工作流节点总览](../../media/86c6a0601183b7.png)
*Pyro 烟火系统核心节点串联与参数关系概览*

### 1. 彩色烟雾与 Karma XPU 技巧

- **本质原理**：有温度才有向上浮力。表面上看是 `@density` 和 `@Cd` 随浮力从一个体素移动到另一个体素；本质上体素网格本身并未移动，而是每个体素内部储存的数值不断被更新。**只要源头不断向固定体素写入恒定的 `@Cd`，该体素内的颜色值就会保持稳定。**
- **传递链路**：
  1. 在 `Pyro Source` 中添加 `@color` 和 `@Alpha` 属性；
  2. 在 `Volume Rasterize Attributes` 中加入 `@Cd`、`@Alpha`；
  3. 在 `Pyro Solver` 中引入 `@Cd` 和 `@Alpha`（解算器 `Fields` 选项卡会自动激活 `color` 场）。

<a name="p-6f72e38bdc"></a>

> [!WARNING]
> **防止属性污染**：当使用容器自身的 `@Cd` 作为烟雾颜色时，由于两股源的几何拓扑与空间不同，若在 `Pyro Source` 阶段就 `Merge`，Houdini 会自动补全双方缺失属性造成数据污染；务必在各自通过 `Volume Rasterize Attributes` 栅格化为体积**之后**再进行 `Merge`。

```mermaid
flowchart TB
    model["model (几何体)"] -->|"分离出底部"| blast["Blast"] -->|"density / temperature"| ps1["Pyro Source"] --> vra1["Volume Rasterize Attributes"] --> merge["Merge"] --> solver["Pyro Solver"]
    model --> pfv["Points from Volume"] --> at["Attribute Transfer"] --> ps2["Pyro Source"] -->|"Cd / Alpha"| vra2["Volume Rasterize Attributes"] -->|"须在此之后再合并"| merge
    model -.-> scatter["Scatter"] -.->|"Cd"| at
```

![彩色烟雾渲染效果](../../media/f80a6a5422bb68.png)
*彩色烟雾与 Karma XPU 预览效果*

### 2. 拉丝烟雾（Stringy Smoke）技巧

- 通过模型或流场 `@speed` 强化 `@v` 对比度，同时驱动 `@density` 与颜色混合：

```c
float newsp = pow(@speed, 2) * 2;
@v *= newsp;
@density *= (newsp + 0.1);
float mix = fit(newsp, 0, 2, 0, 1);
@Cd = lerp(v@newcd, @Cd, mix);
```

- 制作拉丝烟雾时通常需开启 `Viscosity` 黏度，并在渲染材质中对 `density` 做重映射以形成丝缕状细节。

<a name="p-9282cc9358"></a>
<a name="p-cebc2c864f"></a>

### 3. 蔓延燃烧（Fire Dancer）技巧

- **初始蘑菇云成因**：起燃瞬间因局部膨胀压力过大，容易形成明显的蘑菇云冲击。
- **流程搭建**：使用 `Pyro Source Spread -> Mask -> Scatter -> Pyro Source` 作为点燃源：
  1. **Pyro Source Spread**：将 `Injection Rate` 设为 `0`；通过提高 `Cooling Rate` 并降低 `Temperature Output` 寻找平衡，使火焰燃烧片刻后能自动熄灭；再用 Wrangle 减去角色脚底的 `temperature`。
  2. **Scatter 后接 Point Velocity**：将 `Initialization` 设为 **Keep Incoming**，再叠加 `Add Velocity {0, 2, 0}` 与 `Add Curl Noise`。
  3. **注入角色运动对火焰的带动**：利用角色法线 `@N` 创建 `Attribute VDB` 生成速度场，既可在解算器内部通过 `Volume Source` 引入为 `vel`，也可在栅格化阶段与主烟火体积 [Merge 合并](#p-6f72e38bdc)。

### 4. 烟火驱动粒子与点生成

- **驱动点（POP 粒子）**：利用 Pyro 的 `@vel` 场，通过 [POP Advect by Volumes](05-3-POP解算、体积平流与粒子属性.md#s-3316108a8) 驱动 POP 粒子，再用 `Attribute from Volume` 将体素数值传递到几何体属性上（注意：读取矢量属性 `v@value` 前必须先将体积分量合并，详见 [Convert VDB 与 VDB Vector From Scalar 组合](#p-6911d9375e)）：
  - 将 Pyro 的 `@Cd` 传递到粒子的 `@Cd`；
  - 将 Pyro 的 `@density` 传递到粒子的 `@mask`；
  - 使用 Wrangle 删除 Pyro 范围之外的粒子：

```c
if (@mask < 0.1)
    removepoint(0, @ptnum);
```

![Pyro 烟火粒子驱动效果](../../media/c8b80586308e17.png)
*利用 Pyro 速度场与密度遮罩驱动 POP 粒子*

- **驱动线条**：具体操作步骤参阅 [动力学输入、数据与求解顺序 · 相关步骤](05-1-动力学输入、数据与求解顺序.md#p-8b9287d07b)。
- **基于烟雾密度生成点**：

```c
if (f@density > 0.01)
    addpoint(0, @P);
```

返回主章：[Pyro 烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
