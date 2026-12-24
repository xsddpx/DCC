[DCC](../README.md) · [Render 目录](README.md)

# 05 · Redshift 灯光系统、体积散射雾与 Object Tag / Matte 合成全解

[Redshift 8 大灯光类型全景与通用物理公式](#s-744df66e6) · [四大专用灯型深度参数精讲](#s-0416a94c9) · [Detail 高级控制、10 大 Contribution Scale 依赖链与灯光链接](#s-99a5c3aa9) · [RS Environment 全局体积散射、雾物理模型与 Backplate 5 方案](#s-7209cc405) · [RS Object Tag 全模块精解（Visibility / Geometry / Motion Blur / Object ID / Exclusion）](#s-e636f549a) · [Matte Options 实拍合成全解与 4 大参数参考](#s-c8350dbc1)

> [!NOTE]
> **本章定位**
> 本章系统覆盖 **Redshift 2026–2027+** 的完整照明、环境体积与实拍合成控制体系：涵盖 **8 大灯光类型与曝光公式、Mesh Light 合并提速 4× 实战、Dome / IES / Portal / Physical Sun (`PRG Clear Sky`) 深度调参、10 大 `Contribution Scale` 上游依赖链、`RS Environment` 的 Beer-Lambert 体积散射与雾物理模型、Backplate 5 种现代方案**，以及 **`RS Object Tag` 全模块（Visibility / Geometry / Motion Blur / Object ID / Exclusion Trace Sets）、Render Booleans（2027.1+ 渲染期剖切）与 `Matte Options` 实拍合成 4 大参数参考**。
> - **前置与联动**：采样/降噪与显存加速见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)；GI 与物理焦散管线见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)；Standard Material 材质交互见 [Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)；Puzzle Matte 与 LightGroup 分层输出见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)。

---

<a name="s-744df66e6"></a>

## 一、Redshift 8 大灯光类型全景与通用物理公式

<a name="s-6ed2e3689"></a>

### 1. 八大灯光类型全景对照

| 灯光类型 | 物理形态与发射特征 | 距离衰减 | 核心应用场景 |
| :--- | :--- | :---: | :--- |
| **Area（区域光）** | 具备真实几何面积的发光体，含 5 种形态：**Rectangle（矩形）/ Disc（圆盘）/ Sphere（球体）/ Cylinder（圆柱）/ Mesh（自定义网格）** | 二次 / 线性 / 无 | 影棚柔光箱、灯管、异形霓虹字（Mesh Light）、室内外主辅柔光 |
| **Point（点光源）** | 空间无限小点全向 360° 发射光线（裸灯泡核心） | 二次 / 线性 / 无 | 灯具内芯、氛围小灯珠、配合 `Softness` 模拟柔和半影 |
| **Spot（聚光灯）** | 圆锥定向光束（`Cone Angle` 0°–179°、`Falloff Angle` 边缘羽化、`Falloff Curve` 中心到边缘衰减曲线） | 二次 / 线性 / 无 | 舞台追光、汽车前大灯、走廊射灯、Gobo 纹理投影机 |
| **Infinite（无限光）** | 仅定义方向、无空间位置，所有光线严格平行 | **无衰减** | 太阳光简化替代、大尺度室外统一方向硬阴影 |
| **Dome（穹顶光）** | 包裹全场景的无限远环境纹理球，单灯模拟全空间多光源 IBL 照明 | **无衰减** | 32-bit OpenEXR HDRI 环境光、实拍 CG 光照匹配、多灯分层补光 |
| **IES（光度学灯）** | 加载灯具厂商实测 `.ies` 光域网分布文件（视口自动生成三维光强包络线） | 物理衰减 | 室内射灯洗墙光弧、商业建筑真实灯具光型精确还原 |
| **Portal（门户灯）** | 矩形虚拟窗口采样引导器，将外部环境直接导入室内（**不产生新光能量，仅优化采样收敛**） | — | 封闭建筑室内的小窗口、门洞天光降噪加速 |
| **Physical Sun（物理太阳）** | 随太阳与 XZ 地面夹角自动变化真实光谱色温（低角暖金日落、垂角冷白正午）并携带真实高太阳辐射度 | **无衰减** | 与 `Physical Sky`（`RS Sun & Sky Rig` 一键创建）联动模拟真实户外日光 |

<a name="s-12bac7c29"></a>

### 2. 灯光通用物理公式与核心控制参数

<a name="s-bbafdbc04"></a>

#### (1) 强度与曝光换算公式
Redshift 所有灯光的最终有效发光强度由基础强度 $I$（`Intensity`）与曝光档位 $\text{EV}$（`Exposure`）共同决定：

$$I_{\text{eff}} = I \times 2^{\text{EV}}$$

- `EV = 0`：亮度不变（$\times 1$）；
- `EV = +1`：亮度翻倍（$\times 2$）；`EV = +2`：亮度翻四倍（$\times 4$）；
- `EV = -1`：亮度减半（$\times 0.5$）。
在超大或超微尺度场景以及实拍光比校准中，以 1 档 EV 增减亮度比反复输入 `0.0005` 或 `50000` 直观得多。

<a name="s-030bfe861"></a>

#### (2) 物理单位（`Units`）与面积归一化（`Normalize Intensity`）
- **`Image`**：非物理相对亮度单位，默认最顺手。
- **`Luminous Power (lm)`（流明）与 `Radiant Power (W)`（瓦特，配合 `Luminous Efficacy lm/W`）**：遵循光通量总能量守恒——**缩放灯体面积时，场景整体总亮度保持不变**。
- **`Luminance (cd/m²)` 与 `Radiance (W/sr/m²)`**：代表单位面积亮度——放大灯光面积时发射总能量随之增大。
- **`Normalize Intensity`（归一化强度）**：勾选后引擎从照度计算中剔除光源表面积因子。**放大或缩小 Area Light 时，只改变阴影的软硬程度与物体表面反射高光的尺寸，整体场景曝光亮度保持绝对恒定**（影棚布光必开利器）。

