# Stage two · The tone experiment

The same Dalbergia cochinchinensis Pipa, recorded from 2026-12-05 with a
Zoom H6.

Stage one recorded one dynamic level only, and that cannot answer whether the
force of the strike changes the timbre or only the loudness. Stage two fills
that in, and takes the stopped positions, the techniques and two pieces while
it is at it.

## The ten batches

| Batch | Content | Files | Length |
|---|---|---|---|
| `ZOOM0017/` | Four open strings at soft, medium and hard, three takes each — 36 notes; plus 15 s of room noise | 37 | 5.2 min |
| `ZOOM0020/` | Low, middle and high stopped positions on the first and second strings, three takes each | 19 | 2.6 min |
| `ZOOM0025/` | The same on the third and fourth strings | 18 | 2.5 min |
| `ZOOM0027/` | Tan-tiao, on the open string and over a scale | 3 | 1.6 min |
| `ZOOM0028/` | The wheel, on the open string and over a scale | 3 | 2.0 min |
| `ZOOM0029/` | Two pieces: Chunjiang Hua Yueye and Shimi Maifu | 3 | 1.8 min |
| `ZOOM0030/` | Strum and sweep, five of each | 11 | 0.8 min |
| `ZOOM0033/` | Push and pull on the first string, three of each | 6 | 0.2 min |
| `ZOOM0034/` | Push and pull on the second string, three of each | 6 | 0.2 min |
| `ZOOM0036/` | Push and pull on the first and second strings, as pairs | 12 | 0.3 min |

118 files in all, 17.3 minutes.

Each batch directory carries a `session.md` with the recording setup, the
announcement timeline, the splitting rule and the checks that were run on it,
and a `manifest.json` with the onset, the boundaries, the length, the peak and
the RMS of every file.

## 规格

全部 48 kHz / 24 bit / 立体声，未做归一化、降噪或任何处理，无削波。

麦克风朝向琴正面偏右 15 度，距面板约 50–60 厘米，全程固定未移动。录音机输入增益旋钮的刻度在各批次之间不同（ZOOM0017 是 7，其余是 6），每一批内全程固定。

## 把位落在一条干净的阶梯上

四个按弦位置在四根弦上完全一致：比空弦高五度、十二度、两个八度。报幕没报品号，这些位置是从录音里量出来的。

## 这一阶段量出来的三件事

The force of the strike changes the timbre and not only the loudness, it
changes the pitch, and it changes how fast a stopped note dies. The numbers
and what they did to the engine are in the README at the root of the
repository.

## 切分方式

多数批次是用带时间戳的语音转写取得报幕点，再在报幕结束后 1.5 秒起，取 20 ms RMS 包络，只认高于 −45 dBFS 的主峰。多数单音切为「主峰前 0.30 秒 → 主峰后 8.00 秒」，共 8.3 秒，尾音完整保留。

技法类的文件（弹挑、轮指、乐曲、扫拂）是一整段，不切分。推拉音按「推」与「拉」各自起音分开切。

## 与第一阶段的关系

第一阶段与第二阶段是同一把琴，但拨弦位置不同：第一阶段约 0.145 个发声音长，第二阶段约 0.18。两套参数各自在拟合它的那批上更好，互相套不上。两批的房间底噪一致，所以差别出在演奏上，不在录音设置。数值在仓库根目录的 README 里。

## 这些录音用在拟合的哪里

第二阶段是当前引擎里波导模型的参数来源：四弦的亮度、衰减速度、拨弦位置、梳状零点深度，以及三档力度各自的音色。逐次谐波的比较、衰减率的测量、以及合成器与录音的对照都基于这批。

---

# 第二阶段 · 音色试验

同一把交趾黄檀琵琶，录于 2026-12-05 起，Zoom H6 机内录音。

第一阶段只录了单一力度，这一点回答不了「拨弦的力度会不会改变音色」。第二阶段就是为了补上这一块，顺带把按弦位置、技法和乐句都录了。

## 十个批次

| 批次 | 内容 | 文件数 | 时长 |
|---|---|---|---|
| `ZOOM0017/` | 四根空弦轻、中、重各 3 次，共 36 音；另有 15 秒环境底噪 | 37 | 5.2 分 |
| `ZOOM0020/` | 子弦、中弦的低／中／高把位各 3 次 | 19 | 2.6 分 |
| `ZOOM0025/` | 老弦、缠弦的低／中／高把位各 3 次 | 18 | 2.5 分 |
| `ZOOM0027/` | 弹挑：空弦与音阶 | 3 | 1.6 分 |
| `ZOOM0028/` | 轮指：空弦与音阶 | 3 | 2.0 分 |
| `ZOOM0029/` | 乐曲：春江花月夜、十面埋伏 | 3 | 1.8 分 |
| `ZOOM0030/` | 扫弦与拂弦各 5 次 | 11 | 0.8 分 |
| `ZOOM0033/` | 一弦推、拉各 3 次 | 6 | 0.2 分 |
| `ZOOM0034/` | 二弦推、拉各 3 次 | 6 | 0.2 分 |
| `ZOOM0036/` | 一弦与二弦的推拉成对往返各 3 组 | 12 | 0.3 分 |

合计 118 个文件，17.3 分钟。

每个批次目录下有 `session.md`，写着当次的录音设置、报幕时间轴、切分口径与校验结果；`manifest.json` 记着每个文件的起音时刻、切分边界、时长、峰值与 RMS。

## 规格

全部 48 kHz / 24 bit / 立体声，未做归一化、降噪或任何处理，无削波。

麦克风朝向琴正面偏右 15 度，距面板约 50–60 厘米，全程固定未移动。录音机输入增益旋钮的刻度在各批次之间不同（ZOOM0017 是 7，其余是 6），每一批内全程固定。

## 把位落在一条干净的阶梯上

四个按弦位置在四根弦上完全一致：比空弦高五度、十二度、两个八度。报幕没报品号，这些位置是从录音里量出来的。

## 这一阶段量出来的三件事

力度改变音色、不只是改变音量；力度改变音高；力度改变按弦音的衰减速度。这三条的详细数字和它们对引擎的影响写在仓库根目录的 README 里。

## 切分方式

多数批次是用带时间戳的语音转写取得报幕点，再在报幕结束后 1.5 秒起，取 20 ms RMS 包络，只认高于 −45 dBFS 的主峰。多数单音切为「主峰前 0.30 秒 → 主峰后 8.00 秒」，共 8.3 秒，尾音完整保留。

技法类的文件（弹挑、轮指、乐曲、扫拂）是一整段，不切分。推拉音按「推」与「拉」各自起音分开切。

## 与第一阶段的关系

第一阶段与第二阶段是同一把琴，但拨弦位置不同：第一阶段约 0.145 个发声音长，第二阶段约 0.18。两套参数各自在拟合它的那批上更好，互相套不上。两批的房间底噪一致，所以差别出在演奏上，不在录音设置。数值在仓库根目录的 README 里。

## 这些录音用在拟合的哪里

第二阶段是当前引擎里波导模型的参数来源：四弦的亮度、衰减速度、拨弦位置、梳状零点深度，以及三档力度各自的音色。逐次谐波的比较、衰减率的测量、以及合成器与录音的对照都基于这批。
