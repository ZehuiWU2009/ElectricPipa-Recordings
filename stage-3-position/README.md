# Stage three · The position ladder

The same Dalbergia cochinchinensis Pipa, recorded on 2026-12-16 with a Zoom
H6 at gain 7, 60 cm from the instrument and 5–10 degrees off the front axis,
with celluloid picks.

Stage one checked the recording conditions and stage two worked through force,
stopped positions and techniques. Stage three fills in one thing the earlier
sessions did not have: a single clean run through the position ladder, with all
four strings played at each position in a fixed order.

## The six batches

| Batch | Content | Notes |
|---|---|---|
| `ZOOM0041/` | Open strings, four strings × three takes | 12 |
| `ZOOM0042/` | Xiang5, position 1, position 3, position 6 | 48 |
| `ZOOM0043/` | Position 9 | 12 |
| `ZOOM0044/` | Positions 12, 15 and 18; the fourth string at 15 has two notes | 35 |
| `ZOOM0045/` | Position 21 | 12 |
| `ZOOM0046/` | Position 24 | 12 |

131 single notes in all, plus one room file from ZOOM0044, 17.2 minutes of
audio.

Each announcement is followed by the four strings in order, three notes per
string. An announcement may introduce more than one position in the same file.
The room file is the head of ZOOM0044 from 5 to 38 seconds: that stretch is
flat and free of the nearby voice that enters the matching stretch of
ZOOM0041 at 24–26 seconds. It sits at the root of this directory as
`pipa01_room.wav`, shared by all six batches rather than filed under ZOOM0044.

Each batch directory carries a `session.md` with the recording setup, the
splitting rule and the checks, and a `manifest.json` with the onset,
boundaries, length, string and position of every file.

## 规格

全部 48 kHz / 24 bit / 立体声，未做归一化、降噪或任何其他处理。六批全部零削波，峰值 −4 到 −14 dBFS，底噪约 −75 dBFS。同样用增益刻度 7，但这批只有单音弹挑、没有扫弦，所以不像含扫弦那一批会削顶。

## 定品方法

琵琶的基频常被二、三次谐波盖过，逐音读主频会把品号读高一到两个八度。所以每 12 个音按一组处理，组内是 s1/s2/s3/s4 各三音，在合法半音集合上做等权谐波匹配给整组打分，让未解释的谱峰罚分，再结合报幕定出品号。ZOOM0046 实测音高比标准定弦推算高约半音，系琴实际定弦略高，品号仍按报幕记作品24。

## 切分与取舍

每音切「起音前 0.30 秒 → 起音后 8.00 秒」，下一音更近时缩到其前 0.50 秒。

三处按口述删掉：ZOOM0041 末尾的相5 只有一弦三音、不成整组，相5 用 ZOOM0042 的完整组；ZOOM0044 品15 四弦第一个音不要，只留「四弦从现在这一声开始」之后的 2 音；ZOOM0045 末尾多出的 1 音弹坏、口述不要。

## 与前两阶段的关系

这一阶段对着更高的把位走完整条阶梯，和第一、第二阶段的拨弦位置与演奏都不相同。它是当前实测模态音色的取样来源之一：位置越高，同一个音衰减越快，这个关系在这一阶段有最密的一串取样点。

数值与它们对引擎的影响写在仓库根目录的 README 里。

---

# 第三阶段 · 把位阶梯

同一把交趾黄檀琵琶，录于 2026-12-16，Zoom H6 机内录音，增益刻度 7，距琴 60 厘米，正面偏右 5–10 度，赛璐璐义甲。

第一阶段确认录音条件，第二阶段走过力度、把位与技法。第三阶段补上前几次没有的一件事：沿把位阶梯完整走一遍，每个把位按固定顺序把四根弦都弹到。

## 六个批次

| 批次 | 内容 | 音数 |
|---|---|---|
| `ZOOM0041/` | 空弦，四弦各 3 音 | 12 |
| `ZOOM0042/` | 相5、品1、品3、品6 | 48 |
| `ZOOM0043/` | 品9 | 12 |
| `ZOOM0044/` | 品12、15、18；品15 四弦只留 2 音 | 35 |
| `ZOOM0045/` | 品21 | 12 |
| `ZOOM0046/` | 品24 | 12 |

合计 131 个单音，另有 ZOOM0044 的 1 个环境音，17.2 分钟。

每次报幕后按 1-2-3-4 弦顺序弹，每根弦 3 音；一个文件里可能连着多个品。环境音取 ZOOM0044 开头 5–38 秒，这段平稳、没有 ZOOM0041 同段在 24–26 秒闯入的近处人声。环境音作为 `pipa01_room.wav` 放在本阶段根目录，六批共用，不塞在 ZOOM0044 目录下。

每个批次目录下有 `session.md`，写着录音设置、切分口径与校验；`manifest.json` 记着每个文件的起音时刻、切分边界、时长、弦号与品号。
