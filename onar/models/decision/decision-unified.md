# Chinese Decision Unified 0.8B

`Chinese Decision Unified 0.8B` 是 Onar 面向**结构化决策与信息抽取**的专用模型系列。它基于 Qwen3.5 骨干做适配，但不生成聊天文本：模型在一次前向中读取上下文、问题或文本与候选定义，由多个专用头输出候选概率或实体跨度，随后在桌面端页面中显示、复制与导出。

Onar 目录包含两个条目：CPU 的 `chinese-decision-unified-0.8b-int8-cpu-genai` 与 CUDA 的 `chinese-decision-unified-0.8b-int4-cuda-genai`，引擎 ID 为 `decision-onnx-genai`。

**内置目录 · Chinese Decision**2 个条目**决策抽取INT8### Chinese Decision Unified 0.8B INT8 GenAI CPU

`chinese-decision-unified-0.8b-int8-cpu-genai`Chinese Decision Unified 0.8B 结构化决策与抽取导出，INT8 量化，CPU 后端（研究预览）。

引擎 ID`decision-onnx-genai`后端CPU文件清单16 个文件[阅读模型文档 ](/onar/models/decision/decision-unified)待发布决策抽取INT4### Chinese Decision Unified 0.8B INT4 GenAI CUDA

`chinese-decision-unified-0.8b-int4-cuda-genai`Chinese Decision Unified 0.8B 结构化决策与抽取导出，INT4 量化，CUDA 后端（研究预览）。

引擎 ID`decision-onnx-genai`后端CUDA文件清单16 个文件[阅读模型文档 ](/onar/models/decision/decision-unified)待发布
## 当前发布状态

> **重要：这两个条目目前仍使用占位地址，不能在 Onar.Desktop 中直接下载。**

目录里的 URL 指向 `modelscope.cn/models/xxx/...`，说明它仍是研究预览。要试用「决策与抽取」页面，需要你自行准备与此处 ONNX 引擎契约、头结构与校准配置匹配的完整模型目录；不要直接把上游论文或 Hugging Face 原始权重当作 Onar 的成品包。待上游正式发布并更新目录后，本文的方法仍适用，但文件名、地址与量化列表以新目录为准。

## 文件结构：不只是把 LLM 换个名字

决策模型通常需要下列 GenAI 基础文件，并额外包含专用校准与头：

```text
model.onnx                          # 输出 hidden_states 的骨干
model.onnx.data
genai_config.json
chat_template.jinja
tokenizer.json
tokenizer_config.json
decision_config.json                # 温度、跨度头校准、回显设置
span_head_meta.json                 # 跨度头元数据
span_mlp.onnx / .onnx.data          # 实体跨度评分
type_mlp.onnx / .onnx.data          # 实体类型评分
width_lookup.onnx / .onnx.data      # 宽度查表
none_head.onnx / .onnx.data         # 无实体判定
```

必须使用**同一原始 checkpoint** 的校准配置、跨度头元数据与头权重；混用其他检查点的文件会导致概率或区间错误。模型管理支持对该文件集合进行安装校验，但当前占位条目不会触发真实下载。

## 独立引擎与后端要求

- **CUDA 导出**使用 CUDA 13 对应的运行时，需要 `InferenceBackend=Gpu`、`CudaVersion=13`；默认 GPU 源码构建匹配这一条件，但目标机仍需有兼容驱动与运行库。
- **CPU 条目**面向 CPU 构建，采用 INT8 量化；不要把它的量化文件与 CUDA 头混搭。
- 骨干输出 logits 随输入长度增长占用较多显存。默认上下文限制为 4096 token，实体抽取遵循参考处理器的 4096 token 输入上限；显存不足时优先缩短输入。
- 加载失败、头文件缺失或校准不匹配时，页面与桌面日志会给出错误；当前模型的取消请求会在不可中断的原生前向结束后生效。

## 在 Onar.Desktop 中怎么操作

模型就绪后，从左侧进入「决策与抽取」，按任务在不同页面操作：

### 候选决策

- 输入上下文与问题；候选项每行一个 `名称 | 描述`，支持 **2–26** 个候选。
- 点击「执行决策」，结果展示经模型温度校准、并在当前候选集合内归一化的概率。
- 概率是候选集合内的相对倾向，不是正确率或置信保证；候选项描述会显著影响输出。

### 实体抽取

- 输入待分析文本；实体类型每行一个 `类型 | 描述`，可设置 0–1 的概率阈值。
- 结果给出命中的文本、类型、半开区间和校准概率。位置是 **.NET UTF-16 索引**，不是字符数或字节偏移。
- 重叠候选按置信度规则消除。阈值过高可能漏掉真正例，过低会增加误报；需要在自己的数据上调整。

两种任务都支持「执行期间阶段日志」「取消」「复制结果」「导出结果」，结果可以 Markdown 或文本形式保存；任务不会写入聊天历史。详见[桌面端：决策与抽取](/onar/client/guide/decision.md)。

## 与上游社区工作的关系

社区已有公开的 `chinese-decision-unified` 研究模型（如 `quincyqiang/chinese-decision-unified-0.8b`）及配套项目，其思路是让同一模型通过专用读出给出候选概率与带类型的字符区间。它们有助于理解“概率决策模型”来自哪里，但**上游权重和第三方导出并不自动符合 Onar 当前 `decision-onnx-genai` 的输入输出与校准约定**。使用前应确认许可证、文件来源与校准一致性。

## 资料来源

- [Onar 使用指南 · 结构化决策与信息抽取](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md#结构化决策与信息抽取)
- [Onar 内置模型目录（两个占位条目）](/onar/models/index.md)
- [社区研究模型 chinese-decision-unified-0.8b（Hugging Face）](https://huggingface.co/quincyqiang/chinese-decision-unified-0.8b)
- [社区项目 chinese-decision](https://github.com/yanqiangmiffy/chinese-decision)
