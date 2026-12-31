# dsh-voice-transcribe

[English](README.en.md) | 简体中文

[安装](#安装) · [配置示例](cordis.patch.yml) · [转写脚本](py/transcribe.py) · [测试](#测试) · [许可证](LICENSE)

Local speech-to-text for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): SILK decoding and offline SenseVoice int8 inference.

给 dsh 用的本地语音/视频转写插件，重点处理 QQ / 微信语音文件的格式兼容与本地推理。

## 设计与取舍 · Design decisions

- **文件头识别**：SILK 可能使用 .amr 扩展名；处理 QQ 的额外前缀字节，借助 pilk 解码 PCM 并封装 WAV。详见 [SILK 笔记](docs/silk-notes.md)。
- **单一推理引擎**：SenseVoice（sherpa-onnx int8）；没有 Whisper 回退开关。
- **本地文件边界**：插件不接收 URL，不承担网络下载；子进程便于处理超时。视频只转音轨。

## 历史本地测试 · Historical benchmark

原仓库记录：14 核 CPU，单条 1.7 秒真实群语音，SenseVoice 输出与 QQ 官方转写一致。以下是历史样本结果，**不是通用速度或准确率保证**。

| 指标 | SenseVoice int8 | whisper-medium（历史对比） |
| --- | --- | --- |
| 模型体积 | 239 MB | 约 1.5 GB |
| 模型加载 | 约 0.9 s | 约 1.6 s |
| 单条 1.7 s 样本推理 | 约 0.1 s | 5–8 s |
| SILK 解码 | 约 0.2 s / 条 | — |

运行 `npm test` 检查插件接线和 SILK 处理；缺少可选依赖或模型时请检查 SKIP，不能把退出码 0 当成全部通过。

## 同类方案与边界

