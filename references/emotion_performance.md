# 情绪表演知识库（emotion_performance）

> 来源：用户资料库「情绪」文档集（emotion_lib，2026-11-09 官方资料填充核实）。
> 铁律：**禁止只用情绪标签**。每个镜头情绪必须调取「时序曲线 + FACS AU + 表演原则」三件套。

## 一、时序曲线速查（onset / apex / offset）

官方定义（Ekman FACS Investigator's Guide, Frontiers in Psychology 2018）：
- **onset** = 从静止到平台
- **apex** = 平台（峰值）
- **offset** = 从平台到肌肉停止——**offset 比 onset 值钱**，收得干净观众才相信

三条使用规则：
1. **写秒数，不写「慢慢」「突然」**——有效 `reaches full extent at 3.5 seconds`，无效 `slowly`。
2. **总时长决定镜头时长**——悲伤要 4s 以上才成立。
3. **offset 必须拉长**，每条提示词结尾都要有锁死句（见 §五）。

| 情绪 | onset | apex | offset | 总时长 | 备注 |
|---|---|---|---|---|---|
| 真笑（Duchenne） | 0.5–0.75s | 0.5–2s | 0.8–2s | 0.5–4s（强愉悦可达 5s） | A 级实证；假笑更快、更短、更不对称 |
| 惊愕 | 0.08–0.15s | 0.2–0.6s | 0.3–0.8s | ≤1.2s | 超过就是呆滞 |
| 恐惧 | 0.15–0.3s | 0.6–1.5s | 0.5–1.2s | 1.5–3s | — |
| 厌恶 | 0.2–0.4s | 0.5–1.2s | 0.4–1s | 1–2s | — |
| 愤怒（爆发） | 0.15–0.3s | 1–3s | 0.8–2s | 2–5s | — |
| 愤怒（压抑） | 0.3–0.8s | 持续 | 无（切走） | 整镜 | 靠张力维持 |
| 悲伤 | 0.8–2s | 2–5s | 2–4s | 4–8s | 短于 3s 读成「不高兴」 |
| 隐忍怅然 | 隐去 | 0.3–0.5s（泄漏） | 立刻收回 | 整镜 | 泄漏占全镜 ≤5% |
| 强作平静 | 无 | 无 | 无 | 整镜 | 破口＝一次吞咽/眨眼 |

顺序先验：惊愕最短 < 恐惧/厌恶 < 愤怒 < 悲伤。

**官方分段写法**（写提示词时按时间锚点分段，情绪顺次发生、不叠加、不跳步）：

```
0-3.5s：[情绪1，硬动作]，一开始她眼睛是干的，表情[冷/平静]
3.5-7s：[情绪2，必须加过渡动作：咽口水/抬眉毛/眼睛慢慢睁大]，后面的崩溃反应这时候还没出现
7-10s：[情绪3，最终反应]
```

**字数 ↔ 秒数公式**（10s 上限）：快语速每秒 ×4 字（40 字）；慢语速每秒 ×3 字（30 字）。每次闭嘴停顿 0.5–1s，不算说话字数。

## 二、六类基础情绪（Ekman × FACS，官方组合已核实）

AU 强度五级：**A 痕迹 / B 轻微 / C 明显 / D 强烈 / E 极限**。写提示词翻译成可观察量，不写 AU 编码。

### 惊愕 Surprise ｜ AU1+2+5B+26
- 内核：对突发信息的强制中断，认知资源被瞬间征用——不是「惊讶地看」，是「动作被打断」。
- 面部：内眉抬 + 外眉抬 + 上睑抬 + 下颌下落（口部放松不绷）。与恐惧区别：恐惧整张脸是紧的，惊愕的脸是**松的**。
- 肢体：重心瞬间定住一两拍；手上动作停在半途（杯子停在半空）；吸气后屏住。
- 时序：onset 80–150ms（两帧内到顶）；apex 200–600ms；offset 300–800ms；总 ≤1.2s。
- 镜头：特写看眉眼下颌；中景看手停住；远景基本拍不出，只能用身体骤停。
- 环境共振：声音先断（抽掉环境音 0.3s）再给脸；不要配音乐重音。
- 翻车：AI 极易演成「慢慢睁大眼睛」——必须写「两帧内到达、然后停住」。
- 复用句：`On the word, his face snaps open in two frames — brows up, upper lids up, jaw drops and stays loose — then holds completely still for half a second before settling.`

