# 场景与思考模式

Onar.Cli 不要求你每次从零配置几十个参数。它先选一个**场景预设**，再把命令行中显式给出的选项覆盖到预设上；没有传的选项继续继承该场景的默认值。

## 五个场景

| 场景         | Think 默认 | 思考预算 | 多轮 | 最大新 token |   温度 | Top-P | Top-K | 重复惩罚 | 采样    | 最大历史轮数 | 单条历史字符 | 历史 token 上限 | 特点            |
| ---------- | -------- | ---: | -- | --------: | ---: | ----: | ----: | ---: | ----- | -----: | -----: | ----------: | ------------- |
| `fast_qa`  | 关        |    0 | 关  |       192 | 0.20 |  0.90 |    20 | 1.05 | 开     |      3 |    400 |         800 | 面向短事实问答，延迟优先  |
| `deep`     | 开        |  384 | 关  |       768 | 0.40 |  0.95 |    20 | 1.05 | 开     |      3 |    400 |         800 | 面向数学、证明与多步思考  |
| `roleplay` | 开        |  256 | 开  |       384 | 0.70 |  0.95 |    40 | 1.10 | 开     |      5 |    600 |        1536 | 角色扮演，温度和候选更宽松 |
| `precise`  | 关        |    0 | 关  |       512 | 0.15 |  0.90 |    10 | 1.00 | **关** |      3 |    400 |         800 | 精确复述，使用贪心解码   |
| `chitchat` | 开        |  192 | 开  |       256 | 0.60 |  0.95 |    20 | 1.05 | 开     |      3 |    400 |        1024 | 日常对话的均衡默认     |

`precise` 关闭采样，因此温度、Top-P、Top-K 对 token 选择不产生通常的随机采样效果。`fast_qa`、`deep`、`roleplay`、`precise` 在预设中关闭 `ResetOnFactQuestion`，`chitchat` 继承通用默认值 `true`。完整继承关系以仓库 `Onar.Inference/Configurations.cs` 的 `SceneConfigs` 为准。

> 多轮参数（`--multi-turn`、`--max-turns` 等）描述的是 `ChatAssistant` 的会话历史策略。**Onar.Cli 一个进程只处理一次请求**，进程结束后不会保留历史与 KV Cache。需要真正连续的多轮交互，请使用 `Onar.Console`、桌面客户端或自定义的 C# 宿主；仅在 CLI 中设置 `--multi-turn` 不会把它变成聊天程序。

## 不传 `--scene` 时如何选择

CLI 调用 `GenerationConfig.DetectScene`，按照下面**从高到低的优先级**进行简单规则匹配：

1. 匹配角色提示词（如“你现在是”“你是一个”“请你扮演”“请你当”“假装你是”）→ `roleplay`；
2. 匹配精确复述提示词（如“全文”“背诵”“原文”“一字不差”“完整地背”）→ `precise`；
3. 匹配数学 / 证明提示词（如“计算”“求解”“证明”“求…值”，或数字之间的 `+ - * /` 表达式）→ `deep`；
4. 问题长度不超过 15 个字符，且以部分事实问答模式结尾（如“是什么”“谁是”“何时”“多少”“哪首”）→ `fast_qa`；
5. 其他情况 → `chitchat`。

这是一个**规则分类器，不是语义模型**。例如“帮我写一只猫是什么”可能被误判为 `fast_qa`；“请分析这个设计的优缺点”可能落到 `chitchat` 而不是 `deep`。当规则不符合你的意图时，应显式传入 `--scene`。

## 显式指定场景

```powershell
# 强制深思考
dotnet run --project Onar.Cli -- "分析这个设计的优缺点" --scene deep

# 日常聊天使用不思考的快速问答
dotnet run --project Onar.Cli -- "你好" --scene fast_qa --think-mode off

# 要一字不差地输出原文
dotnet run --project Onar.Cli -- "把下面这段话原文复述：本地推理保留数据控制权" --scene precise --no-stream
```

`--scene` 只接受 `fast_qa`、`deep`、`roleplay`、`precise`、`chitchat`（不区分大小写），拼写错误会得到非 0 退出码。

## 思考模式的三个取值

`--think-mode` 默认是 `auto`：

| 取值          | 行为                      |
| ----------- | ----------------------- |
| `auto`（或不传） | 使用所选场景的 `ThinkMode` 默认值 |
| `on`        | 覆盖为开启思考                 |
| `off`       | 覆盖为关闭思考                 |

引擎层的实际行为：

- **开启**：输入提示以 assistant 消息起始，让模型按 checkpoint 的行为决定是否生成思考区段；
- **关闭**：当前拆图引擎会在 assistant 前缀后附加空的 `<think></think>` 段落，尝试跳过思考阶段；
- **预算**：当生成步数达到 `--thinking-budget` 且思考还未结束，引擎会尝试注入 tokenizer 编码得到的 `</think>` 标记以结束思考，再继续生成答案；设为 0 表示不按预算强制结束。

**边界**：模型是否遵循思考标记，取决于模型、tokenizer 与模板；参数不保证模型的内部推理质量或答案正确性。不同引擎的支持程度不同——例如 Onar 当前 Qwen3.5 GenAI 引擎不执行独立的思考 token 预算截断。`--show-thinking` / `--hide-thinking` 只控制输出显示，不改变是否思考。

## 覆盖系统提示词

```powershell
dotnet run --project Onar.Cli -- "介绍一下北京" --scene chitchat --system-prompt "你是一名严谨的地理老师，请用中文回答。"
```

`--system-prompt` 覆盖场景里可能存在的系统提示词；CLI 最终总会为 `AssistantConfig` 提供一个系统提示，未指定时为 `You are a helpful assistant.`。在单次 CLI 进程中没有跨命令的状态，因此它不会影响下一次调用。
