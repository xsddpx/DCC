[DCC](../README.md) · [Render 目录](README.md)

# 07 · AOV 多通道、Light Group、Cryptomatte 与 EXR 合成管线

[AOV 输出架构：Multi-Pass vs Direct Output](#s-03779c64b) · [Beauty 完整数学重建公式（必须在线性 / ACEScg 空间）](#s-edadae999) · [Integrated AOVs 核心分类速查表](#s-d14ffb0bb) · [Light Group AOVs：后期无损调光管线](#s-175d1ea92) · [Custom AOVs：自定义通道双路径](#s-30fa8a704) · [Cryptomatte 生产规范与保命铁律](#s-00a1bdb20) · [OpenEXR 工程决策矩阵与完整后期合成管线](#s-30285bce8) · [C4D / AE / Nuke 合成实战 10 大避坑清单](#s-b905da5cd) · [拓展专题：Matte Painting（数字绘景与 2.5D 相机投射）视效合成管线](#s-fe2c37c4e)

> [!NOTE]
> **本章定位**
> 1. **完整 Beauty 数学闭环**：厘清 Redshift 独有的 `Specular Lighting` vs `Reflections` 划分，给出在线性/ACEScg 空间严格等价还原的 **Standard** 与 **Raw + Filter** 全套重建公式（含 `Translucency`、`SSS Raw`、`Volume Fog` 先乘后加、Shadows 调影与 `Main - Beauty` 提取 Post FX）。
> 2. **多通道工程武器库**：整合 **Integrated AOVs** 全分类字典、**Light Group AOVs** 后期无损调光（补全 `Volume Lighting` 兼容性与 `Remainder` 模式）、**Custom AOVs** 内建/外置双路径、**Cryptomatte 4 条要点** 与 **OpenEXR 完整工程决策矩阵**（16/32-bit 位深、压缩选型、Multi-Part、Deep EXR、Metadata）。
> 3. **避坑与视效拓展**：沉淀 C4D / AE / Nuke 合成 **10 大避坑清单**，并在文末精炼融入 **Matte Painting（2.5D 相机投射数字绘景）** 现代视效合成流程。
> - **前置与关联**：OCIO / ACEScg 线性色彩与 AE 原生 OCIO 配置见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)；统一采样与噪点治理见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)；GI 与灯光/体积雾设置见 [Redshift全局光照(GI)与闪烁治理](04-Redshift全局光照-GI与闪烁治理.md)、[Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)；材质层与 Custom AOV 节点见 [Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md)。

---

<a name="s-03779c64b"></a>

## 一、AOV 输出架构：Multi-Pass vs Direct Output

**看图**　需要按深度重新遮挡时，先确认合成软件支持 Deep EXR。普通 Z 通道每像素的单一深度不能表达多个半透明采样层。

| AOV 面板 | Deep 输出 |
| :---: | :---: |
| ![AOV 面板](../media/2b0e38744ce711.png) | ![Deep 输出](../media/ea4f04beeb3d66.png) |

> [!TIP]
> **C4D 效率快捷键**
> 在 Cinema 4D 顶部工具栏**长按“渲染设置”图标**，即可定位 **`Redshift AOV Manager`**，无需层层点开渲染设置树。

Redshift 在 Cinema 4D 中提供两条截然不同的多通道落地路径，专业后期合成强烈推荐 **`Redshift Direct Output`**：

| 对比维度 | C4D Multi-Pass Output | Redshift Direct Output（专业合成首选） |
| :--- | :--- | :--- |
| **Picture Viewer 预览** | ✅ 支持（渲染完成后可在图片查看器直接切层） | ❌ 不在 Picture Viewer 显示（仅在 Redshift RenderView 实时预览） |
| **逐通道独立格式 / 位深 / 压缩** | ❌ 不支持（所有通道强制共用 C4D Save 同一套参数） | ✅ **完全独立控制**（如 Beauty 用 16-bit DWAA，Cryptomatte / Depth 单独 32-bit ZIP） |
| **Cryptomatte & Deep EXR** | **极易踩坑 / 受限**（C4D 统一 16-bit 或色彩转换会直接毁坏 32-bit 哈希；Deep EXR 完全不支持） | ✅ **原生完整支持**（Deep EXR 强制要求走 Direct Output） |
| **Team Render 联机渲染** | ✅ 自动回收打包至主机 | 须手动将输出路径设为局域网共享路径（UNC / SMB） |
| **C4D Post FX & `.aec` 工程** | ✅ 支持（兼容 Save Compositing Project） | ❌ 不支持 C4D 原生 Post FX |
| **OCIO 色彩管线纯净度** | 易受 C4D Save 色彩转换选项干扰 | ✅ 与 Houdini / Maya Redshift 100% 统一，纯净线性直出 |

> [!WARNING]
> **四条血泪实操要点（务必牢记）**
> 1. **不需要 AOV 时如何彻底关干净**：必须直接取消勾选 C4D 渲染设置中的 **`Save > Multi-Pass Image`**！如果只在 AOV Manager 里把所有通道设为 `Disabled`，C4D 依然会写出一个只有表皮、不含通道数据的**空壳 EXR** 浪费磁盘与时间。
> 2. **Direct Output 附带效应**：只要任意一个 AOV 开启了 Direct Output，Redshift 都会自动附带输出一份独立的 `Beauty` EXR。
> 3. **Progressive 渐进渲染也支持出通道**：并非只有 Bucket 模式才能出 AOV，渐进渲染同样支持输出 `Beauty`、`Main`、`DiffuseFilter`、`DiffuseLightingRaw`、`Custom` 等常用通道。
> 4. **`Main` vs `Beauty` 无损分离辉光（Post FX）**：`Main` 通道**强制包含 Redshift Post FX**（Bloom / Flare / Streak），而 `Beauty` 通道可在设置中取消包含 Post FX。同时输出两者并在后期做线性减法，即可无损拆出独立辉光层自由调强弱与着色：

