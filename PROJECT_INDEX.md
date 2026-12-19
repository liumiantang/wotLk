# WotLK UE5.9 复刻工程目录索引

> 工程根目录：`D:\WotLK_UE`  
> 目标：使用 Blender 5.2 + Unreal Engine 5.9 复刻《魔兽世界：巫妖王之怒》经典开场动画（2.39:1 / `2538×1080`）。

---

## 1. 磁盘目录结构

| 目录 | 说明 | 关键文件 |
| :--- | :--- | :--- |
| **`world/`** | **UE 5.9 主工程**（核心渲染与过场） | `world/world.uproject`（Software Lumen，适配 RTX 4050 6GB） |
| **`renders/Act1_Final/`** | **第一幕当前最终成品输出** | `UE5_Grade_Throne_0476.png`（全景）、`UE5_Grade_Sleeping_0712.png`（闭眼）、`UE5_Grade_Awakening_0770.png`（睁眼）、`UE5_Grade_Throne_6s.mp4`（6 秒动态预览） |
| **`renders/Act2A_Preview/`** | 第二幕前半段（00:32–00:51）关键帧 | `Act2A_Valley_0835.png`、`Act2A_Greave_0917.png`、`Act2A_Spindrift_0998.png`、`Act2A_Crossing_1204.png` |
| `world/Saved/MovieRenders/March/` | 第二幕前半段的 PNG 序列 | `Act2A_March_0768.png` 至 `Act2A_March_1223.png` 共 456 帧，1920×816，24 fps。后续与其他段落一起合成。 |
| **`renders/Act2B_Preview/`** | 第二幕拂雪段（00:51–01:05）高清关键帧 | `Act2B_Press_1296.png`、`Act2B_Sweep_1344.png`、`Act2B_Reveal_1380.png`、`Act2B_Gaze_1440.png`、`Act2B_Rise_1560.png`（`2538×1080`） |
| `world/Saved/MovieRenders/Act2B/` | 第二幕拂雪段的 PNG 序列 | `Act2B_Sweep_1224.png` 至 `Act2B_Sweep_1573.png` 共 350 帧，1920×816，24 fps（未导出 MP4，待总剪合成）。 |
| **`renders/Act2C_Preview/`** | 第二幕拔剑指渊段（01:05–01:23）高清关键帧 | `Act2C_Stand_1584.png`、`Act2C_CloakOpen_1656.png`、`Act2C_Crossguard_1744.png`、`Act2C_Runeblade_1776.png`、`Act2C_Slash_1800.png`、`Act2C_Stance_1848.png`、`Act2C_Flash_1910.png`、`Act2C_Point_1932.png`（`2538×1080`） |
| **[`renders/Act2C_Detail.html`](renders/Act2C_Detail.html)** | 2C 初稿与精修逐帧对照 | 打开本地页面后可拖动分界线，使用方向键逐帧查看。保留 `world/Saved/Act2CEdit/PassStudio/Before/Act2C/` 作为对照来源。 |
| `world/Saved/MovieRenders/Act2C/` | 第二幕拔剑指渊段的 PNG 序列 | `Act2C_Unsheath_1574.png` 至 `Act2C_Unsheath_1989.png` 共 416 帧，1920×816，24 fps，8× AA（未导出 MP4，待总剪合成）。 |
| [第二幕蓝焰与破冰审片页](renders/Act2DE_Detail.html) | 第 1990–2805 帧，可拖动对比、逐帧查看、循环蓝火 | 修改前的帧保存在 `world/Saved/Act2DEdit/Aurora/Previous/`，新旧版对比图为 `renders/Act2D_BeforeAfter.png` 和 `renders/Act2E_BeforeAfter.png`。 |
| **`renders/Act2D_Preview/`** | 第二幕俯拍燃火蓄力段（01:22–01:41）15 张原片对照高清关键帧 | `Act2D_Overhead_2004.png`、`Act2D_OverheadRot_2120.png`、`Act2D_ColdSteel_2180.png`、`Act2D_DropHit_2216.png`、`Act2D_Ignite_2232.png`、`Act2D_DropBloom_2258.png`、`Act2D_SoulFlame_2292.png`、`Act2D_FullFlame_2324.png`、`Act2D_TwoHand_2372.png`、`Act2D_Charge_2396.png`、`Act2D_LowEyes_2418.png`、`Act2D_MacroGrip_2424.png`、`Act2D_HiltPlunge_2428.png`、`Act2D_PlungeBlur_2434.png`、`Act2D_CrownPlunge_2437.png`（`2538×1080`） |
| `world/Saved/MovieRenders/Act2D/` | 第二幕俯拍燃火蓄力段的 PNG 序列 | `Act2D_OverheadFlame_1990.png` 至 `Act2D_OverheadFlame_2437.png` 共 448 帧，1920×816，24 fps，连续帧 4×2，切点 10×1（未导出 MP4，待总剪合成）。 |
| **`renders/Act2E_Preview/`** | 第二幕插剑冰裂与起身段（01:41:14–01:56:21）高清关键帧 | `Act2E_PlungeHit_2440.png`、`Act2E_RuneBlade_2450.png`、`Act2E_KneelWide_2465.png`、`Act2E_CrackRush_2485.png`、`Act2E_Spindrift_2525.png`、`Act2E_BankHorizon_2545.png`、`Act2E_OverheadStart_2555.png`、`Act2E_OverheadWeb_2605.png`、`Act2E_OverheadFull_2650.png`、`Act2E_CrownPeek_2675.png`、`Act2E_HeroRise_2735.png`、`Act2E_SpireErupt_2795.png`（`2538×1080`） |
| `world/Saved/MovieRenders/Act2E/` | 第二幕插剑冰裂与起身段的 PNG 序列 | `Act2E_IceShatter_2438.png` 至 `Act2E_IceShatter_2805.png` 共 368 帧，1920×816，24 fps，连续帧 4×2，切点 10×1（未导出 MP4，待总剪合成）。 |
| **`renders/_archive/`** | 历史里程碑对比归档（仅留 3 张关键节点） | Blender v3 → UE5 基线版对比图 |
| **`blender/`** | Blender 源工程文件 | `WotLK_FrozenThrone_Act1.blend`（第一幕场景）、`WotLK_HeroAssets_Prep.blend`（二～四幕站姿绑骨与霜之哀伤） |
| **`exports/`** | 导出给 UE5 的模型与贴图源（**勿随意改名/移动，UE5 Reimport 指向此目录**） | `act1/`（基线 FBX、`Grade/SM_Seated_Cinematic.glb` 176 万面高模、`V2/*.glb` 与 `build_v2_meshes.py`）；根目录为二～四幕待用资产：`LichKing_Standing_UE5_Rigged.fbx`、`Frostmourne_UE5_100k.fbx`、`LichKing_Cape_Cloth.fbx`、`textures/` |
| **`refs/`** | 原始参考与未删减源资产 | `WotLK_Original_Ref.mp4`、`WotLK_Original_Audio_48k.wav`、3 份混元 3D 200 万面原始 `.glb` 及 3 张净版参考图 |
| **`output/`** | 制作文档与方案 | `pdf/巫妖王之怒_UE5.9_制作方案.pdf` |