### 悲伤 Sadness ｜ AU1+4+15
- 内核：不可挽回的丧失，方向「向内塌」；不是哭，是「力气被抽走」。
- 面部：内眉上抬（八字眉，最核心）+ 眉内侧下压 + 嘴角下拉 + 唇收紧；下巴起皱。
- 肢体：重心下沉；肩内扣；呼吸长而断续；手无力垂落。
- 时序：onset 0.8–2s（最慢）；apex 2–5s；offset 2–4s；总 4–8s，短于 3s 会像「不高兴」。
- 镜头：特写（内眉与嘴角）；中景（肩塌）；远景（坐下去）。
- 环境共振：光转冷、影子变长；雨声/远处车声。
- 翻车：AI 直接给「流泪脸」。5 秒镜头里只写内眉上抬和呼吸，哭留给更长镜头。
- 复用句：`The inner ends of his brows lift and draw together; his mouth corners pull down a little and stay there. He breathes in slowly and does not let it out.`

### 快乐 Happiness ｜ AU6+12（Duchenne）
- 内核：安全确认后的松弛；真笑与社交笑的分界线在**眼周**。
- 面部：颊抬（眼周皱、鱼尾纹）+ 嘴角上提 + 内眉微抬。**只有 AU12 是社交假笑**；仅约 20% 的人能自主控制 AU6。
- 肢体：呼气变长；肩落下来；**眼角先动、嘴后动**。
- 时序：onset 0.5–0.75s（真笑，慢）；apex 0.5–2s；offset 0.8–2s；总 0.5–4s。
- 镜头：特写（眼角）；中景（肩落）；远景（整个人松）。
- 环境共振：暖光偏一点；尘粒在光里飘得更慢。
- 翻车：AI 默认只拉嘴角（假笑）。必须写「眼周先皱、嘴角后动」且「慢」；写「大笑」直接变表情包。
- 复用句：`The corners of his eyes crease first, then the lip corners follow half a beat later; the smile builds slowly and fades even more slowly, leaving a trace on his face after the mouth has already relaxed.`

### 恐惧 Fear ｜ AU1+2+4+5+7+20+26
- 内核：对将要发生之事的预判性退缩，核心是「来不及」；身体先于判断做出撤退准备：僵住/逃/挡。
- 面部：眉整体上抬并靠拢 + 皱眉 + 上睑抬到露白 + 唇横向拉伸 + 下颌下落但**下巴是紧的**；眼球扫视加快。
- 肢体：重心后坐、下巴内收护喉；呼吸变浅变快；手指蜷起；肩往耳朵方向缩。
- 时序：onset 150–300ms；apex 0.6–1.5s；offset 0.5–1.2s；总 1.5–3s。
- 镜头：特写（眼白与唇线）；中景（护喉、后退半步）；远景（整个人往后缩，最有效）。
- 环境共振：窄空间、门缝、背后的声音；光比拉大。
- 翻车：AI 把恐惧演成「皱眉+张嘴」的愤怒脸。要点：眉是「抬起来再靠拢」，不是往下压；超过 4s 僵成表情包。
- 复用句：`His brows lift and pull together at the same time, the whites of his eyes showing; his lips stretch sideways and his chin tucks down toward his throat. He does not step back — only his weight shifts onto the back foot.`

### 厌恶 Disgust ｜ AU9+15+17
- 内核：对「不该进入身体/不该靠近」之物的排斥，含道德厌恶；不是讨厌对方，是想把对方从自己的空间里移出去。
- 面部：**鼻翼皱（AU9）为核心，没有鼻皱就没有厌恶** + 上唇抬 + 眉下压 + 嘴角下拉 + 下巴上推。
- 肢体：头后仰并侧偏（像躲气味）；上唇**单侧**抬起（不对称是活人感）；手背蹭鼻下。
- 时序：onset 200–400ms；apex 0.5–1.2s；offset 0.4–1s。
- 镜头：特写（鼻翼与上唇）；中景（头后仰+侧偏）；远景（转身）。
- 环境共振：浑浊空气、逆光尘埃、霉斑墙面。
- 翻车：AI 常丢掉 AU9，只剩「嫌弃地撇嘴」。必须点明鼻梁皱褶；单侧抬唇显著提升真实感。
- 复用句：`The bridge of his nose wrinkles first, then the upper lip lifts on one side only; his head tips back and turns a few degrees away, as if avoiding a smell.`

