# 生成控制、日志与线程

这篇按参数组说明 Onar.Cli 的行为。想直接查选项、默认值与约束，请跳到最后提供的[参数完整参考](/onar/cli/reference/parameters.md)。

## 生成长度与采样

| 选项                         | 控制什么                          | 实用建议                               |
| -------------------------- | ----------------------------- | ---------------------------------- |
| `--max-new-tokens`         | 本次最多生成多少 token；必须 > 0         | 先设为 256–768 观察，再按任务加长；它与思考预算是分开的配额 |
| `--temperature`            | logits 缩放；0 表示不缩放，必须有限且 ≥ 0   | 越小越保守；事实抽取 `precise` 直接关闭采样        |
| `--top-p`                  | nucleus sampling 的概率阈值，(0, 1] | 0.9–0.95 是常见起点；不要设 0 或 > 1         |
| `--top-k`                  | 只保留概率最高的 K 个候选；0 关闭 Top-K     | `precise` 默认 10，角色扮演默认 40          |
| `--repetition-penalty`     | 对已生成 token 的重复惩罚，必须有限且 > 0    | 1.0 表示不额外惩罚；过高可能破坏正常重复             |
| `--sample` / `--no-sample` | 开启采样或贪心 argmax；互斥             | 要可复现的抽取型结果时用 `--no-sample`         |

`precise` 关闭采样时，温度 / top-p / top-k 的影响通常消失；但保留它们可以在之后打开采样时复用。所有选项都是“显式给谁覆盖谁”，未给出的使用场景预设。

## 思考预算与显示

```powershell
# 思考更长，但仍把完整答案配额留在预算之外
dotnet run --project Onar.Cli -- "证明根号 2 是无理数" --scene deep --thinking-budget 512 --max-new-tokens 1024

# 隐藏思考段（不改变实际是否生成）
dotnet run --project Onar.Cli -- "求解 23 * 17" --scene deep --think-mode on --hide-thinking --no-stream
```

- `--thinking-budget` 必须 ≥ 0；0 表示不按预算强制关闭思考。
- 拆图引擎会在思考尚未结束时尝试注入 `</think>`，然后继续以完整 `--max-new-tokens` 配额生成答案。此机制依赖模型的思考标记行为。
- `--show-thinking`（默认显示）与 `--hide-thinking` 互斥。隐藏由 `ThinkingOutputFilter` 做文本过滤，不能识别模型输出的所有非标准“思考格式”。
- 在非流式模式下隐藏思考，过滤后的文本才会整段打印；在流式模式下过滤器逐 token 工作。

## 多轮历史相关选项

虽然 CLI 一次只处理一个问题，以下选项仍通过 `GenerationConfig` 绑定到共享对话层，在自定义宿主或未来扩展中含义相同：

| 选项                                                           | 含义                        | 校验                   |
| ------------------------------------------------------------ | ------------------------- | -------------------- |
| `--multi-turn` / `--single-turn`                             | 启用或关闭会话历史（互斥）             | —                    |
| `--max-turns`                                                | 历史中保留的最大问答轮数              | ≥ 0                  |
| `--max-history-chars`                                        | 每条 assistant 历史答案保留的最大字符数 | ≥ 0；0 会把非空答案截成 `...` |
| `--max-history-tokens`                                       | 历史总 token 超过上限时丢弃最旧轮次     | ≥ 0                  |
| `--strip-thinking-in-history` / `--keep-thinking-in-history` | 存历史前移除或保留思考区段（互斥）         | —                    |
| `--sanitize-history` / `--no-sanitize-history`               | 存历史时清理 roleplay 括号片段（互斥）  | —                    |
| `--reset-on-fact-question` / `--no-reset-on-fact-question`   | 独立事实问题前清理历史（互斥）           | —                    |

默认通用值：多轮开启、最多 3 轮、每轮历史字符 400、历史 token 上限 800。改变多轮模式、think 模式或 system prompt 时，共享对话层会清理历史以避免不兼容的 KV Cache 继续复用。

## 重复与循环保护

Onar 在引擎与对话层提供两层保护：

| 选项                                             | 对应行为                            | 默认         |
| ---------------------------------------------- | ------------------------------- | ---------- |
| `--repetition-check` / `--no-repetition-check` | 检查新回答是否与近期回答高度相似；命中时丢弃重复回答并给出提示 | 开          |
| `--repetition-threshold`                       | 相似度判定阈值，须为 \[0, 1] 内的有限数        | 0.9        |
| `--loop-detection` / `--no-loop-detection`     | 检查生成 token 序列的短周期循环并提前停止        | 开          |
| `--loop-check-window`                          | 检查最近多少个生成 token                 | 20（必须 > 0） |
| `--loop-repeat-threshold`                      | 重复模式达到多少次触发停止                   | 4（必须 > 0）  |

正反开关成对互斥。关闭保护适合调试或观察模型原始行为，不应在无人值守的批处理中随意关闭。

## CPU 线程

```powershell
dotnet run --project Onar.Cli -- "解释 ONNX Runtime" --intra-op-threads 8 --inter-op-threads 1
```

- `--intra-op-threads`：单个 ONNX 算子内部的并行线程数，默认是逻辑 CPU 数的一半（至少 1），对 CPU 推理吞吐影响最大；
- `--inter-op-threads`：不同 ONNX 算子之间的并行线程数，默认 1；
- 两者都必须 > 0。线程越多不一定越快；超过适合当前 CPU / 模型的数量会带来调度、内存带宽争用甚至变慢。

启动日志会记录最终使用的引擎、场景、模型路径与线程数，便于核对。

## 流式、stdout 与 stderr

- 默认流式输出；`--stream` 可显式打开，`--no-stream` 会在生成结束后一次性输出。两项互斥。
- **模型回答只写 stdout；所有日志（包括启动信息）写 stderr**。`--log-file` 以 JSON Lines 追加日志，父目录不存在时会尝试创建；每条包含 UTC 时间、等级、类别、事件 ID、消息与可选异常。
- 当 `--log-level none` 时控制台日志被抑制；文件日志同样遵循最低等级。
- 使用管道或其他程序消费 CLI 时，请读取 stdout，并把 stderr 另存或忽略。`dotnet run` 自身可能输出构建提示，正式脚本建议先发布后直接调用 `Onar.Cli.exe`。

## 发布与排障

- 框架依赖的发布：`dotnet publish Onar.Cli/Onar.Cli.csproj -c Release -r win-x64 --self-contained false -o .\publish\onar-cli`；目标机需安装 .NET 9 Runtime。
- 若只有 stderr 日志、stdout 为空，先查看错误信息：模型文件缺失通常退出码 1，参数或生成配置无效通常为 2。
- 找不到模型？核对 `--model-path` 优先级是否压过了 `QWEN_MODEL_PATH`；拆分模型需要能识别的 `embedding.*.onnx` 与 `decoder.*.onnx` 文件，W4A32 目录请保留 `w4a32` 命名线索。

下一步：[命令实例与脚本](/onar/cli/usage/recipes.md) · [参数完整参考](/onar/cli/reference/parameters.md)。
