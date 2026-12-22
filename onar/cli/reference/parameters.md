# 参数完整参考

命令行基本形式：

```text
Onar.Cli <question> [options]
```

- `<question>` 是必需的单个位置参数，内容不能为空；命令中省略 `Onar.Cli` 部分并不代表参数可省略。
- 实际选项随版本可能变化，最终以 `Onar.Cli --help` 为准。本文对应源码版本 `0.4.0`。
- **显式给出的选项覆盖所选场景的预设；未给出的继续继承场景默认值**，而不是一律使用通用 `GenerationConfig` 构造默认。

## 输入、模型与运行

| 选项                       | 默认值                                                     | 说明 / 约束                                                                                                                                             |
| ------------------------ | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<question>`             | 必需                                                      | 用户问题或提示词；非空                                                                                                                                         |
| `--model-path <dir>`     | `QWEN_MODEL_PATH` → 程序基目录 `models\Qwen3-0.6b-int8-onnx` | 模型目录，不是单个文件；CLI 不下载模型                                                                                                                               |
| `--engine <id>`          | `qwen3-onnx`                                            | 推理引擎注册 ID；可选 `qwen3-onnx-genai`、`qwen3_5-onnx-genai`、`llama-onnx-genai`、`phi-onnx-genai`、`deepseek-onnx-genai`、`gemma-onnx-genai` 等，需模型与引擎匹配；未知引擎失败 |
| `--scene <name>`         | 自动检测                                                    | `fast_qa` / `deep` / `roleplay` / `precise` / `chitchat`；不区分大小写                                                                                     |
| `--think-mode <mode>`    | `auto`                                                  | `auto` 使用场景的 `ThinkMode`；`on` / `off` 覆盖                                                                                                            |
| `--system-prompt <text>` | 使用场景值；CLI 最终至少为 `You are a helpful assistant.`          | 覆盖本次请求的 system prompt                                                                                                                               |
| `--intra-op-threads <n>` | 逻辑 CPU 数的一半（至少 1）                                       | 算子内部线程，必须 > 0                                                                                                                                       |
| `--inter-op-threads <n>` | `1`                                                     | 算子间线程，必须 > 0                                                                                                                                        |
| `--help`、`-h`、`-?`       | —                                                       | 显示帮助并退出，退出码 0                                                                                                                                       |
| `--version`              | —                                                       | 显示程序版本并退出，退出码 0                                                                                                                                     |

## 生成长度与采样

| 选项                         | 场景默认（通用默认）   | 说明 / 约束                      |
| -------------------------- | ------------ | ---------------------------- |
| `--max-new-tokens <n>`     | 随场景（通用 256）  | 本次最多生成 token 数；必须 > 0        |
| `--thinking-budget <n>`    | 随场景（通用 256）  | 思考预算步数；必须 ≥ 0，0 表示不按预算强制结束   |
| `--temperature <x>`        | 随场景（通用 0.6）  | 采样温度；有限数且 ≥ 0，0 不缩放 logits   |
| `--top-p <x>`              | 随场景（通用 0.95） | nucleus 概率阈值；有限数且 (0, 1]     |
| `--top-k <n>`              | 随场景（通用 20）   | 保留概率最高的 K 个候选；≥ 0，0 关闭 Top-K |
| `--repetition-penalty <x>` | 随场景（通用 1.1）  | 对已生成 token 的惩罚；有限数且 > 0      |
| `--sample` / `--no-sample` | 随场景（通用开启）    | 开启采样或贪心解码；两项互斥               |
| `--stream` / `--no-stream` | 随场景（通用开启）    | 流式写 stdout，或生成完成后输出；两项互斥     |

## 思考显示与历史策略

| 选项                                                           | 场景 / 通用默认   | 说明                                            |
| ------------------------------------------------------------ | ----------- | --------------------------------------------- |
| `--show-thinking` / `--hide-thinking`                        | 开启          | 显示或过滤思考区段；两项互斥。只影响输出显示，不改变思考行为                |
| `--multi-turn` / `--single-turn`                             | 随场景（通用开启）   | 启用 / 关闭会话历史；两项互斥                              |
| `--max-turns <n>`                                            | 随场景（通用 3）   | 历史保留的最大问答轮数；≥ 0                               |
| `--max-history-chars <n>`                                    | 随场景（通用 400） | 每条 assistant 历史答案的字符截断上限；≥ 0。0 会把非空答案截为 `...` |
| `--max-history-tokens <n>`                                   | 随场景（通用 800） | 历史 token 上限，超过时丢弃最旧轮次；≥ 0                     |
| `--strip-thinking-in-history` / `--keep-thinking-in-history` | 移除开启        | 存历史前移除或保留思考区段；两项互斥                            |
| `--sanitize-history` / `--no-sanitize-history`               | 清理开启        | 清理 roleplay 括号片段或关闭；两项互斥                      |
| `--reset-on-fact-question` / `--no-reset-on-fact-question`   | 随场景（通用开启）   | 判定独立事实问题时是否清理历史；两项互斥                          |

> `Onar.Cli` 每次只处理一个请求。历史选项绑定到共享 `GenerationConfig`，便于行为一致与后续扩展；不要期待跨进程保留会话。

## 重复与循环保护

| 选项                                             | 场景 / 通用默认 | 说明                     |
| ---------------------------------------------- | --------- | ---------------------- |
| `--repetition-check` / `--no-repetition-check` | 开启        | 拦截与近期回答高度相似的整段输出；两项互斥  |
| `--repetition-threshold <x>`                   | `0.9`     | 相似度阈值；有限数且位于 \[0, 1]   |
| `--loop-detection` / `--no-loop-detection`     | 开启        | token 序列循环时提前停止；两项互斥   |
| `--loop-check-window <n>`                      | `20`      | 检查最近多少个生成 token；必须 > 0 |
| `--loop-repeat-threshold <n>`                  | `4`       | 重复模式触发停止的重复次数；必须 > 0   |

## 日志

| 选项                    | 默认值           | 说明                                                               |
| --------------------- | ------------- | ---------------------------------------------------------------- |
| `--log-level <level>` | `information` | `trace` / `debug` / `information` / `warning` / `error` / `none` |
| `--log-file <path>`   | 不写文件          | 追加 JSON Lines 日志，父目录不存在时会尝试创建；包含 UTC 时间、等级、类别、事件 ID、消息与异常文本      |

日志始终写 stderr；回答写 stdout。日志可能包含模型路径或异常堆栈，分享前请检查。

## 指定场景时的实际默认值

| 场景         | Think |  预算 | 多轮 | 最大新 token |   温度 | Top-P | Top-K | 重复惩罚 | 采样    | 历史轮数 | 历史字符 | 历史 token |
| ---------- | ----- | --: | -- | --------: | ---: | ----: | ----: | ---: | ----- | ---: | ---: | -------: |
| `fast_qa`  | 关     |   0 | 关  |       192 | 0.20 |  0.90 |    20 | 1.05 | 开     |    3 |  400 |      800 |
| `deep`     | 开     | 384 | 关  |       768 | 0.40 |  0.95 |    20 | 1.05 | 开     |    3 |  400 |      800 |
| `roleplay` | 开     | 256 | 开  |       384 | 0.70 |  0.95 |    40 | 1.10 | 开     |    5 |  600 |     1536 |
| `precise`  | 关     |   0 | 关  |       512 | 0.15 |  0.90 |    10 | 1.00 | **关** |    3 |  400 |      800 |
| `chitchat` | 开     | 192 | 开  |       256 | 0.60 |  0.95 |    20 | 1.05 | 开     |    3 |  400 |     1024 |

通用构造默认值还包括：`ShowThinking=true`、`StripThinkingInHistory=true`、`SanitizeHistory=true`、`ResetOnFactQuestion=true`、`EnableRepetitionCheck=true`、`RepetitionThreshold=0.9`、`EnableLoopDetection=true`、`LoopCheckWindow=20`、`LoopRepeatThreshold=4`。场景可覆盖这些字段，例如 `fast_qa` / `deep` / `roleplay` / `precise` 预设将 `ResetOnFactQuestion` 置为 `false`。

## 校验与错误

- 互斥对同时给出会得到解析 / 校验错误：`multi-turn`、`stream`、`sample`、`show-thinking`、`strip-thinking-in-history`、`sanitize-history`、`reset-on-fact-question`、`repetition-check`、`loop-detection` 的每一对正反开关。
- 非有限或越界的 `temperature`、`top-p`、`repetition-penalty`、`repetition-threshold`，以及非正的长度 / 线程值都会被拒绝。
- 退出码：`0` 成功或帮助 / 版本；`1` 命令行解析、模型文件缺失或推理运行错误；`2` 生成配置无效或所选引擎未注册。

延伸阅读：[生成控制与日志](/onar/cli/usage/generation.md) · [命令实例与脚本](/onar/cli/usage/recipes.md) · [从源码核对场景配置](https://github.com/onar-ai/onar/blob/master/Onar.Inference/Configurations.cs)。
