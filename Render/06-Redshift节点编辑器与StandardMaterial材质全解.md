[DCC](../README.md) · [Render 目录](README.md)

# 06 · Redshift 节点编辑器与 Standard Material 材质全解

[Cinema 4D Node Editor 与 Redshift 节点心法](#s-099c7368e) · [Redshift Standard Material 10 大模块深度百科](#s-317b5e48f) · [Redshift 核心着色器工具矩阵](#s-f15b16c98) · [材质全流程自检清单](#s-0253363bc)

> [!NOTE]
> **本章定位**
> 1. **彻底告别旧版工作流**：梳理 Cinema 4D 2024–2026 原生 **Node Editor**（取代旧版 XPresso Shader Graph）的高效操盘、端口降噪与 **`Group → Propagate Port → Start Node → Asset`** 版本化材质封装流水线。
> 2. **Standard Material 物理百科**：以现代 **Automatic Sampling** 与 **OCIO / ACEScg** 为基准，逐层拆解 **10 大模块** 的能量守恒流向与实战参数，同步衔接 **OpenPBR Surface** 演进标准，并逐项修正高频技术误区（`Thin Walled` 正反逻辑、`Extra Roughness` 钳制公式、`Dispersion` 阿贝数与 `Beer-Lambert` 体积消光）。
> 3. **着色器工具矩阵**：彻底 **`Color Layer` Porter-Duff 12 模式方向**、拆解 **`RS Material Blender` 关闭 Additive 变黑根因**、规范 **`Texture Sampler` + `UDIM / UVTILE`** 模板与 OCIO 要点，并补全 `User Data` / `State` / `Ray Switch` / `Curvature` / `AO` 实用工具库。
> - **前置与关联**：光学原理与 BRDF 见 [PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)；OCIO 色彩管线见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)；采样与透明深度优化见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)；贴图源头绘制见 [Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)；多通道输出衔接 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)。

---

<a name="s-099c7368e"></a>

## 一、Cinema 4D Node Editor 与 Redshift 节点心法

<a name="s-a6f7e4f60"></a>

### 1.1 新版 Node Editor vs 旧版 XPresso Shader Graph

自 Cinema 4D 2023+ 与 Redshift 3.5+ 起，原生 **Node Editor** 已成为常用选择的材质编辑环境；旧版 **Redshift Shader Graph（Legacy）** 处于淘汰维护状态，新建工程严禁混用。

| 对比维度 | 新版 C4D Node Editor（默认 / 推荐） | 旧版 Redshift Shader Graph（Legacy） |
| :--- | :--- | :--- |
| **底层架构** | C4D 原生 Neutron 节点框架（支持 `Scene` / `Material` / `Capsule` 三模式切换） | 传统 XPresso 架构（仅支持旧式材质图） |
| **默认主力材质** | **`Standard Material`**（2025+ 同步演进 **`OpenPBR Surface`**） | 旧版 `RS Material`（能量守恒弱，已不推荐） |
| **节点创建效率** | **`C`** 键秒唤 **Node Commander**（支持模糊匹配与资产分类过滤） | 左侧目录检索后手动拖拽 |
| **单节点调试** | 原生 **`S`（Solo Node）** 按钮，直接在 IPR 视口独奏预览任意中间节点/端口 | 须手动临时改连线到 Output 才能看遮罩 |
| **可视化排版** | **`Scaffold`（脚手架分组框）** + **`Notes`（便笺）** + **`Wire Rerouter`（路由点）** | 基础分组框，大网络排版能力弱 |
| **团队复用封装** | **`Group` + `Propagate Port` + `Start Node` + `Convert to Asset`（含版本管理）** | 仅支持简单节点拷贝，无版本化资产体系 |
| **性能热力图支持** | `Debug > Heat Map` **仅支持 Scene Nodes，明确不支持 Redshift 材质节点** | 无热力图 |

> [!WARNING]
> **性能调试避坑：`Heat Map` 不支持 Redshift 材质**
> 节点编辑器菜单中的 `Debug > Heat Map`（性能热力图）是给 C4D 原生 Scene Nodes 几何计算节点设计的，**对 Redshift 材质节点完全无效**。排查 Redshift 材质耗时应使用 Redshift 渲染设置的 **AOV / Bucket 渲染时间监控** 与 `Solo` 逐节点隔离测试（采样与性能诊断详见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)）。

---

<a name="s-810b12a6f"></a>

### 1.2 界面降噪与首选项推荐配置

在 `Preferences > Node Editor` 中配置全局默认值（单个编辑窗口也可独立覆盖）：

- **关闭 `Preview for New Nodes`（新建节点缩略图预览）**：包含数十上百个节点的复杂材质每次调参都会触发全图缩略图重绘，极度拖慢交互响应；建议全局关闭，仅对核心 `Texture Sampler`、`Ramp` 或 `Maxon Noise` 手动按需开启预览。
- **开启 `Grid` 与 `Snap to Grid`**：强制节点与连线转折点对齐网格，维持工程可读性。
- **开启 `Navigator`（小地图）与 `Info`（底部信息栏，勾选 `IDs`）**：选中任意端口时，底部 `Info` 栏会实时显示精确的**端口数据类型**（`Color` / `Float` / `Vector` / `String`）与底层资产 ID，是排查隐式转换和报错的第一入口。
- **常开 `Errors`（错误红框高亮）**：遇到类型不兼容、断链或无效属性名时节点立即亮红框，配合底部 `Info` 栏精准定位根因。

---

<a name="s-eb0c8bcb4"></a>

### 1.3 高频效率操作与快捷键速查表

