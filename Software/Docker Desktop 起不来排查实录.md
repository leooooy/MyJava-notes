# Docker Desktop 起不来排查实录：WSL 分发卡在 Uninstalling

> 一次真实的 Windows 开发环境故障排查（2026-10-30）。
> 现象是 Docker Desktop 一启动就弹 **Unexpected WSL error**，报 `wsl --terminate docker-desktop` 失败；照弹窗建议执行 `wsl --shutdown` 也没用。最后定位到 **`docker-desktop` 这个 WSL 分发卡在 `Uninstalling` 状态**（注册表 `State=4`），起因是早上点了 Docker 自己的「Recover WSL distro」，卸载做到一半停住了。把注册表 `State` 改回 `1` 就好，**77 个镜像、46 个容器一个没丢**。
>
> 本篇覆盖：现象 → `wsl -l -v` 看状态 → 注册表里找分发 → 确认数据盘在哪、哪些能删 → 修复（命令行 / regedit 图形界面两种）→ 翻 Docker 日志还原完整时间线 → 原理 → 复盘。所有命令都能直接复制。

---

## 一、现象

启动 Docker Desktop，右侧显示 **Docker Engine stopped**，同时弹窗：

```
Docker Desktop - Unexpected WSL error
An unexpected error occurred while executing a WSL command.

Either shut down WSL down with `wsl --shutdown`, and/or reboot your machine. ...

deploying WSL2 distributions
terminating WSL distro "docker-desktop": running WSL command
wsl.exe C:\windows\System32\wsl.exe --terminate docker-desktop ...
```

弹窗里的错误文本被截断了，完整内容要去日志里看（见 3.1）：

```
wsl.exe --terminate docker-desktop: 不存在具有所提供名称的分发。
错误代码: Wsl/Service/WSL_E_DISTRO_NOT_FOUND
```

**第一个结论**：Docker Desktop 本身没坏，坏在它启动时要调用的 WSL 那一步。

---

## 二、排查过程

### 2.1 第一刀：看 WSL 分发状态

```bash
# Git Bash 里 wsl.exe 输出是 UTF-16，要转码才能读
wsl.exe -l -v | iconv -f UTF-16LE -t UTF-8
wsl.exe --version | iconv -f UTF-16LE -t UTF-8
```

```
  NAME              STATE           VERSION
* CentOS7           Stopped         2
  docker-desktop    Uninstalling    2
```

⚠️ **`docker-desktop` 显示为 `Uninstalling`**。正常应该是 `Stopped` 或 `Running`。

这里有个矛盾值得记住：`wsl -l -v` **列得出**这个分发，但 `wsl --terminate docker-desktop` 却说 **`WSL_E_DISTRO_NOT_FOUND`（找不到）**。WSL 对「卸载中」的分发是这样处理的：列表照样显示，按名字操作时当它不存在。

先试弹窗建议的 `wsl --shutdown`，**状态不变，仍是 `Uninstalling`**。说明这不是 WSL 虚拟机运行时卡住了，而是**持久化下来的状态**。重启电脑大概率也没用。

### 2.2 第二刀：去注册表找这个分发

WSL 每个分发的注册信息存在当前用户的注册表里：

```powershell
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Lxss" /s
```

```
HKEY_CURRENT_USER\...\Lxss\{4e946535-6a0d-4e96-aa6d-cd64a06473db}
    State             REG_DWORD    0x1
    DistributionName  REG_SZ       CentOS7
    BasePath          REG_SZ       D:\vm
HKEY_CURRENT_USER\...\Lxss\{8441f4f5-9d6d-41d4-908e-fb7e2f84632c}
    State             REG_DWORD    0x4          ← 卡住的就是它
    DistributionName  REG_SZ       docker-desktop
    BasePath          REG_SZ       \\?\D:\vm\docker\DockerDesktopWSL\DockerDesktopWSL\main
    VhdFileName       REG_SZ       ext4.vhdx
```

