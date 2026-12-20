[DDC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01B-Houdini快捷键速查.md)

# 05B · Vellum 解算器与全约束深度百科

[XPBD 架构、三端口数据流与多输入工作流](#s-b7cf8151c) · [Vellum Solver 核心参数与 Advanced 生产级调优](#s-69d03f0e3) · [物理预处理四大基石（Mass / Thickness / Drag / Triangulation）](#s-c57121f15) · [19 种底层约束 s@type 全景图谱与预设映射](#s-d938d1d8e) · [核心形变约束深度解析（Stretch / Bend / Dropoff / Anisotropy / Plasticity）](#s-0d4a0ba54) · [固定、粘结与动态控制体系](#s-d714e8527) · [六大专用材质与多物理场体系](#s-588fa8ace) · [可视化诊断与后处理（Visualize & Post Process）](#s-2856e5605) · [Vellum 完整属性全典（属性与用途）](#s-80f78163c) · [高频 VEX 配方与 12 条生产级避坑铁律](#s-35755aa8f)

> [!NOTE]
> **本章定位**
> 本篇是 [DOP动力学框架与四大解算器](05-DOP动力学框架与四大解算器.md) 的 Vellum 深度专题扩展，系统整合 **Vellum（XPBD，扩展基于位置动力学）** 的全链路生产级体系：涵盖三端口工作流、Solver 与 Advanced 底层调优、Mass/Thickness/Drag/Triangulation 物理预处理、**19 种底层约束 `s@type` 全景表**、Stretch/Bend/Dropoff/Anisotropy/Plasticity、固定与四大粘结、动态控制与参考系、**Hair / 三大软体(ARAP) / Tet Fiber / Shape Match / Grain / Fluid** 六大材质体系、Visualize & Post Process 诊断，以及经 SideFX 官方文档核对的**完整属性全典、7 段高频 VEX 配方与 12 条避坑要点**。

---

<a name="s-b7cf8151c"></a>

## 一、XPBD 架构、三端口数据流与多输入工作流

**看图**　从约束节点一直追踪几何、约束与碰撞三条线。若变形突然消失，先查是否误把约束图元接成了布料。

| Vellum 接线 | 几何与约束分支 |
| :---: | :---: |
| ![Vellum 接线](../media/3ea531459bba10.png) | ![几何与约束分支](../media/f2c4d87f90cbf0.png) |

<a name="s-b9427f3e2"></a>

### 1. SOP 级现代流程 vs 传统 OBJ/DOP 流程
- **传统 OBJ/DOP 流程**（工具架预设生成）：在 `/obj` 建独立 `DOP Network` + 渲染对象 + 约束节点，需要在 SOP 与 DOP 之间频繁来回跳转。
- **现代 SOP 级流程（生产首选）**：将全部核心步骤收拢在同一个 Geometry SOP 内，核心三节点共享统一的**三端口数据流**（`Input/Output 1 = 模拟几何 Geo`、`2 = 约束几何 Constraints`、`3 = 碰撞几何 Collision`）：

```mermaid
flowchart LR
    GEO["上游几何体<br/>(建议 Remesh 均匀三角化)"] --> VC["Vellum Constraints SOP<br/>(生成点物理属性 + 约束 Prim)"]
    COL["碰撞几何体<br/>(任意上游接入第 3 端口)"] -->|"Stream 3"| VS
    VC -->|"Stream 1: 点粒子 Geo"| VS["Vellum Solver SOP<br/>(双击进 DOP 加 POP 力/动态约束)"]
    VC -->|"Stream 2: 约束 Prim"| VS
    VC -.->|"Stream 3 透传"| VS
    VS -->|"Stream 1 & 2"| VPP["Vellum Post Process SOP<br/>(Apply Welds / 细分 / Detangle / 挤厚)"]
```

- **端口职责分工**：
  - **Stream 1（模拟几何）**：属性主要存于 **Point** 层级，描述粒子行为（质量、厚度、摩擦、碰撞开关、速度等）；所有 **POP 属性与 POP 力场** 均适用。
  - **Stream 2（约束几何）**：属性主要存于 **Primitive** 层级，描述点之间的距离/角度/体积/附着牵制关系（由 SOP/DOP `Vellum Constraints` 生成，并非挂在 `Vellum Object` 上）。
  - **Stream 3（碰撞几何）**：仅提供碰撞参考，几乎不写额外属性，可在进入 Solver 前任意位置接入。

<a name="s-a989005f5"></a>

### 2. 两条底层要点与多输入处理 3 种范式
1. **点同面变要点**：约束几何与模拟几何**共用点集且点编号始终一致**，但**约束 Primitive 的编号和数量在模拟中会动态变化**（撕裂、动态加约束等；Fluid 开 `Spatial Sort Interval` 时点号也会重排，须预建 `i@id`）。因此切忌按固定 `@primnum` 索引约束，也切忌在 Prim Wrangle 中误把 `@ptnum` 当多点均值！
2. **DOP 内 POP 力场按对象隔离要点**：双击 `Vellum Solver SOP` 进入内部 DOP 后，若只让 `POP Wind` / `POP Force` 作用于某个模拟对象，必须在 SOP 上游为该对象打**点组（Point Group）**，再填入 POP 节点的 `Group` 栏。
3. **多模拟对象合并输入 3 种范式**：
   - **方式一（单流打组）**：先 `Merge` 所有模拟几何，再串多个 `Vellum Constraints`，靠各自 `Group` 指定对象。
   - **方式二（三流分别 Merge）**：各自配置完约束后，用 2~3 个 `Merge` 分别合并 Stream 1/2/3（教程常见，但易报属性不匹配的黄色警告）。
   - **方式三（`Vellum Pack → Merge → Vellum Unpack`，强烈推荐）**：每个对象配置完约束后各自过 `Vellum Pack` 打包成单流，再一个 `Merge` 汇总，最后 `Vellum Unpack` 拆回三端口送入 Solver——连线最干净且**零黄色警告**。

> [!TIP]
> **实用小技巧：给多片/多块整体赋统一颜色**
> 在 SOP 中对多片几何执行 `Pack → Color → Unpack`，可一次性按 Piece 整体赋统一颜色而不串色。

---

<a name="s-69d03f0e3"></a>

## 二、Vellum Solver 核心参数与 Advanced 生产级调优

<a name="s-f7a3d8d60"></a>

### 1. 迭代、时间与数值积分
$$\text{单帧总约束迭代次数} = \text{Substeps} \times \text{Constraint Iterations}$$

| 参数 | 所在面板 | 底层原理与调优规则 |
| :--- | :--- | :--- |
| **`Time Scale`** | Solver | 子弹时间缩放（`2` = 下落加倍快，`0.1` = 慢动作十分之一）。 |
| **`Substeps`** vs **`Global Substeps`** | Solver | `Substeps` 仅细分 Vellum 解算；`Global Substeps` 在整个 DOP 模拟级细分，**内存占用显著更高**。高速运动、骤变外力、强弹性、颗粒/流体必提 `Substeps`。 |
| **`Constraint Iterations`** | Solver | 每个子步内的约束迭代次数，使用 **Gauss-Seidel**（收敛快）。高分辨率网格或高刚度（如硬布/皮革）若显“发软拉长”，根因往往是**迭代不足未收敛**，需同步提高 `Constraint Iterations` 或 `Substeps`。 |
| **`Smoothing Iterations`** | Solver | 使用 **Jacobi** 方法（收敛慢但可均匀分散误差，默认 `10`）。当总约束迭代非常高时，同步适当提高该值消误差。 |
| **`Integration`** | Advanced | `First Order`（一阶，快，仅需 `pprevious`/`vprevious`）vs `Second Order`（二阶，能量守恒更佳，需前两帧 `plast`/`vlast`）。 |

<a name="s-7e66c87bd"></a>

### 2. Force、Friction、Collision 与 Simulation 模式
- **Force（力与风阻）**：
  - `Wind` 设定目标速度 `v@targetv`，粒子速度不断逼近该值但永不绝对等于它（`Wind = {0,0,0}` 即静止空气减速）；
  - **`Wind Drag`**（相对风速空气阻）决定逼近目标速度的快慢，并与点属性 `f@dragnormal` / `f@dragtangent` 相乘；
  - **`Velocity Damping`**（绝对世界速度阻尼）直接按比例衰减当前速度，最适合快速刹停骤烈抖动。
- **Friction（静/动摩擦矩阵相乘公式）**：
  - 最终静摩擦 = `Static Threshold × friction_A × friction_B`；最终动摩擦 = `Dynamic Scale × dynamicfriction_A × dynamicfriction_B`（两物体点属性为**相乘关系**：各设 `0.5` → 实际生效 `0.25`）。
  - `Enable External` / `Enable Self` 及地平面 `Ground Static/Dynamic Scale` 可分别开关与缩放。
- **Collision（碰撞与层冲击）**：
  - `Collision Passes`（主碰撞轮数）、`Post Collision Passes`（全部约束求解完、进下一帧前再补一轮碰撞修正）、`Polish Passes`（终轮精修）、**`Layer Shock`**（默认 `4`，放大下层布料碰撞有效质量，详见第三章）。
- **Simulation（模拟模式与缓存）**：
  - **`Quasistatic`（准静态）**：每帧重新取输入并向前滚 `Quasistatic Frames` 帧作为该帧输出（无帧间连贯性），配合 **`Clear Dynamics`**（清零速度与动态状态）是服装悬垂（Drape）衔接正式动态模拟的标准用法。
  - `Enable Automatic Resimulation`：开启后上游变动会自动使缓存失效并在回到起始帧时重算；关闭时须手动点 `Reset Simulation`。

<a name="s-e692d10d1"></a>

### 3. Advanced 面板 6 大生产级武器（高阶排坑核心）

<a name="s-538cc13f5"></a>

#### ① `Secondary Constraint Pass`（次级约束通道）— 两大黄金用法
- **提速高模软布（丝绸/棉布）**：拉伸约束每次迭代都必须解（防拉长），但软布弯曲约束昂贵且不需要极高刚度 → 将弯曲组（如 `bend`）隔离进次级通道并设 `Solve Frequency = 0.25`（每 4 次主约束解 1 次弯曲），**显著提速**（不适用于皮革/硬纸板等高抗弯材质）。
- **消除四面体 + 滑动缝合抖动**：滑动缝合频繁改变约束拓扑，迫使 Solver 重排求解顺序导致四面体抖动 → 设 `Constraint Group = @type=ptprim` 且 **`Solve Frequency = 1`** 隔离解算，保持同等刚度且**彻底消抖**！

<a name="s-bdd576f78"></a>

#### ② `Multi-Pass Solve`
- 开启 `Enable Multi-Pass`（配 `Maximum Passes`、`Disable Stretch Ratio`），当部分点被禁用碰撞捕获导致相邻自由点异常剧烈拉伸时，自动重跑子步化解拉扯。

<a name="s-9d7d0b26a"></a>

#### ③ `Motion` 安全阀与 3 种 `Sliding Method`
- **`Max Acceleration` / `Limit Acceleration`**（含 `Limit Acceleration in Velocity Update` / `Limit Displacement on Collision`）：限制非物理瞬间加速度尖峰（防高速角色把布扯爆）。
- **`Disable Broken Welds`**：焊缝刚断裂时相邻两点紧贴极易瞬间触发自碰撞炸飞；开启后去焊瞬间自动置 `i@disableself` 避爆（代价是局部短期允许轻微自穿）。
- **`Normalize Stress`**：按时间步归一化应力计算，确保**改动 `Substeps` 后断裂阈值依然稳定可预测**！
- **`Sliding Method`（Attach / Stitch 表面滑动寻点算法）**：

| 算法 | 速度 | 凹面处理 | 使用前提 |
| :--- | :---: | :---: | :--- |
| `Closest Point` | 最快 | 差（易直接跳过凹槽） | 平缓凸面 |
| `Traverse Polygons` | 较慢 | 好（沿相邻面逐面搜寻） | 含四边/多边面的凹形目标 |
| **`Traverse Triangles (optimized)`** | **极快** | **好** | **目标必须全为三角面**（先过 `Divide`） |

<a name="s-c0a2d4b81"></a>

#### ④ `Sleeping`（自动休眠）
- 速度低于 `Velocity Threshold` 持续 `Sleep Delay` 秒后自动将粒子置为 `i@stopped = 1`。

<a name="s-196c371bc"></a>

#### ⑤ `Grain Collisions` 与 `Fluids` 隐藏坑
- `Search Scale`：粒子寻邻缩放（提高可把零散颗粒抓进大结块）。
- **`Max Neighbors` 失效坑**：**仅在关闭 `OpenCL Neighbor Search` 时才生效！** 开启 OpenCL 时会忽略此上限并考虑搜索半径内全部邻居。
- `Assume Uniform Radius`：异尺寸粒子（`@pscale` 不一致）**务必取消勾选**，否则必出异常。
- `Attraction Weight`（全局默认 **`0`**，做湿沙结块**必须改非 `0`**）与 `Repulsion Weight`（全局默认 `1`），均与点属性**相乘**生效。
- **`Kernel Radius Scale`（流体安全窗）**：控制液滴聚合大小，**严控在 `3 ~ 5` 之间**（远低于 `3` 或高于 `5` 均极易不稳定，过高还会暴涨邻居内存）。
- **`Spatial Sort Interval`（流体提速红线）**：按帧间隔对粒子做内存空间重排，高粘稠流体显著提速，但**每次排序会打乱 `@ptnum`** → 模拟前**必须预先生成 `i@id`** 以便后期追踪/渲染！

<a name="s-98afbafed"></a>

#### ⑥ `OpenCL` 显存排坑
- **`OpenCL Graph Coloring`**：并行图着色对**四面体网格可能多占 10 倍内存/显存**！遇到四面体爆显存时第一时间关闭此项，改用串行着色为求解腾空间。

---

<a name="s-c57121f15"></a>

## 三、物理预处理四大基石（Mass / Thickness / Drag / Triangulation）

<a name="s-13c863c44"></a>

### 1. Mass（质量 4 模式对比）与 Layer 分层防穿插

| 模式 | 计算公式 / 原理 | 优点 | 致命陷阱 |
| :--- | :--- | :--- | :--- |
| `Unchanged` | 不修改上游 `f@mass` | 保留自定义属性 | 上游无 mass 时需注意默认值 |
| `Set Uniform` | 所有点赋同一常数 | 最简单 | **高分辨率点数越多总质量越重**，导致高模布料被重力严重拉长！ |
| `Calculate Uniform` | 按 `Define Pieces`（连通性或属性）算总面积 × `Density`，再**平均分给每个点** | 同面积不同均匀分辨率下总重一致 | **拓扑不均匀网格下**，点密集区聚集了过多点，导致质量偏重集中到密点区！ |
| **`Calculate Varying`** | 每点累积所属多边形面积份额 × `Density` | **最物理准确**，完美适应非均匀拓扑（密点区单点轻、疏点区单点重） | 极端悬殊面积比时可适当提 `Substeps` |

- **`Layer` 分层碰撞防穿插**：多层服装（内衣→衬衫→外套）与其死堆高成本碰撞迭代，不如用点属性 **`i@layer`** 配合 Solver `Layer Shock`（默认 `4`）——底层层号更小，在碰撞解算中获得等效 `4` 倍质量优势从而顶住外层，**且该缩放不影响重力、风力等正常动力学**！
  - **层级顺序**：`i@layer` **仅比较大小顺序，不看差值幅度**（layer 1 撞 layer 100 与 layer 1 撞 layer 2 触发相同的 `Layer Shock` 缩放倍率，而非指数放大）；多件衣服合并输入时，Constraints 面板只能写统一层号，须上游手动为各层赋不同 `i@layer`。

<a name="s-da07ae17c"></a>

### 2. Thickness（厚度 `f@pscale`）与 `overlap_self` 自我保护/回调机制
- 决定粒子半径、线粗细、布料碰撞厚度及 `Post Process` 挤出厚度；同样具备 4 模式，其中 `Calculate Uniform`（默认，保持布料平整）基于片段平均边长 × `Edge Length Scale`，`Calculate Varying` 基于单点相邻边均值 × `Edge Length Scale`。
- **`Edge Length Scale` 警戒线**：设为 `2` 时半径近似等于整条边长必然自交，**安全做法是不超过 `1`**。
- **`f@overlap_self` / `f@overlap_external` 自我保护与回调机理**：
  - 默认值 `10000`；若首帧点间距小于 `pscale` 之和，Vellum 会自动用 `overlap_*` 扣减实际有效厚度（$\text{有效半径} = \text{pscale} - \text{overlap}$），**防止首帧自交爆炸**（在厚度可视化中显示为**青色**而非绿色）。
  - **隐藏抖动坑**：当折叠处展开、点间距变大后，Vellum 会自动逐步减小 `overlap_self` 试图**回调**到设定的 `pscale`——若原始 `pscale` 设得过大，回调膨胀力会与拉伸约束反复打架，引发剧烈抖动并拖慢碰撞速度！

<a name="s-26a8c966d"></a>

### 3. Drag（法向与切向空气阻力）
- 结合全局 `Wind` (`targetv`) 与 `Wind Drag`，Constraints 提供各向异性方向缩放：
  - **`Normal Drag`（`f@dragnormal`，默认 `10`）**：垂直于布面（或垂直于毛发）方向的风阻乘数。
  - **`Tangent Drag`（`f@dragtangent`，默认 `0.1`）**：沿布面切向（或沿毛发方向）的风阻乘数。
- 实测默认值 `10 / 0.1` 最符合现实旗帜受力（迎风面吃风、顺风面顺滑切过）；注意布料面法线由几何决定，不建议人工破坏。

<a name="s-17c562983"></a>

### 4. Triangulation（内置三角化 3 模式）
Vellum 拉伸/弯曲约束均基于三角网格（布料网格优先上游 **`Remesh`** 均匀三角化保证各向同性折叠）。输入四边面时节点内置 `Triangulation` 提供 3 种切分：
- `None`：不切分，两条对角线方向均无法保持形态（极易菱形斜塌）。
- `Regular`：同向斜切，仅单一对角线方向能抗剪，另一方向仍软塌。
- **`Alternating`（强烈推荐）**：交错扭转对角切分，**任意对角线方向受力均匀**。

> [!TIP]
> **加密布料后重新看碰撞厚度**
> 对比边长、点半径、质量分布与初始穿插。静止输入就挤在一起时，先修间距或厚度。快速运动才漏碰时，再提高子步并检查碰撞几何的帧间变化。

> [Vellum 求解、质量与后处理](topics/05B-1-Vellum求解、质量与后处理.md) · [软体、毛发、气球与颗粒](topics/05B-4-软体、毛发、气球与颗粒.md)

---

<a name="s-d938d1d8e"></a>

## 四、19 种底层约束 `s@type` 全景图谱与预设映射

<a name="s-08a3982b1"></a>

### 1. 底层基础约束 `s@type` 完整参考表
> **常见概念**：Cloth 节点下默认生成的 Prim **Group 名** 是 `stretch` / `bend`，而底层约束 **`s@type` 属性值** 实际为 **`distance`**（或 `triarap*`）与 **`bend`**，切忌混淆！

通用 Prim 属性：`s@constraint_tag`（创建节点名）、`s@type`、`f@stiffness`、`f@dampingratio`、`f@restlength`（静止长度/角度/体积）、`f@restlengthorig`（原始备份，方便动画缩放）。

| 分类 | `s@type` | 拓扑点构成 | `f@restlength` 含义 | `p@restvector` 含义 | 专有核心属性与作用 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **拉伸/粘结** | `distance` | 2 点 | 两点静止距离 | — | 基础边距离约束（Cloth/String/Struts） |
| | `stitch` | 2 点 | 两点静止距离 | — | `distance` 的语义别名（Stitch 点对点 / Glue） |
| | `branchstitch` | 2 点 | `0` | — | Hair 自动拆分分支焊缝（极高刚度），配点属性 `i@branchweld` |
| | `ptprim` | 3/4/5 点 | 点到面位置距离 | 面上参数化 UV（前 2 分量） | 点到线段(3)/三角(4)/四边(5)的缝合约束（Stitch 开最近位置） |
| | `attach` | 1 点 | 点到目标距离 | 目标世界坐标（w=1） | 每子步从 `s@target_path`+`i@target_pt`/`i@target_prim`/`v@target_uv` 更新 |
| | `attachnormal` | 1 点 | — | 目标世界坐标（w=1） | Attach 启 `Tangent Stiffness` 生成；靠 `v@restdir` 对齐表面法/切向 |
| | `pin` | 1 点 | `0` | 目标世界坐标（w=1） | Soft Pin；靠 Prim 属性 `i@matchanimation` 决定是否跟动画 |
| **弯曲/方向** | `bend` | 4 点 | 共享边二面角(度) | — | 两个共享边三角形组成的抗弯约束（Cloth/Weld） |
| | `trianglebend` | 3 点 | 中点到质心距离 | — | 三点线弯曲约束 |
| | `angle` | 3 点 | 中间点夹角(度) | — | String 绳线抗弯约束（无扭转） |
| | `pinorient` | 1 点 | — | 目标静止四元数 | Soft Orientation Pin，锁定点朝向 `p@orient` |
| **毛发** | `stretchshear` | 2 点 | 两点静止距离 | — | Hair 距离+弯曲复合约束，依赖点属性 `p@orient` |
| | `bendtwist` | 2 点 | — | 初始相对扭转四元数 | Hair 扭转约束，依赖点属性 `p@orient` |
| **体积/连续体** | `pressure` | 全片多点(1 Prim) | 片总体积之和 | — | Balloon 保全局体积；点上存 `f@volume`/`i[]@volumepts`/`v@pressuregradient` |
| | `tetvolume` | 4 点 | 四面体体积 | — | 单独保持单个四面体体积防塌陷 |
| | `triarap*` | 3 点 | 三角形面积 | 三角形静止形状编码 | Triangle Stretch 变形模型（`triarap`/`triarapnl`/`triarapnorm`） |
| | `tetarap*` | 4 点 | 四面体体积 | — | Tetrahedral Stretch（`tetarap*`，保体积加 `vol` 后缀），存 `3@restmatrix` |
| | `tetfiber` | 4 点 | 四面体体积 | 由 `materialW` 算出 | 沿点属性 `v@materialW` 局部方向压缩四面体（`tetfiber`/`tetfibernorm`） |
| **刚体** | `shapematch` | 片所有点 | — | — | 保持约束几何点属性 **`v@rest`** 原始形状（Vellum 刚体） |

<a name="s-cc50b0a95"></a>

### 2. 17 种 Vellum Constraints 预设 → 底层 `s@type` 速查
- **材质配置类（`Vellum Configure *`，自动配置 Mass/Thickness 等点属性）**：
  - `Cloth` → `distance`（或 `triarap*`）+ `bend`
  - `Hair` → `stretchshear` + `bendtwist`（分支处加 `branchstitch`）
  - `String` → `distance` + `angle`
  - `Balloon` → `Cloth` + `pressure`
  - `Strut Softbody` → `Cloth` + 内部射线 `distance`
  - `Tetrahedral Softbody` → `Tet Conform` + `tetarapnormvol`（可选独立 `tetvolume`）
  - `Shape Match` → `shapematch`
- **基础/辅助约束类（通常保持 Mass/Thickness 为 `Unchanged`）**：
  - `Distance Along Edges` → `distance`；`Bend Across Triangles` → `bend`；`Triangle Stretch` → `triarap*`；`Tetrahedral Stretch` → `tetarap*`；`Tetrahedral Volume` → `tetvolume`；`Tetrahedral Fiber` → `tetfiber*`；`Pressure` → `pressure`；`Pin to Target` → `pin` / `pinorient`（仅 Soft 生成）；`Attach to Geometry` → `attach`（+`attachnormal`）；`Stitch Points` → `stitch` / `ptprim`；`Glue` → `stitch`；`Weld Points` → 写 `i@weld`（+可选 `bend`）。

---

<a name="s-0d4a0ba54"></a>

## 五、核心形变约束深度解析（Stretch / Bend / Dropoff / Anisotropy / Plasticity）

<a name="s-b487866cb"></a>

### 1. Stretch（拉伸约束）与 `Cloth` vs `Distance Along Edges` 选型
- **两种 Stretch 模式与材质选型**：
  - **`Distance Along Edges`**（默认）：按边建弹簧，支持 `Enable Warp/Weft` 各向异性。**实战选型**：模拟**丝绸/极软薄纱**（几乎无抗弯硬度）时，直接用 `Distance Along Edges` 替代 `Cloth` 省去昂贵的 Bend 计算，效果更飘逸且大幅提速；而**纸张/皮革/薄金属板**则必须用带 Bend 的 `Cloth`！
  - **`Triangle Stretch`**（`triarap*`）：以整个三角形为单位抗拉压，高分辨率布料**收敛更快、表面更平滑**，但**不支持 `Enable Warp/Weft`**。
- **关键参数机理**：
  - **`Stiffness`**（`0 .. 1e10`）：支持 4 种缩放模式（`No Scaling` / `Scale by Attribute` / `Scale by Value` / `Scale by Both`），注意 **`Scale by Attribute` / `Scale by Value` 是指数映射**（`0..1` 默认读 `stretch`/`bend` 或自定义如 `f@stretchstiffness`）。
  - **`Damping Ratio`**（`0 .. 1`）：释放动能抑震荡；**收敛红线：高于 `0.1` 会显著阻止 XPBD 约束迭代收敛（布料变“橡皮泥”拉不断回不弹），严禁 `>= 1`！**
  - **`Rest Length Scale`**：面板无“按属性缩放”按钮，但可直接在上游 Constraints 与 Solver 之间用 Prim Wrangle 改写约束几何上的 **`f@restlength`** 实现逐面差异化缩胀！
  - **`Compression Stiffness`**（官方拼写 **`f@compressionstiffness`**，非 `compressstiffness`）：专门分担压缩方向抗力。**不勾选**=拉压共用 `Stiffness`；设为 **`0`**=无任何抗压能力，布料被压扁时**不起褶皱**（靠 `pscale` 自碰兜底）；提高该值 + **足够迭代数**可得到极细腻丰富的手臂弯曲褶皱（过高则像充气膨胀）。

<a name="s-2eeb0947e"></a>

### 2. Bend（弯曲约束）
- 四点二面角约束（两共边三角面）。**分辨率-刚度-迭代强耦合**：因为测的是相邻三角夹角，分辨率翻倍后相同曲率分摊到更多边上，必须同步提高 `Constraint Iterations` 或 `Substeps` 才能维持相同硬度。
- **`Rest Angle Scale`**：`0` = 目标变成完全平面（抚平皱布）；`0.5` = 保留一半初始折角；`1` = 保持原状；**`> 1`** = 角度更尖锐（可做卷尺自卷、折纸、干枯卷叶）。

<a name="s-78bd3a979"></a>

### 3. `Stiffness Dropoff`（刚度非线性衰变 · Stretch & Bend 通用）
由 `f@stiffnessdropoff`（Stretch 单位为米，Bend 单位为度）与 `f@stiffnessdropoffmin` 驱动，有效刚度写入 `f@stiffnessscaled`：
- **`Decreasing`（`stiffnessdropoff < 0`，遇强则弱）**：静止状态满刚度，偏离超过阈值后降至 `Min Stiffness`（默认 `0`）。
  - **用途**：Bend 下造尖锐崩塌折痕（纸壳/金属弯折）；Stretch/Glue 下造“断裂前先拉丝软化”效果，而非生硬脆断。
- **`Increasing`（`stiffnessdropoff > 0`，遇强则强）**：静止状态为 `Min Stiffness`（软），偏离达到阈值时升至满刚度（硬），像弯尺子越弯回弹越狠。
  - **用途**：布料微加 `Increasing` 可产生更丰富的自然小褶皱而不显僵硬；**Q 弹动感配方**：Bend 设 `Increasing` + `Stiffness Dropoff = 90°`，拉伸可加适度 `Min Stiffness` 防止自由区过度下垂。

<a name="s-27c8426e5"></a>

### 4. `Anisotropy`（经纬剪切各向异性 · 仅 `Distance Along Edges`）
需预先在点层级准备二维映射属性 **`v@materialuv`**（`Planar Patch` SOP 自动生成，或从 UV 拷贝）：
- **`Warp Scale`（经向）**：缩放平行于 **V 轴（纵向）** 的边刚度。
- **`Weft Scale`（纬向）**：缩放平行于 **U 轴（横向）** 的边刚度。
- **`Shear Scale`（剪切向）**：缩放 **对角线方向** 边刚度（决定斜拉变形量）。
- **创意玩法**：局部旋转或扰动 `v@materialuv` 坐标映射，即可在同一块布料上无缝做出局部紧绷/局部松弛的织物纹路差异。

<a name="s-b8d9dff17"></a>

### 5. `Plasticity`（塑性变形与硬化 · Stretch & Bend 通用）
超过变形阈值后，Solver 逐步改写 `f@restlength` 让物体“记住”新形状，累计量记录在 `f@plasticflow`：
- **`Threshold`（`f@plasticthreshold`）**：Stretch 勾选 `Ratio of Current Rest Length` 时底层存为**负数**（如 `-0.1` 表示偏离当前 `restlength` 超过 10% 触发塑性）。
- **`Rate`（`f@plasticrate`）**：变形吸收速率；**设为 `0` 是禁用塑性的最快捷方式**。
- **`Hardening`（`f@plastichardening`）**：触发塑性时按 `Rate` 同步缩放刚度：
  - `> 1`：**加工硬化**（变形处越变越硬以维持折痕）；
  - `< 1`：**加工软化**（变形处越拉越软，用于拉面、熔融热玻璃、拉丝芝士；`= 0` 瞬间归零变自由铰链）。
  - **生产级锁折痕技巧**：若固定设 `Hardening > 1`，碰撞物体上推布料时就会提前硬化阻碍起皱 → 在 DOP 内用 `Vellum Constraint Property` **仅在碰撞撤回/下落阶段动态开启 `Hardening > 1`**，即可把压出的折痕死死锁住！

---

<a name="s-d714e8527"></a>

## 六、固定、粘结与动态控制体系

<a name="s-e7101998d"></a>

### 1. `Pin To Animation` / `Pin To Target` 完整属性矩阵
**Pin 并非都生成约束 Prim**——只有 `Soft` 模式真正生成 `pin`/`pinorient` 约束，`Permanent` 和 `Stopped` 仅通过修改模拟几何点属性实现硬锁定，且 **`i@pintoanimation` 与 `i@gluetoanimation` 并存、各司其职（非新旧替代关系）**：

| `Pin Type` | `Orientation Pin Type` | 修改的模拟几何点属性 | 勾选 `Match Animation` 后写入的属性 | 能否释放 / 与碰撞交互 |
| :--- | :--- | :--- | :--- | :--- |
| **`Permanent`** | `None` | `f@mass = 0` | 点：**`i@pintoanimation = 1`**（仅位置） | **不可释放**（原 mass 丢失） |
| **`Permanent`** | `Same as Position` | `f@mass = 0` | 点：**`i@gluetoanimation = 1`**（位置+方向） | **不可释放** |
| **`Stopped`** | `None` | `i@stopped = 1`（禁移可旋） | 点：**`i@pintoanimation = 1`**（仅位置） | DOP 置 `i@stopped = 0` 随时释放 |
| **`Stopped`** | `Same as Position` | 有 `p@orient`/Hair 时 **`i@stopped = 3`**（禁移+禁旋） | 点：**`i@gluetoanimation = 1`**（位置+方向） | DOP 置 `i@stopped = 0` 随时释放 |
| **`Soft`** | `None` / `Soft` | 无（生成 Prim 约束 `pin` / `pinorient`） | 约束 Prim：**`i@matchanimation = 1`** | **可与碰撞体交互**、可设断裂/软硬 |

- **Soft Pin 参数共串坑与 3 种解耦法**：在 `Cloth` 预设内直接开的 Soft Pin 会与 Cloth 共用 Stretch/Bend 的刚度、阻尼甚至塑性！解耦方法：① 单独串联一个 `Vellum Constraints (Pin To Target)` 节点（**最干净推荐**）；② 下游接 `Vellum Constraint Property SOP`（静态）；③ DOP 内接 `Vellum Constraint Property DOP`（动态，用 `@type=pin` 过滤；注意未覆写的塑性等参数仍可能残留共串）。
- **`Velocity Blend`（Soft Pin 专属）**：将目标动画的点速度 `v@v` 按比例（默认 `0.1`）混入模拟点，即使拉伸刚度很低也能顺滑跟动（常用于衣袖跟随快速挥动的手臂抑制甩飞）。
- **重定向 Pin 目标几何**：SOP 在 `Vellum Solver → Advanced → Target Path` 覆盖；DOP 在 `Vellum Source → Target Path` 覆盖。

<a name="s-0cf2fe0ff"></a>

### 2. 四大粘结约束终极对比（Attach / Stitch / Glue / Weld）

| 约束预设 | 粘结对象 | 底层 `s@type` | 核心特性与独有神器 | 关键避坑 |
| :--- | :--- | :--- | :--- | :--- |
| **`Attach To Geometry`** | 模拟体 → **外部碰撞体**（Input3 / DOP `Target Path`） | `attach` (+`attachnormal`) | 1. 关 `Constrain to Closest Point` 按**点号一一匹配**；<br>2. 开 `Use Closest Location on Primitive` 可配 `Sliding Rate` 沿面滑动（目标组必选 `Primitives`/`Edges`）；<br>3. **`Tangent Stiffness`** 生成 `attachnormal`+`v@restdir`，消除有间距附着时的拖拽滞后且不改初始位置！<br>4. `Attach Frame` 锁捕捉帧 | DOP 内无第 3 端口须手动填 `Target Path`；动态粘附须改 **`Create Constraints = Each Frame`** 并勾 **`Keep Unique within Output Group`** 防约束无限累加！ |
| **`Stitch Points`** | 同模拟流内 **两块独立模拟体**（如口袋缝衣服） | 搜点：`stitch`<br>搜面：`ptprim` | 支持 `Sliding Rate` 沿另一块模拟体表面滑动；可按组显式指定源与目标 | **接缝永不会绝对重合**（总有微缝），要无缝一体必须改用 `Weld`；滑动 `ptprim` 连四面体时记得放进 Secondary Pass 消抖 |
| **`Glue`** | 同模拟流内 **多块非连续碎片** | `stitch`（仅点对点） | 按连通性或 **`i@cluster`**（同簇不同片互粘，跨簇不粘，`-1` 不粘）基于距离范围自动建胶；支持 `Detach Point Chance` 随机脱胶 | `Search Preference = Farthest` 时须调大 `Max Search Points`（搜索结果由近到远返回）；注：老版本 HDA 内 `Detach Object Chance` 未连线到内部 `add_glue_constraints1/Detach Chance`，优先用 `Detach Point Chance` |
| **`Weld Points`** | 同模拟流内 **未融合的重合边界点**（撕裂布料/碎块） | 模拟点写 **`i@weld`** + 可选焊缝 `bend` | 逻辑上合二为一（`-1` 或自身=未焊，否则存目标 `@ptnum`；**若存在 `@id` 属性则存 `@id`**）；`Add Bend across Welds` + `Copy Neighboring Stiffness` 自动匹配周围抗弯硬度 | 切碎前切忌把点真 `Fuse` 成单点（否则失可撕裂焊缝），若存在浮点微差焊不上可调大阈值或 `Snap` 对齐；无重合点时须指定 `Target Group`；模拟后必在 `Post Process` 勾 **`Apply Welds`**（等效 `Fuse`）消平滑法线断痕；撕裂防炸飞在 Solver 勾 **`Disable Broken Welds`** |

<a name="s-70ecdf8cf"></a>

### 3. 动态约束、打破约束与 `Rest Blend`
- **动态修改约束（`Dynamic Constraint`）**：
  - `Vellum Solver` 仅在第 1 帧读取 SOP 约束属性，**SOP 上 K 帧无效**。
  - DOP 内接 **`Vellum Constraint Property DOP`**（接 Force / Pre-Solve / Post-Solve 口，默认 `Bindings → Geometry = ConstraintGeometry`，脚本栏运行的是 **VEXpression**，并非 Python）：勾选属性即声明为局部变量（代码内**直接写 `stiffness *= 0.5;` 无需 `@`**）。
  - 若需用 **`SOP Solver`** 从外部 SOP 实时同步属性给约束，必须把 `SOP Solver` 的 `Data Name` 改为 **`ConstraintGeometry`**。
- **打破约束（`Break Constraints`）**：
  - **主动删除**：DOP `Vellum Constraint Property` 勾选 `Remove`（底层调 `removeprim()`）。
  - **被动阈值断裂**：设置 `f@breakthreshold`（**`< 0` 表示永不断裂**）+ `s@breaktype`（5 模式：`stretchstress` / `bendstress` / `stretchdistance` / `stretchratio` / `bendangle`）。
  - **两大注意事项**：① **属性层级区分**：普通约束的 `breakthreshold`/`breaktype` 在**约束 Prim 上**，而焊缝（`weld`/`branchweld`）的断裂阈值属性在**模拟几何 Point 上**！② **单 Prim 线条无法被打破**，做绳索/蛛丝断裂前必须把线切分成 `>= 2` 个 Prim！
  - 解算内部短暂产生 `i@group_broken` 随即删除，常规子步后不可见。
- **静态混合（`Rest Blend` — Vellum 的 Guide 引导器）**：
  - **SOP 版**（读第 4 端口）：仅首帧一次性混合静止值（如 `Blend = 0.5` 即最终停在 50% 充气/变形目标）。
  - **DOP 版**（可串联在特定 `Vellum Source` 下只影响该源）：每帧累积混合；`Source = Simulation Geometry` 实现类塑性自记忆，`Source = SOP` 引导软体/布料朝外部目标动画形态蠕动/剥皮/变身。
  - **`Mode` 区分**：`Blend` 按比率逼近（低值可做突发变形的平滑滞后缓冲）；`Distance` 按最大绝对变化量推进——**注意 Stretch 单位是米、Bend 单位是度**，用 `Distance` 模式时**必须拆成两个 `Vellum Rest Blend` 节点**分别按 `Constraint Group` 处理！
  - **硬前提**：目标几何的**拓扑结构与图元类型（Polygon vs Tet）必须与模拟几何完全一致**，且需足够 `Stiffness` 与 `Constraint Iterations` 抗衡重力。

<a name="s-54d7907da"></a>

### 4. `Vellum Reference Frame`（高速载体布料救星）
专治超人披风、高速舞者裙摆、飞车旗帜因载体剧烈加减速或甩转产生的非物理撕扯：
- **底层机制**：从第 3 输入端提取载体的**刚体运动**（不含点级形变）存于内部 `REFVEL` Null，并在模拟点写 `s@refframe_path`、`f@refframe_vmix` 等属性，每步按比例把载体速度混入模拟，使布料“忽略”载体的极端加速度。
- **核心参数精确分工**：
  - **`Velocity Compensation`**（`f@refframe_vmix`）：把参考速度附加到 **`v@v`**，**主要遏制加速动能拉扯**（越高越贴近刚体运动、自主摆动越少）。
  - **`Drag Compensation`**：把参考速度附加到空气阻力的 **`v@targetv`**，**主要遏制减速/高速飞行时的空气风阻抬升**（效果比速度补偿更柔和）。
  - **`Accel Threshold`**（缩放属性 `deltavthreshold`）：仅当载体加速度超过该阈值时才启用速度补偿——保留小动作自然飘动，只过滤极端瞬变！
  - **`Velocity Accuracy` vs `Compute Angular Velocity`**：
    - `First Order`：支持勾选 **`Compute Angular Velocity`**（预测旋转并抵消急转离心扭曲）。
    - `Second Order`：对齐 Solver 二阶积分更柔和，但碰撞时可能不连续，且**自动隐藏/不支持角速度计算**！
  - **三条必守红线**：① **`Substeps` 必须链接匹配 `Vellum Solver` 的 `Substeps`**；② `Start Frame` 对齐解算起始帧；③ 除非参考动画已带精确子帧采样，否则**务必保持开启 `Interpolate Frames`**，防止子帧阶跃抖动！

> [!TIP]
> **断裂后约束编号会变**
> 模拟几何和约束几何之间需要保持点的对应关系。新增或断裂会改变约束图元的数量及编号。需要在解算中调参时，优先用约束类型、组或稳定标识定位，再检查作用帧。

> [拉伸、弯曲与约束分类](topics/05B-2-拉伸、弯曲与约束分类.md) · [附着、焊接与动态约束](topics/05B-3-附着、焊接与动态约束.md) · [Vellum 属性表与课程笔记](topics/05B-5-Vellum属性表与课程笔记.md) · [工程索引](工程与缓存索引.md)

---

<a name="s-588fa8ace"></a>

## 七、六大专用材质与多物理场体系

<a name="s-923ce86e8"></a>

### 1. 毛发与毛线（`Hair` & `String`）
- **`Hair`**：生成 `stretchshear`（距离+弯曲）+ `bendtwist`（扭转）+ `branchstitch`（分支自动拆点并写 `i@branchweld`），依赖点属性 **`p@orient`**（以及旋转惯量 `f@inertia`，设为 `0` 禁止旋转）。
  - **动画毛发必坑**：必须勾选 **`Compute Missing Orientation`** 并设 `Rest Orientation Frame = 起始帧`；若关闭，虽仍生成 `p@orient` 但会丢失载体动态旋转信息导致毛发无法正确跟随！
  - **根部固定**：设 `Pin Type = Stopped` + `Orientation Pin Type = Same as Position` 会自动写 `i@stopped = 3`（同时锁位移和旋转）。
- **`String`**：生成 `distance` + `angle`（三点夹角），**无扭转控制**，更轻量，适合毛线、软绳。
- **`Max Branch Angle`（绳网/双截棍技巧）**：夹角大于阈值的分支不生成弯曲约束。注意 **Hair 以 Prim 为基本分支单元**——将一条多段线按需拆成多个 Prim，把 `Max Branch Angle` 设为负微值（如 `-0.00001`）配合高刚度，即可让每段 Prim 内部笔直刚硬而段间自由弯折（双截棍/链条效果）。

<a name="s-7790181c8"></a>

### 2. 三大软体终极选型矩阵（`Balloon` vs `Strut` vs `Tetrahedral`）

| 软体类型 | 节点组成 | 体积保持方式 | 典型物理表现 | 最佳应用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`Balloon`（气球）** | Cloth + `pressure`（单 Prim 多点约束） | **全局体积守恒**（按 `Define Pieces` 独立，片间不互通） | 挤一端另一端必鼓起；外层 Cloth 与内层 Pressure 互相对抗 | 气球、水球、充气玩偶、充气文字 |
| **`Strut Softbody`（支撑软体）** | Cloth + 内部法线射线 `distance` 支柱 | **不保体积**（类似内部插满弹簧牙签） | 压扁一端另一端不鼓；计算极快轻量 | 海绵、泡沫、快速卡通软体、配合塑性做碾压 |
| **`Tetrahedral Softbody`（四面体软体）** | `Tet Conform` + `tetarapnormvol` | **局部微元体积守恒**（每个四面体独立保体积） | 真实生物肉感、果冻弹动、抗局部塌陷 | 角色肌肉/脂肪、章鱼、软糖、擀面团 |

- **`Balloon` 实战细节**：
  - 有效充气力度：$\text{有效膨胀力} \propto \text{restlengthscale} \times \text{stiffness} \times \text{@pressurescale}$；可在 DOP 用 `POP Wrangle` 动态动画点属性 **`f@pressurescale`** 实现局部渐进充气（注意：无 Pin 气球若单侧 `pressurescale` 接近 `0`，易因受力不均单向喷射乱飞）；
  - 爆炸飞散可直接借用系统算好的 **`v@pressuregradient`**（最大体积增益向外矢量）给碎片加初速度！
- **`Strut Softbody` 实战细节与 5 套常用参数配方**：
  - 必调 `Direction Jitter`（单方向最多建 1 条支柱，必须抖动才能建多条并去对称）、勾 `Test Normals`（剔除落回表面的无效支柱）、`Ray Offset` 防自交；
  - 常用配方：① **高密度橡胶**：`Constraints Per Point = 100`, `Stiffness = 1e10`；② **膨胀**：`Jitter = 2`, `Per Point = 10`, `Stiffness = 10`, `Rest Length Scale = 1.5`；③ **蓬松**：同上 + `Max Strut Length = 0.6`；④ **快速紧缩**：`Rest Length Scale = 0.5`；⑤ **呼吸充放气**：DOP 动态改 `Rest Length Scale`。
- **`Tetrahedral Softbody` 实战规范与 ARAP 能量模型选型**：
  - **标准管线**：`Remesh` 均匀三角化（防止四面体尺寸悬殊影响刚度与速度）→ `Tet Conform`（调 `Max Tet Scale` 控内部均匀密度）→ `Vellum Constraints (Tetrahedral Stretch)` → Solver → **`Convert Tets` + `Point Deform`** 驱动原始高模还原拓扑！
  - `Preserve Volume` 默认高内刚度打包进 `tetarapnormvol`；若因刚度过高失稳，可关闭它并串联独立的 `Tetrahedral Volume` 约束精细调参（略降性能）。
  - **三种 ARAP 能量模型选型要点**（通用于 `Triangle Stretch` / `Tet Stretch` / `Tet Fiber`）：
    - **`Non-Linear ARAP`**：低刚度、高拉伸（肌肉、软组织、有机体）表现最佳；
    - **`Linear ARAP`**：高刚度、低拉伸（硬固体、硬布）最佳，且提供**最可预测的断裂拉伸应力**；
    - **`Scale-Invariant ARAP`**：计入三角面积/四面体体积实现跨尺度刚度一致，**绝大多数材质的默认首选**。

<a name="s-579bf07a8"></a>

### 3. `Tetrahedral Fiber`（肌肉纤维收缩）
- 沿模拟几何点属性 **`v@materialW`** 指定的局部矢量压缩四面体（若不存在则默认沿 **Z 轴** 收缩）。
- **生物蠕动配方**：沿曲线/模型切线计算 `v@materialW`，制作跑马灯式动态 `mask`，在 DOP 内动态驱动 Fiber `Stiffness` 即可实现逼真的蚯蚓/肌肉波浪蠕动。

<a name="s-050f5d641"></a>

### 4. `Shape Match`（Vellum 刚体与刚性曲线）
- 创建 `shapematch` 约束，在约束几何点上存 `v@rest` 记录刚体原形；`Mass` 与 `Thickness` 推荐设 **`Calculate Uniform`**。
- **高性价比保刚技巧**：与其暴力堆高 `Substeps`/`Constraint Iterations`，不如先用 **`Remesh`** 均匀重拓扑（用边组 **`Hard Edges Group`** 保住锐利轮廓）生成更强壮的形状匹配网络，解算后再用 `Vellum Transform Pieces` / `Point Deform` 把运动回传给原始高模！该约束亦支持曲线。

<a name="s-b7602539b"></a>

### 5. `Grain`（颗粒 / 沙粒 / 雪块 / 颗粒刚体）
- **5 种撒点节点横评**：

| 节点 | 撒点范围 | 继承原属性 | 核心特性 |
| :--- | :--- | :---: | :--- |
| `Scatter` | 表面（或 Polygon→Fog→Scatter 不均匀体撒） | 是 | 最灵活，需注意防重叠 |
| `Points from Volume` | 体均匀 | 否 | 选 **`Point Configuration = Tetrahedral`** 完美兼顾不规整排列与无穿插！ |
| `Pyro Source` | 表面 / 体 | 表面继承/体不继承 | 自动生成 `@pscale` |
| `Vellum Configure Grain` | 内置 `Grain Source` | 取决于上游 | 自动写 `i@isgrain`/`f@mass` + Sprite；支持 `Regular Grid` 与 `Sphere Packing` |
| `Grain Source` | 均匀体堆积 | 否 | `Point Separation`=直径（`@pscale`=一半）；支持生成**显性约束** |

- **生成避坑与双权重调参**：
  - **严禁首帧穿插（必爆）**：预撒点时将 `Point Separation` 链接到 `Particle Size`；使用内置 `Regular Grid` 时 `Packing Density` 勿 `> 1`，抖动后勾 **`Adjust Radius to Avoid Overlap`**；只想给表层加廉价随机感可用 `Dither Surface`（控 `Dither Normal`/`Angle`）。
  - **高子步硬要求**：颗粒与流体均须 **`Substeps >= 5`（推荐 `10`）**。
  - **干沙 vs 湿沙结块 vs 软泥**：
    - 干沙：Solver `Attraction Weight = 0`；
    - 湿沙结块：Solver `Attraction Weight > 0` × 点 `f@attractionweight`（加 Noise 随机结块，或额外叠一层带随机 `f@breakthreshold` 的 `Glue` 抑飞溅）；
    - `Repulsion Weight`（Solver 默认 `1`）：过小会变软泥缓慢塌流，过大（`> 1`）更硬更离散但首帧易炸。
  - **`Sphere Packing` + `Vellum Configure Grain Pieces`**：用不重叠球堆填充凸包（可勾 `Use Convex Hull`），作为高速交互式 Vellum 刚体碰撞代理。
- **动画沙人散落经典生产流**：
  1. 在**静帧**模型上生成均匀颗粒（直接每帧生成会点数跳变闪烁）→ 用 `Point Deform` 让颗粒跟随角色动画；
  2. 设 `i@stopped = 1` + `i@pintoanimation = 1` 锁死跟动；
  3. 在 DOP 中按条件动态设 `i@stopped = 0` 释放，**并在释放那一瞬间将目标动画速度写入粒子 `v@v`**（否则散落飞溅方向严重失真）。

<a name="s-e365cb7d0"></a>

### 6. `Fluid`（Vellum XPBD 流体）
- **定位对比 FLIP**：并非取代 FLIP——大规模海洋/洪流必选 FLIP；Vellum Fluid 的两大绝杀优势是 **① 无模拟域（Domain）限制**、**② 原生与布料/软体/沙粒双向无缝耦合**（水冲沙、湿布、水球爆破、鸡蛋蛋黄蛋白；**注：暂不支持与 Hair/String 直接交互**）。
- **配置要点**（`Vellum Configure Fluid` 本质为 `Type = Fluid` 的 `Vellum Configure Grain`；持续发射须在 DOP 用 `Vellum Source`）：
  - **`Substeps`**：至少 `5`，推荐 `10`。
  - **`Density` 分层**：默认 `Calculate Uniform`，低密度表现如油、高密度表现如水银；同场混合不同密度自动自然分层。
  - **`i@phase`（多相隔离核心）**：**不同相位的流体独立解算黏性与表面张力**——异相位油水互不粘连、互不相融、各自聚成独立液滴！
  - **`f@viscosity` & `f@surfacetension`**：与 Solver `Advanced/Fluids` 全局值**相乘**生效，均可噪波化逐点驱动（做污水、凝固、渐变粘稠）。
  - 牢记第二章两条流体性能与安全红线：`Kernel Radius Scale` 控在 `3 ~ 5`；开 `Spatial Sort Interval` 提速前必建 `i@id`。

---

<a name="s-2856e5605"></a>

## 八、可视化诊断与后处理（Visualize & Post Process）

<a name="s-bafe2a6f1"></a>

### 1. 视口排错 6 大视觉信号（`Vellum Solver` / `Post Process → Visualize`）
- **`Thickness` 颜色诊断**：**绿色** = 正常使用设定 `pscale`；**青色（Cyan）** = 触发了 `overlap_self` 缩减保护（警告原始厚度过大）；勾 `Extrude` 可看双向薄片实体效果。
- **碰撞报错球**：`Failed Self Collision` = **红色球**；`Failed External Collision` = **橙色球**（看到密集红/橙球立即提 `Substeps`/`Collision Passes` 或查厚度/层序）。
- **引导线**：`Welds`（焊缝）、`Pin to Target`、`Stitch Points`（兼管 Glue）、`Attach to Geometry`；`Show Collision` 显示蓝色碰撞线框。
- **`False Color Mode` 10 项红外伪色诊断**（蓝→红，配对应 `Max *` 缩放上限，调断裂/塑性阈值前必看）：`Stretch/Bend/Volume Stress`、`Stretch/Volume Distance`、`Stretch/Volume Ratio`、`Bend Angle`、`Stretch/Bend Plastic Flow`。

<a name="s-784e4aa15"></a>

### 2. `Vellum Post Process` 后处理流水线与 10 个导出属性
- **`Apply Welds`**：将 `i@weld`/`i@branchweld` 逻辑焊接点真正熔合（等效 `Fuse`），**彻底修复焊缝处平滑法线断痕**。
- **`Smooth`**：`Spatial Blur`（按点组均值平滑去硬折）；`Subdivision`（四边面选 **`Catmull-Clark`**、三角面选 **`Loop`**，非流形片自动分割防裂缝）。
- **`Collision Correction`**：`Detangle`（修平滑/细分新引入的穿插，因逐点独立移动，过高 `Passes` 易拉丑网格）；`Shape Match Rigidity`（二次混合刚性保形）。
- **`Thicken`**：勾 **`Extrude by Thickness`** 按 `f@pscale × Thickness Scale` 将布料双向挤出实体厚度，或把毛发/线挤成圆柱管（`Wire Divisions` 控边数）。
- **`Output Attributes` 10 大物理诊断属性**（可直接导入着色器做褶皱发白/拉扯撕裂贴图遮罩）：
  `f@stretch_stress` / `f@bend_stress` / `f@volume_stress` / `f@stretch_distance` / `f@volume_distance` / `f@stretch_ratio` / `f@volume_ratio` / `f@bend_angle` / `f@stretch_plasticflow` / `f@bend_plasticflow`。

---

<a name="s-80f78163c"></a>

## 九、Vellum 完整属性全典（属性与用途）

<a name="s-f1b29bc4f"></a>

### 1. Setup 预设属性（上游预设 → `Vellum Constraints SOP` 读取）
| 属性 | 层级 | 作用说明 |
| :--- | :---: | :--- |
| `v@materialuv` | Point | 经纬各向异性 2D 映射（`Planar Patch` 自动创建；Warp = V / Weft = U） |
| `v@materialW` | Point | 四面体纤维 `tetfiber` 局部收缩方向（缺省沿 Z 轴） |
| `f@density` | Point | 质量计算密度乘数 |
| `f@stretch` / `f@bend` | Point | `Scale by Attribute` 默认缩放属性（`0..1`，指数映射）；亦常自定义 `f@stretchstiffness`/`f@stretchdamping`/`f@bendstiffness`/`f@benddamping` |

<a name="s-1c430f842"></a>

### 2. Sim 模拟几何属性（Geometry Stream · 均在 Point 层级，兼容全部 POP 属性）
| 分类 | 属性名 | 精确语义与防坑注记 |
| :--- | :--- | :--- |
| **物理参数** | `f@mass`、`f@pscale`、`f@inertia` | 质量（`0`=Permanent 锁死）；半径/半厚；毛发旋转惯量（`0`=禁旋转） |
| | `f@dragnormal`、`f@dragtangent` | 法向/切向风阻缩放（配合 `airresist`/Wind Drag） |
| | `f@friction`、`f@dynamicfriction` | 静/动摩擦缩放（Point 或 Detail；**双物体相乘叠加**） |
| | `i@weld`、`i@branchweld`、`i@collisionweld` | 焊接目标点号（**若有 `@id` 则存 `@id`**；`-1` 或自身=未焊）；后两者为 Hair 分支与 Detangle 内部焊缝 |
| | `f@pressurescale` | 气球逐点压力缩放（`0..1`；无 Pin 体单侧近 `0` 易失衡） |
| **动力学状态** | `v@P`/`v@pprevious`/`v@plast`、`v@v`/`v@vprevious`/`v@vlast` | 当前 / 前 1 帧(1st Order) / 前 2 帧(2nd Order) 位置与线速度 |
| | `p@orient`/`orientprevious`/`orientlast`、`v@w`/`wprevious`/`wlast` | 朝向四元数与角速度矢量（注意 **`v@w` 是 `vector` 非四元数**） |
| | **`i@stopped`** | 位掩码：`0`=自由、`1`=禁移可旋、`2`=禁旋可移、`3`=全锁 |
| | `i@dead` | 设为 `1` 删除该点及**全部关联约束**（可用 `POP Kill`） |
| **碰撞控制** | `i@layer` | 碰撞软优先级层号（**只看大小序不看差值幅度**） |
| | **`i@disableself`**、**`i@disableexternal`** | **双重否定 + 位运算**：`0`=开启碰撞、`1`=手动永久禁用、`2`=系统自动暂禁（解缠绕后自动回 `0`）、`3`=1+2（解缠绕后回 `1`）；若面/边任一点非 `0` 则整边/面禁碰；**不确定是否解缠绕时设为 `2` 而非 `0`！** |
| | `f@overlap_self`、`f@overlap_external` | 初始 `pscale` 重叠扣减量（默认 `10000`，`0`=全额生效，可视化青色预警） |
| | `s@collisionignore`、`s@collisiongroup` | 忽略碰撞模式（默认 `""` 全碰、`*` 全禁；内置对象名 `self`/`groundplane`/`external` 或 Packed 的 `s@objname`；支持 `external/bar` 精确配对，**不支持 `* ^foo` 排除语法**） |
| **目标与断裂** | `s@target_path`、`i@target_pt`、`f@targetweight` | Pin 目标路径、点号与 `0..1` 权重 |
| | `i@pintoanimation`、`i@gluetoanimation` | `1` 分别匹配**仅位置** / **位置+方向** |
| | `f@breakthreshold`、`s@breaktype` | **焊缝/分支焊缝**断裂阈值（`<0` 永不断）与类型（在模拟几何点上） |
| **压力与内部** | `v@pressuregradient`、`i[]@volumepts`、`f@volume` | Pressure 约束计算出的向外增益矢量、计算点组、点体积（`f@volume` 为浮点） |
| | `v@dP`、`f@dPw`、`s@patchname` | 内部约束位移矢量/权重、Patch 标识名 |
| **颗粒与流体** | `i@isgrain`、`f@attractionweight`、`f@repulsionweight` | `1`=颗粒/`0`=布料；沙粒引力/斥力权重乘数 |
| | `i@phase`、`f@viscosity`、`f@surfacetension` | 流体相位（异相隔离）、黏性/表面张力乘数 |

<a name="s-ccc62c8c5"></a>

### 3. Sim 约束属性（Constraint Stream · 除标明外均在 Primitive 层级）
| 分类 | 属性名 | 精确语义与防坑注记 |
| :--- | :--- | :--- |
| **刚度与阻尼** | `s@type`、`s@constraint_tag` | 19 种底层约束名、创建节点标签 |
| | `f@stiffness`、**`f@compressionstiffness`**、`f@dampingratio` | 拉伸/弯曲刚度（`0..1e10`）、压缩刚度（注意拼写非 `compressstiffness`）、阻尼比（`<1`，`>0.1` 易阻收敛） |
| | `f@stiffnessdropoff`、`f@stiffnessdropoffmin`、`f@stiffnessscaled` | 负=`Decreasing`/正=`Increasing`、最小刚度、当前有效刚度 |
| **静止状态** | `f@restlength`、`f@restlengthorig`、`p@restvector`、`3@restmatrix` | 实时静止值、原始备份、四元数/目标坐标/UV、四面体矩阵 |
| | `v@rest`（**约束几何 Point 层级**） | `shapematch` 原始静止点位 |
| **状态与滑动** | `f@stress`、`v@L`、`i[]@pts` | 约束施加应力（诊断首选）、内部做功矢量、关联点号整型数组 |
| | `f@slidingrate`、`s@target_group`、`s@slidingattrib`、`s@attribpromote` | Attach/Stitch 表面滑动速率与属性提升配置 |
| **断裂/塑性/目标** | `f@breakthreshold`、`s@breaktype` | 普通约束断裂阈值（`<0` 禁断）与 5 种类型（Prim 层级） |
| | `f@plasticthreshold`、`f@plasticrate`、`f@plastichardening`、`f@plasticflow` | 塑性阈值（Stretch 负值=百分比）、速率（`0` 禁用）、硬化倍率、累计塑性流 |
| | `i@matchanimation` | Soft Pin 专属：`1`=每步更新 `p@restvector` 跟随目标动画 |

---

<a name="s-35755aa8f"></a>

## 十、高频 VEX 配方与 12 条生产级避坑要点

<a name="s-b33945d00"></a>

### 1. 7 段高频生产级 VEX 配方

```c
// 【配方 1】在 Constraint Prim Wrangle 中安全读取模拟几何点属性均值（切忌直接写 @ptnum！）
int pts[] = primpoints(0, @primnum);
float avg_mask = 0;
foreach (int pt; pts) {
    avg_mask += point(0, "mask", pt); // 约束与几何共用点集，直接查自身点属性即可
}
avg_mask /= max(len(pts), 1);
f@restlength = f@restlengthorig * fit01(avg_mask, 1.0, 2.0);
```

```c
// 【配方 2】Vellum Constraint Property DOP 内动态分阶段硬化锁折痕（面板勾选 Hardening，勿写 @）
// 仅在第 30 帧碰撞撤回后开启加工硬化锁死折痕
if (@Frame > 30) {
    plastichardening = 5.0;
} else {
    plastichardening = 1.0;
}
```

```c
// 【配方 3】动画沙人 / 绳索 DOP 内按 Mask 释放 i@stopped 并在释放瞬间继承动画速度（POP Wrangle）
// Input 1 指向带 v@v 速度的动画目标几何
float m = point(1, "release_mask", @ptnum);
if (i@stopped == 1 && m > 0.5) {
    i@stopped = 0;
    i@pintoanimation = 0;
    v@v = point(1, "v", @ptnum); // 关键！防释放瞬间失速导致飞溅方向失真
}
```

```c
// 【配方 4】安全延迟恢复自碰撞（利用位运算，等解缠绕干净再自动开启）
i@disableself = 2; // 勿直接设 0！设为 2 让 Vellum 确认不再纠缠后再自动归 0
// 若需强制永久禁用自碰撞（独立于自动检测）：i@disableself = 1;
```

```c
// 【配方 5】DOP 内用 POP Wrangle 渐进驱动气球逐点充气（Balloon）
f@pressurescale = clamp(f@pressurescale + 0.02 * f@inflate_mask, 0.0, 1.0);
```

```c
// 【配方 6】为 Tetrahedral Fiber 生成沿曲线切线的压缩方向 v@materialW（Point Wrangle）
// Input 1 为带切线 N 的引导曲线
int prim; vector uv;
xyzdist(1, @P, prim, uv);
v@materialW = normalize(primuv(1, "N", prim, uv));
```

```c
// 【配方 7】SOP 找多边形 A 距离目标 B 最近的点打组（气球小马 Attach 选点 4 步法核心 Wrangle）
// 前置：ForEach 遍历每个小球 → Mask from Geometry 算到 B 的 mask → Attrib Promote 取 Max 到 Detail
float max_m = detail(0, "mask", 0);
if (abs(f@mask - max_m) < 1e-5) {
    i@group_attach_pt = 1;
}
```

<a name="s-cedcd87f3"></a>

### 2. 12 条生产级避坑要点速查
1. **高模布料发软拉长**：先加 `Constraint Iterations` / `Substeps`，别盲目把 `Stiffness` 拉到天文数字；检查 `f@dampingratio` 切勿 `> 0.1`。
2. **SOP 上对约束 K 帧无效**：Solver 仅首帧读取约束，动态改参必进 DOP 用 `Vellum Constraint Property`（VEXpression 中勾选参数作局部变量不写 `@`）或 `SOP Solver`（`Data Name = ConstraintGeometry`）。
3. **非均匀网格别用 `Calculate Uniform` 算质量**：改用 **`Calculate Varying`**，防密点区偏重下垂。
4. **Thickness 视口发青**：说明 `pscale` 过大触发 `overlap_self`，解开后回调会与拉伸打架抖动 → 降 `Edge Length Scale`（建议 `<= 1`）。
5. **Pin 跟随动画别混用 3 属性**：`i@pintoanimation` 仅位置、`i@gluetoanimation` 位置+方向、`i@matchanimation` 为 Soft 约束 Prim 属性。
6. **湿沙子吸不住**：`Vellum Solver → Advanced → Grain Collisions → Attraction Weight` 默认是 **`0`**，务必改非 `0`！
7. **异尺寸颗粒炸飞**：务必取消勾选 **`Assume Uniform Radius`**；想用 `Max Neighbors` 限制结块大小须先关 **`OpenCL Neighbor Search`**。
8. **流体提速后点号错乱**：启用 `Spatial Sort Interval` 前必建 **`i@id`**；`Kernel Radius Scale` 死守 **`3 ~ 5`**。
9. **四面体爆显存**：第一时间关闭 **`OpenCL Graph Coloring`**（可省高达 10 倍内存/显存）。
10. **绳线打不断**：单 Prim 线条无法触发断裂，必须先拆分为 **`>= 2` 个 Prim**。
11. **焊缝出现平滑法线黑缝 / 撕裂炸飞**：后处理开 **`Apply Welds`** 修法线；Solver 开 **`Disable Broken Welds`** 防断裂瞬间自碰炸开；调 `Substeps` 前开 **`Normalize Stress`** 保断裂阈值一致。
12. **高速飞行布料扯烂**：上 **`Vellum Reference Frame`**，`Substeps` 必须链接匹配 Solver 且保持 `Interpolate Frames` 开启；急转离心力用 `First Order` + `Compute Angular Velocity`。

> [!NOTE]
> **官方索引入口**
> 完整节点与版本演进参考：[SideFX Vellum Official Documentation](https://www.sidefx.com/docs/houdini/vellum/index.html)

## 相关专题

- [Vellum 求解、质量与后处理](topics/05B-1-Vellum求解、质量与后处理.md)
- [拉伸、弯曲与约束分类](topics/05B-2-拉伸、弯曲与约束分类.md)
- [附着、焊接与动态约束](topics/05B-3-附着、焊接与动态约束.md)
- [软体、毛发、气球与颗粒](topics/05B-4-软体、毛发、气球与颗粒.md)
- [Vellum 属性表与课程笔记](topics/05B-5-Vellum属性表与课程笔记.md)

---

[← Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md) · [COP · Copernicus与图像处理 →](06-COP-Copernicus与图像处理.md) · [Houdini 目录](README.md) · [DDC](../README.md)