### 愤怒 Anger ｜ AU4+5+7+23
- 内核：边界被侵犯后的推进性情绪，方向「向前」；要么压（下颌紧、呼吸沉），要么爆（音量、前倾）。**压着的怒比爆的怒更贵**。
- 面部：眉下压并靠拢 + 上睑抬（瞪）+ 下睑收紧 + 唇收紧/唇压 + 下巴上推；鼻唇沟加深。
- 肢体：重心前移；手指压白、指节抵桌；鼻息变粗；颈侧筋浮起。
- 时序：爆发 onset 0.15–0.3s / 压抑 onset 0.3–0.8s；apex 1–3s；offset 0.8–2s；压怒可持续整镜。
- 镜头：特写（下颌与颈筋）；中景（前倾+手撑桌）；远景（起身）。
- 环境共振：逆光压暗半边脸；桌面被手掌压出声音。
- 翻车：AI 默认「皱眉+吼」脸谱化。压怒只给下颌、颈筋、指节三处动作，嘴不动；爆怒必须控制在一句台词内，超过 3s 变卡通。
- 复用句：`He does not raise his voice. His jaw muscles bunch once, the tendon at the side of his neck stands out, and his fingertips press white against the desk edge. Everything else stays still.`

### 轻蔑 Contempt ｜ R12A + R14A（不对称嘴角单侧上提）

## 三、复合情绪·含蓄类（漫剧主力）

含蓄情绪是主力，基础情绪是底色。条目结构：内核 → 面部（基线 AU0）→ 肢体 → 时序 → 镜头 → 环境 → 翻车 → 复用句。

### 压抑（愤怒×恐惧×抑制）｜ AU4+23+17
- 内核：想动但不能动；能量全堵在出口。演「没做成的那个动作」。
- 面部：眉下压 + 唇收紧（唇线变薄）+ 下巴上推；鼻息变粗但嘴闭死。
- 肢体：重心前移 2cm 又停住；手掌抬起 3cm 又落回；呼吸从鼻出，一次比一次重。
- 时序：onset 0.5–1s（能看到「想起来」那一下）；apex 持续；offset 无（镜头切走）。
- 镜头：中景最有效（同时看到重心和手）；特写只能拍鼻息与唇线。
- 翻车：AI 直接让他站起来或拍桌——那是「爆发」不是「压抑」。明确写「抬起到一半停住，再放回去」。
- 复用句：`He starts to rise — his weight comes forward and his palm lifts three centimetres off the desk — then he stops himself and puts the hand back down. His breathing goes through his nose, harder each time, and his mouth stays shut.`

### 隐忍怅然（悲伤×抑制×接受）｜ 基线 AU0
- 内核：知道结果不会改变，仍不肯写在脸上；情绪不外泄，只在换气瞬间漏一下。演的重点不是「忍」，是「维持正常」——维持不住的那 0.3 秒才是戏。
- 面部：泄漏点只有三处——内眉微抬（≤2 级）、嘴角下拉（单侧）、短暂闭眼（一次 0.4s 内）。禁止 AU6/AU12（一旦笑就变释然）。
- 肢体：重心不动；呼吸有一次「吸到一半停住」；手指在桌下轻搓；视线先落对方脸上再落桌面定住。
- 时序：onset 隐去；apex 就是那 0.3–0.5s 泄漏；offset 立刻收回中性。整镜 6–10s，泄漏只占 5%。
- 镜头：特写（泄漏点全在眉眼）；中景（呼吸与手）；远景不成立。
- 环境共振：光不动、声不动——环境越静，那 0.3 秒越响。切忌配乐推。
- 翻车：AI 一定「演」情绪——眉毛抬起来不放，或直接给苦笑。必须反向写：先「脸是平的」，再「只有一处动了 0.3 秒」，最后「回到平的」。
- 复用句：`His face stays completely neutral through the whole line. Only once, for about a third of a second, the inner end of one brow lifts and his eyes close; then everything returns to flat and stays there.`

### 强作平静（愤怒/恐惧×抑制×社会面具）｜ AU7+17，嘴上 AU25 微放松
- 内核：内在已经翻了，外在必须稳住；越稳越假，越假越紧。情绪全部转移到肌肉张力上——脸上没戏，脖子和手上全是戏。
- 面部：嘴刻意放松（唇不压），但下睑收紧、下巴微推；关键是「该皱的眉没皱」——缺失本身就是信号。
- 肢体：肩线刻意放平；颈侧筋浮起；手指在桌面摊平不动（越平越紧）；喉结吞一次。
- 时序：整镜维持，无 onset/apex；唯一破口是吞咽或一次眨眼，放在台词之间。
- 镜头：特写（颈筋与喉结）；中景（摊平的手）；远景（僵直坐姿）。
- 环境共振：固定机位、无风、无尘动——环境完全静止，人却绷着，反差即压力。
- 翻车：AI 把「平静」演成面无表情木偶，或反过来给绷脸怒。张力必须写在脖子、手、喉结三处，脸上一个字都不写。
- 复用句：`His face is deliberately smooth and his voice is level, but the tendon at the side of his neck is standing out, his hand lies flat and motionless on the desk, and he swallows once between the two sentences.`