| 高频操作场景 | 快捷键 / 菜单入口 | 实战细节与避坑提示 |
| :--- | :--- | :--- |
| **秒速搜索建节点** | **`C`**（或顶部 `+` 号） | 唤出 **Node Commander**；输入关键词后按 **`Shift + Tab`** 从搜索框跳到候选列表，**`Esc`** 关闭（自动保留上次过滤词）。 |
| **单节点独奏预览** | 点击节点 **`S`** 图标 / `Node > Solo Node` | 仅评估选中节点及其上游，直接输出到 Redshift RenderView；**调试 Noise、Ramp、Curvature、Mask 动态范围的第一神器**，再点一次 `S` 退出。 |
| **保留连线复制** | `Ctrl/Cmd + 拖拽` 或 `Edit > Duplicate` | 完整保留被选节点之间的内部拓扑连线。 |
| **画布导航定位** | `1` + 拖拽平移 / `2` + 拖拽缩放 / `Frame Selected` / `Frame All` / `Zoom 100%` | 复杂网络迷路时一键居中选中节点或还原 `100%` 清晰比例。 |
| **链路追踪与跳转** | `Select Upstream` / `Select Downstream` / `Go to Connected Node` / `Disconnect` | 面对跨屏长连线，选中端口后右键 **`Go to Connected Node`** 可瞬间跳转并居中对端节点。 |
| **端口清理与瘦身** | `Show Connected Ports` / `Remove Unused Ports` / `Remove Unused Nodes` / `Fold All Ports` / `Arrange Selected/All Nodes` | `Standard Material` 端口极多，连线完成后用 **`Show Connected Ports` / `Remove Unused Ports`** 一键收拢视图。**注意**：若按 `Delete` 彻底删除了某个输入端口，须右键节点选择 **`Add Input`** 找回，而非 `Show All Ports`。 |
| **分组框与注释** | `Create > New Empty Scaffold` / `Group in Scaffold` / `New Note` / `Wire Rerouter` | 节点拖入/拖出 `Scaffold` 自动增减归属；右键 **`Shrink to Fit`** 紧贴收边；按 `Del` **仅删脚手架不删内部节点**，全删需选 `Delete Scaffold and Contents`；可随时右键 `Convert Scaffold to Group`。 |
| **剪贴板定格常量** | `Create > Create Value Node from Clipboard` | 把复制的参数数值直接生成为独立 `Value` 常量节点，便于一处驱动多处联动。 |

---

<a name="s-d7806a47b"></a>

### 1.4 复杂材质封装与版本化资产流水线

当一个程序化材质超过数十个节点，但艺术家日常只需调节 `3–6` 个核心艺术参数（如底漆色、划痕密度、做旧强度、清漆粗糙度）时，采用标准 **4 步封装流**：

```mermaid
flowchart LR
    S1["1. 打包节点组<br/>选中核心节点 → Group Nodes"] --> S2["2. 向外暴露参数<br/>进组右键目标端口 → Propagate Port"]
    S2 --> S3["3. 锁定面板入口<br/>退组选中该组 → Node > Start Node (绿框)"]
    S3 --> S4["4. 版本化资产入库<br/>Assets > Convert to Asset (1.0 / 1.1...)"]
    S4 -. "拆包二次开发" .-> S5["Edit Asset as Group<br/>(加密资产不可拆)"]
```

1. **打包成组（`Group Nodes`）**：框选所有核心逻辑节点（通常将最终 `Output` 留在组外，或按需整体封装），执行 `Group Nodes`。
2. **暴露可控端口（`Propagate Port`）**：双击组（或点击文件夹图标）进入组内 → 右键需要暴露给外部面板的参数端口 → 点击 **`Propagate Port`**。
3. **指定起始节点（`Start Node`）**：通过顶部面包屑路径退出组 → 选中该 Group 节点 → 执行 **`Node > Start Node`**（未选中状态下外框变为**绿色**）。此后只要在材质管理器单击该材质球，属性管理器的 `Inputs` 页签**只呈现暴露的这几个核心滑块**，彻底告别在节点海里翻找参数。
4. **转为版本化资产（`Convert to Asset`）**：选中组 → `Assets > Convert to Asset`，设定 `Name`、`Version`（如 `1.0`）、`Category` 与 `Database`（选 `Preferences/userrepository` 供本机跨项目复用，或选 `Scene` 随工程文件打包交付）。日后迭代更新执行 **`Save New Version`**，老工程实例可在属性面板无缝自由切换历史版本；如需修改未加密资产，先执行 **`Edit Asset as Group`** 拆包。

---

<a name="s-d109e1998"></a>

### 1.5 Redshift 材质节点搭建 6 大心法

1. **左到右单向数据流 + 彩色 `Scaffold` 分区**：严格遵循 `UV/投射 → 贴图/程序噪波 → 重映射 (Color Correct / Ramp / Change Range) → 混合器 → Standard Material → Output` 走向，用不同色标的 `Scaffold` 分隔 `Base`、`Roughness`、`Bump`、`Mask` 四大区块。
2. **所有黑白控制图先 `Solo` 检查动态范围**：凡是连入 `Roughness`、`Metalness`、`Bump`、`Layer Mask` 的灰度图，必按 `S` 独奏检查灰阶分布，用 `Ramp` 或 `Change Range` 精准压实目标区间，杜绝盲调数值。
3. **严防隐式类型转换与 Alpha 丢失**：随时对照底部 `Info` 栏核对 `Float` / `Color` / `Vector` 类型；从 `Texture Sampler` 取 Alpha 通道必须使用 **`Color Splitter`**（取 `Out A`）或展开输出端口显式拉出 `A`。
4. **单源驱动多通道（保持物理关联）**：同一张脏旧/划痕遮罩应同时分叉驱动 `Base Color` 变暗/褪色、`Roughness` 升高与微弱 `Bump` 凹陷，真实感远高于各通道各自为战。
5. **交付前做图面与显存瘦身**：执行 `Remove Unused Nodes`（防止游离孤立的贴图节点白占显存）+ `Show Connected Ports` + `Arrange All Nodes`。
6. **克制材质球混合，优先贴图级混合**：同一类物理表面（如带灰尘/锈迹/涂鸦的金属板）优先用 `Color Layer` 与 `RS Bump Blender` 在**单颗 `Standard Material`** 上游完成混合；只有跨物理着色模型（如透明玻璃上贴不透明金属箔）才上 `RS Material Blender`。

---

<a name="s-317b5e48f"></a>

## 二、Redshift Standard Material 10 大模块深度百科

**看图**　固定照明和基础色，比较介质与导体的反射着色。中间灰适合表示混合覆盖的像素，纯金属和裸露涂层通常分别处理。

| 金属度 0 | 金属度 0.5 | 金属度 1 |
| :---: | :---: | :---: |
| ![金属度 0](../media/527fb401413d21.png) | ![金属度 0.5](../media/868b9dc17e2882.png) | ![金属度 1](../media/0d20ab24110b56.png) |

