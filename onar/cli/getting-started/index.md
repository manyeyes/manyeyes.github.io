# 环境与构建

## 环境要求

| 项目      | 要求                                                  |
| ------- | --------------------------------------------------- |
| SDK     | .NET 9 SDK                                          |
| 平台      | Windows x64、Linux x64 / arm64 或 macOS（RID 与原生依赖需匹配） |
| 模型      | 与所选引擎兼容的本地 ONNX 模型目录，权重不随仓库提供                       |
| GPU（可选） | 使用 GenAI GPU 路线时需兼容的 NVIDIA 驱动、CUDA 运行时与 cuDNN 9    |
| 开发工具    | Git 与 PowerShell / 终端                               |

## 获取源码并构建

```powershell
git clone https://github.com/onar-ai/onar.git
cd onar
dotnet restore Onar.sln
dotnet build Onar.Cli/Onar.Cli.csproj
```

`Onar.Cli` 项目默认 `InferenceBackend=Cpu`，适合没有 NVIDIA 显卡的机器。构建后先验证帮助与版本：

```powershell
dotnet run --project Onar.Cli -- --help
dotnet run --project Onar.Cli -- --version
```

> `dotnet run --project Onar.Cli --` 末尾的两个连字符用于把后续参数交给 Onar.Cli；如果漏掉，`--model-path` 等会被 `dotnet run` 当作自身选项处理。

## 发布成可直接运行的目录

在仓库根目录执行：

```powershell
# 框架依赖的 Windows x64 发布
dotnet publish Onar.Cli/Onar.Cli.csproj -c Release -r win-x64 --self-contained false -o .\publish\onar-cli

.\publish\onar-cli\Onar.Cli.exe --help
```

目标机需要安装 .NET 9 Runtime。如果希望自带运行时，可改成 `--self-contained true`；这不是仓库默认发布方式，需按目标平台验证原生依赖与体积。NativeAOT 也可通过 `-p:PublishAot=true --self-contained true` 显式尝试，但需要对应平台原生工具链与单独验证，不能假定所有依赖都兼容。

当前公开 Releases 尚未提供预构建的 Onar.Cli 安装包，因此源码构建是默认获取方式。

## 选择 CPU 还是 GPU 构建

CLI 默认 CPU；需要 GPU 时可显式指定：

```powershell
dotnet build Onar.Cli/Onar.Cli.csproj -p:InferenceBackend=Gpu -p:CudaVersion=13
```

- 推理核心在 CPU 编译下引用 ONNX Runtime 1.31.1 与 GenAI 0.19.0；CUDA 13 编译下引用 ORT GPU 1.31.1 与 GenAI CUDA 0.19.0；CUDA 12 编译下引用 ORT GPU 1.26.0 与 GenAI CUDA 0.14.1。
- Qwen3.5 MTP 模型需要 GenAI 0.19；**CUDA 12 的 CLI 构建不能直接加载 Qwen3.5**，请使用 CUDA 13 或 CPU 构建。
- 在 CLI 中，GPU 构建下 `UseCuda` 会为 `*-onnx-genai` 引擎启用；默认的 `qwen3-onnx` 是拆图引擎，主要按 CPU 路径使用。想在 CLI 用 GPU 运行其他模型，请选对应的 GenAI 模型与 `--engine`，并实际验证。
- GPU 构建成功不代表目标机可推理；原生依赖与驱动必须匹配目标机。发布时可以用 `-p:InferenceBackend=Gpu` 配合 `Onar.Publish.targets` 的自备 CUDA / cuDNN 参数复制原生库，配置方法见仓库使用指南。

## 准备模型目录

CLI **不会下载模型**。你可以：

1. 先在 Onar.Desktop 的「模型管理」下载模型，再将其安装目录作为 `--model-path`；
2. 从 ModelScope 手动下载模型仓库文件，保持外部数据文件相对位置；
3. 用 `QWEN_MODEL_PATH` 指定默认模型目录，避免每次输入路径。

示例模型：

- [Qwen3-0.6B-int8-onnx](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int8-onnx)（拆分式 ONNX，适合快速验证）
- [Qwen3-1.7B-int8-onnx](https://modelscope.cn/models/manyeyes/Qwen3-1.7B-int8-onnx)
- [Qwen3-0.6B-int4-cpu-genai](https://modelscope.cn/models/manyeyes/Qwen3-0.6B-int4-cpu-genai)（CPU GenAI，需 `--engine qwen3-onnx-genai`）

### CLI 如何找拆分模型文件

在 `qwen3-onnx` 路线上，CLI 会在 `--model-path` 中查找 `embedding.<variant>.onnx` 与 `decoder.<variant>.onnx`。选择顺序会根据**模型目录名**中的线索变化：

- 目录名含 `w4a32`：优先 `w4a32`，再试 `int8`、`int4`；
- 目录名含 `int8`：优先 `int8`，再试 `w4a32`、`int4`；
- 其他目录名：优先 `int4`，再试 `w4a32`、`int8`。

因此，使用 W4A32 模型的显式目录名时请保留 `w4a32` 这一线索，不要把目录改得无法辨别量化类型。默认回退目录为程序基目录下的 `models\Qwen3-0.6b-int8-onnx`。若文件名不符合这些约定，可在 C# 宿主中通过 `AssistantConfig.EmbeddingModelName` / `DecoderModelName` 显式指定，仍须满足图输入输出与 KV Cache 契约。

## 构建检查清单

- [ ] `dotnet run --project Onar.Cli -- --help` 和 `--version` 正常输出。
- [ ] 模型目录包含完整 tokenizer / config / 外部权重，或 GenAI 所需模板与配置。
- [ ] CPU 版本先用小模型跑通，再测试 GPU 与较大模型。
- [ ] 确认回答走 stdout、日志走 stderr，适合你的脚本读取。

下一步：[第一次问答](/onar/cli/getting-started/quickstart.md)。