---

## 2. UE 5.9 内部资产结构（`/Game/WotLK/`）

UE 内部目录总共约 `129 MB`，按阶段分层存放、互不冲突，**请勿在资源管理器中直接移动 `.uasset/.umap`**：

- **当前第一幕主线（使用这个！）**
  - 关卡：`/Game/WotLK/Maps/L_Act1_FrozenThrone_Grade`
  - 过场序列：`/Game/WotLK/Sequences/LS_Act1_FrozenThrone_Grade`（`24fps`，播放区间 `336–864` 帧，已对轨 `/Game/WotLK/Audio/SW_WotLK_Original_48k`）
  - 资产目录：
    - `/Game/WotLK/Act1/Grade/`：176 万面坐姿高模 `SM_Seated_Cinematic`（已关 Nanite）、4K 贴图、灯光与局部雾效、冠饰/额晶/眼部与面甲内衬。
    - `/Game/WotLK/Act1/GradeV2/`：终版贴合湿润融冰肩甲（`SM_WetIceMantle_V2`）、多层级湿润冰凌与头盔冰滴（`SM_HeroWetIcicles_V2`）、头盔下灰白发丝（`SM_ArthasHair_V2`）、高精度前景三冰牙（`SM_IceFang_*_V2`）、雪阶冰瀑帘（`SM_StepIcicles_V2`）与暗穴冰笋（`SM_ArchIcicles_V2`）。
    - *Outliner 中被取代的旧版毛束/低模冰牙已非破坏性隐藏保留，随时可对照回退。*
