[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# 流体算法与 FLIP 粒子重采样

[流体解算方法简介](#s-6127c79be) · [FLIP-LY](#s-2ba553ea7)

<a name="s-6127c79be"></a>

## 流体解算方法简介

流体解算方法主要有三种:<strong>基于网格欧拉方法、基于粒子的拉格朗日方法、基于网格和粒子的混合方法。</strong>

- 欧拉网格方法把流体占据的计算空间按一定规则剖分为网格然后分析被流体所充满的空间中每一个网格位置上流体的速度、压强、密度等参数随时间的变化。该方法可以较容易地保证流体的不可压缩特性但由于模拟过程中要同时把固体边界网格离散化不易于进行流固交互模拟并且会丢失精度小于网格分辨率的流体细节特征。
- 拉格朗日粒子方法从分析流体各个微团的运动着手即研究每个流体微团的速度、压强、密度等描述流体运动的参数随时间的变化状况这是一种以“实体”形式为流体建模的方法建模的基本元素就是携带流场变量的粒子。与欧拉网格方法相比拉格朗日粒子方法更直观自动保证数值求解过程中的质量守恒尤其易于进行固体边界处理和模拟流体细节。因此在电子游戏和电影特效等实际流体模拟应用中拉格朗日粒子方法变得越来越普遍

1. SPH(Smoothed Particle Hydrodynamics):是光滑粒子流体动力学方法的缩写,是在近2多年来逐步发展起来的一种无网格方法。该方法的基本思想是将连续的流体(或固体)用相互作用的质点组来描述,各个物质点上承载各种物理量,包括质量、速度等,通过求解质点组的动力学方程和跟踪每个质点的运动轨道,求得整个系统的力学行为。
2. PBD(Position Based Dynamics):PBD一般不像基于力的方法那样准确,但它们提供了视觉上的合理性。因此,这些方法的主要应用领域是虚拟现实电脑游戏和电影中的特效。由于PBD使用迭代求解器,因此它可以比传统的SPH流体求解器更有效地保持不可压缩性。它还有一个人工压力项,可以改善颗粒分布并产生良好的表面张力效果(注意飞溅物中的细丝)。最后,涡度限制被用来允许用户将能量注入流体。
3. PIC(Particle-in-cell):欧拉法可用于求解流体大畸变问题,但精度不高而且在各个区域进行物质输运时会产生严重的物质扩散,使界面和自由面的位置不能精确确定。拉格朗日法正好相反,计算精度较高,能精确确定界面和自由面但不能处理流体大畸变和在各种介质之间有剪切间断的滑移现象。针对这种情况,美国FH哈洛等人于1955年成功地把欧拉法和拉格朗日法结合起来,提出了质点网格法。
4. FLIP(Fluid Implicit Particle):P适用于等离子体模拟的隐式矩法的流体流动,在这种方法中,粒子携带描述流体所必需的一切东西(坐标,动量,质量和能量)。利用粒子数据,在网格上求解拉格朗日矩方程。然后利用这些解将粒子变量从一个时间步推进到另一个时间步。自适应网格和隐式时间差分将该方法扩展到多个时间和空间尺度流。FLP的属性的方面通过密闭涡流,瑞利泰勒

---

<a name="s-2ba553ea7"></a>

## FLIP-LY

![FLIP-LY](../../media/68dc412aeb928b.png)

<a name="s-8a39f43e0"></a>

#### flip流体系统基本操作流程(24分钟)

> FLIP原理：particle依靠存储在volume中的力转变为v而运动，而particle的属性比如压力、<strong>粘度</strong>、碰撞等也会随着粒子的运动从volume的一个voxel被带入到另一个voxel，因此解算通常是力的解算，所以<strong>解算范围框</strong>也放在volume motion中, 其中密度、粘度、divergence保存在点上

> 类似popsolver：可以直接识别sop中粒子的v属性

> 类似pyro：volume的属性需要识别映射

> Flipsolver▸particle motion▸reseeding particles插值粒子

> 默认flipsolver会修改粒子数量，也就是插值运算来保证流体表面平滑，关闭可以保证粒子恒定

- ### FLIPsource的功能
  - 添加VDB/FOG=vdbfrompolygon
  - 添加点=pointsfromvolume
- ### FLIP object

  封闭范围框
  - initial data

    可以设置发射源的方式surface sop[^n397-1]\\particle field

    初始速度

    添加viscosity\\temperature属性（加不加都行，直接使用Popwrangle添加更灵活）

    添加divergence field（<strong>如果使用divergence必须勾选</strong>）
  - guides

    粒子visualization映射[^n397-2]
  - physical
  - collisions
- ### FLIP solver
  - substeps
  - particle motion
    - behavior
    - <strong>reseeding</strong>
    - <strong>separation</strong>

      让粒子保持间隙，类似point relx
    - droplets
    - vorticity
    - rest
  - volume motion
    - <strong>解算范围框</strong>
    - 内置发射源
    - 碰撞粘连
    - <strong>粘度viscosity可以来自属性</strong>
    - <strong>密度density来自属性</strong>🕳️控制粒子的上浮与下沉
    - 空气的不可压缩
    - 扩张divergence
    - 表面张力surface tension
  - narrow band
  - distribution
- ### volume source持续发射

<a name="s-a6830f524"></a>

#### flip流体之density与pop结合制作抽象流动案例(23分钟)

- 根据平面生成粒子
- 粒子投射UV后添加颜色
- 根据颜色映射密度density属性

  ```c
  float ys=length(@Cd);
  @denstiy=fit(ys,0,1,1000,2000);
  ```
- FLIP范围框正好包裹粒子,关闭碰撞边界
- 添加一个简单的力打破平衡，如popforce
- 关闭flipsolver的reseeding
- 打开flipsolver的separation

![flip流体之density与pop结合制作抽象流动案例(23分钟)](../../media/95b9f9b203ec14.png)

---

目前的问题，[但也不是不可用](#p-389d7a2dd2)

1. 粒子的大小没有变化
2. 粒子数量太多flipsolver解算变慢
3. 粒子之间可能有间隙或者穿插

解决办法

利用flipsolver解算的volume中的[^n397-3]<strong>v field</strong>[^n397-4]来驱动popnet

- 增加pop的粒子数量
- 设置pscale
- popadvect by volumes使用flip的vel场[^n397-5]的[update velocity](05-3-POP解算、体积平流与粒子属性.md#p-2d30eb4003)
- 使用popgrain[^n397-6]和popinteract

---

<a name="s-e53eb89cc"></a>

#### flip流体之动态发射及舞动流体人案例(18分钟)

<a name="s-d73ba4ec9"></a>

#### flip流体之细节融化案例(17分钟)

> 融化的本质是改变粘度viscosity

- 使用pyrosourcespread进行融化
- 使用popwrangle把sop中的@temperature属性映射为@viscosity

  ```c
  float temp=point(0,'temperature',@ptnum);
  if(temp>0.5)
  @viscosity=10;
  ```

![flip流体之细节融化案例(17分钟)](../../media/9a53eb7a588ccf.png)

---

<a name="p-40671234d3"></a>

<a name="s-1bbe349b5"></a>

##### 目前的问题，粘度@viscosity变化不够柔和

引入i@newage作为<strong>持续增长</strong>的属性，取其中的范围作为应用的范围

```c
float temp=point(0,'temperature',@ptnum);
if(temp>0.5)
i@newage+=1;

if(@newage>1 && @newage<40)
{
@viscosity*=0.9;
@viscosity=clamp(@viscosity,20,10000);

```

![目前的问题，粘度@viscosity变化不够柔和](../../media/91765fe9a73fef.png)

---

<a name="s-99775d105"></a>

#### flip流体之divergence与啤酒泡沫(17分钟)

设置酒杯为碰撞体，设置球体发射源，创建DOP FLIP

- volumesource
- popwrangle_初始化

  ```c
  @density = 1000;
  @divergence=0;
  ```
- popwrangle_设置组in

  ```c
  float sp = length(@v);
  if(rand(@id)>chf("num") && @age>0.4 && @age<3 && sp>0.3)
  {
  @group_in=1;
  @newage+=1;
  }
  ```
- popwrangle_设置组in的密度

  ```c
  @density = 400;
  ```
- popwrangle_设置组in的divergence
- &#8203;

  ```c
  if(@newage>10 && @newage<60)
  @divergence =1;

  ```

  popwrangle_设置组in的浮力popforce

<a name="s-c3cdbf74c"></a>

#### fiip流体之空气不可压缩性及应用案例(13分钟)

<a name="s-3593437e5"></a>

#### flip流体之传递uv的三种方法(14分钟)

<a name="s-5661ba2d6"></a>

##### 方式1使用@Cd

粒子<strong>发射前赋予UV属性</strong>，解算完成后UV是保留的

如果变为polygon，可用particlefluidsurface记得传递UV属性

![方式1使用@Cd](../../media/eeb097c26949e0.png)

<a name="s-e8270e36a"></a>

##### 方式2使用@Cd

<strong>解算完成后</strong>

使用timeshift-uvproject赋予静态粒子UV

- 渲染粒子：使用attribcopy将静态粒子UV传递到动态粒子
- 渲染polygon：获取动态粒子UV后，particlefluidsurface-attribtransfer将动态UV传递给polygon

![方式2使用@Cd](../../media/85149f5fa983ae.png)

<a name="s-23088ab13"></a>

##### 方式3使用image texture

<strong>attribfrommap</strong>将texture转为@Cd属性，然后执行方式1

![方式3使用image texture](../../media/665e37c22096cc.png)

<a name="s-90ff436f8"></a>

#### fiip流体之体积驱动及制作液体填充马走路案例(21分钟)

![fiip流体之体积驱动及制作液体填充马走路案例(21分钟)](../../media/a9f051b6a74c5b.png)

- 模型准备
  - convert转为polygon
  - timeshift转为静态
    - 准备FLIP静态源粒子clip-polyfill-points from volume-outpar
    - 准备静态碰撞体collisionsource
    - 准备volume_vel用于pop advect by volume
      - 使用pointvelocity计算动态模型的点vel
      - 使用attribcopy把动态模型的vel传递给静态模型点
      - 使用vdbfrompolygon创建属性VDB out_vel
- 对静态源粒子使用FLIP 解算，并添加碰撞和advect by volume解算器
- 使用dopio提取geometry后，使用pointdefrom驱动粒子

<a name="s-c746f4fb6"></a>

#### flipsolver之narrow band与boundary layer讲解(14分钟)

narrow band：仅保留流体的表层粒子，磁盘存储体积小

> boundary layer需要先有粒子碰到才会激活，使用fill new volume则不需要碰撞激活

volume motion-use boundary layer:定义一个水箱，一直释放水

volume motion-use waterline:定义水箱里面的水平面高度

<a name="s-8c93ef9f9"></a>

#### flip流体之whitewater白水制作流程及相关工具架(28分钟)

<a name="s-b6f6f3492"></a>

#### flip流体之海豚跃起案例(24分钟)

<a name="s-f996fe392"></a>

#### flip流体之行走的流体人案例(17分钟)

<a name="p-389d7a2dd2"></a>

<a name="s-9870a8a74"></a>

#### fip流体之雕塑表面粒子流动案例(13分钟)

![fip流体之雕塑表面粒子流动案例(13分钟)](../../media/352bc52ddcfffa.png)

- 根据polygon
  - VDBfrompolygon作为碰撞体
  - scatter粒子作为FLIP源
  - 添加@gradint和@curl的vdb力来驱动FLIP粒子
- scatter粒子前添加颜色
- 根据颜色映射密度density属性到scatter粒子

  ```c
  float ys=length(@Cd);
  @denstiy=fit(ys,0,1,1000,2000);
  ```
- 关闭flipsolver的reseeding
- 打开flipsolver的separation

<a name="s-911a44d8e"></a>

#### flip流体之峡谷奔涌河流之程序化创建河岸(26分钟)

<a name="s-198ec5d1d"></a>

#### fip流体之峡谷奔涌河流之流体-白水模拟及打湿贴图(18分钟)

<a name="s-9c1c4898c"></a>

#### flip流体之峡谷奔涌河流之karma渲染(18分钟)

<a name="s-24d9c88e3"></a>

#### flip流体之疯狂流体转圈圈(15分钟)

<a name="s-1ede8cb67"></a>

#### flip流体之粒子抽象海洋案例(19分钟)

<a name="s-fe6d060b7"></a>

#### flip流体之驱动pop粒子的抽象动画(20分钟)

<a name="s-57fafea0c"></a>

#### flip流体之sop下flip操作流程(17分钟)

<a name="s-9b9bcbd60"></a>

##### FLIP Container

容器：定义范围框[^n397-7]和需要的属性/场[^n397-8]

可以默认识别的属性有

- density
- viscosity
- divergence
- divergence

<a name="s-431510e58"></a>

##### FLIP Boundary

发射器：定义流体的发射源

<a name="s-1188911dd"></a>

##### FLIP Collide

碰撞器：可以动画，可以多个collide

<a name="s-6200a4248"></a>

##### FLIP Solver

解算器：可以注水waterline，reseeding, separation, 粒子显示等

<a name="s-1d71063e2"></a>

#### flip流体之超实用变形工具架及改造应用(20分钟)

[^n397-1]: sop geo<br>flip object把geo surface再转换为粒子<br>缺点是无法自由控制粒子的属性

[^n397-2]: 在dop外可以使用color的ramp from attribute

[^n397-3]: dopimportfield

[^n397-4]: dopimportfield

[^n397-5]: 使用dopio仅仅导出vel场即可

[^n397-6]: 关闭统一大小

[^n397-7]: 可以动画

[^n397-8]: 如果不是默认的属性/场，比如@Cd，那么就需要自定义<br>然后才可以使用发射源定义的Cd属性，同时也会创建此属性的field<br><br>而DOP里面Cd是直接存在于点属性上的，不需要创建field

返回主章　[DOP动力学框架与四大解算器](../05-DOP动力学框架与四大解算器.md)

---

[Houdini 目录](../README.md) · [DCC](../../README.md)
