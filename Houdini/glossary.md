[DDC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](projects.md) · [快捷键](01B.md)

# Houdini 节点与术语速查

[几何、曲线与打包](#s-4bcc022ee) · [属性、表达式与循环](#s-60453fc26) · [体积、VDB 与云](#s-32c9b870e) · [动力学、粒子与流体](#s-5491535d7) · [烟火、场与照明](#s-4d306e5bd) · [Vellum 约束与材料](#s-3d9252cb2) · [Solaris、材质与交换](#s-f3d9cf8f4)

按任务查节点名称和用途。链接指向 SideFX 节点手册或相关专题。

<a name="s-4bcc022ee"></a>

## 几何、曲线与打包

[点、顶点与图元类型](topics/02-1.md)

<a name="p-8b959d676c"></a>

**[Add](https://www.sidefx.com/docs/houdini/nodes/sop/add.html)**　生成点或按点的顺序连线。只需要点时可删去图元并保留点。

<a name="p-8cc0abb758"></a>

**[Merge](https://www.sidefx.com/docs/houdini/nodes/sop/merge.html)**　汇合几何流。重叠的点仍可各自独立。

<a name="p-e8a1cac7ef"></a>

**[Null](https://www.sidefx.com/docs/houdini/nodes/sop/null.html)**　给上游结果设一个稳定的路径，方便其他网络引用。

<a name="p-00ae2515f9"></a>

**[Convert](https://www.sidefx.com/docs/houdini/nodes/sop/convert.html)**　在支持的几何类型之间转换。转换曲线时注意细分精度。

<a name="p-1776754144"></a>

**[Clip](https://www.sidefx.com/docs/houdini/nodes/sop/clip.html)**　通过一个平面切割几何，可保留单侧或分组两侧。

<a name="p-674c33e7e6"></a>

**[Remesh](https://www.sidefx.com/docs/houdini/nodes/sop/remesh.html)**　重新分布三角形。用目标边长控制采样密度。

<a name="p-8da0f918e9"></a>

**[Resample](https://www.sidefx.com/docs/houdini/nodes/sop/resample.html)**　沿曲线按长度或段数重新布点。检查首尾和曲线参数。

<a name="p-1e82e38050"></a>

**[Stitch](https://www.sidefx.com/docs/houdini/nodes/sop/stitch.html)**　将曲线端点或曲面边界拉到一起，检查切线连续性。

<a name="p-3591efa4dc"></a>

**[Wireframe](https://www.sidefx.com/docs/houdini/nodes/sop/wire.html)**　把边转成具有截面的几何，先排除多余内部边。

<a name="p-51e41a4c38"></a>

**[Facet](https://www.sidefx.com/docs/houdini/nodes/sop/facet.html)**　可重算法线、拆点或合点，留意对共享顶点的影响。

<a name="p-209acaddad"></a>

**[Scatter](https://www.sidefx.com/docs/houdini/nodes/sop/scatter.html)**　按分布和密度在表面或体积中撒点。

<a name="p-2e0498615f"></a>

**[Bound](https://www.sidefx.com/docs/houdini/nodes/sop/bound.html)**　生成包围输入几何的代理形体。

<a name="p-04c2dc8894"></a>

**[Match Size](https://www.sidefx.com/docs/houdini/nodes/sop/matchsize.html)**　按参考边界框调整位置与尺寸。检查轴向和对齐基准。

<a name="p-9834972e97"></a>

**[Bend](https://www.sidefx.com/docs/houdini/nodes/sop/bend.html)**　在捕获区域内按轴弯曲几何，先确认轴向、长度和原点。

<a name="p-23ef935067"></a>

**[Blend Shapes](https://www.sidefx.com/docs/houdini/nodes/sop/blendshapes.html)**　在对应几何之间混合形状。检查点序与匹配关系。

<a name="p-98dcd78fa4"></a>

**[Point Deform](https://www.sidefx.com/docs/houdini/nodes/sop/pointdeform.html)**　用静止与变形后的低模点阵驱动高模，先核对捕获半径。

<a name="p-a464c3d13a"></a>

**[Convex Decomposition](https://www.sidefx.com/docs/houdini/nodes/sop/convexdecomposition.html)**　将复杂碰撞形状分解为若干凸块，权衡碰撞精度和速度。

<a name="p-e6ab603210"></a>

**[打包图元 Packed](https://www.sidefx.com/docs/houdini/model/packed.html)**　将一组几何封装成打包图元，便于实例化和整体变换。

<a name="p-b8ab6917bc"></a>

**[USD Packed Primitive](https://www.sidefx.com/docs/houdini/model/packed.html)**　SOP 中的 USD 图元可引用舞台上的路径。展开前先检查加载范围。

<a name="p-f0dac809e3"></a>

**[四面体 Tetrahedron](https://www.sidefx.com/docs/houdini/model/primitives.html)**　四个顶点构成一个体单元，可描述软体内部的形变。

<a name="p-1f0edf82ca"></a>

**[NURBS 与 Bézier](https://www.sidefx.com/docs/houdini/model/primitives.html)**　前者结合节点向量与权重，后者由控制点和切线控制分段形状。

<a name="p-8c024a8550"></a>

**[高度场 HeightField](https://www.sidefx.com/docs/houdini/nodes/sop/heightfield.html)**　地形高度与遮罩分别存为二维网格层。

<a name="p-053e2a03fb"></a>

**[HeightField Project](https://www.sidefx.com/docs/houdini/nodes/sop/heightfield_project.html)**　把几何投影到指定高度场层，先检查投影方向与层名。

<a name="p-3716af079d"></a>

**[Metaball](https://www.sidefx.com/docs/houdini/nodes/sop/metaball.html)**　创建带影响范围的隐式场，可用于融合表面或定义变形权重。

<a name="p-9db01fa322"></a>

**[Convert Meta](https://www.sidefx.com/docs/houdini/nodes/sop/convertmeta.html)**　按等值面把融合球转成多边形，采样步长影响表面细节。

<a name="p-dc2493c418"></a>

**[Bulge](https://www.sidefx.com/docs/houdini/nodes/sop/bulge.html)**　用融合球的影响场让几何局部隆起。

<a name="p-f9a16c38d8"></a>

**[Magnet](https://www.sidefx.com/docs/houdini/nodes/sop/magnet.html)**　以融合球作为衰减范围，对输入几何做局部变换。

<a name="p-0e15fb6d99"></a>

**[Force](https://www.sidefx.com/docs/houdini/nodes/sop/force.html)**　配合融合球定义吸引或排斥效果。

<a name="s-60453fc26"></a>

## 属性、表达式与循环

[属性类别、索引与组](topics/04-6.md)

<a name="p-dd3f924fd5"></a>

**[Geometry Spreadsheet](https://www.sidefx.com/docs/houdini/ref/panes/geosheet.html)**　分开检查点、顶点、图元与细节属性，先确认属性在哪一级。

<a name="p-27aa71f707"></a>

**[Edit Visualizer](https://www.sidefx.com/docs/houdini/basics/visualizers.html)**　把属性绘为颜色、标记或向量，核对范围、分量和方向。

<a name="p-e3d13eb78e"></a>

**[属性存储类型](https://www.sidefx.com/docs/houdini/model/attributes.html)**　分开看数值精度、元组长度和语义。同为三分量也可能是颜色或法线。

<a name="p-7ce5718a8a"></a>

**[Attribute Promote](https://www.sidefx.com/docs/houdini/nodes/sop/attribpromote.html)**　在属性层级间传值。多对一时决定用平均、最大、最小还是其他汇总方式。

<a name="p-076803bb3e"></a>

**[Attribute Cast](https://www.sidefx.com/docs/houdini/nodes/sop/attribcast.html)**　改变存储类型与精度。把浮点值转为整数前检查小数信息。

<a name="p-8ba96e67ef"></a>

**[Attribute Wrangle](https://www.sidefx.com/docs/houdini/nodes/sop/attribwrangle.html)**　用 Run Over 决定 VEX 对哪些元素执行。读取其他输入时注意输入从 0 计数。

<a name="p-4a8cd8a21d"></a>

**[Point Wrangle](https://www.sidefx.com/docs/houdini/nodes/sop/pointwrangle.html)**　逐点运行，当前点号为 @ptnum，位置为 @P。

<a name="p-ea335d58de"></a>

**[Primitive Wrangle](https://www.sidefx.com/docs/houdini/nodes/sop/attribwrangle.html)**　逐图元运行，当前图元号为 @primnum。遍历顶点可用 primpoints 取得点号序列。

<a name="p-c91a5abb44"></a>

**[Vertex Wrangle](https://www.sidefx.com/docs/houdini/nodes/sop/attribwrangle.html)**　按面角处理，可以给共用一个点的不同面角保留不同的 UV。

<a name="p-8fc2ddf23b"></a>

**[HScript 全局变量](https://www.sidefx.com/docs/houdini/ref/env.html)**　用 $HIP 表示工程目录，$F 表示整数帧，$T 表示秒。局部变量取决于节点。

<a name="p-99197f7bf1"></a>

**[For-Each 循环](https://www.sidefx.com/docs/houdini/model/looping.html)**　逐件处理先确认分件属性。反馈循环则要区分当前输入与上一轮输出。

<a name="p-c4dd40e883"></a>

**[编译块](https://www.sidefx.com/docs/houdini/model/compile.html)**　封装可编译的 SOP 网络。先检查内部节点是否支持编译和外部引用。

<a name="p-df6358fbb5"></a>

**[Block Begin Compile](https://www.sidefx.com/docs/houdini/nodes/sop/compile_begin.html)**　为编译块定义输入，明确外部几何从哪里进入。

<a name="p-940d60083a"></a>

**[Block End Compile](https://www.sidefx.com/docs/houdini/nodes/sop/compile_end.html)**　收集并执行编译块，检查范围内的非编译节点。

<a name="s-32c9b870e"></a>

## 体积、VDB 与云

[体积采样、VDB 与可视化](topics/03-1.md)

<a name="p-dc93bf27c1"></a>

**[Volume](https://www.sidefx.com/docs/houdini/nodes/sop/volume.html)**　规则网格上的标量场，先读属性名、体素尺寸和空间变换。

<a name="p-17addc7130"></a>

**[VDB](https://www.sidefx.com/docs/houdini/nodes/sop/vdb.html)**　用稀疏树存储体素，区分烟雾密度与有符号距离场。

<a name="p-2e86bea436"></a>

**[IsoOffset](https://www.sidefx.com/docs/houdini/nodes/sop/isooffset.html)**　将几何采样为距离场等体积数据。检查封闭性与采样分辨率。

<a name="p-8e125708f6"></a>

**[VDB from Polygons](https://www.sidefx.com/docs/houdini/nodes/sop/vdbfrompolygons.html)**　把多边形栅格化为距离场或雾场。保留足够的内外窄带。

<a name="p-f35ae7fa0d"></a>

**[VDB from Particles](https://www.sidefx.com/docs/houdini/nodes/sop/vdbfromparticles.html)**　按点半径生成稀疏场，体素过大会漏掉小粒子。

<a name="p-18d8ebfd10"></a>

**[Points from Volume](https://www.sidefx.com/docs/houdini/nodes/sop/pointsfromvolume.html)**　在体积内部生成点，间距控制点数。

<a name="p-4d2c1276e2"></a>

**[Volume Rasterize Particles](https://www.sidefx.com/docs/houdini/nodes/sop/volumerasterizeparticles.html)**　将粒子属性栅格化。检查半径、采样范围和目标网格。

<a name="p-5cec246e22"></a>

**[Volume From Attribute](https://www.sidefx.com/docs/houdini/nodes/sop/volumefromattrib.html)**　把点属性送入已有体积网格，确认插值范围和目标场。

<a name="p-bb254a6b0b"></a>

**[Convert VDB](https://www.sidefx.com/docs/houdini/nodes/sop/convertvdb.html)**　在 VDB、稠密体积和多边形之间转换。等值面阈值与场类型有关。

<a name="p-a094a7a3f9"></a>

**[Convert Volume](https://www.sidefx.com/docs/houdini/nodes/sop/convertvolume.html)**　在指定等值上提取多边形表面。

<a name="p-5a6c11f85d"></a>

**[Volume Surface](https://www.sidefx.com/docs/houdini/nodes/sop/volumesurface.html)**　从体积层次结构自适应提取三角网格表面。

<a name="p-87d5946f4b"></a>

**[Volume Break](https://www.sidefx.com/docs/houdini/nodes/sop/volumebreak.html)**　以有符号距离场切割多边形。

<a name="p-fe3104a2dd"></a>

**[Volume Bound](https://www.sidefx.com/docs/houdini/nodes/sop/volumebound.html)**　查看体素数据的包围范围，帮助定位裁切或越界。

<a name="p-2b7c3f032f"></a>

**[Volume Resample](https://www.sidefx.com/docs/houdini/nodes/sop/volumeresample.html)**　调整规则体积的分辨率，检查新体素与边界。

<a name="p-ee9f427145"></a>

**[VDB Resample](https://www.sidefx.com/docs/houdini/nodes/sop/vdbresample.html)**　用目标尺寸、变换或参考网格重采样。合成前对齐网格。

<a name="p-bd1bc9e757"></a>

**[VDB Activate](https://www.sidefx.com/docs/houdini/nodes/sop/vdbactivate.html)**　在指定范围激活或移除体素，控制可写区域及内存。

<a name="p-76afa29c06"></a>

**[VDB Vector From Scalar](https://www.sidefx.com/docs/houdini/nodes/sop/vdbvectormerge.html)**　将三个标量场按 X、Y、Z 组合为向量场，注意分量次序。

<a name="p-1db758079f"></a>

**[Volume Mix](https://www.sidefx.com/docs/houdini/nodes/sop/volumemix.html)**　按运算合成体积标量值，检查第二输入和混合区域。

<a name="p-8db1438caf"></a>

**[Volume Merge](https://www.sidefx.com/docs/houdini/nodes/sop/volumemerge.html)**　把多个体积的值归并到目标体积，核对范围和分辨率。

<a name="p-aae5c1e276"></a>

**[Merge SOP](https://www.sidefx.com/docs/houdini/nodes/sop/merge.html)**　把多个体积图元放进同一条流，保留各场供下游选取。

<a name="p-25ca514998"></a>

**[VDB Combine](https://www.sidefx.com/docs/houdini/nodes/sop/vdbcombine.html)**　按 CSG 或数值运算组合网格，先确认输入是距离还是密度。

<a name="p-c70c02c268"></a>

**[Volume Analysis](https://www.sidefx.com/docs/houdini/nodes/sop/volumeanalysis.html)**　由场计算梯度等派生量，核对输出分量与单位。

<a name="p-8dce9c61f5"></a>

**[Volume Wrangle](https://www.sidefx.com/docs/houdini/nodes/sop/volumewrangle.html)**　用 VEX 逐体素修改绑定的场，检查名称、写入范围和激活区。

<a name="p-0dea370a66"></a>

**[Volume VOP](https://www.sidefx.com/docs/houdini/nodes/sop/volumevop.html)**　用节点搭建逐体素运算。用 Bind 读写指定字段。

<a name="p-7f1b435731"></a>

**[Volume Ramp](https://www.sidefx.com/docs/houdini/nodes/sop/volumeramp.html)**　按曲线重映射体素值，先把输入范围映射到合适区间。

<a name="p-2e7377a11c"></a>

**[Volume Blur](https://www.sidefx.com/docs/houdini/nodes/sop/volumeblur.html)**　在规则体积邻域平滑，留意轮廓和峰值损失。

<a name="p-167bb63f2e"></a>

**[Volume Feather](https://www.sidefx.com/docs/houdini/nodes/sop/volumefeather.html)**　让体积边沿逐渐衰减，减轻边界硬切。

<a name="p-eb9fbbee6a"></a>

**[VDB Smooth](https://www.sidefx.com/docs/houdini/nodes/sop/vdbsmooth.html)**　平滑稀疏体积。对 SDF 操作后注意距离值是否仍准确。

<a name="p-a77516c5ab"></a>

**[Volume Visualization](https://www.sidefx.com/docs/houdini/nodes/sop/volumevisualization.html)**　设置视口密度、发光与颜色的显示关系，排查数据时同时读场值。

<a name="p-bbb7b6f427"></a>

**[Lattice From Volume](https://www.sidefx.com/docs/houdini/nodes/sop/latticefromvolume.html)**　围绕活动区生成控制点阵，作为体积变形的参考。

<a name="p-f8323691a5"></a>

**[Volume Deform](https://www.sidefx.com/docs/houdini/nodes/sop/volumedeform.html)**　依据参考点阵和变形点阵扭曲体积，检查两者点序。

<a name="p-27eade05b3"></a>

**[Cloud](https://www.sidefx.com/docs/houdini/nodes/sop/cloud.html)**　从形体构建云的基础密度分布。

<a name="p-1c72932a64"></a>

**[Cloud Noise](https://www.sidefx.com/docs/houdini/nodes/sop/cloudnoise.html)**　以多尺度噪波塑造云层细节。先确定大形再提高采样。

<a name="p-8014607932"></a>

**[Cloud Light](https://www.sidefx.com/docs/houdini/nodes/sop/cloudlight.html)**　为云层计算光照信息，检查光向与密度场。

<a name="p-789840525e"></a>

**[Volume Noise Fog](https://www.sidefx.com/docs/houdini/nodes/sop/volumenoisefog.html)**　用噪声调制雾场。关注噪声尺度相对于体素大小的比例。

<a name="s-5491535d7"></a>

## 动力学、粒子与流体

[POP 解算、体积平流与粒子属性](topics/05-3.md)

<a name="p-057775db22"></a>

**[DOP Network SOP](https://www.sidefx.com/docs/houdini/nodes/sop/dopnet.html)**　在几何网络内运行动力学。检查模拟起始帧和导出的对象。

<a name="p-ba38191e74"></a>

**[Static Object](https://www.sidefx.com/docs/houdini/nodes/dop/staticobject.html)**　把碰撞几何带入模拟，区分整体运动和几何变形。

<a name="p-c1921102e9"></a>

**[Ground Plane](https://www.sidefx.com/docs/houdini/nodes/dop/groundplane.html)**　用于地面碰撞的无限平面。

<a name="p-019e682316"></a>

**[Gravity Force](https://www.sidefx.com/docs/houdini/nodes/dop/gravity.html)**　按指定方向施加重力加速度，检查场景单位。

<a name="p-5e3cd1fe72"></a>

**[POP Solver](https://www.sidefx.com/docs/houdini/nodes/dop/popsolver.html)**　按时间步推进粒子，先确认发射数量与子步。

<a name="p-1e6a07afee"></a>

**[POP Source](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)**　按持续速率或脉冲发射点，检查出生时刻与继承速度。

<a name="p-9b5afe93e3"></a>

**[POP Axis Force](https://www.sidefx.com/docs/houdini/nodes/dop/popaxisforce.html)**　围绕一条轴设置径向、轴向和环绕运动。

<a name="p-e39ca29b19"></a>

**[POP Wind](https://www.sidefx.com/docs/houdini/nodes/dop/popwind.html)**　将粒子速度拉向目标风速，响应快慢受阻力等参数影响。

<a name="p-1411815dee"></a>

**[POP Force](https://www.sidefx.com/docs/houdini/nodes/dop/popforce.html)**　持续施力会累积速度。需要限速时检查阻尼与质量。

<a name="p-9bd1b13b7b"></a>

**[POP Curve Force](https://www.sidefx.com/docs/houdini/nodes/dop/popcurveforce.html)**　让粒子靠近曲线、沿线前进或绕线旋转。

<a name="p-2bee371136"></a>

**[POP Attract](https://www.sidefx.com/docs/houdini/nodes/dop/popattract.html)**　吸引到位置、点或表面。检查峰值距离及近距离反向区。

<a name="p-d5f367fbe9"></a>

**[POP Fan Cone](https://www.sidefx.com/docs/houdini/nodes/dop/popfan.html)**　在局部锥形范围内产生风力，检查方向与衰减。

<a name="p-7a4b5b6496"></a>

**[POP Metaball Force](https://www.sidefx.com/docs/houdini/nodes/dop/popmetaballforce.html)**　根据融合球场对粒子施力，适合用几何控制影响区域。

<a name="p-7a77fa696b"></a>

**[POP Drag](https://www.sidefx.com/docs/houdini/nodes/dop/popdrag.html)**　衰减粒子速度。检查是否同时存在目标风速。

<a name="p-8109696c74"></a>

**[POP Advect by Volumes](https://www.sidefx.com/docs/houdini/nodes/dop/popadvectbyvolumes.html)**　采样速度场，可更新力、速度或位置，避免重复积分。

<a name="p-8bebf4dddd"></a>

**[POP Color](https://www.sidefx.com/docs/houdini/nodes/dop/popcolor.html)**　把颜色写到粒子属性，检查作用组与生命周期。

<a name="p-abec5ab048"></a>

**[POP Wrangle](https://www.sidefx.com/docs/houdini/nodes/dop/popwrangle.html)**　在模拟中执行粒子 VEX，注意每个子步都会运行。

<a name="p-f9c1e4e0d1"></a>

**[Sprite](https://www.sidefx.com/docs/houdini/nodes/sop/sprite.html)**　在 SOP 中设置面向相机的点精灵显示属性。

<a name="p-3cc9eec7a9"></a>

**[FLIP Source](https://www.sidefx.com/docs/houdini/nodes/sop/flipsource.html)**　准备 FLIP 的粒子与源场，核对粒子间距和体素尺寸。

<a name="p-a9d395bfa1"></a>

**[Grain Source](https://www.sidefx.com/docs/houdini/nodes/sop/grainsource.html)**　将输入离散为颗粒并设置大小，检查初始重叠。

<a name="s-4d306e5bd"></a>

## 烟火、场与照明

[Pyro 源、栅格化与后处理](topics/05A-5.md)

<a name="p-6cb6abf9dc"></a>

**[Sparse VS Dense](https://www.sidefx.com/docs/houdini/pyro/sparsity.html)**　稀疏解算只更新活动区域附近。检查激活场和边界扩张，避免快速运动被裁掉。

<a name="p-3069743ae9"></a>

**[Pyro Solver](https://www.sidefx.com/docs/houdini/nodes/dop/pyrosolver.html)**　DOP 层的烟火解算器。区分旧版、稀疏版及其输入接线。

<a name="p-cf980cbb43"></a>

**[Pyro Solver SOP](https://www.sidefx.com/docs/houdini/nodes/sop/pyrosolver.html)**　在 SOP 内组织源、碰撞、解算和输出，检查导出字段列表。

<a name="p-12706fec8c"></a>

**[Pyro Trail](https://www.sidefx.com/docs/houdini/nodes/sop/pyrotrailsource.html)**　轨迹路径决定走向，再沿路径生成爆炸拖尾源。

<a name="p-344eacfd3f"></a>

**[DOP Import Fields](https://www.sidefx.com/docs/houdini/nodes/sop/dopimportfield.html)**　从 DOP 取指定对象的场。核对对象遮罩、字段名和时间。

<a name="p-fc98cdb750"></a>

**[Gas Advect Field](https://www.sidefx.com/docs/houdini/nodes/dop/gasadvectfield.html)**　用速度场输运其他场，检查被平流的量与边界采样。

<a name="p-825faf841e"></a>

**[Scalar Field](https://www.sidefx.com/docs/houdini/nodes/dop/scalarfield.html)**　在模拟对象上创建标量场，核对体素尺寸和初始值。

<a name="p-ab7d201c9b"></a>

**[Scalar Field Visualization](https://www.sidefx.com/docs/houdini/nodes/dop/scalarfieldvisualization.html)**　把标量映射为颜色或密度，先检查范围再看显示效果。

<a name="p-fa55448592"></a>

**[Vector Field](https://www.sidefx.com/docs/houdini/nodes/dop/vectorfield.html)**　创建速度等三分量场。确认分量采样位置与分辨率。

<a name="p-6842566f10"></a>

**[Vector Field Visualization](https://www.sidefx.com/docs/houdini/nodes/dop/vectorfieldvisualization.html)**　用向量或颜色预览方向与大小，显示缩放只影响观察。

<a name="p-3bdbfeb08e"></a>

**[Pyro Shader](https://www.sidefx.com/docs/houdini/nodes/vop/pyroshader.html)**　按名称读取密度、火焰等场，检查黑体温度与发光映射。

<a name="p-c94f564564"></a>

**[XPU Pyro Preview](https://www.sidefx.com/docs/houdini/nodes/vop/kma_pyropreview.html)**　用于 Karma 中预览烟火着色，确认输入体积的字段名称。

<a name="p-973b465d72"></a>

**[Light](https://www.sidefx.com/docs/houdini/nodes/obj/hlight.html)**　调整入射方向和光源尺寸，使烟雾层次可见。

<a name="p-c39eb45540"></a>

**[Environment Light](https://www.sidefx.com/docs/houdini/nodes/obj/envlight.html)**　使用环境贴图照明，先核对贴图方向与曝光。

<a name="s-3d9252cb2"></a>

## Vellum 约束与材料

[附着、焊接与动态约束](topics/05B-3.md)

<a name="p-0d4e387231"></a>

**[XPBD](https://www.sidefx.com/docs/houdini/vellum/index.html)**　通过约束柔度等参数描述形变。改变时间步后仍需检查碰撞和收敛。

<a name="p-f194b2bbc9"></a>

**[Vellum Constraints SOP](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　在模拟前生成约束几何，几何与约束输出要成对传递。

<a name="p-1cdee969f8"></a>

**[Vellum Constraints DOP](https://www.sidefx.com/docs/houdini/nodes/dop/vellumconstraints.html)**　在模拟过程中按条件建立约束，留意重复创建。

<a name="p-68a08c4a0a"></a>

**[Vellum Solver SOP](https://www.sidefx.com/docs/houdini/nodes/sop/vellumsolver.html)**　接入模拟几何、约束及碰撞体。先调整子步，再检查约束迭代是否足够。

<a name="p-660abffc64"></a>

**[Vellum Constraint Property SOP](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraintproperty.html)**　在模拟前编辑约束属性，先限定类型和组。

<a name="p-57da15b014"></a>

**[Vellum Constraint Property DOP](https://www.sidefx.com/docs/houdini/nodes/dop/vellumconstraintproperty.html)**　在模拟时更新刚度、静止长度等，核对激活帧。

<a name="p-219c653f0a"></a>

**[Vellum Post Process](https://www.sidefx.com/docs/houdini/nodes/sop/vellumpostprocess.html)**　细分、平滑或加厚模拟结果。碰撞问题要回到模拟阶段排查。

<a name="p-dcf4223e7b"></a>

**[Vellum Reference Frame](https://www.sidefx.com/docs/houdini/nodes/sop/vellumrefframe.html)**　选一个动画参考系，控制整体移动对二次运动的影响。

<a name="p-08fe1a7f8f"></a>

**[Vellum Weld Points](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　约束重合点一起运动，可结合断裂条件制作接缝。

<a name="p-e8fc9c155d"></a>

**[Vellum Configure Hair](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　为曲线建立发丝约束，核对根部固定和采样密度。

<a name="p-78f54aacb6"></a>

**[Vellum Configure Tetrahedral Softbody](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　用四面体内部结构维持体积，检查网格质量。

<a name="p-645fb1f700"></a>

**[Vellum Configure Strut Softbody](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　用跨越内部的支撑约束稳定外壳，检查支撑长度和数量。

<a name="p-ec2bebc6c2"></a>

**[Vellum Configure Balloon](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints.html)**　通过压力约束维持封闭表面的体积，先检查封闭性和法线。

<a name="p-d00a47084a"></a>

**[Vellum Configure Grain](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints_grain.html)**　配置颗粒的半径、质量与相互作用，检查点距与直径。

<a name="p-897be090be"></a>

**[Vellum Configure Grain Pieces](https://www.sidefx.com/docs/houdini/nodes/sop/vellumconstraints_grain.html)**　按碎片准备颗粒，检查分件属性是否沿流程保留。

<a name="p-9f48712c42"></a>

**[Vellum Source](https://www.sidefx.com/docs/houdini/nodes/dop/vellumsource.html)**　在解算中添加几何和约束，检查出生帧与重复发射。

<a name="p-a6facf3ae4"></a>

**[Vellum Rest Blend SOP](https://www.sidefx.com/docs/houdini/nodes/sop/vellumrestblend.html)**　把参考形状混入约束的静止状态，要求几何对应关系稳定。

<a name="p-a050df0e2c"></a>

**[Vellum Rest Blend DOP](https://www.sidefx.com/docs/houdini/nodes/dop/vellumrestblend.html)**　在模拟过程中改变目标静止形状，检查混合强度随时间的累积。

<a name="s-f3d9cf8f4"></a>

## Solaris、材质与交换

[USD 图层、SOP 导入与 MaterialX](topics/09A-1.md)

<a name="p-6c973ed1c6"></a>

**[Primitive LOP](https://www.sidefx.com/docs/houdini/nodes/lop/primitive.html)**　用 LOP 在指定场景路径创建 USD Prim，并选择类型。

<a name="p-434dce0dce"></a>

**[SOP Import](https://www.sidefx.com/docs/houdini/nodes/lop/sopimport.html)**　将 SOP 几何带入 USD 舞台。检查路径属性和数据插值方式。

<a name="p-badafe75d4"></a>

**[Configure Stage](https://www.sidefx.com/docs/houdini/nodes/lop/configurestage.html)**　设置舞台元数据，包括每单位米数、朝上轴和时间信息。

<a name="p-7234f0088b"></a>

**[Sublayer](https://www.sidefx.com/docs/houdini/nodes/lop/sublayer.html)**　将文件作为子层参与组合。检查层顺序与路径是否冲突。

<a name="p-5c0f94f755"></a>

**[Edit Material Network](https://www.sidefx.com/docs/houdini/nodes/lop/editmaterial.html)**　指定材质路径，加载可编辑节点网络，再查看输出连接。

<a name="p-59519e02e8"></a>

**[Material Library](https://www.sidefx.com/docs/houdini/nodes/lop/materiallibrary.html)**　把材质网络写到 USD 路径。需要另外确认物体绑定关系。

<a name="p-ab78109c73"></a>

**[SOP Create](https://www.sidefx.com/docs/houdini/nodes/lop/sopcreate.html)**　在 LOP 内构建 SOP 几何并导入当前舞台。

<a name="p-355b8ab43f"></a>

**[SOP Modify](https://www.sidefx.com/docs/houdini/nodes/lop/sopmodify.html)**　在 SOP 中处理选定的 USD 图元，再把修改写回舞台。

<a name="p-ec543fd5cf"></a>

**[Alembic Import Window](https://www.sidefx.com/docs/houdini/ref/windows/import_alembic.html)**　导入前确定层级、时间范围和加载方式，按需要保留引用或展开几何。

---

[Houdini 目录](README.md) · [DDC](../README.md)