- **第一幕早期基线备份**
  - 关卡与序列：`/Game/WotLK/Maps/L_Act1_FrozenThrone` + `/Game/WotLK/Sequences/LS_Act1_FrozenThrone`（引用 `/Game/WotLK/Act1/Meshes|Materials|Textures|VFX`）。
- **共享主角资产层（二～四幕通用）**
  - `/Game/WotLK/Shared/Hero/`：`SKM_LichKing_Standing`（已建 `Socket_Frostmourne`）、`SM_Frostmourne`、`SM_LichKing_Cape`、`Textures/`（6 张 2K PBR）与 `Materials/`。
- **第二幕前半段（Act 2A：诺森德独行，`00:32 – 00:51`）**
  - 关卡：`/Game/WotLK/Maps/L_Act2A_NorthrendMarch`
  - 在该关卡打开 `/Game/WotLK/Sequences/LS_Act2A_NorthrendMarch`。按原片绝对时间以 24 fps 播放第 768 至 1223 帧。第 1224 帧是 00:51 的出点，不输出。音轨沿用 `/Game/WotLK/Audio/SW_WotLK_Original_48k`。
  - 近景使用 `/Game/WotLK/Act2A/MarchFinish/SM_March_GreaveV6`。靴身来自 V4，重新制作了浮雕、眼窝、装饰边、底绒和长毛。关卡内靴甲组件有九个材质槽。雪谷和远山沿用已有背景板，分别使用 `M_PolarValley` 和 `M_PolarRidge` 调色。
  - 在 Sequencer 中展开 `MPC_MarchMotion`。用 `Settle` 调积雪形变，`Contact` 调靴底接触暗部，`Land` 和 `Release` 分别记录落地、抬脚后的秒数。`Wind` 和 `Gust` 驱动毛束和披风。扬雪由独立雪粒和薄雾两层组成。
  - 远景包含 `SM_March_Shelf` 雪原、`SM_March_Fracture` 中层断崖和 `SM_March_RimeWall` 近崖。人物沿用 `A_March_WeightedStride` 行走循环。`Gait` 驱动雪原材质中的接触阴影，调整人物路线时要同步检查 `M_Basin`。
  - 源文件在 `exports/act2a/March/`。靴甲、足迹区和雪粒分别由 `greave_v6.py`、`contact_snow.py` 生成。`ice_shelves.py` 生成中层断崖及岩边积雪，`weathering.py` 生成近景岩层，`rime_wall.py` 生成近崖。各脚本复用同目录的函数，重跑会覆盖对应的 OBJ。上一版关卡和序列的备份在 `world/Saved/Act2AEdit/Polish/Before/`。

| 第二幕镜头 | 全局帧 | 检查重点 |
|---|---|---|
| 雪谷至靴甲 | 768–1059 | 881 落靴，904 焦点移至靴甲，995 抬脚扬雪，1018 披风扫过 |
| 冰崖横移 | 1060–1223 | 在黑场切换机位，1149 检查人物与右侧雪檐的间距，1204 检查全景 |

