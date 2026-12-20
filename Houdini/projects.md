[DDC](../README.md) · [Houdini 目录](README.md) · [专题](topics/README.md) · [节点速查](glossary.md) · [快捷键](01B.md)

# Houdini 工程与缓存索引

[点、顶点与图元类型](#s-0aa027485) · [曲线切分、连接与扫掠](#s-2f002b330) · [UV、射线投射、速度与时间](#s-f7291aa81) · [复制朝向、区域打包与循环](#s-fb20b95fc) · [体积采样、VDB 与可视化](#s-67e7e47c9) · [体积变形、云层与噪波](#s-49eefb08f) · [VEX 类型、运算与函数定义](#s-5aa323c9c) · [属性类别、索引与组](#s-4a9974075) · [矩阵、四元数与点朝向](#s-009a404c8) · [空间查询、点云与半边拓扑](#s-44a4ee173) · [曲线长度、颜色与采样代码](#s-a6cdf7145) · [VEX 入门与 CGWiki 阅读路线](#s-8c8b7eed6) · [Pyro 视口、烟雾与边界](#s-e749ea678) · [火焰、散度与爆炸源](#s-67b02d07e) · [烟雾混合、自建场与细节控制](#s-ae7c1ee77) · [Pyro 源、栅格化与后处理](#s-eff962cd4) · [Vellum 求解、质量与后处理](#s-327576be8) · [拉伸、弯曲与约束分类](#s-176b4ac01) · [附着、焊接与动态约束](#s-bec04d65a) · [软体、毛发、气球与颗粒](#s-43cbbf58a)

点文件名进入 GitHub 文件页，选择 **Download raw file**。保持工程与外部缓存的相对目录关系，打开后先检查路径、插件、许可和帧范围。`.hipnc` 使用非商业许可。

按操作所在的专题查找。点主题名回到步骤和配图，点文件序号打开附件。同一节的文件按正文顺序排列。

共 **224 个工程**（195 个 .hip、29 个 .hipnc）和 **2 个 .sc 缓存**。

<a name="s-0aa027485"></a>

## 点、顶点与图元类型

- [Reverse(顶点_Vertex)](topics/02-1.md#s-0ff19a7f2)　[01.hip](projects/99f70f879c406c.hip)
- [Polygon、Polygon Mesh和Mesh](topics/02-1.md#s-207ece06c)　[01.hip](projects/7ccac54d77a9f6.hip) · [02.hip](projects/eb61dbfa52bab8.hip) · [03.hip](projects/7852461af7e16a.hip)
- [线与开放多边形](topics/02-1.md#s-0bed1c934)　[01.hip](projects/c5ecb39923e338.hip)

<a name="s-2f002b330"></a>

## 曲线切分、连接与扫掠

- [Convert Line](topics/02-2.md#s-b3f4a8cde)　[01.hip](projects/159867fbdaab93.hip) · [02.hip](projects/d455b8082b3005.hip) · [03.hip](projects/5e9c7956c5622f.hip)
- [End](topics/02-2.md#s-a2bb9d34b)　[01.hip](projects/d0a42840e800f3.hip) · [02.hip](projects/c0a483f2651150.hip) · [03.hip](projects/47d07dd0cf510e.hip) · [04.hip](projects/03f4b28f53309e.hip)
- [Join Stitch Fillet](topics/02-2.md#s-c68bfc9c9)　[01.hip](projects/c0acae9681ce39.hip)
- [PolyCut](topics/02-2.md#s-077dddf1b)　[01.hip](projects/d583a4764e5734.hip) · [02.hip](projects/b1f25dadd93f7c.hip) · [03.hip](projects/1b271beb8eecc2.hip) · [04.hip](projects/74dd4935421745.hip) · [05.hip](projects/d56cdc86801c08.hip)
- [PolyWire](topics/02-2.md#s-3a427f2fe)　[01.hip](projects/4d6f962e9019f6.hip) · [02.hip](projects/a98f3782f90f86.hip) · [03.hip](projects/4da19d19dfbe3d.hip) · [04.hip](projects/ee693275554f40.hip) · [05.hip](projects/fba23275a19155.hip) · [06.hip](projects/e874cf55db3035.hip) · [07.hip](projects/12e91ea31fcf4b.hip) · [08.hip](projects/9c96a30bc6f290.hip)
- [Fillet](topics/02-2.md#s-b2e3fa17a)　[01.hip](projects/4562a4da254528.hip) · [02.hip](projects/d4af0cc40710b9.hip) · [03.hip](projects/ba5428fa115788.hip) · [04.hip](projects/4b9a0ac3e22d3c.hip) · [05.hip](projects/0110aaae68b148.hip) · [06.hip](projects/c65bb6c821b7e6.hip)
- [Sweep](topics/02-2.md#s-dfdd7fcf6)　[01.hip](projects/54c1c0e6eedf92.hip)

<a name="s-f7291aa81"></a>

## UV、射线投射、速度与时间

- [UV Unwrap](topics/02-3.md#s-c5c0a850c)　[01.hip](projects/72c9d8ccf66467.hip)

<a name="s-fb20b95fc"></a>

## 复制朝向、区域打包与循环

- [Copy To Points](topics/02-4.md#s-12c1d3195)　[01.hip](projects/17b4520a7bcc5b.hip) · [02.hip](projects/52fa719ae61905.hip) · [03.hip](projects/adb7e1fef9141c.hip) · [04.hip](projects/8fe09234bed52c.hip)
- [相似节点总结](topics/02-4.md#s-515403eb6)　[01.hip](projects/92df1b1462fc0f.hip)

<a name="s-67e7e47c9"></a>

## 体积采样、VDB 与可视化

- [VDB && VOLUME-LY](topics/03-1.md#s-57ffd2486)　[01.hip](projects/30827f80714474.hip) · [02.hip](projects/2bee05075be591.hip) · [03.hip](projects/9a0d209437875c.hip)

<a name="s-49eefb08f"></a>

## 体积变形、云层与噪波

- [基于噪波快速制作云层](topics/03-2.md#s-1566be2ce)　[01.hip](projects/8418facdc42d3d.hip)

<a name="s-5aa323c9c"></a>

## VEX 类型、运算与函数定义

- [VEX概述](topics/04-3.md#s-7cc9b4312)　[01.hip](projects/f712017e25f508.hip) · [02.hip](projects/382bf2bb15a484.hip) · [03.hip](projects/25c7585f5477d5.hip) · [04.hip](projects/b85113baea14d5.hip)
- [变量](topics/04-3.md#s-b418ca60d)　[01.hip](projects/742dcf8945c10a.hip)

<a name="s-4a9974075"></a>

## 属性类别、索引与组

- [属性](topics/04-6.md#s-7d3c35c29)　[01.hip](projects/25c5b46cb3f4c9.hip) · [02.hip](projects/61a3abf77dffc6.hip) · [03.hip](projects/5e2ad1366bd4ae.hip) · [04.hip](projects/d68331f054b9f7.hip) · [05.hip](projects/12370bb16b0a3d.hip)
- [属性基础](topics/04-6.md#s-8586e1145)　[01.hip](projects/40e9a2114c1600.hip) · [02.hip](projects/b1ef63b4abea99.hip) · [03.hip](projects/ee2cc0e70b163d.hip) · [04.hip](projects/2a0a42cf4d892c.hip) · [05.hip](projects/256f84d9df8ea4.hip) · [06.hip](projects/492e522308e4e0.hip) · [07.hip](projects/32f3f465775568.hip)

<a name="s-009a404c8"></a>

## 矩阵、四元数与点朝向

- [matrix四元数与数组](topics/04-8.md#s-fb6a2b759)　[01.hip](projects/f63fc330cbdc0c.hip)

<a name="s-44a4ee173"></a>

## 空间查询、点云与半边拓扑

- [Search Function](topics/04A-1.md#s-6308c3936)　[01.hip](projects/1ce647ad3b2baf.hip)
- [半边拓扑与函数表](topics/04A-1.md#s-835b23f9d)　[01.hip](projects/a736e1db15de77.hip)

<a name="s-a6cdf7145"></a>

## 曲线长度、颜色与采样代码

- [3D马赛克](topics/04A-3.md#s-57a0238d0)　[01.hip](projects/f0cacd005a191b.hip)
- [HSV调色](topics/04A-3.md#s-91e2d4ce8)　[01.hip](projects/5d517ea286fb4a.hip)
- [保留若干数量的点（或prim）](topics/04A-3.md#s-c4fbfd179)　[01.hip](projects/c4293e56ef2eb1.hip)
- [对线的首尾端点进行打组](topics/04A-3.md#s-af5391b8d)　[01.hip](projects/7b016d14f18ccb.hip)
- [手写噪波](topics/04A-3.md#s-0150c246a)　[01.hip](projects/45d184c44cbd3b.hip)
- [按比例删除点（或prim）](topics/04A-3.md#s-279dc5ff9)　[01.hip](projects/5d511c2b5b8dd4.hip)
- [球化变形](topics/04A-3.md#s-e89f886ef)　[01.hip](projects/6f24171f9deb69.hip)
- [获取每个基元的中心并添加点](topics/04A-3.md#s-ac0915ef9)　[01.hip](projects/c468ae78d34290.hip)
- [计算曲线每段prim的总长、及每段prim上的每个点到prim起点的路径长](topics/04A-3.md#s-b5b5b92d7)　[01.hip](projects/57f25cb09a260a.hip)

<a name="s-8c8b7eed6"></a>

## VEX 入门与 CGWiki 阅读路线

- [捷佳VEX教程](topics/04A-4.md#s-1c9b5f8e8)　[01.hip](projects/74803f9f3515c7.hip)

<a name="s-e749ea678"></a>

## Pyro 视口、烟雾与边界

- [发射源Sourcing](topics/05A-1.md#s-0342ad49f)　[01.hip](projects/703752cb5dd0e5.hip)
- [限制碰撞体和发射源可存在的帧范围Limit Collision&Source Range](topics/05A-1.md#s-84d7a2c83)　[01.hip](projects/02cb421ef4f0ab.hip)

<a name="s-67b02d07e"></a>

## 火焰、散度与爆炸源

- [旧流程的爆炸源Explosion Source(Old)](topics/05A-2.md#s-24f76939c)　[01.hip](projects/b87fa4ab284f06.hip)

<a name="s-ae7c1ee77"></a>

## 烟雾混合、自建场与细节控制

- [UpRes提高模拟的分辨率](topics/05A-3.md#s-ed7982291)　[01.hip](projects/43b3cdce05ea05.hip)
- [从零开始构建Pyro解算器](topics/05A-3.md#s-1d68abe09)　[01.hip](projects/d2b4faa35b52c2.hip)
- [在DOP中让两个解算器独立生成的烟雾产生交互](topics/05A-3.md#s-2bd5f7366)　[01.hip](projects/9c1cc8190542c5.hip) · [02.hip](projects/0f6fdd22022d74.hip)
- [提取低温烟雾、高速烟雾](topics/05A-3.md#s-e451ffc6e)　[01.hip](projects/5e093baef8bd7e.hip) · [02.hip](projects/f0d76a9da7c079.hip)
- [烟雾的Blend Shapes（混合外形）](topics/05A-3.md#s-e3d3755ed)　[01.hip](projects/c30e92829403bd.hip)
- [自建Gradient场](topics/05A-3.md#s-92321781a)　[01.hip](projects/309ab36a6a0f22.hip)
- [获取蘑菇云头部的mask](topics/05A-3.md#s-1d50c434d)　[01.hip](projects/83ba65ef509f72.hip)

<a name="s-eff962cd4"></a>

## Pyro 源、栅格化与后处理

- [Pyro Source Spread](topics/05A-5.md#s-171ba551a)　[01.hip](projects/977bf55d7bb09f.hip)
- [Volume Rasterize Attributes](topics/05A-5.md#s-e741ab072)　[01.hip](projects/359323b2ad81bc.hip) · [02.hip](projects/befb7998e8ab31.hip)

<a name="s-327576be8"></a>

## Vellum 求解、质量与后处理

- [解算器-高级Advanced](topics/05B-1.md#s-47dfcbe7a)　[01.hip](projects/256727af503968.hip) · [02.hip](projects/9985c61e340318.hip) · [03.hip](projects/8695305e85a42c.hip)
- [三角化Triangulation](topics/05B-1.md#s-6b3ef1599)　[01.hip](projects/adba04049880c5.hip) · [02.hip](projects/609c5f0ba1cf00.hip) · [03.hip](projects/3c75f5ec9f45f6.hip)
- [质量Mass](topics/05B-1.md#s-9a31a2a3c)　[01.hip](projects/44112176e1d548.hip) · [02.hip](projects/04a72ee21db703.hip) · [03.hip](projects/7e82163af231c8.hip) · [04.hip](projects/75132081b421ee.hip) · [05.hip](projects/0e55fa985add22.hip) · [06.hip](projects/bc7ee86fa2256b.hip)
- [厚度Thickness](topics/05B-1.md#s-58b629764)　[01.hip](projects/8c7ddb2eec902b.hip) · [02.hip](projects/dfae777298651a.hip) · [03.hip](projects/43b48f19efadbc.hip)
- [阻力Drag](topics/05B-1.md#s-da8868d7c)　[01.hipnc](projects/ab0693dcad5db5.hipnc) · [02.hipnc](projects/9429d86ccb4570.hipnc) · [03.hipnc](projects/dbd1fc57972b71.hipnc)

<a name="s-176b4ac01"></a>

## 拉伸、弯曲与约束分类

- [约束概述Constraints Overview](topics/05B-2.md#s-ce7089d52)　[01.hip](projects/3113ef2a539ede.hip) · [02.hip](projects/410d3724cd9f27.hip)
- [拉伸约束Stretch](topics/05B-2.md#s-b98fd9798)　[01.hip](projects/4ccba5b31f0fcf.hip) · [02.hip](projects/b3b4454dadb19b.hip) · [03.hip](projects/e0f8709a28c59d.hip) · [04.hip](projects/a662390c55e565.hip) · [05.hip](projects/5e1c7d42a147ab.hip) · [06.hip](projects/03d91da46db01a.hip) · [07.hip](projects/1025387131a1f6.hip) · [08.hip](projects/540d39c631f80d.hip) · [09.hip](projects/e4e44155fc771b.hip) · [10.hip](projects/5cf23acd809834.hip) · [11.hip](projects/b2354adf03428e.hip) · [12.hip](projects/838a2885545f4c.hip) · [13.hip](projects/9e9eda147d2885.hip) · [14.hip](projects/def8389ad01b57.hip) · [15.hip](projects/119e4e8db242f6.hip) · [16.hip](projects/c1ee653aff7682.hip) · [17.hip](projects/97bfcac40eb471.hip) · [18.hip](projects/4af5e95d6e883b.hip) · [19.hip](projects/222a8f38cd878c.hip) · [20.hip](projects/590c7764b21107.hip) · [21.hip](projects/07768e4f7029fd.hip) · [22.hip](projects/aef359c672bdcd.hip)
- [弯曲约束Bend](topics/05B-2.md#s-c196b6fdb)　[01.hip](projects/351e865f92dd4d.hip) · [02.hip](projects/a44dc69f6fd56a.hip) · [03.hip](projects/b16c8a498f726f.hip) · [04.hip](projects/576be17622aabe.hip) · [05.hip](projects/d4f349a0802782.hip) · [06.hip](projects/cba33d6a6d41ad.hip) · [07.hip](projects/d2e5f828ddd14e.hip) · [08.hip](projects/5ae33ff0353136.hip) · [09.hip](projects/536a7de6f66b26.hip) · [10.hip](projects/f647dcf473578a.hip) · [11.hipnc](projects/4af911b07cdcf3.hipnc) · [12.hipnc](projects/3c899d62f374a7.hipnc) · [13.hipnc](projects/0bc2cf9bb50198.hipnc) · [14.hipnc](projects/db4cfb33e9cb33.hipnc) · [15.hipnc](projects/4fc6d8c10f4af2.hipnc) · [16.hipnc](projects/e4375a0dc9ed02.hipnc) · [17.hip](projects/94b226087c5494.hip)

<a name="s-bec04d65a"></a>

## 附着、焊接与动态约束

- [固定到动画上Pin To Animation](topics/05B-3.md#s-c41cd7744)　[01.hipnc](projects/7705c62d67370f.hipnc) · [02.hipnc](projects/6536a26afbe650.hipnc) · [03.hipnc](projects/547748ade280dd.hipnc) · [04.hipnc](projects/72c1dcf2338995.hipnc) · [05.hipnc](projects/23dbbbb7218891.hipnc)
- [附着到几何Attach To Geometry](topics/05B-3.md#s-b9ae2f536)　[01.hip](projects/e9470893a0a10b.hip) · [02.hip](projects/2cf594ad238bd0.hip) · [03.hip](projects/ad7bd52abb19b0.hip) · [04.hip](projects/28e9c43b9c4a3c.hip) · [05.hip](projects/364fbed736858e.hip) · [06.hip](projects/8ce424ba2ab9d9.hip)
- [焊接点Weld Points](topics/05B-3.md#s-6c69a8a2a)　[01.hip](projects/f6d6894ff70db5.hip) · [02.hip](projects/70dea92308f0a2.hip) · [03.hip](projects/3d169b9e0b6309.hip)
- [缝合点Stitch Points](topics/05B-3.md#s-b87488b34)　[01.hip](projects/8686fa65d15f13.hip) · [02.hip](projects/4887371722e8dc.hip)
- [胶水Glue](topics/05B-3.md#s-00ca632de)　[01.hip](projects/cf1e78f41d7677.hip) · [02.hip](projects/ab7e4205f40853.hip)
- [打破约束Break Constraints](topics/05B-3.md#s-c86184068)　[01.hip](projects/fec5693844e25f.hip) · [02.hip](projects/e7f461436b2e23.hip)
- [静态混合Rest Blend](topics/05B-3.md#s-cc1478d36)　[01.hipnc](projects/2cd39d22b54f00.hipnc) · [02.hipnc](projects/2c87d778c3bb7c.hipnc) · [03.hipnc](projects/f8e20d4a460cb4.hipnc) · [04.hipnc](projects/daec917ada7f94.hipnc) · [05.hipnc](projects/c8cdad1d8b5cbe.hipnc) · [06.hipnc](projects/4cf772d0812546.hipnc) · [07.hipnc](projects/a552d0904b1681.hipnc) · [08.hipnc](projects/a13a8eacc1d18a.hipnc) · [09.hipnc](projects/8e0947c927cc47.hipnc) · [10.hipnc](projects/3dfafb480f4300.hipnc) · [11.sc](cache/d38edc38406bb9.sc)
- [参考系Reference Frame](topics/05B-3.md#s-49680ef92)　[01.hip](projects/d36d0e0f8d2fd9.hip) · [02.hip](projects/033091314a29c1.hip) · [03.hip](projects/ba116e66e4d00a.hip) · [04.hip](projects/9b5ca8fb794743.hip) · [05.hip](projects/c85844f691f070.hip)

<a name="s-43cbbf58a"></a>

## 软体、毛发、气球与颗粒

- [支撑软体Strut Softbody](topics/05B-4.md#s-90ec0da2c)　[01.hip](projects/9cbe85e6921897.hip) · [02.hip](projects/3ca1b9e9f2cc20.hip) · [03.hip](projects/60bb9b91f66958.hip) · [04.hipnc](projects/1f1a788c396e79.hipnc) · [05.hipnc](projects/067ab8361a6e2a.hipnc) · [06.sc](cache/69445b15c21349.sc)
- [四面体软体Tetrahedral Softbody](topics/05B-4.md#s-3deb78eb6)　[01.hip](projects/272b3530cc24df.hip) · [02.hip](projects/7ac6887d66b8ca.hip) · [03.hip](projects/567046faddf4c7.hip) · [04.hip](projects/098d393bea15d2.hip) · [05.hip](projects/7f3f880f35b83b.hip) · [06.hip](projects/85dd0e55e82747.hip) · [07.hip](projects/e11422ec7a681d.hip)
- [四面体纤维Tetrahedral Fiber](topics/05B-4.md#s-01ddb177e)　[01.hip](projects/0e0843776af15f.hip) · [02.hipnc](projects/5de4e2b1881af2.hipnc)
- [形状匹配Shape Match](topics/05B-4.md#s-5fe7bfd91)　[01.hipnc](projects/330368961064a8.hipnc)
- [毛发和毛线Hair And String](topics/05B-4.md#s-1eb6966d5)　[01.hip](projects/23cfa26e92149f.hip) · [02.hip](projects/cc285b323298b3.hip) · [03.hip](projects/f0071c5d24bb96.hip) · [04.hip](projects/7ca9e91f3d8c55.hip) · [05.hip](projects/55ba4cfc59e55d.hip) · [06.hip](projects/ecb6ad46ee931a.hip) · [07.hip](projects/5fbd84453b2633.hip) · [08.hip](projects/136edf8e942d83.hip) · [09.hip](projects/160b90cb620488.hip)
- [气球Balloon](topics/05B-4.md#s-68bd90b5b)　[01.hip](projects/9957d3b9440aef.hip) · [02.hip](projects/ba2585e1d71623.hip)
- [流体Fluid](topics/05B-4.md#s-5aef6b786)　[01.hip](projects/5867406a15914e.hip) · [02.hip](projects/6ab65c25c6ed0e.hip) · [03.hip](projects/2ebfd1b6b6e757.hip) · [04.hip](projects/40f427b7e2c272.hip) · [05.hip](projects/e0a455a640f7a5.hip) · [06.hip](projects/0fa5b2a9ea908d.hip) · [07.hip](projects/430fbc54556bdc.hip)
- [颗粒Grain（沙粒）](topics/05B-4.md#s-1a69b0e1f)　[01.hip](projects/09bb624f565b31.hip) · [02.hip](projects/7f8d60571dec22.hip) · [03.hip](projects/dca32442d4df42.hip) · [04.hip](projects/9601515cff7e81.hip) · [05.hip](projects/2790a3237ce218.hip) · [06.hip](projects/4914bced10b9a5.hip) · [07.hip](projects/492f0a1fd8e627.hip) · [08.hip](projects/126c57faa169ea.hip) · [09.hipnc](projects/181ede83a31cb7.hipnc)

---

[Houdini 目录](README.md) · [DDC](../README.md)
