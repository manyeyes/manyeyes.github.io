ONAR JOURNAL# 模型在变，
把判断留下来。

这里写官方解读、论文速读、工程实践与榜单观察。每一篇都尽量回到原始资料， 把“能用”与“为什么”讲清楚。

09**篇深度文章**持续更新 · 全部附参考来源全部9官方解读3技术深潜1工程实践1榜单观察1新闻简报1模型解读1论文速读1搜索文章[榜单观察ONAR JOURNAL · 2026RANK ≠适合你的模型

](/onar/blog/post-009)榜单观察2026.12.18 9 分钟阅读编辑推荐## [榜单第一，不等于你的本地第一](/onar/blog/post-009)

LMArena 的人气投票、Artificial Analysis 的统一评测、Hugging Face Open LLM Leaderboard 的谢幕——三份榜单回答的是三个不同问题。与其追逐会漂移的名次，不如建立一套属于自己的本地选型方法。

#LMArena#模型评测#本地部署#选型[阅读全文 ](/onar/blog/post-009)LATEST NOTES## 最新文章

共 8 篇[新闻简报ONAR JOURNAL · 20262026端侧模型年末观察

](/onar/blog/post-008)新闻简报2026.12.16 10 分钟### [2026 端侧模型年末观察：小模型的三条路线](/onar/blog/post-008)

Gemma 4 12B 把多模态智能体带向 16GB 内存的笔记本，Qwen3.5 Small 用 0.8B 起步覆盖端侧，Mistral 5 则把开放权重重新拉回能力前沿。三款产品，三种取舍。

#Gemma 4#Qwen3.5#Mistral 5[](/onar/blog/post-008)[工程实践ONAR JOURNAL · 2026RAG从召回走向证据

](/onar/blog/post-007)工程实践2026.12.10 11 分钟### [为什么本地 RAG 还需要重排？](/onar/blog/post-007)

向量检索能找到“语义相近”，却不一定能找到“真正回答问题”的那一段。从 BGE-M3 的三头检索、RRF 融合到 BGE-reranker-v2-m3，拆解本地知识库的最后一公里。

#RAG#BGE-M3#重排[](/onar/blog/post-007)[模型解读ONAR JOURNAL · 20260.8B小模型的新边界

](/onar/blog/post-006)模型解读2026.12.04 9 分钟### [把 0.8B 装进笔记本：Qwen3.5 小模型的三个关键词](/onar/blog/post-006)

原生多模态、新架构、多步 MTP。Qwen3.5-0.8B 的发布让“小”不再只意味着能力缩水；但当它被导出为 Onar 的文本 ONNX 版本时，哪些能力被保留，哪些暂时留在门外？

#Qwen3.5#MTP#ONNX[](/onar/blog/post-006)[论文速读ONAR JOURNAL · 2026WSP直接编辑模型权重

](/onar/blog/post-005)论文速读2026.11.28 10 分钟### [权重也能“编程”？Weight-Space Programming 论文速读](/onar/blog/post-005)

不靠反向传播，让推理智能体直接检查并修改神经网络参数。arXiv:2611.09382 在 Qwen3.5-0.8B 与 9B 上做了 16 条编辑轨迹：结果既亮眼，也把可靠性问题摆上了台面。

#WSP#Qwen3.5#模型编辑[](/onar/blog/post-005)[官方解读ONAR JOURNAL · 2026R1推理能力的另一种来源

](/onar/blog/post-004)官方解读2026.11.20 10 分钟### [DeepSeek-R1：纯强化学习如何“点燃”推理](/onar/blog/post-004)

R1-Zero 证明了只靠可验证奖励的强化学习也能涌现出长链推理，R1 则补上了可读性与通用性。至于 Onar 目录中的 1.5B、7B 蒸馏模型，它们学到的是什么，又不是什么？

#DeepSeek-R1#强化学习#知识蒸馏[](/onar/blog/post-004)[官方解读ONAR JOURNAL · 2026M3一个模型，三种检索

](/onar/blog/post-003)官方解读2026.11.12 9 分钟### [BGE-M3：一个模型，为什么能做三种检索？](/onar/blog/post-003)

Dense、Sparse、ColBERT 三种检索能力被放进同一套参数，支持 100 多种语言与最长 8192 token 的输入。读 M3-Embedding 论文，理解“混合检索”究竟混合了什么。

#BGE-M3#嵌入模型#混合检索[](/onar/blog/post-003)[官方解读ONAR JOURNAL · 2026Qwen3Think Deeper, Act Faster

](/onar/blog/post-002)官方解读2026.11.04 9 分钟### [Qwen3：混合思考不是开关，而是训练出来的能力](/onar/blog/post-002)

同一个模型，既能在简单问题上快速作答，也能在复杂问题上先思考再回答。从 Qwen3 官方发布说起，看“思考 / 非思考”融合背后的四阶段后训练，以及本地推理里的真实边界。

#Qwen3#混合思考#后训练[](/onar/blog/post-002)[技术深潜ONAR JOURNAL · 20262×两套引擎，一条推理链路

](/onar/blog/post-001)技术深潜2026.10.26 8 分钟### [Onar 为什么同时保留两套引擎？](/onar/blog/post-001)

一套是面向拆分 embedding / decoder 图的 ONNX 引擎，另一套是借助 ONNX Runtime GenAI 的生成引擎。它们不是重复造轮子，而是在兼容性、控制力与模型覆盖之间做出的分工。

#ONNX Runtime GenAI#Onar#引擎架构[](/onar/blog/post-001)