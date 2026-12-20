[DCC](../README.md) · [Render 目录](README.md)

# 04 · Redshift 全局光照 (GI)、物理焦散与动画闪烁治理

[光线传输本质与 Primary / Secondary 双引擎架构](#s-49a0c748b) · [四大 GI 引擎全景对比与历史概念](#s-92067fb96) · [Brute-Force 与 IPC 组合精调](#s-8e73ec205) · [Irradiance Cache (IC) 深度参数字典与防提前终止机理](#s-34d30d283) · [物理焦散（Photon Mapping & Caustics）实战全解](#s-6b184bc4d) · [动画防闪烁工作流与 4 类经典故障诊断树](#s-7bc5b60e5)

> [!NOTE]
> **本章定位**
> 本章系统拆解 **Redshift 3.5+ / 2024–2025** 的全局光照（Global Illumination, GI）底层传输模型、Primary / Secondary 双引擎架构与**组合 `Brute-Force + Irradiance Point Cloud (IPC)`**，厘清四大 GI 引擎与 C4D Standard Light Mapping 的本质分野，深度剖析 IPC `Retrace Threshold`、IC 防提前终止机理、独立**物理焦散（Caustics）4 大硬前提与预算翻倍法**，并给出可落地的动画防闪烁（$2N+1$ 帧混合）与 4 类经典故障诊断树。
> - **前置与联动**：采样/降噪与 `Random Noise Pattern` 配合见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)；Portal Light 室内引光与树叶 `Force Brute-Force GI` / 焦散投射标签见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)；材质能量守恒基础见 [PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)。

---

<a name="s-49a0c748b"></a>

## 一、光线传输本质与 Primary / Secondary 双引擎架构

第一跳间接漫反射使用 Primary，后续跳使用 Secondary。两者默认均为 Brute Force。先得到稳定的基线，再用代表性连续帧比较缓存方案的耗时、漏光和闪烁。

<a name="s-4b0a768c1"></a>

### 1. 三级光照路径分工
Redshift 将物体表面的总照明拆解为三层接力过程：
1. **直接照明（Direct Lighting）**：光线由光源直接射达物体表面并反射进入相机，**不经过二次弹跳**。
2. **主 GI（Primary GI / 首次间接反弹，即 `0 Extra Bounce`）**：相机光线击中墙面点 $A$ → 主 GI 引擎向半球发射探测射线击中地板点 $B$ → 收集点 $B$ 所受的直接光贡献回传给 $A$。因为 **Primary GI 直接呈现在相机视野内，任何插值误差或噪点都肉眼可见，必须追求最高精度与稳定性**。
3. **次级 GI（Secondary GI / `1+ Extra Bounces`）**：点 $B$ 继续触发次级 GI 发射射线击中球体点 $C$（乃至后续多次反弹），将微弱的高次间接光传回 $B$ 再到 $A$。因经过多次表面吸收衰减，次级反弹能量占比低且天然高度柔和，**最适合采用近似点云缓存引擎（IPC）大幅提速并平滑降噪**。

<a name="s-9c91b2f04"></a>

### 2. `Reflective Energy Conservation`（保持反射能量）与布光对比度要点
- **保持反射能量（`Reflective Energy Conservation`）**：Redshift 的 GI 算法默认不直接追踪镜面反射路径，导致强金属、高光滑反射材质主导的场景整体间接光偏暗。开启此开关后，引擎自动将损失的镜面反射能量折算叠加回漫反射 GI 分量中，大幅增强高反材质空间的真实反弹亮度。
- **布光对比度要点**：
  - **高光照对比度场景**（极少且极小极亮的光源、小窗洞照亮封闭大黑屋）：GI 探测射线极难在茫茫半球中随机命中光源，极易产生噪点或斑点——必须依赖 **IPC 点云辅助 + 窗口贴 `Portal Light`**（详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)）并适当提高射线预算。
  - **低光照对比度场景**（多盏柔和面光、均匀户外物理天空或柔光 HDRI）：极低 GI 采样即可丝滑收敛。