<a name="s-4feb6bbe9"></a>

#### (3) 衰减（`Decay`）、色温与纹理投影（Gobo）
- **衰减三模式**：**`Quadratic`（二次平方反比）** 是唯一物理正确衰减；`Linear` 通过 `Start` / `Stop` 精确切分光照起止区间；`None` 无衰减。*(注：`System > Legacy > Non-Inverse-Square Light Decay` 默认开启底层补偿，防止 Linear/None 衰减在距光源小于 1 单位时反而异常变暗。)*
- **颜色与色温**：支持 `Color`、`Temperature`（开尔文 **1667K–25000K**，越低越暖红、越高越冷蓝）以及 `Color & Temperature` 乘色叠加。
- **纹理投影（Gobo）与 Shader Graph**：加载位图可将灯光化作纹理投影机；**Mesh Light 贴纹理要求参照网格具备完整 UV 集**；非区域光勾选 `Details > Softness Affects Gobo` 可让投影图案随阴影 `Softness` 同步虚化。点击 `Add Graph / Edit Graph` 可挂载节点网程序化驱动颜色与衰减；通过类型菜单可一键 `Add Target Tag and Null` 精准瞄准打光。
- **视口预览（`Preview`）**：`Blend Object Color` 让视口灯框继承基础标签色便于区分多灯；`Wireframe / Illumination / Illumination Scale` 仅影响 C4D 视口预览，绝不影响最终渲染。

<a name="s-93f8cbb2f"></a>

#### (4) Area Light 专属高频杀手锏与 Mesh Light 提速 4× 实战
- **`Spread`（扩散角，`0.0 ~ 1.0`，仅矩形/圆盘）**：`1.0` 为物理默认 180° 广角漫射；调小（如 `0.3`）等效影棚柔光箱加装蜂巢/谷仓门收束光线防止溢光洗白背景墙；`0.0` 近似准平行光（受采样算法限制并非绝对平行）。
- **`Visible`（主相机可见性）的隐藏实体规则**：勾选后灯板不仅在相机里可见，还会**从正反两面实体阻挡光线，并承接或投射来自其他灯光的阴影**！如果不希望灯板挡住背后灯光或被别的光源照出影子，务必关闭 `Visible`。
- **`Bidirectional`（双向发光）**：仅矩形/圆盘可用，勾选后正反两面同步发光。
- **不透明度三乘积公式**：区域光整体透明度严格遵循三项连乘：
  $$\alpha_{\text{total}} = \text{Opacity} \times \text{Opacity Texture} \times \text{Color Alpha}$$
  *(其中 `Color Alpha` 仅在勾选 `Use Alpha from Color Texture` 时生效。)*

> [!TIP]
> **Mesh Light 两大核心奇效（官方实测提速近 4×）**
> 1. **彻底终结自发光噪点**：霓虹灯字、弯曲灯管、异形科幻发光条改用 **Area Light → `Mesh` 模式** 绑定模型，灯光会进入直接光重要性采样（MIS），比“材质自发光 + GI 照亮”噪点低几个数量级！
> 2. **阵列灯合并暴涨近 4 倍速度**：当场景存在几十盏阵列排列的简单矩形灯/灯带（如上限格栅灯、舞台矩阵灯）时，**将其合并为 1 个多面网格，并用单盏 Mesh Light 统一驱动**。官方实测：**64 盏独立矩形灯渲染耗时 `11s` → 合并为 1 盏 64 面 Mesh Light 仅耗时 `2.8s`（提速近 4×）**！

---

<a name="s-0416a94c9"></a>

## 二、四大专用灯型深度参数精讲

<a name="s-5d69fd4ed"></a>

### 1. Dome Light（穹顶光）
- **HDRI 光影软硬规律**：首选 **32-bit OpenEXR** 高动态范围贴图。贴图上的**极小极亮高光点（如正午太阳）投出锐利硬阴影，大块柔和亮斑投出软阴影**；亮区总面积越大，所需 `Intensity` 越低。
- **贴图映射与调光旋钮**：
  - `Texture Type`：`Spherical`（经纬球，最通用）/ `Hemispherical`（半球）/ `Mirror Ball` / `Angular`；`Flip Horizontally` 匹配不同软件/渲染器的水平镜像坐标。
  - `Hue`（0°–360°）与 `Saturation`（百分比，仅调贴图饱和度，不影响灯光 `Color` 乘色）。
  - **`Gamma`（核心阴影软硬调节钮）**：提高 `Gamma` 会拉大 HDRI 贴图动态对比度 → **太阳高光相对更刺眼、阴影显著变硬**；降低 `Gamma` 压平对比度 → **阴影变得柔和漫散**。调整 `Gamma` 后反向微调 `Exposure (EV)` 补偿整体亮度即可。
- **`Background` 开关**：关闭即可在输出中保留透明 Alpha 背景，同时 100% 维持完整环境照明与反射。
- **多 Dome Light 叠加与 `Environment Shader` 互斥要点**：
  - **严格互斥覆盖**：只要场景中存在生效的 `Dome Light`，它就会**直接覆盖全局或材质上的 `Environment Shader`**！仅在全场景不用 Dome Light、或 Dome 设 `Include` 且至少含一个对象时，材质节点里的 Environment Node 才能单独生效——条件极为苛刻。
  - **现代分层方案**：场景中可同时放置多盏 `Dome Light`，它们以 **`Add`（相加）模式**叠加；强烈建议直接用**多盏 Dome Light + `Contribution Scale` 分工**（如主 Dome 负责漫反射/GI，副 Dome 专控金属高光反射）搭配 `Project > Include/Exclude` 实现局部环境定制，彻底替代古老的材质 Environment Node。

<a name="s-6900f3e33"></a>

