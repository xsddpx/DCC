[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# USD 图层、SOP 导入与 MaterialX

本专题系统梳理 USD 在 Houdini Solaris（LOP）中的核心概念与工作流，涵盖 Prim、Schema、Primvars、Layer 合成与意见强弱规则，以及 SOP 对象入栈与 `.mtlx` 材质导入的实操步骤。

[一、USD 舞台、图元与 Schema](#s-0e14d13c3) · [二、属性、Primvars 与图层格式](#s-be73897aa) · [三、图层组合、Sublayer 与 Reference](#s-9e755cb9b) · [四、Payload 装载与 LIVRPS 强度顺序](#s-f17d2b6e5) · [五、将 SOP 对象导入 LOP](#s-3a37f7e6b) · [六、将 MaterialX (.mtlx) 导入 Houdini](#s-ffda6cf4b)

---

<a name="s-0e14d13c3"></a>

## 一、USD 舞台、图元与 Schema

**USD（Universal Scene Description）** 是用于稳健、可扩展地交换与组装多资产大型三维场景的开放格式与软件框架。

<a name="s-c4a698fc9"></a>

### 1. Prim（图元）

**Prim** 是 Primitive 的缩写，代表场景中的一个对象（如相机、模型、灯光、材质等）。可以将 Prim 理解为一个容器，USD 在其中保存描述该对象的所有信息。

USD 允许按层次结构组织 Prim（类似 Maya 大纲或 Houdini 场景树），一个 Prim 可以包含其他 Prim 作为子级。在 Houdini 默认的 Solaris 布局中，左下角的 **Scene Graph Tree** 面板即可查看 Prim 的层级结构。

| Prim 层级示例（树结构） | Solaris 中的 Scene Graph Tree |
| :---: | :---: |
| ![Prim 层级概念图](../../media/66ce89a65dbea5.png) | ![Solaris Scene Graph Tree 面板](../../media/a5394d50657c5e.png) |

<a name="s-b5230ecdf"></a>

### 2. Schema（架构）

**Schema** 定义了 Prim 的类型及其包含的数据，用于区分不同类型的对象（例如什么是灯光、什么是网格模型）。只有符合特定架构的 Prim 才能被 USD 正确识别。

- **查看方式**：在 Scene Graph Tree 的 `Primitive Type` 列中可直接查看各 Prim 的 Schema 类型。
- **创建与浏览**：在 LOP（Stage / Solaris）层级创建 [Primitive LOP](../节点与术语速查.md#p-6c973ed1c6) 节点即可浏览与创建各类内置 Schema。
- **可扩展性**：USD 支持自定义 Schema。当某款三维软件拥有 USD 尚未内置的概念时，可通过定义新架构让 USD 识别并承载任意三维数据。

<a name="s-0449e1003"></a>

### 3. Namespace（命名空间）

**Namespace** 是在层次结构中唯一标识一个 Prim 的路径（Prim Path）。虽然不同层级下的对象可以同名，但在单个场景中，完整 Namespace 路径永远唯一，这是 USD 准确寻址的依据。

| 同名对象需位于不同 Namespace 路径下 | PseudoRoot 根路径示意图 |
| :---: | :---: |
| ![同名对象与不同 Namespace 路径](../../media/a224808271d50e.png) | ![USD PseudoRoot 伪根路径](../../media/aa05263a1d4087.png) |

每个场景都包含一个伪根 [PseudoRoot](https://graphics.pixar.com/usd/release/glossary.html#usdglossary-pseudoroot)，它是所有顶层 Prim 的父级，路径写作 `` `/` ``。

<a name="s-bc6c88db2"></a>

### 4. Properties（Attributes 与 Relationships）

Properties 是构成 Prim 数据的基本单元，主要分为 **Attributes（属性）** 与 **Relationships（关系）** 两类：

| 类型 | 作用与特点 | Houdini 中的表现 |
| :--- | :--- | :--- |
| **Attributes** | 存储具体数值或数组数据，与 Houdini 属性类似 | 选中 Prim 后在 Scene Graph Details 面板中查看名称、类型与数值 |
| **Relationships** | 指向其他 Prim 的指针，用于建立对象关联（如模型与材质、几何与代理） | 在 Scene Graph Details 面板中以**红色**高亮标明 |

![Properties 分类结构](../../media/b3707a84b7eaf2.png)

*Properties 由 Attributes 与 Relationships 两部分构成*

| 在 Scene Graph Details 中查看 Properties | 在右侧拉框查看具体属性值 |
| :---: | :---: |
| ![Scene Graph Details 查看 Properties](../../media/fc5f8949fa9a43.png) | ![拉框查看 Properties 具体属性值](../../media/9f0bad04123989.png) |

<a name="s-251edc0eb"></a>

### 5. Metadata（元数据）

Prim 与 Properties 都可以附带 **Metadata（元数据）**，它是轻量级的描述信息，包含 Prim 类型、属性数据类型（`typeName`）以及注释说明（`documentation`）等。虽然支持编写自定义元数据，但元数据**只能是静态值，不支持时间采样动画**。

| Metadata 构成示意图 | 在 Houdini 中查看 Metadata |
| :---: | :---: |
| ![USD Metadata 概念示意图](../../media/9435cc01ca9620.png) | ![Houdini 中查看 Metadata 面板](../../media/8932e0ac83cbff.png) |

---

<a name="s-be73897aa"></a>

## 二、属性、Primvars 与图层格式

<a name="s-a086d9428"></a>

### 1. 内置 Attribute 与 Schema 约束

如同 Houdini 使用 `v@Cd` 表示颜色、`v@N` 表示法线，USD 也有一套内置命名规范。[SOP Import](../节点与术语速查.md#p-434dce0dce) 节点会自动将 Houdini 属性翻译为对应的 USD 内置属性：

![USD 常见内置属性对照表](../../media/9f3cd3384e8644.png)

*Houdini 属性与 USD 内置属性对应关系*

Schema 决定了某一类 Prim 必须具备的属性集合。例如：创建 Mesh 时，Schema 会保证生成 `points`、`normals` 以及拓扑属性 `faceVertexCounts`、`faceVertexIndices`；创建 DomeLight 时，Schema 会保证生成 `color`、`colorTemperature` 等属性。

#### 数据类型（Types）

USD 属性数据分为五类：**Float**、**Integer**、**String**、**Vector**、**Arrays**。可在 Scene Graph Details 面板直接查看类型标记，或点击属性查看其 `typeName` 元数据（例如 `3f[]` 表示三维浮点数组）。

![USD 属性数据类型与 typeName 元数据](../../media/0c148ae8d50944.png)

*在细节面板中查看属性的 `typeName` 类型定义*

### 2. Primvars（图元变量）与插值

除 Schema 内置属性外，自定义属性或从 Houdini 带入的额外几何属性统称为 **Primvars（Primitive Variables）**，在 USD 属性列表中通常带有 `primvars:` 前缀。

- **对应关系**：在 Houdini 中，Primvars 等同于 Geometry Attribute，支持插值，常用于驱动或覆盖材质参数。
- **过滤导入**：[SOP Import](../节点与术语速查.md#p-434dce0dce) 默认将全部额外属性转为 Primvars；若需排除无用属性，可在 **Import Data -> Attributes** 中填写排除规则。
- **插值层级（Interpolation）**：与 Houdini 的 `point` / `vertex` / `prim` / `detail` 层级对应，USD 按插值方式命名区分。

![USD Primvars 插值层级与 Houdini 属性层级对照](../../media/2ca67e09e8f11c.png)

*Primvars 插值方式与 Houdini 几何属性层级对照*

### 3. Default vs Time Samples 与属性值状态

USD 区分静态值（**Default**）与动态时间采样值（**Time Samples**），两者存储方式不同：

![Default 静态值与 Time Samples 动态值存储对比](../../media/aacf4a297d653c.png)

*Default 与 Time Samples 数据存储差异*

> [!WARNING]
> **Time Samples 会显著增加 USD 文件体积**。若 SOP 几何体带有时间依赖标记（绿色小表），[SOP Import](../节点与术语速查.md#p-434dce0dce) 默认 `Author Time Samples = If SOP is Time Dependent`，会将全部属性写入时间样本。计算运动模糊时，USD 会在时间样本之间进行线性插值。

针对静态拓扑或静态属性（如静态 `f@test`），推荐按以下方式优化导入设置：

1. 若整套模型完全静态，可将 **Import Data -> Author Time Samples** 设为 **Never**，强制写入静态 Default 值。
2. 若模型部分动态、部分静态，保持默认并勾选 **Set Default Values**，手动指定保持静态的属性。
3. 拓扑属性（`faceVertexCounts` 和 `faceVertexIndices`）不受上述列表控制，需单独勾选 **Topology Attributes** 并设为 **Static**。

| 指定 Default Values 静态属性 | 拓扑不变且含静态属性时的推荐设置 |
| :---: | :---: |
| ![设置 Set Default Values](../../media/5d439ba1d150fe.png) | ![SOP Import 静态拓扑与静态属性设置](../../media/754f1de61f7128.png) |

在 **Scene Graph Details** 面板中，不同颜色代表不同的属性值来源与状态：

| 显示颜色 | 属性值类型 | 说明 |
| :---: | :--- | :--- |
| 灰色 | **No Value** | 未设置值 |
| 橙色 | **Fallback Value** | Schema 提供的隐含默认值，未被显式赋值 |
| 蓝色 | **Default Value** | 显式设置的静态默认值（无时间样本） |
| 绿色 | **Time Samples** | 随时间变化的动态采样值 |
| 紫色 | **Value Clips** | 来自外部 Value Clips 的时间采样值 |
| 靛青 | **Computed Value** | 只读计算值或系统自动推导值（如包围盒 `extent` / bbox） |
| 红色 | **Relationship** | 指向关联 Prim 的指针 |

<a name="s-f055f18ae"></a>

### 4. Layers（图层）与 USD 文件格式

**Layer** 是保存 Prim 与 Properties 的持久化容器，即磁盘上的 USD 数据文件。USD 支持三种扩展名，内部可通过转换器无损互转：

| 格式 | 全称与性质 | 特点与适用场景 |
| :--- | :--- | :--- |
| `.usda` | **USD ASCII** | 纯文本、人类可读，但体积较大、读取较慢，适合调试与学习 |
| `.usdc` | **USD Crate** | 二进制格式，不可直接文本阅读，但体积小、I/O 高效，适合生产资产 |
| `.usd` | **通用容器** | 底层可封装 ASCII 或 Crate 二进制，由 USD 自动识别与转换 |

在 Houdini 中查看 Layer 代码的两种方式：
1. 右键 LOP 节点选择 **Inspect Active Layer** 或 **Inspect Flattened Stage**。
2. 将场景保存为 `.usda` 文件后在外部文本编辑器查看。

![在 Houdini 中右键查看 Active Layer 或 Flattened Stage](../../media/76ada262dbbac8.png)

*右键 LOP 节点即可预览当前层或展平后的舞台数据*

---

<a name="s-9e755cb9b"></a>

## 三、图层组合、Sublayer 与 Reference

<a name="s-ca5e00120"></a>

### 1. Composition（合成）与 Stage（舞台）

**Composition（合成）** 是将多个独立 USD Layer 组装为统一场景的过程，当被引用层发生更新时，引用方会自动同步变化。

| 传统烘焙管线与 USD 引用管线对比 | 合成引擎与冲突解决 |
| :---: | :---: |
| ![传统管线每步烘焙导致无法回溯](../../media/bbc2d196118c00.png) | ![USD 多部门分意见写入同一场景](../../media/d46ff626261942.png) |

| 将内容从一个文件合成到另一个文件 | 修改被引用文件后的自动更新 |
| :---: | :---: |
| ![USD Layer 合成导入示意图](../../media/141f6a2cf06e9a.png) | ![上游层更新后下游自动同步](../../media/7aacf4d937c2e6.png) |

在传统流程中（如 OBJ / ABC / FBX），每次跨软件交接都会烘焙几何数据，上游修改后下游必须重新导入并重导出；而在 USD 管线中，模型、布局、动画、灯光等各部门只贡献各自 Layer 的“意见（Opinions）”，由 USD **合成引擎** 按规则解决同路径同属性的冲突（例如两层对同一个球的半径分别给出 `1` 和 `2`）。

![两层对同一 Prim 属性给出不同意见时的冲突解决](../../media/35082d1686dd75.png)

*同路径同属性出现冲突时，合成引擎依据强度规则裁决最终值*

<a name="s-ca6d0e3aa"></a>

**Stage（舞台）** 则是合成引擎在**运行时**整合所有 Layer 意见并解决冲突后生成的最终场景树。Stage 本身不单独以完整烘焙态落盘，只会在打开或计算图层堆栈时动态组装。

![Stage 运行时组装多个 Layer 生成场景树](../../media/e2bc82fe54f6ae.png)

*Stage 由多个 Layer 在运行时动态合成*

<a name="s-3d329a085"></a>

### 2. 六种合成弧（Composition Arcs）

USD 使用 **Composition Arcs（合成弧）** 描述层与层之间的组合关系，共有六种操作符：

1. **Sublayers（子层）** — 最核心，按堆栈叠层合并
2. **References（引用）** — 最核心，针对特定 Prim 挂载资产
3. **Payloads（有效载荷）** — 支持按需加载/卸载的延迟引用
4. **Variant Sets（变体集）** — 同一 Prim 下切换不同预设状态
5. **Inherits（继承）** — 从抽象基类 Prim 继承并全局广播修改
6. **Specializes（特化）** — 弱于本地意见的基准模板继承

![USD 六种合成弧关系示意图](../../media/8eecb36d15e80f.png)

*Composition Arcs 表达不同 Layer 之间的合成流向*

<a name="s-db9299a69"></a>

### 3. Sublayer 与 Layer Stack

**Sublayer** 是最简单高效的合成方式，类似 Photoshop 图层堆栈，按部门（模型 -> 动画 -> 特效 -> 灯光）自下而上叠加，**同名同路径属性直接覆盖**。

![Sublayer 图层堆栈示意图](../../media/fce50b6b7f9d92.png)

*Sublayer 类似平面软件中的图层堆叠*

[![Sublayer 同路径覆盖动画演示](../../media/08763c10fdabe2.jpg)](../../media/08763c10fdabe2.mp4)

*Sublayer 同路径属性覆盖演示（[查看 MP4 · 3.8 MB](../../media/08763c10fdabe2.mp4)）*

| 多部门 Sublayer 堆叠流程 | Houdini 中右强左弱覆盖示例 |
| :---: | :---: |
| ![多部门作品通过 Sublayer 合并](../../media/7674f7a768850b.png) | ![Sublayer 右侧意见强于左侧示例](../../media/06e14b23b4d472.png) |

在 Houdini 的 **Sublayer** 节点中，**右端输入的意见强于左端**（同例中左球半径 1 红色、右球半径 2 无颜色，合并后为半径 2 红色——任何有明确意见的层都强于未表达意见的层）。

#### Layer Stack（层堆栈）

**Layer Stack** 是层本身及其所有递归子层的有序集合。查看 `Shot.usda` 元数据时可见：第一部分是当前层本身的本地意见（红框，强度最高），第二部分是按序挂载的子层列表（黄框，排在上方者意见更强，绿箭头强于蓝箭头）。

| Layer Stack 树状结构 | USD 文件元数据中的 Layer Stack 顺序 |
| :---: | :---: |
| ![Layer Stack 结构示意图](../../media/be7145e7e47ffb.png) | ![Shot.usda 元数据中的本地意见与子层顺序](../../media/e156b8500473cb.png) |

> [!TIP]
> **Sublayer 调试与限制**：
> - Sublayer 不能多次合入同一层文件，且合成弧实际作用于 Layer Stack 而非孤立的单个 Layer。
> - Sublayer 是**唯一支持静音（Mute）**的合成弧：在下游连接 [Configure Stage](../节点与术语速查.md#p-badafe75d4) 节点，将 **Mute Layers** 设为 **Set layers to mute** 后即可勾选屏蔽特定子层，便于排查各部门贡献。

<a name="s-db1c78452"></a>

### 4. Reference（引用）

如果说 Sublayer 是整层叠加，**Reference** 则是“精挑细选”：它允许从外部 USD 文件中选取特定 Prim，挂载到当前图层指定的新 Prim 路径下，并支持**重命名与多次重复引用**（非常适合布景与资产组装）。

![Reference 将特定 Prim 挂载到目标路径](../../media/1ef40bef67f737.png)

*Reference 指向外部文件中的特定 Prim 并挂载到当前场景树*

[![Reference 挂载与重命名演示](../../media/d6e2803d2f402b.jpg)](../../media/d6e2803d2f402b.mp4)

*Reference 跨层引用特定 Prim 演示（[查看 MP4 · 3.0 MB](../../media/d6e2803d2f402b.mp4)）*

| 多次引用并重命名 Prim（Tree1 / Tree2） | 引用只是指针，上游修改仍会同步 | Reference 与 Sublayer 文件结构差异 |
| :---: | :---: | :---: |
| ![多次引用同一棵树并分别命名](../../media/6cdb01ee930449.png) | ![Reference 指针同步更新机制](../../media/8b7d1e89dbfd93.png) | ![Reference 与 Sublayer 结构区别](../../media/834aed0a66cb20.png) |

<a name="s-675adfe34"></a>

### 5. Specifiers（说明符）

除 Schema（类型）与 Namespace（路径）外，Prim 还具备第三个核心特征——**Specifier（说明符）**，用于决定合成过程中如何解释该 Prim：

![USD 三种 Specifier 说明符](../../media/2538f29c27a9f8.png)

*Prim 的三种 Specifier 类型*

| Specifier | 含义 | 适用场景 |
| :--- | :--- | :--- |
| **Def**（Define） | 定义并新建一个 Prim | 常规创建新几何体、灯光、相机等对象 |
| **Over**（Override） | 仅作为推测性覆盖容器 | 在不重新定义对象的前提下，对上游已有 Prim 覆盖属性意见（最弱说明符） |
| **Class** | 抽象类定义 | 作为 Inherits / Specializes 的模板基类，不直接作为可见场景对象渲染 |

---

<a name="s-f17d2b6e5"></a>

## 四、Payload 装载与 LIVRPS 强度顺序

<a name="s-b157e7ceb"></a>

### 1. Payloads（有效载荷）

**Payload** 本质上是一种**支持动态装载（Load）与卸载（Unload）的 Reference**。

- 在打开大型 USD 场景时，可先将所有 Payload 设为卸载状态，使其内部重型几何数据不进入内存，仅保留轻量级骨架或边界框，从而大幅提升布景、灯光调试与视口响应速度。
- 需要渲染或精修特定资产时，再按需 Load 对应的 Payload 即可。

<a name="s-8b8c762a2"></a>

### 2. LIVRPS 合成强度顺序

USD 合成引擎解决多个合成弧之间的意见冲突时，严格遵循 **LIVRPS** 从强到弱的优先级顺序：

| 缩写 | 合成弧类型 | 强度位置 |
| :---: | :--- | :--- |
| **L** | **Local**（当前 Layer Stack 的本地直接意见与 Sublayers） | 最强 |
| **I** | **Inherits**（继承关系） | 次强 |
| **V** | **Variant Sets**（变体集） | 中等偏强 |
| **R** | **References**（引用） | 中等偏弱 |
| **P** | **Payloads**（有效载荷） | 较弱 |
| **S** | **Specializes**（特化） | 最弱 |

---

<a name="s-3a37f7e6b"></a>

## 五、将 SOP 对象导入 LOP

为了让 SOP 几何体导入 LOP 后拥有规范的 Namespace 与命名（而不是系统默认的无意义名称 `mesh_0`），建议在 SOP 阶段完成以下预处理：

1. **自定义 Prim 名称**：在几何体 `prim` 层级预创建 `s@name` 属性并赋值，导入 LOP 后即可按该名称生成对应 Mesh Prim。
2. **自定义层级路径**：在 `prim` 层级预创建 `s@path`（可与 `s@name` 混用）指定完整层次路径。

| 使用 `s@name` 预处理命名 | 使用 `s@path` 指定层级路径 |
| :---: | :---: |
| ![SOP 中创建 s@name 属性控制 LOP 命名](../../media/0be814962e55e1.png) | ![SOP 中创建 s@path 属性控制 LOP 路径](../../media/339ad8cdf789ef.png) |

### 1. SOP Import 与组处理

在 LOP 中使用 [SOP Import](../节点与术语速查.md#p-434dce0dce) 节点导入时：
- 已设置 `s@name` / `s@path` 的图元会按约定路径呈现在 Scene Graph Tree 中；未设置的部分则落入节点默认路径并命名为 `mesh_0`。
- 若需保留 SOP 的 `prim` 分组，可在 **Import Data -> Subset Groups** 中指定组名。

![通过 Subset Groups 保留 SOP 分组](../../media/4fb5e18f447769.png)

*Subset Groups 可将 SOP primitive 组转为 USD GeomSubset*

> [!NOTE]
> 通常**不建议**依赖 Subset Groups 在 Mesh Prim 下创建子集，因为子集在 Scene Graph Tree 中没有独立的蓝色可见性开关（小眼睛），无法单独控制显示隐藏；更好的做法是在 SOP 中将分组转为 `s@path` 或 `s@name` 属性以拆分为独立 Prim。

### 2. SOP Create 与 SOP Modify

- **[SOP Create](../节点与术语速查.md#p-ab78109c73)**：直接在 LOP 内部创建子级 SOP 网络，建模结果会自动作为 USD 图元导入当前 Stage。
- **[SOP Modify](../节点与术语速查.md#p-355b8ab43f)**：将 LOP 场景中的 USD 几何体临时转换回 SOP 进行编辑，再将修改结果转回 USD 并以覆盖意见（Over）写回 Stage。

---

<a name="s-ffda6cf4b"></a>

## 六、将 MaterialX (.mtlx) 导入 Houdini

按以下步骤可将外部 `.mtlx` 材质文件导入 Solaris 并转化为可编辑材质网络：

1. 创建 [Sublayer](../节点与术语速查.md#p-7234f0088b) 节点加载 `.mtlx` 文件（在文件浏览器中需将过滤器设为 `*` 通配符才能看到 `.mtlx` 文件），加载后 Scene Graph Tree 中会出现对应材质层级。

![使用 Sublayer 加载 .mtlx 文件](../../media/2c1ee069317134.png)

*通过 Sublayer 节点导入外部 `.mtlx` 文件*

2. 创建 [Edit Material Network](../节点与术语速查.md#p-5c0f94f755) 节点，将带材质图标的 Prim 拖入 **Material Path** 参数栏。

| 拖入 Material Path | 确认材质路径 |
| :---: | :---: |
| ![将材质 Prim 拖入 Material Path](../../media/8663419fc921bc.png) | ![Material Path 填充后状态](../../media/7fd512efbb1f12.png) |

3. 点击参数面板中的 **Load** 按钮，等待节点解析并载入材质定义。

![点击 Load 加载 MaterialX 网络](../../media/219748fd30f413.png)

*点击 Load 将 `.mtlx` 节点树实例化到网络内部*

4. 双击进入 [Edit Material Network](../节点与术语速查.md#p-5c0f94f755) 节点内部即可看到加载进来的 MaterialX 节点图，顺手打开该材质的显示旗标（Display Flag）。

![进入内部查看加载的材质节点图](../../media/50eabafbe3b7b1.png)

*打开内部材质节点的显示标志*

5. 将内部材质复制到目标 [Material Library](../节点与术语速查.md#p-59519e02e8) 中，并指派给场景几何体即可使用。

![复制到 Material Library 并指派对象](../../media/1bedb725b8769e.png)

*转存至 Material Library 以便统一管理与赋材质*

返回主章：[Solaris与USD核心工作流](../09A-Solaris与USD核心工作流.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