> $$\text{PostFX} = \text{Main} - \text{Beauty}_{\text{no PostFX}}$$

---

<a name="s-edadae999"></a>

## 二、Beauty 完整数学重建公式（必须在线性 / ACEScg 空间）

**看图**　用线性浮点图层做加法。先检查直接漫反射和反射，再补 GI、折射、自发光等启用的分量。下面两张分量图单独相加还不能还原 Beauty。

| Beauty | Diffuse Lighting | Reflections |
| :---: | :---: | :---: |
| ![Beauty](../media/d669fad89ab941.jpg) | ![Diffuse Lighting](../media/ee36ed2fcbb6b0.jpg) | ![Reflections](../media/1ae2510b45af33.jpg) |

> [!IMPORTANT]
> **Redshift 头号命名避坑：`Specular Lighting` vs `Reflections`**
> 与 Arnold / Octane 等渲染器不同，Redshift 将镜面反射严格切分为两个**互补且不可替代**的通道：
> - **`Specular Lighting`** = **仅包含灯光（Lights）产生的直接高光反射**（不含环境贴图、不含物体间互相反射）；
> - **`Reflections`** = **仅包含场景几何体与 Environment / Dome 环境的反射**（不含灯光直接高光）。

> 因此做任何 Beauty 重建时，**`Specular Lighting` 与 `Reflections` 必须同时输出并相加，缺一不可！**（`Standard Material` 的 Coat 清漆层同样会按来源分别汇入这两者。）

<a name="s-d166adc38"></a>

### 2.1 Standard（标准非 Raw）重建公式

适用于常规后期微调灯光/反射/折射强弱，所有光照通道已预先乘过材质反照率：

$$\begin{aligned}
\text{Beauty} &= \Big(\text{Diffuse Lighting} + \text{Global Illumination} + \text{Specular Lighting} + \text{Reflections} \\
&\quad + \text{Refractions} + \text{Subsurface Scatter} + \text{Emission} + \text{Background} + \text{Caustics}\Big) \\
&\quad \times \text{Volume Fog Tint} + \text{Volume Fog Emission} + \text{Volume Lighting}
\end{aligned}$$

*(若场景中未启用全局体积雾，则 $\text{Volume Fog Tint} = 1$ 且后两项为 $0$，公式简化为全部 `Plus / Add` 相加。)*

<a name="s-65eb69da2"></a>

### 2.2 Raw + Filter 精细拆解重建公式

适用于需要在后期**无损修改材质固有色（Filter）**或**单独对纯光照（Raw）去噪/调色**的高级精修管线：

$$\begin{aligned}
\text{Surface}_{\text{raw}} &= \text{Diffuse Filter} \times (\text{Diffuse Lighting Raw} + \text{GI Raw} + \text{SSS Raw} + \text{Caustics Raw}) \\
&\quad + \text{Translucency Filter} \times (\text{Translucency Lighting Raw} + \text{Translucency GI Raw}) \\
&\quad + \text{Reflections Filter} \times \text{Reflections Raw} \\
&\quad + \text{Refractions Filter} \times \text{Refractions Raw} \\
&\quad + \text{Specular Lighting} + \text{Emission} + \text{Background} \\[6pt]
\text{Beauty} &= \text{Surface}_{\text{raw}} \times \text{Volume Fog Tint} + \text{Volume Fog Emission} + \text{Volume Lighting}
\end{aligned}$$

<a name="s-ed576cdd8"></a>

### 2.3 Shadows 后期无损软化 / 压暗阴影公式

`Shadows` 是一个 **Raw 阴影遮罩通道**（仅标出物体投射阴影区域为白，不含背光面自阴影）。利用下式可在**保留地面纹理材质细节**的前提下自由冲淡或压深投影：

$$\text{Diffuse}_{\text{adjusted}} = \text{Diffuse Lighting} + k \cdot (\text{Shadows} \times \text{Diffuse Filter})$$

- 当 $k > 0$ 时提亮/冲淡投射阴影；当 $k < 0$ 时压深投射阴影。

<a name="s-6428d9036"></a>

### 2.4 Beauty 重建合成逻辑流图

```mermaid
flowchart LR
    subgraph STD["路径 A：Standard 标准光照层"]
        S1["Diffuse Lighting<br/>(已含 Translucency)"]
        S2["Global Illumination"]
        S3["Subsurface Scatter"]
        S4["Caustics"]
        S5["Reflections + Refractions"]
        S6["Specular Lighting<br/>+ Emission + Background"]
        S1 & S2 & S3 & S4 & S5 & S6 --> S_ADD(("Plus (+)"))
    end

    subgraph RAW["路径 B：Raw + Filter 精修拆分层"]
        R1["Diffuse Lighting Raw + GI Raw<br/>+ SSS Raw + Caustics Raw"] --> M1(["Multiply (×)<br/>Diffuse Filter"])
        R2["Translucency Lighting Raw<br/>+ Translucency GI Raw"] --> M2(["Multiply (×)<br/>Translucency Filter"])
        R3["Reflections Raw"] --> M3(["Multiply (×)<br/>Reflections Filter"])
        R4["Refractions Raw"] --> M4(["Multiply (×)<br/>Refractions Filter"])
        R5["Specular Lighting<br/>+ Emission + Background"]
        M1 & M2 & M3 & M4 & R5 --> R_ADD(("Plus (+)"))
    end

    S_ADD --> SURF["Surface 表面合成结果"]
    R_ADD --> SURF
    SURF --> VF_MUL(["1. 先 Multiply (×)<br/>Volume Fog Tint"])
    VF_MUL --> VF_ADD(["2. 再 Plus (+)<br/>Volume Fog Emission<br/>+ Volume Lighting"])
    VF_ADD --> BEAUTY["完整线性 Beauty<br/>(严格匹配原图)"]
    BEAUTY -. "可选叠加" .-> PFX["Plus (+) PostFX<br/>(Main - Beauty)"]
```

