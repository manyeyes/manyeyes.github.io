# Qwen3.5 小模型

2026 年 2 月，Qwen 团队发布 Qwen3.5 系列，旗舰为原生视觉语言模型 Qwen3.5-397B-A17B；官方将这一代描述为“迈向原生多模态智能体”。3 月 2 日，团队进一步开源 **Qwen3.5-0.8B、2B、4B、9B** 四款小尺寸模型，称其面向从移动端、IoT 到轻量 Agent 的不同场景。官方介绍中小尺寸继承原生多模态训练、采用新架构并扩展强化学习；0.8B 的定位是体积极小、推理速度快、适合端侧部署。

Onar 目录引入的是 **Qwen3.5-0.8B** 的 ONNX Runtime GenAI 导出，而不是全部官方尺寸。导出用于本地文本对话，不能据此认为桌面端已具备官方基座的全部多模态能力。

## 在 Onar 中有哪些版本

| 目录条目                                                    | 量化 / 后端           | 引擎 ID                | 说明                                      |
| ------------------------------------------------------- | ----------------- | -------------------- | --------------------------------------- |
| `Qwen3.5-0.8B-int4-cpu-genai`                           | INT4 · CPU（`all`） | `qwen3_5-onnx-genai` | 仅 CPU 构建可使用，作为无 GPU 设备的 Qwen3.5 起点      |
| `Qwen3.5-0.8B-int4-cuda-genai`                          | INT4 · CUDA       | `qwen3_5-onnx-genai` | 需要 GPU 构建、CUDA 13 运行时                   |
| `Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai` | FP16 · CUDA       | `qwen3_5-onnx-genai` | 与 Weight-Space Programming 研究相关的变体，面向实验 |

**内置目录 · Qwen3.5**3 个条目**对话生成INT4### Qwen3.5 0.8B INT4 GenAI CPU

`Qwen3.5-0.8B-int4-cpu-genai`Qwen3.5 0.8B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 路径（含 MTP）。

引擎 ID`qwen3_5-onnx-genai`后端CPU / CUDA文件清单8 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-int4-cpu-genai)对话生成INT4### Qwen3.5 0.8B INT4 GenAI CUDA

`Qwen3.5-0.8B-int4-cuda-genai`Qwen3.5 0.8B 的 ONNX Runtime GenAI 导出：INT4 量化，面向CUDA 后端。

引擎 ID`qwen3_5-onnx-genai`后端CUDA文件清单8 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-int4-cuda-genai)对话生成FP16### Qwen3.5 0.8B weight‑space‑programming FP16 GenAI CUDA

`Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai`Qwen3.5 0.8B weight‑space‑programming 的 ONNX Runtime GenAI 导出：FP16 量化，面向CUDA 后端。

引擎 ID`qwen3_5-onnx-genai`后端CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/qwen3-5)[ModelScope ](https://modelscope.cn/models/manyeyes/Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai)
## MTP 与文件清单

这些条目启用了 **MTP（Multi-Token Prediction，多 token 预测）**。除了 `chat_template.jinja`、`genai_config.json`、`model.onnx`、`model.onnx.data`、tokenizer 文件外，还必须有：

```text
mtp.onnx
mtp.onnx.data
```

缺少这两个文件，或使用不匹配的运行时，模型将无法加载。截至 Onar 0.4.0：

- Qwen3.5 的 MTP 导出需要 **ONNX Runtime GenAI 0.19 或更新版本**。
- CPU 构建使用 GenAI 0.19；GPU + CUDA 13 构建使用 0.19；**GPU + CUDA 12 构建使用 0.14.1，不能加载 Qwen3.5**。
- CUDA 13 仅表示软件版本匹配，目标设备仍需安装兼容的 NVIDIA 驱动与 CUDA 运行库。不能只凭构建成功就认为推理可用。

### CPU 启动报 `GetMemoryInfo for CPU should not be used`

当前 CPU GenAI 运行时在处理共享初始化权重时可能触发该错误。处理方式是先备份模型目录的 `genai_config.json`，再在 `model.decoder` 与 `model.mtp` 两处移除 `shared_initializers` 属性，其余配置（包括 `model.mtp.enabled`）保持不变。这样会禁用这两处权重共享，可能增加内存占用；不会改动 ONNX 权重。重新下载模型可能恢复原文件，应用不会自动改写你的模型目录。

## 在 Onar 中的文本边界

`qwen3_5-onnx-genai` 按模型 `chat_template.jinja` 的文本消息协议构造系统提示、历史和思考前缀：

- 思考模式开启时在提示中预填 `<think>`，关闭时预填空思考块；重建历史时按模板移除 `</think>` 之前的思考内容。
- 当前 Onar 适配**不支持模板中的图像、视频与工具调用**，不能上传图片给 Qwen3.5，也不能把它当作完整的多模态 Agent 运行时。
- 该引擎目前**不执行独立的思考 token 预算截断**；不要把界面上的“思考预算”理解为一定会在指定 token 数处结束。
- 桌面端默认会把从配置推导的最大序列长度限制在 4096–16384 token；即使上游模型支持更长上下文，实际本地上下文请以模型配置和桌面端显示为准。

## Weight-Space Programming 变体是什么

`Qwen3.5-0.8B-weight-space-programming-fp16-cuda-genai` 是目录中一个 FP16 CUDA 实验条目。它对应的研究方向是 **Weight-Space Programming（WSP）**：让推理智能体直接检查并修改模型参数，而非只做提示词适配。arXiv:2611.09382 在 Qwen3.5-0.8B 与 9B 上系统研究了这类编辑的能力、迁移与局限。

在 Onar 中，它仍使用与 Qwen3.5 相同的 `qwen3_5-onnx-genai` 引擎，**不是**一个会自行执行权重编辑的应用功能。普通聊天可以按 CUDA Qwen3.5 条目使用；若要做 WSP 研究，需要配合外部项目与对应工作流，并自行评估修改后的权重和输出。背景阅读：[博客：权重也能“编程”？](/onar/blog/post-005.md)。

## 使用建议

- CPU 电脑先试 `Qwen3.5-0.8B-int4-cpu-genai`；NVIDIA 环境使用 CUDA 13 构建后试 INT4 版。
- 如果你使用的是 CUDA 12 的 GPU 构建，请回到 Qwen3，或重新发布 CUDA 13 / 使用 CPU 版本。
- 不要在 Qwen3.5 页面上期待图像理解、视频理解或工具调用；当前目录只导出其文本推理路径。

## 资料来源

- [Qwen3.5：迈向原生多模态智能体（官方，2026-02-16）](https://qwen.ai/blog?id=qwen3.5)
- [IT之家：阿里千问开源四款 Qwen3.5 小尺寸模型（2026-03-02）](https://www.163.com/dy/article/KN2542850511B8LM.html)
- [Exploring Weight-Space Programming（arXiv:2611.09382）](https://arxiv.org/abs/2611.09382)
- [Onar：详细使用与集成指南 · Qwen3.5 与 MTP](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md)
