[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# HScript 变量与 VEX 迁移

本专题系统梳理 Houdini 中 HScript 全局/局部变量（`$`）与 VEX 属性（`@`）的底层差异、创建与转换方法，并提供从旧版 HScript 表达式平滑迁移至 VEX 的完整对照速查表。

[一、HScript 变量与 VEX 属性的核心差异](#s-4085dc678) · [二、VEX 属性语法与数据类型](#s-c6aa75d88) · [三、属性创建与局部变量兼容](#s-8728a2bc4) · [四、HScript 全局变量速查](#s-9bcf23b6e) · [五、HScript 局部变量速查](#s-55d999ce8) · [六、HScript 到 VEX 迁移对照表](#s-8bae0764c)

---

<a name="s-4085dc678"></a>

## 一、HScript 变量与 VEX 属性的核心差异

很多初学者在学习 Houdini 15 之前的旧教材时，会发现按教程设置的局部变量（如 `$VAR`）不再自动生效。本质上，HScript 变量（`$`）与 VEX 属性（`@`）是两套并行机制：**`@` 用于在 Wrangle / VOP 中直接读写几何体属性，`$` 用于在参数通道和 HScript 表达式中读取全局变量或节点局部变量**。

<a name="s-96972d808"></a>

### 1. 为什么推荐用 VEX 取代局部变量

- **语法直接简洁**：自定义属性 `var` 无需映射为局部变量 `$VAR`，直接通过 `@var` 即可读写。
- **执行效率更高**：VEX 采用类似 C 语言的编译与 SIMD 并行架构，远快于逐元素求值的 HScript 局部变量。
- **分量访问与上下文统一**：使用点语法访问分量（如 `@P.x`、`@Cd.r` 或 `@Cd.x`），且在 SOP、DOP（粒子/解算器）与着色器中写法完全一致。
- **节点覆盖更广**：越来越多新节点仅支持 VEX 属性而不再维护旧式局部变量。

<a name="s-75d29b0de"></a><a name="s-3ff0b4213"></a>

### 2. HScript 变量何时依然有用

局部变量虽逐步被替代，但 **HScript 全局变量** 在工程路径、节点命名与时间控制方面仍不可或缺：

- **工程与文件输出**：`$HIP`、`$JOB`、`$HIPNAME`、`$OS`（当前节点名）、`$CH`（当前通道名）常用于缓存路径与节点参数引用。
- **动画与时间控制**：`$T`、`$F`、`$FF`、`$FPS` 常用于参数表达式驱动周期运动或随机扰动。
- **特殊旧节点局部变量**：传统 Copy Stamp 节点仍使用 `$CY`（当前拷贝序号）和 `$NCY`（拷贝总数）；变量命名通常为 `$` + 大写字母，也有 `$TX/$TY/$TZ`（位置）、`$CR/$CG/$CB`（颜色）等特殊简写。

![Copy 节点中的局部变量 $CY 与 $NCY 示例](../../media/ecb2f7c300b4db.jpg)
*旧版 Copy 节点中使用 `$CY` 与 `$NCY` 读取当前拷贝索引和总数*

<a name="s-845356c43"></a>

### 3. `@` 属性与 `$` 变量对照图解

以下四张笔记图对比了 `@`（属性引用）与 `$`（变量引用）在不同语境下的使用规则：

| `@` 与 `$` 符号基础区分 | 全局与局部变量分类 |
| :---: | :---: |
| ![属性符号 @ 与变量符号 $ 基础区分](../../media/3043c0071f39e4.webp) | ![Houdini 全局变量与局部变量分类整理](../../media/886f9486d8e02a.webp) |

| 常用变量书写与引用方式 | 变量在参数与 VEX 中的应用对比 |
| :---: | :---: |
| ![常用变量书写与引用方式图解](../../media/e9cd73f5dece72.webp) | ![变量在参数通道与 VEX 中的应用对比](../../media/ae61622e20fbe2.webp) |

---

<a name="s-c6aa75d88"></a>

## 二、VEX 属性语法与数据类型

VEX（Vector Expression Language）是 Houdini 内置的高性能脚本语言，语法接近 C/C++。日常编写主要使用 **Attribute Wrangle**（快捷键 `Tab` → `A` → `W` 快速检索，代码框内按 `Ctrl + Enter` 执行）；可视化节点流则使用 **Attribute VOP**，进入其内部找到 `geometryvopglobal` 节点即可直观查看常用 VEX 内置变量名，也可对照旧版 `point_old` 节点迁移表达式。

| VOP 中通过 `geometryvopglobal` 查看内置变量 | 新旧节点 VEX 变量与表达式写法对比 |
| :---: | :---: |
| ![Attribute VOP 内部 geometryvopglobal 节点常用 VEX 变量](../../media/90fe2b55affb3d.jpg) | ![VOP 与旧版节点中的变量写法对照](../../media/68f8e5851ad03c.png) |

<a name="s-7a3a27747"></a>

### 1. VEX 类型前缀与数组语法

在 `@` 前指定类型前缀可显式声明属性类型；**未写前缀时，除内置常用属性外，自定义属性默认为 `float`（浮点型）**。

| 语法 | 数据类型 / 用途 | 说明 |
| --- | --- | --- |
| `i@name` | `int` | 创建或读取名为 `name` 的整型属性 |
| `f@name` | `float` | 创建或读取浮点型属性（默认前缀） |
| `s@name` | `string` | 创建或读取字符串属性 |
| `u@name` / `v@name` / `p@name` | `vector2` / `vector3` / `vector4` | 二维 / 三维 / 四维向量属性 |
| `2@name` / `3@name` / `4@name` | `matrix2` / `matrix3` / `matrix` | 2×2 / 3×3 / 4×4 矩阵属性 |
| `f[]@name` | 浮点数组属性 | 存储在几何体上的 `float` 数组属性 |
| `float a[]` | 浮点数组局部变量 | 仅在当前 Wrangle 代码作用域内有效的数组变量 |
| `value[start:end:step]` | 数组 / 字符串切片 | `start` 和 `end` 左闭右开；负值从末尾计数；`step = -1` 表示倒序切片 |
| `@group_name` | 组属性 | 赋值为 `1` 加入名为 `name` 的组，`0` 移出该组 |
| `@opinput1_Cd` | 跨输入端读取属性 | 读取第 2 个输入端（索引 `1`）的 `Cd` 属性；非常用属性需在 `@` 前加类型前缀 |

### 2. 常用内置 VEX 属性与全局变量

| 变量 / 属性 | 含义与说明 |
| --- | --- |
| `@P` | Position，点位置坐标（`vector`） |
| `@N` | Normal，法线向量（`vector`） |
| `@Cd` | Diffuse Color，漫反射颜色（`vector`，注意大写 `C`） |
| `@ptnum` / `@numpt` | 当前点编号 / 几何体总点数 |
| `@pscale` | 等比缩放系数（`float`） |
| `@scale` | 非等比缩放向量 `{x, y, z}` |
| `@accel` | 加速度向量 |
| `@center` | 轴心点 / 体积中心 |
| `@Time` / `@Frame` | 当前时间（秒）/ 当前帧（浮点型） |
| `@TimeInc` | 当前帧时间步长（秒） |
| `@SimFrame` / `@SimTime` | 当前解算帧数 / 当前解算时间（仅限 DOP 动力学上下文） |
| `$E` / `$PI` | 自然常数 `e`（约 `2.71828`）/ 圆周率 `π`（约 `3.14159`） |

> [!TIP]
> 在参数表达式和 VEX 片段中常配合 `ch()` 读取自定义参数（Spare Parameters），完整语法可参阅官方文档：[Expression Cookbook](https://www.sidefx.com/docs/houdini/ref/expression_cookbook.html)、[HScript 表达式](https://www.sidefx.com/docs/houdini/network/expressions.html) 与 [VEX 文档](https://www.sidefx.com/docs/houdini/vex/index.html)。

---

<a name="s-8728a2bc4"></a>

## 三、属性创建与局部变量兼容

<a name="s-7bbe00624"></a>

### 1. 为什么旧教程的 Attribute Create 局部变量不生效？

使用 `Attribute Create` 创建自定义属性 `var` 后直接写 `$VAR` 却报错，是因为 **Houdini 15 之后默认关闭了 `Local Variable` 选项**（旧版本默认勾选）：

- **未勾选 `Local Variable`**：仅在对应几何体层级创建 `var` 属性，参数通道无法识别 `$VAR`。
- **勾选 `Local Variable`**：在 `Detail` 层级的 `varmap` 映射中会多出一条 `var -> VAR` 的映射记录，此时即可用 `$VAR` 访问；不填自定义名时默认转为属性名的大写形式（也可以手动指定其他映射名）。

![Attribute Create 节点的 Local Variable 选项与 Geometry Spreadsheet 中的映射对比](../../media/78e2976facee80.jpg)
*在 Geometry Spreadsheet 中对比开启 Local Variable 前后的 Detail 层级映射变化*

<a name="s-1ca8b5c45"></a><a name="s-545dcde5d"></a>

### 2. 创建几何体属性的两种核心方式

| 方式 | 核心设置要素 | 适用场景 |
| --- | --- | --- |
| **Attribute Create 节点** | 1. **Name**（属性名） 2. **Class**（Point / Vertex / Primitive / Detail 层级） 3. **Type**（数据类型） 4. **Value / Size**（赋值与元素维度），按需勾选 `Local Variable` | 无需写代码，直接通过参数面板创建或绑定常量/表达式属性 |
| **Attribute Wrangle 节点** | 1. **Run Over**（选择运行层级） 2. **类型前缀**（`i` 整型、`f` 浮点、`s` 字符串、`v` 矢量、`3`/`4` 矩阵等） 3. **属性名与赋值**（如 `f@rot = 1.0;`） | 需要条件判断、循环、空间函数或复杂数学逻辑时 |

| Attribute Create 四要素配置 | Attribute Wrangle 创建属性写法 |
| :---: | :---: |
| ![Attribute Create 节点的四个关键参数区域](../../media/165dc12553a361.jpg) | ![Attribute Wrangle 中指定层级、类型与赋值创建属性](../../media/e748753841750e.png) |

<a name="s-f4f45fef5"></a><a name="s-7d29f7924"></a><a name="s-8270c5f8c"></a>

### 3. 自定义全局变量与属性转局部变量

#### （1）创建自定义全局变量

除系统内置全局变量外，可通过菜单 `Edit > Aliases and Variables` 打开别名与变量面板，自定义全局字符串或路径变量（例如设置 `$MYNAME` 或常用工程输出目录）。

![通过 Edit > Aliases and Variables 创建自定义全局变量](../../media/29e84bd296424d.png)
*在 Aliases and Variables 窗口的 Variables 选项卡中添加自定义全局变量*

#### （2）将已有属性转换为局部变量的三种方法

1. **Attribute Create 法**：填入与原属性相同的 `Name`，勾选激活 `Local Variable`，并**取消勾选 `Write Values`**（否则会覆盖原有属性值）。
2. **Attribute Wrangle 法**：调用 VEX 函数 `addvariablename(0, "orig_name", "VAR_NAME")` 绑定局部变量映射。
3. **VOP 法**：使用 `Add Attribute` 节点保留局部变量转换功能（现代 VOP 输出自定义属性改用 `Bind Export` 节点）。

| 方法一：Attribute Create 关闭 Write Values | 方法二：Wrangle 中调用 `addvariablename` | 方法三：VOP 中的 `Add Attribute` 节点 |
| :---: | :---: | :---: |
| ![使用 Attribute Create 将已有属性转为局部变量](../../media/389d0e823eff00.jpg) | ![在 Attribute Wrangle 中使用 addvariablename 函数](../../media/ae998318762a10.png) | ![在 VOP 中使用 Add Attribute 节点映射局部变量](../../media/9e2fbc667a00b8.png) |

---

<a name="s-9bcf23b6e"></a><a name="s-d658a4813"></a>

## 四、HScript 全局变量速查

全局变量在场景任意节点的参数通道中均可直接调用，部分也可在 VEX 中读取（参考官方 [参数表达式与全局变量](https://www.sidefx.com/docs/houdini/network/expressions.html)）。

| 分类 | 变量 | 含义与说明 |
| --- | --- | --- |
| **时间（帧）** | `$FSTART` / `$FEND` | 动画时间线的起始帧 / 结束帧 |
| **时间（帧）** | `$FPS` | 当前工程帧率 |
| **时间（帧）** | `$F` | 当前帧（整数型） |
| **时间（帧）** | `$FF` | 当前帧（浮点型；需关闭左下角 `Global Animation Options > Integer Frame Values`） |
| **时间（帧）** | `$NFRAMES` | 动画总帧数（`$FEND - $FSTART + 1`） |
| **时间（帧）** | `$RFSTART` / `$RFEND` | Playbar 播放预览条的起始帧 / 结束帧 |
| **时间（秒）** | `$T` | 当前时间（秒，浮点型；`($F - 1) / $FPS`） |
| **时间（秒）** | `$TLENGTH` | 动画总时长（秒） |
| **时间（秒）** | `$TSTART` / `$TEND` | 动画开始时间 / 结束时间（秒） |
| **数学常量** | `$E` / `$PI` | 自然常数 `e`（约 `2.71828`）/ 圆周率 `π`（约 `3.14159`） |
| **节点与通道** | `$OS` / `$CH` | 当前节点名称 / 当前参数通道名称 |
| **渲染** | `$N` / `$NRENDER` | 当前正在渲染的帧 / 本次渲染的总帧数 |
| **路径与环境** | `$ACTIVETAKE` | 当前激活的 Take 场名 |
| **路径与环境** | `$HFS` / `$HH` | Houdini 安装路径 / 资源路径（`$HFS/houdini`） |
| **路径与环境** | `$HOME` | 系统用户主目录（`Documents` 等） |
| **路径与环境** | `$HIP` / `$JOB` | 当前 `.hip` 文件所在目录 / 项目根目录（默认指向用户目录） |
| **路径与环境** | `$HIPFILE` / `$HIPNAME` | 当前场景完整路径（含扩展名）/ 当前场景文件名（不含扩展名） |

---

<a name="s-55d999ce8"></a><a name="s-1f62e541e"></a><a name="s-15fa7fcc4"></a><a name="s-8cfab1fe2"></a>

## 五、HScript 局部变量速查

局部变量依赖于上游几何体已存在的属性或特定 SOP 节点上下文（参考官方 [Attribute Create 局部变量](https://www.sidefx.com/docs/houdini/nodes/sop/attribcreate.html)）。

| 分类 | 局部变量 | 含义与说明 |
| --- | --- | --- |
| **拓扑与计数** | `$PT` / `$NPT` | 当前点编号 / 几何体总点数 |
| **拓扑与计数** | `$PR` / `$NPR` | 当前图元（面）编号 / 图元总数 |
| **拓扑与计数** | `$VTX` / `$NVTX` | 当前顶点编号 / 顶点总数 |
| **拓扑与计数** | `$N` | 输入几何体的总点数（部分 SOP 表达式中） |
| **基础向量** | `$TX, $TY, $TZ` | 1 号输入端当前点位置坐标 |
| **基础向量** | `$TX2, $TY2, $TZ2` | 2 号输入端对应点位置坐标 |
| **基础向量** | `$NX, $NY, $NZ` | 法线向量三分量 |
| **基础向量** | `$VX, $VY, $VZ` | 速度向量三分量 |
| **基础向量** | `$UPX, $UPY, $UPZ` | 上方向向量（`up`）三分量 |
| **基础向量** | `$RESTX, $RESTY, $RESTZ` | 静止参考位置（`rest`）三分量 |
| **包围盒（BBox）** | `$BBX, $BBY, $BBZ` | 点在包围盒中的归一化相对位置（`0..1`） |
| **包围盒（BBox）** | `$CEX, $CEY, $CEZ` | 几何体包围盒质心坐标（等效表达式 `centroid("../", D_X)` 等） |
| **包围盒（BBox）** | `$COMX, $COMY, $COMZ` | 质量中心（Center of Mass）坐标 |
| **包围盒（BBox）** | `$SIZEX, $SIZEY, $SIZEZ` | 包围盒 X / Y / Z 三轴整体尺寸 |
| **包围盒（BBox）** | `$XMIN/$XMAX`, `$YMIN/$YMAX`, `$ZMIN/$ZMAX` | 包围盒三轴最小 / 最大边界坐标 |
| **渲染与材质** | `$CR, $CG, $CB` / `$CA` | 点或顶点的漫反射颜色（`Cd`）/ Alpha 透明度 |
| **渲染与材质** | `$MAPU, $MAPV, $MAPW` | 纹理 UVW 坐标 |
| **渲染与材质** | `$PSCALE` / `$WIDTH` | 粒子等比缩放系数 / 曲线宽度（用于曲线渲染与 PolyWire） |
| **渲染与材质** | `$MAT` / `$MAXLAYER` | 当前材质路径（`shop_material`）/ 当前活动显示层数 |
| **粒子系统** | `$ID` | 粒子唯一 ID |
| **粒子系统** | `$AGE` / `$LIFE` | 粒子已存活秒数 / 生命周期归一化比例（`0..1`） |
| **粒子系统** | `$DIST` / `$DRAG` / `$MASS` | 距上次碰撞的距离 / 点阻力 / 点质量 |
| **变形与权重** | `$CREASE` / `$WEIGHT` / `$TW` / `$LOD` | 折痕权重 / 样条权重（`$TW` 同 `$WEIGHT`）/ 细节层级 |
| **变形与权重** | `$SPRINGK` / `$TENSION` | 点弹性系数 / 边弹簧张力 |
| **Measure SOP** | `$AREA` / `$PERIMETER` | 图元表面积 / 周长（由 [Measure SOP](https://www.sidefx.com/docs/houdini/nodes/sop/measure.html) 生成） |
| **Copy Stamp** | `$CY` / `$NCY` | 当前拷贝序号 / 拷贝总数（仅适用于 Copy Stamp） |
| **Copy Stamp** | `$PT` / `$TPT` | 拷贝后点序号（变化）/ 模板点序号（不变） |
| **L-System** | `$ARC`, `$DIV`, `$GEN`, `$LAGE`, `$SEGS` | [L-System](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html) 专用：距根弧长、PolyWire 圆周分段、代数、点年龄、曲线段数 |

---

<a name="s-8bae0764c"></a><a name="s-af31b7e70"></a>

## 六、HScript 到 VEX 迁移对照表

### 1. 全局变量迁移

| HScript | VEX 写法 | 说明 |
| --- | --- | --- |
| `$F` / `$FF` | `@Frame` | 当前帧（VEX 中 `@Frame` 为浮点型） |
| `$T` | `@Time` | 当前时间（秒） |
| `$FPS` | `$FPS` | 帧率（Wrangle 中支持预处理器展开或 `ch()`/时间步计算） |
| `$PI` / `$E` | `$PI` / `$E` | 圆周率 `π` / 自然常数 `e` |
| `$FSTART` / `$FEND` | `$FSTART` / `$FEND` | 动画起止帧 |
| `$RFSTART` / `$RFEND` | `$RFSTART` / `$RFEND` | Playbar 起止帧 |
| `$NFRAMES` | `$NFRAMES` | 动画总帧数 |
| `$TSTART` / `$TEND` / `$TLENGTH` | `$TSTART` / `$TEND` / `$TLENGTH` | 动画起止时间与总时长（秒） |

### 2. 几何拓扑与基础属性迁移

| HScript | VEX 写法 | 类型与说明 |
| --- | --- | --- |
| `$PT` / `$NPT` | `@ptnum` / `@numpt` | `int`，当前点编号 / 总点数 |
| `$PR` / `$NPR` | `@primnum` / `@numprim` | `int`，当前图元编号 / 图元总数 |
| `$VTX` / `$NVTX` | `@vtxnum` / `@numvtx` | `int`，当前顶点编号 / 顶点总数 |
| `$N` | `npoints(0)` | `int`，通过函数获取 0 号输入端总点数 |
| `$NX, $NY, $NZ` | `@N.x, @N.y, @N.z` | `vector`，法线分量 |
| `$UPX, $UPY, $UPZ` | `@up.x, @up.y, @up.z` | `vector`，上方向向量分量 |
| `$MAPU, $MAPV, $MAPW` | `@uv.x, @uv.y, @uv.z` | `vector`，纹理坐标分量 |
| `$VX, $VY, $VZ` | `@v.x, @v.y, @v.z` | `vector`，速度分量 |

### 3. 空间位置与包围盒迁移

| HScript | VEX 写法 | 说明 |
| --- | --- | --- |
| `$TX, $TY, $TZ` | `@P.x, @P.y, @P.z` | 1 号输入端点的位置坐标分量 |
| `$TX2, $TY2, $TZ2` | `@opinput1_P` 或 `point(1, "P", @ptnum)` | 访问第 2 输入端对应点的位置 |
| `$BBX, $BBY, $BBZ` | `relbbox(0, @P)` / `relpointbbox(0, @P)` | 返回 `vector`，点在包围盒中的 `0..1` 相对坐标（可用 `.x/.y/.z` 取分量） |
| `$SIZEX, $SIZEY, $SIZEZ` | `getbbox_size(0)` | 返回 `vector`，几何体包围盒尺寸 |
| `$XMIN/$XMAX`（及 Y/Z） | `getbbox_min(0)` / `getbbox_max(0)` 或 `getbbox(0, min, max)` | 返回 `vector`，包围盒最小 / 最大坐标值 |
| `$CEX, $CEY, $CEZ` | `getbbox_center(0)` / `getpointbbox_center(0)` | 返回 `vector`，包围盒中心坐标 |
| `$RESTX, $RESTY, $RESTZ` | `@rest.x, @rest.y, @rest.z` | `vector`，静止参考位置分量 |

### 4. 渲染、粒子与特殊节点迁移

| HScript | VEX 写法 | 类型与说明 |
| --- | --- | --- |
| `$CR, $CG, $CB` | `@Cd.r, @Cd.g, @Cd.b` | `vector`，漫反射颜色三分量（也可用 `.x/.y/.z`） |
| `$CA` | `@Alpha` | `float`，Alpha 透明度（注意 `A` 大写） |
| `$PSCALE` | `@pscale` | `float`，粒子缩放大小 |
| `$WIDTH` | `@width` | `float`，粒子大小或曲线宽度 |
| `$ID` | `@id` | `int`，粒子唯一 ID |
| `$AGE` | `@age` | `float`，粒子已存活时间（秒） |
| `$LIFE` | `@nage`（总寿命为 `@life`） | `float`，`$LIFE` 对应 0–1 归一化生命比例 `@nage`，而非总寿命 `@life` |
| `$AREA` / `$PERIMETER` | `@area` / `@perimeter` | `float`，配合 `Measure SOP` 生成的面积 / 周长图元属性 |
| `$CY`, `$NCY`, `$PT`, `$TPT`（Copy Stamp） | 无直接等价变量 | 改用 `For-Each` 循环 + `Block Begin` 的 `Fetch Metadata`（`detail(..., "iteration", 0)` / `numiterations`）或在 `Copy to Points` 前写入点属性 |

> [!WARNING]
> 迁移 `$LIFE` 时务必注意：**HScript 中的 `$LIFE` 取值范围是 `0..1`（生命周期百分比），在 VEX 中对应的内置属性是 `@nage`（Normalized Age）**；而 VEX 的 `@life` 表示粒子允许存活的总秒数。

**参考来源**：
- [Parameter expressions && 全局变量（SideFX 官方文档）](https://www.sidefx.com/docs/houdini/network/expressions.html)
- [Attribute Create && 局部变量（SideFX 官方文档）](https://www.sidefx.com/docs/houdini/nodes/sop/attribcreate.html)
- [Expression Cookbook（SideFX 官方文档）](https://www.sidefx.com/docs/houdini/ref/expression_cookbook.html)
- [扒一扒 Houdini 中的局部变量与 VEX 变量](http://sx8d.com/news_show/index?newsid=17912dc6ca484d0396238dffabadc0c7) · [Houdini VEX 之二：全局变量与局部变量（简书）](https://www.jianshu.com/p/2adc4cb6791e)

返回主章：[VOP与VEX核心编程](../04-VOP与VEX核心编程.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