<a name="s-11bb71dbf"></a>

### 3. Redshift GI 选型与焦散决策树

```mermaid
flowchart TD
    Start["确定渲染场景特征"] --> Q1{"是否需要真实<br/>物理焦散 (Caustics)?"}
    Q1 -->|"是"| Caust["保持正常 GI 引擎不变<br/>独立开启 Render Settings → Caustics<br/>(Bucket 模式 + 满足 4 大硬前提)"]
    Q1 -->|"否"| Q2{"场景是否以 VDB 云层 /<br/>浓烟多重散射为主?"}
    Caust --> Q2

    Q2 -->|"是"| Vol["Primary: Brute-Force<br/>Secondary: Brute-Force 或 IPC<br/>Globals → Volume Depth ≥ 6<br/>(体积自动强走 BF GI)"]
    Q2 -->|"否"| Q3{"是否为超高清纯静态<br/>大平墙建筑静帧?"}

    Q3 -->|"否，测试缓存加速"| Gold["现代缓存方案<br/>Primary: Brute-Force<br/>Secondary: IPC (Bounces 2~3)<br/>IPC Retrace Threshold = 2~3"]
    Q3 -->|"是 (极少数静态建筑大平墙)"| Static["可选高速静帧方案<br/>Primary: Irradiance Cache (IC)<br/>Secondary: IPC (Bounces 2~3)<br/>IPC Retrace = 1~2<br/>树叶/毛发必勾 Force Brute-Force GI"]

    Gold -->|"动画 + AI 降噪"| OIDN["使用 OIDN (GPU) 降噪<br/>务必关闭 Random Noise Pattern"]
    Gold -->|"极暗封闭室内小窗"| Portal["窗口加 Portal Light<br/>IPC Samples Per Pixel 提至 32~64"]
```

---

<a name="s-92067fb96"></a>

## 二、四大 GI 引擎全景对比与历史概念

<a name="s-ca554c108"></a>

### 1. 四大 GI 引擎 + C4D Standard Light Mapping 对比矩阵

| 引擎名称 | 光线发射方向 | 可任位置 | 底层原理本质 | 核心优势 | 致命短板 | 现代地位 |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **Brute-Force（暴力追踪）** | 相机 → 场景 | Primary / Secondary | 逐像素向半球随机发射真实射线，**零缓存、零插值** | 绝对精准、**动画零闪烁**、不占额外 VRAM、支持 IPR、草地/毛发无压力、仅 1 个参数（`Num Rays`） | 单独做 Secondary 时高次反弹收敛慢，暗部易留颗粒噪点 | **Primary 绝对主力** |
| **Irradiance Point Cloud (IPC)** | 相机 → 场景 | **仅 Secondary** | 从相机沿路径向场景（含视锥外）表面构建离散光照点云，存粗略多反弹能量 | **极大加速并平滑高次反弹**，解救小窗/多灯苛刻室内，动画极稳定 | 占少量显存；不加密角落布点，必须配合 `Retrace Threshold` 防角落漏光 | **Secondary 绝对主力** |
| **Irradiance Cache (IC)** | 相机 → 场景 | **仅 Primary** | 低→高多分辨率预通道在平坦区稀疏布点、角落折痕加密布点，渲染期插值平滑 | 纯大平墙静帧极快；高分辨率耗时增长远低于线性（4× 像素耗时远小于 4×）；可存盘复用 | **不支持 IPR**；动画极易闪烁斑点；树叶/密集细节爆点耗尽显存；需精调 8+ 复杂阈值 | **小众（仅静态大平墙建筑）** |
| **Photon Mapping（光子映射）** | **光源 → 场景** | （漫反射 GI 已弃用）**独立 Caustics** | 从光源正向发射大量光子并存储在命中表面 | **Redshift 唯一能渲染真实物理焦散的技术**；纯相机动画与视角无关可跨帧零成本复用 | 漫反射 GI 已弃用；将大量光子浪费在相机视野盲区；占显存 | **专职物理焦散** |
| *番外：C4D Standard Light Mapping* | **相机 → 场景** | C4D 标准渲染器 Secondary | 从相机发射路径链并在空间中存为单元格（Cells），支持预过滤与最近邻插值 | 高反弹极快、多直灯加速、支持 Camera Path 缓存 | 单元格过大时易跨墙漏光 | **架构对应 Redshift 的 IPC，而非 Photon Mapping！** |

