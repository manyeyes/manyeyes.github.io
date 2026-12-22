# 量化、引擎与 CPU/GPU 后端

## 两套引擎，各司其职

Onar 的统一入口是 `ChatAssistant` 与 `IInferenceEngine`。模型目录中的 `engineId` 决定桌面端创建哪一个引擎实现；不同引擎读取不同的文件结构，也承担不同的对话模板、KV Cache 与生成循环。

| 引擎 ID                 | 面向模型                                   | 文件与模板关键点                                                                                                    |
| --------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `qwen3-onnx`          | Qwen3 0.6B / 1.7B 的拆分 ONNX（INT8、W4A32） | 读取 `embedding.int8.onnx`、`decoder.int8.onnx` 或相应 INT4 decoder；由 Onar 实现提示词格式、hidden states、逐层 KV Cache 输入输出 |
| `qwen3-onnx-genai`    | Qwen3 与 Qwen2.5 的 GenAI 导出（0.6B–4B）    | 读取 `genai_config.json`、`model.onnx` + `model.onnx.data`、`chat_template.jinja`、`tokenizer_config.json` 等     |
| `qwen3_5-onnx-genai`  | Qwen3.5-0.8B（包括 WSP 变体）与 Unee 0.8B     | 额外需要 `mtp.onnx`、`mtp.onnx.data`；使用文本消息模板，不支持图像 / 视频 / 工具调用                                                  |
| `llama-onnx-genai`    | Llama 3.2 1B / 3B Instruct             | `chat_template.jinja` 与 GenAI 配置；支持可选模板覆盖                                                                   |
| `deepseek-onnx-genai` | DeepSeek-R1-Distill-Qwen 1.5B / 7B     | `special_tokens_map.json`、`chat_template.jinja` 等                                                           |
| `phi-onnx-genai`      | Phi-4-mini Instruct                    | 额外需要 `added_tokens.json`、`merges.txt`、`special_tokens_map.json`、`vocab.json`                                |
| `gemma-onnx-genai`    | Gemma 3-1B-IT                          | 额外需要 `tokenizer.model`、`added_tokens.json` 等；识别 `<end_of_turn>` 停止 token                                    |
| `bge-m3`              | BGE-M3 三头嵌入（INT8 / FP32）               | `config.json`、`tokenizer.json`、`model.onnx`（FP32 另有 `.onnx.data`）；三头导出还需要 `Constant_7_attr__value`          |
| `bge-reranker-v2-m3`  | BGE-reranker-v2-m3（INT8 / FP32）        | `config.json`、`tokenizer.json`、`model.onnx`（FP32 另有 `.onnx.data`）                                           |
| `decision-onnx-genai` | Chinese Decision Unified 0.8B（研究预览）    | 在 GenAI 基础上增加 `decision_config.json`、`span_head_meta.json` 和四个 MLP / Lookup 头及外部数据                          |

> 文件清单以[模型目录与校验](/onar/models/deployment/model-directory.md)与仓库的实际引擎校验为准。新增模型格式时，需要实现相应的 `IInferenceEngine` 并注册到工厂。

## 为什么不只用一套

**拆分 ONNX** 把 embedding 与 decoder 图分开，并把 KV Cache 的形状与命名暴露给 Onar 引擎。它适合理解或控制底层执行，也是 `Onar.Cli` 默认的 `qwen3-onnx` 路线；代价是图契约要求严格，不能随意更换导出器。

**ONNX Runtime GenAI** 把 tokenizer、对话模板、搜索、采样、KV Cache 管理与生成循环交给运行时。它能以较少适配代码覆盖 Llama、Phi、Gemma、DeepSeek、Qwen3.5 等多个家族，也支持 CPU / CUDA 的预构建包；代价是 Onar 能控制的底层细节更少，且模型必须按 GenAI 格式导出。二者是覆盖范围与可控性的互补，不是重复实现。

## 量化格式怎么选