| 子项字段 | 含义 |
| --- | --- |
| `{GUID}` | 每个分发一个子项，GUID 是分发 ID |
| `DistributionName` | `wsl -l` 里看到的名字 |
| `BasePath` + `VhdFileName` | 这个分发的虚拟磁盘文件在哪 |
| `State` | 本次实际看到的两个值：**`1` = 正常（已安装）**，**`4` = Uninstalling** |

> 💡 `State` 只记录了这次亲眼看到的两个值。其他取值微软没有文档，别凭猜测去改。

### 2.3 第三刀：动手前先确认数据在哪、哪些能丢

修复有两条路：一条是改回 `State`，另一条是 `wsl --unregister docker-desktop` 让 Docker 重建这个分发。后者会**删掉这个分发的虚拟磁盘**，所以动手前先确认数据在哪。

Docker 的 WSL 磁盘可能被挪到了别的地方。先看设置里有没有自定义目录，再去对应目录里找：

```bash
grep -i CustomWslDistroDir "$APPDATA/Docker/settings-store.json"
#   "CustomWslDistroDir": "D:\\vm\\docker\\DockerDesktopWSL\\DockerDesktopWSL",
find /d/vm/docker -name '*.vhdx' -exec ls -la {} \;
```

| 文件 | 大小 | 是什么 | 能不能丢 |
| --- | --- | --- | --- |
| `...\main\ext4.vhdx` | 153 MB | `docker-desktop` 分发的系统盘（Docker 引擎自身的运行环境） | **能**，Docker 启动时会从安装包重建 |
| `...\disk\docker_data.vhdx` | **53 GB** | 镜像、容器、卷、构建缓存 | **不能**，丢了就要全部重新拉取和构建 |

关键点：

- **数据盘不属于任何 WSL 分发**，`wsl --unregister docker-desktop` 只删 `main\ext4.vhdx`，碰不到 `disk\docker_data.vhdx`。这是 Docker Desktop 4.30 以后的布局。
- 老版本 Docker Desktop 有两个分发：`docker-desktop` 和 `docker-desktop-data`，镜像存在后者里。**那种布局下对 `docker-desktop-data` 执行 unregister 会把镜像全删掉**。动手前先用 `wsl -l -v` 确认自己是哪种布局。
- `main\ext4.vhdx` **还在**（最后修改时间是前一天），说明卸载只改了状态，还没来得及删盘。这是「改回 State 就能用」的前提。

---

## 三、修复

先确认 Docker Desktop 已经完全退出（弹窗里点 Quit），否则它会继续折腾这个分发：

```bash
tasklist.exe | grep -aiE 'docker'      # 应该没有输出
```

### 3.1 做法一：命令行改注册表（本次实际用的）

PowerShell / cmd：

```powershell
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Lxss\{8441f4f5-9d6d-41d4-908e-fb7e2f84632c}" /v State /t REG_DWORD /d 1 /f
wsl --shutdown
wsl -l -v          # docker-desktop 应变回 Stopped
```

Git Bash 里开关要写**双斜杠**（单斜杠开头的参数会被当成路径转换掉）：

```bash
reg.exe add 'HKCU\Software\Microsoft\Windows\CurrentVersion\Lxss\{8441f4f5-9d6d-41d4-908e-fb7e2f84632c}' //v State //t REG_DWORD //d 1 //f
```

| 参数 | 含义 |
| --- | --- |
| `/v State` | 要改的值名 |
| `/t REG_DWORD` | 值类型，32 位整数 |
| `/d 1` | 写入的数据：`1` 表示正常 |
| `/f` | 直接覆盖，不弹确认 |

**GUID 每台机器都不一样**，要用 2.2 的 `reg query` 按 `DistributionName` 查出自己的。撤销就把 `/d 1` 换成 `/d 4` 再执行一次。

### 3.2 做法二：regedit 图形界面