> [!WARNING]
> **两大历史概念彻底**
> 1. **C4D Standard Light Mapping ≠ Photon Mapping（方向完全相反）**：旧教程常把 C4D 内置标准渲染器的 `Light Mapping` 归在 Photon Mapping 下面类比，这是**底层方向性错误**。`Photon Mapping` 是从**光源**正向发射光子；而 C4D `Light Mapping`（以及 V-Ray `Light Cache`、Redshift **`Irradiance Point Cloud (IPC)`**）均是从**相机**反向发射路径链并在空间采样建立光照点云/网格。因此 C4D Light Mapping 的真正对应物是 Redshift **IPC**！
> 2. **Photon Mapping 漫反射 GI 已正式弃用（Deprecated）**：现代 Redshift 中无需再考虑用 Photon Mapping 算漫反射 GI；它仅作为独立于 GI 引擎之外的**物理焦散（Caustics）专职引擎**保留。

<a name="s-96b658718"></a>

### 2. 现代 6 大典型场景 GI 参数参考表

| 场景类型 | Primary GI | Secondary GI | Bounces（反弹数） | 关键配合要点 |
| :--- | :--- | :--- | :---: | :--- |
| **90% 商业产品 / 角色 / 动画** | **Brute-Force** | **Irradiance Point Cloud** | `2 ~ 3` | 开启 `Automatic Sampling` + `OIDN (GPU)` 降噪 + 动画关闭 `Random Noise Pattern`，零闪烁、免繁琐试错 |
| **封闭室内 / 极暗小窗空间** | **Brute-Force** | **Irradiance Point Cloud** | `3 ~ 4` | 窗口贴 **Portal Light**；IPC `Retrace Threshold = 2~3`，`Samples Per Pixel` 按需提至 `32~64` |
| **体积云 / 浓烟多重散射** | **Brute-Force** | **Brute-Force**（或 IPC） | `2 ~ 3` | `Globals > Volume Depth ≥ 6`（注意场景内所有体积会自动强制走 Brute-Force GI，不受 IC/IPC 影响） |
| **写实特写 / 极简几何** | **Brute-Force** | **Brute-Force** | `2 ~ 3` | 彻底消除任何点云插值误差，靠 RTX 硬件光追 + OIDN 收敛 |
| **超高清静态大平墙建筑图** | Irradiance Cache | Irradiance Point Cloud | `2 ~ 3` | 仅静态/纯飞越相机；务必为树叶/植物/毛发在 `RS Object Tag > Visibility` 勾选 **`Force Brute-Force GI`** |
| **玻璃 / 宝石 / 水波物理焦散** | **Brute-Force** | **Irradiance Point Cloud** | `2 ~ 3` | 无需更换 GI 引擎，直接**独立开启 `Render Settings > Caustics`**（详见第五节） |

---

<a name="s-8e73ec205"></a>

## 三、Brute-Force 与 IPC 组合精调

**看图**　固定灯光和曝光看暗面。两张图仅用于观察 Brute Force 的随机噪声，16 和 512 是这组对照的射线数，项目取值要用实际镜头测试。

| 16 条射线 | 512 条射线 |
| :---: | :---: |
| ![16 条射线](../media/354a5e4b82ef83.png) | ![512 条射线](../media/02bd47c34fece6.png) |

<a name="s-8fdde774b"></a>

### 1. Brute-Force GI 精要
- **工作原理**：不做任何空间缓存或邻点插值，在每个着色点直接发射真实随机漫反射射线收集光照。
- **核心优势**：几何复杂度与高频微细节（草坪、百万片树叶、密集毛发、镂空蕾丝）**零额外显存开销、零插值漏光、动画天然零闪烁**，且 100% 兼容 IPR 实时交互。
- **核心参数 `Brute Force Rays`**：
  - 开启 `Automatic Sampling`（现代默认）时，由全局 `Threshold` 自动接管动态分配；
  - 手动模式下，常规明亮场景设 `64 ~ 256`，暗部/小光源苛刻场景设 `512 ~ 1024+`。

