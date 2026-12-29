如果喜欢,请点一个star

[爱发电](https://ifdian.net/a/wdcccc)　·　[FANBOX](https://wdcccc.fanbox.cc/)

![青岚大学·长夜复电｜林澄与窗中的倒影 · Qinglan University: Nightfall](./images/cover.png)

# 青岚大学·长夜复电

**v0.9.62　含观察者版 · 観戦モード搭載 · Spectator Edition**

[简体中文](#zh-cn)　·　[日本語](#ja)　·　[English](#en)

| 平台 · 対応機種 · Platform | 下载 · ダウンロード · Download | Size |
| :--- | :--- | ---: |
| Windows x64 | [**Windows · 7Z**](https://github.com/1449256968-dev/Qinglan-Nightfall/releases/download/v0.9.62/Qinglan-Nightfall-v0.9.62-Observer-Windows-x64.7z)　完整游戏 / 全ファイル / Full game | 948.7 MiB |
| Android 9+ · ARM64 | [**Android · ZIP**](https://github.com/1449256968-dev/Qinglan-Nightfall/releases/download/v0.9.62/Qinglan-Nightfall-v0.9.62-Observer-Android-arm64-APK.zip)　内含 APK / APK 同梱 / APK inside | 1.66 GiB |

> **先解压再运行或安装。** GitHub 的 Source code 不是游戏。  
> **先に解凍してください。** GitHub の Source code はゲーム本体ではありません。  
> **Extract first.** GitHub’s “Source code” archives do not contain the game.

[v0.9.62 · 发布页 / リリース / Release](https://github.com/1449256968-dev/Qinglan-Nightfall/releases/tag/v0.9.62)　·　[v0.9.59 · 无观察者版 / 観戦なし / No Spectator](https://github.com/1449256968-dev/Qinglan-Nightfall/releases/tag/v0.9.59)　·　[SHA-256](#checksums)

---

<a name="zh-cn"></a>

## 简体中文 · 青岚大学·长夜复电

校园停电后，和其他幸存者一起修好 6 台发电机。救援到达后，在撤离点累计坚守 30 秒。也可以进入观察模式，跟随、切换或接管角色。

**安装与操作**

- **Windows**：用 7-Zip 等工具把 7Z 全部解压到新文件夹，打开 `含观察者版`，运行 `青岚大学·长夜复电.exe`。不要单独移动 EXE，也不要把新版覆盖解压到旧版目录。
- **Android**：解压 ZIP，安装其中的 `青岚大学·长夜复电-含观察者版.apk`（测试签名）。与 v0.9.59 无观察者版的包名不同，按独立应用安装，不会覆盖旧版。建议先保留旧版，不要假定设置会自动迁移。
- **电脑**：WASD 移动，Shift 切换奔跑，E 开关门或长按维修，右键拖动转镜，P 切视角，1–4 使用物品，Tab 地图，空格暂停，Esc 菜单。
- **手机**：摇杆移动，点按奔跑，拖动转镜，双指缩放；点小地图看全校，点背包格使用物品，点视角按钮切换第一 / 第三人称。
- **内容提示**：含虚构感染、追逐和啃咬场景，部分感染外观可选无衣版本。主菜单和对局菜单均可切换简体中文、日语、英语。

**本次重点**：新增 5 人、10 栋建筑、11 类物资。白泠有 28 段造型室动作；挣扎和多人连携重做，暗处丧尸视距提高到人类的 2.1 倍。

### 完整更新内容 · v0.9.59 → v0.9.62

[01 从进游戏到撤离，最直观的变化](#zh-cn-01)　·　[02 新角色与阵容](#zh-cn-02)　·　[03 校园、建筑和光照](#zh-cn-03)　·　[04 机组、上楼和维修](#zh-cn-04)　·　[05 移动、视野与追击 AI](#zh-cn-05)　·　[06 挣扎、救人、解毒和连携](#zh-cn-06)　·　[07 物资从 4 类增加到 15 类](#zh-cn-07)　·　[08 林澄潜行和感染加点](#zh-cn-08)　·　[09 林澄外观与母体](#zh-cn-09)　·　[10 其他角色、动画与表情](#zh-cn-10)　·　[11 声音与触发时机](#zh-cn-11)　·　[12 观察、操作、镜头与界面](#zh-cn-12)　·　[13 性能、稳定性与双端适配](#zh-cn-13)　·　[14 保留的原有规则与本次范围](#zh-cn-14)

<a name="zh-cn-01"></a>

#### 01　从进游戏到撤离，最直观的变化

- 默认从 20 人变为 25 人，开局 23 名人类、2 名母体。自定义初始母体后人数构成会变。
- 地图边界从 240 × 210 米扩大至 300 × 300 米，面积约增 78.6%。建筑从 9 栋变为 19 栋，可交互门从 156 扇变为 216 扇。
- 原来 6 台地面机组改成 5 台大型机组、1 台二楼小型机组。每局重新选位置，6 台都修好才算全校复电。
- 地图物资从 4 类变为 15 类。能用灭火器、球棒自保，也能装工具箱、用保险丝抢修，或靠声源引走丧尸。
- 被扑中后不再只等救援。先有 10–20 秒的站立僵持或倒地挣扎，再按结果决定脱身或感染。多只丧尸可以配合攻击。
- 新增感染时长设置、林澄潜行、成功感染后常驻加点、林澄两种感染形态独立换装。暗处丧尸视野从 18.7 米增加到 23.1 米。
- 相较于上一公开版，本版开放观察者功能。游戏倍速仅 1× / 2×。暂停和菜单分开。

<a name="zh-cn-02"></a>

#### 02　新角色与阵容

- **赤鸢**：社团学生，从社团教室出发，匹配帆布鞋脚步。
- **乔栗**：计科系学生，从实验室出发，匹配帆布鞋脚步，按实际身材校正手臂、裙装和辫子。
- **顾南枝**：巡防警察，钟楼广场巡逻，匹配靴声，能站立抵抗，并具有施救优势。
- **岑星遥**：排球队主攻，在体育馆出场，匹配帆布鞋脚步，能站立抵抗，另有运动员专属待机与跑动表现。
- **白泠**：舞蹈教师，穿墨蓝旗袍和白色高跟鞋。默认以人类出场，感染后仍保留舞者的转身、提腕和收势节奏。
- 五人有各自的人类、普通感染形态，以及设为初始母体时的动作配置。正常开局不是母体；自定义母体仍排除许晴川。
- 更新角色出生点、名册、立绘、姓名、体型、职业、鞋型、手掌与接地数据；新增五人不套用其他角色编号。
- 新增五人的动作、表情、身材、鞋底高度和握持姿势与原角色一起接入。40 份模型资源不等于 40 名可选角色。
- 白泠的名册新增 16 张图：人类和感染态分别查看原画与模型，每组都能看正、左、右、背四面。全体名册图片合计 405 张。

<a name="zh-cn-03"></a>

#### 03　校园、建筑和光照

- 增加工程工坊、天文馆、校史馆、音乐厅、自习中心、交流中心、印刷室、器材库、信息楼、训练馆。
- 扩充外围道路、建筑出入口、室内落点和疏散路线；调整校门、出生区、撤离点候选与新区域的地图标记。
- 新增门柱与校徽、门卫设施、路面标识、方位装饰、樱花与绿化、长椅、自行车、停车区等校园细节。
- 丰富室内桌面和区域道具：纸张、书具、杯子、台灯、餐具、社团用品、医用和维修用品等。布景不等于可拾取物品。
- 修正楼牌、世界空间招牌、公告栏、课表及黑板上的反字；分别处理网格文字和贴图文字，保留本来正确的标志与地图 UI。
- 机组换位后重新划分六条供电线路。灯具按楼层和实际位置照亮附近区域，楼上下灯路对应，游戏判定与画面亮区更一致。
- 调整手电照明、机柜遮挡、楼层识别、灯光切换和远处绘制。换局不再继承上一局机柜障碍、维修进度和灯路。

<a name="zh-cn-04"></a>

#### 04　机组、上楼和维修

- 按可通行区域随机选机位。先确定一处真正能上楼、能维修的二楼点，再从六个地面分区选五处。机组之间至少相距 75 米。
- 06 号为小型机组，位于某栋楼二楼，标识“小·2F”。二楼位置不是固定某一栋楼，地面没有一台影子机组。
- 大型最多 3 人同时修，小型最多 2 人。修机必须同层；满员会提示，不允许隔楼板抢工位或装工具箱。
- 大小机组单人耗时相同：简单 100 秒、普通 200 秒、困难 300 秒。每多一位维修者增加 10% 总效率；普通档不含其他加成时，2 人约 181.82 秒，3 人约 166.67 秒。
- NPC 按楼梯入口、斜坡、出口和真实机位寻路。楼上的维修者优先于楼下仅水平坐标接近的人；满员后重新选目标。
- 继续按修复顺序点亮区域。全部复电后才等待救援，抵达后选择撤离点并累计坚守 30 秒。扩展区域也有撤离候选。

<a name="zh-cn-05"></a>

#### 05　移动、视野与追击 AI

- 人类基础步速 0.865 → 1.30 米/秒；持续跑速 2.175 → 2.50 米/秒。开始奔跑会有按个人体能分配的 5–9 秒爆发，基础速度 4.50 米/秒。
- Shift 或手机奔跑键改为点按切换。体力、爆发、持续跑与冷却分别处理，喝水补体力不等于无限爆发。基础跑步体力上限 12 秒，体力耗尽冷却 5 秒。
- 角色按腿长、体型与职业匹配步频、步幅、摆臂、重心、侧移和高速步态，减轻碎步与脚滑。
- 普通难度、未受光、没有额外加成时，普通丧尸游荡 0.80 米/秒；追击基础 2.80，教师及访客等为 2.65，部分运动员 2.95，体育教师和警察 3.00。母体游荡 1.20、追击 3.30，包含本轮固定的 0.20 米/秒提升。
- 人类视野 11 米。普通及母体暗处从 18.7 米（1.7 倍）提高到 23.1 米（2.1 倍）；没有光抗时受光降到 11 米，基础移速降低 20%。
- 光抗按比例返还损失的视距和移速。例如两层普通光抗返还一半视距，灯下为 17.05 米；主控林澄两层可恢复至 23.1 米。全校复电母体对环境光的原有豁免仍在，手电另算。
- 追击时不再因两个距离相近的目标频繁左右切换；明显更近或可直接扑击时允许换人。丢失视线后先去最后目击点，不隔墙跟踪实时位置。
- 听到跨楼层脚步时走楼梯路线；新脚步能更新搜索点，过期声音不会把刚到达的丧尸反复拉回。
- 路径过短时及时续走，减少追一下停一下。在窄角、门边、机柜旁没有扑击空间时尝试侧移，不能穿墙补位。
- 优化人类过门、关门和逃脱。进入门内后继续走，不把避开门口的时间误当原地等待。
- 人类避开正在啃咬的区域，被追的人优先脱离，能有效救人的同伴才例外。附近由 AI 赶去协助的同一目标最多 3 人，手动救援不受这条 AI 名额限制。

<a name="zh-cn-06"></a>

#### 06　挣扎、救人、解毒和连携

- 旧版已有部分人物站立抵抗；新版把完整的挣扎时间、体能判定、协助和自救机制扩展到所有人。强壮者先站立僵持，其他人倒地挣扎。
- 每次 10–20 秒。体型、训练、双方体能、剩余体力、恐慌、鼓舞和抵抗投入影响结果。玩家按住 E 或触屏互动，NPC 自动抵抗。
- 成功率每次遭遇只抽一次；持续用力和持续救援能提高概率，反复点击或换救援者不会额外抽签。普通主攻的最终上限 92%，母体主攻整次最多 10%。
- 同伴按个人救援意愿和危险程度决定是否赶来。必须进入有效距离、有路径且持续伸手协助才加成，医护和警务角色有优势，人数增加后收益递减。
- 站立时丧尸前倾试咬，人类抵住，倒地时交替蹬腿和推挡；感染倒计时开始后受害者逐渐收力。增加抓握、被扑倒、挣扎、松手与脱身过渡。
- 站立遭遇最多 4 只丧尸参与，倒地起始的遭遇最多 3 只，均含主攻。辅助位需要接近、站稳并实际咬住；单纯靠近或抢位不算。
- 第二只实际咬住后，挣脱率锁为 0%，不提前跳过剩余挣扎时间。站立连携会过渡到倒地。界面提示连携、协助人数、剩余时间和脱身率。
- 解毒剂只能在有效挣扎期对抓住自己的普通丧尸使用。成功立即解除本次抓捕和增援，受害者获得短暂保护。0% 指徒手挣脱率，不等于取消对普通主攻者的有效注射。
- 原来的解毒延迟和短恢复改为注射后原地恢复 10 秒。被注射者不索敌、不游荡，逐渐恢复为人；母体仍免疫。感染倒计时正式开始后不能再救。
- 开局可在 1.0–10.0 倍之间按 0.1 调整感染时长。只延长挣扎结束后的感染过程、啃咬循环和身体转化，不改变跑速、修机、前面的挣扎时长或全局倍速。
- 加入手掌撑地、先后收手、收膝、脚底落地和第一步衔接；针对多种身材、裙装和鞋底修正穿插。

<a name="zh-cn-07"></a>

#### 07　物资从 4 类增加到 15 类

保留饮料、手电、石头和解毒剂。下面先列新增的 11 种物资，再列使用与补给规则。

- **矿泉水**：恢复 4 秒跑步体力，不超过上限；体力已满或在冷却时不浪费。
- **手机**：向前抛出，约 2 秒后响铃 8 秒，吸引附近丧尸。
- **灭火器**：前方约 4.5 米扇形喷雾，减速 3 秒。普通丧尸减半，母体降低 25%，受障碍物和抗控影响。
- **棒球棒**：近距离击退并短暂击晕，有 3 次耐久；母体受击退和眩晕较弱。
- **荧光棒**：可投掷，照亮约 3 米范围，持续 45 秒。
- **应急灯**：原地放置，照亮约 5 米范围，持续 60 秒。
- **干电池**：给随身手电增加 30 秒电量。
- **工具箱**：安装到附近未修好的机组，该机组维修效率提升 35%，不按人数重复相乘。
- **备用保险丝**：给附近未完成机组直接增加 15 个百分点进度。
- **急救包**：近距离协助仍在挣扎的同伴，提高本次脱身机会，不是解毒剂。
- **蓝牙音箱**：原地持续引诱 15 秒，声音覆盖范围比手机大。
- 每人独立共用 0.5 秒道具冷却，切格不会绕过；只有实际成功的使用、命中或开关才触发相应消耗与动作，棒球棒另有挥击间隔。
- 全部 15 类都配置手持或使用动作，含饮用、注射、投掷、挥击、开灯、喷雾、放置、维修等。投放物从掌中交给场景，不同时出现两份。
- NPC 可按追击、体力、照明、手电电量、维修和救援需求决定使用道具。背包显示用途、时间、次数和冷却。
- 物资按建筑功能和人数分配。石头约 15 秒补位；饮料、手电、矿泉水、干电池和荧光棒约 30 秒补位，优先原楼或原街区。补的是地面空位，不刷新背包里的物品。
- 地图解毒剂和席幽自带的解毒剂各自独立，不参加普通补刷。没有加入感染抑制剂。

<a name="zh-cn-08"></a>

#### 08　林澄潜行和感染加点

- 指定林澄为初始母体且开局预览林澄时，可以由本人主控母体出场。正常由人类感染为普通丧尸后，也能使用林澄的专属潜行。
- 按 X 或点按潜行。持续 15 秒，结束后冷却 30 秒，隐藏追踪和脚步提示；不是无敌。进入能看见她的人类正面视野会立即暴露。
- 正面识破按角色朝向左右各 45°、距离、高低差和实际遮挡判断。转动旁观者镜头本身不会触发识破。
- 完成一次真正的感染后，主攻者从尚未满级的效果中获得一次随机加点。扑倒、靠近、辅助啃咬或被救走都不发。层数归本人，本局常驻，恢复成人类时不生效，换镜头不转移。
- 主角数值属于被主控或实际接管的林澄本体，不是所有同名补位。观察局可用 U 或对应按钮对当前单位开关后续随机加点，默认关闭。
- 破门：主角每层速度 +100%，其他每层 +50%，最多 2 层。普通丧尸基础 25 秒、母体 15 秒；开始撞门时确定耗时，不消耗层数，不重复缩短当前剩余时间。
- 追击与压制：每层移速 +6%，最多 4 层。主控林澄每层还使全部人类维修效率降低 6%，最高降低 24%；其他单位不附带维修减益。
- 光抗：主角每层抵消 50% 光照影响，其他每层抵消 25%，最多 2 层。影响移速和视距。
- 抗控：最多 1 层，主角每 15 秒、其他单位每 20 秒可抵消一次投石、球棒或灭火器控制。不能抵消解毒和挣脱。
- 林澄专属第五项：潜行常驻。被识破后离开所有人类有效正面视线即可自动重新隐藏。

<a name="zh-cn-09"></a>

#### 09　林澄外观与母体

- 开始页增加“林澄 · 外观”。电脑 L 打开，↑↓ 选形态，←→ 换装，B 切换薄黑丝，Enter 保存；可旋转、预览人类、取消修改或恢复默认。手机点按与滑动操作。
- 普通丧尸、母体丧尸分别选校服或无衣外观。两项独立保存，不强行同步，也不改角色数值或阵营。
- 薄黑丝为人类和两种感染形态共用的独立开关。两种感染外观 × 两种母体外观 × 穿或不穿，共 8 套保存组合。
- 校服穿着时替换原袜、保留鞋；另一种感染外观也可启用。布面轻薄，能透出下层蓝色血管。人类时完整，感染过程出现破损，恢复成人类后重新完整。
- 母体有专属体表、原脸和头发、蓝紫长爪、颈部和下颌衔接；调整体表轮廓、上身接合、明暗和细节。长爪按母体身份判断，不因穿校服失去，也不因为另一种皮肤让普通丧尸长爪。
- 重做母体待机、追击与手指姿势，待机爪尖向下、嘴部轻微开合；减少追击时过猛的上肢摆动，游荡步态不跟着替换。
- 调整长爪抓握上臂的腕部约束，修正部分抓握、贴身与转身时的穿插。造型室增加林澄母体预览，不会改变正式开局阵容。

<a name="zh-cn-10"></a>

#### 10　其他角色、动画与表情

- 原角色继续使用各自模型和表情。修正眼睑、嘴部、下颌、视线、高光及闭眼衔接，保留原瞳和辨识度；唐梨常态保持自然合唇。
- 陈海棠感染态局部修正眼线与面部材质；岑星遥感染态保留原瞳印记、嘴部自然微张，调整闭眼与眼白。
- 裴雾等母体的局部轮廓与服装跟随得到修正；针对个别角色补强腰部、袖口和腋下权重，包含段予墨感染态袖子脱节问题。
- 维修抬臂时修正多人的袖子留在原处、手臂穿袖等问题。重做林澄起身裙摆和内衬，长短裙按姿势校正，减少折入上衣、穿腿及沉入地面。
- 加入身体转化和恢复渐变。不同形态切换时改善面部对位、颜色衔接和双层表面遮挡，减少模型突然跳变。
- 丧尸日常动作按角色、体型、职业与普通/母体身份匹配。主动作库共 423 条轨迹，每组为 1 条待机、4 个方向游荡、4 个方向追击，每条 32 个相位。不是 423 个独立技能。
- 采用 Kimodo 动作与游戏内步态、足部接地及接触约束结合。调整急转、追击转游荡、上半身混合和手腕突跳，保留脚步相位。
- 赤鸢、乔栗、顾南枝的人类及感染形态增加针对性的移动动作适配；修正赤鸢、乔栗、顾南枝和岑星遥的掌心方向、手腕、手指和手臂。岑星遥另做马尾、步态和侧跑校正。
- 新增破门发力、撞门与回收，补足受击、近身协助、抓捕接触、连携站位、扑倒、侧翼加入和撤离动作，修正局部异常肘弯与手腕翻转。
- 啃咬时头、颈、肩、躯干持续配合，挣扎中四肢有动作，感染后逐渐收住。动作进度、尸化和声音跟随实际状态，不只切换一张静态姿势。
- 上述为针对性改进，不表示所有角色、衣物和极端角度的穿插都已消失。
- 白泠的两种形态共用 67 根骨骼、38 个表情键。感染末帧与失神待机衔接。新增 18 条普通感染和初始母体动作，包含在 423 条轨迹内。
- 造型室选白泠，点「舞姿」或按 P 开启，用两侧按钮或键盘 `[` / `]` 切换 28 段。人类的展臂示范与感染后迟半拍的展臂相呼应。以下为可浏览的完整动作，不是 28 个对局技能。
- **人类 16 段**：
  - 静候·沉肩换重、行进·交替小步、提速·收膝碎跑、回眸·视线先行
  - 颔首回应、轻声示意·无台词、受惊·收腕压步、检修·双腕交替
  - 受击·卸力还原、感染·失拍松腕、迎挡·提肘护身、僵持·交替推挡
  - 脱身·侧引还原、失守·向内卸力、点步·循视线转身、示范·提腕托掌展臂。
- **感染后 12 段**：
  - 失神·余韵悬腕、游荡·凝滞短步、追击·低臂紧步、循声·离拍侧听
  - 低吟·开颌轻顿、探身·迟滞扣掌、拂臂·划弧扑抓、近身·前探咬合
  - 踉跄·曲线收势、苏醒·提颈悬停、回身·头停身随、残忆·迟半拍的展臂。
- 修正白泠全身展示时抬手接近按钮的问题，调整高跟鞋落地和检修抬臂时的袖口。

<a name="zh-cn-11"></a>

#### 11　声音与触发时机

- 增加 5 类落脚实录：赤脚、帆布/运动鞋、便鞋、靴、高跟鞋。每类 8 条，共 40 条；按人物、鞋型、左右脚、步态和跑动强度选择，降低重复感与底噪。
- 高跟鞋使用选定的清脆瓷砖走廊版本，赤脚和运动鞋采用粗糙硬地的选定版。林澄按实际外观切换落脚类型；席幽的带跟短靴按鞋跟声处理。
- 将鞋声触发对齐实际步相；视听播放与 AI 听觉判定分层，不因换鞋采样意外修改引怪距离。
- 接入更新的丧尸音效、啃咬与人类受击反应。区分扑倒、抵抗、感染、持续啃咬、松口和起身；修正站立转化不应播放倒地起身反应的问题。
- 17 段啃咬素材按接触节奏轮换。主攻正常音量，增援增益为主攻的 1/4；同一来源不重复叠响，不同来源不被同一冷却吞掉。
- 啃咬使用独立声源池，持续至实际松口或中断。感染时间拉长时重复触发，不把音频整体慢放、拉低音高。倒地受击声提前到接触时，倒计时开始后人声收住。
- 丧尸游荡语音从每 30 秒调整为累计实际游荡 20 秒触发一次。发现目标另有 30 秒冷却，追击不累计游荡时间。
- 白泠的 28 段造型室演示分别对应非语言声轨。保留呼吸、布料声和脚步，不含数拍、口令或配乐。感染和持续啃咬声按对局接触时机处理。
- 安卓新增声音恢复措施：游戏在前台、声音已开且未静音时，检查音频输出和音频时钟。确认输出停止且时钟停滞后，限频请求重新启动；输出设备变化后复核运行时音效。不是把所有静音都强制解除。尚未在出现问题的手机上长测。

<a name="zh-cn-12"></a>

#### 12　观察、操作、镜头与界面

- 上一公开版 v0.9.59 不含观察者功能，本版可以在主控与自由观察之间切换、指定初始母体、调整出场人数、体验双人感染演示。其中部分功能已有测试版。
- 观察模式可跟随、切人、接管或放手、追踪感染者和转化事件、自由飞行、轮换机组、查看地图和名册。人数上限仍为 200，不是新增 200 名独立人物。
- 观察时按 B、等号或点右上角倍速，只有 1×、2× 两档循环。移除测试版的 4×、8×、16×。普通主控保持 1×；开局感染时长不是全局倍速。
- 空格或“暂停”直接定格，不弹设置、不加整屏暗幕。暂停时隐藏地图、十字线和中间提示，保留右上角“继续 / 菜单”；电脑按 H 可再隐藏这排控件。
- Esc 或“菜单”进入独立菜单。游戏中打开再关闭回到游戏；已经暂停时进入，关闭后回到同一帧。继续后不会执行暂停前排队的攻击或道具输入。
- 第一人称修正头部与目标过近时的镜头穿插、上下和水平转头限制；避免大幅甩动时突然反向。改善抓握、挣扎、扑咬时的主观视角。
- 手机调整拖动、双指缩放和摇杆归属。手指从按钮滑出不再突然变成转镜；镜头缩放 0.75×–1.65× 是取景倍率，不是游戏倍速。
- 感染状态为画面边缘增加淡红渐变，切回人类或自由镜头时处理残留；不是全屏强制改色。
- HUD 补充二楼目标、工位、爆发、协助与挣脱率、连携锁定、道具冷却、潜行、抗控、随机加点和说明。补充中文、英文和日文界面文本及手机触控入口。
- Windows 程序图标和 Android 桌面图标都换成林澄与窗中倒影的画面。安卓适配不同系统蒙版。没有将此图用作启动封面。
- GitHub 项目首页和本次发布页采用林澄与窗中倒影的横版原图作封面，游戏内的启动画面不变。

<a name="zh-cn-13"></a>

#### 13　性能、稳定性与双端适配

- 优化多角色同时显示时的表情计算。按脸部朝向和屏幕占比减少远景或背向的细微工作，近景保留完整表现，重新可见时刷新关键通道。
- 遮挡判断考虑玻璃、开放门洞、角色不同部位及近身接触，不单凭一个点遮住就隐藏整个人。
- 加强角色和转化外观预热，减少第一次转镜、第一口啃咬和第一次切换形态的突发开销。
- Windows 使用批量 GPU 蒙皮路径，限制过长的渲染排队。校园小物使用合批和缓存；动作、音频、寻路与可见性查询减少重复创建和每帧分配。
- Android 适配包内读取地图、服装校正数据、林澄母体资源、音效和动作库。修正两个过期的资源校验值；被篡改或损坏的内容仍会拒收。
- Windows 与 Android 使用同一套角色、对局逻辑和物资。安卓针对 ARM64、Android 9 及以上；触摸操作、平台渲染和纹理压缩不同，不等于两个平台逐像素一致。
- 本次 Android 含观察者版与上次公开的无观察者版使用不同的应用 ID；解压安装后是独立应用。Windows 提供含运行文件的完整 7Z，Android 提供包含原签名 APK 的 ZIP。

<a name="zh-cn-14"></a>

#### 14　保留的原有规则与本次范围

- 六机分区供电、简单/普通/困难、席幽自带解毒剂并能转母体、许晴川人类开局、部分角色站立抵抗、第一/第三人称、四格背包和三种菜单语言，在公开 0.9.59 中已有。
- 本版未加入感染抑制剂，也没有采用林澄近景改脸试验或全员替换模型的试验方案。
- 本清单比较两次发布的最终行为，不把已撤回方案、测试开关、重复修订或开发缓存算作新增。文件统计用于核对，不代表新增功能数量。

[简体中文](#zh-cn)　·　[日本語](#ja)　·　[English](#en)　·　[15 · 94 files](#file-index)　·　[SHA-256](#checksums)

---

<a name="ja"></a>

## 日本語 · 青嵐大学・長夜の復電

停電したキャンパスで仲間と発電機6台を修理し、救援が到着したら脱出エリアで累計30秒耐えましょう。観戦モードでは人物を追いかけたり、対象を切り替えたり、自分で操作したりできます。

**インストールと操作**

- **Windows**：7-Zipなどで7Z全体を新しいフォルダーに解凍し、`含观察者版` 内の `青岚大学·长夜复电.exe` を起動してください。EXEだけを移動したり、旧版に上書きしたりしないでください。
- **Android**：ZIPを解凍し、中の `青岚大学·长夜复电-含观察者版.apk`（テスト署名）をインストールします。観戦なしのv0.9.59とはアプリIDが異なるため、別のアプリとして入ります。旧版は上書きされません。設定の自動移行を前提とせず、まず旧版を残してください。
- **PC**：WASDで移動、Shiftで走行切り替え、Eでドア開閉・長押しで修理、右ドラッグで視点操作、Pで視点切り替え、1～4でアイテム使用、Tabで地図、スペースで一時停止、Escでメニュー。
- **スマホ**：スティックで移動、タップで走行、ドラッグで視点操作、ピンチでズーム。ミニマップで全体地図を開き、持ち物の枠をタップして使用。視点ボタンで一人称と三人称を切り替えられます。
- **内容について**：架空の感染、追跡、噛みつきの描写があり、一部の感染形態では衣服なしの外見を選べます。メインメニューと試合中のメニューで簡体字中国語、日本語、英語を切り替えられます。

**主な変更**：5人、10棟、アイテム11種類が新登場。スタジオに白泠の動作28本を追加しました。抵抗と連携攻撃を見直し、暗所でのゾンビの視認距離を人間の2.1倍に拡大しました。

### すべての変更点 · v0.9.59 → v0.9.62

[01 まず変わったこと](#ja-01)　·　[02 新しい5人と名簿](#ja-02)　·　[03 キャンパス、建物、照明](#ja-03)　·　[04 発電機、階段、修理](#ja-04)　·　[05 移動、視界、追跡AI](#ja-05)　·　[06 抵抗、救助、解毒、連携攻撃](#ja-06)　·　[07 アイテムが4種類から15種類に](#ja-07)　·　[08 林澄の潜伏と感染による強化](#ja-08)　·　[09 林澄の外見と母体](#ja-09)　·　[10 人物、動作、表情](#ja-10)　·　[11 足音、効果音、再生タイミング](#ja-11)　·　[12 観戦、操作、カメラ、UI](#ja-12)　·　[13 性能、安定性、端末対応](#ja-13)　·　[14 以前からのルールと今回の対象範囲](#ja-14)

<a name="ja-01"></a>

#### 01　まず変わったこと

- 標準の参加人数が20人から25人に。開始時の内訳は人間23人、母体2人です。初期母体の指定によって内訳は変わります。
- マップは240 × 210 mから300 × 300 mへ。面積は約78.6％増え、建物は9棟から19棟、操作できるドアは156枚から216枚になりました。
- 地上の発電機6台を、大型5台と2階の小型1台に変更。配置は毎回変わり、全校の復電には6台すべての修理が必要です。
- アイテムは4種類から15種類に。消火器やバットで身を守り、工具箱やヒューズで修理を急ぎ、音でゾンビを誘い出せます。
- 飛びかかられても、救助を待つだけではありません。立ったまま、または倒れた状態で10～20秒抵抗し、その結果で脱出か感染かが決まります。複数のゾンビが連携して襲うようにもなりました。
- 感染時間の設定、林澄の潜伏、感染成功で得る試合中の永続強化、林澄の感染2形態それぞれの着せ替えを追加。暗所のゾンビの視認距離は18.7 mから23.1 mに延びました。
- 前回の公開版と違い、今回は観戦モードを収録。速度は1×と2×の2段階です。一時停止とメニューを分けました。

<a name="ja-02"></a>

#### 02　新しい5人と名簿

- **赤鸢**：サークル所属の学生。部室からスタートし、足音はキャンバスシューズです。
- **乔栗**：情報系の学生。実験室からスタートし、足音はキャンバスシューズ。体格に合わせて腕、スカート、三つ編みの動きを調整しました。
- **顾南枝**：時計塔広場を巡回する警察官。ブーツの足音が特徴で、立ったまま抵抗でき、救助にも長けています。
- **岑星遥**：体育館からスタートするバレーボール部のエース。キャンバスシューズを履き、立ったまま抵抗できます。待機と走りには選手らしい専用動作を用意しました。
- **白泠**：濃紺のチャイナドレスと白いハイヒールのダンス教師。通常は人間で登場し、感染してもターン、手首の上げ方、動きを収める間合いに踊りの癖が残ります。
- 5人それぞれに人間、通常感染、初期母体に指定した場合の動作を用意。通常は5人とも人間で始まります。許晴川は引き続き初期母体に指定できません。
- 初期位置、名簿、立ち絵、名前、体格、職業、靴、手のひらと接地のデータを更新。新しい5人にはそれぞれ専用のIDを割り当てました。
- 5人の動作、表情、体格、靴底の高さ、物の持ち方を既存のキャラクターと同様に調整しました。モデルデータは40点ですが、選べるキャラクターが40人という意味ではありません。
- 白泠の名簿に16枚追加。人間・感染後それぞれの原画とモデルを正面、左、右、背面から確認できます。名簿全体で405枚になりました。

<a name="ja-03"></a>

#### 03　キャンパス、建物、照明

- 工学工房、天文館、資料館、音楽堂、自習棟、交流館、印刷室、器材庫、情報棟、訓練館を追加。
- 外周道路、建物の出入口、屋内の出現地点、避難経路を拡充。校門や開始エリア、脱出地点の候補、新エリアの地図表示も調整しました。
- 門柱と校章、守衛設備、路面表示、案内装飾、桜や植栽、ベンチ、自転車、駐車区画などを追加しました。
- 机の上や各部屋に紙、文具、カップ、電気スタンド、食器、サークル用品、医療・修理用品などを追加。背景の小物すべてが拾えるわけではありません。
- 建物の銘板、屋外看板、掲示板、時間割、黒板の鏡文字を修正。立体の文字と画像の文字を別々に直し、正しく読めていた標識や地図UIはそのままです。
- 発電機の配置に応じて6系統の電力網を組み直します。上下階の配線が対応し、照明の階と位置に合わせて、明るく見える範囲と実際の判定を近づけました。
- 懐中電灯、配電盤による遮蔽、階の判定、照明の切り替え、遠景描画を調整。前の試合の発電機の当たり判定、修理進捗、回路が次の試合に残らないようにしました。

<a name="ja-04"></a>

#### 04　発電機、階段、修理

- 移動できる場所から配置を抽選。まず階段で到達して修理できる2階の場所を1か所選び、次に地上6区画から5か所を選びます。発電機同士は75 m以上離れます。
- 06番は「小·2F」と表示される小型発電機です。どの建物の2階になるかは試合ごとに変わります。真下の階に同じ発電機の判定はありません。
- 同時に修理できるのは大型3人、小型2人まで。満員になると表示されます。別の階から修理枠を取ったり工具箱を取り付けたりすることはできません。
- 単独での修理時間は大小共通で、イージー100秒、ノーマル200秒、ハード300秒。1人増えるごとに合計効率が10％上がります。他の補正がないノーマルでは2人で約181.82秒、3人で約166.67秒です。
- NPCは階段の入口、傾斜、出口を経て実際の修理位置に向かいます。真下にいるだけの人より、同じ階で修理できる人を優先します。満員なら別の目標を選びます。
- 修理した順に各エリアが点灯します。全校復電後に救援を待ち、到着後は脱出地点を選んで累計30秒耐えます。拡張エリアも脱出地点の候補になりました。

<a name="ja-05"></a>

#### 05　移動、視界、追跡AI

- 人間の基本歩行速度は0.865から1.30 m/s、持久走は2.175から2.50 m/sに上昇。走り始めは体力に応じて5～9秒間、基本4.50 m/sでダッシュできます。
- Shiftまたはスマホの走るボタンを一度押すと走行を切り替えられます。スタミナ、ダッシュ、持久走、クールダウンは別管理。飲み物で回復しても無限にダッシュはできません。基本の走行スタミナは12秒分で、使い切ると5秒間のクールダウンに入ります。
- 脚の長さ、体格、職業に応じて歩調、歩幅、腕振り、重心、横移動、全力疾走を調整。細かすぎる歩みや足滑りを軽減しました。
- ノーマル・暗所・補正なしの場合、通常ゾンビの徘徊は0.80 m/s、追跡は基本2.80 m/s。教員・来訪者などは2.65、一部の運動選手は2.95、体育教師と警察官は3.00 m/sです。母体は今回の一律＋0.20 m/sを含め、徘徊1.20、追跡3.30 m/sです。
- 人間の視認距離は11 m。暗所では通常ゾンビも母体も18.7 m（1.7倍）から23.1 m（2.1倍）へ。光耐性がない状態で照らされると11 mに戻り、基本移動速度も20％下がります。
- 光耐性は失った視認距離と移動速度を割合で取り戻します。通常の耐性2段階なら半分戻って明所で17.05 m、操作中の林澄は2段階で23.1 mに戻ります。全校復電時の母体は引き続き環境光の影響を受けません。懐中電灯は別判定です。
- 距離がほぼ同じ相手の間で追跡対象が頻繁に入れ替わらないようにしました。明らかに近い相手やすぐに飛びかかれる相手には切り替えます。見失ったら最後に見た位置へ向かい、壁越しに現在位置を追いません。
- 別の階の足音を聞くと階段を使います。新しい足音で捜索地点が更新され、古い音に何度も引き戻されることはありません。
- 短い経路の終端で次の経路へつなぎ、追跡中の細かな停止を軽減。狭い角やドア、発電機の脇で飛びかかる余地がなければ、壁を抜けずに横へ回り込みます。
- 人間のドア通過、戸締まり、逃走を改善。入室後も歩き続け、ドアの前を空ける動作を立ち止まりと誤判定しにくくなりました。
- 人間は噛みつきが続く場所を避け、追われている場合は逃げることを優先します。有効な救助ができる仲間は例外です。同じ相手に駆けつけるAIは3人までで、手動救助はこの制限に含まれません。

<a name="ja-06"></a>

#### 06　抵抗、救助、解毒、連携攻撃

- 一部の人物にあった立ち抵抗に加え、全員に抵抗時間、体力判定、救助、自力脱出の仕組みを導入。力の強い人は立ったまま押し合い、ほかの人は倒れた状態で抵抗します。
- 抵抗は1回10～20秒。体格、訓練、双方の体力、残りスタミナ、恐怖、励まし、抵抗に注いだ力が結果を左右します。Eまたは画面の操作ボタンを長押し。NPCは自動で抵抗します。
- 抽選は遭遇ごとに1回だけ。抵抗や救助を続けると確率が上がりますが、連打や救助者の交代では再抽選されません。主攻が通常ゾンビなら上限92％、母体なら遭遇全体で最大10％です。
- 仲間は救助への積極性と周囲の危険を見て判断します。通れる経路があり、手の届く距離で助け続けて初めて効果が出ます。医療・警察関係者は救助が得意で、人数が増えるほど1人あたりの追加効果は下がります。
- 立っている間はゾンビが身を乗り出し、人間が押し返します。倒れると交互に蹴りながら腕で防ぎ、感染のカウントダウンに入ると徐々に力を失います。つかみ、転倒、抵抗、解放、脱出のつなぎも追加しました。
- 主攻を含めて、立った状態からは最大4体、倒れた状態からは最大3体が参加可能。加勢するゾンビは近づき、足場を固め、実際に噛みつく必要があります。近くにいるだけでは数えません。
- 2体目が噛みつくと自力脱出率は0％に固定されますが、残りの抵抗時間は飛ばしません。立ち状態の連携は転倒につながります。連携状況、救助人数、残り時間、脱出率を画面で確認できます。
- 解毒剤は抵抗中に自分を捕まえた通常ゾンビにだけ使用できます。成功すると拘束と加勢が解け、被害者は短時間保護されます。0％は素手での脱出率で、通常の主攻への有効な注射まで無効にはなりません。
- 注射後の待ち時間と短い回復を、10秒間その場での回復に変更。注射された相手は索敵も徘徊もせず徐々に人間に戻ります。母体には引き続き無効です。感染カウントダウン開始後は救助できません。
- 開始前に感染時間を1.0～10.0倍まで0.1刻みで設定可能。延びるのは抵抗後の感染時間、噛みつきの反復、身体の変化だけです。走行、修理、抵抗時間、ゲーム全体の速度は変わりません。
- 手で地面を支え、片手ずつ離し、膝を引き、足を着いて一歩目へ移る起き上がりを追加。体格、スカート、靴底ごとにめり込みを調整しました。

<a name="ja-07"></a>

#### 07　アイテムが4種類から15種類に

飲み物、懐中電灯、石、解毒剤は引き続き登場します。まず新しい11種類、その後に使用と補充のルールを紹介します。

- **ミネラルウォーター**：走行スタミナを上限まで最大4秒分回復。満タン時やクールダウン中には消費しません。
- **スマートフォン**：前に投げると約2秒後に8秒間鳴り、近くのゾンビを引き寄せます。
- **消火器**：前方約4.5 mの扇形に噴射し、3秒間減速。通常ゾンビは50％、母体は25％低下します。障害物と妨害耐性の影響を受けます。
- **野球バット**：近距離で敵を押し戻して短時間気絶させます。耐久は3回分。母体へのノックバックと気絶は弱くなります。
- **ケミカルライト**：投げた先の約3 mを45秒間照らします。
- **非常灯**：その場に設置し、約5 mを60秒間照らします。
- **乾電池**：手持ちの懐中電灯に30秒分の電力を補充します。
- **工具箱**：近くの修理中または未修理の発電機に設置すると、その発電機の修理効率が35％上昇。人数分の重複はありません。
- **予備ヒューズ**：近くの未完成の発電機の進捗を即座に15ポイント進めます。
- **救急キット**：まだ抵抗している仲間を近距離から助け、今回の脱出率を上げます。解毒剤ではありません。
- **Bluetoothスピーカー**：その場で15秒間音を鳴らして誘導。スマートフォンより広く届きます。
- アイテムには1人ごとに全スロット共通の0.5秒のクールダウンがあります。持ち替えても短縮できません。使用、命中、スイッチ操作が成立したときだけ対応する消費と動作が発生します。バットには別にスイング間隔があります。
- 全15種類に持ち方や使用動作を用意。飲む、注射する、投げる、振る、点灯する、噴射する、置く、修理するなど、手から離れた物がフィールドに移るときも二重表示されません。
- NPCは追跡状況、体力、明るさ、懐中電灯の残量、修理や救助の必要性に応じてアイテムを使います。持ち物欄に用途、時間、残り回数、クールダウンを表示します。
- 建物の用途と人数に応じて物資を配置。石は約15秒、飲み物、懐中電灯、ミネラルウォーター、乾電池、ケミカルライトは約30秒で補充されます。元の建物や街区が優先され、補充先は地面の空き枠だけです。持ち物は増えません。
- マップ上の解毒剤と席幽が携帯する解毒剤は別枠で、通常の補充対象にはなりません。感染抑制剤の追加はありません。

<a name="ja-08"></a>

#### 08　林澄の潜伏と感染による強化

- 林澄を初期母体に指定し、開始時のプレビューでも林澄を選ぶと、母体の本人を操作して開始できます。人間から通常ゾンビになった林澄も専用の潜伏を使えます。
- Xまたは「潜伏」をタップ。15秒持続し、終了後30秒間は再使用できません。追跡と足音の表示を隠しますが、無敵ではありません。人間の正面から視認されると即座に解除されます。
- 発見判定は人間の向きから左右45度の範囲、距離、高低差、遮蔽物を考慮します。観戦カメラを動かすだけでは発見されません。
- 感染を成立させた主攻者だけが、上限に達していない強化からランダムに1段階を獲得。転倒させただけ、接近、加勢、救助で中断した場合は対象外です。強化は本人に試合終了まで残り、人間の間は無効です。視点を切り替えても移りません。
- 主人公用の数値は直接操作または操作を引き継いだ林澄本人に適用され、同名の補充キャラクターには適用されません。観戦ではUまたは対応ボタンで現在の対象が今後の強化を受け取るかを個別に切り替えます。初期設定はオフです。
- ドア破壊：1段階につき主人公は速度＋100％、ほかのキャラクターは＋50％。上限は2段階。基本時間は通常25秒、母体15秒です。開始時に所要時間が決まり、段階は消費せず、進行中に残り時間が再短縮されることもありません。
- 追跡と妨害：移動速度は1段階＋6％、上限4段階。操作中の林澄だけは、さらに全人間の修理効率を1段階につき6％、最大24％下げます。
- 光耐性：光による移動速度と視認距離の低下を主人公は1段階につき50％、ほかは25％軽減。上限は2段階です。
- 妨害耐性：上限1段階。投石、バット、消火器による妨害を主人公は15秒に1回、ほかは20秒に1回無効化します。解毒や自力脱出は防げません。
- 林澄専用の5番目の強化は常時潜伏。発見されても、全員の有効な正面視界から外れると自動的に再び隠れます。

<a name="ja-09"></a>

#### 09　林澄の外見と母体

- 開始画面に「林澄・外見」を追加。PCではLで開き、↑↓で形態、←→で衣装、Bで薄手の黒ストッキングを切り替え、Enterで保存。回転、人間のプレビュー、変更の取消、初期化もできます。スマホではタップとスワイプで操作します。
- 通常ゾンビと母体で、制服と衣服なしの外見を個別に選択して保存できます。どちらも能力値や陣営には影響しません。
- 薄手の黒ストッキングは人間と感染2形態で共通の独立スイッチです。通常感染の外見2通り、母体2通り、ストッキングの有無で計8通りを保存できます。
- 制服では元の靴下と入れ替わり、靴はそのままです。もう一方の感染時の外見にも対応。薄い布越しに青い血管が見え、人間のときは無傷、感染中は破れが現れ、人間に戻ると元通りになります。
- 母体専用の体表、元の顔と髪、青紫の長い爪、首とあごのつながりを調整し、上半身の輪郭や陰影も改善。爪は衣装ではなく母体かどうかで決まり、制服で消えたり通常ゾンビに生えたりしません。
- 母体の待機、追跡、指の姿勢を作り直しました。待機中は爪先を下に向け、口がわずかに開閉します。追跡時の過剰な上半身の振りを抑え、徘徊の歩き方は変更していません。
- 上腕をつかむ際の手首の制約を調整し、つかみ、密着、振り向き時の一部のめり込みを修正。スタジオで林澄の母体をプレビューしても実際の開始メンバーは変わりません。

<a name="ja-10"></a>

#### 10　人物、動作、表情

- 既存のキャラクターにはそれぞれのモデルと表情を引き続き使用。元の瞳や個性を残して、まぶた、口、あご、視線、ハイライト、閉眼時のつながりを修正しました。唐梨は通常時に自然に唇を閉じます。
- 感染後の陳海棠はアイラインと顔の材質を局所修正。感染後の岑星遥は瞳の模様を残し、口を自然に少し開け、閉眼と白目を調整しました。
- 裴霧などの母体の輪郭と衣装の追従を修正。一部の腰、袖口、脇の変形を改善し、感染後の段予墨の袖が離れる問題にも対処しました。
- 修理で腕を上げた際に複数の人物の袖が取り残されたり、腕が袖から突き出たりする不具合を修正。林澄の起き上がり時の裾と裏地を作り直し、長短のスカートが上着、脚、地面にめり込みにくくしました。
- 感染と回復を全身で徐々に表現。切り替え時の顔の位置、色のつながり、重なった表面の見え方を改善し、モデルの急な切り替わりを軽減しました。
- 日常動作は人物、体格、職業、通常感染か母体かに合わせています。主動作ライブラリは計423本。各組は待機1本、4方向の徘徊と4方向の追跡で、1本あたり32位相です。423種類のスキルではありません。
- Kimodoの動きをゲーム内の歩行、足の接地、接触制御と組み合わせました。足音のタイミングを保ちつつ、急旋回、追跡から徘徊への移行、上半身の補間、手首の跳ねを調整しました。
- 赤鸢、乔栗、顾南枝の人間・感染時の移動を個別に調整。この3人と岑星遥の手のひらの向き、手首、指、腕を修正しました。岑星遥はポニーテール、歩き方、横走りも調整しています。
- ドア破壊の踏み込み、衝突、引き戻しを追加。被弾、接近救助、つかみ、連携位置、押し倒し、横からの加勢、離脱の動作を補い、肘の不自然な曲がりや手首の反転を一部修正しました。
- 噛みつき中は頭、首、肩、胴が連動し続けます。抵抗中は手足を動かし、感染に移ると徐々に力を抜きます。静止ポーズの切り替えではなく、実際の状態に動作、変化、音を合わせました。
- 以上は個別の修正です。すべての人物、衣装、極端な角度でめり込みがなくなったわけではありません。
- 白泠の2形態は67本のボーンと38個の表情キーを共有。感染の最後から虚ろな待機へつながります。通常感染と初期母体の動作18本は、上記423本に含まれます。
- スタジオで白泠を選び、「舞姿」またはPで開始。左右のボタンか［ / ］キーで28本の動作を切り替えられます。人間のときのお手本と、感染後に半拍遅れて腕を開く動作が対になっています。以下は鑑賞できる動作で、対戦スキルではありません。
- **人間・16本**：肩を下げて重心を移す待機、左右交互の小歩き、膝を寄せた小走り、視線から始まる振り向き、うなずき、台詞のない合図、手首を引いて踏みとどまる驚き、両手を交互に使う修理、衝撃をいなして戻る被弾、拍を外し手首が緩む感染、肘を上げた防御、交互に押し返す抵抗、横へ受け流す脱出、内側に崩れる防御失敗、目線を追うステップターン、手首と手のひらを持ち上げ両腕を開くお手本。
- **感染後・12本**：手首を浮かせた虚ろな待機、固い小刻みな徘徊、腕を低く保つ追跡、拍を外して耳を傾ける動作、あごを開き一瞬止める低い唸り、遅れて手を閉じる前傾、弧を描く飛びつき、前に身を乗り出す噛みつき、曲線を描いて収めるよろめき、首を上げて止まる覚醒、頭を止めて体が続く振り向き、半拍遅れて両腕を開く踊りの記憶。
- 白泠の全身表示で上げた手がボタンに近づきすぎる問題を修正。ハイヒールの接地と修理で腕を上げたときの袖口も調整しました。

<a name="ja-11"></a>

#### 11　足音、効果音、再生タイミング

- 足音は裸足、キャンバス・運動靴、普段靴、ブーツ、ハイヒールの5分類を実録。各8本、計40本を人物、靴、左右の足、歩き方、走る強さに合わせて選び、繰り返し感と背景ノイズを抑えました。
- ハイヒールはタイル廊下の澄んだ音、裸足と運動靴はざらついた硬い床の音を採用。林澄の足音は実際の外見に合わせて変わり、席幽のヒール付きショートブーツはかかとの音を使います。
- 接地に合わせて靴音を鳴らします。プレイヤーが聞く音とAIの聴覚判定を分け、サンプル変更で意図せず敵を引き寄せる距離が変わらないようにしました。
- ゾンビ、噛みつき、人間の被弾音を更新。転倒、抵抗、感染、噛み続ける動作、口を離す瞬間、起き上がりを区別し、立ったまま感染した際に転倒後の起き上がり音が鳴る問題を修正しました。
- 接触のリズムに合わせて17本の噛みつき音を切り替えます。主攻は通常の音量、加勢は主攻の1/4のゲインです。同じ音源では重ねず、別の音源の再生を共通の待ち時間で止めません。
- 噛みつきには専用の音源プールを使い、実際に口を離すか中断するまで再生。感染が長い場合も再生速度や音程は変えずに繰り返します。倒れた人の被弾音は接触時に早め、カウントダウン開始後は声が静まります。
- 徘徊音声の間隔を30秒から実際に徘徊した時間の累計20秒に変更。標的を見つけた音声には別に30秒のクールダウンがあります。追跡時間は徘徊に含めません。
- 白泠のスタジオ動作28本にはそれぞれ台詞のない音声を用意。呼吸、衣擦れ、足音を残し、カウント、掛け声、音楽は入れていません。試合中の感染音や連続する噛みつき音は実際の接触に合わせます。
- Androidで音声の復旧処理を追加。ゲームが前面にあり、音声が有効でミュートされていないときに、出力と音声クロックを確認します。出力停止とクロックの停滞がそろった場合だけ、頻度を制限して再起動を要求します。出力機器が変わると効果音を再確認します。ミュートを強制解除する処理ではありません。症状が出た実機での長時間テストはまだです。

<a name="ja-12"></a>

#### 12　観戦、操作、カメラ、UI

- 公開版v0.9.59は観戦機能なしでしたが、今回は観戦機能を収録。直接操作と自由観戦の切り替え、初期母体の指定、参加人数の設定、2人での感染デモが利用できます。一部は以前のテスト版にもあった機能です。
- 観戦では追従、対象変更、操作の引き継ぎと解除、感染者や変化イベントの追跡、自由飛行、発電機の巡回、地図や名簿の閲覧が可能です。参加上限は200人で、200人の新キャラクターが増えたわけではありません。
- 観戦中はB、＝キー、または右上の速度ボタンで1×と2×を切り替えます。テスト版の4×、8×、16×はありません。通常操作は1×のままです。開始時の感染時間設定はゲーム全体の速度とは別です。
- スペースまたは「一時停止」で設定画面や暗転なしにその場で静止。地図、照準、中央のヒントを隠し、右上の再開とメニューだけを残します。PCではHでその操作列も隠せます。
- Escまたは「メニュー」で別のメニューを開きます。プレイ中なら閉じると再開し、一時停止中なら同じ静止フレームに戻ります。停止前に入力した攻撃やアイテム操作は再開時に実行されません。
- 一人称で頭や相手が近すぎる場合のカメラのめり込み、縦横の首振り制限を修正。大きく振った際の急な反転を防ぎ、つかみ、抵抗、飛びつき、噛みつき時の視点を改善しました。
- スマホではドラッグ、ピンチズーム、スティックのタッチ判定を調整。ボタンから指が滑り出ても急に視点操作へ変わりません。0.75×～1.65×はカメラのズーム倍率で、ゲーム速度ではありません。
- 感染時に画面の縁だけを淡い赤でぼかし、人間や自由カメラに戻ったときに残らないようにしました。画面全体の色は変わりません。
- HUDに2階の目標、修理枠、ダッシュ、救助と脱出率、連携による脱出不可、アイテムの待ち時間、潜伏、妨害耐性、ランダム強化と説明を追加。中国語、英語、日本語の表示とタッチ操作も補いました。
- WindowsのアプリアイコンとAndroidのホーム画面アイコンを、林澄と窓に映る姿の絵に変更。Androidの各種アイコンマスクにも対応しました。起動画面の差し替えではありません。
- GitHubのトップと今回のリリースページには、林澄と窓に映る姿の横長の原画を使用。ゲーム内の起動画面は変更していません。

<a name="ja-13"></a>

#### 13　性能、安定性、端末対応

- 複数人が映るときの表情処理を最適化。顔の向きや画面上の大きさに応じて、遠くや後ろ向きの人物の細かな処理を減らします。近景では細部を保ち、再び見えると主要な表情を更新します。
- 遮蔽判定でガラス、開いたドア、体の複数箇所、近距離での接触を考慮。1点が隠れただけで人物全体を消さないようにしました。
- 人物と変化後の外見を事前に読み込む処理を強化。初めて視点を回すとき、最初の噛みつき、最初の形態変更の瞬間的な負荷を抑えました。
- WindowsではGPUスキニングをまとめて処理し、描画待ちを制限。校内の小物をまとめて描画、キャッシュし、動作、音声、経路探索、可視判定での重複生成と毎フレームのメモリ確保を削減しました。
- Androidではマップ、衣装補正、林澄の母体データ、効果音、動作ライブラリをパッケージ内から読めるようにしました。古い検証値2件を更新し、破損や改変のあるデータは引き続き拒否します。
- WindowsとAndroidで登場人物、試合ルール、アイテムは共通です。Androidは9以上のARM64向け。タッチ操作、描画方式、テクスチャ圧縮が異なるため、表示は完全に同一ではありません。
- 今回の観戦機能付きAndroid版は、前回公開した観戦なしの版とはアプリIDが異なり、別のアプリとして入ります。Windowsは全ファイル入りの7Z、Androidは元の署名済みAPK入りのZIPで配布します。

<a name="ja-14"></a>

#### 14　以前からのルールと今回の対象範囲

- 発電機6台による区画ごとの復電、3段階の難易度、席幽の解毒剤所持と母体化、許晴川の人間スタート、一部の立ち抵抗、一人称と三人称、4枠の持ち物、3言語のメニューは公開版v0.9.59からある機能です。
- 感染抑制剤、林澄の顔を近距離向けに置き換える試作、全員のモデルを一括で差し替える試作は収録していません。
- この一覧は公開2版の最終的な違いです。途中で撤回した案、テスト設定、同じ箇所の再修正、開発用キャッシュは数えていません。ファイル別の集計は確認用で、機能数ではありません。

[简体中文](#zh-cn)　·　[日本語](#ja)　·　[English](#en)　·　[15 · 94 files](#file-index)　·　[SHA-256](#checksums)

---

<a name="en"></a>

## English · Qinglan University · Nightfall

A blackout has hit the campus. Work with the other survivors to repair all six generators. When rescue arrives, hold an evacuation zone for a total of 30 seconds. In Spectator mode you can follow, switch between or take control of characters.

**Installation and controls**

- **Windows:** Extract the entire 7Z into a new folder with 7-Zip or a compatible tool. Open `含观察者版` and run `青岚大学·长夜复电.exe`. Keep the EXE with its files. Do not extract over a previous version.
- **Android:** Unzip the download, then install the test-signed `青岚大学·长夜复电-含观察者版.apk`. Its application ID differs from the non-spectator v0.9.59 release, so it installs separately rather than replacing it. Keep the older app for now and do not assume settings will transfer.
- **PC:** WASD to move, Shift to toggle running, E to operate doors or hold to repair, right-drag to turn, P to change view, 1–4 for items, Tab for the map, Space to pause and Esc for the menu.
- **Mobile:** Move with the stick, tap to run, drag to turn and pinch to zoom. Tap the minimap for the campus map, tap an inventory slot to use it and use the view button for first or third person.
- **Content note:** Fictional infection, pursuit and biting, with optional nudity in some infected appearances. Switch between Simplified Chinese, Japanese and English from the main or in-game menu.

**Highlights:** Five new characters, ten new buildings and eleven new item types. The Studio adds 28 clips for Bai Ling. Struggles and coordinated attacks have changed, and zombies now see 2.1 times as far as humans in the dark.

### Full changelog · v0.9.59 → v0.9.62

[01 What changes in a round](#en-01)　·　[02 Five new characters and the roster](#en-02)　·　[03 Campus, buildings and lighting](#en-03)　·　[04 Generators, stairs and repairs](#en-04)　·　[05 Movement, sight and pursuit AI](#en-05)　·　[06 Struggles, rescue, antidotes and group attacks](#en-06)　·　[07 From 4 item types to 15](#en-07)　·　[08 Lin Cheng’s stealth and infection perks](#en-08)　·　[09 Lin Cheng’s appearance and Alpha form](#en-09)　·　[10 Characters, animation and expressions](#en-10)　·　[11 Footsteps, sound effects and cue timing](#en-11)　·　[12 Spectating, controls, camera and interface](#en-12)　·　[13 Performance, stability and platform support](#en-13)　·　[14 What was already there and what is not included](#en-14)

<a name="en-01"></a>

#### 01　What changes in a round

- The default cast grows from 20 to 25: 23 humans and 2 Alphas at the start. Choosing your own starting Alphas changes the split.
- The campus expands from 240 × 210 m to 300 × 300 m, about 78.6% more area. There are now 19 buildings instead of 9 and 216 interactive doors instead of 156.
- Instead of six generators at ground level, there are five large units and one small unit upstairs. Locations change each round. Repair all six to restore power.
- The item pool grows from 4 types to 15. Defend yourself with a fire extinguisher or bat, speed up repairs with a toolbox or fuse, or use noise as a decoy.
- You can now fight back after a pounce. Resist standing up or on the ground for 10–20 seconds before the struggle resolves. Several zombies can join an attack.
- New options include infection duration, stealth for Lin Cheng, round-long perks for infecting people, and separate outfits for her two infected forms. Zombie sight in darkness increases from 18.7 m to 23.1 m.
- Unlike the previous public build, this release includes Spectator mode. Speed toggles between 1× and 2× only. Pause and Menu are separate controls.

<a name="en-02"></a>

#### 02　Five new characters and the roster

- **Chi Yuan** is a student who starts in the clubroom. Her footsteps use canvas shoes.
- **Qiao Li** is a computer science student who starts in the lab. She wears canvas shoes. Her arm, skirt and braid movements have been fitted to her build.
- **Gu Nanzhi** is a police officer patrolling Clock Tower Plaza. She wears boots, can resist a pounce standing up and has an advantage in rescues.
- **Cen Xingyao** is a volleyball outside hitter who starts in the sports hall. She wears canvas shoes, can resist standing up and has her own athletic idle and running animations.
- **Bai Ling** is a dance teacher in a midnight-blue qipao and white heels. She normally starts human. Even after infection, she still turns, lifts her wrists and settles into a pose with a dancer’s timing.
- All five have individual human, regular infected and starting Alpha animations. They start human by default. Xu Qingchuan still cannot be selected as a starting Alpha.
- Updated spawn points, roster entries, portraits, names, builds, occupations, footwear, palm alignment and ground contact. Each newcomer has a unique ID.
- The five newcomers use the same systems for animation, expression, body proportions, sole height and grip as the returning cast. The 40 model assets do not represent 40 playable characters.
- Bai Ling’s roster entry adds 16 images: concept art and model views for both forms, each from the front, left, right and back. The roster now contains 405 images.

<a name="en-03"></a>

#### 03　Campus, buildings and lighting

- Added ten locations: the Workshop, Observatory, Museum, Music Hall, Study Hall, Forum, Print Room, Depot, IT Lab and Training Gym.
- Expanded perimeter roads, building entrances, indoor spawn points and escape routes. Updated the campus gate, starting areas, possible evac zones and markers for the new areas.
- Added gate pillars, the university crest, guard facilities, road markings, wayfinding details, cherry trees and other greenery, benches, bikes and parking spaces.
- Furnished rooms and desks with papers, stationery, cups, lamps, dishes, club supplies and medical and repair equipment. Not all scenery is collectible.
- Fixed mirrored text on building names, signs, noticeboards, timetables and blackboards. Mesh lettering and texture lettering were corrected separately, leaving other signs and the map UI intact.
- The six circuits now follow the generator layout. Lighting uses each fixture’s floor and position, with matching circuits between floors. The lit areas you see more closely match the gameplay checks.
- Adjusted flashlights, cabinet occlusion, floor detection, light switching and distant rendering. Generator obstacles, repair progress and circuit layouts no longer carry into the next round.

<a name="en-04"></a>

#### 04　Generators, stairs and repairs

- Locations are chosen from reachable areas. The game picks a second-floor site with a usable route and repair position, then uses five of the six ground-level sectors. Generators are at least 75 m apart.
- Unit 06 is the small generator marked “小·2F”. Its building varies between rounds. There is no duplicate interaction point on the floor below.
- Large generators allow three repairers; the small one allows two. A prompt tells you when a unit is full. You must be on the same floor to take a repair slot or attach a toolbox.
- Solo repair times are the same for both sizes: 100 seconds on Easy, 200 on Normal and 300 on Hard. Each extra repairer adds 10% to total efficiency. On Normal without other bonuses, two people take about 181.82 seconds and three take 166.67.
- NPCs route through the stair entrance, slope and exit to the actual unit. Upstairs repairers take priority over people who merely look close on the floor plan. NPCs retarget when a unit is full.
- Power returns area by area in repair order. Restore the entire grid, wait for rescue, then hold an evac zone for a cumulative 30 seconds. The new areas can also host evac zones.

<a name="en-05"></a>

#### 05　Movement, sight and pursuit AI

- Base human walking speed rises from 0.865 to 1.30 m/s and sustained running from 2.175 to 2.50 m/s. A run starts with a 5–9 second burst at a base 4.50 m/s, depending on fitness.
- Tap Shift or the mobile Run button to toggle running. Stamina, the opening burst, sustained running and cooldown are separate. A drink restores stamina, not unlimited bursts. Base running stamina lasts 12 seconds, followed by a 5-second cooldown on exhaustion.
- Cadence, stride, arm swing, balance, sidesteps and sprints now reflect leg length, build and occupation. This reduces shuffling and foot sliding.
- On Normal, out of the light and without perks, regular zombies roam at 0.80 m/s. Base pursuit is 2.80 m/s, with teachers and visitors at 2.65, some athletes at 2.95, and the PE teacher and police officer at 3.00. Alphas roam at 1.20 and chase at 3.30 m/s, including this update’s flat 0.20 m/s increase.
- Humans see 11 m. Regular zombies and Alphas now see 23.1 m in darkness (2.1×), up from 18.7 m (1.7×). Without light resistance, illumination cuts sight back to 11 m and reduces base movement speed by 20%.
- Light resistance restores a share of lost sight and speed. Two standard stacks recover half the lost sight, bringing it to 17.05 m in light. Two stacks on player-controlled Lin Cheng restore all 23.1 m. After full power returns, Alphas still ignore ambient light. Flashlights are checked separately.
- Zombies no longer switch constantly between two nearly equidistant targets. They can still switch for a much closer target or an immediate pounce. After losing sight, they check the last known position instead of tracking through walls.
- Footsteps on another floor lead zombies to the stairs. Fresh sounds update their search point, while expired sounds no longer keep pulling them back.
- Short paths now connect more smoothly, reducing stop-and-start pursuit. At tight corners, doors and cabinets, zombies sidestep to find room to pounce rather than clipping through walls.
- Improved how humans pass through doors, close them and escape. They keep moving inside, and clearing a doorway no longer counts as standing idle.
- Humans avoid active bite scenes and prioritize escape when chased. Companions who can actually help may approach. Up to three AI rescuers can respond to one victim; this cap does not apply to manual rescues.

<a name="en-06"></a>

#### 06　Struggles, rescue, antidotes and group attacks

- Some characters could already resist standing up. Everyone now gets a timed struggle, physical checks, assistance and a chance to break free. Stronger characters brace upright first; others fight from the ground.
- A struggle lasts 10–20 seconds. Build, training, both sides’ fitness, remaining stamina, panic, encouragement and resistance effort all count. Hold E or the touch interaction button. NPCs resist automatically.
- Each encounter uses one roll. Sustained resistance and help improve the odds; tapping repeatedly or switching rescuers never rerolls them. The final cap is 92% against a regular lead attacker and 10% for the whole encounter against an Alpha.
- Companions weigh willingness against danger. They need a clear route, must be within reach and must keep helping to contribute. Medical and police characters have an advantage. Each extra helper adds less than the last.
- Standing victims push back as zombies lean in. Grounded victims kick alternately and fend them off, then ease off as the infection countdown starts. New transitions connect grabs, falls, struggles, releases and escapes.
- Up to four zombies can join a standing encounter or three if it starts on the ground, including the lead attacker. Assistants must approach, settle into place and actually latch on. Being nearby is not enough.
- When a second zombie latches on, the chance to break free locks at 0%, but the remaining struggle still plays out. A standing group attack transitions to the ground. The HUD shows the group attack, helpers, time left and escape odds.
- During an active struggle, use an antidote only on the regular zombie holding you. A successful injection breaks the grab, detaches assistants and briefly protects the victim. A 0% unassisted escape chance does not block a valid injection against a regular lead attacker.
- The old antidote delay and brief recovery are replaced by 10 seconds of recovery in place. The injected zombie stops searching and roaming while turning human again. Alphas remain immune. Rescue closes when the infection countdown starts.
- Set infection duration from 1.0× to 10.0× in 0.1 increments before a round. This only extends the post-struggle countdown, repeated bites and transformation, not movement, repair, the struggle itself or global game speed.
- Getting up now includes bracing on the palms, lifting one hand at a time, drawing in the knees, planting the feet and stepping away. Clipping fixes cover different builds, skirts and soles.

<a name="en-07"></a>

#### 07　From 4 item types to 15

Drinks, flashlights, stones and antidotes remain. The first 11 entries below are the new items, followed by use and replenishment rules.

- **Mineral water** restores up to 4 seconds of running stamina without exceeding the cap. It is not consumed at full stamina or during cooldown.
- Throw a **phone** forward. After about 2 seconds it rings for 8 seconds, drawing nearby zombies.
- The **fire extinguisher** sprays a cone about 4.5 m ahead. It slows regular zombies by 50% and Alphas by 25% for 3 seconds. Cover and control resistance matter.
- The **baseball bat** knocks back and briefly stuns at close range. It has three uses. Both effects are weaker against Alphas.
- Throw a **glow stick** to light an area of about 3 m for 45 seconds.
- Place an **emergency lamp** to light an area of about 5 m for 60 seconds.
- A **battery** adds 30 seconds of charge to your flashlight.
- Attach a **toolbox** to a nearby unfinished generator for 35% more repair efficiency. The bonus applies to the unit once, not once per repairer.
- A **spare fuse** immediately adds 15 percentage points to a nearby unfinished generator.
- Use a **first aid kit** up close to improve a struggling companion’s chance of escape in that encounter. It is not an antidote.
- A **Bluetooth speaker** draws zombies to its location for 15 seconds. Its sound carries farther than the phone.
- Each character has a 0.5-second cooldown shared by all inventory slots. Switching slots cannot bypass it. Consumption and animations require a successful use, hit or toggle as appropriate. The bat also has a swing interval.
- All 15 item types have holding or use animations, including drinking, injecting, throwing, swinging, switching on a light, spraying, placing and repairing. Items pass from the hand into the scene without appearing twice.
- NPCs use items according to pursuit, stamina, light levels, battery charge, repairs and rescue needs. The inventory shows purpose, duration, remaining uses and cooldown.
- Loot placement reflects building use and population. Stones return after about 15 seconds. Drinks, flashlights, mineral water, batteries and glow sticks return after about 30 seconds, preferably in the same building or block. Only vacant ground slots refill, never your inventory.
- Map antidotes and Xi You’s personal antidote are separate and excluded from normal replenishment. There is no new infection suppressant.

<a name="en-08"></a>

#### 08　Lin Cheng’s stealth and infection perks

- Select Lin Cheng as both a starting Alpha and the character in the start preview to control her directly as an Alpha. Her unique stealth also works when she becomes a regular zombie through infection.
- Press X or tap Stealth. It lasts 15 seconds, then has a 30-second cooldown. It hides tracking and footstep indicators but does not grant invulnerability. A human seeing her from the front exposes her immediately.
- Detection checks 45° to either side of the human character’s facing direction, plus distance, height difference and line of sight. Rotating the spectator camera alone cannot reveal her.
- Completing an infection gives the lead attacker one random stack from perks not yet capped. Pounces, proximity, assists and interrupted infections do not count. Stacks stay with that character for the round, are inactive while human and do not follow the camera.
- Protagonist values apply to the original Lin Cheng under direct control or takeover, not every duplicate. In Spectator mode, press U or use the corresponding button to toggle future perk gains for the current character. The default is off.
- Door breaking: +100% speed per stack for the protagonist and +50% for others, up to two stacks. Base times are 25 seconds for regular zombies and 15 for Alphas. Duration is fixed at the start. Stacks are not consumed or reapplied to the remaining time.
- Pursuit and pressure: +6% movement speed per stack, up to four. Only player-controlled Lin Cheng also cuts every human’s repair efficiency by 6% per stack, up to 24%.
- Light resistance: each stack offsets 50% of the light penalty for the protagonist and 25% for others, up to two stacks. This affects both sight and movement.
- Control resistance: one stack maximum. Negate one stone, bat or extinguisher control effect every 15 seconds for the protagonist or every 20 seconds for others. This does not block antidotes or escape.
- Lin Cheng’s fifth perk makes stealth persistent. Once detected, she automatically hides again after leaving every human’s effective frontal view.

<a name="en-09"></a>

#### 09　Lin Cheng’s appearance and Alpha form

- Open Lin Cheng’s Appearance on the start screen with L. Use ↑↓ for form, ←→ for outfit, B for sheer black stockings and Enter to save. Rotate, preview her human form, cancel or reset. On mobile, tap and swipe.
- Choose and save the school uniform or unclothed appearance independently for the regular infected and Alpha forms. Neither choice changes stats or allegiance.
- A separate stockings toggle is shared across the human and both infected forms. Two regular outfits × two Alpha outfits × on or off give eight possible saved combinations.
- With the uniform, stockings replace the original socks but leave the shoes in place. They also work with the other infected appearance. Blue veins show through the fabric. It starts intact, tears during infection and returns to normal on recovery.
- The Alpha has a dedicated body surface, Lin Cheng’s original face and hair, blue-violet claws and revised neck and jaw joins. Upper-body contours, shading and details were adjusted. Claws follow Alpha status, not clothing: the uniform keeps them, and a regular zombie never gains them from an outfit.
- Reworked the Alpha’s idle, pursuit and finger poses. At rest the claws point down and the mouth opens and closes slightly. Pursuit has less exaggerated upper-body motion. The roaming gait is unchanged.
- Adjusted wrist limits when claws grip an upper arm and fixed some clipping during grabs, close contact and turns. The Studio can preview Alpha Lin Cheng without changing the starting lineup.

<a name="en-10"></a>

#### 10　Characters, animation and expressions

- Returning characters keep their own models, facial expressions and distinctive eyes. Adjustments cover eyelids, mouth, jaw, gaze, highlights and eye closure. Tang Li’s lips rest naturally closed.
- Corrected eyeliner and facial materials on infected Chen Haitang. Infected Cen Xingyao retains her iris markings, with a naturally parted mouth and revised eyelids and sclera.
- Refined the silhouettes and clothing motion of Pei Wu and other Alphas. Updated skin weights at the waist, cuffs and underarms, including a fix for infected Duan Yumo’s detached sleeve.
- Fixed sleeves staying behind or arms poking through during repairs across multiple characters. Reworked Lin Cheng’s hem and lining as she rises. Pose-based adjustments reduce clipping into tops, legs and the floor for both short and long skirts.
- Infection and recovery now transition gradually across the body. Better facial alignment, color blending and occlusion between overlapping surfaces reduce abrupt model changes.
- Everyday zombie motion reflects character, build, occupation and regular or Alpha status. The main library contains 423 motion tracks. Each set has one idle, four roaming directions and four pursuit directions, with 32 phases per track. These are not 423 skills.
- Kimodo motion is combined with in-game gait, foot planting and contact constraints. Adjustments smooth sharp turns, the transition from chase to roaming, upper-body blending and sudden wrist jumps while preserving footstep timing.
- Chi Yuan, Qiao Li and Gu Nanzhi get tailored movement in their human and infected forms. Corrected palm orientation, wrists, fingers and arms for them and Cen Xingyao. Cen also gets ponytail, gait and lateral running adjustments.
- Added wind-up, impact and recovery for breaking doors. Expanded hit reactions, close assists, grabs, group positioning, takedowns, flanking and disengagement. Corrected several unnatural elbow bends and flipped wrists.
- The head, neck, shoulders and torso keep moving together during bites. Victims struggle with their arms and legs, then gradually relax as infection begins. Movement, transformation and sound follow the actual state instead of switching to a still pose.
- These are targeted fixes. Some clipping may still appear with particular characters, outfits or extreme angles.
- Both forms of Bai Ling share 67 bones and 38 facial keys. Her last infection frame flows into a vacant idle. Her 18 regular infected and starting Alpha tracks are included in the 423 above.
- In the Studio, select Bai Ling, then use the dance button or press P. Browse 28 clips with the side buttons or the left and right bracket keys. Her infected arm extension echoes the human demonstration half a beat late. These are viewable animations, not 28 combat abilities.
- **16 human clips**:
  - relaxed weight shift; alternating short steps; close-kneed run; glance-led look back;
  - acknowledging nod; wordless cue; startled brace with wrists drawn in; alternating-hand repair;
  - hit and recovery; off-beat infection with slack wrists; raised-elbow guard; alternating pushes;
  - sideways escape; inward collapse on guard failure; gaze-led step turn; and a demonstration lifting the wrists, raising the palms and opening both arms.
- **12 infected clips**:
  - vacant idle with suspended wrists; stiff short-step roam; low-arm pursuit; off-beat listening;
  - a low groan with a brief jaw hold; forward reach with delayed grip; sweeping lunge; close bite;
  - stagger with a curved recovery; awakening with a held neck lift; a turn in which the head stops before the body; and the remembered arm extension half a beat late.
- Adjusted Bai Ling’s full-body view so her raised hand stays clear of the buttons. Refined heel contact and cuff movement when she lifts her arms to repair.

<a name="en-11"></a>

#### 11　Footsteps, sound effects and cue timing

- Added 40 recorded footfalls across five categories: barefoot, canvas or athletic shoes, casual shoes, boots and high heels. Eight samples per category are selected by character, footwear, side, gait and running intensity, with less repetition and background noise.
- Heels use a crisp tiled-corridor recording. Bare feet and sneakers use rough hard-ground recordings. Lin Cheng’s footsteps follow her current appearance. Xi You’s heeled ankle boots use the heel sound.
- Footsteps follow the actual step phase. Playback and AI hearing are separate, so swapping samples does not accidentally change how far a sound draws enemies.
- Updated zombie sounds, bite sounds and human hit reactions. Takedown, struggle, infection, continued biting, release and rising now have distinct cues. A standing transformation no longer plays the reaction for getting up from the ground.
- Bites rotate through 17 recordings in time with contact. The lead attacker plays at normal gain and assistants at one quarter of that gain. A source cannot overlap itself, and a shared cooldown no longer blocks other attackers.
- Bites have a dedicated pool of audio sources and continue until release or interruption. Longer infections repeat cues without slowing or pitching them down. Grounded victims now react at contact, and their voices fade as the countdown starts.
- Roaming vocals now trigger every 20 seconds of actual roaming instead of every 30 seconds. Target detection has a separate 30-second cooldown. Pursuit time does not count as roaming.
- Each of Bai Ling’s 28 Studio clips has its own wordless track with breath, fabric and footfalls. There is no spoken counting, instruction or music. In matches, infection and ongoing bite sounds follow actual contact.
- Android now checks audio output and the audio clock while the game is in the foreground with sound enabled and unmuted. It requests a rate-limited restart only if output has stopped and the clock has stalled. Sound effects are rechecked after device changes. Deliberate mute is respected. A long session on the affected phone has not yet been tested.

<a name="en-12"></a>

#### 12　Spectating, controls, camera and interface

- Public v0.9.59 did not include Spectator mode. This release lets you switch between direct control and free observation, choose starting Alphas, set the population and view a two-character infection demo. Some of these features existed in earlier test builds.
- Follow or switch characters, take or release control, track infected characters and transformations, fly freely, cycle through generators and inspect the map and roster. The population cap is still 200, not 200 unique new characters.
- While spectating, press B or the equals key, or tap the speed control at the top right to cycle between 1× and 2×. The 4×, 8× and 16× test options are gone. Normal play stays at 1×. Infection duration is separate from game speed.
- Space or Pause freezes the frame without opening settings or darkening the screen. The map, crosshair and central prompts disappear. Resume and Menu remain at the top right. Press H on PC to hide those controls as well.
- Esc or Menu opens a separate menu. Close it to return to play or to the same frozen frame if already paused. Queued attacks and item inputs from before the pause no longer fire on resume.
- Fixed first-person camera clipping near the head or target and adjusted vertical and horizontal turning limits. Large turns no longer snap in the opposite direction. Improved the view during grabs, struggles, pounces and bites.
- Revised mobile drag, pinch zoom and joystick touch handling. Sliding off a button no longer starts a camera turn. The 0.75×–1.65× range controls camera zoom, not game speed.
- An infected view now has a subtle red edge gradient. It clears when returning to human or free camera views and does not tint the entire screen.
- The HUD adds upstairs targets, repair slots, burst status, rescue and escape odds, group-attack lockout, item cooldowns, stealth, control resistance, random perks and help text. Expanded Chinese, English and Japanese UI text and touch controls.
- Windows and Android launcher icons now show Lin Cheng and her reflection in the window. Android supports different icon masks. The game’s startup screen has not been replaced.
- The GitHub project and release pages use the original landscape illustration of Lin Cheng and her reflection. This does not change the in-game startup screen.

<a name="en-13"></a>

#### 13　Performance, stability and platform support

- Optimized facial animation for crowds. Face direction and screen size reduce fine detail work for distant or turned-away characters. Close-ups keep full detail, and key channels refresh when a face comes back into view.
- Visibility checks now account for glass, open doorways, multiple body regions and close contact. A single obscured point no longer hides an entire character.
- More character and transformation resources are warmed up in advance to reduce spikes on the first camera turn, bite and form change.
- Windows uses batched GPU skinning and limits the render queue. Small campus props are batched and cached. Animation, audio, pathfinding and visibility checks create fewer duplicate objects and allocate less memory per frame.
- Android reads the map, clothing corrections, Lin Cheng’s Alpha assets, sound effects and motion library from the package. Two outdated integrity values were corrected. Damaged or altered data is still rejected.
- Windows and Android share the cast, match logic and items. Android requires Android 9 or later on ARM64. Touch controls, rendering paths and texture compression differ, so the two platforms are not pixel-identical.
- The Android Spectator Edition uses a different application ID from the previous public non-spectator build and installs separately. Windows ships as a complete 7Z. The Android ZIP contains the original signed APK.

<a name="en-14"></a>

#### 14　What was already there and what is not included

- Public v0.9.59 already had six power zones, Easy/Normal/Hard, Xi You’s personal antidote and Alpha transformation, Xu Qingchuan’s human start, standing resistance for some characters, first- and third-person views, four inventory slots and three menu languages.
- This release does not include an infection suppressant, the experimental close-up face replacement for Lin Cheng or an experimental cast-wide model replacement.
- This list compares the two shipped versions. It excludes withdrawn experiments, test switches, repeated revisions and build caches. The file counts below are for reference, not a feature count.

[简体中文](#zh-cn)　·　[日本語](#ja)　·　[English](#en)　·　[15 · 94 files](#file-index)　·　[SHA-256](#checksums)

---

<a name="file-index"></a>

## 15 · 逐文件核对 / ファイル別の比較 / File comparison

对照 [v0.9.59](https://github.com/1449256968-dev/Qinglan-Nightfall/releases/tag/v0.9.59) 和 v0.9.62 实际打包使用的运行脚本：43 → 94，新增 51，调整 36，移除 0，相同 7。两个平台仅 `Boot55.cs` 的安卓音频恢复分支不同，表中按安卓输入计。数值为行数。这是成品下载仓库，不含游戏源码。

実際のビルドに使ったスクリプトは43本から94本に。追加51、変更36、削除0、同一7。プラットフォーム間の差は `Boot55.cs` のAndroid音声復旧処理のみです。表はAndroid版の行数を使用しています。このリポジトリは配布用で、ゲームのソースコードは含みません。

Runtime scripts used by the builds: 43 → 94, with 51 new, 36 changed, 0 removed and 7 unchanged. The only platform-specific input difference is Android audio recovery in `Boot55.cs`. The table uses Android line counts. This download repository does not include the game source.

<details>
<summary>94 份脚本 · 全94ファイル · All 94 files</summary>

| 文件 / ファイル / File | 状态 / 状態 / Status | v0.9.59 | v0.9.62 | + | − |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `ArmPose15.cs` | 新增 · 追加 · New | 0 | 234 | 234 | 0 |
| `Board.cs` | 调整 · 変更 · Changed | 119 | 135 | 31 | 15 |
| `Boot55.cs` | 调整 · 変更 · Changed | 52 | 165 | 117 | 4 |
| `CXYHuman21.cs` | 新增 · 追加 · New | 0 | 604 | 604 | 0 |
| `CampusFloor21.cs` | 新增 · 追加 · New | 0 | 203 | 203 | 0 |
| `CampusLux.cs` | 新增 · 追加 · New | 0 | 184 | 184 | 0 |
| `Carver.cs` | 调整 · 変更 · Changed | 66 | 113 | 50 | 3 |
| `Checks.cs` | 调整 · 変更 · Changed | 185 | 229 | 58 | 14 |
| `Coach.cs` | 相同 · 同一 · Same | 111 | 111 | 0 | 0 |
| `Combo15.cs` | 新增 · 追加 · New | 0 | 266 | 266 | 0 |
| `Contact.cs` | 调整 · 変更 · Changed | 173 | 201 | 51 | 23 |
| `ContactFit.cs` | 相同 · 同一 · Same | 28 | 28 | 0 | 0 |
| `ContactShellK.cs` | 新增 · 追加 · New | 0 | 272 | 272 | 0 |
| `Cover.cs` | 调整 · 変更 · Changed | 247 | 390 | 157 | 14 |
| `Dance29.cs` | 新增 · 追加 · New | 0 | 168 | 168 | 0 |
| `DeskSites20.cs` | 新增 · 追加 · New | 0 | 227 | 227 | 0 |
| `Detail20.cs` | 新增 · 追加 · New | 0 | 105 | 105 | 0 |
| `Detour.cs` | 相同 · 同一 · Same | 152 | 152 | 0 | 0 |
| `DoorSafety59.cs` | 调整 · 変更 · Changed | 108 | 125 | 27 | 10 |
| `DoorStrike16.cs` | 新增 · 追加 · New | 0 | 267 | 267 | 0 |
| `Ensemble.cs` | 调整 · 変更 · Changed | 196 | 273 | 84 | 7 |
| `Entry20.cs` | 新增 · 追加 · New | 0 | 101 | 101 | 0 |
| `EyeRoom16.cs` | 新增 · 追加 · New | 0 | 113 | 113 | 0 |
| `Fight13.cs` | 新增 · 追加 · New | 0 | 92 | 92 | 0 |
| `FloorRoutes.cs` | 相同 · 同一 · Same | 88 | 88 | 0 | 0 |
| `FootingK.cs` | 新增 · 追加 · New | 0 | 278 | 278 | 0 |
| `FormPass.cs` | 调整 · 変更 · Changed | 44 | 65 | 21 | 0 |
| `GaitAudio15.cs` | 新增 · 追加 · New | 0 | 48 | 48 | 0 |
| `Glance.cs` | 相同 · 同一 · Same | 76 | 76 | 0 | 0 |
| `GlyphRuns16.cs` | 新增 · 追加 · New | 0 | 420 | 420 | 0 |
| `HandRise15.cs` | 新增 · 追加 · New | 0 | 391 | 391 | 0 |
| `Hands17.cs` | 新增 · 追加 · New | 0 | 412 | 412 | 0 |
| `HeldMesh17.cs` | 新增 · 追加 · New | 0 | 154 | 154 | 0 |
| `Hud.cs` | 调整 · 変更 · Changed | 392 | 463 | 131 | 60 |
| `HumanGait59.cs` | 调整 · 変更 · Changed | 52 | 85 | 72 | 39 |
| `HumanStyleK.cs` | 新增 · 追加 · New | 0 | 55 | 55 | 0 |
| `IdleK02.cs` | 新增 · 追加 · New | 0 | 190 | 190 | 0 |
| `ImpactK.cs` | 新增 · 追加 · New | 0 | 259 | 259 | 0 |
| `Indoor20.cs` | 新增 · 追加 · New | 0 | 156 | 156 | 0 |
| `InfectedK.cs` | 新增 · 追加 · New | 0 | 91 | 91 | 0 |
| `Ink.cs` | 调整 · 変更 · Changed | 177 | 178 | 2 | 1 |
| `Intent.cs` | 调整 · 変更 · Changed | 413 | 642 | 313 | 84 |
| `ItemView13.cs` | 新增 · 追加 · New | 0 | 122 | 122 | 0 |
| `KimodoPair.cs` | 新增 · 追加 · New | 0 | 1074 | 1074 | 0 |
| `LCGrip60.cs` | 新增 · 追加 · New | 0 | 62 | 62 | 0 |
| `LCMother60.cs` | 新增 · 追加 · New | 0 | 378 | 378 | 0 |
| `Lens.cs` | 相同 · 同一 · Same | 67 | 67 | 0 | 0 |
| `Likeness.cs` | 调整 · 変更 · Changed | 118 | 144 | 27 | 1 |
| `Locale56.cs` | 调整 · 変更 · Changed | 737 | 892 | 162 | 7 |
| `Masonry.cs` | 调整 · 変更 · Changed | 179 | 278 | 118 | 19 |
| `MeasureK.cs` | 新增 · 追加 · New | 0 | 144 | 144 | 0 |
| `MistLights.cs` | 调整 · 変更 · Changed | 68 | 68 | 2 | 2 |
| `Motor.cs` | 相同 · 同一 · Same | 124 | 124 | 0 | 0 |
| `NightGame.cs` | 调整 · 変更 · Changed | 514 | 584 | 111 | 41 |
| `Outdoor20.cs` | 新增 · 追加 · New | 0 | 171 | 171 | 0 |
| `PackPath15.cs` | 新增 · 追加 · New | 0 | 36 | 36 | 0 |
| `PairPose15.cs` | 新增 · 追加 · New | 0 | 167 | 167 | 0 |
| `Periphery.cs` | 调整 · 変更 · Changed | 14 | 57 | 45 | 2 |
| `PerkRow16.cs` | 新增 · 追加 · New | 0 | 84 | 84 | 0 |
| `Perks16.cs` | 新增 · 追加 · New | 0 | 134 | 134 | 0 |
| `Phone55.cs` | 调整 · 変更 · Changed | 88 | 151 | 85 | 22 |
| `PortraitArchive.cs` | 新增 · 追加 · New | 0 | 283 | 283 | 0 |
| `Posting.cs` | 调整 · 変更 · Changed | 63 | 68 | 8 | 3 |
| `Powder17.cs` | 新增 · 追加 · New | 0 | 120 | 120 | 0 |
| `PowerLayout300.cs` | 新增 · 追加 · New | 0 | 139 | 139 | 0 |
| `Quad.cs` | 调整 · 変更 · Changed | 496 | 617 | 154 | 33 |
| `Reading.cs` | 调整 · 変更 · Changed | 52 | 52 | 3 | 3 |
| `Recorded15.cs` | 新增 · 追加 · New | 0 | 53 | 53 | 0 |
| `Rehearse.cs` | 调整 · 変更 · Changed | 77 | 77 | 2 | 2 |
| `Rescue.cs` | 调整 · 変更 · Changed | 144 | 154 | 31 | 21 |
| `ResistPose13.cs` | 新增 · 追加 · New | 0 | 87 | 87 | 0 |
| `Restock300.cs` | 新增 · 追加 · New | 0 | 83 | 83 | 0 |
| `Round.cs` | 调整 · 変更 · Changed | 653 | 706 | 109 | 56 |
| `School.cs` | 调整 · 変更 · Changed | 191 | 280 | 106 | 17 |
| `Session.cs` | 调整 · 変更 · Changed | 357 | 360 | 4 | 1 |
| `Shell15.cs` | 新增 · 追加 · New | 0 | 202 | 202 | 0 |
| `Soundscape.cs` | 调整 · 変更 · Changed | 263 | 256 | 34 | 41 |
| `Spring20.cs` | 新增 · 追加 · New | 0 | 83 | 83 | 0 |
| `Stage.cs` | 调整 · 変更 · Changed | 384 | 417 | 61 | 28 |
| `Standing59.cs` | 调整 · 変更 · Changed | 139 | 187 | 74 | 26 |
| `Step.cs` | 调整 · 変更 · Changed | 203 | 249 | 58 | 12 |
| `Studio.cs` | 调整 · 変更 · Changed | 231 | 264 | 55 | 22 |
| `Studio29.cs` | 新增 · 追加 · New | 0 | 93 | 93 | 0 |
| `Supplies13.cs` | 新增 · 追加 · New | 0 | 205 | 205 | 0 |
| `SupportHull21.cs` | 新增 · 追加 · New | 0 | 71 | 71 | 0 |
| `Toggle16.cs` | 新增 · 追加 · New | 0 | 29 | 29 | 0 |
| `TripoBody.cs` | 调整 · 変更 · Changed | 736 | 5019 | 4344 | 61 |
| `UseFrame17.cs` | 新增 · 追加 · New | 0 | 121 | 121 | 0 |
| `UseGesture17.cs` | 新增 · 追加 · New | 0 | 33 | 33 | 0 |
| `Viewer.cs` | 调整 · 変更 · Changed | 184 | 221 | 58 | 21 |
| `VoiceMix15.cs` | 新增 · 追加 · New | 0 | 212 | 212 | 0 |
| `Wardrobe.cs` | 调整 · 変更 · Changed | 125 | 223 | 102 | 4 |
| `WingPose15.cs` | 新增 · 追加 · New | 0 | 227 | 227 | 0 |
| `Zombie16.cs` | 新增 · 追加 · New | 0 | 90 | 90 | 0 |

</details>

---

<a name="checksums"></a>

## SHA-256

下载文件与解压后主文件分开列出。  
ダウンロードしたファイルと解凍後の実行ファイルは別々の値です。  
Hashes for the downloads and extracted files are listed separately.

```text
310c34740f2b47e9d7d072099b5191104cc4de41fc684a896512854a3f76853e  Qinglan-Nightfall-v0.9.62-Observer-Windows-x64.7z
ab6367467fc0873c9347247fa9a9ce270905a0a2051073be53a5f9f89252bcf3  Qinglan-Nightfall-v0.9.62-Observer-Android-arm64-APK.zip
26c97ee813c2411166319ac701be8888071059b04804d4f561af0b63e86e5e9a  青岚大学·长夜复电.exe
41ffdef315a98cc521f20e3b58eb20b52540860f4d16e0d7388ac3c316111008  青岚大学·长夜复电-含观察者版.apk
```
