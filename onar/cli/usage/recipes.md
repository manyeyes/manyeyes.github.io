# 命令实例与脚本配方

以下示例默认已经完成[环境与构建](/onar/cli/getting-started/index.md)并取得可执行文件：

```powershell
dotnet publish Onar.Cli/Onar.Cli.csproj -c Release -r win-x64 --self-contained false -o .\publish\onar-cli
$cli = (Resolve-Path .\publish\onar-cli\Onar.Cli.exe).Path
```

直接调用发布产物比在循环中反复 `dotnet run` 更快。**但每次启动 Onar.Cli.exe 仍会重新加载模型**；耗时任务请把加载时间算入预算。

## 配方 1：最短的一次性问答

```powershell
& $cli "用一句话解释本地推理" --model-path "D:\models\Qwen3-0.6B-int8-onnx" --scene fast_qa --no-stream
if ($LASTEXITCODE -ne 0) { Write-Error "Onar.Cli 失败：$LASTEXITCODE" }
```

输出回答到控制台，启动与运行日志在 stderr。`--no-stream` 适合把 stdout 捕获成变量或写入文件。

## 配方 2：固定默认模型，批量调用

```powershell
$env:QWEN_MODEL_PATH = "D:\models\Qwen3-0.6B-int8-onnx"
& $cli "计算 12 * 13" --scene deep --max-new-tokens 384 --thinking-budget 128 --hide-thinking
& $cli "把这句话原文复述：证据先于结论" --scene precise --no-stream
```

每次都是新的进程，第二次调用不保留第一次的对话或 KV Cache。`QWEN_MODEL_PATH` 只影响当前 PowerShell 会话。

## 配方 3：记录可排查的日志

```powershell
New-Item -ItemType Directory -Force -Path .\logs | Out-Null

& $cli "分析本地 ONNX 推理的优缺点" `
  --model-path "D:\models\Qwen3-1.7B-int8-onnx" `
  --scene deep `
  --thinking-budget 256 `
  --max-new-tokens 768 `
  --log-level debug `
  --log-file ".\logs\onar-cli.jsonl" `
  --no-stream 2> .\logs\onar-cli.stderr.log

if ($LASTEXITCODE -ne 0) {
  Get-Content .\logs\onar-cli.stderr.log -Tail 30
}
```

`--log-file` 是 JSON Lines，stderr 捕获的是同一运行的文本日志与错误。提交问题前请脱敏模型路径与异常堆栈。

## 配方 4：只保存 stdout 回答到文件

```powershell
$model = "D:\models\Qwen3-0.6B-int8-onnx"
$answer = & $cli "为“端侧模型”写一句 30 字以内的定义" `
  --model-path $model `
  --scene fast_qa `
  --no-stream 2>> .\logs\onar-cli.errors.log

if ($LASTEXITCODE -eq 0) {
  $answer | Set-Content -Path .\answer.txt -Encoding utf8
} else {
  Write-Warning "推理未成功，退出码：$LASTEXITCODE"
}
```

不要把 stderr 合并进 `$answer`（例如 `2>&1`），否则日志可能混入回答文本。

## 配方 5：从文本文件逐条批处理

准备 `questions.txt`，每行一个问题，`#` 开头或空行跳过。下面的脚本自行把结果组装为 JSONL；**Onar.Cli 自身并不输出 JSON**。

```powershell
$cli   = (Resolve-Path .\publish\onar-cli\Onar.Cli.exe).Path
$model = "D:\models\Qwen3-0.6B-int8-onnx"
$outDir = Join-Path (Get-Location) "out"
New-Item -ItemType Directory -Force -Path $outDir | Out-Null

$questions = Get-Content -Encoding UTF8 .\questions.txt |
  Where-Object { $_.Trim() -and -not $_.TrimStart().StartsWith('#') }

foreach ($q in $questions) {
  $answer = & $cli $q --model-path $model --scene fast_qa --no-stream --log-level error 2>> .\out\errors.log
  $code = $LASTEXITCODE
  $row = if ($code -eq 0) {
    [pscustomobject]@{ question = $q; answer = ($answer -join "`n"); exitCode = $code }
  } else {
    [pscustomobject]@{ question = $q; answer = $null; exitCode = $code }
  }
  $row | ConvertTo-Json -Compress | Add-Content -Encoding utf8 .\out\answers.jsonl
}
```

> **成本提醒**：每个问题都是一次完整进程启动与模型加载，耗时和内存峰值会重复发生。若只是固定模型、固定场景，优先考虑写一个复用 `ChatAssistant` 的 C# 小工具（见[在 C# 中集成](/onar/cli/reference/integration.md)），避免把 CLI 当成常驻服务。

## 配方 6：与 CLI 退出码配合的发布前冒烟测试

```powershell
& $cli --version
if ($LASTEXITCODE -ne 0) { throw "CLI 无法启动" }

& $cli --help | Out-Null
if ($LASTEXITCODE -ne 0) { throw "帮助命令失败" }

# 真实模型可用时，再执行最小推理并检查退出码
& $cli "1 + 1 等于几？" --model-path $env:QWEN_MODEL_PATH --scene fast_qa --no-stream
if ($LASTEXITCODE -ne 0) { throw "模型推理失败，退出码 $LASTEXITCODE" }
```

退出码 0 表示成功；1 通常是参数解析 / 模型文件缺失 / 推理运行错误；2 表示生成配置无效、未知场景或引擎选择失败。脚本不要只根据输出是否为空判断成功，应同时检查 `$LASTEXITCODE`。

## 配方 7：发布 CLI 的 GPU GenAI 路线

```powershell
dotnet publish Onar.Cli/Onar.Cli.csproj -c Release -r win-x64 `
  -p:InferenceBackend=Gpu -p:CudaVersion=13 --self-contained false -o .\publish\onar-cli-gpu

.\publish\onar-cli-gpu\Onar.Cli.exe "简要介绍 Qwen3" `
  --engine qwen3-onnx-genai `
  --model-path "D:\models\Qwen3-0.6B-int4-cuda-genai" `
  --scene chitchat --no-stream
```

这条路线要求兼容的 NVIDIA 显卡、驱动、CUDA 13 运行库和完整 GenAI 外部权重；若失败，先改用 CPU 构建与 CPU GenAI 模型验证 CLI 本身。CUDA 12 构建不支持需要 GenAI 0.19 的 Qwen3.5 MTP 模型。

## 接下来

- [参数完整参考](/onar/cli/reference/parameters.md)
- [在 C# 中复用推理内核](/onar/cli/reference/integration.md)
- [从源码构建桌面客户端](/onar/client/download.md)