<a name="s-6e772f4e1"></a>

### 2. Irradiance Point Cloud (IPC) 全参数精调表
IPC 在场景表面（涵盖相机视锥以外对间接光有贡献的背墙/上限）生成一套低频离散光照点云，供 Primary GI（BF 或 IC）在首次反弹击中点直接查表获取高次反弹能量，免去主光线继续漫无目的地深层弹跳寻灯：

| 参数（英 / 中） | 默认 / 推荐值 | 底层原理与调优法则 |
| :--- | :--- | :--- |
| **`Screen Radius`**（屏幕半径） | **`8`** 或 `16`（2K/4K 可试 `32~64`） | 控制**每隔多少屏幕像素生成一个点云节点**。值越小 → 点越密、显存占用略增、角落插值瑕疵覆盖范围越小、Primary 查找命中率越高。**现代显卡空闲 VRAM ≥ 4GB 强烈推荐设为 `8`**；仅当报显存溢出时才调大此项或拉高 `System > IPC Memory`。 |
| **`Samples Per Pixel`**（每像素采样数） | 亮场 `8 ~ 16`<br>暗场 / 小窗 `32 ~ 64` | 决定每个点云节点自身积蓄光照的平滑度（类似 `Num Rays`）。注：增大 `Screen Radius` 会减少总点数，从而让每个点分摊到更多光线、天然变得更平滑。 |
| **`Filter Size`**（过滤器尺寸） | 默认 **`2`** | 主 GI 查表时对周围最近多少个点云做均值滤波。**切勿指望拉大 `Filter Size` 来抹平噪点斑块**（会显著拖慢查询并糊掉间接光层次），应优先增加 `Samples Per Pixel`。 |
| **`Retrace Threshold`**（二次追踪阈值） | **配 IC：`1 ~ 2`**<br>**配 BF：`2 ~ 3`** | **防墙角漏光、悬浮黑缝与角落斑点的绝对核心！** 由于 IPC 不会在几何折痕/角落加密布点，该阈值强制主 GI 在靠近墙角或狭小缝隙时**放弃查阅 IPC 点云，改用真实光线追踪**。值越大角落越精准、耗时略增。**因为 Brute-Force 对点云误差比 IC 更敏锐，搭配 BF 时必须给更高的 `2 ~ 3`！** |
| **`Mode`**（缓存模式） | `Rebuild (Don't Save)` | 可选 `Rebuild (Prepass Only)` / `Rebuild` / `Load` + `Frames to Blend`。IPC 属**视图相关**缓存——只要相机、物体、灯光或材质变动就必须重建；仅在极苛刻暗场动画出现罕见闪烁时启用 Prepass + Load 帧混合。 |

> [!TIP]
> **一眼判定“角落斑点究竟是谁的锅”（使用 IC + IPC 时）**
> 当你使用 `Irradiance Cache + IPC` 且墙角出现斑驳污渍时，不要盲目拉高 IPC 参数：
> **只要 IPC 的 `Retrace Threshold` 已正确设为 `1 ~ 2`**，靠近角落的射线早已弃用 IPC 转走主引擎追踪——此时残存的墙角斑点 **99% 是主引擎 IC 自身的 `Num Rays` 不足造成的**！直接把 IC 的 `Num Rays` 从 `1000` 拉高至 `2000 ~ 4000` 即可立竿见影。

---

<a name="s-34d30d283"></a>

## 四、Irradiance Cache (IC) 深度参数字典与防提前终止机理

**看图**　观察墙角和细窄缝隙。缓存插值会把附近采样点的信息带到当前像素，过稀时局部容易漏光，动画还要连续检查多帧。

