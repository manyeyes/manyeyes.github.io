# Qwen3 系列

Qwen3 是通义千问团队于 2025 年 4 月 29 日发布的模型系列，官方开源了 0.6B、1.7B、4B、8B、14B、32B 六个稠密模型与 30B-A3B、235B-A22B 两个 MoE 模型。其核心特点是**混合思考模式**：同一模型既能先思考再回答，也能直接给出响应；官方同时强调思考预算控制、多语言与智能体能力。

Onar 不训练或量化 Qwen3，而是为小规模 checkpoint 提供本地推理适配。桌面端目录只包含 0.6B、1.7B、4B 的相关导出；官方其他尺寸不在内置目录中，即使手动放入模型，也需引擎与图契约兼容。

## 在 Onar 中有哪些版本

| 导出路线                     | 引擎 ID              | 目录中的规模与量化                                                    | 适合谁                             |
| ------------------------ | ------------------ | ------------------------------------------------------------ | ------------------------------- |
| 拆分 ONNX                  | `qwen3-onnx`       | 0.6B / 1.7B × INT8 / W4A32                                   | 想理解或控制底层图，使用 CLI 默认路线的用户        |
| ONNX Runtime GenAI（CPU）  | `qwen3-onnx-genai` | 0.6B / 1.7B / 4B × INT4                                      | 没有 NVIDIA 显卡，想用更简单的模型目录结构       |
| ONNX Runtime GenAI（CUDA） | `qwen3-onnx-genai` | 0.6B / 1.7B / 4B × INT4 / FP16；另有 4B-Instruct-2507 INT4 CUDA | 有兼容 CUDA 的 NVIDIA GPU，追求更快或更大规模 |

以下是当前内置目录中归入 Qwen3 的全部条目，可按量化、后端与名称筛选：

**内置目录 · Qwen3**14 个条目**对话生成INT8### Qwen3 0.6B INT8

`Qwen3-0.6B-int8-onnx`Qwen3 0.6B 的拆分 ONNX 导出：INT8 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int8-onnx)对话生成W4A32### Qwen3 0.6B W4A32

`Qwen3-0.6B-w4a32-onnx`Qwen3 0.6B 的拆分 ONNX 导出：W4A32 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-w4a32-onnx)对话生成INT8### Qwen3 1.7B INT8

`Qwen3-1.7B-int8-onnx`Qwen3 1.7B 的拆分 ONNX 导出：INT8 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int8-onnx)对话生成W4A32### Qwen3 1.7B W4A32

`Qwen3-1.7B-w4a32-onnx`Qwen3 1.7B 的拆分 ONNX 导出：W4A32 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-w4a32-onnx)对话生成INT4### Qwen3 0.6B INT4 GenAI CPU

`Qwen3-0.6B-int4-cpu-genai`Qwen3 0.6B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int4-cpu-genai)对话生成INT4### Qwen3 1.7B INT4 GenAI CPU

`Qwen3-1.7B-int4-cpu-genai`Qwen3 1.7B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int4-cpu-genai)对话生成INT4### Qwen3 4B INT4 GenAI CPU

`Qwen3-4B-int4-cpu-genai`Qwen3 4B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-int4-cpu-genai)对话生成INT4### Qwen3 0.6B INT4 GenAI CUDA

`Qwen3-0.6B-int4-cuda-genai`Qwen3 0.6B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int4-cuda-genai)对话生成FP16### Qwen3 0.6B FP16 GenAI CUDA

`Qwen3-0.6B-fp16-cuda-genai`Qwen3 0.6B 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-fp16-cuda-genai)对话生成INT4### Qwen3 1.7B INT4 GenAI CUDA

`Qwen3-1.7B-int4-cuda-genai`Qwen3 1.7B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int4-cuda-genai)对话生成FP16### Qwen3 1.7B FP16 GenAI CUDA

