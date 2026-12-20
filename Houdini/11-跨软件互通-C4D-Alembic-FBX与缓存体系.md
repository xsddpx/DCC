[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01A-Houdini快捷键速查.md)

# 11 · 跨软件互通（C4D / Alembic / FBX）与缓存体系

[单位、时间基与跨软件换算规则](#s-bbff515ed) · [Houdini 内部 & 外部 IO 节点全景表](#s-02e455dff) · [Alembic（.abc）导入导出深度指南](#s-83583d78f) · [FBX 导入 Houdini 的 4 种方法对比](#s-8b4356aa6) · [.bgeo.sc vs .vdb、C4D Octane 坑与 Labs File Cache 2.0](#s-6874b1712)

> [!NOTE]
> **本章定位**
> 完整整合跨软件管线与工业级缓存经验：单位与帧率换算、内外 IO 节点总览、**`Cache` 滑动窗口 / `File Cache` 降精度 / `ROP Geometry` 重试与钩子 / `Merge ROP` 干货**、**Alembic 导入优化与 `ROP Alembic` 属性篡改大坑**、**FBX 导入 4 法与 GLTF/Labs 导出**、**`.bgeo.sc` vs `.vdb` 与 C4D Octane 多密度 VDB 踩坑**，以及 **`Labs File Cache 2.0` Wedging 全解**。

---

<a name="s-bbff515ed"></a>

## 一、单位、时间基与跨软件换算规则

<a name="s-0260f7b99"></a>

### 1. 空间单位换算（高频必背）
- **C4D** 默认单位为 **厘米（cm）**；**Houdini** 与 **Blender** 默认单位为 **米（m）**。
- **`.abc` (Alembic) / `.obj` / `.vdb` 文件本身不存储物理单位**：
  - C4D → Houdini：缩小 **`0.01`**；
  - Houdini → C4D：放大 **`100`**（VDB 在 C4D / Octane 中直接缩放 100 或将读取单位设为 `hectometer`）；
  - Blender ↔ Houdini：同为米制，**无需缩放**。
- **`.fbx` 存储单位信息**，导入时软件通常自动换算。

<a name="s-a2253ce7d"></a>

### 2. 时间基坑（Alembic 存的是秒，不是帧）
- Alembic 内部按**秒（Seconds）**记录动画时间，不锁死帧率：30FPS 导出的 30 帧（1 秒）动画，导入 60FPS 的 C4D 工程会自动拉成 60 帧，导入 15FPS 则变 15 帧。**跨软件务必统一 FPS！**

---

<a name="s-02e455dff"></a>

## 二、Houdini 内部 & 外部 IO 节点全景表

| 类型 | 节点名 | 核心职责与注意点 |
| :--- | :--- | :--- |
| **外部文件 IO** | `File` | 最基础读写，支持序列、支持读 `.sim` |
| | `ROP Geometry Output` | 后台/指定帧范围导出几何序列 |
| | `File Cache` | 封装 `ROP Geometry Output` + `File`（最常用） |
| | **`Labs File Cache 2.0`** | 深度整合 PDG/TOP，自带一键后台 Wedging（见下文第五节） |
| | `Cache` | **纯内存缓存**，不写硬盘，用于轻量非模拟节点加速回放 |
| **内部跨网 IO** | `Object Merge` | 跨 Geo 抓取几何（`Into This Object` 继承变换） |
| | `DOP Import` / `DOP Import Fields` | 从 DOP 导回几何/场；`DOP Import Fields` 至少填一个 field，留空默认代表 `geometry` |
| | **`DOP I/O`** | 封装 `DOP Import Fields` + `File Cache`（Pyro/FLIP 导回并落盘一站式） |
| | `Vellum I/O` | Vellum 专用三口（几何+约束+碰撞）一键缓存 |

<a name="s-8bc91680c"></a>

### 缓存与 ROP 输出节点工业级干货（`NODEBOOK-LY` 精华）
- **`Cache` SOP 滑动窗口缓存绝招**：将 `Start Frame` / `End Frame` 设为 **`$F - 3`** 与 **`$F + 3`**，仅常驻当前帧前后几帧内存，极大加速 `Trail`、`TimeBlend`、`TimeShift` 等多帧依赖节点且不爆内存。
- **`File Cache` `Save Filters` 瘦身三招**：
  1. **`Delete Attributes`**：如填 `* ^v ^Cd` 清理冗余属性（放心用，Houdini 永不删除 `P`）。
  2. **`Delete Groups`**：清理仅用于建模中间步骤的临时组。
  3. **`Number of Casts`（精度降采样）**：将 32-bit 浮点属性降为 **16-bit half-float**，大幅压缩 `.bgeo.sc` 磁盘占用。
- **`File` SOP 隐藏陷阱与参数**：
  - **`File Mode = Automatic` 坑**：首次读取磁盘不存在时自动写盘，之后改为读盘——**一旦修改上游节点，必须手动删除磁盘旧文件才会重新写入**！
  - 读取 `.sim` 缓存时通过 **`Object Mask`** 与 **`Geometry Data Path`** 精准提取单个对象；开 `Pre-fetch Geometry` 预读提速；注意 `Cache Frames` 按**文件路径字符串**而非帧号作为缓存键。
- **`ROP Geometry Output` 工业级参数与 5 大回调钩子**：
  - 稳定性参数：`Render Frame Range Only (Strict)`（严格锁死帧段防错渲）、`Initialize Simulation OPs`（强制重置 DOP 状态）、**`Save Retries`**（写 NAS/网络盘断流时每 5 秒自动重试防任务失败）、`Create Intermediate Directories`（自动建文件夹）。
  - **5 大 `Scripts` 回调钩子**：`Pre-Render`、`Pre-Frame`、`Post-Frame`、**`Post-Write Script`**（开启后台异步保存时，**必须用 `Post-Write` 而非 `Post-Frame`**，才能确保文件真正落盘后再触发下游脚本）、`Post-Render`。
- **`Merge ROP` 执行模式**：`Frame by Frame`（逐帧串行，适合同帧联写）vs **`Node by Node`**（整段写完上游再写下游，直接替代旧版 `PrePost ROP`）。

---

<a name="s-83583d78f"></a>

## 三、Alembic（`.abc`）导入导出深度指南

<a name="s-2fc81e054"></a>

### 1. 四节点分工与 `Alembic Archive` 关键操作
- **`Alembic Archive`（OBJ 级）**（等价 `File → Import → Alembic Scene`）：自动按原层级生成 `Alembic Xform`（只加载变换极其省内存）+ `Geo / Alembic SOP`。
- **两大更新按钮的区别（避坑）**：
  - `Build or Update Hierarchy`：重建整个内部节点层级，**会重置你手动改过的参数！**
  - **`Reload Geometry`**：仅清空缓存重新读取磁盘文件，**保留你改过的所有参数**。
- **层级扁平化**：取消勾选 `Build Hierarchy Using Subnetworks` 可去掉多余嵌套；勾选 `Load Hierarchy As One Single Geometry` 会合并为单 Geo + Camera 两股（省节点但难单独选子对象）。
- **参数同步**：勾选 `Build Hierarchy With Channel References` 自动同步顶层参数到子 Xform，否则需手动点 `Push Parameters To Children`。

<a name="s-3f7529132"></a>

### 2. `Alembic` SOP 性能与过滤调优
- **`Load As` 模式**：`Delayed Load Primitives`（延迟加载，最省内存）/ `Unpack`（展开编辑；**解包带材质的 ABC 务必在 `Transfer Attributes` 填 `shop*` 防材质路径丢失！**）/ `Point Cloud`（只读点）/ `Bounding Boxes`。
- **`Use Poly Soups For Polygon Meshes`**：把多边形网格压为单 Primitive（保留点/顶点），比普通多边形极省内存（注：带统一属性或 faceset 时不生效）。
- **`Missing File = No Geometry`**：避免缺失某帧文件导致整条网络红报错。
- **`Set Zero Time for Static Geometry`**：静态多实例物体设 0 帧加速渲染加载。
- **`Selection` 强力过滤**：`Object Pattern` / `Object Exclude`、`Animating Objects`（精准筛出 Static / Deforming / Transforming 对象）、**`Box Culling`**（接 Input1 包围盒做空间裁切剔除）。
- **`Attributes`**：`Remap Attributes` 重命名映射（如 `MyColor → Cd`）；`User Properties` 可按 JSON 字典读进 Prim 字符串属性；尽量用属性替代 `Primitive Groups`（防生成几千个碎组）。

<a name="s-0f4f1ed42"></a>

### 3. `ROP Alembic Output` 两大必知特性与属性篡改大坑
- **跳过/折叠导出标记**：在 OBJ 对象上添加非零值 Spare Parameter **`abc_collapse`** 可在导出 Alembic 时跳过或折叠该对象。
- **特殊属性自动篡改大坑**：Alembic 对标准属性名 **`P`、`N`、`uv`、`v`** 有强制规范（例如 Vertex 层的 `v` 会被强制转为 Point 层的 `v`）；如需原封不动携带自定义属性跨软件，导出前务必临时改名（如 `v2` / `vv`）避开保留名！

> [!TIP]
> **跨软件检查时间与空间**
> 先用已知长度的参照物核对尺度，再对比首帧、末帧和持续秒数。Alembic 按时间采样，两个软件帧率不同时同一动作的帧号可以不同。再检查层级路径、变换是否烘入点位以及速度单位。

> [C4D、Alembic 与 FBX 互通](topics/11-2-C4D、Alembic与FBX互通.md) · [工程格式、缓存写入与 ROP](topics/11-1-工程格式、缓存写入与ROP.md)

---

<a name="s-8b4356aa6"></a>

## 四、FBX 导入 Houdini 的 4 种方法对比

**看图**　骨骼动画导入后先对照静止姿态，再检查帧率与关节局部轴。比例错误时先统一场景单位。

| 角色导入 | FBX Character Import |
| :---: | :---: |
| ![角色导入](../media/1dcf7f6e0106c7.png) | ![FBX Character Import](../media/5f1276c17f7f5e.png) |

| 方法 | 特点 | 材质 | 动画 | 推荐场景 |
| :--- | :--- | :---: | :---: | :--- |
| 1. `File → Import → Filmbox (FBX)` / 直接拖入 | 拆成完整 OBJ 对象 + 灯光 + 相机 + 骨骼，节点多 | ✅ | ✅ | 需要完整场景与原始材质 |
| 2. `File` SOP | 单节点读取纯几何体，最轻量 | ❌ | ❌ | 只要静态模型进 SOP 处理 |
| 3. **KineFX `FBX Character Import` + `Bone Deform`** | 现代角色 SOP 管线（同类含 `FBX Animation/Skin Import`） | ❌ | ✅ | **角色动画绑定、接入 Vellum/Pyro/RBD 首选** |
| 4. 脚本化 `fbximport` | HScript / Python 批量自动化 | 视参 | 视参 | 管线批处理 |

- **GLTF / Labs 专项导出与 `Instance` 动态路径**：
  - 实时引擎交付支持 **`ROP GLTF Output`** 及 Labs 专项导出链（`Labs Maps Baker`、`Labs VAT`、`Labs FBX Archive` 等）。
  - SOP `Instance` 动态资产路径配方：使用 **`s@instancepath`** 配合 `sprintf("/obj/geo_%d", @variant)` 批量驱动不同实例化资产。

---

<a name="s-6874b1712"></a>

## 五、`.bgeo.sc` vs `.vdb`、C4D Octane 坑与 `Labs File Cache 2.0`

<a name="s-38a8da167"></a>

### 1. `.bgeo.sc` vs `.vdb` 选型与 C4D Octane 多密度 VDB 坑
- **`.bgeo.sc`**：Houdini 内部全能王，兼容所有类型与属性。
- **`.vdb`**：若输出**全部是 VDB 体积**，直接存 `.vdb` 读取更快（按需加载）；写入时 Houdini 自动将 **Prim 属性转为 VDB 网格元数据**，**Detail 属性转为文件元数据**。
- **C4D Octane 渲染多密度 VDB 实测大坑**：
  - 将多个不同密度的 VDB 在 Houdini 中 `Merge` 导出成**单个 `.vdb` 文件**时，**Octane 只能显示其中一种 VDB**（即便在 C4D 建多个 Octane Volume 也会互相串扰关联）！多股不同密度烟雾进 OC 必须**分别导出独立的 `.vdb` 文件**。
  - Houdini 中 `density` 原始数值大小会直接影响 Octane 渲染表现。

<a name="s-a854cdc1e"></a>

### 2. `Labs File Cache 2.0` 完整参数与 Wedging 指南
- **`Base Name`**（默认 `$HIPNAME.$OS`）：同时决定文件名和**最后一层文件夹名**；官方建议用 `.` 分隔而非 `_`；开启 `Time Dependent Cache` 自动附加 `$F4`。
- **`Simulation` 开关**：**非模拟序列务必关闭**（才能多核并行加速）；模拟序列必开（帧间有依赖）。
- **子步路径坑**：当 `Substeps > 1` 且使用显式路径（Explicit）时，路径必须用 **`$FF` 或 `$T`**，不能用 `$F`。
- **帧范围语法（`Specific Frames / List`）**：支持空格/逗号/分号与步长 `min-max:stepsize`，例如 `0-1:0.25 5; 8-12:2`。
- **内置 Wedging（极其好用）**：
  - 必须点 **`Save to Disk in Background`** 执行（底层走 PDG）；自动在文件名加 `_w0/1/2` 并建 `w0/1/2` 子目录。
  - 在上游 SOP 参数框直接写 **`@attrname`** 引用楔入属性；支持 `Automatic`（`0..count-1` 适配 Switch）、`Custom Range`、`Random Sample`、`Batched/Periodic Sequence`、`Specific Values`、`Attribute Values`（按元素号读几何属性）。
  - Load 端支持 `Clamp First/Last Frame`，以及 **`Frames to Merge`**（把整段序列合为单帧静态缓存）和 **`Wedges to Merge`**（把所有变体合并到同屏对比）！

## 相关专题

- [工程格式、缓存写入与 ROP](topics/11-1-工程格式、缓存写入与ROP.md)
- [C4D、Alembic 与 FBX 互通](topics/11-2-C4D、Alembic与FBX互通.md)

---

[← HDA数字资产、MPlay与常见问题](10-HDA数字资产、MPlay与常见问题.md) · [综合FX特效案例架构库 →](12-综合FX特效案例架构库.md) · [Houdini 目录](README.md) · [DCC](../README.md)
