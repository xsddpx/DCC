[DCC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [工程与缓存](工程与缓存索引.md) · [节点速查](节点与术语速查.md) · [快捷键](01B-Houdini快捷键速查.md)

# 08 · TOP (PDG) 任务自动化与 Wedge 变体

[PDG / TOP 核心运行机制](#s-bafab30af) · [OUT/ROP Wedge vs TOP/PDG Wedge 深度对比](#s-853427d41) · [TOP 核心节点家族与避坑语法](#s-a0e8fc6a1) · [两大生产级完整流水线](#s-77927fa73)

> [!NOTE]
> **本章定位**
> **TOP (Task Operators)** 基于 **PDG (Procedural Dependency Graph)** 依赖图调度引擎，专门管理**批量任务（Work Items）**——用于多参数自动试错（Wedge）、多核并行缓存、批量渲染、大规模 HDA 资产生产与全自动拼图/压视频流水线。

---

<a name="s-bafab30af"></a>

## 一、PDG / TOP 核心运行机制

**看图**　先把一个工作项跑通，再检查上游依赖和每项实际输出文件名。多个变体写同一路径会相互覆盖。

![PDG 依赖关系](../media/ef6d9dc9353fdd.jpg)

<a name="s-5e64c6e8b"></a>

### 1. Work Items（小圆点）与状态交互
- 节点上的一排排小圆点就是拆出的独立任务（如 12 个变体 = 12 个圆点）：
  - **状态颜色**：浅灰（排队）→ 橙黄（运行中）→ **绿色（成功）** → **红色（失败，中键点红点 → `View Task Output` 看完整 `hython` 报错日志）**。
  - **点击绿点即刻预览**：点选任意绿色圆点，视口会直接加载并显示这一份变体产出的 `.bgeo.sc` 或图像！
  - **节点徽章**：紫徽章代表 **Dynamic 动态节点**（需上游 Cook 后才动态生成任务）；红 Lock+雪花代表冻结（**解锁 TOP Lock 会丢弃所有已生成工作项**）。

<a name="s-2b38f09c8"></a>

### 2. Scheduler（调度器）与重型模拟防爆内存
- 每个 `TOP Network` 自带 **`localscheduler`**，默认按 CPU 核数并发起多个后台 `hython` 进程。
- **跑重型 FLIP / Pyro / RBD 模拟必做设置**：
  1. 在 `localscheduler → Scheduling` 勾选 **`Single`**（或把 `Max CPUs` 设为 `1`、每任务占满全核），让重型模拟严格依次跑完，绝不并发爆内存！
  2. **有状态的模拟**　让同一变体按帧顺序执行。需要在同一进程连续求解时，在 ROP Geometry Output 中检查 All Frames in One Batch。按可用内存确定并发变体数。

---

<a name="s-853427d41"></a>

## 二、OUT/ROP Wedge vs TOP/PDG Wedge 深度对比

| 维度 | 旧版 OUT / ROP Wedge | 现代 TOP / PDG Wedge |
| :--- | :--- | :--- |
| **执行方式** | 单线程串行一个个跑，慢 | **多核后台并发 + 依赖图流水线**，效率成倍提升 |
| **变量写法** | 全局变量 `$WEDGE`、`$WEDGENUM`（Channel 须写全路径 `/obj/geo1/tx`，不能写 `/obj/geo1/t`） | Work Item 属性 **`@wedgeindex`**（0 起）、**`@wedgenum`**、**`@wedgecount`**、**`@wedgetotal`** |
| **断点与重算** | 中途报错全盘重来 | 每个变体独立，支持局部重跑；改上游后右键选 **`Dirty and Cook`** 强制清缓存重算 |
| **流程串联** | 只能单向驱动一个 ROP | 可串联 **“Wedge → 缓存 → Karma 出图 → ImageMagick 九宫格拼图 → FFmpeg 压视频”** |

> [!TIP]
> **同一组变体只剩最后一个文件**
> 打开两个工作项分别查看实际参数和求值后的文件名。经典 ROP Wedge 用 `$WEDGENUM` 等变量，TOP 用工作项上实际存在的索引属性。总数相同的工作项要靠各自索引区分，动画还需单独的帧号。

> [PDG 工作项与批量变体](topics/08-1-PDG工作项与批量变体.md) · [工程格式、缓存写入与 ROP](topics/11-1-工程格式、缓存写入与ROP.md)

---

<a name="s-a0e8fc6a1"></a>

## 三、TOP 核心节点家族与避坑语法

- **`Wedge`**：支持 `Random Samples`、`Range`、`Value List`，支持多参数交叉组合生成几十组变体。
- **`ROP Geometry Output` / `ROP Fetch`**：后台导出 `.bgeo.sc` 或直接调用 `/out` 中建好的 `Karma`/`Redshift`/`Alembic` ROP。
- **`Wait for All`**：收拢节点，等前面所有并行任务全部变绿后合为 1 个任务继续往下走。
- **`File Pattern` & `HDA Processor`**：扫描硬盘文件夹（如 `$HIP/raw/*.fbx`）为每个文件生成 Work Item（`@pdg_input`），交由指定 `.hda` 批量自动减面/展 UV/重拓扑。
- **Filter by Expression**　先核对参数使用的表达式语言。HScript 的 `strmatch(pattern, string)` 把匹配模式放在前面。检查过滤模式决定保留还是剔除匹配的工作项。
- **`ImageMagick` / `FFmpeg Encode`**：自动将几十张变体图拼成带参数水印的九宫格对比图（Montage），或把序列直接压成 `.mp4`。
- **工程打包节点**：TOP 内置 `archive_project` 节点可批量自动化打包归档工程。

---

<a name="s-77927fa73"></a>

## 四、两大生产级完整流水线

<a name="s-9e5efc19d"></a>

### 流水线 1：12 组变体批量缓存 + 自动 Karma 出图 + 九宫格对比图
1. `TOP Network` → **`Wedge`**（`Wedge Count = 12`，加属性 `seed` [0~1000]、`rough` [0.1~0.8]）。
2. 在 SOP / 材质对应参数框里直接写 **`@seed`**、**`@rough`**（若为字符串属性则写 `` `@my_str` ``）。
3. 接 **`ROP Geometry Output`**：`SOP Path` 指向上游输出，路径填 `$HIP/cache/asset_@wedgeindex.bgeo.sc`（动画加 `.$F4` 并勾 `All Frames In One Batch`）。
4. 接 **`ROP Fetch`**：指向 `/out/karma1`（Karma 输出路径也加上 `_@wedgeindex` 防覆盖）。
5. 接 **`Wait for All`** → **`ImageMagick`**（选 `Montage` 自动拼成 4×3 对比图并印上 `@seed` 水印）。
6. 右键末端节点 **`Cook Node`**，全自动完成全部计算与对比图输出！

<a name="s-12daeebf8"></a>

### 流水线 2：`Labs File Cache 2.0` 一键轻量化 Wedge
如果只想在 SOP 层快速做参数变体缓存而不单独搭整张 TOP 网，可直接使用 **`Labs File Cache 2.0`**（底层已深度整合 PDG）：在 `Wedging` 标签添加属性并点击 **`Save to Disk in Background`**，自动按 `_w0/w1/w2` 子目录并行落盘，Load 端支持直接切换或合并对比（详见 [跨软件互通(C4D、Alembic、FBX)与缓存体系](11-跨软件互通-C4D-Alembic-FBX与缓存体系.md)）。

## 相关专题

- [PDG 工作项与批量变体](topics/08-1-PDG工作项与批量变体.md)

---

[← CHOP通道网络与程序化动画](07-CHOP通道网络与程序化动画.md) · [材质(SHOP→MAT)与Karma渲染速通 →](09-材质-SHOP-MAT与Karma渲染速通.md) · [Houdini 目录](README.md) · [DCC](../README.md)