| 辐照度缓存示意 | 采样分布对照 |
| :---: | :---: |
| ![辐照度缓存示意](../media/b0f5531f79e152.png) | ![采样分布对照](../media/32ab6fc824a43b.png) |

> [!NOTE]
> **现代定位提醒**
> 除**超高清纯静态大平墙建筑渲染**外，日常项目强烈建议直接使用 **`Brute-Force + IPC`**，避免陷入 IC 繁琐的 8 参数调校与动画闪烁泥潭。若确因大平墙超高清静帧性能压力需启用 IC，务必给场景内的树叶、草坪、毛发与密集镂空网挂载 `RS Object Tag > Visibility`，开启 **`Force Brute-Force GI`**（详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)）防止 IC 爆点爆显存。

<a name="s-315dfb870"></a>

### 1. 多分辨率预通道阶梯机制
IC 通过从低分辨率到高分辨率的多遍预通道（Prepass），自动识别光照与几何剧变区域（墙角、柱边、强光影交界）密集布点，而在平坦墙面稀疏布点并插值平滑。各遍预通道的分辨率遵循以 2 为底的指数缩放关系：
$$\text{Res}(r) = \text{Res}_{\text{final}} \times 2^r, \qquad r \in \{-5,\, -4,\, -3,\, -2,\, -1,\, 0,\, +1\}$$
例如在 1080p（1920×1080）下，默认 `Min Rate = -3`、`Max Rate = 0` 会依次执行 `1/8 (240w) → 1/4 (480w) → 1/2 (960w) → 1:1 (1920w)` 四遍预通道；若设 `+1` 则每像素加密至 4 样本以攻克亚像素级细碎几何漏光。

<a name="s-88ac3c157"></a>

### 2. IC 全参数精调字典

| 参数（英 / 中） | 推荐范围与核心机制 |
| :--- | :--- |
| **`Min / Max Rate`**（最小/最大速率） | 1080p 默认 **`(-3, 0)`**；4K 可将 Min 降至 `-4` 或 `-5` 减少粗遍耗时；含**细窄窗框/薄墙亚像素伪影**时必须将 Max 设为 **`0` 或 `+1`**（**终稿严禁使用 `Max Rate = -1`**）。 |
| **`Color Threshold`**（颜色阈值） | 判定相邻点亮度差是否需要加密布点（草稿 `2.0`，终稿 `0.01 ~ 0.001`）。值越小间接阴影越锐利、点数暴涨。*(切记下方“死亡陷阱”！)* |
| **`Distance / Normal Threshold`**（距离 / 法线阈值） | 分别控制**墙角几何近距折痕**与**曲面法线曲率变化处**的布点密度（Very Low / Low / Medium / High）。常规均保持 **`Medium`**；低面数平滑曲面在动画中若现闪烁，将 `Normal Threshold` 提至 `High`。 |
| **`Min Detail`**（最小细节间距） | 限制任意两个 IC 点之间的最小屏幕像素间距（如 `2.0` 表示间距不小于 2 像素）。**终稿设 `0.0`**；草稿预览或 4K 爆显存急救时可临时设为 `2.0 ~ 4.0`。 |
| **`Radius Factor`**（半径因子） | 控制单个 IC 点的插值影响半径。常规保持 **`2.0`**（切勿直接放大）；低精度草稿可用 `4.0` 强行抹平斑点（大于 `2.0` 明显增加显存与检索耗时且糊掉阴影细节）。 |
| **`Num Rays`**（每点射线数） | 每个 IC 点发射的半球采样射线上限：常规明亮场景 `500 ~ 1000`，暗室内/小窗/高光比场景 **`2000 ~ 4000`**。 |
| **`Adaptive Amount`**（自适应比例） | 默认 **`0.85`**，表示将 85% 的射线留作自适应按需补射，**先发射剩余 15% 作为初始探测光线**（设 `0` 则每点全量发射 100% 射线）。详见下方“防提前终止机理”。 |
| **`Adaptive Error Threshold`**（自适应误差阈值） | 默认 **`0.01`**，控制自适应补射的收敛严苛度；终稿若现大面积斑点，减半降至 **`0.005` 乃至 `0.001`**。 |
| **`Smoothing Passes`**（平滑遍数） | 对 IC 点云执行后模糊去斑，但会损失接触阴影锐度并可能加剧动画闪烁。终稿建议 **`0` 或 `1`**。 |
| **`Use Separate Points for Secondary Rays`** | 默认主光线与反射/折射派生的 IC 点混在一起存储。**仅当你实测“关全局反射/折射就不闪，打开就闪”时**才开启此项分离存储。 |
| **`Visualize Points`**（可视化采样点） | 将每个 IC 缓存点渲染为彩色圆盘直观排错——若大片纯白平坦墙面上密密麻麻铺满圆盘，说明 `Color Threshold` 压得过低或 `Num Rays` 严重不足。 |

