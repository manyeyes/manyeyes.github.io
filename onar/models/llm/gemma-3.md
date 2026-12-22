# Gemma 3-1B-IT

Gemma 3 是 Google 在 2025 年发布的开放模型家族，包含不同尺寸的文本与多模态模型。Onar 内置的是 **`gemma-3-1b-it-int4-cpu-genai`**：Gemma 3 1B 的指令微调版本，以 INT4 导出，供 CPU 本地对话使用。不要因为 Gemma 3 大尺寸版本具备视觉能力，就假定这个 1B ONNX 条目也能接收图像。

**内置目录 · Gemma 3**1 个条目**对话生成INT4### Gemma-3-1B-IT INT4 GenAI CPU

`gemma-3-1b-it-int4-cpu-genai`Gemma-3-1B-IT 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`gemma-onnx-genai`后端CPU / CUDA文件清单9 个文件[阅读模型文档 ](/onar/models/llm/gemma-3)[ModelScope ](https://modelscope.cn/models/manyeyes/gemma-3-1b-it-int4-cpu-genai)
## Onar 中的适配细节

| 项目    | 值                                                                                                                                                                                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 目录名称  | `gemma-3-1b-it-int4-cpu-genai`                                                                                                                                                    |
| 引擎 ID | `gemma-onnx-genai`                                                                                                                                                                |
| 后端    | `all`，CPU 优化的 INT4 导出                                                                                                                                                             |
| 必需文件  | `added_tokens.json`、`chat_template.jinja`、`genai_config.json`、`model.onnx`、`model.onnx.data`、`special_tokens_map.json`、`tokenizer.json`、`tokenizer.model`、`tokenizer_config.json` |

Gemma 的 SentencePiece tokenizer 需要 `tokenizer.model`，并配合 `added_tokens.json`、`special_tokens_map.json` 等文件；这与只用 BPE `tokenizer.json` 的一些模型不同。Onar 的 Gemma 引擎还额外识别 `<end_of_turn>` 作为停止 token。若模板或结束符配置不正确，模型可能在该结束时继续生成，或在普通文本处提前停止。

## 使用说明

- 在「模型管理」下载并登记后，聊天页即可选择；桌面端按 `EngineId` 自动选择 Gemma 适配引擎，无需手动切换。
- 可在模型设置中修改系统提示词或可选覆盖对话模板。Gemma 的对话格式与 Qwen 差异很大，不建议混用模板；需要改模板时应同时验证角色边界与 `<end_of_turn>` 停止行为。
- 在 CLI 中应使用 `--engine gemma-onnx-genai` 并指向完整目录；默认 `qwen3-onnx` 不适用。
- 若你用 GPU 构建，仍可加载 `backend=all` 的 Gemma 条目，但它是 CPU INT4 导出，GPU 是否带来加速与显存占用需实际测量。

## 如何判断是否适合你

Gemma 3 1B 的定位与 Qwen3-0.6B、Llama 3.2 1B 相近：适合小体积本地对话、摘要、改写与轻量问答。它不代表 Google 最大尺寸 Gemma 3 的水平。建议在同一批任务上比较中文流畅度、事实性、标点与停止行为，并留意不同模型对“系统提示词”的遵循方式并不相同。

许可证方面请阅读 Gemma Terms of Use 与模型仓库条款，不要将其误当作与 Apache-2.0 等价的许可。

## 资料来源

- [Google Gemma 3 官方发布](https://blog.google/technology/developers/gemma-3/)
- [Onar 内置模型目录](/onar/models/index.md)
- [Onar 使用指南 · Gemma 的 tokenizer 与停止符](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
