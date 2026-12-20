[DCC](../README.md) · [Render 目录](README.md)

# 03 · Redshift 采样体系、追踪深度、显存架构与提速优化

[渲染引擎模式与界面体系（Basic vs Advanced / Production vs RT）](#s-e333b4e90) · [统一采样（Unified Sampling）与现代自动采样体系](#s-b1271aabf) · [现代 AI 降噪体系（OIDN GPU vs OptiX，淘汰 Altus）](#s-91f4b1448) · [Bucket 尺寸与显存](#s-3e5915759) · [光线追踪深度（Trace Depth）与 Globals 全局控制](#s-3990da5cd) · [System 底层架构与 Out-of-Core GPU 显存分区公式](#s-4d42788d2) · [Redshift 15 条实战提速铁律](#s-cd113d79c) · [Redshift 15 条高频报错与画面异常一键排错表](#s-661ce4048)

> [!NOTE]
> **本章定位**
> 先用 AOV 定位噪点来源，再区分采样、光线路径和内存瓶颈。下面以 Cinema 4D 的 Redshift 面板为例。
> - **前置与联动**：物理光学基础见 [PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)；OCIO / ACES 线性色彩管线见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)；GI 引擎与动画防闪烁见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)；灯光/体积/Object Tag 见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)；AOV 多通道合成见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)。

---

<a name="s-e333b4e90"></a>

## 一、渲染引擎模式与界面体系（Basic vs Advanced / Production vs RT）

<a name="s-ce1ed6829"></a>

### 1. Basic vs Advanced 面板定位
现代 Redshift（3.5+）在 Render Settings 中提供 **`Basic`（基础）** 与 **`Advanced`（高级）** 双视图切换：
- **`Basic` 模式**：仅保留极简的全局质量滑块、降噪与常用开关，适合快速出草图；
- **`Advanced` 模式**：完整展开 `Sampling`、`GI`、`Caustics`、`Globals`、`System`、`AOV` 等专业面板。**凡涉及项目精调、排噪诊断、显存控制或渲染农场交付，均应切换至 `Advanced` 模式**，并养成对照英文原版参数名的习惯，避免受第三方过时译名误导。

<a name="s-d23e290c4"></a>

### 2. 三大渲染模式矩阵

| 渲染模式 | 底层机制 | 核心优势 | 适用场景 | 限制与禁区 |
| :--- | :--- | :--- | :--- | :--- |
| **Production - Bucket**（生产桶渲染） | 将画布划分为方形图块（Bucket）分批调度给 GPU | **显存效率最高、支持 主要引擎特性与全部 AOV** | **所有最终静帧与动画成片（常用选择）** | 无法像渐进式那样瞬时看到整帧模糊草图 |
| **Production - Progressive**（生产渐进式） | 全屏逐轮迭代采样（受 `Progressive Passes` 限制，默认 `1024`，交互期建议降至 `16~32` 及时释放 GPU） | 毫秒级全局视觉反馈，适合交互式布光与材质 LookDev | IPR 实时预览、极速构图审片、快速小样 | **存在 6 大强制失效功能禁区**；高分辨率下全屏逐像素评估噪点会导致显存开销与性能急剧塌方 |
| **Redshift RT**（实时预览引擎） | 独立实时光追底层管线 | 极速交互帧率，适合前期构图与大型布光方向试探 | 早期 LookDev 预演 | 首次切换需预编译着色器，高级材质/特效特性支持有删减，不可直接用于终稿 |

> [!WARNING]
> **严禁用于终稿：Progressive 渐进式模式强制失效的 6 大功能禁区**
> 在 `Progressive` 模式下，以下 6 项核心能力会被引擎强制禁用或降级回退：
> 1. **全部 Unified Sampling 设置**：自适应采样阈值、Min/Max 样本控制及抗锯齿重建 `Filter` 全部失效；
> 2. **Cryptomatte 与部分特殊 AOV**：控制台直接跳过并报警 `Warning: Cryptomatte is not supported in Progressive Mode. Skipping`；
> 3. **Photon Mapping & Caustics（物理焦散）**：焦散依赖独立预处理通道，渐进式完全不支持；
> 4. **Irradiance Cache / Irradiance Point Cloud**：即使在 GI 中配置了 IC/IPC，渐进式也会强行回退为 **Brute-Force GI**；
> 5. **Point-based SSS（基于点云的次表面散射）**：自动回退为 Ray-Traced SSS；
> 6. **所有局部 `Number of Samples`**：景深、光泽反射、区域光等局部采样设定均被忽略。

<a name="s-9c8d3d5e6"></a>

### 3. Compute Devices 硬件调度要点
- **只勾独立 GPU，严禁勾选 CPU 做混合渲染（Hybrid Rendering）**：打开 `Preferences > Renderer > Redshift > Compute Devices`，**务必取消勾选 CPU**。CPU 渲染单个 Bucket 的耗时往往是高端独立显卡的数十倍，一旦 CPU 在帧尾领走最后一个 Bucket，所有高性能 GPU 都会陷入空闲干等，反而显著拉长整帧渲染时间。
- **架构厘清**：Redshift 的 Bucket 渲染是纯 GPU 并行图块调度机制，与传统 CPU 分布式渲染或 V-Ray Proxy 体系无任何关系。

---

<a name="s-b1271aabf"></a>

## 二、统一采样（Unified Sampling）与现代自动采样体系

**看图**　先隔离噪点来源。对照前两张图中的阴影内部，再看最后一张的投影边缘。自动采样开启时以 Threshold 为主，手动测试才分别改 GI 和光源样本。

| 手动采样基线 | 增加 GI 样本 | 再增加光源阴影样本 |
| :---: | :---: | :---: |
| ![手动采样基线](../media/4fa8c2745f24a2.webp) | ![增加 GI 样本](../media/17343e7643b8e5.webp) | ![再增加光源阴影样本](../media/9ac307dc378699.webp) |

