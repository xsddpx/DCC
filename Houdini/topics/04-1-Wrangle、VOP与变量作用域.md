[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Wrangle、VOP 与变量作用域

系统梳理 VEX 数据类型、属性与全局变量写法、Wrangle/Snippet 底层机制、SOP/DOP Wrangle 绑定参数、`Primitive Wrangle` 索引陷阱，以及 VOP 接口颜色与常用四元数节点。

[一、VEX 数据类型、属性与全局变量](#s-74b9abfef) · [二、Wrangle 与 Snippet 底层机制](#s-a8b98b806) · [三、SOP / DOP Wrangle 核心参数](#s-72a7d2e7d) · [四、Primitive Wrangle 中的 @ptnum 陷阱](#s-583309ac1) · [五、VOP 接口颜色与常用节点](#s-4dc149892)

---

<a name="s-74b9abfef"></a>
<a name="s-699a6ecbe"></a>

## 一、VEX 数据类型、属性与全局变量

VEX 原生支持多线程并行计算，在 Houdini 中主要用于几何体属性操作与着色。参考官方文档：[VEX 语言规范](https://www.sidefx.com/docs/houdini/vex/lang.html) · [几何属性说明](https://www.sidefx.com/docs/houdini/model/attributes.html)。

### 1. 保留关键字

```text
break, bsdf, char, color, const, continue, do, dict, else, export, false,
float, for, forpoints, foreach, gather, hpoint, if, illuminance, import,
int, integer, matrix, matrix2, matrix3, normal, point, return, string,
struct, true, typedef, union, vector, vector2, vector4, void, while
```

### 2. 数据类型与 `@` 属性类型前缀

在 Wrangle 中读写自定义属性需通过前缀指明类型（未写前缀时默认按 `float` 处理）：

| VEX 类型 | `@` 前缀 | 典型字面量 / 用途 |
| --- | --- | --- |
| `int` | `i@name` | 整数值，如 `-1`、`0`、`1` |
| `float` | `f@name` | 浮点数（默认类型），如 `-1.1`、`1.1` |
| `vector2` | `u@name` | 二维矢量（UV / 纹理坐标），如 `{0.1, 0.2}` |
| `vector` | `v@name` | 三维矢量（位置、方向、法线、颜色），如 `{0.3, 0.5, -0.5}` |
| `vector4` | `p@name` | 四维矢量（四元数、齐次坐标、RGBA），如 `{0.1, 0.2, -0.3, 0.4}` |
| `matrix2` | `2@name` | 2×2 矩阵（2D 旋转），如 `{{1, 0}, {0, 1}}` |
| `matrix3` | `3@name` | 3×3 矩阵（3D 旋转与缩放） |
| `matrix` | `4@name` | 4×4 矩阵（完整 3D 变换：位移、旋转、缩放） |
| `string` | `s@name` | 字符串（属性名、路径等），如 `"name"` |
| `array` | `i[]@name` 等 | 数组，前缀后加 `[]` |

### 3. 内置属性（Intrinsic）与通用属性（Common）

- **内置属性（Intrinsic Attributes）**：由几何体实时派生的计算值（如包围盒 `bounds`），在几何电子表格中默认隐藏。**无法用 `@` 快捷方式直接读取**，须使用 `primintrinsic()` 或 `detailintrinsic()`（不需要加 `intrinsic:` 前缀）；在 HScript 中则用 `prim("../volume1", 0, "intrinsic:bounds", 0)`。
- **通用属性（Common Attributes）**：Houdini 自动识别类型并赋予特定功能的内置属性，**无需声明前缀即可直接读写**：

| 类型 | 无需声明前缀的常用属性 |
| --- | --- |
| **整数（`int`）** | `@ptnum`（点号）、`@numpt`（总点数）、`@primnum`（图元号）、`@numprim`（总图元数）、`@vtxnum`（顶点号）、`@numvtx`（总顶点数）、`@elemnum`（当前元素号）、`@numelem`（元素总数）、`@id`、`@nextid`、`@pstate`、`@group_*`（打组，如 `@group_in = 1;`） |
| **浮点（`float`）** | `@pscale`、`@width`、`@Alpha`、`@Time`、`@Frame`、`@SimTime`、`@SimFrame`、`@TimeInc`（单帧步长 `1/$FPS`） |
| **三维矢量（`vector`）** | `@P`（位置）、`@N`（法线）、`@v`（速度）、`@Cd`（颜色）、`@up`、`@scale`、`@uv`、`@force`、`@accel`、`@torque`、`@rest` |
| **四维矢量（`vector4`）** | `@orient`（朝向）、`@rot`（额外旋转）、`@backtrack` |
| **字符串（`string`）** | `@name`、`@instance` |

### 4. 属性读取常用写法与高频入门函数

```c
// 直接读取当前输入与第二输入（input1）的同序号属性
float y = @P.y;
float r = @opinput1_Cd.x;          // 通用属性可省类型前缀
float c = v@opinput1_foo.y;        // 自定义属性必须标明类型前缀

// 按输入端口与元素序号读取属性
vector color = point(1, "Cd", 0);
vector pcol  = prim(1, "Cd", 0);
vector vcol  = vertex(1, "Cd", 0);
vector dcol  = detail(1, "Cd", 0);
```

| 阶段 | 高频函数与运算 |
| --- | --- |
| **基础运算与映射** | `rand()`（随机）、`ceil()`（向上取整）、`floor()`（向下取整）、`abs()`（绝对值）、`sqrt()`（平方根）、`sin()`、`set()`、`fit()` / `fit01()`、`chi()`、条件/逻辑运算符（`if`、`%`、`==`、`&&`、`||`）、`@group_name`（配合 [Autobind Groups by Name](#p-3826b07d03)） |
| **几何拓扑增删与组查询** | `addpoint()`、`removepoint()`、`removeprim()`、`setpointattrib()`、`removepointattrib()`、`setpointgroup()`、`setprimgroup()`、`removepointgroup()`、[inpointgroup](05B-5-Vellum属性表与课程笔记.md#p-bee6819915)()、`inprimgroup()`、`npointsgroup()`、`neighbourcount()`、`npoints()`、`primpoint()` |

| 常用函数示例 1 | 常用函数示例 2 |
| :---: | :---: |
| ![VEX 基础函数示例 1](../../media/d8775abbab74f7.png) | ![VEX 基础函数示例 2](../../media/5f6f074c78405d.png) |

---

<a name="s-a8b98b806"></a>

## 二、Wrangle 与 Snippet 底层机制

### 1. Wrangle、VOP 与 Snippet 的关系

- 早期版本的 Wrangle 内部是一个完整的 **Attribute VOP**，其 `VEXpression` 代码框绑定到内部的 **Snippet** 节点；新版精简了接口封装以提升性能，但本质仍是把代码片段包装补全为完整上下文的 VEX 程序，再编译为机器码执行。
- Houdini 在多个上下文中都提供 Wrangle：
  - **SOP**：[Attribute Wrangle](../节点与术语速查.md#p-8ba96e67ef)（含 [Point](../节点与术语速查.md#p-4a8cd8a21d) / [Primitive](../节点与术语速查.md#p-ea335d58de) / [Vertex Wrangle](../节点与术语速查.md#p-c91a5abb44) 预设）、`Deformation Wrangle`、`Rig Attribute Wrangle`（KineFX）、[Volume Wrangle](../节点与术语速查.md#p-8dce9c61f5)、`HeightField Wrangle`。
  - **DOP / CHOP**：`Geometry Wrangle`、[POP Wrangle](../节点与术语速查.md#p-abec5ab048)、`Gas Field Wrangle`、`Channel Wrangle`。
- **上下文差异**：操作对象不同，内置属性与可写能力也不同。例如 `Attribute Wrangle` 支持 `@ptnum`、`@primnum` 等 [索引属性](04-6-属性类别、索引与组.md#s-ee9c37c17) 且可直接通过 `@attr = val;` 新建属性；`Volume Wrangle` 没有点面索引，但提供 `@center`、`@size`、`@BB` 等体积属性，且不能直接用 `@` 创建新体素场。

> [!WARNING]
> **转义与 `$` 预处理陷阱**
> Wrangle 代码在送入 VEX 编译器前会先经过通道字符串展开：`$` 会触发 HScript 全局变量替换，`\` 会触发转义序列。需要在字符串中输出字面反斜杠或美元符时，使用 `chr(92)`（`\`）和 `chr(36)`（`$`）。编辑快捷键：**`Ctrl + E`** 弹出独立代码编辑器，**`Ctrl + Enter`** 提交并刷新结果。

### 2. 节点内隐蔽的 Snippet（单行框与多行 VEXpression）

- **单行表达式框（如 `Attribute Expression`）**：底层核心同样是 Wrangle，适合写单行无分号 VEX 表达式，并可对照自动生成的完整 VEX。按 `Ctrl + E` 或 `Alt + E` 可打开多行编辑器，多行时需用 `return` 返回结果（否则默认返回 `0`）。
- **多行 `VEXpression`（常见于 DOP 节点）**：如 [POP Color](../节点与术语速查.md#p-8bebf4dddd)、[POP Kill Awaken](05-2-POP发射、受力与碰撞.md#s-68601ee65) 等开启 `Use VEXpressions` 后，可直接把**节点自身内置参数**当局部变量修改（下拉菜单的 **Pass through** 预设会生成如 `wind = wind;` 来提示可用参数名）。
  - 示例：`color = rand(@id);` 或分分量修改 `t.x = t.x + 1;`。
  - 访问**用户自定义参数**仍需使用 [ch() 通道引用函数](04-4-条件分支、循环与通道读取.md#s-806fef217)。

### 3. 运行模式：串行 vs 并行

| 运行模式 | `Run Over` 设置 | 执行机制与输入要求 |
| --- | --- | --- |
| **串行模式** | `Detail (only once)` | 代码按自上而下顺序执行 1 次；可不接任何输入几何体 |
| **并行模式** | `Primitives` / `Points` / `Vertices` / `Numbers` | 在所有目标元素上并发执行（如 Box 的 8 个点同时执行）；至少需要存在对应元素输入 |

---

<a name="s-72a7d2e7d"></a>

## 三、SOP / DOP Wrangle 核心参数

关于跨层级属性转移的遍历规则，另见 [Wrangle 的遍历层级与点、面对应](05B-5-Vellum属性表与课程笔记.md#p-7fa69882ba)。

### 1. Attribute Wrangle（SOP）

参考文档：[Attribute Wrangle (SideFX)](https://www.sidefx.com/docs/houdini/nodes/sop/attribwrangle.html)

| Attribute Wrangle 主界面 | 绑定与高级选项卡 |
| :---: | :---: |
| ![Attribute Wrangle 参数界面 1](../../media/cbde20b0b5f695.png) | ![Attribute Wrangle 参数界面 2](../../media/cb3b215e9c47c1.png) |

- **`Enforce Prototypes`（强制声明）**：勾选后，使用的所有绑定属性都必须在代码开头显式声明类型：

  ```c
  // Declare bindings
  int @ptnum;
  float @Frame;
  vector @Cd;

  // Use bindings after declaration
  int pointnum = @ptnum;
  float red = @Cd[0] / @Frame;
  ```

- **`Autobind by Name`（自动绑定属性）**：默认勾选，自动将 VEX 参数名与几何属性按同名绑定（整数绑 `int`，浮点按元组长度绑 `float`/`vector`/`matrix`，字符串绑 `string`）；取消勾选后必须手动填写 `Attribute Name ↔ VEX Parameter` 映射。
- <a name="p-3826b07d03"></a>**`Autobind Groups by Name`（自动绑定组）**：默认将几何组自动绑定到 `group_` 前缀的整数参数，可直接用 `@group_in = 1;` 操作名为 `in` 的组；关闭后需手动映射 `Group Name: in → VEX Parameter: in`，再以 `@in` 访问。
- **`Evaluation Node Path`**：覆盖 `ch()` 等函数的路径解析起点，嵌入 HDA 时可指定从资产根节点查找。
- **`Export Parameters`**：控制允许导出写回几何体的 VEX 参数白名单（按 VEX 参数名匹配），防止意外覆盖或新建属性，同时保留读取绑定。
- <a name="p-6f130fa8e9"></a>**`Attribute To Match`（如 `id`）**：指定 `opinput#_属性` 进行跨输入匹配时依据的整数或字符串属性（须同时存在于两路输入，否则退回按元素序号匹配）。详见 [通道与属性匹配示例](04-4-条件分支、循环与通道读取.md#p-ee1f6db492)：

  ```c
  // 当 Attribute To Match 设为 id 且两路均有 id 属性时：
  @Cd = @opinput1_Cd;

  // 上句等效于按 id 查找匹配：
  int numpt = npoints(1);
  for (int i = 0; i < numpt; i++) {
      int id = point(1, "id", i);
      if (@id == id) {
          @Cd = point(1, "Cd", i);
      }
  }
  ```

### 2. Geometry Wrangle（DOP）与 POP Wrangle（DOP）

参考文档：[Geometry Wrangle (SideFX)](https://www.sidefx.com/docs/houdini/nodes/dop/geometrywrangle.html) · [POP Wrangle (SideFX)](https://www.sidefx.com/docs/houdini/nodes/dop/POPwrangle.html)

| Geometry Wrangle 界面 1 | Geometry Wrangle 界面 2 | Geometry Wrangle 界面 3 |
| :---: | :---: | :---: |
| ![Geometry Wrangle 界面 1](../../media/e04a1a3a5297f6.png) | ![Geometry Wrangle 界面 2](../../media/edbe96d1957822.png) | ![Geometry Wrangle 界面 3](../../media/4296d0f3786d85.png) |

- <a name="p-effb4eb412"></a>**[`Bindings - Geometry`](05-1-动力学输入、数据与求解顺序.md#p-8b9287d07b)**：指定要处理的 DOP 几何数据（即上一帧的解算结果）。DOP Wrangle 只有单一数据流输入，其中常同时包含 `Geometry`、`Constraints`、`Collision` 等多套数据，因此必须通过 `Bindings` 明确指定目标。
- **`Field Name` / `VEX Parameter`**：将对象的标量、矢量、矩阵或索引场绑定为 VEX 参数，按各元素当前 `@P` 位置采样，绑定后可直接用 `@参数名` 读取。
- <a name="p-dbc01c87dc"></a>**`Inputs`（四个虚拟输入端）**：在 VOP 中经 `OpInput1`–`OpInput4` 访问，在 VEX 中可用 `@OpInput1`–`@OpInput4` 或函数输入编号 `0`–`3` 访问：

| 输入来源 | 作用与注意事项 |
| --- | --- |
| **`None`** | 不绑定输入 |
| **`SOP`** | 引用指定 SOP 路径；运行 VEX 前会先烹饪该 SOP 节点 |
| **`DOP Data`** | 引用当前 DOP 中的数据，格式为 `Object/DataName`（如 `pyro1/vel`、`popobject/Geometry`）。勾选 **`Use This Object's Data`** 可省略对象前缀，直接写 `vel` 或 `Geometry`（若引用当前处理几何会自动创建副本） |
| **`Myself`** | 引用当前正在处理的几何体副本，供 VEX 函数安全读取其修改前的原始状态（DOP 中最常用） |
| **`Nth Context Geometry`** | 引用父级 DOP 网络 1/2/3/4 端口接入的 SOP 几何体（注意：这是外部 SOP，而非 DOP 内部正在求解的 [DOP Geometry](#p-effb4eb412)） |
| **`Myself (No Reads from Outputs)`** | 直接引用当前几何而不复制副本，性能更高，但须自行确保不从已被修改的绑定属性回读 |

| POP Wrangle 界面 1 | POP Wrangle 界面 2 | POP Wrangle 界面 3 | POP Wrangle 界面 4 |
| :---: | :---: | :---: | :---: |
| ![POP Wrangle 界面 1](../../media/d4680e03faa0c3.png) | ![POP Wrangle 界面 2](../../media/1d48acc01c57da.png) | ![POP Wrangle 界面 3](../../media/2a4fec0cc0ccdc.png) | ![POP Wrangle 界面 4](../../media/1a8595a89bfa8e.png) |

> [!NOTE]
> **补充：DOP 中的三种对象标识（详见 [动态模拟高级知识](05-1-动力学输入、数据与求解顺序.md#s-52022997e)）**
> - **Universally Unique ID（UUID）**：128 位全局唯一标识，跨模拟、跨机器、跨时间步唯一，用于判断数据包是被共享还是每步重建。
> - **Object ID**：仅在当前模拟内唯一的整数标识；即使多个对象同名，Object ID 仍各自唯一。
> - **Object Name**：便于识别的显示名（可重复）；批量创建对象时可用 `$OBJ` 自动编号（如 `brick$OBJ` 生成 `brick0`、`brick1`、`brick2`）。详细信息视图默认按名称显示，可切换为显示 Object ID。

---

<a name="s-583309ac1"></a>

## 四、Primitive Wrangle 中的 `@ptnum` 陷阱

写惯了 `Point Wrangle` 后，切到 `Run Over: Primitives` 时很容易手滑继续写 `@ptnum`。Houdini **不会报错**，但它**并不是当前图元的编号**，而是**固定等于当前图元第 0 个顶点（`vertex 0`）对应的点号**（等价于 `primpoint(0, @primnum, 0)`；无顶点的空图元为 `-1`）。

### 1. 用一个 Box 秒懂为什么会踩坑

以最常见的 **Box（8 个点、6 个面）** 为例，每个面在 `Primitive Wrangle` 中读到的 `@ptnum` 如下：

| 当前图元（`@primnum`） | 构成该面的点序（`primpoints`） | 第 0 个顶点对应的点（`@ptnum`） |
| --- | --- | --- |
| `prim 0` | `[1, 5, 4, 0]` | `1` |
| `prim 1` | `[2, 6, 5, 1]` | **`2`** |
| `prim 2` | `[3, 7, 6, 2]` | `3` |
| `prim 3` | `[0, 4, 7, 3]` | `0` |
| `prim 4` | `[2, 1, 0, 3]` | **`2`（与 `prim 1` 撞号）** |
| `prim 5` | `[5, 6, 7, 4]` | `5` |

由此可见，把 `@ptnum` 当图元索引使用会立刻引发 3 个典型问题：

1. **不同面会“撞号”**：上表中 `prim 1` 和 `prim 4` 的第 0 个顶点都落在 2 号点上，两者拿到相同的 `@ptnum = 2`。若写 `@Cd = rand(@ptnum);`，这两个面会染成完全相同的颜色。
2. **删面或改面会错删/越界**：网格通常点数多于面数（如 100 个点、81 个面的 Grid），`@ptnum` 可能大于 `@numprim - 1`。若误传给 `removeprim(0, @ptnum, 1)`，删的根本不是当前面，还会直接越界失效。
3. **只看 1 个角点且受顶点序影响**：例如 `point(0, "mask", @ptnum)` 只读取第 0 个角点的值（**不是**整张面的平均值）；上游一旦用 `Reverse` 等节点翻转顶点顺序，`@ptnum` 也会随之改变。

> [!NOTE]
> **顺带区分反向情况（Point 模式读 `@primnum`）**
> - **Primitive 模式读 `@ptnum`**：规则是**固定**的——永远取当前图元第 0 个顶点对应的点号。
> - **Point 模式读 `@primnum`**：规则才是**不固定**的——若一个点被多个面共享，Houdini 返回包含该点的**任意一个**图元号（不保证最小）；若是游离点，返回 `-1`。

### 2. Point 模式 vs Primitive 模式核心变量对比

| 变量 | Point 模式（`Run Over: Points`） | Primitive 模式（`Run Over: Primitives`） |
| --- | --- | --- |
| `@ptnum` | **当前点的索引（核心）** | 当前图元第 0 个顶点对应的点号（多面可撞号，空图元为 `-1`） |
| `@primnum` | 包含当前点的任意一个图元号（不固定；游离点为 `-1`） | **当前图元的唯一索引（核心）** |
| `@elemnum` | 通用当前元素号（等于 `@ptnum`） | 通用当前元素号（等于 `@primnum`） |
| `@numpt` | **几何体总点数**（当前遍历总数） | 几何体总点数（仍为总点数，**不是**面数） |
| `@numprim` | 几何体总图元数（**不是**点数） | **几何体总图元数**（当前遍历总数） |
| `@numelem` | 当前遍历总数（等于 `@numpt`） | 当前遍历总数（等于 `@numprim`） |

### 3. 错写 vs 正写对照示例

```c
// 1. 按图元赋随机颜色（rand 赋给矢量 @Cd 会自动生成三通道 RGB 随机数）
// 错误：共享 0 号顶点的不同面会撞色
@Cd = rand(@ptnum);
// 正确：按当前图元唯一编号生成
@Cd = rand(@primnum);

// 2. 将偶数图元加入组 "even_prim"
// 错误：筛出来的是“0 号顶点在偶数点上”的面，而非偶数号面
if (@ptnum % 2 == 0) {
    @group_even_prim = 1;
}
// 正确：直接对当前图元打组（跨元素或动态组名时可用 setprimgroup）
if (@primnum % 2 == 0) {
    @group_even_prim = 1;
}

// 3. 删除偶数号图元
// 错误：传 @ptnum 会删错别的面，或因点号超出面数而越界失效
if (@primnum % 2 == 0) {
    removeprim(0, @ptnum, 1);
}
// 正确：传入 @primnum 删除当前图元
if (@primnum % 2 == 0) {
    removeprim(0, @primnum, 1);
}

// 4. 在 Prim 模式下修改指定图元包含的所有点属性
if (@primnum == 0) {
    int pts[] = primpoints(0, @primnum);
    foreach (int pt; pts) {
        setpointattrib(0, "Cd", pt, {1, 0, 0});
    }
}
```

> [!TIP]
> - **避免共享点写入冲突**：在 `Primitives` 模式下，如果让所有面并行用 `setpointattrib()` 给各自的点写**不同**的值（例如把每面的随机色写回点），相邻面共享的点会被并发覆写。想按面独立着色，直接写图元属性 `@Cd`（或改用 `Vertices` 模式）；要把面属性按平均/极值传递到点，优先使用 `Attribute Promote` 节点。
> - **区分点与顶点函数**：`primpoints()` 返回图元关联的 **Point（点）** 编号数组；若需逐角点修改 **Vertex（顶点）** 属性，应配合 `primvertices()` 与 `setvertexattrib()`。
> - **何时可依赖 `@ptnum`**：仅当明确要访问第 0 个顶点对应的点（例如每个图元只绑定唯一一点的 Packed Primitive 或单点图元）时才使用；日常遍历图元一律优先用 `@primnum`（跨层级通用脚本可用 `@elemnum`）。

---

<a name="s-4dc149892"></a>
<a name="s-26735db18"></a>

## 五、VOP 接口颜色与常用节点

### 1. VOP 数据类型与接口颜色速查

参考资料：[Houdini VOP 数据类型与接口颜色](https://www.bilibili.com/read/cv18185408/)

| 通用数据类型 | 专用数据类型 | 数组与自定义结构体 |
| :---: | :---: | :---: |
| ![VOP 通用数据类型与接口颜色](../../media/f48df0455ca8e3.webp) | ![VOP 专用数据类型与接口颜色](../../media/aee862b026a5da.webp) | ![VOP 数组与结构体接口颜色](../../media/21b5a22ec639a3.webp) |

### 2. 常用映射、角度与四元数 VOP 节点速查

| VOP 节点 | 作用说明 |
| --- | --- |
| `Ramp Parameter` | 将 `0–1` 输入按曲线重映射（超出 `0–1` 范围会钳制到边界，等效 Clamp + 曲线映射） |
| `Degrees to Radians` / `Radians to Degrees` | 角度制与弧度制互转 |
| `Integer to Float` | 整数转浮点数，避免整数除法截断 |
| `Quaternion` | 由旋转轴与旋转角（或分量）构建四元数 |
| `Euler to Quaternion` | 欧拉角转四元数 |
| `Vector to Quaternion` | 根据两个方向向量生成从源方向转到目标方向的四元数 |
| `Quaternion Multiply` | 叠加两次四元数旋转（注意乘法顺序） |
| `Quaternion Invert` | 求四元数的逆旋转 |
| `Rotate by Quaternion` | 用四元数旋转三维向量 |
| `Quaternion Distance` | 计算两个四元数朝向之间的角距离 |
| `Spherical Linear Interp` | 四元数球面线性插值（Slerp），平滑过渡旋转朝向 |

返回主章：[VOP与VEX核心编程](../04-VOP与VEX核心编程.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