**看图**　看反射中灯箱的边界。粗糙度增加时高光会变宽，峰值变低，不能把高光变暗直接解释成反射能量消失。

| 粗糙度 0 | 粗糙度 0.25 | 粗糙度 0.75 |
| :---: | :---: | :---: |
| ![粗糙度 0](../media/c0a7140c872046.png) | ![粗糙度 0.25](../media/6b70809a0bf7ec.png) | ![粗糙度 0.75](../media/fdc26d594ddb61.png) |

**看图**　对次表面散射先核对模型尺寸，再调 Scale。观察薄处的透光和厚处的颜色，避免为了提亮整体而过度放大散射距离。

| Scale 0.25 | Scale 1 | Scale 5 |
| :---: | :---: | :---: |
| ![Scale 0.25](../media/d31349e41f3f7d.png) | ![Scale 1](../media/8b7824d6274e4d.png) | ![Scale 5](../media/23ae1595d5aabb.png) |

**看图**　在布料褶皱上看掠射角的亮度。Sheen 提供额外的纤维反射层，修改它时保持 Base 和灯光不变。

| Sheen 0 | Sheen 0.5 | Sheen 1 |
| :---: | :---: | :---: |
| ![Sheen 0](../media/1440c9cfb18fd7.png) | ![Sheen 0.5](../media/7e9132c82cdec5.png) | ![Sheen 1](../media/13392cb420986d.png) |

<a name="s-06574a88f"></a>

### 2.1 分层物理架构与能量守恒流向

Redshift `Standard Material` 严格基于 **PBR 分层能量守恒（Layered Energy Conservation）** 构建，入射光自表层向内部逐级穿透：**上层优先消耗反射/散射能量，底层自动获得剩余能量**，彻底杜绝旧版 `RS Material` 容易出现的“漫反射 + 反射 > 100% 违背物理发光”的失真。

```mermaid
flowchart TD
    IN["入射光线 Incoming Light"] --> COAT["1. Coat 清漆层<br/>(独立 IOR / Roughness / Bump / Anisotropy)"]
    COAT -- "透射剩余能量" --> SHEEN["2. Sheen 织物绒毛层<br/>(掠射角微纤维柔和反向散射)"]
    SHEEN -- "透射剩余能量" --> FILM["3. Thin Film 薄膜干涉层<br/>(IOR + Thickness nm 视角虹彩)"]
    FILM --> REFL["4. Base Reflection 主镜面反射<br/>(多散射 GGX BRDF / IOR / Metalness)"]
    REFL -- "Metalness = 1 导体全表面反射" --> OUT["Surface Output + Emission 自发光"]
    REFL -- "Metalness = 0 电介质透射进入体内" --> BODY{"体部分配权重 (能量守恒)"}
    BODY -- "Transmission Weight" --> TRANS["5. Transmission 折射透射<br/>(Beer-Lambert 吸收 + 单次散射 / 色散)"]
    BODY -- "Subsurface Weight" --> SSS["6. Subsurface 次表面散射<br/>(Random Walk / Thin Walled 背光半透明)"]
    BODY -- "剩余权重" --> DIFF["7. Base Diffuse 漫反射<br/>(Oren-Nayar / d'Eon 粗糙漫射)"]
    TRANS & SSS & DIFF --> GEO["8. Geometry 后处理<br/>Overall Tint (光照后染色) & Opacity (几何透空)"]
    GEO --> OUT
```

> [!TIP]
> **现代版本两大校准（Redshift 2026–2027+ / C4D 2025–2026+）**
> 1. **Automatic Sampling 全局接管局部 `Samples`**：早期版本教程常要求分别手调 Reflection、Transmission、SSS、Sheen、Coat 五处的 `Samples`。现代 Redshift 默认开启 **Automatic Sampling**，所有材质内部局部采样均由渲染设置的 **`Adaptive Error Threshold`** 统一智能分配（UI 中局部 Samples 默认灰显隐藏）；除非明确切回手动 Override，否则**无需逐材质调节局部 Samples**（详见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)）。
> 2. **`OpenPBR Surface` 成为默认材质标准**：Redshift 2026–2027 已在多宿主应用中将行业统一标准 **OpenPBR Surface** 确立为新建材质的默认基准（强化了 Coat Darkening 清漆致暗物理、改进 Fuzz/Sheen 能量守恒与跨软件 MaterialX 互通），并同步升级至 **OCIO 2.5.x** 色彩管理管线。本章确立的 10 大物理分层原理与 OpenPBR 完全一脉相承。

---

<a name="s-435d563d6"></a>

### 2.2 10 大参数模块逐项深拆

<a name="s-b23afa4e8"></a>

#### 模块 1：Base（基础漫反射与金属度）

| 核心参数 | 物理含义与实战要点 |
| :--- | :--- |
| **`Color` & `Weight`** | 非金属（`Metalness = 0`）时控制漫反射反照率（Albedo，sRGB 避免纯黑 `<30` 或纯白 `>243`）；**`Metalness > 0` 时转变为控制金属正视镜面反射色（$F_0$）**。若 `Metalness = 1` 且 `Base Color = 纯黑`，金属主体会几乎全黑（仅剩微弱边缘光）。 |
| **`Diffuse Model`** | **`Oren-Nayar`**（默认）：配合 `Diffuse Roughness`（`0` 退化为传统 Lambert，`1` 模拟石膏、陶土、粉尘、粗布的平坦亮边感）。<br/>**`d'Eon Lambertian Spheres`**：专为极度多孔、粉尘厚重表面设计，饱和度更高、明暗过渡更柔和。 |
| **`Metalness`** | `0` = 电介质（绝缘体），`1` = 纯金属（导体）。物理写实资产应尽量非 `0` 即 `1`，仅在锈蚀/脏旧过渡遮罩边缘取中间值（底层光学参见 [PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)）。 |

> [!TIP]
> **金属物理精确配色技巧：艺术双色 vs 复折射率 $(n, k)$**
> - **艺术化导体（默认）**：`Base Color` 控正面反射色，`Reflection Color` 控掠射边缘色（Edge Tint）。
> - **物理实测金属**：当需要还原铜、金、铝、钛的真实光谱反射曲线时，创建 **`IOR to Metal Tints`** 节点，填入该金属的 RGB 实测复折射率 $(n, k)$，即可自动换算输出 `Base Color` 与 `Edge Tint`，直接接入 Standard Material 对应端口。

