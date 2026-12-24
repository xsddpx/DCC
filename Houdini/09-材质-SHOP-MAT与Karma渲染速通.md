[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 09 · 材质 (SHOP → MAT)、Karma 渲染与体积光速通

[材质体系演进：SHOP → MAT → MaterialX](#s-195492e92) · [无需手动搭 Solaris：Karma 极简 5 步出图法](#s-ce01f5cc7) · [MaterialX 核心节点对照与关键避坑](#s-c2cd0a86f) · [采样、降噪、运动模糊、AOVs 与灯光着色补漏](#s-4fbdf4d46) · [体积着色、Pyro 一键双材质与 Redshift 魔法粒子规范](#s-e5d6ea7e9)

> [!NOTE]
> **本章定位（精准贴合你的诉求）**
> 1. **SHOP 全面退场**：旧版 `/shop` 已淘汰，现代统一在 **`/mat`（Material Network）** 搭建材质，Karma 核心标准为 **MaterialX（MtlX）**。
> 2. **不用学复杂 Solaris 也能用 Karma**：沿用最熟悉的 `/obj` 建模打灯 + `/mat` 建 MtlX 材质 + `/out` 建 `Karma` ROP，即可直接享用 **Karma XPU（CPU+GPU）** 极速渲染；同时整合 `Pyro Bake Volume` 一键双材质、Redshift 魔法粒子渲染规范、`.mtlx` 外部材质导入与**程序化体积光（Godrays）**配方。
> 3. **进阶 Solaris / USD 完整管线**：涉及 Prim/Schema/Namespace、Scene Graph 7 色图例、LIVRPS 合成弧与 `SOP Import` 避坑，请直达姊妹深度专题 **[Solaris与USD核心工作流](09A-Solaris与USD核心工作流.md)**。

---

<a name="s-195492e92"></a>

## 一、材质体系演进：SHOP → MAT → MaterialX

| 体系/时代 | 所在网络 | 核心材质节点 | 兼容性与现状 |
| :--- | :--- | :--- | :--- |
| **SHOP（已淘汰）** | `/shop` | 旧版 Mantra Surface | 仅兼容老工程 |
| **MAT 过渡/第三方** | `/mat` | `Principled Shader` / Redshift / Octane | `Principled Shader` 仅支持 Mantra 与 **Karma CPU**；RS/Octane 仍在 `/mat` 建材质 |
| **MaterialX（现代主力）** | `/mat`（搜 `MaterialX`） | **`MtlX Standard Surface`** | **Karma CPU & Karma XPU（GPU 混合加速）通用**，跨软件 USD 标准 |

> [!WARNING]
> **渲染后端：Karma CPU vs Karma XPU**
> - **Karma CPU**：支持传统 VEX/Mantra 材质与全光学特性，但纯 CPU 速度较慢。
> - **Karma XPU**：CPU + GPU 混合光追，交互和出图速度极快；**推荐使用 MaterialX；XPU 也支持 USD Preview Surface 和部分 Karma 专用节点。旧版 Mantra `Principled Shader` 不适合作为 XPU 材质。**（[官方兼容说明](https://www.sidefx.com/docs/houdini/solaris/karma_xpu.html)）

---

<a name="s-ce01f5cc7"></a>

## 二、无需手动搭 Solaris：Karma 极简 5 步出图法

这套流程让你停留在熟悉的 `/obj` + `/mat` + `/out` 里，由 Houdini 在后台自动完成 USD 转换：

1. **模型与属性准备（`/obj` → SOP）**：
   - 正常建模型；渲染粒子加 `f@pscale`，渲染曲线加 `f@width`。
   - **检查两项**：
     1. Karma / Solaris **不支持**古老的 `/obj` 层级 `Instance` 节点；SOP 级海量实例化用 **`Copy to Points`（勾 `Pack and Instance`）**，Solaris 级改用 **`SOP Create` + `Instancer` LOP**。
     2. 用属性（`Cd`、`age`）控制材质时，**`Material` 节点之后绝不要删除该控制属性**（渲染器最终解析材质时才读取）。
2. **搭建 MaterialX 材质（`/mat`）与 3 种赋材质本质**：
   - `/mat` 按 `Tab` 搜 **`MaterialX Material`**，进入内部编辑 **`MtlX Standard Surface`**。
   - **3 种赋材质方式的本质与视口坑**：OBJ 级 `Render → Material`（仅赋整物体）、SOP `Material` 节点（支持按 Group 分面赋材质）、VEX 写 `s@shop_materialpath` 底层都是写 `s@shop_materialpath`；**注意 `Material` SOP 的 `material_override` 与 `material_stylesheet` 仅 Mantra 识别，3D 视口只认 `s@shop_materialpath`**。
   - *避坑*：用自定义属性覆盖物理材质库材质球时，**应进入材质球内部修改连线**，不要在 `/mat` 顶层面板硬改，否则渲染出错。
3. **打灯与相机（`/obj`）**：
   - 建 `Camera`（`Sampling` 设焦距、景深 f-stop 与快门时长）、`Light`（Area / Point / Distant）与 `Environment Light`（HDRI / 物理天空）。
4. **创建 Karma ROP（`/out`）**：
   - 进入 `/out` 按 `Tab` 建 **`Karma`** ROP 节点。
   - 关键设置：`Engine = XPU`（有显卡首选）或 `CPU`；`Camera = /obj/cam1`；`Output Picture = $HIP/render/$HIPNAME.$F4.exr`。
5. **视口实时交互与出图**：
   - 3D 视口左上角切 `cam1`，把视口渲染器从 `Houdini GL / Vulkan` 切为 **`Karma`** 即可实时光追预览！
   - 点 `/out/karma1` 上的 **`Render to MPlay`** 或 **`Render to Disk`** 出图。

---

<a name="s-c2cd0a86f"></a>

## 三、MaterialX 核心节点对照与关键避坑

| 以前 Mantra 节点 | 现在 MaterialX (`MtlX`) 节点 | 关键避坑与细节 |
| :--- | :--- | :--- |
| `Principled Shader` | **`MtlX Standard Surface`** | **无凹凸（Bump）接口**！做凹凸必须先用 **`MtlX Height to Normal`** 转法线再接 Normal 口 |
| `Bind`（读 `Cd`） | **`MtlX Geometry Color`** | SOP 的 `@Cd` 进 USD 后自动映射为 `displayColor`，直接用该节点读取 |
| `Bind`（读其他属性） | **`MtlX Geometry Property Value`** | `Geomprop` 填属性名（如 `age`/`pscale`），Signature 必须与属性类型匹配 |
| `Texture` | **`MtlX Image`** / `Tiled Image` | 颜色贴图选 `color3`（sRGB）；粗糙度/高度/法线选 `float`/`vector3`（Raw） |
| `Layer Mix` | **`MtlX Mix`** | 按权重混合颜色或双材质球 |
| `Normal` | **`MtlX Normalmap`** | 接法线贴图后连入 `MtlX Standard Surface` 的 `Normal` 口 |
| `Turbulent Noise` | **`MtlX Fractal 3D`** / `Noise 3D` | 建议接 `rest` 属性防模型变形时纹理滑移 |

<a name="s-bd321a686"></a>

### 两大 MaterialX 渲染失效坑 & 属性传递坑
1. **`Thin Walled`（薄壁透明）**在 **Karma CPU 模式**下失效；**`Thin Film`（薄膜干涉）**在 **金属模式**下失效。
2. **材质读取点云坑**：材质内读取点云只能读硬盘文件，**`op:` 场景路径无效**。
3. **可变属性传递坑**：可变整型 `point` 属性在材质中无效、`prim` 属性有效；可变浮点在普通几何有效，但在 **Packed 几何体**材质中均无效，须改用 `Material Stylesheet`。
4. **外部 `.mtlx` 文件导入 5 步法**：
   - ① 在 Stage 建 **`Sublayer`** 加载 `.mtlx`（**坑：文件框默认隐藏该格式，必须手动输入 `*` 通配符才会显示 `.mtlx`！**）；
   - ② 建 **`Edit Material Network`**，把 Scene Graph Tree 中带材质图标的对象拖入 `Material Path`；
   - ③ 点击 **`Load`** 载入节点网；
   - ④ 双击进入内部，**点亮该材质的 Display Flag**；
   - ⑤ 复制内部材质到目标 `Material Library` 即可正常分配。

> [!TIP]
> **Solaris / Stage 桥接核心要点（完整体系详见 [Solaris与USD核心工作流](09A-Solaris与USD核心工作流.md)）**
> - 极简 Solaris 出图链：`Scene Import` / `SOP Import` → `Material Library` → `Assign Material` → `Light` / `Light Linker` → `Camera` → **`Render Geometry Settings`** → `Karma`。
> - **`Render Geometry Settings` LOP 必知**：OBJ `Geometry → Render` 面板中的细分、运动模糊、可见性、Holdout 等参数**仅对 Mantra 生效**；在 Karma / Solaris 中必须改用 **`Render Geometry Settings` LOP** 逐对象覆写！
> - **`Material Library` 绑定前提**：必须先在 `Material Library` 载入/确认路径生成 Prim 后，下游 `Assign Material` 才能绑定（内置支持 USD Preview / MaterialX / Karma 3 套 Builder）。
> - **实例化替代**：Solaris 不支持 OBJ 级 `Instance`，统一用 **`SOP Create` + `Instancer` LOP**。

> [!TIP]
> **有材质路径，渲染仍是默认灰**
> 先确认 Material Library 生成了材质 Prim，再查几何的绑定目标，最后查着色器输出与渲染器兼容性。高度图接 `MtlX Height to Normal`，切线空间法线贴图用 `MtlX Normalmap`。

> [渲染设置与水下透射光](topics/09-1-渲染设置与水下透射光.md) · [USD 图层、SOP 导入与 MaterialX](topics/09A-1-USD图层、SOP导入与MaterialX.md)

---

<a name="s-4fbdf4d46"></a>

## 四、采样、降噪、运动模糊、AOVs 与灯光着色补漏

**看图**　体积光可先固定相机和曝光，用小块渲染确认光束方向和密度，再提高采样排查噪点。

![渲染预览](../media/3150d4e8f74679.webp)

- **采样、AI 降噪与 Karma 21/22 增强**：测试 `Pixel Samples = 16~32`，出图 `64~128`；开启 **`Intel Open Image Denoise (OIDN)`** 或 **`NVIDIA OptiX`** 降噪。Houdini 21/22 中 Karma XPU 支持 **Gaussian Splats（高斯泼溅）** 原生渲染、MikkT 法线标准、细分网格显存最高节省 50%，且 `husk` 命令行可直接读取 USD 帧范围元数据并支持 `--pass` 定向渲染通道。
- **运动模糊三要素**：① 几何有 `v`/`vel` 属性（拓扑变化物体必用 Velocity Blur）；② `Karma` 勾选 **`Allow Motion Blur`**；③ `Camera → Sampling` 设快门时长（`0.5` = 180° 快门）。*(OBJ 级表达式驱动运动模糊必须用 `$FF` 而非 `$F`；提速可调高 `Motion Factor`)*。
- **AOVs（多层 EXR 输出）**：`Diffuse`、`Specular`、`Emission`、`Volume`、`Z-Depth`、`Normal`、`Position`、`Cryptomatte`（后期无锯齿抠像）。*(注：若仍用 Mantra，大尺寸图不分材质层输出快很多；非 PBR 透明噪点关闭 `Stochastic Transparency`)*。
- **Mantra 灯光与实用着色器补漏**：`Objects`/`Lights` 面板的 Candidate / Force / Exclude 优先级中，**`Solo Light` 覆盖一切排除列表**；`Headlight Creation` 控制无灯时的自动头灯；常用 `Shading Utilities` 节点包括 `Curvature`、`Dirt Mask`、`Normal Falloff`、`Rounded Edge`、`Two Sided`。

---

<a name="s-e5d6ea7e9"></a>

## 五、体积着色、Pyro 一键双材质与 Redshift 魔法粒子规范

<a name="s-0e138831f"></a>

### 1. 经典体积光配方：程序化水下阳光 / 通用 Godrays
这套程序化方案无需昂贵物理焦散与海量体积光采样，适用于**水下阳光、云隙光、树林丁达尔光**：
1. **水面与密度遮罩**：建慢速波动水面（开 `Cusp Attribute` 预览），用 `Attribute Noise Float` 生成 `f@mask`。
2. **光束曲线方向与长度**：将直线 `Copy to Points` 到水面散点；用 `Point Velocity` 给负 Y 初速 + 小尺度 `Curl Noise`（或用光源指向网格的向量）；Wrangle 写 `@N = @v;` 控光束朝向，`@pscale` 控长度。
3. **重采样与密度分布**：高密度 `Resample` 生成 `f@curveu`（0→1 从上到下），Wrangle 设密度：
   ```c
   f@density = chramp("density", f@curveu);
   f@density *= fit01(f@mask, 0.25, 1);
   ```
4. **双通道光栅化与“仅底部柔化”绝招**：用 `Volume Rasterize Attributes` **同时光栅化 `density` 与 `curveu`** → 把 `curveu` 体积作为 Mask 接入 **`VDB Smooth`（Gaussian Blur，4 次迭代）**，瞬间实现顶部锐利光束、底部柔和消散的伪高采样效果！
5. **体积着色**：接 `Pyro Bake Volume`，**取消勾选 Smoke，改用 Fire（Emission Volume）** 表现发光射线，并在 `Bindings` 中将 `density` 同时绑定到火焰强度与颜色。

<a name="s-df206bb7d"></a>

### 2. `Pyro Bake Volume` 一键双材质（CPU vs XPU）
* **`Pyro Bake Volume`**（`Pyro Solver SOP` 的 `Look` 选项卡为其精简版）不仅是视口烟火预览与生成体积 `scatter` 场供 Karma 调用的核心节点，更支持**一键生成双材质链路**：
  - **Karma CPU**：自动生成传统 **`Pyro_Shader`**；
  - **Karma XPU**：**必须使用同步生成的 `XPU_Pyro_Preview_Shader`**（纯 MaterialX 兼容管线）。
* 渲染无烟纯火区域时，务必在 Pyro `Output` 保留 **`Flame Density`** 补底密度，否则渲染器看到 `density = 0` 会直接跳过不渲染火焰（完整 Pyro 渲染与调优详见 **[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)**）。

<a name="s-a56232ec3"></a>

### 3. Redshift 魔法 / 能量粒子渲染标准规范
* **材质与基础属性**：
  - 赋予 **`RS Incandescent`** 自发光材质；
  - 点缩放设极小值（如 `@pscale = 0.001;`），按归一化生命设透明度渐变：`@Alpha = 0.1 * chramp("al", @nage);`；
  - 粒子能量闪烁调制：`float flicker = sin(@Time * chf("freq") + rand(@id) * 6.28);` 乘入亮度或 `@Alpha`。
* **核心必调渲染参数**：将 Redshift 渲染设置的 **`Transparency Trace Depth`（透明追踪深度）拉高至 `100`**！默认追踪深度过低会导致多层半透魔法粒子叠加后直接变成死黑块；同步开启 Motion Blur 与 AI 降噪。
* **解算后粒子防断层线性插值 VEX**（Input 1 接 `TimeShift($F - 1)` 上一帧，按 `@id` 补子帧/拖尾点防高速粒子拉断）：
  ```c
  // Run Over: Points（Input 1 = 上一帧粒子，可配合多路 bias 或 Copy 批量插值补密）
  int prev_pt = findattribval(1, "point", "id", @id);
  if (prev_pt != -1) {
      vector prevP = point(1, "P", prev_pt);
      @P = lerp(prevP, @P, chf("bias"));
  }
  ```

## 相关专题

- [渲染设置与水下透射光](topics/09-1-渲染设置与水下透射光.md)

继续阅读　[PBR 物理光学、BRDF与贴图基础](../Render/01-PBR物理光学、BRDF与贴图基础.md) · [AOV多通道、灯光组、Cryptomatte与EXR合成管线](../Render/07-AOV多通道、LightGroup、Cryptomatte与EXR合成管线.md)

---

[← TOP(PDG)任务自动化与Wedge变体](08-TOP-PDG任务自动化与Wedge变体.md) · [Solaris与USD核心工作流 →](09A-Solaris与USD核心工作流.md) · [Houdini 目录](README.md) · [DCC](../README.md)