> [!WARNING]
> **Raw + Filter 合成四大黄金校核点**
> 1. **Raw 流程必补 `Translucency`**：Standard 流程的 `Diffuse Lighting` 已经自动打包了薄壁背光，但 **`Diffuse Lighting Raw` 不含背光**；做 Raw 合成若漏加 `(Translucency Lighting Raw + Translucency GI Raw) × Translucency Filter`，树叶/纸张/窗帘会立刻发黑失透！
> 2. **`SSS Raw` 乘 `Diffuse Filter`**：Redshift 中 `Subsurface Scatter Raw` 没有单独的 SSS Filter，而是乘以 **`Diffuse Filter`**（Standard Material 启用 SSS 时会将次表面反照率写入 `Diffuse Filter` 以闭合公式）。
> 3. **体积雾严守“先乘后加”**：必须先将全部表面层之和 **`× Volume Fog Tint`**（衰减远处物体透过雾气的对比度），再 **`+ Volume Fog Emission + Volume Lighting`**；顺序颠倒会导致雾效过曝发白或彻底失效。
> 4. **抗锯齿黑边光晕（Halo）补偿**：务必保持 `AOV Processing > Adjust Raw AOVs to Fix Halo Artifacts` 为**开启（默认）**。开启后单看 Raw 通道在高对比度轮廓边出现彩色花边并非坏帧，而是数学逆补偿——乘回 `Filter` 后边缘即可严丝合缝贴合原版 Beauty。

---

<a name="s-d14ffb0bb"></a>

## 三、Integrated AOVs 核心分类速查表

**看图**　同一分量可以直接取已着色的通道，或者用 Raw 乘 Filter 重建。两条路径同时相加会重复计算。

| 漫反射 Raw | 漫反射 Filter | 已着色的漫反射 |
| :---: | :---: | :---: |
| ![漫反射 Raw](../media/cbe5717201b664.jpg) | ![漫反射 Filter](../media/70ab178e3bd127.jpg) | ![已着色的漫反射](../media/ee36ed2fcbb6b0.jpg) |

