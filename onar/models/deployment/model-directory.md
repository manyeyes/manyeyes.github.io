# 模型目录与文件校验

## 模型目录是“一个模型一个文件夹”

模型权重不包含在 Onar 源码仓库中。无论通过桌面端下载，还是手动从 ModelScope 获取，都应把一个模型的全部文件放在它自己的目录里，例如：

```text
D:\models\Qwen3-1.7B-int8-onnx\
  config.json
  tokenizer.json
  vocab.json
  embedding.int8.onnx
  decoder.int8.onnx
  decoder.int8.onnx.data
```

目录名可以自行决定，但**目录名不会转换模型文件名，也不会改变模型图结构**。W4A32 的 decoder 文件是 `decoder.int4.onnx`，不能只改名成 `decoder.int8.onnx` 就期待当前引擎自动兼容。

## 常见格式的必需文件

| 模型 / 格式                              | 至少应包含                                                                                                             | 容易漏掉的文件                                                                                   |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 拆分 ONNX · Qwen3 INT8                 | `config.json`、`tokenizer.json`、`vocab.json`、`embedding.int8.onnx`、`decoder.int8.onnx`                             | `decoder.int8.onnx.data`                                                                  |
| 拆分 ONNX · Qwen3 W4A32                | `config.json`、`tokenizer.json`、`vocab.json`、`embedding.int8.onnx`、`decoder.int4.onnx`                             | `decoder.int4.onnx.data`                                                                  |
| Qwen GenAI CPU / CUDA（Qwen2.5、Qwen3） | `chat_template.jinja`、`genai_config.json`、`model.onnx`、`tokenizer.json`、`tokenizer_config.json`                   | `model.onnx.data`                                                                         |
| Qwen3.5 GenAI（含 WSP 变体）              | 上述 GenAI 文件 + tokenizer 相关文件                                                                                      | `mtp.onnx`、`mtp.onnx.data`、`model.onnx.data`                                              |
| Llama 3.2 GenAI                      | `chat_template.jinja`、`genai_config.json`、`model.onnx`、`tokenizer.json`、`tokenizer_config.json`                   | `model.onnx.data`                                                                         |
| DeepSeek-R1-Distill GenAI            | Qwen 风格 GenAI 文件                                                                                                  | `special_tokens_map.json`、`model.onnx.data`                                               |
| Phi-4-mini GenAI                     | `chat_template.jinja`、`genai_config.json`、`model.onnx`、`tokenizer.json`、`tokenizer_config.json`                   | `added_tokens.json`、`merges.txt`、`special_tokens_map.json`、`vocab.json`、`model.onnx.data` |
| Gemma 3-1B-IT GenAI                  | `chat_template.jinja`、`genai_config.json`、`model.onnx`、`tokenizer.json`、`tokenizer_config.json`、`tokenizer.model` | `added_tokens.json`、`special_tokens_map.json`、`model.onnx.data`                           |
| BGE-M3 INT8 三头                       | `config.json`、`tokenizer.json`、`model.onnx`                                                                       | `Constant_7_attr__value`                                                                  |
| BGE-M3 FP32 三头                       | 上述 + `model.onnx.data`                                                                                            | `Constant_7_attr__value`、`model.onnx.data`                                                |
| BGE-reranker-v2-m3 INT8              | `config.json`、`tokenizer.json`、`model.onnx`                                                                       | —                                                                                         |
| BGE-reranker-v2-m3 FP32              | 上述 + `model.onnx.data`                                                                                            | `model.onnx.data`                                                                         |
| Chinese Decision Unified             | 基础 GenAI 文件 + 专用头与校准文件                                                                                            | `decision_config.json`、`span_head_meta.json`、四个头及其 `.onnx.data`（当前条目为研究预览）                |

> 不同模型仓库的导出可能更新。最可靠的文件清单是 Onar 的实际模型目录 `Onar.Desktop/Assets/allmodels.json`、对应引擎的校验逻辑与 ModelScope 仓库页面。

## CLI 与桌面端的差异

