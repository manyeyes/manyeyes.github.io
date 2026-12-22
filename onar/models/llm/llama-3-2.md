# Llama 3.2 系列

Llama 3.2 是 Meta 在 2024 年 9 月推出的模型家族，包含面向端侧的轻量文本模型与多模态模型。Onar 的目录引入了其中的 **Llama 3.2 1B Instruct 与 3B Instruct**，用于本地文本对话；没有引入视觉模型。

Onar 为这两个尺寸各提供了 CPU INT4、CUDA INT4 与 CUDA FP16 版本，共 6 条目录记录。它们由 `llama-onnx-genai` 引擎加载，使用模型自带的 `chat_template.jinja` 与 GenAI 配置。

**内置目录 · Llama 3.2**6 个条目**对话生成INT4### Llama 3.2 1B Instruct INT4 GenAI CPU

`Llama-3.2-1B-Instruct-int4-cpu-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`llama-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-int4-cpu-genai)对话生成INT4### Llama 3.2 3B Instruct INT4 GenAI CPU

`Llama-3.2-3B-Instruct-int4-cpu-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`llama-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-int4-cpu-genai)对话生成INT4### Llama 3.2 1B Instruct INT4 GenAI CUDA

`Llama-3.2-1B-Instruct-int4-cuda-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-int4-cuda-genai)对话生成FP16### Llama 3.2 1B Instruct FP16 GenAI CUDA

`Llama-3.2-1B-Instruct-fp16-cuda-genai`Llama 3.2 1B Instruct 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-1B-Instruct-fp16-cuda-genai)对话生成INT4### Llama 3.2 3B Instruct INT4 GenAI CUDA

`Llama-3.2-3B-Instruct-int4-cuda-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-int4-cuda-genai)对话生成FP16### Llama 3.2 3B Instruct FP16 GenAI CUDA

`Llama-3.2-3B-Instruct-fp16-cuda-genai`Llama 3.2 3B Instruct 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`llama-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/llama-3-2)[ModelScope ](https://modelscope.cn/models/onnx-community/Llama-3.2-3B-Instruct-fp16-cuda-genai)
## 版本矩阵

| 规模                    | CPU（`backend=all`） | CUDA（`backend=gpu`） |
| --------------------- | ------------------ | ------------------- |
| Llama 3.2 1B Instruct | INT4               | INT4 / FP16         |
| Llama 3.2 3B Instruct | INT4               | INT4 / FP16         |

CPU 构建会忽略 CUDA 条目。GPU 构建可加载 `all` 与 CUDA 条目；相同量化下 FP16 通常占用更多显存，但是否更快或质量更高，需要在你的 GPU 上实测。

## 文件与模板

除 `genai_config.json`、`model.onnx`、`model.onnx.data`、`tokenizer.json`、`tokenizer_config.json` 外，应保留 `chat_template.jinja`。Onar 的 Llama 引擎按模板格式化完整对话，因此：

- 不要用 Qwen 或第三方模型的模板替换 Llama 的模板，除非你确认消息角色、边界 token 与停止条件完全匹配。
- 管理员可在「模型管理 → 生成配置 → 提示词」中为 Llama 模型可选覆盖对话模板；普通聊天可分别设置系统提示词、前缀与后缀。前缀 / 后缀只添加到本轮用户消息，不写入历史。
- 更换模板后引擎会重建，随后对话才会采用新模板；若输出异常或无法停止，先恢复默认模板。

## 在 Onar.Desktop 中使用

在模型管理中下载对应条目，返回聊天页选择即可。桌面端切换模型不会自动新建对话，下一条消息将使用新模型继续当前会话。不同模型的模板与停止符不同，较长的历史在切换后需要重新评估是否合适。

若用 `Onar.Cli` 调用，指定 `--engine llama-onnx-genai` 并把 `--model-path` 指向完整的 GenAI 模型目录；CLI 的默认引擎是 `qwen3-onnx`，不适用于这些条目。

## 使用边界

- Llama 3.2 社区许可证与 Apache-2.0 不同，使用与再分发前请阅读模型仓库的 LICENSE 与可接受使用政策。
- 1B / 3B 适合轻量总结、改写和日常问答，不应假定它在复杂数学与多步推理上胜过同目录更大的 Qwen3 或 DeepSeek-R1-Distill。用你的真实任务做对比。
- 当前 Onar 仅将导出用于文本生成；上游的其他能力（如多模态或某些工具协议）并不由该引擎承诺。

## 资料来源

- [Meta Llama 3.2 官方发布](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/)
- [Onar 内置模型目录](/onar/models/index.md)
- [Onar 使用指南 · 模板与引擎扩展](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