**看图**　恢复景深与运动模糊后，用同一取景裁切比较。Show Samples 的亮部代表分配了更多采样，无法单独证明成片过曝。

| 固定采样 | 自适应采样 | Show Samples |
| :---: | :---: | :---: |
| ![固定采样](../media/5878c922ce9a87.webp) | ![自适应采样](../media/76f52cb4b35367.webp) | ![Show Samples](../media/62e37832649a48.png) |

```mermaid
flowchart TB
    Start["渲染请求进入 (Bucket Mode)"] --> Mode{"Automatic Sampling<br/>是否开启?"}
    Mode -->|"是 (现代默认推荐)"| Auto["仅由全局 Threshold 控制<br/>引擎自动逐像素分配主/次光线<br/>(Min/Max 与 Local Samples 失效)"]
    Mode -->|"否 (极端特例手动精调)"| Manual["手动控制 Min/Max 主光线 + Local Samples<br/>依赖 Sample Division 公式解耦总量"]

    Auto --> Primary["Primary Rays (主光线)<br/>抗锯齿 AA / 景深 DOF / 运动模糊 MB"]
    Manual --> Primary

    Primary --> Secondary["Secondary Rays (次级光线)<br/>区域光阴影 / 光泽反射折射 / BF GI / AO / 体积"]
    Secondary --> Clamp["Clamping 强度钳制<br/>Max Secondary Ray Intensity (杀萤火虫)<br/>Max Subsample Intensity (防高光锯齿)"]
    Clamp --> Denoise["AI 降噪 (OIDN GPU / OptiX)<br/>利用 Diffuse Albedo + Bump Normals 特征引导"]
    Denoise --> Out["多通道 Multi-Part EXR / 终稿输出"]
```

<a name="s-5850165e6"></a>

### 1. 主光线、次级光线与样本划分机制（Sample Division）
Redshift 将光线严格拆分为两级：
- **主光线（Primary Rays / Camera Rays）**：由相机穿过像素发射，专门负责**几何抗锯齿（AA）、景深（DOF）与运动模糊（Motion Blur）**。
- **次级光线（Secondary Rays）**：主光线击中物体表面后派生的采样射线，负责**区域光软阴影、光泽反射/折射、Brute-Force GI、环境光遮蔽（AO）与体积散射**。
- **样本划分机制（`System > Legacy > Automatically Reduce Samples of Other Effects`，务必保持开启）**：
  为避免拉高主光线（如开启景深或运动模糊）时导致次级光线总量成倍暴涨，Redshift 在开启样本划分时将局部次级样本数除以主光线数，保持每像素次级光线总量近似恒定：
  $$N_{\text{sec per primary}} = \max\!\left(1,\; \left\lceil \frac{N_{\text{local}}}{N_{\text{primary}}} \right\rceil\right)$$
  - **保持开启（默认且正确）**：主光线与次级光线完全解耦，布好光后开启 DOF/运动模糊不会引发渲染时间指数级雪崩。
  - **错误关闭后果**：每条主光线都完整发射 $N_{\text{local}}$ 条次级光线，单像素总次级光线暴增为 $N_{\text{primary}} \times N_{\text{local}}$，性能灾难性劣化。

<a name="s-562caf39d"></a>

### 2. Automatic Sampling vs 手动 Unified Sampling 全参数表

| 参数（英 / 中） | 所属工作流 | 推荐值与底层作用 |
| :--- | :--- | :--- |
| **Automatic Sampling** | 默认开启 | 由引擎管理最小与最大采样。优先调整 Threshold。要使用手动采样上下限和 Overrides，先关闭自动采样。 |
| **`Threshold`**（自适应误差阈值） | 自动 & 手动通用 | 噪声收敛门槛，**值越小画面越干净但耗时越长**：<br>• 布光快审 / 交互预览：`0.1 ~ 0.05`（粗测甚至可临时拉到 `1.0`）<br>• 标准商业终稿：`0.01`（官方默认）<br>• 暗场景 / 景深特写 / 精修：`0.005 ~ 0.003` |
| **`Samples Min / Max`**（最小/最大主样本） | 手动模式（关自动采样） | 每像素主光线发射下限与上限。常规 `16 / 64~128`；开启景深或运动模糊至少 `8 / 256`（强动模可达 `512+`）。 |
| **`Show Samples`**（显示样本热力图） | 调试模式 | 将像素主光线数渲染为灰度热力图：纯黑 = 仅发射 Min 光线，**纯白 = 触及 Max 上限**。健康分布应仅在轮廓边缘、高噪点与失焦区呈灰白；若大面积死白，说明 `Threshold` 过低或 `Max` 给得太小。 |
| **`Random Noise Pattern`**（随机噪点种子） | 通用 | 控制每帧采样噪点图样是否随帧号随机变化：<br>• **无降噪动画 → 开启**：噪点呈胶片颗粒感，避免固定噪点“贴在镜头玻璃上”；<br>• **开启 AI 降噪的动画 → 务必关闭！** 保持相邻帧噪声空间分布一致，大幅消除 AI 降噪引发的块状蠕动闪烁。 |
| **`Filter` & `Size`**（重建滤波器与尺寸） | 通用（仅 Bucket） | 抗锯齿重建核（如 Box / Gauss / Mitchell）。**滤镜越锐利，高反差边缘越易出现振铃或锯齿，必须适当增大 `Size` 抑制**。 |
| **`Overrides` (`Replace / Scale`)** | 仅手动模式 | 全局强行替换（`Replace`，如将所有灯光统一设为 `64` 样本）或倍乘缩放（`Scale`，如将全部反射样本 `×3`），覆盖反射/折射/AO/灯光/体积/单次散射采样。 |

