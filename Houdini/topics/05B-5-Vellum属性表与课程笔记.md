[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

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

#### Setup attributes

| Type | Name | Description |
| --- | --- | --- |
| `vector` | `materialuv` | (Point) Set by the[Planar Patch](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatch.html "Creates a planar polygonal patch.")or[Planar Patch from Curve](https://www.sidefx.com/docs/houdini/nodes/sop/planarpatchfromcurves.html "Fills in a 2d curve network with triangles.")SOPs. Used to determine warp/woof directions for anistropy. |
| `float` | `bend`,`stretch` | <strong>Scale by Attribute</strong>in[Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html "Configure constraints on geometry for the Vellum solvers.")defaults to these sorts to adjust the scale. Should be`0..1`, note exponential map. |

<a name="s-7c4bc986c"></a>

#### Sim attributes: geometry

> 几何体也被视为粒子，因此所有 [POP 属性都](https://www.sidefx.com/docs/houdini/dopparticles/attributes.html)适用。

<a name="s-325333847"></a>

##### Dynamics: parameters

| Type | Name | Description |
| --- | --- | --- |
| `float` | `dragnormal`,`dragtangent` | (Point) How much to scale wind effects when the face of the cloth is heading straight into the wind versus sliding parallel to it. For hair,`normal`is cross-wise to the hair and`tangent`is along the hair direction.  Note This controls the innate behavior of the cloth property, the strength of the wind is controlled with`airresist`. |
| `float` | `inertia` | (Point) The resistance of a particle to rotational hair constraints. If this is zero, the particle will not rotate. |
| `integer` | `weld`,`branchweld`,`collisionweld` | (Point) Default -1. A value of 1 or a reference to itself means not welded, but something might be welded<strong>to</strong>this point.        The value is a point number, unless there is an`@id`attribute. Then it is a point id. `@weld`is the user accessible option.`@branchweld`is built by the hair constraints when it is forced to split points for hair simulation.`@collisionweld`is generated on demand to provide a single weld to the detangle algorithm. |
| `float` | `friction`,`dynamicfriction` | (Point, Detail) How much to scale the static friction (`friction`) and dynamic friction scale (`dynamicfriction`) settings by.  Note These are combined by multiplication.  So if two objects have a`friction`of`0.5`, the applied friction will be`0.25`. |
| `float` | `pressurescale` | (Point) How much to scale the effect of a Pressure constraint on a per-point basis, from`0`to`1`.  Note This attribute can be used for interesting inflation effects, but should be used with care as it can also lead to unbalanced forces if the`pressurescale`is near zero on only one side of an un-pinned balloon, for example. |

<a name="s-8930f44b1"></a>

##### Dynamics: state

| Type | Name | Description |
| --- | --- | --- |
| `vector` | `P`,`pprevious`,`plast`,`v`,`vprevious`,`vlast` | (Point) For 2nd order we need the previous frames position and velocity (`pprevious`,`vprevious`), and the frame before that, two frames ago`(plast`,`vlast`). |
| `point`,`vector` | `orient`,`orientprevious`,`orientlast`,`w`,`wprevious`,`wlast` | (Point) Hair requires point orientations and the corresponding angular velocity (w). Same previous/last. |
| `integer` | `stopped` | (Point) This is a standard POP attribute, but it is used and respected by Vellum. Auto-sleep and awaken will manipulate the stopped attribute. Pins that are to be released can be controlled using stopped rather than setting the mass to zero. <br>Stopped controls both orientation and position updates via bits 0 and 1. <br><em>🔹 0 - Particle is free.</em> 1 - Particle can rotate, but is fixed in space.<br><em>🔹</em> 2 - Particle can’t rotate, but is free to move in space.<br><em>🔹</em> 3 - Particle can’t rotate or move.<br> |
| `integer` | `dead` | (Point) This is a standard POP attribute, but it is used and respected by Vellum. If set to 1 the point and any associated constraints will be removed from the simulation.  This attribute can be set easily with the![Dynamics: state](../../media/8f5f48c1c33eb1.svg)[POP Kill](https://www.sidefx.com/docs/houdini/nodes/dop/POPkill.html "A POP node that kills particles.")DOP. |

<a name="s-92b493e1f"></a>

##### Collision

| Type | Name | Description |
| --- | --- | --- |
| `float` | `pscale` | (Point) Radius at each point. Triangles are fattened at their corners by spheres of the corner`pscales`, tapered tubes on edges, and sloped planes in center. |
| `integer` | `layer` | (Point) Controls soft priority of collisions. Only greater/less matters, not magnitude of difference. |
| `integer` | `disableself`,`disableexternal` | (Point) A value of 0 means this point will use self collisions or external collisions.   `0`  This point will use self collisions or external collisions. (<strong>Note the double negative</strong>: setting`disableself`to 0 (off) means that point collisions are<strong>enabled</strong>.)   `1`(or any other value) Collisions are disabled for this point.  If any points in an edge or triangle are disabled (not`0`), the whole edge/tri is fully disabled. Auto-enable/disable does bitwise tricks with this value: \* When Houdini auto-disables points: \* If`disableself`was`0`Houdini will change it to`2`(disables collisions).\* If it was`1`Houdini will change it to`3`(still disabled).\* If it was`2`, it will not be changed. (Technically, Houdini bitwise ORs the value with 2).\* When Houdini auto-enables points: \* If`disableself`was`0`or`1`it doesn’t change.\* If it was`2`Houdini changes it to`0`(enables collisions).\* If it was`3`Houdini changes it to`1`(still enabled). (Technically, Houdini turns the second bit off.) This trick means that to disable a point<em>independent of auto-detection</em>, you should set the value to`1`. However, if you want to re-enable something but aren’t sure if it is still tangled, you can set to`2`rather than`0`to delay enabling collisions until it is detected clean. |
| `float` | `overlap_self`,`overlap_external` | (Point) The default value is 10000. Stores how much of the original`pscale`is overlapped. So 0 means that the`pscale`is fully used. This avoids first-frame explosion by effectively reducing the effective`pscale`by`overlap_foo`for collisions, so points don’t start overlapping. Visualizing thickness will draw cyan rather than green for points modified this way. As points separate, this will decrease to grab any exposed room. Thus a`pscale`that is too high will become unsteady as points grow and then fight distance constraints. |
| `string` | `collisionignore` | (Point) The default value is “”. Stores a pattern for the objects and collision groups to not collide with.  This means the default empty string will enable all collisions.  To disable all collisions, use the string`*`.  This supports the common Houdini matching rules, so`foo*`will collide against the objects whose name doesn’t start with`foo`.  Exclusion parameters such as`* ^foo`are not currently supported. The currently solving Vellum object always uses the object name`self`.  The Vellum Solver SOP has the default object names of`groundplane`for any ground plane added, and`external`for any collisions in the third input.   If packed primitives are in the third input, and they have a primitive attribute`objname`, that is used for those primitives implied object name. Note that this will match against both the object name and the collision group.  The latter is specified with the string`collisiongroup`point attribute.  To match a specific object/collision group pair, use a slash.  For example,`external/bar`will match only the collision group bar of the external object. |
| `string` | `collisiongroup` | (Point) The default value is “”. Gives the collision group that this point belongs to.  If this matches a collision ignore label, it will not engage in collision detection. The default empty string will only match against the`*`pattern. |

<a name="s-c4ac40d44"></a>

##### Targeting

| Type | Name | Description |
| --- | --- | --- |
| `string`,`integer` | `target_path`,`target_pt`,`pintoanimation`,`gluetoanimation` | (Point) The target path and point number for any pins when the<strong>Target</strong>parameter is set in[Vellum Source](https://www.sidefx.com/docs/houdini/nodes/dop/vellumsource.html "A Vellum node that creates Vellum patches."). If`pintoanimation`is 1, the pinned points' position will be updated to match the specified target point on the target path geometry. If`gluetoanimation`is 1, both the position and orientation will be updated. |
| `float` | `targetweight` | (Point) Affect the strength of the pinned points using a 0..1 weighting value. |

<a name="s-28cb1797e"></a>

##### Breaking

| Type | Name | Description |
| --- | --- | --- |
| `float`,`string` | `breakthreshold`,`breaktype` | (Point) The threshold for breaking welds and branch welds, measured against the breaktype, which can be one of the following:`stretchstress`,`bendstress`,`stretchdistance`,`stretchratio`, or`bendangle`. If`breakthreshold`is less than zero, no breaking will occur. |

<a name="s-d1222178e"></a>

##### Pressure

| Type | Name | Description |
| --- | --- | --- |
| `vector`,`integer` | `pressuregradient`,`volumepts`,`volume` | (Point) When a point is part of a Pressure constraint, these attributes hold values computed during constraint evaluation. The`pressuregradient`is a vector pointing outwards along the direction of greatest volume gain, usually very close to a point normal. The`volumepts`array contains the points needed to compute the volume attribute for each point, which are added together to compare against the Pressure constraint’s`restlength`. |

<a name="s-c8a9f5e59"></a>

##### Internal worker variables

Removing/adding attributes every frame is expensive, so we have a few internal things that leak out.

| Type | Name | Description |
| --- | --- | --- |
| `float` | `dP`,`dPw` | (Point) Constraint displacements/weights. Likely of last iteration, so out of date. |
| `string` | `patchname` | (Point) Identifies each generated patch in a simulation so it can be updated/replaced. |

<a name="s-ec526f2e5"></a>

#### Sim attributes: constraints

There are many types of constraints, so the meaning of these variables is often dependent on the constraint type. They usually live on the primitive.

##### Dynamics: parameters

| Type | Name | Description |
| --- | --- | --- |
| `float` | `dampingratio` | (Prim)`0..1`damping ratio.  Note Higher than`0.1`likely stops the constraint from converging. Helps suck energy from system. |
| `float` | `restlength`,`restlengthorig` | (Prim) The initial “distance” of the constraint. The units are variable. Distance constraints use distance, bend constraints use angle in degrees, volume and pressure constraints use volume. The actual dynamics use only`restlength`.`restlengthorig`is for convenience so you can animate scaling effects without extra math. |
| `point` | `restvector` | (Prim) Orientation constraints need a rest orientation, so store a quaternion here. This vector is also used to store target positions for pin constraints. |
| `vector` | `rest` | (Point) The original point position in rest space, used by`shapematch`constraints. |
| `float` | `stiffness` | (Prim)`0..1e10`. How strongly to enforce the constraint. High values may not be achieved with a given iteration count, but low values should stop getting stronger at a certain iteration level. |
| `float` | `compressionstiffness` | (Prim)`0..1e10`. How strongly to enforce the constraint when it is being compressed. High values may not be achieved with a given iteration count, but low values should stop getting stronger at a certain iteration level. |
| `float` | `stiffnessdropoff` `stiffnessscaled` `stiffnessdropoffmin` | (Prim) The distance from the rest state at which the stiffness of the constraint drops off to zero, or increases from zero to full stiffness, depending on the direction of the dropoff.  A negative values indicates a decreasing dropoff, where the stiffness starts at full strength and decreases to zero at the Dropoff distance from the rest state.  A positive value indicates an increasing dropoff, where the stiffness starts at zero and increases to full stiffness at the specified distance from rest.  For stretch constraints this value is in length units; for bend constraints it is stored in degrees. The effective stiffness value used in constraint solving will be stored in`stiffnessscaled`when`stiffnessdropoff`is in effect. If the`stiffnessdropoffmin`attribute exists and is greater than zero, its value will be used as the minimum stiffness when calculating the final stiffness value due to dropoff. |
| `string` | `type` | (Prim) Type of the constraint.   `distance`,`stitch`,`branchstitch`  Constraints the points to be`restlength`apart.`distance`is used for intrinsic distance constraints, like the edges of triangles or hairs.`stitch`is an alias for distance. It acts the same, but semantically is used for non-topological elastics added to the sim.`branchstitch`is used for the automatic branch welding.   `ptprim`  Constraint between a point and a location on a primitive, usually created with the<strong>\_Use Closest Location on Primitive</strong>option on the![Dynamics: parameters](../../media/8d254ce581c523.svg)[Vellum Constraints](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html "Configure constraints on geometry for the Vellum solvers.")SOP.  In that case`restvector`stores the UV coordinates of the location on the primitive.  The primitive can be a line segment, triangle, or quadrilateral, meaning the constraint can contain 3, 4, or 5 points, respectively.   `bend`  A four-point constraint. The points represent the 4 points of two triangles that share an edge. The constraint is applied to maintain an angle along the shared edge.   `trianglebend`  A three-point constraint. The constraint maintains the distance between the middle point and the centroid of the triangle. This maintains the bend of lines.   `angle`  A three-point constraint. Maintains the dihedral angle measured at the middle points. This is used by the String constraint types.   `tetvolume`  A four-point constraint. Maintains the volume of the tetrahedron described by the four points.   `pressure`  A many-point constraint. All the points represent a surface of a mesh. Volume is computed on the mesh and stored on the points, and then all the points are inflated or deflated to maintain that volume.   `attach`,`pin`  Pins a point to a certain world space location.`attach`implies updating the target location from the target attributes per-substep.`pin`by contrast is updated according to the`matchanimation`attribute.   `attachnormal`  An additional constraint created for Attach to Geometry constraints when \__Tangent Stiffness\_ is enabled.  This constraint keeps the constrained point aligned with                the target object normal, as specified in the`restdir`attribute.   `pinorient`  Pins the orientation of the point to match the rest orientation.   `bendtwist`  Two point constraint. Constrains the orientation of points on an edge to be consistent, thereby creating torsion effects along hairs.   `stretchshear`  Two point constraint. Combination of both a distance constraint and a bend constraint for edges. This is used by hair.   `tetfiber`  A tetrahedral constraint that allows compressing the tetrahedron along the local space direction specified in its points'`materialW`attribute.   `triarap`  An As-Rigid-As-Possible stretch constraint on triangles that minimizes deviation from the triangle’s rest shape, stored in`restvector`.   `tetarap*`  An As-Rigid-As-Possible stretch constraint on tetrahedra that minimizes deviation from the tetrahedron’s rest shape, stored in`restmatrix`.  There are variations of this constraint type for linear vs. non-linear and whether it is volume-preserving.   `shapematch`  A constraint that attempts to keep the original shape of the constrained points, as stored in the constraint geometry’s`rest`point attribute. |

##### Dynamics: state

| `float` | `stress` | The amount of stress applied by the constraint. |
| --- | --- | --- |

<a name="s-541383d9a"></a>

###### Sliding

| `float`,`string`,`string`,`string` | `slidingrate`,`target_group`,`slidingattrib`,`attribpromote` | (Prim) The rate at which the target location should slide along the primitives specified by`target_path`within`target_group`.  If there is a point attribute set to scale the rate, then its name is stored in`slidingattrib`. The method for promoting attribute values to scale the rate is stored in`attribpromote`. |
| --- | --- | --- |

###### Breaking

| `float`,`string` | `breakthreshold`,`breaktype` | (Prim) The threshold for breaking the constraint, measured against the`breaktype`, which can be one of the following:`stretchstress`,`bendstress`,`stretchdistance`,`stretchratio`,`bendangle`. If`breakthreshold`is less than zero, no breaking will occur. |
| --- | --- | --- |

<a name="s-e8532f37e"></a>

###### Plasticity

| `float` | `plasticthreshold`,`plasticrate`,`plastichardening`,`plasticflow` | The threshold for applying plasticity to the constraint, which modifies the constraint’s`restlength`to match the current state, at a rate specified by`plasticrate`. If`plastichardening`is &gt; 1, the constraint’s stiffness will be scaled higher at the same rate; if &lt; 1 it will be scaled lower. The amount of plastic flow that occurs for a constraint is stored in`plasticflow`. Setting`plasticrate`to zero is the easiest way to disable plasticity for a constraint. If the`plasticthreshold`is negative for a stretch constraint, it is treated as a ratio of the current`restlength`. For example,`-0.1`means plasticity occurs when the current length has deformed over 10% from the`restlength`. |
| --- | --- | --- |

###### Targeting

| `integer` | `matchanimation` | (Prim) If set to 1 for pin constraints, the solver will lookup the constrained point’s`target_path`and`target_pt`, and update the constraint`restvector`to the specified point position, so that the pin constraint follows the target animation. |
| --- | --- | --- |

###### Internal worker variables

| `vector` | `L` | (Prim) The amount of work done by a constraint, possibly along different stiffness or compression stiffness axes. Generally you should use the stress attribute instead to determine how much work a constraint is doing. |
| --- | --- | --- |
| `integer` | `pts` | (Prim) Array of points affected by this constraint. |

---

<a name="s-358af8574"></a>

## Vellum

- [https://www.sidefx.com/docs/houdini/vellum/index.html](https://www.sidefx.com/docs/houdini/vellum/index.html)
- Vellum uses a Position Based Dynamics approach to cloth, hair, grains, fluids, and softbody objects.

---

<a name="s-3333a05ac"></a>

#### SUBTOPICS

- [Overview](https://www.sidefx.com/docs/houdini/vellum/overview.html)

<a name="s-6169afc01"></a>

#### CLOTH

- [Breaking and tearing](https://www.sidefx.com/docs/houdini/vellum/breaking_tearing.html)
- [Paneling and draping](https://www.sidefx.com/docs/houdini/vellum/paneling_draping.html)
- [Cloth simulation](https://www.sidefx.com/docs/houdini/vellum/clothsimulation.html)
- [Calculating mass and thickness](https://www.sidefx.com/docs/houdini/vellum/mass_thickness.html)
- [Working with low res and high res cloth](https://www.sidefx.com/docs/houdini/vellum/lowreshighres.html)
- [Quick moving cloth](https://www.sidefx.com/docs/houdini/vellum/quickmovingcloth.html)
- [Downloadable fabrics](https://www.sidefx.com/docs/houdini/vellum/fabric.html)

<a name="s-05d2ae70f"></a>

#### SOFTBODY

- [Vellum softbodies](https://www.sidefx.com/docs/houdini/vellum/softbody.html)
- [Plasticity with softbodies](https://www.sidefx.com/docs/houdini/vellum/softbody_plasticity.html)

<a name="s-6441b55ab"></a>

#### FLUID

- [Vellum fluids setups](https://www.sidefx.com/docs/houdini/vellum/fluidsetups.html)
- [Emission methods](https://www.sidefx.com/docs/houdini/vellum/fluidemission.html)
- [Emission direction](https://www.sidefx.com/docs/houdini/vellum/fluiddirection.html)
- [Fluid tips and troubleshooting](https://www.sidefx.com/docs/houdini/vellum/fluidtips.html)
- [Fluid phases](https://www.sidefx.com/docs/houdini/vellum/fluidphases.html)
- [Vellum fluids and soft bodies](https://www.sidefx.com/docs/houdini/vellum/fluidsoftbodies.html)
- [Surfacing Vellum fluids](https://www.sidefx.com/docs/houdini/vellum/fluidsurfacing.html)
- [Vellum fluid vs FLIP fluid](https://www.sidefx.com/docs/houdini/vellum/vellumvsflip.html)

<a name="s-61ed10966"></a>

#### CONSTRAINTS

- [Stitch and sliding constraints](https://www.sidefx.com/docs/houdini/vellum/slidingconstraints.html)
- [Plasticity](https://www.sidefx.com/docs/houdini/vellum/plasticity.html)
- [Triangle and tetrahedral stretch constraints](https://www.sidefx.com/docs/houdini/vellum/arap.html)
- [Animated pressure constraints](https://www.sidefx.com/docs/houdini/vellum/pressure.html)
- [Dynamic constraints](https://www.sidefx.com/docs/houdini/vellum/dynamicconstraints.html)
- [Shape matching](https://www.sidefx.com/docs/houdini/vellum/shapematching.html "Create rigid-body-like Vellum objects through packed spheres.")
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

[Houdini 目录](../README.md) · [DDC](../../README.md)