### 2. Photometric IES Light（光度学灯）
- 加载真实灯具厂家的 `.ies` 光域网数据后，通过 `Intensity` / `Exposure` 缩放整体光强，支持 `Color` / `Temperature` 染色。
- **必须校准物理单位尺度**：务必检查 `Render Settings > System > Units > Photometric Units to Meter Scale`（**厘米工程设为 `100`，米制工程设为 `1`**）并搭配真实相机曝光，否则极易出现全屏死白或几乎无光的尺度错误。

<a name="s-eff1f4a90"></a>

### 3. Portal Light（门户灯）
- **摆放与方向要点**：将矩形门户灯**紧贴并完全封堵**室内窗口/门洞开口，且**本地正 Z 轴（`+Z`）必须严格朝向室内**！Portal Light 仅沿 `+Z` 向室内定向导入外部环境光，并主动吸收阻挡穿窗而出的漫反射 GI 射线——等效于**免费赠送一次极低噪点的 Brute-Force GI 反弹，最高可节省 4× GI 射线预算**。
- **色彩双参数区分**：
  - `Tint Color`：仅给投射进入室内的环境光线染色；
  - `Transparency`：控制从相机、反射或折射直接透过窗户看到门户灯平面本身时的透明度与颜色（`(1,1,1)` 完全透明，`(0,0,0)` 纯黑阻挡）。
- **环境源与适用边界**：默认采样 `Globals > Default Environment` 中的 RS Environment Shader，亦可在 `Custom Environment` 指定独立环境覆盖，支持 `Spread` 控束。**现代建议**：仅在**极封闭室内 + 小窗洞**且依赖纯天光/HDRI 进光时放置；开放大空间乱放 Portal 不仅几乎无提速，还极易因摆放遮挡破坏正常光线流通。

<a name="s-8af2bb11d"></a>

### 4. Physical Sun（物理太阳）
- **天空模型选择**：默认选用 **`PRG Clear Sky`**（现代真实大气物理光谱模型，日出日落色域与辐射度极为逼真）；旧版 `Legacy` 模型仅用于兼容老工程（注意：`Ozone` 臭氧参数仅在 `Legacy` 下有效）。建议直接通过 `RS Sun & Sky Rig` 一键创建太阳与天空联动。
- **过曝急救开关**：真实太阳的物理辐射度极高，若未在 RS Camera 中配置真实摄影曝光（ISO / Shutter / f-Stop）会导致画面瞬间爆白——快速出图或非物理曝光流程请务必勾选 **`Non-Physical Intensity`（非物理强度）**。
- **核心艺术调参**：
  - `Sun Disk Scale`：放大太阳视圆盘尺寸 → 直接软化日光投影边缘；
  - `Turbidity`（大气浊度）：`2.0` 为澄澈晴朗蓝天，数值越大空气尘埃雾霾越厚重、画面偏暖橙且远景能见度降低；
  - `Red-Blue Shift`（负偏冷蓝 / 正偏暖红）、`Saturation`、`Tint`；
  - **`Horizon Height`（虚拟地平线高度）**：在不改动太阳实体倾角与投影方向的前提下，虚拟升降地平线高度，**纯艺术化微调日出/日落的天空色温与霞光氛围**！

---

<a name="s-99a5c3aa9"></a>

## 三、Detail 高级控制、10 大 Contribution Scale 依赖链与灯光链接

<a name="s-a565522ff"></a>

### 1. 阴影控制、`Matte Shadow Illuminator` 与 `Affected by Refraction`
- **阴影三核心**：`Cast Shadows`（投射阴影总开关）、`Transparency`（`0` = 纯黑实影，`1` = 完全透明无影）、`Softness`（仅 Point / Spot / Infinite / IES 有效，软化阴影半影边缘）。
- **`Matte Shadow Illuminator`（遮罩阴影照明器）**：仅 Area / Point / Spot / Infinite / IES 支持（Dome / Portal / Physical Sun 不可用）。勾选后，该灯光**自动停止向 Matte 遮罩物体投射 Matte 阴影**，转而作为虚拟补光去直接照亮开启了 `Affected by Matte Lights` 的遮罩地面（三联动规则详见第六节配方 ④）。
- **`Affected by Refraction`（受折射弯曲影响，仅 Area & Dome）**：
  - `Never`（传统模式）：光线穿透玻璃不发生折射弯曲，速度最快、噪点极低；
  - `Auto`（默认智能）：玻璃光滑时弯曲，玻璃粗糙时平滑回退以保住多重重要性采样（MIS）；
  - `Always`（强制弯曲）：**高危慎用！** 无论玻璃多粗糙都强行追踪折射弯曲，这会**强制禁用 MIS 导致粗糙玻璃产生海量极难清理的噪点，并使该灯光的 Light/Shadow Linking 失效！**

<a name="s-45eb0a609"></a>

### 2. 10 大 Contribution Scale 依赖链全表
所有通道默认均为 **`1.0`**（物理精确），可设为 **`0`** 彻底关停，或 **`> 1.0`** 做艺术化定向加强：