> [!TIP]
> **仅在极端特例下的传统手动 Bucket 精准排噪 6 步法**
> 当极个别复杂镜头关闭 `Automatic Sampling` 手动精调时，遵循严格排查顺序（AOV 诊断通道配置详见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)）：
> 1. 切换 **Bucket** 模式，临时关闭降噪、景深与运动模糊，设 `Min = Max = 1`（或 `4`），添加诊断 AOV（`DiffuseLightingRaw`、`ReflectionsRaw`、`RefractionsRaw`、`GIRaw`、`SSSRaw`、`AO`）。
> 2. 逐通道定位噪点元凶：漫射/阴影噪 → 提灯光 Samples；反射噪 → 提反射 Samples；折射噪 → 提折射 Samples；暗部间接光噪 → 提 `Brute Force Rays`。
> 3. 所有次级通道干净后，开启景深与运动模糊，同步拉高 `Min = Max`（如 `128~256`）直至失焦区与动模区平滑无颗粒。
> 4. 将 `Min` 降回 `4~16`，保留合理 `Threshold`（`0.01 ~ 0.005`），开 `Show Samples` 确认未大面积纯白，恢复自适应加速。

<a name="s-e6622c48d"></a>

### 3. 强度钳制（Clamping）：抗高光锯齿与杀萤火虫（Fireflies）

| 参数名称 | 面板位置 | 截断对象 | 解决痛点 | 副作用与使用红线 |
| :--- | :--- | :--- | :--- | :--- |
| **`Max Subsample Intensity`**（最大子样本强度） | `Sampling > Unified` | 所有到达像素的**单次子样本**亮度上限 | 极亮自发光或强反射高光（如亮度 `100.0`）在 64 样本中仅命中 1 次就拉爆像素均值，导致高光边缘无法抗锯齿 | **① 削平 HDR 动态范围**（压缩后期 Bloom 与调色曝光余量）；**② 能量损失导致画面尤其是景深散景变暗**。常规保持默认或较高值，尽量不压到 `2.0` 以下。 |
| **`Max Secondary Ray Intensity`**（最大二次射线强度） | `Sampling > Unified` | **第二次及之后全部次级反弹光线**（反射/折射/GI） | **专治萤火虫（Fireflies）**——极少数次级射线偶然打中极小极亮光源/高光产生的孤立刺眼白点 | 属非物理截断，压得过低会削弱场景间接反弹光与高亮金属反射能量。 |
| **`Secondary Ray Clamping on First Bounce`**（首跳次级光线钳制） | `System > Experimental` | 在**第一次表面反弹时**即提前施加钳制 | 常规钳制发生在所有射线追踪完成后；当次级光线远强于主光线导致顽固萤火虫或动画帧间闪白点时作为强力止血手段 | 轻微压缩高能一次反射亮度，仅遇顽固萤火虫时按需开启。 |
| **`Clamping Color & AO` / `Max Value`** | `AOV > Processing` | 仅限各**独立 AOV 通道**的亮度上限 | 同步压制分离出的反射/GI 等 AOV 内的萤火虫（主 Beauty 仍受 `Max Subsample Intensity` 控制） | 需与 Beauty 能量匹配，避免多通道合成回拼后亮度偏差。 |

<a name="s-cad79d8e2"></a>

### 4. 纹理采样（Texture Sampling）与 AOV 输出底层要点
- **纹理采样与 MIP-Map**：Redshift 后台自动将贴图转换为 `.rstexbin` 并生成全套 **MIP-Map**（如 `1024 → 512 → ... → 1`），防止远景高频纹理产生摩尔纹闪烁。
  - `Primary Rays`：默认 **`Anisotropic`（各向异性）**，斜视角最清晰；`Bilinear` 更快但略糊；`Point` 呈像素马赛克。
  - **`Additional Bump Bias`**（默认 **`-2.0`**，范围 `-8 ~ +8`）：全局偏移凹凸/法线贴图读取的 MIP 层级。值越负选用越高清的 MIP，纹理越锐利，但**过负极易在动画中引入高频闪烁噪点**。
- **AOV 输出底层避坑速览**（完整合成流程与 LightGroup 详见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)）：
  - **C4D 保存机制**：C4D `Save` 面板中，`Regular Image` 即使选 OpenEXR 也**不会**写入 AOV；AOV 必须通过 `Multi-Pass Image`（选 EXR 自动内嵌 Beauty，可不重复存 Regular）或 Redshift AOV 直出写出。
  - **Multi-Part EXR 黄金规格**：推荐合并为单文件 Multi-Part EXR，按需分配通道位深（颜色 16-bit Half Float / 深度与向量 32-bit Full Float）；压缩首选 **`DWAA / DWAB`（默认压缩级别 `45`，肉眼无损且体积骤降）** 或无损 `ZIP16 / PIZ`；存储选 **`Scanline`**（Nuke/AE 读取最快）并勾选 **`Auto-Crop`** 自动裁切全黑边界框提速合成。
  - **Deep Output 深度合并模式**：`Z`（按 `Z Threshold` 距离合并，值越小文件越膨胀）、`ObjectID`（需手动设 ID）、`MeshID`（引擎自动为每个网格分配唯一 ID，免手动维护 ID 即可深度分离）。
  - **暗部 AOV 噪点陷阱（`Importance-based Optimizations`）**：默认开启，会自动丢弃对最终 Beauty 亮度贡献极微弱的采样以加速。若后期计划强行拉亮极暗的 `Reflection` / `GI` AOV，暗部会爆出难清杂噪——此时须关闭该项。
  - **Raw AOV 色边补偿（`Adjust Raw AOVs for Halo Artifacts`）**：默认开启。Raw AOV 在高对比边缘出现的“奇怪色边”是**正确的数学预补偿**，用于后期与对应 Filter/Albedo 相乘还原 Beauty 时消除边缘光环，切勿误关。
  - **透明背景丢失 Post FX（Bloom/Flare）减法合成技巧**：透明 Alpha 背景（Alpha=0）无法保留像素外溢辉光。标准解法：**黑底渲染，同时添加一个禁用 Post FX 的 Beauty AOV**，在后期做差值 `Beauty(含 PostFX) - Beauty(无 PostFX) = 纯 PostFX 光效层`，再以 **`Add`（相加）** 模式叠回透明前景。