| 类别 | AOV 名称 | 通道内容、技术细节与避坑要点 | 合成算子 |
| :--- | :--- | :--- | :---: |
| **Lighting 光照层**<br/>*(Standard，已乘材质色)* | `Diffuse Lighting` | 灯光直接漫反射 × 材质色（**自动含 Translucency 背光**；不含自发光照明；不适用于 Matte 阴影） | `Plus (+)` |
| | `Global Illumination` | 间接弹跳 GI × 材质色（自发光物体照亮场景的全部贡献归入此层） | `Plus (+)` |
| | `Specular Lighting` | **仅灯光直接镜面高光**（含 Coat 对灯光的反射） | `Plus (+)` |
| | `Reflections` | **仅场景物体与环境反射** × 反射色（含 Coat 对环境的反射） | `Plus (+)` |
| | `Refractions` | 折射透射图像 × 折射色 | `Plus (+)` |
| | `Subsurface Scatter` | 次表面散射最终结果 | `Plus (+)` |
| | `Caustics` | 真实光子焦散贡献 | `Plus (+)` |
| | `Emission` | 表面自发光及相机可见灯光的纯发光颜色 | `Plus (+)` |
| | `Background` | Backplate / Environment / Dome Light 背景 | `Plus (+)` |
| **Volume 体积层** | `Volume Fog Tint` | 全局体积雾的透射衰减（遮挡透过率系数） | **先 `Multiply (×)` 表面总和** |
| | `Volume Lighting` | 全局雾 + VDB 体积对象的灯光散射照明 | **再 `Plus (+)`** |
| | `Volume Fog Emission` | 全局雾 + VDB 体积对象的自发光 | **再 `Plus (+)`** |
| **Shading 拆分层**<br/>*(Raw + Filter)* | `Diffuse Filter` | 纯漫反射反照率 Albedo（因菲涅耳能量守恒，掠射边缘略暗属正常现象） | 乘以下 4 项 Raw |
| | `Diffuse Lighting Raw` | 纯直接漫射光照（**不含 Translucency！**） | `× Diffuse Filter` 后 `+` |
| | `Global Illumination Raw` | 纯间接 GI 光照 | `× Diffuse Filter` 后 `+` |
| | `Subsurface Scatter Raw` | 纯次表面散射光照 | **`× Diffuse Filter`** 后 `+` |
| | `Caustics Raw` | 纯光子焦散光照 | `× Diffuse Filter` 后 `+` |
| | `Reflections Filter` & `Raw` | 反射材质色 与 纯反射环境图像 | `Filter × Raw` 后 `+` |
| | `Refractions Filter` & `Raw` | 折射材质色 与 纯折射图像 *( #7：英文官档曾误笔写成 reflection，实为调整 **refraction** 色彩)* | `Filter × Raw` 后 `+` |
| | `Translucency Filter` & `Lighting Raw` & `GI Raw` | 薄壁背光色、直接背光、间接背光 GI（Raw 流程树叶/纸张必出） | `(Light + GI) × Filter` 后 `+` |
| **Geometry 几何数据层** | `Depth` (`Z`) | 单通道深度（存 R 通道故默认预览发红），世界单位值 `>1` 显白；支持 `Z Normalize` / `Inverted`；过滤选 **`Center Sample` / `Min Depth`** 防后期景深黑边 | 32-bit 后期景深 / Z 雾 |
| | `World Position` (`P`) / `Object Position` | 世界 / 物体空间 XYZ 坐标（支持各轴单位缩放与 Filter 选择） | 32-bit 3D 遮罩 / Relight |
| | `Normals` / `Bump Normals` / `Object Bump Normals` | 几何法线（不含凹凸） / 世界凹凸法线 / 物体空间凹凸法线 | 32-bit 重打光 / 降噪引导 |
| **Utility 辅助数据层** | `Motion Vectors` | RG 双通道 2D 速度矢量；**启用后自动禁用 Beauty 真实 3D 运动模糊**！`[0,1]` 中灰 `0.5` 为静止，`[-1,1]` 或 `Raw` 必须用 EXR 保存负值 | Nuke `VectorBlur` / AE `RSMB` |
| | `Shadows` | 投射阴影 Raw 遮罩（有投影处为白，不含背光面自影） | `Diffuse + k·(Shadows × DiffFilter)` |
| **Matte 抠像层** | `Puzzle Matte` | RGB 三通道各存 1 个 Object ID 或 Material ID；支持抗锯齿 / DOF / MB，勾选 **`Reflect/Refract IDs`** 可穿透玻璃或镜面反射抠像（可建多个） | 轻量 3 色通道快速抠像 |
| | `Cryptomatte` | 自动哈希全场景对象 / 材质 / Object ID / 用户属性生成完美抗锯齿遮罩 | **现代生产万能首选** |
| **已弃用通道** | `Ambient Occlusion` | 仅收集材质节点内已手动连线的 AO（未连处全黑），**已官方弃用** | 改用 **Custom AOV + Default Shader (`AO`)** |

---

<a name="s-175d1ea92"></a>

## 四、Light Group AOVs：后期无损调光管线

**看图**　暂时把某组增益设为零，观察它照亮的区域和间接贡献。避免把全量 Beauty 再和分组 Beauty 相加，未分组的灯要单独检查。

| 主光 | 圆盘与聚光灯 | 环境光 |
| :---: | :---: | :---: |
| ![主光](../media/6e5d5ff8dcd6b0.jpg) | ![圆盘与聚光灯](../media/672cc7fa0da475.jpg) | ![环境光](../media/1db62fe5744bfa.jpg) |

<a name="s-4a21b6b32"></a>

### 4.1 搭建 3 步法与“全局 vs 逐 AOV”策略

通过为灯光打组（如 `key`、`fill`、`rim`、`dome`、`practical`），即可在后期无需重渲，自由调节每组灯的曝光、色温、开关甚至制作灯光闪烁动画：

1. **给灯光贴组标**：在每盏 Redshift 灯光 `Attributes > Light Group > AOV Light Group` 中填入组名（同名灯光自动合并为同一组）。
2. **选择拆分粒度（AOV Manager）**：
   - **极简全局调光流（最省空间，推荐首选）**：仅给 **`Beauty`** AOV 启用 Light Group 拆分，每组灯吐出一张独立子 Beauty。
   - **逐通道精细调光流**：可对全部 **9 个兼容 AOV** 分别启用 Light Group——`Beauty`、`Diffuse Lighting`、`Specular Lighting`、`Reflections`、`Refractions`、`Global Illumination`、`Subsurface Scatter`、`Emission`，以及 **`Volume Lighting`**。
3. **配置 `Global AOV = Remainder`（剩余光兜底模式）**：
   - 在 Light Group 列表中指定需拆分的组（或勾选 `All Light Groups`），并将 **`Global AOV` 设为 `Remainder`**——所有未列入分组的灯光以及不兼容 Light Group 的光照贡献会自动归集进后缀 **`_other`** 通道，严格闭合总能量：

$$\text{Beauty} = \sum_{i=1}^{N} \text{Beauty}_{\text{LG}_i} + \text{Beauty}_{\text{other}}$$

   - *避坑*：若 `Global AOV` 设为 **`All`**，输出的是全灯总和，**绝对不可与各独立 Light Group 再次相加**（会导致双重曝光）。

> [!WARNING]
> **#8 & Light Group 三大硬限制**
> 1. **`Volume Lighting` 完全兼容**：官方文档兼容列表曾漏写 `Volume Lighting`，但实测与后续案例均证实 **`Volume Lighting` 完全支持 Light Group 拆分**（前提是该组灯光在 Volume 标签下开启了 Volume Contribution，详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)）。
> 2. **仅支持纯光线追踪引擎（点云/光子全部掉进 `_other`）**：要让间接光和 SSS 跟随灯光拆分，GI 必须采用 **`Brute Force`**，SSS 必须采用 **`Ray-Traced Diffusion` / `Random Walk`**；任何缓存与光子技术（`Irradiance Cache`、`IPC`、`Photon Map`、`Point-Based SSS` 以及 **`Caustics`**）均无法按灯分离，会自动落入 `_other` 通道。
> 3. **通道限制与 Clamping 求和偏差**：
>    - **不支持**：全部 `Raw`、`Filter`、`Utility`、`Custom`、`Puzzle Matte`、`Shadows` AOV；
>    - **Clamping 亮度偏高**：Main Beauty 是对“所有灯光总和”做 `Max Subsample Intensity` 截断，而 Light Group 是对“每组灯光单独”截断，因此各组相加有时比 Main Beauty 更亮。对策：适当**提高 `Max Subsample Intensity`** 减少截断触发，或在后期做统一高光限幅。

---

<a name="s-30fa8a704"></a>

## 五、Custom AOVs：自定义通道双路径

**看图**　写入自定义 AOV 时，核对节点名与输出列表中的名称。先写一个可预测的常量，验证数据通路，再换成实际遮罩。