| 格式    | 典型优势                            | 典型代价                                 | Onar 目录中的例子                                        |
| ----- | ------------------------------- | ------------------------------------ | -------------------------------------------------- |
| INT8  | 相对 FP16 / FP32 更小，质量通常较稳        | 量化节点可能受运行时支持限制                       | Qwen3 拆分 INT8、BGE-M3 INT8、BGE reranker INT8        |
| INT4  | 体积与内存压力更小，CPU 上常更具实用性           | 精度损失、打包 / 反量化开销与导出器差异大               | Qwen3 / Qwen3.5 / Llama / DeepSeek CPU 与 CUDA 多数条目 |
| W4A32 | 权重 4 位、激活 32 位的拆分导出，名称来自仓库      | 对图契约、算子支持和运行时版本有要求；不是所有 W4A32 都可直接运行 | Qwen3 0.6B / 1.7B W4A32                            |
| FP16  | 浮点动态范围与精度高于 4/8 位量化，GPU 上常有较高吞吐 | 显存与磁盘占用更大                            | Qwen3 / Llama / DeepSeek 的 CUDA FP16、Qwen3.5 WSP   |
| FP32  | 数值精度更保守                         | 体积与带宽占用最高                            | BGE-M3、BGE reranker FP32                           |

“更小”不必然“更快”，“更高精度”也不必然在你的硬件上体验更好。量化导出通常改变了图算子与内存布局，实际速度需要在目标设备上测。

## 构建后端与版本矩阵（Onar 0.4.0）

| 使用入口           | 默认后端              | 可选覆盖                                                                           |
| -------------- | ----------------- | ------------------------------------------------------------------------------ |
| `Onar.Desktop` | **Gpu · CUDA 13** | `-p:InferenceBackend=Cpu`，或 `-p:InferenceBackend=Gpu -p:CudaVersion=12` / `13` |
| `Onar.Cli`     | **Cpu**           | `-p:InferenceBackend=Gpu -p:CudaVersion=13`（或 12）                              |
| `Onar.Console` | **Cpu**           | 同上                                                                             |

推理包与运行时版本对应关系：

| 构建            | ONNX Runtime  | ONNX Runtime GenAI | 备注                                     |
| ------------- | ------------- | ------------------ | -------------------------------------- |
| CPU           | 1.31.1        | 0.19.0             | Qwen3.5 的 CPU 路径需要该版本的 GenAI 支持        |
| GPU · CUDA 13 | 1.31.1（GPU 包） | 0.19.0（CUDA 包）     | 桌面端默认；需要兼容驱动、CUDA 13 运行时与 cuDNN 9      |
| GPU · CUDA 12 | 1.26.0（GPU 包） | 0.14.1（CUDA 包）     | **不能加载需要 GenAI 0.19 的 Qwen3.5 MTP 模型** |

CPU 或 GPU 属性会由应用项目传递给 `Onar.Inference`，通过 MSBuild 条件选择对应 NuGet 包，源码只维护一套推理实现。

```powershell
# CPU
dotnet build Onar.Desktop/Onar.Desktop.csproj -p:InferenceBackend=Cpu

# GPU · CUDA 13
dotnet build Onar.Desktop/Onar.Desktop.csproj -p:InferenceBackend=Gpu -p:CudaVersion=13

# GPU · CUDA 12（仅用于支持该版本的模型）
dotnet build Onar.Desktop/Onar.Desktop.csproj -p:InferenceBackend=Gpu -p:CudaVersion=12
```

> 发布 GPU 应用时还可通过 `Onar.Publish.targets` 提供的参数复制自备 CUDA / cuDNN 原生库。自备库需按 `cuda<版本>` 分层；发布时的复制校验只验证配置与文件，不等于目标机推理已通过验证。首次在目标机使用时请实际加载模型测试。

## 如何选一套不踩坑的组合

1. **先定硬件**：没有 NVIDIA GPU 就选 CPU 构建；需要 Qwen3.5 时必须 GPU CUDA 13 或 CPU，不要选 CUDA 12。
2. **再定模型格式**：Qwen3 拆分 ONNX 用 `qwen3-onnx`，其余生成模型通常用 GenAI；BGE 与决策模型按各自引擎 ID 加载。
3. **从小的开始**：先让一个 0.6B–1.7B INT4/INT8 模型在目标后端跑通，再尝试 4B / 7B、FP16 或更长上下文。
4. **隔离变量**：比较模型时保持后端、量化、上下文与采样参数一致；比较后端时保持模型与量化一致。
5. **为知识库留资源**：BGE-M3 与 reranker 在 CPU 上运行，会与聊天模型争用 CPU / 内存；不要把 GPU 对话模型的显存当成整个应用的可用内存。

相关文档：[模型目录与校验](/onar/models/deployment/model-directory.md) · [加载排障](/onar/models/deployment/troubleshooting.md) · [客户端下载与安装](/onar/client/download.md)
