Title: 在 Windows 上用 HubProxy 软件源搜索、安装和升级软件
Date: 2026-12-05 08:32
Slug: winget-hubproxy-guide
Category: 技术
Tags: Windows, WinGet, HubProxy
Summary: 每台电脑注册一次 HubProxy 软件源，用 jq 练习搜索、下载和安装，再查看这台电脑有哪些软件可以升级。

假设家里的 Windows 电脑装了 jq，另一台只装了 PuTTY。两台都可以用同一个软件目录，到了升级这一步，WinGet 会分别查看每台电脑装了什么。下面用 jq 走一遍，从添加软件源一直到检查更新。

## 每台电脑只添加一次

先打开 PowerShell，确认系统能找到 WinGet。

```powershell
winget --version
```

如果提示找不到 `winget`，先在 Microsoft Store 安装或更新「应用安装程序」（App Installer），然后重新打开终端。能看到版本号后，以管理员身份打开 PowerShell，运行下面这一行。遇到源协议提示时，阅读后按提示确认。

```powershell
winget source add --name hubproxy --arg https://github.ywyz.tech/winget --type Microsoft.Rest
```

用下面的命令检查注册结果。如果提示同名源已存在，也先查这一步。地址应为 `https://github.ywyz.tech/winget`，类型应为 `Microsoft.Rest`。核对无误就可以继续。如果同名条目指向别的地址，保留现有条目，把上面添加命令的 `--name hubproxy` 改成 `--name hubproxy-cn`，并将下文命令中的源名一并替换。以后搜索和下载时用普通 PowerShell 即可。

```powershell
winget source list --name hubproxy
```

## 从名称找到准确的包

假设要找处理 JSON 的命令行工具 jq，先按名字搜。

```powershell
winget search --source hubproxy jq
```

结果可能有多行。找到 **Id** 为 `jqlang.jq` 的那一行，把这个 ID 用在后续命令里。`-e` 表示精确匹配，`--source hubproxy` 表示只查询刚添加的源。下面第一行查看当前版本和安装器，第二行列出目录收录的历史版本。

```powershell
winget show --id jqlang.jq -e --source hubproxy
winget show --id jqlang.jq -e --source hubproxy --versions
```

## 只下载安装包，或者直接安装

如果想把文件留到稍后使用，可以让 WinGet 下载到指定目录。下面的命令会新建一个临时目录，下载完成后列出文件所在的位置。WinGet 可能会给安装包重新命名。

```powershell
$dir = Join-Path $env:TEMP ("hubproxy-jq-" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $dir | Out-Null
winget download --id jqlang.jq -e --source hubproxy --download-directory "$dir"
if ($LASTEXITCODE -eq 0) { Get-ChildItem -LiteralPath $dir -Recurse -File | Select-Object FullName }
```

如果目的是在当前电脑上使用 jq，可以直接安装，前面的下载步骤可以跳过。

```powershell
winget install --id jqlang.jq -e --source hubproxy
```

等 WinGet 提示安装成功后，关闭当前终端，重新打开 PowerShell，让新的会话读到更新后的命令路径。再运行下面一行，看到版本号就可以使用 jq 了。

```powershell
jq --version
```

## 先看这台电脑有哪些更新

先只列清单，看看 WinGet 从这个源找到了哪些可升级的软件。

```powershell
winget upgrade --source hubproxy
```

如果只打算更新 jq，用它的包 ID 单独更新。

```powershell
winget upgrade --id jqlang.jq -e --source hubproxy
```

确认清单里的软件都可以更新时，再运行下面这行。它会实际执行升级，个别安装器可能请求管理员授权。另一台电脑可以运行同样的命令，清单取决于那台电脑的安装记录和可匹配的版本。

```powershell
winget upgrade --all --source hubproxy
```

## 怎么看安装包走哪条线路

HubProxy 同步微软的 WinGet 社区清单。你搜索时查询的是这份目录，安装包在执行下载或安装时才获取。要判断某个安装器走哪条线路，看 `winget show` 输出中的 **Installer URL（安装程序 URL）**。下面固定版本和架构，方便复现。

```powershell
winget show --id jqlang.jq -e --version 1.8.2 --architecture x64 --source hubproxy
winget show --id PuTTY.PuTTY -e --version 0.83.0.0 --architecture x64 --source hubproxy
```

