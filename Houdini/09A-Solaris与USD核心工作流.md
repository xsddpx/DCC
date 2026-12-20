[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 09A · Solaris 与 USD 核心工作流（深度专题）

[USD 定位与非破坏性协作架构](#s-e32261774) · [USD 核心数据模型与 Primvars](#s-6dee59973) · [Scene Graph Details 7 色图例与 Layer / Stage 检视](#s-6331f34cb) · [Composition 合成引擎、LIVRPS 优先级与 Specifiers](#s-998bea167) · [SOP → LOP（Solaris）导入规范与两大核心避坑](#s-6028b0162) · [外部 MaterialX（.mtlx）导入 Solaris 5 步法](#s-53b6e3f0e)

> [!NOTE]
> **本章定位**
> 全面系统整合 **USD（Universal Scene Description）底层数据模型**、**Scene Graph Tree 与 Scene Graph Details 7 色图例**、**Layer 与 Stage 运行机制**、**LIVRPS 合成弧优先级与 Specifiers**、**`SOP Import` 资产命名与文件防膨胀大坑**，以及 **外部 `.mtlx` 材质导入**。
> - 材质节点对照、Karma XPU 极简出图、体积着色与 Redshift 规范见姊妹篇 **[材质(SHOP→MAT)与Karma渲染速通](09-材质-SHOP-MAT与Karma渲染速通.md)**；
> - LOP 视口 `Render` 标签页（ROI / 降采样）与第三方 Hydra 环境变量 `PXR_PLUGINPATH_NAME` 见 **[界面、快捷键、工程与环境变量](01-界面、快捷键、工程与环境变量.md)**。

---

<a name="s-e32261774"></a>

## 一、USD 定位与非破坏性协作架构

**USD（Universal Scene Description）** 由 Pixar 开源，专为跨部门、跨软件稳健且可扩展地交换与非破坏性叠加组装大型 3D 场景而设计。Houdini 的 **Solaris（LOPs / `/stage`）** 则是原生直接操作 USD 场景图的灯光、布景与 LookDev 工作台。

| 维度 | 传统烘焙管线（OBJ / ABC / FBX） | 现代 USD / Solaris 非破坏性管线 |
| :--- | :--- | :--- |
| **部门交接方式** | 上游改动模型/动画后，需整包重新烘焙覆盖，下游常须重连材质与灯光 | 模型、绑定、动画、特效、LookDev、灯光各部门向**独立 Layer 写入意见（Opinions）** |
| **场景组装** | 静态全量导入内存，重资产极易卡死 | 合成引擎在内存动态计算 **Stage**，支持 **Payloads** 按需延迟加载/卸载 |
| **上游更新同步** | 手动重导替换 | 指针引用与 Layer 叠加，上游更新落盘文件，下游重开 Stage 自动同步 |

```mermaid
flowchart LR
    subgraph Layers["各部门独立 USD Layer（落盘文件 .usd / .usdc / .usda）"]
        L1["Model Layer (静态拓扑与 UV)"]
        L2["Anim / FX Layer (稀疏动画与 Time Samples)"]
        L3["LookDev Layer (MaterialX 材质绑定 Over)"]
        L4["Lighting Layer (灯光与 Render Settings)"]
    end
    L1 --> CE["USD Composition Engine (按 LIVRPS 优先级解析)"]
    L2 --> CE
    L3 --> CE
    L4 --> CE
    CE --> ST["Runtime Stage (内存动态场景视图，不单独存盘)"]
    ST --> HD["Hydra 视口 / Karma XPU / 第三方渲染器"]
```

---

<a name="s-6dee59973"></a>

## 二、USD 核心数据模型与 Primvars

**看图**　按完整 prim 路径定位对象，检查层级和属性。组合多个图层后，还要看最终值来自哪个意见。

| USD 层级 | 属性视图 |
| :---: | :---: |
| ![USD 层级](../media/66ce89a65dbea5.png) | ![属性视图](../media/a5394d50657c5e.png) |

<a name="s-b0531dd1d"></a>

### 1. 五大核心概念
| 核心概念 | 英文 / Solaris 入口 | 核心定义与实战细节 |
| :--- | :--- | :--- |
| **图元容器** | **`Prim` (Primitive)** | USD 中的基本对象容器（模型、灯光、相机、材质、Xform、Scope 等），按树形层级组织于左下角 **Scene Graph Tree**；一个 Prim 可包含任意子 Prim |
| **架构类型** | **`Schema`** | 定义 Prim 的类型及其应具备的属性集合，对应 Scene Graph Tree 的 **`Primitive Type`** 列（如 `Mesh`、`SphereLight`、`Camera`）。在 LOP 下放 `Primitive` 节点可浏览全部内置 Schema；支持**自定义扩展 Schema** 无损表达专有 3D 概念 |
| **命名空间** | **`Namespace`** | Prim 在层级树中的唯一路径（同一 Stage 内绝对唯一，可同名但路径不同，如 `/Forest/Tree1/Trunk` 与 `/Forest/Tree2/Trunk`）。全场景以伪根 **PseudoRoot `/`** 为总父级 |
| **属性组** | **`Properties`** | 分为两类：<br>1. **`Attributes`**：存储具体数值的数据属性（如 `points`、`normals`、`faceVertexCounts`、`faceVertexIndices`）；<br>2. **`Relationships`**：指向其他 Prim 或 Property 的**指针引用**（如材质绑定、灯光链接），在 Scene Graph Details 中以**红色**标出 |
| **元数据** | **`Metadata`** | 依附于 Prim / Property 的极轻量级描述信息（如 `typeName`、`documentation`、Specifier、Kind）。**硬规则：仅支持静态值，绝不可随时间动画化（不支持 Time Samples）** |

<a name="s-33e818412"></a>

### 2. `Primvars`（Primitive Variables）
* 命名带 **`primvars:`** 前缀，等价于 Houdini 中可跨顶点/面插值的几何属性（如 SOP 的 `@Cd` 映射为 `primvars:displayColor`，`@uv` 映射为 `primvars:st`），渲染器可直接读取并覆写材质参数。
* **属性瘦身习惯**：在 `SOP Import → Import Data → Attributes` 中显式排除渲染不需要的中间属性（如 `* ^rest ^v ^temp*`），避免冗余 Primvars 污染 USD 文件体积。

---

<a name="s-6331f34cb"></a>

## 三、Scene Graph Details 7 色图例与 Layer / Stage 检视

<a name="s-2f37cbe5a"></a>

### 1. Scene Graph Details 属性值 7 色图例（调试必背）
在 Solaris 右下角 **Scene Graph Details** 检查任意 Prim 属性时，数值颜色直接揭示其底层存储方式与开销：

| 颜色 | 英文类型 | 含义与工程特性 |
| :--- | :--- | :--- |
| **灰色** | **No Value** | 属性已在 Schema 中声明，但当前未赋任何值 |
| **橙色** | **Fallback Value** | Schema 隐含提供的默认值（**未显式写入文件**） |
| **蓝色** | **Default Value** | 显式写入的**静态**常数值（不随帧变，体积最小） |
| **绿色** | **Time Samples** | 随时间变化的**动态**采样值（支持运动模糊线性插值；静态拓扑变绿即文件膨胀警报） |
| **紫色** | **Value Clips** | 外部时间切片序列文件按需流式读取（大解算缓存常用） |
| **靛青色** | **Computed Value** | 运行时实时计算的只读派生值（如 Bounding Box `extent`） |
| **红色** | **Relationship** | 指向其他 Prim / Property 路径的指针关系（如 `material:binding`） |

<a name="s-1373660b2"></a>

### 2. Layer 文件格式与 Stage 检视神技
* **三大 USD 扩展名**：
  - **`.usda`**：纯文本 ASCII 格式，人类可读、便于 Git Diff 与手改调试，但文件体积大、解析慢。
  - **`.usdc`**：Crate 二进制格式，体积紧凑、支持零拷贝内存映射，加载极快（*注：正确扩展名为 `.usdc`，切勿误拼为 `.sudc`*）。
  - **`.usd`**：通用容器扩展名，底层既可封装 ASCII 也可封装二进制 Crate（生产交付最常用）。
* **`Stage`（舞台）的运行时本质**：Stage 是合成引擎根据所有 Layer 与合成弧在**内存运行时动态计算**出的完整场景视图——**Stage 本身不单独存盘，落盘的是各个独立 Layer 文件**。
* ** 两大排错必用右键菜单**：在任意 LOP 节点上右键：
  1. **`Inspect Active Layer`**：仅查看当前活跃层写入的增量意见（最干净，排查“我这个节点到底改了什么”首选）；
  2. **`Inspect Flattened Stage`**：查看全部合成弧展平解析后的最终完整 USD 文本。

---

<a name="s-998bea167"></a>

## 四、Composition 合成引擎、LIVRPS 优先级与 Specifiers

<a name="s-b5c9537cc"></a>

### 1. LIVRPS 合成弧强度顺序
当多个 Layer 对同一个 Prim 或属性同时发表意见时，USD 合成引擎严格按 **LIVRPS** 从强到弱裁决（高优先级无条件覆写低优先级）：

$$\text{Local (L)} > \text{Inherits (I)} > \text{Variant Sets (V)} > \text{References (R)} > \text{Payloads (P)} > \text{Specializes (S)}$$

```mermaid
flowchart LR
    L["L · Local (Sublayer / Layer Stack 最强)"] --> I["I · Inherits (模板基类强继承)"]
    I --> V["V · Variant Sets (变体集切换)"]
    V --> RL["Relocates (命名空间无损重定向)"]
    RL --> R["R · References (外部资产引用)"]
    R --> P["P · Payloads (延迟按需加载引用)"]
    P --> S["S · Specializes (弱默认基类最弱)"]
```

<a name="s-5f543e632"></a>

### 2. 核心合成弧实战解析
| 合成弧 | 优先级归属 | 核心特性、优势与避坑 |
| :--- | :---: | :--- |
| **`Sublayer` & `Layer Stack`** | **Local (L)** | • 类比 Photoshop 图层叠放，强层覆写弱层，且遵循**「任何意见强于无意见」**（上层未碰的属性自动透传下层）。<br>• **Houdini `Sublayer` 节点输入口强度方向**：**右端输入口强于左端输入口**（或按参数列表顶部/右侧更强，切勿与常规 `Merge` 顺序混淆）。<br>• **性能最快**，且是**唯一支持静音（Mute）的合成弧**：通过 **`Configure Stage → Mute Layers = Set layers to mute`** 临时屏蔽特定部门的层。<br>• *限制*：同一层不能重复 Sublayer 两次，且无法在 Sublayer 时对 Prim 改名。 |
| **`Inherits`** | **I** | 指向一个 `Class` 抽象基类 Prim，用于跨场景批量统一覆写同类资产属性（强于 Variant / Reference 内部意见）。 |
| **`Variant Sets`** | **V** | 在同一 Prim 下封装多套可切换变体（如高/低模、不同材质配色、受损状态），运行时仅激活选中分支。 |
| **`Relocates`** | *命名空间重排* | 在不修改源资产文件的前提下，对已引用/合成进来的层级执行无损路径迁移与重命名（现代 OpenUSD 重要补充能力）。 |
| **`References`** | **R** | 瞄准外部 USD 资产的特定 Prim（默认 **`DefaultPrim`**）挂载到当前 Stage 的指定 Namespace 路径下。<br>• **核心优势**：支持**重命名与多次重复引用**（例如将同一棵树引用为 `/Forest/Tree1`、`/Forest/Tree2`），始终保持源指针同步更新。 |
| **`Payloads`** | **P** | 本质是**可延迟按需加载/卸载（Load / Unload）的 Reference**。在大型场景布景或 LookDev 时，打开 Stage 可先不加载 Payload，仅手动加载需要查看的资产，防止爆内存。 |
| **`Specializes`** | **S** | 类似 `Inherits` 的弱继承基类——仅在没有其他更强意见时作默认兜底（最弱）。 |

<a name="s-80937ff4b"></a>

### 3. `Specifiers`（说明符）三元对比
| Specifier | 语义 | 工程用途与行为 |
| :--- | :--- | :--- |
| **`Def`**（Define） | 正式定义 | 创建一个实体 Prim（模型、灯光、相机等资产源文件主力）。 |
| **`Over`**（Override） | 推测性覆盖 | **仅对已存在的 Prim 进行非破坏性意见叠加**；若目标路径 Prim 不存在则不会实例化出实体，是材质/灯光/微调部门层的标准写法。 |
| **`Class`** | 抽象模板 | 定义不可渲染的抽象基类模板，专门配合 `Inherits` 或 `Specializes` 实现全局批量联动修改。 |

---

<a name="s-6028b0162"></a>

## 五、SOP → LOP（Solaris）导入规范与两大核心避坑

<a name="s-14330e468"></a>

### 1. 必踩大坑 1：Default Values vs Time Samples 文件体积爆炸
* **现象与根因**：只要上游 SOP 网络存在**任何时间依赖**（哪怕只是静态几何体经过了一个含 `$F` 的节点），`SOP Import` 默认设置 **`Author Time Samples = If SOP is Time Dependent`** 会将**所有属性——包括完全不变的多边形拓扑 `faceVertexCounts` 和 `faceVertexIndices`——逐帧写入绿色 Time Samples**！结果导致 USD 缓存体积暴涨数十倍且读取极卡。
* **✅ 正确优化 3 步法**：
  1. **全静态资产**（建筑、静态道具）：将 `Author Time Samples` 设为 **`Never`**，全部写入蓝色静态 `Default Values`。
  2. **动静混合资产**：勾选 **`Set Default Values`**，显式指定保持静态的属性列表（如 `primvars:st`、自定义静态标记）。
  3. **拓扑不变的形变动画**（角色动画、布料、点变形）：除设置普通静态属性外，**必须额外将 `Topology Attributes` 设为 `Static`**，否则 `faceVertexCounts` 与 `faceVertexIndices` 仍会按帧重复落盘！

<a name="s-408e371fe"></a>

### 2. 必踩大坑 2：命名空间预处理 & `Subset Groups` 无可见性开关坑
* **杜绝无意义的 `mesh_0`**：在 SOP 的 **Primitive 层级** 预先创建 **`s@name`**（自定义节点名）或 **`s@path`**（自定义完整层级路径，如 `"/Props/Chair/Leg"`），两者可混用。未设置 `name`/`path` 的几何体将退回 `SOP Import` 默认路径并生成 `mesh_0`。
* **🚨 慎用 `Subset Groups`（强烈不推荐）**：
  - 虽可在 `SOP Import → Import Data` 中勾选 **`Subset Groups`** 将 SOP 的 Primitive Group 导入为 Mesh 下的 `GeomSubset` 子对象，但 **`GeomSubset` 在 Scene Graph Tree 中没有独立的可见性开关（蓝色小眼睛）**，极不利于资产分层隐显与渲染管理！
  - **最佳实践**：在 SOP 阶段就先把需要独立拆分控制的 Group 转换为 **`s@path` 或 `s@name`** 属性，导入 Solaris 为独立 Mesh Prim。

<a name="s-707f56fbe"></a>

### 3. LOP 内联 SOP 与高频核心节点速查
| 节点 | 核心职责与避坑 |
| :--- | :--- |
| **`SOP Create`** | 在 LOP 内直接内建 SOP 网络并自动导入当前 Stage（支持与 `Instancer` LOP 组合替代已废弃的 OBJ `Instance`） |
| **`SOP Modify`** | 将当前 Stage 中的 USD Prim 临时转为 SOP 几何体进行程序化编辑，完成后自动转回 USD 覆盖（Override）回 Stage |
| **`Instancer` LOP** | Solaris 标准海量实例化节点（原生支持 PointInstancer） |
| **`Material Library` + `Assign Material`** | `Material Library` 须先载入/确认生成材质 Prim 后，下游 `Assign Material` 才能绑定（支持 USD Preview / MaterialX / Karma 3 套 Builder） |
| **`Render Geometry Settings`** | 控制细分、运动模糊、可见性、Holdout 等逐物体渲染参数（**替代仅 Mantra 有效的 OBJ `Geometry → Render` 面板**） |
| **`Configure Stage`** | 控制 Layer 静音（`Mute Layers`）、默认 Prim 与 Payload 加载规则 |

---

<a name="s-53b6e3f0e"></a>

## 六、外部 MaterialX（`.mtlx`）导入 Solaris 5 步法

将外部软件（如 Substance / Quixel / 材质库）导出的 `.mtlx` 文件导入 Solaris 并正常编辑分配：
1. 在 `/stage` 建 **`Sublayer`** 节点加载 `.mtlx` 文件。
   > [!warning] 极易踩坑
   > Houdini 文件选择框默认过滤隐藏 `.mtlx` 扩展名——必须在文件名栏**手动输入 `*` 通配符**才会显示出 `.mtlx` 文件！
2. 下游建 **`Edit Material Network`**，把 Scene Graph Tree 中带材质图标的对象拖入 `Material Path`。
3. 点击 **`Load`** 载入内部节点网络。
4. 双击进入内部，**点亮目标材质节点的 Display Flag**。
5. 将内部材质节点复制进你的目标 **`Material Library`**，即可通过 `Assign Material` 正常分配给任意 Prim。

*(后续 MaterialX 节点对照、Karma XPU 渲染采样、AI 降噪与体积着色请继续阅读 **[材质(SHOP→MAT)与Karma渲染速通](09-材质-SHOP-MAT与Karma渲染速通.md)**。)*

> [!TIP]
> **导入 MaterialX 后材质找不到**
> 旧文件选择框可以把过滤条件改为 `*` 查找 `.mtlx`。加载后从场景树挑选材质 Prim 的路径填进 Edit Material Network，检查加载后的输出端和贴图路径，再绑定到目标几何。

> [USD 图层、SOP 导入与 MaterialX](topics/09A-1-USD图层、SOP导入与MaterialX.md)

## 相关专题

- [USD 图层、SOP 导入与 MaterialX](topics/09A-1-USD图层、SOP导入与MaterialX.md)

---

[← 材质(SHOP→MAT)与Karma渲染速通](09-材质-SHOP-MAT与Karma渲染速通.md) · [HDA数字资产、MPlay与常见问题 →](10-HDA数字资产、MPlay与常见问题.md) · [Houdini 目录](README.md) · [DCC](../README.md)