---

<a name="s-a8f02fb68"></a>

#### 模块 2：Reflection（主镜面反射，多散射 GGX）

- **`Color` & `Weight`**：
  - **非金属要点**：保持 **`Reflection Color = 纯白`、`Weight = 1.0`**。现实中几乎不存在无菲涅耳反射的物体；想降低反光感，应**提高 `Roughness`** 或微调 `IOR`，不要靠拉低 `Weight` 破坏能量守恒。
  - **金属行为**：`Metalness = 1` 时，`Reflection Color` 仅对**掠射边缘高光**染色（将其设为纯黑只会压暗金属轮廓边，不会关闭金属整体反射）。
- **`Roughness`（粗糙度）**：`0` 镜面抛光，`1` 极度磨砂。微表面粗糙度增加使反射光向半球弥散（潮湿地面变暗变亮正是因为水膜填平微观孔隙、大幅降低了表层 Roughness 并增加了内部多次吸收）。
- **`IOR`（折射率）**：通过菲涅耳公式控制电介质正入射反射率 $F_0 = \left(\frac{n-1}{n+1}\right)^2$ 与全角度反射曲线。常见参考：真空/关闭介质反射 `1.0`、水 `1.333`、塑料/漆面/普通玻璃 `1.45–1.60`、蓝宝石/水晶 `1.70–1.77`、钻石 `2.418`。
- **`Anisotropy` & `Rotation`（各向异性与旋转）**：沿切线轴向拉伸高光（拉丝不锈钢、车床金属、黑胶唱片、发丝）。**必要前提：`Roughness` 必须 `> 0` 才会生效**；`Rotation` 取值 `0–1` 对应 `0°–360°`，接入径向渐变贴图即可精准做出圆盘径向拉丝高光。

---

<a name="s-bf7e5c9f8"></a>

#### 模块 3：Transmission（折射、Beer-Lambert 吸收、单次散射与色散）

- **几何前提**：实心玻璃/液体/玉石必须使用**闭合双面带厚度模型**；单面玻璃窗格必须去 `Geometry` 模块勾选 **`Thin Walled`**。
- **`Color` & `Weight`**：`Weight = 1` 全透明折射。**若要使用 `Depth > 0` 体积散射或叠加 SSS，建议先把 `Transmission Color` 设为纯白**再调参。
- **`Extra Roughness`（额外折射粗糙度，范围 `[-1, 1]`）**：允许透射模糊度独立偏离表面反射模糊度（例如外部抛光光滑但内部磨砂浑浊，或外磨砂内清透）。

$$\text{Transmission Roughness} = \text{clamp}(\text{Reflection Roughness} + \text{Extra Roughness},\ 0,\ 1)$$

> [!WARNING]
> **#1：`Extra Roughness` 是加法钳制，不是减法差值！**
> 早期中文译文将英文 *"more or less blurry"* 漏译为"更模糊或更模糊"，且将示例表 `Reflection Roughness = 0.2` 叠加 `Extra Roughness = 0.5` 错算为 `0.3`。正确计算严格遵循**相加并钳制到 `[0, 1]`**：

> | `Reflection Roughness` | `Extra Roughness` | 实际 `Transmission Roughness` | 视觉材质特征 |
> | :---: | :---: | :---: | :--- |
> | `0.0` | `0.0` | **`0.0`** | 清澈光学玻璃（表里俱锐） |
> | `0.2` | `-0.2` | **`0.0`** | 表层微雾但内部通透 |
> | `0.5` | `-0.4` | **`0.1`** | 外磨砂反光 + 内部较清晰 |
> | `0.2` | `+0.5` | **`0.7`** *(：非 `0.3`)* | 外壁抛光清亮 + 内部重度磨砂毛玻璃 |
> | `0.6` | `+0.6` | **`1.0`** *(钳制封顶)* | 内部完全雾化漫透 |

- **`Depth` + `Scatter Color` + `Scatter Anisotropy`（Beer-Lambert 体积消光与单次散射）**：
  光线穿透厚度 $d$ 的均质吸收介质时，透射率遵循 **Beer-Lambert（比尔-朗伯）定律**：

  $$T(d) = e^{-\sigma_a d}$$

  - **`Depth = 0`**：退化为无厚度感的纯表面染色，不计算体积吸收与散射。
  - **`Depth > 0`（单位 = 场景单位）**：定义光线穿透距离 `Depth` 后刚好衰减到 `Transmission Color` 的饱和吸收深度；厚度越超 `Depth` 颜色越深直至趋黑，因此 **`Depth` 越大介质越清透、越小越浓郁**。
  - **`Scatter Color`（仅 `Depth > 0` 生效）**：模拟介质内悬浮微粒的单次散射（牛奶、果汁、翡翠、果冻、深海浑水），纯黑 = 无散射。

> [!WARNING]
> **#2：Beer-Lambert 消光与“先白 Trans 再调 Scatter”的物理校准**
> 当 `Transmission Color = 纯白`（吸收系数 $\sigma_a = 0$）且 `Scatter Color = 纯黑`（散射为 0）时，介质既不吸收也不散射，`Depth` 数值不会产生视觉变化——这并非“先算 Scatter 再叠 Trans”的先后图层叠加，而是 Beer-Lambert 体积消光（吸收 + 散射）同时归零的物理结果。
> - **实战黄金调参顺序**：① 保持 `Transmission Color = 纯白`；② 将 `Depth` 设为接近物体真实特征厚度（如玻璃杯壁厚或玉镯厚度）；③ 调整 `Scatter Color` 与 `Scatter Anisotropy`（正值前向散射更晶莹透亮，负值反向散射呈乳白磨砂感）定出浑浊质感；④ 最后微调 `Transmission Color` 叠加入射吸收的透射色调。

- **`Dispersion`（色散，光学阿贝数 Abbe Number）**：
  - `0` 为关闭色散；开启后对应真实光学**阿贝数 $V_d$**——**数值越小，红蓝折射率差异越大、彩虹色散越剧烈；数值越大，色散越克制**。
  - 开启色散会大幅增加彩色噪点，通常需要收紧全局 `Adaptive Error Threshold` 采样阈值。

