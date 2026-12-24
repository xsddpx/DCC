[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 06 · COP 最新 Copernicus、OpenFX 与图像处理

[COP2 (Legacy) vs Copernicus (20.5 / 21+) 深度对比](#s-c9bfc1366) · [Copernicus 核心数据类型与节点家族](#s-62b2d786f) · [Copernicus 四大核心工作流](#s-4e28d3d61) · [OpenFX 插件接入 Copernicus 规范](#s-bb5efa04e) · [内存实时引用（op:）vs 落盘导出](#s-afe976ee0)

> [!NOTE]
> **本章定位（Houdini 20.5 / 21+ 核心升级）**
> 彻底告别老旧慢速的 CPU `COP2`，全面掌握 **Copernicus（新一代全 GPU 实时图像与纹理引擎）** 的数据类型、节点家族、四大核心工作流（程序化 PBR、SOP 烘焙与 Triplanar、HeightField 双向联动、模拟后处理）、**OpenFX 第三方插件接入规范**以及内置 AI 降噪。

---

<a name="s-c9bfc1366"></a>

## 一、COP2 (Legacy) vs Copernicus (20.5 / 21+) 深度对比

| 维度 | 旧版 COP2 | 新版 Copernicus (20.5 / 21+) |
| :--- | :--- | :--- |
| **底层硬件** | 纯 CPU 运算，4K 极卡 | **全 GPU 实时加速**（OpenCL/Vulkan），4K/8K 毫秒级反馈 |
| **核心定位** | 传统 2D 序列帧合成（类简版 Nuke） | **程序化 PBR 材质生成（对标 Substance Designer）+ 2D SDF/流体 + 3D 联动** |
| **创建节点** | `Cop2 Network` | **`Copernicus Network`**（在 `/img`、SOP 内、`/stage` 均可创建） |
| **数据流模型** | 固定通道平面（`C`/`A`/`Z`） | **Mono / RGB / RGBA / 2D SDF / 2D VDB / Layer / Cable（打包线）** |
| **插件生态** | 仅原生节点 | **原生支持 OpenFX (OFX) 共享库插件** |

---

<a name="s-62b2d786f"></a>

## 二、Copernicus 核心数据类型与节点家族

<a name="s-ee02c393f"></a>

### 1. 五大核心数据类型
1. **Mono（单通道 32-bit 浮点灰度）**：Height、Roughness、Metallic、Mask（支持负值与 HDR）。
2. **RGB / RGBA**：BaseColor/Albedo、切线 Normal、合成成片。
3. **2D SDF（有向距离场）**：像素存储到 2D 轮廓边界的精确距离（内负、边 0、外正），做 2D 布尔（并/交/差）、圆角融合与等高线扩边绝对无锯齿。
4. **2D VDB / Volume**：在 COP 内直接跑 GPU 2D 流体平流、模糊与模拟后处理。
5. **Cable / Layer（多路打包线）**：把整套 PBR 贴图（BaseColor + Normal + Roughness + Metallic + Height + AO）封装进一根线同时传递与预览。

<a name="s-3cbfff181"></a>

### 2. 高频节点速查
- **生成（Generators）**：`Shape`、`Segment`、`Curve`（21+ 强化曲线与复制节点）、`Fractal Noise`、`Worley Noise`、`Tile Pattern`（平铺砖块并输出每块 Random ID 与局部 UV）、`Constant`、`Ramp`。
- **2D SDF 与滤镜**：`SDF Blend`（并/交/差/Smooth Union）、`SDF Reshape`、**`Slope Blur`**（按坡度模糊做风化/磨损剥落神器）、`Warp` / `Directional Warp`、`Levels`、`Histogram Scan`、`Quantize`。
- **PBR 派生与预览**：`Height to Normal`（支持 OpenGL Y+ / DirectX Y-）、`Height to Ambient Occlusion`、`Curvature`（磨损边缘遮罩）、**`Preview Material`**（3D 视口实时预览 PBR 光照）。
- **AI 降噪与 21/22 新增能力**：COP 中可直接调用 **`Intel Denoiser (OIDN)`** 与 **`NVIDIA OptiX Denoiser`** 对渲染序列一键降噪；Houdini 21+ 起新增稀疏 GPU Pyro FX、反应扩散（Reaction-Diffusion），Houdini 22 进一步扩充了百余个程序化做旧节点（铁锈、湿气、渗漏、树皮等）以及交互式视口烘焙（UV 接缝切分与穿插高亮）。

---

<a name="s-4e28d3d61"></a>

## 三、Copernicus 四大核心工作流

<a name="s-451f4d5f6"></a>

### 1. 程序化 PBR 材质生成（替代部分 SD）
`Tile Pattern` / `Noise` 起高度图 → `Slope Blur` + `Warp` 打破规整边缘 → 叠加微颗粒 `Worley Noise` → 分路接 `Height to Normal`、`Height to AO`、`Ramp`(BaseColor/Roughness) → `Preview Material` 实时调试 → **`ROP Image Output`** 批量导 4K PBR 贴图包。

<a name="s-81cc732ac"></a>

### 2. SOP 3D 模型无缝烘焙与三平面投射（Triplanar）
1. COP 内建 **`SOP Import`** 直接指向 `/obj/geo1/OUT_MODEL`，实时栅格化读取模型的 **UV、Position、Normal、Curvature、Occlusion**（改了 SOP 模型，贴图瞬间重烘，零导入导出）。
2. **无 UV 模型神器**：用 **`Triplanar`** 节点把程序化纹理按 X/Y/Z 三轴无缝投射到 3D Position 场上，彻底消除 UV 接缝。

<a name="s-00bb1f933"></a>

### 3. 与 HeightField 地形双向实时联动
- **地形 → 贴图**：`SOP Import` 直接读取 HeightField 的 `height`、`flow`、`sediment`、`mask` 图层，秒出 8K 山体岩石、雪线与水流苔藓贴图。
- **贴图 → 地形**：COP 内用 GPU 实时绘制的 2D SDF 河道、火山口或波纹，在 SOP 里通过 `COP Import` / `HeightField File` 读回直接拉起 3D 山脉。

<a name="s-a0bf7bfed"></a>

### 4. Houdini 21+ 模拟后处理与 EXR 合成
将 Pyro / FLIP / MPM 渲染出的多层 `.exr`（Beauty / Depth / Normal / Cryptomatte）用 `File` 读入 → `Color Correct` / `Glow` / `Chromatic Aberration` / `OIDN Denoise` / `Blend (Over)` → `ROP Image Output` 出片。

---

<a name="s-bb5efa04e"></a>

## 四、OpenFX 插件接入 Copernicus 规范

Houdini 20.5+ 的 Copernicus 支持直接加载第三方 **OpenFX (OFX)** 共享库插件（按 `Tab` 输入 **`OFX`** 即可检索调用，节点运行于 **Texture Space 纹理空间**）：
* **环境变量配置**：
  - Windows：`OFX_PLUGIN_PATH = C:\Program Files\Common Files\OFX\Plugins`
  - macOS (`.zprofile`) / Linux (`.profile`)：`export OFX_PLUGIN_PATH=/usr/OFX/Plugins`
  - 禁用默认插件扫描：设 `HOUDINI_DISABLE_OPENFX_DEFAULT_PATH=1` 并移除 `OFX_PLUGIN_PATH`。
* **已知坑点与 3 大限制**：
  1. **Boris FX Sapphire OCIO 警告**：Houdini 内置 OCIO 版本高于 Sapphire，将 `OCIO` 环境变量指向 Sapphire 兼容配置即可消除。
  2. **不支持项**：① Neat Video 降噪插件；② 需要跨时间访问帧的节点（重定时器、跟踪器、去闪烁器）；③ OpenFX 交互视口句柄（如 Roto 手柄）。

> [!TIP]
> **插件已经安装，Tab 菜单却找不到**
> 在 Copernicus 内搜索 `OFX`，确认启动 Houdini 的进程读到了 `OFX_PLUGIN_PATH`。若要排除第三方插件影响，同时核对自定义路径与 `HOUDINI_DISABLE_OPENFX_DEFAULT_PATH`。旧版文档中依赖前后帧的效果和自定义手柄另有限制。

> [Copernicus 与 OpenFX 插件](topics/06-1-Copernicus与OpenFX插件.md)

---

<a name="s-afe976ee0"></a>

## 五、内存实时引用（`op:`）vs 落盘导出

- **实时引用**：在 `/mat` 贴图路径或 SOP 节点中直接填 `op:/img/copernicus1/OUT_ALBEDO`（免导盘实时刷新；**注意**：Karma XPU 等 GPU 渲染器最终出大图时建议用 `ROP Image Output` 落盘成 `.exr`/`.png` 更稳）。
- **批量导出**：`ROP Image Output` 可同时绑定多路 Layer，静帧不写 `$F4`，序列写 `$HIP/tex/$OS.$F4.exr`。

## 相关专题

- [Copernicus 与 OpenFX 插件](topics/06-1-Copernicus与OpenFX插件.md)

---

[← Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md) · [CHOP通道网络与程序化动画 →](07-CHOP通道网络与程序化动画.md) · [Houdini 目录](README.md) · [DCC](../README.md)
