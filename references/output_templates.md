# 输出模板（output_templates）

## 一、分镜表（主交付物）

| 镜头号 | 场次 | 景别/机位 | 时长 | 画面内容 | 情绪(时序+AU) | 台词/音效 | 备注 |
|---|---|---|---|---|---|---|---|
| S1-C1 | 场次1 | 特写/平视 | 3.5s | 他的脸：眼睛是干的，表情冷 | 隐忍怅然 \| onset 隐去→apex 0.3s 泄漏→offset 立刻收回 \| AU1(≤B)+AU43(一次) \| 克制留白：泄漏≤5% | 「老周？坐。」语气平 | 次要动作：桌下手指轻搓一次 |

规则：
- 景别/机位从 99 讲法 A 组取方案；情绪列必须含时序秒数 + AU（强度 ≤B 级）+ 表演原则约束。
- 时长按总时长决定镜头时长（悲伤 ≥4s、惊愕 ≤1.2s 等）。
- 备注列写次要动作（错开 0.5–1s，只做一次）与环境共振方案。

## 二、情绪标注卡（每节拍一张）

```
情绪名：压抑（愤怒×恐惧×抑制）
动因：他想拍桌但不能
抑制策略：不能让对方看到怒气
时序：onset 0.5–1s（想起来那一下）→ apex 持续 → offset 无（切走）
AU 外化（1–2 个，≤B 级）：AU4 眉下压 + AU23 唇收紧
次要动作：手掌抬起 3cm 又落回（错开 0.5s，只做一次）
镜头：中景（同时看到重心和手）
环境共振：桌面被压出声音
提示词片段：He starts to rise — his weight comes forward and his palm lifts three centimetres off the desk — then he stops himself and puts the hand back down. His breathing goes through his nose, harder each time, and his mouth stays shut.
锁死句：the camera stays locked; nothing else moves; holds completely still until the shot ends
```

## 三、镜头提示词模板（官方分段式）

```
0-3.5s: [情绪1，硬动作]，一开始她眼睛是干的，表情[冷/平静]
3.5-7s: [情绪2，必须加过渡动作：咽口水/抬眉毛/眼睛慢慢睁大]，后面的崩溃反应这时候还没出现
7-10s: [情绪3，最终反应]

运镜：The camera [类型] with [幅度] at [速度] toward...（≥10s 人物镜用 the camera does not move at all）
音色/语速/气息：写在台词前；呼吸声写进 overall_soundscape
台词：[Chinese] 老周？坐。
锁死句：the camera stays locked / nothing else moves / holds completely still until the shot ends
```

字数公式：快语速每秒 ×4 字（10s 上限 40 字）；慢语速每秒 ×3 字（30 字）。闭嘴停顿 0.5–1s 不算字数。

## 四、风格提示词模板（E 组画风变量）

```
画风：[极简主义/极繁主义/剪影/无线条/单色调] + [色板：赤橙黄绿青蓝紫可选]
构图：[大特写/远景/横向/纵向/正交投影/娃娃屋]
叙事：[倒叙/时态/闪回/似曾相识]（B 组，可选）
```

## 五、减法自检表（G 组）

| 抽掉的元素 | 故事是否仍成立 | 判定 |
|---|---|---|
| 没有冰箱 | 仍成立（日常感减弱） | 可删/弱化 |
| 没有杰西卡 | 仍成立 | 可删 |
| 没有马特 | 塌（主角消失） | 保留——关键场次 |

规则：抽掉才塌的才是关键场次，保留；仍成立的才可删。