- **第二幕拂雪段（Act 2B · `B020 拂雪` · `00:51:00–01:05:14`，出点不含）**
  - UE 关卡 `/Game/WotLK/Maps/L_Act2B_SweepSnow` 包含两个独立舞台，拂雪在原点，抬头起身在 `(0, 5000, 0)`。
  - 过场序列 `/Game/WotLK/Sequences/LS_Act2B_SweepSnow` 按 24 fps 播放第 1224 至 1573 帧，保留原有音轨及第 1440 帧的硬切。
  - 精修资产位于 `/Game/WotLK/Act2B/Detail/`（本轮继续精修前已备份 Codex 版至 `world/Saved/Act2BEdit/PreGeminiPolish/`）。
    - 拂雪镜头使用 `Rig/SKM_B2_KnuckleSpikes`（由 `exports/act2b/Detail/relief_knuckle.py` 生成：保留原颅骨浮雕、去除手指金属片、仅留指节哥特尖刺与纯黑湿润荔枝纹皮革五指）及 `SKM_B2_KnuckleSpikes_Anim`，并在 `forearm_r` 外缘挂载 3 枚弯曲哥特尖刺 `SM_Act2B_VambraceSpikes`；右上前景通过 `B020_TopRightSkullShin` + `M_ShinSkullMasked` 补齐毛领上方的骷髅护胫。`M_BlackenedSilver` 升级为近镜面黑铬（配合左侧条形高光反射灯 `B020_CuffEdge` 拉出颅骨鼻梁左右镜面明暗反差），`M_Hide` 升级为湿润粗颗粒黑皮，`M_IceLenses` 控制冰川蓝雪面、弧形雪埂与深绿松石 8 层冰下折射。
    - 起身镜头保留 `SKM_Act2B_LichKing_Hero`、`A_Act2B_GazeRise` 和 4K 贴图。`M_FrostSteel` 升级为 `ClearCoat` 液态钴蓝黑钢 + 极细哥特蚀刻微纹与霜花微晶；头部骨骼绑定近距电光青蓝点光 `L2_EyeVisorBounce` 打亮鼻梁与眉骨内反光；校准 `Cam_B020_GazeRise`（47mm 低仰角起身弧线）、`M_PolarFront`（左上冰蓝裂云 + 深靛蓝风暴云层）、`M_WindFibres`（冰霜银蓝发束，`play_rate=0.99`）与 `M_Gust`（斜向拉丝风雪）。
  - [精修源文件和制作说明](exports/act2b/Detail/README.md) 记录护臂源模型、冰层材质、发束烘焙、UE 绑定和备份位置。可打开[逐帧对照页](renders/Act2B_Detail.html)查看上一版和本轮画面。

| Act 2B 镜头 | 全局帧 | 检查重点 |
|---|---|---|
| 拂雪特写 (`Cam_B020_Sweep`) | 1224–1439 | 1296 压雪，1302–1341 横扫，1380 停留露冰，1395 起卷指，随后抬离画面 |
| 低机位起身 (`Cam_B020_GazeRise`) | 1440–1573 | 1440 硬切到眼神，1512 观察发束与眼雾，1536–1573 跟随起身 |

- **第二幕拔剑指渊段（Act 2C · `B030 拔剑指渊` · `01:05:14–01:22:22`，出点 `1990` 不含）**
  - UE 关卡 `/Game/WotLK/Maps/L_Act2C_Unsheath` 包含两座舞台：冰川雪原主舞台位于原点，厘米级微距拔剑舞台位于 `(0, 5000, 0)`。
  - `/Game/WotLK/Sequences/LS_Act2C_Unsheath` 使用 24 fps，渲染第 1574 至 1989 帧。前接 2B 的第 1573 帧，后接 2D 的第 1990 帧，保留原有音轨。第 1574、1676、1794 硬切帧采用纯空间 `12×1` 采样消除跨切重影，其余连续画面采用 `4×2`（8× AA）采样；8 张 `2538×1080` 预览图采用 `8×1` 采样。
  - 在 Codex `Studio/Visor` 版（已备份至 `world/Saved/Act2CEdit/PreGeminiFinal/`）基础上完成最终精修：
    - 彻底消除 1800/1932 右手凸出手指：定位出原骨架 966 个右手大拇指越界顶点错绑在 `lowerarm_r`，重绑回 `hand_r`（导出 `SKM_Act2C_LichKing_CleanHand`）并收拢拳套大拇指（`SM_ArticulatedMitten_Closed`），在 `A_C2_Portrait_V2` 中将 1785 帧后底层 `hand_r` 收缩埋入闭合铁甲拳内且保持 `weapon_r` 世界矩阵不变。
    - 16 万面 4K 英雄版霜之哀伤 `SM_Act2C_Frostmourne_Hero` 材质 `M_Act2C_Frostmourne4K` 重构为冷缎面锻钢（去除塑料蓝漆、保留暗刻符文立体感与深色皮革缠柄）；1912–1989 帧剑姿校准为水平护手横翼 + 宽阔冷银剑面朝上斜扫左下（匹配原片终姿）。
    - 主角沿用 `Studio/Visor` 眼雾/冠甲/发束系统：`M_Strands` 提亮为冰霜银白发丝；`C010_Shot1Cloak` 校准 1574–1598 帧下垂遮挡腰间剑柄并在 1598–1656 帧掀开；强化 `C030_VioletEdge`、`C030_ChestReturn` 与 `C010_BladeSpecularKey` 剑面掠光，校准 `Cam_C010/C030` 俯仰与前景景深（`f/3.0`，关 PPV Lens Flare 鬼影）。
    - Shot 2 微距舞台：`C020_MacroRightFist` 右移 `+7.5 cm` 紧贴羊角护手、`M_Etched` 压暗为暗黑哥特铁甲；增强 `C020_BladeSweepRim`、`C020_BladeEdgeGlint` 与 `M_SpecGlint`（`FlareGlow=1.05`）拉出 1776 帧剑脊出鞘冷银光泽，并强化 `C020_BgArmorRim` 背景腰甲冰青轮廓。
    - 1910–1912 帧闪电爆发修复全屏白爆：`M_PolarWindow`、`M_Crags`、`M_SnowPlanes` 改为左上暴风云局部电光青白爆发（保持右侧夜空深靛蓝与远山暗剪影），`M_GroundSpindrift` 消除胸前雾板白障，`C010_LightningLight` 改为左上侧逆光开启阴影与低体积雾散射（`vsi=0.01`，峰值 `110 cd`）。

