# 在 C# 中集成

`Onar.Cli` 本身只是命令行外壳。要让本地推理成为你自己应用的一部分，请引用 `Onar.Inference`，复用同一个 `ChatAssistant`、生成策略与引擎工厂，而不是从外部反复启动 CLI 进程。

## 引用推理核心

源码内引用示例：

```powershell
dotnet add .\MyApp\MyApp.csproj reference .\Onar.Inference\Onar.Inference.csproj
```

部署时还要带上目标平台 / 架构的 Tokenizers 原生运行时与 ONNX Runtime 依赖；发布设置需保持与应用的 RID 一致。当前推理核心版本为 `0.4.0`，目标框架为 `net9.0`。

## 最小单次问答

```csharp
using Onar.Inference;

var assistantConfig = new AssistantConfig
{
    EngineId = "qwen3-onnx",
    ModelPath = @"D:\models\Qwen3-0.6B-int8-onnx",
    SystemPrompt = "You are a helpful assistant.",
    MaxSequenceLength = 4096,
    IntraOpNumThreads = Math.Max(1, Environment.ProcessorCount / 2),
    InterOpNumThreads = 1
};

using var assistant = new ChatAssistant(assistantConfig);
var result = assistant.Ask("请用中文简要介绍 Qwen3");

Console.WriteLine(result.Answer);
Console.WriteLine($"生成 {result.Generation.TotalTokens} tokens，{result.Generation.TokensPerSecond:F1} tokens/s");
```

`ChatAssistant` 创建时会通过 `InferenceEngineFactory` 初始化引擎与模型。应复用一个 assistant 处理共享历史的连续请求，并在结束时释放；不要按每次请求重复创建大模型实例。

## 使用场景与覆盖参数

```csharp
var generation = GenerationConfig.SceneConfigs[Scene.DeepReasoning] with
{
    MaxNewTokens = 512,
    Temperature = 0.4,
    TopP = 0.95,
    TopK = 20,
    RepetitionPenalty = 1.05,
    ThinkingBudget = 256,
    MultiTurn = false,
    Stream = true
};

var result = assistant.Ask(
    "解释自回归解码中的 KV Cache",
    scene: Scene.DeepReasoning,
    generationConfig: generation,
    onToken: token => Console.Write(token));

Console.WriteLine();
Console.WriteLine($"场景：{result.SceneName}，Prompt tokens：{result.PromptTokens}");
```

- 用 `with` 从场景预设派生，可以保留其余默认值。
- 不传 `generationConfig` 时直接使用对应 `scene` 预设；若显式传入，即使用该对象作为本次生成配置。
- `onToken` 只在 `Stream = true` 时收到逐 token 文本片段；不要在回调中做长时间阻塞操作，UI 场景应转发到自己的消息队列或同步上下文。

## 常用配置

| 属性                                                                | 作用               | 备注                                           |
| ----------------------------------------------------------------- | ---------------- | -------------------------------------------- |
| `ThinkMode` / `ShowThinking`                                      | 是否按思考方式提示、是否显示思考 | 实际行为依赖 checkpoint / 模板；`ShowThinking` 是输出层概念 |
| `ThinkingBudget`                                                  | 思考预算步数           | 0 表示不按预算强制结束；不同引擎支持程度不同                      |
| `MaxNewTokens` / `Stream`                                         | 答案长度与流式回调        | 注意与思考预算分开计数                                  |
| `Temperature` / `TopP` / `TopK` / `DoSample`                      | 采样策略             | `DoSample = false` 使用贪心解码                    |
| `MultiTurn` / `MaxTurns` / `MaxHistoryChars` / `MaxHistoryTokens` | 多轮记忆规模           | 历史超过 token 上限时丢弃最旧轮次                         |
| `StripThinkingInHistory`                                          | 存历史前剥离思考         | 与 `ShowThinking` 不同，会影响后续提示                  |
| `SanitizeHistory` / `ResetOnFactQuestion`                         | 历史清理规则           | 规则型清理，不是语义理解                                 |
| `EnableRepetitionCheck` / `RepetitionThreshold`                   | 整段回答复读保护         | 触发时返回提示而非重复回答                                |
| `EnableLoopDetection` / `LoopCheckWindow` / `LoopRepeatThreshold` | token 循环保护       | 默认 20 / 4                                    |
| `SystemPrompt` / `PromptPrefix` / `PromptSuffix` / `ChatTemplate` | 提示词与模板覆盖         | 具体生效方式依赖引擎；Qwen 使用内置模板                       |

## 结果对象与多轮

`AssistantResult` 包含：`Answer`、`Generation`（token 数、耗时、速度、循环 / 思考预算状态）、`PromptTokens`、`HistoryTurns`、`FactReset`、`RepetitionDetected`、`ThinkOverride` 与 `SceneName`。

- 多轮模式会保存裁剪后的 user / assistant 文本历史，并在后续请求前重建 KV Cache。
- `GenerationStats.TokensPerSecond` 以生成阶段耗时计算，不含模型加载、prefill 与磁盘读取；不要把它当成端到端吞吐。
- 改变多轮模式、think 模式或 system prompt 时，当前对话层会清理历史以避免不兼容的 KV Cache 继续复用。
- 需要清空对话时调用 `assistant.ClearMemory()`。

## 选择 GenAI 或其他引擎

`AssistantConfig.EngineId` 决定具体引擎。当前工厂注册的 ID 包括 `qwen3-onnx`、`qwen3-onnx-genai`、`qwen3_5-onnx-genai`、`llama-onnx-genai`、`phi-onnx-genai`、`deepseek-onnx-genai`、`gemma-onnx-genai`、`bge-m3`、`bge-reranker-v2-m3` 与 `decision-onnx-genai`。对话相关引擎共享 `ChatAssistant`；BGE 与决策有各自专用接口或任务页面。

```csharp
var genaiConfig = new AssistantConfig
{
    EngineId = "qwen3-onnx-genai",
    ModelPath = @"D:\models\Qwen3-0.6B-int4-cpu-genai"
};
using var genaiAssistant = new ChatAssistant(genaiConfig);
```

使用 GenAI 引擎时，模型目录必须是完整导出，并保留 `chat_template.jinja` 与外部权重；不能指向拆分式 Qwen3 目录。

## 扩展新的模型实现

模型专有逻辑应放在 `IInferenceEngine` 实现中，通过 `IInferenceEngineFactory` 注册，调用端继续使用 `ChatAssistant`。典型职责包括 token 计数、状态重置、历史 prefill、系统 / 历史 / 用户提示词格式化与 `Generate`。若新模型的模板、思考语法、图结构或 KV Cache 语义不同，应由新引擎承担适配，而不是修改通用对话层假设。

```csharp
var factory = new InferenceEngineFactory();
factory.Register("my-engine", config => new MyModelEngine(config));
using var assistant = new ChatAssistant(
    new AssistantConfig { EngineId = "my-engine", ModelPath = @"D:\models\my-model" },
    factory);
```

新增格式还应同步考虑桌面模型目录、下载校验与 UI 元数据。真实模型资产的集成测试、原生依赖和许可证需由扩展实现者负责。

来源：[Onar 使用与集成指南](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)。完整参数范围与结果字段以当前仓库源码为准。
