[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# USD 图层、SOP 导入与 MaterialX

[USD 舞台、图元与 Schema](#s-0e14d13c3) · [属性与 Primvars](#s-be73897aa) · [图层组合与覆盖](#s-9e755cb9b) · [如何将.mtlx文件导入到houdini中](#s-ffda6cf4b) · [Payload 的装载与卸载](#s-f17d2b6e5) · [将SOP中的对象导入LOP中](#s-3a37f7e6b)

<a name="s-0e14d13c3"></a>

## USD 舞台、图元与 Schema

<a name="s-6824e31cc"></a>

#### USD Definition

- Universal Scene Description (USD) is the first publicly available software that addresses the need to robustly and scalably interchange and augment arbitrary 3D scenes that may be composed from many elemental assets.(Universal Scene Description (USD) 是第一个公开可用的软件，它满足了稳健地/可扩展地交换和增加可能由许多元素资产组成的任意3D场景的需求。)

<a name="s-c4a698fc9"></a>

#### Prim

- Prim是'primitive'的缩写。
- 一个Prim代表一个对象(Object)，像相机/模型/灯光/材质...可以将Prim想象成一个容器，在这个容器中，USD保存代表一个对象的所有信息。
- USD还允许我们按层次结构组织Prim(就像maya的大纲一样，houdini中亦是如此)。这意味着一个Prim可以包含其它Prim作为它的子集。例如表示一棵树：
  - ![Prim](../../media/66ce89a65dbea5.png)
- 在houdini中，默认的Solaris布局可以让我们直接进入到houdini的USD工作界面，左下角就是Prim的层级结构树(Scene Graph Tree)
  - ![Prim](../../media/a5394d50657c5e.png)

<a name="s-b5230ecdf"></a>

#### Schema

- 定义了Prim是什么，包含了什么数据。用于区别不同类型的Prim(好比什么是灯光，什么是模型)。可以将Schema理解为架构，只有符合某一架构的Prim才能被USD识别。
- 查看Schema的最简单方式：查看houdini的Scene Graph Tree(场景结构树)中Primitive Type。
- Schema的类型有很多，可以通过在LOP层级(或者叫stage层级/solaris场景)下创建[Primitive LOP](../节点与术语速查.md#p-6c973ed1c6)节点来查看。
- USD允许我们制作自己的架构(Schema)，所以如果三维软件有一些它自己的三维概念，而USD没有，那么你就可以创造它(定义这种架构)，这样USD就可以理解它了。所以USD可以表示任何三维数据，它所需要的的仅仅是一个它能理解的架构。

<a name="s-0449e1003"></a>

#### Namespace

- 在层次结构中标识一个Prim的路径。这个路径在单个场景中永远是唯一的。它是USD在层次结构下准确识别某个具体Prim的前提。
- 不同的对象可以有相同的名字，但是Namespace路径是唯一的。例如两个同名的树干必须位于不同的Namespace下：
  - ![Namespace](../../media/a224808271d50e.png)
- 每个场景都包含一个伪根[PseudoRoot](https://graphics.pixar.com/usd/release/glossary.html#usdglossary-pseudoroot)，或者说一个根路径，它是所有prims的父级，由路径&lt;/&gt;表示。
  - ![Namespace](../../media/aa05263a1d4087.png)

<a name="s-bc6c88db2"></a>

#### Properties

- Properties是构成Prim的数据。主要分为两类：
  - ![Properties](../../media/b3707a84b7eaf2.png)
- ### Attributes
  - Attributes和houdini的属性很相似，基本上就是存储了houdini的属性，同时作为USD的属性。
- ### Relationships
  - Relationships是指向其它Prim的指针，用于告诉USD如何将两个Prim联系起来。好比模型和材质、几何和代理几何。
  - 在houdini的Scene Graph Details面板中，Relationships以红色标明。
- 在houdini中，我们可以选中具体的Prim，在Scene Graph Details面板中查看其相应的Properties。
  - ![Properties](../../media/fc5f8949fa9a43.png)
- 选中某个具体的Properties，还可以在右侧拉框中查看其具体的属性值，这和在SOP中查看电子表格是一样的。
  - ![Properties](../../media/9f0bad04123989.png)

<a name="s-251edc0eb"></a>

#### Metadata

- Prim和Properties都可以包含Metadata，元数据是关于其非常轻量级的信息，包含了诸如Prim类型，属性数据类型(typeName)之类的东西，还包含注释批注(documentation)等。documentation是非常重要的东西，它描述了Prim或Properties的作用。
  - ![Metadata](../../media/9435cc01ca9620.png)
- 可以编写自定义的元数据，但是需要注意，元数据只能是静态的，所以不能使用动态值。
- 在houdini中查看Metadata。
  - ![Metadata](../../media/8932e0ac83cbff.png)

---

<a name="s-be73897aa"></a>

## 属性与 Primvars

<a name="s-a086d9428"></a>

#### Attribute

- 与houdini识别某些属性的方式相同，例如<em>v@Cd</em>代表颜色，<em>v@N</em>代表法线，USD也有其自身能够识别的属性，只是识别的名称不太一样。具体常见的内置属性如下：
  - ![Attribute](../../media/9f3cd3384e8644.png)
- [SOP Import](../节点与术语速查.md#p-434dce0dce)会翻译houdini中的属性，将其转化为对应的USD属性。通常来说，USD通过Schema识别这些属性，模式(Schema)是定义某一类Prim的前提，它决定了该类Prim需要哪些属性，所以真正描述一个对象的是它的所有属性。例如，如果我们想创建一个mesh，那么Schema就会创建<em>points</em>属性，<em>narmals</em>属性，以及一些拓扑属性(例如<em>faceVertexCounts</em>/<em>faceVertexIndices</em>等等);如果我们想创建一个DomeLight，那么Schema就会创建<em>color</em>颜色，<em>icolorTemperature</em>色温等。无论你是否需要或是否会使用这些属性，框架都会保证它一定在那里。
- ### Types
  - 这里的类型指的是USD属性的数据类型，总共有五类数据：Float/Integer/String/Vector/Arrays。可直接在场景细节面板查看数据类型是什么，或通过点击属性查看其元数据typeName来确认。
    - ![Attribute](../../media/0c148ae8d50944.png)
      - 3f\[\]就是3浮点数组。
- ### Primvars
  - Schema(框架)创建的属性是USD公认的、能够自动识别的属性，我们也可以自定义属性，或者说将houdini中的自定属性带到USD中，这一类属性我们称为Primvars。
  - 在Houdini中，primvars等同于geometry attribute。
  - Primvars是'primitive variable'的缩写，在USD属性列表中常以前缀&lt;primvars：&gt;示人。
  - 这是可以被插值的几何属性。
  - 我们常使用primvars来覆盖材质参数。
  - [SOP Import](../节点与术语速查.md#p-434dce0dce)默认会将houdini中所有额外的属性均以primvars的形式导入，我们可以手动屏蔽我们不想带进来的属性。在该节点的<strong>Import Data</strong>参数下，勾选<strong>Attributes</strong>并排除对应属性即可。
- ### Interpolation
  - 和geometry attribute一样，primvars可以存在不同层级：point上，vertex上，prim上或者detail上，只不过在USD中它们不这么称呼，它们以插值方式的不同来区分命名：
    - ![Attribute](../../media/2ca67e09e8f11c.png)
- ### Default vs Time Samples
  - Default：静态值，意味着数值不随时间改变。Time Samples：动态值，意为着数值会随时间变化。它们存储方式也不同
    - ![Attribute](../../media/aacf4a297d653c.png)
  - 在houdini的Scene Graph Detail面板中，绿色的属性就是Time Samples属性。
  - Time Samples属性会加重USD文件的存储负担，实际生产中应时刻注意检查属性的状态是否是Time Samples(是否变绿)。应预知以下几点问题：
    1. 如果SOP中的对象带有时间动画(有绿色小表)，[SOP Import](../节点与术语速查.md#p-434dce0dce)在导入时就会默认将所有相应的属性值设置为时间样本(Time Samples)属性。因为<strong>Import Data</strong>下的<strong>Author Time Samples</strong>默认选择的是<strong>If SOP is Time Dependent</strong>。我们可以将其设置为<strong>Never</strong>来将所有值编写为非时间样本。
    2. 也可以不修改该项选择，勾选<strong>Set Default Values</strong>并指定哪些值使用Default Values静态值。
       - ![Attribute](../../media/5d439ba1d150fe.png)
    3. 但是这样无法包含两个拓扑属性(<em>faceVertexCounts</em>和<em>faceVertexIndices</em>)，这两个属性需要通过勾选<strong>Topology Attributes</strong>并选择<strong>Static</strong>，来强制告诉houdini这是一个拓扑不变的模型，如此便能将二者变为Default Values静态值。
    - 综上，如果有这样一个需要导入的模型：它的拓扑是不变的，同时<em>f@test</em>属性也是静态的（不随时间变化），那么建议像下面这样设置：
      - ![Attribute](../../media/754f1de61f7128.png)
  - 在计算运动模糊等情况时，USD会以线性插值的方式帮我们在时间样本间插值。
- ### Fallback，Custom，NoValue and Value Clips
  - Scene Graph Detail面板中除了上述两种属性值，还有其它颜色的属性值，分别代表不同的含义，这里整合一下：
    - &#8203;

      | 颜色 | 属性值类型 | 概述 |
      | :---: | :---: | :---: |
      | &lt;font color="#696969"&gt;灰色&lt;/font&gt; | No Value | 未设置值。 |
      | &lt;font color="#FF8C00"&gt;橙色&lt;/font&gt; | Fallback Value | 框架提供的默认值(隐含值)，没有被明确设置过。有些值必须得有个初始值，但又不是每次都必须要我们设置的。 |
      | &lt;font color="#0000FF"&gt;蓝色&lt;/font&gt; | Default Value | 默认(静态)值，属性/primvar值(没有时间样本)。 |
      | &lt;font color="#7FFF00"&gt;绿色&lt;/font&gt; | Time Samples | 动态值，动画值(从时间样本中读取)。 |
      | &lt;font color="#FF00FF"&gt;紫色&lt;/font&gt; | Value Clips | 来自值剪辑的时间采样值。 |
      | &lt;font color="#7FFFD4"&gt;靛青&lt;/font&gt; | Computed Value | 只读的固定值或者系统自动帮我们计算的值，好比bbox。 |
      | &lt;font color="#bf242a"&gt;红色&lt;/font&gt; | Relationship | 指向与当前Prim有某种关系的另一个Prim的指针。 |

<a name="s-f055f18ae"></a>

#### Layers

- Layers是一个保存所有Prims和Properties的容器，用于阶段性的存储艺术家的劳动成果。具体表现为存储USD数据的文件。
- USD(usda)文件阅读起来非常直观，查看其代码的方式主要有两个：
  1. 右键节点选择<strong>Inspect Active Layer</strong>或<strong>Inspect Flattened stage</strong>
     - ![Layers](../../media/76ada262dbbac8.png)
  2. 将场景中的数据以。usda的格式保存出去，在外部以文件的形式查看。
  - .usda = USD Ascii;ASCII文件，可读但繁重，读取慢。
  - .sudc = USD Crate;二进制文件，不可读但小巧，高效。
  - .usd = 能包含Ascii或Crate;USD内置一个转换器，能轻松实现二者的转换。

---

<a name="s-9e755cb9b"></a>

## 图层组合与覆盖

<a name="s-ca5e00120"></a>

#### Composition

- 把不同的层结合在一起的过程叫做合成。一个更简单的说法是：合成就是将内容从一个USD文件导入或引用到另一个USD文件的一种方式。
  - ![Composition](../../media/141f6a2cf06e9a.png)
- 合成的一大优势就是：如果修改被引用的USD文件，这种变化会被自动更新到引用它的场景中。
  - ![Composition](../../media/7aacf4d937c2e6.png)
- 这种概念允许每个艺术家或部门只贡献他们创作的部分，而不用在每次导出时烘焙所有东西。理解这种概念的最好方式就是比较USD管线和传统管线的优劣势。
  - 在传统管线中：假如模型师有一个模型，他会把它作为obj文件发布(使用obj的原因是：我们不知道下一个部门会使用什么样的三维软件，而obj是一种通用的格式，可以被任何三维软件打开)。接下来是一个布局艺术家，他将在他选择的三维软件中导入该obj模型，可能还会导入一些其它对象，然后加一个摄像头，把东西搬来搬去，最终导出一个abc文件。这里是问题开始的地方，abc文件正在将所有模型烘培到文件中，但是无法保留对建模文件的实时引用，如果模型师更新了模型，那么布局艺术家不得不导入新模型，并在自己的场景中替换它，再次导出abc文件。如果大家都是在同一个软件中工作，好比maya或者houdini，每个部门或艺术家都在使用相同的软件保存文件，保存为.ma或.hip，那么还算OK。大多数程序都有一个简单的方法来解决这个问题，例如：maya中的引用，或者只是简单的在houdini中程序性的工作。但是如果你想使用其他程序，好比你想从maya到houdini，你必须使用obj/abc/fbx导出你的场景，这些格式都无法保留对另一个文件的引用，最终你会把所有的东西都烘培到一个文件里，一旦上游做出了修改，下游所有的文件都必须重新导入烘培再导出。
    - ![Composition](../../media/bbc2d196118c00.png)
  - 而在USD管线中：USD以完全独立于你使用的程序的方式，允许通过引用其它USD文件来解决这个问题，不管你使用maya，3d_max或者houdini，USD都会维护这些数据。每一部门只会为一个镜头贡献自己的部分，而不必烘培前面的所有数据。有点类似于撰写意见：每个部门对于每个模型或者镜头都有自己的见解，最终的结果将是许多部门的意见集合，USD负责将其组合成一个完整的镜头，任何时间任何部门都可以更新它们的意见，组合镜头会自动更新，而不需要其他部门再输出他们的工作产出。唯一可能存在的问题就是意见产生了冲突，例如：布局艺术家希望将树的模型定位在某个位置，但是动画部门有自己的意见，他希望模型应该移动一下，最后灯光部门想在最后一刻做一些调整，所以他对树应该在哪里也有意见，当USD将所有这些层组合到最终结果时，需要弄清楚谁的意见更强，才能解决这些冲突。USD有一个合成引擎，它基本上是一个软件，负责构建一个单一的树图，在解决了所有冲突后再将不同的层结合。
    - ![Composition](../../media/d46ff626261942.png)
- 在合并不同的两层时，你可能会遇到像以下这种情况，在两个层中具有相同的Prim，相同Prim还具有相同的属性，但是具有不同的数据值，比如这里的半径：第一层中为1，第二层为2。合成引擎负责以可预测的方式解决这些冲突，它遵循一套定义好的规则，了解这些规则非常重要，这样我们才能知道组合不同层的最终输出是什么样子的。
  - ![Composition](../../media/35082d1686dd75.png)

<a name="s-ca6d0e3aa"></a>

#### Stage

- 到这里你可能会意识到：根据合成的工作原理，USD文件是动态的。当每次打开USD文件时，合成引擎将利用所有组成层的意见，组装场景树图，并将结果存储在一个Stage中。所以Stage作为一个舞台，用来保存合成后的场景图。
- 仅仅根据单个文件(单个Layer层)，是无法知道整个场景树的样子的。当你合成两个USD文件(两个Layer层)时，合成引擎将组合文件内(两个层)的内容，同时解决任何出现的冲突，并将结果存储在一个Stage中。重要的是要明白：Stage不是保存在文件里的东西，它只在运行时存在(在你打开若干文件时)，是合成引擎根据现有规则生成的场景树。
  - ![Stage](../../media/e2bc82fe54f6ae.png)

<a name="s-3d329a085"></a>

#### Composition Arcs

- Composition Arcs合成弧是用于合成不同层的操作符。合成的方式很多，合成弧就是USD合成不同层所使用的运算符。之所以称为合成弧，是因为当我们画一个图表来显示不同层是如何结合时，总喜欢使用弧箭头的方式，就像下面这样：
  - ![Composition Arcs](../../media/8eecb36d15e80f.png)
- 在USD中，有六条不同的合成弧(如下)。最重要的是Sublayers和References，其它都只是对这二者进行了细微改变，所以理解这二者至关重要。
  - Sublayers子层
  - Inherits继承
  - Variant Sets变体集
  - References引用
  - Payloads有效载荷
  - Specializes

<a name="s-db9299a69"></a>

##### Sublayer

- 把层组合在一起的最简单方法，就是把他们叠在一起。类似与Photoshop中图层的工作方式，USD称之为Sublayers。
  - ![Sublayer](../../media/fce50b6b7f9d92.png)
- 当你用Sublayers的方式将一层与另一层合成时，USD会覆盖所有相同的内容。
  - [![Sublayer](../../media/08763c10fdabe2.jpg)](../../media/08763c10fdabe2.mp4) · [查看 MP4 · 3.8 MB](../../media/08763c10fdabe2.mp4)
- Sublayers是合并不同艺术家/不同部门作品的主要方式。可以把它想象一个图层堆栈，其中第一个层一般来自建模部门，上面的图层来自动画部门，再上面是特效部门，最后是灯光部门。
  - ![Sublayer](../../media/7674f7a768850b.png)
- 让我们看看在houdini中Sublayers是如何工作的。在下面这个例子中：两个球拥有相同的Namespace(路径，或者prim path)。sphere1：半径为1颜色为红；sphere2：半径为2没有颜色。经过Sublayer合并之后，显示为一个半径为2的红色球。
  - ![Sublayer](../../media/06e14b23b4d472.png)
    - Sublayer合并的规则为：右端的意见强于左端。在这个例子中意味着sphere2的意见强于sphere1。对于半径，二者都有自己的想法，故取最强的右端;而对于颜色，右端没有意见，故直接取左端的意见(任何意见都比没有意见强，即使它来自最弱的层)。
- #### Layer Stack
  - 在谈论Sublayer时必须谈论到Layer Stack（层堆栈），它是所有层的有序集合，包含层本身以及其所有子层。
    - ![Sublayer](../../media/be7145e7e47ffb.png)
  - 项目USD文件的元数据为我们展现了Layer Stack的组成。如下：一个Layer Stack主要包含两个部分：第一部分是所有被Sublayer进来的子层(黄框)，包含灯光，布局，动画，特效。。。。同时也包含了这些子层的子层。第二部分就是该层本身的元数据(红框)，在这种情况下，这层被称为Shot.usda，这一层将是整个层堆栈(Layer Stack)中第一个也是最强的一层，所以无论下面这些子层定义了什么，这里的元数据都将比下面层中定义的任何东西都有更强的意见。
    - ![Sublayer](../../media/e156b8500473cb.png)
      - 黄框内子层的排列顺序也很重要，这决定了它们的强度，上面的层会比下面的层有更强的意见(绿箭头强于蓝箭头)。
  - 需要注意的是：Composition Arcs以Layer Stacks为目标，而不是Layers。
- Sublayer是最简单的合成弧，因此是最快和最有效的。
- Sublayer是唯一可以被静音（屏蔽）的合成弧，因此它对调试很重要，因为它可以让你看到每一层的贡献。
  - 在houdini中静音特定层的步骤方法：
    1. 在下游接入[Configure Stage](../节点与术语速查.md#p-badafe75d4)节点。
    2. 在该节点的参数面板修改<strong>Mute Layers</strong>为<strong>Set layers to mute</strong>。
    3. 点选最右端的小箭头，勾选想要静音的层。
- 不能以Sublayer多次合入相同的层。

<a name="s-db1c78452"></a>

#### Reference

- Reference用于将单个资产组装到集合和场景中。与Sublayer不同，引用的目标是特定的Prim层，并将其连接到当前图层指定的Prim上。
  - ![Reference](../../media/1ef40bef67f737.png)
- 如果Sublayer是合并所有内容，那么你可以把Reference想象成挑挑拣拣，允许你从一层中挑选一个Prim并把它放在你想放的位置上。
  - [![Reference](../../media/d6e2803d2f402b.jpg)](../../media/d6e2803d2f402b.mp4) · [查看 MP4 · 3.0 MB](../../media/d6e2803d2f402b.mp4)
- 这有利于资产积累，因为你可以把一堆模型引用到一个集合中，甚至重复引用，同时Reference还允许你重命名Prim。例如：在一个层中有一个树Prim，你可以引用它两次分别作为Tree1和Tree2，甚至任意多次引用。但是Sublayer不允许这么做，Sublayer再导入相同层时会覆盖原先的层。所以Reference非常适合布景或构建镜头。
  - ![Reference](../../media/6cdb01ee930449.png)
    - 另外重要的一点是：当你引用另一层时，并不是真的把那些Prim导入到你的层中，你只是在创建一个指针(相当于获取该层的内容，并在构图的时候把它们贴在这里)。如此便意味着你仍然可以修改你引用的层，这种修改会在被引用的层中同步更新。
      - ![Reference](../../media/8b7d1e89dbfd93.png)
- Reference和Sublayer在USD文件结构上也有所区别。Reference总是允许你瞄准特定的Prim，它会让你选择要创建引用的位置。而Sublayer合并内容，且不允许你在之前重命名任何东西
  - ![Reference](../../media/834aed0a66cb20.png)

<a name="s-675adfe34"></a>

#### Specifiers

- 目前为止，Prim有类型(Schema或叫Prim Type)，有命名(Namespace或叫Prim Path)，它还有第三个特征：Specifier(说明符)。说明符用于说明在合成过程中如何使用和解释Prim。在合成多层时，具有相同Namespace的Prim可能有不同的Specifier。
  - ![Specifiers](../../media/2538f29c27a9f8.png)
- 有三个说明符：
  - Def = Define定义。拥有Def说明符的Prim，意味着你正在创造它。一般情况下，新创建的对象都是带着这个说明符。
  - Over = Override覆盖。它的目的是创造一个推测性的Prim容器，只会用来推测意见。它是最弱的说明符。
  - Class = Class

---

<a name="s-ffda6cf4b"></a>

## 如何将.mtlx文件导入到houdini中

1. 使用[Sublayer](../节点与术语速查.md#p-7234f0088b)节点将.mtlx文件加载进来(注意：必须使用星号通配符显式浏览才能使MTLX文件出现在文件对话框窗口中)，此时场景树中将会出现一个材质相关的对象树。
   - ![如何将.mtlx文件导入到houdini中](../../media/2c1ee069317134.png)
2. 创建[Edit Material Network](../节点与术语速查.md#p-5c0f94f755)节点，将拥有材质图标的对象拖入<strong>Material Path</strong>中。
   - ![如何将.mtlx文件导入到houdini中](../../media/8663419fc921bc.png)
   - ![如何将.mtlx文件导入到houdini中](../../media/7fd512efbb1f12.png)
3. 单击<strong>Load</strong>，稍等一下，材质就被加载进来了。
   - ![如何将.mtlx文件导入到houdini中](../../media/219748fd30f413.png)
4. 双击进入[Edit Material Network](../节点与术语速查.md#p-5c0f94f755)节点的内部，就能看到被加载进来的材质了，记得顺手打开该材质的显示按钮。
   - ![如何将.mtlx文件导入到houdini中](../../media/50eabafbe3b7b1.png)
5. 复制到你需要的[Material Library](../节点与术语速查.md#p-59519e02e8)中，指定好对象就可以了。
   - ![如何将.mtlx文件导入到houdini中](../../media/1bedb725b8769e.png)

---

<a name="s-f17d2b6e5"></a>

## Payload 的装载与卸载

<a name="s-b157e7ceb"></a>

#### Payloads

- Payloads就像一个可以装载卸载的引用。这意味着你可以选择从你的Stage上卸载你不需要的数据，这对于构建大型场景或复杂效果非常有用。试想一下，如果你打开了一个有大量层集的USD文件，仅搭建Stage和绘制视口中一切可能就需要很长时间，但若你使用了Payload(有效载荷)，那么就相当于告诉USD：卸载掉所有的有效载荷，再打开该层。这样有效载荷的Prim就不会被加载到内存中。这在布景时非常重要，可以剔除对我们来说不重要的场景对象，以提高调试的效率。

<a name="s-1bc3d368f"></a>

#### Variants

<a name="s-e2f86a062"></a>

#### Inherits

<a name="s-d8c116449"></a>

#### Specializes

<a name="s-8b8c762a2"></a>

#### LIVRPS

- LIVRPS是Local - Inherits -Variant Sets- References- Payload -Specializes的简写。它描述了合成弧的强度顺序。

---

<a name="s-3a37f7e6b"></a>

## 将SOP中的对象导入LOP中

- 为了使模型对象在导入LOP后,能有一个正确的Namespace,正确的命名,我们需要在SOP中预处理我们的模型,目前已知的能够生效的预处理方式有如下几条:
  - 在模型的prim层级预创建<em>s@name</em>属性并赋值自定义名,可以让导入LOP的模型拥有自定义的名字,而不是使用系统默认的mesh_0.
    - ![将SOP中的对象导入LOP中](../../media/0be814962e55e1.png)
  - 在模型的prim层级预创建<em>s@path</em>(或<em>s@name</em>)属性并赋值自定义路径,可以让导入LOP的模型拥有自定义的路径,以及自定义的名字.可以混用(也就是有的创建path属性,有的创建name属性).
    - ![将SOP中的对象导入LOP中](../../media/339ad8cdf789ef.png)
- 在SOP中预处理完的模型,在LOP中使用[SOP Import](../节点与术语速查.md#p-434dce0dce)节点导入.如果我们按上述预处理的方式指定好了路径或命名,那么被处理过的部分就会按我们预先约定好的,在场景层次树列表中完美呈现,没有被预处理的部分则会按照[SOP Import](../节点与术语速查.md#p-434dce0dce)节点定义的路径去呈现,并使用系统默认的无意义名mesh_0.
- 在SOP中预先分好的组(必须是prim层级的组),也可以在导入时被保留,只需在[SOP Import](../节点与术语速查.md#p-434dce0dce)节点<strong>Import Data</strong>下勾选并指定<strong>Subset Groups</strong>即可.但是不建议在mesh类型的Prim下创建子对象,所以还是尽量将Group变为<em>s@path</em>或者<em>s@name</em>属性,以此达到分组的目的.(不建议这样做的原因后面再解释,目前可知的原因是我们无法单独控制这个分组的显示(没有蓝色的小眼睛(可见性按钮)))
  - ![将SOP中的对象导入LOP中](../../media/4fb5e18f447769.png)
- [SOP Create](../节点与术语速查.md#p-ab78109c73)可以在LOP中创建一个SOP网络,在里面我们可以进行SOP操作,并且最终结果会被自动导入到当前LOP中.
- [SOP Modify](../节点与术语速查.md#p-355b8ab43f)可以对LOP中的场景模型进行修改,具体操作是将USD几何图形转换为SOP几何图形,导入SOP网络中进行修改,并将更改结果转换回USD覆盖.

返回主章　[Solaris与USD核心工作流](../09A-Solaris与USD核心工作流.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
