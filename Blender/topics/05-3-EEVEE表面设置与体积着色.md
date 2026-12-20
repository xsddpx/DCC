[DCC](../../README.md) · [Blender 目录](../README.md) · [专题](README.md) · [快捷键](../01A-Blender快捷键速查.md)

# EEVEE 表面设置与体积着色

本专题系统梳理 EEVEE 渲染器中的背面剔除、表面透明渲染与透明阴影设置、球形光照探头反射配置，以及体积吸收、体积散射与原理化体积三大体积着色器节点的参数与用法。

[一、EEVEE 背面剔除、表面透明与透明阴影](#s-9dcd2790d) · [二、球形光照探头](#s-6747a9a3d) · [三、体积吸收着色器](#s-56458013f) · [四、体积散射着色器](#s-a15e8b081) · [五、原理化体积着色器](#s-87217e86e)

---

> [!NOTE]
> **排查原则与引擎对照**
> 表面透明、体积密度与环境反射应分项独立排查；节点参数与视口呈现效果需在**同一渲染引擎**下对比验证。

<a name="s-9dcd2790d"></a>
<a name="s-a73bb73b9"></a>

## 一、EEVEE 背面剔除、表面透明与透明阴影

### 1. 背面剔除与面朝向检查

配置透明效果前，先在材质节点树中正确接入 `Alpha` 通道，再在材质设置里决定显示方式。

- **背面剔除（Backface Culling）**：依据三角面法线朝向隐藏背面，可避免内部穿帮并略微节省开销。
- **使用边界**：背面剔除不会为单层面自动补充厚度，也无法替代透明贴图。制作叶片、布片等单面几何体时，务必通过视口叠加层中的 **`面朝向（Face Orientation）`** 检查法线绕序，并同时从正面与背面检查着色表现。

![从正反两侧观察材质与面朝向表现](../../media/c598247c0e6a67.png)

*从正反两侧对比检查材质表面与背面剔除效果*

### 2. 透明渲染方法与透明阴影

在 EEVEE 中，不同透明材质需匹配对应的渲染方法（Render Method）与光线追踪设置（详见官方文档 [EEVEE 材质设置](https://docs.blender.org/manual/en/latest/render/eevee/material_settings.html)）：

| 材质目标 | 推荐设置 | 局限与注意事项 |
| --- | --- | --- |
| **叶片、镂空图案、需完整渲染通道** | 优先使用 **`Dithered`（抖动）**，透明贴图接入 `Principled BSDF` 的 `Alpha` | 通过像素抖动近似半透明，低采样下可见噪点颗粒；需要干脆的硬切边时，建议先在节点中用 `Math (Greater Than)` 或 `ColorRamp` 做阈值二值化 |
| **多层彩色半透明叠加** | 使用 **`Blended`（混合）** | 存在透明绘制排序问题，且与部分渲染通道（Pass）和光线追踪特性不兼容 |
| **玻璃与折射材质** | 调整 `Transmission`、`IOR` 与表面厚度，在适用路径下开启 **`Raytraced Transmission`** | 需留意屏幕外（Off-screen）信息缺失与探头回退效果；**切勿通过调低 `Alpha` 来模拟真实折射** |

> [!TIP]
> 当透明物体（如镂空树叶、玻璃幕墙）在地面投射出不透明的**整块死黑阴影**时，重点检查材质设置中的 **`Transparent Shadows`（透明阴影）** 以及阴影射线的背面剔除选项。

---

<a name="s-6747a9a3d"></a>

## 二、球形光照探头（Light Probe Sphere）

球形光照探头用于预先烘焙捕获局部环境反射，为 EEVEE 的屏幕空间追踪之外的区域提供准确的反射回退（详见官方文档 [Light Probe Sphere](https://docs.blender.org/manual/en/latest/render/eevee/light_probes/sphere.html)）。

**核心配置步骤**：

1. **放置位置与裁切距离**：将探头放在需要捕获环境反射的空间中心，设置合理的**近/远裁切距离（Clipping Start / End）**，避免将近处遮挡物误烘焙进环境图。
2. **影响范围与衰减**：调节影响体积（Influence Radius / Shape）及衰减（Falloff），确保多探头区域之间平滑过渡。
3. **自定义视差校正（Custom Parallax）**：室内场景建议启用自定义视差体积，将其边界近似贴合四周墙壁位置，可显著减轻视角移动时反射画面随之漂移滑动的问题。

![球形光照探头的影响范围与自定义视差边界示意](../../media/a3a81ab1bf2a75.png)

*反射探头的影响范围与视差校正体积示意*

> [!NOTE]
> 光照探头本质上是对周围环境的球面近似，对于物体近距离接触处的精细反射，仍需结合实时屏幕空间追踪结果共同检查。

---

<a name="s-56458013f"></a>

## 三、体积吸收着色器（Volume Absorption）

**体积吸收（Volume Absorption）** 节点用于模拟光线穿过介质内部时被逐渐吸收减弱的物理现象，常用于制作深水、有色液体、厚重彩色玻璃等介质的内部着色效果。

| 体积吸收着色器节点 | 渲染效果示例 |
| :---: | :---: |
| ![体积吸收着色器节点面板](../../media/ad69c4336f3eba.png) | ![体积吸收着色器节点渲染效果示例](../../media/6c4448a3c99e43.png) |

### 接口与连接说明

该节点没有额外的属性面板选项，其输入与输出接口如下：

| 方向 | 接口名称 | 说明 |
| --- | --- | --- |
| 输入 | **颜色（Color）** | 光线穿过体积后保留的透射色调（补色会被吸收） |
| 输入 | **密度（Density）** | 控制光线吸收的强弱，数值越大介质越深邃不透光 |
| 输出 | **体积（Volume）** | 必须连接到 [材质输出（Material Output）](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/material.html) 或 [世界输出（World Output）](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/world.html) 节点的 **`Volume`（体积）** 输入口 |

---

<a name="s-a15e8b081"></a>

## 四、体积散射着色器（Volume Scatter）

**体积散射（Volume Scatter）** 节点用于模拟光线穿过悬浮微粒时向四周散射的现象，典型用途是为场景构建大气雾、丁达尔光束（体积光）；也可以与 [体积吸收（Volume Absorption）](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/volume_absorption.html) 通过 `Add Shader` 组合，制作厚重的云层与烟雾。

| 体积散射着色器节点 | 渲染效果示例 |
| :---: | :---: |
| ![体积散射着色器节点面板](../../media/27ab8d6448c5cb.png) | ![体积散射着色器节点渲染效果示例](../../media/fcadadf354d594.png) |

### 接口与连接说明

| 方向 | 接口名称 | 说明 |
| --- | --- | --- |
| 输入 | **颜色（Color）** | 体积散射光线的颜色 |
| 输入 | **密度（Density）** | 散射微粒的浓度，数值越高雾气越浓 |
| 输入 | **各向异性（Anisotropy）** | 控制光线散射的方向偏好：`0` 为各向同性均匀散射；**负值**偏向后向散射（光朝光源方向折返）；**正值**偏向前向散射（光沿入射方向向前穿透，适合云层逆光银边效果） |
| 输出 | **体积（Volume）** | 必须连接到 [材质输出（Material Output）](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/material.html) 或 [世界输出（World Output）](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/world.html) 节点的 **`Volume`（体积）** 输入口 |

---

<a name="s-87217e86e"></a>

## 五、原理化体积着色器（Principled Volume）

**原理化体积（Principled Volume）** 将体积散射、体积吸收、自发光以及黑体辐射整合到单一物理着色器中，可直接驱动烟雾、爆炸火焰、云团与体积雾的完整渲染，无需手动拼接多个基础体积节点。

| 原理化体积着色器节点 | 渲染效果示例 |
| :---: | :---: |
| ![原理化体积着色器节点面板](../../media/020aaf1f3c08c9.png) | ![原理化体积着色器节点渲染效果示例](../../media/f0762089046404.png) |

### 接口参数全览

| 方向 | 接口名称 | 英文名 | 说明 |
| --- | --- | --- | --- |
| 输入 | **颜色** | `Color` | 体积散射的基础颜色 |
| 输入 | **颜色属性** | `Color Attribute` | 指定驱动体积着色的体积场属性名（烟雾模拟中通常填入 `color`） |
| 输入 | **密度** | `Density` | 体积整体密度倍率 |
| 输入 | **密度属性** | `Density Attribute` | 指定定义密度的体积场（Volume Grid）属性名，默认通常为 `density` |
| 输入 | **各向异性** | `Anisotropy` | 控制散射方向偏好：负值偏向后向散射（朝光源反射），正值偏向前向散射（沿入射方向穿透） |
| 输入 | **吸收颜色** | `Absorption Color` | 控制体积阴影与光线被吸收时的染色倾向 |
| 输入 | **自发光强度** | `Emission Strength` | 体积直接自发光的强度 |
| 输入 | **自发光颜色** | `Emission Color` | 体积自发光的颜色 |
| 输入 | **黑体强度** | `Blackbody Intensity` | 火焰热辐射的黑体发光强度；设为 `1.0` 可获得物理准确的辐射强度 |
| 输入 | **黑体色调** | `Blackbody Tint` | 对黑体辐射产生的火焰颜色进行二次染色微调 |
| 输入 | **温度** | `Temperature` | 黑体辐射温度（单位：开尔文 K），决定火焰色温与辐射亮度（数值越高越炽白） |
| 输入 | **温度属性** | `Temperature Attribute` | 指定定义温度分布的体积场属性名，通常填入 `temperature` |
| 输出 | **体积** | `Volume` | 标准体积着色器输出，接入材质输出或世界输出的 `Volume` 接口 |

返回主章：[UV、材质节点与法线烘焙](../05-UV、材质节点与法线烘焙.md)

---

[Blender 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
