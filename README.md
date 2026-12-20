# DDC

Blender、Houdini 与渲染的中文工作手册。点章节看流程，点专题查节点、参数、图示和工程。

| 目录 | 常用入口 |
| --- | --- |
| **[Blender](Blender/README.md)** | [快捷键](Blender/01B.md) · [建模](Blender/02.md) · [修改器](Blender/03.md) · [几何节点](Blender/06.md) · [动画与绑定](Blender/07.md) · [合成](Blender/09.md) · [剪辑](Blender/10.md) |
| **[Houdini](Houdini/README.md)** | [快捷键](Houdini/01B.md) · [SOP 图解](Houdini/topics/02-6.md#s-a35699a97) · [VEX](Houdini/04A.md) · [Pyro](Houdini/05A.md) · [Vellum](Houdini/05B.md) · [工程与缓存](Houdini/projects.md) |
| **[Render](Render/README.md)** | [色彩管理](Render/02.md) · [采样与显存](Render/03.md) · [灯光](Render/05.md) · [材质](Render/06.md) · [AOV 与 EXR](Render/07.md) · [Octane](Render/08.md) · [Painter](Render/09.md) |

## 按问题查阅

| 遇到的情况 | 阅读顺序 |
| --- | --- |
| 模型倒角后有黑线 | [拓扑与面角法线](Blender/topics/02-2.md) → [修改器顺序](Blender/03.md) → [法线烘焙](Blender/topics/05-1.md) |
| 粒子贴着表面移动却开始漂移 | [散点与表面约束](Houdini/topics/02-6.md) → [空间查询](Houdini/topics/04A-1.md) → [朝向与矩阵](Houdini/topics/04-8.md) |
| 烟雾在视口与渲染中差异很大 | [体积可视化](Houdini/topics/03-1.md) → [Pyro 源与后处理](Houdini/topics/05A-5.md) → [体积散射](Render/05.md) |
| 合成画面比渲染预览更亮 | [线性工作流](Blender/topics/09-1.md) → [OCIO 与显示变换](Render/02.md) → [Beauty 重建](Render/07.md) |

## 索引与下载

[Blender 专题](Blender/topics/README.md) · [Houdini 专题](Houdini/topics/README.md) · [节点与术语](Houdini/glossary.md) · [渲染目录](Render/README.md)

- 页面顶部可以返回目录。使用 GitHub 的大纲按钮跳到小节，或在仓库中搜索英文节点名。
- 点图可看原尺寸。大动画提供静帧和 MP4 链接，文件页无法直接播放时选择 **Download raw file**。
- [工程索引](Houdini/projects.md) 按操作归类，含 195 个 `.hip`、29 个非商业 `.hipnc` 和 2 个缓存。部分场景可能需要相应的插件、外部素材或特定软件版本。打开前请核对许可及路径。
- 下载整个仓库后保留目录结构。图文、工程和页间链接使用仓库内相对路径。离线查看流程图需要支持 Mermaid 的 Markdown 阅读器。

各章附有参数手册和参考资料。引用的文档、截图、教程示例与工程遵循各自来源的授权条件。
