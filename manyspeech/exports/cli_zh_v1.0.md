## v1.0/zh/cli/getting-started/index.md

# 快速开始

欢迎使用 ManySpeech-CLI！本指南将帮助你快速上手。

## 两种分发方案

| 版本类型 | 使用特点 | 适用场景 |
|---------|---------|---------|
| **免安装绿色版** | 解压即可运行，无注册表残留 | 临时使用、便携部署 |
| **一键安装包** | 向导式安装，自动配置环境变量 | 长期日常使用 |

> 💡 **推荐**：使用一键安装包，安装完成后可在终端直接输入 `manyspeech` 调用。

## 两种使用模式

| 模式 | 启动方式 | 适用场景 |
|------|----------|----------|
| **交互模式** | 直接双击 exe 或运行 `manyspeech-cli` | 手动测试、探索功能 |
| **命令行模式** | `manyspeech <子命令> [参数]` | 脚本调用、自动化 |

> 💡 **注意**：交互命令行模式，请直接用输入：`<子命令> [参数]`，按提示调用。

## 下一步

- [安装指南](./installation) - 详细的安装说明
- [第一次使用](./first-use) - 首个识别示例


---

## v1.0/zh/cli/getting-started/installation.md

# 安装指南

## 系统要求

| 平台 | 版本要求 | 其他 |
|------|----------|------|
| Windows | 10 / 11 (64位) | 建议 4GB 以上内存，麦克风（如需实时识别） |

## Windows 安装指南

### 方式一：一键安装包（推荐）

**下载安装包**（任选一个源）：

- **ModelScope 镜像**：[manyspeech-cli-1.0.0-preview.9.19-win-x64-setup.exe](https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-win-x64-setup.exe)
- **GitHub Releases**：[manyspeech-cli-1.0.0-preview.9.19-win-x64-setup.exe](https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-win-x64-setup.exe)

**安装步骤**：

1. 双击运行安装程序，按向导提示完成安装。
2. 安装完成后，打开 **命令提示符(cmd)** 或 **PowerShell**，输入以下命令验证：

   ```bash
   manyspeech --help
   ```

### 方式二：免安装绿色版

**下载压缩包**（任选一个源）：

- **ModelScope 镜像**：[manyspeech-cli-1.0.0-preview.9.19-win-x64.zip](https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-win-x64.zip)
- **GitHub Releases**：[manyspeech-cli-1.0.0-preview.9.19-win-x64.zip](https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-win-x64.zip)

**安装步骤**：

1. 解压到任意目录（例如 `D:\Tools\ManySpeech`）。
2. 进入该目录，双击 `manyspeech-cli.exe` 即可运行。

   > 💡 **提示**：如需在任意位置打开 cmd 后直接调用 `manyspeech`，请将解压目录添加到系统 **PATH** 环境变量中（双击运行目录中的 `install.bat` 即可自动完成此操作）。如需干净卸载，运行 `uninstall.bat` 即可。



## Linux 安装

### 方式一：AppImage 单文件版
1. 下载 `manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage`
   - [ModelScope 下载](https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage)

   ```bash
   wget https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz
   ```

   - [GitHub 下载](https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage)

   ```bash
   wget https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage
   ```

2. 赋予可执行权限：
   ```bash
   chmod +x manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage
   ```
3. 直接运行：
   ```bash
   ./manyspeech-cli-1.0.0-preview.9.19-linux-x64.AppImage
   ```

   > 📝 提示：如果系统缺少 FUSE 库，可添加 --appimage-extract 参数解压后运行，或使用 --help 查看其他选项。

### 方式二：免安装绿色版
1. 下载 `manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz`
   - [ModelScope 下载](https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz)

   ```bash
   wget https://modelscope.cn/models/manyeyes/manyspeech-cli/resolve/master/manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz
   ```

   - [GitHub 下载](https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz)

   ```bash
   wget https://github.com/manyeyes/manyeyes.github.io/releases/download/v1.0.0-preview.9.19/manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz
   ```

2. 解压压缩包：
   ```bash
   tar -xzvf manyspeech-cli-1.0.0-preview.9.19-linux-x64.tar.gz
   ```
3. 进入解压后的目录：
   ```bash
   cd manyspeech-cli-1.0.0-preview.9.19-linux-x64
   ```
4. 为程序添加可执行权限并运行：
   ```bash
   chmod +x manyspeech-cli
   ./manyspeech-cli
   ```

## 验证安装

   ```bash
   manyspeech --help
   ```
   如果显示帮助信息，说明安装成功。

> 💡 **通用提示**：首次运行程序时，会自动下载所需的语音识别模型文件，请耐心等待并保持网络通畅。

---

## v1.0/zh/cli/getting-started/first-use.md

# 第一次使用

## 交互模式（推荐新手）

双击运行 `manyspeech-cli.exe`，进入交互模式：

```cmd
=====================================
请输入命令 (输入 'exit' 退出，直接回车显示帮助):

# 1. 选择语言（首次运行）
请选择语言: 1. 中文; 2. English;
1

# 2. 输入识别命令
> asr -t offline -i file -f D:\test.wav

# 程序自动下载模型并开始识别
```

## 命令行模式

```bash
# 打开 cmd 或 PowerShell
cd D:\Tools\ManySpeech

# 识别单个文件
manyspeech asr -t offline -i file -f test.wav

# 麦克风实时识别（按 ESC 退出）
manyspeech asr -t online -i mic
```

## 首次运行说明

- 首次运行会自动生成配置文件 `manyspeech.json`
- 首次使用某模型时，程序会自动下载
- 模型较大，请耐心等待下载完成

## 最简命令体验

```bash
# 使用默认测试音频
manyspeech asr -t offline -i file

# 麦克风实时识别
manyspeech asr -t online -i mic
```


---

## v1.0/zh/cli/usage/index.md

# 使用指南

ManySpeech-CLI 提供了三种核心子命令：

## 子命令概览

| 子命令 | 功能 | 支持类型 |
|--------|------|----------|
| `asr` | 语音识别 | online / offline / 2pass |
| `vad` | 语音端点检测 | online / offline |
| `punc` | 标点符号恢复 | - |

## 命令结构

```bash
manyspeech <子命令> [参数...]
```

> 💡 **提示**：全局选项（`--base`、`--vad`、`--output`、`--debug` 等）可放在命令行的**任意位置**。

## 快速示例

```bash
# 语音识别
manyspeech asr -t offline -f audio.wav

# VAD 检测
manyspeech vad -t online -i mic

# 标点恢复
manyspeech punc --text "你好世界"
```

## 导航

- [命令行模式 vs 交互模式](./cli-modes)
- [子命令详解](./commands)
- [典型使用示例](./examples)
- [调试模式](./debugging)


---

## v1.0/zh/cli/usage/cli-modes.md

# 命令行模式 vs 交互模式

## 交互模式

启动交互模式后，程序会提供一个命令行提示符，可以逐条输入命令，适合手动测试和探索功能。

```bash
# 启动
manyspeech
```

进入后：
```cmd
> asr -t offline -f test.wav
> vad -t online -i mic
> exit
```

**优点**：
- 无需每次输入 `manyspeech`
- 支持命令历史（方向键上下）
- 参数补全（Tab键）

## 命令行模式

适合脚本调用、自动化流程。

```bash
manyspeech asr -t offline -f test.wav
manyspeech vad -t online -i mic
```

**优点**：
- 可嵌入批处理、PowerShell 脚本
- 支持管道和重定向
- 便于集成到 CI/CD 流程

## 快速切换

在交互模式下，也可以临时使用 `!` 执行系统命令：

```cmd
> !dir
> !manyspeech asr -t offline -f other.wav
```


---

## v1.0/zh/cli/usage/commands.md

# 子命令详解

## asr - 语音识别

### 识别类型

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| `online` | 实时流式识别，边录边出字 | 麦克风、直播、低延迟 |
| `offline` | 非流式识别，处理完整音频 | 文件识别、长音频 |
| `2pass` | 双流融合，实时+精修 | 兼顾实时与精度 |

### 基本用法

```bash
# 文件识别（离线）
manyspeech asr -t offline -f audio.wav

# 麦克风识别（在线）
manyspeech asr -t online -i mic

# 2pass 识别
manyspeech asr -t 2pass -i mic
```

### 输出格式

| 格式 | 说明 |
|------|------|
| `text` | 纯文本（默认） |
| `json` | JSON格式，含时间戳 |
| `srt` | SubRip字幕 |
| `vtt` | WebVTT字幕 |

```bash
manyspeech asr -t offline --format srt -f audio.wav
```

---

## vad - 语音端点检测

