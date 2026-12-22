# Qwen2.5 系列

Qwen2.5 是通义千问团队 Qwen2 系列的后续版本，覆盖从 0.5B、1.5B 到 72B 等多个规模。它并不是 Onar 中最新的对话模型，但小尺寸、低资源占用与稳定的指令跟随，使其仍适合两类任务：**轻量本地问答**与**知识库检索前的问题整理**。

Onar 内置目录只包含两个 Qwen2.5 条目：`Qwen2.5-0.5B-Instruct-int4-cpu-genai` 与 `Qwen2.5-1.5B-Instruct-int4-cpu-genai`。它们使用 INT4 量化、按 CPU 推理准备，并采用 Qwen3 时代的通用 GenAI 引擎 ID。

**内置目录 · Qwen2.5**2 个条目**对话生成INT4### Qwen2.5 0.5B Instruct INT4 GenAI CPU

`Qwen2.5-0.5B-Instruct-int4-cpu-genai`Qwen2.5 0.5B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen2-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen2.5-0.5B-Instruct-int4-cpu-genai)对话生成INT4### Qwen2.5 1.5B Instruct INT4 GenAI CPU

`Qwen2.5-1.5B-Instruct-int4-cpu-genai`Qwen2.5 1.5B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`qwen3-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen2-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen2.5-1.5B-Instruct-int4-cpu-genai)
## 在 Onar 中如何识别

| 项目    | 值                                                                                                                 |
| ----- | ----------------------------------------------------------------------------------------------------------------- |
| 条目名称  | `Qwen2.5-0.5B-Instruct-int4-cpu-genai`、`Qwen2.5-1.5B-Instruct-int4-cpu-genai`                                     |
| 引擎 ID | `qwen3-onnx-genai`（名字带 qwen3，但同样用于 Qwen2.5 的 GenAI 导出，是通用引擎标识）                                                    |
| 后端    | `all`；按 CPU 推理优化的 INT4 导出                                                                                         |
| 典型文件  | `chat_template.jinja`、`genai_config.json`、`model.onnx`、`model.onnx.data`、`tokenizer.json`、`tokenizer_config.json` |

桌面端按模型登记中的 `EngineId` 自动选择引擎，因此从「模型管理」安装后即可在聊天页选择；不需要手动把引擎改成其他值。若从 CLI 使用，应显式传 `--engine qwen3-onnx-genai`，并指向完整的 GenAI 模型目录。

## 两个特别有用的场景

### 1. CPU 上的轻量对话

0.5B 与 1.5B 的 INT4 导出体积和计算量都较小，适合作为没有 GPU 时快速验证 Onar 全链路、或在资源受限环境中承担简短问答。不要将其与更大的 Qwen3 模型在复杂推理上作无条件比较；固定提示词、参数与任务，用自己的样本做验证。

### 2. RAG 的“问题整理”默认模型

在 Onar.Desktop 的知识库聊天中，管理员可在「设置 → 对话与知识库检索」开启问题整理：先判断追问是否依赖历史，再为相关追问补全指代，生成更适合检索的查询。默认使用的就是：

```text
Qwen2.5-0.5B-Instruct-int4-cpu-genai
```

这个步骤最多参考最近三轮历史，待分析问题最多 2048 个字符，整理结果每条最多 512 个字符。**必须先安装该模型**，否则会回退使用原问题并显示提示。问题整理只是检索预处理，不替代 BGE 检索、重排或最终回答；系统还有保守的字符顺序检查，可能拒绝看似合理但不保真的改写。

## 使用提示

- 如需使用 Qwen2.5 的两个条目，直接在模型管理下载即可；若你是 GPU 构建，也仍可加载 `backend=all` 的它们。
- 问题整理模型可在设置页换成其他合适的对话模型；换成更大模型会增加分类与改写步骤的推理次数、耗时与内存。
- 文件必须完整，尤其是 `model.onnx.data` 与 `chat_template.jinja`。缺失外部数据会导致会话创建失败；缺失模板则无法按预期构造对话。

## 资料来源

- [Qwen2.5 官方博客](https://qwenlm.github.io/blog/qwen2.5/)
- [Onar：桌面端问答整理与 RAG 配置](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md#14-avalonia-桌面端)
