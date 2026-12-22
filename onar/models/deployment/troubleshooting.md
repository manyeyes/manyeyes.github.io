# 模型加载与兼容性排障

排障时先区分：**文件问题、运行时 / 硬件问题、还是模型图契约问题**。三者报错有时都表现为“模型加载失败”，但处理方式完全不同。

## 快速定位表

| 现象                                                          | 优先检查                                              | 处理方向                                                                                 |
| ----------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 找不到 `tokenizer.json`、`config.json` 或 `.onnx`                | 模型路径是否正确、文件是否复制完整                                 | 核对目录层级与外部文件名；用桌面端重新下载或手动补齐                                                           |
| ONNX Session 初始化失败                                          | ORT 原生依赖、执行平台、图文件与所需算子                            | 先用 CPU 版加载最小模型验证；检查 CUDA / cuDNN 版本与 GPU 包                                           |
| decoder 输入数量或名称不匹配                                          | 导出图是否遵循当前 `qwen3-onnx` 的 KV Cache 契约              | 换用兼容导出；或为不兼容图新增专用 `IInferenceEngine`                                                 |
| 不支持的张量类型 / 输出形状                                             | logits、KV Cache、sequence length 的类型与排列            | 当前引擎有固定约束；不要仅改文件名或强制加载                                                               |
| 只有日志、没有回答（CLI）                                              | 日志是否写入 stderr，回答是否在 stdout                        | 按 stdout / stderr 分流读取；`--no-stream` 可缓冲输出                                           |
| GPU 版启动才报错                                                  | 是否误把 GPU 默认配置当作 CPU 包；驱动 / CUDA / cuDNN 是否匹配      | 改用 `-p:InferenceBackend=Cpu` 的构建或修正原生库；GPU 构建成功不等于推理可用                               |
| Qwen3.5 报 GenAI 版本不支持                                       | 是否使用 CUDA 12 版（GenAI CUDA 0.14.1）                 | 换 CUDA 13 GPU 版或 CPU 版；Qwen3.5 MTP 需要 GenAI 0.19                                     |
| CPU 加载 Qwen3.5 报 `GetMemoryInfo for CPU should not be used` | 共享初始化权重兼容性                                        | 备份 `genai_config.json`，移除 `model.decoder` 与 `model.mtp` 中的 `shared_initializers` 后重试 |
| BGE-M3 或 reranker 加载失败                                      | 是否缺少 `Constant_7_attr__value` 或 `model.onnx.data` | 按模型文档补齐完整导出文件；确认使用 CPU 引擎                                                            |
| Tokenizer 原生库加载失败                                           | RID、进程架构、发布包是否包含对应运行库                             | 使用匹配 Windows x64 / 其他目标 RID 的构建，检查原生 DLL 依赖                                          |

## 拆分 ONNX 的契约

`qwen3-onnx` 不是“任意 ONNX 对话模型通用加载器”。当前引擎会：

- 从目录读取 `config.json` 与 `tokenizer.json`，创建 embedding 与 decoder 的 `InferenceSession`；
- 校验 decoder 输入名和输入 / 输出数量；
- 编码提示词后经 embedding 图得到 hidden states，再调用 decoder 并维护每层 KV Cache；
- 对 logits 的产出形状与类型、attention mask、历史长度与当前 token 等输入有明确预期。

因此，以下情况都可能导致“文件都在但跑不起来”：其他导出器的输入命名不同、KV Cache 布局不同、量化节点不受 ORT 支持、模型包含引擎尚未实现的额外输入。代码层面的正确做法是新增 `IInferenceEngine` 实现并注册工厂，而不是修改模型名或绕过校验。

## CUDA / CPU 的常见误区

- **桌面端默认 GPU · CUDA 13**（`Onar.Desktop.csproj`），而 **Onar.Cli 与 Onar.Console 默认 CPU**。同一个解决方案里不同入口的默认值不同，构建与排障时先确认自己用的是哪个项目。
- CUDA 13 使用 ONNX Runtime GPU 1.31.1 与 GenAI CUDA 0.19.0；CUDA 12 使用 ORT GPU 1.26.0 与 GenAI CUDA 0.14.1。不要把两个版本的原生 DLL 混放在一个程序目录里。
- 目标机需要兼容的 NVIDIA 驱动、CUDA 运行时与 cuDNN 9 DLL；仅 NuGet 构建成功不能证明目标机可用。
- 纯 CPU 机器选 CPU 构建，不要靠“能编译 GPU 项目”判断能运行。
- CPU 线程并非越多越好。`--intra-op-threads` 控制算子内部并行，通常影响最大；`--inter-op-threads` 为算子间并行，当前顺序图通常设为 1。用相同模型、提示词与参数做基准后再调整。

## Qwen3.5 MTP 专项

1. 必须是 **ONNX Runtime GenAI 0.19+**。CUDA 12 构建的 GenAI 0.14.1 不可直接加载；若明确接受不受支持的运行时，可用 `-p:AllowUnsupportedGenAI=true` 覆盖校验，但这不代表功能正确，生产不建议。
2. 检查 `mtp.onnx`、`mtp.onnx.data` 是否与 `model.onnx`、`model.onnx.data` 一起位于模型根目录。
3. 若 CPU 启动遇到共享权重错误，备份 `genai_config.json` 后，在 `model.decoder` 与 `model.mtp` 两处移除 `shared_initializers`，保持 `model.mtp.enabled` 等其余设置不变。重新下载会恢复原配置。
4. Qwen3.5 当前只支持文本消息；如果你试图喂图片、视频或工具调用，问题不在“模型太小”，而是 Onar 的当前引擎未实现这些能力。上下文也不要按上游 262K 配置，桌面端有自己的推导与上限。

## BGE 与重排专项

- BGE-M3 的 `Constant_7_attr__value` 和（FP32 时的）`model.onnx.data` 都是必需外部文件；只有 `model.onnx` 会加载失败。
- `bge-m3` 输出 dense、sparse、ColBERT 三类分数，尺度不同；不要为了比较而把它们直接相加，也不要将稀疏内积当作概率。
- reranker 输出的是原始 logit。阈值应基于自己数据校准；Onar 聊天知识库中若重排缺失或失败，本轮会明确失败，不会退回未重排结果。若要继续，安装/修复模型或关闭知识库开关。
- 动态量化在不同批次 / padding 下可能产生细微分数差异，排名边缘的候选不应被当成绝对稳定。
- 当前桌面知识库页面的直接检索没有重排；聊天知识库才强制重排。不要把二者诊断混淆。

## 日志与求助材料

- 桌面日志默认位于 `%LOCALAPPDATA%\OnarDesktop\logs\desktop.log`；CLI 日志写入 stderr，`--log-file` 可追加 JSON Lines。
- 模型下载失败时记录 `.partial` 路径与错误；共享日志前隐去本机路径、对话与异常堆栈中的敏感信息。
- 提交问题时最有用的材料是：Onar 版本、入口（Desktop / CLI）、构建后端与 CUDA 版本、模型目录名与来源、所用引擎 ID、可复现的完整错误信息（脱敏后）。只提供“模型打不开”通常无法定位。

相关文档：[量化、引擎与后端](/onar/models/deployment/backends.md) · [模型目录与校验](/onar/models/deployment/model-directory.md) · [客户端常见问题](/onar/client/guide/faq.md)
