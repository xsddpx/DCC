[DCC](../README.md) · [Render 目录](README.md)

# 08 · Octane 渲染管线与 C4D 工作流

[Octane 渲染核心与 Kernel（内核）选型指南](#s-12214d8db) · [Universal Material 与 Standard Surface 材质全解](#s-f112873f7) · [贴图投射（Projection）与变换（Transform）及 Triplanar 实战](#s-afbd08069) · [多通道（AOV）、Cryptomatte、Render Layer 与 EXR 导出](#s-4eb31d7c6) · [Cinema 4D 渲染路径变量 Tokens 完整速查与生产模板](#s-a26e9b3e8) · [体系衔接导航](#s-02d087771)

> [!NOTE]
> **本章定位**
> 1. **Octane 现代核心管线（2026 校准）**：打通 **渲染内核（Kernel）选型 → `Universal Material` / `Standard Surface` / `OpenPBR` 与 `Nested Dielectrics` 材质全解 → `Transform` vs `Projection` 与 `Triplanar` 空间映射 → `Render AOV Manager` + `Cryptomatte` + `EXR (Octane)` 导出**全流程；并适配 **Octane 2026** 的 **Meshlets** 超大规模几何流式加载、**Gaussian Splats** 原生渲染、MaterialX 兼容及最高 **16K** 贴图置换工作流。
> 2. **彻底清除资料硬伤**：默认 `Metallic = 0, Specular = 1`、厘清 `Dielectric IOR` 与 `Metallic IOR` 物理真相、禁用跑 CPU 且无景深的 `Render Layer Mask`、补全 Render Layer 四大模式文字详解。
> 3. **C4D 渲染路径工程化**：附完整去转义的 **C4D Variable Path & File Names（Tokens）速查字典**与 4 套可直接复用的生产级路径模板（通用适配 Octane 与 Redshift）。
> 4. **上下游衔接**：底层 BRDF/法线见 **[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**；Octane OCIO 与 `Gamma = 1.0` 防双重提亮要点见 **[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**；SP 贴图制作见 **[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**。

---

<a name="s-12214d8db"></a>

## 一、Octane 渲染核心与 Kernel（内核）选型指南

Octane 是纯 GPU 无偏光谱路径追踪渲染器（支持 CUDA / Metal / OptiX），其画质与速度的平衡核心在于正确选择 **Kernel（渲染内核）** 与收敛控制参数。

<a name="s-08b9fcd78"></a>

### 1. 四大核心内核（Kernel）选型对比

| 渲染内核 | 光路计算模式 | 速度 | 焦散 / 复杂室内 GI 表现 | 典型生产适用场景 |
| :--- | :--- | :---: | :--- | :--- |
| **Path Tracing（路径追踪）** | 物理无偏单向路径追踪 | ⭐⭐⭐⭐ | 真实反弹与准确玻璃折射；极小光源焦散收敛较慢 | **90% 商业产品、室内外写实、影视镜头默认绝对主力** |
| **Direct Lighting（直接光照）** | 有偏快速内核（`GI Mode` 可选 `AO` 或 `Diffuse`） | ⭐⭐⭐⭐⭐ | 仅算有限反弹（或仅 AO），写实通透度略逊于 PT | **高帧率动态设计（MG）、快速预览看光、非写实/大批量动画急单** |
| **PMC（Metropolis 采样）** | 基于马氏链的自适应路径追踪 | ⭐⭐ | 极擅长捕捉狭小光缝、玻璃液体复杂焦散与深暗间接光 | 珠宝、香水瓶强焦散静帧特写（*注意：动画中极易出现帧间闪烁，慎用于序列！*） |
| **Photon Tracing（光子追踪，现代焦散主力）** | 双向光子映射辅助焦散路径 | ⭐⭐⭐⭐ | **现代替代 PMC 的焦散首选**：在高速出图下清晰还原玻璃/水波焦散且动画稳定 | 泳池水波纹、玻璃香水瓶、钻石折射焦散动画与静帧 |

<a name="s-85ac78798"></a>

### 2. Path Tracing 提速与去噪黄金调参

| 核心参数 | 工程推荐基准值 | 作用机理与避坑要点 |
| :--- | :--- | :--- |
| **`Max. Samples`** | 预览 `64–256`；成图 `512–2048` | 配合 `Adaptive Sampling` 无需盲目拉高到 `4096+` |
| **`Diffuse / Specular / Scatter Depth`** | 默认 `16 / 16 / 8`；优化可降为 `6–8 / 8–12 / 4–8` | 室内多反弹或厚重玻璃/液体叠层时 `Specular Depth` 不宜低于 `8–12`，否则透明体内部发黑 |
| **`GI Clamp`（核心去萤火虫）** | 默认 `1000000`；**生产必降为 `1.0 – 10.0`** | 钳制间接光单次反弹的极端能量尖峰（Fireflies 白色噪点），是提速降噪最立竿见影的开关（注意过低如 `<1.0` 会压暗强间接反光与焦散） |
| **`Adaptive Sampling`（自适应采样）** | **开启**；`Noise Threshold = 0.02 – 0.03`、`Min. Samples = 64–128` | 自动停止已干净区域的算力消耗，把 GPU 集中砸向暗部、景深与透明噪点区 |
| **`Coherent Ratio`（相干率）** | `0`（默认无偏）或静帧 `0.15 – 0.3` | 提高光线相干性可明显提速，但**动画中务必保持 `0`**，否则易诱发帧间色块闪烁 |
| **`Caustic Blur`（焦散模糊）** | `0.1 – 0.5` | 轻微柔化高能折射噪点（仅对非强焦散产品玻璃推荐） |
| **`AI Spectral Denoiser`** | 开启 `Enable Denoising`（在 Camera Imager / AOV 中） | 预览阶段开启 `Denoise on completion` 提速数倍；**成图后期建议同时输出 `Beauty` 与 `Denoised Beauty`**，按需混合保留高频细节 |

> [!TIP]
> **Octane 色彩管理速醒（完整配置见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)）**
> 启用 **OCIO + ACEScg** 管线时，Camera Imager 务必锁死 **`Response = Linear` 且 `Gamma = 1.0`**，并关闭旧式 `Force Tone Mapping`，彻底杜绝双重 Gamma 提亮发白！

---

<a name="s-f112873f7"></a>

## 二、Universal Material 与 Standard Surface 材质全解

**看图**　核对 Universal 的 Albedo、Metallic 与 Roughness。透明玻璃优先检查 Transmission、IOR 和几何厚度，单纯降低 Opacity 会得到不同的光线路径。

![Universal 材质参数](../media/0e00ad3fc669e8.png)

<a name="s-974f8a357"></a>

### 1. Octane 材质球选型格局（2024–2025）
- **`Universal Material`（绝对主力）**：Octane 原生一体化 PBR 材质球，整合电介质、金属、透射、次表面、清漆、绒毛、薄膜干涉、自发光与置换，无缝承接 Substance 3D Painter 贴图。
- **`Standard Surface`（2022.1+ 新增，跨引擎对齐主力）**：严格遵循 Autodesk Standard Surface / **OpenPBR** 规范，参数与 Redshift Standard、Arnold、Houdini MaterialX 几乎一对一互通，非常适合多引擎协作资产。
- **历史独立材质球（`Diffuse` / `Glossy` / `Specular` / `Metallic`）**：仅用于极简场景或老工程兼容。
  - ****：Octane `Metallic` 材质是**纯物理导体材质**（用复数 IOR / Artistic 控反射，完全无漫反射），并非“高光流程”；旧 `Glossy` 才近似传统 Specular/Glossiness；统一现代工作流请直接使用 **`Universal`** 或 **`Standard Surface`**。

<a name="s-c0ddbb531"></a>

### 2. Universal Material 全参数与 Substance 贴图映射总表

> **现代默认校准**：Octane 2020.2+ 默认 BRDF 已升级为 **`GGX (Energy Preserving)`**（多散射能量补偿，高粗糙度金属不发黑）；且 **默认参数为 `Metallic = 0`（电介质）、`Specular = 1`**（资料误称默认金属与高光都是 `1`）。

| Universal Material 通道 | 对应 SP 贴图 | 色彩空间（OCIO） | 核心机理与实战避坑要点 |
| :--- | :--- | :---: | :--- |
| **Albedo** | `BaseColor` / `Albedo` | `sRGB`（或 `ACEScg` EXR） | 控非金属漫反射或金属 `Artistic` 反射色。**黑金属避坑**：不要给纯黑 `0`，给 Float `0.01–0.1` 保留真实金属微反光；**透明玻璃要点**：Albedo 必须为纯黑 `0` 防混浊发雾 |
| **Metallic** | `Metallic` | `Non-color data` | 纯浮点（`0`=电介质，`1`=纯金属）。设为 `1` 时自动接管覆盖电介质 `Specular` 与 `Dielectric IOR` |
| **Specular** | `Specular` / `SpecularLevel` | `Non-color data` | 控电介质光泽层强度（默认 `1`）；仅对非金属或透射表面反射生效。****：真实世界几乎无绝对 `Specular = 0` 物体，做哑光磨砂应调高 **`Roughness`** 而非把 Specular 归零！ |
| **Roughness** | `Roughness`（或反相 `Glossiness`） | `Non-color data` | 控微表面粗糙度。给 `Transmission` 磨砂玻璃加高粗糙度会显著推高 GPU 采样噪点，需相应加大采样与 `GI Clamp` |
| **BRDF & Anisotropy** | `Anisotropy`、`Rotation` | `Non-color data` | 详见下方**各向异性 4 步开启法**；BRDF 一律选 **`GGX (Energy Preserving)`**（废弃无能量补偿的旧 `Octane` 模式） |
| **Dielectric IOR** | `IOR` / `Index` | `Non-color data` | 物理折射率 $n$，按菲涅尔决定非金属反射率 $F_0 = ((n-1)/(n+1))^2$ 与折射角（水 `1.333`、塑料 `1.45–1.55`、玻璃 `1.52`、翡翠 `1.66`、钻石 `2.42`） |
| **Metallic IOR 模式** | — | — | ① **`Artistic`**（推荐，直接用 `Albedo` 控金属色，完美对接 SP）；② **`IOR + Color`**（单组复数 $(n,k)$ + Albedo 染色）；③ **`RGB IOR`**（填真实金属 R/G/B 复折射率，可查 `refractiveindex.info`，忽略 Albedo） |
| **Transmission（透射）** | `Transmission` | `sRGB` / 线性 | 3 大模式：① **`Specular`**（实心玻璃/水晶/液体）；② **`Diffuse`**（大理石/蜡烛/厚塑料/树叶背光透光）；③ **`Thin Wall`**（单面无厚度几何：窗玻璃、肥皂泡、薄塑料袋，**无折射弯折且渲染极快！**） |
| **Fake Shadows（假阴影）** | — | — | **玻璃提速神器（Common 面板）**：让直射光直接穿透透明玻璃照亮内部，无需漫长物理焦散计算！室内窗玻璃、透明罩、产品包装盒**必开**；但需渲染真实物理焦散光斑（如香水瓶/钻石）时必须**关闭** |
| **Medium（体积介质）** | `Absorption` / `Scattering` | — | ① **`Absorption`**：纯体积吸收（按厚度染色的有色玻璃/红酒/饮料，**渲染最快**）；② **`Scattering`**：传统体散射；③ **`Random Walk`**：**现代首选高精度 SSS**（皮肤、玉石、牛奶、硅胶，边缘薄透细节完胜旧 Scattering） |
| **Coating（清漆）** | `Coat` / `Coat Roughness` / `Coat Normal` | `Non-color data` | 在底层之上独立叠加一层透明电介质清漆（汽车金属漆、漆木、湿润地面），自带独立 IOR/Roughness/Bump，瞬间提升真实层次 |
| **Sheen（绒毛光泽）** | `Sheen` / `Sheen Roughness` / `Sheen Bump` | 颜色 `sRGB` / 其余 `Non-color` | 模拟布料、天鹅绒、桃皮绒毛在掠射角的柔和泛白边缘（需搭配较深 Albedo 与适中 Sheen Roughness） |
| **Thin Film（薄膜干涉）** | `Film Width`、`Film IOR` | `Non-color data` | 肥皂泡、水面油膜、光学镀膜镜片的随视角彩虹干涉色；底层反射率越高干涉越鲜明 |
| **Bump / Normal / Displacement** | `Height`、`Normal (OpenGL)` | `Non-color data` | 法线必须用 **OpenGL (`Y+`)**；Displacement 分两种：**`Texture Displacement`**（极快但仅支持 `ImageTexture` 16/32-bit 位图，不支持程序化混合节点）与 **`Vertex Displacement`**（支持所有程序化节点与矢量置换，按细分网格密度变形） |
| **Opacity（镂空透明）** | `Opacity` | `Non-color data` | 纯几何裁剪镂空（树叶、铁丝网、产品贴纸），无折射计算，区别于物理 `Transmission` |
| **Dispersion（色散）** | — | — | 仅在开启 `Transmission` 时生效（值越大棱镜彩虹色散越强，物理上对应阿贝数倒数；极易增加彩色噪点） |
| **Emission（自发光）** | `Emissive` | `sRGB` / 线性 | 发光体建议把 `Albedo / Specular / Metallic` 归零减少无效反弹。**`Blackbody`** 按物理色温（K）发白/暖/冷光；**`Texture Emission`** 可接贴图、`RGBSpectrum` 或 **`GaussianSpectrum`**（模拟霓虹/LED/激光等窄带人造光谱更纯净饱满） |
| **Priority（Nested Dielectrics）** | — | — | **现代多透明体防穿帮必备（Common 面板）**：消除透明介质交叠处的死黑伪影与空气夹层错误（详见下方专题） |

<a name="s-d663e81d1"></a>

### 3. 三大高频实战避坑范式

> [!TIP]
> **实战 ①：拉丝金属 / 唱片各向异性（Anisotropy）4 步正确开启法**
> 仅把拉丝纹贴到 `Bump + Roughness` 上，在物体旋转时无法产生真实的动态扇形高光旋转！正确步骤：
> 1. `BRDF Model` 选 **`GGX (Energy Preserving)`** 或 `Beckmann`（绝不能用旧 `Octane`）；
> 2. 设 **`Anisotropy ≠ 0`**（范围为 `[-1, 1]`，决定拉丝拉伸比例与正交轴向）；
> 3. 给适中 **`Roughness`**（如 `0.2–0.5`，纯镜面 `0` 看不出各向异性拉丝）；
> 4. 将径向/拉丝方向黑白图接入 **`Rotation`** 插槽（`Non-color data`）。

> [!TIP]
> **实战 ②：嵌套电介质（`Nested Dielectrics` / `Priority`）彻底消除液体与玻璃交界黑斑**
> 渲染“玻璃杯 + 液体 + 冰块”时，传统做法要把液体模型严丝合缝贴合杯壁（留缝会出现双层空气折射发黑，穿插又会出现 Z-fighting 乱闪）。Octane 2021+ 原生支持 **Nested Dielectrics**：
> - **建模规则**：让**液体网格稍微穿插进玻璃杯内壁一点点**（冰块同理轻微浸入液体），彻底杜绝空气微缝！
> - **Priority 优先级设置（数字越小优先级越高）**：**玻璃杯 = `1`**（最高，裁掉重叠处的液体） > **液体 = `2`**（裁掉重叠处空气，包覆冰块） > **冰块 = `3`**（若冰块要吃掉重合处液体，则设冰块优先级高于液体，如玻璃 `1` > 冰块 `2` > 液体 `3`）。渲染器自动在交界处计算真实相对折射率 $n_1 / n_2$，清澈无黑边！

> [!WARNING]
> **实战 ③：为什么玻璃罩住了物体内部一片死黑？**
> 99% 是两个原因叠加：① 玻璃材质的 Common 面板忘了勾选 **`Fake Shadows`**（直射灯光能量无法直接穿透玻璃，靠纯 Path Tracing 焦散采样几乎全黑）；② 渲染内核 **`Specular Depth`** 设置太低（每穿过一层双面玻璃至少消耗 `2` 次反射/折射深度，3 层玻璃加液体就需 `10+`）。

---

<a name="s-afbd08069"></a>

## 三、贴图投射（Projection）与变换（Transform）及 Triplanar 实战

**看图**　投射决定坐标从哪里来，变换决定如何平移、旋转、缩放坐标。先接棋盘格观察接缝，再把同一组投射传给材质的其他纹理。

| 坐标输入对照 | 纹理取样范围 |
| :---: | :---: |
| ![坐标输入对照](../media/775c8f7d71546d.png) | ![纹理取样范围](../media/0ea485c8e52819.png) |

理解 Octane 的坐标流向，就能彻底掌握所有 UV 偏移、缩放与无 UV 贴图问题：

```mermaid
flowchart LR
    GEO["3D 几何表面点<br/>(World / Object / UV)"] --> PROJ["1. Projection 节点<br/>虚拟投射器将 3D 坐标映射为 2D 纹理坐标<br/>(Mesh UV / Box / Triplanar / Spherical / Perspective)"]
    PROJ -->|"局部 2D/3D 坐标"| TRANS["2. Transform 节点<br/>对映射后的纹理平面执行 PSR 变换<br/>(缩放平铺 / 旋转 / 位移)"]
    TRANS --> IMG["3. ImageTexture<br/>按最终坐标采样像素"]
```

<a name="s-4abf7fac6"></a>

### 1. `Transform` vs `Projection` 本质差异

| 维度 | `Transform` 节点（纹理空间变换） | `Projection` 节点（投射器 3D 空间变换） |
| :--- | :--- | :--- |
| **变换对象** | 直接变换**纹理本身的 UV / 纹理平面 PSR**（在投射映射**之后**生效） | 变换**虚拟投射器（盒/球/平面/三平面）在 3D 空间中的坐标架 PSR**（支持 `Object` 与 `World` 空间） |
| **以 `Box` 投射为例的行为差异** | 旋转或缩放 `Transform` 时，立方体的**六个面同步、完全一致地**缩放或旋转贴图图案 | 旋转 `Projection` 内部的 Transform 时，虚拟投射盒与模型六面不再正交，导致**不同朝向的面出现斜切、拉伸差异** |
| **与 C4D 材质标签的覆盖关系** | 不改变投射方式，仅在现有投射上叠加偏移与平铺 | 默认 **`Mesh UV`** 继承 C4D 材质标签（UVW、立方体等）；**一旦接入任何其他 Octane Projection 节点，即完全接管并覆盖 C4D 材质标签投射！** |
| **高频工程用途** | 调整贴图平铺密度（`S.X / S.Y`）、局部微调旋转与位移 | 无 UV 模型快速映射、相机投射（`Perspective`）、球面环境贴图（`Spherical`）、三平面无缝映射（`Triplanar`） |

<a name="s-c45c01ce3"></a>

### 2. 常用 Projection 类型与 Triplanar 无 UV 终极方案

- **`Mesh UV`**：读取模型展开的 UVW 坐标（常规资产默认）。
- **`Box`**：沿 ±X / ±Y / ±Z 六向盒子投影，缺点是相邻面 45° 转折处会出现**生硬的硬切接缝**。
- **`Perspective`**：从指定相机视角进行 2.5D 相机投射（配合 Matte Painting 或投影仪效果）。
- **`Spherical` / `Cylindrical`**：球形（HDRI 穹顶/星球）与柱形（瓶身标签）映射。
- **`XYZ to UVW`**：将模型 3D 空间坐标直接映射给程序化纹理或贴图（配合 `Object Space` 随刚体跟随）。
- **🥇 无 UV 硬表面/建筑/岩石终极方案：`Triplanar` 纹理节点 + `Triplanar Projection`**
  - **彻底淘汰带硬接缝的旧 `Box` 投射！**
  - **标准连线**：新建 **`Triplanar` 纹理节点**（将 `ImageTexture` 接入其 `Positive/Negative X, Y, Z` 插槽，支持 6 轴公用同一张贴图或顶面/侧面分贴不同贴图）→ 图像节点的 Projection 设为 **`Triplanar Projection`** → 调节 Triplanar 节点的 **`Blend Angle`**（如 `0.2 – 0.5`）即可在模型曲面拐角处实现**完美无接缝羽化过渡**！
  - 若需统一缩放所有 6 个轴向的贴图密度，直接把一个 `Transform` 节点接入 `Triplanar` 的 `Transform` 端口即可。

---

<a name="s-4eb31d7c6"></a>

## 四、多通道（AOV）、Cryptomatte、Render Layer 与 EXR 导出

**看图**　在 Object Layer 指定分层 ID，再为要输出的层选择对应的 AOV。切换激活层后检查其余物体对反射、阴影和遮挡的贡献。

| Render AOVs | Beauty 与分层 | 激活层设置 |
| :---: | :---: | :---: |
| ![Render AOVs](../media/d63b5b06c021f0.png) | ![Beauty 与分层](../media/d313989694ea0b.png) | ![激活层设置](../media/abd64574fa750d.png) |

<a name="s-9f07f575a"></a>

### 1. 现代导出要点：`Render AOV Manager` + `EXR (Octane)`

> [!WARNING]
> **要点：严禁使用 C4D 原生 `Save` 输出 Octane 多通道与 Cryptomatte！**
> C4D 原生保存面板无法写入 Octane 的完整线性元数据与 **Cryptomatte 哈希清单元数据**，且极易引发色彩空间错乱！
> - **唯一正确路径**：在 `Octane Settings > Render AOV Group` 中打开节点化的 **`Render AOV Manager`** 编排所需通道；
> - 在 `Render Settings > Octane Renderer > Render AOVs`（旧称 Render Passes）中启用保存，格式选 **`EXR (Octane)`**（多层 EXR，或按 AE 需求勾分离独立文件），`Color Space = ACEScg`，`Tonemap Type = Linear`，位深选 **`16-bit Half Float`**（含 Cryptomatte / Z-Depth / Position 时务必选 **`32-bit Float`** 或单独分离 32-bit 数据文件，详见 **[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)** 与 **[AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)**）。

<a name="s-7c9a1e74d"></a>

### 2. 蒙版、ID 与光照通道全景演进表

| 通道类型 | 赋值来源 | 抗锯齿 / DOF / 运动模糊 | 现代推荐度与核心避坑要点 |
| :--- | :--- | :---: | :--- |
| **Cryptomatte（Object / Material / Instance / Geo）** | 自动按物体名 / 材质名 / 实例名生成 | ✅ **完美无损支持**（毛发、半透明、景深与运动模糊边缘零锯齿） | ⭐⭐⭐⭐⭐ **2024–2025 绝对首选！** 必须走 `EXR (Octane)` 32-bit 输出，进 AE/Nuke 用原生 Cryptomatte 插件吸管即点即抠 |
| **Light Pass ID / Light Mixing** | Octane Light Tag > `Light Pass ID`（1–20） | ✅ 纯线性光学精确 | ⭐⭐⭐⭐⭐ 后期在 32-bit 线性空间中无损单独调整每盏灯的亮度与色温，零返工重渲 |
| **Custom AOV（1–20）** | Octane Object Tag 或材质内指定 Custom AOV | 较佳（支持设仅主射线或含反射/折射） | ⭐⭐⭐⭐ 隔离特定材质/物体生成自定义黑白蒙版（老版本偶发带反射刷新 Bug，切换一次视图即可刷新） |
| **Baking Group ID** | Octane Object Tag > `Bake ID` | 一般（仅硬边色块，半透明/景深欠佳） | ⭐⭐⭐ 旧工作流中**平替 Render Layer ID 的最佳选择**，可把珍贵的 Render Layer ID 彻底解放给分层阴影合成 |
| **Motion Vector AOV** | 需先开启相机运动模糊（可勾保留 Beauty 清晰） | — | ⭐⭐⭐⭐ 供 AE `RSMB` / Nuke `VectorBlur` 后期高速补运动模糊，避免 Beauty 双重模糊 |
| **Object ID / Material ID / Object Layer Color** | 物体编号 / 材质 / Tag 颜色 | 较弱（纯色硬边） | ⭐⭐ 仅适用于快速 PS 魔棒选区或兼容早期老管线 |
| **Render Layer Mask** | Render Layer ID | ❌ **完全不支持景深（DOF）与运动模糊！** | ⛔ **严禁使用！** 它是调用 **C4D CPU 渲染** 的遗留功能，严重拖慢出图且 Live Viewer 不可预览！ |

<a name="s-8d861a4cb"></a>

### 3. Octane Render Layer 四大模式精解（补全实拍合成核心）

在 `Octane Object Tag > Object Layer` 中为不同主体分配 `Layer ID`（如主体 = `1`，环境地面 = `2`），再在 `Octane Settings > Render Layer` 中激活目标层并选择以下 4 种合成模式：

| Render Layer 模式 | 画面实际渲染输出内容 | 典型 VFX / 广告合成用途 |
| :--- | :--- | :--- |
| **`Normal`** | 正常渲染全部图层（不启用分层隔离） | 常规整图输出 |
| **`Hide inactive layers`** | 仅渲染当前激活层；非激活层对相机不可见，**但仍保留非激活层投射到激活层上的阴影、遮挡与环境反射** | 完美抠出主角前景层，同时保持主角身上真实的环境光影与遮挡关系 |
| **`Only side effects`** | 当前激活层本体被隐藏挖空，**仅渲染激活层投射到非激活层上的阴影、反射、折射等“副作用”** | 单独提取主角落在实拍地面上的真实投影与桌面倒影，在后期以正片叠底/相加叠加回实拍底片 |
| **`Hide from camera`** | 当前激活层对相机隐形，但依然照亮场景并在其他物体上产生完整反射与阴影 | 隐形补光板、隐藏的高光反射卡（例如仅让产品玻璃倒映出柔和渐变灯箱而不挡住镜头） |

---

<a name="s-a26e9b3e8"></a>

## 五、Cinema 4D 渲染路径变量 Tokens 完整速查与生产模板

**看图**　先试渲染同一工程的两台相机和相邻两帧。检查目录、帧号与通道名是否都能区分，避免批量渲染覆盖。

![Cinema 4D 输出命名](../media/69029b86e7f72c.jpg)

Cinema 4D 的 `Save` 路径框与 Octane / Redshift 渲染路径均原生支持 **相对路径** 与 **变量令牌（Tokens）**，彻底消灭“忘改文件名把昨天渲了一夜的序列覆盖掉”的悲剧。

<a name="s-e63dce5a3"></a>

### 1. 相对路径规则（基于当前 `.c4d` 工程文件位置）
- 不写路径前缀（如 `beauty`）：直接输出到当前 `.c4d` 文件所在的**同级目录**。
- `./renders/beauty`：自动在工程目录下创建并输出到 `renders` 子文件夹。
- `../renders/beauty`：向上跳一级父目录，输出到同级的 `renders` 文件夹（最适合 `/scenes` 与 `/renders` 并列的规范工程目录结构）。

<a name="s-b851f8ba9"></a>

### 2. C4D 核心 Tokens 完整字典

| 分类 | Token 写法 | 展开含义 | 典型展开示例 |
| :--- | :--- | :--- | :--- |
| **工程与镜头** | `$prj` | 当前 C4D 工程文件名（不含 `.c4d` 扩展名） | `Shot010_v03` |
| | `$take` | 当前激活的 **Take（场次/变体）** 名称（多配色/多镜头批渲核心） | `Take_ColorRed` |
| | `$camera` | 当前激活渲染相机名称 | `Cam_Hero` |
| **通道与渲染器** | `$pass` | 多通道 / 对象通道 / AOV 名称（**提示**：将 `$pass` 用作文件夹名时，C4D 自动省去文件名末尾冗余的通道后缀） | `Beauty` / `Diffuse` |
| | `$userpass` | 渲染设置树状图中双击手动重命名后的自定义通道名 | `KeyLight_Pass` |
| | `$aov` | Redshift AOV Manager 专用通道令牌 | `Cryptomatte` |
| | `$rs` | 当前激活的渲染设置（Render Setting）名称 | `OC_Final_4K` |
| | `$renderer` | 当前渲染器引擎名称 | `Octane` / `Redshift` |
| **规格与时间轴** | `$width` / `$height` | 渲染输出的像素宽度 / 高度 | `1920` / `1080` |
| | `$res` | 完整分辨率字符串 | `1920X1080` |
| | `$frame` | 当前渲染动画帧号 | `0024` |
| | `$range` | 工程渲染起止帧范围 | `0_120` |
| | `$fps` | 工程帧速率 | `24` / `30` |
| **日期与主机** | `$YYYY` / `$YY` / `$MM` / `$DD` | 4 位年 / 2 位年 / 月 / 日 | `2026` / `26` / `12` / `20` |
| | `$hh` / `$mm` / `$ss` | 渲染开始时的 时 / 分 / 秒 | `14` / `35` / `59` |
| | `$username` / `$computer` / `$author` | 系统用户名 / 机器名 / 工程信息作者 | `artist` |

<a name="s-ef816c1e4"></a>

### 3. 四套开箱即用的生产级路径模板（直接复制粘贴）

```text
# 1. 常规单序列防覆盖（按工程名与相机自动建目录）
./renders/$prj/$camera/$prj_$camera_

# 2. 多 Take 变体 + 多机位全自动批渲（电商多配色/多镜头神器）
./renders/$prj/$take/$camera/$prj_$take_$camera_

# 3. 单层独立 EXR 分通道输出（强烈推荐配合 AE 2024-2025 原生 OCIO，彻底告别 EXtractoR 污染！）
./renders/$prj/$take/$pass/$prj_$take_$pass_

# 4. 带日期与分辨率的客户终版交付归档
./deliver/$YYYY$MM$DD_$prj/$res/$camera_$prj_
```

---

<a name="s-02d087771"></a>

## 六、体系衔接导航

- 返回知识体系地图：**[总览与快速复习手册](00-总览与快速复习手册.md)**
- PBR 光学、BRDF 与法线底层基础：**[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**
- Octane OCIO、ACEScg 与 AE 32-bit 合成防坑：**[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**
- 对比 Redshift 采样与材质体系：**[Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)** · **[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)**
- 对比 AOV / Cryptomatte / EXR 通用合成管线：**[AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)**
- Substance 3D Painter 贴图制作与 Octane 导出对接：**[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**

---

[← AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md) · [Substance3DPainter材质绘制与PBR贴图管线 →](09-Substance3DPainter材质绘制与PBR贴图管线.md) · [Render 目录](README.md) · [DCC](../README.md)