### Onar.Cli

CLI 直接读取本地模型目录，**不会自动下载模型**。`--model-path` 的解析顺序为：

1. 显式传入的 `--model-path`；
2. 环境变量 `QWEN_MODEL_PATH`；
3. 回退路径 `AppContext.BaseDirectory\models\Qwen3-0.6b-int8-onnx`。

PowerShell 当前会话设置示例：

```powershell
$env:QWEN_MODEL_PATH = "D:\models\Qwen3-0.6B-int8-onnx"
Remove-Item Env:QWEN_MODEL_PATH   # 清除当前会话变量
```

CLI 会在模型目录中查找 `embedding.<variant>.onnx` 与 `decoder.<variant>.onnx`，并根据目录名里的 `w4a32` / `int8` 线索决定优先尝试的变体：目录名含 `w4a32` 时优先 `w4a32 → int8 → int4`；含 `int8` 时优先 `int8 → w4a32 → int4`；其他名称优先 `int4 → w4a32 → int8`。因此使用 W4A32 或 INT8 目录时请保留可辨识的命名线索。若自定义文件名不符合约定，可在 C# 宿主中通过 `AssistantConfig.EmbeddingModelName` / `DecoderModelName` 修改，且仍需满足图的输入输出与 KV Cache 契约。CLI 也可以通过 `--engine` 选择 `qwen3-onnx-genai`、`llama-onnx-genai` 等已注册引擎，但此时模型目录必须是对应引擎的完整 GenAI 结构。

### Onar.Desktop

桌面端的「模型管理」会自动下载并登记模型。应用按目录中的 `engineId` 直接创建相应引擎，读取文件清单完成校验，而不是让用户手工猜文件名。自定义模型仍必须遵守对应引擎的文件结构与图契约。

## 校验应看什么

1. **文件齐全**：图、tokenizer / config / template、外部 `.onnx.data` 或特殊外部权重全部存在，并保持相对位置。
2. **大小与哈希**：目录或 Release 提供大小 / SHA-256 时逐一核对；只有大小匹配不能证明内容完整，没有哈希时至少检查大小与能否初始化。
3. **图契约**：ONNX session 能否创建、输入输出名称与形状是否满足引擎要求。文件存在不等于兼容。
4. **Tokenizer 与模板**：不同家族 tokenizer 文件不同；Llama、Phi、Gemma、DeepSeek 与 Qwen3.5 的模板不能任意互换。
5. **实际推理**：用短提示词做一次生成并检查停止行为；RAG 场景再验证知识库加载与重排。

## 远程模型目录协议

桌面端启动时尝试访问 `https://manyeyes.github.io/onar/allmodels.json`（本网站的公开文件），最多等待 3 秒，失败则使用内嵌目录。协议是 UTF-8 JSON：

```json
{
  "version": 1,
  "models": [
    {
      "title": "示例模型",
      "name": "example-model",
      "description": "说明",
      "url": "https://modelscope.cn/models/owner/example-model",
      "engineId": "qwen3-onnx-genai",
      "backend": "all",
      "files": [
        {
          "path": "model.onnx",
          "url": "https://.../model.onnx",
          "size": 0,
          "sha256": null
        }
      ]
    }
  ]
}
```

- `version` 为 1，`models` 为非空数组；`name` 唯一，仅含字母、数字、点、下划线和连字符。
- `backend` 为 `all` 或 `gpu`；CPU 构建忽略 `gpu` 条目。
- 每个文件条目包含相对路径 `path` 与 HTTP(S) `url`；`size` 可为 0 / 省略表示未知，`sha256` 可为 `null` 表示未提供。
- 同名冲突保留本地数据；远程目录不会自动覆盖已有记录。管理员可手动同步，目录元数据变更时应同步更新文件地址、大小与校验值。

## 许可证与来源

模型权重受各自仓库与上游模型许可证约束，Onar 的 Apache-2.0 许可不覆盖第三方权重。下载、使用、微调或再分发之前，请核对模型卡、使用条款、训练数据声明与所在地法规。