| 贡献通道 | 精确控制目标 | 强依赖链与高频踩坑警告 |
| :--- | :--- | :--- |
| **`Diffuse`**（漫射） | 物体基础漫反射直接着色 | ** 核心上游开关：设为 `0` 会同步彻底掐断该灯光的全部 GI 间接光贡献！** |
| **`Reflection`**（反射） | 光源在材质表面产生的直接镜面高光 | 设为 `0` **仅隐藏灯光自身的高光反光**，物体依然正常反射场景中的其他物体与环境！ |
| **`Transmission`**（透射） | 透过透明/折射材质直接看到该光源的强度 | ** 常见误区**：设为 `0` 并不会让玻璃发黑不透，仅抑制“透过玻璃直视这盏灯本体”的亮度！ |
| **`Single Scattering`**（单次散射） | 透射材质内部薄体积介质的单次散射感 | 驱动 `RS Standard Material` Transmission 下的悬浮颗粒散射（详见 [Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)） |
| **`Multiple Scattering`**（多重散射 / SSS） | 材质次表面散射强度 | 皮肤、玉石、蜡烛、牛奶等半透明材质内部透光贡献 |
| **`Global Illumination (GI)`** | 该灯光引发的二次及以上间接光反弹强度 | **硬性前提：上游 `Diffuse` 必须 `> 0`**（因间接反弹建立在首次漫反射基础之上）；下方另配 `GI Max Trace Depth` 可逐灯限制该灯的最大 GI 反弹次数 |
| **`Volume`**（体积） | 照亮 VDB / RS Volume 与 `RS Environment` 全局雾的强度 | ** 默认常为 `0`！想要在 `RS Environment` 中拉出丁达尔体积光束，必须手动将目标灯光的 `Volume` 拉到 `> 0`（如 `1.0`）！** |
| **`Toon Diffuse / Refl / Rim`** | 卡通着色器漫射 / 高光 / 边缘轮廓光强度 | 注意：`Toon Rim` **仅支持 Point / Spot / Infinite 三种灯型** |

<a name="s-ae07b00aa"></a>

### 3. 灯光与阴影链接（`Project` 选项卡）
- 在灯光 `Project` 选项卡选择 `Mode = Include`（仅包含）或 `Exclude`（排除），将目标对象拖入 `Objects` 列表。
- 列表中每个对象右侧配 **3 个独立开关**：① 接收直接照明（Diffuse/Specular）、② 接收阴影（Shadow Linking）、③ 级联生效于全部子层级对象。
- **架构厘清**：这是标准的 **Light / Shadow Linking**，**绝对不会**触发 OptiX 硬件光追的 `trace-set` 性能告警（真正触发告警的是第五节中的 `RS Object Tag > Exclusion`）。

---

<a name="s-7209cc405"></a>

## 四、RS Environment 全局体积散射、雾物理模型与 Backplate 5 方案

**看图**　同一场景中缩小发光面，会让体积阴影边界更清晰。全局均匀雾用 Environment，局部烟雾用体积对象和着色器。

| 全局雾 | 矩形区域灯 | 较小的发光面 |
| :---: | :---: | :---: |
| ![全局雾](../media/4e77b265c9ca93.png) | ![矩形区域灯](../media/780d0db721f66f.png) | ![较小的发光面](../media/568bbaccbc193d.png) |

> [!IMPORTANT]
> **第一步：彻底分清极易混淆的“环境三兄弟”**
> 1. **`Dome Light`**：基于 HDRI/纯色的无限远球形光源（主导环境照明、反射与可选背景）。
> 2. **`Environment Shader`（环境着色器）**：挂载于 `Globals > Default Environment` 或 Portal Light 上的背景/反射材质球（**一旦场景中存在 Dome Light 会被覆盖**）。
> 3. **`RS Environment`（环境对象）**：专门管**全局均匀介质的体积光束（Volumetric Scattering）与距离雾/高度雾（Fog）**。*(若需制作局部漂浮云团、爆炸烟雾，请改用 `RS Volume` 对象加载 VDB + `RS Volume Shader`。)*

<a name="s-6ea897175"></a>

### 1. Beer-Lambert 物理消光模型彻底理清 `Scattering × Attenuation × Fog Emission`
当光线穿过 `RS Environment` 均匀介质行进距离 $d$ 时，严格遵循 **Beer-Lambert 指数消光定律**——透射率 $T(d)$ 随介质消光系数 $\sigma_t$（由参数 `Attenuation` 控制）指数衰减，而雾自发光按 $(1 - T(d))$ 权重逐步显露：

$$T(d) = e^{-\sigma_t d}, \qquad L_{\text{fog}}(d) = \left(1 - e^{-\sigma_t d}\right) \cdot L_{\text{emission}}$$

由此可一次性推导出全部现象，**彻底“体积散射与雾不能并存”的错误认知**：
- **体积散射（`Scattering` + `Tint`）**：**必须有灯光照射（且灯光 `Contribution > Volume > 0`）才能看见！** `Scattering` 控制体积光束亮度（画面全白时大幅砍低此值），`Tint` 控散射光色调（**完全不影响 Fog 色**）。
- **全局雾（`Fog > Emission`）**：**物理本质是介质自发光，完全独立于灯光**（即便删光所有灯光依然可见），沿视线按 $(1 - e^{-\sigma_t d})$ 叠加显示。
- **`Attenuation`（消光衰减系数，`0 ~ 10`）的三大物理区间**：
  1. **`Attenuation = 0`（$\sigma_t = 0$）**：透射率恒为 $T(d) \equiv 1 \Rightarrow 1 - T(d) \equiv 0$ → **`Fog Emission` 彻底不可见**，有限灯光形成的体积光束无限延伸不随介质衰减；
  2. **`Attenuation > 0`（$\sigma_t > 0$）**：**近处由有限距离灯光照亮呈现体积散射（`Tint`），随着视线距离拉远，灯光既受平方反比衰减又被介质指数吸收，远处自然平滑过渡为 `Fog Emission` 雾色**——两者完美共存！
  3. ** 无限远光源（Dome / Physical Sun / Infinite）的二值归零效应**：因为无限远光源位于 $d \to \infty$，只要 `Attenuation` 为任意非零正数（哪怕 `0.0001`），穿透率瞬间归零：
     $$\lim_{d \to \infty} e^{-\sigma_t d} = 0 \qquad (\forall\, \sigma_t > 0)$$
     **直接导致太阳光/穹顶光被介质 100% 吸收变黑、无法产生任何体积散射！** 若想让无限远太阳光打出丁达尔体积光，**`Attenuation` 必须严格设为 `0`**（或关闭无限光的 Volume 贡献，改用高处远距离强聚光灯/窄 `Spread` 区域光模拟穿透介质的有限距离阳光束）。

