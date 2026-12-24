[DCC](../README.md) · [Render 目录](README.md)

# 09 · Substance 3D Painter 材质绘制与 PBR 贴图管线

[现代开局工程规范（OCIO + UDIM + 法线）与 Texture Set](#s-2aa740072) · [PBR 贴图全景体系：Mesh Maps vs Texture Channels](#s-18e965765) · [粗糙度、微凹凸与明暗亮度的真实物理规律（彻底）](#s-4178fdcba) · [Anchor Points（锚点）核心机制与三大杀手级工作流](#s-f84809f1e) · [跨引擎导出预设与着色器精准接入总表](#s-e7c6c403f) · [体系衔接导航](#s-02d087771)

> [!NOTE]
> **本章定位**
> 1. **2026 现代开局标准**：一步到位打通 **原生 OCIO (`ACEScg` / `ACES 1.3~2.0`) + UV Tile (`UDIM`) + 目标引擎法线格式（`OpenGL` vs `DirectX`）**、**OpenPBR** 早期兼容、`Skew Baking`（防倾斜烘焙）/ `Auto-Rebaking`（自动重烘）/ `Hard-Surface` 自动展 UV 等 2026 新工作流，以及 `Texture Set` 多着色器机制，彻底甩掉旧版 sRGB 视图与单象限局限。
> 2. **清晰厘清贴图体系与物理明暗真相**：严格区分 **Mesh Maps（7 张烘焙驱动图）** 与 **Texture Channels（PBR 输出通道）**；“增加粗糙度一律变暗”的错误认知与“法线产生真实阴影”误解。
> 3. **吃透 SP 最核心高阶武器 —— Anchor Points（锚点）**：图文拆解图层栈自下而上求值法则与三大杀手级实战工作流，**红牌修正资料将 `Micro Height` 与 `Micro Normal` 中英文完全写反的致命坑**。
> 4. **五引擎精准导出对接**：给出 **Redshift / Octane / Blender / Houdini Karma (MaterialX) / UE5** 全对照导出预设与接入防呆 Checklist。
> 5. **上下游衔接**：底层 PBR/法线公式见 **[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**；色彩管理对接见 **[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**；目标渲染器落地见 **[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)** 与 **[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**。

---

<a name="s-2aa740072"></a>

## 一、现代开局工程规范（OCIO + UDIM + 法线）与 Texture Set

<a name="s-a7ecc8164"></a>

### 1. 新建工程（`Ctrl + N`）四大必查要点

在导入 FBX / OBJ / USD 模型前，以下 4 项设置决定了整个项目是否会后期返工：

| 新建工程关键项 | 2024–2026 现代生产推荐设置 | 核心避坑原因 |
| :--- | :--- | :--- |
| **Template（模板）** | `PBR - Metallic Roughness (allegorithmic)` 或带 ACES 模板（可后续在 Shader Settings 单独替换） | 决定默认生成的 PBR 通道栈与视口 Shader 类型 |
| **Normal Map Format（法线格式）** | **去 C4D / Redshift / Octane / Blender / Houdini / Maya / Unity** → 务必改为 **`OpenGL (`Y+`)`**；<br>**去 Unreal Engine 5 / 3ds Max** → 保留默认 **`DirectX (`Y-`)`** | SP 默认为 DirectX！若目标引擎是 OpenGL 却忘改（导出时也没转），贴图进渲染器凹凸全反（详见 **[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**） |
| **Color Management（色彩管理）** | 影视 / 高写实商业管线选 **`OpenColorIO`** → 配置选与下游一致的 **`ACES 1.3 / 2.0`**（工作空间即 **`ACEScg`**） | 彻底消灭“SP 视口里调色极准，贴图进了 C4D/RS/Octane ACEScg 却发灰/饱和度爆炸”的色差顽疾（详见 **[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**） |
| **UV Tile Workflow（UDIM）** | 角色、大型英雄道具勾选 **`Use UV Tile workflow` → `Preserve UV Tile layout per material`** | 允许同一个材质球跨多个 UV 象限（`1001, 1002, 1003...`）无缝跨界笔刷绘制，导出自动带 UDIM 编号序列 |

<a name="s-f817485df"></a>

### 2. Texture Set（纹理集）与独立 Shader 实例机制
- **映射要点**：模型在 C4D / Blender / Maya / Houdini 中赋予了几个**材质球（Material ID）**，导入 SP 后就会自动生成几个独立的 **`Texture Set`**。
- **独立着色器与扩展通道**：每个 `Texture Set` 都可以单独指定专属的 Shader 实例并按需增删通道。
  - **典型实战（马灯/车灯案例）**：金属外壳保留默认 `pbr-metal-rough`；玻璃灯罩对应的 Texture Set 在 `Shader Settings` 中点击 `Create New Shader Instance` 并切换为 **`pbr-metal-rough-with-alpha-blending`**，同时在 `Texture Set Settings > Channels` 点 **`+`** 添加 **`Opacity`** 通道（做车漆再加 `Coat`、做皮肤加 `Scattering`），即可同视口实时预览半透明玻璃并独立导出专属贴图！

---

<a name="s-18e965765"></a>

## 二、PBR 贴图全景体系：Mesh Maps vs Texture Channels

**看图**　用材质预览分离光照与基础色。金属工作流中，金属区域的 Base Color 主要控制有色反射，不能把漫反射输出直接回填为基础色。

| Albedo | Diffuse |
| :---: | :---: |
| ![Albedo](../media/db1aaebe2c65e7.jpg) | ![Diffuse](../media/28db46e146f11f.jpg) |

使用 SP 必须从根本上区分**两大绝不能混为一谈的贴图阵营**：

```mermaid
flowchart LR
    MODEL["高模 / 低模资产<br/>(FBX / USD + 规范UV/UDIM)"] --> BAKE["Baking Mode<br/>烘焙 7 张 Mesh Maps"]
    BAKE --> MM["阵营一：Mesh Maps 辅助驱动图<br/>(Normal / WS-Normal / ID / AO<br/>Curvature / Position / Thickness)"]
    MM -->|"驱动边缘磨损、缝隙积灰、顶部淋雨"| LAYER["图层栈 Layer Stack<br/>Smart Mask / Generator<br/>+ 手绘层 & Anchor Points"]
    LAYER --> CH["阵营二：Texture Channels PBR通道<br/>(BaseColor / Metallic / Roughness<br/>Height / Normal / Emissive / Opacity)"]
    CH -->|"Export Textures<br/>按目标引擎预设"| EXP["目标渲染器 / 引擎<br/>Redshift / Octane / Blender<br/>Karma MtlX / UE5"]
```

<a name="s-c78e74aac"></a>

### 1. 阵营一：Mesh Maps（7 张烘焙辅助驱动贴图）

Mesh Maps 是供 SP 内部 **Smart Material（智能材质）**、**Smart Mask（智能遮罩）** 与 **Generator（生成器）** 读取的几何数学依据。即便没有高模，也**强烈建议勾选 `Use Low Poly Mesh as High Poly Mesh` 对低模自烘焙**，否则智能遮罩全部失效！

| Mesh Map | 烘焙存储的几何信息 | 在 SP 中的核心驱动作用 | 是否导出给最终渲染器？ |
| :--- | :--- | :--- | :---: |
| **`Normal (Bake)`** | 高模曲面朝向细节（切线空间） | 与手绘 Normal / Height 层合并输出最终法线 | ✅ 合并进最终 Normal 导出 |
| **`World Space Normal`** | 几何表面在世界 XYZ 轴的绝对朝向 | 驱动顶面积雪、顶部落灰、底部受潮的方向性渐变 | ❌ 仅 SP 内部驱动 |
| **`ID`（颜色 ID 图）** | 按高模顶点色 / 材质色烘焙的纯色选区图 | 配合 `Mask with Color Selection` 一秒精准抠出复杂机械部件分色 | ❌ 仅 SP 内部遮罩用 |
| **`Ambient Occlusion (AO)`** | 几何凹陷缝隙处的环境光遮蔽暗区 | 驱动 `Dirt` / 缝隙积垢油泥生成器；也可导出给游戏引擎叠加暗部 | 按需导出（UE5 打包进 ORM） |
| **`Curvature（曲率图）`** | 网格棱角凸起（亮白）与内凹折痕（暗黑） | **`Metal Edge Wear` 边缘掉漆磨白的绝对核心驱动图！** | ❌ 仅 SP 内部驱动 |
| **`Position（位置图）`** | 模型在包围盒 XYZ 空间中的归一化高度渐变 | 驱动地面泥溅、从下往上的渐变氧化/锈蚀 | ❌ 仅 SP 内部驱动 |
| **`Thickness（厚度图）`** | 模型表面到背面网格的射线穿透距离 | 驱动玉石/皮肤/蜡烛的次表面透光（SSS）厚度遮罩 | 仅 SSS 资产按需导出 |

> [!TIP]
> **高模烘焙防黑边与撕裂排坑 3 要点**
> 1. **硬边（Hard Edge）必切 UV Seam**：低模 90° 硬边若未断开 UV，烘焙法线必定出现一条无法消除的生硬黑线。
> 2. **`Match = By Mesh Name`**：复杂拆分部件（如枪械、机械臂）分别按 `_low` 与 `_high` 后缀命名后开启 `By Mesh Name`，彻底杜绝相邻零件互相投射“鬼影投影”。
> 3. **防射穿 / 漏烘**：合理调节 `Max Frontal / Rear Distance` 或导入外扩包裹高模的 **`Cage`（笼体网格）**，并开启 `Antialiasing Subsampling 4x4` 消除斜线锯齿。

<a name="s-125c471fc"></a>

### 2. 阵营二：Texture Channels（PBR 输出通道详解）

| 输出通道 | 数据类型 | 色彩空间 | 物理职责与要点 |
| :--- | :--- | :---: | :--- |
| **`BaseColor`** | RGB 彩色 | `sRGB` / `ACEScg` | 非金属存固有漫反射反照率，金属存镜面反射率 $F_0$（**绝不含手绘光影与方向阴影**；彻底废弃旧网文 `DIFFUSE = SPECULAR + SCATTER` 谬误） |
| **`Metallic`** | 灰度标量 | `Raw` / `Non-Color` | `0` = 电介质，`1` = 导体金属（除半氧化/半覆尘过渡带外，绝大多数区域应为纯黑或纯白） |
| **`Roughness`** | 灰度标量 | `Raw` / `Non-Color` | `0` = 绝对镜面，`1` = 极度粗糙哑光 |
| **`Height`** | 16/32-bit 浮点灰度 | `Raw` / `Non-Color` | 记录表面起伏位移；SP 导出时可自动将 Height 转为细节融合进 `Normal` 图，大起伏特写也可单独导出接 `Displacement` |
| **`Normal`** | RGB 切线向量 | `Raw` / `Non-Color` | ****：法线贴图仅扰动着色法线以影响光照与高光，**绝不会改变真实几何剪影，也不会投射真实的几何自阴影！** |
| **`Emissive`** | RGB 彩色 | `sRGB` / `ACEScg` | 屏幕、仪表盘、指示灯、熔岩等自发光颜色（配合渲染器线性倍率控强度） |
| **`Opacity`** | 灰度标量 | `Raw` / `Non-Color` | 镂空透明或配合透明 Shader 做半透明预览 |
| **`Coat` / `Sheen` / `Scattering`** | 灰度 / RGB | 除颜色外全 `Raw` | 按需手动添加，分别对接渲染器的清漆、织物绒毛与次表面散射通道 |

---

<a name="s-4178fdcba"></a>

## 三、粗糙度、微凹凸与明暗亮度的真实物理规律（彻底）

> [!WARNING]
> **彻底废弃“增加粗糙度一律变暗、降低粗糙度一律变亮”的错误经验！**
> 旧残缺笔记给出“无论金属还是非金属，变粗糙就变暗、变光滑就变亮”的片面结论，在现代物理渲染中经常直接反过来！请按**材质物理类别**准确掌握以下规律：

<a name="s-40e048c59"></a>

### 1. 为什么 SP 新建图层默认 `Roughness = 0.3`？
- SP 默认电介质的 `Specular Level = 0.5`，代入物理换算公式 $F_0 = 0.08 \times \text{SpecularLevel}$ 恰好得到行业标准电介质正入射反射率 **`0.04`（4%）**。
- 若粗糙度为 `0.0`，表面会呈现镜子般锐利的清漆反光；`0.3` 正好对应常见塑料、半光烤漆的自然起始光泽。

<a name="s-0fc6a6f37"></a>

### 2. 粗糙度变化如何真实改变视觉明暗？

| 材质类别 | 调低 Roughness（更光滑 / 抛光 / 浸湿） | 调高 Roughness（更粗糙 / 磨砂 / 干燥） | 底层光学原因 |
| :--- | :--- | :--- | :--- |
| **纯金属（`Metallic = 1`）** | 高光极锐利极亮、非高光角度反射暗环境极黑 → **明暗反差极大** | 高光能量均匀弥散到全半球 → **反差柔和**；旧式单次散射 GGX 会能量丢失发暗，**现代多散射 GGX 总亮度守恒不发黑** | 金属无漫反射，表面亮度 100% 取决于环境光经 NDF 积分后的镜面反射分布 |
| **深色电介质（黑漆、湿柏油、黑橡胶、深色木）** | 4% 无色白高光收敛成极窄高光点，其余大面积角度透出深邃纯净的漫反射底色 → **显得更黑、饱和度更高**（这就是下雨打湿地面变深变黑的物理原理） | 4% 无色白高光被微表面均匀摊开铺满所有视角，叠加在深色底色上 → **反而显得发灰、发白（更亮且饱和度下降）！** | 电介质表层高光是无色光源色，弥散后如同给深色表面盖了一层半透白纱 |

<a name="s-e28b008ad"></a>

### 3. `Height / Normal` 与 `Roughness` 的尺度分工要点
- **肉眼可分辨的宏观/中观结构**（铆钉、焊缝、布料编织纹理、大划痕）→ 放进 **`Height` / `Normal`**。
- **小于单个像素尺度的微观粗糙**（喷砂颗粒、哑光漆面、氧化绒面、指纹油膜）→ 放进 **`Roughness`**。
- **反面陷阱（Specular Aliasing 高光闪烁）**：如果把极细密的高频噪点强塞进 `Bump / Normal`，物体离镜头稍远时微法线跨像素剧烈跳动，动画渲染会出现灾难性的**高频星点闪烁**！正确做法是把微观细节转入 `Roughness`（或在渲染器中依赖 Toksvig / Normal-to-Roughness 滤波）。

---

<a name="s-f84809f1e"></a>

## 四、Anchor Points（锚点）核心机制与三大杀手级工作流

**看图**　两层喷漆共用遮罩时，在下层红漆的模糊效果之前创建锚点。上层蓝漆用填充效果读取锚点，这样下层保留柔边，上层保留硬边。

| 两层喷漆 | 锚点与模糊的顺序 | 填充效果引用 |
| :---: | :---: | :---: |
| ![两层喷漆](../media/2ab62ab8e79d2b.jpg) | ![锚点与模糊的顺序](../media/1f6801dea806a2.jpg) | ![填充效果引用](../media/5565339e1ce5b9.jpg) |

**看图**　在烘焙之后画出的法线不会自动出现在原有曲率图中。为图层添加锚点，在生成器的微细节输入中引用 Micro Normal 或 Micro Height，再检查锈迹是否沿新边缘生成。

| 边缘锈迹层 | 遮罩范围 | 生成器输入 |
| :---: | :---: | :---: |
| ![边缘锈迹层](../media/203a8ea232b0cd.jpg) | ![遮罩范围](../media/8cb42e5e004e07.jpg) | ![生成器输入](../media/b00560051cb6f7.jpg) |

**Anchor Point（锚点）** 是 Substance 3D Painter 从“平面贴图画板”跃升为“程序化非破坏性节点工作流”的灵魂工具。

<a name="s-52c5f6792"></a>

### 1. 底层求值要点：自下而上（Bottom-Up）防循环依赖

```mermaid
flowchart BT
    L1["底层 1：裸金属基材 Base Metal"] --> L2["中层 2：手绘铆钉 / 刻线层<br/>(产生 Height 或 Normal 细节)"]
    L2 --> AP["放置 Anchor Point 锚点<br/>(例如 AP_Detail_Height / AP_Paint_Mask)"]
    AP -.->|"仅允许向上引用!<br/>严禁下方图层反向引用"| L3["顶层 3：锈迹 / 掉漆 Smart Mask<br/>(Fill 或 Micro Details 吸入锚点实时联动)"]
    L2 --> L3
```

> **核心要点**：SP 图层栈严格**自下而上（Bottom-Up）**逐层求值。**引用（读取）锚点的图层或效果，必须严格位于创建（输出）锚点的图层上方**；下方图层无法读取上方锚点，强行拖拽会直接触发循环依赖报错。

---

<a name="s-a2251a4a4"></a>

### 2. 实战工作流一：跨图层非破坏性遮罩同步联动（清/糊双边缘）
- **痛点场景**：底层红漆需要**羽化模糊边缘**的图案遮罩，顶层蓝漆需要**锐利清晰边缘**的同一套图案，修改图案时不想手工同步画两遍。
- **标准操作**：
  1. 在底层红漆层建立黑色遮罩（`Add Black Mask`）→ 添加 `Paint` 或 `Fill` 绘制原始图案。
  2. **在加模糊滤镜之前**，右键该图案层选择 **`Add Anchor Point`**（重命名为 `AP_Logo_Sharp`）。
  3. 在锚点**上方**继续添加 `Filter → Blur`，让红漆获得模糊晕染边缘（因为锚点插在 Blur 之前，它捕获的依然是原始清晰图案）。
  4. 在上方的蓝漆层建黑遮罩 → 添加 **`Add Fill`** → 点开 `Grayscale` 贴图槽 → 切到 **`Anchor Points`** 标签页选中 `AP_Logo_Sharp`。
  5. 可在蓝漆 Fill 层独立调节 `Levels` 或混合模式——从此只要修改底层红漆原始图案，红蓝两层**零成本实时联动更新**！

---

<a name="s-131714ae3"></a>

### 3. 实战工作流二：手绘 Height / Normal 注入 Smart Mask 驱动智能磨损

- **痛点场景**：在低模上直接用手绘笔刷或法线印章画出了铆钉、凹槽、焊缝与硬表面装甲线，但上方叠加的 `Metal Edge Wear`（金属磨边）或 `Dirt`（缝隙积锈）智能遮罩只认初始烘焙的 `Curvature / AO`，对后画的凹凸视而不见！

> [!WARNING]
> **红牌致命：`Micro Height` vs `Micro Normal` 绝不能写反！**

> - 源图层画的是 **高度（Height）** → 开关开 **`Micro Height = True`** → 锚点插进 **`Image Inputs > Micro Height`** → `Referenced Channel` 选 **`Height`**。
> - 源图层画的是 **法线印章（Normal）** → 开关开 **`Micro Normal = True`** → 锚点插进 **`Image Inputs > Micro Normal`** → `Referenced Channel` 选 **`Normal`**。

- **标准操作步骤**：
  1. 在绘制了铆钉 / 刻线 / 焊缝的源图层本体上（若细节是由该层 Mask 驱动高度，也可直接锚在 Mask 顶部），右键添加 **`Add Anchor Point`**（规范命名：`AP_Bolt_Height` 或 `AP_Stamp_Normal`）。
  2. 在上方的锈迹 / 磨损层添加含 `Mask Editor` 或 `Metal Edge Wear` 的 Smart Mask（Generator）。
  3. 展开 Generator 面板最底部的 **`Micro Details`** 折叠区，按源图层类型精确启用开关并连接锚点：
     - **Height 源**：设 `Micro Height = True` → 滚动到下方新出现的 `Image Inputs > Micro Height` 槽选中 `AP_Bolt_Height` → 将槽内 `Referenced Channel` 从默认 `Base Color` 改为 **`Height`**（锚在 Mask 上则保持默认灰阶即可）。
     - **Normal 源**：设 `Micro Normal = True` → 在 `Image Inputs > Micro Normal` 槽选中 `AP_Stamp_Normal` → 将 `Referenced Channel` 改为 **`Normal`**。
  4. 调大 `Micro Detail > Curvature / Height Intensity` 或主面板 `Curvature` 权重——手绘的每一颗铆钉棱角与刻线沟槽立刻自动长出严丝合缝的掉漆磨白与积锈！

---

<a name="s-90a8d452b"></a>

### 4. 实战工作流三：写实金属漆面“剥落翘边 + 厚度亮边”一键联动
影视级旧化金属漆破损，最出彩的细节是破口边缘那圈微微翘起的底漆亮边与高光：
1. **底层**：铺裸金属材质。
2. **中层（油漆层）**：在金属层之上建油漆材质，给正值 **`Height = +0.15`** 做出真实漆面物理厚度；加黑遮罩并用 `Smart Mask` 做出剥落破口。
3. **打锚点**：在油漆层剥落 Mask 的最顶端添加 **`Add Anchor Point`**（命名 `AP_Paint_Chipping`）。
4. **顶层（翘边底漆/磨损亮边层）**：新建一个浅色、略高粗糙度且 `Height` 稍隆起（如 `+0.2`）的底漆/边沿材质层，建黑遮罩并叠放**两个 Fill 层**都引用 `AP_Paint_Chipping`：
   - **下方 Fill**：叠加轻微 `Filter → Blur` + `Levels` 提亮扩边（把破口轮廓往外微扩一圈）；
   - **上方 Fill**：混合模式改为 **`Subtract`（相减）**，扣掉原始油漆破口内部区域。
5. **结果**：立刻在所有漆面剥落边界上自动抠出一圈精准贴合的细微翘边底漆与厚度高光——且随时修改中层剥落遮罩，翘边全自动实时跟随！

---

<a name="s-e7c6c403f"></a>

## 五、跨引擎导出预设与着色器精准接入总表

<a name="s-ce6d45b3e"></a>

### 1. 五大主流渲染器 / 引擎导出与接入全对照

| 目标渲染器 / 引擎 | SP Export Preset | BaseColor / Emissive 格式与空间 | Normal 输出槽 | 数据贴图（Rough/Metal/Height/AO） | 目标引擎着色器精准接入要点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **C4D + Redshift (`ACEScg`)** | `Redshift` / 自定义 ACEScg | 16-bit EXR (`ACEScg`) 或 16-bit PNG (`sRGB`) | **`Normal_OpenGL`**（16-bit PNG/EXR） | 16-bit PNG / EXR（RS 内设 **`Raw`**） | 接入 `RS Standard Material` / `OpenPBR`；Normal 经 **`RS Bump Map`（Input Type = `Tangent-Space Normal`）**；Height 做真实凹凸接 `RS Displacement`（物体需挂 RS Object Tag 开启 Tessellation & Displacement，详见 **[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)**） |
| **C4D + Octane (`ACEScg`)** | `Octane` / 自定义 Universal | 16-bit EXR (`ACEScg`) 或 16-bit PNG (`sRGB`) | **`Normal_OpenGL`**（16-bit PNG/EXR） | 16-bit PNG / EXR（OC 内设 **`Non-color data`**） | 接入 **`Universal Material`** 或 `Standard Surface`；`Normal` 直连 Normal 口；微起伏 Height 连 Bump，大起伏用 16/32-bit EXR 进 `Texture Displacement`（详见 **[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**） |
| **Blender (Cycles / AgX)** | `PBR Metallic Roughness` | 8/16-bit PNG（`sRGB`）或 EXR | **`Normal_OpenGL`**（16-bit PNG） | 8/16-bit PNG（Blender 内设 **`Non-Color`**） | 选中 `Principled BSDF` 用 Node Wrangler `Ctrl + Shift + T` 一键批导自动连线；Normal 必经 **`Normal Map`** 节点；Height 经 **`Displacement`** 连入 Material Output |
| **Houdini Karma / Solaris (`MaterialX`)** | 自定义 `MaterialX` / `OpenPBR` | 16-bit EXR (`ACEScg`) 或 PNG (`sRGB`) | **`Normal_OpenGL`**（16-bit EXR/PNG） | 16-bit EXR / PNG（`MtlX Image` 签名选 **`float` / `vector3`**，`Raw`） | 接入 **`MtlX Standard Surface`**（**核心避坑**：它无独立 Bump 接口，Height 做微凹凸必须先经 **`MtlX Height to Normal`** 转法线！Normal 经 `MtlX Normalmap`）；UDIM 贴图路径用 **`<UDIM>`** 占位符（如 `asset_BaseColor.<UDIM>.exr`） |
| **Unreal Engine 5** | `Unreal Engine 4/5 (Packed)` | 8-bit PNG / TGA（`sRGB`） | **`Normal_DirectX`**（注意是 DirectX） | **ORM 通道打包图**（`R = AO`, `G = Roughness`, `B = Metallic`） | 导入 UE5 后双击 ORM 贴图**务必取消勾选 `sRGB`**（压缩设 `Masks`），法线压缩设 `Normalmap`；R/G/B 通道分别接入材质的 AO / Roughness / Metallic 口 |

<a name="s-acba30f22"></a>

### 2. 导出前 5 秒防翻车终极 Checklist
1. **核对法线坐标系**：进 C4D / RS / OC / Blender / Houdini 检查输出模板映射的是不是 **`Normal_OpenGL`**；进 UE5 检查是不是 **`Normal_DirectX`**。
2. **位深**　大幅位移优先用 16 位或 32 位浮点数据。法线贴图按目标引擎和压缩格式测试，若出现色带先提高源位深，避免 JPEG 伪影。
3. **核对扩边（Padding）**：`Padding` 推荐设 **`Dilation infinite`**（或 `Dilation + default background color` 至少 `16–32 px`），彻底杜绝渲染器 Mipmap 降采样时 UV 缝隙渗出黑边！
4. **核对 OCIO 与命名规范**：确认输出文件名包含标准通道后缀（如 `_BaseColor`、`_Roughness`、`_Metallic`、`_Normal`、`_Height`），以触发下游渲染器的 **OCIO File Rules** 自动识别色彩空间。
5. **核对 UDIM 序列完整性**：多象限工程导出后检查 `1001, 1002...` 编号是否连续无缺失。

---

<a name="s-02d087771"></a>

## 六、体系衔接导航

- 返回知识体系地图：**[总览与快速复习手册](00-总览与快速复习手册.md)**
- PBR 物理光学、两大流程互转与法线底层：**[PBR 物理光学、BRDF与贴图基础](01-PBR物理光学、BRDF与贴图基础.md)**
- OCIO / ACEScg 全链路与软件配置：**[色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)**
- Redshift 材质节点与置换配置：**[Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)**
- Octane Universal Material 与多通道工作流：**[Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md)**

参数文档　[Substance 3D Painter](https://helpx.adobe.com/substance-3d-painter/home.html)

---

[← Octane渲染管线与C4D工作流](08-Octane渲染管线与C4D工作流.md) · [Render 目录](README.md) · [DCC](../README.md)
