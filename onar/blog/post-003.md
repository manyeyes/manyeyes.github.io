# BGE-M3：一个模型，为什么能做三种检索？

说到文本嵌入，很多人想到的是“把一段话变成一个向量，然后算余弦相似度”。BAAI 的 **M3-Embedding** 论文（模型即广为人知的 BGE-M3）走得更远：同一个编码器，不只是输出一个稠密向量，还能同时给出稀疏词权和 token 级多向量。论文用三个“M”来命名这一设计：**Multi-Linguality、Multi-Functionality、Multi-Granularity**。

## M3 分别指什么

- **Multi-Linguality（多语言）**：论文称其统一支持 100 多种工作语言的语义检索，并跨语言检索。
- **Multi-Functionality（多功能）**：同时支持 dense retrieval（稠密检索）、sparse retrieval（稀疏检索）与 multi-vector retrieval（多向量检索）。
- **Multi-Granularity（多粒度）**：输入可以从短句到最长 **8,192 token** 的长文档。

这里的“支持三种检索”不是说模型能生成三个答案，而是它能在一次编码中输出三种适合不同匹配方式的表示。

## 三个头具体在算什么

### Dense：整体语义相似度

Dense 头把整段文本压缩为一个 **1024 维**向量，并做归一化。查询与文档向量做点积（或余弦）即可得到相似度。这是传统向量检索最熟悉的形式：可以提前把文档编码好并存入向量索引。

局限是：长文档的丰富细节被压进一个向量，精确的词项或局部证据可能被平均掉。

### Sparse：学出来的词项权重

Sparse 头的输出是一个按词表 token ID 聚合的稀疏向量。你可以把它理解为“模型学习得到的词项权重表”，而不是经典 BM25 用词频和逆文档频率手工计算的分数。它保留了词汇匹配的可解释性和倒排检索的潜力，同时权重由神经网络上下文决定。

### ColBERT：保留每个 token 的向量

ColBERT 风格的多向量头输出每个 token 的上下文向量（包括 CLS，去掉 padding）。计算相关性时，对查询中每个 token，在文档 token 中找最大相似度，再求和（MaxSim）。它比单一向量保留更多局部信息，但存储和计算成本也更高。

三个头的分数**尺度不同**：dense 是点积 / cosine 语义，sparse 是稀疏内积，ColBERT 是 MaxSim 求和。它们没有天然可相加的相同单位，需要融合策略（如排名融合）或经验证的正常化。

## 论文真正的训练亮点：自知识蒸馏

M3-Embedding 的题目后半段是 _Through Self-Knowledge Distillation_。论文指出，三种检索功能各自都能提供相关性信号，作者把这些不同检索功能给出的相关性分数整合起来作为“教师信号”，用来提升训练质量；同时还优化了批处理策略，以便在较大 batch 下获得更具区分度的表示。

这可以理解为：模型不是分别在三个互不相关的任务上各训练一个头，而是让不同检索视角的知识相互蒸馏，使一个共享编码器同时学到多种匹配能力。最终，M3-Embedding 在多语言、跨语言与长文档检索基准上报告了当时领先的结果。

## 为什么这对本地 RAG 有意义

Onar 的知识库采用本地、单机架构。BGE-M3 的吸引力在于，一个 CPU ONNX 模型就能覆盖多语言、长短文本和多种匹配信号。Onar 提供两种三头导出：

```text
bge-m3-int8-onnx-three-heads   # INT8，CPU，适合作为默认
bge-m3-onnx-three-heads        # FP32，CPU，精度更保守，需要额外数据文件
```

从 C# 使用 `OnnxInferenceBgeM3Engine` 可以同时拿到 `Dense`、`Sparse`、`ColBERT` 三种结果，并分别 `Score`；`BgeM3EmbeddingProvider` 则把 dense 向量适配给 RAG 契约。

但需要把**模型能力**与**产品实现**分开：Onar.Desktop 当前的知识库存储 1024 维 dense 向量，并与 Lucene 的 CJK 关键词检索做 RRF 融合，而不是在每次检索时把 BGE-M3 的三头全部跑一遍。三头 API 为想要自行实验三路检索融合的开发者保留了能力，桌面知识库走的是更务实、可解释的 dense + 关键词路线。

## 使用时容易忽略的四个细节

1. **嵌入模型不是聊天模型。** BGE-M3 不会回答问题；它用于把文本变成可供检索的表示。Onar 不会把它放进聊天选择器。
2. **8192 是能力上限，不是默认切片长度。** Onar 知识库默认目标 512 token、最大重叠 64 token，以控制成本并提高片段的具体性。推理时放进语言模型的资料预算是另一回事。
3. **权重版本就是索引的一部分。** 用同名模型目录替换权重，向量空间可能已经改变；Onar 只校验模型标识字符串与维度，不会检测权重变化。应使用新的名称并重新建库。
4. **混合检索不保证答案正确。** 召回好只是第一步，最终回答还取决于重排、问题改写、参考片段裁剪与语言模型本身的忠实度。对“无答案”问题，仍应独立评估。

BGE-M3 论文给本地检索最大的启发，或许是：**不要强迫所有相关性问题都通过同一种相似度解决。** 语义、词项与 token 级匹配可以各司其职；理解它们在哪里不同，才能设计出既省资源又有据可查的 RAG。

> **资料来源**
>
> - [Jianlv Chen 等：M3-Embedding — Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation（arXiv:2402.03216）](https://arxiv.org/abs/2402.03216)
> - [BGE-M3 官方文档](https://bge-model.com/bge/bge_m3.html)
> - [Onar 模型库：BGE-M3 嵌入模型](/onar/models/retrieval/bge-m3.md)
> - [Onar 客户端指南：知识库与 RAG](/onar/client/guide/knowledge.md)