官方 QQ 机器人接口可提供识别文字（asr_refer_text）；本插件主要解决需要独立处理本地媒体的场景。桌面麦克风输入可比较 [voice-input](https://github.com/likhonmain/voice-input)。

## 安装

**1. 装插件**

```bash
dsh plugin --profile web add github:JackZo400/dsh-voice-transcribe
```

**2. 装 Python 那半边**（装在 `pythonPath` 指的那个解释器里）

```bash
python3 -m pip install -r py/requirements.txt
```

如果 `pilk` 需要从源码构建，请准备 C 编译器和 Python 开发头文件。本次在 Linux 上使用 GCC 构建了 `pilk 0.2.4`。

**3. 系统里要有 ffmpeg**（非 SILK 的音频/视频靠它转码）

**4. 下 SenseVoice 模型**（约 163 MB 的压缩包，解开是 239 MB 的 int8 模型）

```bash
curl -LO https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17.tar.bz2
tar xjf sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17.tar.bz2
```

解出来的 `sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17/` 就是模型目录，
里面要有 `model.int8.onnx` 和 `tokens.txt`。**放哪都行**，但要写进配置的 `modelDir`
（或环境变量 `AILIN_ASR_SV_DIR`）——代码里没有任何写死的路径。
这个模型认中文（普通话）/ 英文 / 日文 / 韩文 / 粤语五种语言，
想换别的版本看 [sherpa-onnx 的模型发布页](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models)。

## 配置

```yaml
- insert:
    - id: voice-transcribe
      name: dsh-voice-transcribe
      config:
        pythonPath: python3        # 装了上面那些包的解释器
        # scriptPath: ''           # 留空 = 用包内自带的 py/transcribe.py
        modelDir: /path/to/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17
        maxSeconds: 120            # 只转前 N 秒
        language: auto             # auto / zh / en / ja / ko / yue
        fix: ''                    # 专有名词纠错表，见下
        maxFiles: 4                # 一次最多转几个（模型只加载一次）
```

**`modelDir`（或环境变量 `AILIN_ASR_SV_DIR`）**：模型目录在哪由你说了算，代码不猜路径。
没配的话转写会明确报「没给 SenseVoice 模型目录」，不会静默失败。

**`fix`（或环境变量 `AILIN_ASR_FIX`）**：专有名词纠错表。SenseVoice **没有词表接口**
（whisper 的 `initial_prompt` 那种），名字听岔了只能在结果上纠一道。格式 `错=对,错=对`：

```yaml
fix: '小张=张三,星海=星海项目'
```

表是**从左往右**替换的，短词会吃掉长词的前缀——**长的写前面**。
默认是**空表**：谁的名字谁自己填。

## 用法

### 在 dsh 里（Agent 自己调）

装好之后 Agent 多一个工具 `transcribe_media`：

```
把 /tmp/voice.amr 转成文字
```

返回每个文件一条结果：`file` / `ok` / `text` / `language` / `duration`。

一次也可以给多个文件——**模型只加载一次**，批量比一个个转快得多。

别的插件想用，可以调服务：

```js
const svc = ctx.get('voiceTranscribe')
const { results } = await svc.transcribe(['/tmp/voice.amr'])
```

### 单独用（不需要 dsh）

只要 SILK 解码：

```bash
python py/silk.py --check voice.amr        # 先看看是不是 SILK
python py/silk.py voice.amr --out-dir out/ # → out/voice.wav（16k 单声道）
```

要转写：

```bash
python py/transcribe.py zh.wav --language zh --model-dir /path/to/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17
# {"file": "zh.wav", "dur": 5.59, "ok": true, "text": "开饭时间早上9点至下午5点。", "engine": "sensevoice", "lang": "zh", "sec": 1.0, "load_sec": 0.7, "total_sec": 1.0}
```

（上面这行输出是模型自带测试音频 `test_wavs/zh.wav` 的真实结果，你可以自己复现。）

`transcribe.py` 的输出是**一行 JSON**，方便被任何程序调用（dsh 插件就是这么接的）：
出错时退出码仍是 0，错误放在 JSON 的 `error` 字段里。

## 测试

模型测试只验证推理流程能返回文本字段。合成音调和静音也可能产生文字。评估准确率时，请另用带标注的人声，并单独检查静音误识别。

```bash
python py/test_silk.py          # SILK 识别的逻辑（不需要真语音样本，秒级）
python py/test_transcribe.py    # 转写那条路：参数/纠错/懒加载；没模型会自动跳过
python py/test_silk_real.py     # 用 pilk 现造真 SILK，验解码和 QQ 那个 0x02 前缀
node test/plugin-selftest.mjs   # 插件接线（用假转写脚本，不需要模型）
```

`py/test_silk.py` 覆盖的就是那三个坑：干净头、`0x02`/`0x03` 前缀、空文件、
mp3 头、短文件不崩、不是 SILK 时抛错。

`py/test_transcribe.py` 不需要模型也不需要联网：先验参数解析和纠错表，
再拿桩替掉 `sherpa_onnx` 走一遍完整流程（顺便证明它真的是**用到才 import**），
最后**装了 sherpa-onnx 且配了模型目录才会**再跑一遍真模型。
没有模型、没装包的环境下它只打 `SKIP` 并说明原因——**不会假装通过**。

`py/test_silk_real.py` 补的是前两个够不着的那一段：仓库里不带音频，它就用 `pilk` 的 encoder
**现造**一个真 SILK（音源优先取 SenseVoice 模型包自带、可公开分发的测试音频，没有就自己合成一段音调），
再验 QQ 那个「前面多一个 `0x02`」的坑——人为加一个字节后解出来的 PCM 和不加那次**逐字节一致**；
装了 sherpa-onnx 且配了模型目录，它还会把解出来的声音真转一遍。缺依赖时同样只打 `SKIP`
并说清缺什么，退出码仍是 0。

想看真效果，拿手上任意一条 QQ/微信语音跑 `python py/silk.py 你的文件`。

## 测试（实测数据）

本机（14 核 CPU、int8）真实语音样本：

| 项目 | 数字 |
| --- | --- |
| 模型体积 | 239 MB（int8 onnx；whisper medium 约 1.5 GB） |
| 模型加载 | 约 0.9 秒（一个进程只加载一次；whisper medium 约 1.6 秒） |
| 同一条 1.7 秒真实群语音 | 约 0.1 秒出字，一次就对（whisper-medium 试了 5 组参数全听岔） |
| SILK 解码 | 约 0.2 秒 / 条 |
| 3.6 秒真实语音 | 出字：「那样人太刷屏了 我直接给踢了不是说了吗」 |

那条 1.7 秒的语音，SenseVoice 和 QQ 官方转写**一字不差**；whisper-medium 的 5 组参数一组都没对。
**零 API 花费**，费的是 CPU。CPU 越强越快。

## 已知局限

- **只吃本地文件**。URL 请先自己下载——插件不替你做网络请求（少一个 SSRF 面）。
- **靠子进程**：模型崩了、超时了都杀得掉，但它不共享内存，每次调用有一次 Python 启动开销。
- **视频只转音轨**，不抽帧——画面理解是另一件事。
- **纯静音 / 纯音乐不保证是空串**：SenseVoice 的幻觉比 whisper 收敛得多，但实测给一段纯数字静音，
  它偶尔还是会冒一两个没意义的字。空的就如实是空的，但别把「有字」当成一定有话。
- **SenseVoice 没有词表接口**：专有名词只能靠 `fix` 那张表兜，得自己攒。
- **长音频靠切片**：超过 28 秒会在最安静的地方切片再拼；切点挑得再小心也偶尔会把词切开。
- **只认 5 种语言**：中文（普通话）/ 英文 / 日文 / 韩文 / 粤语，别的语言请另找模型。

## License

MIT © 2026 JackZo400

---