> [!WARNING]
> **#3：`Dispersion`（阿贝数）真实物理值校准**
> 切勿误信“玻璃从 10 起步、钻石约为 70”的过时资料：
> - **燧石 / 高铅水晶玻璃**：`25 – 35`（强火彩水晶吊灯）；
> - **真实钻石**：约 **`55.3`**（钻石火彩耀眼源于极高折射率 `IOR = 2.418` 带来大角度色偏分离，而非阿贝数 70）；
> - **普通冕玻璃 / 水**：`50 – 65`（水约 `55`）；
> - **艺术夸张值**：在 Redshift 中设 `10 – 20` 仅用于赛博/商业特效级夸张彩虹色散。

- **`Advanced > Transmission Shadow`（透明阴影控制，仅关闭 `Thin Walled` 时生效）**：
  - **`Fresnel Affects Shadow`**：
    - `On (No Internal Reflections)`（默认）：兼顾物理真实与穿透亮度，避免厚玻璃阴影死黑；
    - `On`：计入菲涅耳与内部反射，自带“中间透亮、边缘压暗”的高性价比**伪焦散感**；
    - `Off`：忽略菲涅耳衰减，阴影深浅完全交由 `Shadow Opacity` 手动控制。
  - **`Shadow Opacity`（`-1` 至 `1`）**：若开启了真实光子焦散（Caustics），**务必将此项设为 `1.0`**（纯黑实影），否则直通阴影与焦散叠加会导致底部双重过曝；不开焦散且觉得玻璃阴影过重时，可将值拉至负值（`-1` 为完全无阴影）。

---

<a name="s-81d89c8bf"></a>

#### 模块 4：Subsurface Scattering（次表面散射 SSS）与 Thin Walled Translucency

- **核心尺度公式**：

$$\text{RGB 各通道平均散射距离} = \text{Subsurface Radius (RGB)} \times \text{Subsurface Scale (场景单位)}$$

  实战规范：将 `Radius` 保持在 `[0, 1]` 之间作为各波段穿透比例（例如人类皮肤红光穿透最深、绿次之、蓝最浅，约 `(0.75, 0.35, 0.10)`），统一通过 `Scale` 匹配场景真实物理尺度（厘米/米）。当 `Subsurface Weight = 1.0` 时，SSS 完全接管原有漫反射通道。

- **三种 SSS 追踪模式决策矩阵**：

| SSS 模式 | 物理真实度 | 计算速度 | 渐进渲染（IPR） | Light Group 支持 | 适用场景与核心坑点 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`Random Walk`（默认首选）** | 最高（真体积路径追踪，薄耳/指缝透光极佳） | 较慢 | ✅ 支持 | ✅ 支持 | 皮肤、蜡烛、玉石、水果；**唯一支持 `Subsurface Anisotropy`**（`-1` 磨砂乳白 ~ `+1` 晶莹通透）。**坑点：模型穿插、重叠面或非闭合开放边界易出黑斑！** |
| **`Ray-Traced Diffusion`** | 高（稳定无闪烁） | 中 | ✅ 支持 | ✅ 支持 | 模型存在轻度穿插无法修模时的稳健备选；散射半径越大越吃采样。 |
| **`Point-Based Diffusion`** | 低（历史遗留） | 最快 | ❌ 不支持（IPR 自动回退 RT，导致预览与成图不符） | ❌ **不支持（落入 `_other`）** | 仅老项目兼容；动画易闪烁且无法对象间防串色。 |

- **`Include Mode = Self Only`**：阻断相邻两个 SSS 物体（如手指贴近脸颊、紧挨的葡萄）之间互相“漏色串光”。

> [!WARNING]
> **#4：`Thin Walled` 正反开关逻辑与薄壁背光投影避坑**

> - **`Geometry > Thin Walled` 默认关闭（Disabled）**：物体作为**实心双面介质**，折射光线发生真实斯涅尔弯折与扭曲，SSS 执行三维体积散射。
> - **`Geometry > Thin Walled` 启用（Enabled）**：物体作为**无限薄单层壳体**——折射光线**直穿不弯曲**（保留表面菲涅耳反射，自动禁用色散），同时将 **Subsurface 模块自动切换为薄壁背光半透明（Thin Walled Translucency）**，零厚度高性能渲染树叶、纸张、灯罩、薄窗帘。
> - **树叶/纸张接不住投影的隐蔽坑**：由于能量守恒，开启 `Thin Walled` 后若把 `Subsurface Weight` 拉到 **`1.0`**，正面漫反射会被彻底清零，导致树叶正面**完全无法接收自身或其他物体的投影**！实战务必将 `Subsurface Weight` 控制在 **`0.3 – 0.6`**，平衡正面受光投影与背面透光。

---

<a name="s-3c2f8d53c"></a>

#### 模块 5 – 10：表层特效、自发光与几何后处理速查