| 写入节点 | 通道名称 | 材质接线 |
| :---: | :---: | :---: |
| ![写入节点](../media/568003584e1461.png) | ![通道名称](../media/8a7bbd2020bf25.png) | ![材质接线](../media/ef2df9647d0a0d.png) |

当内置 AOV 无法覆盖需求（如全局 AO、线框 Wireframe、材质曲率 Curvature、粗糙度检查图、局部定制遮罩）时，通过 **Custom AOV** 一次渲染同步直出，无需二次重渲：

| 实现路径 | 搭建方式 | 典型实战场景 |
| :--- | :--- | :--- |
| **路径 A：材质外置 / 全局覆盖** | 在 AOV Manager 新建 Custom AOV → 在其 **`Default Shader` / `Default Material`** 栏指定一个仅含实用节点（如 `RS Ambient Occlusion`、`Wireframe`、`Triplanar`、`Fresnel`）直连 `Output > Surface` 的轻量材质。 | 一键输出**全场景全局 AO**（替代已弃用的内置 AO 通道）、全场景线框图、全场景视角菲涅耳遮罩。 |
| **路径 B：节点树内建 / 逐材质透传** | 在具体材质球与 `Output` 之间串联：<br/>• **`Store Color To AOV`**（存 RGB 彩色/矢量）<br/>• **`Store Scalar To AOV`**（存单值浮点，如曲率/厚度/粗糙度）<br/>• **`Store Integer To AOV`**（存自定义整数 ID）<br/>主着色器接 `Beauty Input`，待输出数据接 `AOV Input`。 | 只提取特定英雄资产的局部磨损遮罩、特定材质自定义 ID、局部特殊纹理通道。 |

> [!TIP]
> **Custom AOV 三条效率技巧与红线禁令**
> 1. **最快建通道捷径**：直接在材质节点编辑器拖入 `Store * To AOV` 节点 → 在端口下拉点击 **`Add New Custom AOV`** 命名，**Redshift AOV Manager 会自动双向同步创建同名通道**，比先去管理器建再回材质选快一倍。
> 2. **Additive 同名累加特性**：同一个 `Store` 节点的多个 `AOV Input`（或 `Store` 与 `Default Shader` 同时）指向同一个 Custom AOV 名称时，通道数值会**自动叠加相加**（例如全局绿 Fresnel + 玻璃红常量 + 蓝 AO 自动合成为多色复合遮罩）。
> 3. **红线禁令**：**Custom AOV 绝不能用来渲染完整表面着色器**（如 `Standard Material`、`Incandescent`、`Car Paint`、SSS 等），仅支持纹理与实用程序着色器（Utility / Texture Shaders）。

---

<a name="s-00a1bdb20"></a>

## 六、Cryptomatte 生产规范与要点

**看图**　彩色 ID 预览用于选取对象。交付时保留原始 EXR 通道及元数据，在合成软件中测试透明边缘和运动模糊。

| Beauty | Cryptomatte 预览 |
| :---: | :---: |
| ![Beauty](../media/610ac976a9d30d.jpg) | ![Cryptomatte 预览](../media/8679a6e1f8e7bf.png) |

Cryptomatte 通过 32-bit 浮点 MurmurHash3 哈希与覆盖率权重存储全场景对象的精准边缘，天生完美支持**抗锯齿、景深（DOF）、运动模糊（Motion Blur）与半透明叠加**，已全面取代传统无抗锯齿 Object ID 流程。

<a name="s-44d9316ea"></a>

### 6.1 四种 ID 分类策略（覆盖 Object / Material / Asset 抠像）

| ID 分类类型 | 对应抠像粒度 | 读取依据 | 最佳实践定位 |
| :--- | :---: | :--- | :--- |
| **`Object Name (Node Name)`** | **Object** | 自动读取场景中每个几何体节点名称 | 最省心通用，单物体精修默认首选 |
| **`Material Name`** | **Material** | 自动读取赋予的材质球名称 | 跨数十个物体一键选中同一种材质（如全场景玻璃/金属） |
| **`RS Object ID`** | **Asset / 层级组** | 读取 `RS Object Tag > Object ID` | **父级 Null 挂载 `RS Object Tag` 会自动继承给所有子物体**，极适合按资产父级打包（详见 [Redshift灯光、体积雾与对象标签与 Matte合成](05-Redshift灯光、体积雾与ObjectTag-Matte合成.md)） |
| **`User Attribute`** | **Asset / 语义组** | 读取 C4D 对象上的自定义用户数据（支持 `String` / `Integer` / `Float`） | **大型项目 Asset 资产分组王者**：如给分散在多处的建筑墙体统一挂字符串属性 `matte = wall`（或按资产名标记），实现跨层级 Asset 级一键抠像 |

- **深度参数 `Cryptomatte Depth`**（默认 `6`）：控制单像素最多记录几层重叠对象的 ID；镜头包含大量重叠玻璃、树叶、景深虚化或剧烈运动模糊时，可提升至 **`8 – 10`**。
- **显存保护机制**：开启 Cryptomatte 且显存吃紧时，Redshift 会自动把 Bucket Size 强制缩减至 `128` 以保证渲染稳定。

<a name="s-d29113536"></a>

### 6.2 现代软件接入与四条要点（ #9）

- **合成端**　用支持 Cryptomatte 的节点或插件读取原始多层 EXR。先检查通道和 manifest，再测试拾取、边缘覆盖、景深与运动模糊。
- 虽然新版 C4D 已支持 Multi-Layer EXR，但 Multi-Pass 管线仍极易因全局 16-bit 设定或色彩空间转换静默毁坏 ID 哈希，因此生产中务必严守以下**四条要点**：

