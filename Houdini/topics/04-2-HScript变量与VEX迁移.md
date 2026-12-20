[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# HScript 变量与 VEX 迁移

[VEX 编程与变量](#s-c6aa75d88) · [houdini 全局变量局部变量](#s-8cfab1fe2) · [扒一扒houdini中的局部变量与vex变量](#s-4085dc678) · [【Houdini】 VEX之二 全局变量与局部变量 - 简书](#s-845356c43) · [Hscript全局变量](#s-9bcf23b6e) · [Hscript局部变量](#s-55d999ce8) · [从Hscirpt迁移到VEX](#s-8bae0764c)

<a name="s-c6aa75d88"></a>

## VEX 编程与变量

VEX即 Vector Expression Language ，Houdini内置的脚本语言。它是一种语法上与C类似的编程语言，它的性能非常高，几乎可以媲美C/C++。

一般在AttributeWrangle中编写（按Tab-A-W可以快速检索到该节点），Attribute VOP是可视化节点式编写，Ctrl-Enter快捷键能够执行编写的VEX代码。

带有@的名称是attribute，数据位于几何体上，Houdini常用属性可以不指定前缀类型，如下表；否则，需要在@前方指定属性类型，默认为f。

可在官方 VEX-Function API或在软件中按下F1参阅。

[Expression cookbook (sidefx.com)](https://www.sidefx.com/docs/houdini/ref/expression_cookbook.html)

In Houdini, you can use expressions in parameters and in VEX snippets to accomplish complex and interesting effects with just a bit of math. This page demonstrates a few useful formulas and tricks to use in expressions.

- See [expressions](https://www.sidefx.com/docs/houdini/network/expressions.html) for the basics of HScript expressions. See [VEX](https://www.sidefx.com/docs/houdini/vex/index.html) for more about the VEX language.
- On this page the expressions listed often have ch() functions to access values from parameters. See [spare parameters](https://www.sidefx.com/docs/houdini/network/spare.html) for how to set up custom parameters your expressions can use.
- Future versions of Houdini will move toward having users use VEX to modify geometry instead of allowing HScript expressions to modify local variables, because VEX is much faster.

| 变量 | 含义 |
| --- | --- |
| @Cd | Color 颜色，注意大小写 |
| @P | Position 坐标 |
| @N | Normal 法线 |
| @ptnum | point number 顶点编号 |
| @numpt | number point 顶点总数 |
| @group_name | 名为name的组，赋值为1代表进组，0移除 |
| @pscale | 等比缩放 |
| @scale | 非等比缩放{x,y,z} |
| @accel | 加速度 |
| @center | 轴心点 |
| i@name | 创建名为name的int型属性 |
| f@name | float属性 |
| f\[\]@name | float型数组（属性） |
| float a\[\] | float型数组（变量） |
| value\[start🔚step\] | start和end左闭右开，-值代表从后向前。step=-1意为倒着输出，每次+1 |
| u/v/p@name | 二/三/四维向量属性 |
| 2/3/4@name | 2×2/3×3/4×4矩阵属性 |
| s@name | String属性 |
| @opinput1_Cd | 读取第二个输入端的Cd属性，若非常用属性@前注明类型 |
| \$E | 自然对数 |
| \$PI | 圆周率 |
| @Time | 当前时间 |
| @Frame | 当前帧 |
| @Timeinc | 帧与帧之间的时间间隔，单位为秒 |
| @SimFrame | 解算到了第几帧，仅限动力学节点中使用 |
| @SimTime | 解算到了第几秒，仅限动力学 |

---

<a name="s-8cfab1fe2"></a>

## houdini 全局变量局部变量

- [Parameter expressions && 全局变量 --- 参数表达式 (sidefx.com)](https://www.sidefx.com/docs/houdini/network/expressions.html)
- [Attribute Create && 局部变量--- 属性创建 (sidefx.com)](https://www.sidefx.com/docs/houdini/nodes/sop/attribcreate.html)
- [Expression cookbook --- 表达式说明书 (sidefx.com)](https://www.sidefx.com/docs/houdini/ref/expression_cookbook.html)

---

| \$ Playback | @ vex | 解释 |
| :--- | :--- | :--- |
| \$FPS |  | FPS |
| \$FSTART |  | 起始帧 |
| \$FEND |  | 结束帧 |
| \$F | @Frame | 当前帧 |
| \$NFRAMES |  | 总帧 |
| \$RFSTART |  | 预览起始帧 |
| \$RFEND |  | 预览结束帧 |
| \$T | @Time | 当前时间 |
| \$TLENGTH |  | 总时长 |
| \$TSTART |  | 起始时间 |
| \$TEND |  | 结束时间 |
| \$ACTIVETAKE |  | 当前场名 |
| \$E |  | 2.71. |
| \$PI |  | 3.14 |
| \$HFS |  | 安装路径 |
| \$HH |  | 安装路径/houdini |
| \$HOME |  | 主目录路径Document文件夹 |
| <strong>\$HIP</strong> | 默认路径为用户文件夹 | 场景路径 |
| <strong>\$JOB</strong> | 默认路径为用户文件夹 | 项目路径 |
| <strong>\$HIPFILE</strong> |  | 场景路径+扩展名 |
| <strong>\$HIPNAME</strong> |  | 文件名 |
| \$OS |  | 节点名 |
| \$CH |  | 通道名 |

| \$ Hscript | @ vex | 解释 |
| :--- | :--- | :--- |
| 基础类型 |  |  |
| \$PT | @ptnum |  |
| \$NPT | @numpt |  |
| \$PRIM | @primnum |  |
| \$NPRIM | @numprim |  |
| \$VTX, \$NVTX |  | 顶点 |
| \$N | @N | 法线 |
| \$NX,\$NY,\$NZ |  |  |
| \$V | @v |  |
| \$VX, \$VY, \$VZ | @v.x @v.y @v.z | 速度 |

| \$ Hscript | @ vex | 解释 |
| :--- | :--- | :--- |
| 空间类型 |  |  |
| \$TX, \$TY, \$TZ | @P | 第一端口位置 |
| \$TX2, \$TY2, \$TZ2 |  | 第二端口位置 |
| \$RESTX/Y/Z |  | 初始化位置 |
| \$BBX, \$BBY, \$BBZ | relbbox(0,@P).x<br>relbbox(0,@P).y<br>relbbox(0,@P).z<br> | 相对bound ing box的位置，数字均为0-1 |
| \$SIZEX<br>\$SIZEY<br>\$SIZEZ<br> | vector size = getbbox_size(0); <br>// size.x, size.y, size.z<br> | 整体尺寸 |
| \$X/Y/ZMIN<br>\$X/Y/ZMAX<br> | vector min; vector max; <br>getbbox(0, min, max); <br>// min.x, min.y, min.z, max.x, max.y, max.z<br> | 整体在XYZ的最小/最大坐标值 |
| \$CEX<br>\$CEY<br>\$CEZ<br> | vector cent =getpointbbox_center(0); <br>// cent.x, cent.y, cent.z<br> | 整体中心坐标值centroid("../",D_x)centroid("../",D_y)centroid("../",D_z) |

| \$ Hscript | @ vex | 解释 |
| :--- | :--- | :--- |
| 渲染类型 |  |  |
| \$CR, \$CG, \$CB | @Cd |  |
| \$CA | @alpha |  |
| \$PSCALE | @pscale |  |
| \$WIDTH | @width |  |
| \$ID | @id |  |
| \$AGE |  |  |
| \$LIFE |  |  |
| \$UPX,\$UPY,\$UPZ |  |  |
| \$MAPU/V/W | @uv.x@uv.y@uv.z |  |

| \$ Hscript | @ vex | 解释 |
| :--- | :--- | :--- |
| 特殊节点 |  |  |
| \$CY, \$NCY |  | 拷贝数量 拷贝总数 |
| copystamp |  |  |
| \$PT, \$TPT |  | 拷贝点 |
| copystamp |  |  |
| \$AREA |  | measure |
| \$PERIMETER |  | measure |

<a name="s-15fa7fcc4"></a>

#### [LOCALS](https://www.sidefx.com/docs/houdini/nodes/sop/attribcreate.html)

[Note](http://attribute%20create%20%28sidefx.com%29/)

<a name="s-4aaae5b2c"></a>

##### AGE

The seconds a particle in the template has been alive.

<a name="s-8257a9cef"></a>

##### ARC

Arc length distance from root in the [L-systems](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html).

<a name="s-bf1a890e6"></a>

##### AREA

The surface area of the primitive (created by the [Measure SOP](https://www.sidefx.com/docs/houdini/nodes/sop/measure.html)).

<a name="s-0f5ca3b21"></a>

##### BBX, BBY, BBZ

The point’s relative position in the bounding box.

<a name="s-09acbb7d1"></a>

##### CA

Point or vertex alpha value.

<a name="s-0943cb8e7"></a>

##### CEX, CEY, CEZ

The centroid of the geometry.

<a name="s-ae973208f"></a>

##### COMX, COMY, COMZ

Center of mass.

<a name="s-a9c2428bc"></a>

##### CR, CG, CB

Diffuse point or vertex color.

<a name="s-9a9705cb0"></a>

##### CREASE

Point or vertex crease weight value.

<a name="s-6c47a2b1f"></a>

##### DIST

Distance from particle to last collision.

<a name="s-59639a27b"></a>

##### DIV

Number of divisions to build the circle swept with Polywire (created by [L-systems](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html)).

<a name="s-bf0f6909d"></a>

##### DRAG

Point drag.

<a name="s-92e69a20c"></a>

##### GEN

Generation in the [L-systems](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html).

<a name="s-89f89c02c"></a>

##### ID

The ID of the particle in the input.

<a name="s-4396a695d"></a>

##### LAGE

The age of the point in the [L-system](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html) computation.

<a name="s-13a0b72ce"></a>

##### LIFE

Percent of total life used (from 0 to 1).

<a name="s-ec8fb2ccd"></a>

##### LOD

Level of detail.

<a name="s-156af9227"></a>

##### MAPU, MAPV, MAPW

Point or vertex texture coordinates.

<a name="s-26ffa7ddd"></a>

##### MASS

Point mass.

<a name="s-0a9e7cdad"></a>

##### MAT

The string name of the current material (the value of the shop_material attribute).

<a name="s-adb752561"></a>

##### MAXLAYER

The number of layers that are considered active for display.

<a name="s-c78c54ea4"></a>

##### NPT

The total number of points in the template geometry.

<a name="s-0e586eb87"></a>

##### NX, NY, NZ

Normal vector.

<a name="s-5fa33c2ee"></a>

##### PERIMETER

The perimeter of the primitive (created by the [Measure SOP](https://www.sidefx.com/docs/houdini/nodes/sop/measure.html)).

<a name="s-25c872e9b"></a>

##### PR, NPR

Primitive number & total number of primitives.

<a name="s-8bd54c4d0"></a>

##### PSCALE

Particle Scale.

<a name="s-7c4c910b0"></a>

##### PT

The point number of the currently processed point.

<a name="s-5d457c4cf"></a>

##### RESTX, RESTY, RESTZ

The rest position.

<a name="s-43fb860c5"></a>

##### SEGS

Number of segments to divide a curve up into in Polywire (created by [L-systems](https://www.sidefx.com/docs/houdini/nodes/sop/lsystem.html)).

<a name="s-53a43ff2d"></a>

##### SIZEX, SIZEY, SIZEZ

The size of the bounding box.

<a name="s-194413302"></a>

##### SPRINGK

Elasticity of a point.

<a name="s-6f56dc838"></a>

##### TENSION

Spring tension of an edge.

<a name="s-a9db4b16c"></a>

##### TX, TY, TZ

Point position.

<a name="s-47299a86e"></a>

##### TW

See WEIGHT.

<a name="s-7b5da2e03"></a>

##### UPX, UPY, UPZ

The vector pointed in the up direction.

<a name="s-78e52ffb2"></a>

##### VTX, NVTX

Vertex number & total number of vertices.

<a name="s-cae3a18af"></a>

##### VX, VY, VZ

Velocity direction.

<a name="s-d9ce8f10b"></a>

##### WEIGHT

Point spline weight.

<a name="s-5e3d4c8c3"></a>

##### WIDTH

The width of the curve. Used by [mantra](https://www.sidefx.com/docs/houdini/nodes/out/ifd.html) for rendering curves & polywire for generating trees.

<a name="s-9972f52ee"></a>

##### XMIN, XMAX

The X extents of the bounding box of the geometry.

<a name="s-cc1bbefdd"></a>

##### YMIN, YMAX

The Y extents of the bounding box of the geometry.

<a name="s-b94f5ae6a"></a>

##### ZMIN, ZMAX

The Z extents of the bounding box of the geometry.

---

<a name="s-4085dc678"></a>

## 扒一扒houdini中的局部变量与vex变量

[http://sx8d.com/news_show/index?newsid=17912dc6ca484d0396238dffabadc0c7](http://sx8d.com/news_show/index?newsid=17912dc6ca484d0396238dffabadc0c7)

很多初学者会被houdini中各种变量的写法搞得晕头转向，特别是houdini15之后对vex的大量使用，很多看老教材的同学发现局部变量不起作用了，被弄得无所适从。

这里，小编就尽所能给大家解释一下，其实这里是两套系统完成同样的功能而已。

本文会部分会收录在即将出版的houdini书本中，敬请期待

<a name="s-7bbe00624"></a>

#### <strong>1attribute create不起作用了？</strong>

这个是最常见的旧版本教程里的问题。添加attribute create节点，创建自定义属性var，使用\$VAR就可以进行局部变量访问，但是在houdini15之后就不可以了。

- 这里最核心的问题在于旧版本的houdini默认是勾选 local variable把创建的属性转化为局部变量，而新版本默认是关闭的。

  > 默认开启后，不输入任何值，那么局部变量就是变量的大写形式 var→\$VAR。当然，你也可以手动输入你需要的局部变量名字（一般不会这样操作）。
- 转化为局部变量后我们在spreads中查看
- 没有开启local variable的情况下：只有在对应层级多了var这个属性
- 开启了local variable的情况下：在detail层级还会多了一个把var转化为局部变量VAR的过程
- 所以，如果大家想按照旧版教程使用attribute create创建局部变量，那么记得勾选这个选项就行了。

![1attribute create不起作用了？](../../media/78e2976facee80.jpg)

<a name="s-3ff0b4213"></a>

#### <strong>2局部变量/全局变量的写法</strong>

- 一般是\$符号+大写字母，但是也有不少特殊的写法
- 比如位置 TX,TY,TZ，还有颜色是CR,CB,CG，这些特殊的写法就需要死记硬背了
- 除了上面常用的局部变量和全局变量外（从帧开始，因为这些变量不需要任何的局部节点和属性都可以存在的，所以称为全局变量）
- 还有比较常用的对于copy节点中的局部变量
- \$CY 表示当前拷贝的顺序（第几份）
- \$NCY 表示拷贝的总数量

![2局部变量/全局变量的写法](../../media/ecb2f7c300b4db.jpg)

<a name="s-7a3a27747"></a>

#### <strong>3vex变量的写法</strong>

- @+变量名字（大部分不需要大写）
- 当然，vex中也有部分比较特殊的写法（比如@Frame需要开头大写，@P需要缩略大写）
- 对于特殊vex变量的记忆
- 直接创建vop（pointvop，attribute vop等都一样）进入内部，找到geometryvop global节点，里面就是常用vex变量写法
- 也可以通过添加houdini16中的point_old节点，都使用使用了vex变量（旧版本point中使用\$TX,\$TY,\$TZ)

  ![3vex变量的写法](../../media/90fe2b55affb3d.jpg)

![3vex变量的写法](../../media/68f8e5851ad03c.png)

<a name="s-96972d808"></a>

#### 4为什么是vex取代局部变量

1. 更加直接和简洁，比如上面定义的var，不需要通过转化为\$VAR,可以直接使用@var进行调用
2. vex电脑运行效率更高（速度更快）
3. vex更加统一，比如之前的位置 @P颜色是@Cd,如果要访问里面的分量通道，使用点格式，比如@P.x,@Cd.r(@Cd.x也是可以的）。并且vex除了在sop和shader中广泛使用，在dop中的粒子也是非常常用的，可以贯穿整个houdini，实现统一。
4. vex除了调用变量，更多的是一些表达式和函数的调用，使用wrangle节点可以完成绝大部分节点的功能。创建变量非常方便

在houdini中，越来越多的节点除了局部变量外也支持vex变量（除了一些比较旧的节点）并且有很多新的节点只支持vex变量，所以这小编建议大家尽量使用vex变量（即使看到旧教材中做法，试着使用vex变量来实现）

<a name="s-75d29b0de"></a>

#### <strong>5是不是局部变量/全局变量就没用了？</strong>

这倒不是，特别是全局变量还是非常有用的

比如\$T,\$FF,\$HIP,\$OS等代表时间，工程文件路径,节点名字，在控制紊乱变化，输出路径中等都非常有用。

某些节点的局部变量比如copy中的\$CY和\$NCY也是比较常用。

<a name="s-8728a2bc4"></a>

#### <strong>6如何创建属性</strong>

创建属性的方法有非常多，这里主要讲解最常用的attributecreate和wrangle节点

<a name="s-1ca8b5c45"></a>

##### attributecreate 注意四个部分

- 1name 名字
- 2class 层级
- 3type 数据类型
- 4赋值
- 当然，这里还有是否需要转化为局部变量和size就是里面的元素多少需要注意

![attributecreate 注意四个部分](../../media/165dc12553a361.jpg)

<a name="s-545dcde5d"></a>

##### 对于wrangle中创建属性同样需要上面的几个元素

- run over 代表选择层级，f表示浮点类型，@rot变量名字是rot，赋值是1.0，还有分号结尾
- 常用的vex的数据类型有
- i整形
- f浮点
- s字符
- v矢量
- marix 矩阵
- ......

![对于wrangle中创建属性同样需要上面的几个元素](../../media/e748753841750e.png)

<a name="s-f4f45fef5"></a>

#### <strong>7如何把变量转化为局部变量/全局变量</strong>

<a name="s-7d29f7924"></a>

##### 创建全局变量

- 除了默认已有的全局变量，我们可以通过Edit▸aliases and variable 别名和变量中进行设定
- 在这里添加了一个\$MYNAME局部字符变量，用来存储我的名字carldrifter
- 大家还可以存储自己常用的工程文件路径或者数值等。

![创建全局变量](../../media/29e84bd296424d.png)

<a name="s-8270c5f8c"></a>

##### 把已有的属性转化局部变量方法

![把已有的属性转化局部变量方法](../../media/389d0e823eff00.jpg)

![把已有的属性转化局部变量方法](../../media/ae998318762a10.png)

![把已有的属性转化局部变量方法](../../media/9e2fbc667a00b8.png)

方法一 attribute create的方法，勾选local vairable进行转化，注意输入同样的名字，激活local variable，并且关闭write value 创建值(否者会覆原来的值）

方法二 wrangle中转化局部变量的方法

使用函数addvariablename(输入端口，原来名字，后来名字)

方法三 在vop中转化成局部变量的方法 add attribute节点

旧版教程中使用add attribute节点进行输出输出自定义属性，现在使用的是bind export节点，而add attribute节点仅保留转化为局部变量的功能。

---

<a name="s-845356c43"></a>

## 【Houdini】 VEX之二 全局变量与局部变量 - 简书

[https://www.jianshu.com/p/2adc4cb6791e](https://www.jianshu.com/p/2adc4cb6791e)

有群友整理了笔记 存下来以供学习。为了更好的理解引用符号@ 和\$

以下：

@是接属性，\$接变量

![【Houdini】 VEX之二 全局变量与局部变量 - 简书](../../media/3043c0071f39e4.webp)

![【Houdini】 VEX之二 全局变量与局部变量 - 简书](../../media/886f9486d8e02a.webp)

![【Houdini】 VEX之二 全局变量与局部变量 - 简书](../../media/e9cd73f5dece72.webp)

![【Houdini】 VEX之二 全局变量与局部变量 - 简书](../../media/ae61622e20fbe2.webp)

---

<a name="s-9bcf23b6e"></a>

## Hscript全局变量

<a name="s-d658a4813"></a>

### Hscript全局变量(主要用于在参数里调用，部分可在VEX中调用)

```c
//*******时间（单位帧）******************************
$FSTART            //动画时间线的第一帧
$FEND              //动画时间线的最后一帧
$FPS               //帧率
$F                 //当前帧(整数型)
$FF                //当前帧(浮点型).需关闭左下角Global Animation Options>>>Integer Frame Values
$NFRAMES           //动画总帧数 $NFRAMES=$FEND-$FSTART+1
$RFSTART           //Playbar动画播放条的开始帧
$RFEND             //Playbar动画播放条的结束帧

//*******时间（单位秒）*******************************
$T                 //当前时间(浮点型) $T=($F-1)/$FPS
$TLENGTH           //动画总时长
$TSTART            //动画开始时间
$TEND              //动画结束时间

//*******数学常量*********************************
$E                 //自然对数,5位小数
$PI                //圆周率,5位小数

//*******通道************************************
$OS                //当前节点名
$CH                //当前通道名

//*******渲染************************************
$N                 //当前渲染的帧
$NRENDER           //总共渲染的帧

//*******文件路径*********************************
$ACTIVETAKE        //当前take的名字
$HFS               //Houdini的安装目录
$HH                //Houdini的资源文件夹$HH=$HFS/houdini
$HIP               //当前工程文件存放的文件夹
$HIPFILE           //当前场景文件的完整路径,包括文件的扩展名(文件格式后缀)
$HIPNAME           //当前场景的名字,没有扩展名
$HOME              //Home文件路径
$JOB               //项目路径
```

---

<a name="s-55d999ce8"></a>

## Hscript局部变量

<a name="s-1f62e541e"></a>

### Hscript局部变量(主要用于在参数里调用，部分可在VEX中调用)

```c
//*******常用属性******************************
$PT                    //点序号
$NPT                   //点总数
$PR                    //面序号
$NPR                   //面总数
$VTX                   //顶点序号
$NVTX                  //顶点总数
$N                     //输入的总点数
$NX/Y/Z                //法线
$UPX/Y/Z               //向上的量
$MAPU/V/W              //UV
$VX/Y/Z                //速度

//*******位置和BOX*******************************
$TX/Y/Z                //1号输入端的位置
$TX2/Y2/Z2             //2号输入端的位置
$BBX/Y/Z               //每个点相对于box的位置
$SIZEX/Y/Z             //BOX的大小
$X/Y/ZMAX;$X/Y/ZMIN    //BOX的最大最小坐标
$CEX/Y/Z               //BOX的中心坐标
$RESTX/Y/Z             //初始化BOX的中心位置

//*******渲染属性*********************************
$CR/G/B                //颜色
$CA                    //透明度
$PSCALE                //大小
$WIDTH                 //宽度

//*******粒子************************************
$ID                    //ID
$AGE                   //年龄
$LIFE                  //生命

//*******特殊************************************
$AREA                  //面积
$PERIMETER             //周长
$CY                    //拷贝数量(只适用于Copystamp)
$NCY                   //拷贝总数(只适用于Copystamp)
$PT                    //拷贝点(变化)(只适用于Copystamp)
$TPT                   //拷贝点(不变)(只适用于Copystamp)
```

---

<a name="s-8bae0764c"></a>

## 从Hscirpt迁移到VEX

<a name="s-af31b7e70"></a>

### Hscirpt中的变量在VEX中的表示

```c
Hscript                  VEX                           说明
//*******常用全局变量********************************************************
$F                      @Frame                        当前帧
$T                      @Time                         当前时间
$FPS                    $FPS                          帧率
$Pl                     $PI                           圆周率π
$E                      $E                            自然数e
$FSTART                 $FSTART                       动画开始帧
$FEND                   $FEND                         动画结束帧
$RFSTART                $RFSTART                      Playbar开始帧
$RFEND                  $RFEND                        Playbar结束帧
$NFRAMES                $NFRAMES                      总共的帧数
$TSTART                 $TSTART                       开始的时间，单位秒
$TEND                   $TEND                         结束的时间，单位秒
$TLENGTH                $TLENGTH                      时间长度，单位秒

//*******常用属性************************************************************
$PT $NPT                @ptnum,@numpt                 整型，点序号和点总数
$PR $NPR                @primnum,@numprim             整型，面序号和面总数
$VTX $NVTX              @vtxnum,@numvtx               整型，顶点序号和顶点总数
$N                      npoints(Geometry)             使用函数获取输入的总点数
$NX,$NY,$NZ             @N.x,@N.y,@N.z                矢量，法线通过点格式获得三个分量
$UPX,$UPY,$UPZ          @up.x,@up.y,@up.z             矢量，向上通过点格式获得三个分最
$MAPU/V/W               @uv.x,@uv.y,@uv.z             矢量，通过点格式获得三个分量
$VX,$VY,$VZ             @v.x,@v.y,@v.z                矢量，速度通过点格式获得三个分量

//*******位置和BOX************************************************************
$TX,$TY,$TZ             @P.x,@P.y,@P.z                矢量@P，位置通过点格式获得三个分量
$TX2,$TY2,$TY2          point(物体,属性,点序号)        访问第二端口点的位置，也可以通过@opinput1_P快速获得
$BBX,$BBY,$BBZ          relpointbbox(Geomentry,@P)    返回矢量，每个点的相对坐标
$SIZEX,$SIZEY,$SIZEZ    getbbox_size(Geometry)        返回矢量，整体物体的大小
$XMAX,$XMIN             getbbox_max() getbbox_min()   返同矢量，整体体物体的最大最小值
$CEX,$CEY,$CEZ          getbbox_center(Geometry)      返回矢量，获得物体的中心
$RESTX/Y/Z              @rest                         矢量，通过点格式获得三个分量

//*******渲染属性************************************************************
$CR,$CG,$CB             @Cd.r,@Cd.g,@Cd.b             矢量，通过点格式获得三个分量
$CA                     @Alpha                        浮点，透明度
$PSCALE                 @pscale                       浮点，粒子大小
$WIDTH                  @width                        浮点，粒子大或者线宽度

//*******粒子****************************************************************
$ID                     @id                           整型，点的id
$AGE                    @age                          浮点，粒子当前年龄
$LIFE                   @life/@nage                   浮点，寿命/浮点，寿命比例0-1

//*******特殊节点************************************************************
$CY $NCY                无                            Copystamp
$PT$TPT                 无                            Copystamp
$AREA                   @area                         Measure 面积
$PERIMETER              @perimeter                    Measure周长
```

返回主章　[VOP与VEX核心编程](../04-VOP与VEX核心编程.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
