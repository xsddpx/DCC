[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# 流体算法与 FLIP 粒子重采样

本专题系统梳理 Houdini 流体解算的基础算法分类、FLIP（Fluid Implicit Particle）混合求解架构、DOP 与 SOP 两套工作流节点、Narrow Band 与 Boundary Layer 优化，以及密度/粘度/散度驱动与 UV 传递的常见实战管线。

[流体解算方法对比](#s-6127c79be) · [FLIP 核心原理与 DOP 解算架构](#s-2ba553ea7) · [SOP 级 FLIP 工作流与核心节点](#s-57fafea0c) · [Narrow Band 与 Boundary Layer 控制](#s-c746f4fb6) · [属性驱动、流体融合与典型管线](#s-a6830f524) · [FLIP 流体 UV 与贴图传递的三种方式](#s-3593437e5)

---

<a name="s-6127c79be"></a>

## 一、流体解算方法对比（欧拉、拉格朗日与混合法）

流体模拟主要有三大技术路线：**基于网格的欧拉方法（Eulerian）**、**基于粒子的拉格朗日方法（Lagrangian）**，以及**网格与粒子结合的混合方法（Hybrid）**。

| 方法类别 | 核心思路 | 优势 | 局限 |
| :--- | :--- | :--- | :--- |
| **欧拉网格法** | 将流体占据的计算空间按规则划分为网格，追踪每个固定网格单元内流体的速度、压强与密度随时间的变化 | 易于保证流体的不可压缩特性 | 固体边界需离散化到网格中，不便于复杂流固交互，且会丢失小于网格分辨率的流体细节 |
| **拉格朗日粒子法** | 将流体拆分为携带速度、压强、密度等物理量的微团粒子，直接追踪每个粒子微团的运动轨迹 | 直观且天然满足质量守恒，易于处理复杂固体边界与精细飞溅细节，广泛应用于游戏与电影特效 | 纯粒子法在大规模连续水体中保持不可压缩性的计算成本较高 |
| **网格与粒子混合法** | 用粒子携带流体物质属性，在背景网格上求解压力投影与不可压缩条件，再将解算结果插值回粒子 | 兼具粒子法的细节保留与网格法的高效不可压缩求解 | 需要粒子与网格之间频繁进行属性传输（Transfer） |

### 主流流体求解算法对照

| 算法 | 全称 | 所属类别 | 核心特点与适用场景 |
| :--- | :--- | :--- | :--- |
| **SPH** | Smoothed Particle Hydrodynamics（光滑粒子流体动力学） | 拉格朗日无网格法 | 近二十多年来发展成熟的无网格方法，将连续流体离散为相互作用的质点组，各质点承载质量、速度等物理量，通过求解质点动力学方程跟踪运动轨迹 |
| **PBD** | Position Based Dynamics（基于位置的动力学） | 拉格朗日迭代法 | 精度不如基于力的物理方法，但提供高度可控的视觉合理性，广泛用于 VR、游戏与电影特效；通过位置迭代更高效地维持不可压缩性，带有人造压力项以改善粒子分布与表面张力（飞溅细丝），并通过涡度限制向流体注入能量 |
| **PIC** | Particle-in-Cell（质点网格法） | 网格与粒子混合法 | 由 F. H. Harlow 等人于 1955 年提出，结合欧拉法处理大畸变的能力与拉格朗日法精确追踪自由表面和避免物质扩散的优势 |
| **FLIP** | Fluid Implicit Particle（流体隐式粒子法） | 网格与粒子混合法 | 在 PIC 基础上改进，粒子携带描述流体所需的全部状态（坐标、动量、质量、能量），并在网格上求解拉格朗日矩方程，通过隐式时间差分与自适应网格将模拟扩展至多时间与空间尺度，有效减少密闭涡流与界面耗散 |

---

<a name="s-2ba553ea7"></a>
<a name="s-8a39f43e0"></a>

## 二、FLIP 核心原理与 DOP 解算架构

![FLIP DOP 核心架构与参数总览](../../media/68dc412aeb928b.png)
*FLIP 核心求解节点与粒子/体积双轨交互关系示意*

### 1. 粒子与体积的双轨协同原理

- **粒子负责携带与平流，体积负责受力求解**：Particle 依靠存储在 Volume 中的速度场 `v` 驱动运动；同时，粒子上的压力、**粘度（`viscosity`）**、碰撞等信息也会随着粒子运动从一个体素（Voxel）被带入另一个体素。因此物理力场的求解主要在体积端完成，**解算范围框（Solver Bounds）**也位于 `Volume Motion` 中，而密度（`density`）、粘度（`viscosity`）、散度（`divergence`）等属性保存在点上。
- **与 POP / Pyro 的对应关系**：
  - 类似 `POP Solver`：可直接识别 SOP 中传入粒子的 `@v` 速度属性。
  - 类似 `Pyro`：体积场的属性需要经过识别与映射。
- **粒子重采样（Reseeding）**：在 `FLIP Solver → Particle Motion → Reseeding Particles` 中控制。默认状态下 `FLIP Solver` 会动态增删粒子（插值补点与剔除重叠点）以维持流体表面平滑；**关闭 `Reseeding` 可保持粒子总数恒定**。

### 2. DOP 核心节点分工

| 节点 | 核心模块 / 参数 | 功能说明 |
| :--- | :--- | :--- |
| **FLIP Source** | `VDB from Polygons` / `Points from Volume` | 负责将几何体转化为表面体积（VDB/FOG）与初始填充粒子点云 |
| **FLIP Object** | **Initial Data** | 设置发射源输入方式（`Surface SOP` 直接由节点转为粒子，但无法自由预制点属性；`Particle Field` 可直接读取带自定义属性的粒子）、初始速度、以及 `viscosity` / `temperature` 等属性（也可在 DOP 内用 `POP Wrangle` 灵活添加）。**若后续使用 `divergence`，此处必须勾选开启 Divergence Field** |
| **FLIP Object** | **Guides / Physical / Collisions** | **Guides** 控制粒子可视化映射（在 DOP 外可用 `Color` 节点的 Ramp from Attribute 实现类似映射）；**Physical** 与 **Collisions** 分别定义基础物理与碰撞属性 |
| **FLIP Solver** | **Substeps & Particle Motion** | 控制子步数（Substeps），以及粒子行为：`Behavior`、`Reseeding`（重采样插值）、`Separation`（让粒子保持均匀间隙，类似 `Point Relax`）、`Droplets`、`Vorticity`、`Rest` |
| **FLIP Solver** | **Volume Motion** | 定义解算范围框、内置发射源、碰撞粘连，以及属性驱动项：由点属性读取 `viscosity` 与 `density`（`density` 控制粒子上浮与下沉）、空气不可压缩性、扩张 `divergence` 与表面张力（`Surface Tension`） |
| **FLIP Solver** | **Narrow Band / Distribution** | 控制窄带粒子裁剪与分布式解算 |
| **Volume Source** | 持续发射源 | 在解算过程中向容器内持续注入粒子或场数据 |

---

<a name="s-57fafea0c"></a>

## 三、SOP 级 FLIP 工作流与核心节点

Houdini 提供了高度集成的 SOP 级 FLIP 工具链，无需手动搭建完整 DOP 网络即可完成液体模拟：

<a name="s-9b9bcbd60"></a>
<a name="s-431510e58"></a>
<a name="s-1188911dd"></a>
<a name="s-6200a4248"></a>

| SOP 节点 | 定位 | 核心职责与注意事项 |
| :--- | :--- | :--- |
| **FLIP Container** | 解算容器 | 定义解算范围框（支持动画关键帧）及需要维护的属性/场。默认可识别 `density`、`viscosity`、`divergence`。若需使用非默认属性（如 `@Cd`），必须在容器中自定义声明，发射源定义的 `@Cd` 才会自动创建对应场（而在传统 DOP 中 `@Cd` 直接存放在点属性上，无需额外建场） |
| **FLIP Boundary** | 发射器 | 定义流体的持续发射源或初始区域 |
| **FLIP Collide** | 碰撞器 | 指定碰撞体几何体，支持动画变形，可串接或接入多个碰撞器 |
| **FLIP Solver** | 解算器 | 执行流体求解，集中控制 `Waterline`（注水液面）、`Reseeding`、`Separation` 与粒子可视化显示 |

---

<a name="s-c746f4fb6"></a>

## 四、Narrow Band 与 Boundary Layer 控制

| 功能项 | 所在位置 | 工作机制与使用要点 |
| :--- | :--- | :--- |
| **Narrow Band** | `FLIP Solver → Narrow Band` | 仅保留流体表层一定厚度范围内的粒子，剔除深水内部粒子，可大幅缩减磁盘缓存体积 |
| **Boundary Layer** | `FLIP Solver → Volume Motion → Use Boundary Layer` | 定义一个持续注水/补水的水箱边界层；默认需先有粒子接触边界才会激活，若启用 **Fill New Volume** 则无需碰撞即可直接填充激活 |
| **Waterline** | `FLIP Solver → Volume Motion → Use Waterline` | 直接定义水箱内部的水平面高度 |

---

<a name="s-a6830f524"></a>

## 五、属性驱动、流体融合与典型管线

### 1. Density 驱动抽象流动与 POP 耦合平流

**核心步骤**：

1. 基于平面生成初始粒子，投射 UV 后赋予颜色 `@Cd`。
2. 在点上根据颜色亮度映射流体密度 `@density`：

```c
float ys = length(@Cd);
@density = fit(ys, 0, 1, 1000, 2000);
```

3. 将 FLIP 解算范围框设为正好包裹粒子，并关闭边界碰撞。
4. 添加一个简单力场（如 `POP Force`）打破初始平衡。
5. **关闭** `FLIP Solver` 的 `Reseeding`，并**开启** `Separation`。

![Density 驱动抽象流动案例网络与效果](../../media/95b9f9b203ec14.png)
*利用颜色映射 Density 实现轻重分层与抽象流动*

<a name="p-389d7a2dd2"></a>

> [!TIP]
> **粒子数量与间距的解耦优化方案（FLIP 速度场驱动 POP）**
> 直接使用 FLIP 解算高密度彩色粒子往往面临三大痛点：① 粒子半径无法自由变化；② 粒子过多导致 `FLIP Solver` 计算缓慢；③ 粒子间容易出现间隙或穿插。
> **解决思路**：仅用少量粒子让 `FLIP Solver` 计算出流体运动趋势，随后通过 `DOP Import Field` / `DOP I/O` 仅导出其中的 `vel` 速度场，并用 `POP Advect by Volumes`（选择 [Update Velocity](05-3-POP解算、体积平流与粒子属性.md#p-2d30eb4003) 模式）驱动一个独立的高粒子数 `POP Net`；在 `POP Net` 中设置 `f@pscale` 大小，并结合 `POP Grain`（关闭统一大小）与 `POP Interact` 控制颗粒碰撞与排斥间距。

<a name="s-d73ba4ec9"></a>

### 2. Pyro Source Spread 局部融化与粘度平滑衰减

> 融化的本质是随时间动态降低流体的粘度（`@viscosity`）。

1. 使用 `Pyro Source Spread` 扩散生成渐变的温度场属性 `@temperature`。
2. 在 DOP 内用 `POP Wrangle` 读取 SOP 传入的 `@temperature`，当温度高于阈值时赋予低粘度使其融化流动：

```c
float temp = point(0, 'temperature', @ptnum);
if (temp > 0.5)
    @viscosity = 10;
```

![Pyro Source Spread 局部融化案例](../../media/9a53eb7a588ccf.png)
*温度扩散触发局部粘度下降的融化效果*

<a name="p-40671234d3"></a>
<a name="s-1bbe349b5"></a>

#### 优化：引入 `i@newage` 实现粘度柔和衰减

直接将 `@viscosity` 跳变设为 `10` 会导致融化边界生硬。通过引入自增计数属性 `i@newage` 作为持续增长的计时器，并在特定帧窗内按比例逐步衰减粘度，可获得平滑的液化过渡：

```c
float temp = point(0, 'temperature', @ptnum);
if (temp > 0.5)
    i@newage += 1;

if (@newage > 1 && @newage < 40)
{
    @viscosity *= 0.9;
    @viscosity = clamp(@viscosity, 20, 10000);
}
```

![引入 newage 平滑衰减粘度效果](../../media/91765fe9a73fef.png)
*使用 i@newage 区间逐帧乘法衰减后的柔和融化过渡*

<a name="s-99775d105"></a>

### 3. Divergence 膨胀与啤酒泡沫模拟

**管线配置**：将酒杯设为碰撞体、球体设为发射源，搭建 DOP FLIP 网络并接入 `Volume Source` 与以下按顺序执行的微解算节点：

1. **`POP Wrangle`（初始化）**：设定基础液体密度与零散度：

```c
@density = 1000;
@divergence = 0;
```

2. **`POP Wrangle`（筛选泡沫 `in` 组）**：按随机阈值、存活时间与当前速率筛选起泡粒子并记录局部计时器 `newage`：

```c
float sp = length(@v);
if (rand(@id) > chf("num") && @age > 0.4 && @age < 3 && sp > 0.3)
{
    @group_in = 1;
    @newage += 1;
}
```

3. **`POP Wrangle`（设置 `in` 组低密度）**：降低泡沫组密度使其相对于液体产生上浮趋势：

```c
@density = 400;
```

4. **`POP Wrangle`（设置 `in` 组散度膨胀）** + **`POP Force`（设置 `in` 组额外浮力）**：在泡沫生成窗口期内注入正散度模拟体积膨胀：

```c
if (@newage > 10 && @newage < 60)
    @divergence = 1;
```

<a name="s-90ff436f8"></a>

### 4. 体积速度驱动静态解算再形变（液体填充奔马）

![体积速度驱动与静态解算变形管线](../../media/a9f051b6a74c5b.png)
*静态参考空间内完成 FLIP 解算后通过 Point Deform 还原动态变形*

1. **模型与静态参考准备**：将动画角色 `Convert` 转为多边形后，通过 `TimeShift` 定格为静态参考帧，分三路构建输入：
   - **静态源粒子**：`Clip` → `PolyFill` → `Points from Volume` → `OUT_PAR`。
   - **静态碰撞体**：`Collision Source`。
   - **动态速度场体积（`volume_vel`）**：用 `Point Velocity` 计算动态模型的点速度 `v`，通过 `AttribCopy` 将动态速度传递给静态参考模型点，再用 `VDB from Polygons` 创建速度属性 VDB（`out_vel`）。
2. **静态空间 FLIP 解算**：对静态源粒子运行 FLIP 解算，接入静态碰撞体以及 `POP Advect by Volumes` 读取 `out_vel` 推动内部流体翻涌。
3. **还原动态形变**：使用 `DOP I/O` 提取粒子几何体后，使用 `Point Deform`（以静态参考与原始动态网格为笼）将静态空间解算出的流体粒子绑定回奔跑角色身上。

<a name="s-9870a8a74"></a>

### 5. 雕塑表面粒子流动（Surface Gradient & Curl）

![雕塑表面粒子流动案例](../../media/352bc52ddcfffa.png)
*结合 VDB 表面梯度与 Curl 噪波在雕塑表面驱动 FLIP 粒子*

1. 基于多边形雕塑模型，使用 `VDB from Polygons` 生成碰撞体与表面梯度场，同时用 `Scatter` 撒点作为 FLIP 发射源。
2. 在 `Scatter` 前为模型赋予颜色 `@Cd`，并按颜色强度将密度映射给发射粒子：

```c
float ys = length(@Cd);
@density = fit(ys, 0, 1, 1000, 2000);
```

3. 接入基于 `@gradient` 与 `@curl` 的 VDB 体积力驱动粒子紧贴表面流动，并在 `FLIP Solver` 中**关闭 `Reseeding`**、**开启 `Separation`**。

---

<a name="s-3593437e5"></a>

## 六、FLIP 流体 UV 与贴图传递的三种方式

| 方案 | 适用时机 | 核心节点链 | 特点 |
| :--- | :--- | :--- | :--- |
| **方式一：发射前赋予 UV** | 粒子拓扑/数量稳定，或需随粒子全程携带 | 发射前赋 `uv` → FLIP 解算 → `Particle Fluid Surface`（勾选传递 UV） | 解算自动保留初始 UV，最直接 |
| **方式二：解算后静帧投射并回传** | 解算后再统一规划贴图分布 | `TimeShift` + `UV Project` → `AttribCopy`（传动态粒子）/ `AttribTransfer`（传网格） | 可在模拟定型后灵活调整 UV 投射角度 |
| **方式三：贴图转 `@Cd` 后发射** | 仅需表面颜色纹理且不依赖复杂材质 UV | `AttribFromMap`（贴图转 `@Cd`） → 按方式一携带传递 | 无需在渲染器阶段重新采样 UV 贴图 |

<a name="s-5661ba2d6"></a>

### 1. 方式一：发射前赋予 UV

在粒子发射前提前创建好 `@uv` 属性，经过 FLIP 解算后粒子上的 UV 属性会被保留；若最终需要转为多边形网格，在 `Particle Fluid Surface` 节点中启用属性传递将 `uv` 映射至网格即可。

![方式一：发射前赋予 UV 并在重建表面时传递](../../media/eeb097c26949e0.png)
*发射前赋予 UV 属性并在 Particle Fluid Surface 中保留传递*

<a name="s-e8270e36a"></a>

### 2. 方式二：解算完成后静帧投射并传递

解算完成后，利用 `TimeShift` 定格某一帧并使用 `UV Project` 为静态粒子投射 UV：

- **渲染粒子**：使用 `AttribCopy` 将静态参考粒子的 `uv` 拷贝回动态粒子序列。
- **渲染多边形（Polygon）**：先通过 `AttribCopy` 让动态粒子获得 `uv`，再经 `Particle Fluid Surface` 后用 `AttribTransfer` 将动态粒子上的 `uv` 传递给重建出来的网格表面。

![方式二：解算后通过 TimeShift 与 AttribCopy/AttribTransfer 传递 UV](../../media/85149f5fa983ae.png)
*解算后利用静帧投射并通过 AttribCopy / AttribTransfer 传递 UV*

<a name="s-23088ab13"></a>

### 3. 方式三：使用贴图转顶点色（`AttribFromMap`）

在发射前使用 `AttribFromMap` 节点将图像纹理（Image Texture）直接烘焙为点属性 `@Cd`，后续流程与方式一相同，直接携带颜色参与解算与表面重建传递。

![方式三：通过 AttribFromMap 将贴图转为 @Cd 后参与解算](../../media/665e37c22096cc.png)
*使用 AttribFromMap 将图像贴图转换为 @Cd 属性参与 FLIP 解算*

返回主章：[DOP动力学框架与四大解算器](../05-DOP动力学框架与四大解算器.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