<a name="s-cfd9c5362"></a>

### 2. RS Environment 全参数速查表

| 参数组 | 参数名称 | 实战控制效果与避坑建议 |
| :--- | :--- | :--- |
| **General** | `Enabled` / `Tint` / `Scattering` / `Attenuation` | 遵循上方 Beer-Lambert 定律；全局惨白过曝时第一时间压低 `Scattering`。 |
| **General** | **`Phase`（相位 / 各向异性，`-1 ~ +1`）** | 控制光线在介质微粒上的散射方向分布：<br>• **`0`**：各向同性均匀漫散射；<br>• **`> 0`（常用 `0.5 ~ 0.9`）**：**前向散射**，逆光对着相机方向激射出极富电影感的锐利丁达尔神光柱（体积光最常用）；<br>• **`< 0`**：后向散射，顺光背向相机时更显著。*(现代 3.5.05+ 改进算法在 ±0.95 极值下依然稳定无爆噪。)* |
| **Fog** | `Emission` / **`Apply Camera Exposure Compensation`** | 雾介质自发光颜色；**强烈建议勾选相机曝光补偿**，避免开启物理摄影曝光后被迫填入天文数字 RGB 亮度值。 |
| **Fog（高度雾）** | `Height` / `Horizon Blur` / `Use Transform` / `Ground Point` & `Ground Normal` | `Height = 0` 为全空间均匀雾；`> 0` 激活高度雾层。大场景地平线出现硬切线时调高 **`Horizon Blur`** 柔化过渡。勾选 `Use Transform` 可直接在视口位移/旋转 `RS Environment` 对象控制雾面高度与倾角；不勾选则手动输入地平面起点与法线（例如将 `Ground Normal` 设为 `(0, 0, 1)` 可在场景中垂直立起一面**“雾墙”**）。 |
| **Ray Contribution** | `Camera` / `Reflection` / `GI` / `Environment Fog` | 分别缩放相机主射线、反射射线、GI 射线及射向无穷远空背景光线的雾/散射浓度。**`GI` 默认为 `0`（关闭）**——开启后体积光束会反过来照亮周边物体产生二次漫反射，但计算极其昂贵且在高 `Phase` 值下极易爆出严重噪点，慎开！ |
| **Alpha 替换** | **`Replace Alpha`** | 默认开启（将环境背景 Alpha 替换为 1），防止黑色背景上带半透明边缘的体积光在预乘合成时产生黑边光环；**仅在需要输出纯透明底后期直接叠加体积光层时关闭**。 |

<a name="s-23c9e4c6e"></a>

### 3. Backplate（实拍背景板）5 种现代实现方案对照

| 方案 | 推荐优先级 | 现代适用场景与实战要点 |
| :--- | :---: | :--- |
| **1. `RS Camera > Background`** | ★★★★★ **现代首选标准** | 新版 Redshift 官方常用选择的直出背板入口，直接在 `RS Camera` 对象的 `Background` 选项卡挂载实拍底图，自动匹配画幅与 OCIO 色彩管理。 |
| **2. `AOV Background`（后期合成）** | ★★★★★ **商业影视流程首选** | 渲染关闭背景直接输出带透明 Alpha 的 Multi-Part EXR，在 Nuke / AE 中自由叠加实拍底板与调色，避免曝光和色彩空间锁死（详见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)）。 |
| **3. `Environment Shader`** | ★★★ | 仅在完全不使用 Dome Light 时，于全局环境材质球内分别指定背景图与反射环境图。 |
| **4. `Camera Map Shader`** | ★★★ | 需要将实拍照片精准投影到 3D 代理几何体（地面/墙面 Matte 物体）上，让 CG 物体获取真实视角反射倒影与 GI 溢色时使用。 |
| **5. ~~`Dome Light > Add Graph` 旧 Backplate~~** | ❌ **已废弃** | 旧版 Dome Light 面板内的 Backplate 入口已正式退役并全面迁移至新版 `RS Camera`。 |

---

<a name="s-e636f549a"></a>

## 五、RS Object Tag 全模块精解（Visibility / Geometry / Motion Blur / Object ID / Exclusion）

> [!IMPORTANT]
> **层级继承要点**
> `RS Object Tag` 上任意选项卡（`Visibility` / `Matte` / `Geometry` / `Motion Blur` / `Object ID`）一旦勾选 **`Override`**，其规则将自动向下级联作用于**当前宿主对象及其全部子对象**！

<a name="s-9814aa25a"></a>

### 1. 六大核心选项卡功能总览

| 选项卡 | 核心能力 | 高频生产应用 |
| :--- | :--- | :--- |
| **Visibility（可见性）** | 逐射线类型精细控制对象的可见/投射/接收权限 | 隐形反光板/遮光旗、剔除穿帮反射、**`Force Brute-Force GI` 救树叶**、开启物理焦散投射 |
| **Matte（遮罩合成）** | 将物体转化为实拍合成遮罩（切洞 + 捕获阴影/反射/折射/GI） | 实拍地面 Shadow Catcher、湿润路面倒影捕获、实拍前景遮挡物抠像 |
| **Exclusion（Trace Sets）** | 逐承载物体的反射/折射排除或包含清单 | 仅从特定一块镜子或车漆反射中剔除某个穿帮物体（留意 OptiX 告警） |
| **Geometry（细分与置换）** | 渲染期自适应曲面细分（Tessellation）与真位移（Displacement） | 高精微表面真置换、按屏幕像素近密远疏省显存、Auto Bump 补足细节 |
| **Motion Blur（运动模糊）** | 逐物体覆写变换/变形运动模糊开关、步数与自定义速度通道 | 覆盖流体/粒子/变拓扑网格速度场（现代 Alembic/布料/体积已自动读取） |
| **Object ID / Particles / Curves** | 分配整数 `Object ID`；控制粒子渲染形态与样条渲染粗细 | Puzzle Matte RGB 选区、样条直接渲毛发/电线、粒子转球体/代理实例 |

