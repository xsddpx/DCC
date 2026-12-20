[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 04A · VEX 高频函数、半边拓扑与实战代码库（工具伴侣手册）

[半边拓扑函数（Half-Edge）完全指南](#s-37885543f) · [现代高频内置函数速查百科（9 大场景 · 300+ 现代 API）](#s-1163287db) · [生产级 VEX 实战代码配方库（10 配方）](#s-197fcb855)

> **快速导航**：[← 返回 04 · VOP 与 VEX 核心编程](04-VOP与VEX核心编程.md) · [半边拓扑](#s-37885543f) · [高频函数查表](#s-1163287db) · [实战代码配方](#s-197fcb855)

> [!NOTE]
> **本册定位**
> 作为 [VOP与VEX核心编程](04-VOP与VEX核心编程.md) 的纯**VEX 函数与代码索引**，聚焦三大实战模块：① **Half-Edge 半边拓扑全解（22 函数 + VEX 手写 Dual Mesh）**；② **现代 Houdini（19–21+）精选高频内置函数按 9 大场景速查（含变体展开覆盖 300+ 现代 API）**（已全面说明并剔除过时 Mantra/COP2/Fuzzy 接口）；③ **10 套零语法错误、即拷即用的生产级 VEX 代码配方**。

---

<a name="s-37885543f"></a>

## 一、半边拓扑函数（Half-Edge）完全指南

<a name="s-151052ad5"></a>

### 1. 底层原理与拓扑判据
Houdini 常规边是无向且在相邻面间共享的；在网格清理、对偶网格（Dual Mesh）、边界环提取与流形检测等算法中，VEX 将每条共享物理边沿长度拆分为归属于各自多边形的**有向半边（Half-Edge）**：
- **有向唯一**：每条半边沿所在面法线方向呈顺时针指向，拥有唯一源/目标顶点（`srcvertex`/`dstvertex`）与对应点（`srcpoint`/`dstpoint`）；由于一个 Vertex 仅属一个 Prim，故以任意 Vertex 为源的半边至多 1 条。
- **等效半边（Equivalence）**：由同一条共享物理边分裂出的全部半边互为等效（即便方向相反，或非流形 3+ 面共边亦互为等效）；用 `hedge_nextequiv()` 可环状遍历同物理边上的全部等效半边。
- **主半边（Primary Half-Edge）**：每组等效半边中有且仅有 **1 条主半边**；遍历全网半边时加 `if (hedge_isprimary(0, h))` 可保证**每条物理边精确处理一次不重复**。
- **边界边与非流形边判据**：开放边界边仅含 1 条半边（自身即主半边），判据为 **`hedge_equivcount(0, h) == 1`** 或 **`hedge_nextequiv(0, h) == h`**；标准流形内边 `== 2`；非流形共享边 `> 2`。

```mermaid
flowchart LR
    subgraph FaceA["面 Prim A (顺时针绕序)"]
        VA0["Vertex A0 (Point 0)"] -- "半边 h_e (主半边 Primary)" --> VA1["Vertex A1 (Point 1)"]
        VA1 -- "hedge_next(h_e)" --> VA2["Vertex A2 (Point 2)"]
        VA2 -- "hedge_prev(h_e)" --> VA0
    end
    subgraph FaceB["面 Prim B (共享物理边 0-1)"]
        VB0["Vertex B0 (Point 1)"] -- "半边 h_f (等效边 Equiv)" --> VB1["Vertex B1 (Point 0)"]
        VB1 --> VB2["Vertex B2 (Point 3)"] --> VB0
    end
    VA0 -. "hedge_nextequiv(h_e) == h_f<br/>hedge_isequiv == 1 | equivcount == 2" .-> VB0
```

<a name="s-a164953b2"></a>

### 2. 半边函数完整 22 函数族分组速查表

| 分组 | 函数签名 | 核心作用与实战用途 |
| :--- | :--- | :--- |
| **有效性、主边与等效判断（6）** | `hedge_isvalid(geo, h)` | 检查半边编号是否有效（遍历前必判） |
| | `hedge_isprimary(geo, h)` | 是否为主半边（确保每条物理边只处理 1 次） |
| | `hedge_primary(geo, h)` | 返回等效半边组中唯一的主半边（边界边返回自身） |
| | `hedge_isequiv(geo, h1, h2)` | 判断两条半边是否来自同一条共享物理边 |
| | `hedge_nextequiv(geo, h)` | 返回下一条等效半边；若等于 `h` 自身则为开放边界边 |
| | `hedge_equivcount(geo, h)` | 返回等效半边总数（`1`=边界，`2`=流形内边，`>2`=非流形） |
| **顶点 / 点 / 面查询（9）** | `hedge_prim(geo, h)` | 返回半边所属的 Prim 编号 |
| | `hedge_srcvertex(geo, h)` / `hedge_dstvertex(geo, h)` | 返回半边的源 / 目标线性顶点编号 |
| | `hedge_presrcvertex(geo, h)` / `hedge_postdstvertex(geo, h)` | 返回同面内源顶点之前 / 目标顶点之后的线性顶点编号 |
| | `hedge_srcpoint(geo, h)` / `hedge_dstpoint(geo, h)` | 返回半边的源 / 目标点编号 |
| | `hedge_presrcpoint(geo, h)` / `hedge_postdstpoint(geo, h)` | 返回同面内源顶点之前 / 目标顶点之后的顶点所连的点编号 |
| **同面 / 同源步进（3）** | `hedge_next(geo, h)` / `hedge_prev(geo, h)` | 返回当前多边形内的下一条 / 上一条半边 |
| | `pointhedgenext(geo, h)` | 返回与 `h` 共享同一源点的下一条半边（无序遍历发散边） |
| **几何元素反查半边（4）** | `pointhedge(geo, srcpt)` / `pointhedge(geo, srcpt, dstpt)` | 查以 `srcpt` 为源（或定向 `srcpt→dstpt`）的有向半边 |
| | `pointedge(geo, pt1, pt2)` | **无视方向**查找连接 `pt1` 与 `pt2` 的半边（不知绕序时用） |
| | `vertexhedge(geo, vtx)` | 返回以线性顶点 `vtx` 为源的唯一半边 |
| | `primhedge(geo, prim)` | 返回图元 `prim` 包含的某条半边（作面内遍历起点） |

<a name="s-931bb34b4"></a>

### 3. 经典实战算法：VEX 半边手写 Dual Mesh（对偶网格）
> **思路（Point Wrangle）**：每个原顶点变为一个新多边形，其顶点依次取绕该点有序遍历到的全部相邻面质心 `prim(0, "P", pr)`；借助 `hedge_prev` + `hedge_nextequiv` 沿星形邻域绕行（遇开放边界自动反向折返），最后删原面与原点。*下游接 `Fuse` SOP 合并重叠质心点，若法线反向可接 `Reverse` SOP。*

```c
// Run Over: Points（对偶网格生成：如三角球转蜂窝六边形，兼容三面角点与开放边界）
int hedge  = pointhedge(0, @ptnum);
int pcount = len(pointprims(0, @ptnum));

if (pcount >= 3 && hedge_isvalid(0, hedge)) {
    int poly = addprim(0, "poly");
    for (int i = 0; i < pcount; i++) {
        int pr  = hedge_prim(0, hedge);
        int npt = addpoint(0, vector(prim(0, "P", pr))); // 相邻面质心建点
        addvertex(0, poly, npt);

        // 逆步进至同点入边，再跨等效边进入下一相邻面
        hedge = hedge_prev(0, hedge);
        if (hedge_nextequiv(0, hedge) == hedge) {
            // 遇开放边界：退回出边并沿另一方向扫至另一端边界
            hedge = hedge_next(0, hedge);
            while (hedge_nextequiv(0, hedge) != hedge) {
                hedge = hedge_next(0, hedge_nextequiv(0, hedge));
            }
        } else {
            hedge = hedge_nextequiv(0, hedge);
        }
    }
}
foreach (int pr; pointprims(0, @ptnum)) removeprim(0, pr, 1);
removepoint(0, @ptnum);
```

---

<a name="s-1163287db"></a>

## 二、现代高频内置函数速查百科（9 大场景 · 300+ 现代 API）

**看图**　已知图元号和图元内坐标用 primuv。只有纹理坐标时用 uvsample，并先检查 UV 重叠。

| primuv | uvsample |
| :---: | :---: |
| ![primuv](../media/134df26b31895c.png) | ![uvsample](../media/eda85ad5ae61e3.png) |

> 已核验纠错（修正源资料数组/字符串误标、`normalize` 误注与 `isalpha` 误译），并剔除过时 Mantra BSDF / COP2 / Fuzzy Logic / Metaball 等低频接口。

<a name="s-e6e4af842"></a>

### 1. 几何属性读写、反查与曲面采样
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **创建与写入** | `addattrib` / `add{point,prim,vertex,detail}attrib`<br>`setattrib` / `set{point,prim,vertex,detail}attrib`<br>`setattribtypeinfo`、`addvisualizer` | 跨层级写属性必先 `add*attrib` 再 `set*attrib`；`setattribtypeinfo` 设 `"normal"`/`"vector"`/`"point"` 控制属性是否随变换旋转 |
| **读取与元数据** | `attrib` / `getattrib` / `getattribute`<br>`{point,prim,vertex,detail}attrib`、`has{,point,prim,vertex,detail}attrib`<br>`attribclass` / `attribtype` / `attribsize` / `attribtypeinfo` / `attribdataid` | `attrib()` 泛型读；`*attrib(..., success)` 返回成功标志；`has*attrib` 检测属性是否存在 |
| ** 按值反查与去重** | `idtopoint(geo, id)` / `idtoprim(geo, id)`<br>`nametopoint(geo, name)` / `nametoprim(geo, name)`<br>`findattribval(geo, class, attr, val)` / `findattribvalcount`<br>`nuniqueval` / `uniqueval` / `uniquevals` | O(1) 哈希按 `i@id` / `s@name` 找元素；`uniquevals` 提取 `s@name`/`i@class` 等全部唯一值集合 |
| **曲线与 UV 采样** | `primarclen(geo, uv0, uv1, prim)`、`primuvconvert`<br>`primduv`、`prim_normal`、`uvsample(geo, attr, "uv", uv)` | `primarclen` 求弧长；`primuvconvert` 实长/参数 UV 互转；`uvsample` 按纹理 `@uv` 反向采属性 |

<a name="s-92e73f40e"></a>

### 2. 拓扑遍历、几何构建、边组与空间裁剪
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **计数与近邻** | `geoself()`、`npoints` / `nprimitives` / `nvertices`<br>`neighbourcount(geo, pt)`、`neighbour(geo, pt, idx)` | 获取总元素数与点直接拓扑邻居（替代 `@numvtx` 坑请用 `nvertices(0)`） |
| **深度拓扑改写** | `pointvertices` / `primvertices`、`primpoint` / `primvertex` / `vertexindex`<br>`vertexnext` / `vertexprev`、`setvertexpoint` / `setprimvertex`<br>`tet_adjacent` / `tet_faceindex` | `vertexnext/prev` 遍历共享同一点的链式顶点；`setvertexpoint/setprimvertex` 直接改拓扑连线；后两项专查四面体邻接 |
| **边组（Edge Group）** | `setedgegroup(geo, name, pt0, pt1, val)`<br>`inedgegroup`、`expandedgegroup`、`nedgesgroup` | 读写、展开与统计无向边组（Spreadsheet 不可见，视口右侧列表可高亮） |
| **射线与空间裁剪** | `intersect`、`intersect_all(geo, grp, orig, dir, pos, prim, uvw)`<br>`uvintersect`、`primfind(geo, min, max)`、`clip` | `intersect_all` 返回全部穿透交点；`primfind` 快速查与包围盒相交的候选面；`clip` 线段平面裁切 |

<a name="s-ce1dd7a84"></a>

### 3. 数组与序列操作
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **增删改查** | `array(...)`、`len`、`resize`、`push` / `append`、`upush`<br>`pop(a [, idx])`、`insert`、`removeindex`、`removevalue`<br>`isvalidindex`、`getcomp` / `setcomp`、`slice(a, i, j, step)` | `push`/`append` 均支持单值或数组；`removevalue` 仅删首个匹配；`upush` 写入均匀数组 |
| **排序与联动重排** | `sort(a)`、`reverse(a)`、**`argsort(a)` + `reorder(target, idx)`** | `argsort` 返回升序原索引，配 `reorder` 同步按 A 数组顺序重排 B 数组！ |
| **展平与聚合** | **`serialize(vec_or_mat_arr)`** ↔ **`unserialize(float_arr)`**<br>`min` / `max` / `avg` / `sum` / `product` | 向量/矩阵数组与扁平 `float[]` 互转；五项标量/向量聚合统计 |

<a name="s-e41507f3d"></a>

### 4. 字符串、正则、路径与调试日志
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **拼接拆改与判断** | `concat(s1, s2, ...)`、`append`、`join(arr, sep)`、`split(s, sep)`<br>`strip` / `lstrip` / `rstrip`、`replace`、`replace_match`、`find`<br>`startswith` / `endswith`、`tolower` / `toupper` / `titlecase`<br>`isalpha`（全字母）、`isdigit`（全数字）、`strlen` | 多串拼接 `concat()` 快于 `+`；`len()` / `strlen()` 返回字节长度（UTF-8 坑见 `04`） |
| **正则表达式** | `re_match(pat, s)`、`re_find`、`re_findall`、`re_replace`、`re_split` | 完整 PCRE 正则匹配、提取、替换与拆分 |
| **路径、编码与 UDIM** | `splitpath(path, dir, file)`、`relativepath`、`opdigits(s)`<br>`makevalidvarname`、`encode` / `decode`、`encodeattrib` / `decodeattrib`<br>`encodeparm` / `decodeparm`、`ord` / `chr`、`encodeutf8` / `decodeutf8`<br>`expand_udim` / `has_udim` / `texprintf` | `opdigits("geo12") -> 12`；`chr(92)`/`chr(36)` 规避转义坑；`decodeutf8` 正确遍历中文多字节字符 |
| ** 调试与节点告警** | **`print_once(...)`**、**`warning(...)`**、**`error(...)`** | `print_once` 在并行循环中仅打印 1 次防刷屏；`warning`/`error` 直接向节点抛黄标/红标（HDA 质检神器） |

<a name="s-98720ee1f"></a>

### 5. 插值重映射、舍入与数学/几何谓词
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **插值与重映射** | `clamp`、`fit`、`efit`（不钳制外推）、`fit01` / `fit10` / `fit11`<br>`smooth(v0, v1, x)`、`lerp`、`slerp`<br>`spline` / `cspline` / `lspline` / `ckspline` / `lkspline`、`resample_linear` | `smooth` 做 Hermite 缓入缓出；`efit` 用于超范围线性外推；`slerp` 做四元数球面插值 |
| **舍入与位运算** | `floor`、`ceil`、`trunc`（向零截断）、`rint`（银行家舍入）<br>`frac`、`sign`（`-1/0/1`）、`isnan`、`isfinite`、`shl` / `shr` / `shrz` | 网格量化首选 `rint`；`isnan`/`isfinite` 排查解算炸点 NaN |
| **数学与几何谓词** | `pow`、`sqrt`、`cbrt`、`exp`、`log` / `log10`、`atan2(y, x)`<br>`degrees` / `radians`、`normalize`（向量归一化）、**`length2` / `distance2`**<br>**`ptlined(p0, p1, q)`**、`planepointdistance`、`planesphereintersect`<br>`solvequadratic` / `solvecubic` / `solvepoly`、`predicate_orient2d/3d`、`predicate_incircle/insphere` | `length2`/`distance2` 免开方比距离大幅提速；`ptlined` 求点到有限线段最短距离；`predicate_*` 精确鲁棒方位判定 |

<a name="s-34822b21a"></a>

### 6. 向量、矩阵、四元数与行向量空间变换
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **四元数全族** | `quaternion(ang, axis)` / `quaternion(mat3)`、`eulertoquaternion(rad, order)`<br>`qconvert(q)`、**`qrotate(q, v)`**、`qmultiply`、`qinvert`、`qdistance`、`dihedral(a, b)` | `qrotate` 直接旋向量免转矩阵；`dihedral` 按接收类型可返回 `matrix3` 或 `vector4` |
| **矩阵构建与分解** | `ident()`、`maketransform(trs, xyz, t, r, s)`、**`cracktransform(trs, xyz, c, pivot, m)`**<br>`lookat(from, to, up)`、`makebasis(zaxis, ...)`、`instance`、`rotate_x_to`<br>`smoothrotation`、`slideframe`（平行传输沿曲线算稳态法线架） | `cracktransform` 中 `c=0/1/2/3` 分别拆平移/旋转/缩放/剪切；`slideframe` 防曲线扭转翻面 |
| **矩阵操作与分解** | `translate` / `rotate` / `scale` vs **`pretranslate` / `prerotate` / `prescale` / `premul`**<br>`invert`、`pinvert`（伪逆）、`transpose`、`determinant`、`diag`、`tr`、`outerproduct`<br>`polardecomp`、`svddecomp`、`eigenvalues`、`combinelocaltransform` / `extractlocaltransform` | Houdini 统一**行向量左乘 `v * M`**；`pre*` 执行局部前乘；后两项专用于 KineFX 骨骼层次矩阵 |
| **Packed 与坐标系** | **`getpackedtransform(geo, prim)`** / **`setpackedtransform(geo, prim, m)`** / `packedtransform`<br>`toNDC` / `fromNDC`、`ptransform` / `vtransform` / `ntransform`<br>`getspace`、`optransform(path)` / `opparenttransform` / `opfullpath` | `get/setpackedtransform` 比手写 `primintrinsic` 更直白；`toNDC`/`fromNDC` 用于相机视锥剔除与屏幕空间映射 |

<a name="s-d6df5d736"></a>

### 7. 边界框、距离测量与点云空间搜索
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **BBox 全族** | `getbbox(geo, min, max)`、`getbbox_{min,max,center,size}`<br>`getpointbbox*`、**`relbbox(geo, pos)`** / `relpointbbox` | `getpointbbox` 仅按点忽略体积/Packed 外框；`relbbox` 返回 0–1 归一化位置做渐变遮罩必用 |
| **表面与测地距离** | **`minpos(geo, pos)`**、`xyzdist`、`surfacedist`、`uvdist` | `minpos` 一步求最近表面点免写 `xyzdist+primuv`；`surfacedist` 沿网格表面求测地距离 |
| **点云空间搜索** | `pcopen`（含法线锥重载）、`pciterate`、`pcnumfound`、`pcclose`<br>`pcfind`、**`pcfind_radius`**、`pcfarthest`、`pcfilter`<br>`pcimport`、`pcimportbyidx{f,i,v,p,3,4,s}` | `pcfind_radius` 计入目标点 `pscale` 半径做碰撞近邻查；读整型属性用 `pcimportbyidxi` 避开 `pcfilter` 坑 |

<a name="s-04cbff116"></a>

### 8. 噪波、哈希、均匀分布采样与 CDF
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **现代主力噪波** | `snoise` / `anoise` / `xnoise`、`curlnoise` / `curlnoise2d` / `curlxnoise` / `curlxnoise2d`<br>`wnoise` / `cwnoise` / `mwnoise`（Worley）、`vnoise`（Voronoi）<br>`flownoise` / `pnoise`（可无缝平铺周期噪波）、`noised` / `xnoised`（带解析导数） | `curlnoise` 流体无散度速度场核心；`snoise`/`anoise`/`xnoise` 规避整数坐标归零坑 |
| **哈希与伪随机** | `rand` / `random`、`nrandom`（非确定真随机）、**`random_shash(str)`**<br>`random_ihash` / `random_fhash`、`random_sobol`（低差异蓝噪波感）、`random_poisson` | `random_shash(s@name)` 将名字转确定性整数种子极好用；`random(float)` 仅整数变化才变（连续种子用 `rand`） |
| ** 几何均匀采样 & CDF** | `sample_direction_uniform(u2)`、`sample_direction_cone(dir, maxang, u2)`、`sample_hemisphere`<br>`sample_sphere_uniform(u3)` / `sample_sphere_shell_uniform`<br>`sample_circle_uniform` / `sample_circle_edge_uniform` / `sample_circle_ring_uniform`<br>`sample_orientation_uniform(u3)` / `sample_orientation_cone`、`sample_normal`<br>**`create_cdf(weights)` + `sample_cdf(cdf, u)`** / **`sample_discrete(weights, u)`** | 球面/圆盘/四元数严格面积均匀采样（远优于手写三角函数防两极扎堆）；`create_cdf`+`sample_cdf` 按权重抽资产变体 |

<a name="s-f69ca9b1a"></a>

### 9. 体积采样、颜色/OCIO、输入端口与实用工具
| 子类 | 核心函数 | 关键用法与说明 |
| :--- | :--- | :--- |
| **Volume / VDB 采样** | `volumesample(geo, prim_or_name, pos)`、`volumesamplev`、`volumegradient`<br>`volumeindex` / `volumeindexv`、`volumeres`<br>`volumeindextopos` / `volumepostoindex`、`volumevoxeldiameter` | `volumegradient` 求 SDF 法线与排斥力核心；`volumesamplev` 采矢量速度场 |
| **颜色与 OCIO** | `rgbtohsv` / `hsvtorgb`、`luminance(rgb)`、`blackbody(temp_K)`<br>`ctransform`、`ocio_transform(src, dst, col)` | `blackbody` 物理开尔文火焰色温；`ocio_transform` 管线色彩空间转换 |
| **端口与实用工具** | **`isconnected(input_idx)`**、`select(cond, a, b)`、`assign(x, y, z, vec)`<br>`swizzle`、`colormap(file, u, v)`、`file_stat` | `isconnected(1)` 做 HDA 端口容错必用；`colormap` 直接采贴图驱动点属性 |

> [!TIP]
> **查最近点还是最近表面**
> 只需要现有点号用 `nearpoint`。要让属性沿表面连续变化，先用 `xyzdist` 得到图元号和参数坐标，再用同一输入的 `primuv` 采样。这里得到的是图元参数坐标，和纹理属性 `uv` 要分开看。

> [空间查询、点云与半边拓扑](topics/04A-1-空间查询、点云与半边拓扑.md) · [内置函数、类型转换与数值映射](topics/04A-2-内置函数、类型转换与数值映射.md)

---

<a name="s-197fcb855"></a>

## 三、生产级 VEX 实战代码配方库（10 配方）

<a name="s-85d9e0dfc"></a>

### 配方 1：3D 体素马赛克（网格量化吸附）
```c
// Run Over: Points | rint() 采用银行家舍入（.5 趋偶），比 floor 更居中对称
float ps = max(chf("scale"), 1e-5);
@P = rint(@P / ps) * ps;
```

<a name="s-29231eff1"></a>

### 配方 2：HSV 快速调色（一行流）
```c
// Run Over: Points | 在 HSV 空间偏移色相 / 饱和度 / 明度并转回 RGB
@Cd = hsvtorgb(rgbtohsv(@Cd) + set(chf("hue"), chf("sat"), chf("val")));
```

<a name="s-c00934937"></a>

### 配方 3：按比例 / 按近似数量随机删留点或面
```c
// Run Over: Points（改 Prim 将 @ptnum/@numpt/removepoint 换为 @primnum/@numprim/removeprim(..., 1)）
// 技巧：removepoint 传 -1 等于空操作；除法务必用 float(@numpt) 防止整型整除归零！

// ① 按比例 percent (0~1) 随机删点
removepoint(0, rand(@ptnum + chf("seed")) < chf("percent") ? @ptnum : -1);

// ② 近似保留 keep_count 个点（概率采样，数量稳定在目标值附近）
removepoint(0, rand(@ptnum + chf("seed")) > (chf("keep_count") / float(@numpt)) ? @ptnum : -1);
```

<a name="s-fc4111349"></a>

### 配方 4：曲线首尾端点打组（单线 vs 多线拓扑安全版）
```c
// Run Over: Points
// ① 单条有序开放曲线
if (@ptnum == 0 || @ptnum == @numpt - 1) i@group_ends = 1;

// ② 多条独立开放曲线（拓扑安全，不受点号顺序打乱影响）
if (neighbourcount(0, @ptnum) < 2) i@group_ends = 1;
```

<a name="s-3cf99ed43"></a>

### 配方 5：模型球化变形（Spherize 一行流）
```c
// Run Over: Points | rad = 目标球半径，amt = 球化混合权重 (0~1)
vector c = getbbox_center(0);
@P = lerp(@P, normalize(@P - c) * chf("rad") + c, chf("amt"));
```

<a name="s-17a8ace7d"></a>

### 配方 6：提取每个基元质心并转点（极简 2 行版 vs 顶点遍历教学版）
```c
// Run Over: Primitives
// 【生产极简版（推荐）】Prim Wrangle 中的 @P 天然即为当前图元的质心！
addpoint(0, @P);
removeprim(0, @primnum, 1);

// 【手动顶点遍历教学版】（演示 vertexindex + vertexpoint + point 跨层读取）
vector accum = {0, 0, 0};
int nvtx = primvertexcount(0, @primnum);
for (int i = 0; i < nvtx; i++) {
    int pt = vertexpoint(0, vertexindex(0, @primnum, i));
    accum += vector(point(0, "P", pt));
}
addpoint(0, accum / float(nvtx));
removeprim(0, @primnum, 1);
```

<a name="s-6a5f61251"></a>

### 配方 7：计算每段曲线总长及各点到起点累计路径长（Prim 跨层写 Point 范式）
```c
// Run Over: Primitives（支持多条曲线并行计算；也可用 Measure / Resample curveu 替代）
addattrib(0, "point", "length_partial", 0.0); // Prim 层级先注册目标点属性
int pts[] = primpoints(0, @primnum);
float acc = 0.0;

for (int i = 1; i < len(pts); i++) {
    vector p0 = point(0, "P", pts[i - 1]);
    vector p1 = point(0, "P", pts[i]);
    acc += distance(p0, p1);
    setpointattrib(0, "length_partial", pts[i], acc, "set");
}
f@length = acc; // 写入当前曲线图元总长
```

<a name="s-3b9cc87f9"></a>

### 配方 8：多模式自定义 FBM 噪波（修正 `* freq` 与 `onoise` 归零坑）
```c
// Run Over: Points | 选用 snoise(-1.7..1.7) 或 anoise(0..1) 彻底规避 onoise 整数坐标归零坑
vector pos = @P * chv("freq") * chf("scale") + chv("offset");
int use_anoise = chi("use_anoise"); // 0 = snoise（对称正负）, 1 = anoise（细胞正向转对称）
vector raw = use_anoise
    ? (vector(anoise(pos, chi("turb"), chf("rough"), chf("atten"))) * 2.0 - 1.0)
    :  vector(snoise(pos, chi("turb"), chf("rough"), chf("atten")));
vector n = raw * chf("amp");
if (chi("invert")) n *= -1.0;

int mode = chi("mode"); // 0 = 灰度可视化 | 1 = 3D 置换 | 2 = Y 轴山脉置换
if (mode == 0)      @Cd = fit(n[clamp(chi("chan"), 0, 2)], -1.0, 1.0, 0.0, 1.0);
else if (mode == 1) @P += n;
else if (mode == 2) @P.y += abs(n.y);
```

<a name="s-0901a7661"></a>

### 配方 9：无 VDB 双法点内外检测（法线点积法 + 射线奇偶法）
```c
// Run Over: Points | Input 1 接封闭多边形网格（射线法前建议接 Divide 三角化防四边面误差）
// 方法 A：法线点积法（极快且直接可得表面投影点 hitP，前提是网格外法线一致）
int prim; vector uv;
xyzdist(1, @P, prim, uv);
if (prim >= 0) {
    vector hitP = primuv(1, "P", prim, uv);
    vector hitN = primuv(1, "N", prim, uv);
    i@inside_dot = (dot(hitP - @P, hitN) > 0);
}

// 方法 B：射线奇偶法（完全不依赖法线朝向！用非轴对齐方向避开共面棱边，默认 ttol 自动合并共享边命中）
vector hits[]; int prims[]; vector uvws[];
int count = intersect_all(1, "", @P, {1, 0.137, 0.293} * 1e5, hits, prims, uvws);
i@inside_ray = count % 2; // 奇数次穿透 = 内部，偶数次 = 外部
```

<a name="s-b2e3112c5"></a>

### 配方 10：按权重 CDF 抽样变体 `i@variant` + 严格均匀随机旋转 `p@orient`
```c
// Run Over: Points | 为 Copy to Points 生成非均匀占比的变体索引与无两极扎堆的随机朝向
float weights[] = {0.6, 0.25, 0.10, 0.05}; // 4 种资产权重（无需手算归一化）
float cdf[]     = create_cdf(weights);
float seed      = chf("seed");

i@variant = sample_cdf(cdf, rand(@ptnum + seed));
vector u3 = set(rand(@ptnum + seed + 11), rand(@ptnum + seed + 23), rand(@ptnum + seed + 37));
p@orient  = sample_orientation_uniform(u3);
```

---

> **关联导航**：[← 04 · VOP 与 VEX 核心编程（底层心法与属性字典）](04-VOP与VEX核心编程.md) · [02 · SOP 程序化建模](02-SOP几何体与程序化建模.md) · [05A · Pyro 深度指南](05A-Pyro烟火与微解算器深度指南.md) · [05B · Vellum 全约束百科](05B-Vellum解算器与全约束百科.md)

> [!TIP]
> **累计曲线路径长**
> 按图元的顶点顺序遍历，累加相邻位置之间的距离。闭环总长还要计入末点到首点。两段曲线共享同一个点时，把距起点的长度存在顶点上，可分别保留两条路径的结果。

> [曲线长度、颜色与采样代码](topics/04A-3-曲线长度、颜色与采样代码.md) · [VEX 入门与 CGWiki 阅读路线](topics/04A-4-VEX入门与CGWiki阅读路线.md)

## 相关专题

- [空间查询、点云与半边拓扑](topics/04A-1-空间查询、点云与半边拓扑.md)
- [内置函数、类型转换与数值映射](topics/04A-2-内置函数、类型转换与数值映射.md)
- [曲线长度、颜色与采样代码](topics/04A-3-曲线长度、颜色与采样代码.md)
- [VEX 入门与 CGWiki 阅读路线](topics/04A-4-VEX入门与CGWiki阅读路线.md)

---

[← VOP与VEX核心编程](04-VOP与VEX核心编程.md) · [DOP动力学框架与四大解算器 →](05-DOP动力学框架与四大解算器.md) · [Houdini 目录](README.md) · [DCC](../README.md)