| Act 2C 镜头 | 全局帧 | 检查重点 |
|---|---|---|
| 冰原低仰拍掀袍 (`Cam_C010_StandReach`) | 1574–1675 | 1584 左侧黑岩雪峰与深蓝暴风云仰拍，1598–1656 左手掀开黑袍露出腰间剑柄 |
| 手部与披风近景 (`Cam_C020_MacroUnsheath`) | 1676–1793 | 1676 切入，约 1690 手套从上方入画，1704 落定，1744 检查指节饰片和皮革褶皱，1776 检查卷边与高光过渡 |
| 挥剑定姿与闪电指渊 (`Cam_C030_DrawPoint`) | 1794–1989 | 1794 硬切开阔暴雪冰原，1800 紧握前景斜斩，1848 右肩在前 3/4 定姿，1910 闪电爆白，1932–1989 双目无遮挡斜指左下 |

- **第二幕俯拍与蓝焰（Act 2D V2 · 01:22:22–01:41:14，出点 2438 不含）**
  - 当前关卡 `/Game/WotLK/Maps/L_Act2D_OverheadFlame_V2`，保留前一版关卡 `L_Act2D_OverheadFlame`。蓝火使用独立材质目录 `/Game/WotLK/Act2D/Aurora/`。
  - 序列 `/Game/WotLK/Sequences/LS_Act2D_OverheadFlame_V2` 使用 24 fps，1990–2437 共 448 帧，保留既有音轨和切点。1990、2153、2408、2426 及高清预览采用空间 10 × 时间 1 采样，其余连续帧为 4 × 2。
  - 原模型与贴图来源位于 `exports/act2d/`。本轮材质、序列和渲染工作记录见 `world/Saved/Act2DEdit/Aurora/`。
    - 顶视雪崖舞台（`Y = 6000`）：2.5K 实测高度场与 PBR 贴图 `T_Act2D_Overhead_{BaseColor,Normal,Roughness}` 精准驱动 `SM_Act2D_OverheadCliff`（风蚀雪脊、自然浅脚印、剑下暗岩与四周挂霜枝隙）与 133 簇 `SM_Act2D_OverheadPines` 挂霜枯枝；配合专用方向光 `D010_OverheadSun`（`5.4 lux`，`1990–2152` 开启、`2153+` 归零）投出柔和 5 点钟长影，主角 `D010_OverheadHero` 与 `D010_OverheadSword`（`A_Act2D_OverheadIdle` 贴背收袍）精准指向左下 ~7:45 方向。
    - `M_D_EmberReflections` 控制受光与发亮的细纹。`M_D_Corona` 和 `M_D_Ghostfire` 用带场景遮挡的体积采样叠加薄光晕、流动火焰和卷曲边缘。两个旧的火焰组件现在使用引擎 Cube 界定采样体积。六颗蓝星在 2204、2228、2248、2277、2296、2311 帧落下，点火和风雪随 `MPC_Act2D_Flame.IgniteFrame` 播放。
    - 452 帧防回绕主角动画 `A_Act2D_OverheadFlame`（末尾 4 帧锁定防止 `2437` 回绕）：1990–2336 帧完全对齐 2C 1989 持剑姿 → 2337–2407 收剑转左肩在前双手低握（配上下双闭合黑甲拳套 `C010_HeroClenchedFist` + `D020_HeroLeftFist`）→ **2408–2425 Shot 3 低仰角近景（先仰拍双眼再随铁拳剑首抬过前景）** → 2426–2437 Shot 4 左侧风暴夜空 + 垂直羊角护手蓄势 → 全身猛插下贯至 `2437` 仅余冠尖掠过画底。

