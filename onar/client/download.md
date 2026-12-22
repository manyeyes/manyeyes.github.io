# 下载与安装

Onar.Desktop 是 Windows 优先的本地桌面应用。发布节奏与 ManySpeech 客户端类似：**优先提供带向导的 Windows x64 安装包，并按发布情况提供免安装压缩包**；下载入口集中在 GitHub Releases，模型文件则从 ModelScope 获取。

> **当前发布状态（2026-12-18）**\
> 桌面端源码版本为 **0.4.0**。公开仓库目前**尚未发布可下载的 Release 安装包**，因此下方“前往 GitHub Releases”只会打开发布页，而不是一个已存在的文件链接。请以发布页实际列出的版本、文件名、大小与校验值为准；在安装包发布前，可使用本文末尾的[从源码构建](#从源码构建当前可用)方式。

## 选择下载源

<div className="on-download-grid">
  <a className="on-download-card on-download-card--primary" href="https://github.com/onar-ai/onar/releases" target="_blank" rel="noreferrer">
    <span className="on-download-card__tag">主发布通道</span>
    <strong>GitHub Releases</strong>
    <p>安装包（setup.exe）与免安装压缩包（win-x64.zip）发布后的首选来源，同时提供版本说明与可能的校验值。</p>
    <span className="on-download-card__go">打开发布页 <span aria-hidden="true">↗</span></span>
  </a>
  <a className="on-download-card" href="https://github.com/onar-ai/onar" target="_blank" rel="noreferrer">
    <span className="on-download-card__tag">当前可用</span>
    <strong>GitHub 源码仓库</strong>
    <p>直接获取 Onar.Desktop、Onar.Cli 与 Onar.Inference。按下方步骤安装 .NET 9 SDK 后即可从源码运行。</p>
    <span className="on-download-card__go">查看源代码 <span aria-hidden="true">↗</span></span>
  </a>
  <a className="on-download-card" href="/onar/models/">
    <span className="on-download-card__tag">模型不随安装包分发</span>
    <strong>ModelScope 模型目录</strong>
    <p>模型权重体积较大，安装客户端后，在「模型管理」中按需下载。内置条目提供 Git 与逐文件 HTTP 两种获取路径。</p>
    <span className="on-download-card__go">查看模型库 <span aria-hidden="true">→</span></span>
  </a>
</div>

> **关于 ModelScope 镜像**：ManySpeech 客户端习惯同时给出 GitHub 与 ModelScope 下载链接。Onar 的模型文件目前均托管在 ModelScope 的 `manyeyes` 命名空间，模型仓库地址统一为 `https://modelscope.cn/models/manyeyes/{模型名}`；等桌面安装包正式发布后，发布说明可再补充对应镜像直链。在此之前，请勿把模型仓库链接当作客户端安装包链接。

## 系统要求

| 项目        | 建议配置                        | 说明                                                                                 |
| --------- | --------------------------- | ---------------------------------------------------------------------------------- |
| 操作系统      | Windows 10 / 11，x64         | 当前文档以 Windows 应用 Onar.Desktop 为主；Avalonia 源码本身支持其他桌面平台，但需自行验证与发布                   |
| 运行环境      | .NET 9 Desktop Runtime      | 仅在下载**框架依赖**版本时需要；发布页若提供自包含包，则通常无需另装                                               |
| 处理器       | 支持 AVX 的现代 x64 CPU          | CPU 后端可直接运行；实际速度取决于模型、量化格式与线程设置                                                    |
| 显卡（GPU 版） | NVIDIA GPU、兼容驱动、CUDA 13 运行库 | 仓库源码默认 `InferenceBackend=Gpu`、`CudaVersion=13`。若发布包基于默认配置，无 NVIDIA 显卡的电脑应改用 CPU 构建 |
| 内存与显存     | 随模型规模与上下文长度变化               | 0.6B/1.7B 等小模型更适合入门；长上下文、4B/7B 模型与 RAG 同时运行会显著增加占用                                 |
| 磁盘空间      | 为安装目录预留程序空间，并为模型目录预留充足空间    | 模型文件、外部 `.onnx.data` 权重、知识库与备份都会占用磁盘；具体大小以模型仓库与发布页为准                               |
| 可选组件      | Git                         | 模型下载会优先尝试 Git 浅克隆；未安装 Git 时可回退逐文件 HTTP 下载                                          |

> **不要混淆后端**：源码默认构建为 GPU + CUDA 13，而 `InferenceBackend=Cpu` 会改用 CPU 版 ONNX Runtime；CUDA 12 是仍可显式选择的另一条构建线。安装包采用哪种配置，必须查看对应 Release 说明，不能从安装包大小推断。

## 方式一：Windows 安装程序（发布后推荐）

带向导的 `setup.exe` 与 ManySpeech 桌面客户端的安装体验相似：双击、选择位置、完成安装，然后从开始菜单或桌面快捷方式启动。

1. **核对下载来源**：打开 [GitHub Releases](https://github.com/onar-ai/onar/releases)，选择最新稳定版本；确认资产名称包含 `win-x64` 与 `setup`，并对照发布说明中的版本号。若页面提供了 SHA-256，可在 PowerShell 中校验：

   ```powershell
   Get-FileHash .\onar-desktop-0.4.0-win-x64-setup.exe -Algorithm SHA256
   ```

   具体文件名请以发布页为准。将输出与发布页公布的摘要逐位比对，不一致时不要运行安装程序。

2. **运行安装程序**：双击下载的 `setup.exe`，按向导选择安装目录并完成安装。若 Windows 弹出 SmartScreen 或未知发布者提示，请先核对来源、文件名与发布页说明；不要为了绕过提示而关闭安全软件。

3. **启动并保存管理员密码**：安装完成后启动 `Onar.Desktop`。首次初始化且尚无管理员账户时，程序会创建用户名 `admin` 的本地管理员，并**只显示一次**随机生成的一次性密码。请立即把它保存到可信的密码管理器中；后续启动不会再次显示，当前也没有管理员密码重置流程。

4. **安装第一个模型**：进入「模型管理」，选择一个模型点击下载；校验并登记完成后，回到聊天页选择它开始对话。步骤见[快速上手](/onar/client/guide/index.md)。

## 方式二：免安装压缩包（发布后）

免安装版与 ManySpeech 绿色版类似，适合便携部署或希望自行控制目录位置的用户。

1. 从 Releases 下载名称包含 `win-x64` 与 `zip` 的压缩包。
2. 将其解压到任意可写目录，例如 `D:\Apps\Onar.Desktop`，不要直接在压缩包预览窗口中运行。
3. 如果该包是框架依赖版本，先安装 [.NET 9 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)；然后双击目录内的 `Onar.Desktop.exe`。
4. 需要快捷方式时可右键 `Onar.Desktop.exe` 发送到桌面；需要卸载时直接删除程序目录（模型、日志与会话可能位于用户数据目录，删除程序目录不会自动清除这些数据，详见[账户与数据](/onar/client/guide/accounts.md)）。

## 方式三：从源码构建（当前可用）

这是仓库尚未发布安装包时，今天就能运行桌面端的办法。需要先安装 [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) 与 Git。

```powershell
git clone https://github.com/onar-ai/onar.git
cd onar
dotnet restore Onar.sln

# CPU 版：不依赖 NVIDIA 显卡
dotnet run --project Onar.Desktop/Onar.Desktop.csproj -p:InferenceBackend=Cpu

# GPU 版：默认 CUDA 13；也可显式指定 CUDA 12 / 13
dotnet run --project Onar.Desktop/Onar.Desktop.csproj -p:InferenceBackend=Gpu -p:CudaVersion=13
```

如果目标机器没有安装 CUDA 运行库，或首次启动时提示 CUDA / cuDNN 原生库缺失，请改用 CPU 命令验证应用本身是否可运行。GPU 构建成功不等于目标机器的 CUDA 推理已经验证可用。

也可以先生成发布目录，便于重复启动：

```powershell
# 框架依赖的 Windows x64 发布；目标机器需有 .NET 9 Desktop Runtime
dotnet publish Onar.Desktop/Onar.Desktop.csproj -c Release -r win-x64 --self-contained false -p:InferenceBackend=Cpu -o .\publish\onar-desktop-cpu
.\publish\onar-desktop-cpu\Onar.Desktop.exe
```

## 首次启动检查清单

- [ ] 已保存首次启动显示的一次性管理员密码。
- [ ] 已在「模型管理」完成至少一个模型的下载与校验，并在聊天页看到该模型。
- [ ] 若使用 GPU 版，已确认显卡、驱动与 CUDA 版本匹配；若失败，可先用 CPU 版排查。
- [ ] 已确认模型目录所在磁盘空间充足，并了解聊天与知识库数据保存在本机。
- [ ] 需要知识库时，已准备可信的 RAG 插件束与 BGE 模型，详见[知识库与 RAG](/onar/client/guide/knowledge.md)。

## 更新与卸载

- **更新**：发布后，优先退出正在运行的 Onar.Desktop，再安装新版本覆盖；或从 Releases 下载新版免安装包。升级前建议备份本机会话与知识库，升级后先验证模型加载与历史记录。
- **卸载**：安装版可通过 Windows“设置 → 应用”卸载；免安装版删除程序目录即可。模型权重、用户会话和知识库可能位于独立数据目录，是否一并删除请按[账户与数据](/onar/client/guide/accounts.md)中的说明判断。
- **安装包不可用时的替代路径**：通过上面的[从源码构建](#从源码构建当前可用)启动；若需把推理接入脚本，可同时了解 [Onar.Cli](/onar/cli/index.md)。
