# 模型库

Onar 把不同职责的模型分开管理：**对话模型**负责生成自然语言，**BGE-M3** 把文本编码为可检索表示，**BGE reranker** 对候选片段重新排序，**决策模型**读取内部状态给出候选概率与实体区间。

这份目录来自 Onar.Desktop `0.4.0` 的 `Assets/allmodels.json`。当前共 **37 条**：35 条已有可下载的 ModelScope 仓库地址，另外 2 条决策模型仍为待发布的研究条目。

全部37对话生成31向量嵌入2重排序2决策抽取2搜索模型**内置目录 · 全部模型**37 个条目**对话生成INT8### Qwen3 0.6B INT8

`Qwen3-0.6B-int8-onnx`Qwen3 0.6B 的拆分 ONNX 导出：INT8 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int8-onnx)对话生成W4A32### Qwen3 0.6B W4A32

`Qwen3-0.6B-w4a32-onnx`Qwen3 0.6B 的拆分 ONNX 导出：W4A32 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-w4a32-onnx)对话生成INT8### Qwen3 1.7B INT8

`Qwen3-1.7B-int8-onnx`Qwen3 1.7B 的拆分 ONNX 导出：INT8 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int8-onnx)对话生成W4A32### Qwen3 1.7B W4A32

`Qwen3-1.7B-w4a32-onnx`Qwen3 1.7B 的拆分 ONNX 导出：W4A32 量化，Onar 自管理 embedding / decoder 与 KV Cache 契约。

引擎 ID`qwen3-onnx`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-w4a32-onnx)对话生成INT4### Qwen2.5 0.5B Instruct INT4 GenAI CPU

`Qwen2.5-0.5B-Instruct-int4-cpu-genai`Qwen2.5 0.5B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen2-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen2.5-0.5B-Instruct-int4-cpu-genai)对话生成INT4### Qwen2.5 1.5B Instruct INT4 GenAI CPU

`Qwen2.5-1.5B-Instruct-int4-cpu-genai`Qwen2.5 1.5B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen2-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen2.5-1.5B-Instruct-int4-cpu-genai)对话生成INT4### Qwen3 0.6B INT4 GenAI CPU

`Qwen3-0.6B-int4-cpu-genai`Qwen3 0.6B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int4-cpu-genai)对话生成INT4### Qwen3 1.7B INT4 GenAI CPU

`Qwen3-1.7B-int4-cpu-genai`Qwen3 1.7B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int4-cpu-genai)对话生成INT4### Qwen3 4B INT4 GenAI CPU

`Qwen3-4B-int4-cpu-genai`Qwen3 4B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-int4-cpu-genai)对话生成INT4### Qwen3.5 0.8B INT4 GenAI CPU

`Qwen3.5-0.8B-int4-cpu-genai`Qwen3.5 0.8B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 路径（含 MTP）。

引擎 ID`qwen3_5-onnx-genai`后端CPU / CUDA文件清单8 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-int4-cpu-genai)决策抽取INT8### Chinese Decision Unified 0.8B INT8 GenAI CPU

`chinese-decision-unified-0.8b-int8-cpu-genai`Chinese Decision Unified 0.8B 结构化决策与抽取导出，INT8 量化，CPU 后端（研究预览）。

引擎 ID`decision-onnx-genai`后端CPU文件清单16 个文件[阅读模型文档 ](/onar/models/decision/decision-unified)待发布对话生成INT4### Unee 0.8b INT4 GenAI CPU

`unee-0.8b-int4-cpu-genai`Unee 0.8b 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 路径（含 MTP）。