---

<a name="s-91f4b1448"></a>

## 三、现代 AI 降噪体系（OIDN GPU vs OptiX，淘汰 Altus）

| 降噪引擎 | 硬件支持 | 运算速度 | 细节与纹理保留 | 现代定位与建议 |
| :--- | :--- | :---: | :--- | :--- |
| **OIDN**（Open Image Denoise） | 跨平台（**现代支持 NVIDIA / AMD / Apple GPU 加速**，亦可回退 CPU） | 快 | **极佳**（高频纹理、锐利边缘与细腻过渡还原最稳） | **最终静帧与动画成片绝对首选** |
| **OptiX** | 仅 NVIDIA GPU | **极快** | 良好（细节涂抹感略强于 OIDN） | **IPR 交互预览首选** |
| ~~Altus Single / Dual~~ | CPU / 双遍渲染 | 极慢（Dual 需渲染两遍） | 旧版时代终稿方案 | **已过时淘汰**，现代 Redshift 管线不再使用 |

- **特征引导辅助通道（`Automatically Create AOVs`）**：OptiX 与 OIDN 均依赖 **`Diffuse Albedo`（漫反射反照率）+ `Bump Normals`（凹凸法线）** 引导去噪以防止糊掉贴图与轮廓。保持开启 `Automatically Create AOVs` 即可自动挂接；若需在 RenderView 查看辅助通道可勾选 `Show Additional Buffers`（**注意：只有手动加入 AOV Manager 的通道才会真正写入硬盘**）。
- **独立 AOV 降噪双开关**：须同时开启全局 `Denoise AOVs`，并在 AOV Manager 中为目标 AOV 逐个开启降噪开关。
- **`Overhead`（降噪触发开销占比）性能大坑**：
  - **`Bucket Overhead`**（默认 `10%`）：每完成一个 Bucket 就按比例触发一次**全帧降噪**。**高分辨率最终批量渲染务必设为 `0`！** 设为 `0` 后引擎仅在全图所有 Bucket 彻底渲染完毕时执行**唯一一次**降噪，省去大量无意义重复计算。
  - **`Progressive Overhead`**（默认 `100%`，每 Pass 降噪一次）：交互预览设 `0` 则仅在达到 `Progressive Passes`（如 `16~32`）收尾时降噪一次，极大释放显卡交互算力。

---

<a name="s-3e5915759"></a>

## 四、Bucket 尺寸与显存

Bucket 把图像划成小块调度。Cinema 4D 的当前 Redshift 文档列出 64、128、256 三种尺寸，建议从默认的 128 开始。

| 观察 | 怎么试 | 判断依据 |
| --- | --- | --- |
| 最后几块一直占着一张卡 | 比较 64 与 128 | 看尾部等待时间与全帧耗时，细分会增加调度成本 |
| 显存充裕，画面负载均匀 | 比较 128 与 256 | 大块可能提高吞吐，也会占用更多工作内存 |
| 日志提示自动降低尺寸 | 记录实际尺寸、驱动与每张卡可用显存 | 以当前版本日志为准，复测贴图、置换、毛发和体积占用 |

比较时保持相机、分辨率、降噪、AOV 和采样阈值一致。先预热缓存，分别记录出首块时间、整帧时间与显存峰值。

<a name="s-3990da5cd"></a>

## 五、光线追踪深度（Trace Depth）与 Globals 全局控制

<a name="s-736380ba1"></a>

### 1. 光线追踪深度全解（`Render Settings > Globals > Trace Depth`）

| 参数（英 / 中） | 范围 | 底层作用与硬性约束 | 典型生产推荐值 |
| :--- | :---: | :--- | :--- |
| **`Combined`**（综合追踪深度） | `0..63` | **全局总弹跳次数硬上限！** 约束 `Reflection + Refraction + Volume + (链式触发的 GI)` 的**累计弹跳总和**；即便单项设得更高，累计一旦触及 `Combined` 仍立刻终止。 | 常规 `6 ~ 8`；玻璃/水体/镜面阵 `10 ~ 14` |
| **`Reflection`**（反射深度） | `0..63` | 反射光线最大反弹次数。 | 常规 `4`；镜面迷宫/金属珠宝 `6 ~ 8` |
| **`Refraction`**（折射深度） | `0..63` | 折射光线穿透与全内反射次数上限（**注意：光线穿过 1 层薄玻璃“进+出”即消耗 2 次**，双层玻璃杯壁至少需 `4 ~ 6` 次）。 | 常规 `4 ~ 6`；多层玻璃/液体嵌套 `8 ~ 12` |
| **`Volume`**（体积深度） | `0..31` | VDB / RS Volume 体积介质内部**多重散射（Multiple Scattering）**反弹上限。<br>**硬性前提**：① 必须开启 GI；② **仅兼容 Brute-Force GI**（即使主/次 GI 选了 IC/IPC，引擎也会对场景内所有体积强制自动切用 Brute-Force，详见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)）。 | 单次散射/薄雾 `0 ~ 1`；蓬松云层/厚烟 `6 ~ 16`（极端厚云最高 `31`；Redshift 2025.3+ 已针对高散射云层做算法优化提速） |
| **`Transparency`**（透明深度） | `0..255` | 材质 `Opacity`（透明剪裁，如树叶贴片、羽毛、玻璃贴花）的最大穿透层数。<br>** 唯一例外：完全不受 `Combined Depth` 限制**，且计算开销远低于折射。 | 常规 `6 ~ 16`；密集透明贴片树林 `24 ~ 64` |

