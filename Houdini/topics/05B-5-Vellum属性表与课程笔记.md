[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Vellum 属性表与课程笔记

系统梳理 Houdini Vellum 的预设属性、解算几何体属性与约束图元属性，结合布料、Pin 固定、气压气球、撒点及颗粒（Grain）实操笔记，提供参数速查与排错参考。

[一、Vellum 预设与几何体属性速查](#s-ba8a560e1) · [二、Vellum 约束图元属性与约束类型](#s-ec526f2e5) · [三、布料、Pin 固定与气球气压实操](#s-96da28845) · [四、撒点方式、颗粒（Grain）与动态约束案例](#s-81d9c5ced) · [五、解算运行中修改约束](#s-d7e236832) · [六、Vellum 官方文档索引](#s-358af8574)

---

<a name="s-ba8a560e1"></a>
<a name="s-d184c8ece"></a>

## 一、Vellum 预设与几何体属性速查

本节整合官方 [Vellum Attributes](https://www.sidefx.com/docs/houdini/vellum/vellumattributes.html) 参考与常用预设变量。

<a name="s-ce0b477c2"></a>

### 1. 预设属性（Setup Attributes）

以下属性可在进入 [Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html) SOP 节点前预先创建，用于初始化物理参数：

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `vector` | `materialuv` | Point | 由 [Planar Patch](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatch.html) 或 [Planar Patch from Curve](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatchfromcurves.html) 生成，用于确定布料各向异性的经纬方向。 |
| `vector` | `materialW` | Point | 用于决定四面体纤维约束（`tetfiber`）的收缩方向。 |
| `float` | `density` | Point | 密度，用于计算粒子质量。 |
| `float` | `bend`, `stretch` | Point | `Vellum Constraints` 中 `Scale by Attribute` 默认读取的缩放属性（建议 `0..1`，按指数映射生效）。 |
| `float` | `stretchstiffness`, `stretchdamping` | Point | 预设拉伸刚度与拉伸阻尼比。 |
| `float` | `bendstiffness`, `benddamping` | Point | 预设弯曲刚度与弯曲阻尼比。 |

<a name="s-b8fbcbaec"></a>
<a name="s-7c4bc986c"></a>

### 2. 解算几何体属性（Sim Geometry Attributes）

> [!NOTE]
> 几何体点在 Vellum 解算期间同样被视为粒子，因此所有 [POP 属性](https://www.sidefx.com/docs/houdini/dopparticles/attributes.html)均适用。

<a name="s-325333847"></a>

#### 动力学参数（Parameters）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `float` | `dragnormal`, `dragtangent` | Point | 控制风阻沿法向（迎风）与切向（顺风）的缩放比例；对毛发分别代表垂直与沿毛发方向。风力总强度由 `airresist` 控制。 |
| `float` | `inertia` | Point | 粒子对毛发旋转约束的转动惯量；设为 `0` 时粒子不旋转。 |
| `integer` | `weld`, `branchweld`, `collisionweld` | Point | 默认 `-1`（`-1` 或指向自身表示未焊接到他点，但仍可被他点焊接）；值为目标点号（若存在 `@id` 则为点 ID）。`weld` 供用户使用，`branchweld` 用于毛发分叉拆点，`collisionweld` 供防缠绕算法按需生成临时焊缝。 |
| `float` | `friction`, `dynamicfriction` | Point / Detail | 静摩擦与动摩擦缩放系数；两物体接触时系数相乘（如双方均为 `0.5`，实际摩擦为 `0.25`）。 |
| `float` | `pressurescale` | Point | 逐点缩放 Pressure 气压约束强度（`0..1`）；可用于局部充气效果，但单侧接近 `0` 可能导致未固定气球受力失衡。 |

<a name="s-8930f44b1"></a>

#### 动力学状态（State）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `vector` | `P`, `pprevious`, `plast` | Point | 当前帧位置，以及二阶积分所需的前一帧（`previous`）与前两帧（`last`）位置。 |
| `vector` | `v`, `vprevious`, `vlast` | Point | 当前帧速度，以及一阶/二阶积分所需的前一帧与前两帧速度。 |
| `quaternion` | `orient`, `orientprevious`, `orientlast` | Point | 点的当前帧与前两帧朝向四元数（毛发模拟常用）。 |
| `vector` | `w`, `wprevious`, `wlast` | Point | 点的当前帧与前两帧角速度（毛发模拟常用）。 |
| `integer` | `stopped` | Point | 标准 POP 属性，Vellum 同样识别（休眠/唤醒与可释放固定点常用此属性而非将 `mass` 设为 `0`）。按位控制位置与旋转：`0`=自由；`1`=无法位移、可旋转；`2`=无法旋转、可位移；`3`=位置与旋转均锁定。 |
| `integer` | `dead` | Point | 设为 `1` 时从模拟中移除该点及关联约束，可用 ![POP Kill](../../media/8f5f48c1c33eb1.svg) [POP Kill](https://www.sidefx.com/docs/houdini/nodes/dop/POPkill.html) 设置。 |

<a name="s-92b493e1f"></a>

#### 碰撞（Collision）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `float` | `pscale` | Point | 碰撞半径（布料厚度或粒子半径）；三角形角点按 `pscale` 球体、边按锥管、面心按斜面加厚计算碰撞厚度。 |
| `integer` | `layer` | Point | 属于不同层的布料优先级，数值越大层数越高；碰撞时仅比较大小关系而非差值幅度。 |
| `integer` | `disableself`, `disableexternal` | Point | `0` 表示**启用**自碰撞/外部碰撞，`1`（或非零）表示禁用；边/面只要任一点禁用即整条边/面禁用。自动防穿插按位操作：`0→2` / `1→3` 为自动禁用，恢复时清掉第 2 位（`2→0`、`3→1`）。手动强制禁用设 `1`，若不确定是否仍穿插想延迟恢复可设 `2`。 |
| `float` | `overlap_self`, `overlap_external` | Point | 默认 `10000`，记录初始穿透重叠量以扣减有效 `pscale`，防止首帧爆炸（厚度可视化呈青色）；随点分离逐步减小并恢复正常厚度。 |
| `string` | `collisionignore` | Point | 默认空串（允许所有碰撞），填 `*` 禁用全部碰撞；支持通配符（如 `foo*`，暂不支持 `* ^foo` 排除写法）。当前 Vellum 对象名为 `self`，地面为 `groundplane`，三号口外部碰撞为 `external`（打包图元读 `objname`）；可用 `对象名/碰撞组`（如 `external/bar`）精确匹配。 |
| `string` | `collisiongroup` | Point | 默认空串，指定该点所属碰撞组名，与 `collisionignore` 匹配时跳过碰撞。 |

<a name="s-c4ac40d44"></a>

#### 目标跟随（Targeting）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `string` | `target_path` | Point | 在 [Vellum Source](https://www.sidefx.com/docs/houdini/nodes/dop/vellumsource.html) 设置 Target 时的目标几何体路径。 |
| `integer` | `target_pt` | Point | 在 Vellum Source 设置 Target 时的目标点编号。 |
| `integer` | `pintoanimation`, `gluetoanimation` | Point | 设为 `1` 时同步目标动画：`pintoanimation` 同步位置，`gluetoanimation` 同时同步位置与朝向。 |
| `float` | `targetweight` | Point | `0..1` 权重，控制固定点跟随目标的强度。 |

<a name="s-28cb1797e"></a>

#### 断裂（Breaking）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `float` | `breakthreshold` | Point | 断裂焊缝（`weld`）和分支焊缝（`branchweld`）的阈值；`< 0` 时不断裂（可设负值强制不破）。 |
| `string` | `breaktype` | Point | 阈值参照方式：`stretchstress`、`bendstress`、`stretchdistance`、`stretchratio` 或 `bendangle`。 |

<a name="s-d1222178e"></a>

#### 气压（Pressure）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `vector` | `pressuregradient` | Point | 沿最大体积增益方向向外指向的向量，可用于指定气球破碎时碎片的运动方向。 |
| `integer[]` | `volumepts` | Point | 包含计算体积属性所需的点号数组。 |
| `integer` | `volume` | Point | 当前汇总体积值，与 Pressure 约束的 `f@restlength` 进行比较。 |

<a name="s-394959171"></a>

#### 流体与沙粒（Fluid & Grains）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `integer` | `isgrain` | Point | 值为 `1` 使粒子表现为沙粒（Grain），`0` 表现为布料。 |
| `float` | `attractionweight` | Point | 控制粒子靠近时自然粘连聚集的程度，`0` 表示禁用聚集。 |

<a name="s-c8a9f5e59"></a>

#### 内部工作变量（Internal Worker Variables）

为避免逐帧增删属性带来开销，求解器会在几何体点上保留少量内部工作属性：

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `float` | `dP`, `dPw` | Point | 上次迭代的约束位移与约束权重（通常已过时）。 |
| `string` | `patchname` | Point | 标识模拟中生成的每个 Patch（面片），便于更新或替换。 |

---

<a name="s-ec526f2e5"></a>
<a name="s-e471391f1"></a>

## 二、Vellum 约束图元属性与约束类型

约束属性通常位于 **Primitive（图元）层级**，具体语义取决于约束类型（少数点层级属性已在表中标明）。

### 1. 约束动力学参数、状态与控制属性

下表按参数、运行状态、滑动、断裂、目标跟随与塑性形变分类列出约束图元常用属性：

#### 动力学参数（Parameters）

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `string` | `constraint_tag` | Prim | 创建该约束的节点名称。 |
| `float` | `dampingratio` | Prim | `0..1` 阻尼比，通过释放能量减少抖动；高于 `0.1` 往往阻止约束收敛，必须小于 `1`。 |
| `float` | `restlength`, `restlengthorig` | Prim | 约束初始静止量（距离约束为长度、弯曲为角度、体积/气压为体积）；求解仅读取 `restlength`，`restlengthorig` 为原始备份，便于直接做缩放动画。 |
| `quaternion` | `restvector` | Prim | 朝向约束存静止四元数，Pin 约束存目标位置，点面约束存图元 UV。 |
| `vector` | `rest` | Point | `shapematch` 约束使用的静止空间原始点位（位于约束几何的 Point 层级）。 |
| `float` | `stiffness` | Prim | `0..1e10` 约束刚度；迭代次数有限时极高刚度未必能完全收敛。 |
| `float` | `compressionstiffness` | Prim | `0..1e10` 压缩方向刚度。 |
| `float` | `stiffnessdropoff`, `stiffnessscaled`, `stiffnessdropoffmin` | Prim | 刚度衰减距离（拉伸用长度单位，弯曲用角度）：负值表示离开静止态后从满刚度衰减到 `0`，正值表示从 `0` 递增到满刚度。生效后的实际刚度存于 `stiffnessscaled`，`stiffnessdropoffmin`（`> 0`）为最小刚度下限。 |
| `string` | `type` | Prim | 约束类型标识，见下方约束类型速查表。 |

#### 动力学状态与内部工作变量

| 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- |
| `float` | `stress` | Prim | 当前约束所施加的应力量（由 Vellum 求解器实时更新）。 |
| `vector` | `L` | Prim | 约束沿各刚度轴所做的功；日常检测受力强度优先使用 `stress`。 |
| `integer[]` | `pts` | Prim | 受此约束影响的点的序号数组。 |

<a name="s-541383d9a"></a>

#### 滑动、断裂、塑性形变与目标跟随

| 分类 | 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- | --- |
| 滑动（Sliding） | `float`, `string` | `slidingrate`, `target_group`, `slidingattrib`, `attribpromote` | Prim | 用于 `Attach to Geometry` 与 `Stitch Points`：附着点沿 `target_path` / `target_group` 表面滑动的速率（`1` 代表附着点与被约束点速度匹配）；`slidingattrib` 为缩放速率的点属性名，`attribpromote` 指定提升方式。 |
| 断裂（Breaking） | `float`, `string` | `breakthreshold`, `breaktype` | Prim | 约束断裂阈值与参照指标（`stretchstress`、`bendstress`、`stretchdistance`、`stretchratio`、`bendangle`）；`< 0` 时不断裂。 |
| 目标跟随 | `integer` | `matchanimation` | Prim | 对 Pin 约束设为 `1` 时，求解器按被约束点的 `target_path` 与 `target_pt` 实时更新 `restvector` 以跟随目标动画。 |

<a name="s-e8532f37e"></a>

| 分类 | 类型 | 属性名 | 层级 | 说明 |
| --- | --- | --- | --- | --- |
| 塑性形变（Plasticity） | `float` | `plasticthreshold`, `plasticrate`, `plastichardening`, `plasticflow` | Prim | 超过阈值后以 `plasticrate` 将 `restlength` 改向当前状态（`plasticrate=0` 禁用）；`plastichardening > 1` 时按 `plasticrate` 硬化，`< 1` 时软化；累计塑变量记录在 `plasticflow`。设负值可按比例判定（如 `-0.1` 表示相对 `restlength` 变形超 10% 触发）。 |

### 2. 约束类型（`s@type`）速查表

| `s@type` 取值 | 作用与说明 |
| --- | --- |
| `distance` | 显示几何中的每条边转换为保持该边长度的距离约束。 |
| `stitch` / `branchstitch` | 缝合/分支缝合距离约束，可将未拓扑连接的同几何体点缝合（如保持夹克闭合或防止口袋飘动）。 |
| `ptprim` | 点到图元最近位置的距离约束，由 ![Vellum Constraints](../../media/8d254ce581c523.svg) [Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html) 生成，`restvector` 存图元 UV。 |
| `bend` | 四点跨边弯曲约束，保持折角。 |
| `trianglebend` | 每对三角形（或隐含三角形）创建的弯曲约束，保持三角形间的初始二面角。 |
| `angle` | 三点弯曲/二面角约束（常用于 String）。 |
| `tetvolume` | 四面体体积约束。 |
| `pressure` | 封闭网格（按 `Define Pieces` 分块）存储原始体积并建立多点气压约束以维持体积。 |
| `attach` / `pin` | 将点固定到世界空间位置（`attach` 每子步更新，`pin` 按 `matchanimation` 更新）。 |
| `attachnormal` | 固定位置的同时固定方向（启用 Tangent Stiffness 时按 `restdir` 对齐目标法线）。 |
| `pinorient` | 钉固位置的同时钉固朝向。 |
| `bendtwist` | Hair 毛发扭转约束。 |
| `stretchshear` | Hair 毛发拉伸与剪切约束。 |
| `tetfiber` | 沿 `materialW` 方向的四面体纤维收缩约束。 |
| `triarap*` / `tetarap*` | 三角形 / 四面体上的 ARAP（尽量保持刚性）拉伸约束。 |
| `shapematch` | 依据点属性 `rest` 维持整体形状。 |

---

<a name="s-96da28845"></a>

## 三、布料、Pin 固定与气球气压实操

![Vellum 课程节点与核心流程总览](../../media/1f4f90ee4dbb3a.png)

*Vellum 核心节点与流程总览*

<a name="s-31070f440"></a>

### 1. Vellum 概述与传统 DOP 模拟

- `Pack` → `Color` → `Unpack` 可快速为整体几何体赋予统一颜色。
- Vellum 解算器可直接识别点速度属性 `v`。
- `Vellum Source` 支持设置为持续发射（Continuous）或单次输入（Emit Once）；多个 `Vellum Source` 可在 DOP Solver 中直接 `Merge`。
- 胶水约束用法参阅：[Vellum Glue](05B-2-拉伸、弯曲与约束分类.md#p-4f51de2b29)。
- `DOP Import Field` 常用配置：**DOP Network** 指定 `dopnet`，**DOP Node** 指定 `vellumobject`。

<a name="s-9605bf06e"></a>

### 2. Cloth Stretch 与 Bend 核心参数

- **Stiffness 缩放模式**：`No scaling`、`Scale by Attribute`、`Scale by value`、`Scale by both`。
- **Damping Ratio**：控制能量衰减波形震荡的振幅与频率。
- **Rest Angle Scale**：`0` 代表没有夹角，数值越大折叠夹角越小。
- **Rest Length Scale**：与 `Stiffness` 共同决定最终伸缩与充气表现（详见气球小节）。

<a name="p-bee6819915"></a>
<a name="s-8697853da"></a>

### 3. Cloth Drag 与 Pin 模式

- **Drag 与面法线**：Cloth 中的 `Normal Drag` 和 `Tangent Drag` 依赖面法线（垂直于面的方向），模拟前不可随意修改面法线。

<a name="p-55495f4059"></a>

- **Pin 模式与动画跟随属性区别**：
  - `Permanent` 模式对应设置 `@mass = 0`，`Stopped` 模式对应设置 `@stopped = 1`；两者开启 `Match Animation` 时，均使用**几何点属性** `i@gluetoanimation`（新版已统一使用 `gluetoanimation`，而非早期 `pintoanimation`）。
  - `Soft` 模式开启 `Match Animation` 时，使用**约束图元属性** `i@matchanimation`。

<a name="s-ec8d2d5e5"></a>

### 4. Pin to Target 详解

- **Compression Stiffness（压缩刚性）**：决定粒子受压时的硬度；默认不勾选代表硬度最大，`0` 代表硬度最小（粒子可以完全重叠）。
- **Stiffness Dropoff（刚度衰减阈值）**：
  - `Decreasing`：超出阈值后，`stiffness` 从设定值**变小**到 `Min Stiffness`（产生弹性缓冲感）；
  - `Increasing`：超出阈值后，`stiffness` 从 `Min Stiffness` **变大**到设定值（产生弹性拉紧感）。
- `Soft` 模式可正常与碰撞体进行交互；在 `Vellum Solver` → `Advanced` → `Target` 中可指定 Pin 的 Target 目标路径，并通过 `Pin to Target` → `Stretch` → `Velocity Blend` 控制速度混合。

<a name="s-cc238159f"></a>

### 5. Configure Balloon 气压与 Wrangle 属性映射

- `@type == "pressure"` 约束仅生成**一个 Primitive**（即仅有一根多点关联图元）。

<a name="p-aa06b47644"></a>

- `Rest Length Scale` 与 `Stiffness` 密切相关，实际充气效果约等于 `Rest Length Scale * Stiffness * @pressurescale`（几何点属性 `@pressurescale` 默认为 `1`，可在 DOP 中用 `POP Wrangle` 渐进控制局部充气效果）。

<a name="p-7fa69882ba"></a>

> [!TIP]
> **Wrangle 中 Point 与 Primitive 属性转移并非求平均，而是按索引一对一读取：**
> - **Run Over `Primitives` 读取 `@ptnum`**：共执行 `nprimitives()` 次，其中 `@ptnum` 取当前 Primitive 中 `vertexindex == 0` 那个顶点的点号；
> - **Run Over `Points` 读取 `@primnum`**：共执行 `npoints()` 次，其中 `@primnum` 取包含当前点的 `primnum` 最小的那个图元编号。
>
> `Run Over` 决定了遍历次数。当 `primnum` 与 `ptnum` 不一致时，应先明确两者的拓扑对应关系并显式转换数据，而非依赖隐式平均。

![Wrangle 中 Point 与 Primitive 属性映射关系图解](../../media/62e3b88d538c33.png)

*Wrangle 遍历模式下的 Point 与 Primitive 索引映射示意图*

<a name="s-a11323ded"></a>

### 6. Attach to Geometry 详解

- 参阅：[Vellum Attach to Geometry](05B-2-拉伸、弯曲与约束分类.md#p-80ca60a6f1)。
- `Target Geometry`：在 SOP 中默认连接第三端口；在 DOP 中需指定目标路径。
- 在 DOP 中使用时通常需开启 `Create Constraints = Each Frame`，否则作用等同于 SOP 静态创建一次。

<a name="s-c067a734c"></a>

### 7. 案例：充气欢乐小马

- 使用双重 `Pin (Soft)`：第一重基于脚底生成 Mask 驱动 Pin，第二重开启 `Breaking` 在碰撞后断开 Pin。
- 碰撞后激活 `Pressure` 充气，并将 `Gravity` 方向改为向上。

![Vellum 充气小马案例节点与约束流程](../../media/4056520b7df15b.png)

*Vellum 充气小马案例节点与约束流程*

---

<a name="p-cc55e58e0a"></a>
<a name="s-81d9c5ced"></a>

## 四、撒点方式、颗粒（Grain）与动态约束案例

本节汇总常用撒点（Scatter）策略、最近点吸附、SOP 驱动 DOP 动态约束、`Pyro Source Spread` 扩散机制以及 `Vellum Grain` 颗粒设置要点。

<a name="s-0667e8004"></a>

### 1. 常用撒点（Scatter）的 5 种方式

| 节点 / 方式 | 撒点位置 | 属性继承与 `@pscale` | 核心特点 |
| --- | --- | --- | --- |
| `Scatter` | 表面（或 `Polygon -> Fog -> Scatter` 内部不均匀撒点） | 继承输入属性，不自动生成 `@pscale` | 通用表面撒点首选。 |
| `Points from Volume` | 内部均匀撒点 | 不继承输入属性 | 规则体素网格采样。 |
| [Pyro Source](05A-5-Pyro源、栅格化与后处理.md#p-64b1dd4dcf) | 支持表面与体积撒点 | 自动生成 `@pscale` | 兼顾流体/烟火源初始化。 |
| [Vellum Configure Grain](#p-dd5f853362) | 内部颗粒填充 | 自动生成 `@pscale`、`@isgrain`、`@mass` | 内部集成 `Grain Source` 与粒子显示。 |
| `Grain Source` | 内部颗粒填充 | 自动生成 `@pscale` | 配合 Grain 解算专用，支持显性约束。 |

<a name="p-9a568ac7fd"></a>
<a name="p-92ee173d85"></a>

- **`Grain Source` 要点**：主要配合 [POP Grain](05-3-POP解算、体积平流与粒子属性.md#p-c335f8e1b2) 使用。`Point Separation` 为任意两点间的最小距离（直径），因此自动生成的 `@pscale` 为该值的一半；勾选 `Explicit Constraints` 可生成显性约束（默认多为隐性约束）。

<a name="s-5e6c4ef21"></a>

### 2. 案例：行走的气球小马（最近点查找）

撒点生成小球后，通过每个小球的最近点使用 [Attach to Geometry](05B-2-拉伸、弯曲与约束分类.md#p-80ca60a6f1) 绑定到表面再充气。其中**查找 Polygon A 距离 B 最近的点**步骤如下：

1. 使用 [For-Each](02-4-复制朝向、区域打包与循环.md#s-4b1bffa71) 遍历每一个小球。
2. 使用 `Mask from Geometry` 计算距离 B 表面的遮罩值。
3. 使用 `Attribute Promote`（参考[点与图元映射提示](#p-7fa69882ba)）把 `mask` 最大值提升到 `Detail` 层级。
4. 使用 `Attribute Wrangle` 比对 [point](01-3-参数引用、表达式与文件名.md#p-f2feb8b3d5) 的 `mask` 与 `Detail` 最大值，匹配则写入分组（配合 [Autobind Groups by Name](04-1-Wrangle、VOP与变量作用域.md#p-3826b07d03)）：

```c
if (f@mask == detail(0, "mask", 0)) {
    i@group_in = 1;
}
```

![气球小马最近点吸附案例流程](../../media/71e14fb480aa72.png)

*气球小马最近点查找与 Attach 案例流程*

<a name="s-0d1216a82"></a>

### 3. 案例：小球撞击组成文字与 SOP 控制 DOP 本质

- 参阅：[Properties](05B-2-拉伸、弯曲与约束分类.md#p-e28aabd9c4)。
- **实现思路**：使用 `Vellum Source` 发射球体后 Attach 到地面，再通过 `SOP Solver` 将 SOP 层的 `mask` 传递到 DOP 的约束图元上，动态放大 `pressure` 约束的 `Rest Length Scale`。
- **数据传递配置**：用 `SOP Solver` 把外部 SOP 信息传入当前 DOP 并修改 Vellum 约束时，必须将 `SOP Solver` 的 `Data Name` 改为 `ConstraintGeometry`（对比见[下节说明](#p-331e803b5d)）。

![Vellum 小球撞击文字与 SOP 控制 DOP 流程](../../media/1292d32e4d7518.png)

*Vellum 小球撞击组成文字与 SOP Solver 改写约束流程*

<a name="p-c7c732e280"></a>
<a name="s-84f31a1f9"></a>

### 4. Pyro Source Spread 属性生长机制

- **核心扩散循环**：有了温度（`temperature`），燃料就会燃烧（`burn`）；燃烧后又释放温度，周而复始向外生长：
  - `burn`：当前正在燃烧的部分；
  - `totalburn`：累计已经燃烧的部分；
  - `temperature`：温度属性；当冷却率设为 `0` 时，温度永远不会降低。

<a name="p-331e803b5d"></a>

- **`Object Merge` 与 `SOP Solver` 的职责边界**：
  - `Object Merge`：把其他位置的 SOP 信息传入**当前 SOP**；
  - `SOP Solver`：把其他位置的 SOP 信息传入**当前 DOP** 并参与帧间迭代（`Pyro Source Spread` 双击进入后默认就处在 `SOP Solver` 上下文中）。

<a name="p-278f0f69f0"></a>
<a name="s-fe626e04a"></a>

### 5. Vellum Grain 详解与应用

<a name="p-dd5f853362"></a>

- **`Vellum Configure Grain`**：在几何体上自动添加 `@isgrain` 和 `@mass` 属性，内部封装了 `Particle / Sprite` 显示节点与 [Grain Source](#p-9a568ac7fd) 节点；支持 `Vellum Pack` 与 `Vellum Unpack` 打包管理。

<a name="p-aa8c95ba8f"></a>

- **`Vellum Solver` → `Advanced` → `Grain Collisions`**：
  - **Assume Uniform Radius**：当颗粒的 `@pscale` 大小不一致时**需要取消勾选**。
  - **Repulsion Weight / Attraction Weight**：控制 Grain 之间的排斥力与吸引力系数，需与 `Vellum Configure Grain` 的 `Physical Attributes` 同名参数配合：无排斥力时颗粒会产生穿插，减小排斥或增大吸引力会呈现类似湿沙的粘连特性。
- **`Vellum Solver` → `Advanced` → `Motion`**：`Limit Acceleration in Velocity Update` 用于限制速度更新时的加速度，避免爆飞。

---

<a name="s-d7e236832"></a>

## 五、解算运行中修改约束

在求解前用 `Vellum Constraints` 建立约束。要让刚度、静止长度或断裂条件随时间变化，可在求解器内使用 `Vellum Constraint Properties` 选定约束组并逐步修改（或通过上文 `SOP Solver` 绑定 `ConstraintGeometry` 改写）。调试时检查 `Geometry` 与 `ConstraintGeometry` 两路数据，确认属性确实写入约束图元上；动态发射时先确认约束已经生成，再调整节点执行顺序。

---

<a name="s-358af8574"></a>

## 六、Vellum 官方文档索引

参考主页：[SideFX Vellum 文档](https://www.sidefx.com/docs/houdini/vellum/index.html)（基于位置动力学 PBD 的布料、毛发、颗粒、流体与软体解算体系）。

| 分类 | 文档链接 |
| --- | --- |
| 概览 | [Vellum 概览](https://www.sidefx.com/docs/houdini/vellum/overview.html) |
| 布料（Cloth） | [断裂与撕裂](https://www.sidefx.com/docs/houdini/vellum/breaking_tearing.html) · [裁片与垂坠](https://www.sidefx.com/docs/houdini/vellum/paneling_draping.html) · [布料模拟](https://www.sidefx.com/docs/houdini/vellum/clothsimulation.html) · [质量与厚度计算](https://www.sidefx.com/docs/houdini/vellum/mass_thickness.html) · [高低模工作流](https://www.sidefx.com/docs/houdini/vellum/lowreshighres.html) · [高速运动布料](https://www.sidefx.com/docs/houdini/vellum/quickmovingcloth.html) · [可下载布料预设](https://www.sidefx.com/docs/houdini/vellum/fabric.html) |
| 软体（Softbody） | [Vellum 软体](https://www.sidefx.com/docs/houdini/vellum/softbody.html) · [软体塑性形变](https://www.sidefx.com/docs/houdini/vellum/softbody_plasticity.html) |
| 流体（Fluid） | [流体搭建](https://www.sidefx.com/docs/houdini/vellum/fluidsetups.html) · [发射方式](https://www.sidefx.com/docs/houdini/vellum/fluidemission.html) · [发射方向](https://www.sidefx.com/docs/houdini/vellum/fluiddirection.html) · [流体排错](https://www.sidefx.com/docs/houdini/vellum/fluidtips.html) · [多相混合](https://www.sidefx.com/docs/houdini/vellum/fluidphases.html) · [流体与软体交互](https://www.sidefx.com/docs/houdini/vellum/fluidsoftbodies.html) · [流体网格化](https://www.sidefx.com/docs/houdini/vellum/fluidsurfacing.html) · [Vellum 流体 vs FLIP](https://www.sidefx.com/docs/houdini/vellum/vellumvsflip.html) |
| 约束（Constraints） | [缝合与滑动约束](https://www.sidefx.com/docs/houdini/vellum/slidingconstraints.html) · [塑性](https://www.sidefx.com/docs/houdini/vellum/plasticity.html) · [三角形与四面体 ARAP 拉伸](https://www.sidefx.com/docs/houdini/vellum/arap.html) · [动画气压约束](https://www.sidefx.com/docs/houdini/vellum/pressure.html) · [动态约束](https://www.sidefx.com/docs/houdini/vellum/dynamicconstraints.html) · [形状匹配 Shape Matching](https://www.sidefx.com/docs/houdini/vellum/shapematching.html) · [约束浏览器面板（Constraint Browser）](https://www.sidefx.com/docs/houdini/ref/panes/constraintbrowser.html) |
| 碰撞（Collisions） | [碰撞基础](https://www.sidefx.com/docs/houdini/vellum/collisions.html) · [修复初始穿插碰撞几何体](https://www.sidefx.com/docs/houdini/vellum/intersect.html) · [变化摩擦系数](https://www.sidefx.com/docs/houdini/vellum/varyingfriction.html) |
| 进阶（Advanced） | [64 位解算设置](https://www.sidefx.com/docs/houdini/vellum/64bit.html) · [Vellum 属性参考](https://www.sidefx.com/docs/houdini/vellum/vellumattributes.html) · [技巧与排错](https://www.sidefx.com/docs/houdini/vellum/vellumtips.html) |

返回主章：[Vellum解算器与全约束百科](../05B-Vellum解算器与全约束百科.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