`Qwen3-1.7B-fp16-cuda-genai`Qwen3 1.7B 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-fp16-cuda-genai)对话生成INT4### Qwen3 4B INT4 GenAI CUDA

`Qwen3-4B-int4-cuda-genai`Qwen3 4B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-int4-cuda-genai)对话生成FP16### Qwen3 4B FP16 GenAI CUDA

`Qwen3-4B-fp16-cuda-genai`Qwen3 4B 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-fp16-cuda-genai)对话生成INT4### Qwen3 4B Instruct 2507 INT4 GenAI CUDA

`Qwen3-4B-Instruct-2507-int4-cuda-genai`Qwen3 4B Instruct 2507 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-Instruct-2507-int4-cuda-genai)
## 在 Onar.Desktop 中使用

1. 在「模型管理」中找到 `Qwen3-*`，优先选择与当前构建匹配的条目：CPU 构建可选 `backend=all` 的拆分 ONNX 或 CPU GenAI；GPU 构建可选 CUDA 条目，也可选 `all`。
2. 点击下载。应用会先尝试 Git 克隆，再以逐文件 HTTP 补齐；拆分模型必须带上 `decoder.int8.onnx.data` 或 `decoder.int4.onnx.data`，GenAI 模型必须带上 `model.onnx.data`。
3. 下载完成后回到聊天页选择模型。在「高级配置」中调整思考模式、思考预算、输出长度与采样参数；桌面端默认思考预算 512、输出长度 1536。
4. 需要固定系统提示词或模板时，在「模型管理 → 生成配置」中保存，配置按模型单独生效。

## 思考模式与上下文

- Qwen3 官方支持 `/think` 与 `/no_think` 软切换，并演示了随思考预算增加而提升推理表现的趋势。Onar 通过提示词中的 `<think>` 控制与输出过滤支持这一使用方式，但**是否实际生成思考文本取决于 checkpoint、模板、提示词和生成参数**。
- `--show-thinking` / `--hide-thinking` 这类显示选项只影响是否展示思考区段，不会改变模型是否执行思考。
- 官方小尺寸 Qwen3 的上下文长度为 32K；Onar 桌面端会从模型配置推导最大序列长度，并限制在 4096–16384 token 的范围，不能把上游的完整 32K 当成桌面端已开放的能力。
- 在桌面端，Qwen 系列使用内置对话模板；自定义 `chat_template.jinja` 不覆盖 Qwen 系列，但可使用系统提示词、前缀与后缀。CLI 的 `--engine` 默认是 `qwen3-onnx`，若要用 GenAI 拆分目录，应显式设为 `qwen3-onnx-genai` 并提供完整 GenAI 文件。

## W4A32 的兼容边界

W4A32 条目使用 `embedding.int8.onnx` 与 `decoder.int4.onnx`（以及对应的外部数据）。当前拆图引擎对 decoder 的输入输出名称、形状、类型与 KV Cache 行为有明确契约。**仅把其他模型的 W4A32 权重改名为 `decoder.int8.onnx` 并不能保证兼容**；遇到算子或图结构不支持时，应选择对应引擎实现或匹配的导出。`Onar.Cli` 会根据模型目录名中的 `w4a32`、`int8` 线索尝试对应的 `embedding.*.onnx` / `decoder.*.onnx` 文件，因此请保留可辨识的目录名；自定义命名可在 C# 宿主中显式设置文件名。

## 资料来源

- [Qwen3: Think Deeper, Act Faster（官方发布，2025-04-29）](https://qwenlm.github.io/blog/qwen3/)
- [Onar：详细使用与集成指南 · Qwen3 模型与差分 ONNX 约定](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
- 各量化仓库文件清单以 ModelScope 模型页为准，例如 [Qwen3-1.7B-int8-onnx](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int8-onnx)。

> 模型权重与上游代码的许可、使用条款由各自发布者规定；Onar 仅提供推理代码与运行配置。