### 检测类型

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| online	| 实时流式检测，边录边检测	| 麦克风实时VAD | 
| offline	| 非流式检测，处理完整音频	| 音频文件静音剔除 | 

### 基本用法

```bash
# 麦克风在线检测
manyspeech vad -t online -i mic

# 音频文件离线检测
manyspeech vad -t offline -f audio.wav

# 指定输出格式
manyspeech vad -t offline --format wav -f audio.wav
```

### 输出格式

| 格式 | 说明 |
|------|------|
| `wav` | 音频格式（默认） |
| `pcm` | 音频格式 |
| `raw` | 音频格式 |

---

## punc - 标点符号恢复

### 基本用法

```bash
# 直接输入文本
manyspeech punc --text "今天天气不错一起去郊游吧"

# 从文件读取
manyspeech punc -f text.txt

# 交互模式
manyspeech punc
> 输入文本
```
### 输出格式

| 格式 | 说明 |
|------|------|
| `txt` | 文本（默认） |

---

## v1.0/zh/cli/usage/examples.md

# 典型使用示例

## 长音频离线流式识别 · 生成字幕

```cmd
# FireRedASR 大模型（中文最佳，高精度）
manyspeech asr -t offline -m chunk --format srt --threads 4 -f "D:\audio\0.wav" --model fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212

# FunASR 轻量模型（速度快，资源占用低）
manyspeech asr -t offline -m chunk --format srt --threads 2 -f "D:\audio\0.wav" --model Fun-ASR-Nano-2512-LLM-int8-onnx
```

## 麦克风实时识别

```cmd
# 流式模型 + 麦克风（延迟最低）
manyspeech asr -t online -i mic

# 离线模型 + 麦克风（精度更高）
manyspeech asr -t offline -m chunk -i mic

# 2pass 模式 + 麦克风（兼顾实时与精度）
manyspeech asr -t 2pass -i mic
```

## 2pass 双流融合识别

```cmd
# Paraformer 2pass
manyspeech asr -t 2pass -i mic --model paraformer-large-zh-en-int8-onnx-online --model2 paraformer-seaco-large-zh-timestamp-int8-onnx-offline

# K2Transducer 2pass
manyspeech asr -t 2pass -i mic --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 --model2 k2transducer-zipformer-ctc-small-zh-int8-onnx-offline-20250716
```

## VAD 语音端点检测

```cmd
# 麦克风在线检测
manyspeech vad -t online -i mic

# 音频文件离线检测（剔除静音）
manyspeech vad -t offline -f meeting.wav

# 指定输出格式
manyspeech vad -t offline --format wav -f noisy_speech.wav
```

## 标点符号恢复

```cmd
# 直接输入文本
manyspeech punc --text "今天天气不错一起去郊游吧"

# 从文件读取
manyspeech punc -f transcript.txt

# 指定输出JSON格式
manyspeech punc --text "hello world" --format json
```


---

## v1.0/zh/cli/usage/debugging.md

# 调试模式

## 启用调试模式

```bash
# 命令行模式
manyspeech --debug asr -t online -i mic

# 交互模式
> --debug
```

## 调试输出示例

```
[DEBUG] 调试模式已通过子命令启用
[DEBUG] 执行命令: asr
[DEBUG] 全局参数 - basePath: D:\Tools\ManySpeech, outputDir: D:\Tools\ManySpeech\output
[DEBUG] 全局参数 - threads: 2, accuracy: int8, saveAsDefault: False
[DEBUG] ASR 参数 - method: one, model: , model2: , vad: alifsmnvad-onnx, punc: alicttransformerpunc-zh-en-mge-int8-onnx, format: text
[DEBUG] 使用命令行指定的模型目录: D:\Tools\ManySpeech
[DEBUG] 准备执行处理器
...
```

## 适用场景

- 排查参数解析问题
- 查看程序执行流程
- 调试配置文件加载
- 分析模型路径解析
- 验证环境变量是否生效

> 💡 **提示**：调试输出会包含敏感路径信息，分享日志时请注意脱敏。


---

## v1.0/zh/cli/configuration/index.md

# 配置管理

ManySpeech-CLI 支持多级配置文件管理，让你可以持久化常用参数。

## 配置文件优先级

```
命令行参数（最高优先级）
        ↓
    --save-default 保存的参数
        ↓
    本地配置文件（程序目录/manyspeech.json）
        ↓
    用户配置文件（%USERPROFILE%\.manyspeech\manyspeech.json）
        ↓
    系统配置文件（%PROGRAMDATA%\ManySpeech\manyspeech.json）
        ↓
    环境变量（MANYSPEECH_*）
        ↓
    程序内置默认值（最低优先级）
```

## 快速使用

```bash
# 查看当前配置
manyspeech --show-config

# 保存当前参数为默认配置
manyspeech asr -t offline -m chunk --format srt --threads 4 --save-default
✅ 当前参数已保存为默认配置

# 之后直接运行，自动使用保存的默认值（-m chunk --format srt --threads 4）
manyspeech asr -t offline -f test.wav

# 重置配置
manyspeech --reset-config
```

## 下一步

- [配置文件位置详解](./file-location)
- [配置字段说明](./fields)
- [配置管理命令](./commands)


---

## v1.0/zh/cli/configuration/file-location.md

# 配置文件位置

首次运行程序时，会在以下位置自动生成配置文件：

| 类型 | Windows 路径 | 优先级 | 说明 |
|------|-------------|--------|------|
| **本地配置** | 程序目录 `manyspeech.json` | **最高** | 便携版配置，随程序移动 |
| **用户配置** | `%USERPROFILE%\.manyspeech\manyspeech.json` | 中 | 用户个性化设置 |
| **系统配置** | `%PROGRAMDATA%\ManySpeech\manyspeech.json` | 低 | 系统级默认配置 |

## 示例

```cmd
# 查看本地配置（如果存在）
type "D:\Tools\ManySpeech\manyspeech.json"

# 查看用户配置
type "%USERPROFILE%\.manyspeech\manyspeech.json"

# 查看系统配置
type "%PROGRAMDATA%\ManySpeech\manyspeech.json"
```

> 💡 **提示**：配置优先级高的文件会覆盖优先级低的文件中的相同字段。


---

## v1.0/zh/cli/configuration/fields.md

# 配置字段说明

配置文件 `manyspeech.json` 内容示例：

```json
{
  "version": "1.0.0",
  "defaults": {
    "method": "chunk",
    "input": "file",
    "format": "text",
    "threads": 2,
    "accuracy": "int8",
    "model": "",
    "model2": "",
    "vad": "alifsmnvad-onnx",
    "punc": "alicttransformerpunc-zh-en-mge-int8-onnx",
    "base": "",
    "output": ""
  }
}
```

## 字段说明

| 字段 | 说明 | 对应命令行参数 | 默认值 |
|------|------|----------------|--------|
| `method` | 处理方式 | `-m, --method` | `chunk` |
| `input` | 输入源 | `-i, --input` | `file` |
| `format` | 输出格式 | `--format` | `text` |
| `threads` | 线程数（0=自动检测） | `--threads` | `2` |
| `accuracy` | 模型精度 | `--accuracy` | `int8` |
| `model` | 主模型名称 | `-md, --model` | `""`（自动匹配） |
| `model2` | 2pass副模型 | `--model2` | `""`（自动匹配） |
| `vad` | VAD模型名称 | `--vad` | `alifsmnvad-onnx` |
| `punc` | 标点模型名称 | `--punc` | `alicttransformerpunc-zh-en-mge-int8-onnx` |
| `base` | 模型根目录 | `-b, --base` | `""`（程序目录） |
| `output` | 工作目录 | `-o, --output` | `""`（当前目录） |


---

## v1.0/zh/cli/configuration/commands.md

# 配置管理命令

## 查看配置

```bash
manyspeech --show-config
```

输出示例：
```
当前配置信息:
  version: 1.0.0
  defaults:
    method: chunk
    input: file
    format: text
    threads: 2
    accuracy: int8
    model: 
    model2: 
    vad: alifsmnvad-onnx
    punc: alicttransformerpunc-zh-en-mge-int8-onnx
    base: D:\Tools\ManySpeech
    output: D:\Tools\ManySpeech\output
```

## 保存默认配置

```bash
# 将当前命令的参数保存为默认值
manyspeech asr -t offline -m chunk --threads 4 --save-default

# 之后直接运行，自动使用保存的默认值
manyspeech asr -f test.wav
```

## 重置配置

```bash
manyspeech --reset-config
```

输出：
```
✅ 配置已重置为默认值
```

## 配置优先级演示

