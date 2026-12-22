# BGE reranker-v2-m3

BGE reranker-v2-m3 是 BAAI 推出的多语言**跨编码器重排模型**。与 BGE-M3 把查询和文档分别编码后算相似度不同，reranker 将“查询 + 候选片段”一起送入 XLM-RoBERTa 编码器，直接输出相关性分数。它更适合对少量候选做精细排序，而不是对数百万文档做第一轮召回。

Onar 内置两条导出：`bge-reranker-v2-m3-int8-onnx`（INT8）与 `bge-reranker-v2-m3-onnx`（FP32）。两者都是 **CPU ONNX 检索模型**，不在聊天模型选择器中。

**内置目录 · BGE reranker**2 个条目**重排序INT8### BGE-reranker-v2-m3 INT8 ONNX CPU

`bge-reranker-v2-m3-int8-onnx`BGE-reranker-v2-m3 多语言跨编码器重排模型，INT8 量化，CPU 推理；输出未归一化的相关性 logit。

引擎 ID`bge-reranker-v2-m3`后端CPU文件清单3 个文件[阅读模型文档 ](/onar/models/retrieval/bge-reranker-v2-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-reranker-v2-m3-int8-onnx)重排序FP32### BGE-reranker-v2-m3 FP32 ONNX CPU

`bge-reranker-v2-m3-onnx`BGE-reranker-v2-m3 多语言跨编码器重排模型，FP32 量化，CPU 推理；输出未归一化的相关性 logit。

引擎 ID`bge-reranker-v2-m3`后端CPU文件清单4 个文件[阅读模型文档 ](/onar/models/retrieval/bge-reranker-v2-m3)[ModelScope ](https://modelscope.cn/models/manyeyes/bge-reranker-v2-m3-onnx)
## 为什么召回之后还要重排

第一阶段检索通常把查询和片段独立编码，速度快、可预先建索引，但会丢失一部分词序、限定条件与查询—片段之间的交互信息。一个片段可能“话题相似”却并不包含答案。

Reranker 同时阅读查询和每个候选，适合回答：“在这 20 个候选里，哪一个最直接支持这个问题的答案？”Onar 的聊天知识库流程就是先混合召回最多 20 个候选，再以 BGE reranker 精排。

```text
查询 ─┬─ 向量 / 关键词混合召回 ── RRF 融合 ── Top 候选 ── BGE reranker ── 片段 → 对话模型
      └───────────────────────────────────────────────→ 排序详情 / 可选阈值
```

## Onar 导出的两个版本

| 目录名称                           | 量化   | 文件清单                                        | 说明                  |
| ------------------------------ | ---- | ------------------------------------------- | ------------------- |
| `bge-reranker-v2-m3-int8-onnx` | INT8 | `config.json`、`tokenizer.json`、`model.onnx` | 体积较小，适合作为本地知识库的默认选择 |
| `bge-reranker-v2-m3-onnx`      | FP32 | 上述文件 + `model.onnx.data`                    | 更高精度导出，需完整保留外部数据文件  |

两者都使用 `bge-reranker-v2-m3` 引擎 ID。公开资料通常将其描述为约 5.68 亿参数的 XLM-RoBERTa 跨编码器，支持 100 多种语言；具体权重与许可证以模型仓库为准。

## Logit 不是概率

在 Onar 中调用：

```csharp
using Onar.Inference;

using var reranker = new OnnxInferenceBgeRerankerV2M3Engine(new AssistantConfig
{
    ModelPath = @"D:\models\bge-reranker-v2-m3-int8-onnx"
});

var ranked = reranker.Rerank(
    "中国的首都是哪里？",
    ["今天天气如何", "北京是中国的首都", "如何学习编程"],
    topK: 2);

// ranked[0].Index 是原始候选索引
// ranked[0].Logit 是未归一化的相关性分数，不是概率
```

- `Rerank` 默认 `batchSize = 8`，返回每一项的原始候选 `Index` 与 `Logit`；`topK` 可限制返回数量。
- 输出 logit 可以用于同一次查询内的候选排序，但它**没有 0–1 概率含义**，不能直接当作“可信度阈值”。动态量化还可能让同一候选在不同批次或 padding 下得到略有差异的分数。
- 若设置最低重排分数，必须先在自己的资料集上校准；不同模型、量化版本、片段长度与窗口策略对应的分数分布不同。Onar 的阈值默认关闭。

## 在 Onar 中如何生效

### 聊天知识库模式（需要重排）

管理员安装 BGE-reranker-v2-m3 后，在聊天输入栏开启「知识库」。系统会：

1. 对原问题及（若启用整理）提炼出的问题分别做混合检索；
2. 对每条查询的候选使用 reranker 打分；
3. 对过长片段使用**重叠窗口**，以最高窗口原始分数代表整个片段，避免尾部没有参与评分；
4. 融合多查询排序并保留配置的参考片段数；输出“检索排序详情”和各查询原始分数。

**重排模型缺失或执行失败时，本轮会明确失败**，不会悄悄退回没有重排的结果。查询本身过长、无法为正文保留空间时也会报错。

### 知识库页面直接检索

在知识库管理页面里直接检索时，当前展示的是混合召回与 RRF 分数，**未接入重排**。不要把 RRF 分数填进重排阈值输入框，也不要将两者直接比较。

## 输入长度与性能

- 重排使用 XLM-R 句对格式；Onar 引擎默认总长 **512 token**，按 tokenizer 的 longest-first 策略截断。也就是说，即使上游支持更长上下文，当前实现中查询与候选共享的 512 token 预算才是实际边界。
- 重排成本随候选数增长；Onar 只在召回后的 Top 候选上运行它，从而控制延迟。
- CPU 重排通过核心库调用，没有独立桌面任务页；它与嵌入适配器均实现 `Onar.Contracts.Retrieval`，调用者负责释放资源。
- 取消会在当前原生 ONNX 前向结束后生效，不会立即中断正在执行的算子。

## 与 BGE-M3 的分工

| 问题       | BGE-M3                       | BGE reranker-v2-m3 |
| -------- | ---------------------------- | ------------------ |
| 任务       | 把文本编码为可检索表示                  | 对查询—候选对做相关性打分      |
| 是否能预计算   | 可以，对文档编码一次并存储                | 一般需要对每个候选现场前向      |
| 典型位置     | 第一轮召回、语义表示                   | 第二轮精排              |
| Onar 知识库 | 嵌入模型（dense）+ 当前 Lucene 关键词索引 | 聊天知识库模式必需          |
| 分数含义     | 向量相似度 / 稀疏内积 / MaxSim，视头而定   | 未归一化相关性 logit      |

## 资料来源

- [BAAI/bge-reranker-v2-m3 官方模型卡](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- [BAAI：BGE Re-Ranker v2.0 开源介绍](https://hub.baai.ac.cn/view/35966)
- [Onar 使用指南 · BGE reranker 与聊天知识库](https://github.com/onar-ai/onar/blob/master/docs/USER_GUIDE.md#bge-m3-检索与-bge-reranker-重排)
- [博客：为什么本地 RAG 还需要重排？](/onar/blog/post-007.md)