| 模块 | 核心参数与物理用途 | 实战配方与关键避坑 |
| :--- | :--- | :--- |
| **5. `Sheen`**<br/>（织物绒毛） | `Color` / `Weight` / `Roughness`；模拟天鹅绒、麂皮、丝绸、细尘在掠射角产生的柔和反向微纤维散射。 | `Roughness` 越高绒毛光泽铺展越柔散；低值紧贴轮廓呈锐利细绒边。 |
| **6. `Thin Film`**<br/>（薄膜干涉） | `IOR`（水膜 `1.333`、肥皂泡 `~1.4`）+ `Thickness`（厚度，单位 **纳米 `nm`**）；模拟肥皂泡、路面油膜、甲虫鞘翅、增透镀膜与高温回火金属的视角虹彩。 | 固定单一厚度只能出单色偏移；务必将柔和 `Maxon Noise` 经 `Change Range` 映射到 **`200 – 800 nm`** 接入 `Thickness`，生成自然流动的彩虹干涉膜。 |
| **7. `Coat`**<br/>（清漆与双清漆） | 覆盖于最顶端的独立透明反射层，支持独立 `Coat Bump`、`Coat Roughness`、`Coat IOR`（`1.0` 关闭）、`Coat Anisotropy` 与 `Coat Color`。 | **分层画法**：底层接木纹/碳纤维凹凸 + `Coat Bump` 留空 = 光滑厚漆包覆凹凸；反之 `Coat Bump` 单独接细腻划痕图 = 表层微划伤。<br/>**双清漆方案**：`Standard Material` 原生仅含 **1 层 Coat**；需金属颗粒 + 多层清漆/局部水膜时，改用 **`RS Car Paint`**（原生 Metallic Flakes + Clear Coat）或用 **`RS Material Blender`** 在顶层叠加纯清漆材质。 |
| **8. `Emission`**<br/>（自发光） | `Color × Weight` 控制表面发光辐射率。 | **核心机理**：Redshift 中自发光照亮周围物体**完全走 Global Illumination（GI）**，不计入 Direct Diffuse Lighting（详见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)）；大面积主照明请用 Area / Mesh Light 控噪（见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)）。ACES 1.0 下纯白发光变灰问题见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)。 |
| **9. `Geometry`**<br/>（几何/不透明度/凹凸） | `Opacity`（白不透、黑全透）、`Thin Walled`（薄壁总开关）、`Bump Map`（接 `RS Bump Map` / `RS Bump Blender`）、`Overall Tint`（光照后染色）。 | ① **树叶/铁丝网/羽毛严禁直接用 `Opacity`**（受限于 `Transparency` 追踪深度，多层叠加变死黑且极慢），务必改用 **`RS Sprite`** 节点做硬件级纯镂空！<br/>② 用 `Overall Tint` 乘入 `RS Ambient Occlusion` 压暗缝隙时，**务必取消勾选 `Affects Emission`**，防止发光灯带/屏幕被 AO 误压黑！ |
| **10. `Advanced`**<br/>（高级开关） | `Convert Glossiness to Roughness`、`Opacity Affects Alpha Channel`、`Block Volumes in Subsurface Medium`。 | ① 一键反相旧素材库 Glossiness 贴图；<br/>② 关闭 `Opacity Affects Alpha` 可强制半透明材质输出纯白实心 Alpha 占位；<br/>③ 开启 **`Block Volumes in Subsurface Medium`** 可阻止场景全局雾/体积雾穿插进 SSS 物体内部产生脏污伪影。 |

---

### 透射材质的动态对照

在运动中观察玻璃的厚薄变化。先看光线穿过介质后的颜色，再看散射方向与色散。固定几何尺度和曝光，避免把投影面积变化当成吸收强度变化。

**透射深度与散射颜色**

[![透射深度与散射颜色 1](../media/75fe557a9a1afc.jpg)](../media/75fe557a9a1afc.mp4) · [查看 MP4 · 1.4 MB](../media/75fe557a9a1afc.mp4)

[![透射深度与散射颜色 2](../media/5f7b3bf6345d38.jpg)](../media/5f7b3bf6345d38.mp4) · [查看 MP4 · 1.3 MB](../media/5f7b3bf6345d38.mp4)

**散射方向**

[![散射方向 1](../media/01b807e54eeb0b.jpg)](../media/01b807e54eeb0b.mp4) · [查看 MP4 · 0.9 MB](../media/01b807e54eeb0b.mp4)

[![散射方向 2](../media/1f7d255a26e5ce.jpg)](../media/1f7d255a26e5ce.mp4) · [查看 MP4 · 1.2 MB](../media/1f7d255a26e5ce.mp4)

**色散**

[![色散 1](../media/05797feae904ae.jpg)](../media/05797feae904ae.mp4) · [查看 MP4 · 0.7 MB](../media/05797feae904ae.mp4)

<a name="s-f15b16c98"></a>

## 三、Redshift 核心着色器工具矩阵

**看图**　用灰度遮罩混合两个完整的材质时，先把两层替换为容易区分的纯色，确认遮罩方向再恢复真实材质。

![Material Blender 网络](../media/24d7b72a9c8599.png)

**看图**　使用 Color Layer 混合纹理时，先检查上下层的顺序、Alpha 和混合模式。若要在两种完整的着色响应之间切换，再使用材质混合。

| 图层设置 | 图层输出 |
| :---: | :---: |
| ![图层设置](../media/eff95e81d692f2.png) | ![图层输出](../media/00b7c51ed0c4c0.png) |

<a name="s-474e0a0f5"></a>

### 3.1 `Color Layer` 与 Porter-Duff 12 模式彻底

`Color Layer` 负责在单颗 `Standard Material` 上游叠加最多 8 层纹理与程序遮罩：
- **`Color Blend Mode`**：与 Photoshop 完全一致的 RGB 混合算子（`Normal`、`Multiply`、`Screen`、`Overlay`、`Add`、`Difference` 等），由 `Layer Mask` 控制不透明度。
- **`Overlay Mode`（Porter-Duff Alpha 合成规则）**：控制两个均携带独立 Alpha 通道的图层如何裁切、遮挡与合并轮廓。

> [!WARNING]
> **#5：彻底理清 Porter-Duff 中 `Src` 与 `Dest` 方向**
> 严格定义如下（以“上方 Logo 贴花叠在下方底图上”为例）：
> - **`Src`（Source，记为 $A$）** = **当前叠加层**（上层，如 Logo 图层，透明度 $\alpha_A$）；
> - **`Dest`（Destination，记为 $B$）** = **已有底层累积结果**（下层，如底色/底图，透明度 $\alpha_B$）。
> - **`Out`** 不是“取 $A$ 的反相”，而是**用 $B$ 的反向去裁切 $A$**，即 $A(1-\alpha_B)$；**`DestOut`** 才是用 $A$ 的反向去裁切 $B$，即 $B(1-\alpha_A)$（橡皮擦挖洞效应）。