```bash
# 命令行参数覆盖配置文件
manyspeech asr -t offline --threads 8 -f test.wav

# 使用保存的默认配置
manyspeech asr -t offline --save-default
manyspeech asr -f test.wav   # 会使用之前保存的 --threads 值
```


---

## v1.0/zh/cli/models/index.md

# 模型管理

ManySpeech-CLI 内置智能模型管理机制，自动检测并下载所需模型，无需手动配置。

## 模型自动下载

当使用未下载的模型时，程序会自动从 ModelScope 下载：

```bash
manyspeech asr -t offline --model paraformer-large-zh-en-int8-onnx-offline -f test.wav
# 如果模型不存在，自动下载
```

## 模型存储位置

默认模型根目录为程序所在目录下的 `models/` 文件夹。

可通过 `--base` 参数指定：

```bash
manyspeech --base D:\MyModels asr -t offline -f test.wav
```

## 下一步

- [自动下载机制](./auto-download) - 下载流程详解
- [手动指定模型](./manual-specify) - 高级用法
- [支持的模型列表](./selection-guide/index.md) - 模型选型指南


---

## v1.0/zh/cli/models/auto-download.md

# 自动下载机制

## 下载触发条件

当执行识别命令时，如果指定的模型不存在于本地，程序会自动开始下载。

```bash
manyspeech asr -t offline --model fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 -f test.wav
```

## 下载流程

1. 检查本地模型目录是否存在模型文件
2. 若不存在，从 ModelScope 下载模型包
3. 解压到模型目录
4. 继续执行识别任务

## 下载进度

```
正在下载模型: fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212
[===============>       ] 65%  128MB/197MB
下载完成，开始加载模型...
```

## 断点续传

不支持断点续传，如果网络中断，需要删除模型文件，再次执行命令重新下载。

## 手动下载

如果网络环境不佳，也可以手动下载模型包并放置到 `models/` 目录下。


---

## v1.0/zh/cli/models/manual-specify.md

# 手动指定模型

## 指定主模型

```bash
# 使用 FireRedASR 大模型
manyspeech asr -t offline --model fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 -f meeting.wav

# 使用 Whisper tiny
manyspeech asr -t offline --model whisper-tiny-en-onnx -f english.wav
```

## 指定 VAD 模型

```bash
# 切换 Silero VAD
manyspeech --vad silero-vad-v6-onnx asr -t online -i mic

# 禁用 VAD
manyspeech --vad "" asr -t offline -f audio.wav
```

## 指定标点模型

```bash
# 使用默认标点模型
manyspeech --punc alicttransformerpunc-zh-en-mge-int8-onnx asr -t offline -f audio.wav

# 禁用标点
manyspeech --punc "" asr -t offline -f audio.wav
```

## 2pass 模式指定副模型

```bash
manyspeech asr -t 2pass -i mic --model paraformer-large-zh-en-int8-onnx-online --model2 paraformer-seaco-large-zh-timestamp-int8-onnx-offline
```


---

## v1.0/zh/cli/models/selection-guide/index.md

# 模型选型指南

面对不断更新的模型列表，记不住具体名字没关系。本文教你**看懂每个模型的关键指标**，然后根据自己的需求去匹配——语言、实时性、硬件、时间戳……筛一圈，能用的模型就那几个。

> 📌 所有模型都是 ONNX 格式，在 `manyspeech` 中首次使用时会自动下载。

## 一、ASR 语音识别模型
### 1. 六个关键指标：看懂模型，就会敲命令

每个模型表格里都有这几列。弄明白它们，你就知道该选什么、命令怎么写。

| 指标 | 取值 | 含义 | 命令行参数 | 怎么用这个指标 |
|------|------|------|--------------|----------------|
| **类型** | `流式` / `非流式` | 能不能实时出字 | `-t online` / `-t offline` | 麦克风选 `online`，文件选 `offline` |
| **支持语种** | 中文、英文、粤语、多语言... | 模型擅长什么语言 | 用 `--model` 指定 | 越匹配越准 |
| **标点** | `是` / `否` | 输出带不带标点 | 不重要，因为有 `--punc` 可恢复 | 忽略这个指标，程序会自动加标点 |
| **时间戳** | `是` / `否` | 带不带时间信息 | `--format srt` / `--format vtt` | 要做字幕必须选“是” |
| **KV** | `✅` / `❌` | 有没有推理加速 | 自动生效 | 优先选 `✅`，解码快 20%~50% |
| **精度后缀** | `int8` / `fp32` | 是不是量化版 | `--accuracy int8` | 选 `int8`，体积小、速度快 |

**标点为什么可以忽略？**  （中英文场景）
- 因为不管模型自带标点与否，`manyspeech` 默认都会调用标点恢复模型（`--punc`）给输出加上标点。你不需要为“标点=否”而担心。

**麦克风选 `online`，文件选 `offline`**
一般情况下，这样配置是推荐的。当然也可以这样搭配：
```bash
# 用online模型识别文件，好处是占用资源低，所见即所得，弊端是在同等条件下准确率比直接用offline模型会稍微差一点。
manyspeech asr -t online -m chunk -i file --files file1.wav file2.wav file3.wav
# 用offline模型识别麦克风，好处是可以获得更好的准确率，弊端是必须等待一句话说完才能看到结果，占用资源比直接用online模型稍微高一点。
manyspeech asr -t offline -m chunk -i mic
```

**一个最基础的命令例子**（假设你已经选好了一个叫 `some-model` 的模型）：
```bash
# 识别文件（注意 -i file 不能省）
manyspeech asr -t offline -i file --files "会议.wav" --model some-model

# 麦克风实时识别
manyspeech asr -t online -i mic --model some-model
```

> ⚠️ `asr` 子命令必须带 `-i`，要么 `-i file` 要么 `-i mic`，不能省略。不写 `--model` 时程序会用一个内置默认模型，不一定适合你的场景，建议手动指定。

---

### 2. 模型名称里还有更多信息

模型名称本身就是一份“迷你规格书”。除了表格里的指标，名称还会透露更多细节。

| 名称片段 | 含义 |
|----------|------|
| `online` / `offline` | 流式 / 非流式 |
| `zh` / `en` / `yue` / `ja` / `ko` / `multi` | 支持的语言（中文/英文/粤语/日语/韩语/多语言） |
| `tiny` / `small` / `base` / `large` / `xlarge` | 模型规模（越大越准，越慢越吃资源） |
| `int8` / `fp32` | 量化版 / 高精度版 |
| `timestamp` | 支持输出时间戳（做字幕用） |
| `kv` / `selfcrosskv` | 启用 KV 缓存加速 |
| `ctc` | 使用 CTC 解码架构（通常更快） |
| `turbo` | Whisper 系列的加速蒸馏版 |
| `distil` | 蒸馏版（Distil-Whisper），比原版小且快 |
| `finetune` / 特定后缀（如 `-belle`, `-wenetspeech`） | 在特定数据集上微调过的版本，对特定场景（如方言、对话）可能更好 |
| `seaco` | 支持热词定制 |
| `llm` | 大语言模型增强版 |
| `opt` | 优化版（优先选用） |

> 当你看到 `distil-whisper-xxx`，它比同规模的 `whisper-xxx` 更快、更小，适合资源受限场景。  
> 当你看到 `xxx-cantonese-onnx` 或 `xxx-wenetspeech-yue`，说明它在粤语上做过微调，比通用模型更准。
> 当你看到 `xxx-onnx-opt`，它通常比 `xxx-onnx` 表现更好。

---

### 3. 选型四步法：按你的需求筛选

#### 第一步：你主要说什么语言？

在表格里找到“支持语种”列，筛选出包含你所需语言的模型。

- **普通话**：优先找语种标记为 `zh` 或 `中文` 的模型
- **中英混杂**：找标记为 `zh-en` 或 `中英` 的模型
- **粤语**：找标记为 `yue` 或 `粤语` 的模型（或者名称里带 `cantonese` / `yue` 的）
- **英语**：找标记为 `en` 或 `英文` 的模型，或者 `distil-whisper-*-en` 等
- **日语/韩语/泰语/俄语等**：找对应语言标记的模型（如 `ja`, `ko`, `th`, `ru`）
- **全球多种语言**：找标记为 `多语言`、`multi` 或支持语种数量多的模型（如 Whisper 系列支持 99~106 种）

> 越是专门针对某语言的模型，在该语言上精度通常越高。多语言模型方便但可能略逊于专用模型。  
> 看到 `finetune` 或特定后缀（如 `-belle`、`-wenetspeech`），说明该模型在某个垂直领域（医疗、对话、方言）做过微调，如果你的场景匹配，优先考虑。

#### 第二步：要实时还是离线？

