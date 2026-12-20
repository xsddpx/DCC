[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Vellum 求解、质量与后处理

[Vellum的基础工作流程Vellum Based Workflow](#s-ee90cf85b) · [Vellum解算器](#s-1fa5914e1) · [解算器-高级Advanced](#s-47dfcbe7a) · [解算器-可视化Visualize](#s-8cb3ceb09) · [三角化Triangulation](#s-6b3ef1599) · [质量Mass](#s-9a31a2a3c) · [厚度Thickness](#s-58b629764) · [阻力Drag](#s-da8868d7c) · [后处理Post Process](#s-0a5d47d62)

本专题附 18 个工程或缓存文件。[按内容查找文件](../工程与缓存索引.md#s-327576be8)

<a name="s-ee90cf85b"></a>

## Vellum的基础工作流程Vellum Based Workflow

<a name="s-96c381db7"></a>

### 基本概述

- Vellum是一个基于[XPBD](../节点与术语速查.md#p-0d4e387231)的模拟框架，它使用了一种扩展的基于位置的动态方法，可以用来模拟很多东西，像布料、毛发、软体、气球、流体、沙粒等等，并且它们之间还可以相互作用。基于位置的方法的主要优点是它的可控性、稳定性和快速生成高质量结果的能力。

<a name="s-cbe8f7bbe"></a>

### vellum流程

<a name="s-20c1aac1b"></a>

#### 建立vellum流程有两种方法：

1. 第一个是经典的方法，整个设置都建立在OBJ层级中，这也是旧时大多数动力学模拟常用的方法。主要步骤就是：选中被模拟对象，使用工具架上的预设工具。这种方式会建立一个OBJ层级的DOP网络，内部有动力学模拟所需要的元素（模拟对象，模拟源，以及解算器）；一个用来可视化模拟结果的geometry对象；以及在模拟对象原层级创建约束节点。这种方式的缺点是：你需要不停的在DOP和SOP环境间来回切换，来设置参数属性。
2. 第二种方法是仅在SOP层级创建所需的节点。其实就是将传统流程中的关键节点，都搬到了同一个geometry下。后续所有的试验也都将采取这种方式。

- 但无论是旧流程，还是新流程，框架是不变的，基本都包含了这样三个关键步骤（或者说关键节点）：
  - 配置约束[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)
  - 解算[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)
  - 后处理[Vellum Post Process](../节点与术语速查.md#p-219c653f0a)（可有可无）
  - ![建立vellum流程有两种方法：](../../media/3ea531459bba10.png)
  - 这三个节点均有三个输入输出端口，其中第一个端口数据流是模拟几何体；第二个数据流是约束几何；第三个数据流是碰撞几何。

<a name="s-da92b7600"></a>

###### Vellum Constraints

- [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)节点在各数据流上创建了很多属性，这些属性是解算器将点作为粒子、将线作为约束来解算所需要的。具体各属性的作用，请参照[Vellum中的重要属性_Improtant Attribute In Vellum](05B-5-Vellum属性表与课程笔记.md#s-ba8a560e1)。
- 模拟几何数据流上的属性主要存储在点上，描述了点作为粒子的行为；约束几何数据流上的属性主要存储在prim上，描述了相连粒子间的关系；碰撞几何数据流只提供解算时的碰撞参考，基本没创建啥属性，所以可以在解算前的任意位置接入。

<a name="s-5ca133e7d"></a>

###### Vellum Solver

- 配置好vellum相关的属性后，数据将发送给[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)，[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)会根据这些数据执行动态模拟。
- 双击[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)节点，可以连跳多个层级进入解算器的内部层级，在这个动力学层级，我们可以使用POP类节点给模拟对象添加各种力和速度，只因vellum的模拟框架是基于XPBD的。
- 如果只想让风力等POP类节点只作用于特定的模拟对象，我们需要在外部对该模拟对象的点进行打组，然后再回到内部填入该组即可。（重点：一定得是点组）

<a name="s-535815464"></a>

###### Vellum Post Process

- 解算好的结果会输送到[Vellum Post Process](../节点与术语速查.md#p-219c653f0a)节点进行后处理，主要包含功能：平滑细分、碰撞修正、生成厚度。

<a name="s-a32f748e1"></a>

#### 模拟几何

- 基于vellum解算的特性，也为了获得更好更高质量的效果，我们应注意从以下几个方面优化输入的模拟几何：
  - 约束是基于三角面创建的，所以vellum解算对三角面的支持更好，结果也更平滑。
  - 更多的点面意味着更大的性能消耗。

<a name="s-a154d86a3"></a>

#### 多输入的处理

- 在面对多个输入几何，特别是多个模拟几何输入时，我们一般需要先单独配置其各自的属性，再统一输入一个[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)中解算，考虑到数据流混合的问题，我们一般采取以下三种方式处理。

<a name="s-d17012c86"></a>

###### 方式一：

- 对模拟几何分组，再让约束只作用于其对应的组。
  - ![方式一：](../../media/f2c4d87f90cbf0.png)

<a name="s-b4a495998"></a>

###### 方式二：

- 先分别处理，再按数据流合并到一起输出给解算器。
  - ![方式二：](../../media/8c0b948e8d895a.png)

<a name="s-8233944b1"></a>

###### 方式三：

- 先分别处理，并单独pack每个模拟对象，再合并到一起。最后unpack输出给解算器。
  - ![方式三：](../../media/5dda8a697c5ea6.png)
- 方式三的逻辑和方式二一样，只不过显得更整洁，且没有烦人的黄色警告。推荐使用方式三，但在大多数教程或项目中，还是使用方式二的情况居多。

---

<a name="s-1fa5914e1"></a>

## Vellum解算器

<a name="s-397e2211b"></a>

### 迭代和子步数Iterations And Substeps

<a name="s-34b6cec30"></a>

### 重要参数解析

- <strong>Time Scale</strong>：时间缩放。创作类似于子弹时间的效果，值为2会使布料下落速度加倍，而0.1会使布料减慢到十分之一的速度。
- <strong>Global Substeps</strong>：全局子步数。在模拟级别控制全局子步数，而不是仅针对vellum解算的子步数，使用全局子步数会导致更多的内存占用。
- <strong>Substeps</strong>：子步数，每帧将被分解为这个数量的子步数。主要是针对vellum解算的子步数控制。在面对快速移动、骤变的力、过度的弹性等情况时，需要提高子步数。
- <strong>Constraint Iterations</strong>：约束迭代，每个子步数中将执行此数量的约束计算。默认约束迭代使用可快速收敛的Gauss-Seidel方法，刚度过高往往会不能完全收敛，所以越高的刚性往往需要越高的约束迭代。
- <strong>Smoothing Iterations</strong>：平滑迭代。平滑迭代使用Jacobi方法，该方法收敛速度较慢，但会分散误差。默认的10有助于消除错误，但如果总体约束迭代次数非常高，则可能需要增加该值。

<a name="s-611b00983"></a>

### 力Force

### 重要参数解析

<strong>Gravity</strong>：重力。
<strong>Wind</strong>：风力，通过设定目标速度<em>v@targetv</em>来控制运动，零风会像静止的空气一样使一切减速；大风会使布料达到那个速度。
<strong>Wind Drag</strong>：风阻力（空气阻力），顺应风力<strong>Wind</strong>的强弱，会根据[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)上指定的📄[切向和法向阻力](#s-da8868d7c)进行缩放，以根据方向提供不等的阻力。
<strong>Velocity Damping</strong>：速度衰减，速度直接按这个量缩放，这种方法能更快更直接的降低动态速度，使得突然的运动被快速静止。

<a name="s-acc951b01"></a>

#### Friction摩擦力

<strong>Static Threshold</strong>：静态阈值，静摩擦力。
<strong>Dynamic Scale</strong>：动态缩放，动摩擦力。
<strong>Enable External</strong>：启用外部（摩擦）。
<strong>Enable Self</strong>：启用自（摩擦）。
<strong>Ground Static Scale</strong>：地平面静摩擦缩放。
<strong>Ground Dynamic Scale</strong>：地平面动摩擦缩放。

<a name="s-a0c1824c7"></a>

### 碰撞Collision

### 重要参数解析

- <strong>Enable Collisions</strong>：启用碰撞，是否进行任何碰撞检测。
- <strong>Self Collisions</strong>：自碰撞，是否检测自碰撞。
- <strong>Ground Position</strong>：地平面的中心位置。
- <strong>Collision Passes</strong>：碰撞（处理）次数。
- <strong>Post Collision Passes</strong>：后碰撞（处理）次数，执行完所有约束计算后，在下个帧计算之前，再完成一轮碰撞检测。
- <strong>Polish Passes</strong>：优化次数。
- <strong>Layer Shock</strong>：层冲击。<strong>质量Mass#^ce39d4|详细解释</strong>。

<a name="s-c86e75a70"></a>

### 模拟Simulation

### 重要参数解析

- <strong>Cache Enabled</strong>：启用缓存，控制模拟是否缓存到内存中。
- <strong>Cache Memory (MB)</strong> ：高速缓存 (MB)，内存缓存的最大大小。
- <strong>Enable Automatic Resimulation</strong>：启用自动重新模拟。当DOP模拟中的任何参数发生变化时，或者当任何引用的外部节点发生变化时，模拟的缓存将被标记为无效。如果开启这个参数，下一次移动播放条达到仿真时间0时，缓存会被清空并重新计算第一个仿真时间步长。如果缓存在模拟时间为0时失效，则立即重新计算初始状态。如果当前时间超过时间0，则重新烹饪最近的时间步，并清除当前时间以外的缓存。但是除了标记为无效之外，所有先前的时间步长都将保持不变。如果此参数关闭，缓存将以完全相同的方式标记为无效，但缓存永远不会自动清除。要在此模式下重新制作模拟，必须使用此参数对话框上或视口上方的<strong>Reset Simulation</strong>按钮。
- <strong>Simulation Type</strong>：仿真类型，模拟的方式。
  - <strong>Quasistatic</strong>：准静态。模拟的每一帧都接受输入并将它们向前运行给定数量的帧。最终结果成为该帧结果。不存在帧到帧的一致性。
  - <strong>Dynamic</strong>：动态的。每一帧都是从前一帧求解的，输入仅用于设置第一帧。
- <strong>Quasistatic Frames</strong>：准静态帧，准静态模拟要前滚的帧数。
- <strong>Clear Dynamics</strong>：清除动态。所有动态力和状态，例如速度，都从输出中移除。这允许干净状态的输出开始新的模拟，例如在完成悬垂时。

---

<a name="s-47dfcbe7a"></a>

## 解算器-高级Advanced

<a name="s-4cf1b54b0"></a>

### Tips

### 重要参数解析

<a name="s-e2fb3fdae"></a>

#### Base基础参数

- <strong>Target</strong>：目标（几何），默认情况下用来指定钉固的目标几何，默认为第一个输入，但也可以修改为自己想要的目标，只需在<strong>Target Path</strong>中指定路径即可。
- <strong>Target Path</strong>：目标（几何）路径。
- <strong>Integration</strong>：积分（方式），用于模拟中的积分计算方式，是一阶积分还是二阶积分。
- <strong>Default Thickness</strong>：默认厚度，在不指定厚度属性<em>f@pscale</em>的情况下，会使用这个值作为默认厚度。

<a name="s-d65bda231"></a>

#### Secondary Constraint Pass

- <strong>Enable Secondary Constraint Pass</strong>：启用次级约束通道，如果启用此选项，则指定约束组<strong>Constraint Group</strong>中的所有约束将在单独的、隔离的过程中解决，并传递给其余约束。此选项有两个主要用途。
  - 首先，有一些昂贵的约束类型不需要像其他约束那样频繁地求解，因此启用此选项并选择较低的求解频率<strong>Solve Frequency</strong>可以提高性能。例如，对具有低弯曲刚度的高分辨率布料（如丝绸或棉花）的弯曲约束。您需要确保每次循环计算中都解决距离约束的问题，这样布料就不会拉伸。 然而，弯曲约束求解是昂贵的并且不需要那么强的刚度，因为丝绸和棉花的抗弯曲性非常低并且容易起皱。将弯曲约束作为次级约束求解会给您带来显着的性能提升。但是，这种方法不适用于皮革等较硬的材料。
  - 第二个用例是约束拓扑频繁变化的约束，这使得求解器重新排序约束求解，可能导致剩余约束中的抖动。一个例子是由四面体表示的有机组织，并通过滑动的Stitch约束连接在一起。由于滑动导致约束拓扑发生变化，四面体可能会随着约束求解顺序的变化而轻微抖动。通过将约束组<strong>Constraint Group</strong>设置为`@type=ptprim`并将求解频率<strong>Solve Frequency</strong>增加到1，将缝合约束移动到另一个通道中解算，这能保留相同的刚度，但消除由于求解顺序变化而导致的四面体抖动。
- <strong>Constraint Group</strong>：约束组，将被隔离到次级通道单独解算的约束组。可使用[组语法Group syntax](02-1-点、顶点与图元类型.md#p-02a42fd86f)。
- <strong>Solve Frequency</strong>：解算频率，解决次级约束的频率。设置为1将与主要约束一样频繁地解决次级约束；设置为0.25将会每解算四次主要约束解算一次次级约束。

<a name="s-653acb97c"></a>

#### Multi-Pass Solve

- <strong>Enable Multi-Pass</strong>： 启用多次求解。此选项允许重复子步骤，直到满足某些条件。当前条件旨在解决：禁用点导致几何体被捕获并导致未禁用点产生拉伸而引起的问题。
- <strong>Maximum Passes</strong>：最大求解次数，重复子步骤的最大次数。
- <strong>Disable Stretch Ratio</strong>：禁用拉伸比。

<a name="s-e040db2b7"></a>

#### Motion

- <strong>Max Acceleration</strong>：最大加速度。可以使用各种加速度限制选项来防止模拟过于急切地服从非现实的力量（好比说超人的披风），否则这些骤变的力量会导致非常大的能量尖峰，使得模拟失控。
- <strong>Fallback to First Order Integration on Collision</strong>：
- <strong>Limit Acceleration in velocity Update</strong>：
- <strong>Limit Displacement on Collision</strong>：
- <strong>Disable Broken Welds</strong>：当焊缝断裂时，两个新点开始彼此相邻，如果由于任何原因没有自然分离，它们可能会触发碰撞检测并被推开，从而引起爆炸性运动。该选项通过在点去焊时设置<em>i@disableself</em>属性以避免自碰撞。但请注意，这可能会导致布料自我渗透。
- <strong>Normalize Stress</strong>：归一化应力。随着时间的推移对应力计算进行归一化，以便随着Substeps参数的变化，计算值更可预测。
- <strong>Sliding Method</strong>：滑动附加到几何体或缝合点约束时用于在目标几何体上查找下一个最近位置的方法。
  - <strong>Closest Point</strong>：简单地选择目标几何体上最接近投影滑动位置的点。这种方法速度很快，但可能会不正确地跳过目标几何体中的凹面。
  - <strong>Traverse Polygons</strong>：从当前目标图元开始，依次向外走，找到周围图元上最近的点。这种方法成本更高，但可以更好地处理凹形目标几何形状。
  - <strong>Traverse Triangles (optimized)</strong>：与之前的选项类似，改进了对凹面的处理，但由于它使用专门的三角形距离函数，速度可以快很多倍。但是，它只能用于由三角形组成的目标几何体（不是三角面的几何体可以使用<strong>Divide</strong>进行三角化）。

<a name="s-dd43b59ee"></a>

#### Sleeping

- <strong>Enable Auto Sleep</strong>：其用自动休眠。速度低于速度阈值<strong>Velocity Threshold</strong>，超过规定的时间<strong>Sleep Delay</strong>后，该点就会进入休眠状态，<em>i@stopped</em>属性被修改为1。
- <strong>Velocity Threshold</strong>：速度阈值。
- <strong>Sleep Delay</strong>：睡眠延时。

<a name="s-3c480429f"></a>

#### Grain Collisions

- <strong>Search Scale</strong>：搜寻缩放。潜在的相交粒子是任何在这个缩放距离内的两个粒子<em>f@pscale</em>属性的平均值，这个被高估了，因为通常碰撞在约束迭代过程中不会被更新，所以它需要记录的不仅仅是当前碰撞的粒子，还有那些由于早期迭代而可能开始碰撞的粒子。这个参数会影响结块过程中引力的范围，提高该值，相当于扩大了搜寻范围，使得结块能够捕捉到那些离散的颗粒，这样就只剩下较大的结块，而越难出现单个的粒子散落。
  - [![Grain Collisions](../../media/c0b25b4d12b5cd.jpg)](../../media/c0b25b4d12b5cd.mp4) · [查看 MP4 · 4.6 MB](../../media/c0b25b4d12b5cd.mp4)
  - [解算器-高级Advanced · 工程 1 (.hip)](../../media/05B-1-解算器-高级Advanced-01.hip)
- <strong>Max Neighbors</strong>：最大邻居。该参数只有在去勾<strong>OpenCL/OpenCL Neighbor Search</strong>（OpenCL邻居搜索）后才能被激活使用。在单个子步骤内搜索潜在碰撞时，将考虑的最大粒子数，如果在一个点上考虑了太多的粒子，将会减慢计算，限制这个参数来封顶最多考虑的粒子量，可以避免过多的计算。如果启用了<strong>Advanced/OpenCL/OpenCL Neighbor Search</strong>（OpenCL邻居搜索），此参数将被忽略，在这种情况下，所有的邻居都会被考虑在由搜索规模决定的半径内。调低此值，可以限制大结块的出现，同时计算速度也会更快。
  - [![Grain Collisions](../../media/9b2137db6ae8d7.jpg)](../../media/9b2137db6ae8d7.mp4) · [查看 MP4 · 2.3 MB](../../media/9b2137db6ae8d7.mp4)
  - [解算器-高级Advanced · 工程 2 (.hip)](../../media/05B-1-解算器-高级Advanced-02.hip)
- <strong>Assume Uniform Radius</strong>：假设均匀半径。多数情况下，所有粒子的尺寸大小是一样的，也就是<em>f@pscale</em>属性值一样，在寻邻计算中，这种一致性、均匀性能够降低计算负担，加快计算速度，这也是默认勾选该参数的主要目的。但是在某些特殊情景下，<em>f@pscale</em>属性值会因为某个目的而被设置为不同的值，若此时还启用该参数，将会导致不可预料的错误，所以这个时候我们就需要关闭该选项了。
- <strong>Ignore Neighbors with Same Name or Piece</strong>：忽略同名或相同部件的邻居。
- <strong>Repulsion weight</strong>：（全局）斥力权重。
- <strong>Attraction Weight</strong>：（全局）引力权重。

<a name="s-1d49667d1"></a>

#### Fluids

- <strong>Kernel Radius Scale</strong>：核半径缩放。这个参数缩放的是解算过程中对邻近粒子的搜索半径，从宏观上来讲可以影响由表面张力产生的液滴的大小，在较大的搜索范围下，表面张力让越来越多的粒子相互吸引，从而产生较大的液滴和较少的离散颗粒。需要注意的是：太高的值将导致更多邻居列表的内存使用和很慢的模拟，此外，数值远低于3或高于5会导致不稳定。
  - [![Fluids](../../media/fd6d50a367cb46.jpg)](../../media/fd6d50a367cb46.mp4) · [查看 MP4 · 7.5 MB](../../media/fd6d50a367cb46.mp4)
  - [解算器-高级Advanced · 工程 3 (.hip)](../../media/05B-1-解算器-高级Advanced-03.hip)
- <strong>Viscosity</strong>：黏性，全局黏性值。
- <strong>Surface Tension</strong>：表面张力，全局表面张力。
- <strong>Spatial Sort Interval</strong>：空间排序间隔。vellum流体的模拟需要进行很多涉及邻近点的计算，通常情况下，如果能够确保三维空间中邻近的点在内存中也是邻近的，那会大大改善计算性能。这个参数就可以在指定的帧间隔内对粒子进行空间排序，以加速邻近点的计算。建议在处理非常黏稠的流体时启用此选项，因为它可以显著加快计算速度。但是需要注意：点序号会在粒子的每一次排序中发生变化，因此，在模拟之前添加一个<em>i@id</em>属性是很有用的，这样如果以后需要进行其它后期处理，就有了可依赖的编号。

<a name="s-19cf53370"></a>

#### OpenCL

- <strong>OpenCL Graph Coloring OpenCL</strong>：OpenCL图形着色。进行图形着色时，使用快速并行的OpenCL算法，不幸的是，它可能需要比其他四面体网格求解多10倍的内存。禁用此功能会强制以较慢的顺序方式完成所有图形着色，从而为实际求解保留内存空间。
- <strong>OpenCL Neighbor Search</strong>：OpenCL邻居搜索。使用OpenCL执行颗粒和流体的任何邻居搜索，它比CPU更快，会使用更多的GPU内存。

<a name="s-9254c4bba"></a>

### Case

---

<a name="s-8cb3ceb09"></a>

## 解算器-可视化Visualize

### Tips

### 重要参数解析

<a name="s-077fe9c54"></a>

#### Base

- <strong>Show Collision</strong>：显示碰撞，将碰撞对象显示为蓝色线框，比如地面。
- <strong>Show Guide Geometry</strong>：显示引导几何，显示解算器中的其他引导几何体。

<a name="s-9d1226717"></a>

#### Geometry

- <strong>Thickness</strong>：厚度，为几何体的<em>f@pscale</em>绘制球体。如果几何图形已经解算，它可能已经设置了<em>f@overlap_self</em>属性，如果是这样，则实际有效厚度以青色绘制。这对于检测原始厚度是否太高非常有用，如果过高，模拟将忽略额外的厚度，这会减慢碰撞速度。
- <strong>Extrude</strong>：拉伸，通过在相反方向上偏移几何来绘制厚度，而不是使用球体。
- <strong>Failed Self Collision</strong>：失败的自我碰撞，将失败的自碰撞绘制为红色球体。
- <strong>Failed External Collision</strong>：失败的外部碰撞，将失败的外部碰撞绘制为橙色球体。
- <strong>Welds</strong>：焊缝，绘制哪些点发生了焊接行为。
- <strong>Radius Scale</strong>：半径缩放，因为厚度可能很小，可视化球体有时会看不见，这可以缩放可视化范围，使它们更容易被看到。

<a name="s-52e68a873"></a>

#### Constraints

- <strong>Group</strong>：组，约束通常被添加到不同的组中。此选项使您可以隔离一个特定的组进行可视化。
- <strong>Pin to Target</strong>：固定到目标，在固定到目标动画的点上绘制球体。
- <strong>Stitch Points</strong>：缝合点，绘制缝合在一起的点的缝合约束。
- <strong>Attach to Geometry</strong>：附加到几何体，为附加到外部几何体的点绘制附加约束。
- <strong>Radius</strong>：半径，约束可视化不按对象的厚度进行缩放，这个参数提供了针对约束可视化的缩放控制。

<a name="s-d175985b8"></a>

#### Visualization

- <strong>False Color Mode</strong>：伪色模式，使用从蓝到红的红外着色可视化约束的属性。
  - <strong>None</strong>：没有任何颜色，即保留原来的颜色。
  - <strong>Stretch Stress</strong>：拉伸应力，根据约束施加的最大拉伸力来着色。
  - <strong>Bend Stress</strong>：弯曲应力，根据约束施加的最大弯曲力来着色。
  - <strong>Stretch Distance</strong>：拉伸距离，根据约束拉伸的程度来着色。
  - <strong>Stretch Ratio</strong>：拉伸比，根据原始拉伸和当前拉伸之间的比率着色。
  - <strong>Bend Angle</strong>：弯曲角度，根据弯曲角度偏离多少度的颜色。
  - <strong>Stretch Plastic Flow</strong>：拉伸塑性形变，根据触发拉伸塑性形变的程度来着色。
  - <strong>Bend Plastic Flow</strong>：弯塑形变，根据触发弯曲塑性形变的程度来着色。
  - <strong>Volume Stress</strong>：体积应力，根据约束施加的最大体积力来着色。
  - <strong>Volume Distance</strong>：体积距离，根据体积约束从其静止状态扩展的程度来着色。
  - <strong>Volume Ratio</strong>：体积比，根据体积膨胀与静止状态之间的比率着色。
- <strong>Display Visualization Geometry</strong>：显示可视化几何，是否可视化伪色模式中指定的显示样式。
- <strong>Max Stretch Stress</strong>：最大拉伸应力，将最大拉伸应力缩放为最大着色。
- <strong>Max Bend Stress</strong>：最大弯曲应力，将最大弯曲应力缩放为最大着色。
- <strong>Max Stretch Distance</strong>：最大拉伸距离，将最大拉伸距离设置为最大着色。
- <strong>Max Stretch Ratio</strong>：最大拉伸比，将最大拉伸比设置为最大着色。
- <strong>Max Bend Angle</strong>：最大弯曲角度，将最大弯曲角度设置为最大着色。
- <strong>Max Stretch Plastic Flow</strong>：最大拉伸塑性形变，将最大拉伸塑性形变设置为最大着色。
- <strong>Max Bend Plastic Flow</strong>：最大弯曲塑性形变，将最大弯曲塑性形变设置为最大着色。
- <strong>Max Volume Stress</strong>：最大体积应力将最大体积应力缩放为最大着色。
- <strong>Max Volume Distance</strong>：最大体积距离，将最大体积距离缩放为最大着色。
- <strong>Max Volume Ratio</strong>：最大体积比，将最大体积比缩放为最大着色。

### Case

---

<a name="s-6b3ef1599"></a>

## 三角化Triangulation

### Tips

- 拉伸和弯曲约束通常建立在三角形网格上，所以一般需求输入的模拟几何尽量是三角面，我们可以手动通过[Remesh](../节点与术语速查.md#p-674c33e7e6)节点来三角化模拟几何，但其实[Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)自带的有对约束的三角化操作。这个就是参数<strong>Triangulation</strong>的作用了。

### 重要参数解析

<a name="s-c695277e3"></a>

#### Triangulation

- <strong>Triangulation</strong>一共有三种模式：<strong>None</strong>、<strong>Regular</strong>、<strong>Alternating</strong>。以下是三种模式如何分割模拟几何：
  - ![Triangulation](../../media/3f6907444b25c5.png)
- 然后是三种模式下生成的约束对比：
  - ![Triangulation](../../media/3037f76e9f98ed.png)
- 最后是模拟行为的对比：
  - <strong>None</strong>：不执行分割。该模式在所有对角线方向上均不能保持良好的约束形态。
    - [![Triangulation](../../media/2e126e77d8e504.jpg)](../../media/2e126e77d8e504.mp4) · [查看 MP4 · 4.6 MB](../../media/2e126e77d8e504.mp4)
    - [三角化Triangulation · 工程 1 (.hip)](../../media/05B-1-三角化Triangulation-01.hip)
  - <strong>Regular</strong>：规则模式，简单的分割三角形。该模式只能在某个对角线方向上保持良好的约束形态。
    - [![Triangulation](../../media/94d8dc4fc7a0d8.jpg)](../../media/94d8dc4fc7a0d8.mp4) · [查看 MP4 · 11.0 MB](../../media/94d8dc4fc7a0d8.mp4)
    - [三角化Triangulation · 工程 2 (.hip)](../../media/05B-1-三角化Triangulation-02.hip)
  - <strong>Alternating</strong>：交替模式，尝试扭转三角形的分割，使其有一个不太规则的结构。该模式在任意对角线方向上均能保持良好的约束形态。
    - [![Triangulation](../../media/d32f3c718bcb24.jpg)](../../media/d32f3c718bcb24.mp4) · [查看 MP4 · 10.6 MB](../../media/d32f3c718bcb24.mp4)
    - [三角化Triangulation · 工程 3 (.hip)](../../media/05B-1-三角化Triangulation-03.hip)

### Case

---

<a name="s-9a31a2a3c"></a>

## 质量Mass

### Tips

- 质量mass在模拟中起着至关重要的作用，它会影响粒子所受的力，以及粒子和其它vellum几何部件的相互作用，以及约束的强度。有四种测定质量的方法：<strong>Unchanged</strong>、<strong>Set Uniform</strong>、<strong>Calculate Uniform</strong>、<strong>Calculate Varying</strong>。
- 质量会影响模拟的结果。当质量很小时，受重力的影响会变小；但是当质量变大时，受重力的影响也会变大，如果模拟几何是布料的话就会被拉伸。也就是说，根据质量的不同，布料等几何对象的行为会发生巨大的变化。下图展示不同质量下布料被拉伸时的表现情况：
  - [![Tips](../../media/9e85122f02898f.jpg)](../../media/9e85122f02898f.mp4) · [查看 MP4 · 2.0 MB](../../media/9e85122f02898f.mp4)
- 和多数参数一样，质量属性<em>f@mass</em>也可以由我们自创建、自定义。但是需要注意，质量0和-1各自所代表的含义。

<a name="s-e7bf175b2"></a>

### 测定质量的四种方法

- <strong>Unchanged</strong>：不改变模式，意味着当前约束不设置也不修改<em>f@mass</em>属性。
- <strong>Set Uniform</strong>：统一设置模式，就是将<em>f@mass</em>属性统一设置为一个指定的值。这个模式有一个致命的缺点：在相同面积下，分辨率越高的布料总质量也会越高。这是由于所有点都被设置了一个统一的质量，总的质量就会受到点数的影响，而分辨率高的布料往往意味着更多的点数，所以就会表现的越重。下面是在相同面积不同分辨率下使用该模式的对比，不难看出，随着分辨率的提升，布料变得越来越重，被拉伸的也越来越厉害。事实证明，总质量会因为分辨率而发生变化，而这又会导致其他变化。
  - [![测定质量的四种方法](../../media/8ca5719d7a23d3.jpg)](../../media/8ca5719d7a23d3.mp4) · [查看 MP4 · 1.9 MB](../../media/8ca5719d7a23d3.mp4)
  - [质量Mass · 工程 1 (.hip)](../../media/05B-1-质量Mass-01.hip)
- <strong>Calculate Uniform</strong>：均匀计算模式，就是计算每一块的总面积，乘以<strong>density</strong>密度参数，然后平均分布在每个点上。如此一来总质量就只由布料的总面积和密度参数的乘积决定。而每个点单独的质量则是由总质量除以总点数来得到的，在面积和密度都一定的情况下，分辨率高的布料上每个点的质量就小，分辨率低的布料上每个点的质量就高，但是总质量不再受点数影响，这样就可以避免因为点数不一导致的重量不一的问题。 ^824821
  - [![测定质量的四种方法](../../media/855ae0913912c0.jpg)](../../media/855ae0913912c0.mp4) · [查看 MP4 · 1.9 MB](../../media/855ae0913912c0.mp4)
  - [质量Mass · 工程 2 (.hip)](../../media/05B-1-质量Mass-02.hip)
  - 但是这个模式也有自己的缺点，就是在面对拓扑不均匀的布料时，质量也会分布的不均匀，来看下面的对比。出现下面情况的原因其实也很简单，虽然总质量一样，都是面积乘以密度，但是每个点单独的质量还是一样的，虽说点多的独立质量小，但也架不住过多的点集中到一个区域去，这也就导致了总质量的大部分都集中到点密集的区域去了，这对于拓扑不均匀，点分布不均匀的布料来说，质量也就会分布不均匀。
  - [![测定质量的四种方法](../../media/39387cf164797d.jpg)](../../media/39387cf164797d.mp4) · [查看 MP4 · 1.4 MB](../../media/39387cf164797d.mp4)
  - [质量Mass · 工程 3 (.hip)](../../media/05B-1-质量Mass-03.hip)
  - 另外关于这个模式还有很重要的一点是：它对几何体的每个部分是单独计算的。其中如何定义各个部分是基于参数<strong>Define Pieces</strong>，默认使用的是基于连通性（<strong>From Connectivity</strong>）的方式，也可以修改为基于属性（<strong>From Attribute</strong>）的方式。下面的例子简单演示了该模式是如何基于连通性进行单独计算的（每张图中的两个面料作为一个整体输入）。
    - ![测定质量的四种方法](../../media/4971615f9a9e19.png) ![测定质量的四种方法](../../media/ab02552fb2672b.jpg)
    - [质量Mass · 工程 4 (.hip)](../../media/05B-1-质量Mass-04.hip)
- <strong>Calculate Varying</strong>：计算变化模式，此模式能够为每个点计算一个有差异的属性值，每个点都累积了它在每个所属多边形中的面积份额，然后乘以密度<strong>density</strong>。在面对拓扑不均匀的面料时，由于点密集区域的三角形面积小，所以能够提供的面积份额也少，导致密集区域单个点的质量非常小，相反不密集区域单个点的质量大一些，再配合点数的平衡，就能使得各个区域的质量分布均匀化。这种方式通常能给出最精确的物理结果，特别是当几何体的分辨率发生变化时。下面来看看该模式在应对拓扑不均匀时的表现(效果不好可适当提高子步数)：
  - ![测定质量的四种方法](../../media/94ad262fcfac9b.webp)
  - [质量Mass · 工程 5 (.hip)](../../media/05B-1-质量Mass-05.hip)

<a name="s-48028ac1f"></a>

### 分层Layer

- 在多层布料的模拟过程中，往往会出现穿插的现象，这时我们可以通过提高碰撞检测迭代数来解决这个问题，但是这样做对性能的要求是很高的。考虑穿插的原因，经常是因为上层对象质量过高，冲击过大造成穿插的现象，如果我们能够将上层布料的质量减轻（或者说加重下层布料），那么就能缓解这种穿插的现象。<strong>Layer</strong>功能就是利用这个原理来解决穿插问题的。它通过创建分层属性<em>i@layer</em>来区分每一层布料，并逐倍增大质量属性的值，来加重下层布料的质量，层号越小，质量越大。缩减的倍数由[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)节点的参数<strong>Solver/Collisions/Layer Shock</strong>决定，默认值4代表着当前层的质量是下一层的4倍。 ^ce39d4
- 需要注意的是：这里对质量的改变并不会影响到其它动力学的模拟，其它模拟还是遵循这正常的质量属性值。
- [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)上提供的<strong>Layer</strong>参数只能为我们的模拟几何提供一个统一的层号，当你将所有布料一次性输入时，我们还需要自己手动去创建这个分层属性<em>i@layer</em>，以区分每一层的布料。
- 下面三个图片从左到右依次展示了：不处理穿插、大量提高迭代、少量提高迭代加分层这三种情况下的穿插表现（红色部分为穿插的可视化）。
  - ![分层Layer](../../media/06ec438f28f7db.webp) ![分层Layer](../../media/7a6f2a40c1a8a5.gif) ![分层Layer](../../media/2a41c6ed00e5a2.webp)
  - [质量Mass · 工程 6 (.hip)](../../media/05B-1-质量Mass-06.hip)

### Case

---

<a name="s-58b629764"></a>

## 厚度Thickness

### Tips

- 厚度Thickness决定了点的大小，曲线的粗细，三角形的厚度，它被存储在<em>f@pscale</em>属性。它拥有和质量相同的参数和选项，用法和原理也几乎差不多。唯一不同的是<strong>Calculate Uniform</strong>模式是基于每一条边的平均长度，并由<strong>Edge Length Scale</strong>参数进行缩放；而对于<strong>Calculate Varying</strong>模式，则是基于与每个点相连边的平均长度，再通过<strong>Edge Length Scale</strong>参数进行缩放。
- Thickness默认模式是<strong>Calculate Uniform</strong>，这是因为当整个对象的厚度相同时，它才是平的，这也是布料所期望的结果。如果一块布的厚度不同，就会出现不平的现象。你可以选择使用<strong>Calculate Varying</strong>模式，它会自动缩小三角形密集区域的<em>f@pscale</em>，而放大稀疏的区域。
- Thickness所决定的<em>f@pscale</em>属性在模拟过程中，一般用来定义碰撞的距离，以保证布料不会碰撞。
- 厚度还会在[Vellum Post Process](../节点与术语速查.md#p-219c653f0a)激活<strong>Extrude by Thickness</strong>时生效，以决定最终布料的薄厚度。
- [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)和[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)都能可视化厚度，[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)上还多了一个<strong>Extrude</strong>参数，用于可视化最终的薄片效果。

<a name="s-1c31ec522"></a>

### 测定厚度的四种方法

- <strong>Unchanged</strong>：不改变上游设置的<em>f@pscale</em>属性值。
- <strong>Set Uniform</strong>：将<em>f@pscale</em>属性设置为指定值。
- <strong>Calculate Uniform</strong>：以每个部件为基础单元计算点的<em>f@pscale</em>属性的统一值，每个部件由<strong>Define Pieces</strong>的设置来区分来定义。厚度值是基于所有边的长度和，再除于边数量计算出来的，所有点共享这个平均值，并由<strong>Edge Length Scale</strong>边缘长度比例参数缩放。此设置通常可避免过多的自碰撞，同时保持厚度均匀。下面来看一组该模式下不同厚度的对比。 ^8771dd
  - ![测定厚度的四种方法](../../media/1b97273ea1309d.webp)
  - [厚度Thickness · 工程 1 (.hip)](../../media/05B-1-厚度Thickness-01.hip)
  - 在此模式下将<strong>Edge Length Scale</strong>设置为2，<em>f@pscale</em>将近似还原为平均值，在长度均匀的情况下，这个值就是边的长度，所以尽量不要让<strong>Edge Length Scale</strong>超过2，因为这样会导致自相交，甚至为了保险起见不超过1是最好的。但其实vellum有自己的一套保护机制，就算你将<strong>Edge Length Scale</strong>设置的产生了自相交，它也会在解算的第一帧将<em>f@pscale</em>还原到一个正常的值，这个正常的值是vellum所自动记录的最初的距离长度，它会在第一帧自相交发生的那一刻生效以减小<em>f@pscale</em>的值，这也可以防止自相交的几何爆炸开。
    - [![测定厚度的四种方法](../../media/73fb839d7a043b.jpg)](../../media/73fb839d7a043b.mp4) · [查看 MP4 · 3.2 MB](../../media/73fb839d7a043b.mp4)
    - [厚度Thickness · 工程 2 (.hip)](../../media/05B-1-厚度Thickness-02.hip)
  - 特别需要注意的是：这种自我保护机制不仅能防止开始时的自我渗透，还能在自我渗透消失后，自动慢慢的回调<em>f@pscale</em>的值，以匹配我们设定的厚度。好比在布料转角折叠的位置，在模拟开始的那一帧，因为我们设置了一个较大的超过1的<strong>Edge Length Scale</strong>，所以转角位置的<em>f@pscale</em>被保护机制缩小成了一个很小的值。但随着模拟的继续进行，一旦vellum发现没有了自相交，它就会逐渐恢复转角的这个过小的\*@pscale\*，使其慢慢的回调到我们设定好的<strong>Edge Length Scale</strong>，以免布料靠得过近。这种保护机制和回调机制很好的模拟了布料折叠时的叠层状态。
    - [![测定厚度的四种方法](../../media/f8d743af42e295.jpg)](../../media/f8d743af42e295.mp4) · [查看 MP4 · 2.9 MB](../../media/f8d743af42e295.mp4)
    - [厚度Thickness · 工程 3 (.hip)](../../media/05B-1-厚度Thickness-03.hip)
- <strong>Calculate Varying</strong>：计算点的<em>f@pscale</em>属性的不同值。厚度值基于连接到每个点的边的平均长度，由<strong>Edge Length Scale</strong>边缘长度比例参数缩放。此设置更适合不同分辨率的几何体，但通常会给出不均匀的厚度值。
- <strong>Visualize Thickness</strong>：可视化厚度，可以让我们不进入解算就看到厚度的形态。 ^e8d8a4

---

<a name="s-da8868d7c"></a>

## 阻力Drag

### Tips

- 在vellum中，存在一个全局阻力，对应[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)节点<strong>Force</strong>选项卡下的<strong>Wind Drag</strong>参数，简单的理解或者说大多数人的理解：它就是空气阻力的大小。<strong>Wind</strong>参数设定了一个目标速度，粒子在运动过程中会不断逼近这个速度，但永远不会等于这个速度，而<strong>Wind Drag</strong>决定了目标趋近这个速度的速度的速度。好比<strong>Wind</strong>=｛2,0,0｝，代表粒子趋向｛2,0,0｝的速度运动，而<strong>Wind Drag</strong>的带下决定了粒子靠近这个速度所需要的时间长短，0.1比0.2需要的时间长。再比如<strong>Wind</strong>默认值｛0,0,0｝，代表粒子趋向静止，而0.2比0.1的<strong>Wind Drag</strong>值更快趋近静止状态。
- [Vellum Constraints SOP](../节点与术语速查.md#p-f194b2bbc9)的部分预设中也有一个Drag阻力面板，该阻力分为法向阻力<strong>Normal Drag</strong>和切向阻力<strong>Tangent Drag</strong>，它们根据不同的方向提供不同的阻力，简单理解为缩放各方向上的阻力。

### 重要参数解析

- <strong>Normal Drag</strong>：法向阻力，创建<em>f@dragnormal</em>属性并将其设置为此值。当风力在其表面的法线方向或垂直于曲线的方向上施加到点上时，这会缩放点的阻力。 ^588da9
- <strong>Tangent Drag</strong>：切向阻力，创建<em>f@dragtangent</em>属性并将其设置为此值。当风力在其表面的切线方向或与曲线相切方向上施加到点上时，这会缩放点的阻力。 ^465976
- 先来看一组在无风环境下，不同阻力值的对比测试。
  - ![重要参数解析](../../media/d54dde36d45175.webp)
  - [阻力Drag · 工程 1 (.hipnc)](../../media/05B-1-阻力Drag-01.hipnc)
- 再来看一组有风环境下的对比测试。不难看出默认值10/0.1的效果最好，这也符合现实生活中旗帜的受力分析。
  - [![重要参数解析](../../media/75e368baf0fceb.jpg)](../../media/75e368baf0fceb.mp4) · [查看 MP4 · 8.5 MB](../../media/75e368baf0fceb.mp4)
  - [阻力Drag · 工程 2 (.hipnc)](../../media/05B-1-阻力Drag-02.hipnc)
- 最后再来看一组法向和切向的对比。
  - ![重要参数解析](../../media/0db0132987a63a.webp)
  - [阻力Drag · 工程 3 (.hipnc)](../../media/05B-1-阻力Drag-03.hipnc)

### Case

---

<a name="s-0a5d47d62"></a>

## 后处理Post Process

### Tips

- 后处理节点为Vellum解算器提供常见的后处理操作。它可以将焊缝融合为共享点、平滑几何体并细分网格。

### 重要参数解析

<a name="s-a1fdaa6b2"></a>

#### Operations

##### Base基础参数

- <strong>Apply Welds</strong>：应用焊接，将所有已用<em>i@weld</em>和<em>i@branchweld</em>属性隐式焊接的点真正焊接在一起，相当于接入了一个<strong>Fuse</strong>节点。焊接虽然能在逻辑上将重叠的两点视为了一个点，但从布线、连通性等角度来看，还是一块块的分开的布料。一旦发生过度弯曲或生成复杂褶皱，平滑着色就会出现明显的断痕。启用这个选项能够在后处理中将重叠点真正的焊接到一起，从而修复因法线断裂而出现的平滑着色问题。

<a name="s-842e501ed"></a>

##### Smooth平滑

- <strong>Blur Group</strong>：模糊组，需要应用空间模糊效果的点组。
- <strong>Spatial Blur</strong>：空间模糊，要应用的模糊量。会计算和邻居点位置的平均值，并将点移动过去。这可以消除布料上不需要的硬过度。
- <strong>Subdivision</strong>：细分，低分辨率布料可以在求解后通过平滑细分来调整。非流形面片会在细分之前进行自动分割，以确保不会形成间隙。
  - <strong>None</strong>：没有任何细分，不细分。
  - <strong>Catmull-Clark</strong>：Catmull-Clark细分最适合四边形。
  - <strong>Loop</strong>：循环细分，最适合三角形。
- <strong>Subdivision Depth</strong>：细分深度，要执行的细分次数。

<a name="s-a69d1a060"></a>

##### Collision Correction碰撞修正

- <strong>Detangle</strong>：理顺，解缠绕。平滑和细分可能会产生碰撞，梳理移动点可以避免这种碰撞。但是需要注意，每个点都是独立移动的，因此如果进行了较大的更改，可能会导致几何图形变得丑陋。
- <strong>Self Collisions</strong>：自碰撞，检查是否有自碰撞。
- <strong>Passes</strong>：次数，要执行解缠绕的迭代次数。
- <strong>Default Thickness</strong>：默认厚度。如果不存在<em>f@pscale</em>，则将此值用作对象的厚度。
- <strong>Shape Match Rigidity</strong>：形状匹配刚度。通过混合指定量的刚性运动，确保受形状匹配约束约束的所有几何体保持刚性。

<a name="s-36c545ac2"></a>

##### Thicken加厚

- <strong>Extrude by Thickness</strong>：按厚度挤压，将布片向两个方向挤压，还可以将金属丝加厚成管状。
- <strong>Thickness Scale</strong>：厚度缩放，<em>f@pscale</em>决定的挤出量的乘数。
- <strong>Wire Divisions</strong>：线材细分，生成的线管中使用的细分数。

<a name="s-20fe12b03"></a>

#### Visualize

- 这部分参数和[Vellum Solver SOP](../节点与术语速查.md#p-68a08c4a0a)上的[可视化Visualize](#s-8cb3ceb09)参数一模一样。

<a name="s-2ae73baee"></a>

#### Output Attributes

| 属性名 | 说明 |
| :---: | :---: |
| <em>f@stretch_stress</em> | 拉伸应力，约束施加的拉伸力。 |
| <em>f@bend_stress</em> | 弯曲应力，约束施加的弯曲力。 |
| <em>f@stretch_distance</em> | 拉伸距离，限制延伸到什么程度。 |
| <em>f@stretch_ratio</em> | 拉伸比，原始拉伸与当前拉伸之间的比率。 |
| <em>f@bend_angle</em> | 弯曲角度，弯曲角度偏离了多少度。 |
| <em>f@stretch_plasticflow</em> | 拉伸塑性变形，已触发多少拉伸塑塑性变形。 |
| <em>f@bend_plasticflow</em> | 弯塑性，已触发多少弯曲塑性变形。 |
| <em>f@volume_stress</em> | 体积应力，约束施加的体积力。 |
| <em>f@volume_distance</em> | 体积距离，体积约束从静止状态扩展了多远。 |
| <em>f@volume_ratio</em> | 体积比，体积膨胀与静止状态之间的比率。 |

### Case

返回主章　[Vellum解算器与全约束百科](../05B-Vellum解算器与全约束百科.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