<a name="s-3968d73b3"></a>

### 2. `Visibility`（可见性）逐项控制矩阵
必须先勾选选项卡顶部的 **`Override`** 才会生效：

| 分组 | 参数（英 / 中） | 精确物理含义与高频实战用法 |
| :--- | :--- | :--- |
| **General** | **`Primary Ray Visible`**（主光线可见） | 控制对象对**主相机**是否可见。**关闭此项 + 保留 Secondary 开启 = 物体彻底隐身，但仍投射阴影、出现在镜子反射/玻璃折射中并向场景提供 GI 溢色**（影棚隐形反光板、遮光旗必备）。 |
| | **`Secondary Ray Visible`**（次级光线可见） | 对全部次级光线（反射/折射/GI）的总开关。关闭它 = 相机直接看得见且照常投射阴影，但镜子与玻璃里看不见它、也不产生 GI 间接反弹。 |
| | `Casts Shadows` / `Receives Shadows` | 是否向其他物体投射阴影 / 是否接收其他物体投下的阴影。 |
| | `Self Shadows` | 是否对自己表面投射自阴影（关闭后仍正常向地面等外部物体投影，常用于消除复杂镂空结构或风格化角色的死黑自阴影）。 |
| | `Casts AO` | 是否向周边物体投射环境光遮蔽（AO）。 |
| **Reflection & Refraction** | `Visible in Reflections` vs `Casts Reflections` | **双向完全独立！** 前者控“**别人镜子里能不能看见我**”；后者控“**我自己表面发不发射反射光线**”（若自身材质本无反射则无效果）。 |
| | `Visible in Refractions` vs `Casts Refractions` | **双向完全独立！** 前者控“**透过别人玻璃能不能看见我**”；后者控“**我自己作为玻璃发不发射折射光线**”。 |
| **Global Illumination** | `Visible to GI` / `Receives GI` | 我是否把自身受光反弹给周围物体 / 我是否接收来自 GI（含 BF / IC / IPC / 焦散）的全部间接光。 |
| | **`Force Brute-Force GI`** | ** 树叶与毛发救命开关！** 当全局 Primary GI 选用了 Irradiance Cache 时，给**树木枝叶、草坪、毛发、高频镂空网**勾选此项，强制引擎仅对这些密集碎面走 Brute-Force 计算，彻底杜绝 IC 爆点爆显存与叶片闪烁（详见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)）。 |
| | `Visible to / Casts / Receives Caustic Photons` | 控制焦散光子是否看见此物 / **是否由此物体折射反射产生焦散（默认关闭，做物理焦散必勾）** / 是否接收别处汇聚打来的焦散光斑。 |

<a name="s-71826d69d"></a>

### 3. `Geometry`（细分与置换）、`Motion Blur` 与 `Object ID` 速查
- **Tessellation（渲染期曲面细分）**：勾选 `Override` → `Enabled`。
  - `Screen Space Adaptive`（默认开）：按屏幕像素距离自适应加密（近密远疏，节省海量显存）；
  - `Minimum Edge Length`：细分目标最小边长（默认 `4` 像素；特写高精微置换压至 `1 ~ 2` 像素）；
  - `Maximum Subdivisions`：最大细分级别硬上限（默认 `6`，防止意外撑爆显存）；
  - `Smooth Subdivision`：开启执行 Catmull-Clark 平滑细分，关闭则保持原始硬棱角仅加面。
- **Displacement（渲染期真置换）**：
  - **硬前提：必须先开启 `Tessellation` 提供足够细密顶点**，否则置换缺乏几何支撑呈锯齿块状！
  - **`Maximum Displacement`（最大置换范围边界）**：引擎为几何体预留的包围盒外扩世界距离。**若该值小于材质 Displacement Node 的 Scale，凸起尖峰会被硬生生削平截断！** 出现平顶削切第一时间拉大此项。
  - `Displacement Scale`：物体级置换幅度乘数；**`Auto Bump Mapping`（强烈推荐保持开启）**：将低于当前细分网格分辨率的超精细高频纹理自动转为 Bump 凹凸补偿，既省显存又保极限锐度！
- **Motion Blur & Object ID**：
  - 可逐物体开关或覆写变换/变形运动模糊（`Transformation / Deformation Blur`），或为自定义变拓扑流体指定速度通道（注：Redshift 3.5.10+ 默认开启 `System > Legacy > Automatic Velocity Sources`，原生 Alembic / C4D 布料 / 体积已自动读取速度场）。
- **Object ID & Render Booleans（2027.1+）**：
  - `Object ID` 填入整数编号（如 `1, 2, 3`），与 AOV Manager 中的 **Puzzle Matte（Object ID 模式）** 绑定，一次性输出 RGB 三色精准抗锯齿抠像遮罩（详见 [AOV多通道、灯光组、Cryptomatte与EXR合成管线](07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)）。
  - **Render Booleans（渲染期布尔剖切，Redshift 2027.1+）**：支持在渲染阶段非破坏性生成剖面与切开视图，无需在 DCC 或 CAD 中复制或破坏原始网格。

<a name="s-0423992dc"></a>

### 4. `Exclusion`（Trace Sets 追踪集）与 OptiX 硬件光追性能告警真相
- **挂载对象与作用**：挂在**承载反射或折射的主体物体 A** 上（如一面镜子、汽车金属车漆、玻璃窗），用来将列表中的对象 B/C 从物体 A 的反射或折射画面中精准**排除（Exclude）或仅包含（Include）**。
- **列表 3 图标含义**（从左到右）：① 控制**折射（Refraction）**、② 控制**反射（Reflection）**、③ 激活/关闭**子层级递归**（勾选后列表对象的全部子物体同步生效）。

