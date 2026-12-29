# Ridge Rush Rally · 制作与素材

赤岩峡谷、杉岚林道、云脊垭口和蔚蓝海岬的路线、高程、弯道、路书及场景由本项目设计。林道驾校采用杉岚林道的林间柏油路，起步的 54 米经过拉直处理。选图横幅直接在游戏里取景。远山结合高程场、光照烘焙和全景天际线。OpenAI GPT Image 用于生成环境参考图、部分远景、海岸树种、灌木和观众图集。游戏按地形和相机方向绘制岩壁、桥梁、村镇、海面、植被和日照投影。赛段中的土路、柏油、钢桥、路肩和林地使用同一条路线坐标。车身、座舱、车轮和涂装使用几何截面、曲面与绘制的图案构建。游戏没有打包其他赛车游戏的地图、模型、截图、视频或录音。

杉岚夜赛沿用林道的测线和领航录音。车灯投射、反光路标、月光、工作灯与雾效由游戏实时绘制。海岬村巷的路缘、排水沟、挡墙和石板材质按道路里程生成。

## 赛车与模拟

Brixton 1275 S、Fiorano V4 HF、Vektor R5、Strada 037 SC 和 Falke S5 为本游戏的虚构赛车。年代、发动机布局和动力设定参考不同年代的拉力赛车。Falke S5 的短轴车身、五缸涡轮、四驱和大型尾翼参考 [1985 年 Audi Sport quattro S1](https://www.audi-mediacenter.com/en/40-years-of-quattro-the-all-conquering-technology-from-audi-12598/download#page=12)。车身保留典型的比例与赛用装备，格栅、灯具内部、车标、车号、牌照和车队图案由本项目制作，不代表现实车厂、赛事或赞助商的授权或合作。

车身由参数化网格构建，涂装绘制在车身纹理图集中。游戏不包含用于设计参考的照片、图鉴页面或第三方车辆模型。车轮转角、前后轴载荷、动力分配和悬挂响应按游戏模型计算，规格与性能数据用于游戏调校，未经实车遥测验证。

车身表面的环境遮蔽由本项目车身网格离线计算。峡谷的路面投影用游戏内的岩壁、石拱、地形和计时门沿太阳方向烘焙。车道与路肩在远近处使用同一份光照数据，赛车仍会投下实时阴影。

## 林地与路面

以下资源来自 [Poly Haven](https://polyhaven.com/license)，按 CC0 提供。游戏使用压缩后的纹理、烘焙的植被图集和环境光数据。

- 公路与车辙采用 [Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Worn Asphalt](https://polyhaven.com/a/worn_asphalt)、[Muddy Tracks](https://polyhaven.com/a/muddy_tracks) 和 [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path)。
- 林地与山壁采用 [Forest Ground 04](https://polyhaven.com/a/forest_ground_04)、[Forrest Ground 01](https://polyhaven.com/a/forrest_ground_01)、[Leaf Scattered Gravel](https://polyhaven.com/a/leaf_scattered_gravel)、[Pine Bark](https://polyhaven.com/a/pine_bark) 和 [Aerial Rocks 02](https://polyhaven.com/a/aerial_rocks_02)。
- 植被图集采用 [Fir Tree 01](https://polyhaven.com/a/fir_tree_01)、[Pine Sapling Medium](https://polyhaven.com/a/pine_sapling_medium)、[Shrub 03](https://polyhaven.com/a/shrub_03)、[Shrub 04](https://polyhaven.com/a/shrub_04)、[Fern 02](https://polyhaven.com/a/fern_02)、[Grass Medium 01](https://polyhaven.com/a/grass_medium_01)、[Grass Medium 02](https://polyhaven.com/a/grass_medium_02) 和 [Tree Stump 01](https://polyhaven.com/a/tree_stump_01)。
- 天空与反射采用 [Alps Field](https://polyhaven.com/a/alps_field) 和 [Forest Slope](https://polyhaven.com/a/forest_slope)。

- 峡谷的硬土、砂砾和岩层采用 [Sandy Gravel 02](https://polyhaven.com/a/sandy_gravel_02)、[Red Dirt Mud 01](https://polyhaven.com/a/red_dirt_mud_01)、[Dry Ground Rocks](https://polyhaven.com/a/dry_ground_rocks)、[Cliff Side](https://polyhaven.com/a/cliff_side) 与 [Sandstone Cracks](https://polyhaven.com/a/sandstone_cracks)。风积沙、碎石冲积和车辙的分布按赛段坐标单独烘焙。
- 高山碎石坡与积雪采用 [Rock Face 04](https://polyhaven.com/a/rock_face_04)、[Withered Grass](https://polyhaven.com/a/withered_grass) 和 [Snow 02](https://polyhaven.com/a/snow_02)。峡谷和高山的环境光与反射使用 [Rogland Sunset](https://polyhaven.com/a/rogland_sunset) 和 [Pizzo Pernice](https://polyhaven.com/a/pizzo_pernice)。

## 声音与渲染

主界面音乐《First Split》由 OpenAI Sound 为本项目生成，经剪辑、循环衔接与电平调整后使用。

路书按赛段编写。普通话领航员由 [Zyphra ZONOS3-Small](https://www.zyphra.com/our-work/zonos3-small) 合成。起步、部分弯道与冲线使用选定的 E 版原声，其余口令以这段合成语音为参考补录。游戏随包提供经过剪辑、均衡与动态处理的语音片段。发动机、换挡、轮胎和砂石音效由 Web Audio 实时合成。进气、排气、机械增压和涡轮泄压随转速与负荷变化。

WebGL 渲染使用 Three.js r160，随附 MIT 许可和版权声明。