- **路径预算演算示例**：假设 `Reflection = 4`、`Refraction = 4`、`Combined = 6`：
  - 一条光线经过 `3 次反射 → 3 次折射`（总计 6 次）✅ 完整追踪；
  - 若光线先经过 `4 次反射`，进入玻璃后仅剩 `6 - 4 = 2` 次折射配额 ❌ 第 3 次折射被强行截断变黑。

> [!WARNING]
> **三大 Trace Depth 高频概念（彻底排除资料与 AI 误导）**
> 1. **SSS 不受 `Volume Depth` 控制！** `Globals > Volume Depth` **仅控制 VDB / RS Volume 介质的多重散射**，绝不控制材质次表面散射（SSS 参数由材质自身控制，详见 [Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)）。
> 2. **`Combined Depth` 的设计初衷就是小于各独立深度之和！** 不要盲目把 `Combined` 设成大于 `Reflection + Refraction + Volume` 的总和，否则将丧失防止光线分支组合爆炸的安全阀作用。
> 3. **`Optimization > Cut-Off Thresholds` 截断机制**：当连续弹跳后光线能量衰减至低于阈值（默认约 `0.01`）即提前放弃追踪以提速。**阈值过高导致的是暗部死黑硬边截断，而非颗粒噪点**；玻璃/珠宝暗部发黑时可适度下调至 `0.002 ~ 0.005`，切勿盲目压低至 `0.0001` 徒增大量无用计算。
> 4. **材质级覆盖与 Legacy 优先级陷阱**：单个材质可在 `RS Standard Material > Optimization` 中启用 **Trace Depth Overrides** 单独覆写反射/折射深度；但 `System > Legacy > Use Combined Trace Depth from Materials` 默认**关闭**（材质内的 Combined 被忽略，统一服从 Globals 的 Combined），仅勾选该 Legacy 选项后材质级 Combined 才生效。

<a name="s-74cbd721e"></a>

### 2. Globals 其他核心全局设置速查

| 功能模块 | 关键参数 | 核心机理与实战建议 |
| :--- | :--- | :--- |
| **硬件光追** | `Hardware Ray-Tracing (If Available)` | 调用 **NVIDIA RTX RT Cores** 或 **Apple M3+ 硬件光追单元**加速求交（典型场景立省 **15%–30%** 耗时），支持与非 RTX 卡混插。**注意**：对 IC/IPC 点云无效；使用 `RS Object Tag > Exclusion (Trace Sets)` 时会弹出性能提示告警（详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)）。 |
| **毛发优化** | `Hair > Min Pixel Width` | 将亚像素级极细发丝自动**加粗至指定像素宽度并同步半透明化**，彻底消除高频闪烁锯齿。官方实测：关闭需 `64/1024` 采样耗时 **76s**，开启后仅需 `16/64` 采样耗时 **29s** 且更顺滑！建议开启 `Auto Threshold`，`Trace Depth` 设为 `4 ~ 8`（深度耗尽后内层被遮挡发丝自动恢复原始厚度省算力）。 |
| **毛发细分** | `Hair > Tessellation` | 渲染期平滑插值细分，**不占额外 VRAM**（`None` / `4 Steps` / `8 Steps`）。**最佳实践**：原始发丝建模给 **`3–8` 段（推荐 `4–5` 段）** + 渲染开 **`4 Steps`**，画质完美且速度远超“2 段 + 8 Steps”。 |
| **色彩管理** | `OCIO / Rendering Space / Display / View / File Rules` | 线性渲染空间默认 **`ACEScg`**；Display 选监视器空间（如 `sRGB`）；View 常用 `ACES 1.0 SDR-video` / `Un-tone-mapped` / `Log (ACEScct)` / `Raw`；**开启 `OCIO File Rules`** 可按文件名自动识别色彩空间（如含 `albedo/diffuse` → sRGB，`roughness/normal` → Raw）。完整理论见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)。 |
| **大尺度防抖** | `Camera Space Rendering` | 默认关闭。超大世界尺度（太空舰船、城市级地形）物体远离坐标原点 `(0,0,0)` 导致**三角面扭曲、模型破缝漏光**时开启，引擎自动将世界坐标系临时平移至相机原点保住单精度浮点精度。 |
| **8 位去色带** | `Quantize to 8-Bit and Dither` | 在平缓渐变区施加抖动去色带。**严格红线**：会强行截断 `>1.0` 的 HDR 高光并损失暗部精度，**16/32-bit EXR / HDR 流程务必关闭！** |
| **交互锁细分** | `Freeze Tessellation` | IPR 预览期冻结自适应曲面细分，防止每次转动相机就重算细分导致卡成幻灯片（修改参数仍会刷新，停止 IPR 自动解除，不影响最终批渲染）。 |
| **全局开关覆盖** | `Other Overrides` | 一键全局禁用 `Reflections`、`Refractions`、`SSS`、`Emission`、`Tessellation & Displacement`（排噪排错利器）；`Affect Dome Lights / Affect Area Lights` 开关全局控制折射是否弯曲穹顶/区域光（关闭等效所有灯设为 `Never`）。 |
| **默认灯光** | `Default Light` | C4D 场景无灯时的视口默认补光；排查纯黑环境雾或画面莫名发灰偏亮时务必先确认关闭。 |

---

<a name="s-4d42788d2"></a>

## 六、System 底层架构与 Out-of-Core GPU 显存分区公式