<a name="s-92cfe6f61"></a>

### 3. IC 两条生死机制红线（提前终止 & Color Threshold 陷阱）

> [!WARNING]
> **红线一：防“提前终止（Early Termination）”死黑斑机理**
> 每个 IC 点在进入自适应细分前，首批必射的初始探测光线数为：
> $$N_{\text{init}} = N_{\text{rays}} \times \left(1 - \text{Adaptive Amount}\right)$$
> 当采用默认 `Adaptive Amount = 0.85` 时，首批仅发射 `15%` 初始射线。在**极暗封闭室内或极小窗洞**场景中，若这 `15%` 射线恰好全部错过亮光源，算法会误判该区域周围是均匀纯黑，触发**提前终止（不再补射剩余 85% 射线）**，直接在画面留下大片死黑或暗灰斑块！
> **精准解法**：先将 `Num Rays` 提至 `2000 ~ 4000`，若仍有黑斑，将 **`Adaptive Amount` 从 `0.85` 降至 `0.5`**（把初始探测光线提升至 50%），彻底堵死误判。

> [!WARNING]
> **红线二：`Color Threshold` 死亡陷阱**
> 如果 IC 单点自身 `Num Rays` 不足导致点与点之间随机噪点极大，**绝对不要企图靠压低 `Color Threshold` 来消斑！** 因为算法无法区分“真实明暗变化”和“射线不足带来的随机噪点”，压低 `Color Threshold` 会让引擎把噪点误判为高频细节并在平墙上疯狂加密布点，结果**渲染慢几倍、显存暴涨，斑点反而更加密密麻麻**！正确顺序永远是：**先提 `Num Rays` 把单点算干净 → 再按需降低 `Color Threshold` 锐化阴影！**

<a name="s-edc0a4852"></a>

### 4. IC 缓存秒级复用清单
因为 IC 缓存只记录漫反射间接光，**修改以下 4 类参数完全不会使现有 IC 缓存失效**，直接将模式切换为 **`Load`** 即可跳过全部 GI 预通道秒级迭代成片：
- 主画面抗锯齿（AA `Samples Min/Max` 与 `Threshold`）；
- 材质光泽反射/折射采样数；
- 区域光软阴影采样数；
- 摄像机景深（DOF）采样数。
*(注：一旦移动相机、物体、灯光或改动材质颜色/反照率，则必须 `Rebuild` 重建缓存。)*

---

<a name="s-6b184bc4d"></a>

## 五、物理焦散（Photon Mapping & Caustics）实战全解

**看图**　焦散既可能来自反射，也可能来自折射。分别将光子的折射或反射深度设为零，能判断亮斑来自哪条路径。

| 两种路径都启用 | 仅反射焦散 | 仅折射焦散 |
| :---: | :---: | :---: |
| ![两种路径都启用](../media/76090ac3ab22d9.png) | ![仅反射焦散](../media/9d999df71ca122.png) | ![仅折射焦散](../media/1a78c495d66993.png) |

> [!IMPORTANT]
> **独立解耦原则**
> 现代 Redshift 的物理焦散（Caustics）**完全独立于 Primary / Secondary GI 引擎**！制作钻石火彩、玻璃杯水波或泳池底焦散时，**继续保持 `Brute-Force + IPC` 不变**，只需独立启用 Caustics 管线即可。