看“类型”列：

| 你的需求 | 选什么类型 | 命令中的 `-t` |
|----------|-----------|---------------|
| 实时对话、直播字幕、麦克风输入 | 流式 | `-t online` |
| 处理音频文件，不要求实时输出 | 非流式 | `-t offline` |
| 既要实时预览，又要最终精修 | 两个都要 | `-t 2pass`（需要指定主模型 online + 副模型 offline） |

#### 第三步：你的硬件什么水平？

看“精度后缀”和模型名称中的“规模”：

| 硬件情况 | 优先选择 | 命令建议 |
|----------|----------|----------|
| 服务器（8核+，8G+ 内存） | `fp32` 或非量化，规模 `large`/`xlarge` | 默认或 `--accuracy fp32` |
| 普通电脑（4核，4G 内存） | `int8` 量化，规模 `base`/`large` | `--accuracy int8` |
| 树莓派、老笔记本、嵌入式设备 | `int8` 量化，规模 `tiny`/`small` | 直接选名称带 `tiny` 和 `int8` 的模型，如 `moonshine-tiny-*-int8` 或 `distil-whisper-small-*-int8` |
| 只追求速度，精度可以次要 | `int8` + `ctc`，规模 `small` | 选名称含 `ctc` 和 `int8` 的模型 |

> `int8` 量化版体积减少 50%-75%，速度提升 2~4 倍，精度损失通常 <1%，强烈推荐。  
> `distil-` 模型比同规模原版更快更小，也是资源受限的好选择。

#### 第四步：需要生成字幕吗？
在不使用vad模型的情况下：
- **需要 SRT/VTT 字幕** → 必须选“时间戳 = 是”的模型（表格中该列标记为“是”，或名称含 `timestamp`）
- **不需要字幕** → 无视时间戳指标，任何模型都可以

在使用vad模型时：
- 模型的时间戳指标不是必需的，你甚至还可以仅用online模型，就可以生成带时间戳的字幕。

> 标点不需要你操心，程序会自动加上。所以“标点”这一列可以完全忽略。

**额外需求：热词定制**  
如果你希望提升某些特定词汇（品牌名、人名、专业术语）的识别率，可以找名称含 `seaco` 的模型（SeACo-Paraformer），它支持热词激励。

---

### 4. 常用命令模板（填上你选的模型就行）

```bash
# 离线识别文件
manyspeech asr -t offline -i file --files "你的音频.wav" --model 你选的模型名

# 实时麦克风
manyspeech asr -t online -i mic --model 你选的模型名

# 2pass 模式
manyspeech asr -t 2pass -i mic \
  --model 流式模型名 \
  --model2 离线模型名

# 输出字幕（仅当模型时间戳=是）
manyspeech asr -t offline -i file --files "音频.wav" \
  --format srt --model 模型名

# 强制使用 int8 量化（如果模型有 int8 版本）
manyspeech asr -t offline -i file --files "音频.wav" \
  --accuracy int8 --model 模型名

# 低配设备：限制线程数 + 轻量模型
manyspeech --threads 1 asr -t offline -i file --files "音频.wav" \
  --model 轻量模型名

# 切换 VAD（嘈杂环境换成 silero）
manyspeech --vad silero-vad-v6-onnx asr -t online -i mic --model 你选的模型名
```
---

## 二、VAD 语音活动检测模型

### 1 可用模型

| 模型名称 | 特点 | 适用场景 | 命令行 |
|----------|------|----------|--------|
| `alifsmnvad-onnx`（默认） | 平衡准确率与速度 | 会议室、安静录音 | `--vad alifsmnvad-onnx` |
| `silero-vad-v6-onnx` | 对嘈杂环境更鲁棒 | 电话、户外、远场 | `--vad silero-vad-v6-onnx` |

### 2 选型建议

- **安静环境**：使用默认 `alifsmnvad-onnx` 即可。  
- **嘈杂环境**（风扇、马路、多人杂谈）：切换为 `silero-vad-v6-onnx`。

### 3 常用命令

```bash
# 在 ASR 中指定 VAD
manyspeech --vad silero-vad-v6-onnx asr -t online -i mic --model 你的模型

# 单独使用 vad 子命令检测语音段
manyspeech vad -t offline -i file --files "录音.wav" --vad silero-vad-v6-onnx
```

---

## 三、Punc 标点恢复模型

### 1 可用模型

| 模型名称 | 说明 |
|----------|------|
| `alicttransformerpunc-zh-en-mge-int8-onnx` | 中英文标点，INT8 量化，轻量快速 |

### 2 说明

- ASR 中默认自动启用该模型为识别结果添加标点，通常无需手动干预。  
- 如需手动调用或测试，可使用 `punc` 子命令。

### 3 常用命令

```bash
# 手动对标点文本恢复标点
manyspeech punc --text "今天天气不错一起去郊游吧"

# 在 ASR 中禁用标点恢复（测试模型原生输出）
manyspeech --punc "" asr -t offline -i file --files "音频.wav" --model 模型名
```

---

## 四、AudioSep 音频分离模型（规划中）

> 该功能正在开发中，目前暂无可用模型。以下为选型维度预告。

### 4.1 未来可用模型（示例）

- 人声分离模型（如 Demucs、Spleeter 的 ONNX 版）  
- 伴奏/乐器分离模型  

### 4.2 选型维度（规划）

| 维度 | 选项 | 说明 |
|------|------|------|
| 分离目标 | 人声 / 伴奏 / 鼓 / 贝斯等 | 根据需求选择输出轨道 |
| 模型规模 | 轻量版 / 高精度版 | 轻量版适合实时，高精度版适合离线处理 |
| 输出格式 | 独立音频文件 / 掩码 | 独立文件直接可用，掩码需后处理 |

### 4.3 命令占位（后续实现）

```bash
# 示例（未来）
manyspeech audiosep -i file --files "混合音频.wav" --target vocals --output vocals.wav
```

---

## 五、常见问题

**问：ASR 表格里标点写“否”，输出会有标点吗？**  
答：会。因为程序默认调用了标点恢复（`--punc`）。你完全不用关心模型是否自带标点。

**问：KV 加速和 int8 能一起用吗？**  
答：能。名字里同时有 `int8` 和 `kv`/`selfcrosskv` 的模型就是。

**问：distil-whisper 和普通 whisper 有什么区别？**  
答：distil-whisper 是蒸馏版本，体积更小、速度更快，精度略低但通常够用，适合资源受限场景。

**问：怎么看模型是否支持我的语言？**  
答：看表格里的“支持语种”列，或从模型名称中的语言代码推断（zh/yue/en/ja/ko 等）。

