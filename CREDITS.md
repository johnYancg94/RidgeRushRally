# Ridge Rush Rally · 制作与素材

赤岩峡谷、杉岚林道和云脊垭口的路线、高程、弯道、路书及场景由本项目设计。林道驾校采用杉岚林道的林间柏油路，起步的 54 米经过拉直处理。选图横幅直接在游戏里取景，远山来自自行生成的高程场和光照烘焙。赛段中的土路、柏油、钢桥、路肩和林地使用同一条路线坐标。车身、座舱、车轮和涂装使用几何截面、曲面与绘制的图案构建。游戏没有打包其他赛车游戏的地图、模型、截图、视频或录音。

## 赛车与模拟

前三款赛车的年代、功率、扭矩、车重、驱动、挡位和方向盘总转角以本项目选用的赛车图鉴版本为准。车身比例参考了 [Morris Mini Cooper S](https://www.supercars.net/blog/1964-morris-mini-cooper-s-works-rally/)、[Lancia Fulvia](https://automotivemasterpieces.com/cars/AU-17374/technical-specifications) 和 [Polo GTI R5 技术资料](https://mb.cision.com/Public/12769/2656513/b04b4453c2c134cc.pdf#page=8)。

1983 赛季的 Lancia Rally 037 采用中置机械增压直列四缸、后轮驱动。历史与布局参考 [Stellantis Heritage](https://www.heritagehubitaly.com/en-uk/heritage/stories/lancia-rally-037-group-b) 及 [FIA Historic Database B-210](https://historicdb.fia.com/car/lancia-lancia-rally-151-aro-1995)。游戏选用早期 1,995 cm³ 规格，尺寸、车重及动力参考 [1982–83 Rally 037 技术数据](https://www.ultimatecarpage.com/spec/247/Lancia-037-Rally.html)，209 kW 约合 284 PS。车身与赛车条纹用本项目的几何和绘图代码构建。前脸、车尾和后舱细节参考了 [1983 厂车正面](https://commons.wikimedia.org/wiki/File:LANCIA_037_RALLY_Works_Car_%281983%29.jpg)、[Martini 涂装车尾](https://commons.wikimedia.org/wiki/File:Lancia_037_Martini_rear.jpg) 和 [Evo 2 后侧实车照片](https://commons.wikimedia.org/wiki/File:1983_Lancia_037_Evo2,_rear_left_%28Greenwich_2019%29.jpg)。这辆车的外观融合了不同参赛规格的特征，保留早期动力设定。游戏包中没有这些照片。

车型随赛季、改装和赛事规格而异。图鉴未展示的车尾、内饰和底盘结构按外观特征补建。轮胎系数、传动比、悬挂参数、加速、极速和中间转速的扭矩来自游戏模型。品牌、车名和涂装中的标志归各自权利人所有，本项目没有宣称获得车厂或赛事官方授权。

车身表面的环境遮蔽由本项目车身网格离线计算。峡谷的远处路面投影用游戏内的岩壁、石拱、地形和计时门沿太阳方向烘焙，与近处实时阴影平滑衔接。

## 林地与路面

以下资源来自 [Poly Haven](https://polyhaven.com/license)，按 CC0 提供。游戏使用压缩后的纹理、烘焙的植被图集和环境光数据。

- 公路与车辙采用 [Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Worn Asphalt](https://polyhaven.com/a/worn_asphalt)、[Muddy Tracks](https://polyhaven.com/a/muddy_tracks) 和 [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path)。
- 林地与山壁采用 [Forest Ground 04](https://polyhaven.com/a/forest_ground_04)、[Forrest Ground 01](https://polyhaven.com/a/forrest_ground_01)、[Leaf Scattered Gravel](https://polyhaven.com/a/leaf_scattered_gravel)、[Pine Bark](https://polyhaven.com/a/pine_bark) 和 [Aerial Rocks 02](https://polyhaven.com/a/aerial_rocks_02)。
- 植被图集采用 [Fir Tree 01](https://polyhaven.com/a/fir_tree_01)、[Pine Sapling Medium](https://polyhaven.com/a/pine_sapling_medium)、[Shrub 03](https://polyhaven.com/a/shrub_03)、[Shrub 04](https://polyhaven.com/a/shrub_04)、[Fern 02](https://polyhaven.com/a/fern_02)、[Grass Medium 01](https://polyhaven.com/a/grass_medium_01)、[Grass Medium 02](https://polyhaven.com/a/grass_medium_02) 和 [Tree Stump 01](https://polyhaven.com/a/tree_stump_01)。
- 天空与反射采用 [Alps Field](https://polyhaven.com/a/alps_field) 和 [Forest Slope](https://polyhaven.com/a/forest_slope)。

- 峡谷的硬土、砂砾和岩层采用 [Sandy Gravel 02](https://polyhaven.com/a/sandy_gravel_02)、[Red Dirt Mud 01](https://polyhaven.com/a/red_dirt_mud_01)、[Dry Ground Rocks](https://polyhaven.com/a/dry_ground_rocks)、[Cliff Side](https://polyhaven.com/a/cliff_side) 与 [Sandstone Cracks](https://polyhaven.com/a/sandstone_cracks)。风积沙、碎石冲积和车辙的分布按赛段坐标单独烘焙。
- 高山碎石坡与积雪采用 [Rock Face 04](https://polyhaven.com/a/rock_face_04)、[Withered Grass](https://polyhaven.com/a/withered_grass) 和 [Snow 02](https://polyhaven.com/a/snow_02)。新赛段的环境光和反射使用 [Rogland Sunset](https://polyhaven.com/a/rogland_sunset) 和 [Pizzo Pernice](https://polyhaven.com/a/pizzo_pernice)。

## 声音与渲染

领航词依据赛段编写，普通话男声使用 [Qwen3-TTS CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) 的同一预设音色在本地合成。报弯沿用起跑倒数的合成声音，连续录制多条指令后按赛道位置分句，统一做均衡、动态处理和压缩。游戏只包含处理后的语音。发动机、换挡、轮胎和砂石音效由 Web Audio 实时合成。

WebGL 渲染使用 Three.js r160，随附 MIT 许可和版权声明。