> [!WARNING]
> **Cryptomatte 四条要点（违反任意一条直接废片）**
> 1. **强制 `32-bit Full Float`**：16-bit Half Float 会截断 32-bit 浮点哈希精度，导致吸管选不中物体或边缘花屏！
> 2. ID 通道选用 32 位 FLOAT，优先搭配 ZIP、ZIPS、PIZ 或不压缩。避免会改写这些通道位模式的有损处理，也不要给 ID 做颜色变换。
> 3. **走 `Direct Output` 且关闭一切色彩管理 / Gamma 转换**：严禁对 Cryptomatte 做 sRGB / ACES 色域或视图变换。
> 4. **严禁破坏 EXR Header Metadata**：对象名称与哈希的对照清单（`cryptomatte/*/manifest`）保存在 EXR 文件头中；**切勿用 Photoshop 等非专业软件二次打开另存**，否则文件头被抹空会导致所有名称全部丢失！

---

<a name="s-30285bce8"></a>

## 七、OpenEXR 工程决策矩阵与完整后期合成管线

<a name="s-5a2be6b4d"></a>

### 7.1 位深选型矩阵（16-bit Half Float vs 32-bit Full Float）

| 位深规格 | 数值精度与体积特征 | 推荐承载通道 | 严禁承载通道 |
| :--- | :--- | :--- | :--- |
| **`16-bit Half Float`** | 动态范围 `±65504`（远超人眼与 ACES 极亮高光），体积仅为 32-bit 的一半 | `Beauty`、`Main`、全部 Lighting / GI / Reflections / Refractions / SSS / Emission / Volume、Light Groups、`Puzzle Matte` | `Cryptomatte`、真实世界距离 `Depth (Z)`、`World Position (P)`、Raw `Motion Vectors` |
| **`32-bit Full Float`** | 完整 IEEE 754 单精度浮点，无距离与哈希截断 | **`Cryptomatte`（强制）**、**`Depth (Z)`**、**`World / Object Position (P)`**、**`Normals`**、**`Motion Vectors`**、**`Deep EXR`** | 全套视觉光照通道盲目开 32-bit 会使磁盘与网络 I/O 翻倍，肉眼零收益 |

<a name="s-7b8f02eae"></a>

### 7.2 压缩算法选型矩阵

| 压缩算法 | 有损 / 无损 | 压缩率 | 读取 / 解压速度 | 生产定位与红线 |
| :--- | :---: | :---: | :---: | :--- |
| **`ZIP` (`zip16`)** | 无损 | 高 | 快 | **影视 / CG 综合默认首选**（每 16 扫描线一块），全通道绝对安全 |
| **`ZIPS` (`zip1`)** | 无损 | 中高 | **极快（Nuke 实时回放之王）** | 单扫描线独立压缩，Nuke 随机行读 I/O 性能最强 |
| **`PIZ`** | 无损 | 极高（带噪素材最佳） | 较慢（小波整块解码） | 归档高噪点素材或磁盘吃紧且严禁有损时 |
| **`DWAA` / `DWAB`** | **有损** *(默认 Level 45 肉眼近无损)* | **极高（省 `60%–85%` 体积）** | 较快 | 仅限 **`Beauty` 与纯视觉光照通道**轻量化交付；**严禁用于 `Cryptomatte` / `Depth` / `P` / `Normal` / `Motion`！** |
| **`PXR24` / `B44`** | **有损** *(PXR24 把 32-bit 砍到 24-bit)* | 中 | 快 | 常规合成管线避开（**直接毁掉 `Cryptomatte` 与高精度 `Z`/`P`**） |

<a name="s-64b6442f7"></a>

### 7.3 存储布局、Multi-Part EXR、Deep EXR 与 Metadata

1. **`Scanline` vs `Tiled`**：后期合成（Nuke / AE / Fusion）统一选择 **`Scanline`（扫描线，默认）**；`Tiled`（分块）主要用于渲染器纹理缓存（`.tx` / `.rstexbin`）。
2. **`Multi-Part EXR`（OpenEXR 2.0+） vs 传统 `Multi-Channel EXR`**：
   - 在 Direct Output 中勾选 `Multi-Part EXR` 并将各 AOV 指向同一输出路径，Redshift 会将每个 AOV 作为**独立 Part** 写入单个 `.exr`。
   - **核心优势**：Nuke / Fusion 读取某一通道时**无需解压整帧其余几十个图层**，I/O 提速显著，且支持不同 Part 采用不同位深与压缩。
   - **校验与 AE 兼容**：可用 Houdini `MPlay`、Nuke `LayerContactSheet` 或命令行 `exrheader` 核查图层结构；若使用旧版 AE 或 `EXtractoR` 遇到多 Part 兼容异常，请升级至 **AE 2023+ / 最新 ProEXR**，或将 **Beauty/光照（16-bit）** 与 **Cryptomatte/Data（32-bit）** 拆分为两套独立 EXR 序列输出。
3. **`Deep EXR`（深度合成）**：
   - **痛点解法**：传统 2D EXR 每像素仅存 1 个深度值，当半透明烟雾/体积云、运动模糊或景深虚化的物体在三维空间相互穿插时，2D 遮罩必现黑边与排序穿帮。Deep EXR 允许单像素存储多组深度样本，在 Nuke `DeepMerge` 中实现物理级真穿插。
   - **C4D 启用 3 步硬条件**：① 勾选 **`Multi-Part EXR`**；② 添加 **`Main`** AOV 并开启 **`Direct Output`** + 格式 **`OpenEXR`**；③ 在 `AOV Processing` 勾选 **`Enable Deep Output`**。
   - **核心限制**：启用 Deep Output 后，Redshift **自动禁用其余全部普通 AOV**（仅输出 Beauty / Depth / ObjectID；体积 Deep 需 RS 3.0.32+），生产中应建独立 **Take** 专门渲染 Deep 层。
   - **三种样本合并模式权衡**：
     - **`Z` Mode**：按 `Deep Merge Z Threshold` 合并相近深度样本（默认 `0.01` 体积极巨，单像素可达两百余样本；调至 `0.1+` 可骤降至三十余样本大幅瘦身），**唯一支持不同 Deep EXR 跨物体三维穿插（如烟雾缠绕角色）的模式**。
     - **`ObjectID` / `MeshID` Mode**：按对象 ID 或网格自动 ID 合并，文件**极小**（单像素仅约 3 样本），其中 `MeshID` 免手动标 ID；**但若两份 Deep EXR 的几何体在 Z 轴相交穿插会产生严重撕裂伪影**，仅适合前后彻底分离的景别分层。