**问：下载太慢怎么办？**  
答：从 [ModelScope](https://modelscope.cn/profile/manyeyes?tab=model) 手动下载，放到 `--base` 目录（默认是程序目录下的 `models/`）。

---

## 六、总结：选模型就是选指标

| 模型类型 | 核心选型维度 | 建议 |
|----------|--------------|------|
| **ASR** | 语言 → 实时性 → 硬件 → 字幕需求 → 热词 | 优先选 `int8` + `kv` 版本，标点忽略 |
| **VAD** | 环境噪声程度 | 安静用默认，嘈杂换 `silero-vad` |
| **Punc** | 无需选择 | 默认即可，也可手动调用 |
| **AudioSep** | 分离目标、精度（规划中） | 待后续版本支持 |

按这个顺序在模型列表里筛选，把筛选出的模型名填到 `--model` 后面，运行命令。如果效果不满意，再调整筛选条件换一批模型试。

## 下一步

- [模型库](/models/getting-started/index.md) - 详细的模型说明


---

## v1.0/zh/cli/models/selection-guide/asr.md

# ASR 模型
## DolphinAsr 系列

> **说明**  
> - License: Apache 2.0
> - `opt`：优化版本，将音频特征提取模块移出模型，降低推理开销  
> - 完整支持语言及区域编码对照：
> ```
> zh-CN: 中文(普通话)，zh-TW: 中文(台湾)，zh-WU: 中文(吴语)，zh-SICHUAN: 中文(四川话)，zh-SHANXI: 中文(山西话)，zh-ANHUI: 中文(安徽话)，zh-TIANJIN: 中文(天津话)，zh-NINGXIA: 中文(宁夏话)，zh-SHAANXI: 中文(陕西话)，zh-HEBEI: 中文(河北话)，zh-SHANDONG: 中文(山东话)，zh-GUANGDONG: 中文(广东话)，zh-SHANGHAI: 中文(上海话)，zh-HUBEI: 中文(湖北话)，zh-LIAONING: 中文(辽宁话)，zh-GANSU: 中文(甘肃话)，zh-FUJIAN: 中文(福建话)，zh-HUNAN: 中文(湖南话)，zh-HENAN: 中文(河南话)，zh-YUNNAN: 中文(云南话)，zh-MINNAN: 中文(闽南语)，zh-WENZHOU: 中文(温州话)
> ja-JP: 日语，th-TH: 泰语，ru-RU: 俄语，ko-KR: 韩语，id-ID: 印度尼西亚语，vi-VN: 越南语
> ct-NULL: 粤语，ct-HK: 粤语(香港)，ct-GZ: 粤语(广东)
> hi-IN: 印地语，ur-IN: 乌尔都语(印度)，ur-PK: 乌尔都语，ms-MY: 马来语，uz-UZ: 乌兹别克语
> ar-MA: 阿拉伯语(摩洛哥)，ar-GLA: 阿拉伯语，ar-SA: 阿拉伯语(沙特)，ar-EG: 阿拉伯语(埃及)，ar-KW: 阿拉伯语(科威特)，ar-LY: 阿拉伯语(利比亚)，ar-JO: 阿拉伯语(约旦)，ar-AE: 阿拉伯语(阿联酋)，ar-LVT: 阿拉伯语(黎凡特)
> fa-IR: 波斯语，bn-BD: 孟加拉语
> ta-SG: 泰米尔语(新加坡)，ta-LK: 泰米尔语(斯里兰卡)，ta-IN: 泰米尔语(印度)，ta-MY: 泰米尔语(马来西亚)
> te-IN: 泰卢固语，ug-NULL: 维吾尔语，ug-CN: 维吾尔语，gu-IN: 古吉拉特语
> my-MM: 缅甸语，tl-PH: 塔加洛语，kk-KZ: 哈萨克语，or-IN: 奥里亚语，ne-NP: 尼泊尔语
> mn-MN: 蒙古语，km-KH: 高棉语，jv-ID: 爪哇语，lo-LA: 老挝语，si-LK: 僧伽罗语
> fil-PH: 菲律宾语，ps-AF: 普什图语，pa-IN: 旁遮普语，kab-NULL: 卡拜尔语
> ba-NULL: 巴什基尔语，ks-IN: 克什米尔语，tg-TJ: 塔吉克语，su-ID: 巽他语
> mr-IN: 马拉地语，ky-KG: 吉尔吉斯语，az-AZ: 阿塞拜疆语
> ```

### DolphinAsr-base 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-base-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx) |
| DolphinAsr-base-int8-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx) |
| DolphinAsr-base-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx-opt) |
| DolphinAsr-base-int8-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |

### DolphinAsr-small 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-small-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx) |
| DolphinAsr-small-int8-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx) |
| DolphinAsr-small-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx-opt) |
| DolphinAsr-small-int8-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx-opt) |

---

## FireRedAsr 系列

### FireRedAsr-AED 中英模型（v1）

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr-aed-large-zh-en-onnx-offline-20250124 | 非流式 | 中文、英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr-aed-large-zh-en-onnx-offline-20250124) |

### FireRedAsr2-AED 中英模型（v2）

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr2-aed-large-zh-en-onnx-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212) |

---

## Fun-ASR 系列

> **说明**  
> - 模型背景：由通义实验室推出的**端到端语音识别大模型**，基于数千万小时真实语音数据训练，具备强上下文理解与行业适配能力  
> - 功能特性：全系**非流式、支持标点、支持时间戳**，支持低延迟实时转写，远场高噪声场景识别准确率可达93%  
> - 版本标识释义：  
>   - `int8`：INT8 量化版本，体积更小、推理速度更快、适合端侧部署  
>   - `LLM`：大模型增强版，上下文理解更强，抑制识别幻觉  
>   - `CTC`：经典 CTC 架构轻量版，推理轻量化  
>   - `MLT`：多语言通用版，覆盖31种语言  
>   - `split-adaptor`：特征适配模块分离部署版本
> - 语种与能力说明：  
>   - **Fun-ASR-Nano**：支持中文、英文、日语；7种方言（吴语、粤语、闽语、客家话、赣语、湘语、晋语）；26种地方口音（河南、山西、湖北、四川、重庆、云南、贵州、广东、广西、陕西、河北、山东、安徽、天津、宁夏、辽宁、甘肃、湖南、黑龙江、吉林、内蒙古、江苏、浙江、福建、江西、海南）；额外支持歌词识别、说唱语音识别  
>   - **Fun-ASR-MLT-Nano**：共支持31种语言：中文、英文、粤语、日语、韩语、越南语、印尼语、泰语、马来语、菲律宾语、阿拉伯语、印地语、保加利亚语、克罗地亚语、捷克语、丹麦语、荷兰语、爱沙尼亚语、芬兰语、希腊语、匈牙利语、爱尔兰语、拉脱维亚语、立陶宛语、马耳他语、波兰语、葡萄牙语、罗马尼亚语、斯洛伐克语、斯洛文尼亚语、瑞典语  
> - 行业优势：在教育、金融等垂直领域表现优异，可精准识别专业术语，有效抑制幻觉生成与语言混淆问题

### Fun-ASR-Nano 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-Nano-2512-LLM-onnx | 非流式 | 中、英、日语；含7种方言+26种地方口音 + 歌词/说唱识别 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-onnx) |
| Fun-ASR-Nano-2512-LLM-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-int8-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx) |
| Fun-ASR-Nano-2512-CTC-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-onnx) |
| Fun-ASR-Nano-2512-CTC-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-int8-onnx) |

### Fun-ASR-MLT-Nano 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-MLT-Nano-2512-onnx | 非流式 | 31种多语言 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-onnx) |
| Fun-ASR-MLT-Nano-2512-int8-onnx | 非流式 | 31种多语言 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-int8-onnx) |

---

## FunASR 系列

### Paraformer 中英模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-en-onnx-offline | 非流式 | 中文(zh), 英文(en) | 否 | 否 | [huggingface](https://huggingface.co/manyeyes/speech_paraformer-large_asr_nat-zh-cn-16k-common-vocab8404-onnx), [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-offline) |
| paraformer-large-zh-en-timestamp-onnx-offline | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-timestamp-onnx-offline) |
| paraformer-large-en-onnx-offline | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-en-onnx-offline) |
| paraformer-large-zh-en-onnx-online | 流式 | 中文、英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-online) |

### Paraformer 粤/中英多语言模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805 | 非流式 | 中、粤、英 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805 | 非流式 | 中、粤、英 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208 | 流式 | 中、粤、英 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208) |

### SeACo-Paraformer 热词定制模型

SeACoParaformer是阿里巴巴语音实验室提出的新一代热词定制化非自回归语音识别模型。相比于上一代基于CLAS的热词定制化方案，SeACoParaformer解耦了热词模块与ASR模型，通过后验概率融合的方式进行热词激励，使激励过程可见可控，并且热词召回率显著提升。

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-seaco-large-zh-timestamp-onnx-offline | 非流式 | 中文,支持热词定制 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-seaco-large-zh-timestamp-onnx-offline) |

### SenseVoice 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| sensevoice-small-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-onnx) |
| sensevoice-small-int8-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-int8-onnx) |
| sensevoice-small-wenetspeech-yue-onnx | 非流式 | 粤、中、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-onnx) |
| sensevoice-small-wenetspeech-yue-int8-onnx | 非流式 | 粤、中、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-int8-onnx) |
| sensevoice-small-split-embed-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-split-embed-onnx) |

---

## K2TransducerAsr 系列

### 流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-lstm-en-onnx-online-csukuangfj-20220903 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-en-onnx-online-csukuangfj-20220903) |
| k2transducer-lstm-zh-onnx-online-csukuangfj-20221014 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-zh-onnx-online-csukuangfj-20221014) |
| k2transducer-zipformer-en-onnx-online-weijizhuang-20221202 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-weijizhuang-20221202) |
| k2transducer-zipformer-en-onnx-online-zengwei-20230517 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-zengwei-20230517) |
| k2transducer-zipformer-multi-zh-hans-onnx-online-20231212 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-multi-zh-hans-onnx-online-20231212) |
| k2transducer-zipformer-ko-onnx-online-johnbamma-20240612 | 流式 | 韩文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ko-onnx-online-johnbamma-20240612) |
| k2transducer-zipformer-ctc-small-zh-onnx-online-20250401 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-online-20250401) |
| k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630) |