| 安装器 | 公网实测的下载地址 |
| --- | --- |
| jq 1.8.2 x64 | 以 `https://github.ywyz.tech/https://github.com/` 开头，经 HubProxy 获取 GitHub Release 文件。 |
| PuTTY 0.83 x64 | 以 `https://the.earth.li/` 开头，由客户端直连 PuTTY 官方下载站。 |

同一个软件的不同版本或架构也可能使用不同地址。服务只给规则允许、能原样传输的安装器加代理前缀，保留清单里的官方 SHA256，WinGet 会在下载时校验。Microsoft Store 应用使用单独的 `msstore` 源；安装器启动后自行下载的组件使用安装器自己的网络设置。[查看这两个安装器的 Windows 公网验收记录](https://github.com/ywyz/hubproxy/actions/runs/47447808402)

## 站点管理员如何选择要加速的安装包

每台电脑注册软件源后，就能使用站点已经配置好的下载线路。只有要为某个安装包开通加速时，才需要站点管理员操作。[打开 WinGet 安装器管理页](https://github.ywyz.tech/admin/winget)

登录管理员账户，搜索包 ID，再从“版本”菜单选择要处理的版本。每个复选框对应一个下载文件，旁边列有语言、架构、原始 URL 和官方 SHA256。下面是两个例子。

| 搜索的包 ID | 版本 | 勾选的文件 |
| --- | --- | --- |
| `ScooterSoftware.BeyondCompare.5` | `5.2.8.33052` | 只选 `zh-CN` 的 `BCompare-zh-5.2.8.33052.exe`，英文安装包保持未选。 |
| `GPSoftware.DirectoryOpus` | `13.24` | 选择来自 `cdn.gpsoft.com.au` 的 `DOpusInstall-13.24.exe`。 |

核对后点“保存选择”。在“已保存的选择”中可以重新打开该版本，取消某个文件后保存，或点“撤销”清除该版本的全部手动选择。共用同一 URL 和 SHA256 的语言或架构会一起生效。如果新版换了地址或哈希，需要为新文件再选一次。

**下载超过 2 GiB 的文件。** 本站默认的匿名下载门槛是 2 GiB。在本机 Chrome 或 Edge 登录后，把允许的 HubProxy 下载链接放进同一个浏览器配置文件的新标签页，就可以下载大文件。管理员已经登录管理页时可直接打开下载链接；普通下载账户也可以在账户页登录。PowerShell 里的 `winget` 不共享浏览器的登录 Cookie。[打开账户页](https://github.ywyz.tech/login)

如果要在 PowerShell 手动下载大文件，可以让 `curl.exe` 单独验证身份。下面会把 Whisper 模型保存为当前目录下的 `model.safetensors`。只在确实要下载这个模型时运行。输入自己的本站用户名，等 curl 提示后再输入密码。不要把密码或 Cookie 写入命令或分享给别人。

```powershell
$account = Read-Host '本站用户名'
curl.exe --fail --user "$account" --output model.safetensors 'https://github.ywyz.tech/https://huggingface.co/openai/whisper-large-v3/resolve/main/model.safetensors'
```

## 遇到问题时从哪里查

- **能搜到软件，升级列表里却没有它。** 先用 `winget list --id jqlang.jq -e` 查看本机识别出的版本，再用上面的 `show --versions` 核对目录。如果已经是最新版，就没有更新可列。手动解压的软件也可能缺少 WinGet 匹配所需的安装记录。
- **源已添加，搜索却返回 503。** 在 PowerShell 运行 `Invoke-RestMethod https://github.ywyz.tech/winget/status | Format-List`。首次同步时可看 `syncing` 和 `importedVersions`。等到 `commit` 有值、`packages` 和 `versions` 都大于零，再试搜索。
- **想在这台电脑上移除源。** 在管理员 PowerShell 运行 `winget source remove --name hubproxy`。这会取消源注册，已经安装的软件会保留。

[微软 WinGet 源管理文档](https://learn.microsoft.com/zh-cn/windows/package-manager/winget/source) · [HubProxy 项目](https://github.com/ywyz/hubproxy)
