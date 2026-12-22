# Onar.Cli 命令行

**一条命令，把本地模型变成可脚本化的 AI 能力。**

Onar.Cli 是 Onar 的单次问答命令行入口，使用 `System.CommandLine 2.0.13` 解析参数，底层通过共享的 `ChatAssistant` 调用推理引擎。它面向批处理脚本、开发调试、CI 中的本地推理验证，以及希望显式控制思考预算与采样参数的用户。

```powershell
# 在仓库根目录运行；请先准备好兼容的本地模型目录
dotnet run --project Onar.Cli -- "解释 KV Cache 的作用" `
  --model-path "D:\models\Qwen3-1.7B-int8-onnx" `
  --scene deep --max-new-tokens 512 --thinking-budget 256
```

> 上面的 `--` 是 `dotnet run` 用来分隔自身选项与 Onar.Cli 参数的符号，不是 Onar.Cli 的参数。发布为可执行文件后，可直接运行 `Onar.Cli.exe "问题" --model-path ...`。

## 它在 Onar 中的位置

| 入口           | 交互方式                            | 典型用途                 |
| ------------ | ------------------------------- | -------------------- |
| **Onar.Cli** | 一次进程处理一个请求，完成后退出                | 脚本、单次问答、参数实验、日志采集    |
| Onar.Console | 交互式多轮对话，支持 `reset`、`memory` 等命令 | 在终端里连续聊天与快速试验        |
| Onar.Desktop | Avalonia 图形工作台                  | 日常本地对话、模型管理、知识库、本地账户 |

三者共享 `Onar.Inference` 的推理内核与场景配置，但职责不同：**CLI 不是多轮聊天程序**，也不会像桌面端那样自动下载模型。需要连续上下文时，CLI 的多轮历史只在单次进程内的多轮策略中起作用；跨命令不保留状态。

## 它的几个抓手

- **场景预设**：`fast_qa`、`deep`、`roleplay`、`precise`、`chitchat`，不传 `--scene` 时按关键词 / 长度规则检测。
- **思考控制**：`--think-mode auto|on|off`、`--thinking-budget`、`--show-thinking` / `--hide-thinking`；显示开关只影响输出层。
- **生成参数**：长度、温度、Top-P、Top-K、重复惩罚、采样开关、流式 / 非流式、多轮历史与重复 / 循环保护。
- **本地运行细节**：CPU 线程数、JSON Lines 日志文件、日志级别、`QWEN_MODEL_PATH` 环境变量。
- **可脚本化契约**：回答写入 stdout，日志写入 stderr，成功输出默认不带额外格式；退出码区分参数 / 配置错误与运行错误。

## 文档地图

1. [环境与构建](/onar/cli/getting-started/index.md)：.NET 9 SDK、克隆与构建、CPU / GPU 发布、模型目录准备与运行验证。
2. [第一次问答](/onar/cli/getting-started/quickstart.md)：模型目录选择、最小命令、交互式控制台的区别。
3. [场景与思考模式](/onar/cli/usage/scenes.md)：五个场景的默认参数、自动检测规则与覆盖方式。
4. [生成控制与日志](/onar/cli/usage/generation.md)：采样、思考预算、历史、复读保护、线程、stdout / stderr 与退出码。
5. [命令实例与脚本](/onar/cli/usage/recipes.md)：单次问答、固定配置、日志记录、PowerShell 批处理与发布后调用。
6. [参数完整参考](/onar/cli/reference/parameters.md)：按类别列出全部选项、默认值与校验约束。
7. [在 C# 中复用推理内核](/onar/cli/reference/integration.md)：`ChatAssistant`、`GenerationConfig`、流式回调与引擎扩展入口。

<a id="c-api"></a>

## 从命令行到 C# API

CLI 本身很薄：解析参数、把显式覆盖合并到场景 `GenerationConfig`、调用 `ChatAssistant.Ask`、输出回答与日志。如果你的宿主程序需要复用同一套能力，可以直接引用 `Onar.Inference`：

```csharp
using Onar.Inference;

var config = new AssistantConfig
{
    EngineId = "qwen3-onnx",
    ModelPath = @"D:\models\Qwen3-0.6B-int8-onnx",
    SystemPrompt = "You are a helpful assistant."
};

using var assistant = new ChatAssistant(config);
var result = assistant.Ask("请用中文简要说明本地推理的优势");
Console.WriteLine(result.Answer);
Console.WriteLine($"{result.Generation.TokensPerSecond:F1} tokens/s");
```

完整配置、流式回调、多轮历史与扩展引擎的说明，见[在 C# 中集成](/onar/cli/reference/integration.md)。

## 开始之前

- 需要 **.NET 9 SDK** 才能从源码构建；
- 模型权重不包含在代码仓库内，请先获取兼容的 ONNX 模型目录（桌面端「模型管理」可下载，或按[模型库](/onar/models/index.md)到 ModelScope 获取）；
- CLI 是独立进程，**每次调用都会重新加载模型**；对大量请求，需把模型加载耗时纳入预算，或改用可复用 `ChatAssistant` 的宿主程序；
- 发布包当前未随安装包提供，优先按[环境与构建](/onar/cli/getting-started/index.md)从源码运行。
