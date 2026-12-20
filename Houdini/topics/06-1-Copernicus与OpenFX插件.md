[DDC](../../README.md) · [Houdini 目录](../README.md) · [专题](README.md) · [工程与缓存](../工程与缓存索引.md) · [节点速查](../节点与术语速查.md) · [快捷键](../01B-Houdini快捷键速查.md)

# Copernicus 与 OpenFX 插件

<a name="s-9af855531"></a>

## OpenFX 节点与插件路径

- OpenFX --- OpenFX
- [https://www.sidefx.com/docs/houdini/copernicus/openfx.html](https://www.sidefx.com/docs/houdini/copernicus/openfx.html)
- Houdini 20.5 哥白尼
- 2025-07-07 13:44

---

Houdini 20.5 哥白尼

<a name="s-2eac3f342"></a>

#### OpenFX

<em>描述什么是 OpenFX 以及如何在网络中使用它。</em>

<a name="s-153042ed9"></a>

#### 概述

Copernicus 网络支持使用 OpenFX 插件（共享库）。借助这些插件，OpenFX 可以将第三方节点引入您的网络。如果您需要比 COP 节点提供的更多功能，请使用 OpenFX 节点。OpenFX 还允许您使用 Houdini 中其他应用程序中已有的插件。图像生成器是 OpenFX 允许您访问的一个示例节点类型。

<strong>警告</strong>

Houdini 使用的 OpenColorIO (OCIO) 版本比 Boris FX 最新 Sapphire 插件中的版本更新。这种不兼容性会导致 Sapphire 发出警告消息。为了避免出现此警告，您可以将 OCIO 环境变量指向与 Sapphire 兼容的 OCIO 颜色文件。

OpenFX 节点位于[纹理空间](https://www.sidefx.com/docs/houdini/copernicus/spaces.html "Defines the spaces that the Copernicus network uses.")中。

<strong>提示</strong>

如果您不想加载系统的 OpenFX 插件，请将 `HOUDINI_DISABLE_OPENFX_DEFAULT_PATH` [ 环境变量](https://www.sidefx.com/docs/houdini/ref/env.html)设置为 `1` 。如果设置了 `OFX_PLUGIN_PATH` 环境变量，则还必须将其删除。

<a name="s-f01875c8e"></a>

#### 设置 OpenFX 环境变量

如果您想在 Copernicus 网络中使用其插件，则必须在操作系统中设置 OpenFX[ 环境变量 ](https://www.sidefx.com/docs/houdini/ref/env.html)。

<strong>视窗</strong>

1. 选择 <strong>“开始”▸“编辑您帐户的环境变量”</strong> 。
2. 单击 <strong>“新建”</strong> 。
3. 将<strong>变量名称</strong>设置为 `OFX_PLUGIN_PATH` 。
4. 将<strong>变量值</strong>设置为 `C:\Program Files\Common Files\OFX\Plugins` 。
5. 单击 <strong>“确定”</strong> 。
6. 注销然后重新登录 Houdini 以使用 OpenFX 插件。

<strong>苹果</strong>

1. 打开您的终端应用程序。
2. 转到您的 `.zprofile` 。
3. 输入以下命令： `export OFX_PLUGIN_PATH=/usr/OFX/Plugins` 。这将添加环境变量。
4. 保存更改。
5. 注销然后重新登录 Houdini 以使用 OpenFX 插件。

<strong>Linux</strong>

1. 打开你的 Linux 终端。
2. 转到您的 `.profile` 。
3. 输入以下命令： `export OFX_PLUGIN_PATH=/usr/OFX/Plugins` 。这将添加环境变量。
4. 保存更改。
5. 注销然后重新登录 Houdini 以使用 OpenFX 插件。

<a name="s-fa4fdff12"></a>

#### 在场景中使用 OpenFX

[设置好哥白尼网络](https://www.sidefx.com/docs/houdini/copernicus/index.html#access)后，按  <kbd>⇥ Tab</kbd>  并输入 `OFX` 。此时会显示可用的 OpenFX 节点列表。

<a name="s-ac90b4426"></a>

#### 限制

以下是 Copernicus 对 OpenFX 支持的限制：

- Neat Video 插件
- 需要访问时间的节点（例如，重定时器、跟踪器和去闪烁器）
- OpenFX 提供的句柄（例如，在 roto 工具中）

<a name="s-73d4f4427"></a>

#### [  哥白尼](https://www.sidefx.com/docs/houdini/copernicus/index.html)

<a name="s-16cb45525"></a>

#### 基础知识

- [Copernicus 词汇表](https://www.sidefx.com/docs/houdini/copernicus/glossary.html)：Copernicus 相关术语定义。
- [Copernicus 节点参考](https://www.sidefx.com/docs/houdini/nodes/cop/index.html)：在三维空间内提供实时图像处理的 COP 节点。
- [使用 Copernicus 节点](https://www.sidefx.com/docs/houdini/copernicus/working_with_cops.html)：常用工作流与进阶步骤。
- [旧版 Compositing 迁移指南](https://www.sidefx.com/docs/houdini/copernicus/transition.html)：传统 COP2 与 Copernicus 网络的差异。
- [面向 Nuke 用户](https://www.sidefx.com/docs/houdini/copernicus/nuke.html)：Nuke 与 Copernicus 的概念对照。
- [面向 Substance 3D Designer 用户](https://www.sidefx.com/docs/houdini/copernicus/substance_designer.html)：Substance Designer 与 Copernicus 的差异。
- [烹饪机制（Cooking）](https://www.sidefx.com/docs/houdini/copernicus/cooking.html)：Copernicus 的求值与计算方式。

<a name="s-189cfae9a"></a>

#### 进阶工作流

- [Slap Comp 快速预合成](https://www.sidefx.com/docs/houdini/copernicus/slap_comp.html)：在视口实时预览近似最终合成结果。
- [OpenFX 插件](https://www.sidefx.com/docs/houdini/copernicus/openfx.html)：在 Copernicus 网络中调用 OpenFX 插件。
- [Hatching 排线渲染](https://www.sidefx.com/docs/houdini/copernicus/hatching.html)：在 Copernicus 中制作手绘排线风格效果。
- [ONNX 推理节点](https://www.sidefx.com/docs/houdini/copernicus/onnx_inference.html)：在 ONNX Inference 节点中运行深度学习模型推理。
- [使用技巧（Tips）](https://www.sidefx.com/docs/houdini/copernicus/tips.html)：COP 实用技巧汇总。

<a name="s-3a7d066a1"></a>

#### 高级概念

- [法线（Normals）](https://www.sidefx.com/docs/houdini/copernicus/normals.html)：Copernicus 网络中法线的定义与规范。
- [坐标空间（Spaces）](https://www.sidefx.com/docs/houdini/copernicus/spaces.html)：Copernicus 网络使用的坐标空间定义。

返回主章　[COP · Copernicus与图像处理](../06-COP-Copernicus与图像处理.md)

---

[Houdini 目录](../README.md) · [DDC](../../README.md)
