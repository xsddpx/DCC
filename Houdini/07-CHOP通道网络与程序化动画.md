[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01B-Houdini快捷键速查.md)

# 07 · CHOP 通道网络与程序化动画

[CHOP 核心架构：Sample Rate、Units 与 Time Slice](#s-de42a7ff5) · [CHOP 核心节点家族全表](#s-262751cb8) · [四大高频实战工作流](#s-8513e6548)

> [!NOTE]
> **本章定位**
> **CHOP (Channel Operators)** 是 Houdini 的 **1D 时间序列与通道信号处理引擎**。在无需昂贵物理模拟的场景中，CHOP 可以用毫秒级算力完成音频频谱可视化、弹簧/滞后惯性、镜头震动、触发式光影和波浪式延迟动画。

---

<a name="s-de42a7ff5"></a>

## 一、CHOP 核心架构：Sample Rate、Units 与 Time Slice

进入 `/ch` 或 SOP 内的 `CHOP Network`，切换到 **Motion FX View**：
1. **Channel（通道）**：一根随时间变化的 1D 数值曲线（如 `tx`、`ty`、`chan0`、`band1`），单个 CHOP 节点可同时承载数百条通道。
2. **Sample Rate（采样率）**：默认等于工程帧率（24fps）；导入 `.wav` 音频时常为 `44100Hz`，传回 SOP 驱动模型前务必用 **`Resample`** 降采样至工程帧率，避免无谓算力浪费。
3. **Time Slice（时间切片）**：在节点 `Common` 标签可开关。开启时仅算当前帧附近极小时间窗（适合实时交互）；做整段音频频谱分析、曲线反转或 Lag 预计算时通常**关闭 Time Slice**（一次算完全时间轴）。

> [!TIP]
> **有曲线却驱动不了参数**
> Display 负责把通道画到查看器，Output 选定网络输出，Export 才按通道名或映射导出到参数。曲线可见而物体不动时，先查目标路径与 Export，再查锁定的通道是否还在用旧缓存。

> [查看 CHOP 图标对照](topics/01-1-网络上下文、节点标志与烹饪.md#s-45cf4ae5d)

---

<a name="s-262751cb8"></a>

## 二、CHOP 核心节点家族全表

| 类别 | 节点名 | 核心功能与用法 |
| :--- | :--- | :--- |
| **信号源** | `File` | 导入 `.wav` / `.mp3` 音频或 `.chan` / `.bclip` 动作曲线 |
| | `Wave` | 生成正弦、方波、三角波、锯齿波（周期律动） |
| | `Noise` | 生成平滑随机波形（手持相机晃动、火焰闪烁） |
| | `Fetch` | 抓取场景中任意节点（OBJ/SOP/Light）已 K 好的关键帧曲线 |
| | `Geometry` | **SOP → CHOP 桥梁**：把 SOP 所有点的 `@P` 或任意属性转为独立通道曲线 |
| | `Constant` | 创建静态常量通道 |
| **滤波与音频** | **`Lag`** | **平滑与过冲神器**：`Lag1/Lag2` 柔化阶跃跳变，`Overshoot` 产生自然过冲惯性 |
| | **`Spring`** | **物理弹簧振子**：`Spring Constant`（弹力）+ `Damping Constant`（阻尼），比 DOP 快千倍 |
| | **`Spectrum`** | **音频频谱分析**：把声波拆为低音（Bass）到高音的多频段能量柱，推荐 **`Logarithmic`** 对数模式 |
| | **`Envelope`** | 提取音频音量包络轮廓，过滤高频声波震荡只留节奏起伏 |
| | **`Trigger`** | **阈值触发器**：曲线超过 `Trigger Threshold`（如鼓点峰值 > 0.7）时输出标准 ADSR 脉冲 |
| | `Math` / `Limit` | 多通道加减乘除、限幅（Clamp/Loop/Zigzag） |
| | `Shift` / `Stretch` | 时间轴整体平移（延迟）或拉伸缩放（变速） |
| **命名与循环** | `Rename` / `Delete` | 通配符重命名（如 `chan*` → `cube*/ty`） |
| | `ForEach` | **资料避坑**：CHOP `ForEach` 的 `Channel Group` **不支持 `[]` 语法，也不能直接写 `*`**，必须写成 `chan*` 形式；循环变量用 `ch()` 读内部 `For` 节点的 `Current Loop Index`！ |

---

<a name="s-8513e6548"></a>

## 三、四大高频实战工作流

<a name="s-e6ac17ea0"></a>

### 实战 1：音频频谱驱动 3D 矩阵（Audio Visualizer）
1. `CHOP Network` 内：`File`（载 `.wav`）→ **`Spectrum`**（`Logarithmic`，设频率如 `20Hz ~ 8000Hz`）→ `Resample`（降为 24fps 并匹配柱子数量）→ **`Lag`**（柔化抖动）→ `Math`（乘缩放系数）。
2. 回到 SOP：建 32 个点（`Line` 或 `Grid`）→ 接 **`Channel SOP`**（`Method` 选 `Static` 或 `Animated`，`CHOP` 指向 `OUT`，`Attribute Scope = P`，将通道映射到 `ty`），3 个节点搞定专业音频可视化！

<a name="s-142d1ab0e"></a>

### 实战 2：一键 Motion FX 物理惯性（零代码）
在任意已经 K 好关键帧的参数上（如方块位置 `tx`、灯光亮度）：**右键参数 → Motion FX → `Lag` / `Spring` / `Noise` / `Cycle`**。Houdini 自动在后台建好 `CHOP Network` 并点亮橙色 **Export Flag** 覆盖原参数，直接拉滑条调回弹即可。

<a name="s-840fa1525"></a>

### 实战 3：参数表达式与波浪延迟跟随（`chop()` / `chopf()`）
不想用 Export Flag 强制覆盖参数时，在任意参数框写：
- 读取当前帧值：`chop("/obj/geo1/chopnet1/OUT/chan0")`
- **按时间偏移读取（延迟跟随神技）**：
  ```text
  chopf("/obj/geo1/chopnet1/OUT/chan0", $F - 5)
  ```
  在循环或每个物体上将偏移量设为 `-$PT * 2`，立刻做出丝滑的多物体波浪接力动画！

<a name="s-a560ad9bf"></a>

### 实战 4：音频鼓点触发相机震动与灯光爆闪
`File` → `Envelope` → **`Trigger`**（设定鼓点阈值与衰减时长）→ 乘以 `Noise` 振幅 → Export 到相机的 `rx`/`ry`/`rz` 或灯光强度，爆炸声一响镜头自动产生真实的冲击波震动与自然衰减。

---

[← COP · Copernicus与图像处理](06-COP-Copernicus与图像处理.md) · [TOP(PDG)任务自动化与Wedge变体 →](08-TOP-PDG任务自动化与Wedge变体.md) · [Houdini 目录](README.md) · [DCC](../README.md)