4. **`EXR Metadata` 生产价值**：
   - **管线溯源**：`rs/version`、`rs/hostname`；
   - **Nuke 自动化反求 3D 相机**：读取 `rs/camera/transform`（4×4 变换矩阵）、`fov`、`aperture`、`nearPlane`、`farPlane`、`aspect`、`shift`，无需手导 Alembic 相机即可自动重建精准 CG 摄影机；
   - **后期匹配光学镜头**：`rs/camera/DOFRadius`、`DOFFocusDistance`、`FStop`、`shutterRatio`、`whitepoint`、`vignetting`；同时务必全程保护 `cryptomatte/*` 头部元数据。

<a name="s-8ff42f2a8"></a>

### 7.4 AOV / EXR 端到端后期合成管线总图

```mermaid
flowchart LR
    RS["C4D + Redshift<br/>ACEScg 线性渲染<br/>(关闭 Bake View Transform)"] --> DO["Redshift Direct Output<br/>Scanline / Multi-Part EXR"]
    DO --> V_EXR["视觉光照层 EXR<br/>16-bit Half Float<br/>ZIP / ZIPS / DWAA<br/>(Beauty / LightGroup / Lighting / Volume)"]
    DO --> D_EXR["数据与抠像层 EXR<br/>32-bit Full Float<br/>无损 ZIP / ZIPS<br/>(Cryptomatte / Depth / P / Normal / MV)"]
    DO -. "独立 Take" .-> DEEP["Deep EXR<br/>32-bit 无损 (Main)<br/>Z / MeshID Mode"]

    V_EXR & D_EXR & DEEP --> COMP["Nuke / AE (32-bpc 原生 OCIO)<br/>Working Space = ACEScg<br/>1. 线性重建与 LightGroup 调光<br/>2. Cryptomatte 局部精修 / DeepMerge<br/>3. ZDefocus / VectorBlur / PostFX"]
    COMP --> ODT["View / Output Transform<br/>ACES 1.0/2.0 或 AgX → sRGB / Rec.709 / P3"]
    ODT --> FIN["最终成片交付<br/>ProRes / MP4 / 审片 PNG"]
```

---

<a name="s-b905da5cd"></a>

## 八、C4D / AE / Nuke 合成实战 10 大避坑清单

1. **在非线性空间做通道叠加，导致全部公式崩坏**：AE 必须设为 **`32-bpc` + 原生 OCIO（`Working = ACEScg`）** 或开启 Linearize Working Space；Nuke 读取 EXR 严守线性 ACEScg，3D 导出阶段绝不勾选烘焙 sRGB / ACES View Transform（详见 [色彩管理、线性工作流与OCIO / ACES](02-色彩管理、线性工作流与OCIO-ACES全链路.md)）。
2. **重建 Beauty 明显发暗、缺少高光或背景全黑**：90% 是漏加了 **`Specular Lighting`**（误以为 `Reflections` 已包含灯光高光），或漏加了 `Background` / `Emission`。
3. **Raw 流程树叶、纸张、薄窗帘发黑失透**：Standard 流程的 `Diffuse Lighting` 自带背光，但 Raw 流程必须手动补算 **`(Translucency Lighting Raw + Translucency GI Raw) × Translucency Filter`**。
4. **Raw 合成物体边缘出现暗色光晕圈（Halo）**：核查 `AOV Processing > Adjust Raw AOVs to Fix Halo Artifacts` 是否保持勾选；勾选后 Raw 边缘出现的彩色杂边是数学逆补偿，乘回 Filter 后立即消失。
5. **体积雾合成全白过曝或远景雾气失效**：严格按 **`(全部表面层相加) × Volume Fog Tint + Volume Fog Emission + Volume Lighting`** 顺序连线，绝不可把 `Volume Fog Tint` 改成相加或漏乘。
6. **`Depth` 通道做后期景深边缘现毛边光晕**：切勿将 `Depth` 的 Filter 设为 `Full`（全抗锯齿会把前景与背景的深度平均出虚假的“悬空中间深度”）；务必改选 **`Center Sample`** 或 **`Min Depth`**，且用 32-bit EXR 输出。
7. **`Motion Vectors` 开启后 Beauty 变清晰无模糊 / 矢量被截断**：开启 Motion Vector AOV 会自动关闭 Beauty 的 3D 真实运动模糊（防止二次叠加模糊）；Nuke `VectorBlur` 推荐勾选 **`Output Raw Vectors`**，AE `RSMB Pro Vectors` 需使用 `[0, 1]` 映射且使 `Max Motion` 与插件设置严格一致，并全程使用浮点 EXR 保存负方向矢量。
8. **暗部或纯色自发光区 AOV 锯齿严重、后期提亮暗通道爆噪点**：Unified Sampling 仅依据 Beauty 的视觉亮度决定是否细分采样。面对暗调场景或后期需大幅提亮的暗部反射/GI：① 提高 **`Min Samples` 至 `32+`**（杜绝 `Min 4 / Max 256` 极端跨度，详见 [Redshift采样、追踪深度、内存与提速优化](03-Redshift采样、追踪深度、内存与提速优化.md)）；② 必要时开启 **`Disable Importance-Based Optimizations`**（代价为渲染变慢）。
9. **毛发开启 `Hair Min Pixel Width (MPW)` 后全部 Raw AOV 变黑**：开启 MPW 后 Redshift 会强制禁用所有 Raw AOV，此时必须切回 Standard 光照合成流（`Diffuse Lighting`、`Reflections` 等）。
10. **`Cryptomatte` 进 AE / Nuke 无法吸取或报错**：按序逐项排查——① 是否走 `Direct Output`；② 是否严格 `32-bit Full Float`；③ 是否误用 `DWAA` / `DWAB` / `PXR24` 有损压缩；④ 是否被色彩管理改写数值或被非专业软件抹掉 Header Metadata；⑤ AE 工程是否处于 `32-bpc`。