<a name="s-12021e101"></a>

### 1. 静态显存分区原理与 Out-of-Core 溢出机制
与 CPU 不同，GPU 无法在渲染中途随时向操作系统零散动态申请显存。因此 Redshift 在每一帧开渲前必须执行**静态显存预算切分**。此外，一张 1080p 画面即使每像素仅发射 1024 条 Brute-Force 光线，总光线量也高达 **21 亿条**，绝无可能全数驻留显存——引擎必须划出专用 **`Ray Memory`** 将光线分批打包（Packets）轮流喂给 GPU 计算：

$$\text{可用总预算} = \text{GPU 空闲 VRAM} \times \text{Used GPU Memory \%（默认 90\%）}$$

$$\text{可用总预算} = \underbrace{\text{系统保留缓冲}}_{\text{Reserved}} + \underbrace{\text{光线包内存}}_{\text{Ray Memory}} + \underbrace{\text{GI 工作树}}_{\text{IC/IPC Tree}} + \underbrace{\text{剩余显存} \begin{cases} \text{Texture Cache（默认 15\%, 上限 Max MB）} \\ \text{Geometry 几何体显存（其余全部）} \end{cases}}_{\text{超出上限自动触发 Out-of-Core 借用系统内存 RAM}}$$

```mermaid
flowchart LR
    VRAM["GPU 空闲总显存"] --> Budget["可用预算 = 空闲 VRAM × 90%<br/>(保留 10% 给系统防驱动 TDR 崩溃)"]
    Budget --> Res["系统保留缓冲<br/>(Reserved)"]
    Budget --> Ray["光线包内存<br/>(Ray Memory: 默认 0 自动)"]
    Budget --> GI["GI 缓存工作树<br/>(IC / IPC Memory: 默认 128MB)"]
    Budget --> Rem["剩余显存池"]

    Rem --> Tex["GPU Texture Cache<br/>(默认 15% 上限)"]
    Rem --> Geo["GPU Geometry 几何池<br/>(吃下剩余全部显存)"]

    Tex -.->|"超容溢出"| OOC["Out-of-Core<br/>系统内存 RAM / NVLink 显存池<br/>(PCIe 传输显著拖慢渲染)"]
    Geo -.->|"超容溢出"| OOC
    CPUTex["CPU Texture Cache Max<br/>(默认 4096MB / 重场景提至 8~16GB)"] --> Tex
```

<a name="s-3493d3393"></a>

### 2. `System > Memory` 核心参数表与 `Ray Memory`

| 参数名称 | 默认值 / 推荐值 | 底层机制与避坑指南 |
| :--- | :--- | :--- |
| **`Auto Memory Management`** | **保持开启（强烈推荐）** | 引擎开渲前自动分析场景面数、贴图量与光线需求动态切分显存池，避免人工瞎调导致失衡。 |
| **`Used GPU Memory (%)`** | **`90%`** | 为操作系统桌面与其他图形程序保留 `10%` 安全缓冲。同时开着 AE / Chrome 等吃显存软件时降至 `70% ~ 80%`；**严禁设为 `100%`**，极易触发显卡驱动超时重置（TDR 崩溃）。 |
| **`GPU Memory Release Timeout`** | **`10 秒`** | 申请/释放显存开销极高，因此停止渲染（含材质预览）10 秒后才将显存彻底归还给系统和其他软件。 |
| **`NVLink for Volume Grids / Geometry`** | **`Automatic`** | 多卡桥接 NVLink 时，仅在几何体或 VDB 超出单卡 VRAM 进入 Out-of-Core 时自动走高速 NVLink 共享显存池。 |
| **`IC / IPC Memory (MB)`** | **`128 MB`** | GI 点云/辐照度缓存工作树显存上限。遇 `Irradiance cache/point cloud doesn't fit in VRAM. Frame aborted` 报错时拉高至 **`256 ~ 512 MB`**。 |
| **`CPU Texture Cache Max (MB)`** | **`4096 MB`（4GB）** | 所有贴图上传 GPU 前先驻留在系统内存缓存区。**含海量 4K/8K UDIM 贴图的重资产场景，务必调高至 `8192 ~ 16384 MB (8~16GB)`** 防止磁盘/内存频繁颠簸卡顿！ |
| **`Ray Memory (MB)`** | **`0`（自动）** | 手动指定每批次光线包占用显存大小。**见下方重点警告，复杂场景切勿手动拉大！** |

> [!WARNING]
> **`Ray Memory` 究竟何时才能手动调大？**
> 早期中文译文将官方说明彻底译反（误称“场景模型复杂时提高 Ray Memory”）。英文原版准确含义是：**仅当场景多边形极轻量（very lightweight in terms of polygons）且 GPU 显存极为充裕时**，手动提高 `Ray Memory` 才能提交更大的光线包以略微提升吞吐效率。**如果场景模型非常复杂、面数极高，手动拉大 `Ray Memory` 会直接挤压 Geometry 几何显存池，把网格强行挤进 Out-of-Core 借用系统内存，导致渲染速度暴跌！**

<a name="s-45dcab820"></a>

### 3. `System` 其余关键模块速查