1. `Win + R` → `regedit` → 回车
2. 地址栏粘贴 `计算机\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Lxss`，回车
3. 逐个点开 `{GUID}` 子项，找到右侧 `DistributionName` = `docker-desktop` 的那个
4. **先备份**：在这个 `{GUID}` 子项上右键 → 导出，存成 `.reg` 文件。改坏了就双击它恢复
5. 双击 `State`，把数值数据改成 `1`（十六进制、十进制都一样）→ 确定
6. PowerShell 里执行 `wsl --shutdown`

图形界面里没有别的入口能改这个状态：「WSL Settings」应用只管内存、网络这类全局配置；Docker Desktop 的 **Troubleshoot → Clean / Purge data** 会**连 53GB 数据盘一起清空**，这个场景用不上。

### 3.3 验证

先把 Docker 启动时要做的两步手动走一遍：

```bash
wsl.exe -d docker-desktop -e uname -a; echo "run exit=$?"     # 能起来
wsl.exe --terminate docker-desktop; echo "terminate exit=$?"  # 就是弹窗里失败的那条，现在应该成功
```

再打开 Docker Desktop，确认引擎正常、数据还在：

```bash
docker version --format '{{.Server.Version}} {{.Server.Os}}'
docker info --format 'images={{.Images}} containers={{.Containers}}'
# 28.0.1 linux
# images=77 containers=46
```

### 3.4 备选：改 State 没用时

如果改完后 Docker 一启动又把它弄回 `Uninstalling`，或者 `main\ext4.vhdx` 已经被删了（改回状态也是个空壳），就让 Docker 重建这个分发：

```powershell
wsl --unregister docker-desktop     # 只删 main\ext4.vhdx；先按 2.3 确认数据盘不在这个分发里
```

---

## 四、还原时间线：它为什么会卡在 Uninstalling

日志位置：`%LOCALAPPDATA%\Docker\log\host\`。主要看 `com.docker.backend.exe.log*`（后端）和 `monitor.log*`。日志时间是 UTC，下面换算成北京时间。

```bash
cd "$LOCALAPPDATA/Docker/log/host"
grep -naE 'recovery|unregister|attempting recovery|\]\[E\]' com.docker.backend.exe.log*
grep -naE 'terminating WSL distro' monitor.log*
```

| 时间 | 事件 | 日志原文（节选） |
| --- | --- | --- |
| 07:01 | **最初的故障**：引擎启动时读 `docker-desktop` 分发里的文件，`\\wsl$` 共享连接断了 | `open \\wsl$\docker-desktop\etc\wsl_bootstrap_version: The specified network name is no longer available.` |
| 09:11 | 弹出报错，**在弹窗里点了「Recover WSL distro」**，Docker 开始注销这个分发 | `user selected recovery action: Recover WSL distro` → `recovery: unregistering distro docker-desktop` |
| 09:11 之后 | 卸载没做完：日志里没有完成记录，注册表停在 `State=4`，磁盘文件也没删 | — |
| 09:29 | 重新打开 Docker，先 terminate 这个分发，WSL 说找不到 → 就是截图里的弹窗 | `--terminate docker-desktop: 不存在具有所提供名称的分发。WSL_E_DISTRO_NOT_FOUND` |
| 09:31 | 改回 `State=1` 后启动，WSL 虚拟机起来，挂上三块 ext4 盘 | `EXT4-fs (sdc): recovery complete` 等 |

所以这次其实是**两个故障叠在一起**：

1. **07:01 的 `\\wsl$` 断连**：真正的起因。为什么断开**没有查清**，日志里只有这一句。可能是 WSL 虚拟机当时被关掉或崩了。
2. **09:11 的自动恢复半途卡住**：Docker 的「Recover」逻辑是先 unregister、再重新部署。卸载卡在中间后，状态被持久化下来，之后每次启动都过不去。卸载为什么停在半路，日志里**也没有记录**。

> 💡 **弹窗里的「Recover / Reset」按钮不是无害操作**。它在后台执行的是 `wsl --unregister`，如果中途失败，状态比点之前还糟。下次再遇到，先手动执行 `wsl -l -v` 看状态、翻日志，再决定要不要点。

---

## 五、原理：Docker Desktop 在 WSL 2 上长什么样

```
Windows
 ├─ Docker Desktop（GUI + com.docker.backend.exe）
 │    └─ 启动时：terminate 旧实例 → 部署/校验 docker-desktop 分发 → 启动引擎
 └─ WSL 2 轻量虚拟机（所有分发共享一个内核）
      ├─ 分发 CentOS7          → D:\vm\ext4.vhdx
      └─ 分发 docker-desktop   → ...\main\ext4.vhdx        （引擎运行环境，可重建）
              └─ 额外挂载        → ...\disk\docker_data.vhdx （/var/lib/docker，真正的数据）
