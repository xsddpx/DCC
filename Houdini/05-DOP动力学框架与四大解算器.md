[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 05 · DOP 动力学框架与五大解算器 + MPM

[DOP 底层 30 条核心心法精粹](#s-e9ff41e3f) · [POP（粒子系统）深度指南](#s-9235980d9) · [RBD（Bullet 刚体破碎）深度指南](#s-99b67ee89) · [Pyro（烟火与爆炸）深度指南](#s-226e36da9) · [FLIP（液体与海洋）深度指南](#s-492494e50) · [Vellum（XPBD 布料/毛发/软体/颗粒/流体）深度指南](#s-549df6ee3) · [现代多物理场新星：MPM（Houdini 20.5 / 21+）](#s-5f58e94c5)

> [!NOTE]
> **本章定位**
> 整合 **DOP 底层 30 条核心心法**、碰撞体规范，以及 **POP / RBD(Bullet) / Pyro(Sparse) / FLIP / Vellum(XPBD) / MPM(20.5/21+)** 的核心公式、属性字典与避坑主干。
> **深度专题**：[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md) · [Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md)

---

<a name="s-e9ff41e3f"></a>

## 一、DOP 底层 30 条核心心法精粹

```mermaid
flowchart LR
    GEO["SOP 几何体"] -->|"进入 DOP"| PRE["Pre-Solver<br/>(预处理/微解算器/SOP Solver)"]
    subgraph DOP ["DOP 每帧迭代循环 (Substeps)"]
        PRE -->|"进入主求解"| SOL["Main Solver<br/>(POP/RBD/Pyro/FLIP/Vellum)"]
        SOL --> POST["Post-Solver<br/>(后处理/Kill/Stream)"]
        POST -->|"下一帧反馈"| PRE
    end
    POST -->|"DOP Import / DOP I/O"| OUT["输出回 SOP"]
```

<a name="s-2224c4d4a"></a>

### 1. 两步 Cook、时间与物理单位
1. **两步 Cook**：① 处理节点树建“对象-数据树”（Object 为容器，Solver 亦是挂其上的数据）；② 运行 Solver 修改数据。
2. **微解算器顺序自由**：微解算器自带 **Binding**（绑定名），可串行也可 `Merge` 并行接入 Solver。
3. **SI 物理单位**：1 单位 = 1 m / kg / s / kg/m³；默认真空，`Gravity` 默认忽略质量。
4. **时间表达式**：DOP 内 `$SF` / `$ST` 表示模拟步编号和模拟时间；`$F` / `$T` 表示时间轴帧和全局时间。按希望跟随的时间选择；设置起始帧或时间缩放后两者可能不同。
5. **运动模糊陷阱**：未缓存直接开 Motion Blur 会触发子帧步进**改变模拟结果** → 必先落盘（`ROP Dynamics` 可出 `.sim`）再 `Timeblend` 插值。

<a name="s-e1d2ca04c"></a>

### 2. 关系、解算顺序与内存优化
6. **`Merge` = 建立关系**：影响矩阵中 **绿=双向/自影响，蓝=单向，灰=无影响**；能单向绝不双向；受 `Maximum Feedback Loops` 上限约束；**DOP Groups** 在组间建关系，同组同步解算。
7. **伪同时解算顺序**：左→右、上→下施力与反馈（静态体不反馈）→ **重物体放 `Merge` 左侧，轻物体/粒子放右侧**。
8. **时间更新标志**：`Set Initial` 首帧写入；外部动画才用 `Set Always`（极慢）；另有 `Set Never`/`Use Default`；`Activation` K 帧按帧启停，区别于彻底跳过的 `Bypass`。
9. **Data Name 覆写与叠加**：后附覆盖前附（`Apply Data` 左覆右）；勾 **`Unique Data Name`** 可叠加同名力场；不勾配 `Activation` 做参数切换。
10. **Data Sharing**：与对象无关设 `Share Data In One Timestep`；与对象和时间均无关（恒定重力）设 **`Share Data Across All Time`** 大幅省内存。
11. **ID 体系**：`uniqueid`（128 位全局）、`objid`（单模拟唯一整型）、`name`（可重名，批量用 `brick$OBJ`）。
12. **组合解算器与数据引入**：`Multiple/Blend/Switch/Script/Copy Data Solver`（`Switch Solver` 在解算期切，区别于数据期 `Switch`）；`SOP Geometry` 引静态/动画参考，区别于每帧反馈的 `SOP Solver`（内须放 **`Output`** 锁输出防调试切蓝点搞乱模拟）。

<a name="s-be68524c2"></a>

### 3. 碰撞体（Collision）黄金规范与避坑
- **普通实体 + `Volume Sample` 坑**：`Collision Source`（出代理+VDB SDF+`v`）→ `Static Object` 必设 **`Mode = Volume Sample`** 指向该 VDB（**否则默认仍基于传入 SDF 再重算一套 SDF！** 动画勾 `Use Object Transform`，变形勾 `Use Deforming Geometry`）；Bullet 默认走 `Bullet Data`（凸/凹包）。
- **锐边/少点（立方体）**：`Collisions → Surface` 改点表示为 **`Edges`**。
- **表面碰撞间隙坑（`Use Surface Collisions`）**：强依赖 `f@pscale`（缺省 `0.01`），粒子与表面间**必留间隙**（降 `pscale` 或调 `Collision Radius` 缓解）；但极复杂高模用表面碰撞反比超高精 SDF 实用。
- **薄板与 `HeightField` 2.5D 限制**：薄板关 `Use Volume Based Collision Detection`（薄板 vs 薄板退化为 `per-triangle`，堆叠提 `Min Substeps`）；`Mode = HeightField` 极快但**仅支持 2.5D，无法处理悬挑洞穴或侧壁碰撞**！

> [!TIP]
> **观察力场时先选对数据**
> 在 Details View 展开目标对象，核对 Geometry 和各个场的名称。Apply Data 决定数据挂在哪里，Fetch Data 取出已有数据。模拟里存在多个同名子数据时，连同所属对象一起判断。

> [动力学输入、数据与求解顺序](topics/05-1-动力学输入、数据与求解顺序.md)

---

<a name="s-9235980d9"></a>

## 二、POP（粒子系统）深度指南

**看图**　粒子发射与求解分开查。若第一帧正常而后续异常，比较每帧新增数量、寿命和碰撞后的速度。

![POP 网络](../media/34e6806cf9739d.png)

<a name="s-ce77dae84"></a>

### 1. 发射、求解与碰撞核心机制
* **`POP Object` 物理参数相乘规则**：`Bounce`、`Bounce Forward`（切向保速≈反摩擦）、`Friction`、`Dynamic Friction Scale` 均是**粒子与碰撞体数值相乘**；`Initial Geometry` 抓父口写 `` `opinputpath('..', 0)` ``。
* **发射消条纹与开关**：强力消条纹把 `POP Source` `Jitter Birth Time` 改 **`Negative`**（或对 `Pyro Source Spread` `@temperature` 做 `AttribBlur(Proximity)` + 随机扰动）；常用 `Scale Point Count by Area`、`Just Born Group`（仅存 1 帧/子步）、`Interpolate Source`（`Match Topology` vs `Use Point Velocity`）。
* **POP Solver 机制**：`Min Substeps` 强制执行；`Use Implicit Drag` + `Drag Exponent = 2` 防震荡且符合空气动力；`Move to Hit`（`@P=v@hitpos`）；`Group to Affect` **碰撞后求值**（可用 `@hittotal>1`）；`Add Hit Attributes` 忽略 `ispbd`/`stopped`/`collisionignore` 但认 `sliding`；`Enable Collision Feedback` 反推刚体/布料；关 `Reap At Frame End` 留窗口给将死粒子产卵；`Auto Sleep` 置 `i@stopped=1`（`Sleeping Color` 唤醒不复原）。
* **三大碰撞节点与冲突坑**：`Static Object` 真反弹但 `Collide Group` 仅瞬时有效；`POP Collision Detect` 仅检测支持 `Preserve Group`（同模型共存听 `Static Object`；**冲突坑**：全局碰撞 `Default Particle Size` 常比其更早触发反弹，覆盖掉 `Stick` 吸附！进 `Slide` 后不碰他物）；`POP Collision Behavior` 替内置且保组；`POP Collision Ignore` 忽略指定体。
* **力场映射、串联坑与导出**：`POP Force/Wind/Axis/Curve/Attract/Metaball` 改 `force`/`targetv`+`airresist`；`Spin/Drag Spin` 改 `torque`/`spinresist`/`targetw`；辅节点 `Replicate`/`Soft Limit`/`Float by Volumes`/`Local Force`/`Speed Limit`/`Steer`；`DOP Import` 仅导粒子填 `pop*`。**串联坑**：多 POP 节点应 **`Merge` 并联**或接 `Pre-Solve`；`POP Spin` 覆写局部坐标系对齐 `v`，须手动初设 `p@orient`。

<a name="s-39419cd21"></a>

### 2. `POP Advect by Volumes` 三模式底层对比
| Advection Type | 底层修改属性 | 碰撞 | 超出速度场 BBox 后 | 适用场景 |
| :--- | :--- | :---: | :--- | :--- |
| **`Update Force`** | `v@force`（`Treat as Wind` 改 `targetv`+`airresist`） | **生效** | `force=0`，惯性飞 | 落叶、纸飞机、有惯性随流 |
| **`Update Velocity`** | `v@targetv`、`f@airresist` | **生效** | **`targetv=0` 刹停** | 紧贴烟雾/水流（`Velocity Blend`） |
| **`Update Position`** | 直接改 `@P`（类 `Gas Advect`） | **忽略** | 仅场内偏移 `@P` | 保自身速度火花（`zero` 更柔） |

- **双倍位移坑与细节**：`Update Position` 模式下须将 `Velocity Update` 设 **`No Change`**，防既移 `@P` 又速度积分导致**双倍位移**；支持 `DOP Data` 直连它网场（`/obj/AutoDopNetwork:smoke/vel`）、`Remap Force`、`Trace`+`CFL=0.5`（单子步≤半体素）、`Ignore Mass`。

<a name="s-d0775190a"></a>

### 3. POP Attract / Interact / Awaken / Grain / Sprite
- **`Attract`/`Interact`**：`Attract` 为 `0~Reversal`(斥)→`Peak`(最大吸)→`Max`(0)；`Interact` 为 `0~Core`(满斥)→`Falloff`(0)；内部蔓延：`Peak` 内缩 → 法线建 Attribute VDB（去 `Fill Interior`、小 `Interior Band`）→ 负 `Velocity Scale` Advect。
- **`POP Awaken`**：SDF 选 `Less Than 0`，Fog 选 `Greater Than 0`；**`Self Awaken`** 按 `pscale*Wakeup Scale` 建体积逐层唤醒。
- **`POP Grain`**：接入后 `POP Object` 参数失效；子步不足延迟爆炸；异尺寸关 `Assume Uniform Radius`；`Static Threshold`+`Scale Kinetic` 控休止角；**Clumping 冲突**：`Clumping`+`Internal Collision` 权重和**勿超 1**；强结块勾 `Disable Constraint Averaging`，大块+离散混合须点赋 `@attractionweight` 并**取消勾选**。`POP Sprite` 读 `s@spritepath`（无光影，常用 `$HFS/houdini/pic/sphere_matte.pic`）。

<a name="s-79416776f"></a>

### 4. POP & POP Grain 核心属性表
| 类别 | 属性名 | 说明 |
| :--- | :--- | :--- |
| **生命与身份** | `f@age` / `f@life` / `f@nage`(只读) / `i@dead` / `i@id` / `v@pprevious` / `i@has_pprevious` | 生命周期、编号与上帧位置 |
| **运动与阻力** | `v@v` / `v@force` / `f@mass` / `f@drag` / `f@dragexp` / `v@targetv` / `f@airresist` / `f@speedmin/max` / `v@dragshape` / `v@dragcenter` | 线速度、各向异性风阻与限速 |
| **碰撞与滑行** | `i@stopped` / `i@stuck` / `i@sliding` / `f@cling` / `i@hitnum/total` / `v@hitpos/nml/v` / `s@hitpath` / `i@hitprim` / `v@hituv` / `f@hittime/impulse` / `f@bounce/forward/friction` / `s@collisionignore` / `s@pospath` / `i@posprim` / `v@posuv` | 碰撞检测、反弹、忽略与表面 UV 滑行 |
| **旋转与精灵** | `p@orient` / `v@w` / `v@torque` / `v@targetw` / `f@spinresist` / `v@spinshape` / `f@spinmin/max` / `s@spritepath` | POP 改 `orient` 有效改 `w` 无效（Pack 刚体相反） |
| **POP Grain** | `f@repulsionstiffness` / `f@attractionstiffness` / `f@targetweight/stiffness` / `f@constraintweight/stiffness` | 颗粒排斥/吸引、目标与显性约束刚度 |

> [!TIP]
> **强风下粒子一排一排出现**
> 先在 POP Source 对比 `Jitter Birth Time` 的 Positive 和 Negative。若条纹随出生时刻变化，再检查子步与发射速率。用 POP Advect by Volumes 时还要确认写进的是力、速度还是位置。

> [POP 发射、受力与碰撞](topics/05-2-POP发射、受力与碰撞.md) · [POP 解算、体积平流与粒子属性](topics/05-3-POP解算、体积平流与粒子属性.md)

---

<a name="s-99b67ee89"></a>

## 三、RBD（Bullet 刚体破碎）深度指南

* **SOP 三连**：`RBD Material Fracture` → `RBD Configure`（`i@active=0` 静态、`animated=1` 动画、`deforming=1` 形变、`sleeping=1` 休眠）→ `RBD Bullet Solver` → `RBD Deform Pieces`。
* **Bullet Packed RBD 增量属性**：`i@computecom`/`i@computemass`、`f@inertialtensorstiffness`（惯性张量刚度，防细长/扁平块抖飞）、`i@inheritvelocity`（激活继承动画速度）、`f@bullet_linear_sleep_threshold`/`f@bullet_angular_sleep_threshold`、`i@bullet_add_impact`、`f@accelmax`/`f@angaccelmax`、`s@activationignore`/`s@collisiongroup`/`s@collisionignore`、`i@bullet_autofit`/`bullet_groupconnected`、`p@bullet_primR`/`v@bullet_primS/T`/`f@bullet_radius/length`；Glue 冲击传播 **`f@propagate_rate`** / **`i@propagationiterations`**。
* **避坑与纠正**：Pack 刚体改 `v@w` 有效改 `p@orient` 无效；`Cone Twist` 默认 `restlength=1` 须设实距；`Crowd` 与刚体进 `MultiSolver` 时 Crowd 须连在**前**（若刚体在前且 VEX 改 `force`/`v`，须把 `Crowd State` 的 `rbd ragdoll` 设 `ignore`）；`Unpack` 排除 `rest` 防覆盖贴图 `rest`；**Wire 属性纠正**：`f@klinear/damplinear/kangular/dampangular/normaldrag/tangentdrag`、`i@nocollide`、`v@restP`/`p@restorient` 属 **Wire Solver 专属**，非 Bullet RBD 约束属性。

---

<a name="s-226e36da9"></a>

## 四、Pyro（烟火与爆炸）深度指南

> [!TIP]
> **深度专题跳转**
> 视口 6 步调优、H16→H21+ 演进、`VRA Coverage/Attribute Rules`、10 种 Sourcing 混合、火/爆全流（`Pyro Burst Source` / `Pyro Source Spread`）、10 大 H19.5+ DOP 技法与 `Gas Axis Force` / `Gas Velocity Scale` / `Gas Disturb` 源码字典，详见：**[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)**。

<a name="s-734f9846e"></a>

### 1. 核心公式、架构与端口
- **封装链**：`SOP Pyro Solver` ← `Pyro Solver (Sparse)` ← `Smoke Solver` ← `Multisolver`；`Pyro Source` 中 `Volume Scatter` **不继承属性**；`Volume Source` 固定识别 9 场（`density/temperature/vel/flame/divergence/Cd/Alpha/speed/pressure`）。
- **浮力与开尔文温度公式（必背）**：
  $$F_{\text{up}} = \text{scale} \cdot (T - T_a) \cdot B \cdot \text{Gravity}, \qquad T_{\text{K}} = T_{\text{Ambient(K)}} + \text{@temperature} \cdot \left| T_{\text{Reference(K)}} - T_{\text{Ambient(K)}} \right|$$
  Pyro 不引外部 Gravity；内部 `Gravity`/`Buoyancy Scale` 让升降**同步加快**，外接 `Gravity Force` 让升降**整体压低**；`Ambient/Reference Temp(K)` 按比值起效。
- **DOP 三端口**：`Sourcing`（注源）、`Forces`（更新 active 后、压力投影前）、`Advection`（**禁改速度**）；现代爆炸链：`Pyro Burst Source`、`Pyro Trail`、`Ballistic Path`、`Spark Trail`、`Pyro Scatter from Burst`、`Pyro Source Spread`。

<a name="s-779092481"></a>

### 2. Pyro 生产级 8 条红线
1. **火焰外缘被平切**：`temperature` 越出默认仅参 `density/flame` 的 Active Region → **最优解：把 `temperature` 加入 `Reference Fields`**。
2. **`Turbulence` 官方 Bug**：面板 `Threshold Range` **右界未连线仅左值有效**；无温度源时须把左值改**负数（`-1`）**急救。
3. **碰撞双路红线**：SOP 动画碰撞必把 `Collision Source` **双口（带 `v` 几何 + SDF）`Merge`** 进第 2 口；DOP `Volume Source` 碰撞**必接第 4 口**；`Minimal OpenCL` 容器内冒烟须**反转 SDF 符号**。
4. **彩色烟雾串色与黑边**：多色源开 `VRA` `Source Attribute` 或各自 `VRA` 后再 `Merge`；出黑边**取消勾选 `Normalize by Clamped Coverage`**；`Cd` 用 `Blend` + `Alpha`。
5. **体素提速与子步**：H19.5+ 用 `Velocity Voxel Scale` 放大 `vel/speed/pressure/active` 保 `density/temperature` 精度；交付常用 `Max Substeps=4, CFL=10`；爆炸将 `Advection-Reflection` 设 `Disabled` 最稳。
6. **`Minimal OpenCL` 源消失**：纯 GPU 强开 `Limit Source Range` 且禁缓存，改 `Cycle Length = 12`（对齐帧长）防断流。
7. **Output 导出 3 暗坑**：纯火保留 **`Flame Density`** 防渲染器跳过 `density=0` 区域；**`Vector VDBs` 禁加 `Cd`** 防旋转串色；**16-bit 对 VDB 仅省硬盘不省内存**。
8. **`Cooling Rate` 与 `Pull` 降温坑**：`Cooling Rate` 永拉向 `0`（热升冷降须 `Ambient Temp > 0`）；`temperature` 预设 `Pull` 的 `Deceleration Strength=0`（干冰降温必调大）。

---

<a name="s-492494e50"></a>

## 五、FLIP（液体与海洋）深度指南

**看图**　FLIP 在粒子和网格间传递速度。先检查粒子间距和碰撞体，再调整求解子步与重采样。

![FLIP 输入关系](../media/68dc412aeb928b.png)

* **定位与 SOP/DOP 差异**：FLIP 兼具粒子抗耗散与网格不可压缩；SOP FLIP 自定义属性（如 `@Cd`）须显式声明建场（`FLIP Container` `Surface SOP` 仅统一配置），DOP 直接存点上。
* **开关、碰撞与包面**：关 `Reseeding` 保粒子数；开 `Separation` 防粘连；开 `Narrow Band` 须封闭框+`Reseed`；`@divergence` 须勾 `Add Divergence Field`；`Boundary Layer` 默认碰体激活（除非勾 `Fill New Volume`）；`Use Waterline` 控水位；**刚体与 FLIP 碰撞时刚体拓扑勿变防失稳**；包面前过 `Fluid Compress`；白水碰撞必为 SDF；海面须小于 `Ocean Spectrum` `Grid Size`。
* **FLIP 传 UV 3 法**：① 发射前源赋 UV → `Particle Fluid Surface` 勾传 `uv`；② `TimeShift` 冻帧 `UV Project` → `AttribCopy/Transfer` 按 `@id` 回传；③ `Attribute from Map` 烤进 `@Cd`。
* **四大配方**：**柔和融化**（`Pyro Source Spread` 累计 `i@newage`，`1..40` 帧 `@viscosity=clamp(@viscosity*0.9,20,10000)`）；**啤酒泡沫**（`@density=400` + 高龄高速点 10~60 帧 `@divergence=1`）；**行走马灌液**（静帧解算 + 动态 `Point Velocity` VDB 驱动 → `Point Deform` 回映）；**低分 FLIP 密度差驱动高密 POP**（`@density=fit(length(@Cd),0,1,1000,2000)` → 仅导 `vel` 场 → `POP Advect + Grain + Interact` 驱百万粒子）。

> [!TIP]
> **流体纹理从哪一帧开始漂移**
> 先在粒子上跟踪 `id` 和 `uv`，再看 Particle Fluid Surface 是否传递了相同属性。重采样会增删粒子，冻结一帧建立的对应关系可能对新粒子无效。颜色预览可以用 `Cd`，需要后续换图时还要保留 UV。

> [流体算法与 FLIP 粒子重采样](topics/05-4-流体算法与FLIP粒子重采样.md)

---

<a name="s-549df6ee3"></a>

## 六、Vellum（XPBD 布料/毛发/软体/颗粒/流体）深度指南

> [!TIP]
> **深度百科跳转**
> 完整 19 种底层约束 `s@type`、Solver/Advanced 调优、Stretch/Bend/Dropoff/Plasticity、三大软体与 ARAP 选型、Grain/Fluid 多相耦合、Post Process 及官方核对属性全典，详见：**[Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md)**。

<a name="s-8e98a14ee"></a>

### 1. 底层要点与注意事项
- **点同面变与三端口流**：SOP `Constraints → Solver → Post Process` 共用三端口（`1=Geo`、`2=Constraints`、`3=Collision`）；约束与几何**共用点集点号不变**，但**约束 Prim 号与数量会变**（Fluid 开 `Spatial Sort Interval` 时点号重排，须预建 `i@id`）。多对象合并推荐 **`Vellum Pack → Merge → Vellum Unpack`**（零黄警）。
- **DOP 改约束与力场**：SOP 上对约束 K 帧无效；DOP 用 `Vellum Constraint Property`（默认绑定 `ConstraintGeometry`，VEXpression 勾选参数作局部变量**不写 `@`**）或 `SOP Solver`（`Data Name = ConstraintGeometry`）；DOP 内 `POP` 力场按对象过滤**必用点组**。
- **Pin 属性说明**：`Permanent`=`@mass=0`（不可逆）；`Stopped`=`i@stopped=1`（位掩码：`0`自由/`1`禁移/`2`禁旋/`3`全锁）；跟随动画时 **`i@pintoanimation=1` 仅匹位置**、**`i@gluetoanimation=1` 匹位置+方向**（并存非替代），`Soft` 用约束 Prim **`i@matchanimation=1`**。
- **迭代与加速**：单帧总迭代 = `Substeps × Constraint Iterations`；高模丝绸把弯曲放 **`Secondary Constraint Pass`**（`Solve Frequency=0.25`）提速，四面体+滑动缝合放 `@type=ptprim`（`Frequency=1`）消抖；四面体爆显存关 **`OpenCL Graph Coloring`**（省 10x 显存）。

<a name="s-325bb946a"></a>

### 2. 粘结、软体、颗粒/流体与属性红线
- **四大粘结**：`Attach to Geometry`（粘 Input3，DOP 设 `Each Frame`+`Keep Unique`，开 `Tangent Stiffness` 出 `attachnormal` 消滞后）、`Stitch Points`（同流缝合，搜点 `stitch`/搜面 `ptprim`）、`Glue`（按连通性/`i@cluster` 点对点粘）、`Weld Points`（逻辑合点写 `i@weld`+焊缝 `bend`，模拟后在 `Post Process` 勾 **`Apply Welds`** 熔合消法线断痕，撕裂开 `Disable Broken Welds` 防炸飞）。
- **三大软体选型**：**`Balloon`**（`pressure` 保全局体积，`f@pressurescale` 逐点充气）、**`Strut Softbody`**（内部射线支柱，不保体积但极快）、**`Tetrahedral Softbody`**（`Tet Conform`+`tetarapnormvol` 保局部体积；低刚度 `Non-Linear`、高刚度/可测断裂 `Linear`、通用 `Scale-Invariant ARAP`）。
- **颗粒 / 流体与 `Reference Frame`**：`Grain`/`Fluid` 须 **`Substeps >= 5`（推荐 10）**；异半径关 `Assume Uniform Radius`；湿沙把默认 `0` 的 `Attraction Weight` 调大；Vellum Fluid 无域且耦合布料/软体/沙粒（暂不交互毛发），用 `i@phase` 异相隔离、`Kernel Radius Scale` 控 `3~5`；5 种撒点：`Scatter` / `Points from Volume(Tetrahedral)` / `Pyro Source` / `Vellum Configure Grain` / `Grain Source`；**`Vellum Reference Frame`** 用 `Velocity/Drag Compensation` + `Compute Angular Velocity`（仅 1st Order）治高速拉扯，**`Substeps` 必链接 Solver** 且开 `Interpolate Frames`。
- **属性红线**：`i@disableself`/`disableexternal` 为**双重否定+位运算**（`0`=开碰撞、`1`=手动永禁、`2`=系统自动暂禁待解缠绕回 `0`、`3`=1+2）；`f@overlap_self` 防首帧爆（厚度发青=原始 `pscale` 过大）；`f@dampingratio > 0.1` 阻收敛；压缩刚度拼写 **`f@compressionstiffness`**；`i@layer` 仅看大小顺序不看差值。

---

<a name="s-5f58e94c5"></a>

## 七、现代多物理场新星：MPM（Houdini 20.5 / 21+）

**MPM（Material Point Method，物质点法）** 是 Houdini 20.5 引入、21 正式深化的新一代混合解算器，擅长**弹塑性与软硬耦合材质**：积雪碾压结块、泥浆飞溅、湿土崩塌、软糖撕裂、脆性混凝土与沙土混合——通过 `MPM Source` + `MPM Solver (SOP)` 一站式解决，并在 H21 直接联动 **Copernicus** 后处理。

## 相关专题

- [动力学输入、数据与求解顺序](topics/05-1-动力学输入、数据与求解顺序.md)
- [POP 发射、受力与碰撞](topics/05-2-POP发射、受力与碰撞.md)
- [POP 解算、体积平流与粒子属性](topics/05-3-POP解算、体积平流与粒子属性.md)
- [流体算法与 FLIP 粒子重采样](topics/05-4-流体算法与FLIP粒子重采样.md)

---

[← VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md) · [Pyro烟火与微解算器深度指南 →](05A-Pyro烟火与微解算器深度指南.md) · [Houdini 目录](README.md) · [DCC](../README.md)
