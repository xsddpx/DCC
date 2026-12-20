[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Vellum 属性表与课程笔记

[Vellum 常用属性](#s-ba8a560e1) · [Vellum attributes](#s-d184c8ece) · [Vellum](#s-358af8574) · [Vellum-LY](#s-96da28845) · [运行中修改约束](#s-d7e236832)

<a name="s-ba8a560e1"></a>

## Vellum 常用属性

<a name="s-ce0b477c2"></a>

### Setup Attributes预设属性

- 此部分属性可预先创建，以作用于Vellum Constraints SOP节点

```c
v@materialuv           //用于确定各向异性的经纬方向
v@materialW            //用于决定四面体纤维的收缩方向
f@density              //密度，用于决定质量
f@stretchstiffness     //伸缩刚度
f@stretchdamping       //伸缩阻尼比
f@bendstiffness        //弯曲刚度
f@benddamping          //弯曲阻尼比
```

<a name="s-b8fbcbaec"></a>

### Sim Attributes:模拟<strong>几何</strong>属性

- 几何体在模拟时被视为粒子，因此的所有POP属性都适用。

```c
//Dynamics:parameters动力学：参数
f@dragnormal        //法向阻力缩放系数
f@dragtangent       //切向阻力缩放系数
f@inertia           //
i@weld              //和当前点焊接在一起的点的编号，值为-1意味着没有被焊接
i@branchweld        //当它被强制分割点以进行头发模拟时，由Hair约束创建
i@collisionweld     //按需生成以向detangle算法提供单个焊缝
f@friction          //缩放静摩擦力的大小
f@dynamicfriction   //动态摩擦的缩放比例
f@pressurescale     //缩放每个点上的压力约束

//Dynamics:state动力学：状态
v@P                 //点在当前帧的位置
v@pprevious         //对于一阶积分，前一帧的位置
v@plast             //对于二阶积分，前两帧的位置
v@v                 //点在当前帧的速度
v@vprevious         //对于一阶积分，前一帧的速度
v@vlast             //对于二阶积分，前两帧的速度
p@orient            //点在当前帧的方向
p@orientprevious    //对于一阶积分，前一帧的方向
p@orientlast        //对于二阶积分，前两帧的方向
p@w                 //点在当前帧的角速度
p@wprevious         //对于一阶积分，前一帧的角速度
p@wlast             //对于二阶积分，前两帧的角速度
i@stopped           //用于固定点（0=自由，1=无法位移可旋转，2=无法旋转可位移，3=无法旋转或位移）
i@dead              //值为1的点，其自身和任何与之关联的约束都将被删除

//Collision碰撞
f@pscale            //用于确定布料的厚度或每个粒子的半径
i@layer             //表示属于不同层的布料。 数字越大表示层数越高，控制碰撞的优先级
i@disableself       //值为0表示该点将使用自碰撞，值为1或其他值表示禁用碰撞
i@disableexternal   //值为0表示该点将使用外部碰撞，值为1或其他值表示禁用碰撞
f@overlap_self      //存储原始pscale的重叠量
f@overlap_external  //存储原始pscale的重叠量
s@collisionignore   //存储对象和碰撞组不碰撞的模式，默认值为空字符，意味着启用所有碰撞，若要禁用所有碰撞，可使用`*`
s@collisiongroup    //给出该点所属的碰撞组

//Targeting目标
s@target_path       //任何引脚的目标路径（当在Vellum源中设置目标参数时）
i@target_pt         //任何引脚的目标点编号（当在Vellum源中设置目标参数时）
i@pintoanimation    //如果为1，则固定点的位置将更新以匹配目标几何的点位置
i@gluetoanimation   //如果为1，则位置和方向都会匹配更新
f@targetweight      //使用0-1的权重值影响固定点的强度

//Breaking打破
f@breakthreshold    //断裂焊缝和分支焊缝的阈值。如果小于0，则不会发生中断，所以可以给一个负值强制让其不可断裂。注意这是模拟几何点上的属性
s@breaktype         //阈值的参照方式'stretchstress'、'bendstress'、'stretchdistance'、'stretchratio' 或 'bendangle'

//Pressure压力（当一个点是压力约束的一部分时，这些属性保存在约束更新期间计算的值）
v@pressuregradient  //沿着最大体积增益方向向外指向的向量。可用于指定气球破碎时碎片的运动方向
i[]@volumepts       //包含计算体积属性所需的点数组
i@volume            //与pressure约束的f@restlength值进行比较

//Internal worker variables内部运作变量(避免每帧删除/添加属性)
f@dP                //约束位移。可能是上次迭代的
f@dPw               //约束权重。可能是上次迭代的
s@patchname         //标识模拟中每个生成的面片，以便可以更新/替换它

```

<a name="s-e471391f1"></a>

### Sim Constraints Attributes: 模拟<strong>约束</strong>属性

- 约束有多种类型，因此这些变量的含义通常取决于约束类型，不同的类型可能有不同的用处和解释。通常是图元层级上的属性，不在基元上的属性我会特别注明。

```c
//Dynamics:parameters动力学：参数
s@constraint_tag        //创建约束的节点的名称
f@dampingratio          //在评估约束时，阻尼通过释放能量来减少抖动。高于0.1可能会阻止约束收敛。必须使用小于1的值
f@restlength            //约束的初始“距离”。单位是可变的。距离约束使用距离，弯曲约束使用以度为单位的角度，体积和压力约束使用体积
f@restlengthorig        //f@restlength的原始数据备份
p@restvector            //方向约束需要一个静止方向，所以在这里存储一个四元数。该向量还用于存储pin约束的目标位置，及其它用处
v@rest                  //约束几何原始点的位置，由shapematch来使用。这是一个属于约束几何的点层级属性
f@stiffness             //约束的刚度
f@compressstiffness     //压缩刚度
f@stiffnessdropoff      //负值表示衰减递减，正值表示衰减增加。对于拉伸约束，该值以长度为单位；对于弯曲约束，它以度数存储
f@stiffnessscaled       //约束求解中使用的有效刚度值
f@stiffnessdropoffmin   //如果该属性存在且大于0，则在计算时其值将用作最小刚度
s@type                  //约束的类型
s@type = 'distance'     //显示几何中的每条边都被转换为保持该边长度的距离约束
s@type = 'stitch'       //使用距离约束将同一几何体中的点缝合在一起。 这些点实际上不需要通过几何连接。 这对于保持夹克闭合或防止口袋飘动很有用
s@type = 'branchstitch' //分支缝合
s@type = 'ptprim'       //点到位置的距离约束
s@type = 'bend'         //四点的弯曲约束
s@type = 'trianglebend' //每对三角形（或隐含三角形，如果输入为四边形或更高）创建一个约束，以保持三角形之间的初始二面角
s@type = 'angle'        //三点的弯曲约束
s@type = 'tetvolume'    //四面体体积约束
s@type = 'pressure'     //由Define Pieces参数确定的每个块存储其原始体积，并建立一个多点约束来维持它
s@type = 'attach'/'pin' //将点固定到某个世界空间位置
s@type = 'attachnormal' //固定位置的同时固定方向
s@type = 'pinorient'    //钉固位置的同时钉固方向
s@type = 'bendtwist'    //hair的扭转约束
s@type = 'stretchshear' //hair的距离和弯曲约束
s@type = 'tetfiber'     //四面体纤维约束
s@type = 'triarap*'     //三角形上的ARAP拉伸约束
s@type = 'tetarap*'     //四面体上的ARAP拉伸约束

//Dynamics:state动力学：状态
f@stress                //约束所施加的应力量（由Vellum求解器更新）

//Sliding滑动
f@slidingrate           //滑动速率。对于Attach to Geometry和Stitch Points这两个约束预设，约束的附着点将以这个速率在附着目标的表面上滑动，值1代表附着点与被约束点的速度相匹配
s@target_group          //目标组，指定附着目标的哪些部分可以被附着
s@slidingattrib         //如果设置了一个点属性来缩放速率，那么它的名字存储在s@slidingattrib中
s@attribpromote         //提升属性值缩放比例的方法存放在s@attribpromote

//Breaking打破
f@breakthreshold        //打破约束的阈值。如果小于0，则不会发生中断，所以可以给一个负值强制让其不可断裂。注意这是约束几何基元上的属性
s@breaktype             //阈值的参照方式'stretchstress'、'bendstress'、'stretchdistance'、'stretchratio' 或 'bendangle'

//Plasticity可塑性
f@plasticthreshold      //将可塑性应用于约束的阈值。可以为负，例如-0.1表示当前长度相对于f@restlength变形超过10%时发生塑性
f@plasticrate           //可塑性应用的速率，值为0则相当于禁用可塑性
f@plastichardening      //如果>1，则约束的刚度将以f@plasticrate指定的速率缩放得更高；如果<1，它将被缩小
f@plasticflow           //约束发生的塑性流动量存储在

//Targeting目标
i@matchanimation        //如果设置为1，solver会查找被约束点的s@target_path和i@target_pt，并将约束p@restvector更新到指定的点位置，这样被钉固的点就会跟随目标动画

//Internal worker variables内部运作变量
v@L                     //约束完成的工作量，可能沿不同的刚度或压缩刚度轴。通常，您应该改用f@stress属性来确定约束所做的工作量
i@pts                   //受此约束影响的点的序号数组
```

^d77199

<a name="s-394959171"></a>

### 流体和沙粒

```c
i@isgrain           //值为1会使粒子表现得像谷物，0表现得像布
f@attractionweight  //关闭时粒子自然粘在一起的程度，零禁用聚集
```

---

<a name="s-d184c8ece"></a>

## Vellum attributes

- [https://www.sidefx.com/docs/houdini/vellum/vellumattributes.html](https://www.sidefx.com/docs/houdini/vellum/vellumattributes.html)
- Type

---

<a name="s-d27ec28d5"></a>

#### 初始设置属性（Setup）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `vector` | `materialuv` | (Point) 由 [Planar Patch](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatch.html) 或 [Planar Patch from Curve](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatchfromcurves.html) 生成，用于确定布料各向异性的经纬方向。 |
| `float` | `bend`, `stretch` | [Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html) 中 `Scale by Attribute` 默认读取的缩放属性（建议 `0..1`，按指数映射生效）。 |

<a name="s-7c4bc986c"></a>

#### 解算属性：几何体（Geometry）

> 几何体点同样被视为粒子，因此所有 [POP 属性](https://www.sidefx.com/docs/houdini/dopparticles/attributes.html)均适用。

<a name="s-325333847"></a>

##### 动力学参数

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `dragnormal`, `dragtangent` | (Point) 控制风阻沿法向（迎风）与切向（顺风）的缩放比例；对毛发而言分别代表垂直与沿毛发方向。风力总强度由 `airresist` 控制。 |
| `float` | `inertia` | (Point) 粒子对毛发旋转约束的转动惯量；设为 `0` 时粒子不旋转。 |
| `integer` | `weld`, `branchweld`, `collisionweld` | (Point) 默认 `-1`（`1` 或指向自身表示未焊接到他点，但仍可被他点焊接）。值为目标点号（若存在 `@id` 则为点 ID）。`@weld` 供用户使用，`@branchweld` 用于毛发分叉拆点，`@collisionweld` 供防缠绕算法临时焊接。 |
| `float` | `friction`, `dynamicfriction` | (Point, Detail) 静摩擦与动摩擦缩放系数；两物体接触时系数相乘（如双方均为 `0.5` 则实际摩擦为 `0.25`）。 |
| `float` | `pressurescale` | (Point) 逐点缩放 Pressure 气压约束强度（`0..1`）；可用于局部充气效果，但单侧接近 `0` 可能导致未固定气球受力失衡。 |

<a name="s-8930f44b1"></a>

##### 动力学状态

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `vector` | `P`, `pprevious`, `plast`, `v`, `vprevious`, `vlast` | (Point) 二阶求解所需的前一帧（`previous`）与前两帧（`last`）位置和速度。 |
| `point`, `vector` | `orient`, `orientprevious`, `orientlast`, `w`, `wprevious`, `wlast` | (Point) 毛发所需的点朝向四元数及角速度（含前两帧缓存）。 |
| `integer` | `stopped` | (Point) 标准 POP 属性，Vellum 同样识别（休眠/唤醒与可释放固定点常用此属性而非将 `mass` 设为 0）。按位控制位置与旋转：`0`=完全自由；`1`=锁定位置、可旋转；`2`=锁定旋转、可移动；`3`=位置与旋转均锁定。 |
| `integer` | `dead` | (Point) 设为 `1` 时从模拟中移除该点及关联约束，可用 ![Dynamics: state](../../media/8f5f48c1c33eb1.svg) [POP Kill](https://www.sidefx.com/docs/houdini/nodes/dop/POPkill.html) 设置。 |

<a name="s-92b493e1f"></a>

##### 碰撞（Collision）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `pscale` | (Point) 点碰撞半径；三角形角点按 `pscale` 球体、边按锥管、面心按斜面加厚计算碰撞厚度。 |
| `integer` | `layer` | (Point) 碰撞软优先级，仅比较大小关系而非差值幅度。 |
| `integer` | `disableself`, `disableexternal` | (Point) `0` 表示**启用**自碰撞/外部碰撞，`1`（或非零）表示禁用；边/面只要有任一点禁用即整条边/面禁用。自动防穿插按位操作：`0→2` / `1→3` 为自动禁用，恢复时清掉第 2 位（`2→0`、`3→1`）。因此手动强制禁用设 `1`，若不确定是否仍穿插想延迟恢复可设 `2`。 |
| `float` | `overlap_self`, `overlap_external` | (Point) 默认 `10000`，记录初始穿透重叠量以扣减有效 `pscale`，防止首帧爆炸（厚度可视化呈青色）；随点分离逐步减小并恢复正常厚度。 |
| `string` | `collisionignore` | (Point) 默认空串（允许所有碰撞），填 `*` 禁用全部碰撞；支持通配符（如 `foo*`，暂不支持 `* ^foo` 排除写法）。当前 Vellum 对象名为 `self`，地面为 `groundplane`，三号口外部碰撞为 `external`（打包图元读 `objname`）；可用 `对象名/碰撞组`（如 `external/bar`）精确匹配。 |
| `string` | `collisiongroup` | (Point) 默认空串，指定该点所属碰撞组名，与 `collisionignore` 匹配时跳过碰撞。 |

<a name="s-c4ac40d44"></a>

##### 目标跟随（Targeting）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `string`, `integer` | `target_path`, `target_pt`, `pintoanimation`, `gluetoanimation` | (Point) 在 [Vellum Source](https://www.sidefx.com/docs/houdini/nodes/dop/vellumsource.html) 设置 Target 时的目标路径与点号；`pintoanimation=1` 同步位置，`gluetoanimation=1` 同时同步位置与朝向。 |
| `float` | `targetweight` | (Point) `0..1` 权重，控制固定点跟随强度。 |

<a name="s-28cb1797e"></a>

##### 断裂（Breaking）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float`, `string` | `breakthreshold`, `breaktype` | (Point) 焊接点断裂阈值及判定指标（`stretchstress`、`bendstress`、`stretchdistance`、`stretchratio`、`bendangle`）；阈值 `< 0` 时不断裂。 |

<a name="s-d1222178e"></a>

##### 气压（Pressure）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `vector`, `integer` | `pressuregradient`, `volumepts`, `volume` | (Point) Pressure 约束求解期间写入：`pressuregradient` 指向体积增大最快的法向方向，`volumepts` 与 `volume` 用于汇总体积并与约束 `restlength` 比较。 |

<a name="s-c8a9f5e59"></a>

##### 内部工作变量

为避免逐帧增删属性带来开销，求解器会保留少量内部工作属性：

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `dP`, `dPw` | (Point) 上次迭代的约束位移与权重（通常已过时）。 |
| `string` | `patchname` | (Point) 标识模拟中生成的每个 Patch，便于更新或替换。 |

<a name="s-ec526f2e5"></a>

#### 解算属性：约束（Constraints）

约束属性通常位于 **Primitive 层级**，具体含义取决于约束类型。

##### 动力学参数

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `dampingratio` | (Prim) `0..1` 阻尼比，用于消耗系统能量；高于 `0.1` 往往导致约束难以收敛。 |
| `float` | `restlength`, `restlengthorig` | (Prim) 约束初始静止量（距离约束为长度、弯曲为角度、体积/气压为体积）；求解仅读取 `restlength`，`restlengthorig` 便于直接做缩放动画。 |
| `point` | `restvector` | (Prim) 朝向约束存静止四元数，Pin 约束存目标位置，点面约束存图元 UV。 |
| `vector` | `rest` | (Point) `shapematch` 约束使用的静止空间原始点位。 |
| `float` | `stiffness` | (Prim) `0..1e10` 约束刚度；迭代次数有限时极高刚度未必能完全收敛。 |
| `float` | `compressionstiffness` | (Prim) `0..1e10` 压缩方向刚度。 |
| `float` | `stiffnessdropoff`, `stiffnessscaled`, `stiffnessdropoffmin` | (Prim) 刚度衰减距离（拉伸用长度单位，弯曲用角度）：负值表示离开静止态后从满刚度衰减到 0，正值表示从 0 递增到满刚度。生效后的实际刚度存于 `stiffnessscaled`，`stiffnessdropoffmin`（>0）为最小刚度下限。 |
| `string` | `type` | (Prim) 约束类型：`distance`/`stitch`/`branchstitch`（距离/缝合/分叉焊缝）；`ptprim`（点到图元最近位置，![Dynamics: parameters](../../media/8d254ce581c523.svg) [Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html) 生成，`restvector` 存 UV）；`bend`（四点跨边折角）；`trianglebend`（三点折线弯曲）；`angle`（三点二面角，用于 String）；`tetvolume`（四面体体积）；`pressure`（封闭网格气压体积）；`attach`/`pin`（固定到空间位置，前者每子步更新、后者按 `matchanimation` 更新）；`attachnormal`（启用 Tangent Stiffness 时按 `restdir` 对齐目标法线）；`pinorient`（锁定朝向）；`bendtwist`（毛发扭转）；`stretchshear`（毛发拉伸+剪切）；`tetfiber`（沿 `materialW` 方向纤维压缩）；`triarap`/`tetarap*`（三角形/四面体尽量保持刚性拉伸）；`shapematch`（依据点属性 `rest` 维持整体形状）。 |

##### 动力学状态

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `stress` | (Prim) 当前约束承受的应力值。 |

<a name="s-541383d9a"></a>

###### 滑动（Sliding）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float`, `string` | `slidingrate`, `target_group`, `slidingattrib`, `attribpromote` | (Prim) 目标点沿 `target_path` / `target_group` 表面滑动的速率，以及用于缩放速率的点属性名（`slidingattrib`）与提升方式（`attribpromote`）。 |

###### 断裂（Breaking）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float`, `string` | `breakthreshold`, `breaktype` | (Prim) 约束断裂阈值及指标（`stretchstress`、`bendstress`、`stretchdistance`、`stretchratio`、`bendangle`）；`< 0` 不断裂。 |

<a name="s-e8532f37e"></a>

###### 塑性形变（Plasticity）

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `float` | `plasticthreshold`, `plasticrate`, `plastichardening`, `plasticflow` | (Prim) 超过阈值后以 `plasticrate` 将 `restlength` 改向当前状态（设 `plasticrate=0` 即可禁用）；`plastichardening > 1` 同步硬化，`< 1` 软化；累计塑变量记录在 `plasticflow`。拉伸约束阈值设负值表示按比例判定（如 `-0.1` 表示形变超 10% 触发）。 |

###### 目标动画跟随

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `integer` | `matchanimation` | (Prim) 对 Pin 约束设为 `1` 时，求解器按 `target_path` 与 `target_pt` 实时更新 `restvector` 以跟随目标动画。 |

###### 内部工作变量

| 类型 | 属性名 | 说明 |
| --- | --- | --- |
| `vector` | `L` | (Prim) 约束沿各刚度轴所做的功；日常检测受力强度优先使用 `stress`。 |
| `integer` | `pts` | (Prim) 该约束影响的点号数组。 |

---

<a name="s-358af8574"></a>

## Vellum 官方文档目录

参考主页：[SideFX Vellum 文档](https://www.sidefx.com/docs/houdini/vellum/index.html)（基于位置动力学 PBD 的布料、毛发、颗粒、流体与软体解算体系）。

---

<a name="s-3333a05ac"></a>

#### 概览

- [Vellum 概览](https://www.sidefx.com/docs/houdini/vellum/overview.html)

<a name="s-6169afc01"></a>

#### 布料（Cloth）

- [断裂与撕裂](https://www.sidefx.com/docs/houdini/vellum/breaking_tearing.html) · [裁片与垂坠](https://www.sidefx.com/docs/houdini/vellum/paneling_draping.html) · [布料模拟](https://www.sidefx.com/docs/houdini/vellum/clothsimulation.html) · [质量与厚度计算](https://www.sidefx.com/docs/houdini/vellum/mass_thickness.html) · [高低模工作流](https://www.sidefx.com/docs/houdini/vellum/lowreshighres.html) · [高速运动布料](https://www.sidefx.com/docs/houdini/vellum/quickmovingcloth.html) · [可下载布料预设](https://www.sidefx.com/docs/houdini/vellum/fabric.html)

<a name="s-05d2ae70f"></a>

#### 软体（Softbody）

- [Vellum 软体](https://www.sidefx.com/docs/houdini/vellum/softbody.html) · [软体塑性形变](https://www.sidefx.com/docs/houdini/vellum/softbody_plasticity.html)

<a name="s-6441b55ab"></a>

#### 流体（Fluid）

- [流体搭建](https://www.sidefx.com/docs/houdini/vellum/fluidsetups.html) · [发射方式](https://www.sidefx.com/docs/houdini/vellum/fluidemission.html) · [发射方向](https://www.sidefx.com/docs/houdini/vellum/fluiddirection.html) · [流体排错](https://www.sidefx.com/docs/houdini/vellum/fluidtips.html) · [多相混合](https://www.sidefx.com/docs/houdini/vellum/fluidphases.html) · [流体与软体交互](https://www.sidefx.com/docs/houdini/vellum/fluidsoftbodies.html) · [流体网格化](https://www.sidefx.com/docs/houdini/vellum/fluidsurfacing.html) · [Vellum 流体 vs FLIP](https://www.sidefx.com/docs/houdini/vellum/vellumvsflip.html)

<a name="s-61ed10966"></a>

#### 约束（Constraints）

- [缝合与滑动约束](https://www.sidefx.com/docs/houdini/vellum/slidingconstraints.html) · [塑性](https://www.sidefx.com/docs/houdini/vellum/plasticity.html) · [三角形与四面体 ARAP 拉伸](https://www.sidefx.com/docs/houdini/vellum/arap.html) · [动画气压约束](https://www.sidefx.com/docs/houdini/vellum/pressure.html) · [动态约束](https://www.sidefx.com/docs/houdini/vellum/dynamicconstraints.html) · [形状匹配 Shape Matching](https://www.sidefx.com/docs/houdini/vellum/shapematching.html)
  Create rigid-body-like Vellum objects through packed spheres.
- [Constraint Browser pane](https://www.sidefx.com/docs/houdini/ref/panes/constraintbrowser.html)

<a name="s-eb41fdbb2"></a>

#### COLLISIONS

- [Collisions](https://www.sidefx.com/docs/houdini/vellum/collisions.html)
- [Fixing intersecting collision geometry](https://www.sidefx.com/docs/houdini/vellum/intersect.html)
- [Varying friction](https://www.sidefx.com/docs/houdini/vellum/varyingfriction.html)

<a name="s-6052c880c"></a>

#### ADVANCED

- [Setting up a 64-bit solve](https://www.sidefx.com/docs/houdini/vellum/64bit.html)
- [Vellum attributes](https://www.sidefx.com/docs/houdini/vellum/vellumattributes.html)
- [Tips and troubleshooting](https://www.sidefx.com/docs/houdini/vellum/vellumtips.html)

---

<a name="s-96da28845"></a>

## Vellum-LY

![Vellum-LY](../../media/1f4f90ee4dbb3a.png)

<a name="s-31070f440"></a>

#### vellum概述及传统dop内的vellum模拟

1. pack-color-unpack 可以整体赋予同一颜色
2. 可以识别`v`
3. vellum source可以设置为持续输入或一次输入
4. [pin 的permanent对应的是@mass=0](#p-55495f4059)
5. [pin 的stopped对应的是@stopped=1](#p-55495f4059)
6. 多个vellumsource可以在solver中merge
7. [vellum glue](05B-2-拉伸、弯曲与约束分类.md#p-4f51de2b29)
8. dop import field：<strong>dep network</strong>(dopnet)+<strong>dop  node</strong>(vellumobject)

<a name="s-9605bf06e"></a>

#### vellum cloth中stretch与bend重点参数讲解

1. stiffness类型：

   No scaling
   Scale by Attribute
   Scale by value
   Scale by both
2. Damping Ratio:能量衰减波形震荡的振幅和频率
3. Rest Angle Scale:0代表没有夹角，数值越大角度越小
4. [参阅 2. rest length scale与stiffness密切相关，效果=re](#p-aa06b47644)

<a name="p-bee6819915"></a>

<a name="s-8697853da"></a>

#### vellum cloth中drag及pin讲解和案例应用

1. cloth中的normal drag和tangent drag与面法线有关，面法线不能修改[^n52-1]
2. pin 的permanent和stopped的match animation使用geometry属性i@`gluetoanimation`
<a name="p-55495f4059"></a>

   而soft的match animation使用constraint属性i@`matchanimation`[^n52-2]

<a name="s-ec8d2d5e5"></a>

#### 094/5.vellum pin to target详解

1. compression stiffness压缩刚性：粒子的硬度
   默认不勾选代表硬度最大
   0代表硬度最小，粒子可以完全重叠
2. stiffness dropoff硬度衰减阈值
   decreasing:一旦超过阈值stiffness就从设定值<strong>变小</strong>到min stifness
   increasing :一旦超过阈值stiffness就从min stifness[^n52-3]<strong>变大</strong>[^n52-4]到设定值[^n52-5]
3. soft模式可以与碰撞体进行交互
4. vellum solver-advanced-target可以选择pin的target目标
5. pin to target -stretch- velocity blend

<a name="s-cc238159f"></a>

#### vellum configure balloon详解

1. @type=pressure 只有一个primitive
2. rest length scale与stiffness密切相关，效果=rest length scale\*stiffness \*@pressurescale[^n52-6] <a name="p-aa06b47644"></a>

备注[^n52-7]

<a name="p-7fa69882ba"></a>

> 💡 当使用wrangle把point属性转移到primitive时，不是使用每个primitive周围point属性的平均值而是根据一对一传递
> primitive{@ptnum}：仅执行primnum次，在当前primitive中执行vertexindex为0的那个point;

> point{@primnum}：执行ptnum次，在当前point中执行primnum最小的那个primitive

> 1. Run Over决定了遍历次数，如果primnum和ptnum不一致，就应该思考两者的对应关系，把ptnum转换成primnum相关的数据，两者必须一一对应才能正确执行，绝非平均
> 2. 例如右侧遍历primitive，此时的@ptnum对应的是每个primitive中vertex=0所在点的@ptnum

> ![vellum configure balloon详解](../../media/62e3b88d538c33.png)

<a name="s-a11323ded"></a>

#### 097.[vellum attach to geometry](05B-2-拉伸、弯曲与约束分类.md#p-80ca60a6f1)详解

- target geometry：在sop中默认为第三端口，在dop中需要指定path
- dop中使用一般都会打开create constraints为Each Frame，否则就与sop作用一样了

<a name="s-c067a734c"></a>

#### vellum充气欢乐小马案例

- 使用双重PIN-soft，第一重根据脚底生成mask引用PIN，第二重使用breaking在碰撞后断开PIN
- 使用pressure在碰撞后充气
- gravity改为向上

![vellum充气欢乐小马案例](../../media/4056520b7df15b.png)

<a name="s-81d9c5ced"></a>

#### vellum行走的气球小马案例

<a name="p-cc55e58e0a"></a>

<a name="s-0667e8004"></a>

##### <strong>scatter的5种方式</strong>

1. `scatter`
   - 表面撒点，继承属性
   - 内部撒点（不均匀）
     POLYGON-&gt;FOG-&gt;SCATTER
2. `point from volume`
   内部撒点（均匀）,不继承属性
3. [pyro source](05A-5-Pyro源、栅格化与后处理.md#p-64b1dd4dcf)
   包含scatter和point from volume，自动生成@pscale
4. [参阅 Vellum Configure Grain](#p-dd5f853362)
5. `Grain Source`
<a name="p-9a568ac7fd"></a>

   主要配合[POP Grain](05-3-POP解算、体积平流与粒子属性.md#p-c335f8e1b2)使用，自动生成@pscale
   - point separation:生成的任意两个点之间的最小距离（直径），因此@pscale就是这个距离的一半
   - Explicit constraints：可以生成显性约束（一般都是隐性约束） <a name="p-92ee173d85"></a>

<a name="s-5e6c4ef21"></a>

##### 案例

- 撒点成小球后，通过每个小球的最近点[attach to geometry](05B-2-拉伸、弯曲与约束分类.md#p-80ca60a6f1)然后充气
- <strong>查找polygon A距离B最近的点</strong>
  1. 使用[foreach](02-4-复制朝向、区域打包与循环.md#s-4b1bffa71)遍历每一个小球
  2. 使用mask from geometry计算距离B表面的mask
  3. 使用[promote](#p-7fa69882ba)把mask最大值转移到detail上
  4. 使用wrangle比对[point](01-3-参数引用、表达式与文件名.md#p-f2feb8b3d5)mask\=\=detail mask，是的话[@group_in](04-1-Wrangle、VOP与变量作用域.md#p-3826b07d03)=1;

     [Autobind Groups by Name](04-1-Wrangle、VOP与变量作用域.md#p-3826b07d03)

![案例](../../media/71e14fb480aa72.png)

<a name="s-0d1216a82"></a>

#### vellum小球撞击组成文字案例及Sop属性控制dop的本质

[参阅 Properties](05B-2-拉伸、弯曲与约束分类.md#p-e28aabd9c4)

- 使用source发射球体后attach到地面，把SOP的mask传递到DOP constraint primitive上，控制pressure 的restscale变大
- Sopsolver:可以把SOP的信息传递到dop中
  需要把Data Name改为ConstraintGeometry

[参阅 Object merge:可以把其他位置的SOP信息传递到本SOP中](#p-331e803b5d)

![vellum小球撞击组成文字案例及Sop属性控制dop的本质](../../media/1292d32e4d7518.png)

<a name="p-c7c732e280"></a>

<a name="s-84f31a1f9"></a>

#### 非常重要的pyro source spread属性生长详解

- 有了温度燃料就会燃烧，燃烧后又会释放温度，周而复始
  - Burn:正在燃烧的部分
  - Total Burn：已经燃烧的部分
  - Temperature:温度，当冷却为0时，温度永远不会降低
- Object merge:可以把其他位置的SOP信息传递到本SOP中 <a name="p-331e803b5d"></a>
- SOP Solver：可以把其他位置的SOP信息传递到本DOP中

  pyro source spread双击后默认就是处在sopsolver中的

<a name="p-278f0f69f0"></a>

<a name="s-fe626e04a"></a>

#### vellum grain详解及应用

- `Vellum Configure Grain` <a name="p-dd5f853362"></a>
  - 在GEO中添加@isgrain和@mass属性
  - 内部使用了particle-sprite节点
  - 内部使用了[Grain Source](#p-9a568ac7fd)节点
- vellum Solver-Advanced-Grain Collisions-<strong>Assume Uniform Radius</strong>
<a name="p-aa8c95ba8f"></a>

  当grain的pscale不一样时需要取消勾选
- vellum Solver-Advanced-Grain Collisions-Repusion/Attraction Weight
  Grain之间的排斥力和吸引力系数
  - 需要与`Vellum Configure Grain`的Physical Attributes同参数配合
  - 没有排斥力的话会有穿插
  - 减小排斥或者增加吸引力都会类似湿沙子的特性
- vellum Solver-Advanced- Motion-Limit Accleration in Velocity Update
  限制加速度
- Vellum pack与Vellum unpack

<a name="s-fc4ac4cbd"></a>

#### vellum grain行走的沙人散落案例

<a name="s-4622ef96b"></a>

#### vellum grain沙滩爬行案例

<a name="s-30446c8e0"></a>

#### vellum fluid流体节点参数详解

<a name="s-3b495ff6f"></a>

#### vellum fluid模拟融化与持续发射流体

<a name="s-347379175"></a>

#### houdini毛发常用节点梳理讲解

<a name="s-c5a47eeea"></a>

#### vellum hair详解及案例应用(上)

<a name="s-017c02d19"></a>

#### vellum hair详解及案例应用(下)

<a name="s-4db804cdd"></a>

#### vellum hair及其他约束综合运用之网状撕裂

<a name="s-6622249e0"></a>

#### vellum hair网状撕裂流程改造升级(上)

<a name="s-7ff4cd1de"></a>

#### vellum hair网状撕裂流程改造升级(下)

<a name="s-e3874c1dd"></a>

#### vellum hair综合应用之多彩小马(上)

<a name="s-fdca6c9f0"></a>

#### vellum hair综合应用之多彩小马(下)

<a name="s-b166f158d"></a>

#### vellum glue 详解与案例应用

<a name="s-210b794a0"></a>

#### vellum glue与vellum hair结合案例

<a name="s-2aa799439"></a>

#### vellumdrape详解及houdini制作衣服流程及优缺点

<a name="s-d28a40283"></a>

#### vellum weld详解与案例应用

<a name="s-41bc75f2d"></a>

#### vellum stitch详解与案例应用

<a name="s-6c566b7f2"></a>

#### shapematch及vellumxformpieces详解及刚体的交互

<a name="s-ad5afdc5f"></a>

#### 用vellum制作刚体破碎_布料_流体的交互应用

<a name="s-6587a7bd4"></a>

#### 用vellum制作蛋壳破碎后流出蛋黄蛋白

<a name="s-0b666c6ea"></a>

#### vellum struts制作柔体动画及应用案例

<a name="s-8b871a715"></a>

#### vellum tetrahedral 柔体详解及应用案例

<a name="s-65724b4e5"></a>

#### vellum restblend详解及墙面剥皮案例

<a name="s-e7a8e5e76"></a>

#### vellum模拟破皮翘起被风吹走案例

<a name="s-dbd6d8679"></a>

#### vellum模拟超现实内卷案例

<a name="s-9c4be5e0c"></a>

#### vellum模拟磁带人吹散案例

<a name="s-3c5ec81f0"></a>

#### vellum中级卷之木头剥皮案例

<a name="s-d17369d67"></a>

#### vellum超级卷之花瓶剥皮动画(上)

<a name="s-b1d3d9efb"></a>

#### vellum超级卷之花瓶剥皮动画(下)

[^n52-1]: 面的法线是与面垂直的线

[^n52-2]: 注意不是LY讲的pintoanimation,而是统一改成了gluetoanimation

[^n52-3]: 有一种弹性的感觉

[^n52-4]: 有一种弹性的感觉

[^n52-5]: 有一种弹性的感觉

[^n52-6]: geometry的点@pressurescale默认为1，在dop中使用POP wrangle可以逐渐影响充气效果

[^n52-7]: 也就是只有一根线

---

<a name="s-d7e236832"></a>

## 运行中修改约束

在求解前用 Vellum Constraints 建立约束。要让刚度、静止长度或断裂条件随时间变化，在求解器内用 Vellum Constraint Properties 选定约束组并逐步修改。检查 Geometry 与 ConstraintGeometry 两路，确认属性写在约束图元上。动态发射时先确认约束已经存在，再调整执行顺序。

返回主章　[Vellum解算器与全约束百科](../05B-Vellum解算器与全约束百科.md)

---

[Houdini 目录](../README.md) · [DCC](../../README.md)
