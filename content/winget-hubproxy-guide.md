Title: 在 Windows 上用 HubProxy 软件源搜索、安装和升级软件
Date: 2026-12-05 08:32
Slug: winget-hubproxy-guide
Category: 技术
Tags: Windows, WinGet, HubProxy
Summary: 在 Windows 上注册 HubProxy 软件源、安装和升级软件，管理安装器白名单，并用 curl 或 wget 下载普通文件、认证下载大文件和断点续传。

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

在网页上登录本站管理员账户，在“查询软件”里输入软件名（如 `Beyond Compare`）或下表的包 ID，然后点“搜索”。点击匹配的软件，从“版本”菜单选定版本，再勾选需要加速的安装文件。每个复选框旁边列有语言、架构、原始 URL 和官方 SHA256。

| 搜索的包 ID | 版本 | 勾选的文件 |
| --- | --- | --- |
| `ScooterSoftware.BeyondCompare.5` | `5.2.8.33052` | 只选 `zh-CN` 的 `BCompare-zh-5.2.8.33052.exe`，英文安装包保持未选。 |
| `GPSoftware.DirectoryOpus` | `13.24` | 选择来自 `cdn.gpsoft.com.au` 的 `DOpusInstall-13.24.exe`。 |

核对后点“保存选择”，设置立即生效。WinGet 下次请求该版本的安装清单时，选中的文件就会使用 HubProxy 下载地址。选择保存在服务端，重启 HubProxy 后仍会保留。共用同一 URL 和 SHA256 的语言或架构会一起生效。如果新版换了地址或哈希，需要为新文件再选一次。

要停用某个文件的手动加速，在“已保存的选择”中打开对应版本，取消勾选后再次保存。也可以点该版本旁的“撤销”，一次清除这一版本的全部手动选择。如果其他已保存的版本也选了同一文件，或原有规则已允许该地址，这个文件仍可能走代理。

## 用 curl 或 wget 把普通文件保存到本地

只想拿到安装文件时，也可以把 `winget show` 里看到的 HubProxy 下载链接交给命令行工具。用 jq 1.8.2 的 Windows x64 文件试一次。这个公开文件无需登录，两种方法任选一种。

**Windows PowerShell。** 下面用 `curl.exe` 把文件保存到当前 Windows 用户主目录的 `Downloads\HubProxy\jq-1.8.2\jq-windows-amd64.exe`。

```powershell
$dir = Join-Path $env:USERPROFILE 'Downloads\HubProxy\jq-1.8.2'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$url = 'https://github.ywyz.tech/https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-windows-amd64.exe'
curl.exe --fail --continue-at - --output (Join-Path $dir 'jq-windows-amd64.exe') "$url"
```

**WSL Ubuntu。** 如果已安装 WSL 和 Ubuntu，先在 PowerShell 运行 `wsl -d Ubuntu` 进入 Ubuntu 终端，再粘贴下面的 Bash 命令。GNU `wget` 会把同一份 Windows 文件保存到 Ubuntu 用户主目录的 `~/Downloads/HubProxy/jq-1.8.2/jq-windows-amd64.exe`。

```bash
dir="$HOME/Downloads/HubProxy/jq-1.8.2"
mkdir -p "$dir"
url='https://github.ywyz.tech/https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-windows-amd64.exe'
wget -c -P "$dir" "$url"
```

下载后，在同一 Ubuntu 终端运行 `explorer.exe "$(wslpath -w "$dir")"`，即可从 Windows 文件资源管理器打开这个目录。

## 下载超过 2 GiB 的文件并断点续传

本站默认的匿名下载门槛是 2 GiB。如果用本机 Chrome 或 Edge，先登录本站，再在同一浏览器配置文件的新标签页打开允许的 HubProxy 下载链接。已登录管理页的管理员可以直接打开链接，普通下载账户也可以登录。`winget`、`curl.exe` 和 WSL 里的 `wget` 都不共享浏览器的登录 Cookie。[打开账户页](https://github.ywyz.tech/login)

下面以 `openai/whisper-large-v3` 的 `model.safetensors` 为例。文件约 2.88 GiB，链接固定到一个模型提交，确保续传时仍是同一版本。任选一种方法。命令只需要用户名，密码等工具提示时再输入。

**Windows PowerShell。** 输入本站管理员用户名，等 `curl.exe` 提示后再输入密码并回车。密码输入时不会显示。文件保存到 Windows 用户主目录的 `Downloads\HubProxy\whisper-large-v3-06f233fe\model.safetensors`。

```powershell
$dir = Join-Path $env:USERPROFILE 'Downloads\HubProxy\whisper-large-v3-06f233fe'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$url = 'https://github.ywyz.tech/https://huggingface.co/openai/whisper-large-v3/resolve/06f233fe06e710322aca913c1bc4249a0d71fce1/model.safetensors'
$account = Read-Host '本站管理员用户名'
curl.exe --fail --user "$account" --continue-at - --output (Join-Path $dir 'model.safetensors') "$url"
```

**WSL Ubuntu。** 在 Ubuntu 终端输入本站管理员用户名。GNU `wget` 的 `--ask-password` 会另行提示密码，输入时也不会显示。文件保存到 Ubuntu 用户主目录的 `~/Downloads/HubProxy/whisper-large-v3-06f233fe/model.safetensors`。

```bash
dir="$HOME/Downloads/HubProxy/whisper-large-v3-06f233fe"
mkdir -p "$dir"
url='https://github.ywyz.tech/https://huggingface.co/openai/whisper-large-v3/resolve/06f233fe06e710322aca913c1bc4249a0d71fce1/model.safetensors'
read -r -p '本站管理员用户名: ' account
wget -c -P "$dir" --user="$account" --ask-password "$url"
```

下载中按 **Ctrl+C** 会留下已写入的部分文件。要接着下载，在同一终端重新运行下载命令即可。如果已关闭终端，重新运行整段命令，保持版本、目录和文件名相同。大文件下载会再次提示输入密码。

`curl.exe --continue-at -` 和 `wget -c` 会按本地文件长度请求剩余字节。本文两个示例地址都支持字节范围请求（HTTP Range）。换用其他链接时，要确认远端仍是同一文件。如果服务器不支持续传，curl 会报错，Wget 可能从头覆盖已有文件。想保留已下载的部分，可先将它移到别处，再重新下载。[curl 续传选项](https://curl.se/docs/manpage.html#-C) · [GNU Wget 下载选项](https://www.gnu.org/software/wget/manual/wget.html#Download-Options)

## 遇到问题时从哪里查

- **能搜到软件，升级列表里却没有它。** 先用 `winget list --id jqlang.jq -e` 查看本机识别出的版本，再用上面的 `show --versions` 核对目录。如果已经是最新版，就没有更新可列。手动解压的软件也可能缺少 WinGet 匹配所需的安装记录。
- **源已添加，搜索却返回 503。** 在 PowerShell 运行 `Invoke-RestMethod https://github.ywyz.tech/winget/status | Format-List`。首次同步时可看 `syncing` 和 `importedVersions`。等到 `commit` 有值、`packages` 和 `versions` 都大于零，再试搜索。
- **想在这台电脑上移除源。** 在管理员 PowerShell 运行 `winget source remove --name hubproxy`。这会取消源注册，已经安装的软件会保留。

[微软 WinGet 源管理文档](https://learn.microsoft.com/zh-cn/windows/package-manager/winget/source) · [HubProxy 项目](https://github.com/ywyz/hubproxy)
