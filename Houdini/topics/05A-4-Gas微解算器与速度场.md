[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Gas 微解算器与速度场

[Gas Analysis](#s-c2de2a77b) · [Gas Axis Force](#s-b5c60a16d) · [Gas Blend Density](#s-20b92499e) · [Gas Blur](#s-e0a9ac84f) · [Gas Buoyancy](#s-e4a8acde3) · [Gas Calculate](#s-579dc83af) · [Gas Curve Force](#s-f0207788a) · [Gas Damp](#s-314e0bffb) · [Gas Dissipate](#s-70ba98cbf) · [Gas Disturb](#s-c22fdc35a) · [Gas Fetch Fields to Embed](#s-9dd531783) · [Gas Field VOP](#s-70e6ef9f9) · [Gas Field Wrangle](#s-02d3f1c46) · [Gas Linear Combination](#s-ef83f2bc7) · [Gas Match Field](#s-adc3f0e0d) · [Gas Reduce](#s-1a1b7a064) · [Gas Shred](#s-fc18960d3) · [Gas Target Force](#s-967029e0f) · [Gas Turbulence](#s-5d78735f3) · [Gas Velocity Scale](#s-107463154) · [Gas Wind](#s-7d988bb25)

<a name="s-c2de2a77b"></a>

## Gas Analysis

<a name="s-4cf1b54b0"></a>

### Tips

- 基于源场（<strong>Source Field</strong>）分析计算出目标场（<strong>Dest Field</strong>）

---

<a name="s-b5c60a16d"></a>

## Gas Axis Force

### Tips

- 气体轴向力，功能类似与[POP Axis Force](../节点与术语速查.md#p-9b5afe93e3)。但是径向上的吸力和斥力运作原理稍有不同。
- <strong>Suction Force</strong>径向力（向心离心）；<strong>Axis Force</strong>轴向力（上下）；<strong>Oribt Force</strong>切向力（切线方向）。
- <strong>Suction Force</strong>径向力使用散度<em>f@divergence</em>控制运动是向心还是离心。
- <strong>Axis Force</strong>轴向力和<strong>Oribt Force</strong>切向力通过驱动速度场来达到目的，和<strong>Suction Force</strong>径向力在本质上就不同
- <strong>Apply as</strong>提供了三种模式，前两种模式类似于[POP Wind](../节点与术语速查.md#p-e39ca29b19)，设定一个目标速度，然后驱动烟雾想着目标速度靠近，这样可以限制烟雾速度的上限；第三种模式类似于[POP Force](../节点与术语速查.md#p-1411815dee)，是加一个加速度，是的烟雾速度越来越快。

<a name="s-34b6cec30"></a>

### 重要参数解析

- <strong>Suction Force</strong>径向力的<strong>Strength</strong>为负离心，为正向心。
- <strong>Axis Force</strong>轴向力和<strong>Oribt Force</strong>切向力的强度值<strong>Strength</strong>原则上不接受负值，因此它无法帮我们实现倒着旋转或者向下运动的烟雾，就算强制解锁该参数的下限也无法获得相反的效果（原因在代码里），想要实现倒着旋转或者向下运动，可以使用下述三种方法之一：
  1. <strong>Speed Range</strong>的上限值修改为负。最推荐的做法。
  2. <strong>Strength Along Axis</strong>的左端<strong>Value</strong>修改为-1。
  3. <strong>Strength Away from Axis</strong>的左端<strong>Value</strong>修改为-1。
  - 注意事项：法2和法3都是将<strong>Strength</strong>修改为负值，根据代码逻辑，如果想要同时实现倒着旋转和向下运动，不能对<strong>Axis Force</strong>轴向力和<strong>Oribt Force</strong>切向力都使用法2或法3，我们必须对其中一种力使用法1。
- 在不动<strong>Speed Along Axis</strong>的情况下，<strong>Speed Range</strong>只有上限值有用，对下限值的调节不会改变结果。
- <strong>Global Strength</strong>用于统一缩放三种力的强度。

<a name="s-a10a4e1cf"></a>

### 结合参数面板和代码进行的解析：

- 全部代码：

```c
// Starting point of the axis.
vector v0 = chv("start");
vector v1 = chv("end");
// Direction of the vector (to be normalized later);
vector dir = v1 - v0;
// Length of the line.
float L = length(dir);
dir = normalize(dir);
// Radius of influence of the axis.
float R = ch("radius");

// Figure out where we are along and away from the axis.
vector pos = v@P - v0;
float x_alongn = dot(pos, dir);
float x_away = sqrt(length2(pos) - x_alongn * x_alongn);
// Normalize these quantities against the provided limits.
x_alongn /= L;
float x_awayn = x_away / R;
// If we are outside the cylinder of influence, don't apply any
// forces.
if(x_alongn < 0 || x_alongn > 1 || x_awayn > 1)
    return;
// Vector in the radial (orbital) direction.
vector rad = normalize(cross(dir, pos));

// Get the global strength multiplier from the mask.
float maskval = 1;
if(chi("mask_enable"))
{
    maskval = fit(@density, ch("mask_rangemin"),
                            ch("mask_rangemax"), 0, 1);
    if(chi("mask_remap"))
    {
        maskval = chramp("mask_ramp", maskval);
    }
}

// Suction force.
float s_strength = ch("suction_strength");
if(s_strength != 0)
{
    @divergence -= s_strength
                 * chramp("suction_ramp", x_alongn)
                 * fit(x_away, 0, ch("suction_thickness"), 1, 0);
}

// Axis and orbit forces remain. First determine directional strengths and speeds.
float axis_strength = ch("axis_strength") * maskval;
float orbit_strength = ch("orbit_strength") * maskval;
float axis_speed = 0;
float orbit_speed = 0;

// Axis force.
if(axis_strength > 0)
{
    axis_speed = fit(chramp("axis_speedalong", x_alongn), 0, 1,
                     ch("axis_speedrangemin"), ch("axis_speedrangemax"));
    axis_strength *= chramp("axis_strengthalong", x_alongn)
                   * chramp("axis_strengthaway", x_awayn);
}

// Orbit force.
if(orbit_strength > 0)
{
    orbit_speed = fit(chramp("orbit_speedalong", x_alongn), 0, 1,
                      ch("orbit_speedrangemin"), ch("orbit_speedrangemax"));
    orbit_strength *= chramp("orbit_strengthalong", x_alongn)
                    * chramp("orbit_strengthaway", x_awayn);
    // Adjust speed by the falloff.
    int sp_falloff = chi("orbit_speedfalloff");
    // Scale by inverse distance...
    if(sp_falloff == 0)
    {
        orbit_speed /= x_away + ch("regularization");
    }
    // Scale by distance...
    else if(sp_falloff == 2)
    {
        orbit_speed *= x_away;
    }
}

// Apply the axis and orbit forces (assuming we need to).
if(axis_strength > 0 || orbit_strength > 0)
{
    int applyas = chi("applyas");
    // Apply as directional drag...
    if(applyas == 0)
    {
        // Find the directional speeds for the velocity.
        float dir_speed = dot(v@vel, dir);
        float rad_speed = dot(v@vel, rad);
        // Adjust them...
        v@vel += (1 - exp(-axis_strength * @TimeInc)) * (axis_speed - dir_speed) * dir
               + (1 - exp(-orbit_strength * @TimeInc)) * (orbit_speed - rad_speed) * rad;
    }
    // Apply as full drag...
    else if(applyas == 1)
    {
        // Assemble the full goal velocity. Note that we need to take their average,
        // weighted by speed.
        float strength = axis_strength + orbit_strength;
        vector goalv = axis_speed * (axis_strength / strength) * dir
                     + orbit_speed * (orbit_strength / strength) * rad;
        // Drive towards the goal velocity.
        v@vel += (1 - exp(-strength * @TimeInc)) * (goalv - v@vel);
    }
    // Apply as a simple force...
    else
    {
        v@vel += (axis_strength * axis_speed * @TimeInc) * dir
               + (orbit_strength * orbit_speed * @TimeInc) * rad;
    }
}

```

- 代码块1：

  ```c
  // Starting point of the axis.
  vector v0 = chv("start");
  vector v1 = chv("end");
  // Direction of the vector (to be normalized later);
  vector dir = v1 - v0;
  // Length of the line.
  float L = length(dir);
  dir = normalize(dir);
  // Radius of influence of the axis.
  float R = ch("radius");
  ```

  ![结合参数面板和代码进行的解析：](../../media/e510796d43c70a.png)
  - start是圆柱的底部，end是圆柱的顶部，主要计算了三个量：
    - dir 沿圆柱的方向向量（均一化过）。
    - L 圆柱的高度（长度）。
    - R 圆柱的半径。
- 代码块2：

  ```c
  // Figure out where we are along and away from the axis.
  vector pos = v@P - v0;
  float x_alongn = dot(pos, dir);
  float x_away = sqrt(length2(pos) - x_alongn * x_alongn);
  // Normalize these quantities against the provided limits.
  x_alongn /= L;
  float x_awayn = x_away / R;
  // If we are outside the cylinder of influence, don't apply any
  // forces.
  if(x_alongn < 0 || x_alongn > 1 || x_awayn > 1)
    return;
  // Vector in the radial (orbital) direction.
  vector rad = normalize(cross(dir, pos));
  ```
  - 通过计算比对体素在圆柱中的位置比例，排除所有圆柱外的体素，直接return，如此这些外面的体素就不再受该节点的影响。
  - 主要计算了四个关键量：
    - alongn 当前体素在圆柱轴向上的位置比例。用于衡量体素靠近圆柱的底部还是顶部，等于0相当于在底面上，等于1相当于在顶面上，小于0或大于1都代表在圆柱外。
    - x_away 当前体素在圆柱径向上的长度。用于表示体素到圆柱中心轴的距离，这个是长度。
    - x_awayn 当前体素在圆柱径向上的位置比例。用于衡量体素距离圆柱中心轴的远近，等于0相当于在圆柱中心轴上，等于1相当于在圆柱侧表面上，大于1代表在圆柱外。
    - rad 切向（均一化过）。
- 代码块3：

  ```c
  // Get the global strength multiplier from the mask.
  float maskval = 1;
  if(chi("mask_enable"))
  {
    maskval = fit(@density, ch("mask_rangemin"),
                            ch("mask_rangemax"), 0, 1);
    if(chi("mask_remap"))
    {
        maskval = chramp("mask_ramp", maskval);
    }
  }
  ```

  ![结合参数面板和代码进行的解析：](../../media/902c72d2886c93.png)
  - 基于<em>f@density</em>的范围生成一个遮罩maskval，先fit再ramp。假设只设置<strong>Mask Range</strong>的范围为5-20，则表达的最终意思为：density≤5的体素maskval为0，density≥20的体素maskval为1。
- 代码块4：

  ```c
  // Suction force.
  float s_strength = ch("suction_strength");
  if(s_strength != 0)
  {
    @divergence -= s_strength
                 * chramp("suction_ramp", x_alongn)
                 * fit(x_away, 0, ch("suction_thickness"), 1, 0);
  }
  ```

  ![结合参数面板和代码进行的解析：](../../media/d7ebf3a6d55407.png)
  - 用于设置径向力的大小，使用散度<em>f@divergence</em>实现对烟雾的吸引或排斥。基本原理为：divergence&gt;0向外排斥，divergence&lt;小于0向内吸引。最终输出结果有如下几点特性：
    - 径向力不受遮罩maskval影响。
    - <strong>Strength</strong>为正代表吸力，为负代表斥力，为0则不受影响。
    - <strong>Pump Thickness</strong> 在径向范围上，越靠近圆柱中心轴，径向力强度越高，向外径向力越来越弱（线性变化），默认值0.5代表0.5米开外的体素径向力为0，不再受其影响。
    - <strong>Suction Along Axis</strong> 在轴向范围上，基于体素在轴向上的位置比例x_alongn,映射出一个强度因数。默认该ramp会将所有长度比例映射为1来输出，相当于不干扰径向力的强度值。我们可以将其调整为左0右1的线性ramp，这样圆柱底部到顶部的体素将会获得一个0-1的渐变强度因数。
- 代码块5：

  ```c
  // Axis and orbit forces remain. First determine directional strengths and speeds.
  float axis_strength = ch("axis_strength") * maskval;
  float orbit_strength = ch("orbit_strength") * maskval;
  float axis_speed = 0;
  float orbit_speed = 0;
  ```

  ![结合参数面板和代码进行的解析：](../../media/981802a9a11e92.png) ![结合参数面板和代码进行的解析：](../../media/c783b3f8368455.png)
  - 初始化轴向力强度、轴向速度、切向力强度、切向速度。且轴向力强度和切向力强度会受到遮罩maskval的影响。
  - 强度越高，该方向上的速度分量越高。
- 代码块6：

  ```c
  // Axis force.
  if(axis_strength > 0)
  {
    axis_speed = fit(chramp("axis_speedalong", x_alongn), 0, 1,
                     ch("axis_speedrangemin"), ch("axis_speedrangemax"));
    axis_strength *= chramp("axis_strengthalong", x_alongn)
                   * chramp("axis_strengthaway", x_awayn);
  }
  ```

  ![结合参数面板和代码进行的解析：](../../media/cb8b77c8b0eb4f.png)
  - 主要输出两个值：
    - axis_speed 轴向速度。基于轴向的位置比例x_alongn来映射轴向速度，因为<strong>Speed Along Axis</strong>默认输出为1，所以所有体素都将获得<strong>Speed Range</strong>的上限值。我们可以将其调整为左0右1的线性ramp，这样轴向速度将在轴向上获得最小值到最大值的渐变。
    - axis_strength 轴向强度。基于轴向的位置比例x_alongn和径向位置比例x_awayn两个方向来映射轴向强度。同样因为<strong>Strength Along Axis</strong>默认输出为1，因此轴向上强度没有变化，但是<strong>Strength Away from Axis</strong>使用的是左1右0的线性ramp，因此轴向强度在径向上将由内向外越来越弱，中心轴上强度值最高。
  - 最终结果有如下特性：
    - 默认值默认ramp下，<strong>Speed Range</strong>的下限值没有作用，只有上限值能够生效。因为<strong>Speed Along Axis</strong>默认输出为1，所有体素的轴向位置比例x_alongn都被映射为1，然后再被映射为<strong>Speed Range</strong>的上限值。所以想要调节速度，直接调节<strong>Speed Range</strong>的第二个参数值即可。
    - 想要在轴向上区分出速度差或强度差，只需要改变<strong>Speed Along Axis</strong>和<strong>Strength Along Axis</strong>的ramp曲线即可，左0右1的线性ramp代表：底部速度强度低，顶部速度强度高。
- 代码块7：

  ```c
  // Orbit force.
  if(orbit_strength > 0)
  {
    orbit_speed = fit(chramp("orbit_speedalong", x_alongn), 0, 1,
                      ch("orbit_speedrangemin"), ch("orbit_speedrangemax"));
    orbit_strength *= chramp("orbit_strengthalong", x_alongn)
                    * chramp("orbit_strengthaway", x_awayn);
    // Adjust speed by the falloff.
    int sp_falloff = chi("orbit_speedfalloff");
    // Scale by inverse distance...
    if(sp_falloff == 0)
    {
        orbit_speed /= x_away + ch("regularization");
    }
    // Scale by distance...
    else if(sp_falloff == 2)
    {
        orbit_speed *= x_away;
    }
  }
  ```

  ![结合参数面板和代码进行的解析：](../../media/b3914614178fe1.png)
  - 大部分参数及解读都和<strong>Axis Force</strong>一样，多出来的<strong>Speed Falloff</strong>用于控制在径向上是否对速度进行衰减，衰减的方式有三种：
    - <strong>Scale by Invert Distance</strong> 基于径向距离x_away由内向外衰减，越往外速度越小。
    - <strong>Constant</strong> 不衰减（默认值）。启用此选项后，参数就和<strong>Axis Force</strong>完全一样了，相当于不使用这个衰减功能。
    - <strong>Scale by Distance</strong> 基于径向距离x_away由外向内衰减，越往外速度越大。
  - 主要输出两个值：
    - orbit_speed 切向速度。基于轴向的位置比例x_alongn来映射切向速度，因为<strong>Speed Along Axis</strong>默认输出为1，所以所有体素都将获得<strong>Speed Range</strong>的上限值。我们可以将其调整为左0右1的线性ramp，这样切向速度将在轴向上获得最小值到最大值的渐变。
    - orbit_strength 切向强度。基于轴向的位置比例x_alongn和径向位置比例x_awayn两个方向来映射切向强度。同样因为<strong>Strength Along Axis</strong>默认输出为1，因此轴向上强度没有变化，但是<strong>Strength Away from Axis</strong>使用的是左1右0的线性ramp，因此切向强度在径向上将由内向外越来越弱，中心轴上强度值最高。
  - 最终结果有如下特性：
    - 默认值默认ramp下，<strong>Speed Range</strong>的下限值没有作用，只有上限值能够生效。因为<strong>Speed Along Axis</strong>默认输出为1，所有体素的轴向位置比例x_alongn都被映射为1，然后再被映射为<strong>Speed Range</strong>的上限值。所以想要调节速度，直接调节<strong>Speed Range</strong>的第二个参数值即可。
    - 想要在轴向上区分出速度差或强度差，只需要改变<strong>Speed Along Axis</strong>和<strong>Strength Along Axis</strong>的ramp曲线即可，左0右1的线性ramp代表：底部速度强度低，顶部速度强度高。
- 代码块8：

  ```c
  // Apply the axis and orbit forces (assuming we need to).
  if(axis_strength > 0 || orbit_strength > 0)
  {
    int applyas = chi("applyas");
    // Apply as directional drag...
    if(applyas == 0)
    {
        // Find the directional speeds for the velocity.
        float dir_speed = dot(v@vel, dir);
        float rad_speed = dot(v@vel, rad);
        // Adjust them...
        v@vel += (1 - exp(-axis_strength * @TimeInc)) * (axis_speed - dir_speed) * dir
               + (1 - exp(-orbit_strength * @TimeInc)) * (orbit_speed - rad_speed) * rad;
    }
    // Apply as full drag...
    else if(applyas == 1)
    {
        // Assemble the full goal velocity. Note that we need to take their average,
        // weighted by speed.
        float strength = axis_strength + orbit_strength;
        vector goalv = axis_speed * (axis_strength / strength) * dir
                     + orbit_speed * (orbit_strength / strength) * rad;
        // Drive towards the goal velocity.
        v@vel += (1 - exp(-strength * @TimeInc)) * (goalv - v@vel);
    }
    // Apply as a simple force...
    else
    {
        v@vel += (axis_strength * axis_speed * @TimeInc) * dir
               + (orbit_strength * orbit_speed * @TimeInc) * rad;
    }
  }
  ```

  ![结合参数面板和代码进行的解析：](../../media/4fb08809f49e8e.png)
  - 最后这部分代码用于将所有的强度速度应用到体素的速度场上。一共有三种应用模式，具体的代码就不详细解读了（算法稍显复杂，但还是能读懂）。这里直接引用官方对这三种模式的概述：
    - <strong>Directional Drag</strong> 将传入速度矢量拆分为轴向和径向的分量，然后独立修改各部分。
    - <strong>Full Drag</strong> 组装完整的速度矢量，然后驱动速度场。
    - <strong>Force</strong> 直接将强度、速度乘入各向分量。
  - <strong>Directional Drag</strong>和<strong>Full Drag</strong>在活动圆柱中定义目标速度场，然后将体素的速度值朝此目标速度驱动，这两个模式较稳定，不会超过目标速度。<strong>Force</strong>模式不断增加速度，如果不加以控制，可能会产生非常高的速度。

---

<a name="s-20b92499e"></a>

## Gas Blend Density

### Tips

- 该节点将密度场混合到目标场中。它试图模糊行为，使其看起来更像密度场锐化为目标场，而不是纯粹的线性插值。

---

<a name="s-e0a9ac84f"></a>

## Gas Blur

### Tips

- 模糊平滑场数据。

---

<a name="s-e4a8acde3"></a>

## Gas Buoyancy

### Tips

- 计算浮力（默认基于温度场），并将结果更新到速度场中。

---

<a name="s-579dc83af"></a>

## Gas Calculate

### Tips

- 依据两个场的数据进行计算。

---

<a name="s-f0207788a"></a>

## Gas Curve Force

沿曲线方向推送烟雾、把烟雾拉向曲线或让它绕曲线旋转。先单独测试一个方向，再调另外两项。详见 [SideFX · Gas Curve Force](https://www.sidefx.com/docs/houdini/nodes/dop/gascurveforce.html)。

---

<a name="s-314e0bffb"></a>

## Gas Damp

### Tips

- 该节点将速度场缩放0到1之间的数字，从而减慢模拟中的运动速度，使得运动更快趋于静止。

---

<a name="s-70ba98cbf"></a>

## Gas Dissipate

### Tips

- 用于控制烟雾消散的微解算器.
- [Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)和[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)上自带的消散控制(Dissipation)已经能满足绝大多数的使用情况了,而且这二者在底层框架上也没有选择使用[Gas Dissipate](#s-70ba98cbf)这个微解算器,而是选择用VEX和CL手写该功能,可见其复杂性不高.所以参数调试我们借助[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)和[Pyro Solver SOP](../节点与术语速查.md#p-cf980cbb43)上自带的消散控制(Dissipation)来理解,这样会更直观,更加符合实际工作情况.

---

<a name="s-c22fdc35a"></a>

## Gas Disturb

### Tips

- 一般用来制作细微的扰乱效果.通过修改速度场来驱动烟雾运动.

### 重要参数解析

- <strong>Strength</strong> 整体控制扰乱的强度.
- <strong>Threshold Range</strong> 控制扰乱的范围,决定哪里扰乱亦或哪里不扰乱,默认是基于density(<strong>Bindings</strong>选项卡下的<strong>Threshold Field</strong>参数默认为density)的值,它会将density(0.05,0)的范围映射到扰乱强度系数为(0,1)的范围,然后该系数会和<strong>Strength</strong>相乘得到最终的扰乱强度.在默认数值下,该参数可以如此理解:density≥0.05的区域,扰乱强度为0,也就是不扰乱;density≤0的区域,扰乱强度为25,也就是扰乱最强.如此一来,相当于扰乱主要发生在烟雾边缘位置.
- 用于扰乱的噪波有两种生成模式<strong>Mode</strong>:<strong>Continuous</strong>和<strong>Block-Based</strong>
  - <strong>Continuous</strong>模式会让每个体素都分配到一个随机向量.
    - ![重要参数解析](../../media/63a38e9451a6ba.png)
    - <strong>Reference Scale</strong> 扰乱的强度.
  - <strong>Block-Based</strong>模式使用分区噪波的形式(常用模式,更容易掌控).
    - ![重要参数解析](../../media/f659d8034667f2.png)
    - <strong>Base Block Size</strong> 控制分区方块的大小.
    - 剩下几个参数主要控制噪波形态.
- <strong>Control</strong>选项卡下的功能类似与<strong>Settings</strong>选项卡,相当于提供了额外的控制扰乱范围的方式,其映射结果也会和<strong>Strength</strong>相乘.这里主要说下和<strong>Settings</strong>选项卡的几点不同以及一些其他注意事项:
  - <strong>Control Field</strong>只接受标量场.常用speed场,但是该场并不默认计算,需要勾选[Pyro Solver Sparse](05A-5-Pyro源、栅格化与后处理.md#s-3bb56bde6)节点的<strong>Simulation</strong>选项卡下的<strong>Calculate Speed Field</strong>参数才能让解算器帮我们生成.不过这样也并不太好,因为它会额外创建一个speed场出来,这些数据会额外占用我们的内存.比较推荐的做法是我们自己去[Gas Disturb](#s-c22fdc35a)的内部将speed场手动计算出来,具体操作分三步:
    1. 右键[Gas Disturb](#s-c22fdc35a)选择允许编辑节点内部,双击进入节点内部,继续双击VEX节点,找到用于导入control属性的<strong>Bind</strong>节点,在其后面插入一个<strong>length</strong>节点.
       - ![重要参数解析](../../media/a96ffa8c9ce106.png)
    2. 修改该<strong>Bind</strong>节点的输入属性类型<strong>Type</strong>为<strong>Vector</strong>.
       - ![重要参数解析](../../media/18c6a893e0a9e9.png)
    3. 在外部节点[Gas Disturb](#s-c22fdc35a)的<strong>Control Field</strong>中填入vel,并调节一个合适的range范围.
       - ![重要参数解析](../../media/cca7216385d4f3.png)
         - 上图参数的意思就是:将速度在(0,20)之间的体素,扰乱强度系数映射为(0,1).这个系数也会和<strong>Settings</strong>选项卡中的<strong>Strength</strong>相乘.如果对映射结果不满意,还可以启用<strong>Remap Control Field</strong>,对(0,1)的范围二次映射.
- <strong>Visualization</strong>可视化选项卡,可用于可视化当前节点所生成的扰乱范围及扰乱强度.
- <strong>Bindings</strong>选项卡为我们展示了该节点运行时会使用到的场.
  - <strong>Disturb Field</strong>是其计算并且最终会输出的场.
  - <strong>Threshold Field</strong>是<strong>Settings</strong>在计算时参考的场.
  - <strong>Visualization Field</strong>是用于可视化的场.
  - <strong>Stencil Field</strong>决定了整个节点作用的范围.默认是active,我们也可以修改成自己想要的范围,甚至使用自定义的场.
- <strong>Rotational Force</strong>官方文档说的是:启用后,会随机旋转力的方向.但是我感觉不勾选更随机,勾选后反而更整齐划一.具体可以结合可视化自行查看(主要修改红框内的参数即可,特别是第三个红框:该选项主要用来观察Force).
  - ![重要参数解析](../../media/5fc781ec9c9c1a.png)

<a name="s-ab0e73bfd"></a>

### 常用流程及设置

- 情况一:对密度大的地方进行扰乱
  1. 在[Gas Disturb](#s-c22fdc35a)之前接入[Gas Reduce](#s-1a1b7a064),用于计算density的最大值,如何得到并使用最大值,参考[Gas Reduce](#s-1a1b7a064)的节点解析;
     - ![常用流程及设置](../../media/f105e5f1e5e11a.png)
  2. 将几何电子表中的最大值拖拽到<strong>Control Range</strong>的右边界框中,并外套一层max函数,填入一个合适的左边界.
     - ![常用流程及设置](../../media/157637cbc6043c.png)
       - 紫色框为左边界,红下划线是被拖拽进来的最大值,绿下划线是max函数.因为density的最大值也有可能小于我们的左边界值嘛,这样就能保证永远是一个正映射,而不会出现倒影射的情况.
       - 上图中整个参数的意思就是,将density在20以上的体素,扰乱强度系数映射到(0,1).也就是说只扰乱密度大于20的体素,并且20到最大值之间有一个线性过度.
- 情况二:对烟雾边缘进行扰乱.这个实际就是默认参数,默认range范围想要实现的效果.个人生产中调调整体强度即可.
- 情况三:对速度较快的烟雾进行扰乱.参考<strong>Control</strong>选项卡部分的功能讲解.
- 情况四:对温度较高的区域进行扰乱.可以参考情况三,也可以修改<strong>Bindings</strong>选项卡下的<strong>Threshold Field</strong>为temperature,然后在<strong>Settings</strong>选项卡中进行扰乱范围的调试.

---

<a name="s-9dd531783"></a>

## Gas Fetch Fields to Embed

### Tips

- 用于获取将一个流体对象A嵌入到另一个流体对象B中所需要的场。进入节点内部，可以得知它能够获取的场有五个density、temperature、vel、heat、surface。

---

<a name="s-70e6ef9f9"></a>

## Gas Field VOP

### Tips

- DOP内部针对体积场的VOP节点。

---

<a name="s-02d3f1c46"></a>

## Gas Field Wrangle

### Tips

- DOP内部针对体积场的VEX节点。

---

<a name="s-ef83f2bc7"></a>

## Gas Linear Combination

### Tips

- 将多个场或属性组合在一起的微求解器。

---

<a name="s-adc3f0e0d"></a>

## Gas Match Field

### Tips

- 该节点可以参考已有场的大小、体素尺寸，来创建一个新的场。类似于SOP中[VDB](../节点与术语速查.md#p-17addc7130)的功能，也就说用来新建一个空白场。

### 重要参数解析

- <strong>Rank</strong>决定场数据的类型（标量还是向量）。

---

<a name="s-1a1b7a064"></a>

## Gas Reduce

### Tips

- 将一个场的数据简化为单个常数的微求解器,简而言之就是可以求某个场的最大值或最小值这些.
- 需要注意:该微解算器应尽量放在其它微解算器之前.

### 重要参数解析

- <strong>Reduction</strong>决定求最大值还是最小值亦或其它值.
- <strong>Source</strong>填入需要求解的场名.
- <strong>Dest Option</strong>决定求解出来的值存到哪里和叫什么名字,有一个固定格式:存储位置/存储名.好比:density/max,意思就是将求解结果存到density场的名下,数据名max.
- 主要设置参数如下:
  - ![重要参数解析](../../media/d6f0ddb9b1c9c6.png)
- 相应的求解结果可在Geometry Spreadsheet面板下查看.该列表的值还可直接被拖拽出去当作参数的表达式使用(注意选中左列表中的Options中的max去拖,不要选中density去拖).
  - ![重要参数解析](../../media/979401dd61520d.png)

---

<a name="s-fc18960d3"></a>

## Gas Shred

### Tips

- 仅在旧版解算器上被使用过,新版的shred功能已在底层被[Gas Disturb](#s-c22fdc35a)替代,只不过明面上还是叫shredding功能.

---

<a name="s-967029e0f"></a>

## Gas Target Force

### Tips

- 该节点通过构建一个引导烟雾朝向目标形状的力场，对烟雾施加与密度成比例的力，使得烟雾趋向于该目标形状运动。

---

<a name="s-5d78735f3"></a>

## Gas Turbulence

### Tips

- 一般用来制作比较大的扰乱效果.
- 大部分的选项卡及其参数均可参考[Gas Disturb](#s-c22fdc35a),参数解析里面主要说了下一些不同及需要注意的点.

### 重要参数解析

- <strong>Threshold Range</strong>：<strong>湍流Turbulence#^3e2366|Threshold Range</strong>
- <strong>Scale</strong>：控制湍流的整体强度.
- <strong>Swirl Size</strong>：控制噪波的频率,FQ=1/<strong>Swirl Size</strong>.
- <strong>Pulse Length</strong>：控制噪波变化的速度,值越大,速度越慢.
- <strong>Seed</strong>：并不是噪波的种子,而是控制了噪波的偏移.
- 稍不同于[Gas Disturb](#s-c22fdc35a),[Gas Turbulence](#s-5d78735f3)的<strong>Control</strong>选项卡提供了一些额外的控制功能.<strong>Control Influence</strong>可以决定该部分(选项卡)功能对整体湍流的贡献,默认0.5就是只会贡献一半的影响,0则代表不使用Control Field去影响湍流.
- <strong>Control Min</strong>和<strong>Control Max</strong>就是[Gas Disturb](#s-c22fdc35a)的<strong>Control Range</strong>被拆分开了.用法还是一样的.

---

<a name="s-107463154"></a>

## Gas Velocity Scale

### Tips

- 根据流体的当前速度或控制场来缩放流体速度，减慢或加快仿真运动。官方文档说这个节点是用来缩放流体速度的，这个说法比较含糊，很容易让人觉得就是加速或减速整体的模拟，实际上它不是对整体流体统一加速或减速，而是针对不同体素，不同烟雾，施加不一样的速度缩放，有可能有的烟雾加速，有的烟雾减速。实现烟雾运动膨胀不一致的效果。
- 下图左侧没有使用Gas Velocity Scale的Pyro模拟，右侧使用了。
  - [![Tips](../../media/f2eb18bc5492a8.jpg)](../../media/f2eb18bc5492a8.mp4) · [查看 MP4 · 2.3 MB](../../media/f2eb18bc5492a8.mp4)

### 结合参数面板和代码进行的解析：

- 全部代码：

```c
// Use Vector of Scalar field
#if `ch('vectorthreshold')` == 1
float threshold = length(v@thresholdfield);
#else
float threshold = f@thresholdfield;
#endif

// Deactive scale outside threshold range.
if ((!chi("scalebelowmin") && threshold < chf("infthresholdmin")) ||
    (!chi("scaleabovemax") && threshold > chf("infthresholdmax")))
    return;

float scale = 1;

// Fit Scale
scale = fit(threshold,chf("infthresholdmin"),chf("infthresholdmax"),0,1);

// Remap Scale
if (chi("remapscale"))
    scale = chramp("scaleramp",scale);

scale = fit(scale,0,1,chf("scalemin"),chf("scalemax"));

// Control Field
float control = 1;
if (chi("usecontrol"))
{
    control = fit(f@controlfield,chf("controlrangemin"),chf("controlrangemax"),0,1);
    if (chi("remapcontrol"))
        control = chramp("controlramp",control);
}

float timestep = @TimeInc * 24 * chf("timescale");
scale = pow(scale, timestep * control);
v@vel *= scale;
```

- 分块解释1：
  - ![结合参数面板和代码进行的解析：](../../media/7cbe915b5476be.png)

  ```c
  // Use Vector of Scalar field
  #if `ch('vectorthreshold')` == 1
  float threshold = length(v@thresholdfield);
  #else
  float threshold = f@thresholdfield;
  #endif
  ```
  - 这部分的代码的意思是：如果<strong>Threshold Field</strong>填入的是一个向量场，则将其数据转化为标量；填入的是标量场，则不处理。最终阈值threshold一定是一个标量，好比vel一定会被转化为speed（为了解释方便后续将直接使用默认参数，也就是vel、speed来说明，且这里的threshold其实就是speed）。
- 分块解释2：
  - ![结合参数面板和代码进行的解析：](../../media/067922787a752d.png)

  ```c
  // Deactive scale outside threshold range.
  if ((!chi("scalebelowmin") && threshold < chf("infthresholdmin")) ||
    (!chi("scaleabovemax") && threshold > chf("infthresholdmax")))
    return;
  ```
  - 这部分的意思很关键：下面两种情况满足其一都会直接退出return，不执行后续功能，分别是：
    1. 不启用<strong>Apply Scale Below Threshold Min</strong>，并且threshold小于<strong>Threshold Range</strong>的下限。
    2. 不启用<strong>Apply Scale Below Threshold Max</strong>，并且threshold大于<strong>Threshold Range</strong>的上限。
  - 一般情况下这两个勾都会勾上，也就是!chi("scalebelowmin")和!chi("scaleabovemax")都是不成立的，也就不会直接return，会继续执行后续操作。
  - 在去勾的情况下，!chi("scalebelowmin")和!chi("scaleabovemax")成立，则会对比threshold和range的上下限，threshold不在范围内的体素也会直接return。应用到speed上就是：过快的或过慢的烟雾都将直接return，不执行后续，还是按其原本的速度运动，如此一来就只有中间速度的烟雾会受到影响。为了避免这种情况，官方建议我们在去勾的情况下应保证speed在range范围内，这样才能对烟雾正确产生作用。
  - 不过我们一般都是选择勾选的，所以都不会直接return，我们主要关注其后续的操作。
- 分块解释3：
  - ![结合参数面板和代码进行的解析：](../../media/dd8e6735395a67.png)

  ```c
  float scale = 1;

  // Fit Scale
  scale = fit(threshold,chf("infthresholdmin"),chf("infthresholdmax"),0,1);

  // Remap Scale
  if (chi("remapscale"))
    scale = chramp("scaleramp",scale);

  scale = fit(scale,0,1,chf("scalemin"),chf("scalemax"));
  ```
  - 这部分用于完成对数据的缩放，具体分四步：
    1. 创建一个用于缩放的缩放因子scale，初始化为1。
    2. 将threshold从range的范围映射到0-1。默认参数的意思就是：speed≤0的体素缩放因子为0，speed≥25的体素缩放因子为1。
    3. 若勾选**Remap Scale Range**，则使用ramp重映射scale的范围，默认的ramp图相当于不作改变，我们可以调整ramp曲线，重映射范围。
    4. 第三次映射，我们将scale从0-1映射到0.5-2（默认参数为1，这里为了凸显差别，我们修改了scale的上下限）。修改后的参数意思为：speed≤0的体素缩放因子为0.5，speed≥25的体素缩放因子为2。也就是让速度慢的速度更慢，而速度快的也会更快。
  - 当然这时，缩放因子scale还没有被运用到原数据上。

- 分块解释4：
  - ![结合参数面板和代码进行的解析：](../../media/3bf4e67c37337e.png)

  ```c
  // Control Field
  float control = 1;
  if (chi("usecontrol"))
  {
    control = fit(f@controlfield,chf("controlrangemin"),chf("controlrangemax"),0,1);
    if (chi("remapcontrol"))
        control = chramp("controlramp",control);
  }

  float timestep = @TimeInc * 24 * chf("timescale");
  scale = pow(scale, timestep * control);
  v@vel *= scale;
  ```
  - 这部分功能类似于[Gas Disturb](#s-c22fdc35a)的控制场，相当于在基础功能上在多添加一次效果调整，且该段代码末尾才将整个调整，整个影响，所有功能应用到速度vel上。
  - 默认参数的意思大概为：新建一个控制因子control，赋值为1；使用temperature场作为控制场，temperature≤0的体素控制因子为0，temperature≥1的体素控制因子为1；使用ramp重映射控制因子control的范围；调整时间缩放（默认不缩放）；然后以缩放因子scale为底，控制因子control为幂，指数倍的放大或缩小scale的值（这样做的结果就是：温度较低的或较高的将获得更强烈的效果）；最终速度场vel将按照体素自身的缩放因子放大或缩小一定的值。
- 整个参数面板和整段代码有几个需要注意和优化的点：
  - 下图这里是scale第三次映射，但它默认接受的映射范围是0-1，也就是只考虑上游ramp映射的0-1的范围，但是我们可能ramp出0-1范围以外的结果，可能是0-10，也可能是5-20等等。我的理解是：官方希望我们在ramp这里只作一些贝塞尔曲线这样的工作。当然我们也是可以手动修正这段代码的，使得结果更加程序化。
    - ![结合参数面板和代码进行的解析：](../../media/3725df8980dfd9.png)
  - 下图这里可以看出，该节点默认希望我们修改速度场，但其实我们能够控制改变的不止速度，我们可以修改成任意我们想要改变的场名，只不过需要修改内部代码。
    - ![结合参数面板和代码进行的解析：](../../media/e81d5fe6a52d83.png)
    - 通过窥见节点内部（如下二图），我们可以知道，v@vel来自于<strong>Bindings</strong>下的<strong>Velocity Field</strong>。
      - ![结合参数面板和代码进行的解析：](../../media/c67133be268995.png) ![结合参数面板和代码进行的解析：](../../media/23d3aeb269ff67.png)
  - 该节点还提供自动计算当前帧速度场最大最小值的功能，只不过在使用该功能时需要注意，尽量在禁用该节点的情况下使用自动计算，因为这样可以避免最值受到其自身功能的影响。
    - ![结合参数面板和代码进行的解析：](../../media/76c82303d742e9.png)

---

<a name="s-7d988bb25"></a>

## Gas Wind

### Tips

### 重要参数解析

- <strong>Turn Speed</strong>流体方向转向风向的速率.
- <strong>Join Speed</strong>流体速度匹配风速的速率.

### 常用流程及设置

- 情况一:给风力设置一个影响范围.
  1. 进入[Gas Wind](#s-7d988bb25)的内部VOP模块,接入下图三个节点,并将fit设置为:从(2,5)映射到(0,1).这样就能实现只让位置高于2的体素烟雾受到风力的影响,而且2到5米位置的风力有一个线性过度.
  - ![常用流程及设置](../../media/3bb2bb4886165b.png)
  - ![常用流程及设置](../../media/d1de08f6a68ddb.png)

返回主章　[Pyro烟火与微解算器深度指南](../05A-Pyro烟火与微解算器深度指南.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
