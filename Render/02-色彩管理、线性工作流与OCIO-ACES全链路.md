[DCC](../README.md) · [Render 目录](README.md)

# 02 · 色彩管理、线性工作流与 OCIO / ACES 全链路

[Gamma 幂律数学本质与 Scene-Linear 线性工作流](#s-23226b5c5) · [OCIO v2 架构、核心概念与 ACES / AgX 选型](#s-e9552b8cd) · [Cinema 4D (2024–2026) + Redshift OCIO 全配置](#s-f86713411) · [Cinema 4D + Octane Render (2024–2025) 双模式色彩管线](#s-1ac1a4b02) · [After Effects (2024–2025) 原生 OCIO 32-bit 合成与 EXR 通道排坑](#s-371af0308) · [全链路色彩异常排查表](#s-a373cef49) · [体系衔接导航](#s-6049749bb)

> [!NOTE]
> **本章定位**
> 1. **正本清源的数学底层**：用精确幂律公式区分「Gamma 是 `*2.2` / `*0.45` 乘法」「`Raw` 转 ACES 做色域映射」「`OCIO sRGB` 二次 Gamma」「`EXtractoR` 自动压暗」四大行业重灾谣言。
> 2. **2024–2026 OCIO v2 + ACEScg 全链路落地**：给出完整管线架构图、输入资产色域要点表，以及 **ACES 1.0 自发光发灰 / 蓝变紫机理与 ACES 2.0 / AgX / Khronos PBR Neutral 现代选型**。
> 3. **四大软件零坑配置手册**：覆盖 **C4D 2024–2026 + Redshift**、**C4D + Octane（OCIO 与旧版防双重 Gamma）**、**After Effects 2024–2025 原生 OCIO 32-bit 合成与单层 EXR 工业标准**，并附全链路色彩故障一表排查。
> 4. **上下游衔接**：上游贴图物理定义见 **[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**；下游 AOV/EXR 导出见 **[AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)** 与 **[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**；贴图源头 OCIO 配置见 **[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**。

---

<a name="s-23226b5c5"></a>

## 一、Gamma 幂律数学本质与 Scene-Linear 线性工作流

<a name="s-a61285639"></a>

### 1. 为什么存在 Gamma 编解码？
- **人眼感知非线性**：人眼对暗部亮度变化极度敏感，对高光亮部差异相对迟钝（近似对数/幂函数感知）。
- **8-bit 带宽瓶颈**：8-bit 图像每个通道只有 `256` 级整数码位（`0–255`）。如果直接线性存储物理光强，暗部只会分到寥寥几十级色阶，画面暗部会出现惨不忍睹的**色带断层（Banding）**。
- **工程折中方案**：在存储 8-bit sRGB 图像（JPG/PNG）时，先用 **Gamma 编码（OETF，提亮）** 把暗部数值往上拉伸，分配更多码位保护暗部精度；在显示端，显示器固有的 **Gamma 解码（EOTF，压暗）** 将信号还原为真实物理光强，端到端相互抵消：

$$\left(V_{\text{lin}}^{1/2.2}\right)^{2.2} = V_{\text{lin}}^1$$

<a name="s-494991067"></a>

### 2. 幂律公式

> [!WARNING]
> **红牌致命纠错：Gamma 是**幂运算**，绝不是乘法，且资料提亮/压暗方向完全写反！**
> 资料常出现 `sRGB 是 Gamma 上提 * 2.2`、`显示器下压 * 0.45` 等严重错误：
> - **首先，Gamma 是幂律 $V_{\text{out}} = V_{\text{in}}^\gamma$，不是乘除法！**
> - **其次，在归一化区间 $x \in [0, 1]$ 内，指数越小值越大（提亮），指数越大值越小（压暗）！** 例如 $0.5^{0.4545} \approx 0.73$（提亮），而 $0.5^{2.2} \approx 0.218$（压暗）！
> - 场景线性图写入供屏幕观看的 sRGB 图片，需要合适的视图变换和编码。sRGB 传递函数为分段函数，简单幂律仅是近似。

| 处理阶段 | 转换方向 | 数学公式（幂律近似；sRGB 标准含极暗部线性段） | 典型数值变化示例 | 像素值与视觉结果 |
| :--- | :--- | :--- | :--- | :--- |
| **编码（Encoding / OETF）** | **Linear → sRGB**（保存 8-bit 图像或送显示器前） | $V_{\text{sRGB}} \approx V_{\text{lin}}^{1/2.2} \approx V_{\text{lin}}^{0.4545}$ | 线性 `0.18`（18% 摄影中灰）→ `0.46`；线性 `0.50` → **`0.73`**（8-bit 约 `186`） | **数值增大 → 画面提亮** |
| **解码（Decoding / EOTF）** | **sRGB → Linear**（3D 纹理线性化 / 显示器物理发光） | $V_{\text{lin}} \approx V_{\text{sRGB}}^{2.2}$ | sRGB `0.50`（8-bit `128`）→ **`0.218`**；sRGB `0.22`（8-bit `56`）→ **`0.04`** | **数值减小 → 画面压暗** |

<a name="s-caf93f7da"></a>

### 3. Scene-Linear 线性渲染要点
物理世界的光学叠加（双灯相加 $L_1 + L_2$）、平方反比衰减（$I \propto 1/d^2$）、漫反射乘算（$\text{Albedo} \times \text{Irradiance}$）和运动模糊平均，**仅在 $\gamma = 1.0$ 的场景线性浮点空间（Scene-Linear）中才满足物理线性规律**。如果直接把未经解码的 sRGB 贴图送入路径追踪计算，等同于在非线性弯曲空间做加减乘除，必然引发暗部发闷死黑、受光过曝、色相偏移与抗锯齿黑边。

---

<a name="s-e9552b8cd"></a>

## 二、OCIO v2 架构、核心概念与 ACES / AgX 选型

<a name="s-f10023826"></a>

### 1. OCIO v2 全链路架构图

```mermaid
flowchart LR
    subgraph IDT["1. 输入转换 IDT (Input Transform)"]
        I1["8/16-bit 彩色贴图<br/>PNG / JPG / TIF (sRGB)"] -->|"EOTF 去Gamma + 色域矩阵<br/>sRGB -> ACEScg"| W
        I2["线性彩色贴图 / HDRI<br/>EXR / HDR (Linear sRGB)"] -->|"仅色域矩阵转换<br/>不做 Gamma 解码"| W
        I3["非彩色数据贴图<br/>Rough / Metal / Normal / Height"] -->|"Raw / Non-Color 彻底透传<br/>不做Gamma 且 不转色域!"| D["着色器物理数值参数"]
    end

    subgraph RENDER["2. 渲染与合成工作空间 (Working / Render Space)"]
        W["ACEScg (AP1 Scene-Linear 浮点)<br/>大色域 · 无裁切 HDR (0 -> +inf) · 物理光照计算"]
        D --> W
    end

    subgraph ODT["3. 输出与显示端 (Output / View Transform)"]
        W -->|"后期资产导出<br/>16-bit Half / 32-bit EXR<br/>(关闭 Bake View Transform)"| EXR["纯线性 ACEScg EXR<br/>-> AE / Nuke / DaVinci"]
        W -->|"实时视口预览 / 8-bit 直出<br/>Display + View + Look"| DISP["sRGB / Display P3 / Rec.709<br/>(ACES 1.0 / ACES 2.0 / AgX / PBR Neutral)"]
    end
```

<a name="s-4c68343be"></a>

### 2. OCIO 五大核心术语精解

| OCIO 概念 | 职责与本质 | 2024–2026 典型设置值 |
| :--- | :--- | :--- |
| **Input Color Space（IDT）** | 告知引擎**导入的贴图/素材原本是什么编码与色域**，以便准确转换到工作空间 | `sRGB`、`Scene-linear Rec.709-sRGB`、`ACEScg`、**`Raw`** |
| **Working / Render Space** | 渲染器内部执行光线追踪、材质混合与后期合成的**统一线性浮点空间** | **`ACEScg`**（项目常用）；或 `Scene-linear Rec.709` |
| **Display（显示设备空间）** | 目标物理监视器的色域原色与电光传递特性（EOTF） | `sRGB`（通用 PC/Web）、**`Display P3`**（Mac/iPad/iPhone）、`Rec.709`（广播）、`Rec.2020`（HDR） |
| **View Transform（视图变换）** | 将无上限的 HDR 线性渲染结果色调映射（Tone Mapping）并压缩进显示器的有限动态范围 | `ACES 1.0 SDR-video`、**`ACES 2.0`**、**`AgX`**、**`Khronos PBR Neutral`**、`Un-tone-mapped` |
| **Look（风格修饰）** | 叠加在 View Transform 之前或之后的非破坏性调色风格（如对比度冲压、胶片模拟） | `None`、`AgX - Punchy`、项目自定义 `.cube` / `.clf` |

<a name="s-d25eebaa6"></a>

### 3. 输入资产色彩空间要点表（ `Raw` 误区）

> [!WARNING]
> **红牌致命纠错：`Raw` 既不做 Gamma 解码，也**绝不做色域矩阵转换**！**
> 资料误称“RAW 转 ACES 不经过 Gamma 下压，但会直接进行色彩空间转换”。这是灾难级误解！
> - 若对法线贴图 `(R, G, B)` 做色域矩阵转换，RGB 三通道会被线性混合，导致法线方向彻底扭曲！
> - **`Raw`（Non-Color Data）的本质是 100% 数值透传（Identity）**——既不解码 Gamma，也不乘色域矩阵。
> - 真正“不做 Gamma 解码、仅做色域矩阵转换”的，是 **线性彩色图（`Scene-linear Rec.709-sRGB` 格式的 HDRI / EXR）**！

| 输入资产类别 | C4D / Redshift | Octane (2022–2025) | Blender | 底层数学操作 |
| :--- | :--- | :--- | :--- | :--- |
| **BaseColor / Albedo / Diffuse / Emissive（8/16-bit PNG/JPG/TIF）** | `sRGB` | Color Space: `sRGB`（旧版 Gamma `2.2`） | `sRGB` | EOTF 去 Gamma + 色域矩阵转 ACEScg |
| **HDRI 穹顶光 / 线性彩色贴图（EXR / HDR）** | `Scene-linear Rec.709-sRGB`（若源图已是 ACEScg 则选 `ACEScg`） | Color Space: `Linear sRGB` / `ACEScg`（旧版 Gamma `1.0`） | `Linear Rec.709` / `ACEScg` | **不做 Gamma 解码**，仅执行色域矩阵转换（若源为 ACEScg 则透传） |
| **Roughness / Metallic / Height / Displacement / Bump / Normal / Alpha / Opacity / AO** | **`Raw`** | Color Space: **`Non-color data`**（旧版 Gamma `1.0`） | **`Non-Color`** | **完全透传！（不做 Gamma，也绝不做色域转换）** |

> [!TIP]
> **OCIO File Rules 自动化防呆**
> 现代 OCIO v2 支持按文件名正则自动绑定色彩空间（例如路径/文件名包含 `_roughness` / `_normal` / `_metal` / `_height` / `_ao` 自动设为 `Raw`，包含 `_albedo` / `_basecolor` 的 PNG 自动设为 `sRGB`）。团队统一贴图命名后缀可从源头消除 90% 的手误错标！

<a name="s-b84dc331b"></a>

### 4. 主流线性色彩空间参数速查

| 色彩空间 | 色域覆盖与规格 | 数值特性 | 工程适用场景 |
| :--- | :--- | :--- | :--- |
| **ACES2065-1 (AP0)** | 覆盖全部人眼可见光谱（CIE 1931） | 线性浮点，但极易产生负 RGB 分量（部分节点/插件不兼容） | 电影工业**长期归档与跨厂交换母版**，**不用于日常 3D 渲染** |
| **ACEScg (AP1)** | 远大于 sRGB 与 P3，完整包裹 Pointer's Gamut 真实物体反射色 | 场景线性，通常以浮点保存，适配光线追踪与合成 | **常见的影视制作工作空间标准** |
| **Scene-linear Rec.709 / sRGB** | 传统窄色域（与标准 sRGB 原色一致） | 线性浮点（无 Gamma 歧义） | 轻量 Web/电商严格对齐 sRGB 品牌色（且不想处理 ACES 色相偏移时） |
| **Scene-linear Display P3** | 广色域（D65 白点，覆盖 Apple 全系屏幕） | 线性浮点 | 面向 Apple 生态预览或 DCI-P3 广色域内容交付 |
| **Scene-linear Rec.2020** | 超广色域，UHD 4K (`3840`) / 8K (**`7680`** 宽) 规范，**10-bit / 12-bit** 标准 | 线性浮点 | HDR10 / 杜比视界高动态广色域影视制作 |

---

<a name="s-a97e8022f"></a>

### 5. 核心破案：为什么 ACES 1.0 下自发光变灰、纯蓝变紫？现代 View Transform 怎么选？

<a name="s-ea95ed262"></a>

#### 误区一：`OCIO sRGB` 显得偏亮绝不是“Texture Gamma 了两次”！
- 许多笔记实测发现同样场景下 `OCIO sRGB` 比 `ACES` 亮得多，便错怪为“贴图被 Gamma 了两次”。
- **真实原因**：在 `OCIO sRGB`（且 View 为 `Un-tone-mapped`）下，贴图设为 `sRGB` 依然会先正确去 Gamma 再线性渲染；画面更亮、更易死白过曝，是因为 **`Un-tone-mapped` 没有任何 Filmic 高光肩部压缩曲线**——线性值超过 `1.0` 便立刻硬裁切为纯白 `255`！只有当 8-bit 贴图被**误标为 `Raw`** 时，才会真正发生未线性化发白。

<a name="s-4ad72faef"></a>

#### 痛点二：ACES 1.0 两大固有局限机理
1. **纯白自发光平面发灰（打不到 RGB 255）**：在 `ACES 1.0 SDR-video` 的胶片 S 型曲线（RRT + ODT）下，为了给高动态阳光/爆炸留出柔和滚降空间，线性发光值 `1.0` 会被强烈压缩映射到约 **`0.81`**（sRGB 约 `207` 浅灰）。
   - **解法**：需要棚拍纯白背景或发光灯箱时，要么将线性自发光倍率推高到 `~10–16`，要么对白底分离后期合成（或更换下方现代 View Transform）。
2. **高饱和霓虹色相扭曲（著名“ACES 蓝变紫”）**：ACES 1.0 RRT 在高亮度区域会强行把高饱和纯蓝扭向洋紫、把高饱和纯红推向黄橙、纯绿推向黄绿。

<a name="s-b2cd0c3ca"></a>

#### 2024–2026 五大 View Transform 实战选型对比

| View Transform | 高光滚降质感 | 高饱和保色精度 | 白色自发光表现 | 2024–2026 推荐适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **ACES 1.0 SDR-video** | 浓郁电影对比度，暗部略压黑 | 较差（高饱和蓝变紫、红偏橙） | 线性 `1.0` 压缩至 `~0.81` 发灰 | 与既有影视 VFX 管线、Nuke 老项目严格对齐 |
| **ACES 2.0（新一代）** | 电影级柔和肩部，暗部更通透 | **显著修复**（全新色域映射，极大消除蓝变紫） | 自然平滑过渡 | **2025–2026 影视 VFX 与高端 CG 升级首选** |
| **AgX** | 极其自然的高光去饱和过渡（高亮平滑褪白） | **极佳**（无色相扭曲，霓虹灯与皮肤极其顺眼） | 自然偏白，极易控光 | **Blender 4.x/5.x 默认主力**，动态设计、风格化与高饱和霓虹场景强烈推荐 |
| **Khronos PBR Neutral** | 温和的轻度高光滚降 | **忠实（几乎零色相/饱和度偏移）** | `1:1` 精准还原低中亮度品牌色与白底 | **商业电商、工业产品渲染、严格匹配客户 Pantone/HEX 品牌色黑马首选！** |
| **Un-tone-mapped (Standard)** | ❌ 无压缩（`>1.0` 直接死白硬切） | 线性忠实但亮部失真 | 线性 `1.0` 即精确纯白 `255` | 仅用于纯平面 UI、扁平 MG、或数据校验，不适合写实光照渲染 |

---

<a name="s-f86713411"></a>

## 三、Cinema 4D (2024–2026) + Redshift OCIO 全配置

**看图**　先确认项目使用的 OCIO 配置和渲染空间，再指定每张贴图的输入空间。粗糙度、位移、遮罩以数值读取，不能跟随颜色贴图解码。

| C4D 项目色彩设置 | Texture Sampler 输入 |
| :---: | :---: |
| ![C4D 项目色彩设置](../media/bec3c548f8a190.png) | ![Texture Sampler 输入](../media/9bd618e721a4a3.png) |

<a name="s-2802506af"></a>

### 1. 项目全局设置与旧工程升级警告
打开工程设置 `Ctrl + D > Color Management`：
- **新工程**　打开项目色彩设置，读取实际的 OCIO 配置、渲染空间、Display 与 View。若制作约定为 ACEScg，渲染与合成两端应加载相同配置并正确解释贴图。
- **旧 Basic 工程迁移**：将模式切换为 `OpenColorIO` 后点击 **`Convert to OCIO`**。

> [!WARNING]
> **`Convert to OCIO` 一次性转换的 4 大盲区（操作前必备份）**
> 1. **不可逆单次转换**：该按钮只能执行一次，重复切换会彻底搅乱颜色数值。
> 2. **无法分辨“数据渐变”与“彩色渐变”**：驱动粗糙度、凹凸、Alpha 遮罩的 `Ramp / Colorizer` 节点若被当作彩色转换，会导致灰度曲线偏移，转换后必须手动核查数据通道渐变！
> 3. **未激活的 Takes 镜头** 不会在本次转换中被自动更新。
> 4. **MoGraph 缓存字段色（Field Colors）与外部参照（XRef）** 不会持久/自动转换，需单独打开源工程转换。

<a name="s-a895ced89"></a>

### 2. Redshift 渲染导出要点（后期 EXR vs 直出 8-bit）

| 交付目标 | 文件格式与位深 | `Bake View Transform` / Color Processing | 关键原因 |
| :--- | :--- | :---: | :--- |
| **进 AE / Nuke / DaVinci 后期合成（强烈推荐）** | **OpenEXR**（彩色通道 16-bit Half Float；Z-Depth / Position / Crypto 32-bit Float；压缩选 ZIP / DWAA） | **❌ 严禁烘焙（OFF）** | 保持纯线性未裁切 `ACEScg` 浮点数据，保证灯光加法合成、Glow 辉光与调色零断层；同时确保主 RGBA 与 AOV 子通道色彩空间 100% 一致！ |
| **直接发客户看图 / 成品 8-bit 交付** | PNG / JPG / MP4（8-bit / 10-bit） | **✅ 开启烘焙（ON）** | 把 `Display + View Transform` 永久烘焙进像素并打上 `sRGB` 标签，确保系统看图器与 RenderView 所见即所得 |

---

<a name="s-1ac1a4b02"></a>

## 四、Cinema 4D + Octane Render (2024–2025) 双模式色彩管线

Octane 的色彩痛点全部集中在 **Camera Imager（机身内置调色）与 OCIO View Transform 发生双重叠加**。请严格按以下二选一规范执行，切勿混搭！

<a name="s-503a4a39a"></a>

### 方案一：现代 OCIO + ACEScg 生产管线
1. **同步 OCIO 配置**：C4D 工程设为 `OCIO + ACEScg`；在 `Octane Settings > Color Management` 中勾选同步 C4D OCIO（或手动加载完全一致的 `config.ocio`）。
2. **Camera Imager 防双重 Gamma 要点**：
   - `Response`：**必须设为 `Linear`**（禁用所有旧胶片响应曲线）。
   - `Gamma`：**必须设为 `1.0`**！
   - **关闭**旧式 `Force Tone Mapping` 与旧式内置 `ACES Tone Mapping` 开关。
   > [!warning] 常见翻车现场：开着 OCIO 却留着 `Gamma = 2.2`
   > 旧版 Octane 教程要求设 `Response = Linear, Gamma = 2.2`。若在现代 OCIO 下仍保留 `Gamma = 2.2`，画面会同时吃进 Camera Imager 的 $x^{1/2.2}$ 与 OCIO View Transform 的编码提亮，造成**严重双重提亮发白、暗部泛灰**！
3. **Live Viewer 预览配置**：`OCIO View` 选 `sRGB / ACES 1.0 SDR-video`（或 `ACES 2.0` / `AgX`），`Buffer Type` 必须选 **`Float (Linear)`** 防止高光预览截断。
4. **贴图导入规范**：在 `ImageTexture` 中直接用 **`Color Space`** 选单（彩色图选 `sRGB` / `ACEScg`，数据图选 **`Non-color data`**），无需再逐张手调旧版 `Gamma 2.2 / 1.0`。
5. **无损渲染导出**：在 Octane `Render AOV Manager` / `Octane Renderer > Render Passes` 中选 **`EXR (Octane)`**（16-bit Half / 32-bit Float），`Color Space = ACEScg`，`Tonemap Type = Linear`（详见 **[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**）。

<a name="s-1e4e88e7e"></a>

### 方案二：轻量历史兼容 sRGB 8-bit PNG 直出一波流
仅当极简小项目无需 OCIO 后期、直接出 PNG 序列给非色彩管理工程时适用：
- `Camera Imager`：`Response = Linear` + `Gamma = 2.2`（或选择所需胶片 LUT 响应曲线）。
- Octane Render Pass 导出设置：**`Image Color Profile = sRGB`** 且 **`Tonemap Type = Tonemapped`**（若错选 `Linear` 会直接丢弃 Imager 调色导致导进 AE 发暗）；如遇早期版本 Octane 写入 PNG 色彩配置元数据异常，直接走 C4D 原生 `Save` 输出 sRGB PNG 即可。

---

<a name="s-371af0308"></a>

## 五、After Effects (2024–2025) 原生 OCIO 32-bit 合成与 EXR 通道排坑

**看图**　用同一帧 EXR 对照 RenderView 和合成画面。工作空间负责运算，显示变换负责观看。取样时关闭额外的效果与曝光补偿。

![After Effects 项目色彩管理](../media/ec8087f0f08522.png)

**看图**　项目设置决定计算环境，素材解释决定输入如何转换。给 EXR 指定与输出相同的线性空间后，先核对灰卡值，再检查查看器。

| 项目设置 | 素材解释 |
| :---: | :---: |
| ![项目设置](../media/06ea6b8e1567f5.png) | ![素材解释](../media/6ee8d7956736d3.png) |

<a name="s-bdc14abde"></a>

### 1. AE 原生 OCIO 标准工程配置（彻底淘汰古老第三方挂件野路子）
打开 `File > Project Settings > Color`：
- `Depth`：**`32 bits per channel (float)`**（强制！8/16-bit 会把 `>1.0` 的线性高光直接腰斩裁切，毁掉辉光与调色）。
- `Color Engine`：**`OCIO color managed`**。
- `OCIO Configuration`：加载与 C4D / Redshift / Octane **完全同一版本** 的 ACES 配置（如内置 `ACES 1.2 / 1.3 / 2.0` 或自定义 `config.ocio`）。
- `Working Color Space`：**`ACEScg`**。
- `Display Color Space`：**`ACES 1.0 - SDR Video (sRGB)`**（需与 3D 视口 View Transform 一致）。

**素材解释（右键素材 `Interpret Footage > Main > Color`）**：
- 3D 渲染的线性 ACEScg EXR 彩色层 → 指定 **`ACEScg`**。
- 外部 PNG / JPG 实拍图、客户 Logo、UI 贴片 → 指定 **`sRGB - Texture`**（AE 自动逆变换进 ACEScg 参与正确混合）。
- 非彩色数据通道（Z-Depth / Normal / Position / Motion Vector / Cryptomatte）→ 务必勾选 **`Preserve RGB`（保留 RGB / 不做色彩转换）**！

---

<a name="s-4ad5e3808"></a>

### 2. 红牌彻底粉碎 `EXtractoR` 两大流传谣言

> [!WARNING]
> **不存在“RS EXR 多了一层 PNG 表皮”，`EXtractoR` 也绝不会“自动添加 Gamma 下压”！**
> 资料中流传“Redshift EXR 外面套了一层 PNG，用 EXtractoR 抽通道时插件会自动加 Gamma 下压导致变暗”。这两句结论在底层机理上完全错误：
> 1. 查看器默认展示的往往是 EXR 主 RGBA 层。主层与提取的 Beauty 亮度不一致时，先核对两者的编码、预乘方式和查看变换。
> 2. **`EXtractoR` 绝不主动压暗**：它只是原封不动把 EXR 里保存的**纯线性浮点 AOV 数据**抽了出来；当你处在传统非线性的 sRGB 合成（没开 OCIO 也未勾线性化工作空间）中查看纯线性数据时，缺少编码提亮 $x^{1/2.2}$，被显示器直接按 $x^{2.2}$ 显示出来自然就变黑了！

<a name="s-03b0d93bc"></a>

### 3. AE 多通道 EXR 合成三大工业级稳妥方案

AE 原生 OCIO 的输入色域转换作用于**整个素材层源头**，一旦多层 EXR 里同时混装了彩色 AOV（要进 `ACEScg`）与数据 AOV（要 `Preserve RGB`），用 `EXtractoR` 提取数据通道时极易被自动色彩转换污染数值！请按项目复杂度选用以下方案（与 **[AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)** 完全呼应）：

1. **🥇 首选方案（AE 生产零坑工业标准）：3D 端输出「单层独立 EXR 序列」**
   - 3D 端关闭全部 View Transform 烘焙，利用 C4D Token（如 `./renders/$prj/$take/$pass/$prj_$take_$pass_`）将 `Beauty`、`Diffuse`、`Specular`、`Z-Depth`、`Cryptomatte` 分别存为独立的单层 EXR 序列。
   - 导入 AE 原生 OCIO 后：**所有光照彩色序列解释为 `ACEScg`，所有数据序列勾选 `Preserve RGB`**——零污染、加载快、彻底摆脱 `EXtractoR`！
2. **🥈 多层 EXR 折中方案**：
   - 若上游只能给一个多层 EXR，务必确保 3D 端 **主 RGBA 层与所有光照 AOV 全部未烘焙（100% 纯线性 ACEScg）**；若是纯数据多层 EXR 则整文件选 `Preserve RGB`。
   - 若同文件内强行混提彩色与数据，可将 AE `Color Engine` 切回 `None` 走**手动 OCIO 隔离流**：数据层直接提取使用，仅在合成最顶层建调整图层挂载原生效果 `OCIO Display Color Space Transform`（`ACEScg → sRGB / ACES 1.0`）做最终显示输出。
3. **🥉 重度多通道合成替代方案**：
   - 涉及大量 LightGroup 重打光、Deep EXR、重度 Cryptomatte 与复杂 3D 空间数据合成时，强烈建议直接采用 **Nuke** 或 **DaVinci Resolve Fusion**（节点级原生隔离各通道色域，从架构上杜绝 AE 图层级色管局限）。

<a name="s-c3e7ea9ab"></a>

### 4. AE 最终导出要点
- **优先走 AE 原生 `Render Queue`**：部分版本 Adobe Media Encoder 队列同步存在丢失 OCIO 配置上下文的历史隐患；建议 AE 先出 ProRes 422 HQ / 4444 中间母版再转码 H.264/MP4。
- **显式指定交付色彩空间**：在 `Output Module Settings > Color` 中明确选择交付目标（如 **`Output - sRGB`** 或 **`Rec.709`**），**严禁把未做视图变换的 `ACEScg` 原始数值直接灌进 MP4/MOV**（否则播放器里画面发灰、死暗且偏绿）！

---

<a name="s-a373cef49"></a>

## 六、全链路色彩异常排查表

遇到跨软件画面“变暗、发白、偏色、贴图失真”时，按症状直接秒级定位：

| 故障症状 | 80% 概率根因 | 秒级验证与彻底修复 |
| :--- | :--- | :--- |
| **3D 渲染 EXR 进 AE 明显变暗、对比度死黑** | 纯线性 EXR 在**非 OCIO 且未勾线性工作空间**的 sRGB 合成中被当作 sRGB 显示（缺失 $x^{1/2.2}$ 编码） | AE 开启原生 `OCIO color managed`（`32-bit` + `Working=ACEScg` + `Display=sRGB`），素材设为 `ACEScg` |
| **渲染图进 AE 发白泛灰、像蒙一层白雾** | **双重 Gamma / 视图变换叠加**：① 3D 导出烘焙了 View Transform 又在 AE 按线性解码；② Octane 开 OCIO 却把 Camera Imager 留在 `Gamma = 2.2` | 3D 端导出 EXR 关闭 `Bake View Transform`；Octane Camera Imager 锁死 `Response = Linear, Gamma = 1.0`；检查 AE 素材未把 sRGB 错标为线性 |
| 多层 EXR 的主层和 Beauty 明暗不一致 | 文件解释、显示变换或预乘方式有差异 | 关闭额外视图效果，比较线性数值和 Alpha，检查是否有一层已烘焙显示变换 |
| **法线凹凸断裂、金属粗糙度全乱、置换高度跑偏** | 非彩色数据贴图被误标为 `sRGB`，惨遭 $x^{2.2}$ 压暗（如中灰 `0.5` 被压成 `0.218`，法线零位偏移） | 所有 Roughness / Metallic / Normal / Height / AO / Opacity 一律锁死 **`Raw` / `Non-Color Data`** |
| **画面极度过饱和、亮部发黄或高饱和纯蓝发紫** | ① sRGB 彩色贴图被错标为 `ACEScg` 或 `Raw`（窄色域值被硬塞进广色域拉爆）；② ACES 1.0 RRT 固有高饱和色相扭曲 | ① 核对 8-bit 彩色贴图必须设为 `sRGB`；② 视图变换升级为 **ACES 2.0 / AgX / Khronos PBR Neutral** |
| **棚拍纯白灯箱或背景板渲染出来发灰（约 RGB 207）** | ACES 1.0 Filmic S 曲线将线性 `1.0` 压缩至 `~0.81` | 推高白板线性自发光至 `10–16`；或纯白底改用后期合成 / 切 `Khronos PBR Neutral` / `AgX` |
| **Z-Depth 景深发灰断层、Cryptomatte 边缘抠不干净** | 数据通道在 AE 被自动套用了 OCIO 色彩空间转换，或 EXR 位深被压缩为 8/16-bit 整数 | Z-Depth / Cryptomatte 务必以 **32-bit Float** 输出，并在 AE `Interpret Footage` 勾选 **`Preserve RGB`** |

---

<a name="s-6049749bb"></a>

## 七、体系衔接导航

- 返回知识体系地图：**[总览与快速复习手册](00-总览与快速复习手册.md)**
- 上一章（PBR 物理光学与贴图规范）：**[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**
- Redshift AOV、Cryptomatte 与 EXR 合成配置：**[AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)**
- Octane OCIO、Render AOV Manager 与 C4D 管线：**[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**
- Substance 3D Painter OCIO ACEScg 工程与导出：**[Substance3DPainter材质绘制与PBR贴图管线](09-Substance3DPainter材质绘制与PBR贴图管线.md)**

软件设置　[色彩管理与线性工作流](../Blender/topics/09-1-色彩管理与线性工作流.md) · [工程打包、环境变量与插件](../Houdini/topics/01-4-工程打包、环境变量与插件.md)

参数文档　[OpenColorIO](https://opencolorio.readthedocs.io/en/latest/) · [ACES 输出变换](https://docs.acescentral.com/system-components/output-transforms/) · [C4D 项目设置](https://help.maxon.net/c4d/en-us/Content/html/DDOC-DOCUMENT_GROUP_PROJECTSETTINGS.html)

---

[← PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md) · [Redshift采样、追踪深度、内存与提速优化 →](03-Redshift采样、追踪深度、内存与提速优化.md) · [Render 目录](README.md) · [DCC](../README.md)
