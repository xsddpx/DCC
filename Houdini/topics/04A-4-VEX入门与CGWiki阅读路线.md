[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# VEX 入门与 CGWiki 阅读路线

本专题汇总 Houdini 与 VEX 的系统化入门路线（CGWiki 官方指南、Joy of VEX 中文译本索引与捷佳视频教程），并梳理 SOP 几何层级及属性、局部变量、参数的核心用法。

[一、CGWiki 入门资源与阅读路线](#s-325f48b09) · [二、Joy of VEX 中文翻译索引](#s-3199b0eb3) · [三、SOP 脚本语言与几何层级](#s-2e199a800) · [四、属性、局部变量与参数操作](#s-7a6f5f3e6) · [五、捷佳 VEX 中文百科教程](#s-1c9b5f8e8)

> 本专题附 1 个工程或缓存文件，可前往 [工程与缓存索引](../工程与缓存索引.md#s-8c8b7eed6) 按内容检索。

---

<a name="s-325f48b09"></a>

## 一、CGWiki 入门资源与阅读路线

参考来源：[CGWiki - HoudiniGettingStarted](https://www.tokeru.com/cgwiki/HoudiniGettingStarted)。若从 Maya 转向 Houdini，建议先阅读 [MayaToHoudini](https://www.tokeru.com/cgwiki/MayaToHoudini)。

- **前期准备**：下载免费学习版 [Houdini Apprentice](https://www.sidefx.com/products/houdini-apprentice/)，先跟随 [SideFX 官方入门路径](https://www.sidefx.com/learn/getting_started/) 或 [SideFX 入门网络研讨会视频](https://www.youtube.com/watch?v=4d0q-iNXHIo) 熟悉视口操作与 SOP 网络基础。
- **CGWiki 推荐阅读顺序**：
  1. [Houdini 基础速查](https://www.tokeru.com/cgwiki/Houdini)：大量短小高频示例。
  2. [HoudiniTutorials](https://www.tokeru.com/cgwiki/HoudiniTutorials)：实战向图文教程。
  3. [Houdini_Lighting_Shading](https://www.tokeru.com/cgwiki/Houdini_Lighting_Shading)：布光、材质与出图。
  4. [HoudiniVolumes](https://www.tokeru.com/cgwiki/HoudiniVolumes)：体积与 VDB 基础。
  5. [JoyOfVex](https://www.tokeru.com/cgwiki/JoyOfVex)：VEX 入门主线课程。
  6. [HoudiniDops](https://www.tokeru.com/cgwiki/HoudiniDops)：动力学解算。

---

<a name="s-3199b0eb3"></a>

## 二、Joy of VEX 中文翻译索引

由译者 **PB_zz** 整理的《JoyOfVex 中文翻译教程 Plus 版》B 站专栏索引（原英文系列地址：[CGWiki JoyOfVex](http://www.tokeru.com/cgwiki/index.php?title=JoyOfVex)），完整目录见 [JoyOfVex 中文翻译总索引](https://www.bilibili.com/read/cv782806/)。

> [!NOTE]
> 原英文教程与译者中文翻译均为免费公开分享，请勿用于盗用或商业贩卖。

| 章节 | 链接 | 章节 | 链接 | 章节 | 链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 第 01 章 | [cv751784](https://www.bilibili.com/read/cv751784) | 第 07 章 | [cv765129](https://www.bilibili.com/read/cv765129) | 第 14 章 | [cv771133](https://www.bilibili.com/read/cv771133) |
| 第 02 章 | [cv752246](https://www.bilibili.com/read/cv752246) | 第 08 章 | [cv765865](https://www.bilibili.com/read/cv765865) | 第 15 章 | [cv771276](https://www.bilibili.com/read/cv771276) |
| 第 03 章 | [cv752349](https://www.bilibili.com/read/cv752349) | 第 09 章 | [cv766043](https://www.bilibili.com/read/cv766043) | 第 16 章 | [cv776716](https://www.bilibili.com/read/cv776716) |
| 第 04 章 | [cv752596](https://www.bilibili.com/read/cv752596) | 第 10 章 | [cv766219](https://www.bilibili.com/read/cv766219) | 第 17 章 | [cv776806](https://www.bilibili.com/read/cv776806) |
| 第 05 章 | [cv752833](https://www.bilibili.com/read/cv752833) | 第 11 章 | [cv770654](https://www.bilibili.com/read/cv770654) | 第 18 章 | [cv776907](https://www.bilibili.com/read/cv776907) |
| 番外篇 | [cv761219](https://www.bilibili.com/read/cv761219) | 第 12 章 | [cv770742](https://www.bilibili.com/read/cv770742) | 第 19 章 | [cv777004](https://www.bilibili.com/read/cv777004) |
| 第 06 章 | [cv764509](https://www.bilibili.com/read/cv764509) | 第 13 章 | [cv770883](https://www.bilibili.com/read/cv770883) | 第 20 章 | [cv777078](https://www.bilibili.com/read/cv777078) |

---

<a name="s-2e199a800"></a>

## 三、SOP 脚本语言与几何层级

以下概念整理自知乎专栏 [Houdini SOP 与 VEX 入门](https://zhuanlan.zhihu.com/p/70266411)。

### 1. Houdini 常用脚本语言

Houdini 不仅支持节点式编程，还内置多种脚本语言，按用途可分为**参数表达式语言**与**泛用型脚本语言**：

| 分类 | 语言 | 定位与特点 |
| :--- | :--- | :--- |
| 参数脚本语言（表达式） | HScript Expression | 传统默认脚本语言，主要用于控制节点参数表达式 |
| 参数脚本语言（表达式） | Python HOM | 较新的对象模型脚本语言，功能强大但语法相对繁琐 |
| 泛用型脚本语言 | VEX | 高性能的类 C 谱系脚本语言，用于编写自定义几何处理逻辑或 Shader |
| 泛用型脚本语言 | Python HOM | 全能通用编程语言，适合复杂管线、工具开发与外部交互 |

| 参数脚本语言示意图 | 泛用型脚本语言示意图 |
| :--- | :--- |
| ![参数脚本语言](../../media/79c0cd074e837e.jpg) | ![泛用型脚本语言](../../media/562e95cb08b065.jpg) |

### 2. 几何对象的四级层次

SOP 处理的核心是几何对象（Object），其内部数据按粒度划分为四个层级，数据在 SOP 节点网络中逐层流动：

| 层级 | 含义与对应对象 |
| :--- | :--- |
| **Detail** | 最高层级数据，对应整个几何对象（Object）的全局信息 |
| **Primitive** | 几何对象中的组成部件，如三角面片、多边形、NURBS 曲面或 Volume |
| **Point** | 几何空间中的一个具体点（携带位置 `P` 等信息） |
| **Vertex** | 顶点的引用关系：一个 Point 可被多个相邻 Primitive 共享，各 Primitive 分别保存一份对该 Point 的引用即 Vertex |

![几何对象的四级层次结构](../../media/54425b7a40ee43.jpg)

*图：Detail、Primitive、Point 与 Vertex 四级几何层级关系*

---

<a name="s-7a6f5f3e6"></a>

## 四、属性、局部变量与参数操作

VEX 中使用的数据按作用域与生命周期可分为三类：**属性（Attribute）**、**局部变量（Variable）** 与 **参数（Parameter）**。

### 1. 几何属性（Geometry Attribute）

每个几何层级都会将该层级的所有元素组织成一张属性表（例如 Point 表、Primitive 表），我们可以为各个元素定义位置、法线或自定义数值等属性。

| 几何属性概念示意 1 | 几何属性概念示意 2 |
| :--- | :--- |
| ![几何属性概念示意 1](../../media/320d214a62b1d7.jpg) | ![几何属性概念示意 2](../../media/3aeeb56203c899.jpg) |

在 SOP 中处理属性最常用的节点是 **Attribute Wrangle**（“Wrangle”直译为“放牧”，即对指定层级的全部元素及其属性进行批量读写与加工）。

![Attribute Wrangle 节点界面](../../media/8dad22ccd1c79e.jpg)

*图：Attribute Wrangle 节点及运行层级设置*

围绕属性的**增、删、查、改**四种核心操作如下：

#### 读取与修改属性

- **同层级读取/修改**：直接使用 `@变量名`。
- **多输入端读取**：Attribute Wrangle 最多支持 4 个输入端（从左到右编号为 `0~3`，索引从 `0` 开始）。若要读取第 2 个输入端（索引 `1`）的点位置属性 `@P`，常用三种写法：
  1. `point(1, "P", @ptnum)`
  2. `point(@OpInput2, "P", @ptnum)`
  3. `v@opinput1_P`
- **不同层级间读取**：使用 `point(...)`、`prim(...)`、`detail(...)` 等函数跨层级取值。

> [!TIP]
> 1. 性能上方式（3）`v@opinput1_P` 最优，建议优先使用，但它存在一定适用限制（见左下方说明图）。
> 2. 使用 `@` 语法读取非浮点属性（如 `vector`、`int`、`string`）时，必须在 `@` 前加上对应的数据类型前缀（如 `v@`、`i@`、`s@`），否则编译器会默认按 `float` 处理。

| `opinput` 快捷语法的局限 | 属性数据类型与 `@` 前缀对照 | 跨层级属性读取函数示例 |
| :--- | :--- | :--- |
| ![opinput 语法局限](../../media/23da0f46d4185e.jpg) | ![数据类型简写对照](../../media/ef3bfd34ca8e20.jpg) | ![跨层级读取函数](../../media/e63ac79207755b.jpg) |

#### 增加与删除属性

- **增加属性**：在 VEX 中使用 `数据类型 @变量名 = 初始常量;`（或简写前缀，如 `f@myval = 0;`）。先在 Attribute Wrangle 中选定处理层级（如 Points），再编写代码：

![选定处理层级为 Points](../../media/282f064ba4c72f.jpg)

*图：在 Attribute Wrangle 的 Run Over 中选定处理层级*

```c
float @myval = 0;
@myval += 1;
```

> [!WARNING]
> 声明新属性时，等号右侧的初始值**必须是常量**，不能包含任何函数调用或表达式运算。

| 正确写法（右值为常量） | 报错写法（右值包含运算或函数） |
| :--- | :--- |
| ![定义属性正确写法](../../media/89e2b0d2ba0b09.png) | ![定义属性报错写法](../../media/589b0f554d9d5c.png) |

- **删除属性**：VEX 本身不直接提供删除属性的函数，通常使用 **Attribute Delete** 节点清理。属性一旦创建便会在下游节点网络中持续存在并全局可见，因此非常消耗内存与性能；确认不再使用的中间属性应及时用 Attribute Delete 删除。

### 2. 局部变量（Variable）

仅在当前 Wrangle 节点内部使用的临时数据，无需定义为几何属性，应声明为**局部变量**（用法与标准 C 语言一致，节点执行完毕即释放空间）。

> [!NOTE]
> 使用变量组装向量（`vector`）时必须调用 `set()` 函数。花括号 `{ a, b, c }` 仅当 `a, b, c` 全为常量数字时有效；若包含 `@y` 等变量，编译器会报错：`Syntax error, unexpected identifier, expecting '}'.`

| 花括号包含变量导致报错 | 改用 `set()` 函数组装向量 |
| :--- | :--- |
| ![花括号报错示例](../../media/1f448ccdaabbbc.png) | ![使用 set 函数正确示例](../../media/219c26720109ce.jpg) |

### 3. 节点参数（Parameter）

Parameter（参数）显示在节点的参数面板中，用于交互式控制节点行为。常用操作包括：

- **面板自动链接**：右键点击源参数选择 `Copy Parameter`，再右键点击目标参数选择 `Paste Relative Reference`。

![参数自动相对引用演示](../../media/d434c15127dc1e.gif)

*图：通过 Copy Parameter 与 Paste Relative Reference 建立参数链接*

- **面板手动链接（HScript 表达式）**：在目标参数栏输入 `ch("源参数路径")`，源参数路径共有三种常见写法：

![ch 函数参数路径三种格式](../../media/3a258fef0d7abd.jpg)

*图：`ch()` 表达式中源参数路径的三种引用格式*

- **面板手动创建参数**：在参数编辑界面的 `Parameter Description` 中区分 **Name** 与 **Label**——`Name` 是参数的内部真实标识符（供 `ch("参数名")` 与 VEX 引用，不能包含空格）；`Label` 仅用于 UI 界面显示，可以包含空格。

![手动创建参数与 Name/Label 区分](../../media/677370ee3cd5a6.jpg)

*图：在 Parameter Interface 中创建自定义参数*

- **在 Wrangle 中通过代码生成与读取参数**：使用 `chi`、`chf`、`chv`、`chs` 或 `chramp` 在 VEX 中声明参数后，点击代码框旁的生成参数按钮即可自动在面板创建对应控件，同时代码可直接读取该参数值。

![Wrangle 中自动生成参数控件](../../media/3613c20a84e3fe.gif)

*图：在 Attribute Wrangle 中编写 `ch*` 函数后一键生成面板参数*

- **在参数面板读取 VEX 属性**：参数面板表达式不能直接写 `@属性名` 来读取 VEX 创建的几何属性（原专栏未展开具体跨上下文读取写法）。

---

<a name="s-1c9b5f8e8"></a>

## 五、捷佳 VEX 中文百科教程

- 视频教程地址：[VEX 中文百科（B 站合集）](https://www.bilibili.com/video/BV12W411x7df/)
- 教程工程文件：[捷佳VEX教程 · 工程 1 (.hip)](../../media/04A-4-捷佳VEX教程-01.hip)

返回主章：[VEX高频函数、半边拓扑与实战代码库](../04A-VEX高频函数、半边拓扑与实战代码库.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
