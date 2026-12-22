# Unee 0.8B

`unee-0.8b-int4-cpu-genai` 是 Onar 内置目录中的一条社区模型条目，使用与 Qwen3.5 相同的 `qwen3_5-onnx-genai` 引擎。它不是通义千问官方发布的模型：公开资料显示，Unee 由 UNEEVERSE（Muneef Mumthas）发布，定位是“会做决定、也会说话的小型开放模型”，其 0.8B 版本的推理架构标识为 `qwen35`，即建立在 Qwen3.5 基座之上。

**内置目录 · Unee**1 个条目**对话生成INT4### Unee 0.8b INT4 GenAI CPU

`unee-0.8b-int4-cpu-genai`Unee 0.8b 的 ONNX Runtime GenAI 导出：INT4 量化，面向CPU 路径（含 MTP）。

引擎 ID`qwen3_5-onnx-genai`后端CPU / CUDA文件清单6 个文件[阅读模型文档 ](/onar/models/llm/unee)[ModelScope ](https://modelscope.cn/models/manyeyes/unee-0.8b-int4-cpu-genai)
## 在 Onar 中的位置

| 项目    | 值                                                        |
| ----- | -------------------------------------------------------- |
| 目录名称  | `unee-0.8b-int4-cpu-genai`                               |
| 引擎 ID | `qwen3_5-onnx-genai`                                     |
| 量化与后端 | INT4，`backend=all`，上游导出面向 CPU 推理                         |
| 模型来源  | `modelscope.cn/models/manyeyes/unee-0.8b-int4-cpu-genai` |

虽然条目名带 `cpu`，`backend=all` 表示 GPU 构建也不会跳过它；但它是按 CPU 推理准备的 INT4 导出，GPU 上的实际速度与兼容性仍需验证。当前目录没有为该模型单独提供 CUDA 或 FP16 版本。

## 它与 Qwen3.5-0.8B 的关系

- **共享骨干血统**：基于 Qwen3.5-0.8B 的架构与训练路线做社区衍生，因而可以复用 Onar 的 Qwen3.5 文本推理适配。
- **不同的模型目标**：Unee 的公开项目同时强调决策和对话；而 Onar 当前只使用其文本生成路径，并未自动接入上游工具链或其他专门的决策接口。
- **不是一个官方 Qwen 模型**：不要把它当作 `Qwen3.5-0.8B-int4-cpu-genai` 的别名。两者的权重、模板、输出风格与适用任务可能不同，下载时应使用独立目录并分别登记。
- **不包含多模态承诺**：即使基座来自 Qwen3.5，Onar 的 `qwen3_5-onnx-genai` 仍只实现文本消息；不能因为上游社区提到图片或工具能力，就认为当前桌面端可用。

## 谁适合尝试

- 已经跑通 Qwen3.5-0.8B CPU 版本，希望比较另一种社区微调风格的用户。
- 想实验“分类 / 决策 + 对话”统一小模型思路的开发者。但在 Onar 中，严肃的候选概率与实体抽取仍应使用独立的决策引擎与经校准的模型，而不是让聊天模型口头给出概率。
- 需要官方支持、稳定文档与可复现校验的生产应用：优先选择官方 Qwen3.5 或 Qwen3，不要以社区衍生模型替代受支持承诺。

## 资料来源

- [Unee 项目文档（PyPI）](https://pypi.org/project/unee/)：介绍 Unee 0.8B 的开放小模型定位与使用方式。
- [UNEEVERSE/unee Ollama 模型页](https://ollama.com/UNEEVERSE/unee)：公开的架构字段包含 `qwen35`。
- [Onar 内置模型目录](/onar/models/index.md)与 `qwen3_5-onnx-genai` 引擎说明。

> 社区模型的训练数据、许可证与更新节奏以其仓库为准；在下载或再分发之前请自行核对。