| 参数组 | 关键设置 | 实战要点 |
| :--- | :--- | :--- |
| **Units（单位）** | `Legacy Units`（关）<br>`Photometric Units to Meter Scale` | 关闭 `Legacy Units` 让 Redshift 正确感知 C4D 工程单位。物理太阳、IES 光域网与摄影曝光严格依赖米制换算：**厘米工程填 `100`**（100 单位 = 1 米），**米制工程填 `1`**。 |
| **Shader Baking（着色器烘焙）** | `Texture Width/Height/Depth`<br>`Sky Depth` | 兼容 C4D 原生程序着色器时自动转烘焙贴图：颜色用 `8-Bit`，**凹凸/置换必须设 `16/32-Bit`**，C4D Physical Sky 保持默认 `32-Bit`。**最佳实践：能用原生 `RS Maxon Noise` 绝不依赖 C4D Noise 烘焙！** |
| **Experimental（实验性）** | `Shadow Ray Biasing`（默认开）<br>`Bump Smoothing on Lighting Silhouettes`（默认开）<br>`Shading Normal Adaptation`（默认 **`Keller`**） | • `Shadow Ray Biasing`：消除低模平滑法线引起的**明暗交界线自阴影折面黑斑（Terminator Artifact）**；若导致接触阴影悬浮或诡异漏光可测试关闭。<br>• `Bump Smoothing...`：柔化受光轮廓线（法线垂直于光线处）的凹凸棱角；追求极端锐利微表面时可关。<br>• `Keller` 算法（3.5.11+ 默认）：大幅消除法线/凹凸贴图掠射角黑边伪影，切勿退回 `None`。 |
| **Legacy（历史兼容）** | 全部历史兼容项 | **新项目一律保持默认状态！** 高频必知项：<br>• `Refraction Affects Alpha Channel`：默认关（玻璃 Alpha=1）；需透明 Alpha 时**优先在单个材质高级选项内覆写**，勿全局开 Legacy。<br>• `Material Processing Mode`：保持 **`Stacked`**（支持多材质标签透明叠加，如瓶身贴标）。<br>• `Texture Projections`：保持 **`Procedural`**（修复粗模柱面/球面投影扭曲）。<br>• `Automatic Velocity Sources`：保持**开启**（自动读取 Alembic / C4D 布料 / 体积速度场做运动模糊，免手动挂 Tag）。 |
| **Log & Debug** | `Verbosity` / `Abort on Missing Resources` / `Debug Capture` | 日常用 `Errors and Warnings`；**提交云农场务必勾选 `Abort on Missing Resources`** 防止丢贴图渲染一整夜白烧钱；仅复现 GPU 崩溃上报 Bug 时才开 `Debug Capture`（极慢）。 |

---

<a name="s-cd113d79c"></a>

## 七、Redshift 15 条实战提速要点

| 阶段 | # | 实战提速法则 | 核心收益与注意边界 |
| :--- | :-: | :--- | :--- |
| **硬件与环境** | **1** | **保持 C4D、Redshift 与 NVIDIA Studio 驱动为最新稳定版**，且 Compute Devices **仅勾选独立 GPU，严禁开 CPU 混合渲染** | 杜绝尾桶拖死多卡、获取最新 RTX/OIDN 与算法提速 |
| | **2** | **清空 RAM / VRAM 后台杀手**：关闭 AE（先执行 `Purge All Memory & Disk Cache`）与大量高占用 Chrome 标签页 | 防止几何与纹理被逼入 Out-of-Core 导致性能腰斩 |
| | **3** | **开启 `Globals > Hardware Ray-Tracing`**（RTX / Apple M3+） | 纯光线追踪场景直接节省 **15%–30%** 渲染时间 |
| | **4** | **关闭 C4D 材质球自动实时预览（Material Previews）** | 消除界面卡顿与后台无意义的显存抢占 |
| **场景与资产** | **5** | **资产本地化 + 工程瘦身**：全部贴图与代理存高速本地 SSD（避开慢速 NAS），清理无用物体/材质，按视距合理控制面数与贴图分辨率 | 极大缩短每帧前场景导出与 `.rstexbin` 纹理转换耗时 |
| | **6** | **动力学/布料/流体务必烘焙或转 Alembic（`.abc`）**；海量重复资产统一用 **RS Proxy / Multi-Instance** | 消除逐帧动力学重算与海量重复网格显存占用 |
| | **7** | **把阵列式多个简单区域灯/自发光体合并为 1 盏 Mesh Light** | 官方实测 **64 盏矩形灯 11s → 1 盏 64 面网格灯 2.8s（提速近 4 倍）**（详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)） |
| **IPR 交互预览** | **8** | **RenderView 极速五件套**：`Shift+拖拽` 框选区域渲染、`Fit Window` 缩预览分辨率、`IPR Undersampling` 设 `3~5`、`Freeze Tessellation`、`Freeze Geometry Updates` | 从幻灯片直接变准实时流畅调光调材质 |
| | **9** | **压低 `Progressive Passes` 至 `16~32` + 开启 `OptiX` 降噪 + `Progressive Overhead = 0`** | 几秒内收敛预览并立刻释放 GPU 算力 |
| **采样与降噪** | **10** | **拥抱 `Automatic Sampling`**：布光预览将 `Threshold` 临时拉到 `0.05 ~ 0.1`（甚至 `1.0`），终稿再回调 `0.01 ~ 0.005` | 彻底免去逐项手调 Local Samples 的试错成本 |
| | **11** | **终稿桶渲染将 `Denoising > Bucket Overhead` 设为 `0`**，并选用 **`OIDN (GPU)`** | 避免高分辨率下每完成一个桶就重复对整帧降噪一次 |
| | **12** | 从默认桶尺寸 128 开始对同一镜头测试 | 比较显存、调度开销与收尾时间 | 显存钳制 |
| **追踪与特效** | **13** | **精准裁剪 `Trace Depth` 与 `Cut-Off Thresholds`**：无体积/透明直接关或压低，按真实层级分配反射/折射深度 | 砍掉深层无效弹跳的指数级算力浪费 |
| | **14** | **克制高耗能特效与冗余 AOV**：常规镜头优先输出 Motion Vector 后期加动模；非特写玻璃不乱开物理焦散；只勾选真正会进合成的 AOV | 减少射线倍增与巨大的磁盘/显存写入带宽 |
| | **15** | **海量 4K/8K 贴图重场景把 `CPU Texture Cache Max` 提至 `8~16GB`**，大毛发场景必开 **`Hair Min Pixel Width`** | 根除贴图颠簸与高采样毛发拖慢（76s → 29s） |