| Act 2D 镜头 | 全局帧 | 检查重点 |
|---|---|---|
| 垂直顶视雪崖俯拍 (`Cam_D010_Overhead`) | 1990–2152 | 2004–2120 缓旋微推，核对风蚀冰蓝雪原、自然浅脚印、挂霜枝隙、5 点方向柔和长影与左下指剑 |
| 持剑燃火与双手蓄力 (`Cam_D020_FlameCharge`) | 2153–2407 | 2180 冷锻钢、2216–2258 蓝星斜落与晶裂蓝焰逐点蔓延、2292–2324 从蔓延到盛燃、2372–2396 左肩在前双手低握 |
| 低仰角眼神→举柄近景 (`Cam_D030_LowEyesGrip`) | 2408–2425 | 2418 仰拍头盔冰蓝双目无遮挡，2422–2425 铁甲拳与剑首横扫前景 |
| 护手蓄势与垂直猛插下贯 (`Cam_D040_Plunge`) | 2426–2437 | 2426–2431 左侧夜空+羊角骷髅护手（双目微亮+底部蓝刃），2434 全身垂直模糊下贯，2437 冠尖掠过画底接 2E 2438 |

- **第二幕插剑冰裂与起身段（Act 2E · 原方案 `C010 冰裂` · `01:41:14–01:56:21`，出点 `2806` 不含）**
  - UE 关卡 `/Game/WotLK/Maps/L_Act2E_IceShatter` 包含四座光照隔离舞台：原点 `(0, 0, 0)` 为英雄低仰起身与巨冰破地喷涌舞台（沿用 `Studio/Visor` 主角资产、眼雾发束与人像灯光），`(0, 5000, 0)` 为近景插剑入冰微距舞台，`(0, 12000, 0)` 为冰原跪姿与贴地冰裂疾驰舞台，`(0, 22000, 0)` 为垂直顶视星爆碎冰舞台。
  - 序列 `/Game/WotLK/Sequences/LS_Act2E_IceShatter` 使用 24 fps，2438–2805 共 368 帧，保留既有音轨。2438、2464、2551、2660 及高清预览采用 10 × 1 采样，其余连续帧为 4 × 2。
  - 基础模型和贴图见 `exports/act2e/`，本轮独立材质见 `/Game/WotLK/Act2E/Aurora/`。已修正 `MPC_Act2E_Shatter` 九条曲线的时间单位和 `T_Act2E_EruptionSpray` 的颜色与透明通道压缩设置。
    - `Cam_E010_BladePlunge` 负责入冰微距。雪堤围绕碰撞中心，冰面散射随 `IceEntryGlow` 变化。
    - `Cam_E020_CrackRush` 拍摄低空裂纹推进，`M_E_WideIceLake`、`M_E_WidePeaks`、`M_E_Haze` 和 `M_E_Sweep` 分别控制湖面、远山、分层低雾与掠镜风雪。
    - `Cam_E030_OverheadCrack` 俯拍冰面扩散。`M_E_OverheadShatter` 将主裂纹、暗冰深度和雪边变化接入 `OverheadRadius` 及 `OverheadGlow`。
    - `Cam_E040_HeroRiseSpire` 拍摄起身和右侧喷涌。`M_E_GlacierSlab` 处理冰壁，`M_E_Spray` 处理近远三组雪雾，保留原人物动作和镜头震动。