引擎 ID`qwen3_5-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/unee)[ModelScope ](https://modelscope.cn/models/manyeyes/unee-0.8b-int4-cpu-genai)对话生成INT4### Llama 3.2 1B Instruct INT4 GenAI CPU

`Llama-3.2-1B-Instruct-int4-cpu-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`llama-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-int4-cpu-genai)对话生成INT4### Llama 3.2 3B Instruct INT4 GenAI CPU

`Llama-3.2-3B-Instruct-int4-cpu-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`llama-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-int4-cpu-genai)对话生成INT4### DeepSeek-R1-Distill-Qwen 1.5B INT4 GenAI CPU

`DeepSeek-R1-Distill-Qwen-1.5B-int4-cpu-genai`DeepSeek-R1-Distill-Qwen 1.5B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`deepseek-onnx-genai`后端CPU / CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-1.5B-int4-cpu-genai)对话生成INT4### Phi-4-mini Instruct INT4 GenAI CPU

`Phi-4-mini-instruct-int4-cpu-genai`Phi-4-mini Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`phi-onnx-genai`后端CPU / CUDA文件清单10 个文件[阅读模型文档 ](/onar/models/llm/phi-4)[ModelScope ](https://modelscope.cn/models/manyeyes/Phi-4-mini-instruct-int4-cpu-genai)对话生成INT4### Gemma-3-1B-IT INT4 GenAI CPU

`gemma-3-1b-it-int4-cpu-genai`Gemma-3-1B-IT 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`gemma-onnx-genai`后端CPU / CUDA文件清单9 个文件[阅读模型文档 ](/onar/models/llm/gemma-3)[ModelScope ](https://modelscope.cn/models/manyeyes/gemma-3-1b-it-int4-cpu-genai)向量嵌入INT8### BGE-M3 INT8 ONNX CPU

`bge-m3-int8-onnx-three-heads`BGE-M3 多语言三头嵌入模型，INT8 量化；提供 Dense、Sparse 与 ColBERT 表示，CPU 推理。

引擎 ID`bge-m3`后端CPU文件清单4 个文件[阅读模型文档 ](/onar/models/retrieval/bge-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-m3-int8-onnx-three-heads)向量嵌入FP32### BGE-M3 FP32 ONNX CPU

`bge-m3-onnx-three-heads`BGE-M3 多语言三头嵌入模型，FP32 量化；提供 Dense、Sparse 与 ColBERT 表示，CPU 推理。

引擎 ID`bge-m3`后端CPU文件清单5 个文件[阅读模型文档 ](/onar/models/retrieval/bge-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-m3-onnx-three-heads)重排序INT8### BGE-reranker-v2-m3 INT8 ONNX CPU

`bge-reranker-v2-m3-int8-onnx`BGE-reranker-v2-m3 多语言跨编码器重排模型，INT8 量化，CPU 推理；输出未归一化的相关性 logit。

引擎 ID`bge-reranker-v2-m3`后端CPU文件清单3 个文件[阅读模型文档 ](/onar/models/retrieval/bge-reranker-v2-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-reranker-v2-m3-int8-onnx)重排序FP32### BGE-reranker-v2-m3 FP32 ONNX CPU

`bge-reranker-v2-m3-onnx`BGE-reranker-v2-m3 多语言跨编码器重排模型，FP32 量化，CPU 推理；输出未归一化的相关性 logit。

引擎 ID`bge-reranker-v2-m3`后端CPU文件清单4 个文件[阅读模型文档 ](/onar/models/retrieval/bge-reranker-v2-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-reranker-v2-m3-onnx)对话生成INT4### Qwen3 0.6B INT4 GenAI CUDA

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

引擎 ID`qwen3-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3-4B-Instruct-2507-int4-cuda-genai)对话生成INT4### Qwen3.5 0.8B INT4 GenAI CUDA

`Qwen3.5-0.8B-int4-cuda-genai`Qwen3.5 0.8B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3_5-onnx-genai`后端CUDA文件清单8 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-int4-cuda-genai)对话生成FP16### Qwen3.5 0.8B weight‑space‑programming FP16 GenAI CUDA

`Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai`Qwen3.5 0.8B weight‑space‑programming 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`qwen3_5-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai)决策抽取INT4### Chinese Decision Unified 0.8B INT4 GenAI CUDA

`chinese-decision-unified-0.8b-int4-cuda-genai`Chinese Decision Unified 0.8B 结构化决策与抽取导出，INT4 量化，CUDA 后端（研究预览）。