| Porter-Duff 模式 | 颜色合成公式 | 合成 Alpha 公式 | 实战直观含义与高频用途 |
| :--- | :--- | :--- | :--- |
| **`Over`（默认）** | $A + B(1-\alpha_A)$ | $\alpha_A + \alpha_B(1-\alpha_A)$ | **$A$ 盖在 $B$ 上**，合并两者可见区域；标准贴花、Logo、多层纹理叠加 |
| **`DestOver`** | $B + A(1-\alpha_B)$ | $\alpha_B + \alpha_A(1-\alpha_B)$ | **$B$ 盖在 $A$ 上**（与 `Over` 合并 Alpha 相同，但遮挡前后相反）；在已有图案**下方**补垫底纹 |
| **`Atop`** | $A\alpha_B + B(1-\alpha_A)$ | $\alpha_B$ | **剪贴蒙版！** 严守 $B$ 的外轮廓 Alpha，仅在 $B$ 内部绘制 $A$（如在镂空字内部加污渍/条纹不溢出） |
| **`DestAtop`** | $B\alpha_A + A(1-\alpha_B)$ | $\alpha_A$ | 反向剪贴蒙版：严守 $A$ 的外轮廓 Alpha，仅在 $A$ 内部显示 $B$ |
| **`In`** | $A\alpha_B$ | $\alpha_A\alpha_B$ | 交集保留 $A$：仅留 $A$ 落在 $B$ 内部的部分（用底层 Alpha 抠出上层纹理） |
| **`DestIn`** | $B\alpha_A$ | $\alpha_A\alpha_B$ | 交集保留 $B$：仅留 $B$ 落在 $A$ 内部的部分（用上层 Alpha 当蒙版裁切底层） |
| **`Out`** | $A(1-\alpha_B)$ | $\alpha_A(1-\alpha_B)$ | 仅留 $A$ 落在 **$B$ 外部**的部分（避开底层已绘区域在外围叠加） |
| **`DestOut`** | $B(1-\alpha_A)$ | $\alpha_B(1-\alpha_A)$ | **橡皮擦挖洞！** 仅留 $B$ 落在 **$A$ 外部**的部分（用上层形状在底层挖空） |
| **`Src`** | $A$ | $\alpha_A$ | 仅输出上层 $A$（彻底丢弃底层 $B$，调试隔离单层） |
| **`Dest`** | $B$ | $\alpha_B$ | 仅输出底层 $B$（彻底忽略当前层 $A$） |
| **`Xor`** | $A(1-\alpha_B) + B(1-\alpha_A)$ | $\alpha_A + \alpha_B - 2\alpha_A\alpha_B$ | 异或镂空：只保留 $A$ 与 $B$ 互不重叠的区域，重叠交集直接变全透 |
| **`Clear`** | $0$ | $0$ | 颜色与 Alpha 全部清零为完全透明 |

---

<a name="s-ff903ffa5"></a>

### 3.2 `RS Material Blender`（材质混合器与“关闭 Additive 变黑”排错）

`RS Material Blender` 通过权重 $w$（`Blend Color`，白 `1` = 全显示该 Layer，黑 `0` = 不显示）将最多 **6 个子材质层** 混合到 `Base Material` 上，支持两种数学模式：

- **非 Additive（默认，能量守恒线性插值 Lerp）**：

$$M_{\text{out}} = M_{\text{base}} \cdot (1 - w) + M_{\text{layer}} \cdot w$$

- **Additive Mode（能量累加）**：

$$M_{\text{out}} = M_{\text{base}} + M_{\text{layer}} \cdot w$$

> [!WARNING]
> **高频踩坑拆解：为什么关闭 `Additive` 时会出现渲染全黑？**
> 1. **纯白 Mask 权重归零遮蔽底层**：非 Additive 模式下，只要某层 `Blend Color = 1`（纯白或纯白遮罩），公式中 $(1 - w) = 0$ 会彻底清零 `Base Material` 权重；此时若该层材质端口留空、接入了未生效节点或全黑材质，整块模型会直接变黑。
> 2. **嵌套 `RS Material Blender` 或多材质标签冲突**：将关闭 Additive 的 `RS Material Blender` 作为 Layer 再嵌套进另一个 `RS Material Blender`，或者与 C4D 对象上多材质标签（左侧材质球被右侧标签覆盖）的 Alpha 混合逻辑冲突时，极易引发着色器闭包评估归零输出黑块。
> - **工程选型与排错要点**：
>   - **能用贴图混合就绝不混合材质球**：金属生锈、车漆脏旧、粗糙度分层全部用 `Color Layer` + `RS Bump Blender` 喂给**单颗 `Standard Material`**（渲染更快且零黑块风险）；
>   - **必须跨着色模型混合时**（如透明玻璃 + 不透明烤漆商标、金属 + SSS 玉石）：只使用**单层 `RS Material Blender`**（善用其自带的 6 个 Layer 槽，**严禁两个 Material Blender 互相嵌套**），常规遮罩切换保持关闭 Additive；
>   - **何时开启 Additive**：仅用于叠加纯清漆、纯高光反射、尘雾反光或纯自发光层，且**叠加层的 Base Diffuse 必须归零**，防止总能量超 100% 违背物理守恒导致过曝。

---

<a name="s-d7cb6c134"></a>

### 3.3 `Texture Sampler`、`UDIM / UVTILE` 与 OCIO 色彩空间要点

<a name="s-f525b3d60"></a>

#### 1. OCIO / ACEScg 输入色彩空间要点（全面废弃旧版 `Gamma Override`）

在现代 OCIO 管线（见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)）中，请始终使用 `Texture Sampler` 的 **`Color Space`** 选项管理输入变换，停止手动调整过时的 `Gamma Override`：

| 贴图业务类型 | 常见文件格式 | `Color Space` 正确设置 | 错设导致的视觉灾难 |
| :--- | :--- | :--- | :--- |
| **颜色贴图**（BaseColor / Albedo / Specular / Emission / Backplate） | JPG / PNG / 8-bit TIF | **`sRGB`** | 错设为 `Raw` 会跳过 EOTF 解码，画面发灰发白、饱和度死淡 |
| **线性彩色贴图 / HDRI 穹顶贴图** | EXR / HDR | **`Scene-linear Rec.709-sRGB`**<br/>*(若源图原生就是 ACEScg 则选 **`ACEScg`**)* | 错设为 `sRGB` 会被二次压暗，对比度爆表死黑 |
| **所有非色彩数据贴图**（Roughness / Metalness / Normal / Bump / Height / Displacement / Opacity / AO / Mask） | 任意格式（尤其是 8/16-bit PNG/JPG） | **强制 `Raw`** | 依赖 `Auto` 时极易把 PNG 误判为 `sRGB` 做去 Gamma 甚至色域矩阵旋转，导致粗糙度区间偏移、法线方向整体歪斜出接缝！ |

<a name="s-8e64aa1c5"></a>

#### 2. `UDIM / UVTILE` 多象限贴图命名模板（严格）