### 非流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-conformer-en-onnx-offline-csukuangfj-20220513 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-en-onnx-offline-csukuangfj-20220513) |
| k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727) |
| k2transducer-zipformer-en-onnx-offline-yfyeung-20230417 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-offline-yfyeung-20230417) |
| k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615) |
| k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902) |
| k2transducer-zipformer-zh-en-onnx-offline-20231122 | 非流式 | 中英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-en-onnx-offline-20231122) |
| k2transducer-zipformer-cantonese-onnx-offline-20240313 | 非流式 | 粤语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-cantonese-onnx-offline-20240313) |
| k2transducer-zipformer-th-onnx-offline-yfyeung-20240620 | 非流式 | 泰语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-th-onnx-offline-yfyeung-20240620) |
| k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801 | 非流式 | 日语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801) |
| k2transducer-zipformer-ru-onnx-offline-20240918 | 非流式 | 俄语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ru-onnx-offline-20240918) |
| k2transducer-zipformer-vi-onnx-offline-20250420 | 非流式 | 越南语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-vi-onnx-offline-20250420) |
| k2transducer-zipformer-ctc-zh-onnx-offline-20250703 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-zh-onnx-offline-20250703) [github](https://github.moeyy.xyz/https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-zipformer-ctc-zh-int8-2025-07-03.tar.bz2) |
| k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716) |

---

## MedAsr 系列

> **说明**  
> - 模型架构：基于 **Conformer** 架构，由 Google Health 推出医疗场景专用语音识别模型  
> - 适用场景：适合放射科口述、医患对话、医学病历转录等医疗听写任务  
> - 支持语种：仅 **英语**（美式英语为主）  
> - 模型特点：经约5000小时医疗语音数据预训练，医学专业术语识别能力强；对非标准药名、日期时间类结构化数据识别存在波动，适合二次微调适配业务场景

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| medasr-onnx | 非流式 | 英语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/medasr-onnx) |

---

## moonshine 系列

### moonshine-tiny 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-tiny-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-onnx) |
| moonshine-tiny-int8-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-int8-onnx) |
| moonshine-tiny-en-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-en-onnx) |
| moonshine-tiny-zh-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-onnx) |
| moonshine-tiny-zh-int8-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-int8-onnx) |
| moonshine-tiny-vi-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-onnx) |
| moonshine-tiny-vi-int8-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-int8-onnx) |
| moonshine-tiny-uk-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-onnx) |
| moonshine-tiny-uk-int8-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-int8-onnx) |
| moonshine-tiny-ko-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-onnx) |
| moonshine-tiny-ko-int8-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-int8-onnx) |
| moonshine-tiny-ja-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-onnx) |
| moonshine-tiny-ja-int8-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-int8-onnx) |
| moonshine-tiny-ar-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-onnx) |
| moonshine-tiny-ar-int8-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-int8-onnx) |
| moonshine-tiny-fr-onnx | 非流式 | 法语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-onnx) |
| moonshine-tiny-fr-int8-onnx | 非流式 | 法语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-int8-onnx) |

### moonshine-base 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-base-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-onnx) |
| moonshine-base-int8-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-int8-onnx) |
| moonshine-base-en-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-en-onnx) |
| moonshine-base-zh-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-onnx) |
| moonshine-base-zh-int8-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-int8-onnx) |
| moonshine-base-vi-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-vi-onnx) |
| moonshine-base-vi-int8-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-vi-int8-onnx) |
| moonshine-base-uk-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-onnx) |
| moonshine-base-uk-int8-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-int8-onnx) |
| moonshine-base-ko-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-onnx) |
| moonshine-base-ko-int8-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-int8-onnx) |
| moonshine-base-ja-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-onnx) |
| moonshine-base-ja-int8-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-int8-onnx) |
| moonshine-base-ar-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-onnx) |
| moonshine-base-ar-int8-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-int8-onnx) |

---

## WeNet 系列

### 流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-online-20210601 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-online-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-online-20220506 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-online-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-online-20210728 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-online-20210728) |

### 非流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-offline-20210601 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-offline-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728) |

---

## Whisper 系列

> **说明**  
> 1. 后缀带 `-kv` 代表启用 KV Cache 推理加速  
> 2. 全系模型**支持标点、支持时间戳**，默认输出段落级时间戳，可通过参数开启词级时间戳  
> 3. 语种范围：  
>    - 标准多语言版（tiny/small/medium/large-v1/large-v2）：共支持 **99 种语言**（含中文、粤语、英语、日语、韩语、俄语、阿拉伯语、越南语、乌克兰语等全球主流语种）  
>    - large-v3 / large-v3-turbo 系列：在99种语言基础上扩充低资源语种，总计约 **106 种**，新增：**祖鲁语（zu）、毛利语（mi）、斯瓦希里语（sw）、豪萨语（ha）** 等，对应语种识别效果显著增强  
>    - 完整语种及代码：
> ```
> af(南非荷兰语), am(阿姆哈拉语), ar(阿拉伯语), as(阿萨姆语), az(阿塞拜疆语), 
> ba(巴什基尔语), be(白俄罗斯语), bg(保加利亚语), bn(孟加拉语), bo(藏语), br(布列塔尼语), bs(波斯尼亚语), 
> ca(加泰罗尼亚语), cs(捷克语), cy(威尔士语), 
> da(丹麦语), de(德语), 
> el(希腊语), en(英语), es(西班牙语), et(爱沙尼亚语), eu(巴斯克语), 
> fa(波斯语), fi(芬兰语), fo(法罗语), fr(法语), 
> ga(爱尔兰语), gl(加利西亚语), gu(古吉拉特语), 
> ha(豪萨语), haw(夏威夷语), he(希伯来语), hi(印地语), hr(克罗地亚语), hu(匈牙利语), hy(亚美尼亚语), 
> id(印度尼西亚语), ig(伊博语), is(冰岛语), it(意大利语), 
> ja(日语), jv(爪哇语), 
> ka(格鲁吉亚语), kk(哈萨克语), km(高棉语), kn(卡纳达语), ko(韩语), ku(库尔德语), ky(吉尔吉斯语), 
> la(拉丁语), lb(卢森堡语), lg(卢干达语), lt(立陶宛语), lv(拉脱维亚语), 
> mai(迈蒂利语), mg(马达加斯加语), mi(毛利语), mk(马其顿语), ml(马拉雅拉姆语), mn(蒙古语), mr(马拉地语), ms(马来语), mt(马耳他语), my(缅甸语), 
> ne(尼泊尔语), nl(荷兰语), no(挪威语), nso(北索托语), ny(齐切瓦语), 
> oc(奥克语), om(奥罗莫语), or(奥里亚语), 
> pa(旁遮普语), pl(波兰语), ps(普什图语), pt(葡萄牙语), 
> ro(罗马尼亚语), ru(俄语), rw(卢旺达语), 
> sa(梵语), sd(信德语), si(僧伽罗语), sk(斯洛伐克语), sl(斯洛文尼亚语), sm(萨摩亚语), sn(绍纳语), so(索马里语), sq(阿尔巴尼亚语), sr(塞尔维亚语), ss(斯瓦蒂语), st(南索托语), su(巽他语), sv(瑞典语), sw(斯瓦希里语), 
> ta(泰米尔语), te(泰卢固语), tg(塔吉克语), th(泰语), ti(提格雷尼亚语), tk(土库曼语), tl(他加禄语), tn(茨瓦纳语), to(汤加语), tr(土耳其语), ts(聪加语), tt(鞑靼语), tw(特维语), 
> ug(维吾尔语), uk(乌克兰语), ur(乌尔都语), uz(乌兹别克语), 
> ve(文达语), vi(越南语), vo(沃拉普克语), 
> wa(瓦隆语), wo(沃洛夫语), 
> xh(科萨语), 
> yi(意第绪语), yo(约鲁巴语), 
> zh(中文), yue(粤语), zu(祖鲁语)
> ```
>    - 语种代码简写：
> ```
> af, am, ar, as, az,
> ba, be, bg, bn, bo, br, bs,
> ca, cs, cy,
> da, de, el, en, es, et, eu,
> fa, fi, fo, fr, ga, gl, gu,
> ha, haw, he, hi, hr, hu, hy,
> id, ig, is, it,
> ja, jv,
> ka, kk, km, kn, ko, ku, ky,
> la, lb, lg, lt, lv,
> mai, mg, mi, mk, ml, mn, mr, ms, mt, my,
> ne, nl, no, nso, ny,
> oc, om, or,
> pa, pl, ps, pt,
> ro, ru, rw,
> sa, sd, si, sk, sl, sm, sn, so, sq, sr, ss, st, su, sv, sw,
> ta, te, tg, th, ti, tk, tl, tn, to, tr, ts, tt, tw,
> ug, uk, ur, uz,
> ve, vi, vo,
> wa, wo, xh,
> yi, yo,
> zh, yue, zu
> ```

