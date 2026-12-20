[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 04 · VOP 与 VEX 核心编程与内置属性百科（深度参考）

[VOP 节点网规则与接口颜色](#s-40cebc155) · [VEX 并发三态模型、Wrangle 机制与 Snippet 体系](#s-97cff1844) · [局部变量迁移、ch() 全族与 printf()/sprintf() 格式化](#s-6f8581830) · [属性系统深层机制与全模块内置属性百科](#s-4e0b80d2f) · [VEX 独有语言/类型/运算符/函数 12 大避坑法则](#s-6dd965cb9) · [矩阵四元数、空间搜索、拓扑索引与几何构建核心模板](#s-f65af3daa)

> **关联专题**：[04A · VEX 高频函数、半边拓扑与实战代码库 ↗](04A-VEX高频函数、半边拓扑与实战代码库.md) · [05 · DOP 框架](05-DOP动力学框架与四大解算器.md) · [05A · Pyro 深度指南](05A-Pyro烟火与微解算器深度指南.md) · [05B · Vellum 全约束百科](05B-Vellum解算器与全约束百科.md)

> [!NOTE]
> **本章定位**
> 聚焦 VOP/VEX 的**并发三态底层模型、Wrangle/Snippet 机制、属性系统深层规范、全模块内置属性大字典（整合 `VEX Attribute Glossary - kunz`）**、**VEX 独有 12 大避坑法则**，以及矩阵/四元数/搜索/拓扑核心模板。
> **查高频内置函数、半边拓扑 22 函数与实战配方**请直达伴侣手册 → [VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md)。

---

<a name="s-40cebc155"></a>

## 一、VOP 节点网规则与接口颜色

| 接口颜色 | VOP 类型 | VEX 类型 / 前缀 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **浅绿** | `Float` | `float` / `f@` | 标量（`pscale`、`age`、噪波、权重） |
| **蓝紫** | `Integer` | `int` / `i@` | 整数（`ptnum`、`primnum`、`id`、`dead`） |
| **浅青 / 绿** | `Vector2` / `Vector` | `vector2 u@` / `vector v@` | 2D UV 或 3D 向量（`P`、`N`、`Cd`、`v`、`up`） |
| **深青绿** | `Vector4` | `vector4` / `p@` | 四元数 `p@orient`、`p@rot`（`x,y,z,w` 序）、RGBA |
| **橙色** | `Matrix2` / `3` / `4` | `2@` / `3@` / `4@` | 2×2 / 3×3 旋转缩放矩阵 / 4×4 变换矩阵 |
| **棕色** | `String` | `string` / `s@` | 文本（`name`、`instance`、材质路径） |
| **深蓝 / 灰** | `Array` / `Dict` / `Struct` | `f[]@` / `d@` / `bsdf` | 数组属性、字典、结构体与着色 BSDF |

<a name="s-44bd68332"></a>

### VOP 四个必记细节
1. **`Multiply` 输出类型陷阱**：输出类型由 **Input1** 决定——`矢量 * 浮点 = 矢量`，但 `浮点 * 矢量` 会被截断成**浮点**！
2. **查看生成的 VEX 代码**：右键 VOP 节点 → `VEX/VOP Options → View VEX Code`（学 VEX 写法最佳教材）。
3. **速查内置 VEX 变量**：进入任意 VOP 网络看 `Geometry VOP Global` 输出口。
4. **常用节点与 `chramp`**：`Bind`（Volume VOP 中仅采样 Input1）、`Bind Export`、`Parameter`、`Snippet`；[`chramp()`](https://www.sidefx.com/docs/houdini/vex/functions/chramp.html) 的采样位置会钳制到 0–1，输出值由 Ramp 控制点决定。

---

<a name="s-97cff1844"></a>

## 二、VEX 并发三态模型、Wrangle 机制与 Snippet 体系

**看图**　用同一节点分别写入浮点和向量后，在 Geometry Spreadsheet 检查属性类型、分量和所属层级。

| 缩放向量写入 | Wrangle 运算 |
| :---: | :---: |
| ![缩放向量写入](../media/d8775abbab74f7.png) | ![Wrangle 运算](../media/5f6f074c78405d.png) |

<a name="s-56e19da58"></a>

### 1. 编译链路与并行三态几何模型（90% 诡异 Bug 根源）
- **编译链路**：`vcc` 将 `.vfl` 编译为 `.vex` 字节码；Wrangle/Snippet/VOP 展开为主函数（主力 `cvex`，另有 `surface`/`chop`/`cop2`）。`@foo` 等价于主函数 `export` 参数；Wrangle 中 `#include` 自动提升至主函数外（支持 `#define`/`#ifdef`/`#ifndef`/`#undef`/`#pragma`）。
- **三态隔离与延迟写回**：多线程无锁执行下，VEX 逻辑上维护三套隔离状态：

```mermaid
flowchart LR
    IN["1. 输入几何 (只读快照)<br/>point()/prim()/getattrib()<br/>永远读取进节点前状态"]
    CUR["2. 当前几何 (单元素读写)<br/>@foo 直接读写当前元素<br/>同节点内元素间彼此不可见"]
    OUT["3. 输出队列 (延迟写回)<br/>setpointattrib()/set*group()<br/>退出节点时统一提交"]
    COMMIT["节点最终输出几何<br/>铁律: 输出队列必覆写 @foo"]

    IN -. "同节点新写属性不可见" .-> CUR
    CUR --> COMMIT
    OUT == "无视代码先后, 必覆写 @foo" ==> COMMIT
```

> [!WARNING]
> **并发三态 3 条要点**
> 1. **顺序无关必覆写**：`set*attrib()` / `set*group()` **永远覆写 `@foo =`，无论代码谁先谁后**！先写 `setpointattrib(0,"a",@ptnum,3.3);` 后写 `f@a=2.2;`，输出仍为 **`3.3`**！
> 2. **同节点跨元素不可见**：点 0 刚写的新属性对同节点内点 1 不可见（`point(0,"newattr",0)` 读不到，须拆到下游节点）。
> 3. **SIMD 常量折叠**：不依赖元素属性的纯常量语句（如 `printf("Hi\n");`）可能只执行 **1 次**；含 `@ptnum` 才并行执行 N 次。

<a name="s-4cc4db712"></a>

### 2. Attribute Wrangle 参数开关与全模块差异
- **Run Over 作用域**：`Detail (only once)` 为**串行且可无输入几何**；`Points`（`@ptnum`）、`Primitives`（`@primnum`；**Prim 模式写 `@ptnum` 返回 `vertexindex==0` 的点，非均值**）、`Vertices`（`@vtxnum`）、`Numbers` 均并行（需 ≥1 元素）。`Ctrl + Enter` 提交、`Ctrl + E` 外置编辑器。
- **核心参数**：
  - `Enforce Prototypes`：强制提前声明绑定属性（如 `int @ptnum; vector @Cd;`），防拼写错。
  - `Autobind by Name` / `Autobind Groups by Name`：开启后直接 `@group_in = 1;` 读写组。
  - `Evaluation Node Path`：覆写 `ch()` 相对路径起点（封装 HDA 指向资产根节点神器）。
  - `Export Parameters`：按参数名过滤，阻止指定属性写回（设为只读）。
  - **✨ `Attribute To Match`（如 `id`）**：让 `@opinput1_Cd` 按 `@id` 而非 `@ptnum` 自动匹配！一行 `@Cd = @opinput1_Cd;` 免去函数调用与 O(N) 遍历（前提是索引或 `id` 对齐）。
- **全模块 Wrangle**：SOP 有 `Attribute`/`Deformation`/`Rig Attribute`/`Volume`/`HeightField`；DOP 有 `Geometry`/`POP`/`Gas Field`；CHOP 有 `Channel`。**`Volume Wrangle` 不可用 `@new_vol = 1;` 建新体积**，无 `@ptnum`，仅含 `@P`/`@density`/`@center`/`@dPdx..z`/`@ix..z`/`@resx..z`。

<a name="s-27e88855c"></a>

### 3. 多端口引用与 DOP `Geometry Wrangle` 6 种虚拟 Input
- **多端口引用（避坑）**：`'opinput:0..3'`（最通用）；**`@OpInput1..4` 为 1-based（从 1 起）**易混；同编号快读 `v@opinput0_P`~`v@opinput3_P`；场景直读 `'op:/obj/geo1/OUT'` 或 `'op:../../OUT'`。
- **DOP `Geometry Wrangle`**：`Bindings → Geometry` 指定目标几何（如 `Geometry` / Vellum `ConstraintGeometry`）；`Field Name / VEX Parameter` 在 `@P` 采样场并以 `@param` 访问。虚拟 `Input 1..4`（VEX 按 `0..3` 访问）6 模式：
  1. `None`；
  2. `SOP`（先 Cook 指定 SOP 接入）；
  3. `DOP Data`（`Object/DataName` 如 `pyro1/vel`，勾 `Use this object's Data` 直接写 `vel`）；
  4. **`Myself`**（复制当前 DOP 几何原始快照供搜索，DOP 最常用）；
  5. **`Nth Context Geometry`**（父级 DOPnet 1~4 口 SOP 几何）；
  6. `Myself (No Reads from Outputs)`（不建副本，自行保证不读已改属性）。

<a name="s-f15a60f23"></a>

### 4. 隐蔽 Snippet 入口与 `$`/`\` 预处理转义坑
1. **单行 `Attribute Expression`**：单行**行末不加分号**；`Ctrl + E` / `Alt + E` 多行模式必须 **`return`** 返回结果（否则返 `0`）。
2. **DOP/POP 多行 `VEXpression`**（如 `POP Color`/`Force`/`Kill`）：直接以局部变量读写原生参数（如 `color = rand(@id);`）；下拉选 **`Pass through`** 自动生成如 `wind = wind;` 列出全部可改原生参数（自定义参数仍用 `ch()`）；无输入框参数（Toggle 等）右键 `Expression → Edit Expression`（`Alt + E`）。
3. **`$` 与 `\` 预处理吃转义坑**：送给 `vcc` 前 Houdini 先解析 `$` 和 `\`。输出真实反斜杠须写 **`\\\`**，或改用 **`chr(92)`（`\`）、`chr(36)`（`$`）**，或原始字符串 `r"..."`（单行）/ **`R"(...)"`**（多行）！

> [!TIP]
> **在 DOP 中读到意外的几何**
> 先看 Wrangle 的 Inputs 页，确认每个输入编号指向当前对象、副本、其他 DOP 数据还是外部 SOP。写入当前属性后需要读取整批新值时，拆成下游第二个 Wrangle。

> [Wrangle、VOP 与变量作用域](topics/04-1-Wrangle、VOP与变量作用域.md) · [HScript 变量与 VEX 迁移](topics/04-2-HScript变量与VEX迁移.md)

---

<a name="s-6f8581830"></a>

## 三、局部变量迁移、`ch()` 全族与 `printf()`/`sprintf()` 格式化

- **旧教程 `$VAR` 失效与已有属性转局部变量 3 法**（H15+ `Attribute Create` 默认关 `Local Variable`）：
  1. `Attribute Create`：填同名 + 勾 `Local Variable` + **关 `Write Values`**（防覆写）；
  2. Wrangle：`addvariablename(0, "oldname", "NEWNAME");`；
  3. VOP：`Add Attribute` 节点（写属性用 `Bind Export`，该节点专用于映射局部变量）。
- **Toggle 双面性与参数规范**：`chi("tog")` 得 `0/1`，`chs("tog")` 得 `"on"/"off"`；参数框只认 `0/1`。勿在 VEX 硬编码外部路径（如 `ch("../ctrl/amp")` 改名即断），应建自身 Spare Parameter 再由外部通道引用。
- **`ch()` 通道函数全族**（决定点击右上角图标生成的 UI 类型）：
  - 标量/向量/矩阵：`ch`/`chf`、`chi`、**`chu`**（vector2）、`chv`、`chp`、**`ch2`**（matrix2）、`ch3`、`ch4`；
  - 文本/路径/字典/Ramp：`chs`、**`chsop`**（节点拾取路径）、**`chdict`**（字典）、`chramp("r", x)`、`vector(chramp("c", x))`；
  - **高级求值**：全系支持第 2 参**按秒采样** `chf("val", 0.5)`；**`chsraw("p")`** 读未求值原文本；**`chexpr`**/`chexprf`(帧)/`chexprt`(秒) 忽略原值强制计算新表达式。
- **`printf()` / `sprintf()` 格式化速查**（`%[flags][width][.precision][format]`）：
  - **万能 `%g`/`%p`**：自动兼容 int/float/vector2~4/matrix2~4/array/string，调试首选！
  - 其余常用：`%f`（6 位小数，向量/矩阵逐分量展开）、`%e/%E`、`%s`、`%d/%i`、`%u`、`%x/%X`（带 `0x`）、`%o`、`%c`（Unicode 码点同 `chr()`）、`%%`。
  - **独有修饰符**：**`%+s` 自动给字符串加双引号**；`0` 左补零；`-` 左对齐；`*` 动态宽高 `printf("%*.*f", w, prec, val)`；**避坑**：组合标志只用 `+0`/`+-`/`-+`，勿用 `0+`/`0-`/`-0`。

---

<a name="s-4e0b80d2f"></a>

## 四、属性系统深层机制与全模块内置属性百科

<a name="s-2aaa59292"></a>

### 1. 简写 vs 非简写本质、层级优先级与 32-bit 精度

| 语法形式 | 示例 | 底层机制 | 覆写上游已有属性？ | 等号右侧限制 |
| :--- | :--- | :--- | :---: | :--- |
| **简写（主力）** | `f@b = 1.0 + sin(@Time);`<br>`i[]@arr = {0,1,2};` | 声明 + 初始化 + 函数体赋值 | **直接覆写** | **无限制**（可运算/调函数/数组初值） |
| **非简写（防覆写）** | `float @b = 0.5;`<br>`int @arr[];` | 仅主函数参数列表原型声明 | **绝不覆写**（上游无才取默认） | **仅编译期常量**（禁运算/函数/非空数组） |

- **漏写前缀强转坑**：无前缀 `@foo` 默认 `float`；若上游为 `i@a`，下游写 `@a = 1.5;` 节点内打印 `1.5`，但**离开节点强转回整型**！首次引用必带准确前缀。
- **共存、数组前缀与优先级**：属性与局部变量可同名共存（`int a=2; i@a=a;`）；数组属性简写 `i[]@`/`f[]@`/`u[]@`/`v[]@`/`p[]@`/`2[]@`/`3[]@`/`4[]@`/`s[]@`（局部数组 `float arr[]`）。**`Point` 与 `Vertex` 不可共存同名属性**；读取优先级恒为 **`Vertex > Point > Primitive > Detail`**；`Merge` 合并同名 Detail 取第 1 口，**唯 `s[]@` 自动拼接**。
- **32-bit 精度**：VEX 内部全 32-bit（无 `double`/`long`），整型 `-2147483648 ~ 2147483647` 越界回绕；`Attribute Cast` 读写时转换存储位宽。

<a name="s-13ef11b9d"></a>

### 2. 索引伪属性、内在属性（Intrinsics）与 `@group_` 陷阱
- **通用索引**：`i@elemnum` / `i@numelem` 跨 Run Over 通用（`Numbers` 模式必用）。
- **`@vtxnum` vs `@numvtx` 精准辨析**：
  - `i@vtxnum` 为**全局线性顶点编号（`0..nvertices-1`）**（Prim→第 0 顶点；Point→相连顶点或 `-1`）；
  - **`i@numvtx` 大坑**：在 Point / Vertex / Prim 模式下返回**当前基元顶点数**（如四边面恒为 `4`），仅 Detail 模式为总顶点数！查总顶点数用 `nvertices(0)` 或 Vertex 模式 `@numelem`。
- **内在属性（Intrinsics）**：VEX `primintrinsic(0, "bounds", @primnum)` / `detailintrinsic()` / `setprimintrinsic()` **不加 `intrinsic:` 前缀**；HScript `prim("../n", 0, "intrinsic:bounds", 0)` **必须加 `intrinsic:`**！高频：`"transform"`、`"packedfulltransform"`、`"bounds"`、`"measuredarea"`、`"measuredperimeter"`、`"measuredvolume"`、`"typename"`、`"volumevisualdensity"`。
- **组 `@group_` 陷阱**：不写 `i` 默认整型布尔（非 0 归 1）；**严禁声明为浮点或字符串**（`f@group_a=0.4` 离开节点先四舍五入再非 0 归 1；`s@group_d='2'` 离开节点一律归 `0`）。

<a name="s-5f12cfb7d"></a>

### 3. 全模块内置属性大字典（整合 `VEX Attribute Glossary - kunz`）
- **全局与通用**：`f@Frame`(`$FF`)、`f@Time`(`$T`)、`i@SimFrame`(`$SF`)、`f@SimTime`(`$ST`)、`f@TimeInc`；For-Loop：`i@iteration`/`i@numiterations`/`f@value`/`i@ivalue`；通用：`v@P`、`v@N`、`v@Cd`、`f@Alpha`、`v@v`、`v@up`、`v@uv`、`v@rest`、`f@pscale`（缺失时视口 `1.0`/Mantra `0.1`）、`v@scale`、`f@width`、`f@Pw`、`p@orient`、`v@orient`（3D 向量，Mantra 曲线各向异性朝向）、`p@rot`、`v@trans`、`v@pivot`、`3@transform`/`4@transform`、`i@id`、`s@name`、`s@shop_materialpath`、`s@material_override`、`s@instance`/`s@instancefile`/`s@instancepath`、`s@spritepath`。
- **Viewport 显示覆写（Detail/Prim）**：`i@gl_wireframe`(1 线框/-1 着色)、`i@gl_lit`、`i@gl_showallpoints`、`f@vm_cuspangle`、`i@gl_spherepoints`、`i@gl_xray`、`f@volvis_shadowscale`；视口隐藏面组 **`i@group__3d_hidden_primitives`**；体积透明度 `f@intrinsic:volumevisualdensity`。
- **各解算器核心非显性属性**：
  - **POP Grains**：`i@ispbd=1`、`f@repulsionweight/stiffness`、`f@attractionweight/stiffness`、`v@targetP`、`f@targetweight/stiffness`、`f@constraintweight/stiffness`、`f@strain`/`f@strength`。
  - **Bullet Packed RBD**：`i@active`、`i@animated`、`i@deforming`、`i@bullet_sleeping`、`i@bullet_ignore`、`i@bullet_want_deactivate`、`s@bullet_georep`（`convexhull|concave|box|capsule|cylinder|compound|sphere|plane`）、`f@bullet_collision_margin`、`f@bullet_shrink_amount`、`f@min_activation_impulse`、`i@bullet_add_impact`、`f@bullet_linear_sleep_threshold`/`f@bullet_angular_sleep_threshold`、`i@computecom`/`i@computemass`、`f@inertialtensorstiffness`、`i@inheritvelocity`、`p@bullet_primR`/`v@bullet_primS`/`v@bullet_primT`、`s@activationignore`、`f@accelmax`/`f@angaccelmax`、`i@nocollide`；约束：`s@constraint_name`（`'Glue'/'Spring'`）、`s@constraint_type`（`'position'/'rotation'/'all'`）、`f@propagate_rate`/`i@propagationiterations`。
  - **Wire Solver（勿与 RBD 混淆）**：`f@klinear`/`f@damplinear`、`f@kangular`/`f@dampangular`、`f@targetstiffness`/`f@targetdamping`、`f@normaldrag`/`f@tangentdrag`、`i@nocollide`、`v@restP`/`p@restorient`。
  - **FLIP**：`f@viscosity`、`f@density`、`f@temperature`、`f@vorticity`、`f@divergence`、`v@rest`/`v@rest2`、`f@droplet`、`f@underresolved`、`i@ballistic`、`v@Lx/Ly/Lz`。
  - **KineFX**：`s@name`、`3@transform`（世界）、`4@localtransform`（局部）、`i@scaleinheritance`。
  - *(POP/Pyro/Vellum 完整属性详见 [DOP动力学框架与四大解算器](05-DOP动力学框架与四大解算器.md)、[Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)、[Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md))*

> [!TIP]
> **属性存在却读不到**
> 先查层级、数据类型和元组长度。名称相同的点属性和图元属性能同时存在。换层级用 Attribute Promote，换存储精度用 Attribute Cast。查 `intrinsic` 时还要分清图元与细节，并确认能否写入。

> [属性类别、索引与组](topics/04-6-属性类别、索引与组.md) · [VEX 属性英文字典](topics/04-7-VEX属性英文字典.md)

---

<a name="s-6dd965cb9"></a>

## 五、VEX 独有语言/类型/运算符/函数 12 大避坑法则

> 仅保留 **VEX 异于 C/C++/Python 的独有陷阱**（与 C 相同的常规流程控制略）：

1. **除 0 静默得 `0`**：不报错无 `NaN`/`Inf`，`100 / 0 == 0`！
2. **负数 `%` 随右侧除数（Floor 余数）**：`9 % (-4) == -3`、`(-9) % 4 == 3`；浮点取余先转整型。
3. **`&&`/`||` 无短路求值**：SIMD 下 `0 && a++` 两侧必然全部求值；且仅认整型（浮点截断，向量/字符串报错）。
4. **向量/矩阵 `< <= > >=` 只比 `.x`**：`==` 逐分量比，但 `{1,2,3} >= {0,3,8}` 仅比 `.x` 返回 `1`！
5. **向量 `{0,0,0,1}` 补齐 vs 默认全 `0`**：`vector4 v4;` 为全 `0`；但短赋长或**异长运算**按 **`{0,0,0,1}`** 补齐（`{1,2,3,2}+{2,3}` 得 `{3,5,3,3}`）。
6. **向量无负索引 & 左值 Swizzle 静默失效**：数组/字符串支持 `a[-1]` 与 `a[i:j:s]`/`a[::-1]`；**向量负索引钳制为 `[0]`**；**左值 `v.zyx = {4,5,6};` 静默忽略重排直赋 `{4,5,6}`**（须右值或 `swizzle()`）。
7. **字面量 `{}` 禁动态值 & 数组单层 `{}` 广播巨坑**：含变量/函数须用 `set()`/`array()`；**向量/矩阵数组哪怕单元素也必双层 `{}`**——`vector c[]={1,2,3};` 广播为 3 个向量，正确写法 `vector c[]={{1,2,3}};`！
8. **数组限制 + Strings UTF-8 字节偏移坑**：无多维数组、`int a[5]` 忽略须 `resize`；**字符串 3 要点**：① `s[i]` 为 **UTF-8 字节偏移**，落入多字节中间返 `""`；② `s[2:3]` 绕过校验按原始字节截取；③ **只读禁 `s[0]='h'`**，长度用 **`len(s)`** 非 `.length()`。
9. **矩阵截补不对称 & 禁 `[]` & 行向量 `v * M`**：`matrix3 m=1;` 秒建单位阵（未初始化为零阵）；**`matrix3`/`matrix` 不可自动截断至 `matrix2`（报错）**；禁 `[]` 只用双字母点号（`.xx`/`.wy`）或 `getcomp`/`setcomp`；统一**行向量左乘 `v * M`**（链式从左到右）。
10. **函数分号隔参 & 默认全引用传递**：无前向声明、无递归；不同类型形参用 **`;`** 分隔（同类型可用 `,`）；**形参默认引用传递**（传字面量给写参报错），只读须加 **`const`**！
11. **返回值重载消歧 + `random()` vs `rand()` + 噪波值域坑**：
    - 嵌套歧义（绿线警告）用零开销括弧消歧 `noise(vector(noise(@P)))`；
    - **`random(float)` 仅整数部分变才变**（`random(1.2)==random(1.8)`），连续小数必用 **`rand()`**；
    - VEX `noise()` 在整数格点可能恒为 0.5、`onoise()` 可能为 0；不要只在整数格点采样，可按效果试用 `snoise`/`anoise`/`xnoise`。近似值域：`noise`∈`(0,1)`(均~0.5)、`anoise`∈`(0,1)`、`onoise`∈`(-1,1)`、`snoise`∈`(-1.7,1.7)`。
12. **高频独有语法**：`str ~= pat` 与 `match(pat, str)` 参数相反；`foreach (int i; string v; arr)` 3 段枚举且首轮锁长；无 `ftoa` 须 `sprintf`；`set()` 在 vector/matrix 与数组间互转；支持 `1_000_000`/`0b1010`；默认 `<math.h>` 常量 `PI`/`M_TWO_PI`/`PI_2`/`PI_4`/`M_E`/`LN2`/`LN10`/`SQRT2`/`SQRT1_2`/`TOLERANCE`。

> [!TIP]
> **中文路径截断与格式化**
> VEX 字符串按 UTF-8 字节偏移访问。定长切片可能切在汉字中间。按路径分隔符拆分比按字节截取可靠。输出序号用 `sprintf` 构造字符串，需要检查运行值时用 `printf`。

> [VEX 类型、运算与函数定义](topics/04-3-VEX类型、运算与函数定义.md) · [条件分支、循环与通道读取](topics/04-4-条件分支、循环与通道读取.md) · [字符串、转义与 UTF-8](topics/04-5-字符串、转义与UTF-8.md)

---

<a name="s-f65af3daa"></a>

## 六、矩阵四元数、空间搜索、拓扑索引与几何构建核心模板

**看图**　从旋转构建实例朝向时，先统一角度单位。VEX 的四元数函数与部分矩阵函数对角度的约定不同。

| 变换参数 | maketransform 的函数签名 |
| :---: | :---: |
| ![变换参数](../media/b899e5d617fe8c.webp) | ![maketransform 的函数签名](../media/43e7459de44729.webp) |

<a name="s-c81b26a3b"></a>

### 1. 矩阵/四元数完整 API、Packed 旋转与挂件贴附
- **顺序 vs 逆序**：`v * M1 * M2` **顺序**；`qmultiply(q2, q1)` **逆序**；位置插值 `lerp()`，旋转插值 **`slerp()`**。
- **核心 API**：`ident()`、`maketransform(zaxis, yaxis [, pos])`、`dihedral(a, b)`（按接收类型返 `matrix3` 或 `vector4`）、`quaternion(ang, axis)`/`quaternion(mat3)`、`translate`/`rotate`/`scale`、`invert`、`qrotate(q, v)`、`qconvert(q)`。
- **Packed 旋转**：不可 `@P *= m;`，须 `setprimintrinsic(0, "transform", @primnum, m, "set");` 或 `setpackedtransform(0, @primnum, m4);`。
- **刚体挂件贴附变形布料 4 法**：① `Point Deform`（易拉）；② `Rivet` OBJ；③ `PrimUV` 取中心+切线建正交 `matrix3` 驱动 `Copy to Points`（零拉伸推荐）；④ `Extract Transform` + `Transform Pieces`。

```c
// 构造正交基转四元数 p@orient（防万向锁）
vector z = normalize(@N);
vector y = (abs(dot({0,1,0}, z)) > 0.999) ? {1,0,0} : {0,1,0};
vector x = normalize(cross(y, z));
y = normalize(cross(z, x));
matrix3 m = set(x, y, z);
rotate(m, rand(@ptnum) * M_TWO_PI, z);
p@orient = quaternion(m);
```

<a name="s-0c1d6a6ec"></a>

### 2. 搜索类函数（Search Functions）与 5 大实战模板
1. **泛型读取与近邻**：`attrib(geo, class, name, elem)` 自动匹配类型；`vertex(geo, name, prim, vtxoffset)` 4 参直读；`nearpoint(geo, group_or_expr, pos)`（第 2 参支持 `"@P.x>0"`）、`nearpoints()`、`pcfind(1, "P", @P, rad, maxpts)`。
2. **`pcopen` 法线锥过滤重载 + `pcimport` 技巧**：`pcfilter()` **禁读整型**（改用 `pcimportbyidxi()`）；`pcimport()` 内置 `"point.number"`/`"point.distance"`；传 `"N", @N` 自动按 `dot(N_search, N_pt) > 0` 过滤：
   ```c
   int handle = pcopen(1, "P", @P, "N", @N, chf("radius"), chi("maxpts"));
   int found = pcnumfound(handle);
   while (pciterate(handle)) {
       int pt; float dist; vector pos;
       pcimport(handle, "point.number", pt);
       pcimport(handle, "point.distance", dist);
       pcimport(handle, "P", pos);
   }
   pcclose(handle);
   ```
3. **表面吸附（`xyzdist` + `primuv`）与 `uvsample()` 区别**：`primuv()` 按面 0–1 参数采样（不受 UV 接缝影响），**禁读字符串**（先采点号再 `point()` 取字符串），低模易扎堆顶点/边；`uvsample()` 按 `@uv` 纹理坐标采样：
   ```c
   int prim; vector uv;
   float dist = xyzdist(1, @P, prim, uv);
   if (prim >= 0) {
       @P = primuv(1, "P", prim, uv);
       @N = primuv(1, "N", prim, uv);
   }
   ```
4. **无 VDB 点内外检测（闭合网格法线点积法；射线奇偶法见 `04A`）**：
   ```c
   int prim; vector uv;
   xyzdist(1, @P, prim, uv);
   if (prim >= 0) {
       vector hitP = primuv(1, "P", prim, uv);
       vector hitN = primuv(1, "N", prim, uv); // 需保证外法线一致
       if (dot(hitP - @P, hitN) > 0) @P = hitP; // >0 在闭合网格内部
   }
   ```
5. **射线检测（`intersect`）**：第 3 参向量长度即最大探测距离；**四边面精度低于三角面**，出错先三角化！

<a name="s-482003893"></a>

### 3. 拓扑索引、Group VEX 与动态建构几何
- **8 个基础拓扑索引函数**（半边 22 函数全解见 `04A`）：
  - `primvertexcount(0, @primnum)`（→ 当前面顶点数 `@numvtx`）、`pointvertex(0, @ptnum)`（→ 首个 `@vtxnum`）；
  - `vertexpoint(0, @vtxnum)`（→ `@ptnum`）、`vertexprim(0, @vtxnum)`（→ `@primnum`）、`vertexprimindex(0, @vtxnum)`（→ 面内 `primindex`）；
  - `primpoints(0, @primnum)`、`pointprims(0, @ptnum)`、`neighbours(0, @ptnum)`；闭合曲线下一点 `(@ptnum + 1) % @numpt`，开放曲线端点 `neighbourcount(0, @ptnum) == 1`。
- **Group VEX 函数族**：`setpointgroup` / `setprimgroup` / **`setvertexgroup(0, "g", @primnum, vtxoffset, 1, "set")`**（支持 `"set"`/`"toggle"`）；`in*group`；`n*group` 与 `expand*group`（推荐 Detail 模式）。
- **Detail 动态生成折线与增删**：
  ```c
  int prim = addprim(0, "polyline");
  for (int i = 0; i < 10; i++) {
      int pt = addpoint(0, set(i * 0.2, sin(i + @Time), 0));
      addvertex(0, prim, pt);
  }
  // removepoint(0, @ptnum);  removeprim(0, @primnum, 1);
  // push(arr, val); sort(arr); s@name = sprintf("chunk_%04d", @primnum);
  ```

---

> **延伸阅读与伴侣手册**：
> - 🛠️ **查 300+ 高频内置函数、半边拓扑 22 函数 + Dual Mesh 与 10 大实战配方** → [VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md)
> -  **DOP / Pyro / Vellum 全属性与微解算器深潜** → [DOP动力学框架与四大解算器](05-DOP动力学框架与四大解算器.md) · [Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md) · [Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md)

> [!TIP]
> **位置、方向和法线的变换**
> 位置要包含平移，方向只取线性部分。存在非均匀缩放时，法线按逆转置变换后归一化。由矩阵转四元数前先分离缩放与剪切，避免把它们当成旋转。

> [矩阵、四元数与点朝向](topics/04-8-矩阵、四元数与点朝向.md)

## 相关专题

- [Wrangle、VOP 与变量作用域](topics/04-1-Wrangle、VOP与变量作用域.md)
- [HScript 变量与 VEX 迁移](topics/04-2-HScript变量与VEX迁移.md)
- [VEX 类型、运算与函数定义](topics/04-3-VEX类型、运算与函数定义.md)
- [条件分支、循环与通道读取](topics/04-4-条件分支、循环与通道读取.md)
- [字符串、转义与 UTF-8](topics/04-5-字符串、转义与UTF-8.md)
- [属性类别、索引与组](topics/04-6-属性类别、索引与组.md)
- [VEX 属性英文字典](topics/04-7-VEX属性英文字典.md)
- [矩阵、四元数与点朝向](topics/04-8-矩阵、四元数与点朝向.md)

---

[← Volume、VDB与地形基础](03-Volume、VDB与地形基础.md) · [VEX高频函数、半边拓扑与实战代码库 →](04A-VEX高频函数、半边拓扑与实战代码库.md) · [Houdini 目录](README.md) · [DCC](../README.md)