> [!WARNING]
> **常见概念误读：`Warning: Scene uses trace-set technology - OptiX RT performance might suffer`**
> 许多资料将该控制台警告误判为“灯光做了 `Project > Exclude/Include` 排除”。**事实完全不同！**
> - **真正触发者**：场景中任意 `RS Object Tag` 使用了 **`Exclusion`（即底层 Trace Sets 追踪集技术）**，且同时开启了 `Globals > Hardware Ray-Tracing`。
> - **底层原因**：OptiX 硬件 RT 核心在遍历 BVH 加速结构时，遇到逐射线、逐物体的 Trace Sets 动态过滤逻辑会产生额外分支开销，导致硬件光追加速比略有下降。
> - **处理策略**：它**不是渲染错误，完全不会引起任何画面异常**。如果只是想让某穿帮物体在**所有**镜面里消失，优先用 `Visibility > Visible in Reflections = Off` 替代以保持满分硬件光追性能；如果确需**只针对某一块镜子**局部排除，直接忽略该警告照常渲染即可。

---

<a name="s-c8350dbc1"></a>

## 六、Matte Options 实拍合成全解与 4 大参数参考

**看图**　让接收面融入底片时，先比较物体可见性与 Matte 的差别。再单独看 Alpha，确认投影和倒影能按预期叠到背景。

| 普通表面 | 启用 Matte | 调整物体可见性 |
| :---: | :---: | :---: |
| ![普通表面](../media/7853952124142c.png) | ![启用 Matte](../media/b4f29c70c9bee1.png) | ![调整物体可见性](../media/0391f4765efd35.png) |

**看图**　检查接收面边缘时，把渲染结果分别叠在黑底和白底上。边缘发灰先核对 Alpha 的预乘方式。

| Alpha 0 | Alpha 0.5 | Alpha 1 |
| :---: | :---: | :---: |
| ![Alpha 0](../media/8c1a4519cbfb79.png) | ![Alpha 0.5](../media/4e3f9a8c0d3eb7.png) | ![Alpha 1](../media/9550531e5f2933.png) |

**看图**　阴影在 Beauty 中出现，并不表示 Alpha 已经包含它。单独查看接收面与 Alpha，再交给合成端检查边缘。

| 关闭阴影 | 启用阴影 | 阴影影响 Alpha |
| :---: | :---: | :---: |
| ![关闭阴影](../media/2f7f1e8000be2e.png) | ![启用阴影](../media/80c77458472777.png) | ![阴影影响 Alpha](../media/92e8926d4413d7.png) |

> [!IMPORTANT]
> **全面取代旧材质球 + 三条底层要点**
> 现代 Redshift 已正式废弃旧版 `Matte Shadow Catcher` 材质球，所有实拍 CG 合成统一由 **`RS Object Tag > Matte`** 驱动。使用前必须吃透三条底层要点：
> 1. **`Matte` vs 关 `Visibility` 的本质分野**：关闭 `Primary Ray Visible` 是让物体彻底隐形，**露出藏在它后面的其他 CG 物体**；而开启 `Matte` 是在该物体所在屏幕区域**原地切开一个洞直接透出背景，并按 `Matte Alpha` 裁切输出 Alpha 通道**——因此 `Matte` 既能做实拍地面，更能做**实拍前景遮挡物（如路灯柱、真实桌面边缘），精准把走到柱子背后的 CG 角色遮挡抠除！**
> 2. **底层材质决定一切捕获能力**：Matte 对象能够捕获多少反射、折射或漫反射 GI，**100% 取决于该代理几何体当前挂载的实际材质！** 若地面材质本身关闭了反射，哪怕 `Reflection Scale = 1.0` 也绝无任何倒影；反之，底层 `RS Standard Material` 上的**粗糙度贴图、凹凸法线、真置换甚至车漆金属片**都会 100% 真实作用在捕获的实拍反射上！
> 3. **体积限制**：Matte 的 `Show Background`、三大 Scale 捕获、`Affected by Matte Lights` 及 `Shadow` 全部**不支持光线步进体积（VDB / Ray-Marched Volumes）**。

<a name="s-dae234337"></a>

### 1. Matte 实拍合成光线与三联动链路图

```mermaid
flowchart LR
    CG["CG 角色 / 车辆 / 自发光体"] --> Geo["实拍代理几何体 (挂真实 Standard Material)<br/>+ RS Object Tag → Matte (Override + Enable)"]
    L1["常规主光 / 环境光"] -->|"投射 CG 阴影"| Geo
    L2["CG 虚拟补光 (如车灯)<br/>勾 Matte Shadow Illuminator<br/>(自动停止投射 Matte 阴影)"] -->|"直接照亮实拍地面"| Geo

    Geo --> Sec{"Apply to Secondary Rays<br/>是否开启?"}
    Sec -->|"是 (实拍必开)"| SecOK["CG 物体反射/GI 看到真实背景<br/>消除代理地面颜色穿帮"]
    Sec -->|"否 (默认易踩坑)"| SecBug["CG 球体反射里穿帮露出<br/>代理地面灰模颜色"]

    Geo --> Catch["底层材质通道捕获"]
    Catch --> Sh["Shadow → Enable + Affects Alpha<br/>硬前提: Matte Alpha > 0 (设为 1.0)"]
    Catch --> Rf["Reflection / Refraction Scale > 0<br/>捕获湿滑路面真实粗糙/凹凸倒影"]
    Catch --> Df["Diffuse Scale > 0<br/>捕获 CG 溢色 + 接收 Matte Lights"]

    Sh --> Comp["带精准阴影与反射的 RGBA / EXR<br/>无缝叠加实拍底板 (Nuke / AE)"]
    Rf --> Comp
    Df --> Comp
```

<a name="s-57fa308ec"></a>

### 2. Matte 与 Shadow 全参数速查表