<a name="s-db1728836"></a>

### 1. 开启真实物理焦散的 4 大硬性前提（缺一不可）
只要漏掉以下任意 1 条，画面都将完全看不到焦散光斑：
1. **渲染设置与模式**：`Render Settings > Caustics` 勾选 **`Enabled`**，且必须在 **Production - Bucket 模式**下渲染（Progressive 渐进式模式完全不支持焦散）。
2. **光源开启光子发射**：在目标灯光 `Details > Caustics` 勾选 **`Caustic Photons`**，设置合理的光子总数（典型 `500,000 ~ 2,000,000+`）及 `Intensity` 乘数（默认 `1.0`）。
3. **投射物体开启标签**：为玻璃、水体或镜面物体挂载 **`RS Object Tag > Visibility`**，勾选 `Override` 并务必勾选 **`Casts Caustic Photons`**（**此项默认关闭，最常漏勾！**）。
4. **材质光学条件**：投射体材质必须包含反射或折射分量，且折射材质的 **`IOR ≠ 1.0`**（纯漫反射或 `IOR = 1.0` 物体不会偏折光线形成焦散）。

<a name="s-065b2bc1c"></a>

### 2. 焦散精调与显存/速度优化 5 大秘籍

| 优化维度 | 核心参数 | 实战调优策略 |
| :--- | :--- | :--- |
| **锐度与斑点平衡** | `Search / Blur Radius`（搜索/模糊半径） | 单位为真实世界尺度。追求锐利水波纹、钻石或红酒杯聚焦亮线时，半径必须压得很小（如 **`0.1`**）并匹配海量发射光子；若光子预算有限出现斑点，适当放大半径以换取平滑（代价是焦散变糊）。 |
| **隐形显存瘦身术** | **`Max Photons`**（最大合并光子数） | 默认 `200`，**强烈建议压低至 `30 ~ 60`**！当搜索半径内高度聚焦的光子数量超过该上限时，Redshift 会自动合并极邻近光子，**几乎不损任何视觉锐度却能大幅削减 GPU 显存占用**。 |
| **检索加速开关** | **`Fast Irradiance`**（快速辐照） | **强烈推荐保持开启**：仅增加极短暂的预处理耗时，换取正式桶渲染阶段光子检索速度的数倍提升。 |
| **单向焦散预算翻倍法** | 光子 `Reflection / Refraction Trace Depth` | 灯光发射的 100 万光子默认同时分配给反射焦散与折射焦散。**若只需要玻璃/水体透射焦散，直接将焦散面板中的 `Reflection Trace Depth` 设为 `0`**——100 万光子预算会 **100% 集中投入折射焦散**，锐度暴涨且大幅提速！（反之，仅做金属戒指内壁反射焦散则把 `Refraction Depth` 设为 `0`）。 |
| **纯相机动画零耗时复用** | `Mode = Rebuild → Load` | 因为光子是从**光源**而非相机发射的，**光子分布与相机位置完全无关**！若场景物体和灯光静止、仅相机做运镜飞越，只需在第 1 帧生成一份光子缓存文件，后续整段动画切换 `Load` **零预处理耗时跨帧完美复用**！ |

---

<a name="s-7bc5b60e5"></a>

## 六、动画防闪烁工作流与 4 类经典故障诊断树

<a name="s-8b6d94198"></a>

### 1. 动画防闪烁三级治理策略

