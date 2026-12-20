[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Gas 微解算器与速度场

系统梳理 Houdini DOP 中的 Gas 系列微解算器，涵盖场构建与数学运算、VOP/VEX 自定义编程、基础动力学与消散控制，以及 `Gas Axis Force`、`Gas Disturb`、`Gas Turbulence` 和 `Gas Velocity Scale` 的源码级参数与实战技巧。

[一、场构建、运算与自定义编程](#s-field-ops) · [二、基础力场、引导与消散](#s-basic-forces) · [三、轴向力场：Gas Axis Force](#s-b5c60a16d) · [四、扰乱与湍流微解算器](#s-disturb-turbulence) · [五、速度场缩放：Gas Velocity Scale](#s-107463154)

---

<a name="s-field-ops"></a>

## 一、场构建、运算与自定义编程

### 1. 场创建、获取与混合处理

<a name="s-adc3f0e0d"></a>

- **`Gas Match Field`**：参考已有场的大小与体素尺寸创建新的空白场，功能类似 SOP 中的 [VDB](../节点与术语速查.md#p-17addc7130)。关键参数 **`Rank`** 用于决定新建场的数据类型（标量或向量）。

<a name="s-9dd531783"></a>

- **`Gas Fetch Fields to Embed`**：用于获取将流体对象 A 嵌入另一个流体对象 B 时所需的场。进入节点内部可知，默认可获取的 5 个核心场为 `density`、`temperature`、`vel`、`heat`、`surface`。

<a name="s-20b92499e"></a>

- **`Gas Blend Density`**：将密度场（`density`）混合到目标场中。它通过模糊混合过程，使效果更像是密度场向目标场锐化过渡，而非纯粹的线性插值。

<a name="s-e0a9ac84f"></a>

- **`Gas Blur`**：对指定场数据进行模糊与平滑处理。

### 2. 场分析与代数运算

<a name="s-c2de2a77b"></a>

- **`Gas Analysis`**：基于源场（**Source Field**）执行梯度、长度、散度等分析计算，并输出到目标场（**Dest Field**）。

<a name="s-579dc83af"></a>

- **`Gas Calculate`**：依据两个场的数据执行逐体素算术或逻辑运算。

<a name="s-ef83f2bc7"></a>

- **`Gas Linear Combination`**：将多个场或属性按权重线性组合在一起的微解算器。

<a name="s-1a1b7a064"></a>

### 3. Gas Reduce（场归约求最值）

将单个场的数据归约为一个常数（如求某场的最大值、最小值或平均值），常用于为下游扰乱或重映射节点提供动态范围边界。

> [!IMPORTANT]
> **`Gas Reduce`** 应尽量放在依赖其结果的其他微解算器之前执行。

| 参数 / 操作项 | 说明 |
| --- | --- |
| **`Reduction`** | 指定归约运算方式（最大值、最小值等） |
| **`Source`** | 填入需要求解的源场名称（如 `density`） |
| **`Dest Option`** | 指定结果存储位置与数据名，格式为 `存储位置/存储名`（如 `density/max` 表示存到 `density` 场下的 `max` 数据项） |
| **表达式引用** | 计算结果可在 Geometry Spreadsheet 中查看；拖拽引用时需**选中左侧 `Options` 列表中的 `max` 行直接拖出**，不要拖 `density` 根节点 |

| `Gas Reduce` 核心参数设置 | 从 Geometry Spreadsheet 拖拽 `max` 值 |
| :---: | :---: |
| ![Gas Reduce 参数设置](../../media/d6f0ddb9b1c9c6.png) | ![Geometry Spreadsheet 拖拽 max 值](../../media/979401dd61520d.png) |

### 4. 自定义场编程（VOP 与 VEX）

<a name="s-70e6ef9f9"></a>

- **`Gas Field VOP`**：DOP 内部针对体积场的 VOP 可视化编程节点。

<a name="s-02d3f1c46"></a>

- **`Gas Field Wrangle`**：DOP 内部针对体积场的 VEX 脚本编程节点。

---

<a name="s-basic-forces"></a>

## 二、基础力场、引导与消散

### 1. 浮力、阻尼与消散

<a name="s-e4a8acde3"></a>

- **`Gas Buoyancy`**：计算浮力（默认基于 `temperature` 温度场），并将加速度结果更新到速度场（`vel`）中。

<a name="s-314e0bffb"></a>

- **`Gas Damp`**：将速度场乘以 `0` 到 `1` 之间的系数，抑制并减慢流体运动速度，使模拟更快趋于静止。

<a name="s-70ba98cbf"></a>

- **`Gas Dissipate`**：用于控制烟雾消散的微解算器。[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 与 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 自带的消散控制（**Dissipation**）已能满足绝大多数生产需求，且二者底层直接用 VEX/OpenCL 实现该逻辑而未调用 `Gas Dissipate`。实际制作中推荐直接通过解算器自带的 **Dissipation** 参数调试，更为直观高效。

### 2. 路径与目标引导

<a name="s-f0207788a"></a>

- **`Gas Curve Force`**：沿曲线方向推送烟雾、将烟雾拉向曲线或使其绕曲线旋转。调试时建议先单独测试一个方向，再调节另外两项。详见 [SideFX · Gas Curve Force](https://www.sidefx.com/docs/houdini/nodes/dop/gascurveforce.html)。

<a name="s-967029e0f"></a>

- **`Gas Target Force`**：通过构建引导烟雾朝向目标形状的力场，对烟雾施加与密度（`density`）成比例的力，使烟雾向目标形状汇聚变形。

<a name="s-7d988bb25"></a>

### 3. Gas Wind（风场驱动与空间遮罩）

#### 关键参数

| 参数 | 说明 |
| --- | --- |
| **`Turn Speed`** | 流体运动方向转向风向的速率 |
| **`Join Speed`** | 流体速度大小匹配风速的速率 |

#### 常用设置：为风力限定空间高度范围

进入 `Gas Wind` 内部 VOP 模块，接入位置分解与 `fit` 节点（将 `Y` 坐标从 `(2, 5)` 映射到 `(0, 1)`），再乘以风力权重。这样即可实现仅让高度大于 `2` 的体素受风影响，并在 `2–5` 米区间形成平滑过渡。

| 进入 `Gas Wind` 内部 VOP | 接入 `fit` 节点限定 `(2, 5) → (0, 1)` 高度范围 |
| :---: | :---: |
| ![Gas Wind 内部 VOP 结构](../../media/3bb2bb4886165b.png) | ![Gas Wind 高度范围 fit 映射](../../media/d1de08f6a68ddb.png) |

---

<a name="s-b5c60a16d"></a>

## 三、轴向力场：Gas Axis Force 深度解析

### 1. 核心力场与 `Apply As` 模式

`Gas Axis Force` 功能类似 [POP Axis Force](../节点与术语速查.md#p-9b5afe93e3)，但在径向吸力/斥力的实现原理上有所不同。**`Global Strength`** 可统一缩放以下三种力的强度：

| 力场类型 | 作用方向 | 底层驱动机制 | 受全局 Mask 影响 |
| --- | --- | --- | --- |
| **`Suction Force`（径向力）** | 向心吸力 / 离心斥力 | 修改散度场 `f@divergence`（正值吸力，负值斥力，本质不同于另外两项） | 否 |
| **`Axis Force`（轴向力）** | 沿轴线方向（上下推进） | 直接驱动速度场 `v@vel` | 是 |
| **`Orbit Force`（切向力）** | 绕轴切线方向（旋转） | 直接驱动速度场 `v@vel` | 是 |

**`Apply As`** 提供三种速度应用模式：

| 模式 | 对应 POP 逻辑 | 底层行为与稳定性 |
| --- | --- | --- |
| **`Directional Drag`** | 类似 [POP Wind](../节点与术语速查.md#p-e39ca29b19) | 将传入速度拆分为轴向和径向分量后分别向目标速度驱动；较稳定，不会超过目标速度 |
| **`Full Drag`** | 类似 [POP Wind](../节点与术语速查.md#p-e39ca29b19) | 将轴向与径向目标速度加权平均为完整目标矢量 `goalv` 后整体驱动；较稳定，不会超过目标速度 |
| **`Force`** | 类似 [POP Force](../节点与术语速查.md#p-1411815dee) | 直接将强度与速度乘入各向分量作为加速度持续累加；不加控制时容易产生极高速度 |

### 2. 反向运动与常见参数坑

- **未修改 `Speed Along Axis` 时**：`Speed Range` 只有上限值生效，调整下限值不会改变任何结果（原因见下方代码解析）。
- **实现倒转或向下运动**：`Axis Force` 和 `Orbit Force` 的 `Strength` 原则上不接受负值；即使强行解锁参数下限设为负值，在代码中仍会被 `if (strength > 0)` 跳过，无法反向。实现反向运动有以下三种方法：
  1. 将 **`Speed Range`** 的上限值设为负数（**最推荐**）。
  2. 将 **`Strength Along Axis`** 曲线左端 `Value` 改为 `-1`。
  3. 将 **`Strength Away from Axis`** 曲线左端 `Value` 改为 `-1`。

> [!WARNING]
> 法 2 和法 3 本质上都是把 `Strength` 变为负值。若需要**同时**实现「倒着旋转 + 向下运动」，切勿对 `Axis Force` 和 `Orbit Force` 都使用法 2 或法 3——否则两者强度均 `<= 0`，代码将跳过整个力场应用分支。必须对其中至少一种力使用法 1（负的 `Speed Range`）。

### 3. 源码与参数面板逐段解析

#### 阶段 1：定义圆柱轴向与半径

```c
// Starting point of the axis.
vector v0 = chv("start");
vector v1 = chv("end");
// Direction of the vector (to be normalized later);
vector dir = v1 - v0;
// Length of the line.
float L = length(dir);
dir = normalize(dir);
// Radius of influence of the axis.
float R = ch("radius");
```

![定义圆柱起点、终点与影响半径的参数面板](../../media/e510796d43c70a.png)

*定义圆柱起止点与影响半径，计算三个基础量：归一化轴向向量 `dir`、圆柱长度 `L` 与影响半径 `R`*

#### 阶段 2：判断体素是否在圆柱内并计算切向

```c
// Figure out where we are along and away from the axis.
vector pos = v@P - v0;
float x_alongn = dot(pos, dir);
float x_away = sqrt(length2(pos) - x_alongn * x_alongn);
// Normalize these quantities against the provided limits.
x_alongn /= L;
float x_awayn = x_away / R;
// If we are outside the cylinder of influence, don't apply any
// forces.
if(x_alongn < 0 || x_alongn > 1 || x_awayn > 1)
    return;
// Vector in the radial (orbital) direction.
vector rad = normalize(cross(dir, pos));
```

计算当前体素在圆柱中的归一化位置，凡在圆柱外的体素直接 `return` 跳过：

- `x_alongn`：轴向位置比例（`0` 为底面，`1` 为顶面，`< 0` 或 `> 1` 在圆柱外）。
- `x_away`：体素到中心轴的径向实际距离。
- `x_awayn`：径向距离比例（`0` 在中心轴上，`1` 在圆柱侧面上，`> 1` 在圆柱外）。
- `rad`：归一化后的切向（旋转）方向向量。

#### 阶段 3：计算全局密度遮罩 `maskval`

```c
// Get the global strength multiplier from the mask.
float maskval = 1;
if(chi("mask_enable"))
{
    maskval = fit(@density, ch("mask_rangemin"),
                            ch("mask_rangemax"), 0, 1);
    if(chi("mask_remap"))
    {
        maskval = chramp("mask_ramp", maskval);
    }
}
```

![全局 Mask 参数面板](../../media/902c72d2886c93.png)

*基于 `f@density` 范围先 `fit` 再经 `chramp` 生成遮罩 `maskval`。例如将 **Mask Range** 设为 `5–20`，则 `density <= 5` 的体素 `maskval = 0`，`density >= 20` 的体素 `maskval = 1`*

#### 阶段 4：计算径向吸力/斥力（Suction Force）

```c
// Suction force.
float s_strength = ch("suction_strength");
if(s_strength != 0)
{
    @divergence -= s_strength
                 * chramp("suction_ramp", x_alongn)
                 * fit(x_away, 0, ch("suction_thickness"), 1, 0);
}
```

![Suction Force 参数面板](../../media/d7ebf3a6d55407.png)

*通过修改散度场 `f@divergence` 实现吸引或排斥（`divergence > 0` 向外排斥，`divergence < 0` 向内吸引）*

- 径向力**不受遮罩 `maskval` 影响**；**`Strength`** 为正表示吸力，为负表示斥力，为 `0` 不生效。
- **`Pump Thickness`**：控制径向衰减厚度（越靠近中心轴越强，线性衰减到该距离为 `0`；默认 `0.5` 表示 `0.5` m 开外不再受径向力影响）。
- **`Suction Along Axis`**：根据 `x_alongn` 映射轴向强度系数（默认恒为 `1`；改为左 `0` 右 `1` 线性 Ramp 可实现底弱顶强的渐变）。

#### 阶段 5：初始化轴向与切向强度及速度

```c
// Axis and orbit forces remain. First determine directional strengths and speeds.
float axis_strength = ch("axis_strength") * maskval;
float orbit_strength = ch("orbit_strength") * maskval;
float axis_speed = 0;
float orbit_speed = 0;
```

| `Axis Strength` 参数面板 | `Orbit Strength` 参数面板 |
| :---: | :---: |
| ![Axis Strength 参数面板](../../media/981802a9a11e92.png) | ![Orbit Strength 参数面板](../../media/c783b3f8368455.png) |

初始化 `axis_strength`、`orbit_strength`、`axis_speed` 与 `orbit_speed`，二者强度均乘以遮罩 `maskval`。强度越高，该方向上的速度分量权重越大。

#### 阶段 6：计算轴向力（Axis Force）

```c
// Axis force.
if(axis_strength > 0)
{
    axis_speed = fit(chramp("axis_speedalong", x_alongn), 0, 1,
                     ch("axis_speedrangemin"), ch("axis_speedrangemax"));
    axis_strength *= chramp("axis_strengthalong", x_alongn)
                   * chramp("axis_strengthaway", x_awayn);
}
```

![Axis Force 参数面板](../../media/cb8b77c8b0eb4f.png)

*`Axis Force` 核心参数与 Ramp 曲线配置*

- **`axis_speed`**：基于 `x_alongn` 映射轴向速度。由于 **`Speed Along Axis`** 默认恒输出 `1`，所有体素都会直接取 **`Speed Range`** 的上限值（因此默认 Ramp 下调节下限无效）；将 Ramp 改为左 `0` 右 `1` 可产生沿轴向的渐变速度。
- **`axis_strength`**：受轴向 **`Strength Along Axis`**（默认恒 `1`）与径向 **`Strength Away from Axis`**（默认左 `1` 右 `0` 线性衰减）共同调制，因此在中心轴上强度最高、越向外越弱。

#### 阶段 7：计算切向旋转力（Orbit Force）

```c
// Orbit force.
if(orbit_strength > 0)
{
    orbit_speed = fit(chramp("orbit_speedalong", x_alongn), 0, 1,
                      ch("orbit_speedrangemin"), ch("orbit_speedrangemax"));
    orbit_strength *= chramp("orbit_strengthalong", x_alongn)
                    * chramp("orbit_strengthaway", x_awayn);
    // Adjust speed by the falloff.
    int sp_falloff = chi("orbit_speedfalloff");
    // Scale by inverse distance...
    if(sp_falloff == 0)
    {
        orbit_speed /= x_away + ch("regularization");
    }
    // Scale by distance...
    else if(sp_falloff == 2)
    {
        orbit_speed *= x_away;
    }
}
```

![Orbit Force 参数面板](../../media/b3914614178fe1.png)

*`Orbit Force` 参数面板，结构与 `Axis Force` 基本一致，额外提供径向速度衰减控制*

`orbit_speed` 与 `orbit_strength` 的映射规律同 `Axis Force`（默认 Ramp 下仅 **`Speed Range`** 上限生效）。多出的 **`Speed Falloff`** 用于控制切向速度随径向距离 `x_away` 的衰减方式：

| `Speed Falloff` 选项 | 行为说明 |
| --- | --- |
| **`Scale by Inverse Distance`** | 随径向距离 `x_away` 增大而衰减（越往外转速越慢） |
| **`Constant`**（默认） | 恒定不衰减，此时行为与 `Axis Force` 相同 |
| **`Scale by Distance`** | 随径向距离 `x_away` 增大而增强（越往外转速越快） |

#### 阶段 8：将力应用到速度场 `v@vel`

```c
// Apply the axis and orbit forces (assuming we need to).
if(axis_strength > 0 || orbit_strength > 0)
{
    int applyas = chi("applyas");
    // Apply as directional drag...
    if(applyas == 0)
    {
        // Find the directional speeds for the velocity.
        float dir_speed = dot(v@vel, dir);
        float rad_speed = dot(v@vel, rad);
        // Adjust them...
        v@vel += (1 - exp(-axis_strength * @TimeInc)) * (axis_speed - dir_speed) * dir
               + (1 - exp(-orbit_strength * @TimeInc)) * (orbit_speed - rad_speed) * rad;
    }
    // Apply as full drag...
    else if(applyas == 1)
    {
        // Assemble the full goal velocity. Note that we need to take their average,
        // weighted by speed.
        float strength = axis_strength + orbit_strength;
        vector goalv = axis_speed * (axis_strength / strength) * dir
                     + orbit_speed * (orbit_strength / strength) * rad;
        // Drive towards the goal velocity.
        v@vel += (1 - exp(-strength * @TimeInc)) * (goalv - v@vel);
    }
    // Apply as a simple force...
    else
    {
        v@vel += (axis_strength * axis_speed * @TimeInc) * dir
               + (orbit_strength * orbit_speed * @TimeInc) * rad;
    }
}
```

![Apply As 应用模式参数面板](../../media/4fb08809f49e8e.png)

*根据 `applyas` 模式选择：前两种模式通过指数阻尼系数朝目标速度收敛，稳定性高；`Force` 模式直接叠加加速度*

---

<a name="s-disturb-turbulence"></a>

## 四、扰乱与湍流微解算器

<a name="s-c22fdc35a"></a>

### 1. Gas Disturb（细节扰乱）

用于制作细微的边缘与内部扰乱效果，通过修改速度场（`vel`）驱动烟雾产生碎裂纹理。

#### 核心参数与模式

- **`Strength`**：整体控制扰乱强度。
- **`Threshold Range`**：控制扰乱的作用范围（默认参考 `Bindings` 中的 **`Threshold Field = density`**）。将 `density` 的 `(0.05, 0)` 映射到强度系数 `(0, 1)` 再与 `Strength` 相乘：默认参数下 `density >= 0.05` 区域不扰乱，`density <= 0` 区域达到最大扰乱强度（如 `25`），因此扰乱主要集中在烟雾边缘。
- **噪波模式（`Mode`）**：
  - **`Continuous`**：为每个体素分配随机向量，由 **`Reference Scale`** 控制强度。
  - **`Block-Based`**：使用分区方块噪波（生产常用，更易掌控），由 **`Base Block Size`** 控制方块大小，其余参数控制噪波形态。

| `Continuous` 连续噪波模式 | `Block-Based` 分区方块模式 |
| :---: | :---: |
| ![Continuous 连续噪波模式参数](../../media/63a38e9451a6ba.png) | ![Block-Based 分区方块模式参数](../../media/f659d8034667f2.png) |

- **`Bindings` 选项卡**：定义节点运行时读写的场：

| 绑定项 | 作用说明 |
| --- | --- |
| **`Disturb Field`** | 计算并最终输出修改的场（通常为 `vel`） |
| **`Threshold Field`** | `Settings` 计算范围遮罩时参考的场（默认 `density`） |
| **`Visualization Field`** | 用于可视化显示的场 |
| **`Stencil Field`** | 决定节点生效的体素区域（默认 `active`，可改为自定义场） |

- **`Visualization` 与 `Rotational Force`**：`Visualization` 选项卡可直观预览扰乱范围与受力强度（主要调节红框内选项，尤其是 Force 观察项）。官方文档称勾选 **`Rotational Force`** 会随机旋转力的方向，但实测不勾选时反而更随机，勾选后方向更整齐，建议结合可视化自行对比。

![Visualization 可视化与 Rotational Force 观察设置](../../media/5fc781ec9c9c1a.png)

*结合 `Visualization` 红框选项观察扰乱力场分布，对比 `Rotational Force` 开关差异*

#### `Control` 选项卡优化：免建 `speed` 场直接用 `vel` 驱动

**`Control`** 选项卡提供与 `Settings` 类似的二次范围控制，其映射系数同样与 `Strength` 相乘。由于 **`Control Field`** 仅接受标量场，若直接使用 `speed` 场需在 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 的 `Simulation` 选项卡勾选 **`Calculate Speed Field`**，但这会额外生成 `speed` 场占用内存。推荐直接在 `Gas Disturb` 内部手算速度长度：

1. 右键 `Gas Disturb` 选择 **Allow Editing of Contents**，双击进入节点内部及 VEX 模块，在导入 `control` 属性的 **`Bind`** 节点后插入 **`Length`** 节点。
2. 将该 **`Bind`** 节点的输入类型 **`Type`** 改为 **`Vector`**。
3. 回到外部面板，将 **`Control Field`** 设为 `vel` 并设置 `Control Range`（如 `(0, 20)` 映射到 `(0, 1)`）；如需进一步微调曲线，可开启 **`Remap Control Field`**。

| 1. 内部 `Bind` 后插入 `Length` | 2. 修改 `Bind` 类型为 `Vector` | 3. 外部填写 `vel` 与映射范围 |
| :---: | :---: | :---: |
| ![在 Bind 后插入 Length 节点](../../media/a96ffa8c9ce106.png) | ![修改 Bind 节点 Type 为 Vector](../../media/18c6a893e0a9e9.png) | ![外部 Control Field 填写 vel 与 Range](../../media/cca7216385d4f3.png) |

#### 四种常见实战配置

- **情况一：对高密度区域进行扰乱**
  1. 在 `Gas Disturb` 之前接入 [Gas Reduce](#s-1a1b7a064) 求取 `density` 最大值。
  2. 将 Geometry Spreadsheet 中的最大值拖入 **`Control Range`** 右边界，并外套 `max()` 函数配合合适的左边界（如 `20`），避免 `density` 最大值低于左边界时出现反向映射。下图设置意为仅扰乱 `density > 20` 的体素，并在 `20` 到最大值之间线性过渡。

| 1. 前置接入 `Gas Reduce` | 2. 右边界拖拽最大值并套用 `max()` |
| :---: | :---: |
| ![Gas Disturb 前接入 Gas Reduce](../../media/f105e5f1e5e11a.png) | ![Control Range 右边界套用 max 函数](../../media/157637cbc6043c.png) |

- **情况二：对烟雾边缘进行扰乱**：直接使用默认参数与默认 `Threshold Range` 即可，生产中按需调节 **`Strength`**。
- **情况三：对高速烟雾进行扰乱**：按上文 **`Control` 选项卡**技巧将 `vel` 转为标量速率并映射范围。
- **情况四：对高温区域进行扰乱**：可参考情况三将 `Control Field` 设为 `temperature`，或将 `Bindings` 中的 **`Threshold Field`** 改为 `temperature` 后在 `Settings` 中调节范围。

<a name="s-5d78735f3"></a>

### 2. Gas Turbulence（大尺度湍流）

一般用于制作较大尺度的涡流与湍流扰乱效果。大部分选项卡与基础逻辑均可参考 [Gas Disturb](#s-c22fdc35a)，以下为特有参数与差异点：

| 参数 | 说明 |
| --- | --- |
| **`Threshold Range`** | 控制湍流作用范围（范围映射逻辑同 [Gas Disturb](#s-c22fdc35a)） |
| **`Scale`** | 控制湍流的整体强度 |
| **`Swirl Size`** | 控制噪波空间尺度/频率（`频率 = 1 / Swirl Size`） |
| **`Pulse Length`** | 控制噪波随时间变化的速度（值越大，变化越慢） |
| **`Seed`** | **并非随机种子**，而是控制噪波的空间偏移 |
| **`Control Influence`** | `Control` 选项卡对整体湍流的贡献权重（默认 `0.5` 表示贡献一半影响，`0` 表示不使用 `Control Field`） |
| **`Control Min` / `Control Max`** | 对应 `Gas Disturb` 中拆分出来的 `Control Range` 上下限，用法一致 |

<a name="s-fc18960d3"></a>

### 3. Gas Shred（旧版撕裂微解算器）

仅在旧版（Legacy）Pyro 解算器中使用。新版解算器中的 **Shredding** 功能已在底层由 [Gas Disturb](#s-c22fdc35a) 替代，UI 界面上仍沿用 `Shredding` 命名。

---

<a name="s-107463154"></a>

## 五、速度场缩放：Gas Velocity Scale 深度解析

### 1. 核心作用与常见误区

官方说明为“根据流体当前速度或控制场缩放流体速度，减慢或加快仿真运动”，但这**并非**对整团流体统一变速，而是**按体素独立缩放速度**：不同区域可以有的加速、有的减速，从而做出烟雾膨胀与运动节奏错落有致的层次效果。

| 未使用（左）vs 使用 `Gas Velocity Scale`（右）（[查看 MP4 · 2.3 MB](../../media/f2eb18bc5492a8.mp4)） |
| :---: |
| [![未使用与使用 Gas Velocity Scale 的 Pyro 对比](../../media/f2eb18bc5492a8.jpg)](../../media/f2eb18bc5492a8.mp4) |

### 2. 源码与参数面板逐段解析

#### 阶段 1：将阈值场标量化

```c
// Use Vector of Scalar field
#if `ch('vectorthreshold')` == 1
float threshold = length(v@thresholdfield);
#else
float threshold = f@thresholdfield;
#endif
```

![Threshold Field 标量化参数](../../media/7cbe915b5476be.png)

*若 `Threshold Field` 为向量场（如默认 `vel`），通过 `length()` 转为标量速率 `speed`；若为标量场则直接读取*

#### 阶段 2：范围外体素提前退出

```c
// Deactive scale outside threshold range.
if ((!chi("scalebelowmin") && threshold < chf("infthresholdmin")) ||
    (!chi("scaleabovemax") && threshold > chf("infthresholdmax")))
    return;
```

![Apply Scale Below/Above Threshold 参数](../../media/067922787a752d.png)

*满足以下任一条件直接 `return`，体素保持原速不变*

- 未勾选 **`Apply Scale Below Threshold Min`**，且 `threshold < Threshold Range Min`。
- 未勾选 **`Apply Scale Above Threshold Max`**，且 `threshold > Threshold Range Max`。

> [!NOTE]
> 默认两个开关均为勾选状态，不会提前退出；若取消勾选，只有落在 `Threshold Range` 内的体素会被缩放（官方建议此时确保 `speed` 在设定范围内）。

#### 阶段 3：三次映射计算缩放因子 `scale`

```c
float scale = 1;

// Fit Scale
scale = fit(threshold,chf("infthresholdmin"),chf("infthresholdmax"),0,1);

// Remap Scale
if (chi("remapscale"))
    scale = chramp("scaleramp",scale);

scale = fit(scale,0,1,chf("scalemin"),chf("scalemax"));
```

![Threshold Range 与 Scale Range 参数面板](../../media/dd8e6735395a67.png)

*按四步生成缩放因子 `scale`（此时尚未应用到速度场）*

1. 初始化 `scale = 1`。
2. 将 `threshold` 从 `Threshold Range` 映射到 `0..1`（默认下 `speed <= 0` 为 `0`，`speed >= 25` 为 `1`）。
3. 若勾选 **`Remap Scale Range`**，使用 Ramp 对 `0..1` 曲线重映射。
4. 将 `scale` 从 `0..1` 映射到 `Scale Min..Scale Max`（如设为 `0.5..2`，即可让慢的区域更慢、快的区域更快）。

#### 阶段 4：控制场幂次调制并写入 `v@vel`

```c
// Control Field
float control = 1;
if (chi("usecontrol"))
{
    control = fit(f@controlfield,chf("controlrangemin"),chf("controlrangemax"),0,1);
    if (chi("remapcontrol"))
        control = chramp("controlramp",control);
}

float timestep = @TimeInc * 24 * chf("timescale");
scale = pow(scale, timestep * control);
v@vel *= scale;
```

![Control Field 与 Time Scale 参数面板](../../media/3bf4e67c37337e.png)

*类似 [Gas Disturb](#s-c22fdc35a) 的控制场机制：映射得到 `control`（默认参考 `temperature`）并结合时间步长 `timestep`，以 `scale` 为底进行幂运算放大或缩小，最终写回 `v@vel`*

### 3. 优化建议与扩展技巧

1. **Ramp 输出超出 `0..1` 的硬编码限制**：第 3 次映射 `fit(scale, 0, 1, ...)` 默认假设上游 Ramp 输出在 `0..1` 之间。若 Ramp 曲线输出了 `0..1` 以外的值（如 `0..10` 或 `5..20`），需要手动修改节点内部 VEX 代码。

![第 3 次映射硬编码假设 Ramp 输出范围为 0 到 1](../../media/3725df8980dfd9.png)

*`fit(scale, 0, 1, ...)` 仅以 `0..1` 作为输入区间*

2. **修改目标场（不止速度场）**：通过查看节点内部可知，`v@vel` 绑定自 **`Bindings`** 下的 **`Velocity Field`**。如果修改内部代码，即可将这种按体素重映射缩放的逻辑应用到任意其他场。

![Bindings 选项卡中的 Velocity Field](../../media/e81d5fe6a52d83.png)

*外部 `Bindings` 选项卡指定目标场名称*

| 内部字段绑定 1 | 内部字段绑定 2 |
| :---: | :---: |
| ![内部 Velocity Field 绑定来源 1](../../media/c67133be268995.png) | ![内部 Velocity Field 绑定来源 2](../../media/23d3aeb269ff67.png) |

3. **自动计算当前帧最值时先禁用节点**：节点提供自动估算当前帧速度场最大/最小值的功能；点击计算前建议先**禁用（Bypass）当前节点**，避免测得的最值受到节点自身缩放结果的影响。

![自动计算当前帧速度场最大最小值按钮](../../media/76c82303d742e9.png)

*建议先禁用节点再自动测算速度最值*

返回主章：[Pyro烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
