# BGE-M3 嵌入模型

BGE-M3 源自智源研究院 BAAI 的 **M3-Embedding** 工作。论文将 M3 概括为三个“多”：**Multi-Linguality**（支持 100 多种工作语言）、**Multi-Functionality**（同一模型支持稠密、稀疏、多向量检索）、**Multi-Granularity**（从短句到最长 8192 token 的长文档）。这三种检索能力不是三个独立模型，而是共享同一套编码器的不同输出头。

Onar 内置两条 BGE-M3 导出：INT8 量化的 `bge-m3-int8-onnx-three-heads` 与 FP32 的 `bge-m3-onnx-three-heads`。它们是 **CPU 检索模型，不是聊天模型**，不会出现在聊天选择器中。

**内置目录 · BGE-M3**2 个条目**向量嵌入INT8### BGE-M3 INT8 ONNX CPU

`bge-m3-int8-onnx-three-heads`BGE-M3 多语言三头嵌入模型，INT8 量化；提供 Dense、Sparse 与 ColBERT 表示，CPU 推理。

引擎 ID`bge-m3`后端CPU文件清单4 个文件[阅读模型文档 ](/onar/models/retrieval/bge-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-m3-int8-onnx-three-heads)向量嵌入FP32### BGE-M3 FP32 ONNX CPU

`bge-m3-onnx-three-heads`BGE-M3 多语言三头嵌入模型，FP32 量化；提供 Dense、Sparse 与 ColBERT 表示，CPU 推理。

引擎 ID`bge-m3`后端CPU文件清单5 个文件[阅读模型文档 ](/onar/models/retrieval/bge-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-m3-onnx-three-heads)
## 三个“头”分别输出什么

| 输出      | 形式                                | 作用                                    |
| ------- | --------------------------------- | ------------------------------------- |
| Dense   | 1024 维、已归一化的稠密向量                  | 语义相似度；也用于 Onar 知识库的向量存储               |
| Sparse  | 按词表 token ID 聚合的稀疏权重              | 词项级别的语义匹配，不是传统 BM25 的词频统计             |
| ColBERT | 每个 token 的上下文向量（去掉 padding，含 CLS） | 多向量 late interaction，以 MaxSim 捕捉细粒度匹配 |

`OnnxInferenceBgeM3Engine.Encode(...)` 一次返回这些表示；`Score` 分别计算 dense 点积、sparse 内积与 ColBERT MaxSim 求和。**三类分数的尺度不同，不能直接相加或互相替代**，融合时通常需要排名方法（如 RRF）或经过验证的归一化。

## 在 Onar 中怎么用

### 1. 在桌面端建立知识库

1. 在「模型管理」安装 BGE-M3 INT8 或 FP32 版本。INT8 文件更少、通常更适合作为起点；FP32 导出还需要 `model.onnx.data`，两种导出都依赖外部文件 `Constant_7_attr__value`。
2. 打开 RAG 知识库页面，刷新可用模型并选择 BGE-M3，模型标识会用模型目录英文名填入，维度为 1024，然后创建知识库。
3. 导入文档后，知识库每个目录使用一个 SQLite 保存原文、分块与 1024 维向量；当前每次查询会在数据库快照上临时建立 FAISS 精确内积索引与 Lucene 关键词索引（CJK 分词），再以 RRF 融合。当前不是持久化 ANN 索引。

> **不要把三头输出和知识库流程混为一谈**：Onar 的核心库提供了完整三头能力，但桌面知识库当前主要使用 BGE-M3 的 dense 向量，再与 Lucene 关键词检索融合；它没有在每次聊天检索中同时使用 sparse 与 ColBERT 头。若你要做三路检索融合，需要通过 `Onar.Inference` 的核心接口自行编排。

### 2. 从 C# 调用三头编码与打分

```csharp
using Onar.Inference;

using var embedder = new OnnxInferenceBgeM3Engine(new AssistantConfig
{
    ModelPath = @"D:\models\bge-m3-int8-onnx-three-heads"
});

var encoded = embedder.Encode(["中国的首都", "北京是中国的首都", "今天下雨了"]);
var related = OnnxInferenceBgeM3Engine.Score(encoded[0], encoded[1]);
var unrelated = OnnxInferenceBgeM3Engine.Score(encoded[0], encoded[2]);
// related.Dense / related.Sparse / related.ColBert 的尺度不同，不要直接相加
```

`BgeM3EmbeddingProvider` 是面向 `Onar.Contracts.Retrieval` 的适配器，返回 dense 向量；调用者负责释放。该适配器本身不负责知识库存储、导入队列或聊天流程。引擎当前通过核心库调用，桌面端没有单独的“BGE 编码”任务页面。

## 切片和上下文为什么不是 8192

BGE-M3 的能力上限是 8192 token，但 Onar 知识库默认目标切片长度是 **512 token**，最大重叠 64 token。这是为了控制每段嵌入的成本，并让检索返回的片段足够具体。若你的问题需要跨很长文档推理，应调整的是切片策略、重排和最终对话模型的上下文，而不是把“模型支持 8K”当作“知识库已经按 8K 处理”。

更换量化或权重后，应使用新的模型标识和新知识库重新导入；Onar 不会自动识别同名模型目录下权重发生变化。

## 资料来源

- [M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation（arXiv:2402.03216）](https://arxiv.org/abs/2402.03216)
- [BGE-M3 官方文档](https://bge-model.com/bge/bge_m3.html)
- [Onar 使用指南 · BGE-M3 检索与 RAG](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md#bge-m3-检索与-bge-reranker-重排)
- [博客：BGE-M3 为什么一个模型能做三种检索？](/onar/blog/post-003.md)
