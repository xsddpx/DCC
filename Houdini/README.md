[← DDC](../README.md)

# Houdini

[快捷键速查](01B.md) · [按面板查键位](01A.md) · [全局速览](00.md) · [专题目录](topics/README.md) · [节点速查](glossary.md) · [工程与缓存](projects.md)

按网络和数据流查节点。先确定几何、属性或场在哪一层发生变化，再看求解器和缓存。

## 常见问题

- 点跟不住变形表面　→　[散点附着与 Point Relax](topics/02-6.md#s-a35699a97)
- 从输入面取属性　→　[primuv 与最近点查询](topics/04A-1.md#s-e7d8fce2d)
- 检查布料被拉长　→　[拉伸与弯曲约束](topics/05B-2.md#s-b98fd9798)

## 章节

| 编号 | 章节 | 专题 |
| --- | --- | --- |
| 00 | [全局速览](00.md) | [全部专题](topics/README.md) |
| 01 | [界面、快捷键、工程与环境变量](01.md) | [网络上下文、节点标志与烹饪](topics/01-1.md) · [Display Options 视口参数](topics/01-2.md) · [参数引用、表达式与文件名](topics/01-3.md) · [工程打包、环境变量与插件](topics/01-4.md) |
| 01B | [快捷键速查](01B.md) | [视口、节点与多边形选择](topics/01B-1.md) |
| 02 | [SOP几何体与程序化建模](02.md) | [点、顶点与图元类型](topics/02-1.md) · [曲线切分、连接与扫掠](topics/02-2.md) · [UV、射线投射、速度与时间](topics/02-3.md) · [复制朝向、区域打包与循环](topics/02-4.md) · [骨骼捕获、局部变换与矩阵附着](topics/02-5.md) · [SOP 节点与建模笔记](topics/02-6.md) |
| 03 | [Volume、VDB与地形基础](03.md) | [体积采样、VDB 与可视化](topics/03-1.md) · [体积变形、云层与噪波](topics/03-2.md) |
| 04 | [VOP与VEX核心编程](04.md) | [Wrangle、VOP 与变量作用域](topics/04-1.md) · [HScript 变量与 VEX 迁移](topics/04-2.md) · [VEX 类型、运算与函数定义](topics/04-3.md) · [条件分支、循环与通道读取](topics/04-4.md) · [字符串、转义与 UTF-8](topics/04-5.md) · [属性类别、索引与组](topics/04-6.md) · [VEX 属性英文字典](topics/04-7.md) · [矩阵、四元数与点朝向](topics/04-8.md) |
| 04A | [VEX高频函数、半边拓扑与实战代码库](04A.md) | [空间查询、点云与半边拓扑](topics/04A-1.md) · [内置函数、类型转换与数值映射](topics/04A-2.md) · [曲线长度、颜色与采样代码](topics/04A-3.md) · [VEX 入门与 CGWiki 阅读路线](topics/04A-4.md) |
| 05 | [DOP动力学框架与四大解算器](05.md) | [动力学输入、数据与求解顺序](topics/05-1.md) · [POP 发射、受力与碰撞](topics/05-2.md) · [POP 解算、体积平流与粒子属性](topics/05-3.md) · [流体算法与 FLIP 粒子重采样](topics/05-4.md) |
| 05A | [Pyro烟火与微解算器深度指南](05A.md) | [Pyro 视口、烟雾与边界](topics/05A-1.md) · [火焰、散度与爆炸源](topics/05A-2.md) · [烟雾混合、自建场与细节控制](topics/05A-3.md) · [Gas 微解算器与速度场](topics/05A-4.md) · [Pyro 源、栅格化与后处理](topics/05A-5.md) |
| 05B | [Vellum解算器与全约束百科](05B.md) | [Vellum 求解、质量与后处理](topics/05B-1.md) · [拉伸、弯曲与约束分类](topics/05B-2.md) · [附着、焊接与动态约束](topics/05B-3.md) · [软体、毛发、气球与颗粒](topics/05B-4.md) · [Vellum 属性表与课程笔记](topics/05B-5.md) |
| 06 | [COP · Copernicus与图像处理](06.md) | [Copernicus 与 OpenFX 插件](topics/06-1.md) |
| 07 | [CHOP通道网络与程序化动画](07.md) | — |
| 08 | [TOP(PDG)任务自动化与Wedge变体](08.md) | [PDG 工作项与批量变体](topics/08-1.md) |
| 09 | [材质(SHOP→MAT)与Karma渲染速通](09.md) | [渲染设置与水下透射光](topics/09-1.md) |
| 09A | [Solaris与USD核心工作流](09A.md) | [USD 图层、SOP 导入与 MaterialX](topics/09A-1.md) |
| 10 | [HDA数字资产、MPlay与常见问题](10.md) | [资产属性、MPlay 与 Flipbook](topics/10-1.md) · [操作技巧与常见陷阱](topics/10-2.md) |
| 11 | [跨软件互通(C4D、Alembic、FBX)与缓存体系](11.md) | [工程格式、缓存写入与 ROP](topics/11-1.md) · [C4D、Alembic 与 FBX 互通](topics/11-2.md) |
| 12 | [综合FX特效案例架构库](12.md) | [魔法粒子与能量消散](topics/12-1.md) · [冲击波、旋转能量与火花](topics/12-2.md) · [动态云分层与批量模拟](topics/12-3.md) |

## 参考手册

[SideFX Houdini](https://www.sidefx.com/docs/houdini/) · [VEX 函数](https://www.sidefx.com/docs/houdini/vex/functions/index.html) · [许可版本](https://www.sidefx.com/products/compare/)

按当前节点文档查参数。工程中的旧版节点、第三方插件与自定义热键可能和本机不同。

[Blender](../Blender/README.md) · [Render](../Render/README.md)
