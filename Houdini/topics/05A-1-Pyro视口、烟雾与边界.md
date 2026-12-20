[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Pyro 视口、烟雾与边界

[ACES](#s-31ba1f9d6) · [如何提升视窗中烟火的显示效果](#s-4e4882f66) · [Pyro的发展历程](#s-f8311246c) · [发射源Sourcing](#s-0342ad49f) · [导出Output](#s-8a53072df) · [尺寸和边界限制Size&Boundary Conditions](#s-ec21ab40a) · [平流反射Advection-Reflection](#s-12c693966) · [微解算器Gas](#s-91c22a51f) · [扰乱Disturbance](#s-4f9bc32eb) · [时间缩放Time Scale](#s-4bae01c69) · [概述Pyro流程](#s-a2b85ed7b) · [模拟类型Simulation Type](#s-fc0734d40) · [模拟范围的计算方式Resize](#s-8d4da1a41) · [消散Dissipation](#s-735b1a91a) · [温度和浮力Temperature&Buoyancy](#s-a96ef1620) · [渲染烟雾Render Smoke](#s-7d0339414) · [湍流Turbulence](#s-8e21c6491) · [烟火源Pyro Sourcing](#s-24f0e59f8) · [烟火的模拟Pyro Solver](#s-daec4286d) · [碰撞Collisions](#s-b67645326) · [缩放速度场体素尺寸Velocity Voxel Scale](#s-0bee1a6df) · [速度和子步数Velocity&Substeps](#s-f037f72cf) · [限制碰撞体和发射源可存在的帧范围Limit Collision&Source Range](#s-84d7a2c83) · [风力Wind](#s-6a90fa0e3)

本专题附 2 个工程或缓存文件。[按内容查找文件](../工程与缓存索引.md#s-e749ea678)

<a name="s-31ba1f9d6"></a>

## ACES

- [色彩空间ACES](https://opencolorio.org/)

---

<a name="s-4e4882f66"></a>

## 如何提升视窗中烟火的显示效果

- 在正式进入Pyro的学习前，我们需要学会如何调整视窗中的Volume的显示效果。因为Volume的解算会消耗很多的电脑性能，为了更快看到结果，Houdini在视窗中着色器默认显示的一个低质量的Volume效果，通过降低一些实时渲染的质量，来适配低配置的电脑。所以一定要谨记一点：视窗中的渲染只是为了观察所用，并不是我们最终的渲染效果。Houdini虽然尽力让二者保持一致，但是实时渲染总会牺牲一些质量，而最终使用CPU/GPU/XPU这些渲染出来的结果，才是我们的最终效果，好在技术的进步，目前Houdini对烟雾的视口渲染已经基本能和最终效果无差了。另外，如果你的电脑性能比较好，建议对以下视窗显示做出以下调整，以便更好的观察：
  - 打开视窗的显示面板（按D），将Background设置为黑色，因为烟雾一般为白色，这样对比更强，更容易观察。这是一种最低成本的优化手段。
    - ![如何提升视窗中烟火的显示效果](../../media/b094a74f17a290.png)
  - 在视窗显示面板（按D）的<strong>Geometry</strong>选下卡下，调整<strong>Volume Quality</strong>为<strong>High</strong>。
    - ![如何提升视窗中烟火的显示效果](../../media/6d238f6be53b1f.png)
  - 在视窗显示面板（按D）的<strong>Geometry</strong>选下卡下，调整<strong>Volume Filtering</strong>为<strong>Off</strong>。此功能通过过滤烟雾、模糊烟雾来达到消除条纹烟雾的目的，但是也造成了不清晰的负影响。<strong>Off</strong>的意思就是不去模糊烟雾，<strong>On</strong>的意思就是总是模糊烟雾，出厂值<strong>Non-Interactive</strong>的意思是：在我们转动视窗的时候，显示高精度烟雾，一旦停下，就显示模糊的烟雾。
    - ![如何提升视窗中烟火的显示效果](../../media/a35b66a7b701e5.png)
  - 分辨率也是影响烟火显示的一大重要因素，受限于实时渲染的需求，视窗着色器相较于渲染着色器，在分辨率上依然弱势，视窗着色器对分辨率的上限做了一个限制，具体参数设置在视窗显示面板（按D）的<strong>Texture</strong>选下卡下，调整<strong>Limit Resolution</strong>为一个较高的值就能获得一个高分辨率的结果，我一般会采用512\*512\*512（最好为2的幂结果）。为了拉开对比的差别，下面的烟雾图中左边为16\*16\*16，右图为512\*512\*512。
    - <strong>Limit Resolution</strong>这个参数还有一个是否启用的勾选框，如若去勾，则相当于告诉视窗着色器不要去限制分辨率的上限，这一操作需要慎重，因为它极其的消耗显存。
    - 需要注意：修改这个参数不会使结果立即生效，需要重建视窗<strong>Reset Viewport</strong>（菜单栏的<strong>Labs</strong>下有这个功能），才能显示正确的新的结果。
    - 有一点小知识：Houdini19.0以前，这个参数的出厂值是256，19.0以后，这个参数的出厂值降为了128，可能官方是希望电脑配置低的用户也能流畅的去创作烟火。
    - ![如何提升视窗中烟火的显示效果](../../media/52d4f00ba507e4.png)
    - ![如何提升视窗中烟火的显示效果](../../media/d767f3270bfa7b.png) ![如何提升视窗中烟火的显示效果](../../media/562b3b00312e94.png)
  - 一个好的灯光照明也能更好的提升烟雾的质感，建议在调试烟雾效果的过程中，加入适当的灯光，一般我会加入一个<strong>Type</strong>为<strong>Distant</strong>的[Light](../节点与术语速查.md#p-973b465d72)用来模拟太阳光，再加入一个[Environment Light](../节点与术语速查.md#p-c39eb45540)，给一点淡蓝色，用来模拟蓝天大气的环境。对比一下加和不加灯光的效果：
    - ![如何提升视窗中烟火的显示效果](../../media/eca3144ed07cd7.png) ![如何提升视窗中烟火的显示效果](../../media/e987b2857db995.png)
  - 在视窗显示面板（按D）的<strong>Texture</strong>选下卡下，调整<strong>HDR Textures</strong>为<strong>Full HDR</strong>，该参数会影响场景中灯光的亮度。当我们将体积转换为纹理时，灯光的计算也包含在这些纹理中，在相同的环境中，若我们不使用8位而使用更高位数的纹理数据，就可以保存更高的亮度信息，这对于明亮的灯光以及火焰的渲染尤为重要。以下展示了<strong>8b SDR</strong>和<strong>Full HDR</strong>在相同明亮环境下渲染出的不同效果，注意修改<strong>HDR Textures</strong>后需要重建视窗<strong>Reset Viewport</strong>（菜单栏的<strong>Labs</strong>下有这个功能），才能显示正确的新的结果：
    - ![如何提升视窗中烟火的显示效果](../../media/bb2514505597a6.png)
    - ![如何提升视窗中烟火的显示效果](../../media/88dc5692483985.png)
  - 最后别忘了将视窗显示面板的所有更改保存为默认值<strong>Save As Default</strong>。

---

<a name="s-f8311246c"></a>

## Pyro的发展历程

<a name="s-9c057c277"></a>

### Pyro的发展历程大致可以分为四个阶段：

- H16以前，使用经典的[Pyro Solver](../节点与术语速查.md#p-3069743ae9)，整个流程如下左图。这个版本最显著的特性就是DOP内的解算框还需要手动定义（下右图红框）。
  - ![Pyro的发展历程大致可以分为四个阶段：](../../media/40c397cf46559e.png) ![Pyro的发展历程大致可以分为四个阶段：](../../media/1dd152c2078da8.png)
  - 现阶段像Fluid Source这样的节点已经被官方隐藏了，因为这个节点在面对高分辨的模拟时非常非常慢，如今也被官方使用新流程给替代了。
- H17时期，官方使用了[Pyro Source](05A-5-Pyro源、栅格化与后处理.md#s-1177d14e5)和[Volume Rasterize Attributes](05A-5-Pyro源、栅格化与后处理.md#s-e741ab072)的组合替代了Fluid Source的功能，且该流程一直延续至今。
  - ![Pyro的发展历程大致可以分为四个阶段：](../../media/8f68b592b90953.png)
- H18版本，是Pyro最重大的一次更新，这次更新主要带来了两大升级：
  1. 将Pyro的动力学解算模块完全封装到了SOP中（[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)），从此我们不再频繁的进入DOP网络调试。并且将导出功能也封装了进去。
     - ![Pyro的发展历程大致可以分为四个阶段：](../../media/af0040632b85e1.png)
  2. 其在内部使用全新的稀疏解算器[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)，该解算器只会在重要的区域（active场）生成解算数据，大大降低了计算压力。
     - ![Pyro的发展历程大致可以分为四个阶段：](../../media/7640e3a7d57dcb.png) ![Pyro的发展历程大致可以分为四个阶段：](../../media/5ead44adf206e0.png)
  - 在H18.5版本，官方还更新了几个与爆炸有关的SOP节点：[Pyro Burst Source](05A-5-Pyro源、栅格化与后处理.md#s-9c9721253)、[Pyro Trail](../节点与术语速查.md#p-12706fec8c)等等。
- 来到H19时代，houdini再次完善Pyro模块，这次更新主要调整了[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)参数界面的逻辑，参数增多，功能更加完善。左新右旧：
  - ![Pyro的发展历程大致可以分为四个阶段：](../../media/a7923666845fe8.png) ![Pyro的发展历程大致可以分为四个阶段：](../../media/0f8f0ccd0217cc.png)

---

<a name="s-0342ad49f"></a>

## 发射源Sourcing

<a name="s-4cf1b54b0"></a>

### Tips

<a name="s-34b6cec30"></a>

### 重要参数解析

![重要参数解析](../../media/045444941f6faa.png)

- <strong>Source Instances</strong> 当启用时，源会在每一帧被复制到给定几何体的点上。这使你能够在多个位置放置相同的源体，而不需要提前明确地将它们合并。这在执行Minimal OpenCL求解时特别有用，你可以使用实例化来在不同的地方应用相同设置的体积源集合。实例几何上的点属性P（位置）、orient（方向的单位四元数）和pivot（旋转的支点位置）会影响每个实例的放置。需要注意:各实例源产生的烟雾共用同一个解算框(包围盒),所以会产生交互.
  - ![重要参数解析](../../media/42ea27d1a9614a.png) ![重要参数解析](../../media/54d61557a06668.gif)
- <strong>Operation</strong> 如何将源体积<strong>Source Volume</strong>的数据应用到目标场<strong>Target Field</strong>中.有如下11种模式,大多数很好理解,主要解释几个常用的和晦涩的:(为了简洁,称<strong>Source Volume</strong>为S,<strong>Target Field</strong>为T)
  - <strong>Copy</strong> T=S;使用S的值覆盖T的值。
  - <strong>Add</strong> T=T+S;将S的值加到T中。
  - <strong>Subtract</strong> T=T-S;用T的值减去S的值，默认会启用<strong>Avoid Negatives</strong>来防止负值。
  - <strong>Multiply</strong> T=TxS;相乘。
  - <strong>Divide</strong> T=T/S;T的值除以S的值。
  - <strong>Maximum</strong> T=max(T,S);取二者较大的，如果是向量，可以勾选<strong>Use Vector Length</strong>以通过模长比较大小。
  - <strong>Minimum</strong> T=min(T,S);取二者较小的。
  - <strong>Pull</strong> T→S;T会以S的值为目标不断趋近,比S大时,T值就会减小;比S小时,T值就会变大(就像POP Wind的运作原理一样).
    - 变化的快慢依据 加速强度(<strong>Acceleration Strength</strong>变大强度), 减速强度（<strong>Deceleration Strength</strong>减小强度）和方向强度（<strong>Direction Strength</strong>仅针对向量场生效）的值。
    - 加速或减速强度值一旦为0,就代表不会加速或减速了(失去欲望了).结合到temperature上,就代表不会升温或不会降温了,在制作干冰的时候一定要注意这点(因为一些官方设置会将强度设为0).
  - <strong>Blend</strong> T=(S \* W1 + T \* W2) / (W1 + W2);基于权重<strong>Weight</strong>混合二者的值。
  - <strong>None</strong> T=T;保持不变。
  - [发射源Sourcing · 工程 1 (.hip)](../../media/05A-1-发射源Sourcing-01.hip)
- density更适合<strong>Add</strong>模式,因为烟雾需要不断产生.
- temperature更适合<strong>Maximum</strong>模式,因为外界空气中的温度理应低于烟火中的温度,这个模式可以保证温度始终不超过某个阈值.但是官方更推荐<strong>Pull</strong>模式,因为在<strong>Maximum</strong>模式下,如果将一个高温的体积源放入系统时,它会立即把这个温度作为最大值,瞬间让周围的体素变为和它一样的温度,并不断扩张(烟雾要运动嘛),这显然是不符合现实的,现实中温度上升总会有一个过程,这就是<strong>Pull</strong>模式更多被选择的原因.值的注意的一个点是:在官方推荐的<strong>Pull</strong>模式设置中,减速强度（<strong>Deceleration Strength</strong>减小强度）被调为了0,意味着温度不会下降,这和<strong>Maximum</strong>模式的逻辑一样.可以说:在减速强度为0时,两种模式唯一的区别就是温度上升的速率,<strong>Maximum</strong>模式瞬时完成升温,<strong>Pull</strong>模式升温更柔和,且速率可调(调加速强度).
- flame推荐<strong>Maximum</strong>模式.
- vel推荐<strong>Add</strong>模式.但这并不意味着速度会越来越快,因为速度只在源头继承,然后就会被移走,
- Cd官方推荐<strong>Blend</strong>模式,以Alpha为权重值.
- <strong>Source Scale</strong> 缩放源体积的场数据值.

<a name="s-9254c4bba"></a>

### Case

---

<a name="s-8a53072df"></a>

## 导出Output

### Tips

- [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)很好的封装了导出的功能，并且将旧流程中常用的一些优化手段也都集成了进来，好比转VDB，优化数据精度等等。
- 优化导出对模拟的重要性(效果、细节差不多,但是优化后所占的存储少了很多)：
  - ![Tips](../../media/a09124575cff94.webp)

### 重要参数解析

![重要参数解析](../../media/d56c3282384433.png)

- <strong>Export Fields</strong>模块用于定义需要被导出的场数据，相当于一个[DOP Import Fields](../节点与术语速查.md#p-344eacfd3f)节点。
- <strong>Post-Process</strong>模块用于后处理场数据，优化数据的格式和存储，相当于一个[Pyro Post Process](05A-5-Pyro源、栅格化与后处理.md#s-88ff45d0f)节点。
- <strong>Concert to VDB</strong> 转化为VDB体积。
- <strong>Use 16bit Float</strong> 使用16位浮点数。
- <strong>Cull Volumes</strong> 启用后，会使用<strong>Cull Mask Volume</strong>指定的场（默认为density）作为mask，剔除不必要的场数据（默认为vel），有助于精简数据，同时也保留了必要区域的信息。
- <strong>Resample Volumes</strong> 启用后，会对填写入的场（默认为vel）的体素尺寸重采样，重采样的尺寸=原尺寸 X <strong>Voxel Size Scale</strong>。也是用来精简数据的。
- <strong>Flame Density</strong> 以此参数值来缩放flame，并用density来做最大值。这对于无烟区域是必须的，不然渲染器可能会跳过。要获得真正的零alpha通道，可以将烟雾密度设置为0。
- <strong>Vector VDBs</strong> 指定哪些场需要转化为矢量场。从volume转为VDB不会自动合并矢量场的分量，需要额外多加一个节点[VDB Vector From Scalar](../节点与术语速查.md#p-76afa29c06)用来合并，此功能的实现就是在内部使用了该节点。
- 以上所有优化设置，可以通过一键点击<strong>Quick Setups</strong>中的<strong>optimize Export</strong>选项快速完成。
- 当然我们也可以手动创建[Pyro Post Process](05A-5-Pyro源、栅格化与后处理.md#s-88ff45d0f)节点，完成对[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)输出的优化。

---

<a name="s-ec21ab40a"></a>

## 尺寸和边界限制Size&Boundary Conditions

### Tips

### 重要参数解析

![重要参数解析](../../media/bc582e46499657.png)

- 红框用于调整解算框（包围盒）的大小和位置。蓝框决定是否封闭边界。
- <strong>Closed Below</strong>封闭下边界（负轴方向），<strong>Closed Above</strong>封闭上边界（正轴方向）。

---

<a name="s-12c693966"></a>

## 平流反射Advection-Reflection

### Tips

- <strong>Advection-Reflection</strong>可以极大地帮助保留涡旋。它通过将模拟中损失的能量重新注入回来，从而生成更好的涡流效果。

### 重要参数解析

- <strong>Advection-Reflection</strong>的三种模式。
  - <strong>Disabled</strong>关闭平流反射。对于涉及divergence场的模拟（例如爆炸），这是最安全的选择。
  - <strong>Single-Project</strong>使用一种廉价的反射方法，不会给模拟增加太多开销。
  - <strong>Double-Project</strong>表现出最佳的涡流保存质量。但是，此方法会使子步骤的数量加倍，并且比<strong>Single-Project</strong>性能消耗更大。
  - [![重要参数解析](../../media/f53ee47539a3b9.jpg)](../../media/f53ee47539a3b9.mp4) · [查看 MP4 · 2.0 MB](../../media/f53ee47539a3b9.mp4)
- <strong>Reflection Amount</strong> 反射量。接近1的值能更好地保留能量，涡流形态也会更好，但可能导致不稳定。
  - <strong>Single-Project</strong>：
    - [![重要参数解析](../../media/c331ac3b445149.jpg)](../../media/c331ac3b445149.mp4) · [查看 MP4 · 2.3 MB](../../media/c331ac3b445149.mp4)
  - <strong>Double-Project</strong>：
    - [![重要参数解析](../../media/ccf73ead452aae.jpg)](../../media/ccf73ead452aae.mp4) · [查看 MP4 · 2.5 MB](../../media/ccf73ead452aae.mp4)

---

<a name="s-91c22a51f"></a>

## 微解算器Gas

- [Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a) 精准精细的小扰乱
- [Gas Reduce](05A-4-Gas微解算器与速度场.md#s-1a1b7a064) 计算场数据的最大值最小值
- [Gas Turbulence](05A-4-Gas微解算器与速度场.md#s-5d78735f3) 大扰乱
- [Gas Dissipate](05A-4-Gas微解算器与速度场.md#s-70ba98cbf) 消散
- [Gas Shred](05A-4-Gas微解算器与速度场.md#s-fc18960d3) 旧版对火焰扰乱
- [Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25) 风力
- [Gas Advect Field](../节点与术语速查.md#p-fc98cdb750) 基于速度场平流
- [Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f) 模糊
- [Gas Target Force](05A-4-Gas微解算器与速度场.md#s-967029e0f) 烟雾的blend shapes
- [Gas Damp](05A-4-Gas微解算器与速度场.md#s-314e0bffb) 削减速度，使运动更快趋于静止
- [Gas Blend Density](05A-4-Gas微解算器与速度场.md#s-20b92499e) 平滑blend的过程
- [Gas Match Field](05A-4-Gas微解算器与速度场.md#s-adc3f0e0d) 参考旧场新建空白场
- [Gas Analysis](05A-4-Gas微解算器与速度场.md#s-c2de2a77b) 计算梯度...
- [Gas Buoyancy](05A-4-Gas微解算器与速度场.md#s-e4a8acde3) 计算浮力
- [Gas Field VOP](05A-4-Gas微解算器与速度场.md#s-70e6ef9f9) VOP
- [Gas Field Wrangle](05A-4-Gas微解算器与速度场.md#s-02d3f1c46) VEX
- [Gas Calulate](05A-4-Gas微解算器与速度场.md#s-579dc83af) 依据两个场的数据进行计算。
- [Gas Linear Combination](05A-4-Gas微解算器与速度场.md#s-ef83f2bc7) 组合多个场的数据
- [Gas Fetch Fields to Embed](05A-4-Gas微解算器与速度场.md#s-9dd531783) 从其他流体对象获取场
- [Gas Velocity Scale](05A-4-Gas微解算器与速度场.md#s-107463154) 单独缩放每个体素的速度
- [Gas Axis Force](05A-4-Gas微解算器与速度场.md#s-b5c60a16d) 气体轴向力
- [Gas Curve Force](05A-4-Gas微解算器与速度场.md#s-f0207788a) 气体曲线力

---

<a name="s-4f9bc32eb"></a>

## 扰乱Disturbance

### Tips

### 重要参数解析

![重要参数解析](../../media/5ce468c58a673d.png)

- <strong>Disturbance</strong> 扰乱的强度。（下图展示的数值不一定合理，只是为了凸显出差别）
  - ![重要参数解析](../../media/0f64dc3a2d7e9b.webp)
- 用于扰乱的噪波有两种生成模式<strong>Mode</strong>:<strong>Continuous</strong>和<strong>Block-Based</strong>
  - <strong>Continuous</strong>模式会让每个体素都分配到一个随机向量.
    - ![重要参数解析](../../media/63a38e9451a6ba.png)
    - <strong>Reference Scale</strong> 扰乱的强度.
  - <strong>Block-Based</strong>模式使用分区噪波的形式(常用模式,更容易掌控).
    - ![重要参数解析](../../media/f659d8034667f2.png)
    - <strong>Base Block Size</strong> 控制分区方块的大小.
    - <strong>Roughness</strong> 粗糙度.连续的噪声层之间的振幅比。例如，值为0.5，意味着第二层的振幅是第一层的一半.较低的粗糙度值将更好地保留生成的噪声中的块状结构，而较高的粗糙度值（接近或超过1）将产生更多类似于白噪声的完全随机的混乱模式。
    - <strong>Pulse Length</strong> 噪波动画的速率.噪声模式固定的时间长度（秒）；只适用于模式设置为基于块的情况。在连续模式下，噪声模式在每一帧都会改变。
    - <strong>Max Octaves</strong> 噪波叠加的层数,层数越多,细节越多,效果越碎.在Block-Based模式下，编排的最大噪声级数。
    - <strong>Lacunarity</strong> [空缺,分形中的一种术语](https://en.wikipedia.org/wiki/Lacunarity).连续的噪声层之间的块大小的比率。例如，值为2，意味着第一层的块是第二层的两倍；第二层的块又是下一层的两倍。这个参数只适用于基于块的模式。
- <strong>Threshold Range</strong> 控制扰乱的范围,决定哪里扰乱亦或哪里不扰乱,默认是基于density（<strong>Threshold Field</strong>默认为density）的值,它会将density(0.05,0)的范围映射为0-1的扰乱强度系数,然后该系数会和整体强度<strong>Disturbance</strong>相乘得到最终的扰乱强度.在默认数值下,该参数可以如此理解:density≥0.05的区域,扰乱强度为0,也就是不扰乱;density≤0的区域,扰乱强度为0.5,也是扰乱最强.如此一来,相当于扰乱主要发生在烟雾边缘位置.
- <strong>Control</strong>类的参数可参考之前<strong>湍流Turbulence#^b63fac|其他参数</strong>的说明。

<a name="s-ab0e73bfd"></a>

### 常用流程及设置

参数面板的扰乱功能，可能并不能很好的满足我们的需求，我们可以在节点内部通过添加微解算器[Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)，实现更自由的扰乱效果，实际生产中常用到的情况有如下几种：

- 情况一:对密度大的地方进行扰乱
  1. 在[Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)之前接入[Gas Reduce](05A-4-Gas微解算器与速度场.md#s-1a1b7a064),用于计算density的最大值,如何得到并使用最大值,参考[Gas Reduce](05A-4-Gas微解算器与速度场.md#s-1a1b7a064)的节点解析;
     - ![常用流程及设置](../../media/f105e5f1e5e11a.png)
  2. 将几何电子表中的最大值拖拽到<strong>Control Range</strong>的右边界框中,并外套一层max函数,填入一个合适的左边界.
     - ![常用流程及设置](../../media/157637cbc6043c.png)
       - 紫色框为左边界,红下划线是被拖拽进来的最大值,绿下划线是max函数.因为density的最大值也有可能小于我们的左边界值嘛,这样设置就能保证永远是一个正映射,而不会出现倒映射的情况.
       - 上图中整个参数的意思就是,将density在20以上的体素,扰乱强度系数映射到(0,1).也就是说只扰乱密度大于20的体素,并且20到最大值之间有一个线性过度.
- 情况二:对烟雾边缘进行扰乱.这个实际就是默认参数,默认range范围想要实现的效果.个人生产中调调整体强度即可.
- 情况三:对速度较快的烟雾进行扰乱.参考<strong>Control</strong>选项卡部分的功能讲解.
- 情况四:对温度较高的区域进行扰乱.可以参考情况三,也可以修改<strong>Bindings</strong>选项卡下的<strong>Threshold Field</strong>为temperature,然后在<strong>Settings</strong>选项卡中进行扰乱范围的调试.

---

<a name="s-4bae01c69"></a>

## 时间缩放Time Scale

### Tips

### 重要参数解析

- <strong>Time Scale</strong> 用于缩放整个模拟的时间线，以达到升格或降格动画的效果。以下是不同<strong>Time Scale</strong>值在相同帧数范围内所生成的效果示意：
  - [![重要参数解析](../../media/02f0a76b6ae9d4.jpg)](../../media/02f0a76b6ae9d4.mp4) · [查看 MP4 · 2.3 MB](../../media/02f0a76b6ae9d4.mp4)

<a name="s-6406510c3"></a>

### case

---

<a name="s-a2b85ed7b"></a>

## 概述Pyro流程

<a name="s-6f91a60d8"></a>

### 新版流程

- Pyro模块的更新历程大致经历了四个阶段，其标准流程也一直在改变，当前最新版本H19的流程图大概如下：
  - ![新版流程](../../media/34cd564e4e4e5c.png)

---

<a name="s-fc0734d40"></a>

## 模拟类型Simulation Type

<a name="s-19267139e"></a>

### 模拟的三种类型

- [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)提供了三种模拟类型<strong>Simulation Type</strong>：<strong>Sparse</strong>、<strong>Dense</strong>、<strong>Minimal OpenCL</strong>。三者使用的体积格式不一样：Dense使用普通VDB，Sparse使用稀疏VDB，Minimal OpenCL使用NanoVDB。Dense是旧流程；Minimal OpenCL还不够成熟，无法完全胜任所有工作；Sparse是当下最完美的解决方案。

<a name="s-1b55e74e9"></a>

### Sparse和Dense的区别

- Sparse和Dense的本质区别主要体现在流程上，具体地说是resize的流程，Sparse模式比Dense模式多一步计算过程，需要多计算出一个<strong>Active Region</strong>出来。具体的流程分别是： ^dbceb1
  - 基于参考场（<strong>Reference Field</strong>，默认为density场和flame场）的范围计算出一个包围盒出来，然后基于<strong>Padding</strong>值向外扩展包围盒，这是Dense模式下的范围计算，最终模拟的数据只会在这个范围内（红框内）生成。可以看到Dense模式下，很多黑色区域（没有烟雾）实际是不需要数据的，但是这些区域依然要参与计算和存储数据，造成性能和空间的浪费。

  - 而Sparse模式在上述步骤后需要计算active的范围，它会找出有数值的体素，然后计算出一个范围，再将这个范围向外<strong>Padding</strong>，以此形成我们的<strong>Active Region</strong>，最终模拟的数据只会在这个active的范围内（除开黑色区域）生成，这样能最大限度的保证数据的有效性，虽然多了一个步骤，但是整体数据量得到了精简，也优化了后续参与计算的数据量，降低了计算量，提高了性能，同时使用的存储空间也更少。
    - ![Sparse和Dense的区别](../../media/a81801fbec9925.png)
- 对比二者流程上的区别，貌似Sparse模式能更好的帮助解算，但是试想一下：如果一个包围盒内，到处都是烟雾，烟雾差不多填充满了整个包围盒（黑色区域很少），本来数据就会在盒子的大部分区域生成，我们还有必要专门多设计一个步骤去计算出一个active范围吗？答案显然是没必要，Sparse翻译过来是稀疏，顾名思义，Sparse模式适用于烟雾稀疏的情况，实际生产中我们要学会辨别和选择。
- 还有一种说法能帮助我们理解二者的不同，在Sparse模式下，对于不是<strong>Active Region</strong>的地方，烟雾会将该区域视为真空，这个时候如果出现了另一团烟雾，那么它们互相之间是看不见对方的，除非它们的active相交在了一起，它们才能互相影响。对于Dense模式，它们是能立即看到对方的存在的。
- 由于Dense模式要考虑的区域比Sparse多，所以很多情况下它都是很慢的，但是它也不是一无是处，因为它能够使用OpenCL的加速功能。

<a name="s-80c1d97fb"></a>

### Minimal OpenCL

- Dense模式只是可以使用GPU进行加速，而最后一种模式Minimal OpenCL却能直接使用GPU进行解算，该模式最主要的特性就是快。关于它有以下几点注意事项：
  - Minimal OpenCL虽然很快，却不能胜任大场景的工作，除了功能受限（功能少）的原因，还有一个原因是：场景越复杂，性能优势就越小。在实际需要交付的生产中，我们经常要使用高子步数、高分辨率，这会导致该模式的优势越来越小，越来越小。如果强行使用它进行高精度的模拟，可能会撑爆显存，这会导致烟雾突然消失，又突然出现。
  - 另一个缺点是：它只能缓存当前帧的数据，没有蓝色时间条，如果要查看历史帧的数据，只能从头计算，当然这个问题可以通过创建缓存节点解决。
  - 另外在Minimal OpenCL模式下，模拟框的大小无法自适应，只能自定义一个静态的模拟框（系统会默认帮我们打开<strong>Size</strong>参数），且里面的数据使用的也不是稀疏场。
  - 综上所述，该模式只适合一些小范围的模拟。
  - 在使用Minimal OpenCL模式时，有时候会出现烟火源突然消失的情况，原因是在Minimal OpenCL模式下，系统会强制开启<strong>Limit Source Range</strong>的功能，如果<strong>Cycle Length</strong>的值大于<strong>Frame Range</strong>的范围长度，那么一些模拟帧将失去发射源。下图就会诱发这种情况，而且这种情况还是默认值下的情况，如果你使用的是一些节点预设，那么官方会帮你调整，但是如果你是自己搭建的流程，单独创建的[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)节点，那么就会出现这种问题。解决方式也很简单，参考官方的调整，直接修改<strong>Cycle Length</strong>为12即可。如此一来，发射源便会以12帧为一个周期，循环导入，这样便解决了上述问题。
  - ![Minimal OpenCL](../../media/fcccfbe48c3c7b.png)

<a name="s-e3e770386"></a>

### Sparse和Minimal OpenCL

- Sparse和Minimal OpenCL在解算上也有很大的区别，我们不能期望从Minimal OpenCL切换到Sparse后，还能获得一样的效果。
  - ![Sparse和Minimal OpenCL](../../media/0cad69e2ce1724.webp)

---

<a name="s-8d4da1a41"></a>

## 模拟范围的计算方式Resize

### Tips

- 模拟范围（解算框、包围盒）的计算方式和模拟类型有很大的关系，但是大体步骤还是差不多的，详细解释请参考<strong>模拟类型Simulation Type#^dbceb1</strong>。

### 重要参数解析

![重要参数解析](../../media/6deb831c0b598a.png)

- <strong>Padding</strong> 向外延展的距离值,大场景模拟可能需要提高该值,小范围模拟可能需要降低该值。
- <strong>Reference Field</strong> 参考场，用于在计算解算范围时参考所用。
- <strong>Extra Field</strong> 将自定义的场指定进来，同去匹配解算框的大小。默认情况下，烟雾求解器会自动调整density、temperature、divergence、active、vel、collisionvel、flame的大小，但是自定义的场不会，可以通过在此处指定自定义场来调整其大小。
- <strong>Resize in Full Tiles</strong> 启用后，场的体素大小将以16的增量更改，这样稍微更有效，但生成的场的大小将大于必要的范围。Sparse模式下默认启用，切换到Dense模式后可自由开关。
- <strong>Extrapolate Velocity Into New Tiles</strong> 启用此参数后，新激活的区域将继承其附近活动区域的速度。下图展示了可能的混合效果（<strong>Falloff=0</strong> <strong>Blendwidth</strong>=35）。
  - ![重要参数解析](../../media/afd3a8d7b4a96a.png)
- <strong>Expand by Velocity</strong> 启用后，active场的范围将考虑体积的运动（就是考虑速度），这将导致自适应扩展（Padding） 在流体以更快的速度流出时 更大。 如果禁用此功能，则active场会在所有方向上均匀扩展。

### Case

<a name="s-9f38c28cc"></a>

#### Case01：火焰被平切

- 实际生产中常常会遇到如下这种情况,火焰外围被整整齐齐的切掉某部分:
  - ![Case01：火焰被平切](../../media/6ee76a6c3644cb.png)
- 导致这种情况的原因:
  1. 稀疏场在计算烟火时,只会在actice场的范围内生成数据(active场的范围可通过激活[Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf)节点<strong>Guides/Visualization</strong>选项卡下的<strong>Active Region</strong>来可视化).
  2. 而active场的范围计算,参考的是density/flame场的范围(默认)以及<strong>Padding</strong>的大小(对应的参数在[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)节点的<strong>Advanced/Resizing</strong>选项卡下:<strong>Reference Fields</strong>和<strong>Padding</strong>).
     - ![Case01：火焰被平切](../../media/5de79db7ba27f2.png)
  3. 然而大多数情况下,temperature场总是跑的比density/flame场快,从而导致temperature场的范围天生就比它们二者大,也就导致了active场的范围小于temperature场,从而就形成了这种temperature场被裁切的现象.在DOP中可视化temperature场就能看到这种裁切现象.可视化按钮同样在[Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf)节点<strong>Guides/Visualization</strong>选项卡下.
     - ![Case01：火焰被平切](../../media/027fe41f7e8ca3.png)
  4. 而[Pyro Bake Volume](05A-5-Pyro源、栅格化与后处理.md#s-a0fe04087)的<strong>Fire</strong>默认使用的是体积源就是temperature场,所以最终火焰的显示就也被切掉了一块.
     - ![Case01：火焰被平切](../../media/c7846d0b018474.png)
- 了解了整个流程及原理,我们有如下几种方式处理这种问题,接下来分析一下各自的优劣:
  - 方式一:不使用temperature场作为火焰源体积,改为使用flame或者density.但是这样做存在两个问题:第一,temperature场还是被裁切的,只不过我们看不见了;第二,火焰整体体积会小一圈,因为flame/density场的范围没temperature大嘛.
    - ![Case01：火焰被平切](../../media/7ef1eef1777bab.png)
  - 方式二:不修改火焰的场源,但是使用density/flame作为mask遮罩.遮罩激活按钮在<strong>Fire</strong>选下卡下,遮罩源在<strong>Bindings</strong>下指定.产生的问题如方式一.
    - ![Case01：火焰被平切](../../media/a50919aed36e1c.png)
  - 方式三:通过调高<strong>Padding</strong>值向外延展,从而扩大active场的范围.产生的额外问题:Padding是整体向外延展的,这会导致计算范围变大,从而导致过多无效的计算.而且延展多少这个度无法把握,可能刚开始的时候,temperature场和density/flame场范围差别不大,这时候只需要一个较小的padding值,而到后面,temperature场和density/flame场范围就差得比较大了,这时候就需要一个比较大的值.
    - ![Case01：火焰被平切](../../media/f2bd921932aa52.png)
  - 方式四:将active场范围的计算参考修改为范围最大的场temperature(只添加也可以),从根本上解决active场范围过小的问题.如此一来,整个场的计算都是自适应的,也不需要我们思考应该延展(padding)多少.此法应为最优解.
    - ![Case01：火焰被平切](../../media/c145bd7bb46d42.png)
    - ![Case01：火焰被平切](../../media/578516d7251c8c.png)
    - ![Case01：火焰被平切](../../media/4b1c98f7f01d87.png)

---

<a name="s-735b1a91a"></a>

## 消散Dissipation

### Tips

- 消散只驱动烟雾场,不能控制火焰场.
- 基础原理和[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)的消散差别不大，功能更简洁了。

### 重要参数解析

![重要参数解析](../../media/2c0400bd60d890.png)

- <strong>Dissipation</strong>用于控制烟雾的消散，默认值0.1代表烟雾每秒消散10%，修改为1会导致烟雾很快消失。
- <strong>Clamp Below</strong>能够帮我们钳制(裁切)掉density值过低(低于这个阈值)的体素，避免一些density很低，甚至可能看不见的体素一直存在，占用更多内存，同时还弄的active非常大。
- <strong>Control</strong>参数能够让我们自定义某些范围的消散快慢，好比温度高的地方消散慢，温度低的地方消散快(这也是其默认参数的功能)。其内部原理就是使用fit和ramp，对temperature的值进行重映射，重映射的结果（一般为0-1），会作为一个系数或指数和<strong>Dissipation</strong>的强度值进行运算，从而达到增强或减弱消散强度的效果。

---

<a name="s-a96ef1620"></a>

## 温度和浮力Temperature&Buoyancy

### Tips

- 就像现实中一样，当气体温度很高时，它就会向上运动。我们能看到烟雾往上升，火焰往上升，爆炸也向上运动，都是温度的作用。当然也有相反的情况，干冰在常温中散发的烟雾会往下沉降，但这也和温度有关（温度过低）。在houdini中，温度也是驱动烟火爆炸运动的主要因素，只不过它不是直接驱动，而是温度场先驱动浮力，浮力改变了速度场，最后速度场再驱动密度场，最终导致烟火运动。
  - ![Tips](../../media/e8eb34333cc2fe.png)
  - 在这个过程中，速度场还会回过头来驱动温度场运动。
    - ![Tips](../../media/a4d44b929e3e2a.png)

### 重要参数解析

<a name="s-0a9062a9c"></a>

#### Temperature

![Temperature](../../media/f453ca83653e76.png)

- <strong>Diffusion</strong> 用于模糊temperature场，其内部是使用微解算器[Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f)来实现的。具体表现为：<strong>Diffusion</strong>越高，温度过度越平滑，扩散的越远。 ^88affa
  - ![Temperature](../../media/5d173f302dea3b.gif)
- <strong>Cooling Rate</strong> 温度冷却的速率，值越高，温度变为0的速度越快，烟雾上升的就不会很高了。

<a name="s-c6baa1ade"></a>

#### Buoyancy

![Buoyancy](../../media/94130e0e32ab85.png)

- <strong>Buoyancy Scale</strong> 浮力的强度，值越大，烟雾上升的越快。浮力的计算是结合上述两类温度，以及重力的大小方向去计算的。
- <strong>Ambient Temp(K)</strong> <strong>Reference Temp(K)</strong> 环境温度和参考温度。这两个温度的计算方式不是看它们的大小，而是看它们差的倍数，30的<strong>Ambient Temp(K)</strong><strong>环境温度、300的</strong><strong>Reference Temp(K)</strong><strong>和300的</strong><strong>Ambient Temp(K)</strong><strong>环境温度、3000的</strong><strong>Reference Temp(K)</strong>，对烟雾的影响效果是一样的。大多数情况下我们不会去调节，如果觉得烟雾上升的太快，可以试着降低\*\*Reference Temp(K)\*\*参考温度，温度相差的倍数变小，浮力也会变小，这样烟雾就不会上升的那么快了。
- <strong>Gravity Acceleration</strong> 重力加速度，重力越大，浮力越强。
- <strong>Gravity Direction</strong> 重力方向，浮力方向（对于较热气体而言）总是与重力方向相反。想要快速控制烟雾的方向，就可以在这里调节。

---

<a name="s-7d0339414"></a>

## 渲染烟雾Render Smoke

<a name="s-18fa61fd9"></a>

### 视口中的渲染

- [Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)自带的观察功能<strong>Look</strong>选项卡,集成了部分着色调试的功能,但是不够完整,我们可以选择将其缓存导出,并使用更专业的节点[Pyro Bake Volume](05A-5-Pyro源、栅格化与后处理.md#s-a0fe04087)来调试.

<a name="s-4e6cca9cf"></a>

### 材质

<a name="s-c0c9d2af6"></a>

#### KramaCPU

- KarmaCPU支持旧材质系统,渲染烟雾使用[Pyro Shader](../节点与术语速查.md#p-3bdbfeb08e).还有老旧的材质节点\[Pyro Shader-Classic\]（额外提供了ramp和noise功能）/<strong>Billowy Smoke</strong>/\[Wispy Smoke\]（后两者已删）.

<a name="s-2548c52ac"></a>

#### KramaXPU

- 想要使用KarmaXPU渲染烟雾,必须使用能支持XPU的材质[XPU Pyro Preview](../节点与术语速查.md#p-c94f564564).

<a name="s-4ef5b2a26"></a>

### 渲染器

<a name="s-91e48376d"></a>

#### Krama

---

<a name="s-8e21c6491"></a>

## 湍流Turbulence

### Tips

### 重要参数解析

![重要参数解析](../../media/c5df6aa9e18c6c.png)

- <strong>Turbulence</strong> 控制湍流的整体强度。
- <strong>Swirl Size</strong> 控制噪波的频率,FQ=1/<strong>Swirl Size</strong>。
- <strong>Roughness</strong> 粗糙度是每层噪波的强度的乘数，值越大，将会产生更多细碎的噪波。
- <strong>Pulse Length</strong> 控制噪波变化的速度,值越大,变化速度越慢。
- <strong>Max Octaves</strong> 控制了噪波的层数，多层噪波叠加在一起能获得更好的效果。
  - ![重要参数解析](../../media/9387307ab8a2d1.png)
- <strong>Seed</strong> 并不是噪波的种子,而是控制噪波的偏移。
- 湍流作用的范围是由<strong>Threshold Range</strong>的阈值决定的,只有temperature大于这个阈值的体素才会受到湍流的影响。 ^3e2366
  - SOP中的[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)和DOP中的[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)都有Turbulence的功能,并且在它们的参数面板上，都有关于阈值的设置（下图左SOP右DOP）。但是官方在这些地方的设计有一些小问题,这些位置的阈值不单单是一个值,而是变成了一个range(一个范围)，变成了两个值，然而实际这个range只有左端的参数值能产生作用，调节右端的值对结果没有任何影响；进入节点内部观察，也可以看到右端值没有被任何地方引用；而且官方文档对该参数的解释是：Turbulence is applied wherever value of the Influence Field exceeds this threshold(只要影响场的值超过此阈值,就会应用湍流)。所以这里应该是官方人员在封装时的一些小BUG；考虑到这两个封装节点的底层是[Gas Turbulence](05A-4-Gas微解算器与速度场.md#s-5d78735f3)；所以这里的阈值理应只需要一个值。也就是说：我们只需要调节红框内的值即可。
    - ![重要参数解析](../../media/e069cd46dce533.png) ![重要参数解析](../../media/786e8d2dbeabae.png)
  - 下图是不同阈值下，烟雾形态的变化，因为低温烟雾（低于阈值）不会受到湍流影响，所以大部分的湍流集中在源头的位置，因为这里的温度最高。
  - ![重要参数解析](../../media/c26526d46ec744.gif)
  - 将温度场作为阈值场时，可能会存在一个问题，就是当我们不导入温度场时，所有体素的温度只能为0，若此时我们想要使用湍流功能，不论我们给多高的强度，湍流都不会生效，原因就是这里的阈值默认为0.01，想要其生效，我们只需要修改阈值为一个负值，湍流就能作用在所有区域了。
- <strong>Control</strong>类参数能够让我们自定义某些范围的湍流强度。其内部原理就是使用fit和ramp，对density的值进行重映射，重映射的结果（一般为0-1）会作为一个系数或指数和湍流的强度值进行运算，从而达到增强或减弱湍流强度的效果。 ^b63fac

---

<a name="s-24f0e59f8"></a>

## 烟火源Pyro Sourcing

<a name="s-730247ca1"></a>

### 生成烟火源

- 几何模型不能直接作为烟火源进入DOP解算，我们需要经历两个关键步骤将其变成符合解算要求的对象：
  1. 使用[Pyro Source](05A-5-Pyro源、栅格化与后处理.md#s-1177d14e5)将模型变为点云，并在点上创建一些关键属性：density、temperature、burn等。
  2. 使用[Volume Rasterize Attributes](05A-5-Pyro源、栅格化与后处理.md#s-e741ab072)将点云栅格化为体积。
- 使用[Volume Rasterize Attributes](05A-5-Pyro源、栅格化与后处理.md#s-e741ab072)转化体积是最方便的，它将很多常用功能都封装在了节点内部，只保留了一个输入口，操作上更便捷。如果有其他需求，也可以使用Volume Rasterize\*类的其它节点，像[Volume Rasterize Particles](../节点与术语速查.md#p-4d2c1276e2)、<strong>Volume Rasterize Point</strong>等等。

<a name="p-ca1090603a"></a>

<a name="s-fa344ff0f"></a>

### 从源头出发添加细节

- 在带有关键属性的体积正式进入DOP解算前，我们可以对体积、点以及模型上的属性做噪波、动画等处理，这可以帮助我们从源头的位置给烟火增添细节。主要方式有三种:
  1. 对发射几何体做一些变形动画.(红框)
  2. 对点属性<em>f@density</em>、<em>v@v</em>和<em>f@temperature</em>做一些噪波动画的处理.噪波化<em>v@v</em>可以有效的解决蘑菇头的问题.(蓝框)
  3. 在体积上生成噪波动画,使用体积噪波专用节点[Volume Noise Fog](../节点与术语速查.md#p-789840525e).(绿框)
     - ![从源头出发添加细节](../../media/022b2be6963f3b.png)

---

<a name="s-daec4286d"></a>

## 烟火的模拟Pyro Solver

参数详见 [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)，对比 [旧烟火对比新烟火](05A-3-烟雾混合、自建场与细节控制.md#s-52dbfd253)。

---

<a name="s-b67645326"></a>

## 碰撞Collisions

### Tips

- 在Pyro中进行的所有模拟都是基于体积的，也包括碰撞体。内部会自动帮我们把不是体积的碰撞体转化为体积，但是不要总是期望系统帮我们完成这项工作，手动转化碰撞几何为体积更可取。
- 碰撞体接入[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)的第二个端口。
- 转化体积可以使用[VDB from Polygons](../节点与术语速查.md#p-8e125708f6)，也可以选择更专业的节点[Collision Source](05-1-动力学输入、数据与求解顺序.md#s-d076dacf8)。

### 重要参数解析

![重要参数解析](../../media/86ff8f23cdff80.png)

- <strong>Collision Type</strong> 碰撞体的类型，一般默认即可。
- <strong>Collision Voxel Size</strong> 碰撞体导入进来后还可以重新采样一次体素尺寸。
- <strong>Collision Offset</strong>
- <strong>Velocity Scale</strong>
- <strong>Use Deforming Geometry</strong> 是否使用变形几何体。

### Case

<a name="s-4899cb73a"></a>

#### Case1：如何导入带动画的碰撞体，并正确的产生碰撞以及扰乱。

- 问题的产生：导入静态碰撞体时，我们只需要导入由[Collision Source](05-1-动力学输入、数据与求解顺序.md#s-d076dacf8)第二输出端口生成的SDF。但是在导入带动画的碰撞体时，如果仅导入SDF，只能得到正确的碰撞，无法让碰撞体正确的扰乱烟雾。
- 错误的结果：
  - ![Case1：如何导入带动画的碰撞体，并正确的产生碰撞以及扰乱。](../../media/189679386ae441.gif)
- 解决该问题的方式：导入SDF的同时，将几何体上的速度也一起导入进去。[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)节点内部会自动识别这两个关键信息，速度v用来扰乱烟雾，SDF用来碰撞。
- 最简单做法：将[Collision Source](05-1-动力学输入、数据与求解顺序.md#s-d076dacf8)的两个端口的输出结果merge起来再输入，左端是带速度V属性的几何体（点也OK），右端是SDF。
- 纠正后正确的结果：
  - ![Case1：如何导入带动画的碰撞体，并正确的产生碰撞以及扰乱。](../../media/7aefc826292bd2.webp)

---

<a name="s-0bee1a6df"></a>

## 缩放速度场体素尺寸Velocity Voxel Scale

### Tips

- H19.5版本，[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)更新了一个新的参数功能<strong>Velocity Voxel Scale</strong>，这个参数旨在单独缩放速度场vel的体素尺寸，来加快模拟速度。
- 连带着还有speed场、pressure场、active场等等的体素尺寸也被一起缩放了。density场、temperature场等等没有被缩放。
- 对于较低分辨率的模拟，我们可以使用更大值，这将模拟得更快，但从运动中产生的细节将变少。
- 这个值在DOP内链接到了[Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf)的内部参数上。

### 重要参数解析

![重要参数解析](../../media/49667eee6f7400.png)

- 最终vel场的的体素尺寸 = <strong>Velocity Voxel Scale</strong> × <strong>Voxel Size</strong>。因此此参数值越大，vel场的体素尺寸越大，分辨率越低，模拟的更快。
- 不要一味的拉高这个值，不仅因为细节会减少，还因为超过一定阈值后，再高的值也无法带来更多的速度优化。
  - ![重要参数解析](../../media/1f0bf147d08de8.png)
- 在部分模拟中，拉高<strong>Velocity Voxel Scale</strong>的值，带来的细节减少可能不会那么明显，但是可以大幅缩减模拟的时间。使用多大的值应根据实际情况而定，在细节能接受的范围内，应尽量使用高一点的值。
  - ![重要参数解析](../../media/4156918c436875.png)
  - ![重要参数解析](../../media/d77788145c6aaa.webp)

---

<a name="s-f037f72cf"></a>

## 速度和子步数Velocity&Substeps

### Tips

- 老生常谈的问题，当模拟中拥有更高的速度时，就需要更高的子步数。
- 关于子步数有一点非常让人头疼，就是改变子步数，对结果的影响是很大的，而在生产的交付环节，我们通常需要一个很高的子步数去解算高精度的结果，但在平常的调试中，我们为了速度又不能使用那么高的子步数，所以这是一个很难平衡的点，我们只能尽量去保证调试过程中的子步数足够接近交付时的值。

### 重要参数解析

- 增加子步数的两种方式：
  1. 直接增加全局子步数<strong>Global Substeps</strong>。这样做很简单，但会强制所有体素都重复计算一样的遍数，不论是高速还是低速烟雾，增加了一些不必要的计算。
     - ![重要参数解析](../../media/964f42a317b2ff.png)
  2. 给子步数设置一个最大最小（<strong>Min Substeps</strong>、<strong>Max Substeps</strong>）的范围，结合烟雾运动的快慢，来适配合适的子步数。
     - ![重要参数解析](../../media/15a7b8ccc799e9.png)
     - 对这三个参数的解释： 在面对高速移动的烟雾时，经常会出现很严重的颗粒现象，这时我们会考虑提高子步数来提高解算精度，但是我们又不希望采用很高的子步数，我只是希望高子步数能充分利用到高速烟雾身上，因为这样可以提高性能（避免每一处都以高子步数来计算），节省模拟时间，这就是<strong>CFL Condition</strong>发挥作用的地方。当<strong>Max Substeps</strong>大于1时，<strong>CFL Condition</strong>负责控制哪些地方什么时候使用多少的子步数。假设<strong>CFL Condition</strong>=5的状态下，意味着：只有当烟雾被驱动后，在一个时间步长内移动超过了5个体素时，才会进行下一次的子步数计算，如果移动没有超过5个体素，或者计算次数达到了最大子步数<strong>Max Substeps</strong>，才不会继续进行计算。<strong>CFL Condition</strong>越高，意味着需要通过的体素越多，也就是需要更高的速度。我这里的理解为：将<strong>CFL Condition</strong>看作为一个速度阈值，只对速度高的烟雾使用更多的子步数。通常最终出效果时使用<strong>Max Substeps</strong>=4，<strong>CFL Condition</strong>=10的设置，当然<strong>CFL Condition</strong>应根据体素大小适当调整，<strong>Voxel Size</strong>越小<strong>CFL Condition</strong>就需要越大。
       - ![重要参数解析](../../media/fd5aaaf1b067c0.webp)

### Case

- 一般遇到以下几种情况，就代表子步数不够了，需要增加：
  - 情况一：烟雾被推的太快，出现下图这样的小圆点，小颗粒，断层。
    - ![Case](../../media/d0d66c5d1cb527.png)
  - 情况二：当你给了一个很高的速度源，但只得到了不那么快的烟雾，速度没有达到预期。

---

<a name="s-84d7a2c83"></a>

## 限制碰撞体和发射源可存在的帧范围Limit Collision&Source Range

### Tips

- <strong>Collision</strong>选项卡和<strong>Sourcing</strong>选下卡下,都有一个名为<strong>Limit</strong> <strong>\*</strong> <strong>Range</strong>的功能,该功能用于控制碰撞体和发射源可以在哪些帧被导入动力学网络.

### 重要参数解析

![重要参数解析](../../media/7b618adbc6a645.png)
![重要参数解析](../../media/b55a63b5b7d3ad.png)

- 两个选项卡下的功能参数一样,<strong>Range Type</strong>有两种模式(如上两图所示),不同模式参数也有些不同.
  - <strong>Static Frame</strong> 静态帧.提取输入对象的某一帧,并作为永恒输入.至于提取哪一帧由<strong>Frame</strong>指定.
  - <strong>Frame Range</strong> 帧范围.提取输入对象的某段帧(其它帧以空白填充)作为输入.提取哪一段帧范围由<strong>Frame Range</strong>的范围决定.
- <strong>Cycle Length</strong> 循环帧的长度,多少帧循环一次.
- 第一种模式没啥好说的.第二种模式配合循环会有很多变化,为了说清楚具体原理,先抛开循环功能,解释一下 <strong>Frame Range</strong>所指定的范围 的具体含义:截取输入对象的哪段帧范围.但是需要注意,并不是说我们截取哪段就输入哪段,而是提取某一段,并将这一段之外的所有帧以空白填充.好比在1-240帧的时间线上,让<strong>Frame Range</strong>=5-10,意味着只保留输入对象5-10帧的数据,删除5-10帧以外的其它所有数据,然后将所有帧拼在一起输入进DOP网络.如此一来,1-5帧为空白,5-10帧为输入对象5-10帧的数据,10-240为空白.
- 接下来再说循环,循环的意思就是以<strong>Cycle Length</strong>指定的长度为一个周期,从开始帧开始,不断循环播放输入对象的数据,且每次循环都以输入对象的第一帧开始.
  - 举个例子:<strong>Frame Range</strong>=3-6,<strong>Cycle Length</strong>=10,输入DOP后,在DOP中结果应为:1-2帧空白,3-6帧正常显示输入对象3-6帧的数据,7-10帧空白;11-12帧空白,13-16帧正常显示输入对象3-6帧的数据,17-20帧空白...如此循环下去.
  - 再举个例子:<strong>Frame Range</strong>=4-6,<strong>Cycle Length</strong>=5,输入DOP后,在DOP中结果应为:1-3帧空白,4-5帧正常显示输入对象4-5帧的数据;6-8帧空白,9-10帧正常显示输入对象4-5帧的数据...如此循环下去.在这个例子中,尽管我们提取的是输入对象4-6帧的数据,但是在DOP中却永远无法看到输入对象第6帧的数据,因为我们的循环每次到第5帧就结束了,下一次循环又要重头再来.
  - 测试文件[限制碰撞体和发射源可存在的帧范围Limit Collision&Source Range · 工程 1 (.hip)](../../media/05A-1-限制碰撞体与发射源帧范围-01.hip)
- 综合上面的解释,提出一个问题:如果不想DOP中出现空白,应当注意哪些地方?答案:我们只需要保证两点就行.
  1. <strong>Frame Range</strong>的下限必须为1,也就是提取的帧范围必须从第一帧开始.因为每次循环都是从第一帧开始播放的.
  2. <strong>Cycle Length</strong>必须小于等于<strong>Frame Range</strong>的长度.因为在一个循环周期内,一旦<strong>Frame Range</strong>范围内的动画提前结束了,后续就会用空白补上.

### Case

---

<a name="s-6a90fa0e3"></a>

## 风力Wind

### Tips

### 重要参数解析

![重要参数解析](../../media/4ac394708cd3d1.png)

- <strong>Wind</strong>提供风向力。解算器内部在多个[Gas Advect Field](../节点与术语速查.md#p-fc98cdb750)节点上都引用了<strong>Wind</strong>这里的参数。
- 还有一些方式也能提供风力的功能,例如:
  - [Smoke Object Sparse](05A-5-Pyro源、栅格化与后处理.md#s-b9948b1cf)的<strong>Field</strong>选项卡下有一个<strong>Wind Tunnel Direrction</strong>参数能够提供风力。
  - 微解算器[Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25)。

返回主章　[Pyro烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