---

<a name="s-661ce4048"></a>

## 八、Redshift 15 条高频报错与画面异常一键排错表

| # | 症状 / 控制台报错 | 底层根因 | 一键修复方案 |
| :-: | :--- | :--- | :--- |
| **1** | 实际桶尺寸与设定不同 | 当前设备资源或引擎限制 | 查看日志并用默认值复测 |
| **2** | `Warning: Cryptomatte AOV is not supported in Progressive Mode` | 渐进式模式强制禁用 Cryptomatte | 终稿渲染切换为 **Production - Bucket** 模式 |
| **3** | `Warning: Scene uses trace-set technology - OptiX RT performance might suffer` | 场景中使用了 `RS Object Tag > Exclusion`（Trace Sets）且开启了硬件光追 | 属正常性能提示非画面错误；非必要逐物体排除可清空 Exclusion 改用 `Visibility`，详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md) |
| **4** | `Irradiance cache / point cloud doesn't fit in VRAM. Frame aborted` | IC/IPC 点数超出默认 `128MB` 显存池 | `System > Memory` 调大 `IC/IPC Memory` 至 `256~512MB`；IPC 加大 `Screen Radius`；IC 给树叶勾 `Force Brute-Force GI`（详见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)） |
| **5** | 动画开启 AI 降噪后出现大块**蠕动闪烁斑点** | `Random Noise Pattern` 开启导致帧间噪点图样剧变，欺骗 AI 降噪 | **关闭 `Sampling > Random Noise Pattern`** + GI 用 **`Brute-Force + IPC`** + 终稿降噪用 **`OIDN`** |
| **6** | 画面出现孤立刺眼白点（**萤火虫 Fireflies**） | 极少数次级射线偶然命中极小极强高光/光源 | 调低 **`Max Secondary Ray Intensity`**；顽固情况开启 `System > Experimental > Secondary Ray Clamping on First Bounce` |
| **7** | 玻璃/水体/多层透明物体内部出现大块**死黑区域** | `Refraction Depth` 或 `Combined Depth` 不足（或 `Cut-Off Threshold` 过高） | 抬高 `Refraction = 8~12` 且同步抬高 `Combined = 12~16`；按需下调 `Cut-Off` 至 `0.002~0.005` |
| **8** | 透明背景渲染后 **Bloom / Flare 辉光彻底消失** | 透明像素（Alpha = 0）无法承载发光外溢 | 黑底渲染 + 额外输出关闭 Post FX 的 Beauty AOV，后期做 `含FX - 无FX` 减法再 `Add` 叠回透明前景 |
| **9** | 后期提亮暗部 Reflection / GI AOV 时爆出无法清理的杂噪 | `AOV > Importance-based Optimizations` 丢弃了极暗样本 | 在 `Render Settings > AOV > Processing` 中关闭 **`Importance-based Optimizations`** |
| **10** | 开启 RS Environment 体积雾后 **Dome / 物理太阳彻底变黑** | `Attenuation > 0` 使位于无穷远的无限光源穿透率 $e^{-\sigma_t \cdot \infty} = 0$ | 将 **`Attenuation` 设为 `0`**（或用有限距强聚光灯/区域光模拟阳光束，详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)） |
| **11** | 添加了 RS Environment 却**完全看不到丁达尔体积光束** | 灯光默认的 `Volume Contribution` 常为 `0` | 在目标灯光 `Details > Contribution` 中将 **`Volume`** 手动拉高至 `> 0`（如 `1.0`） |
| **12** | 开启物理太阳（Physical Sun）后画面**全屏死白过曝** | 物理太阳真实辐射度极高且未配置摄影机物理曝光 | 灯光勾选 **`Non-Physical Intensity`**，或在 RS Camera 中配置真实物理曝光（ISO / Shutter / f-Stop） |
| **13** | 开启 Matte `Shadow > Affects Alpha`，但导出的 **Alpha 通道全黑无阴影** | 上方的 `Matte > Alpha` 被误设为 `0` | 将 **`Matte > Alpha` 恢复为 `1.0`**（必须 `> 0`，阴影 Alpha 才能生效，详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)） |
| **14** | 玻璃物体配好了焦散，但**地面完全没有焦散光斑** | 缺少物理焦散 4 大硬前提之一或处于 Progressive 预览 | 切 **Bucket** + 开 Render Settings `Caustics` + 灯光开 `Caustic Photons` + 物体 RS Object Tag 勾 **`Casts Caustic Photons`** + 材质 `IOR ≠ 1.0`（详见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)） |
| **15** | 航天/城市等极大尺度场景模型边缘破面、三角形闪烁漏光 | 物体远离世界坐标原点 `(0,0,0)` 触发单精度浮点精度误差 | 开启 **`Globals > Options > Camera Space Rendering`** |

参数文档　[Sampling](https://help.maxon.net/c4d/2026/en-us/Content/html/VPRSRENDERER-REDSHIFT_RENDERER_TAB_SAMPLING.html) · [Globals](https://help.maxon.net/c4d/2026/en-us/Content/html/VPRSRENDERER-REDSHIFT_RENDERER_TAB_GLOBALS.html) · [System](https://help.maxon.net/c4d/2026/en-us/Content/html/VPRSRENDERER-REDSHIFT_RENDERER_TAB_SYSTEM.html)

---

[← 色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md) · [Redshift全局光照(GI)与闪烁治理 →](04-Redshift全局光照-GI与闪烁治理.md) · [Render 目录](README.md) · [DCC](../README.md)
