[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Pyro 源、栅格化与后处理

[Pyro Bake Volume](#s-a0fe04087) · [Pyro Burst Source](#s-9c9721253) · [Pyro Post Process](#s-88ff45d0f) · [Pyro Solver Sparse](#s-3bb56bde6) · [Pyro Source](#s-1177d14e5) · [Pyro Source Spread](#s-171ba551a) · [Smoke Object Sparse](#s-b9948b1cf) · [Volume Rasterize Attributes](#s-e741ab072) · [Volume Source](#s-ed8b04d06) · [PYRO-LY](#s-864aa5316) · [Pyro Scatter from Burst](#s-d9b8b4924)

本专题附 3 个工程或缓存文件。[按内容查找文件](../工程与缓存索引.md#s-eff962cd4)

<a name="s-a0fe04087"></a>

## Pyro Bake Volume

<a name="s-4cf1b54b0"></a>

### Tips

- [Pyro Bake Volume](#s-a0fe04087)链接了一个材质Pyro_Shader(CPU),所有参数都关联到了它身上,我们可以在视口中调试,最后直接使用该材质进行渲染.
- [Pyro Bake Volume](#s-a0fe04087)还提供了一键创建材质/一键创建灯光/一键创建USD流程等功能,且一键生成的材质均包含两个:用于CPU的Pyro_Shader,和用于XPU的XPU_Pyro_Preview_Shader.二者参数大都一样.

---

<a name="s-9c9721253"></a>

## Pyro Burst Source

### Tips

- <strong>当Burst Type</strong>设置为<strong>Explosion</strong>或<strong>Muzzle Flash</strong>时,该节点接收输入点,用于定义爆炸中心源的位置,同时点上的属性可用于控制该节点的参数.
- 爆炸是由复制的点簇或我们称之为爆发组件的簇组成的。每个爆发组件代表Pyro模拟的源属性。对于每个组件，可以选择以下源属性之一，从而创建相应的点属性。
  - ![Tips](../../media/e24dfd3725ad99.svg)
  - Density, 表示为灰色.
  - Temperature, 表示为蓝色.
  - Divergence, 表示为橙色.
  - Burn, 表示为黄色.
  - Color, 由你自定义.
  - Alpha, 表示为紫色.
- 该节点的输出将是爆发组件的混合，每个组件负责获取其自己指定的属性。这些属性应该使用[Volume Rasterize Attributes](#s-e741ab072)光栅化到体积中，此后它们就可以被导入到pyro中模拟。<strong>Source Attribute</strong>(默认为<em>Source_name</em>)是在点上创建的，以确保每个组件只对自己的属性进行光栅化。例如，对于来自燃烧组件的点，温度属性将设置为0，因此在温度栅格化期间使用这些燃烧点将降低最终源体积中的值。
- 速度(v)属性是一个特殊的例外。默认情况下，v应为每个点的源属性，在光栅化速度场时应该使用所有点。如果您希望只有一个爆发组件有助于速度光栅化，可以在快速设置菜单中使用Cull Velocity。
- 可以用一个节点生成多个爆发组件。默认情况下，所有爆发组件都将具有相同的属性，这些属性由节点的参数设置(如“初始大小”、“方向”等)。若要为每个爆发组件改变这些属性，请选择菜单中相应参数旁边的<strong>Set Varying</strong>选项。这将在为每个爆发组件使用不同的随机值。默认情况下，这些生成的随机数用<strong>Point Number</strong>作为种子,若要改为使用自定义的整数属性，请将<strong>Randomization By</strong>设置为<strong>Seed Attribute</strong>,这将确保随机化属性对于输入点保持不变，即使输入点被洗牌或从输入中移除，只要种子属性的值保持不变。
- 还可以使用属性手动覆盖参数值。例如，如果输入几何图形具有<em>点属性</em>@pscale，则可以使用它的值来代替全局的<strong>InitialSize</strong>,这能使你精细地控制每次爆发的大小。为此，还必须将相应参数旁边的菜单设置为<strong>Use Attribute</strong>。
- 下表列出了可由点属性控制的参数。
  - ![Tips](../../media/4957aa49d106ac.png)
- 具有与爆发组件名称相对应属性的点将作为源值的乘数,这提供了对每个突发的源值的精细控制。值为0的源属性不会创建相应的爆发分量。例如，可以在某些选定的点上将密度属性设置为0，则这些突发就不会产生密度分量。
  - ![Tips](../../media/216d28fd690f27.png)
- 爆炸类型
  1. 单体爆炸：
     - 单突发方法使用一个单一的输入点来产生一个突发。这可以用于单一的火球或较小的爆炸。
       ![Tips](../../media/cd9e35603e3ab2.svg)
     - 多点爆破方法使用多个输入点产生多次爆破(推荐3-4点)。输入点应该分散在相对较近的距离内，它们的<strong>startframe</strong>值也应该相差几帧，以防止所有的爆发同时触发。
       - 与单次爆炸相比，这种方法可以创建更有趣的爆炸形状。
         ![Tips](../../media/6adfa610b3d0fa.svg)
  2. 连续爆炸：
     - 连续多次爆破方法采用多个点簇来表示每次爆破。每个簇应包含3-4个点，与多重突发方法相同。集群内各点的<strong>startframe</strong>属性值应该非常接近，只有几个帧差，而每个集群的平均<strong>startframe</strong>值可以随爆炸时间而变化。在这种情况下，您可能希望将每次爆炸作为一个单独的Pyro模拟运行。
       ![Tips](../../media/b19e6227d949a8.svg)

<a name="s-34b6cec30"></a>

### 重要参数解析

额...大部分参数比较简单,随便拉动拉动,看看[官方文档参数](https://www.sidefx.com/docs/houdini/nodes/sop/pyroburstsource.html#parameters)应该能懂.

<a name="s-9254c4bba"></a>

### Case

---

<a name="s-88ff45d0f"></a>

## Pyro Post Process

### Tips

### 重要参数解析

- <strong>Concert to VDB</strong> 转化为VDB体积。
- <strong>Use 16bit Float</strong> 使用16位浮点数。
- <strong>Cull Volumes</strong> 启用后，会使用<strong>Cull Mask Volume</strong>指定的场（默认为density）作为mask，剔除不必要的场数据（默认为vel），有助于精简数据，同时也保留了必要区域的信息。
- <strong>Resample Volumes</strong> 启用后，会对填写入的场（默认为vel）的体素尺寸重采样，重采样的尺寸=原尺寸 X <strong>Voxel Size Scale</strong>。也是用来精简数据的。
- <strong>Flame Density</strong> 以此参数值来缩放flame，并用density来做最大值。这对于无烟区域是必须的，不然渲染器可能会跳过。要获得真正的零alpha通道，可以将烟雾密度设置为0。
- <strong>Vector VDBs</strong> 指定哪些场需要转化为矢量场。从volume转为VDB不会自动合并矢量场的分量，需要额外多加一个节点[VDB Vector From Scalar](../节点与术语速查.md#p-76afa29c06)用来合并，此功能的实现就是在内部使用了该节点。

---

<a name="s-3bb56bde6"></a>

## Pyro Solver Sparse

### Tips

### 重要参数解析

- <strong>Simulation</strong>选项卡： ^788d39
  - <strong>Calculate Speed Field</strong> 计算并生成速度标量场，如果不是导出需要或者其它必需场景，可以考虑去勾优化模拟，然后仅在需要使用speed的地方，通过手动计算的方式来生成speed的临时数据。
  - <strong>Time Scale</strong> 用于缩放整个模拟的时间线，以达到升格或降格动画的效果。以下是在相同帧数范围内不同<strong>Time Scale</strong>值所生成的效果示意：
    - ![重要参数解析](../../media/061d7ae6c4b33f.png)
  - <strong>Viscosity</strong> 黏度，值越高，越粘稠。以下是表现效果：
    - ![重要参数解析](../../media/857d21d2854797.png)
  - <strong>Advection-Reflection</strong>可以极大地帮助保留涡旋。它通过将模拟中损失的能量重新注入回来，从而生成更好的涡流效果。
    - <strong>Disabled</strong>关闭平流反射。对于涉及divergence场的模拟（例如爆炸），这是最安全的选择。
    - <strong>Single-Project</strong>使用一种廉价的反射方法，不会给模拟增加太多开销。
    - <strong>Double-Project</strong>表现出最佳的涡流保存质量。但是，此方法会使子步骤的数量加倍，并且比<strong>Single-Project</strong>性能消耗更大。
    - [![重要参数解析](../../media/f53ee47539a3b9.jpg)](../../media/f53ee47539a3b9.mp4) · [查看 MP4 · 2.0 MB](../../media/f53ee47539a3b9.mp4)
  - <strong>Reflection Amount</strong> 反射量。接近1的值能更好地保留能量，涡流形态也会更好，但可能导致不稳定。
    - <strong>Single-Project</strong>：
      - [![重要参数解析](../../media/c331ac3b445149.jpg)](../../media/c331ac3b445149.mp4) · [查看 MP4 · 2.3 MB](../../media/c331ac3b445149.mp4)
    - <strong>Double-Project</strong>：
      - [![重要参数解析](../../media/ccf73ead452aae.jpg)](../../media/ccf73ead452aae.mp4) · [查看 MP4 · 2.5 MB](../../media/ccf73ead452aae.mp4)
  - <strong>Temperature Diffusion</strong> 用于模糊temperature场，其内部是使用微解算器[Gas Blur](05A-4-Gas微解算器与速度场.md#s-e0a9ac84f)来实现的。具体表现为：温度越高，温度扩散的越远。 ^88affa
  - ![重要参数解析](../../media/5d173f302dea3b.gif)
  - <strong>Cooling Rate</strong>温度冷却的速率，值越高，温度变为0的速度越快，烟雾上升的就不会很高了。
  - <strong>Ambient Temp(K)</strong><strong>环境温度和</strong><strong>Reference Temp(K)</strong><strong>参考温度。这两个温度的计算方式不是看它们的大小，而是看它们差的倍数，30的</strong><strong>Ambient Temp(K)</strong><strong>环境温度、300的</strong><strong>Reference Temp(K)</strong> 和 300的<strong>Ambient Temp(K)</strong><strong>环境温度、3000的</strong><strong>Reference Temp(K)</strong>，对烟雾的影响效果是一样的。大多数情况下我们不会去调节，如果觉得烟雾上升的太快，可以试着降低\*\*Reference Temp(K)\*\*参考温度，温度相差的倍数变小，浮力也会变小，这样烟雾就不会上升的那么快了。
  - <strong>Buoyancy Scale</strong> 浮力的强度，值越大，烟雾上升的越快。浮力的计算是结合上述两类温度，以及重力的大小方向去计算的。
  - <strong>Gravity Acceleration</strong>重力加速度，重力越大，浮力越强。
  - <strong>Gravity Direction</strong>重力方向，浮力方向（对于较热气体而言）总是与重力方向相反。想要快速控制烟雾的方向，就可以在这里调节。
- <strong>Flames</strong>选项卡：（控制火焰场）
  - <strong>Flame Lifespan</strong>火焰寿命，默认值为2，意为：用光一个数值为1的flame field需要2秒。因此我们一般在SOP中设置burn场时，会确保它的值在0-1之间，如此能更好的把控火焰的持续时间。
  - 剩下的三个下拉子菜单，分别控制基于flame场生成的烟雾，温度和膨胀。操作原理类似于[Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)，基于定义的范围（<strong>Flame Range</strong>）生成相应的烟雾，温度和膨胀。
- <strong>Shape</strong>选项卡：（五项控制外形的参数，均可单独激活并控制强度，且均配备一个详细控制的选项卡）
  - <strong>Dissipation</strong>用于控制烟火的消散,默认值0.1代表烟雾每秒消散10%,修改为1会导致烟雾立马消失. ^7d878e
    - <strong>Clamp Below</strong>能够帮我们钳制(裁切)掉density值过低(低于这个阈值)的体素,避免一些density很低,甚至可能看不见的体素一直存在,占用我们的内存,同时还弄的active非常的大.
    - <strong>Control Settings</strong>选项卡能够让我们自定义某些范围的消散快慢,好比温度高的地方消散快,温度低的地方消散慢(这也是其默认参数的功能).
  - <strong>Shredding</strong>,主要用于给火焰增加紊乱效果.其底层并没有使用[Gas Shred](05A-4-Gas微解算器与速度场.md#s-fc18960d3)微解算器,而是使用的一个[Gas Disturb](05A-4-Gas微解算器与速度场.md#s-c22fdc35a)微解算器.只不过区别于<strong>Disturbance</strong>,<strong>Shredding</strong>参考flame场来生成扰乱,但是二者最终都是影响的vel场.需要注意:旧版的Pyro还是使用的[Gas Shred](05A-4-Gas微解算器与速度场.md#s-fc18960d3).
  - <strong>Wind</strong>,提供风向力.其内部在多个[Gas Advect Field](../节点与术语速查.md#p-fc98cdb750)节点上都引用了<strong>Wind</strong>这里的参数. ^6c9e6e
    - 还有方式也能提供风向的功能,例如:
      - [Smoke Object Sparse](#s-b9948b1cf)的<strong>Field</strong>选项卡下有一个<strong>Wind Tunnel Direrction</strong>参数能够提供风力;
      - 微解算器[Gas Wind](05A-4-Gas微解算器与速度场.md#s-7d988bb25).
- <strong>Advanced</strong>选项卡：
  - ...
  - <strong>Advection</strong>选项卡下,<strong>Advection Scheme</strong>的三种模式：
    - <strong>Semi-Lagrangian</strong>速度最快
    - <strong>BFECC</strong>效果最好，但计算最慢
    - <strong>Modified MacCormack</strong>折中方案

---

<a name="s-1177d14e5"></a>

## Pyro Source

### Tips

- 将几何体转化为点,并预置好一些重要的点属性(<em>@density</em>/<em>@temperature</em>/<em>@pscale</em>等等)

### 重要参数解析

- <strong>Particle Separation</strong>粒子间距.顾名思义就是设置粒子之间的距离,值越小,点分布的越多,粒子密度就越大,同时这个值也会决定\*@pscale\*的大小.当点被转化为体素时,越多的点代表越多的体素,其能表达的烟雾轮廓就越接近原始几何体.当然这个值过于小也会加重计算负担.
- <strong>Particle Scale</strong>粒子比例,<em>@pscale</em>=<strong>Particle Scale</strong> × <strong>Particle Separation</strong>.

---

<a name="s-171ba551a"></a>

## Pyro Source Spread

### Tips

- 旧系统中的燃烧系统并没有被完全移除,而是被搬到了SOP中,集成在这个节点中.现在这个过程是可选的,而且比以前快多了.
- 整个节点的运作逻辑如下:
  - ![Tips](../../media/9f965964565558.png)
  - fuel和temperature接触,达到点火温度ignition temperature后就会发生燃烧.同时colling rate使得温度不断消失,diffusion则不断模糊温度的值(能使其不断扩散).burn是当前燃烧正在发生的区域,total burn是燃烧存在过的区域.
- 需要自定义温度temperature属性,这将决定燃烧从哪些区域开始;燃料fuel可以选择性自定义,这将决定燃烧蔓延到哪些区域.
- 默认参数<strong>Cooling Rate</strong>(冷却速率)太高和<strong>Search Radius</strong>(搜寻半径)太低以及<strong>Ignition Temperature</strong>(点火温度)太高可能是导致默认参数下效果不佳的原因.

### 重要参数解析

- 所有参数的演示文件:
  - [Pyro Source Spread · 工程 1 (.hip)](../../media/05A-5-Pyro-Source-Spread-01.hip)
- <strong>Temperature Change</strong>:
  - ![重要参数解析](../../media/e661f016bf7e2a.png)
  - <strong>Colling Rate</strong> 冷却速率,决定温度消失的快慢.
  - <strong>Rate</strong> 扩散率,决定温度扩散的快慢.请注意，更大的数字将触发更多的迭代，因此变得更慢。
  - <strong>Search Radius</strong> 搜寻半径,温度在扩散时的搜寻范围.
  - <strong>Max Neighbors</strong> 最大邻居数,搜寻时的最大查找数.
- <strong>Fuel</strong>
  - ![重要参数解析](../../media/f781227efd7cee.png)
  - <strong>Initial Fuel</strong> 传入fuel属性将添加此值。该值也将根据<strong>Injection Noise</strong>进行缩放。
  - <strong>Injection Rate</strong> 这个值将决定有多少的燃料被新注入.
  - <strong>Postburn Rate</strong> 个人理解:控制燃烧后的燃料的保留量.这个值会和noise相乘.
  - <strong>Maximum</strong> fuel属性将不允许超过此值。这避免了在没有燃烧的地方失控喷射。
- <strong>Combustion</strong>
  - ![重要参数解析](../../media/5e7324f46d7615.png)
  - <strong>Ignition Temperature</strong> 点火温度,任何温度超过这个值的点都会燃烧它的燃料。
  - <strong>Ignition Frame Attribute</strong> 如果一个点有这个属性，并且这个属性的值小于当前帧，那么它就会燃烧。这对于点点燃时的静态关键帧很有用。
  - <strong>Ignitie Attribute</strong> 如果一个点具有此属性，并且它不为零，则该点将燃烧。这对于通过自定义规则动态点燃点很有用。这可以在嵌入式SOP网络中完成，或者通过在输入中激活此属性并将其添加到动画属性列表中来完成。
  - <strong>Burn Rate</strong> 燃烧的点将在四分之一秒内消耗这么多燃料。如果没有足够的燃料，它们将产生按比例减少的燃烧量。如果太多，下一帧将留下燃料。
  - <strong>Temperature Output</strong> 每燃烧一单位燃料，该点的温度将增加该量。
  - <strong>Burn Output</strong> burn属性是燃烧的燃料与如果此时有无限燃料的话可以燃烧多少燃料的比率。burn属性还通过此参数进行缩放。
- <strong>Animation</strong>
  - ![重要参数解析](../../media/8301cf1bbd9f62.png)
  - <strong>Animated Attributes</strong> 将输入中的每一帧复制到已求解点的点属性集。
  - <strong>Attribute to Match</strong> 如何将动画输入点对应到当前求解的点。
  - <strong>Location Attribute</strong> 用于噪声计算的其余属性。使用此功能可避免当物体在空间中移动时注入的燃料噪声游动。
- <strong>Simulation</strong>
  - ![重要参数解析](../../media/3787ce3c96d8f0.png)
  - <strong>Substeps</strong> 为每帧执行多少个子步骤。将此与[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)的子步速率相匹配可以使两者同步运行。
  - <strong>Allow Caching To Disk</strong> 当内存缓存已满时是否将模拟数据保存到临时磁盘文件。这通常比重新计算数据慢。

### Case

---

<a name="s-b9948b1cf"></a>

## Smoke Object Sparse

### Tips

### 重要参数解析

- <strong>Enable Sparse Sloving</strong> 启用Sparse模式进行模拟，该参数需配合[Pyro Solver Sparse](#s-3bb56bde6)节点<strong>Advanced/Sparsity</strong>选项卡下相同的参数<strong>Enable Sparse Sloving</strong>，一起勾选才能生效；都去勾，意为者使用dense模式进行模拟。
- <strong>Velocity Voxel Scale</strong> 值越大，速度场的体素越大，分辨率越低，模拟会越快，但精度会缺失，细节会减少。
- <strong>Max Size</strong> 控制解算边界，虽然Sparse Solver会自动计算边界范围，但是有些不在镜头范围内的模拟也会消耗性能，这时候我们就可以采取认为干预的方式，控制解算范围，这样<strong>Active Region</strong>就会被限制在这个范围内。
- <strong>Creation</strong>选项卡下，参数<strong>Solve on Creation Frame</strong>，勾选后可以在第1帧就生成烟雾。

---

<a name="s-e741ab072"></a>

## Volume Rasterize Attributes

### Tips

- 从点属性上采样并栅格化体积.内部是[Volume Rasterize Particles](../节点与术语速查.md#p-4d2c1276e2)节点.

### 重要参数解析

- <strong>Voxel Size</strong>决定体素的大小,同时也决定了整个体积的分辨率/清晰度.值越小,体素越多,烟雾越清晰.建议这个值设置为[Pyro Source](#s-1177d14e5)参数<strong>Particle Separation</strong>的两倍.
- <strong>Particle Scale</strong>粒子比例,这里的粒子比例是对[Pyro Source](#s-1177d14e5)所决定的<em>f@pscale</em>属性进行再一步的缩放,其结果会决定一个最终的体积比例(Volume Scale)
  .Volume Scale = <strong>Particle Scale(\*\*Pyro Source\*\*)</strong> × <strong>Particle Scale(\*\*Volume Rasterize Attributes\*\*)</strong>.需要注意的是:提高<strong>Particle Scale</strong>,体积会相应的膨胀,需要的体素就会越多.两个地方的<strong>Particle Scale</strong>相乘的结果尽量不要小于体素的大小(值越小,体素越少,但体素下降到一个固定值就不会再首次参数的干扰了).
- 结合实际情况,一般有烟雾的地方才会有温度速度这些物理量,然而在houdini中,我们在设置这三者(density/temperature/v)时,通常是单独设置的,density一个噪波动画,temperature又有一个另外的噪波动画,这样一来就导致他们之间没有了联系,都只是在各自生成并各自变化,这种情况只有到了解算器里才会得到缓解(因为解算器会解算它们之间的相互影响).所以我们想着能不能在进入解算器之前,就让他们产生一定的联系,让温度速度这些属性值只出现在会产生烟雾的地方(density有值的地方).这个就是下拉菜单<strong>Coverage</strong>的作用.这里的想法是使用某个属性(一般默认为density)作为遮罩,然后采用加权平均/累加/平滑衰减等这些算法来生成合理的属性值.同时这部分参数也提供了平滑参数值的功能. ^9e9265
  - <strong>Coverage Attribute</strong> 决定覆盖范围(遮罩)的属性,如果Coverage Attribute不存在,则假定每个粒子的覆盖率为1.
  - <strong>Coverage Scale</strong> 整体缩放遮罩值.
  - <strong>Normalize by Clamped Coverage</strong> 基于覆盖范围生成平滑衰减.需要注意:对于<strong>Attribute Rules</strong>指定的属性将不再受到该参数影响.
  - <strong>Attributes</strong>单独指定某些属性采用特殊的处理手段.
    - <strong>Weighted Average</strong> 采样值是被采样粒子属性值的加权平均值(应该是采用的点云查找的手段).权重来自两方面:<strong>Coverage Attribute</strong>/采样粒子与体素的距离.
    - <strong>Covered Average</strong> 与<strong>Weighted Average</strong>相同,但粒子影响之外的区域被衰减,产生平滑衰减.
    - <strong>Accumulated</strong> 累加同一体素内所有重叠粒子的属性值.
    - <strong>Stochastic</strong> 体素值是从单个（伪随机选择的）重叠粒子推导出来的.
  - 总结一下这部分功能的用法:[Volume Rasterize Attributes · 工程 1 (.hip)](../../media/05A-5-Volume-Rasterize-Attributes-01.hip)
    - 不使用该功能的状态,不填入<strong>Coverage Attribute</strong>.(青色:原始\*@density<em>值,蓝色:被功能后的</em>@density<em>值;红色:原始</em>@temperature<em>值,紫色:被功能后的</em>@temperature\*值)
      - ![重要参数解析](../../media/22f74c5001e9fd.png)
      - ![重要参数解析](../../media/c90e23122f3c27.png)
    - 默认参数下的设置就已经很有用了,默认设置的意思是:使用\*@density<em>作为遮罩,决定其它属性值(</em>@temperature\*/<em>@v</em>)能够有值的范围,简单的说就是:没有\*@density<em>的地方,</em>@temperature\*/<em>@v</em>这些都只能为0.但是需要注意,<strong>Coverage Attribute</strong>指定的属性会默认被平滑一次.(紫色被裁切掉一部分,蓝色被平滑)
      - ![重要参数解析](../../media/5c04415b28eb38.png)
      - ![重要参数解析](../../media/96a152a745e0ce.png)
    - 勾选<strong>Normalize by Clamped Coverage</strong>后,被遮罩裁切的那部分值会被平滑衰减(紫色被裁切的那部分继续被平滑).但是这种平滑会对所有属性生效.如果只想对部分属性执行这种平滑效果,则需要使用<strong>Attribute Rules</strong>的功能去单独指定.
      - ![重要参数解析](../../media/f87e1cb152aac1.png)
      - ![重要参数解析](../../media/69f7028a32148d.png)
    - 添加一条自定义规则,如下设置:就是对<em>f@temperature</em>单独使用平滑衰减功能.当然如此设置和上面结果是一样的,因为这个例子中除了<em>f@density</em>属性就只有<em>f@temperature</em>属性了,
      - ![重要参数解析](../../media/bfeccbb888ff31.png)
      - ![重要参数解析](../../media/24624a6b470d53.png)
    - 如果除开<em>f@density</em>后还有多个(两个以上)会受影响的属性,而你又想单独定制每个属性是否需要平滑衰减算法时,就可以像下面这样设置(对<em>f@temperature</em>使用平滑算法,而<em>v@v</em>仅执行裁切)
      - ![重要参数解析](../../media/a302b0004f7ba8.png)
- 该节点还提供了运动模糊的计算<strong>Velocity Blur</strong>.
  - Shutter运动模糊的程度.
  - Shutter Offset向前模糊还是向后模糊.
  - Blur Samples用于计算运动模糊的样本数,样本越多越精确,但给电脑带来的负担也越大.
- <strong>Source Attribute</strong>用于隔离场的采样范围,只有当点的<em>s@source_name</em>属性与对应的场名称一样时,点的属性值才会被该场所考虑. 设立该功能的原因是:待转化为体积场的属性(<em>@density</em>/<em>@temperature</em>...)可能来自不同的点,当这些点合并到一起时,merge会自动帮我们补全点之间各自缺少的属性,而当我用这些点去生成体积时,就会生成一些不必要的体积出来.解决方式有两个:第一个就是使用<strong>Source Attribute</strong>功能;第二个方法则是分开生成体积,然后再合并到一起.[Volume Rasterize Attributes · 工程 2 (.hip)](../../media/05A-5-Volume-Rasterize-Attributes-02.hip)
- <strong>Visible Volumes</strong> 自定义可视化哪些场.

---

<a name="s-ed8b04d06"></a>

## Volume Source

### Tips

- 用作烟雾的发射源

### 重要参数解析

- <strong>Field to Match</strong>的作用：有时我们会在DOP中创建一些自定义的场，而这个自定义场的大小一般需要和我们的烟雾大小相匹配，该参数的功能就是指定一个匹配的对象，默认为density，意思就是新建场会自动匹配density场的大小。
- <strong>Enlarge Fields to Contain Sources</strong>应尽量勾选,勾选后,每个场会预先放大并自动匹配其源场的范围,这样做可以避免解算开始几帧各个场无法正确覆盖发射源的问题,特别是针对发射源远离原点的情况,和高速移动的发射源情况.
- <strong>Volumes</strong>选项卡下，关于如何导入场的参数<strong>Operation</strong>的解析：
  - <strong>Copy</strong> 使用<strong>Source Volume</strong>的值覆盖<strong>Target Field</strong>的值。
  - <strong>Add</strong> 将<strong>Source Volume</strong>的值加到<strong>Target Field</strong>中。
  - <strong>Subtract</strong> 用<strong>Target Field</strong>的值减去<strong>Source Volume</strong>的值，默认会启用<strong>Avoid Negatives</strong>来防止复制。
  - <strong>Multiply</strong> 相乘。
  - <strong>Divide</strong> <strong>Target Field</strong>的值除以<strong>Source Volume</strong>的值。
  - <strong>Maximum</strong> 取二者较大的，如果是向量，可以勾选<strong>Use Vector Length</strong>以通过模长比较大小。
  - <strong>Minimum</strong> 取二者较小的。
  - <strong>Pull</strong> <strong>Target Field</strong>的值会被推向趋近于<strong>Source Volume</strong>的值，比它大就会减小，比它小就会变大；变化的快慢依据<strong>Acceleration Strength</strong>（加速强度）, <strong>Deceleration Strength</strong>（减速强度）和<strong>Direction Strength</strong>（仅针对向量场生效）的值。
  - <strong>Blend</strong> 基于<strong>Weight</strong>权重混合二者的值。
  - <strong>None</strong> <strong>Target Field</strong>保持不变。

---

<a name="s-864aa5316"></a>

## PYRO-LY

![PYRO-LY](../../media/86c6a0601183b7.png)

---

<a name="s-fa7e124e1"></a>

#### pyro 烟火系统概述及 dop 下的操作流程(17 分钟)

- SOP Pyrosolver 是由 Pyro solver(sparse) 封装而成的
- Pyro solver(sparse) 是由 Smoke solver 封装而成的
- Smoke solver 是由 Multisolver 封装而成的

- [Pyro Source的功能](05B-5-Vellum属性表与课程笔记.md#p-cc55e58e0a) <a name="p-64b1dd4dcf"></a>
  - 转换为点
    - Surface Scatter
      可继承属性
    - Keep Input
      可继承属性
    - Volume Scatter
      不继承属性
      与<strong>point from volume</strong>一样不会继承@Cd@density…
  - 根据Particle Separation自动添加 @pscale
  - Particle Scale 控制每个点@pscale缩放
  - 可添加其他属性（density, temperature…）
    如果属性本就存在则使用原有value[^n337-1]如果属性不存在则使用default value[^n337-2]
- Volume Rasterize Attributes的功能
  - 从点属性创建Volume
  - Particle Scale 控制每个点@pscale缩放
<a name="p-aecc7f5366"></a>

- Volume Source
  用于将场导入smoke object，再放入Pyro solver(sparse)进行解算
  - 由于Pyro solver(sparse)可识别的场都有固定名称，因此应根据需要进行匹配 <a name="p-3ca69284bd"></a>

    > 💡Pyro solver(sparse) 可识别的场有：

    > - density
    > - temperature
    > - vel
    > - flame
    > - divergence
    > - Cd
    > - Alpha
    > - speed
    > - pressure
    - Source volume
    - Target fiield
  - Temperature[^n337-9] <a name="p-42b5a9a9b1"></a>
    - Ambient Temp(K)[^n337-3] : 温度场@Temperature=0所对应的现实温度，封装默认设置也代表环境温度
    - Reference Temp(K)[^n337-4] : 温度场@Temperature=1所对应的现实温度
    - Buoyancy Scale：浮力的倍增，就像gravity一样

    > - 两者差值才可以计算出@temperature与现实温度的映射关系，从而计算膨胀后的密度@density
    >   - @temperature value转换为开尔文温度公式
    >     @temperature的开尔文温度=Ambient Temp (K) +
    >     @temperature\* abs(Reference Temp (K) - Ambient Temp (K))
    >   - [关于@temperature转换为force](12-3-动态云分层与批量模拟.md#p-cca5735c16)
    >   - pyro solver并没有引用gravity，而是使用Gas buoyancy创建力，因此gravity和scale一样仅仅是力的一个倍乘，与gravity force的区别是
    >     - scale:上升和下降都会加快，也就是升的更高，降的更低
    >     - gravity force:上升和下降都会受到重力影响，也就是升和降都会变低
    > - 热气上升[^n337-5]：给定一个环境温度`Ta`、温度  `T` 、浮力升力 `scale` 和浮力方向`B`
    >   up force= [^n337-6]`scale * (T-Ta) * B * Gravity`[^n337-7]
    > - 冷气下沉：这是热气上升的根本原因，down force=密度@density差距\*重力gravity[^n337-8]，由此推导出up force，因此gravity起到加速作用
    > - [buoyancy升力和temperature有关，如果没有temperature域，这个选项没效果](https://www.bilibili.com/read/cv15445499/)
    > - pyro中如果没有temperature，那么density就没有升降，也就是density的密度与环境是相同的，只有temperature升高才会引起density的密度变低从而升高
    > - [@temperature的冷却总是趋向于0](#p-fc9345e727)
    > - houdini中density的升降完全由temperature决定

- Smoke object （sparse）
  - Guides
    检查各种场的状态
  - Fields
    create Flame Field：当有火焰必须打开，否则会产生错误结果

<a name="s-5a3411130"></a>

#### 188/9 pyro 烟火系统 SOP Solver 详解(22 分钟)

[Pyro Solver --- 火焰求解器 (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/pyrosolver.html)

- <strong>setup</strong>
  simulation type
  - sparse
    稀疏模式下的非活动区域被视为烟雾可以自由进入的真空。因此，如果有两股烟雾相互吹拂，它们将完全不可见，直到它们足够接近以使其不相交的活动区域合并。
  - dense
    在域内的所有位置执行完整的全局求解。在前面的例子中，有两口烟，他们会立即意识到对方的存在。
  - minimal opencl

    > 1. 您可以对此节点的 <strong>Center</strong> 参数进行动画处理，以移动模拟容器。例如，当您模拟移动的手电筒的火焰时，这对于跟踪其世界空间运动非常有用。
    > 2. 在<strong>“编辑</strong>”菜单中打开“<strong>回放期间的实时参数显示</strong>”，以确保在仿真过程中调整参数时求解器界面会更新。

    这对于非常快速的原型设计非常有用，并允许在运行仿真期间对参数进行交互式操作，从而可以快速反馈参数对仿真的影响。

    求解器的某些功能被关闭，以确保所有仿真数据都可以保留在视频内存中，从而避免在仅打开<strong>“使用 OpenCL</strong>”时所需的昂贵副本，这带来了以下限制：
    - <strong>边界框</strong>不再动态调整大小，只能设定一个恒定值
    - 在sourcing中启用了<strong>Limit source range</strong>（需要手动修改范围）
    - <strong>模拟缓存</strong>已禁用。这意味着您无法拖拽时间线来查看保存的结果。
    - 不支持<strong>平流反射</strong>。
    - 只能执行密集模拟。
    - 求解器不会根据 <strong>CFL 条件</strong>动态地进行子步长。
  - Advection-reflection
    平流反射尝试将因压力投射而损失的能量注入到模拟中。启用此选项可能会在流动中表现出更好的涡流保持性。
    [在Houdini的Pyro Solver中，Advection-Reflection是一个选项，它可以影响模拟的结果。在Reddit上，有一些用户讨论了这个问题](https://www.reddit.com/r/Houdini/comments/tmdz7k/when_to_use_advectionreflection/)<sup>[1](https://www.reddit.com/r/Houdini/comments/tmdz7k/when_to_use_advectionreflection/)</sup>[。他们发现，将Advection-Reflection设置为Single-Project或Double-Project会使烟雾看起来更加蓬松。然而，如果他们想要更多的烟雾，他们会增加更多的密度源。如果他们想要烟雾看起来更蓬松，他们会使用disturbance microsolvers。如果他们想要烟雾看起来更旋涡/扩散慢，他们会使用gas vortex confinement microsolver。他们发现，他们很难找到一个场景，他们会使用Advection-Reflection来解决问题，尤其是因为它需要更长的时间来解决。所以，你可以根据你的需求和模拟的特性来决定是否使用Advection-Reflection。](https://www.reddit.com/r/Houdini/comments/tmdz7k/when_to_use_advectionreflection/)<sup>[1](https://www.reddit.com/r/Houdini/comments/tmdz7k/when_to_use_advectionreflection/)</sup>
- Bounds
  - resizing
    强制边界框比模拟区域大一些，确保移动的烟雾不会在时间步长内超过边界框
- Collision <a name="p-44ed830754"></a>
  - collision type
    - collision geometry
      碰撞将使用输入中名为collison的SDF(volume或 VDB均可) 。速度使用最近点的的属性@v。可以合并[Collision Source SOP](https://www.sidefx.com/docs/houdini/nodes/sop/collisionsource.html "Creates geometry and VDB volumes for use with DOPs collisions.")的两个output来满足此选择
    - SDF + Volume Velocity

      > 可以提供最快、最干净的碰撞设置

      碰撞将使用输入中名为collison的SDF(volume或 VDB均可) 。速度将使用输入中名为v的volume或 VDB。
- Sourcing

  operation一下按照温度=1作为source举例
  - copy：温度始终=1
  - add：温度持续升高
  - subtract：温度始终=0
  - multiply：温度始终=0
  - divide：温度始终=0
  - maximum：温度始终=1
  - minimum：温度始终=0
  - average：温度始终&lt;1
  - pull：温度始终&lt;1，但&gt;average
  - blend：需要另一个来混合
  - none：温度始终=0
- Field
  - Field Guides[^n337-10] 显示时红色为大，紫色为小（infra-red）
    此处只能观察field为正的情况
    [dopio](12-3-动态云分层与批量模拟.md#p-7946f0bf4a)可以用于观察value为负的情况
  - density
    - dissipation
      - dissipation消散速度
        使烟雾随着时间的推移而消失。低值会导致烟雾消失得更慢。例如，值为 0.1 表示每 24 秒将有 10% 的烟雾消失，而值为 1 将使所有烟雾立即消失。
      - Clamp below:
        低于此阈值直接将@density降为 0。并且Active Region不再追踪此处的@density值
      - use control field
        启用后，消散dissipation将按指定的field进行缩放
        - [Control Range](#p-33589192c1)
          根据指定的最小值和最大值重新映射（规范化）field值。用于缩放的输出始终在 0 到 1 的范围内
          例如，如果消散设置为 0.1，控制field为温度，最小值和最大值分别为 2 和 5，则当温度值为 5 或更高时，消散值为 0.1，而温度值为 2 或小于 2 的区域，将线性变为完全没有消散
<a name="p-0c77927c86"></a>

          使用“Remap control Field”可更改缩放值在最小值和最大值之间的变化方式
    - emit from flame
      从火焰发射烟雾
  - Temperature <a name="p-fc9345e727"></a>
    - Diffusion：温度蔓延
      小的火焰 diffusion 会大一些，例如蜡烛
    - Cooling Rate：<strong>温度趋于0的速率（无论正负温度）</strong>
    - Emit from Flame
      火焰也会产生额外的温度，这样会让温度增加，上升的更快更高
- Shape
  - Shape Guides
  - Buoyancy

    [参阅 Temperature［^n337-9］](#p-42b5a9a9b1)
  - Wind
  - Disturbance:扰动，类似于打散，不改变整体运动和形状的情况下，增加高频细节

    > 💡[以下理解为蒙版 mask，左侧为 0 右侧为 1，优先换成对应的 01 映射](#p-0c77927c86) <a name="p-33589192c1"></a>
    - threshold field:density
    - threshold range:
    - use control field
      - control field:speed
      - control range
        - remap control field
  - turbulence:改变流体的形态
    - default：temperature
    - default2：speed
  - shreding:破碎、碎裂效果，也是不改变整体运动和形状的情况下，增加高频细节
    - default：flame
  - Flame Expansion:打开的情况下，后台自动添加@divergence[^n337-11]=Expansion Rate

    > 也可以手动创建@divergence更加灵活
    - 默认使用flame进行映射，也就是@flame越大@divergence越大[^n337-12]
  - viscosiy：粘稠效果
- Look

  > 💡仅影响视口显示，不会影响数据
  - Smoke
    - Smoke Color:白色代表使用本身的颜色
    - Shadow Color:黑色透明，白色为阴影
  - fire
  - Assign material
  - Bindings
    Smoke Volume⬅density
    Diffuse Volume⬅Cd\*
    Fire Intensity Volume⬅flame
    Fire Color Volume⬅flame
- Output
  - Exprot Fields
    可以选择输出那些Field
  - Post Process
    - convert to VDB转换为VDB <a name="p-5852407029"></a>
      - 零域将作为非活动区域被丢弃
      - 矢量volume（如 vel.x、vel.y 和 vel.z）将合并到单个矢量VDB中
<a name="p-6911d9375e"></a>

        <strong>相当于Convert VDB与VDB Vector from Scalar组合</strong>
    - Use 16bit Float
      将卷标记为使用 16 位浮点值。这需要完整 32 位值的一半内存，但处理速度可能较慢。Houdini 卷在内存和磁盘上将是 16 位的。VDB 在保存到磁盘时只有 16 位。
    - Cull Volume
      启用后，指定 VDB 的活动区域将限制为<strong>Cull Mask Volume</strong>的活动区域。这有助于减少primitives的内存占用，同时将volume values保留在所需区域。
    - Resample Volumes
      - 要重新采样的Volume的名称。然后，名称与此模式匹配的Volume将按Voxel Size Scale重新采样。Voxel Size Scale=2 将使体素大小增加一倍，因此分辨率减半，总体素减为八分之一
      - 这是一个以空格分隔的卷名称列表，可以包含通配符。请注意，带有后缀（例如 .x 或 .y）的卷将在有和没有后缀的情况下匹配。这样，此参数中的 vel 将与名为 vel.x 的卷匹配。
  - Bindings
    - Vector VDBs
      要转换为矢量体积的 VDB 的名称。与 foo.x、foo.y 和 foo.z 匹配的所有卷都将合并到单个 3 元组 VDB 中。如果名称与此列表匹配，它们也将被标记为矢量类型，因此它们将进行转换。这确保了速度矢量变换，但避免了颜色变换。这是一个以空格分隔的列表，可以包含通配符。
    - Cull Mask Volume
      此Volume指定要保留的活动区域，以外的区域视为非活动区域

> pyrolook节点

> 仅仅可视化，主要是为了生成体积 scatter，方便Karma材质调用

<a name="s-233909040"></a>

#### <del>190 pyro 烟火之基于 karma 的 aces 流程烟火渲染(23 分钟)</del>

<a name="s-c595fdc0d"></a>

#### pyro 烟火之彩色烟雾技巧及 karma xpu 染(25 分钟)

> 因为有温度，所以有向上浮力
> 表面上：导致@density从一个voxel移动到另一个voxel，@Cd从一个voxel移动到另一个voxel
> 本质上：voxel没有移动，甚至说@density和@Cd也没有动，只不过是每个voxel里的数据发生了变化，所以看起来像是移动了
> 💡而只要每个voxel里的@Cd value始终都是恒定的，那么每个voxel里的数据就不会变化

- pyro source中添加@color和@Alpha属性
- volume rasterize attribute加入@Cd @Alpha
- pyro solver中引入@Cd和@Alpha

  > 此时会在fields选项卡中自动勾选color

> 西瓜作为容器使用内部碰撞，sparse和dense模式没有问题，minimal opencl是有问题的
> 再minimal opencl模式下，需要反转collision SDF的value

> 当使用容器的@Cd作为烟雾的颜色时需要volumerasterize attribute之后再合并
> 因为两者的空间不同，如果pyro source之后就合并，那么所有属性都会自动补全造成数据污染 <a name="p-6f72e38bdc"></a>

```mermaid
flowchart TB
model --> | 分离出底部|blast -->| density/termperature/|pyrosource[pyro source] --> volumerasterizeattribute[volume rasterize attribute]  --> merge --> pyrosolver[pyro solver]
model --> pointfromvolume --> attribtransfer --> pyrosource2[pyro source] --> | Cd/Alpha|volumerasterizeattribute2[volume rasterize attribute]  --> | 须在此之后再合并|merge
model -.-> scatter -.-> | Cd |attribtransfer
```

![pyro 烟火之彩色烟雾技巧及 karma xpu 染(25 分钟)](../../media/f80a6a5422bb68.png)
彩色烟雾

<a name="s-03e2fe102"></a>

#### pyro 烟火之拉丝烟雾制作技 5(18 分钟)

- 使用模型@speed强化@v的对比，决定@density的value，并混合颜色

  ```c
  float newsp = pow(@speed,2)*2;
  @v *=newsp;
  @density *=(newsp+0.1);
  float mix = fit(newsp,0,2,0,1);
  @cd = lerp(v@newcd,@cd,mix);
  ```
- 拉丝烟雾一般都会打开viscosity
- 在材质中通过映射density变成一缕一缕的形状

<a name="s-6269d47c0"></a>

#### pyro 烟火之蔓延燃烧 fire dancer(16 分钟)

> 初始燃烧的蘑菇云是因为压力大 <a name="p-9282cc9358"></a>

使用pyro source spread-mask-scatter-pyro source作为点燃源，

- pyro source spread
  - Injection Rate=0
  - 通过提高Cooling Rate降低Temperature Output来寻找平衡[^n337-13]
  - 通过wrangle减去人物脚底的temperature
- scatter之后添加point velocity
  - <strong>initialization设为keepincoming</strong> <a name="p-cebc2c864f"></a>
  - add velocity{0,2,0}
  - add curl noise
- 添加人物对火焰造成的vel影响
  - 利用人物法线@N创建attribute VDB，在solver内部使用volume source引入为vel
  - 也可以创建attribute VDB后，[与之前的volumerasterize attribute进行Merge](#p-6f72e38bdc)

<a name="s-20dce9c03"></a>

#### pyro 烟火之粒子线条驱动(16 分钟)

<a name="s-a093f338c"></a>

#### 驱动点

利用pyro的@vel，通过[POP Advect by Volumes](05-3-POP解算、体积平流与粒子属性.md#s-3316108a8)驱动pop粒子，并传递颜色

> 🍎Attribute from Volume获取体素的value，传递到geo的某个属性上
> 对于矢量属性，获取体素v@value前需要先合并

[参阅 相当于Convert VDB与VDB Vector from Scalar组合](#p-6911d9375e)

- 将pyro的@Cd value传递到pop的@Cd属性上
- 将pyro的@density value传递到pop的@mask属性上
- 使用wrangle去掉pyro的@Cd范围以外的点

  ```c
  if(@mask<0.1)
  removepoint(0,@ptnum);
  ```

![驱动点](../../media/c8b80586308e17.png)
pyro 烟火粒子驱动

<a name="s-e3b32cf50"></a>

#### 驱动线条

[参阅 动力学输入、数据与求解顺序 · 相关步骤](05-1-动力学输入、数据与求解顺序.md#p-8b9287d07b)

<a name="s-dd09f6c69"></a>

#### 基于烟雾生成点

基于density生成点

```c
@denssity;
if(@density>0.01)
addpoint(0.@P);
```

<a name="s-a9975d47b"></a>

#### pyro 烟火之流体的驱动及应用案例(13 分钟)

<a name="s-cd3f3098b"></a>

#### pyro 烟火之预设及爆炸(29 分钟)

<a name="s-4d8788106"></a>

#### Pyro Burst Source

根据input的点（无Input则默认一个point），创建拖尾扩散的points，并添加属性（density | temperature | …）

- guide display-quick setup
  一键创建
- Burst Shape
  自定义爆炸形状
  - shape
    自定义整体形态
    - burst type
      Explosion爆炸| Muzzle Flash枪火 | Shockwave冲击波 | Blast Rings
  - Trailing
    自定义原始particle形状+拖尾形态
- Burst animation
  控制爆炸动画
- Burst Components
  添加属性（density | temperature | …）

![Pyro Burst Source](../../media/b5cbcc79d0e0ff.png)
Pyro Burst Source

<a name="s-83f66fd8a"></a>

#### pyro trail

pyrotrailpath + pyrotrailsource

- pyrotrailpath
  生成引导线
- pyrotrailsource
  根据引导线生成属性点，并添加属性（density | temperature | …）

![pyro trail](../../media/09f5c302a430bf.png)
pyro trail

<a name="s-0759c5ccd"></a>

#### Ballistic Path

<a name="s-9e3f86fa2"></a>

#### sparktrail

模拟火花

![sparktrail](../../media/66e8eb480ea1e1.png)
aerial_explosion

[^n337-1]: Surface Scatter和Keep Input才有可能继承属性

[^n337-2]: point from volume类型 一定不存在属性 一定使用default value

[^n337-3]: Temperature corresponding to value of 0 in the temperature field (in Kelvin). This represents the ambient temperature of the environment.

[^n337-4]: Temperature corresponding to value of 1 in the temperature field (in Kelvin). The temperature range is used to calculate strength of the buoyancy force.

[^n337-5]: 热胀冷缩，所以气体膨胀后密度降低

[^n337-6]: 是根据down force推导出来的,根据公式一下任何一个成立都没有浮力 温度差为0 || gravity为0 || scale为0

[^n337-7]: 是根据down force推导出来的,根据公式一下任何一个成立都没有浮力 温度差为0 || gravity为0 || scale为0

[^n337-8]: 热气膨胀导致@density比环境的density小,与热气上升原理一致，由于@density的变化是由于T和Ta决定的，因此可以推导出浮力公式 the force= scale \* (T-Ta) \* B \*gravity

[^n337-9]: In general, value of T in the temperature field 就等于 Ambient Temp (K) + T \* abs(Reference Temp (K) - Ambient Temp (K))

[^n337-10]: No Guide Density Temperature Flame Velocity Speed Divergence Pressure Collision Voxel Size Bounding Box Active Region

[^n337-11]: 此处是所有激活区域都会添加@divergence，且=Expansion Rate

[^n337-12]: 可以使用Remap Flame Range重新映射

[^n337-13]: 燃烧一会儿后自动熄灭

---

<a name="s-d9b8b4924"></a>

## Pyro Scatter from Burst

[Pyro Scatter from Burst --- 来自 Burst 的 Pyro Scatter (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/pyroscatterfromburst.html)

在输入点周围生成适合火焰轨迹和粒子模拟的点云

- Single Input Point  单输入点
- Color by Start Frame按起始帧着色
- Simulated Particles  模拟粒子
- Simulated Trails  模拟轨迹
- Simulated Debris  模拟碎片
- Simulated Sparks  模拟火花
- Ballistic Sparks  弹道火花

---

此节点是专为使用 pyro 工具集而定制的特殊 Point Replicate 节点。它为每个输入点生成一个点云。如果未提供输入，则会在原点处创建一个点。散射点可用于生成烟火轨迹路径，或用作粒子模拟的基础，可用于火花或实例化碎片。

> 要从分散点创建烟火轨迹路径，您需要在此节点之后使用弹道路径。但是，Pyro Trail Path 节点是一个更高级别的工具，它包含此节点，同时为您提供一组更完整的跟踪生成控件。

> 使用“快速设置”（Quick Setup） 菜单生成粒子模拟设置，该设置可以为轨迹提供比“弹道路径”（Ballistic Path） 节点更好的碰撞选项。

<a name="s-5872f293d"></a>

#### 散点类型

该节点允许在输入点周围生成球形的点，速度从该点指向外。这是大多数爆炸所需要的，因为在最常见的情况下，痕迹和火花从爆炸中心射出，可能向各个方向射出。

但是，它也可以允许沿爆发方向生成点（由 Direction 设置），这允许在蘑菇云上升时从蘑菇云开始跟踪。

<a name="s-ff8840e03"></a>

#### 自定义散射

可以使用一个节点生成多个点云。默认情况下，所有点云将具有由节点参数（如初始大小、方向等）设置的相同属性。要更改每个云的这些属性，请在相应参数旁边的菜单上选择“设置变化”选项。这将在每个输入点提供的范围内使用不同的随机值。默认情况下，这些生成的随机数是用点数播种的;要改用自定义整数属性，请将“随机化依据”设置为“种子属性”。这将确保输入点的随机化属性保持不变，即使点被洗牌或从输入中删除也是如此 - 前提是种子属性的值保持不变。

您也可以使用属性手动覆盖参数值。例如，如果输入几何图形具有 pscale 点属性，则可以使用其值来代替全局初始大小。这使您可以精细控制每个输入点周围生成的点云的大小。为此，还必须将相应参数旁边的菜单设置为“使用属性”。

> 您可以使用菜单右侧的  随机化按钮来放置创建或影响相关点属性的属性调整节点。

下表列出了可通过点属性控制的参数。

| 参数名称 | 范围 | 属性名称 | 属性类型 |
| --- | --- | --- | --- |
| 初始尺寸 | 0 至 ∞ | `pscale` | 浮 |
| 方向 | （-1，-1，-1） 至 （1,1,1） | `N` | 向量 |
| 每点点数 | 0 至 ∞ | `copynum` | 整数 |
| 传播起始角度 | 0 到 180 | `spread_startangle` | 浮 |
| 扩散角 | 0 到 180 | `spread_angle` | 浮 |
| 方位角起始角 | 0 到 360 | `azimuth_startangle` | 浮 |
| 方位角 | 0 到 360 | `azimuth_angle` | 浮 |
| 线路起点 | 0 至 ∞ | `line_start` | 浮 |
| 线长 | 0 至 ∞ | `line_length` | 浮 |
| 速度刻度 | 0 至 ∞ | `vscale` | 浮 |
| 起始帧 | -∞∞ | `startframe` | 浮 |

<a name="s-749d76524"></a>

#### 参数

<a name="s-f1484fa78"></a>

##### 常规

<a name="s-78f0c19b9"></a>

###### 快速设置

通过此菜单，您可以运行一些简单的脚本化设置，以帮助完成最常见的任务。

- Single Input Point  单输入点
  创建一个具有单个点的“添加”节点，该节点已准备好定位到需要发生爆炸的位置。
- Color by Start Frame按起始帧着色

  在上游创建一个 Attribute Wrangle 节点，该节点可帮助您可视化点属性随时间的变化，以查看每个输入 startframe 点的触发时间。
- Simulated Particles  模拟粒子

  创建一个粒子模拟设置，该设置可以作为火花或实例化碎片生成的基础，也可以用于渲染小粒子。
- Simulated Trails  模拟轨迹

  创建转换为轨迹路径的粒子模拟设置，该轨迹可用于使用 Pyro Trail Source 生成轨迹源。
- Simulated Debris  模拟碎片

  创建一个 RBD 模拟设置，该设置使用一些非常基本的断裂几何体来模拟从爆炸核心飞出的破坏碎片。

  [![快速设置](../../media/457c8af999e390.jpg)](../../media/457c8af999e390.mp4) · [查看 MP4 · 0.1 MB](../../media/457c8af999e390.mp4)
- Simulated Sparks  模拟火花

  创建使用 Particle Trail 转换为火花的粒子模拟设置。
- Ballistic Sparks  弹道火花

  使用“弹道路径”节点（而不是粒子模拟）创建火花设置。

<a name="s-196e11130"></a>

###### 初始化

Force Uniform 将强制将所有参数覆盖菜单设置为 Set Uniform;如果您希望所有散点属性都由参数接口控制，请使用此选项。“使用属性”（Use Attribute） 将查找可以覆盖参数的传入点属性，并将其对应的菜单设置为“使用属性”（Use Attribute）。

<a name="s-4e9e958ab"></a>

###### 其他指南

爆发通常在产生后不久就会消失，这使得很难将它们与散射点一起可视化。打开此功能，在显示此节点时将火焰爆发视为指南，以帮助同步不同元素的动画。它可以接受以空格分隔的 Pyro Bourse Source 节点列表。

<a name="s-0bc9989ed"></a>

###### 合并输入点

当火焰爆发源使用多个输入点进行一次爆炸时，您只需要一个点即可散布点。启用此节点允许您将所有传入点融合为一个点，或者通过匹配自定义属性的属性值将它们融合在一起。当点融合在一起时，现有 startframe 点属性将设置为所有融合点值的最小值，而方向 （ N ） 将被平均。

- 没有

  没有点会融合在一起，所有点都会导致点散射。
- 多合一

  所有入射点将融合到一个用于散射的点。
- 按属性

  具有相同匹配属性值的点将融合到单个源中。
- Match 属性

  用于控制将融合在一起的点的属性。要将点融合在一起，它们必须具有相同的属性值。此点属性必须为整数类型。

<a name="s-4f75685dc"></a>

###### 随机化依据

控制如何为使用“设置变化”的参数设定随机选择的种子。输入几何图形上的拓扑更改可能会改变元素编号，从而导致使用不同的随机选择。种子属性允许您提供整数属性，以确保随机值不依赖于元素顺序。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

<a name="s-b21e3fc21"></a>

###### Seed 属性

用于随机选择使用“设置变化”的参数的整数类型属性。

<a name="s-09c3dc48c"></a>

#### 爆裂形状

<a name="s-2899ac972"></a>

##### 形状

###### 形状

控制生成的点云的形状。如果您需要爆炸中心的点，请使用球体，当您需要上升的蘑菇云中的点时，请使用线。

<a name="s-540469adb"></a>

###### 初始尺寸

点将分散的突发的起始大小。大小为 1 表示爆发的直径约为 1 个单位。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

- 尺寸刻度

  当菜单设置为“缩放属性”（Scale Attribute） 时，按此量缩放现有 pscale 属性。这使您可以在不调整属性值的情况下快速缩放突发。
- 变化

  设置允许的最大变化。大小将介于 Initial Size - Variation 和 Initial Size + Variation 之间。
- 种子

  控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。
- 方向

  此向量定义水平面的法线方向;方位角是在该平面内测量的。当 Shape 设置为 Sphere 时，此向量也对应于 0 的扩散角。使用线形时，点云将与该方向对齐。单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化（以度为单位）。变化的方向将从方向以圆锥形展开。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

形状偏移

控制点的随机散射。更改此值以获得不同的点云。

积分分配

每点点数

每个输入点要生成的点数。增加此参数可分散更多点。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化。复制计数将介于 Points per Point - Variation 和 Points per Point + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

传播起始角度

当“形状”（Shape） 设置为“球体”（Sphere） 时，它会设置散射点可以从爆发的方向矢量向量向外扩散的最小角度（由“方向”（Direction） 设置）。将“参考线显示”设置为“分布参考线”，以帮助可视化给定的角度。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化（以度为单位）。起始角度将介于 Spread Angle Start - Variation 和 Spread Angle Start + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

扩散角

当“形状”（Shape） 设置为“球体”（Sphere） 时，它会设置散射点可以从“展开起始角度”（Spread Start Angle） 向与爆发方向相反的方向展开的角度（由“方向”（Direction） 设置）。在具有默认设置的节点上将其设置为 180 度，以使点分散在输入点周围。将“参考线显示”设置为“分布参考线”，以帮助可视化给定的角度。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化（以度为单位）。展开角度将介于 Spread Angle - Variation 和 Spread Angle + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

线路起点

当“形状”（Shape） 设置为“线”（Line） 时，点将散布在表示突发方向的线周围（由“方向”（Direction） 设置）。此参数设置此线应从其输入点创建多远，以世界单位表示。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置“行开始”（Line Start） 的最大允许变化。生成的值将介于 Line Start - Variation 和 Line Start + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

线长

当“形状”（Shape） 设置为“线”（Line） 时，将围绕表示突发方向的线（由“方向”（Direction） 设置）生成轨迹。此参数以世界单位设置线的长度。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置“行长度”（Line Length） 的最大允许变化。生成的值将介于 Line Length - Variation 和 Line Length + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

方位角起始角

方位角控制点在突发方向上的散射方式（由“方向”设置），因此您可以使用它仅在突发的所需侧生成点。默认情况下，值 0 将在 +X 轴上创建点，并且随着值的增加，它们将围绕突发方向矢量逆时针旋转。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化（以度为单位）。生成的值将介于 Azimuth Start Angle - Variation 和 Azimuth Start Angle + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

方位角

方位角控制点在突发方向上的散射方式（由“方向”设置），因此您可以使用它仅在突发的所需侧生成点。增加此值将按顺时针和逆时针方向将方位角起始角的点分散到突发方向上。值 360 表示将在突发方向周围创建点。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置允许的最大变化（以度为单位）。生成的值将介于 Azimuth Angle - Variation 和 Azimuth Angle + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

通过噪音修剪

根据噪声模式移除一些散点。使用它来创建更有趣的散点图案。打开此复选框后，可能需要增加每点点数以补偿已删除的点数。

大小

控制生成噪声的基本特征大小。该值适用于每个轴。

抵消

沿 Y 轴的偏移量。如果当前噪声模式不需要，请更改偏移的值。

粗糙度

分形噪声迭代之间的比例增量。该值越高，添加到输出中的“锯齿度”就越大。

沿长度的半径

当“形状”设置为“线”时，控制点可以沿线长度散射的半径。当渐变的值为 1 时，半径等于初始大小。

<a name="s-dff14a054"></a>

#### 输出属性

速度

速度刻度

设置散点的速度矢量的长度（幅度）。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

变化

设置速度刻度的最大允许变化。生成的值将介于 Velocity Scale - Variation 和 Velocity Scale + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

顶部传播角度

当“形状”设置为“线”时，控制远离中心的点的路径的“垂直度”。扩散角是指突发方向（由方向设置）与路径的起始速度矢量之间的角度。因此，扩散角 将导致 0 指向爆发方向的路径，而扩散角 将导致 90 垂直于爆发方向的路径。在方向远离重力的常见情况下，附近的 90 值将产生在发射线顶部水平射出的路径。使用 +/- 按钮快速随机化每个跟踪的值。路径起点的扩散角完全由其沿方向到突发中心的距离决定。当此距离为“线起点”或其与“线长度”之和时，展开角将分别设置为“底部展开角”和“顶部展开角”。扩散角是线性插值它们之间的距离。

变化

设置允许的最大变化（以度为单位）。生成的值将介于 Top Spread Angle - Variation 和 Top Spread Angle + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

底部扩散角

当“形状”设置为“线”时，控制靠近中心的点的路径的“垂直度”。扩散角是指突发方向（由方向设置）与路径的起始速度矢量之间的角度。因此，扩散角 将导致 0 指向爆发方向的路径，而扩散角 将导致 90 垂直于爆发方向的路径。在方向远离重力的常见情况下，接近 90 的值将产生在发射线底部水平射出的路径。使用 +/- 按钮快速随机化每个跟踪的值。路径起点的扩散角完全由其沿方向到突发中心的距离决定。当此距离为“线起点”或其与“线长度”之和时，展开角将分别设置为“底部展开角”和“顶部展开角”。扩散角是线性插值它们之间的距离。

变化

设置允许的最大变化（以度为单位）。生成的值将介于 Bottom Spread Angle - Variation 和 Bottom Spread Angle + Variation 之间。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

使能方向噪声

打开此复选框后，它会根据噪声模式更改点速度的方向。使用它来随机化并在速度面对的方向上创建更多变化。

波幅

设置噪音的强度。更高的值将产生更不同的点速度。

大小

控制生成噪声的基本特征大小。该值适用于每个轴。

抵消

沿 Y 轴的偏移量。如果当前噪声模式不需要，请更改偏移的值。

粗糙度

分形噪声迭代之间的比例增量。该值越高，添加到输出中的“锯齿度”就越大。

使能长度噪声

打开此复选框后，它会根据噪声模式更改点速度的长度（幅度）。

最小比例

设置速度的长度可以从其原始长度缩小多少。值 1 表示任何速度都不会短于其原始长度。

最大规模

设置速度的长度可以从其原始长度放大多少。值 1 表示，任何速度都不会超过其原始长度。

大小

控制生成噪声的基本特征大小。该值适用于每个轴。

抵消

沿 Y 轴的偏移量。如果当前噪声模式不需要，请更改偏移的值。

粗糙度

分形噪声迭代之间的比例增量。该值越高，添加到输出中的“锯齿度”就越大。

限制长度

限制速度的大小。用它来夹紧最小或最大速度。

最小限制

限制最小速度。

最大限制

限制最大速度。

起始帧

起始帧

在散点上设置属性，指示每个点在哪个帧中触发。此值设置 startframe 在散射之前的入射点上，因此从同一输入点创建的所有点将具有相同的起始帧。使用“每点偏移量”（Offset per Point） 改变每个散点的起始帧。使用此参数右侧的按钮可可视化散点的起始帧;灰点在当前帧上没有触发，而红点有。

单击此参数右侧的  随机化按钮，随机化每个传入元素的值。这将创建/选择相应的属性调整节点，以便更好地控制参数的值。

启动帧可视化工具

启用此功能后，它会将尚未开始的散点着色为灰色，而已开始的点为红色。

抵消

当菜单设置为“向前移动”（Shift Forward） 或“向后移动”（Shift Backward） 时，将现有 startframe 属性偏移此量。这允许快速更改属性， startframe 而无需调整属性值。此值在生成散点之前在传入点上设置 startframe ，因此从同一输入点创建的所有点将具有相同的起始帧。

变化

设置允许的最大变化。生成的值将涵盖从 Start Frame 到 Start Frame + Variation 的范围。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

每点偏移量

设置每个点允许的最大起始帧偏移扩展。您需要打开此复选框才能改变从同一输入点生成的散点的起始帧。这会将偏移值设置为帧的单位，当您只需要几个帧作为偏移时。但是，如果您需要的偏移量超过几秒钟，则“As Time Duration”可能是更好的选择。“随机分布”将在 和 Start Frame + Extension per Point 之间 Start Frame 选取 startframe 值，当“形状”设置为“球体”时可以使用该值。当“形状”（Shape）设置为“线”（Line）时，使用“沿方向”（Along Direction）可沿突发的方向（由“方向”（Direction）设置）逐渐开始散射点。

每点偏移量

将每个散点允许的最大起始帧偏移扩展设置为时间单位。当轨迹需要生存时间超过几秒时，以时间单位形式提供偏移量可能会更容易。

种子

控制变异的随机选择。如果当前变化不需要，请更改 Seed 的值。

起始帧超过长度

当“形状”（Shape） 设置为“线”（Line） 时，此斜坡允许您首先开始较靠近突发中心的散点，并在点较远时逐渐释放这些点。斜坡的左侧是指最靠近爆破中心的点，而右侧是指最远的点。当斜坡的值设置为 0 时，它将设置为 startframe 起始帧给出的值。如果斜坡的值为 1，则它将设置为 startframe Start Frame + Offset per Point 。

通用属性

复制输入属性

将自定义创建的点属性从输入点复制到生成的点。这将忽略复制所有内部使用的属性。

属性

仅复制名称与此模式匹配的属性。默认值 \* 复制所有属性。这将忽略复制所有内部使用的属性。

点指数

存储生成的散点的索引号的点属性。

休息位置

可能导致噪声模式粘附在每个点上的属性。使用此属性生成噪声模式，以确保噪声在每个点上随时间推移保持一致。

长度位置

当“形状”（Shape） 设置为“线”（Line） 时，存储每个散点沿突发方向（由 Direction 设置）的位置的点属性。

随机化属性

这将输出 Randomization by parameter 使用的属性。默认情况下，它将输出一个整数类型的点属性 trailid 。

返回主章　[Pyro烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