| Act 2E 镜头 | 全局帧 | 检查重点 |
|---|---|---|
| 近景插剑入冰 (`Cam_E010_BladePlunge`) | 2438–2463 | 2440 剑刃直贯入冰与震动，2444–2463 暗银翼徽、上方青蓝 S 符文、穿刺暗冰碎片与镜面反射 |
| 冰原跪姿与贴地冰裂 (`Cam_E020_CrackRush`) | 2464–2550 | 2465 跪姿插剑倒影与巨幅横卷黑袍，2485 电光冰裂向镜头疾驰，2525–2545 倾角拉远与风雪掠镜 |
| 垂直顶视星爆碎冰 (`Cam_E030_OverheadCrack`) | 2551–2659 | 2555 中心跪姿剪影与雪原星爆碎裂，2605–2650 多层青蓝闪电裂纹网与深冰透光向外扩散 |
| 低仰起身与背景巨冰破地 (`Cam_E040_HeroRiseSpire`) | 2660–2805 | 2675 风暴天空底边王冠探头，2735 左侧三分之一英雄起身定姿，2745–2805 右侧巨冰尖峰、透蓝冰板与冰雾喷涌 |

**后续合成提示**  
两个序列均按 24 fps 的全片时间码制作。第一幕 `LS_Act1_FrozenThrone_Grade` 的出点是第 864 帧，第二幕 `LS_Act2A_NorthrendMarch` 的入点是第 768 帧。第 768 至 863 帧（00:32–00:36）重叠 96 帧。此次保留两段原有区间。总剪时按全片时间码对齐，避免将这 4 秒重复拼入。

---

## 3. 第二幕共享源资产

- `exports/LichKing_Standing_UE5_Rigged.fbx`：6.7 万面、26 根 UE5 骨骼、刚体甲片 100% 权重锁定的站姿巫妖王
- `exports/Frostmourne_UE5_100k.fbx`：10.4 万面独立霜之哀伤（原点锁定在剑柄握持中心）
- `exports/LichKing_Cape_Cloth.fbx`：Chaos Cloth 专用四边面破损披风
- `exports/textures/`：配套 6 张 2K PBR 贴图

---

## 4. 辛达苟萨出冰和翼爪近景 · 2026-12-16

[打开本地逐帧对比](renders/Act3_Breach_Detail.html)　·　[关卡、源文件和回退说明](world/Saved/Act3Edit/Rime/README.md)

| 段落 | UE 关卡及序列 | 主帧目录 | 重点帧 |
| --- | --- | --- | --- |
| 2E 尾镜 2660–2805 | `L_Act2E_IceShatter` / `LS_Act2E_IceShatter` | `world/Saved/MovieRenders/Act2E/` | [2795 起身后的龙影](renders/Act2E_Preview/Act2E_SpireErupt_2795.png)、[2803 眼窝与下颌](renders/Act2E_Preview/Act2E_Rime_Sindragosa_2803.png) |
| 第三幕 2806–2879 | `L_Act3_Breach` / `LS_Act3_Breach` | `world/Saved/MovieRenders/Act3_Breach/` | [2836 碎冰](renders/Act3_Breach_Preview/Act3_Breach_V7_Burst_2836.png)、[2854 翼爪](renders/Act3_Breach_Preview/Act3_Breach_V7_WingClaw_2854.png)、[2874 近景](renders/Act3_Breach_Preview/Act3_Breach_V7_Clench_2874.png) |

两段沿用全片 24 fps 帧号。补齐 2806、2807，终点仍为 2879。主帧 1920 × 816，独立检查帧 2538 × 1080。新资源集中在 `/Game/WotLK/Act2E/Rime` 和 `/Game/WotLK/Act3/Rime`。2E 尾镜已加入完整骨骼龙，取代早版单独冰壁的背景。第三幕沿用原绑定名，翼爪引用 `SKM_Act3_ColossalWing_Rime`。

