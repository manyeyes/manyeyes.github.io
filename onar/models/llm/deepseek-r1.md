# DeepSeek-R1-Distill 系列

2025 年 1 月，DeepSeek 发布 DeepSeek-R1 推理模型并将其代码与模型以 MIT 许可开源，同时开源了 6 个由 R1 蒸馏得到的较小模型。Onar 目录中的 **DeepSeek-R1-Distill-Qwen 1.5B 与 7B** 属于后者：以 Qwen 小模型为基座，在 DeepSeek-R1 生成的数据上进行指令微调。

这里最重要的区分是：**R1 本体的推理能力主要来自大规模强化学习，而蒸馏小模型是把大模型生成的推理样本“学下来”**。它们不是 660B R1 的量化压缩版，参数量与能力都有明显差别。

**内置目录 · DeepSeek-R1-Distill**3 个条目**对话生成INT4### DeepSeek-R1-Distill-Qwen 1.5B INT4 GenAI CPU

`DeepSeek-R1-Distill-Qwen-1.5B-int4-cpu-genai`DeepSeek-R1-Distill-Qwen 1.5B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 推理。

引擎 ID`deepseek-onnx-genai`后端CPU / CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-1.5B-int4-cpu-genai)对话生成FP16### DeepSeek-R1-Distill-Qwen 1.5B FP16 GenAI CUDA

`DeepSeek-R1-Distill-Qwen-1.5B-fp16-cuda-genai`DeepSeek-R1-Distill-Qwen 1.5B 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`deepseek-onnx-genai`后端CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-1.5B-fp16-cuda-genai)对话生成INT4### DeepSeek-R1-Distill-Qwen 7B INT4 GenAI CUDA

`DeepSeek-R1-Distill-Qwen-7B-int4-cuda-genai`DeepSeek-R1-Distill-Qwen 7B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`deepseek-onnx-genai`后端CUDA文件清单7 个文件[阅读模型文档 ](/onar/models/llm/deepseek-r1)[ModelScope ](https://modelscope.cn/models/manyeyes/DeepSeek-R1-Distill-Qwen-7B-int4-cuda-genai)
## 在 Onar 中的版本

| 目录条目                                            | 规模与量化       | 后端            | 引擎 ID                 |
| ----------------------------------------------- | ----------- | ------------- | --------------------- |
| `DeepSeek-R1-Distill-Qwen-1.5B-int4-cpu-genai`  | 1.5B · INT4 | `all`（CPU 优化） | `deepseek-onnx-genai` |
| `DeepSeek-R1-Distill-Qwen-1.5B-fp16-cuda-genai` | 1.5B · FP16 | GPU / CUDA    | `deepseek-onnx-genai` |
| `DeepSeek-R1-Distill-Qwen-7B-int4-cuda-genai`   | 7B · INT4   | GPU / CUDA    | `deepseek-onnx-genai` |

文件通常包含 `chat_template.jinja`、`genai_config.json`、`model.onnx`、`model.onnx.data`、`special_tokens_map.json`、`tokenizer.json`、`tokenizer_config.json`。7B 模型需要比 1.5B 更充足的显存；没有 NVIDIA GPU 或显存不足时，优先使用 1.5B CPU 版本。

## 适合与不适合

### 适合

- 数学、逻辑、代码解释等可以展示推理过程的任务；在资源足够时，它通常比同规模普通指令模型更愿意展开思路。
- 想观察“蒸馏推理模型在本地小模型上能保留多少”的实验场景。
- GPU 上希望获得与 Qwen3 不同推理风格的对照模型。

### 不适合直接假定

- 把 1.5B 的答案当作 R1 原版的事实或数学结论。小模型的推理链可能流畅但结论错误，需要验证。
- 要求每次都输出固定格式的思考区或 JSON。输出是否带 `<think>`、模板与停止符如何工作，取决于具体导出与模型配置；Onar 的 `deepseek-onnx-genai` 引擎按模型模板格式化，不等于所有输出都天然包含标准思考标记。
- 长上下文多轮对话：小模型的上下文与显存更有限；先控制历史轮数、输出长度后再逐步增加。

## 在 Onar.Desktop 中使用

1. 在模型管理安装匹配条目：CPU 构建选 1.5B INT4 CPU；GPU 构建可选 1.5B FP16 CUDA 或 7B INT4 CUDA。
2. 聊天页选择模型。若输出更长或更慢，可在高级配置里调低输出长度、历史轮数与采样随机性；对数学题先测试一次不采样或低温度，再决定任务参数。
3. 需要固定推理格式时，通过「生成配置 → 提示词」设置系统提示词或可选对话模板；修改模板后需确认停止条件仍有效。
4. 用 `Onar.Cli` 可显式指定 `--engine deepseek-onnx-genai` 与完整 GenAI 目录；默认的 `qwen3-onnx` 不适用于这些条目。

## 更深一层：R1 论文说了什么

DeepSeek-R1 论文报告，仅使用可验证任务奖励的强化学习，就能激励模型产生自我反思、验证与策略调整等推理模式；R1-Zero 是这一思路的直接结果，R1 则加入了冷启动与多阶段训练以改善可读性和通用性。随后，团队用 R1 的输出去微调更小的稠密模型，得到 Qwen 与 Llama 系列蒸馏版本。论文与官方发布均把这一点作为“小模型也能获得推理能力”的证据，但同时它们仍是各自参数规模下的模型，不能把大模型的涌现能力线性外推。

## 资料来源

- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning（arXiv:2501.12948，Nature 645, 633–638, 2025）](https://arxiv.org/abs/2501.12948)
- [DeepSeek-R1 Release（官方，2025-01-20）](https://api-docs.deepseek.com/news/news250120/)
- [Onar 模型目录](/onar/models/index.md)
