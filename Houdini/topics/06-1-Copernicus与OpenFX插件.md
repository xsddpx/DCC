[DCC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01A-Houdini快捷键速查.md)

# Copernicus 与 OpenFX 插件

介绍如何在 Houdini 20.5+ Copernicus 网络中接入第三方 OpenFX 插件，涵盖环境变量配置、节点调用方式、已知功能限制与官方文档索引。

[一、OpenFX 概述与兼容性注意](#s-9af855531) · [二、配置 OpenFX 环境变量](#s-f01875c8e) · [三、网络调用与使用限制](#s-fa4fdff12) · [四、Copernicus 官方文档索引](#s-73d4f4427)

---

<a name="s-9af855531"></a>
<a name="s-2eac3f342"></a>
<a name="s-153042ed9"></a>

## 一、OpenFX 概述与兼容性注意

Copernicus 网络支持加载标准 OpenFX 插件（共享库），将第三方图像处理节点（如图像生成器等）或已在其他后期应用程序中安装的插件直接引入 Houdini。当内置 COP 节点无法满足需求时，可使用 OpenFX 节点扩展功能。

- **运行空间**：OpenFX 节点在 Copernicus 的[纹理空间（Spaces）](https://www.sidefx.com/docs/houdini/copernicus/spaces.html)中运行。
- **官方参考**：[OpenFX in Copernicus（Houdini 20.5+）](https://www.sidefx.com/docs/houdini/copernicus/openfx.html)

> [!WARNING]
> Houdini 使用的 OpenColorIO（OCIO）版本较新，高于 Boris FX 最新版 Sapphire 插件内置的 OCIO 版本，可能触发 Sapphire 发出兼容性警告。可将 `OCIO` 环境变量指向与 Sapphire 兼容的 OCIO 配置文件以消除该警告。

> [!TIP]
> 若不希望加载系统默认路径中的 OpenFX 插件，可将[环境变量](https://www.sidefx.com/docs/houdini/ref/env.html) `HOUDINI_DISABLE_OPENFX_DEFAULT_PATH` 设为 `1`；若同时设置了 `OFX_PLUGIN_PATH`，也需一并移除。

---

<a name="s-f01875c8e"></a>

## 二、配置 OpenFX 环境变量

在 Copernicus 网络中使用第三方 OpenFX 插件前，必须在操作系统中配置 `OFX_PLUGIN_PATH` [环境变量](https://www.sidefx.com/docs/houdini/ref/env.html)。

| 操作系统 | 配置入口 / 文件 | `OFX_PLUGIN_PATH` 变量值 | 生效方式 |
| :--- | :--- | :--- | :--- |
| **Windows** | 开始 → 编辑账户的环境变量 → 新建 | `C:\Program Files\Common Files\OFX\Plugins` | 点击 **确定** 后重启或注销重登再启动 Houdini |
| **macOS** | 终端编辑 `~/.zprofile` | `/usr/OFX/Plugins` | 保存后注销并重新登录再启动 Houdini |
| **Linux** | 终端编辑 `~/.profile` | `/usr/OFX/Plugins` | 保存后注销并重新登录再启动 Houdini |

macOS 与 Linux 用户可在对应的 shell 配置文件中添加以下导出语句：

```bash
export OFX_PLUGIN_PATH=/usr/OFX/Plugins
```

---

<a name="s-fa4fdff12"></a>
<a name="s-ac90b4426"></a>

## 三、网络调用与使用限制

### 1. 在场景中使用 OpenFX

完成[Copernicus 网络设置](https://www.sidefx.com/docs/houdini/copernicus/index.html#access)并进入节点编辑器后，按 `Tab` 键输入 `OFX`，即可在弹出菜单中查看并创建可用的 OpenFX 节点。

### 2. 当前支持的限制

Copernicus 对 OpenFX 的支持暂不包括以下特性与插件类型：

- **Neat Video** 插件；
- **需要访问跨帧时间的节点**：例如重定时器（Retimer）、跟踪器（Tracker）和去闪烁器（Deflicker）；
- **OpenFX 提供的交互句柄（Handles）**：例如在 Roto 工具中的原生交互控制柄。

---

<a name="s-73d4f4427"></a>

## 四、Copernicus 官方文档索引

更多模块细节可参考 SideFX [Copernicus 主文档](https://www.sidefx.com/docs/houdini/copernicus/index.html)：

<a name="s-16cb45525"></a>

### 1. 基础知识

- [Copernicus 词汇表](https://www.sidefx.com/docs/houdini/copernicus/glossary.html)：Copernicus 核心术语定义。
- [Copernicus 节点参考](https://www.sidefx.com/docs/houdini/nodes/cop/index.html)：支持实时三维空间图像处理的 COP 节点参考。
- [使用 Copernicus 节点](https://www.sidefx.com/docs/houdini/copernicus/working_with_cops.html)：常用工作流与进阶构建步骤。
- [旧版 Compositing 迁移指南](https://www.sidefx.com/docs/houdini/copernicus/transition.html)：传统 COP2 与 Copernicus 网络的差异对照。
- [面向 Nuke 用户](https://www.sidefx.com/docs/houdini/copernicus/nuke.html)：Nuke 与 Copernicus 的概念对比。
- [面向 Substance 3D Designer 用户](https://www.sidefx.com/docs/houdini/copernicus/substance_designer.html)：Substance Designer 与 Copernicus 的差异对比。
- [求值机制（Cooking）](https://www.sidefx.com/docs/houdini/copernicus/cooking.html)：Copernicus 网络的求值与计算方式。

<a name="s-189cfae9a"></a>

### 2. 进阶工作流

- [Slap Comp 快速预合成](https://www.sidefx.com/docs/houdini/copernicus/slap_comp.html)：在视口实时预览近似最终合成结果。
- [OpenFX 插件](https://www.sidefx.com/docs/houdini/copernicus/openfx.html)：在 Copernicus 网络中调用 OpenFX 插件。
- [Hatching 排线渲染](https://www.sidefx.com/docs/houdini/copernicus/hatching.html)：在 Copernicus 中制作手绘排线风格效果。
- [ONNX 推理节点](https://www.sidefx.com/docs/houdini/copernicus/onnx_inference.html)：在 ONNX Inference 节点中运行深度学习模型推理。
- [使用技巧（Tips）](https://www.sidefx.com/docs/houdini/copernicus/tips.html)：COP 实用技巧汇总。

<a name="s-3a7d066a1"></a>

### 3. 高级概念

- [法线（Normals）](https://www.sidefx.com/docs/houdini/copernicus/normals.html)：Copernicus 网络中法线的定义与规范。
- [坐标空间（Spaces）](https://www.sidefx.com/docs/houdini/copernicus/spaces.html)：Copernicus 网络使用的坐标空间定义。

返回主章：[COP · Copernicus与图像处理](../06-COP-Copernicus与图像处理.md)

---

[Houdini 目录](../README.md) · [专题](README.md) · [DCC](../../README.md)
