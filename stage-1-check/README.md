# Stage one · The check

Three takes of the same set, recorded on 2026-11-15 with a Zoom H6, on one
Dalbergia cochinchinensis Pipa.

The original files are ZOOM0004 / ZOOM0006 / ZOOM0007. They were cut at the
timestamps of the announcements into `take1` / `take2` / `take3`, five files
each: a stretch of room noise, and the four open strings struck three times
at one dynamic level.

This stage was a check on the recording conditions: where the microphone
stands, how loud the room is, whether the gain is right. Everything after it
was recorded once that was settled.

## 目录

```
take1/  take2/  take3/
    pipa01_room.wav              环境底噪，15 秒
    pipa01_s4_open_tan_medium.wav    第四弦（缠弦，最粗，110.00 Hz）
    pipa01_s3_open_tan_medium.wav    第三弦（老弦，146.83 Hz）
    pipa01_s2_open_tan_medium.wav    第二弦（中弦，164.81 Hz）
    pipa01_s1_open_tan_medium.wav    第一弦（子弦，最细，220.00 Hz）
```

每个弹奏文件里是三次独立的拨弦，没有切分。

## 规格

48 kHz / 24 bit / 立体声，未做归一化、降噪或任何处理。全部 15 个文件零削波。

麦克风距琴面约 35 cm，麦克风型号与朝向在录制时未记录。底噪 peak −49 至 −57 dBFS，RMS 约 −72 至 −75 dBFS。

## 弦号

文件名里的 `s1`–`s4` 是实际第一至第四弦，由细到粗。程序内部编号方向相反：`s1` 对应 string 3，`s4` 对应 string 0，不要按数字大小直接对齐。

定弦为 A2 / D3 / E3 / A3。第一弦与第四弦相差正好一个八度（220 / 110 = 2），这是拟合时的自检判据。

## 一处异常

`take3` 的第一弦弹了四次，其余十一个弹奏段都是三次。四个主峰幅度相当，不是余音反射。拟合时可以取前三次，也可以四次都当样本。

## 这些录音用在拟合的哪里

第一阶段是最初的校准样本。四弦的亮度、衰减速度、拨弦位置和琴体滤波都是先在这里定下来的：这一批只有单一力度，音色试验的那批补上之后，第一阶段仍然作为重复样本用于判断拟合的稳定性。

第二阶段用同一把琴，但在拨弦位置上与第一阶段不同，两批的参数不通用。详见仓库根目录的说明。

---

# 第一阶段 · 试录检查

同一把交趾黄檀琵琶的三套重复样本，录于 2026-11-15，Zoom H6 机内录音。

原始录音文件是 ZOOM0004 / ZOOM0006 / ZOOM0007，按英文报幕的时间戳切分成 `take1` / `take2` / `take3` 三个目录，每套五个文件：一份环境底噪，加四根空弦各一次中力度弹奏、每串三下。

这一阶段的目的就是检查录音条件：麦克风摆在哪、房间底噪多高、增益刻度对不对。确认之后才录后面的内容。

## 目录

```
take1/  take2/  take3/
    pipa01_room.wav              环境底噪，15 秒
    pipa01_s4_open_tan_medium.wav    第四弦（缠弦，最粗，110.00 Hz）
    pipa01_s3_open_tan_medium.wav    第三弦（老弦，146.83 Hz）
    pipa01_s2_open_tan_medium.wav    第二弦（中弦，164.81 Hz）
    pipa01_s1_open_tan_medium.wav    第一弦（子弦，最细，220.00 Hz）
```

每个弹奏文件里是三次独立的拨弦，没有切分。

## 规格

48 kHz / 24 bit / 立体声，未做归一化、降噪或任何处理。全部 15 个文件零削波。

麦克风距琴面约 35 cm，麦克风型号与朝向在录制时未记录。底噪 peak −49 至 −57 dBFS，RMS 约 −72 至 −75 dBFS。

## 弦号

文件名里的 `s1`–`s4` 是实际第一至第四弦，由细到粗。程序内部编号方向相反：`s1` 对应 string 3，`s4` 对应 string 0，不要按数字大小直接对齐。

定弦为 A2 / D3 / E3 / A3。第一弦与第四弦相差正好一个八度（220 / 110 = 2），这是拟合时的自检判据。

## 一处异常

`take3` 的第一弦弹了四次，其余十一个弹奏段都是三次。四个主峰幅度相当，不是余音反射。拟合时可以取前三次，也可以四次都当样本。

## 这些录音用在拟合的哪里

第一阶段是最初的校准样本。四弦的亮度、衰减速度、拨弦位置和琴体滤波都是先在这里定下来的：这一批只有单一力度，音色试验的那批补上之后，第一阶段仍然作为重复样本用于判断拟合的稳定性。

第二阶段用同一把琴，但在拨弦位置上与第一阶段不同，两批的参数不通用。详见仓库根目录的说明。
