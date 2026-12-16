# Ridge Rush Rally · 制作与素材

杉岚林道的路线、高程、弯道、路书和场景布置为本项目设计。赛段中的土路、柏油、钢桥、路肩和林地使用同一条路线坐标。车身、座舱、车轮和涂装使用几何截面、曲面与绘制的图案构建。游戏没有打包其他赛车游戏的地图、模型、截图、视频或录音。

## 赛车与模拟

赛车的年代、功率、扭矩、车重、驱动、挡位和方向盘总转角以本项目选用的赛车图鉴版本为准。车身比例参考了 [Morris Mini Cooper S](https://www.supercars.net/blog/1964-morris-mini-cooper-s-works-rally/)、[Lancia Fulvia](https://automotivemasterpieces.com/cars/AU-17374/technical-specifications) 和 [Polo GTI R5 技术资料](https://mb.cision.com/Public/12769/2656513/b04b4453c2c134cc.pdf#page=8)。

车型随赛季、改装和赛事规格而异。图鉴未展示的车尾、内饰和底盘结构按外观特征补建。轮胎系数、传动比、悬挂参数、加速、极速和中间转速的扭矩来自游戏模型。品牌、车名和涂装中的标志归各自权利人所有，本项目没有宣称获得车厂或赛事官方授权。

## 林地与路面

以下资源来自 [Poly Haven](https://polyhaven.com/license)，按 CC0 提供。游戏使用压缩后的纹理、烘焙的植被图集和环境光数据。

- 公路与车辙采用 [Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Worn Asphalt](https://polyhaven.com/a/worn_asphalt)、[Muddy Tracks](https://polyhaven.com/a/muddy_tracks) 和 [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path)。
- 林地与山壁采用 [Forest Ground 04](https://polyhaven.com/a/forest_ground_04)、[Forrest Ground 01](https://polyhaven.com/a/forrest_ground_01)、[Leaf Scattered Gravel](https://polyhaven.com/a/leaf_scattered_gravel)、[Pine Bark](https://polyhaven.com/a/pine_bark) 和 [Aerial Rocks 02](https://polyhaven.com/a/aerial_rocks_02)。
- 植被图集采用 [Fir Tree 01](https://polyhaven.com/a/fir_tree_01)、[Pine Sapling Medium](https://polyhaven.com/a/pine_sapling_medium)、[Shrub 03](https://polyhaven.com/a/shrub_03)、[Shrub 04](https://polyhaven.com/a/shrub_04)、[Fern 02](https://polyhaven.com/a/fern_02)、[Grass Medium 01](https://polyhaven.com/a/grass_medium_01)、[Grass Medium 02](https://polyhaven.com/a/grass_medium_02) 和 [Tree Stump 01](https://polyhaven.com/a/tree_stump_01)。
- 天空与反射采用 [Alps Field](https://polyhaven.com/a/alps_field) 和 [Forest Slope](https://polyhaven.com/a/forest_slope)。

## 声音与渲染

领航词依据赛段编写，普通话男声使用 [Qwen3-TTS CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) 的同一预设音色在本地合成。报弯沿用起跑倒数的合成声音，连续录制多条指令后按赛道位置分句，统一做均衡、动态处理和压缩。游戏只包含处理后的语音。发动机、换挡、轮胎和砂石音效由 Web Audio 实时合成。

WebGL 渲染使用 Three.js r160，随附 MIT 许可和版权声明。
