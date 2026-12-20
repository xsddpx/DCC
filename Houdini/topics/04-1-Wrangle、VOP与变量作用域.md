[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Wrangle、VOP 与变量作用域

[Attribute VEX](#s-74b9abfef) · [关于Houdini中VEX的知识](#s-699a6ecbe) · [WRANGLE汇总](#s-72a7d2e7d) · [Wrangle&Snippet](#s-a8b98b806) · [Primitive Wrangle 中的点号](#s-583309ac1) · [Houdini VOP 数据类型 和 接口颜色](#s-4dc149892) · [vop](#s-26735db18)

<a name="s-74b9abfef"></a>

## Attribute VEX

<a name="s-d348fff9a"></a>

#### [VEX语言的保留关键字（Reserved Keywords）](https://www.sidefx.com/docs/houdini/vex/lang.html)

break, bsdf, char, color, const, continue, do, dict, else, export, false, float, for, forpoints, foreach, gather, hpoint, if, illuminance, import, int, integer, matrix, matrix2, matrix3, normal, point, return, string, struct, true, typedef, union, vector, vector2, vector4, void, while

<a name="s-b558d0589"></a>

#### Attribute vex

- point
- normalize
- [inpointgroup](05B-5-Vellum属性表与课程笔记.md#p-bee6819915)
- if
- chi

<a name="s-855bb35c1"></a>

#### VEX基础知识讲解

VEX支持多线程

[内置属性与通用属性 --- Geometry attributes (sidefx.com)](https://www.sidefx.com/docs/houdini/model/attributes.html)

> <em>[Intrinsic attributes](https://www.sidefx.com/docs/houdini/model/attributes.html)</em>

> 内置属性：从几何图形派生的计算值，可以像普通属性一样访问内置属性

> 您可以在几何电子表格中显示固有属性。默认情况下，它们不会显示。

> ```less
> prim("../volume1", 0, "intrinsic:bounds", 0)`
> 不能使用 @ 属性快捷方式读取 VEX 争吵片段中的内在内容。
> 但是可以使用 primintrinsic 和 detailintrinsic 直接读取内部函数
> 而不是使用 intrinsic: 前缀
> ```

> <em>[Common attributes](https://www.sidefx.com/docs/houdini/model/attributes.html)</em>

> 通用属性：功能性属性，也就是houdini可以识别这类属性名字，并将其应用到特定功能

```mermaid
---
title: set_v_attVOP
---
flowchart LR
classDef css fill:#f88

通用属性 --> |整数类|`ptnum`numpt`id
通用属性 --> |浮点类|`pscale`width`Alpha`Time`Frame
通用属性 --> |矢量类|`P`N`v`scale`uv`Cd`up`orient
```

<a name="s-5f04c84ab"></a>

#### VEX现阶段常用函数讲解

1. rand随机
2. ceil向下取整

   abs绝对值

   sqrt平方根

   sin
3. set
4. if
5. %求余

   \=\=判断

   && ||
6. fit fit01
7. @group_name创建组

   [Autobind Groups by Name](#p-3826b07d03)

![VEX现阶段常用函数讲解](../../media/d8775abbab74f7.png)

![VEX现阶段常用函数讲解](../../media/5f6f074c78405d.png)

<a name="s-2165091b2"></a>

#### VEX第二阶段常用函数讲解

1. addpoint 创建点
2. removepoint 删除点

   removeprim
3. setpointattrib 设置点属性
4. removepointattrib 删除点属性
5. setpointgroup 设置点组

   setprimgroup
6. removepointgroup 删除点组
7. inpointgroup 是否在点组内

   inprimgroup
8. npointsgroup 组内点数量
9. neighbourcount 点的邻居数量
10. npoints 对象总点数
11. primpoint 面上某顶点的点序号

---

<a name="s-699a6ecbe"></a>

## 关于Houdini中VEX的知识

- 关于Houdini中VEX的知识
- [https://weibo.com/ttarticle/p/show?id=2309404477833547219182](https://weibo.com/ttarticle/p/show?id=2309404477833547219182)
- 关于Houdini中VEX的知识

---

<a name="s-0fe4ffdc1"></a>

##### Vex language：vex语言

- Int：整数值（-1，0，1）
- float：浮点数/小数（-1.1，1.1，）
- vector2：2维适量，使用它表示纹理坐标或UV {0，0}，{0.1，0.2，}
- vector：3维矢量，可以表示位置，方向，法线或颜色{0，0，0}，{0.3，0.5，-0.5}
- vector4：4维矢量，使用它来表示齐次坐标中的位置或使用alpha（RGBA）{0，0，0，0} {0.1，0.2，-0.3，0.4}
- array：数组（排列）
- matrix2：2维矩阵（表示2D旋转，如：平面）{ {1，0}，{0，1} }
- matrix3：3维矩阵（表示3D旋转或位移，缩放）{ {1，0，0}，{0，1，0}，{0，0，1} }
- matrix： 4维矩阵（表示3D的变换如：旋转或位移，缩放）{ {1，0，0，0}，
- {0，1，0，0}，{0，0，1，0}，{0，0，0，1} }
- String：字符串（属性的命名都是字符串，如：“name”）

<a name="s-a017d5d24"></a>

##### Vex书写

- float（浮点数）--- f@+name（属性名称）
- <strong>vector2（2维矢量）---u@+name（属性名称）</strong>
- vector（3维矢量）--- v@+name（属性名称）
- vector4（4维矢量）-- p@+name（属性名称）
- int（整数）-- i@+name（属性名称)
- matrix3(3维矩阵）-- 3@+name（属性名称）
- matrix2（2维矩阵）-- 2@+name（属性名称）
- matrix （4维矩阵）-- 4@+name（名称）
- string（字符串）-- s@+name(属性名称）

<a name="s-77d1606e0"></a>

##### 不需要指定属性类型（常用的属性类型）

<strong>vector:(3维矢量）</strong>

@P，@accel（加速度），@Cd(颜色） ,   @N（法线） ,  @scale（缩放/大小）
@force（力场），@rest（初始状态），@top（顶点），@torque（转矩），@up（向上/上升）
@uv， @v（速度）

<strong>vector4：（4维矢量）</strong>

@backtrack（返回），@orient（朝向），@rot（旋转）

<strong>int：（整数）</strong>

@id  ， @nextid（下一个id），@pstate（帕特），@elemnum：元素序号，@ptnum：点的序号，@primnum：面的序号，@vtxnum：顶点序号，@numlem：元素的总数，@numpt: 点的总数，@numprim：面的总数，numvtx：顶点的总数，

@group\_\*（\*指组的名称）：打组

<strong>string：（字符串）</strong>

@name     @instance（粒子替换）

<a name="s-66b026712"></a>

##### 4.Accessing globals：全局变量

@Time：时间   @Frame：帧  @SimTime：解算时间
@SimFrame：解算帧  @TimeInc：帧速率（1/\$FPS,24帧1秒）
读取属性
float a = @P.y;
float b = @opinput1\_Cd.y;//读取第二个输入端 同一物体序号点的Cd属性
//常用属性读取不用标明数据类型
float c = v@opinput1\_foo.y;  //Houdini不认识的属性必须标明数据类型

vector color = point(1, ”Cd” ,0);最后的0是点序号

color = prim(1, ”Cd” ,0);

color = vertex(1, ”Cd” ,0);

color = detail(1, ”Cd” ,0);

---

<a name="s-72a7d2e7d"></a>

## WRANGLE汇总

[关于动态模拟的十个高级知识](05-1-动力学输入、数据与求解顺序.md#s-52022997e)

这段官方解释主要是在说明Houdini中的唯一标识符是如何工作的。

首先是「universally unique ID」，这是一个128位数字，用于唯一标识数据包。这个ID跨越了所有模拟、所有机器和所有时间段，可以用于检查数据包是否被分享或在每个时间步重新创建。这个唯一ID在对象和数据项的详细信息视图中显示。

然后是「object ID」，这是一个简单的整数，用于唯一标识当前模拟中的对象。与普通ID不同，它不是跨不同模拟网络、计算机、模拟运行等唯一的。在同一模拟中，多个对象可以有相同的名称，但是所有对象都有唯一的对象ID。

此外，每个对象还有一个对象名。对象名称本质上只是方便的表示方法，可以设置名称以使其比简单的对象ID更易于记忆和识别。对象名称不是唯一的，即使在同一模拟中，多个对象也可以有相同的名称。

在对象创建节点（如RBD Object DOP或Empty Object DOP）中，有一个「Object Name」参数控制创建对象的名称。如果使用「Number of Objects」参数同时创建多个对象，则可以使用本地变量\$OBJ将所创建的对象编号附加到名称中。例如，如果Object Name为brick \$OBJ，而Number of Objects为3，则Houdini将创建名为brick0、brick1、brick2的对象。

默认情况下，详细视图以对象名称显示对象，但是可以切换为显示对象ID。

---

<a name="s-922b9706f"></a>

### wrangle属性转移

[参阅 Wrangle 的遍历层级与点、面对应](05B-5-Vellum属性表与课程笔记.md#p-7fa69882ba)

---

<a name="s-30af025ee"></a>

### [Attribute Wrangle (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/attribwrangle.html)

![Attribute Wrangle (sidefx.com)](../../media/cbde20b0b5f695.png)

![Attribute Wrangle (sidefx.com)](../../media/cb3b215e9c47c1.png)

<a name="s-5398497e1"></a>

##### <strong>Code</strong>-<strong>Enforce Prototypes(强制声明)</strong>

勾选后需要对使用的所有属性提前声明

- For example:

  ```c
  *// Declare bindings*
  int @ptnum;
  float @Frame;
  vector @Cd;

  // Use bindings after declaration
  int pointnum = @ptnum;
  float red = @Cd[0] / @Frame;
  ```

<a name="s-e5d5ec7cb"></a>

##### <strong>Autobind by Name（自动绑定参数/属性）</strong>

> Attribute Name:几何属性

> Vex Parameter:vex参数

- 默认勾选的话，自动将vex参数名称绑定到几何属性，也就是vex中的@P与geo中的@P是一样的[^n51-1]

  例如使用@P=0；将在几何属性创建P=0

- 取消勾选的话，vex中的@P与geo中的@P是不对应的，因此必须手动bind，geo才知道wangle里的@P代表了什么属性

<a name="p-3826b07d03"></a>

<a name="s-242c4ad6f"></a>

##### <strong>Autobind Groups by Name</strong>

- 自动将任何组绑定到前缀为"group\_"的整数参数。

  也就是可以直接使用<kbd>@group_in=1；</kbd>来指代名为in的组

- 否则，需要手动bind：<kbd>`Group Name：in VEX Parameter：in`</kbd>然后使用@in来指代名为in的组

<a name="s-cadd656c6"></a>

##### <strong>Evaluation Node Path</strong>

像 \`ch()\` 这样的 VEX 函数通常针对此节点进行评估。在此处输入节点路径以覆盖路径搜索的起始位置。这对于嵌入到数字资产中非常有用,您希望搜索从资产根开始。

<a name="s-44cc34c95"></a>

##### Export Parameters

导出 VEX 参数时，如果绑定属性不存在，则将创建绑定属性。此模式可用于覆盖 VEX 着色器上的导出选项，以避免写入或创建某些属性。模式匹配 VEX 参数，而不是绑定属性。该属性仍将绑定以供读取。

<a name="p-6f130fa8e9"></a>

<a name="s-2def6cd02"></a>

##### <strong>Attribute To Match（id）</strong>

- 用于<strong><kbd>opinput#\_属性</kbd></strong>匹配的属性。此属性必须存在于两个输入上才能完成匹配。否则，匹配是通过元素编号（即，在点上运行时的点数）完成的。该属性应为整数或字符串属性。
- [也就是v@opinput#_Cd不是按照@ptnum匹配，而是@id的方式匹配，如下两个vex是相同的](04-4-条件分支、循环与通道读取.md#p-ee1f6db492)

  ```c
  @Cd=@opinput1_Cd; //把input1的@Cd属性赋予input1
  //当**Attribute To Match 为id **，且id存在时，也就相当于
  ```

  ```c
  int numpt=npoints(1);
  for(int i=0; i < numpt; i++)
  {
  int id=point(1,"id",i);
  if(@id==id)
  {
  @Cd=point(1,"Cd",i);
  }
  }
  ```

---

<a name="s-3216d803c"></a>

### [Geometry Wrangle(sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/dop/geometrywrangle.html)

![Geometry Wrangle(sidefx.com)](../../media/e04a1a3a5297f6.png)

![Geometry Wrangle(sidefx.com)](../../media/edbe96d1957822.png)

![Geometry Wrangle(sidefx.com)](../../media/4296d0f3786d85.png)

<a name="p-effb4eb412"></a>

<a name="s-82850b5d9"></a>

##### <strong><strong>[Bindings-Geometry](05-1-动力学输入、数据与求解顺序.md#p-8b9287d07b)</strong></strong>

> 要处理的几何体，也就是DOP中上一帧产生的几何体
> 不同于SOP wrangle，dop wrangle只有一个input，并且input往往包含了geometry,constrains,collision等多套系统，因此微解算器都是使用Binding指定处理哪个GEO

<a name="s-97a92e156"></a>

##### <strong>Field Name, VEX Parameter</strong>

可选地将此对象的标量、矢量、矩阵或索引字段绑定到 CVEX 函数。它们将在每个元素的当前"P"位置进行采样。

然后,您可以使用 @ 语法访问这些字段,该语法引用给定的参数。

<a name="p-dbc01c87dc"></a>

<a name="s-5bb73077a"></a>

##### <strong><strong>Input</strong></strong>

> 它们控制可在 VOP 内部访问的四个虚拟输入。

> 可以使用 VOP 的 OpInput1-4 线访问它们，或者在使用 VEXpressions 时使用 @OpInput1-4 字符串参数访问它们。

> 它们也可以使用接受输入编号的 VEX 函数以 0-3 的数字形式访问。

1. <strong>None</strong>
   无
2. <strong>SOP</strong>
   使用SOP作为input[^n51-2]
3. <strong>DOP Data</strong>
   - 参考当前DOP中的数据作为input。

     指定为<strong>对象/数据</strong>[^n51-3]，例如，pyro1/vel[^n51-4] 或 popobject/Geometry[^n51-5]
   - Use this object's Date （<strong>使用此对象的数据）</strong>指定连接到当前求解对象的数据，也就是可以省去对象路径[^n51-6]，也就是说上述指定可以直接使用vel和Geometry
4. <strong><strong>Myself</strong></strong>
   引用当前正在处理的geometry，一般在DOP中都会使用此选项[^n51-7]
5. <strong>Nth Context Geometry</strong>
   这些是指连接到父DOP网络1/2/3/4端口的sop geometry
   注意：此处的sop geometry不同于要处理的[dop geometry](#p-effb4eb412)[^n51-8]
6. <strong>Myself (No Reads from Outputs)</strong>
   参照当前处理的几何图形。不创建副本，因此由用户确保不会从绑定的任何属性进行读取。

---

<a name="s-086ae572c"></a>

### [POP Wrangle (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/dop/POPwrangle.html)

![POP Wrangle (sidefx.com)](../../media/d4680e03faa0c3.png)

![POP Wrangle (sidefx.com)](../../media/1d48acc01c57da.png)

![POP Wrangle (sidefx.com)](../../media/2a4fec0cc0ccdc.png)

![POP Wrangle (sidefx.com)](../../media/1a8595a89bfa8e.png)

[^n51-1]: 整数属性将绑定到整数参数。浮点属性将绑定到浮点数、矢量、点、矩阵或矩阵4，具体取决于其元组大小。字符串属性将绑定到字符串。

[^n51-2]: 在运行 VEX 之前,SOP 几何将进行烹饪,并将结果连接到此输入。

[^n51-3]: Object/DataName

[^n51-4]: 当前DOP中 pyro1 对象的速度场(将显示为三个卷原语)。

[^n51-5]: 当前DOP中 popobject下的Geometry

[^n51-6]: 启用后，DOP 数据指定附加到当前已解决对象的数据的名称。这通常等同于 OBJID/DataName，但使用 OBJID 需要设置“每个对象的求解器”切换开关，以防止相互影响者使用 RBD 等求解器。如果引用的数据是当前正在处理的几何图形，则会创建副本（类似于“我自己”绑定选项）。

[^n51-7]: 比较特殊，因为必须复制，以便 VEX 函数可以引用其原始形式

[^n51-8]: 注意：此处的sop geometry不同于要处理的geometry

---

<a name="s-a8b98b806"></a>

## Wrangle&Snippet

- 每个Wrangle都能构建一段完整的VEX代码，使用这段代码对输入数据进行所需的计算，进而输出结果。
- 在早期的版本中，Wrangle内部实际就是一个<strong>Attribute VOP</strong>节点（一个VOP环境），编写代码的窗口<strong>VEXpression</strong>直接关联到VOP内的一个<strong>Snippet</strong>，也就是说Wrangle就是在调用VOP的snippet功能。而在新版中，官方去除了复杂的接口调用和文件加载，将仅具有snippet功能的Attribute VOP版本，作为了新Wrangle的核心，使得Wrangle运行更快。所以说，Wrangle的本质就是VOP，就是代码片段Snippet。但是无论是怎样的形式，这些Wrangle，这些可以编写代码的片段，或者这些VOP中连接的节点网络，都将被转化为完整的VEX代码（补全的上下文），再经由编译器编译为能够执行的机器码。
- 所以像Wrangle，像Snippet，像VOP的节点网络实际上都是在做一件事，就是：简化主代码的外部包装。正是因为这些节点，才让我们不用编写那么底层的VEX代码，而将精力放在主要功能的实现上，这点和Python很像。
- houdini中许多地方存在Wrangle。最常用的是SOP层级下的[Attribute Wrangle](../节点与术语速查.md#p-8ba96e67ef)，它有一系列预设节点：[Point Wrangle](../节点与术语速查.md#p-4a8cd8a21d)、[Primitive Wrangle](../节点与术语速查.md#p-ea335d58de)、[Vertex Wrangle](../节点与术语速查.md#p-c91a5abb44)。另外，SOP中还有专门变形几何体的<strong>Deformation Wrangle</strong>，专门用于KineFX的<strong>Rig Attribute Wrangle</strong>，专门处理体积数据的<strong>Volume Wrangle</strong>和<strong>HeightField Wrangle</strong>。除了SOP，其他层级也有Wrangle的影子，像DOP层级的<strong>Geometry Wrangle</strong>、<strong>POP Wrangle</strong>、<strong>Gas Field Wrangle</strong>，CHOP层级的<strong>Channel Wrangle</strong>。这些地方都可以编写和运行VEX代码，只是其所处的上下文，和能处理的对象有所不同。如果进入它们的内部，基本都能看到一个VOP节点，并且帮助我们链接到了一个能够编写VEX代码的<strong>Snippet</strong>节点。
- 上下文的不同、和处理数据的不同，决定了各Wrangle在运作时存在的一些细微差异。
  - 比如Wrangle所处理数据可能有所不同，那么适用它的可修改属性就会不同，[Attribute Wrangle](../节点与术语速查.md#p-8ba96e67ef)操作点线面，所以有 <em>@ptnum</em> 、 <em>@numpt</em> 、 <em>@primnum</em> 等这些[索引属性](04-6-属性类别、索引与组.md#s-ee9c37c17)，[Volume Wrangle](../节点与术语速查.md#p-8dce9c61f5)因为处理的是体积数据，所以没有这些索引属性，但它有 <em>@center</em> 、 <em>@size</em> 、 <em>@BB</em> 等这些独属于体积的属性。
  - 再比如，在[Attribute Wrangle](../节点与术语速查.md#p-8ba96e67ef)中我们可以通过`@attribute_name=value;`的方式创建新的属性，但是在[Volume Wrangle](../节点与术语速查.md#p-8dce9c61f5)中就不可以。
  - 再比如SOP层级下的Wrangle，基本都是在处理几何数据，而CHOP层级的Wrangle则是在处理通道数据。
- 需要注意的是，在Houdini内部很少直接编写底层的VEX代码，我们都是将VEX代码写在wrangle中，或者snippet中。这些代码片段将被通道引用到VOP中，然后用于生成最终的VEX代码。从wrangle到最终VEX的转换将导致大量替换。特别是在VEX接收代码之前，`$`将启用全局变量，`\`将触发转义序列。可以使用`chr(92)`生成反斜杠`\`，使用`chr(36)`生成美元符号`$`。
- 在Wrangle或Snippet中进行编辑时，可以使用快捷键<strong>Ctrl + E</strong>调出一个单独的代码文本编辑器，还可以按快捷键<strong>Ctrl + Enter</strong>来提交更改以刷新结果。

<a name="s-08598c720"></a>

### 隐蔽的snippet

<a name="s-49750eedd"></a>

#### 单行编辑框

- 除了这些显式的、能够给我们提供编写VEX代码环境的Wrangle节点，还有很多节点也内置了代码片段的功能。像<strong>Attribute Expression</strong>节点，这个节点是为了帮助我们从HScript过度到VEX而设计的，它提供了简化了的、便捷的、如同HScript表达式的书写方式，还能贴心的自动生成对应的VEX代码方便我们学习和比对，进入其内部就能发现它和<strong>Attribute Wrangle</strong>的核心一模一样，所以它就是一个外表参数不一样的，封装的不一样的Wrangle节点。
- 这些地方一般用来编写单行的VEX代码（或者叫表达式），并且行末不用分号。如果想要编写多行代码，可以使用快捷键<strong>Ctrl + E</strong>或者<strong>Alt + E</strong>调出单独的代码文本编辑器，进而书写多行代码，多行代码使用`return`返回最终结果，不`return`则视为返回0。
- 除此之外，还有很多类似的节点也有这类单行编辑框，它们可能有一些各自的注意事项，在使用前一定要记得查阅帮助。

<a name="s-ce33671d0"></a>

#### 多行编辑器

- 仔细寻找，你还能发现很多地方也有类似<strong>VEXpression</strong>的参数，当此参数处于打开状态时，会出现一个多行编辑器，您可以在其中编写一段VEX代码。DOP中就存在很多这样的节点，像[POP Color](../节点与术语速查.md#p-8bebf4dddd)、[POP Kill Awaken](05-2-POP发射、受力与碰撞.md#s-68601ee65)等等，激活后就可以用来编写VEX代码。这些地方虽然和正式编写VEX代码的Wrangle有一点点区别，但还是可以看作是一个能够编写简单VEX代码片段的简单Wrangle。
- 在这些节点的代码编辑器中，我们可以使用一个特殊的功能：获取节点上的其它参数（注意这和上下文函数的参数概念不同），并将其作为局部变量对其进行修改。实际上这才是多行编辑器最主要的功能：使用VEX代码片段结合属性、函数等，来修改参数的值。
- 这个多行编辑器一般都有一个下拉菜单，其中包含了一些有用的VEX预置片段。菜单中有一个<strong>Pass through</strong>选项，点击它会生成例如`wind = wind;`的预置代码，用来提示你当前节点上可修改参数的名称，这可以作为编写你自己代码的起点。但没有必要非像这样（`wind = wind;`）将参数值分配给自己，它只是一个提示。列举一个操作：在[POP Color](../节点与术语速查.md#p-8bebf4dddd)节点上使用随机函数修改color参数`color = rand(@id);`。
- 还可以使用 `.` 运算符提取向量参数的分量。就像这样：`t.x = t.x + 1;`。
- 上述参数是系统预置好的参数，所以可以直接通过参数名访问，但如果要访问用户创建的参数，还请使用[ch()通道引用类函数](04-4-条件分支、循环与通道读取.md#s-806fef217)。
- 在多行编辑器中进行编辑时，也可以按<strong>Ctrl + Enter</strong>来提交更改并刷新结果。

<a name="s-340e9a6df"></a>

### 运行模式

- 大多数Wrangle节点能自发的以并行的方式运行，像SOP中的[Volume Wrangle](../节点与术语速查.md#p-8dce9c61f5)会并行的运行在每个体素上，像DOP中的[POP Wrangle](../节点与术语速查.md#p-abec5ab048)会并行的运行在每个粒子上。
- [Attribute Wrangle](../节点与术语速查.md#p-8ba96e67ef)节点则可以通过两种不同的方式执行 VEX 代码：串行和并行。

<a name="s-e75b1860d"></a>

#### 串行模式

- 将<strong>Run Over</strong>参数设置为<strong>Detail（only once）</strong>，Wrangle会在串行模式下工作。
- 在串行模式下，<strong>VEXpression</strong>窗口中编写的VEX代码将被执行一次。这是通常的编程工作流程，代码逐行执行并最终产生一些结果。
- 串行模式下可以不输入任何几何体。

<a name="s-3ca6e1688"></a>

#### 并行模式

- 将<strong>Run Over</strong>参数设置为<strong>Primitives</strong>、<strong>Points</strong>、<strong>Vertices</strong>或<strong>Number</strong>，Wrangle会在并行模式下工作。
- 至少需要有一个点（或几何体）作为输入才能在并行模式下工作。例如将一个box连接到您的Wrangle节点，并选择运行在<strong>Points</strong>上，<strong>VEXpression</strong>窗口中编写的VEX代码将在这8个点上同时执行（这就是为什么它被称为并行）。

---

<a name="s-583309ac1"></a>

## Primitive Wrangle 中的点号

在Houdini的\*\*Primitive Wrangle节点\*\*（即Wrangle节点的“Run Over”模式设置为\*\*Primitives\*\*）中，`@ptnum` \*\*并非直接表示当前图元（Primitive）的索引\*\*，而是表示\*\*附加到当前图元上的某个点的索引\*\*。具体含义如下：

---

<a name="s-0a11bdd99"></a>

##### 1. \*\*`@ptnum` 在Prim模式下的含义\*\*

- \*\*`@ptnum` 是点属性（Point Attribute）\*\*，代表\*\*当前处理图元关联的任意一个点的编号\*\*（通常是该图元的第一个顶点对应的点）。
- 例如，一个多边形（Polygon）图元由多个顶点（Vertices）构成，每个顶点关联一个点（Point）。在遍历图元时，`@ptnum` 可能返回该图元中第一个点的编号，但\*\*结果不固定且依赖具体实现\*\*，因此\*\*不建议在Prim模式下依赖`@ptnum`\*\*。

---

<a name="s-62b3aab9c"></a>

##### 2. \*\*Prim模式下应使用的正确变量\*\*

- \*\*`@primnum`\*\*：
  当前处理的图元（Primitive）的唯一索引（从0开始），是\*\*Prim模式下的核心变量\*\*。
- \*\*`i@numprim`\*\*：
  当前几何体中图元的总数量。
- \*\*`i@numelem`\*\*：
  正在处理的元素总数（在Prim模式下等于`@numprim`）。

---

<a name="s-b67ec3e5d"></a>

##### 3. \*\*典型应用场景\*\*

- \*\*修改图元属性\*\*：
  使用`@primnum`遍历每个图元，修改其属性（如颜色`@Cd`、分组等）：

  ```c
  // 为每个图元设置随机颜色
  @Cd = set(rand(@primnum), rand(@primnum + 456), 0);
  ```
- \*\*图元分组\*\*：
  根据条件将图元加入组：

  ```c
  // 将索引为偶数的图元加入组"even_prim"
  if (@primnum % 2 == 0) {
      setprimgroup(0, "even_prim", @primnum, 1, "set");
  }
  ```

---

<a name="s-68c5d7323"></a>

##### 4. \*\*与点模式（Point Mode）的对比\*\*

| \*\*变量\*\* | \*\*Point模式\*\* | \*\*Prim模式\*\* |
| --- | --- | --- |
| `@ptnum` | 当前点的索引（核心变量） | 关联点的索引（非核心，不推荐用） |
| `@primnum` | 关联图元的索引（非核心） | 当前图元的索引（核心变量） |
| `@numpt` | 总点数 | 无直接意义 |
| `@numprim` | 总图元数 | 总图元数 |

---

<a name="s-cdcd82c96"></a>

##### 5. \*\*注意事项\*\*

- \*\*避免混淆\*\*：
  在Prim模式下操作点属性时，需通过`primpoints()`函数获取图元关联的所有点，再遍历处理：

  ```c
  int pts[] = primpoints(0, @primnum); // 获取当前图元的所有点
  foreach (int pt; pts) {
      // 修改每个点的属性
      setpointattrib(0, "Cd", pt, {1,0,0});
  }
  ```
- \*\*性能优化\*\*：
  直接操作图元属性（如`@Cd`）比遍历点更高效，因为Prim模式仅遍历图元而非所有点。

---

<a name="s-2029839d8"></a>

##### 总结

在Primitive Wrangle中，\*\*`@ptnum` 并非图元索引\*\*，而是关联点的索引，其值可能不稳定。\*\*始终使用 `@primnum` 作为图元索引\*\*，并通过 `primpoints()` 等函数访问关联点数据。

---

<a name="s-4dc149892"></a>

## Houdini VOP 数据类型 和 接口颜色

- [https://www.bilibili.com/read/cv18185408/](https://www.bilibili.com/read/cv18185408/)
- 通用专用数组和自定义结构体

---

通用
![Houdini VOP 数据类型 和 接口颜色](../../media/f48df0455ca8e3.webp)

专用![Houdini VOP 数据类型 和 接口颜色](../../media/aee862b026a5da.webp)

数组和自定义结构体
![Houdini VOP 数据类型 和 接口颜色](../../media/21b5a22ec639a3.webp)

---

<a name="s-26735db18"></a>

## vop

| ramp parameter | 对0-1的内容映射 对于超过1的内容强制为1 也就是在clamp的基础上增加了映射功能 |
| --- | --- |
| quaternion |  |
| degrees to radians |  |
| radians to degrees |  |
| quaternion multiplay |  |
| euler to quaternion |  |
| vector to quaternion |  |
| quaternion distance |  |
| quaternion invert |  |
| rotate by quaternion |  |
| spherical linear interp |  |
| integer to float |  |
|  |  |

返回主章　[VOP与VEX核心编程](../04-VOP与VEX核心编程.md)

---

[Houdini 目录](../README.md) · [DCC](../../README.md)