### whisper-tiny 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-tiny-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx) |
| whisper-tiny-onnx-kv | 非流式 | 99种多语言 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx-kv) |
| whisper-tiny-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-en-onnx) |

### whisper-small 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-small-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-onnx) |
| whisper-small-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-en-onnx) |
| whisper-small-cantonese-onnx | 非流式 | 粤语、中文、英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-cantonese-onnx) |

### whisper-medium 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-medium-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-onnx) |
| whisper-medium-int8-onnx-kv | 非流式 | 99种多语言 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-int8-onnx-kv) |
| whisper-medium-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-en-onnx) |
| whisper-medium-yue-onnx-kv | 非流式 | 粤语 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-onnx-kv) |
| whisper-medium-yue-int8-onnx-kv | 非流式 | 粤语 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-int8-onnx-kv) |

### whisper-large 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-large-v1-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v1-onnx) |
| whisper-large-v2-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v2-onnx) |
| whisper-large-v3-onnx | 非流式 | 约106种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-onnx) |
| whisper-large-v3-turbo-onnx | 非流式 | 约106种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-onnx) |
| whisper-large-v3-turbo-zh-onnx | 非流式 | 中文 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-onnx) |
| whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016 | 非流式 | 中文 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016) |

### Distil-Whisper 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| distil-whisper-small-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-en-onnx) |
| distil-whisper-medium-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-medium-en-onnx) |
| distil-whisper-large-v2-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-en-onnx) |
| distil-whisper-large-v3-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v3-en-onnx) |
| distil-whipser-large-v3.5-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whipser-large-v3.5-en-onnx) |
| distil-whisper-large-v2-multi-hans-onnx | 非流式 | 中文（兼容99种多语言） | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-multi-hans-onnx) |
| distil-whisper-small-cantonese-onnx-alvanlii-20240404 | 非流式 | 粤语、中文、英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-cantonese-onnx-alvanlii-20240404) |

---


> **通用说明**  
> - `int8` = 量化版，体积更小、速度更快  
> - `kv` / `selfcrosskv` / `selfcrosskvstack` / `opt` = 推理优化版本  
> - 部分模型提供 HuggingFace 或 GitHub 下载源，详见各表

---

## v1.0/zh/cli/models/selection-guide/vad.md

# VAD 模型
## FSMN-VAD 系列
> **说明**
> - 模型背景：由阿里巴巴达摩院研发的工业级语音活性检测模型，基于 FSMN-Monophone 架构设计，为16k中文通用VAD模型，原生适配 FunASR 框架与 Paraformer-large 长音频场景。
> - 功能特性：依托FSMN结构充分利用上下文信息，推理速度快、时延可控；采用Monophone细分建模单元，提升特征区分能力，降低识别错误。支持音频文件、URL、二进制流、音频数组、wav.scp列表等多种输入，可自定义尾部静音时长、语音噪声阈值等参数；全平台兼容 Linux-x86_64、macOS、Windows，可与ASR、标点模块自由组合使用。
> - 开源仓库：https://github.com/modelscope/FunASR

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| alifsmnvad-onnx | 通用标准版，综合表现均衡，默认推荐 | [modelscope](https://modelscope.cn/models/manyeyes/alifsmnvad-onnx) |

---

## Silero-VAD 系列
> **说明**
> - 模型背景：由开源社区 snakers4 推出的深度学习语音活性检测模型，主流开源VAD方案，适配16kHz音频输入。
> - 功能特性：对语音执行预加重、分帧、加窗等预处理后，通过神经网络学习语音特征，精准区分语音与非语音片段；可根据噪声环境自适应调整检测阈值，在嘈杂场景下表现优异，迭代版本持续优化抗噪能力。
> - 开源仓库：https://github.com/snakers4/silero-vad

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| silero-vad-onnx | 基础版本，适用于常规通用场景 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-onnx) |
| silero-vad-v5-onnx | V5 迭代版，优化噪声环境适配能力 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v5-onnx) |
| silero-vad-v6-onnx | V6 最新版本，嘈杂环境检测效果更佳 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v6-onnx) |

---

## v1.0/zh/cli/models/selection-guide/punc.md

# Punc 模型
## CT-Transformer 系列
>  **说明**
> - 模型背景：由阿里巴巴达摩院开源的标点模型，基于 **Controllable Time-delay Transformer（CT-Transformer）** 架构打造，主要用于语音识别结果后处理，完成文本标点预测与恢复。
> - 功能特性：模型由 **Embedding、Encoder、Predictor** 三部分构成：Embedding 融合词向量与位置向量；Encoder 支持 Transformer、Conformer 等多种网络结构；Predictor 负责逐 Token 预测标点类型。针对传统 Transformer 推理时延高、标点结果反复刷新的问题，CT-Transformer 在保证精度不变的前提下实现**可控推理时延**，适配实时业务场景。基于通用领域业务数据集测试：精确率 53.8%、召回率 60.0%、F1 值 56.5%；训练样本总量约 3300 万条。
> - 开源仓库：https://github.com/modelscope/FunASR


**名词释义**
- `int8`：INT8 量化版本，压缩模型体积、加快推理速度，存在小幅精度损耗
- `mge`：针对 MatMul、Gather、Embed 核心层专项量化优化，进一步缩减模型体积，提升加载与推理速度，精度可能略有下降

### 模型列表
| 模型名称 | 词汇量 | 说明 | 下载地址 |
| ---- | ---- | ---- | ---- |
| alicttransformerpunc-zh-en-onnx | 272727 | 标准原版，中英文通用标点模型 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-onnx) |
| alicttransformerpunc-zh-en-int8-onnx | 272727 | 标准版 INT8 量化，体积更小、推理提速 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-int8-onnx) |
| alicttransformerpunc-zh-en-mge-int8-onnx | 272727 | 标准版 + 核心层MGE优化 + INT8量化，加载、推理速度进一步提升，精度略有下降 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-mge-int8-onnx) |
| alicttransformerpunc-large-zh-en-onnx | 471067 | 大参数量原版，标点识别精度更高 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-onnx) |
| alicttransformerpunc-large-zh-en-int8-onnx | 471067 | 大参数量版 INT8 量化，兼顾精度与推理速度 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-int8-onnx) |
| alicttransformerpunc-large-zh-en-mge-int8-onnx | 471067 | 大参数量版 + 核心层MGE优化 + INT8量化，综合运行效率最优，精度略有下降 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-mge-int8-onnx) |

---