| 行业命名体系 | 磁盘实际文件名示例 | `Texture Sampler` 路径模板写法 | 象限编号规则与关键避坑 |
| :--- | :--- | :--- | :--- |
| **Mari UDIM**（首选通用标准） | `cat.1001.exr`, `cat.1002.exr` | **`cat.<UDIM>.exr`** | 编号 = `1001 + u + v × 10`（Substance 3D Painter / ZBrush / Blender 通用，详见 [Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)） |
| **Mudbox UVTILE**（1 起始） | `cat_u1_v1.jpg`, `cat_u2_v1.jpg` | **`cat_<UVTILE>.jpg`** | ** #6（致命路径 Bug）**：`<UVTILE>` 仅替换 `u1_v1` 本身，**不含前置分隔符**！若写成 `cat.<UVTILE>.jpg`，Redshift 会去寻找 `cat.u1_v1.jpg` 导致贴图丢失退回默认色！ |
| **ZBrush UVTILE**（0 起始） | `cat_u0_v0.jpg`, `cat_u1_v0.jpg` | **`cat_<UVTILE0>.jpg`** | 索引从 `0` 起算，同样需保留标签外侧的下划线分隔符 |

<a name="s-e0fdb2e1e"></a>

#### 3. `Texture Sampler` 高频实战细节

- **`Alpha Is Luminance` 端口接法**：开启后 Redshift 会按 RGB 亮度生成 Alpha 通道，但**节点的 RGB 主输出端口不会变成 Alpha**——必须串联 **`Color Splitter`** 节点取 **`Out A`**（或直接展开 `Texture Sampler` 输出端口拉出 `Out Color > A`）才能驱动标量/遮罩端口。
- **单张贴花防平铺重复**：关闭 `Wrap U` 与 `Wrap V` 后，超出 `[0, 1]` UV 范围的区域会输出 `Default / Invalid Color`——做单张商标贴花时，务必将 `Default Color` 设为**纯黑且 Alpha = `0`**，再配合 `Color Layer (Over)` 叠加。
- **纹理过滤与动画防闪烁**：默认 `Mag/Min`（Mipmap）在远景稳定无摩尔纹；特写微肌理需锐利可开启 `Prefer Sharp Filtering` 或将 `Mip Bias` 微调至 `-0.5`（**动画镜头慎用过小负值**，极易在远景产生细碎高频闪烁）。

---

<a name="s-9e9209a85"></a>

### 3.4 属性与实用工具着色器武器库（Attributes & Utility Shaders）

Redshift 完整的程序化属性读取与光线分支工具矩阵如下（彻底补全常规材质无法实现的动态响应与物理修复）：

| 节点分类 | 节点名称 | 核心能力 | C4D + Redshift 高频实战场景 |
| :--- | :--- | :--- | :--- |
| **User Data 四件套** | **`Color User Data`** | 读取对象、克隆、粒子、缓存的 RGB 属性 | 选预设 `MoGraph > Color` 读取运动图形域颜色、`Vertex Color` 读取顶点色、读取 Houdini / Alembic 的 `Cd` 属性 |
| | **`Scalar User Data`** | 读取浮点标量属性 | 读取 C4D `Vertex Map`（顶点贴图驱动生长/潮湿/磨损遮罩）、MoGraph Weight、粒子 `age` / `pscale` |
| | **`Integer User Data`** | 读取整数 ID 属性 | 读取 `Object ID` 或 `Clone Index`，配合 **`Shader Switch`** / `Ramp` 给成百上千克隆体批量随机赋贴图或变色 |
| | **`Vector User Data`** | 读取三维矢量属性 | 读取运动速度 `v`（按速度驱动发光/变色）、自定义法线或方向场 |
| **几何与光线状态** | **`State`** | 实时查询当前着色点的几何与射线状态 | ① 用 **`Front Facing`** 给单面纸张/钞票/树叶正反两面赋予完全不同的贴图；<br/>② 用 **`Ray Length`** 做基于光线行进距离的渐变衰减；<br/>③ 读取世界/物体 `Normal`、`Position`、`UV` |
| **射线分流神器** | **`Ray Switch`** | 按射线类型（`Camera` / `Reflection` / `Refraction` / `GI` / `Shadow`）输出不同材质或颜色 | ① **根治 GI 溢色**：饱和度极高的红木地板把白墙染红时，给地板挂 `Ray Switch`，把 `GI` 分支替换为低饱和灰褐色，相机与反射仍看鲜红地板；<br/>② 自定义玻璃/半透物体的独立 `Shadow` 透光色 |
| **程序化几何分析** | **`Curvature`** | 实时追踪计算网格凸边（Convex）与凹槽（Concave）曲率 | 零烘焙程序化生成金属边缘掉漆磨损（Convex）与机械/雕塑缝隙积灰（Concave），直接驱动 `Color Layer` 与 `Roughness` |
| | **`Ambient Occlusion`** | 实时计算局部几何缝隙环境光遮蔽 | ① 驱动材质脏旧与缝隙变暗遮罩；<br/>② 接入 `Geometry > Overall Tint`（**记得关闭 `Affects Emission`**）；<br/>③ 挂载为 Custom AOV 的 `Default Shader` 一键输出全局 AO 通道（详见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)） |

---

<a name="s-0253363bc"></a>

## 四、材质全流程自检清单

- 新工程统一使用 **C4D Node Editor + `Standard Material`（或 `OpenPBR Surface`）**，远离旧版 XPresso Shader Graph 与 `RS Material`。
- 所有数据贴图（Roughness / Metalness / Normal / Bump / Height / Opacity / Mask）在 `Texture Sampler` 中**强制设为 `Raw`**，不再手调 `Gamma Override`。
- UDIM / UVTILE 模板检查无误：Mari 用 `name.<UDIM>.ext`，Mudbox 必须用 **`name_<UVTILE>.ext`**（下划线在标签外）。
- 单面玻璃与树叶已勾选 `Geometry > Thin Walled`；树叶背光 `Subsurface Weight` 控制在 `0.3–0.6` 保住正面投影；海量树叶镂空已改用 **`RS Sprite`**。
- 未互相嵌套两个关闭 Additive 的 `RS Material Blender`；交付前已执行 `Remove Unused Nodes` + `Show Connected Ports` 清理孤立贴图显存。

参数文档　[Standard Material](https://help.maxon.net/r3d/cinema/en-us/Content/html/Standard_Material.html)

---

[← Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md) · [AOV多通道、灯光组、Cryptomatte与EXR合成管线 →](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md) · [Render 目录](README.md) · [DCC](../README.md)
