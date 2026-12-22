# Onar 为什么同时保留两套引擎？

打开 Onar 的模型目录，你会发现同一个 Qwen3 家族既有 `qwen3-onnx` 的拆分模型，也有 `qwen3-onnx-genai` 的导出；Llama、Gemma、DeepSeek 等则一般走 GenAI。对一个本地推理项目来说，保留两条引擎路线看起来像是“重复造轮子”，但它们解决的是不同层次的问题。

## 第一套：把生成循环握在自己手里

Onar 最初的 `OnnxInferenceEngine`（引擎 ID `qwen3-onnx`）直接执行拆分式 ONNX 图。从使用指南可知，它大致做这些事：

1. 从模型目录读取 `config.json` 与 `tokenizer.json`，创建 embedding 与 decoder 的 ONNX Runtime `InferenceSession`；
2. 校验 decoder 的输入名称、数量与输出形状约定；
3. 把提示词编码为 token ID，经 embedding 图得到 hidden states；
4. 调用 decoder 图，并在每层维护 key / value cache 状态；
5. 按 `GenerationConfig` 选择下一个 token，直到停止 token、长度上限、思考预算或循环检测触发；
6. 解码 token，返回文本、token 用量、耗时与速度统计。

这套路线的特点是**每一个环节都可被 Onar 检查和调整**：从提示词格式、KV Cache 布局，到逐 token 的采样、重复惩罚和循环检测。也正因为如此，它对模型的图契约很挑：换一个导出器、换一种 KV Cache 命名，就可能需要新的引擎实现，而不是改个文件名。

拆图路线的优点包括：

- 控制粒度细，出问题能定位到 prefill、decode、采样还是缓存；
- CLI 默认的 `qwen3-onnx` 可直接复用，便于脚本与参数实验；
- W4A32 等非常规量化能够以专用图的方式探索。

代价则是：每接入一个模型家族，都可能意味着重新适配模板、缓存布局与停止条件。

## 第二套：把通用生成循环交给 ONNX Runtime GenAI

ONNX Runtime GenAI 是微软面向设备端生成式模型的运行时。它的官方 README 把自身描述为在 ONNX 上运行生成式 AI 的易用、灵活且高性能的 API：实现了 pre / post processing、ONNX Runtime 推理、logits 处理、搜索与采样、KV cache 管理，以及用于工具调用的语法约束。它支持 Python、C#、C/C++ 等 API；在 C# 中 Onar 通过 `Microsoft.ML.OnnxRuntimeGenAI`（CPU 为 0.19.0，CUDA 13 同名）调用。

Onar 的 GenAI 引擎把 tokenizer、对话模板、生成器与 KV Cache 的常规循环交给运行时，自己聚焦在：

- 选择正确的模型家族引擎与提示词协议（Qwen3、Qwen3.5、Llama、Phi、Gemma、DeepSeek 等）；
- 管理模型目录与 `chat_template.jinja`；
- 处理思考模式前缀、历史清理与 Onar 自己的 `GenerationConfig` 映射；
- 把结果接入统一的 `ChatAssistant` 与桌面界面。

因为运行时已经理解大部分模型格式，Onar 不必为每个导出器重写一遍生成循环，所以能较快支持更多家族、更多量化格式，以及 Qwen3.5 的 MTP 导出。

## 两者的分工

| 维度          | `qwen3-onnx`（拆分图）                                          | `*-onnx-genai`（运行时）                                          |
| ----------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| 谁执行采样与缓存循环  | Onar 自己                                                    | ONNX Runtime GenAI                                           |
| 文件结构        | `embedding.*.onnx` + `decoder.*.onnx` + tokenizer / config | `genai_config.json`、`model.onnx`、`chat_template.jinja`、外部数据等 |
| KV Cache 契约 | Onar 引擎按固定输入输出校验                                           | 由 GenAI 运行时与导出配置管理                                           |
| 模板适配        | 内置在引擎中                                                     | 主要由模型目录的模板与专用引擎共同决定                                          |
| 典型模型        | Qwen3 0.6B / 1.7B 的 INT8、W4A32                             | Qwen3/2.5/3.5、Llama、Phi、Gemma、DeepSeek 等                     |
| 最大优势        | 控制力、透明、易做底层调试                                              | 覆盖广、少重复实现、可使用运行时新特性                                          |
| 主要风险        | 图契约严格，新模型适配工作量大                                            | 依赖运行时版本，细节受外部实现约束                                            |

这不是“新技术替代旧技术”的关系。CLI 默认仍走拆图路线，因为其输入输出与日志可控，适合参数实验和脚本。桌面端新模型则大多以 GenAI 接入，因为用户需要的是更多可用家族，而不是人人都去理解逐层 KV Cache 张量。

## 一次请求经过什么

```text
Onar.Desktop / Onar.Cli / C# API
              │
          ChatAssistant
   （场景、提示词、历史、保护）
              │
     IInferenceEngineFactory
       ┌──────┴────────┐
       │               │
 OnnxInferenceEngine   OnnxInferenceGenaiEngine（及其家族适配）
       │               │
 拆分 ONNX 图       ONNX Runtime GenAI
```

这条抽象带来的直接好处是：上层不需要知道底层是手工前向还是运行时生成。场景配置、思考预算、流式回调、重复检测与日志统计都能复用同一套上层逻辑。

## 保留两条路线的现实理由

1. **W4A32 与实验性量化**：特定图布局需要显式控制，GenAI 运行时不保证兼容所有导出。
2. **教学与调试**：能直接观察 KV Cache、logits 与 token 选择，对理解 LLM 推理不可替代。
3. **渐进式接入**：新家族先用 GenAI 快速跑通，若将来需要更细粒度优化，再考虑专用引擎，而不是一开始就重写全部。
4. **回归对照**：两套实现可互为参照，帮助定位模板、tokenizer 或采样层的问题。

当然，双引擎也意味着维护成本：两套代码都要跟随推理库、模型导出和参数语义演化。Onar 的取舍是，通过统一的 `IInferenceEngine` 与 `ChatAssistant` 把差异隔离在引擎层，让上层尽量保持单一路径。

## 对使用者的实际建议

- 只想尽快在自己的电脑上聊天：优先用桌面端模型管理里的 GenAI 条目，尤其是 CPU INT4。
- 要复现 CLI 示例、观察 KV Cache 或实验 W4A32：使用 `qwen3-onnx` 拆分条目。
- 要接入新的模型家族：先确认是否有符合当前 GenAI 契约的 ONNX 导出；如果没有，再考虑实现新的 `IInferenceEngine`。
- 遇到“模型文件都在却加载失败”：先确认自己使用的是哪套引擎的文件约定，再看[加载排障](/onar/models/deployment/troubleshooting.md)。

ONNX Runtime GenAI 的官方定位是让开发者更简单地**在设备上运行生成式模型**；Onar 的双引擎设计则承认另一件事：在本地，**简单**与**可控**都重要，而它们最好由不同的引擎承担。

> **资料来源**
>
> - [ONNX Runtime GenAI 官方 README](https://github.com/microsoft/onnxruntime-genai)
> - [ONNX Runtime GenAI 文档](https://onnxruntime.ai/docs/genai)
> - [Onar：详细使用与集成指南 · 架构与引擎](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
> - [Onar 模型库：量化、引擎与 CPU/GPU 后端](/onar/models/deployment/backends.md)
