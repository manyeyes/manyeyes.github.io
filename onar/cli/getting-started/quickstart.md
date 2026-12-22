# 第一次问答

## 1. 查看帮助与版本

```powershell
dotnet run --project Onar.Cli -- --help
dotnet run --project Onar.Cli -- --version
```

`-h` 与 `-?` 也可显示帮助。帮助命令不需要模型，退出码为 0。

## 2. 指定模型运行一个最小请求

先确认模型目录里有 `tokenizer.json`、`config.json`、`embedding.int8.onnx`、`decoder.int8.onnx` 与 `decoder.int8.onnx.data`。以下命令使用拆分式 Qwen3 模型：

```powershell
dotnet run --project Onar.Cli -- "请用三句话介绍 Qwen3" `
  --model-path "D:\models\Qwen3-0.6B-int8-onnx" `
  --scene fast_qa `
  --no-stream
```

- 问题必须是一个非空字符串；包含空格或特殊字符时用引号包住。
- `--model-path` 指向**目录**，不是某个 `.onnx` 文件。
- `--scene fast_qa` 明确使用快速问答预设；省略时 CLI 会根据问题检测场景（这里是规则匹配，不是语义模型）。
- 默认流式输出；`--no-stream` 会等生成完成后一次性输出，便于重定向到文件。

## 3. 用环境变量减少重复输入

```powershell
$env:QWEN_MODEL_PATH = "D:\models\Qwen3-0.6B-int8-onnx"
dotnet run --project Onar.Cli -- "解释一下 ONNX Runtime" --scene chitchat
```

路径解析优先级：`--model-path` > `QWEN_MODEL_PATH` > 程序基目录的默认模型子目录。环境变量只在当前 PowerShell 会话生效；需要清除时执行：

```powershell
Remove-Item Env:QWEN_MODEL_PATH
```

## 4. 试一次思考与输出控制

```powershell
dotnet run --project Onar.Cli -- "求解 12 * 13，并说明步骤" `
  --scene deep `
  --think-mode on `
  --thinking-budget 256 `
  --max-new-tokens 512 `
  --show-thinking `
  --no-stream
```

- `deep` 场景默认开启思考，默认思考预算 384、最大新生成 768 token；显式参数会覆盖场景默认值。
- `--thinking-budget` 是允许思考阶段使用的 token 步数预算，不是“答案长度”；达到预算后引擎会尝试注入结束思考标记，并以 `--max-new-tokens` 的剩余配额继续生成。
- `--show-thinking` / `--hide-thinking` 控制是否把思考区段显示在输出中；后者只是输出过滤，不改变模型是否真的思考。

## 5. 记录日志

日志写入 **stderr**，回答写入 **stdout**。要让脚本只拿回答，可以重定向标准错误；要保留 JSON Lines 日志，可追加日志文件：

```powershell
dotnet run --project Onar.Cli -- "测试问题" `
  --scene chitchat `
  --log-level debug `
  --log-file ".\logs\onar-cli.jsonl" `
  --no-stream 2> .\logs\stderr.txt
```

`--log-level` 可用 `trace`、`debug`、`information`、`warning`、`error`、`none`，默认 `information`。日志可能包含模型路径和异常诊断，共享前请先检查。

## 6. 读懂结果与退出码

| 退出码 | 含义                           |
| --- | ---------------------------- |
| `0` | 请求成功，或显示帮助 / 版本              |
| `1` | 命令行解析错误、模型文件缺失，或模型 / 推理运行失败  |
| `2` | 生成配置无效、所选引擎未注册或其他参数 / 配置请求错误 |

- 找不到模型文件时，终端会显示中文“模型文件不存在”及缺失路径，通常退出码为 1。
- `--temperature -1`、`--top-p 0`、互斥选项同时出现、未知场景等会给出参数错误并返回非 0；不要把 stderr 里的日志内容当作模型回答。
- 如果你只需要程序可解析的输出，当前 CLI 没有 JSON 输出模式，请在宿主脚本中处理纯文本 stdout。

下一步：[场景与思考模式](/onar/cli/usage/scenes.md) · [生成控制与日志](/onar/cli/usage/generation.md) · [完整参数表](/onar/cli/reference/parameters.md)。