### 其余含蓄条目要点
- **紧张**：局部泄漏（吞咽/眨眼/手指轻搓），整镜张力，泄漏 ≤5%。
- **怅惘**：视线「穿过」对方（对应 AU43 眼睑下垂）。
- **决心**：= 停止动作。全写正向动作，不写「不做什么」。
- **酸涩**：两个动作必须分开写（笑 0.3s / 收 0.4s / 转平 1s，总 1.5–2s）。
- **强忍**：`swallows hard, throat slides up and down, takes a deep breath, jawline tightens`。
- **快崩了**：`chin trembles, lips tremble, brows pull together upward, breath pushed out through the teeth`。

## 四、核心表演法则（三条，本剧画风全靠它）

### 法则一 · 克制留白
- 1–2 个 AU 外化，强度 ≤ B 级；动作幅度 ≤ 画面宽度 5%。
- offset 拉长，让情绪「落」完再切镜。
- 情绪镜 ≤10s（官方上限 15s），超长拆镜或用切分维持节奏。

### 法则二 · 次要动作
- 每镜加一处与台词无关的小事（手、道具、身体细节），四选一。
- 只做一次，不重复；错开主要情绪动作 0.5–1s。

### 法则三 · 镜头尺度
- 特写:中景:远景 幅度 ≈ 1:3:8。
- 竖屏 9:16 特写优先；全景只交代空间，不传递情绪。

## 五、官方七条硬约束 + 锁死原句

1. 情绪按时间锚点顺次发生，不允许同帧叠加两种强情绪。
2. 大情绪小外化：动作幅度 ≤ 画面宽度 5%。
3. 一次只允许 1–2 个 AU 外化，其余交给光影与机位。
4. offset 必须拉长，让情绪「落」完再切镜。
5. 次要动作错开 0.5–1s，只做一次，不重复。
6. 特写优先传递情绪，全景只交代空间。
7. 情绪镜 ≤10s，超长拆镜或用切分维持节奏。

**锁死句（每条提示词结尾必加）**：
- `the camera stays locked` / `nothing else moves` / `holds completely still until the shot ends`
- 情绪戏：`The camera holds a static shot, no cuts, no camera movement...`
- 画外音镜显式写：`his lips remain completely closed`

**运镜三段式**（类型+幅度+速度），如 `The camera pushes in with small amplitude at slow speed toward...`。
实测警告：Push In 小幅度慢速会破坏锁脸（NCC 0.889→0.468）；**≥10s 人物镜用 `the camera does not move at all`**。

## 六、调用顺序（写一条镜头提示词时）

1. 定动因（他想要什么）→ 斯坦尼条目
2. 定抑制策略（他不想让对方看到什么）→ 复合情绪条目
3. 查时序给秒数（§一）
4. 查 FACS 给 1–2 个 AU（强度 ≤ B 级，§二/§三）
5. 从官方硬动作词库抄动作（复用句）
6. 加一处次要动作（§四法则二）
7. 运镜用官方三段式
8. 音色/语速/气息写在台词前；呼吸声写进 overall_soundscape
9. 对照 10 条简化清单自检（§七）
10. 结尾加锁死句

**优先级**：00-官方硬动作词库与七条硬约束 > 09-核心表演法则 > 02 复合情绪 > 09 AI 翻车库 > 05 时序曲线 > 01/03/04。

## 七、认知偏差自检清单（写完提示词反向检查）

1. 有没有三个以上 AU 同时到顶？→ 有就是表情包，砍到 1–2 个。
2. 情绪是「瞬间出现」还是「已经在身上」？→ 瞬间出现＝假；改成「镜头开始时他已经在里面，我们只看到泄漏」。
3. 有没有给身体一件与台词无关的小事做？→ 没有就加一个次要动作，且只做一次。

## 八、神经链路四维度（互证层，简述）

- **通路**：情绪表情走边缘系/基底节/脑干锥体外系；随意表情走皮质核束锥体系——故真笑（AU6）不由随意系统产生，与 FACS 肌电互证。
- **时程**：惊跳眨眼 20–50ms（脑干三突触）→ 250–300ms 活动降低期 → 400–450ms 朝向反应启动，对应「两帧到顶、然后停住」。
- **肌肉支配**：额肌/眼轮匝肌/皱眉肌/颧大肌/上唇提肌/口角降肌/口轮匝肌由面神经 VII 支配，上睑提肌例外归动眼神经 III。
- **泄漏机制**：表情规则（display rules）下抑制状态微表情短促泄漏——即「隐忍」类表演的生理依据。
