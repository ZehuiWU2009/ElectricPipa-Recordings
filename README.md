# ElectricPipa recordings

Recordings of my own Pipa, used to fit the physical model in
[ElectricPipa](https://github.com/ZehuiWU2009/ElectricPipa).

The instrument is a single Dalbergia cochinchinensis Pipa. Everything here
was recorded on it with a Zoom H6 at 48 kHz, 24 bit, stereo, with no
normalisation, denoising or other processing applied to the files.

## How the repositories fit together

| Repository | What it is | What it takes from here |
|---|---|---|
| `ElectricPipa-Recordings` (this repository) | The measurement source: 265 cut wav files, three stages, CC BY 4.0 | — |
| [ElectricPipa](https://github.com/ZehuiWU2009/ElectricPipa) | The iOS app, its real-time engines and the 3DGS viewer | Stages 1–2 fitted the waveguide and the app's measured modal engine; stage 3 is not shipped in the app |
| [ElectricPipa-Modal](https://github.com/ZehuiWU2009/ElectricPipa-Modal) | My modal-fitting and attack-enhancement work: two fitted kits (`ElectricPipaKit` 1.x and 2.0.0) plus the offline attack-enhancement experiments | Stage 3 only (ZOOM0041–0046). The 2.0.0 kit and the experiments study the separate `ElectricPipaKit-2.0.0` kit, **not** the app's shipped engine, and nothing in them is merged back into the app or changes this dataset |

The stage-3 splits are the common input to the `ElectricPipaKit-2.0.0` fitting
and to the attack-enhancement experiments in `ElectricPipa-Modal`: 131 single
notes plus one room file at 11 positions, with 44 measured anchors. The app's current engine is a different voice, fitted
from stages 1–2 and playing recorded-note anchors.

## The three stages

The recordings were made in three stages, and the repository is organised the
same way.

| | Stage | Content | Files | Length |
|---|---|---|---|---|
| 1 | `stage-1-check/` | Room noise and the four open strings at one dynamic level, three takes each | 15 wav | 10.1 min |
| 2 | `stage-2-tone/` | The four open strings at three levels of force, three stopped positions per string, techniques and pieces | 118 wav | 17.3 min |
| 3 | `stage-3-position/` | A clean run through the position ladder, all four strings at each position, from the open strings to position 24 | 132 wav | 17.2 min |

265 audio files, 744 MB. Together with the session notes, the manifests and
the stage notes, the repository holds 305 files.

**Stage one was a check on the recording conditions.** Four open strings at
one dynamic level, each struck three times, in three separate takes of the
same set. Its job was to confirm that the microphone placement, the room and
the gain were right before anything else was recorded, and to give the first
look at what the instrument does.

**Stage two was the tone experiment.** It covers, in order:

| | Content | Files |
|---|---|---|
| `ZOOM0017/` | Four open strings at soft, medium and hard, three takes each — 36 notes | 37 |
| `ZOOM0020/`, `ZOOM0025/` | Three stopped positions on each string, three takes each — 36 notes | 37 |
| `ZOOM0027/` | Tan-tiao, on the open string and over a scale | 3 |
| `ZOOM0028/` | The wheel, on the open string and over a scale | 3 |
| `ZOOM0029/` | Two pieces: Chunjiang Hua Yueye and Shimi Maifu | 3 |
| `ZOOM0030/` | Strum and sweep, five of each | 11 |
| `ZOOM0033/`, `ZOOM0034/` | Push and pull on the first and second strings | 12 |
| `ZOOM0036/` | Push and pull on the first and second strings, as pairs | 12 |

Each of the ten directories carries its own `session.md` with the recording
setup, the splitting rule and the measurements taken from it, and a
`manifest.json` with the onset, the boundaries, the length, the peak and the
RMS of every file.

**Stage three was the position ladder.** Six batches in ZOOM0041–ZOOM0046 walk
from the open strings through the stopped positions to position 24, all four
strings at each stop, three notes per string. The higher positions are the
densest set of samples of how a stopped note dies away. Three takes that the
player left out are not in the set: an incomplete group at the end of 0041,
the first take of the fourth string at position 15 in 0044, and a spoiled note
at the end of 0045. The room file is from the head of 0044. Gain 7 was used
again, but these are single notes rather than sweeps, and none of the six
batches clipped.

The string numbers in the file names run from thin to thick: `s1` is the Zi
string at 220.00 Hz, `s4` is the Chan string at 110.00 Hz. The engine numbers
them the other way round, so `s1` is string 3 there and `s4` is string 0.

## What the recordings were used for

The waveguide model in the app is fitted from them. Four things came out of
the measurements, and each one changed the engine.

**The brightness, the decay rate, the pluck point and the body filter are
per string, not shared.** They were fitted on the open strings of stage one,
and refined on stage two.

**The force of the strike changes the timbre and not only the loudness.** On
the Zi string a soft and a medium pluck both put their strongest partial at
the fourth harmonic, but a hard pluck moves it to the third and lifts the
fifth and sixth by up to 13 dB. The attacks of the three levels are nearly
identical and the three settle into different spectra afterwards, so the
difference is in the note rather than in the stroke. The engine therefore
carries a brightness, a pluck point and a comb-notch depth per string and per
force level.

**A harder stroke pulls the string up in pitch.** It happens on every string
and it grows as the string gets thinner: a quarter of a semitone on the Zi
string, an eighth on the Chan string.

**A stopped note dies faster than the open string it comes from**, in a ratio
that follows the logarithm of the position rather than the position itself,
because what sets the rate is the tension in the string and not how much of
it is left to speak. A note a fifth above the open string falls about 1.2
times as fast, a twelfth about 1.35 times and two octaves about 1.6 times.

## The three stages do not all fit each other

The pluck point moved between the stages, from about 0.145 of the speaking
length in the first to about 0.18 in the second. The comb notch that the
pluck point carves is deep enough that each set of parameters is better on
the session it was measured in: on the stage one takes the first parameters
score 72.0 and the second 84.5, on the stage two takes 88.7 and 42.0.

The room noise is the same in both, so the difference is in the playing and
not in the recording setup. The engine uses the stage two parameters, since
they are the more recent playing and they carry the force levels and the
stopped notes as well.

## What is not here

The original recordings are not in this repository. Each one holds an
announcement spoken before every group of notes, and those are not mine to
publish. The cut files start after the announcement and the announcement does
not appear in them: measured over the envelope of the cut files, the largest
ripple is 15 dB, where the announcements measure 22 to 26 dB, and no file
shows both the ripple and the low-frequency concentration that a voice
leaves behind.

The stage one files are the ones that were cut by the timestamps of the
announcements and hold three notes each. The stage two files were cut into
single notes, mostly by finding the peak of a 20 ms RMS envelope and taking
0.30 s before it and 8.00 s after it. Stage three did the same on onsets
detected from the envelope, and assigned the position to a whole group of
twelve by harmonic matching rather than reading the fundamental of each note:
the fundamental is often masked by the second and third partials, which would
put the position one or two octaves too high.

Also absent are the fitting artefacts and the listening comparisons; they
belong on the code and research side. Attack-related intermediate data and
comparison clips live in `ElectricPipa-Modal`, not here.

## Licence

CC BY 4.0. See `LICENSE`.

---

# ElectricPipa 录音

我自己那把琵琶的录音，用来拟合
[ElectricPipa](https://github.com/ZehuiWU2009/ElectricPipa) 里的物理模型。

乐器是一把交趾黄檀琵琶，全部录音用 Zoom H6 录制，48 kHz、24 bit、立体声，文件未做归一化、降噪或任何其他处理。

## 三个仓库之间的关系

| 仓库 | 定位 | 从本库取用什么 |
|---|---|---|
| `ElectricPipa-Recordings`（本仓库） | 实测来源：265 个切分 wav、三个阶段，CC BY 4.0 | — |
| [ElectricPipa](https://github.com/ZehuiWU2009/ElectricPipa) | iOS App、实时合成内核与三维泼溅观琴页 | 阶段一、二用于拟合波导与 App 的实测模态音色；阶段三不随 App 发布 |
| [ElectricPipa-Modal](https://github.com/ZehuiWU2009/ElectricPipa-Modal) | 我的模态拟合与起音增强工作：两代拟合套件（`ElectricPipaKit` 1.x 与 2.0.0）加上离线起音增强实验 | 只用阶段三（ZOOM0041–0046）；2.0.0 套件与起音实验的研究对象是独立的 `ElectricPipaKit-2.0.0` 参数包，**不是** App 当前内核，成果不回灌 App，也不改动本数据集 |

阶段三的切分文件同时是 `ElectricPipaKit-2.0.0` 拟合与 `ElectricPipa-Modal` 起音实验的共同输入：11 个把位、131 个单音加 1 个环境音，其中 44 个实测锚点。App 当前音色是另一条线，由阶段一、二拟合并直接播放其中的录音锚点。

## 三个阶段

录音分三个阶段做的，仓库也按这个组织。

| | 阶段 | 内容 | 文件数 | 时长 |
|---|---|---|---|---|
| 一 | `stage-1-check/` | 底噪加四根空弦单一力度，每弦三次，三套重复 | 15 wav | 10.1 分钟 |
| 二 | `stage-2-tone/` | 四根空弦三档力度、每弦三个按弦位置、技法与乐句 | 118 wav | 17.3 分钟 |
| 三 | `stage-3-position/` | 沿把位阶梯完整走一遍，每个把位四根弦都弹到，从空弦到品24 | 132 wav | 17.2 分钟 |

音频 265 个，744 MB。加上各批的录制记录、切分清单和阶段说明，仓库里一共是 305
个文件。

**第一阶段是试录检查。** 四根空弦单一力度，每弦弹三次，同一组录三套。它要确认的是麦克风摆位、房间和增益对不对，确认之后才录别的，同时也是第一次看到这把琴的声音。

**第二阶段是音色试验。** 按顺序覆盖：

| | 内容 | 文件数 |
|---|---|---|
| `ZOOM0017/` | 四根空弦轻、中、重各 3 次，共 36 音 | 37 |
| `ZOOM0020/`、`ZOOM0025/` | 每根弦低、中、高三个按弦位置各 3 次，共 36 音 | 37 |
| `ZOOM0027/` | 弹挑，空弦与音阶 | 3 |
| `ZOOM0028/` | 轮指，空弦与音阶 | 3 |
| `ZOOM0029/` | 两首乐曲：春江花月夜、十面埋伏 | 3 |
| `ZOOM0030/` | 扫弦与拂弦各 5 次 | 11 |
| `ZOOM0033/`、`ZOOM0034/` | 一弦与二弦的推、拉 | 12 |
| `ZOOM0036/` | 一弦与二弦的推拉，成对往返 | 12 |

十个目录各自带 `session.md`，写着录音设置、切分口径和从这批录音里量出的结果；`manifest.json` 记着每个文件的起音时刻、切分边界、时长、峰值与 RMS。

**第三阶段是把位阶梯。** ZOOM0041–0046 六批从空弦走到品24，每个把位四根弦都弹到、每弦三音。高把位是按弦音衰减最密的一组取样。口述不要的三处没有纳入：0041 末尾不成组的一弦三相5、0044 品15 四弦的第一个音、0045 末尾弹坏的 1 音。环境音取自 0044 开头。这批仍用刻度 7，但只有单音弹挑、没有扫弦，六批全部零削波。

文件名里的弦号由细到粗：`s1` 是子弦 220.00 Hz，`s4` 是缠弦 110.00 Hz。引擎里的编号方向相反，`s1` 在那边是 string 3，`s4` 是 string 0。

## 这些录音用在拟合的哪里

App 里的波导模型是从它们拟合出来的。测量结果有四件事，每一件都改了引擎。

**亮度、衰减速度、拨弦位置和琴体滤波是每弦各自的，不是共用一套。** 这些值先在第一阶段的空弦上定下来，第二阶段再修正。

**拨弦的力度改变音色，不只是改变音量。** 子弦上轻拨与中拨的最强分音都在第四谐波，重拨却把它挪到第三谐波，第五和第六谐波相对抬起来最多 13 dB。三档的音头几乎一样，之后才各自稳定成不同的频谱，所以差别在音本身，不在那一拨。因此引擎里每根弦、每档力度各有一套亮度、拨弦位置和梳状零点深度。

**拨得重会把弦拉紧，音高随之上升。** 四根弦都如此，越细的弦越明显：子弦约四分之一音程，缠弦约八分之一。

**按弦音比空弦衰减得快**，速度跟把位的对数成正比，而不是跟把位本身成正比，因为决定它的是弦的张力，不是还剩多长一段在响。比空弦高五度的音约快 1.2 倍，十二度约 1.35 倍，两个八度约 1.6 倍。

## 三个阶段的参数不完全通用

两次录音的拨弦位置不同，第一阶段约 0.145 个发声音长，第二阶段约 0.18。拨弦位置刻出的梳状零点太深，两套参数各自在拟合它的那批上更好：第一阶段那批上第一批参数得 72.0、第二批得 84.5，第二阶段那批上则是 88.7 和 42.0。

两批的房间底噪一致，所以差别出在演奏上，不在录音设置。引擎用的是第二阶段的参数，因为它既是较近的演奏，也带了力度层和按弦音。

## 这里没有什么

原始录音不在这个仓库里。每份原件在每组弹奏前都有一段报幕，那不是可以公开的东西。切分后的文件从报幕结束之后开始，报幕不在其中：量切分文件的包络起伏，最大是 15 dB，而报幕实测是 22 到 26 dB；而且没有一个文件同时具备语音会留下的包络起伏与低频集中。

第一阶段的文件是按报幕时间戳切出来的，每份装着三个音。第二阶段的文件切成了单音，多数是用 20 ms RMS 包络找主峰，取主峰前 0.30 秒到主峰后 8.00 秒。第三阶段同样按包络起音切分，但品号是对每 12 个音一整组做谐波匹配定出来的，而不是逐音读主频——基频常被二、三次谐波盖过，逐音读会把品号读高一到两个八度。

拟合过程的中间产物与试听对比文件也不在这里，它们属于代码与研究侧；起音相关的中间数据与对比音频在 `ElectricPipa-Modal`。

## 许可

CC BY 4.0，见 `LICENSE`。