| 动画场景类型 | 推荐治理方案 | 核心参数与避坑边界 |
| :--- | :--- | :--- |
| **现代通用方案（治本首选）** | **`Brute-Force + IPC` + `OIDN (GPU)`** | ① 在 `Sampling` 中**务必关闭 `Random Noise Pattern`**（防止帧间噪声图样突变欺骗 AI 降噪引发块状蠕动）；<br>② IPC `Retrace Threshold = 2 ~ 3`；暗场提高 `Samples Per Pixel` 至 `32 ~ 64`。 |
| **纯静态场景 + 仅相机运动**（被迫用 IC 时） | IC 勾选 **`Fly-Through Mode`（飞越模式）** | 引擎沿用上一帧 IC 点位避免重布点跳闪。**严禁在存在运动物体或变化灯光的场景中开启**，否则残留的旧帧光照会在新位置留下明显重影伪影！ |
| **含动态物体/灯光**（极苛刻暗场 IPC 或被迫用 IC） | **Prepass + Load 跨帧混合法** | 两步法操作：<br>**① 预通道写出**：将模式设为 **`Rebuild (Prepass Only)`**，整段渲染序列把每帧独立的缓存文件写入硬盘；<br>**② 混合加载成片**：模式切为 **`Load`**，设置 **`Frames to Blend = N`**（推荐 **`2 ~ 4`**），渲染第 $t$ 帧时自动均值融合前后各 $N$ 帧与当前帧，共混合 $2N + 1$ 帧（$N=2$ 混合 5 帧，$N=4$ 混合 9 帧；过大在快移场景会产生间接光滞后重影）。 |

跨帧混合窗口宽度计算公式如下（前后各取 $N$ 帧加上当前帧）：

$$W_{\text{blend}} = 2N + 1 \qquad (N \in [2, 4]\text{ 为稳妥推荐区间})$$

<a name="s-2005c6913"></a>

### 2. 四类经典 GI 故障 + 爆显存一键诊断矩阵

| # | 经典故障症状 | 核心定位与原因剖析 | 严格按序修复步骤 |
| :-: | :--- | :--- | :--- |
| **案例 1** | **细窄边缘、窗框、薄墙处出现亮暗斑或漏光**（IC 场景） | IC 最高预通道分辨率不足以捕捉亚像素级细小几何（**与 AA 抗锯齿毫无关系**） | ① 确认 `Min Detail = 0.0`；<br>② 将 `Max Rate` 从 `-1` 提升至 **`0`**，若仍有细小漏光提至 **`+1`**。 |
| **案例 2** | **大片墙角斑点污渍 / 动画暗部爬行蠕动**（IC 场景） | 单点射线不足、自适应误差过宽，或暗部触发提前终止 | **严格按以下顺序排查**：<br>**A.** `Num Rays < 1000` 先提至 **`2000 ~ 4000`**；<br>**B.** 降低 `Adaptive Error Threshold`（`0.01 → 0.005 → 0.001`）；<br>**C.** 若依然留有黑斑，降低 `Adaptive Amount`（`0.85 → 0.5`）堵死提前终止；<br>**D.** 仅在确认“关反射/折射就不闪”时勾 `Use Separate Points for Secondary Rays`。 |
| **案例 3** | **IC 渲染效果比 Brute-Force 糊成一片、接触阴影消失** | 插值模糊半径或平滑遍数过大、对比度阈值太宽松 | ① 关闭 `Smoothing Passes`（设为 `0`）；<br>② 确保 `Radius Factor ≤ 2.0`；<br>③ 在先保住足够 `Num Rays` 的前提下，将 `Color Threshold` 降至 `0.005 ~ 0.001`（或直接切换 **Brute-Force** 一步到位）。 |
| **案例 4** | **控制台报错 `Irradiance cache / point cloud doesn't fit in VRAM. Frame aborted`** | IC/IPC 点数撑爆默认 `128 MB` 显存池（常见于树林、草坪或 4K+ 高分图） | ① `System > Memory` 调大 `IC / IPC Memory` 至 **`256 ~ 512 MB`**；<br>② IPC 适当调大 `Screen Radius`（如 `8 → 16/32`）；<br>③ IC 给树叶、草地、毛发挂载 `RS Object Tag > Visibility` 并勾选 **`Force Brute-Force GI`**，必要时适当设 `Min Detail = 2.0`。 |

参数文档　[Global Illumination](https://help.maxon.net/c4d/2026/en-us/Content/html/VPRSRENDERER-REDSHIFT_RENDERER_TAB_GI.html)

---

[← Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md) · [Redshift灯光、体积雾与对象标签与 Matte合成 →](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md) · [Render 目录](README.md) · [DCC](../README.md)
