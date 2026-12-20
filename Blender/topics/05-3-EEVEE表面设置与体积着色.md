[DCC](../../README.md) · [Blender 目录](../README.md) · [专题](README.md) · [快捷键](../01B-Blender快捷键速查.md)

# EEVEE 表面设置与体积着色

[EEVEE 的背面剔除与混合方式](#s-9dcd2790d) · [材质设置与透明阴影](#s-a73bb73b9) · [球形光照探头](#s-6747a9a3d) · [体积吸收着色器节点](#s-56458013f) · [体积散射着色器节点](#s-a15e8b081) · [原理化体积着色器节点](#s-87217e86e)

> [!NOTE]
> **版本对照**
> 表面透明、体积密度与环境反射需要分别检查。节点参数和视口结果应在同一渲染引擎下比较。

<a name="s-9dcd2790d"></a>

## EEVEE 的背面剔除与混合方式

先在材质节点中接好 Alpha，再决定如何显示。背面剔除根据三角面的朝向隐藏背面。它不会给单层面补厚度，也不能替代带透明度的贴图。使用 Face Orientation 检查绕序，双面叶片要同时检查从背面看的效果。

![从正反两侧观察材质](../../media/c598247c0e6a67.png)

<a name="s-a73bb73b9"></a>

## 材质设置与透明阴影

| 目标 | 设置 | 限制 |
| --- | --- | --- |
| 叶片、镂空图案、需要通道输出 | 先试 Dithered，透明贴图接 Principled BSDF 的 Alpha | 用抖动近似灰度透明，低采样下可见颗粒。需要硬切边时在节点里先做阈值比较 |
| 彩色透明叠加 | Blended | 注意排序。与部分渲染通道和光线追踪功能不兼容 |
| 玻璃折射 | 检查 Transmission、IOR 和厚度，在适用的渲染路径启用 Raytraced Transmission | 检查视野外信息和探头回退，不要用降低 Alpha 模拟折射 |

有透明材质却出现整块阴影时，检查 Transparent Shadows 和阴影射线的背面剔除。参见 [EEVEE 材质设置](https://docs.blender.org/manual/en/latest/render/eevee/material_settings.html)。

<a name="s-6747a9a3d"></a>

## 球形光照探头

把探头放在要捕获反射的环境中，设置捕获的近远裁切距离，再调影响范围和衰减。室内用自定义视差体积近似墙壁位置，能减少反射随观察位置滑动的问题。探头只能近似周围环境，近距离接触处还要检查实际追踪结果。

![反射探头的影响与视差范围](../../media/a3a81ab1bf2a75.png)

[Light Probe Sphere](https://docs.blender.org/manual/en/latest/render/eevee/light_probes/sphere.html)

<a name="s-56458013f"></a>

## 体积吸收着色器节点

### 体积吸收着色器节点

![体积吸收着色器节点](../../media/ad69c4336f3eba.png)

体积吸收着色器节点。

<em>体积吸收着色器</em> 节点允许光在通过体积时被吸收。该节点的典型用法是水和彩色玻璃效果的制作。

<a name="s-ca7a4d4f7"></a>

#### 输入选项

颜色

体积的颜色。

密度

吸收效果的密度。

<a name="s-7d3c35c29"></a>

#### 属性

该节点没有属性选项。

<a name="s-4e5018863"></a>

#### 输出选项

体积(音量)

体积吸收着色器节点的输出接口必须与 [材质](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/material.html) 或 [世界](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/world.html) 输出节点的 <em>体积(音量)输入</em> 连接。

<a name="s-91f38b9aa"></a>

#### 举例

![举例](../../media/6c4448a3c99e43.png)

体积吸收着色器节点效果示例。

<a name="s-a15e8b081"></a>

## 体积散射着色器节点

### 体积散射着色器节点

![体积散射着色器节点](../../media/27ab8d6448c5cb.png)

体积散射着色器节点。

<em>体积散射</em> 节点允许光线在通过体积时产生散射现象。为场景添加雾效果是一个典型的用法。它也可以与 [体积吸收](https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/volume_absorption.html) 节点一起使用来制作烟雾效果。

#### 输入选项

颜色

体积的颜色。

密度

散射效果的密度。

各向异性

根据穿过物体的光线方向来控制散射效果。

#### 属性

体积

体积吸收着色器节点的输出接口必须与 [材质](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/material.html) 或 [世界](https://docs.blender.org/manual/en/latest/render/shader_nodes/output/world.html) 输出节点的 <em>体积(音量)输入</em> 连接。

#### 举例

![举例](../../media/fcadadf354d594.png)

体积散射着色器节点效果。

<a name="s-87217e86e"></a>

## 原理化体积着色器节点

### 原理化体积着色器节点

![原理化体积着色器节点](../../media/020aaf1f3c08c9.png)

<em>原理化体积着色器节点。</em>

<em>原理化体积</em> 着色器将所有体积着色组件组合到一个易于使用的节点中。该节点含有散射，吸收和黑体辐射属性，因此，可以仅仅使用该着色器节点对烟雾和火焰等进行渲染。

#### 输入选项

<strong>颜色</strong> <strong>Color</strong>

体积散射的颜色。

<strong>颜色属性</strong> <strong>Color Attribute</strong>

用于为体积着色的网格。使用 "颜色" 进行烟雾模拟。

<strong>密度</strong> <strong>Density</strong>

体积密度。

<strong>密度属性</strong> <strong>Density Attribute</strong>

用于定义密度的体积晶格，通常在这里输入"density" 即可。

<strong>各向异性</strong> <strong>Anisotropy</strong>

向后或向前的散射方向。

负值倾向反射/散射

正直倾向透射/吸收

<strong>吸收颜色</strong> <strong>Absorption Color</strong>

体积阴影的颜色。

<strong>自发光强度</strong> <strong>Emission Strength</strong>

自发光的数量。

<strong>自发光颜色</strong> <strong>Emission Color</strong>

自发光的颜色。

<strong>黑体强度</strong> <strong>Blackbody Intensity</strong>

火焰的黑体辐射。设置为1可获得物理学上准确的强度。

<strong>黑体色调</strong> <strong>Blackbody Tint</strong>

黑体辐射的颜色。

<strong>温度</strong> <strong>Temperature</strong>

黑体辐射的强度，单位是开尔文，数值越高，辐射越强。

<strong>温度属性</strong> <strong>Temperature Attribute</strong>

用于定义温度的体积晶格，通常在这里输入"temperature" 即可。

#### 输出选项

<strong>体积(音量)</strong>

标准着色器输出。

#### 举例

![举例](../../media/f0762089046404.png)

返回主章　[UV、材质节点与法线烘焙](../05-UV、材质节点与法线烘焙.md)

---

[Blender 目录](../README.md) · [DCC](../../README.md)
