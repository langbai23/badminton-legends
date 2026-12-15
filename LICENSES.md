# 资源授权

`assets/character.glb` 由 `scripts/build-character.mjs` 生成，来源：

- **MakeHuman / MPFB2**（2026-10 起的身体）：`scripts/mpfb-body.py` 在 Blender 里用 MPFB 扩展（代码 GPL-3，只在 Blender 里用，不进包）
  生成男性身体（三种体型）和 game_engine 骨骼，资源来自 MakeHuman 社区的资源包，全部 CC0 1.0（每个包里 packs/*.json 逐项写着 CC0；
  MakeHuman 的授权说明：基础网格、变形目标、皮肤等核心资源 CC0，导出的模型 CC0）。2026-10 从官方服务器
  files2.makehumancommunity.org/asset_packs/ 下载（不用账号）：
  - makehuman_system_assets（makehuman_system_assets_cc0.zip）：身体基础网格和体型变形目标、眼睛（low-poly）、
    眉毛（eyebrow009，按透明度裁成实体网格，游戏里不用贴图）、运动鞋（shoes05，减面）
  - shirts01（shirts01_cc0.zip）：Polo 衫 namuhekam_male_polo_shirt（作者 namuhekam）
  - pants01（pants01_cc0.zip）：长裤 toigo_wool_pants（作者 MargaretToigo），在大腿中段截成短裤
  三个压缩包里只有 obj / mhclo / mhmat / png / thumb 和一个 json，没有可执行文件或脚本。
  - 建模轮（2026-10-25）多用了同一个 makehuman_system_assets 包里的（packs/makehuman_system_assets.json 逐项写着 CC0，没有新下载）：
    发型 short01 / short02 / short04（网格和带透明度的贴图，贴图缩成灰度 + 透明度的图集，以 WebP 放进 character.glb）、
    眉毛 eyebrow001 / 005 / 009 / 010（同上，进同一张图集）、眼睛 high-poly（网格；brown_eye 贴图只用来烘顶点色，不进包）、
    牙齿 teeth_base（减面）、皮肤 young_asian_male 的贴图（只用来烘头部顶点色的深浅和嘴唇的红，不进包）；
    MPFB 扩展自带的 MakeHuman 变形目标（脸部修改器、人种、表情单元 expression units，和上面的体型目标一样是 MakeHuman 的 CC0 目标）。
    长相数值（data/likeness.json）是看公开照片和报道写的修改器数值，模型和包里没有任何照片。
  - 按照片量脸（2026-11-19，`tools/face/`，记录在 `review/faces-2026-11-19/`）：12 位球星的脸部修改器数值改成按照片量出来的比例拟合的。
    **照片只当参考量比例、对照着看，不入库、不进包**（只在主仓库 `.cache/face-ref-2026-11-19/`）；游戏里仍然只有 MakeHuman 的 CC0 网格和变形目标，
    没有任何照片或照片生成的贴图。用到的照片都是自由授权的（Wikimedia Commons 上的 CC BY / CC BY-SA / 公有领域图片，
    和 `data/avatars.json` 已经登记的那类 YouTube 采访视频：频道 Jurnal Bulutangkis 自己拍、标了 CC BY 的），逐张的文件名、作者、授权在
    `review/faces-2026-11-19/sources.md`，清单在 `tools/face/refs.json`。胡茬（likeness 的 `stubble`）是把皮肤的顶点色压暗，没有贴图。
    模型多导出了全部脸部修改器的变形目标（以前只导出用到的），同一个 MakeHuman 的 CC0 目标。
  - 脸第二轮（2026-11-20，记录在 `review/faces2-2026-11-20/`）：`assets/character.glb` 的发型网格多了两种发型和睫毛，图集从 1024 见方变成 2048 × 1024。
    - **short03**（发型）、**eyelashes01**（睫毛）：都在已经下载过的 makehuman_system_assets 包里（文件头写着 2020 年 9 月以 CC0 放出，作者 MakeHuman 团队），没有新下载。
    - **culturalibre_hair_05**（发型，游戏里叫 hair_05）：MakeHuman 社区的资源包 **hair01**（`hair01_cc0.zip`，227 MB，2026-11-20 从官方服务器
      `https://files2.makehumancommunity.org/asset_packs/hair01/hair01_cc0.zip` 下载，不用账号；资源包页 `static.makehumancommunity.org/assets/assetpacks/hair01.html`）。
      这一个发型的 `.mhclo` 文件头写明 `license CC-0`、`author culturalibre`、`Original by swift502`；只用了它的网格（贴图是一小块纯色，不进包）。CC0 不要求署名，这里照样写上出处。
      同一个包里的 culturalibre_hair_02 文件头写的是 AGPL3，和包名的 cc0 对不上，**没有用**；包里其余发型（多是女式长发）也没有用。
      资源包解压在主仓库 `.cache/character/mpfb/hair01_pack/`（不入库），用到的那一个目录另拷到 `.cache/character/mpfb/data/hair/culturalibre_hair_05/`。
    - 这一轮多做的 7 位球星的脸同样只拿自由授权的照片量比例（来源并进 `review/faces-2026-11-19/sources.md` 和 `tools/face/refs.json`），照片不入库、不进包。
    **量脸用的工具（只在开发机上用，不进包）**：[MediaPipe](https://github.com/google/mediapipe) 1.2.3（Google，Apache 2.0，从 PyPI 装在独立的虚拟环境
    `.cache/face-venv` 里；依赖 numpy、opencv-contrib-python、matplotlib、absl-py、flatbuffers、sounddevice，另装 pillow、scipy、aiohttp）和它的两个模型
    `face_landmarker.task`、`selfie_multiclass_256x256.tflite`（Apache 2.0，从 Google 的 mediapipe-models 存储桶下载到 `.cache/face-models/`）；
    视频取帧用本机的 yt-dlp（Unlicense）和 ffmpeg。
- Quaternius **Universal Base Characters**（2026-10 MakeHuman 身体之前用的身体，`CHARACTER_BODY=ubc` 还能生成）（Standard 免费版）：人体模型（Superhero_Male_FullBody，只用身体网格和骨骼，
  不用贴图、眼睛和头发网格）。授权 CC0 1.0（包里的 License_Standard.txt：「CC0 1.0 Universal (CC0 1.0) Public Domain
  Dedication」；页面上写「Free to use in personal, educational and commercial projects」）。2026-10 从 Quaternius 自己的
  itch.io 页面 https://quaternius.itch.io/universal-base-characters 按「Name your own price」0 元下载（不用账号），
  下载的压缩包里只有 glTF / FBX / bin 模型、PNG 贴图和两个说明 txt，没有可执行文件或脚本。
- Quaternius **Universal Animation Library**（UAL1、UAL2，Standard 版）：大部分动作（2026-10 以前也用它的木偶人体模型）。
  授权 CC0 1.0。下载自 GitHub 镜像 NafisRayan/Animate-Rigged-Humanoid-No-Blender（附 Quaternius 的 License.txt）。
- **Mesh2Motion** 动作包（human-addon-animations.glb）：侧滑步、后退步、闪躲（用作蹬跨）、格斗准备姿势、三点着地、握拳庆祝、跪地喘气。
  美术资源授权 CC0，见 scottpetrovic/mesh2motion-app。

`data/shuttleset-ms-stats.json` 是从 ShuttleSet（Wang et al., KDD 2023，wywyWang/CoachAI-Projects）男单比赛逐拍数据统计出来的汇总数字（回球转移比例、各类击球的结束率），只含统计结果，不含原始数据。

`data/shot-targets.json` 是从 ShuttleSet 和 ShuttleSet22（Wang et al., KDD 2023 / IJCAI 2023 Workshop，wywyWang/CoachAI-Projects，MIT 授权；论文 CC BY 4.0）男单 60 场逐拍数据统计出来的指标：14 位球员的 34 项选球、落点指标和两种变化度，加上失误统计（以失误结束的回合、失误那一拍的击球高度、每种球的失误率）。只含统计结果，不含原始数据；`scripts/shot-fingerprint.ts` 拿模拟的同口径数字对照。

`data/pattern-real.json` 是同一批 ShuttleSet / ShuttleSet22 男单 60 场逐拍数据（出处、授权同上），由 `scripts/pattern-real.ts` 换成游戏的比赛记录格式、用游戏的球路识别器（`src/sim/patterns.ts`）认出每一分的套路后统计的份额（每种套路占本人得分的比例）。只含统计结果，不含原始数据。

`data/continuity.json` 的 `olympics2012` 是从伦敦 2012 奥运羽毛球逐拍标注（Badminton Olympic Dataset，https://cvit.iiit.ac.in/research/projects/cvit-projects/badminton-analytics ）里两场男单半决赛（林丹对李炫一、李宗伟对谌龙）统计出来的几个数字（杀球占比、杀后下一拍还杀、接杀后转杀、前四拍有杀、杀到下一拍的时间），用来对照林丹、李宗伟「衔接」的先验。引用：Anurag Ghosh, Suriya Singh, C. V. Jawahar. *Towards Structured Analysis of Broadcast Badminton Videos.* WACV 2018。项目页没有写授权条款，只要求引用论文；仓库里只有统计数字，原始 .eaf 标注不入库。

动捕标注用的逐拍检测（2026-12-07 接进管线，`scripts/mocap-video/ken0u/`）：从比赛转播里认每一拍的时刻、谁打的、球种、发球长短、正反手，用的是 Ken0u/badminton-match-analyzer 训练的单打 events 模型 `events.pt` 和 `events_singles_ensemble_v1.ts`（badminton-match-analyzer contributors，https://github.com/Ken0u/badminton-match-analyzer ，权重下载自 https://huggingface.co/dootz/badminton-match-analyzer-models ，授权 CC BY 4.0，https://creativecommons.org/licenses/by/4.0/ ；训练数据 AI CUP 2023 羽毛球数据集 CC BY 4.0 和 ShuttleSet MIT；模型卡请使用者引用原始数据集：ShuttleSet 是 Wang et al., "ShuttleSet: A Human-Annotated Stroke-Level Singles Dataset for Badminton Tactical Analysis", KDD 2023，AI CUP 2023 数据集该引哪篇照模型卡 https://huggingface.co/dootz/badminton-match-analyzer-models#licenses-and-data ，待确认）。我们没有改模型，只把它的输出换成游戏的 11 类球种（点杀并在杀里）。**现在只进动捕标注**（`.cache/ken0u/contacts/`、track_match 拟合结果里的 `game_class` 等字段，都在本机缓存、不入库），**不进发布包**：游戏里没有它的权重、代码，也还没有用它算出来的打法数字。以后用这些逐拍数据算出的统计（比如林丹、李宗伟的选球和打法参数）写进 `data/` 进游戏时，这一条就是那份数据的署名，届时在对应的数据文件说明里注明「逐拍检测：Ken0u events 模型，CC BY 4.0」；单文件发布包本身不带这份文件，那时还要在游戏里的素材授权说明（选人页底部那一类地方）加一条链接到这里。只发布统计数字算不算用了 CC BY 授权的材料、要不要署名，要看发布的具体内容，待确认，按署名处理更稳。同一套处理里人和姿态用的 Ultralytics YOLO11s-pose 权重（AGPL-3.0）、羽毛球位置用的 TrackNetV3 权重（MIT）只在本机当工具跑，不分发；它的回合胜负模型（`rally_outcome_sequence_v3.json`，CC BY-NC-SA 4.0）不用：`queue.ps1` 默认给它一个不含这个文件的权重目录，回合胜负只剩规则，导出也不带胜负列（2026-12-07 之前试跑处理的比赛那一步用过这个模型，结果同样没导出）。

## 观众模型（`assets/crowd/crowd.glb`，2026-11-19）

`scripts/crowd/build-crowd.py` 在后台 Blender 5.3 里用 MPFB 扩展（代码 GPL-3，只在 Blender 里用，不进包）生成：5 种观众 × 3 档面数，
每个网格带坐着、半蹲、站起来欢呼三个姿势，没有贴图、没有骨骼。用到的都是上面「角色模型」一节那三个 MakeHuman 社区资源包里的东西，
没有新下载；2026-11-19 逐项核对过包里的清单（`packs/*.json`），每一项的 license 都是 CC0：

- makehuman_system_assets（作者 makehuman_system）：身体基础网格和宏参数变形目标（性别、年龄、胖瘦、身高、人种）、game_engine 骨骼（只用来摆姿势，不导出）、
  套装 male_casualsuit02 / male_casualsuit05 / male_casualsuit06 / female_casualsuit01、鞋 shoes02 / 03 / 04 / 05 / 06、
  发型 short02 / short03 / short04 / long01 / bob01、眼睛 low-poly、眉毛 eyebrow009；
- shirts01：毛衣 toigo_fisherman_sweater（作者 MargaretToigo）；
- pants01：长裤 toigo_wool_pants（作者 MargaretToigo）。

衣服、鞋、头发的网格只用来定外形（身体的顶点沿法线贴到它们的最外一层，再减面），它们的贴图没有用、不进包；模型上的颜色是游戏里按部位给的。
姿势是脚本里按看台的尺寸算的；参考的转播画面（主仓库 `.cache/crowd-ref-2026-11-19/`）只用来看观众怎么坐、怎么站，不入库、不进包。

## 裁判模型（`assets/crowd/officials.glb`，2026-11-19）

`scripts/crowd/build-officials.py`（用 `build-crowd.py` 里同一套函数）在后台 Blender 5.3 里用 MPFB 扩展（代码 GPL-3，只在 Blender 里用，不进包）生成：
主裁判 + 三种司线员 × 2 档面数，一个坐姿，没有贴图、没有骨骼。用到的都是上面「角色模型」一节的 makehuman_system_assets 资源包里的东西，没有新下载；
2026-11-19 逐项核对过包里的清单（`packs/makehuman_system_assets.json`），每一项的 license 都是 CC0、作者 makehuman_system：

- 身体基础网格和宏参数变形目标（性别、年龄、胖瘦、身高、人种）、game_engine 骨骼（只用来摆姿势，不导出）；
- 套装 male_elegantsuit01（主裁判的西装、衬衫、领带）、male_casualsuit03（司线员的长袖有领衬衫和长裤，男女都穿）、male_casualsuit05（夹克）、鞋 shoes01；
- 发型 short02 / short04 / ponytail01、眼睛 low-poly、眉毛 eyebrow009。

衣服、鞋、头发的网格只用来定外形（和观众一样）。male_elegantsuit01 的贴图（`male_elegantsuit01_diffuse.png`，同一个资源包，CC0）只在生成时读亮度，
用来分出白衬衫的领口和袖口，贴图本身不进包；模型上的颜色是游戏里按部位给的（宝蓝上衣、黑长裤；主裁判深蓝西装、白衬衫）。
椅子（司线员的椅子、主裁判的高椅、场地号牌子）是 `src/render/officials.ts` 里程序生成的。
姿势和制服颜色参考的转播画面（主仓库 `.cache/officials-ref-2026-11-19/`，丹麦公开赛 2015、伦敦 2012、全英 2024 各一帧的裁剪）只用来看裁判怎么坐、穿什么，不入库、不进包。

## 道具：Tripo 生成的椅子和场边小件（`assets/props/`，2026-11-22，默认开）

主裁判高椅、司线员椅子、球员装备筐、球筒箱、毛巾箱，AI 生成：Tripo3D API（tripo3d.ai，David 的付费 API 账号，H3.1 文生 3D），任务号和处理命令在 `assets/props/README.md`。
输入只有文字提示词，没有用别人的图片或模型。Tripo 的说法是付费用户的生成结果归用户、可以商用；API 生成结果的商用条款原文（https://www.tripo3d.ai/terms）2026-11-22 打不开，待确认，公开版用之前再核一次。

## 球员全身（Tripo，`assets/chars/`，2026-11-22 起）

按版本由 Tripo（tripo3d.ai，David 的会员账号）从照片生成，再贴到游戏骨架上（`assets/chars/README.md`）。贴图是从下面的照片生成的，按照片的许可证标注：

- lin-dan-12（2012 伦敦奥运会。身体：Tripo 图片工具（GPT Image 2.5）按下面三张照片合成 T 字全身图再生成 3D；头：OpenAI 图像生成（经 Codex，David 的 ChatGPT 账号）按从下面照片裁出的脸部特写合成正面头肩照，再由 Tripo 生成 3D；有改动）：
  - Ian Patterson，「Lin Dan 9019.jpg」「Lin Dan 9020.jpg」「Lin Dan 9021.jpg」「Lin Dan 9023.jpg」「Lin Dan 9055.jpg」「Lin Dan 9056.jpg」，2012 年 8 月 1 日，CC BY 2.0，https://commons.wikimedia.org/wiki/Category:Lin_Dan
  - Antony Stanley，「Point Won (7758865282).jpg」，2012 年 8 月 5 日，CC BY-SA 2.0，https://commons.wikimedia.org/wiki/File:Point_Won_(7758865282).jpg
  - 因为用了 CC BY-SA 的照片，`assets/chars/lin-dan-12-*.glb` 的贴图按 CC BY-SA 2.0 发布（署名同上）。
- lin-dan-08（第一巅峰 2006–09 共用，北京奥运球衣。身体、头都是 OpenAI 图像生成（经 Codex，David 的 ChatGPT 账号）按从下面照片裁出的脸部特写合成 T 字全身图、正面头肩照，再由 Tripo 生成 3D；有改动）：
  - Tksteven，「Lin Dan.jpg」，2008 年 8 月 30 日，CC BY-SA 2.5，https://commons.wikimedia.org/wiki/File:Lin_Dan.jpg
  - Joey-Joaa（Flickr），2009 年，CC BY 2.0，https://www.flickr.com/photos/46828882@N02/4301166648
  - Nardisoero，「Lin Dan (CHN).jpg」，2010 年 8 月 25 日，CC BY-SA 4.0，https://commons.wikimedia.org/wiki/File:Lin_Dan_(CHN).jpg
  - 只当参考、不进贴图：世界羽联网站 2008 北京奥运会照片（没有授权，看球衣样式和侧脸；David 2026-11-23 定：没有免费照片的时期，新闻照片只给 Codex 当参考）。球衣上没有品牌标志。
  - 因为用了 CC BY-SA 的照片，`assets/chars/lin-dan-08-*.glb` 的贴图按 CC BY-SA 4.0 发布（署名同上）。
- lin-dan-06、lin-dan-09（第一巅峰，头和 lin-dan-08 同一个；身体按当年比赛球衣另外生成，做法同上）：脸部特写同 lin-dan-08 的三张免费照片；看球衣用的当年比赛照片（Flickr 2006 马尼拉表演赛 CC BY-NC-ND、Flickr 2009 海得拉巴世锦赛 版权保留）只当参考、不进贴图。贴图按 CC BY-SA 4.0 发布（署名同 lin-dan-08）。
- lin-dan-13、lin-dan-14（第二巅峰，头和 lin-dan-12 同一个；身体按当年比赛球衣另外生成）：脸部特写同 lin-dan-12 的照片；看球衣用的当年比赛照片（Badzine 2013 广州世锦赛、AFP 2014 仁川亚运会，都没有授权）只当参考、不进贴图。贴图按 CC BY-SA 2.0 发布（署名同 lin-dan-12）。
- lin-dan-15 到 lin-dan-18（后期，共用一个头，身体按当年比赛球衣另外生成；OpenAI 图像生成（经 Codex）合成头肩照和 T 字全身图，再由 Tripo 生成 3D）：
  - Idontknowwhatisit，「Lin Dan photp.jpg」，2017 年 8 月 24 日（格拉斯哥世锦赛），CC BY-SA 4.0，https://commons.wikimedia.org/wiki/File:Lin_Dan_photp.jpg （脸部特写）
  - Griff88，「TOTAL BWF World Champs 2015 Day 2 Lin Dan.jpg」，2015 年 8 月 11 日，CC BY-SA 4.0，https://commons.wikimedia.org/wiki/File:TOTAL_BWF_World_Champs_2015_Day_2_Lin_Dan.jpg （2015 球衣）
  - 只当参考、不进贴图：Flickr 2016 德国公开赛（版权保留）、世界羽联 2017 马来西亚公开赛、CGTN 2017 世锦赛、国际奥委会 2016 里约、CGTN 2018 全英赛（看脸型和球衣）。
  - 贴图按 CC BY-SA 4.0 发布（署名同上）。

- lcw-12（李宗伟，2012 伦敦奥运会决赛球衣。头、身体都是 OpenAI 图像生成（经 Codex）按下面照片裁出的脸部特写和决赛照片合成头肩照、T 字全身图，再由 Tripo 生成 3D；有改动）：
  - Ian Patterson，「Lee Chong Wei.jpg」「Lee Chong Wei2012.jpg」，2012 年 8 月 3 日，CC BY 2.0，https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei.jpg 、https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei2012.jpg
  - Antony Stanley，「Lee Chong Wei in the 2012 Summer Olympics (3to4 portrait).jpg」「Missed! (7758857690).jpg」「Final Game (7758843574).jpg」「Plenty Of Air (7758869078).jpg」，2012 年 8 月 5 日，CC BY-SA 2.0，https://commons.wikimedia.org/wiki/File:Final_Game_(7758843574).jpg 等
  - Pierre-Yves Beaudouin，「Yonex IFB 2013 - Eightfinal - Lee Chong Wei — Ajay Jayaram 06/07.jpg」，2013 年 10 月 24 日，CC BY-SA 4.0
  - 贴图按 CC BY-SA 4.0 发布（署名同上）。
- 第一批球星（2026-11-23；头、身体都是 OpenAI 图像生成（经 Codex）按从下面照片裁出的脸部特写和比赛照片合成头肩照、T 字全身图，再由 Tripo 生成 3D；有改动）。标「只当参考」的是新闻照片，只给 Codex 看长相或球衣，不进贴图，也不随游戏发布：
  - chen-long-12（谌龙，伦敦奥运半决赛）：Ian Patterson，「Chen Long in Olympics Games 2012.jpg」「Chen Long2012.jpg」及 Flickr 7706500722，2012 年 8 月 3 日，CC BY 2.0，https://commons.wikimedia.org/wiki/File:Chen_Long2012.jpg 、https://www.flickr.com/photos/ianpatterson99/7706500722
  - momota-19（桃田贤斗，巴塞尔世锦赛决赛）：Nardisoero，「Kento Momota (JPN).jpg」，2019 年 3 月 3 日，CC BY-SA 4.0，https://commons.wikimedia.org/wiki/File:Kento_Momota_(JPN).jpg ；Jurnal Bulutangkis，2018 印尼公开赛冠军发布会视频截图，CC BY 3.0（YouTube 的 CC 署名许可），https://www.youtube.com/watch?v=YnijEOUP_XE 。只当参考：BWF 世锦赛新闻照片（Finals_Momota2.jpg）
  - taufik-10（陶菲克，2010 巴黎世锦赛决赛）：Tsutomu Takasu，「Flickr - tpower1978 - Yonex Open.jpg」，2009 年 9 月 26 日，CC BY 2.0，https://commons.wikimedia.org/wiki/File:Flickr_-_tpower1978_-_Yonex_Open.jpg ；Mayeres，「Badminton-taufik hidayat.jpg」，2009 年 3 月 13 日，CC BY-SA 3.0，https://commons.wikimedia.org/wiki/File:Badminton-taufik_hidayat.jpg 。只当参考：Flickr 上 yonex.com、Robert Halim 的照片（保留所有权利）
  - axelsen-22（安赛龙，东京世锦赛决赛）：Jurnal Bulutangkis，2022 印尼公开赛半决赛采访视频截图，CC BY 3.0（YouTube 的 CC 署名许可），https://www.youtube.com/watch?v=vaCWxvRtg2U 。只当参考：AFP（经 The Star）、Badminton Photo（经 The Vibes）的世锦赛新闻照片（只用来看球衣和长相）
  - shi-yuqi-24（石宇奇）、kunlavut-23（昆拉武特）、antonsen-24（安东森）（2026-11-27。头、身体都是 OpenAI 图像生成（经 Codex，David 的 ChatGPT 账号）按下面视频截图裁出的脸部特写合成头肩照、纯白球衣 A 字全身图，再由 Tripo 生成 3D；球衣颜色在游戏里按年份画上去，没有用比赛照片；有改动）：
    - 石宇奇：Jurnal Bulutangkis，2024 印尼公开赛首轮采访视频截图，CC BY 3.0（YouTube 的 CC 署名许可），https://www.youtube.com/watch?v=zndgB0mREMo
    - 昆拉武特：Jurnal Bulutangkis，2024 印尼大师赛采访视频截图，CC BY 3.0，https://www.youtube.com/watch?v=le9sdvNvDxk
    - 安东森：Jurnal Bulutangkis，2024 印尼大师赛、2024 印尼公开赛采访视频截图，CC BY 3.0，https://www.youtube.com/watch?v=J6HWNDPb2wE 、https://www.youtube.com/watch?v=R8phxBWsN1o
  - 用了 CC BY-SA 照片的（momota-19、taufik-10）贴图按 CC BY-SA 4.0 发布，其余（含石宇奇、昆拉武特、安东森）按 CC BY 4.0；署名同上。

David 2026-11-22 定：公开版也用照片生成的贴图（以前 `tools/face/README.md` 定的「游戏里没有照片生成的贴图」作废）。

## 画质用的贴图和环境（2026-10-18）

场地胶垫颗粒和法线、地板光斑、球网、广告板、记分牌、观众、司线员、裁判椅、环境贴图（球馆内景，`src/render/envmap.ts`）全部是代码里程序生成的，没有下载、没有新增素材文件，没有新的授权要求。广告板上的赞助商名字（VELOCITY、AIRSTRIKE、FEATHERLITE、ARENA CITY、SMASH+）都是虚构的。检查过 MPFB 资源包（makehuman_system_assets、shirts01、pants01，上面「角色模型」一节列的同一批，CC0）里的 Polo 衫织物贴图（`Polo_Base_Color.png`、`Polo_Normal_OpenGL.png`、`Polo_Roughness.png`，CC0）：角色模型没有 UV，用不上，所以没有打进包。

## 音效（`assets/audio/`）

全部来自 Freesound，用的是网站上公开的 HQ 试听版（128 kbps mp3），由 `scripts/audio/prepare-sfx.mjs` 裁剪、转单声道、归一音量。除特别注明外授权都是 **CC0 1.0**，不需要署名，这里记下来方便查源头。

| 文件 | 用途 | 来源 |
|---|---|---|
| `hit-bright` | 杀球、扑球 | [Badminton.wav](https://freesound.org/people/PerMagnusLindborg/sounds/324244/) · PerMagnusLindborg |
| `hit-dry-1…6` | 主击球（暗的给吊球、网前，亮的给杀球、平抽） | [01_Badminton-6.wav](https://freesound.org/people/16HPanskaResatko_Matej/sounds/497962/) · 16HPanskaResatko_Matej |
| `hit-hall` | 高远球 | [Badminton hit.WAV](https://freesound.org/people/14FPanskaBubik_Lukas/sounds/418533/) · 14FPanskaBubik_Lukas |
| `hit-room-1…4` | 重球叠加的球馆混响层 | [Badminton.wav](https://freesound.org/people/13FPanska_Marval_Lukas/sounds/379325/) · 13FPanska_Marval_Lukas |
| `swish` | 杀球挥拍破风 | [SWSH_Badminton Racquet_Recording_03](https://freesound.org/people/JW_Audio/sounds/838769/) · JW_Audio |
| `squeak-1…4` | 急停、跨步的鞋声 | [sneaker squeak rubber.wav](https://freesound.org/people/shakaharu/sounds/88502/) · shakaharu |
| `squeak-5…8` | 急停、跨步的鞋声 | [30 Sneaker Squeaks.wav](https://freesound.org/people/adegenerate/sounds/71224/) · adegenerate |
| `scuff-1…5` | 启动蹬地 | [sneaker_skid.wav](https://freesound.org/people/shakaharu/sounds/68247/) · shakaharu |
| `crowd-hall` | 观众底噪（循环） | [Sports Hall Ambience, Walla](https://freesound.org/people/Kinoton/sounds/506454/) · Kinoton |
| `crowd-big` | 关键分时加大的人声（循环） | [Large_crowd_medium_distance_stereo.wav](https://freesound.org/people/eguobyte/sounds/360703/) · eguobyte |
| `wow-1…6` | 精彩球时轻声的「哦——啊——」 | [Crowd Ooohs and Ahhhs in Excitement](https://freesound.org/people/noah0189/sounds/264499/) · noah0189 |
| `cheer-big` | 赢下一局、比赛 | [AF Crowd Cheer Natural Ending.wav](https://freesound.org/people/mglennsound/sounds/678541/) · mglennsound |
| `applause` | 礼貌掌声 | [applause-30-people-auditorium.wav](https://freesound.org/people/michaelbesaw/sounds/656691/) · michaelbesaw |
| `ooh` | 惜败球的「哦」 | [small crowd gasp shock surprise](https://freesound.org/people/HowardV/sounds/264376/) · HowardV |
## 转播录音提取的样本（`assets/audio/bx-*.mp3`，2026-10-18）

击球声、鞋声、落地声、观众底噪和观众反应从下面这些比赛转播的音轨里提取（用户 2026-10-18 决定公开版也使用），共 165 个样本，每个都很短：击球和脚下的声音 0.15–0.5 秒，观众底噪循环 4–6 秒，观众反应 2–10 秒。
音轨按每个动捕片段的时间窗口截取，用 Demucs（`htdemucs`，MIT）把解说人声分开后从鼓轨（击球）和其他轨（鞋声）里切出；观众反应和底噪从原音轨里选没有解说的片段（用基频检测排除有人说话的）。
**不含解说和裁判的人声**（解说、裁判报分用 TTS 合成，见下面两节）。转播音频的版权属于转播方（国际奥委会 / 奥林匹克频道、世界羽联 BWF TV），这里没有授权，只是用户决定使用；
想换掉某个样本：从 `assets/audio/` 删掉对应的 `bx-*.mp3`，并在 `src/audio/bank.ts` 里去掉它的元数据（`scripts/audio/extract/gen_bank_ts.py` 重新生成）；缺样本时 `sound.ts` 自动退回老的 CC0 样本和合成音。
每个样本的来源（视频、秒数、类别、球员、测得的特征）逐个登记在 `assets/audio/provenance.json`。

| 视频 | 频道 | 比赛 | 取了多少 |
|---|---|---|---|
| [6OfofcISnLM](https://www.youtube.com/watch?v=6OfofcISnLM) | BWF TV | HSBC BWF World Tour Finals 2024, Anders Antonsen vs Shi Yu Qi, F | hit 12、react 1、sq 3 |
| [IiJEieWxA-Q](https://www.youtube.com/watch?v=IiJEieWxA-Q) | BWF TV | BWF World Championships 2023, Kunlavut Vitidsarn vs Kodai Naraoka, F | crowd 1、hit 10、react 1、sq 2 |
| [w6kzch4Rs_Y](https://www.youtube.com/watch?v=w6kzch4Rs_Y) | BWF TV | BWF World Tour Finals 2018, R2, Shi Yuqi vs Anthony Ginting | hit 9、sq 4 |
| [RyAT_SSqv1k](https://www.youtube.com/watch?v=RyAT_SSqv1k) | BWF TV | Yonex All England Open 2024, Lee Zii Jia vs Lakshya Sen, QF | hit 5、react 1、sq 7 |
| [KxMJI36_wbI](https://www.youtube.com/watch?v=KxMJI36_wbI) | BWF TV | BWF World Tour Finals 2019, Group B, Chou Tien Chen vs Anthony Ginting | hit 11、sq 1 |
| [qqbuSiZnH1o](https://www.youtube.com/watch?v=qqbuSiZnH1o) | Olympic Games | Taufik Hidayat vs. Lin Dan at London 2012 | hit 11、react 1 |
| [ytjD4f_I0sc](https://www.youtube.com/watch?v=ytjD4f_I0sc) | Olympic Games (official) | Lin Dan (CHN) v Lee Chong Wei (MAS) - Men's Badminton Singles Final | London 2012 Olympics | hit 7、react 2、sq 3 |
| [0l_Dua_FXTs](https://www.youtube.com/watch?v=0l_Dua_FXTs) | Olympic Games | Lin Dan Wins Badminton Semi-Final v Lee Hyun Il, London 2012 | hit 10 |
| [4QJF973GKaY](https://www.youtube.com/watch?v=4QJF973GKaY) | BWF TV | Yonex All England Open 2026, Shi Yu Qi vs Lakshya Sen, R32 | hit 4、sq 5 |
| [Hf-n1yfd8II](https://www.youtube.com/watch?v=Hf-n1yfd8II) | Olympic Games (official) | Badminton Semi-Finals: Lee Chong Wei vs Lin Dan - Rio 2016 FULL Replay | Throwback Thursday | hit 5、react 3 |
| [ge3g-GT9j00](https://www.youtube.com/watch?v=ge3g-GT9j00) |  |  | hit 3、sq 5 |
| [IE9aG6S_3GE](https://www.youtube.com/watch?v=IE9aG6S_3GE) | Olympic Games (official) | Badminton Full Men's Singles Final - Beijing 2008 | Throwback Thursday | crowd 3、hit 2、react 1、sq 1 |
| [W_Oi9TemBW0](https://www.youtube.com/watch?v=W_Oi9TemBW0) | BWF TV (official) | VICTOR Denmark Open 2021 | Kento Momota (JPN) [1] vs Viktor Axelsen (DEN) [2] | Finals | hit 3、sq 3 |
| [dfaoXARJN2g](https://www.youtube.com/watch?v=dfaoXARJN2g) | BWF TV | BWF World Championships 2026, Chou Tien Chen vs Kodai Naraoka, SF | hit 5 |
| [yZbR5nKYiDc](https://www.youtube.com/watch?v=yZbR5nKYiDc) |  |  | hit 4 |
| [8AEWxYtOozs](https://www.youtube.com/watch?v=8AEWxYtOozs) | BWF TV (official) | Celcom Axiata Malaysia Open 2017 | Badminton SF M3-MS | Lee Chong Wei vs Wong Wing Ki Vincent | react 1、sq 3 |
| [IgzQFzryp6I](https://www.youtube.com/watch?v=IgzQFzryp6I) | BWF TV (official) | CROWN GROUP Australian Open 2017 | Badminton F M3-MS | Kidambi Srikanth vs Chen Long | hit 3 |
| [jcC1dRVU5KY](https://www.youtube.com/watch?v=jcC1dRVU5KY) | BWF TV (official) | Celcom Axiata Malaysia Open 2017 | Badminton F M3-MS | Lee Chong Wei vs Lin Dan | react 1、sq 2 |
| [QHG0FvAUw7o](https://www.youtube.com/watch?v=QHG0FvAUw7o) | BWF TV (official) | TOTAL BWF World Championships 2017 | Badminton SF M1-MS | Viktor Axelsen vs Chen Long | hit 2 |
| [-pnq5but1xM](https://www.youtube.com/watch?v=-pnq5but1xM) |  |  | hit 1、react 1 |
| [ceJuAyf6Gng](https://www.youtube.com/watch?v=ceJuAyf6Gng) |  |  | hit 1 |
| [pQpYiyFMg2c](https://www.youtube.com/watch?v=pQpYiyFMg2c) | BWF TV (official) | PETRONAS Malaysia Open 2022 | Viktor Axelsen (DEN) [1] vs. Kento Momota (JPN) [2] | F | react 1 |

提取流程和脚本在 `scripts/audio/extract/`（CLAUDE.md「声音系统」一节）。

### 备选免费素材（2026-10-18 已下载到本机 `.cache/audio-redo/fallback/`，**没有打进游戏**）

提取的声音质量够用，所以这批只留作备选（提取不到的类可以从这里补）。署名要求记在这里，真用上时要写进选人页底部的来源列表。

| 声音 | 作者 / 来源 | 授权 |
|---|---|---|
| [13_Badminton-01.wav（499399）](https://freesound.org/people/16GStepankovaS/sounds/499399/) | 16GStepankovaS | CC0 |
| [Badminton: racket shuttlecock（s0537）](https://bigsoundbank.com/badminton-racket-shuttlecock-s0537.html) | BigSoundBank | CC0 |
| [Badminton Serve（849678）](https://freesound.org/people/designerschoice/sounds/849678/) | designerschoice | **CC BY 4.0，要署名** |
| [students playing badminton in gym（629922）](https://freesound.org/people/kyles/sounds/629922/) | kyles | CC0 |
| [BADMINTON SWISH.WAV（651857）](https://freesound.org/people/Blodeson/sounds/651857/) | Blodeson | CC0 |
| [R18-60-Shoes Squeak on Athletic Court（479963）](https://freesound.org/people/craigsmith/sounds/479963/) | craigsmith | CC0 |
| [basketball shoes.wav（190558）](https://freesound.org/people/conradts/sounds/190558/) | conradts | CC0 |
| [Loud Sneaker Shoe Squeak Step（698409）](https://freesound.org/people/NovaSoundTechnology/sounds/698409/) | NovaSoundTechnology | **CC BY 4.0，要署名** |
| [02_Running in sports hall-01.wav（499384）](https://freesound.org/people/16GStepankovaS/sounds/499384/) | 16GStepankovaS | CC0 |
| [jump_land_wood.flac（590128）](https://freesound.org/people/Troutpack/sounds/590128/) | Troutpack | **CC BY 4.0，要署名** |
| [small crowd cheering（264377）](https://freesound.org/people/HowardV/sounds/264377/) | HowardV | CC0 |
| [gasps small crowd.wav（439258）](https://freesound.org/people/dreamstobecome/sounds/439258/) | dreamstobecome | CC0 |
| [CRWDReac Crowd Gasping In Surprise 02（763876）](https://freesound.org/people/ShangusBurger/sounds/763876/) | ShangusBurger | CC0 |
| [Crowd gasp.wav（635110）](https://freesound.org/people/RadioCounseling/sounds/635110/) | RadioCounseling | CC0 |
| [Tennis hit.WAV in sports hall（418547）](https://freesound.org/people/14FPanskaBubik_Lukas/sounds/418547/) | 14FPanskaBubik_Lukas | CC0 |

<!-- b2:start -->
## 转播录音提取的样本 bank 2（`assets/audio/b2-*.mp3`，2026-11-18 从 UE 版搬来）

UE 版 2026-11-09 从世界羽联官方频道 BWF TV 的 21 场整场比赛转播音轨里切的样本，共 243 个：击球 144 个（15 个真实球种、分近端 / 远端球员，0.5 秒）、鞋声和落地 42 个、观众底噪 4 条、观众反应 / 掌声 / 「哦」25 个、球员喊声 28 个（安赛龙、金廷，只取 2021 年 1 月曼谷空场的比赛）。
和上面 `bx-*` 同样的授权情况：转播音频的版权属于世界羽联 BWF TV，这里没有授权，是用户决定公开版也使用（2026-10-18 对 bx-* 的决定，11-18 让 UE 能搬的都搬）。**不含解说和裁判的人声**：解说的居中人声用 Demucs（`htdemucs`，MIT）分开并减掉；喊声是球员本人在球场话筒里的声音。
切样本的管线在 UE 仓库 `Tools/snd2/`（PROTOTYPE.md「音效换成比赛录音」），搬运脚本 `scripts/audio/b2/import-b2.mjs`；每个样本的视频、秒数、类别、球员、测得的特征逐个登记在 `assets/audio/provenance.json`（`b2-*` 条目）。
想换掉某个样本：删掉对应的 `b2-*.mp3` 并从 `src/audio/bank2.ts` 里去掉它（或改 UE 那边的清单后重跑脚本）；整套 bank 2 缺失时 `sound.ts` 自动退回 `bx-*`。

| 视频 | 频道 | 比赛 | 取了多少 |
|---|---|---|---|
| [O669aZhH0LI](https://www.youtube.com/watch?v=O669aZhH0LI) | BWF TV | F / MS / Kento MOMOTA (JPN) [1] vs. CHOU Tien Chen (TPE) [2] / BWF 2019 | crowd 1、foot 5、hit 20、react 3 |
| [HTBf9wFL0mk](https://www.youtube.com/watch?v=HTBf9wFL0mk) | BWF TV | YONEX Thailand Open / Day 5: Anthony Sinisuka Ginting (INA) [5] vs. Viktor Axelsen (DEN) [4] | foot 1、hit 17、land 1、shout 8 |
| [SYyvDrUgClc](https://www.youtube.com/watch?v=SYyvDrUgClc) | BWF TV | F / MS / CHOU Tien Chen (TPE) [4] vs Kento MOMOTA (JPN) [2] / BWF 2018 | hit 19、land 1、react 3 |
| [YP8YlZkrQq8](https://www.youtube.com/watch?v=YP8YlZkrQq8) | BWF TV | TOYOTA Thailand Open / Day 4: Anders Antonsen (DEN) [3] vs. Sameer Verma (IND) | foot 3、hit 14、land 1 |
| [-aOI9_JxoWc](https://www.youtube.com/watch?v=-aOI9_JxoWc) | BWF TV | Group B / MS / CHOU Tien Chen (TPE) vs. CHEN Long (CHN) / BWF 2019 | foot 3、hit 10、ooh 1、react 1 |
| [IuXmsimDOW8](https://www.youtube.com/watch?v=IuXmsimDOW8) | BWF TV | YONEX Thailand Open / Day 6: Ng Ka Long Angus (HKG) [7] vs. Viktor Axelsen (DEN) [4] | foot 3、hit 10、land 1、shout 1 |
| [4rQUHv9oGpI](https://www.youtube.com/watch?v=4rQUHv9oGpI) | BWF TV | TOYOTA Thailand Open / Day 6: Hans-Kristian Solberg VIittinghus (DEN) vs. Viktor Axelsen (DEN) [4] | foot 4、hit 7、land 1、shout 3 |
| [ROAnTfC_8zA](https://www.youtube.com/watch?v=ROAnTfC_8zA) | BWF TV | TOYOTA Thailand Open / Day 4: Hans-Kristian Solberg Vittinghus (DEN) vs. Lee Cheuk Yu (HKG) | foot 3、hit 10、land 1 |
| [j7_cjmJDYNU](https://www.youtube.com/watch?v=j7_cjmJDYNU) | BWF TV | HSBC BWF World Tour Finals / Day 5: Viktor Axelsen (DEN) vs. Anders Antonsen (DEN) | foot 4、hit 6、shout 2 |
| [D27aAZvuRTw](https://www.youtube.com/watch?v=D27aAZvuRTw) | BWF TV | TOYOTA Thailand Open / Day 5: Hans-Kristian Solberg Vittinghus (DEN) vs. Anders Antonsen (DEN) [3] | foot 4、hit 7、land 1 |
| [OzRtd3D0hEo](https://www.youtube.com/watch?v=OzRtd3D0hEo) | BWF TV | TOYOTA Thailand Open / Day 4: Liew Daren (MAS) vs. Viktor Axelsen (DEN) [4] | foot 2、hit 7、shout 3 |
| [RRI_k2KZgOM](https://www.youtube.com/watch?v=RRI_k2KZgOM) | BWF TV | YONEX Thailand Open / Day 4: Viktor Axelsen (DEN) [4] vs. Jonatan Christie (INA) [6] | foot 2、hit 7、land 1、shout 2 |
| [YmW83aQFADg](https://www.youtube.com/watch?v=YmW83aQFADg) | BWF TV | QF / MS / Viktor AXELSEN (DEN) [5] vs. CHEN Long (CHN) [4] / BWF 2020 | hit 10、react 2 |
| [NlDrJyQUTSI](https://www.youtube.com/watch?v=NlDrJyQUTSI) | BWF TV | YONEX Thailand Open / Day 4: Rasmus Gemke (DEN) vs. Anthony Sinisuka Ginting (INA) [5] | shout 9 |
| [a64pWiUtgJQ](https://www.youtube.com/watch?v=a64pWiUtgJQ) | BWF TV | L. Dan v Lee C.W./MS-F/ Wang Lao Ji BWF World Champ.2013 | crowd 1、ooh 1、react 3 |
| [eugfCRwSBJo](https://www.youtube.com/watch?v=eugfCRwSBJo) | BWF TV | F / MS / Kento MOMOTA (JPN) [1] vs. CHOU Tien Chen (TPE) [2] / BWF 2019 | ooh 1、react 3 |
| [8lHAsyRhYYQ](https://www.youtube.com/watch?v=8lHAsyRhYYQ) | BWF TV | QF / MS / SHI Yu Qi (CHN) [7] vs. Viktor AXELSEN (DEN) [2] / BWF 2020 | crowd 1、react 1 |
| [NVluiq7hLg8](https://www.youtube.com/watch?v=NVluiq7hLg8) | BWF TV | MS / LIN Dan (CHN) [6] vs LEE Chong Wei (MAS) [2] / BWF 2018 | crowd 1、ooh 1 |
| [5W6txLGZ1Rs](https://www.youtube.com/watch?v=5W6txLGZ1Rs) | BWF TV | QF / MS / Jonatan CHRISTIE (INA) [6] vs. Anders ANTONSEN (DEN) [4] / BWF 2020 | react 2 |
| [boQC4J4E1ZQ](https://www.youtube.com/watch?v=boQC4J4E1ZQ) | BWF TV | F / MS / Kento MOMOTA (JPN) [1] vs. Viktor AXELSEN (DEN) [5] / BWF 2020 | react 2 |
| [yu9oyMXRGHY](https://www.youtube.com/watch?v=yu9oyMXRGHY) | BWF TV | F / MS / Anthony Sinisuka GINTING (INA) [7] vs. Anders ANTONSEN (DEN) [4] / BWF 2020 | react 1 |
<!-- b2:end -->

## 裁判报分（`assets/umpire/`）

用 [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)（模型授权 Apache 2.0）通过 [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx)（MIT）离线生成的英式男声（bm_george）词块，生成脚本 `scripts/audio/gen-umpire.py`。合成语音，不是真人录音。

## 中文解说（`assets/commentary/`）

2026-10-18 起用 [Qwen3-TTS-12Hz-1.7B-VoiceDesign](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign)（Qwen / 阿里，代码和权重都是 Apache 2.0，HF 页面和 [GitHub](https://github.com/QwenLM/Qwen3-TTS) 都写明；Apache 2.0 没有限制生成音频的使用）离线生成的词块：用文字描述声音（「年轻男性体育解说员，嗓音明亮有力……」，激动和平稳两条描述，见 `scripts/audio/gen-commentary-qwen.py`），没有用任何真人的参考录音，不克隆任何人的声音。词块表在 `src/sim/say.ts`，处理脚本 `scripts/audio/prepare-commentary.mjs`。合成语音，不是真人录音。
David 听了 20 句试听（Kokoro 拼接、Qwen3 男中音、Qwen3 明亮男声）后选了明亮男声。

此前（2026-10-18 之前）用的是 [Kokoro-82M-v1.1-zh](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh)（Apache 2.0）男声 zm_096（`scripts/audio/gen-commentary.py`），选型对比（MeloTTS-Chinese 只有一个女声、音高起伏约 1.2 个半音、Whisper 识别有约两成的字听错；Kokoro v1.1-zh 的 45 个男声起伏在 2.3–6.1 之间）见 git 历史。裁判报分仍然是 Kokoro 的英式男声（上一节）。

## 背景音乐（`assets/music/`，2026-12-14）

选人页、结果页、精彩集锦 / 瞬间回看放（比赛进行中不放；`?bgm=0` 关）。文件不嵌进网页，和网页一起发布在旁边的 `assets/music/`，按需下载。三首都是 Kevin MacLeod（[incompetech.com](https://incompetech.com/)），许可 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（[法律全文](https://creativecommons.org/licenses/by/4.0/legalcode.en)，作者说明见 [Incompetech FAQ](https://incompetech.com/music/royalty-free/faq.html)），要署名，允许改编（截取、调音量）和商用、嵌进游戏再分发。文件是作者网站的原 mp3 截取段，响度归一以后重新编码（`scripts/audio/music/prepare-music.mjs`），每个文件的截取段落、原文件地址在 `assets/music/provenance.json`。

署名（游戏内「音乐」署名和这里同文）：

- 选人页 `select.mp3`：Nonstop — Kevin MacLeod (incompetech.com)，Licensed under Creative Commons: By Attribution 4.0 License，http://creativecommons.org/licenses/by/4.0/ 。截取前 90 秒。
- 结果页 `result.mp3`：Heroic Age — Kevin MacLeod (incompetech.com)，Licensed under Creative Commons: By Attribution 4.0 License，http://creativecommons.org/licenses/by/4.0/ 。整首。
- 精彩集锦 `reel.mp3`：Newer Wave — Kevin MacLeod (incompetech.com)，Licensed under Creative Commons: By Attribution 4.0 License，http://creativecommons.org/licenses/by/4.0/ 。截取前 120 秒。

宣发视频（GameStudio `projects/badminton/宣发/2026-12-14/v3/`）用的是 Movement Proposition — Kevin MacLeod (incompetech.com)，同一许可，没有打进游戏。

## 球员头像照片（Wikimedia Commons / Flickr / YouTube 视频截图）

优先用该场比赛的照片，其次用能核实年份的同年照片。其余年份和生涯合体版用游戏里的球员模型。裁剪、缩放成 160×160 的头像（assets/avatars/），由 scripts/avatars/prepare-avatars.mjs 按 data/avatars.json 的裁剪框生成。CC BY-SA 授权的照片，裁剪后的头像同样按 CC BY-SA 发布；CC BY 的按 CC BY 署名使用。

YouTube 截图取自发布者拍摄且在作品页标有 CC BY 的采访或比赛现场，作品链接带取帧时间。许可版本按各条来源记录。日期优先采用作品内容或比赛记录能确认的拍摄日；以视频发布日期记录的条目在清单中注明。

| 照片 | 作者 | 授权 | 拍摄 | 用于版本 |
|---|---|---|---|---|
| [Lin Dan.jpg](https://commons.wikimedia.org/wiki/File:Lin_Dan.jpg) | Tksteven | CC BY-SA 2.5 | 2008 | lin-dan-08 |
| [Badminton-lin dan.jpg](https://commons.wikimedia.org/wiki/File:Badminton-lin_dan.jpg) | Mayeres | CC BY-SA 3.0 | 2011 | lin-dan-11 |
| [Lin Dan Triumphs (7758831398).jpg](https://commons.wikimedia.org/wiki/File:Lin_Dan_Triumphs_(7758831398).jpg) | Antony Stanley from Gloucester, UK | CC BY-SA 2.0 | 2012 | lin-dan-12 |
| [Podium of the individual final of the badminton test event 2016 Rio.jpg](https://commons.wikimedia.org/wiki/File:Podium_of_the_individual_final_of_the_badminton_test_event_2016_Rio.jpg) | André Motta (rededoesporte.gov.br) | CC BY 3.0 | 2015 | lin-dan-15 |
| [Lin Dan photp (Cropped).jpg](https://commons.wikimedia.org/wiki/File:Lin_Dan_photp_(Cropped).jpg) | Idontknowwhatisit | CC BY-SA 4.0 | 2017 | lin-dan-17 |
| [Badminton-lee chong wei.jpg](https://commons.wikimedia.org/wiki/File:Badminton-lee_chong_wei.jpg) | Mayeres | CC BY-SA 3.0 | 2009 | lcw-09 |
| [Yonex IFB 2013 - Eightfinal - Lee Chong Wei — Ajay Jayaram 07.jpg](https://commons.wikimedia.org/wiki/File:Yonex_IFB_2013_-_Eightfinal_-_Lee_Chong_Wei_%E2%80%94_Ajay_Jayaram_07.jpg) | Pierre-Yves Beaudouin | CC BY-SA 4.0 | 2013 | lcw-13 |
| [Lee Chong Wei Indonesia Open 2016.jpg](https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei_Indonesia_Open_2016.jpg) | Griff88 | CC BY-SA 4.0 | 2016 | lcw-16 |
| [KevinCordon4.jpg](https://commons.wikimedia.org/wiki/File:KevinCordon4.jpg) | Moy180 | CC0 | 2011 | cordon-11 |
| [Jan O Jorgensen Indonesia Open 2016.jpg](https://commons.wikimedia.org/wiki/File:Jan_O_Jorgensen_Indonesia_Open_2016.jpg) | Griff88 | CC BY-SA 4.0 | 2016 | jorgensen-16 |
| [Ayush Shetty Taipei Open 2025.jpg](https://commons.wikimedia.org/wiki/File:Ayush_Shetty_Taipei_Open_2025.jpg) | Tony2803.tw | CC BY 4.0 | 2025 | ayush-25 |
| [Ayush Shetty - Indonesia Open 2026.jpg](https://commons.wikimedia.org/wiki/File:Ayush_Shetty_-_Indonesia_Open_2026.jpg) | Griff88 | CC BY-SA 4.0 | 2026 | ayush-26 |
| [Kento Momota from Japan cropped (1).jpg](https://commons.wikimedia.org/wiki/File:Kento_Momota_from_Japan_cropped_(1).jpg) | Nardisoero (original photo), UCinternational (crop) | CC BY-SA 4.0 | 2019 | momota-19 |
| [Shi Yuqi - Indonesia Open 2018.jpg](https://commons.wikimedia.org/wiki/File:Shi_Yuqi_-_Indonesia_Open_2018.jpg) | Fauzi Ananta | CC BY 4.0 | 2018 | shi-yuqi-18 |
| [Badminton-wilson swiss open 2010-chen jin.jpg](https://commons.wikimedia.org/wiki/File:Badminton-wilson_swiss_open_2010-chen_jin.jpg) | Mayeres | CC BY-SA 3.0 | 2010 | chen-jin-10 |
| [Kunlavut Vitidsarn Indonesia Masters 2025.jpg](https://commons.wikimedia.org/wiki/File:Kunlavut_Vitidsarn_Indonesia_Masters_2025.jpg) | Jurnal Bulutangkis | CC BY 3.0 | 2025 | kunlavut-25 |
| [Badminton-lee hyun il cropped.jpg](https://commons.wikimedia.org/wiki/File:Badminton-lee_hyun_il_cropped.jpg) | Mayeres | CC BY-SA 3.0 | 2008 | lhi-08 |
| [2019 Chinese Taipei Open 33.jpg](https://commons.wikimedia.org/wiki/File:2019_Chinese_Taipei_Open_33.jpg) | De-Shao Liu (Terry850324) | CC BY-SA 4.0 | 2019 | chou-19 |
| [US Open Badminton 2011 2822.jpg](https://commons.wikimedia.org/wiki/File:US_Open_Badminton_2011_2822.jpg) | Sunny Wan from Union City | CC BY 2.0 | 2011 | sasaki-11 |
| [Victor Lai - Indonesia Open 2026.jpg](https://commons.wikimedia.org/wiki/File:Victor_Lai_-_Indonesia_Open_2026.jpg) | Griff88 | CC BY-SA 4.0 | 2026 | victor-lai-26 |
| [Anthony Sinisuka Ginting - Indonesia Masters 2018.jpg](https://commons.wikimedia.org/wiki/File:Anthony_Sinisuka_Ginting_-_Indonesia_Masters_2018.jpg) | Fauziananta | CC BY 4.0 | 2018 | ginting-18 |
| [Alex Lanier 2026.jpg](https://commons.wikimedia.org/wiki/File:Alex_Lanier_2026.jpg) | De Reinal | CC0 | 2026 | lanier-26 |
| [Loh Kean Yew.jpg](https://commons.wikimedia.org/wiki/File:Loh_Kean_Yew.jpg) | Nardisoero | CC BY-SA 4.0 | 2021 | loh-21 |
| [Lee Chong Wei at the 2008 Olympic games.jpg](https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei_at_the_2008_Olympic_games.jpg) | Dmitry Portnyagin (en:User:Дима) | CC BY-SA 3.0 | 2008-08-15 | lcw-08 |
| [Badminton (Flickr 3590034170)](https://www.flickr.com/photos/77516834@N00/3590034170) | Tom Thai (Flickr: eviltomthai) | CC BY 2.0 | 2008-08-15 | chen-jin-08 |
| [Épreuve Badminton Jeux Olympiques 2024 Arena Porte Chapelle - Paris XVIII (FR75) - 2024-07-28 - 21.jpg](https://commons.wikimedia.org/wiki/File:%C3%89preuve_Badminton_Jeux_Olympiques_2024_Arena_Porte_Chapelle_-_Paris_XVIII_(FR75)_-_2024-07-28_-_21.jpg) | Chabe01 | CC BY-SA 4.0 | 2024-07-28 | antonsen-24 |
| [Badminton 2012 Olympics.jpg](https://commons.wikimedia.org/wiki/File:Badminton_2012_Olympics.jpg) | Chris Eason | CC BY 2.0 | 2012-08-03 | lhi-12 |
| [Sho Sasaki (Flickr 7851869754)](https://www.flickr.com/photos/83996619@N04/7851869754) | M.o.B 68 (Flickr: MB3cky68) | CC BY-SA 2.0 | 2012-08-02 | sasaki-12 |
| [Blitzers ceremony photo.jpg](https://commons.wikimedia.org/wiki/File:Blitzers_ceremony_photo.jpg) | SPOTV Media Pte Ltd | CC BY-SA 4.0 | 2024-11-03 | kunlavut-24 |
| [2022 Taipei Open final round 03.jpg](https://commons.wikimedia.org/wiki/File:2022_Taipei_Open_final_round_03.jpg) | 總統府 / Office of the President, Taiwan (photo by Simon Liu) | CC BY 2.0 | 2022-07-24 | chou-22 |
| [20260303 130743 Yonex All England Open Badminton Championships 2026.jpg](https://commons.wikimedia.org/wiki/File:20260303_130743_Yonex_All_England_Open_Badminton_Championships_2026.jpg) | Bearas | CC BY-SA 4.0 | 2026-03-03 | lakshya-26 |
| [_DSC1903 (Flickr 6009281118)](https://www.flickr.com/photos/55460726@N03/6009281118) | sportsflair2000 (Flickr) | CC BY-SA 2.0 | 2011-07-31 | lcw-11 |
| [YouTube: Komentar Pemain Nomor Satu Dunia Victor Axelsen Usai Kalahkan Vito Bag 2 (DIM, 8 Juni 2022)](https://www.youtube.com/watch?v=fgtfpUoiFFg&t=10s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2022-06-08 | axelsen-22 |
| [YouTube: Prescon Viktor Axelsen (Babak Final Indonesia Open 2023)](https://www.youtube.com/watch?v=U_58IhDDC-Y&t=385s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2023-06-18 | axelsen-23 |
| [YouTube: \[BIO2019\] Momota, Nagahara, Zheng Siwei, He Bingjao, Antonsen & Langdridge Jawab Pertanyaan Wartawan](https://www.youtube.com/watch?v=VvfzSeoViFU&t=1155s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2019-07-15 | antonsen-19 |
| [YouTube: Wawancara Shi Yu Qi (Babak 32 Besar Indonesia Open 2023)](https://www.youtube.com/watch?v=Fi-ePKnIJvQ&t=94s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2023-06-13 | shi-yuqi-23 |
| [YouTube: Wawancara Shi Yu Qi, Usai Menang Babak I Indonesia Open 2024](https://www.youtube.com/watch?v=zndgB0mREMo&t=20s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2024-06-05 | shi-yuqi-24 |
| [YouTube: Wawancara Li Shi Feng (Babak 16 Besar Indonesia Open 2023)](https://www.youtube.com/watch?v=6wegEis48MQ&t=8s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2023-06-15 | lsf-23 |
| [YouTube: Kodai Mengidolakan Taufik Hidayat. Wawancara Kodai (Babak 16 Besar Indonesia Open 2023)](https://www.youtube.com/watch?v=s36uINY01ug&t=36s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2023-06-15 | naraoka-23 |
| [YouTube: Komentar Kento Momota Usai Juarai Indonesia Open 2018](https://www.youtube.com/watch?v=YnijEOUP_XE&t=240s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2018-07-08 | momota-18 |
| [YouTube: Wawancara Jonatan Christie Usai Pastikan Lolos ke Perempat Final Indonesia Masters 2025](https://www.youtube.com/watch?v=3Btm7ASWxA4&t=90s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2025-01-23 | jonatan-25 |
| [YouTube: Wawancara Jonatan Christie Usai Tumbang Babak I Indonesia Open 2024](https://www.youtube.com/watch?v=exCm6ZI20U0&t=116s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2024-06-05 | jonatan-24 |
| [YouTube: Ratusan Warga Bidara Cina Sambut Jonatan Christie](https://www.youtube.com/watch?v=i1w-Expjnu0&t=33s) | POSKOTA (YouTube: @POSKOTA_Network) | CC BY 3.0 | 2018-09-01 | jonatan-18 |
| [YouTube: Spesial Terima Kasih Buat Pak Jokowi. Wawancara Ginting (Semifinal Indonesia Open 2023)](https://www.youtube.com/watch?v=HL939xq5plI&t=80s) | Jurnal Bulutangkis (YouTube: @JurnalBulutangkis) | CC BY 3.0 | 2023-06-17 | ginting-23 |
| [Christo Popov - Indonesia Open 2026.jpg](https://commons.wikimedia.org/wiki/File:Christo_Popov_-_Indonesia_Open_2026.jpg) | Griff88 | CC BY-SA 4.0 | 2026-06-04 | christo-26 |
| [Chen Long in Olympics Games 2012.jpg](https://commons.wikimedia.org/wiki/File:Chen_Long_in_Olympics_Games_2012.jpg) | Ian Patterson | CC BY 2.0 | 2012-08-03 | chen-long-12 |
| [Lee Chong Wei Prepares To Smash.jpg](https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei_Prepares_To_Smash.jpg) | Antony Stanley | CC BY-SA 2.0 | 2012-08-05 | lcw-12 |
| [Heo Kwang-hee (cropped).jpg](https://commons.wikimedia.org/wiki/File:Heo_Kwang-hee_(cropped).jpg) | 臺北市政府體育局 | 署名许可（允许裁剪及商业使用） | 2019-09-09 | heo-19 |
| [Chou Tien-Chen - 2018 Asian Games.jpg](https://commons.wikimedia.org/wiki/File:Chou_Tien-Chen_-_2018_Asian_Games.jpg) | 教育部體育署 | 署名许可（允许裁剪及商业使用） | 2018-08-29 | chou-18 |
| [Lee Chong Wei (MAS) 2017.jpg](https://commons.wikimedia.org/wiki/File:Lee_Chong_Wei_(MAS)_2017.jpg) | WIL | CC BY 2.0 | 2017-08-29 | lcw-17 |
| [YouTube: Chong Wei: I need to listen to my doctors](https://www.youtube.com/watch?v=cluwHXHDEkA&t=42s) | KiniTV | CC BY 3.0 | 2018-11-08 | lcw-18 |
| [YouTube: 丹麦奥运冠军安赛龙：用中文和女儿说话](https://www.youtube.com/watch?v=HQz1Rw08ucE&t=132s) | 中国新闻社 | CC BY 3.0 | 2021-08-19 | axelsen-21 |
| [20260303 123008 Yonex All England Open Badminton Championships 2026.jpg](https://commons.wikimedia.org/wiki/File:20260303_123008_Yonex_All_England_Open_Badminton_Championships_2026.jpg) | Bearas | CC BY-SA 4.0 | 2026-03-03 | shi-yuqi-26 |
| [YouTube: Hampir Saja Menang dari Victor Axelsen di Semifinal Indonesia Open, Ini Kata Lee Zii Jia.](https://www.youtube.com/watch?v=0Xp0aPjYONQ&t=25s) | Jurnal Bulutangkis | CC BY（YouTube） | 2022-06-18 | lzj-22 |
| [YouTube: Lakshya Sen brings Almora's special Bal Mithai for PM Modi](https://www.youtube.com/watch?v=y_lmKb2A3c8&t=9s) | Narendra Modi | CC BY（YouTube） | 2022-05-22 | lakshya-22 |
| [YouTube: LIVE: PM Modi meets Paris Olympics contingent](https://www.youtube.com/watch?v=IqsxF5gARLo&t=264s) | Narendra Modi | CC BY（YouTube） | 2024-08-15 | lakshya-24 |
| [XIX Commonwealth Games-2010 Delhi Winners of (Mixed Team Badminton), Malaysia (Gold), India (Silver) and England (Bronze), during the medal presentation ceremony, at Siri Fort Complex, in New Delhi on October 08, 2010.jpg](https://commons.wikimedia.org/wiki/File:XIX_Commonwealth_Games-2010_Delhi_Winners_of_(Mixed_Team_Badminton),_Malaysia_(Gold),_India_(Silver)_and_England_(Bronze),_during_the_medal_presentation_ceremony,_at_Siri_Fort_Complex,_in_New_Delhi_on_October_08,_2010.jpg) | Ministry of Youth Affairs and Sports | GODL-India | 2010-10-08 | lcw-10 |
| [YouTube: (AJC2024) Momen Kekalahan Ubed atas Hu Zhe An di QF](https://www.youtube.com/watch?v=JWhvS9yZ9d4&t=7.5s) | Jurnal Bulutangkis | CC BY（YouTube） | 2024-07-06 | hza-24 |

## 球衣花纹（assets/kitpatterns/）

- axelsen-23-camo.webp：AI 生成：OpenAI 图像生成（经 Codex，David 的 ChatGPT 账号），2026-11-26，提示词「可无缝平铺的运动服迷彩印花，两种钢蓝灰色块在近白底上，平面图形、没有字和标志」；颜色按 data/kits.json 安赛龙 23，没有照片参考。缩到 512 见方。
- axelsen-22-camo、lin-dan-18-leaf、chen-long-12-flame、lin-dan-06-stripes、lin-dan-16-cloud、lin-dan-17-stripes.webp：AI 生成：OpenAI 图像生成（经 Codex，David 的 ChatGPT 账号），2026-11-27，以各自原来 Tripo 模型那件球衣的 A 字图（AI 生成）为参考，提示词「只画这件球衣上的印花，做成可无缝平铺的平面花纹，没有字、标志、国旗」。缩到 512 见方。
