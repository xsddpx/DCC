[DDC](../README.md) · [Render 目录](README.md)

# 01 · PBR 物理光学、BRDF 与贴图基础

[Texture / Shader / Material 三层架构与端口映射](#s-846d1cb22) · [物理光学分解与现代 BRDF / BSDF 数学核心](#s-f92eaf1a0) · [PBR 两大工作流与 Albedo / BaseColor / Diffuse 终极辨析](#s-42da10802) · [法线、凹凸与置换贴图深度规范](#s-659d6f361) · [跨渲染器程序化噪波（fBm）与 Pref 防游移指南](#s-0d51fb71a) · [体系衔接导航](#s-02d087771)

> [!NOTE]
> **本章定位**
> 1. **底层物理基石**：建立跨引擎通用的现代 PBR 物理认知，从光与表面的能量分配出发，打通 **BRDF / Cook-Torrance 微表面理论 → 多散射 GGX → OpenPBR Surface** 演进主线。
> 2. **输入与输出**：精准区分 `Texture / Shader / Material`、厘清 `Albedo / BaseColor / Diffuse`、给出 **Metallic ↔ Specular 互转公式与 `0.04`（线性）vs `56`（8-bit sRGB）陷阱**、红牌纠正法线 **OpenGL (`Y+`) vs DirectX (`Y-`) 反转绿通道 G** 等行业常见硬伤。
> 3. **跨引擎实战衔接**：沉淀通用的 fBm 程序化噪波参数与动画网格 **`Pref` 参考姿态防游移**方案；下游分别衔接色彩管线 **[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**、Redshift 材质 **[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)**、Octane 管线 **[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)** 与贴图制作 **[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**。

---

<a name="s-846d1cb22"></a>

## 一、Texture / Shader / Material 三层架构与端口映射

初学材质节点时最容易混淆「贴图、着色器、材质」三者边界，也常误把纹理窄化为“2D 图片”。现代 3D 渲染管线中，三者是严格的**数据 → 算法 → 资产封装**三层架构：

| 层级 | 严格技术定义 | 通俗类比 | 常见形态与工程实体 |
| :--- | :--- | :--- | :--- |
| **Texture（纹理）** | 空间变化的**数据场**（离散像素阵列或连续数学函数），向着色器提供颜色、标量、向量或高度输入 | 原料与调料 | 2D 位图（PNG/EXR/UDIM 序列）、3D 体积纹理（VDB/3D Noise）、程序化数学纹理（fBm/Voronoi/Triplanar） |
| **Shader（着色器 / BSDF）** | 运行在 GPU/CPU 上的**光传输计算数学模型**，依据输入的纹理参数、表面法线与入射光计算最终出射辐射率 | 加工算法与机台 | `OpenPBR Surface`、`RS Standard Material`、`Octane Universal`、`MtlX Standard Surface`、`Principled BSDF` |
| **Material（材质）** | 挂载在几何体上的**完整外观资产封装**，打包了 Surface + Volume + Displacement 节点网络及渲染覆盖属性 | 成品封装包 | `.c4d` 材质球、`.mtlx`（MaterialX）、`.sbsar`、USD Material Prim、Blender Material Data-Block |

<a name="s-1acdbb5dc"></a>

### 1. 跨引擎节点接口数据类型对照

理解节点端口的**底层数学维度**，即可在任意渲染器之间无缝迁移材质逻辑：

| 数据类型 | 数学本质与典型用途 | Blender 端口色 | Redshift（C4D 新节点） | Octane（C4D 节点） | MaterialX（Karma/USD） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **标量（Scalar / Float）** | 单通道浮点（粗糙度、金属度、IOR、遮罩，常见 `[0, 1]`） | 灰色 | 绿/灰色浮点（Float） | 浅灰/白色（FloatTexture / Grayscale） | `float` |
| **颜色（Color / RGB）** | 3 通道线性或 sRGB 归一化向量 `(R, G, B)` | 黄色 | 橙/黄色（Color） | 绿色/彩色纹理接口（RGB / Texture） | `color3` |
| **向量（Vector / Normal）** | 3 维方向或空间坐标 `(X, Y, Z)`（法线、UV、切线、位移） | 蓝紫色 | 蓝色/紫色（Vector / Bump） | 蓝色（Transform / Projection / Normal） | `vector3` |
| **着色器（Closure / Shader）** | 光传输函数闭包输出（不可直接做普通数值加减，仅能 Mix/Add/Layer） | 绿色 | 红色/输出端口（Material / Closure） | 棕色/材质总输出（Material / Mix） | `surfaceshader` |

---

<a name="s-f92eaf1a0"></a>

## 二、物理光学分解与现代 BRDF / BSDF 数学核心

**看图**　把着色点当成坐标原点，固定观察向量再移动入射光。镜面反射的半程向量接近法线时，高光最容易观察。

![光线方向与表面法线](../media/fc52f19f341800.png)

<a name="s-686a5ae64"></a>

### 1. 真实表面光交互的能量分配

当一束入射光（不考虑自发光）照射到物体表面时，受物理**能量守恒定律**约束，总光通量只能分解为**表层直接反射**与**透射进入内部（吸收、折射或散射）**两大部分：

$$\Phi_{\text{in}} = \Phi_{\text{specular}} + \Phi_{\text{refract / scatter}} + \Phi_{\text{absorbed}}$$

```mermaid
flowchart LR
    IN["入射光通量<br/>Phi_in"] --> SPLIT{"表面菲涅尔界面<br/>F(theta, F0)"}
    SPLIT -->|"表面直接镜面反射<br/>Specular"| SPEC["微表面高光反射<br/>(导体带色 / 电介质呈光源色)"]
    SPLIT -->|"透射进入物体内部<br/>1 - F"| SUB{"介质类型判定"}
    SUB -->|"导体 / 金属<br/>Metallic = 1"| ABS_M["被自由电子迅速吸收转热能<br/>(Diffuse = 0)"]
    SUB -->|"不透明电介质<br/>塑料 / 木 / 石"| DIFF["浅表层微尺度散射再射出<br/>(形成 Diffuse 漫反射)"]
    SUB -->|"半透明电介质<br/>皮肤 / 玉 / 蜡"| SSS["毫米~厘米级次表面散射<br/>(BSSRDF / Random Walk SSS)"]
    SUB -->|"透明电介质<br/>玻璃 / 水 / 钻石"| TRANS["斯涅尔定律折射穿透<br/>(BTDF + 比尔-朗伯体积吸收)"]
```

| 材质类别 | 表层直接反射（Specular，菲涅尔控制） | 透射进入内部的光线去向 | 渲染表现与关键参数规范 |
| :--- | :--- | :--- | :--- |
| **导体（金属，`Metallic = 1`）** | 极高反射率（$F_0 \approx 50\%\text{–}99\%$），**高光带自身金属色相**（由复数折射率 $n, k$ 决定） | 被自由电子几乎瞬间吸收转化为热能，**无漫反射（`Diffuse = 0`）** | 全部视觉色彩均由镜面反射（BaseColor / RGB IOR）提供；Roughness 控制反射清晰度 |
| **不透明电介质（塑料/漆/石/木，`Metallic = 0`）** | 较低且无色（$F_0 \approx 2\%\text{–}8\%$，典型值 $4\%$ 即 $n \approx 1.5$），**白光下高光为白色**；掠射角趋近 $100\%$ | 穿透浅表层经多次微散射并被色素选择性吸收，从极近处重新射出 → **即 Diffuse（漫反射）** | `BaseColor` 控漫反射反照率；`IOR` / `Specular` 控表层白高光强度 |
| **半透明电介质（皮肤/玉/蜡/牛奶）** | 同电介质（无色表层菲涅尔高光） | 深入内部传播显著距离（毫米至厘米级）后从**另一表面点**出射 → **BSSRDF / SSS** | 现代首选 **Random Walk SSS**，配合散射半径（RGB Radius）与各向异性相函数 $g$ |
| **透明电介质（玻璃/水/钻石）** | 同电介质（由 $n$ 决定 $F_0$ 与全角度反射率） | 按斯涅尔定律弯折透射（**BTDF**），并遵循比尔-朗伯定律 $T = e^{-\sigma_a d}$ 随厚度指数衰减着色 | **Albedo 必须为纯黑 `(0, 0, 0)`** 避免发浑；由 Transmission + IOR + Absorption Medium 驱动 |

> [!WARNING]
> **彻底废弃 `Albedo = SPECULAR + SCATTER` 错误公式**

> - **正确物理表述**：入射光总能量 = `表面镜面反射 (Specular)` + `进入体内的透射能量（被吸收、折射，或经内部散射形成 Diffuse / SSS）`。
> - **Albedo（反照率）** 只是材质固有反射比例属性（非金属指漫反射率，金属指镜面反射率 $F_0$），绝不是 Specular 与 Scatter 的简单相加。

---

<a name="s-5e4618ada"></a>

### 2. BRDF 定义、三大数学公理与值域误区拆解

**BRDF（双向反射分布函数，Bidirectional Reflectance Distribution Function）** 数学上定义为出射方向 $\omega_o$ 的微分辐射率与入射方向 $\omega_i$ 的微分辐照度之比（单位 $\text{sr}^{-1}$）：

$$f_r(\mathbf{x}, \omega_i, \omega_o) = \frac{dL_o(\mathbf{x}, \omega_o)}{L_i(\mathbf{x}, \omega_i)\cos\theta_i\,d\omega_i}$$

> **术语家族**：当考虑光线入射点 $\mathbf{x}_i$ 与出射点 $\mathbf{x}_o$ 发生空间位移（次表面散射）时，推广为 **BSSRDF**；将表面反射（BRDF）与透射折射（BTDF）合并统称为 **BSDF（双向散射分布函数）**。

物理上有效的 BRDF 必须严格遵守 **三大数学公理**：
1. **非负性（Positivity）**：$\forall \omega_i, \omega_o,\; f_r(\omega_i, \omega_o) \ge 0$。
2. **Helmholtz 互易性（Reciprocity）**：$f_r(\omega_i, \omega_o) = f_r(\omega_o, \omega_i)$（交换入射光与视线方向反射率完全相等，是双向路径追踪 BDPT 的理论基础）。
3. **能量守恒（Energy Conservation）**：表面反射出的总能量绝不能大于入射能量：

$$\forall \omega_o,\quad \int_{\Omega} f_r(\omega_i, \omega_o)\cos\theta_i\,d\omega_i \le 1$$

> [!TIP]
> **消除经典困惑：为什么 BRDF 值域是 $[0, +\infty)$，却又说能量守恒在 $[0, 1]$ 内？**
> 许多翻译文章把这两句话生硬拼在一起造成前后矛盾。本质原因在于 **$f_r$ 是概率密度形态的分布函数（单位 $\text{sr}^{-1}$）**，而非百分比：
> - 理想镜面在单一精确反射方向上呈现狄拉克 $\delta$ 函数脉冲，该方向的值可趋近 $+\infty$；
> - 真正受能量守恒约束在 $[0, 1]$ 区间内的，是 **$f_r \cos\theta_i$ 在整个上半球立体角 $\Omega$ 上的积分值**（定向-半球反射率 $\rho_{dh} \le 1$）。

---

<a name="s-b3b680038"></a>

### 3. Cook-Torrance 微表面模型、IOR 物理真相与多散射 GGX

现代 PBR 渲染器普遍采用基于微表面理论的 **Cook-Torrance 镜面反射模型**：

$$f_{\text{spec}}(\omega_i, \omega_o) = \frac{D(\mathbf{h}; \alpha)\, G(\omega_i, \omega_o; \alpha)\, F(\omega_o, \mathbf{h}; F_0)}{4\,(\mathbf{n}\cdot\omega_i)(\mathbf{n}\cdot\omega_o)}$$

其中 $\mathbf{h} = \frac{\omega_i + \omega_o}{\|\omega_i + \omega_o\|}$ 为半程向量，$\alpha = \text{Roughness}^2$ 为重映射后的微表面粗糙度参数：

- **$D(\mathbf{h}; \alpha)$ —— 法线分布函数（NDF）**：统计微表面法线恰好朝向半程向量 $\mathbf{h}$ 的面积比例。
  - **行业唯一现代标准**：**GGX（Trowbridge-Reitz）**。相比早期 Phong / Beckmann，GGX 拥有更尖锐的高光核心与更长、更柔和的高光拖尾光晕，极度贴近真实金属与光滑漆面；扩展到双轴 $(\alpha_x, \alpha_y)$ 即可物理再现拉丝金属、唱片、丝绸的**各向异性（Anisotropy）**高光。
- **$G(\omega_i, \omega_o; \alpha)$ —— 几何遮挡-阴影函数（Shadowing-Masking）**：统计微表面凹槽对入射光的自遮挡（Shadowing）与对反射视线的自掩蔽（Masking），现代默认采用 **Smith Height-Correlated GGX**。
- **$F(\omega_o, \mathbf{h}; F_0)$ —— 菲涅尔反射项（Fresnel）**：描述真实世界所有材质在掠射角（视角趋近平行于表面，$\theta \to 90^\circ$）反射率均趋近 $100\%$ 的现象。实时与主流着色器广泛采用 **Schlick 近似**：

$$F(\theta) = F_0 + (1 - F_0)(1 - \cos\theta)^5, \qquad F_0 = \left(\frac{n - 1}{n + 1}\right)^2\;\text{（真空/空气界面的电介质正入射反射率）}$$

> [!WARNING]
> **IOR（折射率）的物理真相**
> 资料常把 IOR 误解为“控制 Diffuse 与 Specular 比例的滑块，1 无高光、8 最大高光”。这是彻底错误的概念！
> - **物理真相**：IOR 是光学**折射率 $n$**（光在真空中速度与介质中速度之比）。它一方面通过斯涅尔定律决定透射光的弯折角度，另一方面直接代入菲涅尔公式计算电介质的正入射反射率 $F_0$ 与全角度反射曲线。
> - 当 $n = 1.0$ 时，$F_0 = 0$（与空气无光学边界，无反射无折射）；旧版 Octane UI 面板上限 `8` 只是软件滑块封顶值（对应 $F_0 \approx 60.5\%$），绝非物理最大值。

**常见电介质物理 IOR 与对应 $F_0$ 速查表**：

| 常见电介质材质 | 物理折射率 $n$ (IOR) | 正入射反射率 $F_0$（线性） | 典型质感特征 |
| :--- | :---: | :---: | :--- |
| 空气 / 真空 | `1.00` | `0.000` (0%) | 无光学反射界面 |
| 冰 / 水 | `1.31` / `1.333` | `0.018` / `0.020` (2%) | 清透弱高光，掠射反射强烈 |
| 普通塑料 / 漆面 / 木蜡 | `1.45 – 1.55` | `0.034 – 0.046` (**约 4%**) | **PBR 默认电介质基准（$n = 1.5 \Rightarrow F_0 = 0.04$）** |
| 窗玻璃 / 光学玻璃 | `1.50 – 1.52` | `0.040 – 0.043` | 清晰折射与适中表面反光 |
| 翡翠 / 蓝宝石 / 红宝石 | `1.66 – 1.77` | `0.062 – 0.077` | 宝石级明亮光泽 |
| 钻石 | `2.417` | `0.172` (17.2%) | 极强正入射闪耀反射与色散 |

<a name="s-de887f69a"></a>

#### 粗糙度、多散射能量补偿（Multiscattering GGX）与明暗真相
- **传统单次散射 GGX 的缺陷**：经典 Cook-Torrance 仅计算光线在微表面上的**单次弹射**，直接丢弃了在微凹槽内发生二次及以上弹射的能量。这导致 Roughness 趋近 `1.0` 时，纯金属材质会违背能量守恒而**异常发黑变暗**。
- **现代多散射能量补偿（Multiscattering GGX）**：2020 年后的所有主流渲染器（Octane `GGX (Energy Preserving)`、Redshift、Arnold、Blender 4.x/5.x、OpenPBR）均内置多散射能量补偿项，补全微凹槽二次弹射能量，使高粗糙度金属依然保持真实的哑光亮度。
- **彻底“粗糙度越高画面越暗”的片面论断**：
  - **纯金属（`Metallic = 1`）**：低粗糙度高光极亮、暗部极黑（视觉反差极大）；高粗糙度高光铺开、反差柔和，现代多散射引擎下总反射能量守恒，并不会像旧引擎那样发黑。
  - **深色电介质（黑漆、湿柏油、黑橡胶）**：低粗糙度（抛光或浸水）将无色白高光聚成极窄亮点，其余视角透出深邃底色，**显得更黑、更饱和**；调高粗糙度后，4% 的无色白高光均匀弥散到全视角，叠加在深色底色上反而**显得发灰、发白（更亮且低饱和）**！

---

<a name="s-a511d0a11"></a>

### 4. 着色器统一趋势：从 Disney BRDF 到 OpenPBR Surface

2024–2026 年跨软件资产交换的最大突破，是全行业从各自为战的通用材质球正式收敛向由 **Academy Software Foundation (ASWF)** 托管的统一开源标准 —— **OpenPBR Surface**（由 Autodesk 与 Adobe 联合发起，Redshift、Arnold、MaterialX/Karma、Blender 与 USD 全面拥抱）：

```mermaid
flowchart LR
    P["经典经验模型<br/>Phong / Blinn-Phong<br/>(非能量守恒)"] --> D["2012 Disney<br/>Principled BRDF<br/>(艺术家友好参数化)"]
    D --> S1["Autodesk<br/>Standard Surface"]
    D --> S2["Adobe<br/>Standard Material"]
    S1 --> OP["2024-2026 行业统一标准<br/>OpenPBR Surface<br/>(ASWF / MaterialX / RS / Arnold)"]
    S2 --> OP
```

**OpenPBR Surface 的核心分层物理模型（由内向外叠层）**：
1. **底层主体（Substrate）**：`Base`（漫反射含 Oren-Nayar 粗糙度）+ `Metal`（多散射能量补偿导体，含 `F82` 边缘色调控制）+ `Subsurface`（Random Walk 次表面）+ `Transmission`（透射与比尔-朗伯吸收）。
2. **介质高光层（Specular）**：带物理 IOR 的电介质镜面层，可选叠加 `Thin Film`（薄膜干涉彩虹效应）。
3. **透明清漆层（Coat）**：独立的顶层透明电介质（支持独立粗糙度、IOR、法线与变暗模拟，模拟车漆/湿润涂层）。
4. **表层绒毛与发光（Fuzz / Emission / Geometry）**：微纤维掠射绒光（原 Sheen）、物理自发光与镂空透明度（Opacity / Thin Walled）。

---

<a name="s-42da10802"></a>

## 三、PBR 两大工作流与 Albedo / BaseColor / Diffuse 终极辨析

<a name="s-7e45fb488"></a>

### 1. 术语与色彩内容对比

| 术语 | 所属管线 | 是否含光照阴影 / AO | 非金属区域存储内容 | 金属区域存储内容 |
| :--- | :--- | :---: | :--- | :--- |
| **传统 Diffuse** | 非 PBR 旧管线（Lambert/Phong） | **含**（常烘焙环境阴影、AO、甚至假高光） | 固有色 + 明暗阴影 | 暗灰色底色 + 手绘高光 |
| **PBR BaseColor / Albedo** | **Metallic / Roughness**（现代主流） | **绝不含**（纯粹无方向光照的固有反照率） | 漫反射反照率（sRGB 推荐 **`50–240`**，避免死黑 `<30` 或过曝纯白 `>243`） | 金属镜面反射率 $F_0$（高亮高反，通常 sRGB **`180–255`**） |
| **PBR Diffuse** | **Specular / Glossiness**（传统/部分离线） | **绝不含** | 漫反射反照率 | **纯黑 `(0, 0, 0)`**（因金属无漫反射，颜色全部移入 `Specular` RGB 图） |

> [!TIP]
> **一句话彻底分清 `BaseColor` 与 `PBR Diffuse`**
> 两者在非金属区域存储的完全是同一样东西（无光影漫反射反照率）；**唯一的实质差异，就是金属区域的镜面反射色（$F_0$）存放在哪张贴图里**：Metallic 流程存在 `BaseColor` 里，Specular 流程把 `Diffuse` 的金属区涂黑、把金属色存进 `Specular` 图里。

<a name="s-110e382c0"></a>

### 2. Metallic / Roughness vs Specular / Glossiness 对比与精确互转

```mermaid
flowchart LR
    subgraph MR["Metallic / Roughness 流程 (现代主流)"]
        BC["BaseColor (RGB)<br/>非金属漫反射 + 金属F0"]
        MT["Metallic (灰度 Raw)<br/>0=电介质 / 1=金属"]
        RG["Roughness (灰度 Raw)<br/>0=镜面 / 1=粗糙"]
    end

    subgraph SG["Specular / Glossiness 流程"]
        DF["Diffuse (RGB)<br/>非金属漫反射 / 金属纯黑"]
        SP["Specular (RGB)<br/>电介质F0≈0.04 / 金属F0色"]
        GL["Glossiness (灰度 Raw)<br/>0=粗糙 / 1=镜面"]
    end

    BC -->|"x (1 - Metallic)"| DF
    MT -->|"lerp(0.04, BaseColor, Metallic)"| SP
    BC -->|"金属区转移"| SP
    RG -->|"1 - Roughness"| GL
```

| 对比维度 | Metallic / Roughness（2024–2026 绝对主流） | Specular / Glossiness | 两大流程通用贴图（Common Maps） |
| :--- | :--- | :--- | :--- |
| **核心贴图组合** | `BaseColor (RGB)` + `Metallic (灰度)` + `Roughness (灰度)` | `Diffuse (RGB)` + `Specular (RGB)` + `Glossiness (灰度)` | `Normal`、`Height/Displacement`、`AO`、`Opacity`、`Emissive` |
| **黑白微表面定义** | **白 (`1`) = 粗糙，黑 (`0`) = 光滑** | **白 (`1`) = 光滑，黑 (`0`) = 粗糙** | 严格互补：$\text{Roughness} = 1 - \text{Glossiness}$ |
| **显存占用与防错性** | 省显存（Metal + Rough 仅 2 个单通道灰度）；默认锁定电介质 $F_0 = 4\%$ 极难调出违背能量守恒的假材质；金属/非金属交界插值偶现细微白边 | 允许用 RGB 自由指定特殊电介质的 $F_0$（如钻石/宝石），边缘过渡极干净；但 Specular 占 3 通道且容易调出过亮破守恒材质 | 现代着色器（RS Standard / Octane Universal / OpenPBR）均以 Metal-Rough 为主并保留 IOR / Specular Level 微调非金属 $F_0$ |
| **引擎归属** | Substance Painter、UE5、Unity、Blender、RS Standard、**Octane Universal** | V-Ray 旧流程、部分影视 Specular 资产、Octane 旧 `Glossy` 材质 | ****：Octane `Metallic` 材质是纯物理导体材质（无漫反射），并非“使用高光流程”！ |

<a name="s-da33773f5"></a>

#### 精确数学互转公式与 `0.04` vs `56` 色彩空间陷阱

1. **Metallic / Roughness $\rightarrow$ Specular / Glossiness**（全部计算必须在**线性空间**执行）：
   $$\text{Diffuse}_{\text{lin}} = \text{BaseColor}_{\text{lin}} \times (1 - \text{Metallic})$$
   $$\text{Specular}_{\text{lin}} = \text{lerp}\!\left(0.04,\; \text{BaseColor}_{\text{lin}},\; \text{Metallic}\right) = 0.04\,(1 - \text{Metallic}) + \text{BaseColor}_{\text{lin}} \cdot \text{Metallic}$$
   $$\text{Glossiness} = 1 - \text{Roughness}$$

2. **Specular / Glossiness $\rightarrow$ Metallic / Roughness**（需配合金属遮罩 `Metallic`）：
   $$\text{BaseColor}_{\text{lin}} = \text{lerp}\!\left(\text{Diffuse}_{\text{lin}},\; \text{Specular}_{\text{lin}},\; \text{Metallic}\right)$$
   $$\text{Roughness} = 1 - \text{Glossiness}$$

> [!WARNING]
> **电介质默认 $F_0$ 的 `0.04`（线性）vs 灰度 `56`（8-bit sRGB）**
> 不少老教程写“金属度转高光流程时，非金属区域填充灰度 `56`”，却闭口不谈色彩空间，导致在线性节点里误填 `56 / 255 ≈ 0.22` 使塑料反光亮如金属！
> - **在线性空间（渲染器节点 / 16-bit EXR / Shader 代码）**：标准电介质 4% 反射率对应浮点数 **`0.04`**。
> - **在 8-bit sRGB 空间（Photoshop / 8-bit PNG）**：对 `0.04` 做精确分段 sRGB 编码并乘以 `255`，结果约为灰度 **`56`**（近似幂律 $0.04^{1/2.2}\times 255 \approx 59$）。两者代表**完全相同的物理反射率**，跨空间绝不能混用！

---

<a name="s-659d6f361"></a>

## 四、法线、凹凸与置换贴图深度规范

**看图**　切线空间法线以局部表面为基准，物体空间法线以模型坐标为基准。换引擎后凹凸颠倒，先核对绿色通道约定，再核对切线基和三角化。

| 法线方向与编码 | 展开后的法线纹理 |
| :---: | :---: |
| ![法线方向与编码](../media/369db2b20fade8.jpg) | ![展开后的法线纹理](../media/de7f1344003154.jpg) |

<a name="s-6a19d6141"></a>

### 1. 三类表面微几何细节技术对比

| 技术类型 | 贴图格式与通道 | 是否改变真实几何轮廓 | 是否产生真实自阴影 | 渲染开销 | 工程最佳适用场景 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Bump（凹凸）** | 1 通道灰度高度图（`Raw` / `Non-Color`，建议 16-bit） | ❌ 否 | ❌ 否 | 极低 | 细微噪点、布纹肌理、程序化微凹凸（通过相邻像素梯度近似扰动法线，精度略逊于法线图） |
| **Normal（切线空间法线）** | 3 通道 RGB 向量图（`Raw` / `Non-Color`，整体淡蓝紫 `(128, 128, 255)`） | ❌ 否 | ❌ 否 | 低 | 影视/游戏绝对主力：高模细节烘焙到低模、支持骨骼/布料变形，提供精确 3D 表面朝向 |
| **Displacement（置换）** | 16-bit / 32-bit 浮点灰度或矢量图（EXR / TIFF，`Raw`） | ✅ **是**（真实沿法线推移顶点） | ✅ **是** | 高（依赖高细分或微多边形） | 特写砖石、地貌山脉、大起伏织物、剪影轮廓必须真实的近景主体 |

> [!TIP]
> **16-bit / 32-bit 高度与法线防阶梯断层（Stair-Stepping）要点**
> 8-bit 图像仅有 `256` 级整数灰阶，用于 **Displacement（置换）** 或缓坡 **Bump / Normal** 时，会在曲面高光处出现肉眼可见的等高线锯齿台阶（Banding）。工程规范：**所有高度/置换图务必用 16-bit PNG/TIFF 或 32-bit EXR；法线贴图也推荐 16-bit 无损格式，严禁使用有损 JPG 压缩！**

---

<a name="s-6c1e2c676"></a>

### 2. 法线贴图数学编码与空间类型

法线贴图并非记录“高度”或“离开表面的距离”（那是高度图 Height Map），其每个**纹素（Texel，纹理像素，并非几何顶点）**存储的是归一化单位法向量 $\vec{N} = (N_x, N_y, N_z) \in [-1, 1]$，经线性区间映射编码进图像通道 $[0, 1]$：

$$\text{RGB} = \frac{\vec{N} + 1}{2}, \qquad \vec{N} = 2 \cdot \text{RGB} - 1$$

- **R 通道（$X$）**：切线左右偏转（`0.5` = 平直无偏转）。
- **G 通道（$Y$）**：副切线上下偏转 —— **OpenGL 与 DirectX 唯一的差异通道！**
- **B 通道（$Z$）**：垂直于几何表面向外，始终满足 $N_z \ge 0$，因此编码值恒位于 `[0.5, 1.0]`（8-bit 下为 `128–255`），这正是切线空间法线贴图整体呈现**淡蓝紫色 `(128, 128, 255)`** 的数学原因。

| 法线空间类型 | 外观视觉特征 | 支持骨骼/蒙皮变形？ | 跨模型复用？ | 适用场景 |
| :--- | :--- | :---: | :---: | :--- |
| **Tangent Space（切线空间）** | 整体均匀淡蓝紫色 | ✅ **完美支持** | ✅ **支持**（如通用砖墙/布料无缝法线） | **99% 场景默认标准**（角色、道具、通用材质库） |
| **Object / World Space（对象/世界空间）** | 炫彩红绿蓝全色谱 | ❌ **不支持变形**（World 甚至不支持旋转） | ❌ 仅绑定单一静态模型 | 极少数纯静态背景建筑或用作 SP 烘焙输入（`World Space Normal` 驱动顶面积灰方向） |

---

<a name="s-9bd5a218c"></a>

### 3. 红牌必背：OpenGL (`Y+`) vs DirectX (`Y-`) 终极对照

> [!WARNING]
> **红牌致命纠错：反转的是绿色通道（G / Y 轴），绝不是蓝色通道（B / Z 轴）！**
> 资料误称“OpenGL 与 DirectX 法线贴图的区别在于反转蓝色通道”。这是极其危险的错误！
> - **反转蓝色通道（Z）** 会把指向表面外侧的法线翻转到模型内部，直接造成大片死黑斑块与光线穿透！
> - **唯一正确操作**：OpenGL 与 DirectX 之间互转，**仅反转绿色通道（Flip Green / Invert Y：$G' = 1 - G$）**！

| 法线坐标系标准 | G（绿色 / Y）通道方向 | 肉眼速辨技巧（观察凸起圆包的亮绿边） | 原生默认软件 / 渲染器 / 引擎 |
| :--- | :--- | :--- | :--- |
| **OpenGL (`Y+`)** | 向上为正（Bottom-Up） | 凸起物的**上半边缘偏亮绿**，下半边缘偏洋红 | **Cinema 4D、Redshift、Octane、Blender、Maya、Arnold、Houdini (Karma/MtlX)、Unity、Godot** |
| **DirectX (`Y-`)** | 向下为正（Top-Down） | 凸起物的**下半边缘偏亮绿**，上半边缘偏洋红 | **Unreal Engine (UE4/UE5)、3ds Max、Substance 3D Painter（新建默认项）、Modo、CryEngine** |

<a name="s-e4d6d0614"></a>

### 4. 法线贴图高频故障速查表

| 渲染故障现象 | 根本原因 | 秒级排查与修复方案 |
| :--- | :--- | :--- |
| **凹凸整体上下反转**（铆钉变凹坑、光照方向违背光源） | OpenGL (`Y+`) 与 DirectX (`Y-`) 绿通道搞反 | 在渲染器法线节点勾选 **`Flip Y / Invert Green`**，或在 SP 导出预设改选 **`Normal_OpenGL`**（详见 [Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)） |
| **UV 接缝处出现明显硬黑线 / 接缝两侧高光断裂** | ① 法线图误设为 `sRGB` 做了 Gamma 解码（中灰 `0.5` 被压成 `0.218`，法线整体偏斜）；② 用了 8-bit JPG 压缩；③ 模型硬边（Hard Edge）未切开 UV | ① 色彩空间一律锁死 **`Raw / Non-Color Data`**（详见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)）；② 换 16-bit 无损 PNG/EXR；③ 90° 硬边必须切 UV Seam 并留足 Padding 扩边 |
| **大面积死黑或高光乱闪** | 误反转了蓝色通道（B），或把 `World Space Normal` 误接进了 `Tangent Space` 插槽 | 确认法线输入空间模式一致；严禁反转 B 通道 |

---

<a name="s-0d51fb71a"></a>

## 五、跨渲染器程序化噪波（fBm）与 `Pref` 防游移指南

**看图**　对比噪声时固定坐标与尺度。先看大形，再增加高频细节，最后决定是否需要把噪声绑定到静止位置。

| 高频变化 | 平滑变化 | 多层细节 |
| :---: | :---: | :---: |
| ![高频变化](../media/9f71404811980e.png) | ![平滑变化](../media/0430d04e6c6033.png) | ![多层细节](../media/58cb2a33e20322.png) |

<a name="s-1192a81ac"></a>

### 1. 分形布朗运动（fBm）跨引擎通用核心参数

无论在 Arnold `aiNoise`、Redshift `Maxon Noise`、Octane `Noise`、Blender `Noise Texture` 还是 Houdini `MtlX Fractal 3D` 中，分形噪波底层都遵循相同的数学参数逻辑：

| 核心参数 | 数学与视觉作用机理 | 实战调参黄金准则 |
| :--- | :--- | :--- |
| **Octaves / Detail（倍频程）** | 逐级叠加的细化噪波层数 | `1` 为平滑基础波浪；`3–6` 呈现自然岩石/风化/云朵细节；过高不仅拖慢渲染，远景还极易诱发抗锯齿闪烁 |
| **Lacunarity（间隙度 / 频率倍率）** | 相邻两层倍频程之间的频率放大倍数 | 理论值为 `2.0`，但**工程最佳实践为非整数 `1.92`（或 `2.1`）**，防止各层采样晶格周期性重合产生人工棋盘格伪影 |
| **Roughness / Persistence（振幅衰减）** | 每一高阶倍频程相对上一层的振幅保留比例 | 低值（`0.2–0.4`）保持平滑起伏；高值（`0.6–0.8`）增强高频破碎碎石感 |
| **Distortion（域扭曲 / Domain Warping）** | 用噪波自身去扰动输入采样坐标 $\mathbf{p}' = \mathbf{p} + d \cdot \text{Noise}(\mathbf{p})$ | `0` 为规整噪波；给 `0.5–2.0` 瞬间演化出大理石纹理、木纹漩涡、流体云涡与有机斑纹 |
| **Scale（非均匀轴向缩放）** | 对 `X / Y / Z` 独立缩放采样频率 | 例如设为 `(1.0, 0.1, 0.1)` 沿单轴剧烈拉伸，可零贴图直接生成拉丝金属、木材纤维或水流条纹 |
| **Mode（Scalar vs Vector）** | 输出单通道灰度插值 vs 三通道独立噪波向量 | `Scalar` 控制粗糙度/遮罩；`Vector` 输出三轴独立 RGB 扰动，适合直接驱动微法线偏移、炫彩油膜或速度场扰动 |
| **Time / W（第 4 维演化轴）** | 4D 分形噪波的时间切片 | 图案在原地自然翻涌演进（区别于平移 XYZ 坐标造成的“贴图滑走感”），适合火焰、沸水、魔法能量；**静态材质切忌无故开 4D 徒增开销** |

---

<a name="s-0b79a93b9"></a>

### 2. 动画网格防纹理游移（Texture Swimming）终极方案：`Pref`

当角色骨骼蒙皮、布料模拟或变形器（FFD/Bend）使模型顶点发生相对位移时，3D 程序化纹理若选错坐标空间，就会出现像“皮肤在静态投影光幕里游过”的灾难性穿帮（**Texture Swimming**）：

| 坐标空间 | 刚体平移/旋转 | 蒙皮 / 布料 / 软体变形 | 跨渲染器防游移工程落地配置 |
| :--- | :---: | :---: | :--- |
| **World Space（世界空间）** | ❌ 严重游移 | ❌ 严重游移 | 仅适用于完全静止的场景环境（如全局高度雾、静止山体海拔分层） |
| **Object Space（对象空间）** | ✅ 跟随刚体矩阵 | ❌ 变形区域游移（顶点穿过局部 3D 噪波场） | 适合刚体机械件、建筑与不发生形变的道具 |
| **UV Space（2D UV）** | ✅ 稳定 | ✅ 稳定（且 2D 采样开销更低） | 适合已规范展好 UV 的资产，缺点是受 UV 接缝与拉伸限制 |
| **`Pref` / Rest Position（参考姿态）** | ✅ 稳定 | ✅ **完美彻底根治游移**（查询绑定初始静止帧 T-Pose 的 3D 顶点坐标，兼具 3D 无接缝与变形锁定） | **Arnold**：`coord_space = Pref`（模型导出带 `Pref` 顶点属性）；<br>**C4D + Redshift**：给变形前的模型打上 **`Stick Texture Tag`**（点击 Record）并在 RS Noise 设 **`Source = Reference`**；<br>**Houdini / Karma**：变形前用 **`Rest Position` SOP** 生成 `v@rest`，MaterialX 中用 `MtlX Geometry Property Value` 读取 `rest` 接入 `Fractal 3D`；<br>**Blender**：使用内置 **`Generated`** 坐标或在几何节点变形前存 `rest_position` 属性；<br>**Octane**：优先用 UVW 或在绑定变形前烘焙 Rest 坐标 / 贴图 |

---

<a name="s-02d087771"></a>

## 六、体系衔接导航

- 返回知识体系地图：**[总览与快速复习手册](00-总览与快速复习手册.md)**
- 下一章（贴图色域、线性化与 `Raw` 规则）：**[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**
- Redshift 材质节点与 Standard Material 落地：**[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)**
- Octane Universal Material 与 Triplanar 实战：**[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**
- Substance 3D Painter 烘焙、绘制与跨引擎导出：**[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**

---

[← 总览与快速复习手册](00-总览与快速复习手册.md) · [色彩管理、线性工作流与OCIO / ACES →](02-色彩管理、线性工作流与OCIO-ACES全链路.md) · [Render 目录](README.md) · [DDC](../README.md)