## FireRedPunc 系列
> **说明**
> - 模型背景：FireRedPunc 是 **FireRedASR2S** 一体化语音系统中的独立标点预测模块，基于 BERT 架构开发，专为语音识别后处理场景设计，支持中英文双语标点恢复。
> - 功能特性：该模型综合性能达到业界SOTA水准，**平均F1分数 78.90%**，在多领域中文、英文数据集上均表现出色，适配各类离线、实时语音转写业务。
> - 开源仓库：https://github.com/FireRedTeam/FireRedASR2S

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| FireRedPunc-zh-en-onnx | 中英文通用标点预测模型，综合精度优异，SOTA级别表现 | [modelscope](https://modelscope.cn/models/manyeyes/FireRedPunc-zh-en-onnx) |



---

## v1.0/zh/cli/advanced/index.md

# 高级用法

本章节介绍 ManySpeech-CLI 的高级配置和集成技巧。

## 内容概览

- [环境变量配置](./environment-vars) - 通过环境变量预设参数
- [批量处理脚本](./batch-processing) - 自动化批量识别
- [性能优化](./performance) - 调优推理速度和精度

## 适用场景

- CI/CD 集成
- 大规模音频转写
- 服务端部署
- 自定义工作流


---

## v1.0/zh/cli/advanced/environment-vars.md

# 环境变量配置

通过环境变量可以预设全局参数，避免每次输入。

## Windows (cmd)

```cmd
set MANYSPEECH_TYPE=online
set MANYSPEECH_METHOD=chunk
set MANYSPEECH_THREADS=4
set MANYSPEECH_FORMAT=srt
set MANYSPEECH_OUTPUT=D:\Output
manyspeech asr -i mic
```

## Windows (PowerShell)

```powershell
$env:MANYSPEECH_TYPE="online"
$env:MANYSPEECH_METHOD="chunk"
$env:MANYSPEECH_THREADS="4"
$env:MANYSPEECH_FORMAT="srt"
$env:MANYSPEECH_OUTPUT="D:\Output"
manyspeech asr -i mic
```

## Linux/macOS

```bash
export MANYSPEECH_TYPE=online
export MANYSPEECH_METHOD=chunk
export MANYSPEECH_THREADS=4
manyspeech asr -i mic
```

## 支持的环境变量

| 变量名 | 对应参数 | 说明 |
|--------|----------|------|
| `MANYSPEECH_BASE` | `--base` | 模型根目录 |
| `MANYSPEECH_OUTPUT` | `--output` | 输出目录 |
| `MANYSPEECH_THREADS` | `--threads` | 线程数 |
| `MANYSPEECH_ACCURACY` | `--accuracy` | 精度 |
| `MANYSPEECH_TYPE` | `-t, --type` | 识别类型 |
| `MANYSPEECH_METHOD` | `-m, --method` | 处理方式 |
| `MANYSPEECH_INPUT` | `-i, --input` | 输入源 |
| `MANYSPEECH_FORMAT` | `--format` | 输出格式 |
| `MANYSPEECH_MODEL` | `-md, --model` | 主模型 |
| `MANYSPEECH_MODEL2` | `--model2` | 副模型 |
| `MANYSPEECH_VAD` | `--vad` | VAD模型 |
| `MANYSPEECH_PUNC` | `--punc` | 标点模型 |

> 💡 **优先级**：命令行参数 > 环境变量 > 配置文件


---

## v1.0/zh/cli/advanced/batch-processing.md

# 批量处理脚本

## Windows 批处理

```batch
@echo off
set INPUT_DIR=D:\audio
set OUTPUT_DIR=D:\output

for %%f in ("%INPUT_DIR%\*.wav") do (
    echo Processing %%f...
    manyspeech --output "%OUTPUT_DIR%" asr -t offline -m chunk --format srt --threads 4 -f "%%f"
)
echo Done!
pause
```

## PowerShell 脚本

```powershell
# batch-process.ps1
param(
    [string]$inputDir = "D:\audio",
    [string]$outputDir = "D:\output"
)

Get-ChildItem $inputDir -Filter *.wav | ForEach-Object {
    Write-Host "Processing $($_.Name)..." -ForegroundColor Green
    & manyspeech --output $outputDir asr -t offline -m chunk --format srt --threads 4 -f $_.FullName
}

Write-Host "All files processed!" -ForegroundColor Green
```

## 并发处理（高级）

使用 PowerShell 并行处理：

```powershell
$files = Get-ChildItem "D:\audio" -Filter *.wav
$files | ForEach-Object -Parallel {
    & manyspeech asr -t offline -f $_.FullName
} -ThrottleLimit 4
```

## 配合 ffmpeg 预处理

```batch
for %%f in ("*.mp4") do (
    ffmpeg -i "%%f" -vn -acodec pcm_s16le -ar 16000 -ac 1 "temp.wav"
    manyspeech asr -t offline -f temp.wav --format srt > "%%~nf.srt"
    del temp.wav
)
```


---

## v1.0/zh/cli/advanced/performance.md

# 性能优化

## 线程数调优

```bash
# 自动检测CPU核心数（推荐）
manyspeech --threads 0 asr -t offline -f audio.wav

# 手动设置（例如8核）
manyspeech --threads 8 asr -t offline -f audio.wav
```

## 模型精度选择

| 精度 | 速度 | 精度 | 内存 |
|------|------|------|------|
| `int8` | 快 | 较高 | 低 |
| `fp32` | 慢 | 最高 | 高 |

```bash
# 使用 int8（默认，推荐）
manyspeech asr -t offline --accuracy int8 -f audio.wav

# 使用 fp32（更高精度）
manyspeech asr -t offline --accuracy fp32 -f audio.wav
```

## 处理方式选择

| 方式 | 内存占用 | 延迟 | 适用 |
|------|----------|------|------|
| `one` | 高 | 高（等整体结束） | 短音频（<30秒） |
| `chunk` | 低 | 低（流式输出） | 长音频、实时 |

```bash
# 长音频推荐 chunk
manyspeech asr -t offline -m chunk -f long_audio.wav
```

## VAD 优化

嘈杂环境使用 Silero-VAD：

```bash
manyspeech --vad silero-vad-v6-onnx asr -t online -i mic
```

## 性能测试建议

- 使用 `--debug` 查看详细耗时
- 逐步增加 `--threads` 找到最佳值（通常 = CPU核心数）
- 对于长音频，`chunk` 方式比 `one` 更省内存


---

## v1.0/zh/cli/reference/index.md

# 参考资料

本章节提供完整的命令参考和更新历史。

## 内容

- [完整参数说明](./parameters) - 所有命令行参数的详细说明
- [更新日志](./changelog) - 版本迭代记录

## 快速查找

如需快速查找某个参数，可以使用：

```bash
manyspeech --help
manyspeech asr --help
manyspeech vad --help
manyspeech punc --help
```


---

## v1.0/zh/cli/reference/parameters.md

# 完整参数说明

## 全局选项

| 参数 | 说明 | 默认值 | 环境变量 |
|------|------|--------|----------|
| `-b, --base <路径>` | 模型根目录 | 程序目录 | `MANYSPEECH_BASE` |
| `-o, --output <目录>` | 工作目录 | 当前目录 | `MANYSPEECH_OUTPUT` |
| `--accuracy <fp32/int8>` | 模型推理精度 | `int8` | `MANYSPEECH_ACCURACY` |
| `--threads <数量>` | 推理线程数，0=自动检测 | `2` | `MANYSPEECH_THREADS` |
| `--debug` | 启用调试输出模式 | — | — |
| `--save-default` | 保存当前参数为默认配置 | — | — |
| `--show-config` | 显示当前配置信息 | — | — |
| `--reset-config` | 重置配置为默认值 | — | — |

## asr 子命令选项

| 参数 | 说明 | 默认值 | 环境变量 |
|------|------|--------|----------|
| `-t, --type <online/offline/2pass>` | 识别类型（必选） | — | `MANYSPEECH_TYPE` |
| `-m, --method <one/batch/chunk>` | 处理方式 | `chunk` | `MANYSPEECH_METHOD` |
| `-i, --input <file/mic>` | 输入源 | `file` | `MANYSPEECH_INPUT` |
| `--format <json/text/srt/vtt>` | 输出格式 | `text` | `MANYSPEECH_FORMAT` |
| `-f, --files <文件...>` | 待识别音频文件（支持多文件） | — | — |
| `-md, --model <名称>` | 主模型名称 | 自动匹配 | `MANYSPEECH_MODEL` |
| `--model2 <名称>` | 2pass 副模型名称 | 自动匹配 | `MANYSPEECH_MODEL2` |
| `--vad <名称>` | VAD模型名称 | `alifsmnvad-onnx` | `MANYSPEECH_VAD` |
| `--punc <名称>` | 标点模型名称 | `alicttransformerpunc-zh-en-mge-int8-onnx` | `MANYSPEECH_PUNC` |

## vad 子命令选项

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-t, --type <online/offline>` | 检测类型（必选） | — |
| `-m, --method <one/batch/chunk>` | 处理方式 | `chunk` |
| `-i, --input <file/mic>` | 输入源 | `file` |
| `--format <wav/pcm/raw>` | 输出格式 | `wav` |
| `-f, --files <文件...>` | 输入音频文件列表 | — |
| `--vad <名称>` | VAD模型名称 | `alifsmnvad-onnx` |

## punc 子命令选项

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--text <文本>` | 需要添加标点的文本 | — |
| `-f, --files <文件...>` | 输入文件列表 | — |
| `--split <数量>` | 文本分片大小 | `15` |
| `--format <json/text>` | 输出格式 | `text` |
| `--punc <名称>` | 标点模型名称 | `alicttransformerpunc-zh-en-mge-int8-onnx` |


---

## v1.0/zh/cli/reference/changelog.md

# 更新日志

## 2026-05-23

- 重构命令行架构，采用子命令模式
  - `asr` - 语音识别（支持 online/offline/2pass）
  - `vad` - 语音端点检测
  - `punc` - 标点符号恢复
- 新增 `--debug` 调试模式

## 2026-05-21

- 新增独立语音端点检测命令：`vad`

## 2026-05-19

- 新增独立标点恢复命令：`punc`

## 2026-05-12

- 新增配置文件管理，支持参数持久化

## 2026-05-11

- 重构命令行解析，支持参数智能补全

## 2026-05-08

- 新增更多模型支持
- 优化终端输出格式

## 2025-09-22

- 支持 `fsmn-vad` / `silero-vad` 双VAD模型切换

## 2025-09-09

- 新增 `2pass` 识别模式，优化时间戳精度

## 2025-09-05

- 支持 SRT字幕、JSON、纯文本等多格式输出

## 2025-08-29

- 首发 `manyspeech-cli`


---