---

<a name="s-fe2c37c4e"></a>

## 九、拓展专题：Matte Painting（数字绘景与 2.5D 相机投射）视效合成管线

在影视剧与商业广告中，**Matte Painting（数字绘景）** 通过将 2D 高精度绘画/照片拼贴与 3D 简模深度分层结合，以极低渲染成本完成大尺度世界构建，与前文的 AOV / Cryptomatte / EXR 线性合成管线天然无缝咬合。

<a name="s-53fdb1055"></a>

### 9.1 四大核心应用场景与 2.5D 分层几何策略

- **四大典型任务**：① **补景（Set Extension，最常见）**——无缝延展实拍片场外的中远景城市、山脉与天空；② **改景**——替换实拍材质、气象氛围或抹除穿帮现代建筑；③ **全数字环境**——绿幕拍摄后的全 CG 背景构建；④ **精细修图与擦威亚**。
- **2.5D 相机投射（Camera Projection）两种几何载具对比**：

| 投射载具形态 | 几何搭建成本 | 允许的镜头运动范围 | 空间视差真实度 | 典型应用层 |
| :--- | :---: | :--- | :---: | :--- |
| **纯面片（Cards）** | 极低 | 仅限**固定机位、缓慢推拉或极微弱横移** | 仅具分层平面视差 | 极远景山脉、云层、星空、城市剪影 |
| **低模简模（Proxy Geometry）** | 中（按透视搭体块） | 支持**适度推拉、摇移与轨道横移运动** | 具备真实三维透视变化与遮挡 | 近中景建筑立面、街道、峡谷地形、桥梁 |

<a name="s-35e06dd49"></a>

### 9.2 现代 ACEScg 闭环 5 步工作流

```mermaid
flowchart LR
    P1["1. 3D 粗模构图<br/>匹配实拍相机运动<br/>(Camera Tracking)"] --> P2["2. 渲染代理帧 (ACEScg)<br/>Beauty + Cryptomatte<br/>+ Z-Depth + Normal"]
    P2 --> P3["3. 分层绘景与拼贴<br/>PS (32-bit/OCIO) / Nuke<br/>核对 Value 明度与主光方向<br/>(可辅以 GenAI Inpainting)"]
    P3 --> P4["4. 2.5D Camera Projection<br/>按近/中/远景投影至简模/Cards<br/>叠加 3D 辅助光影与动效"]
    P4 --> P5["5. ACEScg 统一终合<br/>Z-Depth 大气雾 + 辉光<br/>暗角 + 匹配实拍胶片颗粒"]
```

1. **粗模体块与相机反求**：在 C4D / Nuke 中导入实拍镜头反求出的运动相机（Camera Tracking），搭建与透视严格贴合的近/中/远景低模简模，确定构图与视差关系。
2. **输出线性代理基准帧**：在统一 **ACEScg** 工作空间渲染关键参考帧，输出 **`Beauty` + `Cryptomatte`（替代传统无抗锯齿 Object ID）+ `Z-Depth` + `Normals`**，为绘景师提供精确的透视、遮罩与受光朝向参考。
3. **分层绘景与光影校核**：在 Photoshop（32-bit 线性 / OCIO 匹配）或 Nuke 中利用 Cryptomatte 遮罩按景别分层绘制与照片拼贴（中远景可结合 GenAI Inpainting 提速补全），输出前务必执行**黑白明度检查（Value Check）**并核对**主光源方向、阴影软硬度与空气透视衰减**与实拍前景严格一致。
4. **相机投射与 3D 辅助融合**：将剥离前景的各景别分层图导入 3D 或 Nuke `Project3D` 节点，由固定参考帧的投射相机投射回对应的 Proxy Geometry / Cards 上，再由实际运动相机重新拍摄渲染；必要时叠加 3D 投射阴影、飘动体积烟雾/飞鸟或实拍反光元素打破“静帧贴片感”。
5. **ACEScg 终合落地**：在 Nuke / AE 32-bpc ACEScg 空间将绘景层与实拍/CG 主体融合，借助 **`Z-Depth`** 叠加远景大气散射雾（Aerial Perspective），最后统一施加光学辉光（Bloom）、镜头暗角（Vignette）、色散与匹配实拍底片的**胶片颗粒（Grain）**，彻底消除 CG 与绘景的拼接痕迹。

参数文档　[OpenEXR](https://openexr.com/en/latest/TechnicalIntroduction.html) · [Cryptomatte](https://github.com/Psyop/Cryptomatte)

---

[← Redshift节点编辑器与StandardMaterial材质全解](06-Redshift节点编辑器与StandardMaterial材质全解.md) · [Octane渲染管线与C4D工作流 →](08-Octane渲染管线与C4D工作流.md) · [Render 目录](README.md) · [DCC](../README.md)