| 参数组 | 参数（英 / 中） | 默认值 | 实战作用与高危避坑提示 |
| :--- | :--- | :---: | :--- |
| **Matte** | `Override` & `Enable` | Off | 开启遮罩覆盖，对象原地切洞显现背景。 |
| | `Show Background` | **On** | 在遮罩区域显示全局环境/背板；关闭则该区输出纯黑（保留挖洞与阴影/反射提取）。 |
| | **`Apply to Secondary Rays`** | **Off** | **实拍合成头号暗坑！** 默认关闭时仅影响主相机光线，导致 **CG 金属/玻璃球的反射或 GI 里依然穿帮照出灰白代理地面**！做实拍合成几乎必勾此项，让次级光线看到的也是背景/背板。 |
| | **`Alpha`** | **`1.0`** | 遮罩自身输出的 Alpha 透明度。纯前景实拍遮挡抠像（如路灯柱遮角色）可设为 **`0`** 彻底挖空 Alpha；**但做 Shadow Catcher 导出阴影 Alpha 时必须保持 `> 0`（如 `1.0`）！** |
| | `Include in Puzzle Mattes` | Off | 默认遮罩对象不进入 Puzzle Matte AOV；后期需单独提取地面/遮挡物选区时勾选。 |
| | `Reflection Scale` | `0.0` | 控制底层材质**反射分量**的叠加捕获强度（湿滑路面、玻璃桌面倒影设 `0.2 ~ 1.0`）。 |
| | `Refraction Scale` | `0.0` | 控制底层材质**折射分量**的叠加捕获强度。 |
| | `Diffuse Scale` | `0.0` | 控制底层材质**漫反射与 GI 溢色**（如 CG 霓虹灯/火焰投向实拍墙面的彩色反弹光）的捕获强度。 |
| | **`Affected by Matte Lights`** | Off | 允许该遮罩表面接收勾选了 `Matte Shadow Illuminator` 的 CG 虚拟灯直接照明（见下方配方 ④）。 |
| **Shadow** | `Enable` | Off | 开启 **Shadow Catcher（阴影捕捉器）** 功能。 |
| | `Receive Shadows from Mattes` | **On** | 遮罩物体之间是否互相投影（例如实拍柱子遮罩投影到实拍地面遮罩上；无需互投时关闭）。 |
| | **`Affects Alpha`** | Off | 将捕获的阴影浓淡直接写入最终图像的 **Alpha 通道**（阴影越实 Alpha 越不透明，无影区全透明，直出透明 PNG/EXR 无缝叠加实拍）。<br>**必踩坑要点：上方 `Matte > Alpha` 必须 `> 0`（保持 `1.0`）此项才有效！一旦把 `Matte > Alpha` 误设成 `0`，勾选 `Affects Alpha` 依然导出全黑全透明通道，阴影彻底消失！** |
| | `Color` | Black | 阴影染色基调（户外晴天实拍可按天光色温微调偏冷蓝）。 |
| | `Transparency` | `0.0` | 控制阴影不透明度（`0` = 实影，`0.5` = 半透，`1.0` = 完全隐形等效关闭阴影捕捉）。 |

<a name="s-3135ddd6b"></a>

### 3. 四大实拍合成参数参考表

| 实战合成需求 | 逐项完整参数配置配方 |
| :--- | :--- |
| **配方 ①：CG 物体 + 透明底阴影直出**（Nuke / AE 叠加任意实拍底板） | 1. 地面代理挂 `RS Object Tag > Matte`：勾选 **`Override`** + **`Enable`**<br>2. **`Show Background` = Off**（或 Dome Light 关闭 `Background`）<br>3. **`Apply to Secondary Rays` = On**<br>4. **`Matte > Alpha = 1.0`**（绝对不可设为 `0`）<br>5. `Shadow` 勾选 **`Enable`** + **`Affects Alpha = On`**（按实拍光比微调 `Transparency` 与 `Color`） |
| **配方 ②：实拍湿滑柏油路 / 抛光桌面捕获 CG 倒影 + 阴影** | 1. 给实拍地面代理赋予含真实粗糙度贴图与凹凸/法线的 **`RS Standard Material`**（确保材质已开启 Reflection）<br>2. Matte 勾选 **`Enable`** + **`Apply to Secondary Rays`** + `Shadow > Enable`<br>3. 将 **`Reflection Scale`** 调至 **`0.3 ~ 1.0`**（捕获的倒影将 100% 遵循地面材质的真实粗糙度、积水斑块与凹凸扭曲） |
| **配方 ③：实拍环境捕获 CG 自发光体彩色 GI 溢色** | 1. 给实拍地面/墙面代理赋予哑光漫反射 `RS Standard Material`<br>2. Matte 勾选 **`Enable`** + **`Apply to Secondary Rays`**<br>3. 将 **`Diffuse Scale`** 调至 **`0.3 ~ 1.0`**（即可精准捕获霓虹灯、全息屏幕或爆炸火焰打在实拍墙地上的彩色 GI 反弹光） |
| **配方 ④：用 CG 虚拟补光直接照亮实拍地面**（如 CG 汽车大灯扫亮真实马路） | **必须同时满足以下三联动条件（缺一不可）**：<br>1. 车灯/虚拟补光 `Details > Contribution` 勾选 **`Matte Shadow Illuminator`** *(勾选后该灯自动停止向 Matte 地面投射 Matte 阴影，专职照亮表面)*<br>2. 实拍地面代理 `RS Object Tag > Matte` 勾选 **`Affected by Matte Lights`**<br>3. 地面代理 Matte 设置 **`Diffuse Scale > 0`**（典型 `0.5 ~ 1.0`） |

---

[← Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md) · [Redshift节点编辑器与StandardMaterial材质全解 →](06-Redshift节点编辑器与StandardMaterial材质全解.md) · [Render 目录](README.md) · [DCC](../README.md)