```

两个要点：

1. **WSL 分发的注册信息全在 `HKCU\...\Lxss` 里**。`wsl.exe` 列出、启动、终止分发都要先读这份注册信息。所以注册表里的 `State` 卡住了，`wsl --shutdown`（只关虚拟机）和重启电脑（不改注册表）都救不回来。
2. **Docker Desktop 每次启动都会先对 `docker-desktop` 执行 `wsl --terminate`**，确保从干净状态开始。这一步对「找不到分发」没有容错，所以分发处于异常状态时，**每次启动都卡在同一个位置**。

---

## 六、排查思路复盘

| 步骤 | 动作 | 价值 |
| --- | --- | --- |
| 1 | `wsl -l -v` | 一眼看到 `Uninstalling`，比弹窗的报错信息更直接 |
| 2 | 照弹窗执行 `wsl --shutdown` | 无损的第一步；没用说明问题在**持久化状态**，不在运行时 |
| 3 | `reg query ...\Lxss /s` | 找到状态的存放位置，也拿到了磁盘路径 |
| 4 | 先确认数据盘在哪、哪些能删 | 决定能不能用 unregister 这类有损操作，**这一步不能省** |
| 5 | 改 `State`（可逆）优先于 unregister（不可逆） | 能撤回的最小改动先上 |
| 6 | 手动 run + terminate，再看 `docker info` | 复现原失败步骤 + 数据完整性，两头都确认 |
| 7 | 翻 Docker 日志还原时间线 | 找到是谁把分发弄进了 `Uninstalling`，避免下次再踩 |

**通用套路**：

- 工具报错时，提示里的修复建议（`wsl --shutdown`、重启、重装）是通用模板，不一定对得上实际问题。**先看底层组件自己报的状态**（`wsl -l -v`、`systemctl status`、`kubectl describe`），往往比上层的报错文本直接。
- 「重启 / shutdown 无效」说明状态被**持久化**了，去找它存在哪里（注册表、状态文件、数据库），而不是一遍遍地重试。
- 遇到任何「重置 / 恢复 / 重建」类按钮，先问一句：它会删什么？我的数据在不在它的删除范围里？

---

## 七、附：Git Bash 里调 Windows 命令的两个坑

| 坑 | 现象 | 解法 |
| --- | --- | --- |
| `wsl.exe` 输出是 UTF-16LE | 字符之间夹空字节、`grep` 匹配不上 | `wsl.exe -l -v \| iconv -f UTF-16LE -t UTF-8` |
| 单斜杠开关被当成路径 | `reg add ... /v State` 报参数错误 | 写成 `//v`、`//t`、`//d`、`//f`，或者直接在 PowerShell 里执行 |

另外，`wsl.exe -d <分发> -e <命令>` 输出的是分发里程序的原始输出（UTF-8），**不要**再套 `iconv -f UTF-16LE`，否则会转成乱码。

相关笔记：[Docker 存储与数据卷](../K8s/Docker存储与数据卷.md)（Volume 在 Docker Desktop 上最终就落在 `docker_data.vhdx` 里）、[Windows 外接屏开机闪屏排查实录](Windows%20外接屏开机闪屏排查实录.md)（同样是 Windows 本机排障，同样靠「设备 / 状态的时间线」定位）。