引擎 ID`decision-onnx-genai`后端CUDA文件清单16 个文件[阅读模型文档 ](/onar/models/decision/decision-unified)待发布对话生成INT4### Llama 3.2 1B Instruct INT4 GenAI CUDA

`Llama-3.2-1B-Instruct-int4-cuda-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-int4-cuda-genai)对话生成FP16### Llama 3.2 1B Instruct FP16 GenAI CUDA

`Llama-3.2-1B-Instruct-fp16-cuda-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-fp16-cuda-genai)对话生成INT4### Llama 3.2 3B Instruct INT4 GenAI CUDA

`Llama-3.2-3B-Instruct-int4-cuda-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-int4-cuda-genai)对话生成FP16### Llama 3.2 3B Instruct FP16 GenAI CUDA

`Llama-3.2-3B-Instruct-fp16-cuda-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-fp16-cuda-genai)对话生成FP16### DeepSeek-R1-Distill-Qwen 1.5B FP16 GenAI CUDA

`DeepSeek-R1-Distill-Qwen-1.5B-fp16-cuda-genai`DeepSeek-R1-Distill-Qwen 1.5B 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`deepseek-onnx-genai`后端CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-1.5B-fp16-cuda-genai)对话生成INT4### DeepSeek-R1-Distill-Qwen 7B INT4 GenAI CUDA

`DeepSeek-R1-Distill-Qwen-7B-int4-cuda-genai`DeepSeek-R1-Distill-Qwen 7B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`deepseek-onnx-genai`后端CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-7B-int4-cuda-genai)
## 先选任务，再选模型

| 你的任务             | 该看哪类模型            | 从哪里开始                                                                                                                                   |
| ---------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 本地问答、写作、总结、代码与推理 | 对话生成 LLM          | 小规模设备先看 [Qwen3](/onar/models/llm/qwen3.md) 与 [Qwen3.5](/onar/models/llm/qwen3-5.md)；追求通用生态可看 [Llama 3.2](/onar/models/llm/llama-3-2.md) |
| 把长文档放进本地知识库      | 嵌入模型 BGE-M3       | [BGE-M3](/onar/models/retrieval/bge-m3.md) · 或直接看[知识库配置步骤](/onar/client/guide/knowledge.md)                                             |
| 从一批候选片段中找出最相关的证据 | 重排模型 BGE reranker | [BGE-reranker-v2-m3](/onar/models/retrieval/bge-reranker-v2-m3.md)                                                                      |
| 分类、路由、命名实体抽取     | 决策与抽取模型（研究预览）     | [Chinese Decision Unified](/onar/models/decision/decision-unified.md)                                                                   |

## 模型文档导航

- **对话生成模型**：[Qwen3](/onar/models/llm/qwen3.md) · [Qwen3.5](/onar/models/llm/qwen3-5.md) · [Qwen2.5](/onar/models/llm/qwen2-5.md) · [Unee](/onar/models/llm/unee.md) · [Llama 3.2](/onar/models/llm/llama-3-2.md) · [DeepSeek-R1-Distill](/onar/models/llm/deepseek-r1.md) · [Phi-4-mini](/onar/models/llm/phi-4.md) · [Gemma 3](/onar/models/llm/gemma-3.md)
- **检索与重排**：[BGE-M3](/onar/models/retrieval/bge-m3.md) · [BGE reranker-v2-m3](/onar/models/retrieval/bge-reranker-v2-m3.md)
- **结构化决策**：[Chinese Decision Unified 0.8B](/onar/models/decision/decision-unified.md)
- **选型与部署**：[选型指南](/onar/models/guide/index.md) · [量化、引擎与 CPU/GPU 后端](/onar/models/deployment/backends.md) · [模型目录与文件校验](/onar/models/deployment/model-directory.md) · [模型加载排障](/onar/models/deployment/troubleshooting.md)

> 表中的“模型”是推理产物，不是对模型能力的排名。同一家族的不同参数规模、训练数据与量化方式可能带来显著差异；请先核对模型仓库与许可证信息，再用自己的真实任务做小规模验证。
