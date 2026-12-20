[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 05A · Pyro 烟火与微解算器深度指南

[视口显示调优、Pyro 演进（H16→H21+）与 Pyro Volumes 基础](#s-7165de5f3) · [发射源 Sourcing 与 Volume Rasterize Attributes 进阶](#s-f44b036c1) · [Smoke / Fire / Explosions 深度参数、碰撞、Output 与官方 Bug](#s-cd9913cbc) · [Houdini 19.5+ 十大 DOP 高级实战技法](#s-0c31168cf) · [Gas 微解算器源码级深度字典](#s-5b7553f13)

> [!NOTE]
> **本章定位**
> 本篇是 [DOP动力学框架与四大解算器](05-DOP动力学框架与四大解算器.md) 的 Pyro 深度专题扩展，面向 **Houdini 19.5 ~ 21+（Sparse / SOP Pyro 主线）** 系统梳理生产级全链路知识：覆盖视口 6 步专业调优、Pyro 演进与 Volumes 工具链、`Volume Rasterize Attributes` 与 Sourcing 10 种混合模式、Smoke/Fire/Explosions 深度参数与官方 Bug 排障、碰撞双路与 Output 导出瘦身、**H19.5+ 十大 DOP 实战技法**，以及 **`Gas Axis Force` / `Gas Velocity Scale` / `Gas Disturb` 源码级微解算器字典**。

---

<a name="s-7165de5f3"></a>

## 一、视口显示调优、Pyro 演进（H16→H21+）与 Pyro Volumes 基础

**看图**　判断烟雾分辨率时，先排除视口纹理上限，再对同一帧做小区域渲染。视口降采样不会改变缓存中的体素数。

| 视口显示选项 | 体积显示参数 |
| :---: | :---: |
| ![视口显示选项](../media/b094a74f17a290.png) | ![体积显示参数](../media/6d238f6be53b1f.png) |

<a name="s-b57768c20"></a>

### 1.1 视口烟火显示专业级 6 步调优（工程前置）
视口着色器为保证实时帧率默认大幅降质。调试 Pyro 前按 **`D`** 打开 `Display Options` 完成以下配置，最后务必点击 **`Save As Default`**：
1. **黑背景（最低成本高对比）**：`Background` → **Dark / Black**（白色烟雾边缘立现）。
2. **提升体积采样质量**：`Geometry` → **`Volume Quality = High`**（消除低质量切片旋转弹出感）。
3. **关闭体积模糊过滤**：`Geometry` → **`Volume Filtering = Off`**。
   - *避坑*：出厂值 `Non-Interactive` 会在**转动视口时高清、停下后自动模糊**，极易误判细节锐度；`On` 则始终模糊。
4. **解除体素纹理分辨率封顶**：`Texture` → **`Limit Resolution = 512 × 512 × 512`**（取 2 的幂；**切勿直接取消勾选**，否则无上限极易爆显存）。
   - *冷知识与生效坑*：H19.0 起官方将默认值从 `256` 降到了 `128`；修改后**不会立即生效**，必须执行顶部菜单 **`Labs → Reset Viewport`** 重建视口！
5. **开启全高动态范围纹理**：`Texture` → **`HDR Textures = Full HDR`**（8-bit SDR 会将明亮灯光与高能火焰截断爆白；修改后同样须 **`Reset Viewport`**）。
6. **标准双灯观察环境**：加一盏 **`Distant Light`**（太阳主光拉出体块明暗）+ 一盏淡蓝色 **`Environment Light`**（天光补暗部，防背光面死黑）。

<a name="s-69790f047"></a>

### 1.2 Pyro Volumes 工具链与无模拟云雾/形变技法
- **Volume ↔ VDB 双向转换暗坑**（衔接 [Volume、VDB与地形基础](03-Volume、VDB与地形基础.md)）：
  - `Convert VDB` 把 **VDB → Volume** 时，矢量场（`vel`）会自动拆成 3 个标量场 `vel.x/y/z`；
  - 反过来 **Volume → VDB** 时**不会自动合并**，必须接 **`VDB Vector From Scalar`**（旧名 `VDB Vector Merge`）才能重新合为单矢量 VDB。
- **解算后体积形变（`Volume Deform` 工作流，H19+）**：
  - *替代旧法*：H19 前须在 DOP 用 `Gas Curve Force` 实时重算引导；H19+ 改用 **`VDB Resample`（可选降采样提速）→ `Lattice From Volume`（体积转晶格点）→ 任意点变形节点 → `Volume Deform`**，在模拟后零重算自由艺术定向！
  - *三大延伸玩法*：① 接 **`Bend`** 做动态弯曲动画；② 接 **`Point Deform`** 随角色/代理网格联动变形；③ 直接对晶格点做 **Point Noise 动画**，带动整团体积有机流动。
- **基于 `Volume Noise Fog` 快速制云（H19+）与消硬边**：
  - 无需手连复杂 `Volume VOP`：叠两层 **`Volume Noise Fog`**（第二层混合模式设为 **`Multiply`**），实现「大轮廓云团 × 高频碎细节」分层可控；密度不足用 **`Volume Mix`** 放大 `density`。
  - **消除 Box 侧面平切硬边**：计算体素距包围盒边界的距离，重映射至 `0..1` 渐变并与 `density` 相乘，使贴近盒子边缘的密度平滑衰减至零。

<a name="s-be68973db"></a>

### 1.3 Pyro 演进时间线与 Legacy vs Sparse 燃烧架构

| 阶段 | 核心架构与标志性变革 | 状态与历史遗留注意 |
| :--- | :--- | :--- |
| **H16 及以前** | `Fluid Source` + 经典稠密 `Pyro Solver`（DOP 手动定义静态解算框） | 已淘汰隐藏（高分极慢） |
| **H17** | **`Pyro Source` + `Volume Rasterize Attributes`** 取代 `Fluid Source`；复杂 `fuel → burn → heat/density/temp` 燃烧模型 | 源流程沿用至今；旧燃烧模型已退居 Legacy |
| **H18 / 18.5** | ① 推出 **`Pyro Solver SOP`**（封装解算与导出）；② 底层换装 **`Pyro Solver Sparse`** 稀疏引擎；③ 剔除燃烧中间环，引入 `flame`；④ H18.5 新增 **`Pyro Burst Source` / `Pyro Trail`** | **命名遗留坑**：SOP 外称 `burn`，DOP 内称 `flame` |
| **H19 / 19.5 ~ 21+** | 重构 `Pyro Solver SOP` 面板；`flame` 正式统一负责火形与火色；H19.5 新增 **`Velocity Voxel Scale`**；旧燃烧蔓延重构为 SOP 级 **`Pyro Source Spread`** | **现代标准主线（H19.5 ~ H21+）** |

```mermaid
flowchart LR
    subgraph Legacy ["旧版 Legacy Pyro (H16~H17 复杂闭环)"]
        L1["fuel"] --> L2{"T > 点火温度?"}
        L2 -->|"是"| L3["burn"]
        L3 --> L4["heat (可见火)"]
        L3 --> L5["smoke (density)"]
        L3 --> L6["divergence"]
        L3 --> L7["temperature"]
        L4 --> L5
        L4 --> L7
        L7 --> L8["reduced fuel"] --> L3
    end
    subgraph Sparse ["现代 Sparse Pyro (H18~H21+ 极简直出)"]
        S1["SOP: burn"] --> S2["DOP: flame"]
        S2 --> S3["Emit Density"]
        S2 --> S4["Emit Temperature"]
        S2 --> S5["Flame Expansion (divergence)"]
    end
```

- **Legacy vs Sparse 选型速览**：
  - **Sparse 优势**：仅在 `Active Region` 分配体素，内存与算力骤降；燃烧直观可控；内置 `Calculate Speed Field`。
  - **Sparse 短板**：高速/精细场景常需较高 `Substeps`；**不支持 OpenCL GPU 加速**（仅 Dense 支持 OpenCL，或改用 Minimal OpenCL 纯 GPU）。
  - **火色管线差异**：H19 普通火焰由 `flame` 独揽形状（Mask）与颜色；但**爆炸预设仍保留 `temperature` 负责火色与 Mask**。

<a name="s-c9ff30281"></a>

### 1.4 核心物理公式：浮力、开尔文温度与内外重力差
$$F_{\text{up}} = \text{scale} \cdot (T - T_a) \cdot B \cdot \text{Gravity}, \qquad T_{\text{K}} = T_{\text{Ambient(K)}} + \text{@temperature} \cdot \left| T_{\text{Reference(K)}} - T_{\text{Ambient(K)}} \right|$$

- **内外重力本质差异**：Pyro 底层用 `Gas Buoyancy` 计算浮力，**不引用外部 Gravity 节点**；内部 `Gravity` 与 `Buoyancy Scale` 等价，调大会让**热烟升得更高、冷烟降得更低（同步加快）**；而外接 `Gravity Force` 会让上升与下降**整体被压低**。
- **开尔文温度比值等价律**：`Ambient Temp(K)` 与 `Reference Temp(K)` **按比值而非绝对值起效**（`30 : 300` 与 `300 : 3000` 物理效果完全等价）——觉得上升过快可直接调低 `Reference Temp(K)` 缩小倍数；`Gravity Direction` 可歪斜重力反向操控烟雾上升方向。
- **冷却与扩散**：`Temperature Diffusion` 底层即 **`Gas Blur`**（值越高温度过渡越糊、扩散越远）；**`Cooling Rate` 永远把温度拉向 `0`**——要模拟“热升冷降”的浮云或沉降冷烟，必须将 **`Ambient Temperature` 调至 `> 0`**！

---

<a name="s-f44b036c1"></a>

## 二、发射源 Sourcing 与 `Volume Rasterize Attributes` 进阶

<a name="s-547ef29a0"></a>

### 2.1 源头增细节三板斧 & 精度黄金配比
- **源头加细节 3 手段**（远比 DOP 内死调力场高效）：
  1. 对发射几何体本身做变形动画；
  2. 对点属性 `f@density`、`f@temperature`、**`v@v`** 加噪波动画（**噪波化 `v@v` 是打破难看“蘑菇头”的最有效手段**）；
  3. 栅格化后直接接 **`Volume Noise Fog`** 做体积噪波动画。
- **核心尺寸公式与破除迷思**：
  - `Pyro Source`：`@pscale = Particle Scale × Particle Separation`（注意 `Surface Scatter` / `Keep Input` 继承原属性，**`Volume Scatter` 绝不继承属性**）。
  - `Volume Rasterize Attributes (VRA)`：推荐 **`Voxel Size ≈ 2 × Particle Separation`**；最终体积缩放 `Volume Scale = Particle Scale(Pyro Source) × Particle Scale(VRA)`（乘积勿小于 `Voxel Size`）。
  - **打破迷思：无需强行关联 `VRA` 与 `Smoke Object Sparse` 的 `Voxel Size`！** 发射源载体是 VDB，DOP 解算内部实为 Houdini 原生 Volume，两者并无硬绑定——源精度仅决定 DOP 体素采样时的细腻度，合理即可。

<a name="s-964fe5310"></a>

### 2.2 `Volume Rasterize Attributes` 进阶机制
`VRA` 内部封装 `Volume Rasterize Particles`，以下三大机制决定源质量与是否出黑边/串色：
1. **`Coverage` 遮罩体系（防止多属性噪波脱节）**：
   - 默认以 `Coverage Attribute = density` 作遮罩：**没有 `density` 的位置，`temperature`/`v` 等其他属性自动裁为 `0`**，且 `Coverage` 属性本身默认被平滑一次。
   - **`Normalize by Clamped Coverage`**：对被遮罩裁切的边缘生成平滑衰减（作用于全局属性）。**🚨 大坑：彩色烟雾若出现黑边，首要排查并取消勾选此项！**
   - **`Attribute Rules`（分属性精细控制）**：在 `Attribute Rules` 单独列出的属性会**绕过全局 `Normalize`**，可独立指定 4 种采样模式：
     - `Weighted Average`：按 `Coverage` 与体素距离加权平均（仅裁切不外扩衰减）；
     - `Covered Average`：在加权平均基础上于粒子影响外缘平滑衰减（如只让 `temperature` 柔化、而 `v` 仅硬裁）；
     - `Accumulated`：叠加同一体素内所有重叠粒子的值；
     - `Stochastic`：伪随机挑单个重叠粒子赋值。
2. **`Source Attribute`（`s@source_name`）隔离防串扰**：
   - 当携不同属性的点云（如 A 组有 `density`、B 组有 `temperature`，或彩色烟雾/Burst 组件）先 `Merge` 再进 `VRA` 时，Houdini 会给缺属性的点自动补 `0`，直接光栅化会稀释拉低体素值或严重串色！
   - **解法二选一**：① 启用 `VRA` 的 **`Source Attribute` (`source_name`)**，仅光栅化 `s@source_name` 与当前场名一致的点（`Pyro Burst Source` 默认机制）；② 各路分开 `VRA` 光栅化后再 `Merge` 体积。
3. **`Velocity Blur`**：源头高速运动防断层，调 `Shutter`（快门长度）、`Shutter Offset`（前/后向模糊）与 `Blur Samples`（采样数，越大越准越慢）。

<a name="s-68696f5c8"></a>

### 2.3 `Sourcing` 10 种混合模式与物理陷阱
`Volume Source` 固定识别 9 场：`density`、`temperature`、`vel`、`flame`、`divergence`、`Cd`、`Alpha`、`speed`、`pressure`。记源体积为 $S$，目标场为 $T$：

| 模式 | 公式 / 行为 | 官方推荐场 & 深度避坑 |
| :--- | :--- | :--- |
| **`Add`** | $T = T + S$ | **`density`、`vel`**（`vel` 用 Add 不会无限加速，因速度仅在源区注入随即平流离去） |
| **`Maximum`** | $T = \max(T, S)$（向量勾 `Use Vector Length`） | **`flame`**；曾用于 `temperature`，但会使周边体素**瞬时拉满高温**缺乏升温过程 |
| **`Pull`** | $T \to S$ 趋近（受 `Acceleration` / `Deceleration` / `Direction Strength` 控制） | **`temperature` 官方首选**，也是 **UpRes / 双烟交互** 的速度引导核心！<br>**🚨 干冰降温必踩大坑**：官方温度预设将 **`Deceleration Strength` 设为 `0`**（仅升温不降温，本质是带柔和速率的 `Maximum`）；做**干冰/冷气降温源**时必须将其调大，否则源无法给热烟降温！ |
| **`Blend`** | $T = \frac{S\cdot W_1 + T\cdot W_2}{W_1 + W_2}$ | **`Cd` 官方首选**，必须配套创建并绑定 **`Alpha` 作为权重 `Weight`** |
| **`Copy` / `Subtract` / `Multiply` / `Divide` / `Minimum` / `None`** | 覆写 / 减（默认 `Avoid Negatives`）/ 乘 / 除 / 取小 / 不变 | `Copy` 常用于首帧固定注入或 Blend Shapes 的 `goal` 场 |

- **`Source Instances`（多源实例化）**：每帧把同一源体积复制到目标点云（读取点属性 `P`、`orient`、`pivot`），免手动 Merge，**特别适合 `Minimal OpenCL`**；注意所有实例共用同一个解算框，**彼此会产生真实交互**。
- **DOP `Volume Source` 必勾项**：`Enlarge Fields to Contain Sources`（防发射源远离原点或高速移动时首几帧丢失包裹）；`Field to Match`（默认 `density`，决定新建自定义场匹配的参考网格尺寸）。

> [!TIP]
> **源存在但烟雾不出现**
> 依次查看点上的属性、栅格化后的字段、Volume Source 的来源与目标名、解算后的活动区。密度正确而形状不动时单独显示 `vel`。有速度却没有爆炸膨胀时，另查散度源和生效帧。

> [Pyro 视口、烟雾与边界](topics/05A-1-Pyro视口、烟雾与边界.md) · [火焰、散度与爆炸源](topics/05A-2-火焰、散度与爆炸源.md) · [Pyro 源、栅格化与后处理](topics/05A-5-Pyro源、栅格化与后处理.md)

---

<a name="s-cd9913cbc"></a>

## 三、Smoke / Fire / Explosions 深度参数、碰撞、Output 与官方 Bug

<a name="s-e47aa690b"></a>

### 3.1 `Simulation Type` 三模式对比与 DOP 解算架构

```mermaid
flowchart LR
    OBJ["Smoke Object Sparse<br/>(Port 1: 容器与体素场)"] --> SOL["Pyro Solver Sparse"]
    SRC["Volume Source<br/>(Port 3: Sourcing 注源)"] -->|"active 非实时更新"| SOL
    COL["Static Object / Volume Source<br/>(Port 1 Merge 或 Port 4 碰撞)"] --> SOL
    FRC["Gas Disturb / Turbulence / Axis Force<br/>(Forces 口: active 更新后、投影前)"] --> SOL
    ADV["Advection 外挂口<br/>(严禁修改速度 vel)"] --> SOL
    SOL --> OUT["Pyro Post Process / Optimize Export<br/>(Convert VDB / Cull / Resample / Flame Density)"]
```

- **DOP 端口分工**：`Sourcing`（注源，active 非实时更新）、`Forces`（更新 active 后、压力投影前跑 `Gas Disturbance`/`Turbulence` 等微解算器）、`Advection`（平流外挂点，**禁改速度**）；*历史备忘*：旧版非稀疏 DOP `Pyro Solver` 中 `Velocity Update` 在投影（Projection）之前执行，`Sourcing` 在投影之后执行。

| 维度 | `Sparse`（稀疏，主力首选） | `Dense`（稠密，老架构） | `Minimal OpenCL`（纯 GPU 极速） |
| :--- | :--- | :--- | :--- |
| **底层格式** | 稀疏 VDB / 稀疏 Active Region | 普通稠密 Volume/VDB | **NanoVDB**（全驻显存） |
| **计算特征** | 先算 Reference 框，再算 **`Active Region` + `Padding`**；**非活动区视作真空**（两团烟 Active 未交集前互不可见） | 整框全算（含大量黑色空体素） | 仅支持静态固定框（强制开 `Size`），非稀疏 |
| **GPU 加速** | ❌ 不支持 OpenCL | ✅ 支持 OpenCL 加速 | ✅ 全流程 GPU 求解 |
| **适用场景** | **绝大多数烟火/爆炸**（*例外*：若烟雾几乎填满整个盒子，算 Active Region 反成多余开销，Dense 更划算） | 满框烟雾 / 历史工程 | 小范围实时预览与快速定型（可对 **`Center`** K 帧跟踪移动火把 + 主菜单 `Edit` 开 **`Live Parameter Display during Playback`** 边播边调） |
| **6 大硬限制与致命坑** | 高速需较高 Substeps | 内存与耗时随框体立方暴增 | ① 边界框恒定不再动态缩放；② **强制启用 `Limit Source Range`**，默认 `Cycle Length > Frame Range` 会致源突然消失 → **改 `Cycle Length = 12`（对齐帧长）即解！**；③ **关闭蓝条历史缓存**（只存当前帧，回看须加缓存节点）；④ 仅支持固定基础场集合，不支持复杂多场扩展；⑤ 碰撞与微解算器受限（**容器内冒烟如西瓜内部必须反转 Collision SDF 符号**）；⑥ 高分/高子步爆显存会致烟雾闪现消失，且**解算表现与 Sparse 差异巨大，不可期望无缝切换**。 |

<a name="s-84324a15c"></a>

### 3.2 Resize 边界机制与「火焰被平切」根治指南
- **关键参数**：
  - `Reference Field`：计算 Active Region 范围的参考场（默认 `density`、`flame`）。
  - `Extra Field`：**把自定义场填入此处**，否则解算器只自动 Resize 内置场（`density`/`temperature`/`divergence`/`active`/`vel`/`collisionvel`/`flame`），自建场会被截断！
  - `Resize in Full Tiles`：按 **16 体素** 为最小瓦片增量扩容（Sparse 默认开启，换更高缓存效率）。
  - `Extrapolate Velocity Into New Tiles`：新激活瓦片继承邻近速度（调 `Falloff` / `Blendwidth`）。
  - `Expand by Velocity`：让 Padding 沿高速流出方向动态拉大（关则各向均匀延展）。
  - `Size & Boundary Conditions`：`Closed Below`（封负轴边界）/ `Closed Above`（封正轴边界）；DOP `Smoke Object Sparse` 可设 **`Max Size`** 截断镜头外无效算力。
- ** 经典故障 Case：火焰外缘被整齐平切**
  - **根因链路**：`temperature` 扩散/平流常跑得比 `density`/`flame` 更快 → Active Region 默认仅参考 `density`/`flame` 导致 `temperature` 越界被裁 → `Pyro Bake Volume` 的 `Fire` 默认读 `temperature` → 渲染出现明显直切边！
  - **4 种解法对比**：
    1. `Pyro Bake Volume` 改用 `flame`/`density` 做火源（治标不治本，温度仍被切且火缩一圈）；
    2. `Fire` 开 `density`/`flame` Mask 遮罩（同上，火缩一圈）；
    3. 拉大 `Padding`（全局直接外扩浪费算力，后期温差拉大仍可能不够）；
    4. **✅ 最优解：将 `temperature` 直接加入 `Reference Fields`**，Active Region 自动贴合最大场边界，零多余浪费！

<a name="s-10253267b"></a>

### 3.3 速度、精度与稳定性核心调控
1. **`Velocity Voxel Scale`（H19.5+ 提速利器）**：
   - 公式：`vel 实际体素尺寸 = Velocity Voxel Scale × Voxel Size`。
   - **联动范围**：同时放大 **`vel`、`speed`、`pressure`、`active`** 的体素尺寸，而**保留 `density`、`temperature` 原始高分辨率**！
   - *实践*：存在边际收益拐点，超阈值不再显著提速却丢动态细节，取适中值（如 `1.5 ~ 2.0`）。
2. **`Substeps` 与 `CFL Condition`**：
   - **子步不足两大诊断信号**：① 高速烟雾出现断层/串珠小圆点；② 给了很高速度源，解算出的烟速却远低于预期。
   - **自适应子步（推荐）**：用 `Min/Max Substeps` + **`CFL Condition`**（单步位移超 `CFL` 个体素才细分）远比 `Global Substeps` 划算；交付常用 **`Max Substeps = 4`，`CFL Condition = 10`**（`Voxel Size` 越小，`CFL` 同步调大；改子步会明显改变形态，调试尽量贴近交付值）。
3. **`Advection-Reflection`（涡旋保真）与 `Advection Scheme`**：
   - `Disabled`：**涉及 `divergence` 的模拟（如爆炸）最安全选项！**
   - `Single-Project`：低开销廉价反射保涡流。
   - `Double-Project`：最佳涡旋保真质量，但**子步计算与内存开销翻倍**；`Reflection Amount` 越近 `1` 能量保留越强、越易失稳。
   - 平流格式（`Advanced → Advection Scheme`）：`Semi-Lagrangian`（最快）< `Modified MacCormack`（折中）< **`BFECC`**（最准、专治碰撞后烟雾消失，最慢）。

<a name="s-ab482998f"></a>

### 3.4 形态力场、官方 Bug 与帧范围双要点
1. **`Turbulence`（大尺度湍流）——🚨 必记官方 Bug 与无温陷阱**：
   - `Swirl Size` 控频率（$FQ = 1/\text{Swirl Size}$）；`Seed` 实为噪波空间偏移而非随机种子。
   - **🚨 官方 HDA 封装 Bug**：SOP `Pyro Solver` 与 DOP `Pyro Solver Sparse` 面板上的 `Threshold Range` 虽给了左右两个框，但底层 `Gas Turbulence` 仅认单阈值——**右边界在内部根本没有被任何节点引用，只调左值生效！**
   - **🚨 无温度源失效陷阱**：默认按 `temperature > 0.01` 生效；若未导入温度场，全场 `temperature = 0`，拉再大强度也毫无反应 → **将阈值左值改为负数（如 `-1`）即可全区生效！**
2. **`Disturbance`（小尺度精微扰乱）**：
   - `Mode`：`Continuous`（逐体素每帧纯随机向量）vs **`Block-Based`**（分区噪波，生产主力：`Base Block Size`、`Roughness`、`Pulse Length`、`Max Octaves`、`Lacunarity`）。
   - `Threshold Range`：默认基于 `density` 做**倒映射 `(0.05, 0) → (0, 1)`**，仅在 `density < 0.05` 的**烟雾边缘**施强扰乱，保护内部体块（进阶魔改见第五节）。
3. **`Dissipation`（消散）与 `Wind`（风力）**：
   - `Dissipation` **只控烟雾不控火焰**；`0.1` ≈ 每秒（24 帧）消散 10%；善用 **`Clamp Below`** 裁掉肉眼不可见的极低密度拖尾体素，防止 `Active Region` 无限膨胀拖垮内存；通用遮罩模型为 **`Control Field / Control Range / Remap`**（默认高温消散慢、低温消散快）。
   - **施加风力 3 途径**：① Solver `Wind`（底层注入多个 `Gas Advect Field`）；② `Smoke Object Sparse → Field → Wind Tunnel Direction`；③ 微解算器 `Gas Wind`（可改 VOP 按 `P.y` 做高度分层风）。
4. **`Limit Source / Collision Range` 精确帧逻辑与防断流双要点**：
   - `Static Frame`：永恒锁定单帧输入。
   - `Frame Range` + `Cycle Length`：**非指定帧区以空白填充**，每过 `Cycle Length` 帧强制**从第 1 帧起循环**！（反例：`Frame Range = 4–6, Cycle Length = 5` → 周期内 1–3 空、4–5 有、第 6 帧永播不到即被重置回 1）
   - **✅ 防空白断流双要点**：① `Frame Range` 下限必须为 **`1`**；② **`Cycle Length <= Frame Range` 长度**。

<a name="s-3ee2c487b"></a>

### 3.5 烟雾碰撞双路对比与消失 5 解
- **SOP `Pyro Solver` 动画碰撞体大坑**：
  - 静态碰撞只接 `Collision Source` 第二口（SDF）即可；`Collision Type = SDF + Volume Velocity` 最快最干净。
  - **带动画碰撞体**若只接 SDF，烟雾只会被挡住却**毫无卷动扰流** → **必须把 `Collision Source` 的两个端口（左：带 `v` 几何/点；右：SDF）`Merge` 后一起接入 `Pyro Solver SOP` 第二口**，内部会自动用 SDF 碰撞、用 `v` 搅动烟雾！
- **DOP 双碰撞接入法对比**：

| 接入方式 | 接入端口 / 要求 | 特性与适用场景 |
| :--- | :--- | :--- |
| **`Static Object`**（推荐主力） | 接 `Merge` 进 Solver 左端 | 通用全解算器、带弹力/摩擦；传 VDB 须设 **`Mode = Volume Sample`** + **`Proxy Volume`**（`SOP Path` 仅灰模显示，真实碰撞看蓝色 `Collision Guide`）；容器内碰撞（内部冒烟）勾选 **`Invert Sign`** 反转 SDF 正负 |
| **`Volume Source`**（体积专供） | **必须接 `Pyro Solver Sparse` 第 4 端口**（第 3 口为源） | 仅作用于体积、只收 VDB SDF，无弹力摩擦但**独有 `collisionvel` 场可自定义碰撞表面驱动速度**；处理高速碰撞精度偏弱 |

- **高速穿模 & 碰撞后烟雾消失 5 大解法**：
  1. 调小 `Voxel Size` 提分辨率；
  2. 调高 `Max Substeps`；
  3. 调高 `Pyro Solver Sparse → Advanced/Collision →` **`IOP Iterations`**；
  4. 薄壁穿模：加厚碰撞体 SDF（拉高 `Collision Source → Exterior Band` 或 `VDB From Polygons → Exterior Band Voxels`）；
  5. 切换更精准平流模式 **`BFECC`**，并降低/关闭 `Dissipation`。

<a name="s-2152a129d"></a>

### 3.6 导出优化（`Output` / `Pyro Post Process`）与着色彩光
一键点击 `Pyro Solver SOP` 顶部 **`Quick Setups → Optimize Export`**（底层即 `DOP Import Fields` + `Pyro Post Process`），完成 6 大瘦身并避开 3 个大坑：
1. **`Convert to VDB`** + **`Use 16bit Float`**：
   - **16-bit 精度内存差异**：对 Houdini 原生 Volume 可**同时省内存与磁盘**；对 **VDB 仅压缩磁盘体积，不省运行内存**！
2. **`Cull Volumes`**：以 `Cull Mask Volume`（默认 `density`）为遮罩剔除无烟区的冗余 `vel`，大幅瘦身。
3. **`Resample Volumes`**：按 `Voxel Size Scale` 对 `vel` 降采样（如 `Voxel Size Scale = 2` 使体素边长加倍、总体素量降为 **1/8**，`vel` 自动匹配 `vel.x/y/z`）。
4. **`Vector VDBs`**：自动调用 `VDB Vector From Scalar` 将 `vel.x/y/z` 合并并标记为随变换旋转的矢量 VDB——**🚨 严禁将 `Cd` 加入 `Vector VDBs` 列表**，否则旋转物体时颜色向量会被一并旋转篡改！
5. **`Flame Density`（极易忽略的纯火渲染坑）**：用 `max(density, flame × Flame Density)` 补底密度——**对于无烟纯火区域必须保留，否则渲染器看到 `density = 0` 会直接跳过该区域不渲染火焰！**（需纯零 Alpha 通道再将烟雾着色密度设 `0`）。
6. **`Pyro Look` / `Pyro Bake Volume`**：不仅是视口调色预览，更是直接生成体积 **`scatter`** 场供 Karma 材质调用的核心节点，支持**一键生成双材质**：Karma CPU 用 `Pyro_Shader`，**Karma XPU 必须用 `XPU_Pyro_Preview_Shader`**。

<a name="s-4831a87de"></a>

### 3.7 Fire（火焰）深度参数、视口 Bug 与 Fire Dancer 配方
1. **标准建源 3 步差异**：`Pyro Source` 加 `burn`（或自定义名 `flame`）→ `VRA` 栅格化 `burn` → Solver `Sourcing` 将 `burn → flame`（推荐 **`Maximum`** 模式）。
2. **`Flame Lifespan`（火焰消散）**：火焰不受 `Dissipation` 控制，只受 `Flame Lifespan` 控制；默认值 **`2`** 表示**消耗 1 单位 `flame` 需 2 秒** → SOP 中将 `burn` 规范在 **`0..1`** 最易精确控时。
3. **`Emit From Flame`（火焰二次发烟与生热）**：
   - **发烟（Density）**：`Maximum`（封顶不累加）vs `Add`（按步长持续累加）；用 `Flame Range` + `Flame Ramp` 精准控发烟带（如把 `0.2–0.35–0.5` 映射为 `0–1–0`，仅在火舌中段出烟，火芯与极稀外缘不出烟）。
   - **生热（Temperature）**：`Pull`（带 `Strength` 趋近不无限飙升）vs `Add`。
4. **`Flame Expansion`（火焰膨胀）**：按 `Flame Range`/`Ramp` 向 `divergence` 场注入散度；`Expansion Rate` 为正时向外爆胀，**填负值会产生向内抽吸收缩效果！**
5. **`Shredding`（火焰条纹撕裂）**：现代 Sparse Pyro 底层实为 **`Gas Disturb`**（已弃用旧版 `Gas Shred`），改以 `flame` 为 `Threshold Field` 倒映射 `(0.1, 0) → (0, 1)` 仅撕裂火焰边缘；其核心特征是**只旋转速度向量方向而不改变速度模长**，拉出锐利火舌而不破坏整体轨迹。
6. **🚨 火焰视口 `Multi Field` 隐藏 Bug**：DOP `Smoke Object Sparse` 直接勾 `Flame` 仅显死黄无细节；改仅勾 **`Multi Field`** 时，`Smoke → Density Field` **必须填一个场名**（哪怕填当前不存在的 `density` 作占位 mask），再于 `Emission` 中填 `Emission Field = flame`、`Emission Color Field = temperature`（或 `flame`）并拉高 `Emission Scale` 才能正常显示！
7. **Fire Dancer 角色蔓延燃烧配方**：`Pyro Source Spread` 设 `Injection Rate = 0`，提高 `Cooling Rate` 并降低 `Temperature Output` 实现“点着→燃尽熄灭”动态平衡；`Point Velocity` 须设 `Initialization = Keep Incoming`；将角色表面 `@N` 转为 Attribute VDB 注入 `vel` 让人物动作带风推动火焰。

<a name="s-854418d57"></a>

### 3.8 Explosions（爆炸三阶段、`Pyro Burst Source` & `Pyro Source Spread`）
- **爆炸物理三阶段**：
  1. **Short Emission + Expansion（瞬发爆胀）**：极短帧内靠 `Scaling`（缩放动画）/ `Divergence`（散度场，标量驱使 `vel` 由高值指向低值向外推开）/ `Velocity` 三法之一急速膨胀；
  2. **Rise Through Temperature（热升浓烟）**：膨胀结束后由高温浮力托起并叠加 `Emit From Flame` 涌出浓烟；
  3. **Breakup / Cooling（解体冷却）**：高密度细节全面展现阶段。
- **现代 `Pyro Burst Source`（H18.5+）深度机制**：
  - 取代旧版靠 `divergence` 撑爆的做法，改为**速度驱动 + 缩放动画**；支持 `Explosion` / `Muzzle Flash` 等类型，接收输入点定义爆心。
  - **6 类彩色爆发组件**：`Density`（灰）、`Temperature`（蓝）、`Divergence`（橙）、`Burn`（黄）、`Color`（自定）、`Alpha`（紫）；每个组件自带 **`s@source_name`**，确保送进 `VRA` 时互不拉低他场数值。
  - **速度 `v` 的特例**：默认所有点都参与速度光栅化；若只想单一组件贡献速度，在 Quick Setup 菜单选 **`Cull Velocity`**。
  - **程序化多变体精控**：
    - 参数旁选 **`Set Varying`** 让各爆点随机化，并将 `Randomization By` 设为 **`Seed Attribute`**（自定义整型属性），防止增删/洗牌输入点后随机种子突变；
    - 参数旁选 **`Use Attribute`** 用输入点属性覆写全局参数（如 `@pscale` 覆写 `Initial Size`）；
    - 输入点上与组件同名的属性自动作为**乘数**（设为 **`0`** 则该爆点直接跳过生成对应组件）。
  - **三大爆破布点范式**：① *单体单点*（小火球）；② *单体多点*（3–4 个近距点 + `startframe` 错开几帧，打破球形对称）；③ *连续多爆*（多个 3–4 点簇，簇内微错帧、簇间大错帧，按簇拆独立解算）。
- **`Pyro Scatter from Burst` 11 个逐点覆盖属性**：支持 Sphere 核心 / Line 蘑菇云双形状 + 7 种 Quick Setup 一键建粒子/轨迹/RBD碎片/火花；可在爆点上用 11 个点属性精细覆写参数：`copynum`、`spread_angle`、`vscale`、`startframe`、`trailid`、`pscale`、`temperature`、`burn`、`density`、`divergence`、`v`。
- **`Pyro Source Spread`（SOP 燃烧蔓延）默认三坑与关键参数**：
  - 实质是 SOP 版旧燃烧蔓延系统（`fuel + temperature > Ignition Temp` 产出 `burn` 当前火与 `total_burn` 烧痕）。
  - **🚨 默认参数三坑**：出厂默认 **`Cooling Rate` 过高、`Search Radius` 过低、`Ignition Temperature` 过高**，常导致死活点不着！
  - **关键参数**：`Ignition Frame Attribute`（静态帧点燃）、`Ignite Attribute`（非零动态点燃）、`Burn Rate`（**每 1/4 秒**燃料耗量）、`Postburn Rate`（燃后残余燃料）、**`Location Attribute`**（填 `rest` 防运动物体燃料噪波游动）、`Substeps`（同步 `Pyro Solver SOP`）；**关闭 `Allow Caching To Disk`**（实测往往比直接重算更慢）。

---

<a name="s-0c31168cf"></a>

## 四、Houdini 19.5+ 十大 DOP 高级实战技法

**看图**　需要旋涡时把沿轴、绕轴和朝轴的速度分开调。先用引导线确认轴向，最后再加噪声。

| Gas Axis Force | 吸力控制 |
| :---: | :---: |
| ![Gas Axis Force](../media/e510796d43c70a.png) | ![吸力控制](../media/902c72d2886c93.png) |

1. **手动从零拆解 Pyro 管线（透视 SOP 黑盒本质）**：
   - 手搭源：`Points From Volume` → `Attrib Wrangle` 赋 `f@density`/`f@temperature`/`f@pscale` → 建多个空 `VDB` 节点分别命名 → 多路 `Volume Rasterize Particles` → `Merge`（等价 `Pyro Source + VRA`）。
   - 手搭 DOP：`Smoke Object Sparse`（Port 1）+ `Volume Source`（Port 3）→ `Pyro Solver Sparse`。
2. **UpRes 低分引导高分提分辨率流程**：
   - 先高速解算定型的低分辨率烟雾 → 单独提取低分 `vel` 场 → 作为速度源导入高分辨率 Pyro 模拟，**混合模式必须设为 `Pull`**（用低分大动态牵引高分细节，大幅降算力）。
3. **双独立烟雾解算器交互 2 大方案**：
   - **方案 A（同 DOP 精细单/双向耦合）**：
     - 在烟雾 B 下游挂 **`Gas Fetch Fields to Embed`** 嵌入烟雾 A 的场（内置支持 5 场：`density`、`temperature`、`vel`、`heat`、`surface`，带前缀防重名）→ 用 `Gas Calculate` / `Gas Field VOP` 把嵌入的速度/密度场叠加驱动烟雾 B。
     - **✨ 嵌入 `Cd` 颜色场手工秘技**（`Gas Fetch Fields to Embed` 不支持 `Cd`）：参考其内部原理，在 `Smoke Object Sparse` 下游接 **`Fetch Data`**（指定对方对象与 `Cd`）+ **`Apply Data`** 挂载进来 → 再接 **`Gas Calculate`** 混合两路 `Cd`（实现红蓝烟雾碰撞混出紫色）。
   - **方案 B（跨解算器零耦合快交互）**：套用 UpRes 思路，把缓存好的烟 A `vel` 提取出来，以 **`Pull`** 模式注入烟 B（单向影响，极适合各自独立解算的镜头补救）。
4. **DOP 内可视化任意自建场 2 法**：
   - 法 1（快捷临时法）：借 `Smoke Object Sparse → Guides → Multi Field`，把自建场填作 Smoke/Emission 源临时观察；
   - 法 2（正统原生法）：在 `Smoke Object Sparse` 下游接 **`Scalar Field` + `Scalar Field Visualization`**（向量场换 **`Vector Field` + `Vector Field Visualization`**），绑定自建场名直接出视图引导。
5. **提取「低温烟雾」与「高速烟雾」自定义场**：
   - **低温场**：`Gas Match Field`（参考 `temperature` 建 `lowtemperature`）→ `Gas Field VOP` 读 `temperature` 做倒映射 `fit(0.05, 0 → 0, 1)` + `ramp` 输出（可接向下 `Gas Buoyancy` 做冷烟沉降）；
   - **高速场**：`Gas Match Field`（参考 `speed`，需在 `Pyro Solver Sparse` 勾 `Calculate Speed Field`；**省内存做法可直接参考 `vel` 并在 VOP 内 `length(vel)`！**）→ `fit(8, 10 → 0, 1)` + `ramp` 输出 `highspeed`。
6. **DOP 内自动销毁临时自建场（内存瘦身）**：
   - 非必须导出时**关闭 `Calculate Speed Field`**，用时现算 `length(vel)`；
   - DOP 对**无数据的空场会自动销毁** → 临时场用完后，接 **`Gas Linear Combination`** 或 **`Gas Calculate`** 把空白场复制覆盖到该临时场，即可在 DOP 内部立即释放内存。
7. **烟雾 Blend Shapes（形态变形）标准 6 步**：
   1. 源几何 A 与目标几何 B 用 `Match Size` 对齐尺寸与中心；
   2. `VDB From Polygons` 转 Fog VDB（`density`）；
   3. DOP `Volume Source`：A 映射 `density → density`（`Copy/Add`，**仅第 2 帧激活**）；B 映射 `density → goal`（`Copy`）；
   4. `Pyro Solver Sparse` **第 4 端口**接 **`Gas Target Force`**（勾 `Use Existing Goal Field`，**去勾 `Soft Target`**；若目标静止，**去勾 `Animated Goal`** 显著提速；调大 `Force Scale` 加快聚形）；
   5. 加 **`Gas Damp`** 拉高 `Scale` 抑制多余惯性乱飘，大幅加快成型收敛；
   6. 加 **`Gas Blend Density`** 柔化锐化融合过程，消除生硬线性叠影。
8. **自定义活动场（`Stencil Field`）、自制速度/Pump 场与 VEX 控烟**：
   - **自定义活动遮罩场**：在 SOP/DOP 创建标量场 `custom_active`，将任意 Gas 微解算器的 **`Stencil Field`** 从默认 `active` 改为 `custom_active`，即可把该力场/扰动严格锁在自定义空间遮罩内。
   - **自制速度场 & Pump 场**：速度场与 `pump` 场均为向量场，均可用于定向推烟；`pump` 场如“气泵”配合关键帧开关，可做瞬间喷涌迸发效果。
   - **DOP 内 VOP / VEX 控烟**：使用 **`Gas Field VOP`** / **`Gas Field Wrangle`**（等价 SOP Volume VOP/Wrangle），支持直接绑定引入 SOP 几何对象，借外部 SOP 属性动态改写 DOP 烟雾各场。
9. **蘑菇云头部精准 Mask 2 大绝招（专治蘑菇云顶层加碎细节）**：
   - **绝招一（密度梯度 × 速度点积物理法）**：用 `Gas Match Field` + **`Gas Analysis`** 计算密度梯度场 `gradient`（方向恒由稀薄外缘**指向浓厚内部**），与速度场 `vel`（蘑菇顶翻卷前沿**向外推冲**）做点积——**蘑菇头前缘必然满足 `dot(gradient, vel) < 0`**！提取负值区作 Mask 喂给 `Gas Disturb` 的 `Control Field`！
   - **绝招二（零成本现成场法）**：直接读取解算器自带的 **`pressure`** 压力场作为头部 Mask！
10. **彩色烟雾无黑边 & 黏稠拉丝烟雾配方**：
    - **彩色烟雾无黑边**：SOP 同步建 `Cd` 与 `Alpha` → 多色源要么 `VRA` 开 `Source Attribute` 隔离，要么各色分别 `VRA` 后再 `Merge` → **取消勾选 `VRA` 的 `Normalize by Clamped Coverage` 防黑边** → DOP `Volume Source` 对 `Cd` 用 **`Blend`** + `Alpha` 权重。
    - **黏稠拉丝烟雾配方**（配合开启 Solver `Viscosity` + 材质重映射 `density`，在源点或流场 VEX 中按速率二次方强化速度/密度与颜色过渡）：
      ```c
      // 拉丝烟雾点源/场调制（使用标准颜色属性 @Cd）
      float newsp = pow(@speed, 2) * 2.0;
      @v *= newsp;
      @density *= (newsp + 0.1);
      float mix = fit(newsp, 0, 2, 0, 1);
      @Cd = lerp(v@newcd, @Cd, mix);
      ```

---

<a name="s-5b7553f13"></a>

## 五、Gas 微解算器源码级深度字典

<a name="s-c3870330b"></a>

### 5.1 `Gas Axis Force`（VEX 源码级深度解析与 4 大陷阱）
功能类比 `POP Axis Force`，通过圆柱体（`start`、`end`、`radius`）将三类力作用于流体，但**内部 VEX 实现藏有 4 个必知陷阱**：

1. **径向力 vs 轴/切向力的底层本质差异**：
   - **`Suction Force`（径向吸/斥力）**：直接改写 **`@divergence`**（正值吸力减散度、负值斥力加散度），核心源码为：
     ```c
     @divergence -= s_strength * chramp("suction_ramp", x_alongn)
                  * fit(x_away, 0, ch("suction_thickness"), 1, 0);
     ```
     **径向力完全不受 `Mask` (`maskval`) 遮罩影响！** `Pump Thickness` 决定离中心轴多少米外吸力衰减至 0。
   - **`Axis Force`（轴向）与 `Orbit Force`（切向）**：直接改写 **`v@vel`**，受 `Mask`（基于 `@density` 的 `fit + ramp`）与 `Global Strength` 缩放。
2. **🚨 反向旋转/向下运动「Strength 负值失效」大坑**：
   - 源码条件写死 `if (axis_strength > 0)` / `if (orbit_strength > 0)`，强行解锁面板把 `Strength` 改负**完全不生效**！
   - **正确反向 3 法**：
     - **✅ 法 1（最推荐）**：将 **`Speed Range` 上限值改为负数**；
     - 法 2/3：将 `Strength Along Axis` 或 `Strength Away from Axis` 的 Ramp 值改 `-1`。
     - **🚨 致命组合坑**：若想**同时**向下且反向旋转，**绝不可对 Axis 和 Orbit 同时使用法 2/3**——因源码施力块入口为 `if (axis_strength > 0 || orbit_strength > 0)`，若两者经 Ramp 全乘成负数，整个力场会直接跳过归零！至少其中之一必须用法 1！
3. **🚨 默认参数盲区**：`Speed Along Axis` Ramp 默认恒输出 `1`，导致 **`Speed Range` 下限值完全不起作用**，平时调速直接改**上限值**；需沿轴向速度渐变时须先改 Ramp（如左 0 右 1）。
4. **`Orbit` 衰减与 `Apply as` 三模式公式**：
   - `Speed Falloff`：`Scale by Inverse Distance`（`orbit_speed /= x_away + regularization`，外弱内强防除零）、`Constant`（默认恒定）、`Scale by Distance`（`orbit_speed *= x_away`，外强内弱）。
   - **`Apply as` 3 模式**：
     - `Directional Drag`（`0`）：拆分轴向/切向分量独立指数趋近目标速度：`v@vel += (1 - exp(-s * @TimeInc)) * (target_speed - cur_speed) * axis`，稳定不超速；
     - `Full Drag`（`1`）：按强度加权合成单一 `goalv`，整体拉向目标速度；
     - `Force`（`2`）：纯加速度累加 `v@vel += (strength * speed * @TimeInc) * dir`，**无速度上限，失控会飙极高速**。

<a name="s-2343fc2ec"></a>

### 5.2 `Gas Velocity Scale`（VEX 源码级深度解析与避坑）
- **核心定位**：不是给整场统一加减速，而是**逐体素按当前速度或控制场做差异化缩放**（如快者更快、慢者更慢），制造非均匀翻滚与层次感。
- **底层 4 步 VEX 链路**：
  1. **矢量自动标量化**：若 `Threshold Field` 为矢量场（默认 `vel`），自动取 `threshold = length(v@thresholdfield)`；
  2. **越界直返过滤**：若去勾 `Apply Scale Below Threshold Min` 或 `Above Max`，落在 `Threshold Range` 外的体素直接 `return` 保持原速（仅缩放中间速度段）；默认全勾则全部进入映射；
  3. **三级映射**：`threshold` → `fit(min, max → 0, 1)` → 可选 `scaleramp` → `fit(0, 1 → scalemin, scalemax)`；
     - *源码局限*：第三步硬编码源域 `0..1`，故 `scaleramp` 应仅做 0–1 缓动曲线（不要拉出 `>1` 值，除非进内修改 VEX）；修改 `Bindings` 内场名并改代码可泛化缩放任意场。
  4. **时间步与控制场幂次应用**：
     ```c
     scale = pow(scale, @TimeInc * 24 * timescale * control);
     v@vel *= scale; // control 默认由 temperature 映射，以指数形式调控不同温区缩放强弱
     ```
- **🚨 自动算最值按钮坑**：点击节点自带的“计算当前帧速度最大/最小值”前，**必须先禁用（Bypass）本节点**，否则测出的是被自己已经缩放污染过的速度！

<a name="s-9d442e923"></a>

### 5.3 核心高频微解算器深度魔改指南

| 节点 | 深度参数、魔改技巧与避坑 |
| :--- | :--- |
| **`Gas Disturb`** | ① **免建 `speed` 场省内存魔改法**：Allow Editing → 进内部 VOP 找到读取 `control` 的 `Bind` 节点，改 **`Type = Vector`** 并后接 **`Length`** → 外部 `Control Field` 直接填 **`vel`**！<br>② **4 大实战定向**：*扰边缘*（默认 `density (0.05, 0)`）；*扰高密核*（前置 `Gas Reduce` 算 `density/max`，拖入 `Control Range` 右端并包 **`max(左边界, 拖入最大值)`** 防倒映射）；*扰高速区*（`Control Field` 用 `speed` 或魔改 `vel`）；*扰高温区*（改 `Bindings → Threshold Field = temperature`）。<br>③ `Rotational Force` 实测勾选反而更规整、不勾更随机（可用 `Visualization` 观 Force 箭矢对比）。 |
| **`Gas Reduce`** | 求全场标量极值（Max/Min）；**必须置于消费它的微解算器上游**；`Dest Option` 格式为 **`场名/数据名`**（如 `density/max`）；引用时在 Geometry Spreadsheet 左侧树点开 **`Options` 选中 `max`** 拖到目标参数（**切忌拖 `density` 节点本身**）。 |
| **`Gas Turbulence`** | 大尺度扰乱；除上述官方 `Threshold Range` 右界未连线 Bug 外，独有 **`Control Influence`**（默认 `0.5`，决定 Control Field 对整体湍流的混合权重，设 `0` 则完全忽略 Control Field）及拆分的 `Control Min`/`Control Max`。 |
| **`Gas Wind`** | `Turn Speed`（流体转向风向速率）+ `Join Speed`（流体匹配风速速率）；**高度分层风魔改**：进内部 VOP 取 `P.y` 接 `fit(2, 5 → 0, 1)` 乘风力权重，即可实现 2m 以下无风、2–5m 渐变起风。 |
| **`Smoke Object Sparse`** | `Enable Sparse Solving` **必须与 `Pyro Solver Sparse → Advanced/Sparsity` 同步勾选/取消**；`Max Size` 限框防镜头外算力泄漏；`Creation → Solve on Creation Frame` 开启第 1 帧即生成烟雾。 |
| **`Gas Dissipate` / `Gas Shred`** | 现代 Sparse/SOP Pyro 已改用 VEX/OpenCL 手写消散、用 `Gas Disturb` 替代 `Gas Shred`，日常无需再单独调这两个旧节点。 |

<a name="s-31e1b080f"></a>

### 5.4 其余 10 个基础工具型 Gas 微解算器速查表

| 节点 | 一句话核心职责与高频搭配 |
| :--- | :--- |
| **`Gas Match Field`** | 参考现有场尺寸/分辨率新建空白场（`Rank` 选标量/矢量，相当于 DOP 版空 `VDB`） |
| **`Gas Analysis`** | 对 `Source Field` 求梯度（Gradient）/散度/曲率/模长输出到 `Dest Field`（蘑菇云头部 Mask 核心） |
| **`Gas Field VOP` / `Gas Field Wrangle`** | DOP 内体积版 VOP/VEX，可直接引用 SOP 几何属性改造任意场 |
| **`Gas Calculate`** | 对两场执行加减乘除/拷贝（常用于清零销毁临时场、或混拼两路 `Cd`） |
| **`Gas Linear Combination`** | 线性加权组合多场（同样可用于拷贝空场销毁临时自建场） |
| **`Gas Fetch Fields to Embed`** | 将流体对象 A 的 5 个场（`density`/`temperature`/`vel`/`heat`/`surface`）嵌入对象 B 实现多解算器交互 |
| **`Gas Target Force`** | 产生指向 `goal` 密度场的引力（烟雾 Blend Shapes 主力） |
| **`Gas Damp`** | 乘 `0..1` 系数衰减速度，加快静止或 Blend Shapes 收敛 |
| **`Gas Blend Density`** | 柔化 `density` 向 `goal` 锐化变形的过渡 |
| **`Gas Blur` / `Gas Buoyancy`** | 场模糊（`Temperature Diffusion` 底层）/ 浮力求解（可绑定自建 `lowtemperature` 做冷烟下沉） |

> [!TIP]
> **绕轴旋转、上升和向心吸入分别调**
> 先分开测试 Orbit、Axis 和 Suction。前两项控制切向与轴向运动，吸入或排斥还要查看散度。沿任意曲线引导可改用 Gas Curve Force，同时观察曲线方向和作用半径。

> [Gas 微解算器与速度场](topics/05A-4-Gas微解算器与速度场.md) · [烟雾混合、自建场与细节控制](topics/05A-3-烟雾混合、自建场与细节控制.md) · [节点与术语速查](节点与术语速查.md)

## 相关专题

- [Pyro 视口、烟雾与边界](topics/05A-1-Pyro视口、烟雾与边界.md)
- [火焰、散度与爆炸源](topics/05A-2-火焰、散度与爆炸源.md)
- [烟雾混合、自建场与细节控制](topics/05A-3-烟雾混合、自建场与细节控制.md)
- [Gas 微解算器与速度场](topics/05A-4-Gas微解算器与速度场.md)
- [Pyro 源、栅格化与后处理](topics/05A-5-Pyro源、栅格化与后处理.md)

---

[← DOP动力学框架与四大解算器](05-DOP动力学框架与四大解算器.md) · [Vellum解算器与全约束百科 →](05B-Vellum解算器与全约束百科.md) · [Houdini 目录](README.md) · [DCC](../README.md)
