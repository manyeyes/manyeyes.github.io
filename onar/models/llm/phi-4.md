# Phi-4-mini

Phi-4-mini 是微软 Phi 系列的小型语言模型。Onar 内置目录提供 **`Phi-4-mini-instruct-int4-cpu-genai`** 一条导出：INT4 量化、面向 CPU 推理，由专用的 `phi-onnx-genai` 引擎加载。它适合作为 Llama、Qwen 之外的另一个本地对话模型选择，而不是 Onar 的默认推荐。

**内置目录 · Phi-4-mini**1 个条目**对话生成INT4### Phi-4-mini Instruct INT4 GenAI CPU

`Phi-4-mini-instruct-int4-cpu-genai`Phi-4-mini Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`phi-onnx-genai`后端CPU / CUDA文件清单10 个文件[阅读模型文档 ](/onar/models/llm/phi-4)[ModelScope ](https://modelscope.cn/models/manyeyes/Phi-4-mini-instruct-int4-cpu-genai)
## Onar 适配要点

| 项目      | 值                                                                                                                                                                                         |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 目录名称    | `Phi-4-mini-instruct-int4-cpu-genai`                                                                                                                                                      |
| 引擎 ID   | `phi-onnx-genai`                                                                                                                                                                          |
| 后端      | `all`，按 CPU 准备的 INT4 导出                                                                                                                                                                   |
| 需要的关键文件 | `added_tokens.json`、`chat_template.jinja`、`genai_config.json`、`merges.txt`、`model.onnx`、`model.onnx.data`、`special_tokens_map.json`、`tokenizer.json`、`tokenizer_config.json`、`vocab.json` |

Phi 的 tokenizer 依赖较特殊，除了 `tokenizer.json` 之外，还同时需要 `added_tokens.json`、`merges.txt`、`special_tokens_map.json` 与 `vocab.json`。因此不要只从仓库挑 `model.onnx` 和一个 tokenizer 文件；用桌面端「模型管理」下载时，应用会按引擎校验完整清单。

Phi 使用模型目录中的 `chat_template.jinja` 进行完整对话格式化，管理员可以在模型设置中可选覆盖模板。与 Llama 一样，随意套用 Qwen 的模板可能造成角色边界或停止 token 错误。

## 怎么用

1. 在「模型管理」搜索 `Phi-4-mini`，下载并等待校验登记。
2. 聊天页选择该模型，按需设置系统提示词和生成长度。INT4 CPU 导出在普通桌面 CPU 上可运行，但速度与回答质量取决于你的机器，不能凭参数量推断。
3. 需要脚本化单次问答时，使用 `Onar.Cli --engine phi-onnx-genai --model-path <模型目录>`；默认的 `qwen3-onnx` 不适用。
4. 对比 Qwen3 时固定上下文、输出长度与采样设置，并注意不同模型的对话模板可能使同一提示词的行为不同。

## 边界与选择建议

- Onar 只内置了这一条 Phi-4-mini CPU 导出，没有 CUDA 或 FP16 版本；GPU 构建仍可加载 `backend=all` 条目，但不会因此自动获得 GPU 加速优化。
- 小参数模型不保证在所有知识、数学与编程任务上更好。若你的任务以中文知识问答、RAG 或代码为主，建议把 Phi-4-mini 与 Qwen3 / Qwen3.5 作为候选，同一测试集实测。
- 模型名称、许可证与训练数据说明以微软官方模型卡及对应 ModelScope 仓库为准；不要将社区再分发版本误认为官方发布。

## 资料来源

- [Microsoft Phi-4-mini-instruct 模型卡](https://huggingface.co/microsoft/Phi-4-mini-instruct)
- [Onar 源码仓库](https://github.com/onar-ai/onar)与[模型库](/onar/models/index.md)
- [Onar 使用指南 · GenAI 模型文件要求](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
