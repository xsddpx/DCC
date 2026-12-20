[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Pyro 视口、烟雾与边界

覆盖 Houdini Pyro SOP/Sparse 完整烟雾解算流程：从版本演进与视口预览提质，到发射源混合、帧范围循环、解算模式与自适应边界（Resize），再到温度浮力、消散、湍流、扰乱、平流反射、碰撞、子步数与优化导出。

[一、Pyro 演进与整体流程](#s-f8311246c) · [二、视口烟火显示优化](#s-4e4882f66) · [三、烟火源、发射混合与帧范围](#s-24f0e59f8) · [四、模拟类型、边界与 Resize](#s-fc0734d40) · [五、物理驱动与形态塑形](#s-a96ef1620) · [六、碰撞、速度精度与子步数](#s-b67645326) · [七、导出优化与烟雾渲染](#s-8a53072df)

> 本专题附 2 个工程文件：[按内容查找工程与缓存](../工程与缓存索引.md#s-e749ea678) · 色彩管理参考 [OpenColorIO / ACES](https://opencolorio.org/)。

---

<a name="s-31ba1f9d6"></a>
<a name="s-f8311246c"></a>
<a name="s-a2b85ed7b"></a>
<a name="s-daec4286d"></a>

## 一、Pyro 演进与整体流程

### 1. H19 标准 Pyro 流程

当前主流 Pyro 流程已完全封装在 SOP 层级：由发射源点云经体素栅格化送入 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 解算与导出。底层参数与旧版差异另见 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 与 [旧烟火对比新烟火](05A-3-烟雾混合、自建场与细节控制.md#s-52dbfd253)。

![H19 标准 Pyro 流程图](../../media/34cd564e4e4e5c.png)

### 2. Pyro 模块的四个发展阶段

- **H16 以前（经典 DOP 流程）**：使用经典 [Pyro Solver](../节点与术语速查.md#p-3069743ae9) 与 `Fluid Source`，DOP 内解算框需要手动定义（下图右红框）。旧节点 `Fluid Source` 在高分辨率下非常慢，现已被官方隐藏替代。

| H16 经典 Pyro 流程 | 手动定义的 DOP 解算框 |
| :---: | :---: |
| ![H16 经典 Pyro 流程](../../media/40c397cf46559e.png) | ![旧版手动定义解算框](../../media/1dd152c2078da8.png) |

- **H17（新发射源管线）**：以 [Pyro Source](05A-5-Pyro源、栅格化与后处理.md#s-1177d14e5) + [Volume Rasterize Attributes](05A-5-Pyro源、栅格化与后处理.md#s-e741ab072) 组合替代 `Fluid Source`，并沿用至今。

![H17 Pyro Source 与 Volume Rasterize Attributes 流程](../../media/8f68b592b90953.png)

- **H18 / H18.5（SOP 封装 + 稀疏解算器）**：
  1. 推出 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)，将动力学解算与导出完整封装到 SOP 中，无需频繁进出 DOP。
  2. 底层切换为稀疏解算器 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)，仅在有效区域（`active` 场）分配与计算体素，大幅降低开销。
  3. H18.5 新增爆炸专用 SOP 节点：[Pyro Burst Source](05A-5-Pyro源、栅格化与后处理.md#s-9c9721253)、[Pyro Trail](../节点与术语速查.md#p-12706fec8c) 等。

![Pyro Solver SOP 节点封装](../../media/af0040632b85e1.png)

| Sparse 稀疏体素分布示意 1 | Sparse 稀疏体素分布示意 2 |
| :---: | :---: |
| ![Sparse 稀疏解算区域 1](../../media/7640e3a7d57dcb.png) | ![Sparse 稀疏解算区域 2](../../media/5ead44adf206e0.png) |

- **H19 及以后（参数面板重构）**：全面梳理并扩充了 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 的参数布局与功能模块。

| 新版 Pyro Solver SOP 界面（左） | 旧版界面（右） |
| :---: | :---: |
| ![H19 新版 Pyro Solver SOP 参数面板](../../media/a7923666845fe8.png) | ![旧版 Pyro Solver SOP 参数面板](../../media/0f8f0ccd0217cc.png) |

---

<a name="s-4e4882f66"></a>

## 二、视口烟火显示优化

视口着色器默认以较低精度换取交互帧率，仅供参考观察，最终效果以 CPU/GPU/XPU 渲染为准。在硬件允许时，按 `D` 打开 **Display Options** 做如下调整，可大幅提升烟火形态的辨识度（改完别忘点击 **`Save As Default`** 保存为默认）：

| 选项卡 / 项 | 推荐设置 | 作用与注意事项 |
| --- | --- | --- |
| `Background` | 设为 **Dark（黑色）** | 与白色烟雾拉开对比度，零性能成本 |
| `Geometry → Volume Quality` | **`High`** | 提高视口体积采样精度 |
| `Geometry → Volume Filtering` | **`Off`** | 关闭视口模糊滤波，避免细节发糊（默认 `Non-Interactive` 转动清晰、停下模糊；`On` 始终模糊） |
| `Texture → Limit Resolution` | 提高至 **`512 × 512 × 512`**（2 的幂） | H19+ 默认上限降至 `128`（H19 前为 `256`）。切勿随意取消勾选上限以免爆显存；**修改后需执行 `Labs → Reset Viewport` 才生效** |
| `Texture → HDR Textures` | **`Full HDR`** | 替代 8-bit SDR，保留强光与火焰高亮动态范围；**修改后同样需要 `Reset Viewport`** |
| 场景辅助灯光 | `Distant` [Light](../节点与术语速查.md#p-973b465d72) + 淡蓝 [Environment Light](../节点与术语速查.md#p-c39eb45540) | 模拟太阳光与天光，显著增强烟雾体积明暗层次 |

| 背景设为黑色 | Geometry → Volume Quality | Geometry → Volume Filtering |
| :---: | :---: | :---: |
| ![背景设为黑色](../../media/b094a74f17a290.png) | ![Volume Quality 设为 High](../../media/6d238f6be53b1f.png) | ![Volume Filtering 设为 Off](../../media/a35b66a7b701e5.png) |

![Texture 选项卡中的 Limit Resolution 设置](../../media/52d4f00ba507e4.png)

| 分辨率上限 `16³`（低） | 分辨率上限 `512³`（高） | 未加灯光 | 加入太阳光与天光 |
| :---: | :---: | :---: | :---: |
| ![16x16x16 烟雾视口](../../media/d767f3270bfa7b.png) | ![512x512x512 烟雾视口](../../media/562b3b00312e94.png) | ![无灯光烟雾效果](../../media/eca3144ed07cd7.png) | ![加灯光后烟雾效果](../../media/e987b2857db995.png) |

| `HDR Textures` 面板位置 | `8b SDR` vs `Full HDR` 高光亮度对比 |
| :---: | :---: |
| ![HDR Textures 参数设置](../../media/bb2514505597a6.png) | ![8b SDR 与 Full HDR 对比](../../media/88dc5692483985.png) |

---

<a name="s-24f0e59f8"></a>

## 三、烟火源、发射混合与帧范围

### 1. 生成烟火源（Pyro Sourcing）

多边形几何体不能直接进入 DOP 体积解算，标准发射源构建分两步：

1. 使用 [Pyro Source](05A-5-Pyro源、栅格化与后处理.md#s-1177d14e5) 将模型转为点云，并初始化 `density`、`temperature`、`burn` 等点属性。
2. 使用 [Volume Rasterize Attributes](05A-5-Pyro源、栅格化与后处理.md#s-e741ab072) 将点属性栅格化为体积（单端口集成常用功能，最便捷；有特殊需求时也可用 [Volume Rasterize Particles](../节点与术语速查.md#p-4d2c1276e2) 或 `Volume Rasterize Point`）。

<a name="p-ca1090603a"></a>

### 2. 从源头添加细节

在体积进入解算器前做源头扰动，比解算后再硬加噪波更自然，主要从三个环节入手：

1. **发射几何体动画**（红框）：对源模型本身做变形或位移动画。
2. **点属性噪波**（蓝框）：对 `f@density`、`v@v`、`f@temperature` 添加动态噪波（对 `v@v` 加噪波可有效打破均匀蘑菇头）。
3. **体积噪波**（绿框）：栅格化后使用 [Volume Noise Fog](../节点与术语速查.md#p-789840525e) 为体积添加动态细节。

![源头添加细节的三个阶段：几何变形、点属性噪波、体积噪波](../../media/022b2be6963f3b.png)

<a name="s-0342ad49f"></a>

### 3. 发射源混合参数（Sourcing）

![Pyro Solver SOP Sourcing 选项卡参数](../../media/045444941f6faa.png)

- **`Source Scale`**：对输入源体积的场数值做整体缩放。
- **`Source Instances`**：每帧将同一发射源复制到目标点云（读取点属性 `P`、`orient`、`pivot`），免去手动合并，在 `Minimal OpenCL` 下尤为实用。注意：所有实例共用同一个解算框，彼此烟雾会产生交互。

| Source Instances 点云分布 | 多实例同步发射交互效果 |
| :---: | :---: |
| ![Source Instances 实例点设置](../../media/42ea27d1a9614a.png) | ![Source Instances 发射动画效果](../../media/54d61557a06668.gif) |

- **`Operation`（源场 $S$ 写入目标场 $T$ 的混合方式）**：

| 模式 | 公式 / 逻辑 | 说明与常见场推荐 |
| --- | --- | --- |
| **`Add`** | $T = T + S$ | 累加。**`density`**（持续生烟）与 **`vel`**（仅源头注入速度，随后被平流带走，不会无限加速）推荐 |
| **`Maximum`** | $T = \max(T, S)$ | 取较大值（向量可勾 `Use Vector Length` 按模长比较）。**`flame`** 推荐；也可用于 `temperature`，但会瞬时达到目标高温 |
| **`Pull`** | $T \to S$ | 按 **`Acceleration Strength`**（升温/增大）、**`Deceleration Strength`**（降温/减小）和 **`Direction Strength`**（向量）平滑趋近。**官方推荐用于 `temperature`**（默认把减速强度设为 `0`，与 `Maximum` 一样不主动降温但升温更柔和；**制作干冰低温下沉时务必检查减速强度是否为 `0`**） |
| **`Blend`** | $T = \frac{S \cdot W_1 + T \cdot W_2}{W_1 + W_2}$ | 按权重 `Weight` 混合。**`Cd`** 推荐（以 `Alpha` 作为权重） |
| **`Copy`** | $T = S$ | 直接覆盖目标场 |
| **`Subtract`** | $T = T - S$ | 相减（默认启用 `Avoid Negatives` 防止出现负值） |
| **`Multiply` / `Divide`** | $T = T \times S$ / $T / S$ | 按体素相乘或相除 |
| **`Minimum`** | $T = \min(T, S)$ | 取二者较小值 |
| **`None`** | $T = T$ | 保持不变 |

> 配套工程：[发射源 Sourcing · 工程 1 (.hip)](../../media/05A-1-发射源Sourcing-01.hip)

<a name="s-84d7a2c83"></a>

### 4. 限制发射源与碰撞体的帧范围（Limit Collision & Source Range）

`Collision` 与 `Sourcing` 选项卡均提供 `Limit * Range`，用于限定数据进入 DOP 的时间窗口，`Range Type` 分两种模式：

| Static Frame（静态帧模式） | Frame Range（帧范围 + 循环模式） |
| :---: | :---: |
| ![Static Frame 参数界面](../../media/7b618adbc6a645.png) | ![Frame Range 参数界面](../../media/b55a63b5b7d3ad.png) |

- **`Static Frame`**：抽取由 `Frame` 指定的单帧作为恒定输入。
- **`Frame Range` + `Cycle Length`**：
  - `Frame Range` 并非“平移裁剪”，而是**只保留指定帧区间的数据，区间外全部以空白填充**（例如在 `1–240` 帧中设 `Frame Range = 5–10`，则 `1–4` 帧与 `11–240` 帧均为空白）。
  - 启用 `Cycle Length` 后，按周期长度循环播放，且**每次循环都从第 1 帧重新开始**：
    - 例 1：`Frame Range = 3–6`、`Cycle Length = 10` → 每 10 帧周期内 `1–2` 空白、`3–6` 有效、`7–10` 空白。
    - 例 2：`Frame Range = 4–6`、`Cycle Length = 5` → 周期到第 5 帧就重头开始，**第 6 帧永远不会出现**。

> [!TIP]
> **避免循环中出现空白帧的两条铁律**
> 1. `Frame Range` 的起始帧必须为 `1`（因为每次循环都从第 1 帧起步）。
> 2. `Cycle Length` 必须 `<= Frame Range` 的长度（否则范围结束后周期剩余帧会补空白）。
>
> 测试工程：[限制碰撞体与发射源帧范围 · 工程 1 (.hip)](../../media/05A-1-限制碰撞体与发射源帧范围-01.hip)

---

<a name="s-fc0734d40"></a>

## 四、模拟类型、边界与 Resize

### 1. 三种模拟类型对比（Sparse / Dense / Minimal OpenCL）

[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 提供三种 `Simulation Type`，底层体积结构与适用场景差异明显：

| 模拟类型 | 体积格式 | 核心特性 | 局限与适用场景 |
| --- | --- | --- | --- |
| **`Sparse`**（默认首选） | 稀疏 VDB | 额外计算 `Active Region`，仅在有烟雾体素及其 `Padding` 内分配数据，大幅省算力与内存；非激活区视为真空，两团独立烟雾在 `Active Region` 相交前互不可见 | 烟雾填满整个包围盒时优势减弱；常规生产绝大多数场景首选 |
| **`Dense`** | 普通 VDB | 基于参考场包围盒整体 `Padding`（空黑区域也参与计算存储），两团烟雾立即可见彼此 | 速度较慢、占用高；支持 OpenCL 加速，烟雾高度充满容器时可考虑 |
| **`Minimal OpenCL`** | NanoVDB | 直接在 GPU 端解算，小场景极快 | 功能受限、无法自适应缩放解算框（须手动设定静态 `Size`）；高分辨率/高子步易爆显存（导致烟雾闪隐）；默认只缓存当前帧（无蓝色时间条，需手动缓存） |

![Sparse 与 Dense 的 Resize 及 Active Region 计算流程差异](../../media/a81801fbec9925.png)

> [!WARNING]
> **Minimal OpenCL 的两个常见坑**
> 1. **发射源突然消失**：该模式会强制开启 `Limit Source Range`。手动新建 `Pyro Solver SOP` 时若默认 `Cycle Length > Frame Range`，部分帧会失去发射源；参考官方预设将 `Cycle Length` 改小（如 `12`）即可解决。
> 2. **解算结果不可等价替换**：`Minimal OpenCL` 与 `Sparse` 底层算法不同，切回 `Sparse` 无法得到完全一致的烟雾形态。

| Minimal OpenCL 默认帧范围导致断源示意 | Sparse 与 Minimal OpenCL 解算形态差异 |
| :---: | :---: |
| ![Minimal OpenCL Limit Source Range 设置](../../media/fcccfbe48c3c7b.png) | ![Sparse 与 Minimal OpenCL 形态对比](../../media/0cad69e2ce1724.webp) |

<a name="s-ec21ab40a"></a>

### 2. 尺寸与边界封闭（Size & Boundary Conditions）

![Size 与 Boundary Conditions 参数位置](../../media/bc582e46499657.png)

- **红框（`Size` / `Center`）**：控制解算框（包围盒）的大小与中心位置。
- **蓝框（`Closed Below` / `Closed Above`）**：勾选后分别封闭各坐标轴负方向（下边界）与正方向（上边界），阻止烟雾穿出。

<a name="s-8d4da1a41"></a>

### 3. 自适应边界参数（Resize）

![Resize 参数面板](../../media/6deb831c0b598a.png)

| 参数 | 作用说明 |
| --- | --- |
| **`Padding`** | 解算框/激活区向外扩展的余量（大场景适当调大，小场景调小） |
| **`Reference Field`** | 计算解算范围所依据的参考场（默认 `density` 与 `flame`） |
| **`Extra Field`** | 把自定义场加入尺寸同步（内置的 `density`/`temperature`/`divergence`/`active`/`vel`/`collisionvel`/`flame` 会自动同步，自定义场不会） |
| **`Resize in Full Tiles`** | 以 `16` 个体素为增量块对齐扩展（更高效但体积略大；`Sparse` 下默认强制启用，`Dense` 下可开关） |
| **`Extrapolate Velocity Into New Tiles`** | 新激活的瓦片继承附近活动区域的速度（下图示例：`Falloff = 0`、`Blendwidth = 35`） |
| **`Expand by Velocity`** | 根据流体运动速度动态加大流出方向的 `Padding`；关闭时则向各方向均匀扩展 |

![Extrapolate Velocity Into New Tiles 速度外推混合示意](../../media/afd3a8d7b4a96a.png)

### 4. 实战排查：火焰外围被整齐平切

**现象**：渲染或视口中火焰边缘像被刀切一样出现整齐截断。

![火焰外围被整齐平切的现象](../../media/6ee76a6c3644cb.png)

**成因链路**：
1. 稀疏解算器只在 `Active Region` 内生成数据（可在 [Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf) 的 `Guides / Visualization` 中勾选 `Active Region` 查看）。
2. [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 默认仅参考 `density`/`flame` 加上 `Padding` 来划定 `Active Region`。
3. 多数情况下 `temperature` 扩散速度比 `density`/`flame` 更快，超出 `Active Region` 后被硬裁切。
4. [Pyro Bake Volume](05A-5-Pyro源、栅格化与后处理.md#s-a0fe04087) 的 `Fire` 默认读取 `temperature` 场，因而把裁切边界直接渲染了出来。

| Resizing 参考场默认设置 | DOP 中可见 temperature 被裁切 | Pyro Bake Volume 默认引用 temperature |
| :---: | :---: | :---: |
| ![Resizing Reference Fields 默认参数](../../media/5de79db7ba27f2.png) | ![temperature 场被 Active Region 裁切](../../media/027fe41f7e8ca3.png) | ![Pyro Bake Volume Fire 源设置](../../media/c7846d0b018474.png) |

**四种解决方式对比（推荐方式四）**：

| 方案 | 做法 | 优缺点评估 |
| --- | --- | --- |
| 方式一 | 将 `Fire` 体积源改为 `flame` 或 `density` | 治标不治本：`temperature` 仍被裁切，且火焰整体会缩水一圈 |
| 方式二 | 保留 `temperature` 为源，在 `Fire` / `Bindings` 下用 `density` 或 `flame` 做 Mask | 同方式一，火焰边缘仍被遮罩缩小 |
| 方式三 | 调高 `Padding` 扩大 `Active Region` | 所有方向无差别扩算，浪费算力，且中后期温差拉大时难以拿捏数值 |
| **方式四（最优）** | **在 `Reference Fields` 中改用或补充 `temperature`** | 让 `Active Region` 自适应覆盖范围最大的 `temperature` 场，无多余盲扩 |

| 方式一：改用 flame/density | 方式二：加 Mask 遮罩 | 方式三：盲调 Padding |
| :---: | :---: | :---: |
| ![方式一效果](../../media/7ef1eef1777bab.png) | ![方式二效果](../../media/a50919aed36e1c.png) | ![方式三效果](../../media/f2bd921932aa52.png) |

| 方式四：Reference Fields 加入 temperature | 修复后设置细节 | 修复后完整火焰效果 |
| :---: | :---: | :---: |
| ![方式四修改 Reference Fields](../../media/c145bd7bb46d42.png) | ![方式四参数确认](../../media/578516d7251c8c.png) | ![方式四修复后火焰完整无裁切](../../media/4b1c98f7f01d87.png) |

---

<a name="s-a96ef1620"></a>

## 五、物理驱动与形态塑形

### 1. 温度与浮力（Temperature & Buoyancy）

温度并不直接推动烟雾，而是形成闭环驱动：**温度场 → 浮力 → 速度场 → 驱动密度场，同时速度场反过来平流温度场**（热气上升，干冰等低温气体下沉）。

| 温度 → 浮力 → 速度 → 密度驱动链 | 速度场回传驱动温度场 |
| :---: | :---: |
| ![温度驱动浮力与密度链条](../../media/e8eb34333cc2fe.png) | ![速度场反向平流温度场](../../media/a4d44b929e3e2a.png) |

| 模块 | 参数面板 | 关键参数解析 |
| --- | :---: | --- |
| **Temperature** | ![Temperature 参数](../../media/f453ca83653e76.png) | **`Diffusion`**：底层调用 [Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f) 模糊温度场，值越高温度过渡越平缓、扩散越远；**`Cooling Rate`**：冷却速率，值越高温度越快归零、烟雾上升越矮 |
| **Buoyancy** | ![Buoyancy 参数](../../media/94130e0e32ab85.png) | **`Buoyancy Scale`**：浮力总强度；**`Ambient Temp(K)` / `Reference Temp(K)`**：按二者**比值倍数**计算（如 `30/300` 与 `300/3000` 效果等价），想减缓上升可调低 `Reference Temp`；**`Gravity Acceleration` / `Gravity Direction`**：重力越大浮力越强，热气浮力始终与重力反向，改重力方向即可快速控制烟雾飘向 |

![Diffusion 对温度扩散范围的动图对比](../../media/5d173f302dea3b.gif)

<a name="s-735b1a91a"></a>

### 2. 消散（Dissipation）

消散只作用于烟雾密度场，不控制火焰场（逻辑同 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 且面板更精简）。

![Dissipation 参数面板](../../media/2c0400bd60d890.png)

- **`Dissipation`**：每秒消散比例（默认 `0.1` 表示每秒消散 10%，设为 `1` 会迅速消散）。
- **`Clamp Below`**：直接裁掉低于阈值的极稀薄体素，防止肉眼不可见的残留烟雾撑大 `Active Region` 与内存占用。
- **`Control`**：用 `fit` + `ramp` 将参考场（默认 `temperature`）重映射到系数/指数并与消散强度运算，实现“高温慢散、低温快散”等分区控制。

<a name="s-8e21c6491"></a>

### 3. 湍流（Turbulence）

![Turbulence 参数面板](../../media/c5df6aa9e18c6c.png)

| 参数 | 作用说明 |
| --- | --- |
| **`Turbulence`** | 湍流整体强度 |
| **`Swirl Size`** | 涡旋尺度（噪波频率 $f = 1 / \text{Swirl Size}$） |
| **`Roughness`** | 连续噪波层振幅比，越大细节越碎 |
| **`Pulse Length`** | 噪波随时间变化的周期，值越大变化越慢 |
| **`Max Octaves`** | 噪波叠加层数，层数越多细节层次越丰富 |
| **`Seed`** | 噪波空间偏移（并非传统意义上的随机种子） |
| **`Control`** | 用 `fit` + `ramp` 重映射 `density` 来分区加权/减弱湍流强度（`Disturbance` 中的 `Control` 机制与此相同） |

![Max Octaves 层数增加带来的细节变化](../../media/9387307ab8a2d1.png)

> [!WARNING]
> **`Threshold Range` 封装 Bug 与无温度场失效排查**
> 1. **只有左端阈值生效**：SOP 的 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 与 DOP 的 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6) 虽然把阈值做成了双端区间，但底层 [Gas Turbulence](05A-4-Gas微解算器与速度场.md#s-5d78735f3) 只读取**左端值**（超过该阈值即触发湍流），调节右端无任何作用。
> 2. **无温度场时湍流不生效**：默认阈值场为 `temperature`、阈值为 `0.01`。若场景未导入温度场（全为 `0`），把左端阈值改为**负值**即可让湍流全局生效。

| SOP 端 Threshold 左端有效框（左） | DOP 端 Threshold 左端有效框（右） | 不同温度阈值下的烟雾形态 |
| :---: | :---: | :---: |
| ![SOP Turbulence Threshold Range](../../media/e069cd46dce533.png) | ![DOP Turbulence Threshold Range](../../media/786e8d2dbeabae.png) | ![不同温度阈值下湍流作用范围对比](../../media/c26526d46ec744.gif) |

<a name="s-4f9bc32eb"></a>

### 4. 扰乱（Disturbance）

![Disturbance 参数面板](../../media/5ce468c58a673d.png)

- **`Disturbance`**：扰乱总强度（下图夸张演示不同数值对比）。

![不同 Disturbance 强度效果对比](../../media/0f64dc3a2d7e9b.webp)

- **`Mode` 两种噪波生成模式**：
  - **`Continuous`**：每个体素分配随机向量，帧间持续变化，通过 `Reference Scale` 控制尺度。
  - **`Block-Based`（常用，更易控）**：基于分块噪波，核心参数包括 `Base Block Size`（块大小）、`Roughness`（层间振幅比，近 `1` 趋向白噪）、`Pulse Length`（块模式固定持续秒数）、`Max Octaves`（最大叠加层数）、`Lacunarity`（[分形间隙率](https://en.wikipedia.org/wiki/Lacunarity)，层间块尺寸倍数，默认 `2`）。

| Continuous 模式参数 | Block-Based 模式参数 |
| :---: | :---: |
| ![Continuous 模式参数](../../media/63a38e9451a6ba.png) | ![Block-Based 模式参数](../../media/f659d8034667f2.png) |

- **`Threshold Range`**：默认基于 `density` 将 `(0.05, 0)` 反向映射到 `(0, 1)` 系数再乘总强度——即 `density >= 0.05` 时不扰乱，`density <= 0` 时扰乱最强，使扰乱精准聚焦在烟雾边缘。`Control` 参数用法同上文 [湍流 Turbulence](#s-8e21c6491)。
- **进阶：使用微解算器 [Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a) 定制扰乱范围**：
  1. **只扰乱高密度核心区**：在 `Gas Disturb` 前接 [Gas Reduce](05A-4-Gas微解算器与速度场.md#s-1a1b7a064) 求取每帧 `density` 最大值，将最大值拖入 `Control Range` 右框并外套 `max()` 函数防止最大值低于左边界导致反向映射（例：将 `density` `20` 至最大值线性映射到 `0–1`）。
  2. **只扰乱烟雾边缘**：直接使用默认反向映射即可。
  3. **按速度 / 温度扰乱**：按速度可通过 `Control` 选项卡控制；按高温区可将 `Bindings → Threshold Field` 改为 `temperature` 后在 `Settings` 调范围。

| 接入 Gas Reduce 计算 density 最大值 | Control Range 配合 max() 防止倒映射 |
| :---: | :---: |
| ![Gas Reduce 接入 Gas Disturb](../../media/f105e5f1e5e11a.png) | ![Control Range 外套 max 函数设置](../../media/157637cbc6043c.png) |

<a name="s-12c693966"></a>

### 5. 平流反射（Advection-Reflection）

将解算中数值耗散掉的动能重新注入速度场，显著增强涡旋保持能力：

| 模式 | 特性与适用场景 |
| --- | --- |
| **`Disabled`** | 关闭；含强 `divergence` 场的模拟（如爆炸）最稳妥的选择 |
| **`Single-Project`** | 单次投影反射，性价比高、开销低 |
| **`Double-Project`** | 涡旋细节保持最好，但子步开销翻倍，计算更重 |

- **`Reflection Amount`**：反射能量比例，越接近 `1` 涡流越强，但过高易引发解算不稳定。

| 三种模式对比（[MP4 · 2.0 MB](../../media/f53ee47539a3b9.mp4)） | `Single-Project` 反射量（[MP4 · 2.3 MB](../../media/c331ac3b445149.mp4)） | `Double-Project` 反射量（[MP4 · 2.5 MB](../../media/ccf73ead452aae.mp4)） |
| :---: | :---: | :---: |
| [![Advection-Reflection 三种模式对比](../../media/f53ee47539a3b9.jpg)](../../media/f53ee47539a3b9.mp4) | [![Single-Project 反射量对比](../../media/c331ac3b445149.jpg)](../../media/c331ac3b445149.mp4) | [![Double-Project 反射量对比](../../media/ccf73ead452aae.jpg)](../../media/ccf73ead452aae.mp4) |

<a name="s-6a90fa0e3"></a>

### 6. 风力（Wind）

![Wind 参数面板](../../media/4ac394708cd3d1.png)

- `Wind` 参数在解算器内部被多个 [Gas Advect Field](../节点与术语速查.md#p-fc98cdb750) 节点引用以施加风向力。
- 替代方案：也可通过 [Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf) 的 `Field → Wind Tunnel Direction`，或直接挂载微解算器 [Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25) 实现风场。

<a name="s-91c22a51f"></a>

### 7. 常用 Gas 微解算器速查

完整节点详解见专题 [Gas 微解算器与速度场](05A-4-Gas微解算器与速度场.md)：

| 分类 | 微解算器与核心作用 |
| --- | --- |
| **扰动与外力** | [Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)（精细小扰乱） · [Gas Turbulence](05A-4-Gas微解算器与速度场.md#s-5d78735f3)（大尺度湍流） · [Gas Shred](05A-4-Gas微解算器与速度场.md#s-fc18960d3)（旧版火焰撕裂） · [Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25)（风力） · [Gas Buoyancy](05A-4-Gas微解算器与速度场.md#s-e4a8acde3)（浮力） · [Gas Axis Force](05A-4-Gas微解算器与速度场.md#s-b5c60a16d)（轴向力） · [Gas Curve Force](05A-4-Gas微解算器与速度场.md#s-f0207788a)（曲线力） · [Gas Target Force](05A-4-Gas微解算器与速度场.md#s-967029e0f)（烟雾 Blend Shapes 塑形） |
| **平流与衰减** | [Gas Advect Field](../节点与术语速查.md#p-fc98cdb750)（按速度场平流） · [Gas Dissipate](05A-4-Gas微解算器与速度场.md#s-70ba98cbf)（消散） · [Gas Damp](05A-4-Gas微解算器与速度场.md#s-314e0bffb)（阻尼减速） · [Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f)（模糊） · [Gas Velocity Scale](05A-4-Gas微解算器与速度场.md#s-107463154)（逐体素缩放速度） |
| **场运算与自定义** | [Gas Calculate](05A-4-Gas微解算器与速度场.md#s-579dc83af)（双场运算） · [Gas Linear Combination](05A-4-Gas微解算器与速度场.md#s-ef83f2bc7)（多场线性组合） · [Gas Blend Density](05A-4-Gas微解算器与速度场.md#s-20b92499e)（平滑密度混合） · [Gas Reduce](05A-4-Gas微解算器与速度场.md#s-1a1b7a064)（统计最大/最小值） · [Gas Analysis](05A-4-Gas微解算器与速度场.md#s-c2de2a77b)（求梯度/散度等） · [Gas Match Field](05A-4-Gas微解算器与速度场.md#s-adc3f0e0d)（参考旧场建空场） · [Gas Fetch Fields to Embed](05A-4-Gas微解算器与速度场.md#s-9dd531783)（跨流体对象取场） · [Gas Field VOP](05A-4-Gas微解算器与速度场.md#s-70e6ef9f9)（VOP 改场） · [Gas Field Wrangle](05A-4-Gas微解算器与速度场.md#s-02d3f1c46)（VEX 改场） |

---

<a name="s-b67645326"></a>

## 六、碰撞、速度精度与子步数

### 1. 碰撞（Collisions）与动画碰撞体实战

Pyro 所有计算均基于体积。强烈建议在进入 [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 第 2 端口前，手动用 [VDB from Polygons](../节点与术语速查.md#p-8e125708f6) 或 [Collision Source](05-1-动力学输入、数据与求解顺序.md#s-d076dacf8) 将碰撞体转为体积。

![Collisions 参数面板](../../media/86ff8f23cdff80.png)

- 核心参数：`Collision Type`（通常默认）、`Collision Voxel Size`（导入后重采样体素尺寸）、`Collision Offset`（碰撞外扩偏移）、`Velocity Scale`（碰撞速度缩放）、`Use Deforming Geometry`（启用变形动画碰撞体）。
- **实战要点——带动画碰撞体如何正确扰乱烟雾**：
  - 仅接 [Collision Source](05-1-动力学输入、数据与求解顺序.md#s-d076dacf8) 右端口的 SDF，只能挡住烟雾，无法带起气流扰动。
  - **正确做法**：将 `Collision Source` 的**两个输出端口 `Merge` 后一起接入**（左端带 `v` 速度属性的几何体/点用于扰乱气流，右端 SDF 用于碰撞阻挡），`Pyro Solver SOP` 会自动识别。

| 错误：仅输入 SDF（无气流扰乱） | 正确：Merge SDF 与速度几何体 |
| :---: | :---: |
| ![仅输入 SDF 缺少扰乱](../../media/189679386ae441.gif) | ![同时输入 SDF 与速度场正确扰乱烟雾](../../media/7aefc826292bd2.webp) |

<a name="s-0bee1a6df"></a>

### 2. 速度场体素缩放（Velocity Voxel Scale）

H19.5 新增参数（底层链接到 [Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf)），通过单独放大速度场体素尺寸来加速模拟：

$$\text{vel 场最终体素尺寸} = \text{Velocity Voxel Scale} \times \text{Voxel Size}$$

![Velocity Voxel Scale 参数面板](../../media/49667eee6f7400.png)

- 同步放大的场：`vel`、`speed`、`pressure`、`active` 等；**不受影响的场**：`density`、`temperature` 等（保持原高精度）。
- 调优原则：数值越大模拟越快但运动细节越少，且超过拐点后提速收益趋平；应在肉眼可接受细节损失的范围内尽量选偏大值。

| 数值过高提速收益递减曲线 | 不同 Velocity Voxel Scale 耗时与细节对比 | 动态效果对比 |
| :---: | :---: | :---: |
| ![Velocity Voxel Scale 性能曲线](../../media/1f0bf147d08de8.png) | ![Velocity Voxel Scale 静态对比](../../media/4156918c436875.png) | ![Velocity Voxel Scale 动态对比](../../media/d77788145c6aaa.webp) |

<a name="s-f037f72cf"></a>

### 3. 速度、CFL 条件与子步数（Velocity & Substeps）

高速烟雾必须配合更高子步数；由于子步数会显著改变烟雾形态，调试阶段应尽量接近最终交付时的子步设置。提高子步数有两种方式：

1. **全局子步（`Global Substeps`）**：所有体素无差别重复计算，简单但开销高。
2. **自适应子步（`Min Substeps` / `Max Substeps` + `CFL Condition`）**：仅对高速区域自动细分。当 `Max Substeps > 1` 时，`CFL Condition` 充当速度阈值——例如设为 `5` 时，仅当烟雾单步位移超过 `5` 个体素才触发追加子步（直至达到 `Max Substeps`）。经验参考：最终输出常用 `Max Substeps = 4`、`CFL Condition = 10`（`Voxel Size` 越小，`CFL Condition` 需相应调大）。

| Global Substeps 设置 | 自适应 Substeps 与 CFL Condition | 不同子步数效果对比 |
| :---: | :---: | :---: |
| ![Global Substeps 参数](../../media/964f42a317b2ff.png) | ![Min/Max Substeps 与 CFL Condition 参数](../../media/15a7b8ccc799e9.png) | ![子步数自适应效果对比](../../media/fd5aaaf1b067c0.webp) |

- **子步数不足的典型信号**：
  1. 高速烟雾出现断层、小圆点或珠串状颗粒（见下图）。
  2. 发射源给了很高速度，但模拟出的烟雾实际运动远慢于预期。

![子步数不足导致高速烟雾出现断层颗粒](../../media/d0d66c5d1cb527.png)

<a name="s-4bae01c69"></a>

### 4. 时间缩放（Time Scale）

`Time Scale` 整体缩放模拟时间步长，用于制作升格慢动作或降格快放效果：

[![不同 Time Scale 在相同帧数下的效果对比](../../media/02f0a76b6ae9d4.jpg)](../../media/02f0a76b6ae9d4.mp4)

[查看 MP4 · 2.3 MB](../../media/02f0a76b6ae9d4.mp4)

---

<a name="s-8a53072df"></a>

## 七、导出优化与烟雾渲染

### 1. Output 优化导出与后处理

[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43) 将旧流程的 `DOP Import Fields` 与 `Pyro Post Process` 集成到了 `Output` 模块。合理优化可在画质几乎无损的前提下大幅压缩缓存体积（可直接点击 **`Quick Setups → Optimize Export`** 一键启用，或解算后外接 [Pyro Post Process](05A-5-Pyro源、栅格化与后处理.md#s-88ff45d0f) 节点）：

| 优化前后画质与缓存体积对比 | Output 参数面板 |
| :---: | :---: |
| ![优化导出前后对比](../../media/a09124575cff94.webp) | ![Pyro Solver SOP Output 参数](../../media/d56c3282384433.png) |

| 参数 | 作用说明 |
| --- | --- |
| **`Export Fields`** | 定义导出哪些场数据（等效 [DOP Import Fields](../节点与术语速查.md#p-344eacfd3f)） |
| **`Convert to VDB`** | 将 Houdini Volume 转为稀疏 VDB |
| **`Use 16bit Float`** | 使用 16 位半精度浮点，直接减半存储占用 |
| **`Cull Volumes`** | 以 `Cull Mask Volume`（默认 `density`）为遮罩，裁掉指定场（默认 `vel`）中的无效区域 |
| **`Resample Volumes`** | 按 `原尺寸 × Voxel Size Scale` 对指定场（默认 `vel`）降采样精简数据 |
| **`Flame Density`** | 用缩放后的 `flame` 与 `density` 取最大值，防止无烟纯火区被渲染器跳过（需要纯零 Alpha 通道时可将烟雾密度设为 `0`） |
| **`Vector VDBs`** | 指定合并为矢量 VDB 的场（底层调用 [VDB Vector From Scalar](../节点与术语速查.md#p-76afa29c06)，普通转 VDB 不会自动合并三通道） |

<a name="s-7d0339414"></a>

### 2. 烟雾预览与 Karma 渲染材质

- **视口着回调优**：`Pyro Solver SOP` 自带的 `Look` 选项卡适合快速预览；正式着色调试建议先缓存导出，再接专用节点 [Pyro Bake Volume](05A-5-Pyro源、栅格化与后处理.md#s-a0fe04087)。
- **Karma CPU**：支持旧材质系统，使用 [Pyro Shader](../节点与术语速查.md#p-3bdbfeb08e)（更早期曾有 `Pyro Shader - Classic`、`Billowy Smoke`、`Wispy Smoke`，后两者已移除）。
- **Karma XPU**：须使用兼容 XPU 的 [XPU Pyro Preview](../节点与术语速查.md#p-c94f564564)（或 MaterialX 体积着色器）。

返回主章：[Pyro烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
