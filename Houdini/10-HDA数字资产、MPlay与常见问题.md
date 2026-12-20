[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 10 · HDA 数字资产、MPlay 与实战避坑全字典（完整整合 100 条陷阱）

[HDA 数字资产与 Asset Properties 参数设计](#s-d7c4c7ac9) · [MPlay 查看器与 Flipbook 拍屏（防覆盖 3 法 & 20+ 快捷键）](#s-31fbaaf4f) · [场景文件与许可](#s-2e982dd96) · [《Houdini 100 个技巧与陷阱》分类完整字典](#s-d61943d3a)

> [!NOTE]
> **本章定位**
> 完整保留并深化 **HDA 参数设计规范**、**`MPlay` / `Flipbook` 防覆盖多开技巧与 20+ 快捷键速查**、**`.hipnc` 许可管理**、逐条核验补齐后的 **《Houdini 100 个技巧与陷阱》全部核心条目**，以及 **现代 Pyro / Vellum 常见问题**（联动 [Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md) 与 [Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md)）。

---

<a name="s-d7c4c7ac9"></a>

## 一、HDA 数字资产与 Asset Properties 参数设计

**看图**　HDA 面板中只暴露需要调节的参数。先锁定测试副本，再检查内部引用、默认值和输入顺序。

| 类型属性 | 参数接口 |
| :---: | :---: |
| ![类型属性](../media/1f50ab544c1677.png) | ![参数接口](../media/7beee6e39ce9b7.png) |

<a name="s-abcff2a76"></a>

### 1. 进入参数编辑的 3 种方式
选中 `Subnet` → 右键 `Digital Asset → Create New...` 创建 `.hda` 后：
1. 菜单 `Assets → Edit Asset Properties`
2. 节点右键底部 **`Type Properties...`**（修改全局生效于所有同类 HDA）
3. 参数面板齿轮 **`Edit Parameter Interface`**（仅修改当前单个节点或普通节点加控制滑条）

<a name="s-8c7125980"></a>

### 2. Parameters 设计核心规则
- **调用本质**：该界面本质是代理调用本节点或内部节点的参数；从左侧拉 Float 到中间也是先挂载参数再供内部引用。
- **`Name` vs `Label`**：`Name` 是代码/表达式引用的**全局标识**（不可重复、禁止中文空格）；`Label` 是界面显示名（可中文可重复）。
- **`Channels` 标签页**：可直观追溯当前参数被内部哪些节点路径引用，或设默认表达式。
- **其他标签页**：`Basic`（图标、最小/最大输入口数）、`Node`（默认输出与交互手柄）、`Input/Output`（端口悬停说明）、`Scripts/Code`（`OnCreated` / `OnLoaded` Python 回调）。

---

<a name="s-31fbaaf4f"></a>

## 二、MPlay 查看器与 Flipbook 拍屏（防覆盖 3 法 & 20+ 快捷键）

<a name="s-c75aa849a"></a>

### 1. Flipbook 拍屏与「防新拍屏覆盖旧窗口」3 种方法
点击 3D 视口左下角相机图标即可录屏直进 **`MPlay`**（拍屏前按 `D` 关辅助线/降抗锯齿提速；开 `HDR Rendering` 可保留 HDR 浮点范围）。默认每次新拍屏会覆盖现有 MPlay 窗口，可通过以下 **3 招彻底防止覆盖**：
1. **`Start New Sequence`**：拍屏前在设置里点击，下次新开独立 MPlay 窗口。
2. **`Disconnect`**：点击 MPlay 窗口上的断开按钮（右侧监听图标随之消失），当前窗口彻底冻结不再被覆盖，下次拍屏自动新开窗口。
3. **`Flipbook Session Label`（多开 Houdini 神器）**：在 Flipbook 设置的 `Session Label` 下拉菜单选择**按 PID（进程 ID）区分的内置表达式**——同一台机器同时打开多个 `untitled.hip` 或多个版本工程时，各自只刷新自己对应的 MPlay 窗口，互不覆写干扰！

<a name="s-eb62512a0"></a>

### 2. MPlay 高频快捷键速查表（20+ 神键）
| 分类 | 快捷键 | 功能与排错用途 |
| :--- | :--- | :--- |
| **通道与多层 EXR** | `~` / `1` `2` `3` `4` | 全彩 RGB / 单独切换 R、G、B、A 通道 |
| | **`Shift + [` / `Shift + ]`** | 快速前后切换多层 `.exr` 中的所有 AOV Plane（`Depth`/`Normal`/`Cryptomatte` 等） |
| **像素与曝光诊断** | **`I`** | 打开像素检查器（Pixel Inspector），实时查看鼠标处精确 RGB / Float 数值 |
| | **`Shift + R`** / **`R`** | **自动适配 HDR 像素范围**（专治过曝全白或极暗 EXR）/ 重置像素范围 |
| **视口与缩放** | `H` / `Shift + H` | 100% 原始像素 / 缩放适配当前视口 |
| | `G` / `Shift + G` | 图像居中显示 |
| | `F` / `Ctrl + F` / `B` | 窗口贴合图像尺寸 / 全屏显示 / 当前 Layout 视图最大化 |
| **对比、ROI 与联动** | **`Ctrl + D`** | A/B 图像卷帘对比（Diff / Wipe，对比两版模拟差异） |
| | **`V`** / **`S`** | 多 Layout 窗口间联动**色彩校正与通道**（`V`）/ 联动**缩放与平移**（`S`） |
| | **`Ctrl + P`** / `Shift + LMB` / `Esc` | 缩略图预览栏 / 框选激活渲染 ROI（`Shift` 单击图外取消）/ 停止当前渲染 |

<a name="s-f4d9d93c2"></a>

### 3. MPlay 三大实用质检与导出工作流
- **黑白点查暗噪与死白**：将黑/白点裁切范围调至 **`0 ~ 0.1`** 专门排查暗部噪点，调至 **`0.9 ~ 1.0`** 专门检查高光过曝死白。
- **背景图校验不透明度（Alpha）**：`Display Options → Background` 加载任意参考背景图，MPlay 会自动启用透明合成与双缓冲防闪烁。
- **多序列拼接与导视频**：支持 `Merge`（保留并叠加序列）、`Prepend Sequence`（插到首帧前）、`Append Sequence`（接在末帧后）；`File → Export → Video / Image Sequence` 可直接导出 `.mp4` 预览。

> [!TIP]
> **保留两版 Flipbook 做比较**
> 需要在同一窗口中保留两次拍屏时用 Start New Sequence。需要两个独立窗口时给两版不同的 Session Label。复用标签会把新拍屏送到旧会话，比较前记下标签和帧范围。

> [资产属性、MPlay 与 Flipbook](topics/10-1-资产属性、MPlay与Flipbook.md) · [操作技巧与常见陷阱](topics/10-2-操作技巧与常见陷阱.md)

---

<a name="s-2e982dd96"></a>

## 三、场景文件与许可

按文件与许可证分开管理项目。商业场景通常是 `.hip`，Indie 使用 `.hiplc`，Apprentice 使用 `.hipnc`。导入受限资产可能改变当前会话的许可状态。先另存备份，查看窗口标题和保存提示，再决定是否继续。

若误用了不同许可的资产，从混入前的备份恢复。需要变更许可时通过 [SideFX 支持](https://www.sidefx.com/faq/) 确认可用的转换服务和条件。更改扩展名不会授予使用权。参见 [产品与许可对照](https://www.sidefx.com/products/compare/)。

<a name="s-d61943d3a"></a>

## 四、《Houdini 100 个技巧与陷阱》分类完整字典

<a name="s-5c305279b"></a>

### A. SOP 建模、几何、Pack 与精度（18 条）
1. **Group 框 `@` 语法**：不加数据类型前缀，且比较符号两边**不要留空格**（`@P.y>0`）。
2. **SOP 精度极限**：SOP 级模型尺寸/坐标勿超**万级（>10000）**，否则浮点误差导致扭曲（OBJ 级无此问题）。
3. **Voronoi + Boolean**：Voronoi 内部面加精度用 **`Subdivide`**，别用 `Divide`，否则 Boolean 易出错。
4. **Boolean 自相交**：尽量避免输入含自相交表面，大幅降低失败率。
5. **Pack 序列忌存 `.bgeo`**：输出 `.bgeo` 格式的 Packed 序列动画极慢且极大；应先 `Unpack` 再存 `.bgeo.sc`，或直接导出 **`.abc`**。
6. **Unpack 规则**：`Unpack` 自动按不同 `name` 属性打断点；解包 DOP 刚体时应**排除 `rest`**，防止 DOP 新增的 `rest` 覆盖原始模型 `rest`。
7. **退化图元拖慢渲染**：存在 `Degenerate Primitives` 会让渲染极慢，务必提前 `Clean`。
8. **分支曲线 `Resample`**：分支曲线经 `Resample` 会在分叉点生成新点导致断线。
9. **`Trail` 连线**：要求点序号稳定；复杂连线优先用 `Add` 或 VEX。
10. **`Detangle` 推开部件**：在 `Previous Position` 输入各部件中心点位置即可推开；距离过大会变形，可在 Feedback 循环中迭代缓解。
11. **性能阶梯**：能不用 For-Each 就不用，能用 For-Each 就不用 Copy Stamp；支持 `Compile Block` 时实测对比，普通重型 SOP 网也可加 `Compile Block` 提速。
12. **三语言分工**：VEX 管密集属性与建构几何；Python 管流程自动化脚本；HScript 管节点间参数通信。
13. **自定义菜单合并**：勿改系统默认菜单，把自定义 XML 放进 `$HOME/houdiniXX.X` 自动合并。
14. **帮助提示消失**：修改 `$HOME/houdiniXX.X/common.pref` 中 `helpTags := 1;`。
15. **系统日期与黑块图标**：修改系统日期可能导致 Houdini 图标变黑块。
16. **老显卡打不开 Houdini**：系统环境变量加 `HOUDINI_OCL_DEVICETYPE=CPU`。
17. **内置 Mocap Biped**：关闭其 `In-Place` 功能，原地动画应在 `out/agent` 或 `sop/agent` 设置，否则步迹锁定出错。
18. **ML 机器学习库**：需使用 Python 3.x 版本的 Houdini。

<a name="s-8a7823109"></a>

### B. VEX、VOP、表达式与 Python（18 条；更多 VEX 函数与配方见 [VEX高频函数、半边拓扑与实战代码库](04A-VEX高频函数、半边拓扑与实战代码库.md)）
19. **改 Packed 方位**：不能用矩阵直接乘 `@P`，必须用 **`setprimintrinsic()`**。
20. **矩阵 vs 四元数顺序**：矩阵复合变换是**顺序**，四元数（`qmultiply`）是**逆序**。
21. **插值选型**：浮点数与位置向量用 `lerp()`，方向向量用 **`slerp()`**。
22. **变换方向向量**：不同于坐标点，方向向量不能加位移（需分别变起终点求差或乘 `Matrix3`）。
23. **噪波整数格点**：VEX `noise()` 在整数格点可能恒为 0.5，`onoise()` 可能为 0；避免只在整数格点采样，并区分 HScript 与 VEX 的函数。
24. **`chramp` 范围**：Wrangle 中 `chramp()` 的采样位置钳制到 0–1；输出值取决于 Ramp 控制点。
25. **`pcfilter` 禁读整型**：用点云读整型属性会错，改用 **`pcimportbyidxi()`**。
26. **`pcimport` 内置数据**：直接内置 `point.number` 和 `point.distance`，无需手动算距离。
27. **`primuv` 禁读字符串**：先存点号属性，用 `primuv` 读点号再 `point()` 取字符串。
28. **`intersect` 精度**：对四边面精度低于三角面，出错前先三角化。
29. **`xyzdist` 吸附扎堆**：吸附到低模易集中在顶点/边上，提高细分即可缓解。
30. **VEX 无递归**：用 `For-Each` 的 Feedback 模式模拟。
31. **VOP 查代码**：在 VOP 节点 Code 栏可直接查看编译后的 VEX 代码。
32. **Volume Wrangle 建点**：必须存在场的调用（如 `@density=@density;`）才能按体素建点。
33. **`lvar()` 写法**：必须用全名如 `lvar("Time")`，用 `lvar("T")` 会报错。
34. **提前 `return` 与多行规范**：Wrangle 用 `return` 提前结束可提速；参数框 Python **`return` 不能写第一行**；多行 HScript 必包在 `{}` 中。
35. **Python Shell 跑 HScript**：命令前加 **`%`**。
36. **Python 常用 3 招**：① `pressButton()` 触发导出是**阻塞等待**完成后才走下一行；② `hou.ui.addEventLoopCallback()` 事件钩子约 50ms 触发；③ `hou.ui.paneTabs()[1].selectGeometry(ordered=1).selectionStrings()` 获取视口有序点选；Python 控 Font 字符串需先 K 帧再切 Python 用 `return` 返回字符串。

<a name="s-75e3822bb"></a>

### C. DOP、POP、RBD、Vellum、Pyro 与 FLIP（27 条）
37. **Sim 缓存变量**：Dynamics ROP 逐模拟步写 `.sim` 使用 `$SF`；读取时匹配写入的编号和时间映射，普通逐帧缓存可使用 `$F`。
38. **DOP `Apply Data` 顺序**：从左到右提供顺序，重名数据时**左边覆盖右边**。
39. **`SOP Geometry` 覆盖坑**：用其内部几何体覆盖 `Geometry` 时 `Set Always` 会报错，应导入外部 SOP 几何体。
40. **`SOP Solver` 锁出口**：内部加 **`Output`** 节点锁定出口，不依赖蓝点显示切换（同 HDA/Subnet）。
41. **Solver 保留 Input1 并累加**：在 Input1 下 Wrangle 累加 `Prev_Frame` 节点对应属性即可。
42. **POP 串联无效**：串联时 POP 节点仅影响最近上游流，应 **`Merge` 并联** 或接 **`Pre-Solve`**。
43. **POP 碰撞半径**：粒子按 **`@pscale`** 做碰撞检测，解算前先查 `pscale`。
44. **POP Spin 重置坐标系**：会覆盖 Z 轴与速度 `v` 对齐并重置局部坐标，需手动初始化 `p@orient`。
45. **Pack 刚体 vs POP 旋转**：Pack 刚体改 **`w`** 有效、改 `orient` 无效；POP 相反，改 **`orient`** 有效、改 `w` 无效。
46. **RBD `animated` vs `deforming`**：`animated` 仅导入 Pack 后的位移与旋转，网格形变须用 **`deforming`**。
47. **RBD Hard / Cone 约束**：`Hard Constraint` 也可用于 Wire；通过相对逆变换可做塑性变形（现代推荐 `Soft`）；`Cone` 约束默认 `restlength=1`，需设为正确初始距离防抖。
48. **Crowd + RBD 顺序（完整版，原 #57）**：Crowd 连进 `MultiSolver` 须在其他刚体**之前**；群集动画用 VEX 改 `force`/`v` 时，**如果刚体解算器在群集解算器之前，则 `Crowd State` 的 `rbd ragdoll` 应设为 `ignore`（因 `Crowd Solver` 会覆盖 `force` 与 `v`）**；若 Bullet 在 Crowd 后，改 `force`/`v` 的 VEX 须插在 Crowd 后、Bullet 前；改关节须用 `Motion Clip` 导入，`Agent Edit` 在 `Crowd Source` 中无效。
49. **FEM vs Wire 约束类型**：FEM 用 `pintoanimation` 必须显式加数据类型，Wire 不用。
50. **Vellum Weld + Voronoi**：布料用 Voronoi 碎块易焊不上，碎块后加 **`Fuse`** 对齐即可修复。
51. **Pyro Sparse 包裹与滞后（完整版，原 #72）**：`Volume Source` 开 `Enlarge Fields to contain sources` 包裹源；初始不发射 `density` 会导致烟火滞后于模型（**因为材质中 `density` 对 `flame` 有校正操作**）。
52. **Pyro 多流体框命名与合并（完整版，原 #91）**：场名与序号加下划线从 0 起（`density_0`, `density_1`），勾创建时解算；多流体框合并三法：普通 Volume 用 `Volume Splice`，VDB 用 `VDB Combine (Flatten All A + Add)`，**或用 `Feedback For-Each` 手动循环合并**。
53. **DOP 导回无速度与 Dual Rest（完整版，原 #42/#44）**：`DOPnet` 直连不带速度，应用 `DOP Import` / `DOP Import Field`（FLIP Dual Rest 通过 `DOP Import Field` 导入时会自动创建 **`rest*_ratio`** 属性，否则需手动配置）。
54. **Cd 场传送**：`Cd` 场无 Alpha 时只能用 `Blend` 叠加，否则 `vel` 无法正确传送 `Cd`（或用 `Gas Advect` 手动传送）。
55. **Volume 零值转 VDB**：值为零的区域转出 VDB 分辨率为零。
56. **FLIP 粘性与密度缩放**：Solver 里的缩放参数只影响解算效果，**不改粒子属性值**。
57. **FLIP 空气压力与 Narrow Band**：开空气压力需关流体框自动匹配且不支持压力自适应；开 Narrow Band 需流体框封闭且开 `Reseed`。
58. **FLIP 缓存平衡**：变形刚体碰撞需记 DOPnet 缓存，但 FLIP 极占内存——可关 `FLIP Object` 的 `Allow Caching`，只让其余对象记缓存。
59. **FLIP 液面降低 / 自定义压力 / 模糊融合**：液面降可用 `Gas Equalize Volume` 或注散度；开张力可用 `surfacepressure` 控受力；`Gas Blur` 融合流体须配等距离 `Gas Extrapolate`；自定义向量场控速连在 `FLIP Solver` **Input 3** 且尺寸须匹配。
60. **Cluster 流体与刚体合并（完整版，原 #19）**：刚体消失时将刚体连在流体**右侧**即可；**若要两者交互可手动指定碰撞关系节点**。
61. **FLIP 包面与白水（完整版，原 #35）**：包面前先过 **`Fluid Compress`**；白水用 VDB surface 时设 `maximum half-width`，用 Volume 时须关闭；白水 `repellant` 需 VDB 的 **`surface` 与 `vel`**（**最简方案是 FLIP 出来直接接 `Fluid Compress`**）；白水内置碰撞体**必须是 SDF**。
62. **海洋频谱、波浪与泡沫（完整版，原 #36/#39）**：海面尺寸应小于 `Ocean Spectrum` 的 `Grid Size` 防接缝；输出 `mask`+`pointmask` 到频域文件并导入海洋材质的 **`spectrum geometry`** 参数即可（**无需另设 `mask geometry`**）；置换时 `Ocean Foam` 关 `Displace Particles`；**海洋变形要产生条纹波浪，可将 `scale` 设为 `0`，将 `wave instance` 下的 `wavelength` 调大即可看见效果（也是 `Ocean Wave` 节点的功能）**，需要屏蔽条纹波浪时可用 `Particle Fluid Mask` 的 `Remove Non-Spectral Waves`。
63. **刚体与 FLIP 碰撞防拓扑变化（补齐原 #63）**：刚体和 FLIP 碰撞时**拓扑尽量不要改变**，否则极易引起 FLIP 碰撞解算不稳定。

<a name="s-f782f3f38"></a>

### D. TOP、COP 与渲染（8 条）
64. **TOP 跑 DOP**：关闭 DOP 缓存 + 开启 `ROP Geometry` 的 **`All Frames In One Batch`**。
65. **COP AI 降噪**：COP 可直接用 `Intel Denoiser (OIDN)` 与 `OptiX Denoiser`。
66. **控制材质的属性勿删**：`Material` 节点之后绝不要删驱动材质的几何属性。
67. **改物理材质球**：用自定义属性驱动材质库材质球时须进入内部改，别在 `/mat` 顶层改。
68. **材质属性类型坑**：整型仅 `prim` 有效；浮点在 **Packed 几何**中 point/prim 均无效，须用 `Material Stylesheet`。
69. **材质读点云**：仅支持磁盘文件，`op:` 路径无效。
70. **OBJ 级运动模糊**：变换表达式须用 **`$FF`** 而非 `$F`；提高 `Motion Factor` 可加速运动模糊与景深。
71. **置换/透明/EXR（完整版，原 #61）**：置换随细分剧烈降速（**也可适当降低材质率 `Shading Quality` 提速降内存**）；非 PBR 透明关 `Stochastic Transparency` 降噪；Mantra PBR 材质优先级需开 `Enable Absorption and Nested Dielectrics`；大尺寸 Mantra EXR 不分材质层输出快很多。

<a name="s-fa2978c6f"></a>

### E. 现代 Pyro 与 Vellum 高危深水坑增补

> [!CAUTION]
> **Pyro 4 大顶坑（完整原理与源码级排障见 [Pyro烟火与微解算器深度指南](05A-Pyro烟火与微解算器深度指南.md)）**
> 1. **`Turbulence` 官方 HDA Bug & 无温失效**：面板 `Threshold Range` 右边界在内部根本未被连线，**仅左值生效**；若无温度源则默认 `temperature > 0.01` 致全场失效 → 把左值改为负数（如 `-1`）即可全区生效。
> 2. **`Gas Axis Force` Strength 负值失效 & 组合归零坑**：内部源码写死 `if (axis_strength > 0)`，强行改负 `Strength` 无效，正确反向应将 **`Speed Range` 上限改负**（且不可对 Axis 与 Orbit 同时用 Ramp 改负，否则整块跳过归零）；`Suction Force` 直接改 `@divergence` 且**完全不受 `Mask` 影响**。
> 3. **彩色烟雾黑边 & `Minimal OpenCL` 源消失**：彩色烟雾出现黑边首查关闭 `Volume Rasterize Attributes` 的 **`Normalize by Clamped Coverage`**；自建 `Minimal OpenCL` 默认 `Cycle Length > Frame Range` 会致源突然消失 → 改 `Cycle Length` 对齐帧长（如 `12`）即解。
> 4. **纯火不显示 & 测速污染 & 渲染丢火**：DOP `Smoke Object Sparse` 开 `Multi Field` 预览纯火时 `Density Field` 必须填占位名（如 `density`）否则不显；点 `Gas Velocity Scale` 自动算最值前必须先 **Bypass 本节点**防污染；Pyro `Output` 务必保留 **`Flame Density`** 补底密度，否则渲染器看到 `density = 0` 会直接跳过不渲染火焰。

> [!WARNING]
> **Vellum 3 大高危坑（完整属性表与 17 种约束见 [Vellum解算器与全约束百科](05B-Vellum解算器与全约束百科.md)）**
> 1. **`f@dampingratio > 0.1` 阻收敛红线**：阻尼比超过 **`0.1`** 会显著阻碍 XPBD 约束迭代收敛（布料变“橡皮泥”拉不断回不弹）。
> 2. **`i@disableself` / `i@disableexternal` 位掩码传染坑**：`0`=全开、`1`=禁点碰撞、`2`=禁连续检测（CCD）、`3`=全禁；**一条边或一个面的任意顶点被禁用，整条边/整个面即失去碰撞检测**。
> 3. **`s@collisionignore` 禁否定语法 & `overlap_self` 爆飞**：不支持 `* ^foo` 否定通配符；初始点 `pscale` 过大彼此重叠时，`f@overlap_self` 膨胀推力会直接对抗距离约束引发剧烈抖动爆飞。

## 相关专题

- [资产属性、MPlay 与 Flipbook](topics/10-1-资产属性、MPlay与Flipbook.md)
- [操作技巧与常见陷阱](topics/10-2-操作技巧与常见陷阱.md)

---

[← Solaris与USD核心工作流](09A-Solaris与USD核心工作流.md) · [跨软件互通(C4D、Alembic、FBX)与缓存体系 →](11-跨软件互通-C4D-Alembic-FBX与缓存体系.md) · [Houdini 目录](README.md) · [DCC](../README.md)
