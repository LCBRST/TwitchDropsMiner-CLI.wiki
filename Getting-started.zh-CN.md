# 入门指南

从零到开始挂宝，全部在**没有桌面**的机器上完成。

- [这是什么](#这是什么)
- [环境要求](#环境要求)
- [安装](#安装)
- [第一次运行](#第一次运行)
- [拿回完整活动列表](#拿回完整活动列表)
- [让登录保持有效](#让登录保持有效)
- [日常使用](#日常使用)
- [命令一览](#命令一览)
- [文件](#文件)
- [作为服务运行](#作为服务运行)
- [排错](#排错)
- [内部结构](#内部结构)
- [致谢](#致谢)

---

## 这是什么

TwitchDropsMiner 的纯命令行版本。它在 GraphQL 层伪造"正在观看"的心跳来挂限时掉宝，
**完全不下载视频和音频**。原版是桌面应用（GUI + 系统托盘），这个分支把界面层换成
交互式 shell，所以能跑在 VPS、容器、SSH-only 环境或树莓派上。

挂宝引擎就是上游那一套，没有改动。

## 环境要求

| | |
|---|---|
| Python | 3.10 或更新（源码安装） |
| 系统 | Linux / macOS / Windows，**不需要显示器** |
| 网络 | 能出站访问 `twitch.tv`、`gql.twitch.tv`、`spade.twitch.tv` 的 HTTPS |
| 浏览器 | **只有**自动续签需要，见[下文](#让登录保持有效) |

内存占用约 60 MB，除了 API 流量外没有额外带宽消耗。

## 安装

### 用构建好的版本

从 [Releases](https://github.com/LCBRST/TwitchDropsMiner-CLI/releases) 下载对应平台的，
然后：

```bash
chmod +x ./twitch-drops-miner-cli
./twitch-drops-miner-cli
```

### 从源码

```bash
git clone https://github.com/LCBRST/TwitchDropsMiner-CLI.git
cd TwitchDropsMiner-CLI
python3 -m venv venv
venv/bin/pip install -U pip wheel
venv/bin/pip install -r requirements.txt
python main.py
```

`requirements.txt` 里也包含 GUI 依赖（`Pillow`、`pystray`），那是给上游桌面版构建用的，
这里用不上 —— 想精简的话只装 `aiohttp yarl prompt_toolkit truststore` 即可。

## 第一次运行

```bash
python main.py              # 交互式 shell
python main.py --no-shell   # 无提示符，只打日志（给服务用）
```

没有已保存的会话时，程序会走**设备码登录**：打印一个网址和一个短码，你在浏览器里输一次，
token 就存进 `cookies.jar` 了。到这一步已经可以开始挂宝。

然后告诉它要挂什么：

```
priority add <游戏名>   # 加进想挂的游戏
mode priority_only      # 只挂这些（默认就是这个）
resume                  # 开始
```

`help` 列出所有命令，`help <命令>` 看单个命令的说明。

## 拿回完整活动列表

**如果你的 `campaigns` 只有寥寥几条，或者日志里出现 `campaign discovery is not working`，
就是这一节说的问题。**

Twitch 会按**签发登录 token 的客户端**决定这个账号能看到哪些活动，而它能自己登录的客户端
现在全都被关掉了。这样的会话仍然能继续挂已经在进行中的掉宝，但**发现不了新活动**。

绕开它的办法是**登录助手**：一个跑在装有 Google Chrome 的电脑上的小程序。它打开 Chrome，
你正常登录一次，它把浏览器那边的会话（能看到完整目录的那种）交给 miner。

只在 miner 提示需要，或者发现活动不全时才需要做这一步。

### 1. 打开端点

在 miner 的 shell 里：

```
helper on
```

会打印类似：

```
login helper endpoint: enabled
bound to: http://0.0.0.0:8090
reachable at: http://192.168.1.10:8090
on the machine with a browser, run: tdm-login-helper --tdm http://192.168.1.10:8090
if the helper runs on this same machine, use: tdm-login-helper --tdm http://127.0.0.1:8090
```

`0.0.0.0` 是**监听**地址，连不上它。从别的机器连就用 `reachable at` 那行的地址；
助手和 miner 在同一台机器上就用 `127.0.0.1`。

跨机连接记得放行防火墙端口。

### 2. 跑助手

从 [rangermix/TwitchDropsMiner 的 release](https://github.com/rangermix/TwitchDropsMiner/releases)
下载登录助手 —— 选**桌面那台机器**的系统和 CPU，不是 miner 的。

```bash
tdm-login-helper --tdm http://192.168.1.10:8090
```

在它打开的 Chrome 窗口里正常登录 Twitch（含 2FA），等它报成功。之后它会关掉 Chrome、
删掉临时 profile —— **你日常的 Chrome profile 不会被碰**。

### 3. 确认

```
helper
```

现在应该显示 `imported session: active, expires ...`，miner 的活动数也应该变成完整目录。
**立即生效，不用重启。**

## 让登录保持有效

导入的会话里带一份 integrity 证明，约 16 小时后失效。miner 会自动续：到期前几分钟，
它起一个**临时的无头 Chromium**，把捕获的会话重放进去，让页面自己重新签发一份，
验证通过后才替换。

**前提：跑 miner 的机器上要有一个基于 Chromium 的浏览器。** 除此之外对机器没别的要求
—— 不需要显示器，不需要桌面。

- 自动查找顺序：`PATH` 上的 `chromium` / `chrome`，然后是各平台的安装位置（Windows 上还包括 Edge）。
- 想指定具体路径：

  ```
  set renewal_browser_path C:\Program Files\Google\Chrome\Application\chrome.exe
  ```

- `helper` 会显示状态：`renewal: automatic, using ...`，或者 `renewal: unavailable - <原因>`。

不用等 16 小时，可以立刻触发一次：

```
helper renew
```

续签一直失败也不会把程序弄坏：它退避重试，期间继续用当前会话；等会话真的过期，
自动退回 `cookies.jar`。那时重跑一次助手登录即可。

> **Ubuntu 20.04 及更新版本上**，`apt install chromium` 装的是 snap 包装器，
> 这种方式基本用不了。请装 Google Chrome 的 `.deb`，或用 Debian 的 `chromium`，
> 或者在容器里用 Alpine 的 `apk add chromium`。

## 日常使用

| | |
|---|---|
| 看当前状况 | `status`、`drops`、`inventory` |
| 改挂什么 | `priority ...`、`exclude ...` |
| 暂停但不退出 | `pause` / `resume` |
| 手动选频道 | `watch <频道>` / `unwatch` |
| 强制刷新 | `reload` |
| 看登录状态 | `whoami`、`helper` |

## 命令一览

`help` 列出全部，以下是完整集合。

**通用** —— `help [命令]`、`status`、`version`、`log [N]`、`clear`、
`exit` / `quit` / `q`

**登录** —— `whoami`、`login`、`helper [on|off|renew]`

**挂宝控制** —— `pause`、`resume`、`reload`、`watch <频道登录名>`、`unwatch`、`claim`

**库存** —— `inventory`（别名 `inv`）、`campaigns`、`drops`

**频道** —— `channels [--all]`、`online`

**设置** —— 以下全部持久化到 `settings.json`：

| 命令 | |
|---|---|
| `priority list \| add <游戏> \| remove <游戏> \| move <游戏> <增量> \| clear` | 优先挂的游戏 |
| `exclude list \| add <游戏> \| remove <游戏> \| clear` | 永不挂的游戏 |
| `mode [priority_only \| ending_soonest \| low_avbl_first]` | 优先列表里没有可挂的时，挂什么 |
| `proxy [<url> \| clear]` | HTTP 代理 |
| `lang [code]` | 界面语言 |
| `quality [0..6]` | 连接超时倍数 —— 网络慢就调高 |
| `get [键]` / `set <键> <值>` | 读写任意设置 |
| `save` | 立刻写盘 |

**调试** —— `level <级别>`、`dump [on|off]`

## 文件

全部在可执行文件旁边（源码安装则在仓库根目录）。

| 文件 | |
|---|---|
| `settings.json` | 所有设置 |
| `cookies.jar` | 保存的登录 —— **当密码对待** |
| `imported-session.json` | 登录助手交付的会话 —— **同样是凭据** |
| `lock.file` | 单实例锁；崩溃后可手动删 |
| `log/` | 时间戳命名的日志 + 命令历史 |

想迁移安装就把 `cookies.jar` 和 `imported-session.json` 一起备份；
两者都是凭据，务必保密、绝不提交。

## 作为服务运行

`--no-shell` 让它在没有交互提示符的情况下持续运行。一个最小的 systemd 单元：

```ini
[Unit]
Description=TwitchDropsMiner CLI
After=network-online.target

[Service]
WorkingDirectory=/opt/tdm
ExecStart=/opt/tdm/venv/bin/python /opt/tdm/main.py --no-shell
Restart=always
User=tdm

[Install]
WantedBy=multi-user.target
```

程序自带看门狗会重启崩溃的 worker；用外部 supervisor（像上面这样）时加 `--no-watchdog`，
免得两边互相打架。

发 SIGTERM（`systemctl stop`）即可干净退出。

## 排错

**没有活动，或只有几条。** 这个登录看不到目录 —— 见[拿回完整活动列表](#拿回完整活动列表)。

**`Cannot connect to Twitch`。** 默认超时比较紧，调大：

```
quality 2
```

走代理的话，设环境变量 `https_proxy`，或者用 `proxy http://127.0.0.1:7890`。
软路由上的透明代理通常什么都不用配，只要把 `quality` 调高。

**助手报 `SESSION_HELPER_NETWORK`。** 连不上 miner。依次确认：`helper` 显示 `enabled` 吗；
端口在听吗（Windows 上 `netstat -ano | findstr 8090`）；用的是 `127.0.0.1` 而不是 `0.0.0.0` 吗；
防火墙放行了吗。

**助手报 `SESSION_HELPER_REJECTED`。** miner 拒了这个会话，日志里
`Rejected an imported session: <码>` 会说明原因：

| 码 | |
|---|---|
| `FORMAT` / `IDENTITY` / `AUTH` | 捕获的会话校验不过 |
| `ACCOUNT_MISMATCH` | 助手登录的账号和 miner 当前用的不是同一个 |
| `CATALOG` | 这个会话读不到活动列表 |

**续签显示不可用。** 看 `helper` 输出里的原因。最常见的是没找到 Chromium 系浏览器
—— 见[让登录保持有效](#让登录保持有效)。

**续签报 `BROWSER_START`。** 找到了浏览器但起不来：通常是精简服务器缺共享库，
或者装的是 snap / flatpak 包装器。

**不要在挖矿时用同一个账号看直播。** Twitch 的掉宝进度按账号统计，同时看流会让上报错乱。

## 内部结构

只有打算改代码时才需要看。

```
              +---------------------+        +-----------------------+
              |  twitch.py 引擎     |  调用  |   gui 接口            |
              | (状态机、GQL、       +------->|   (tray, status,     |
              |  websockets)        |        |    channels, inv,    |
              +----------+----------+        |    progress, login)  |
                         |                   +----------+-----------+
                         | self.gui = ...               |
                         |                              |
              +----------v----------+        +----------v-----------+
              |  cli.CLIManager     |        |  gui.GUIManager      |
              |  （默认）           |  XOR   |  (TDM_GUI=1)         |
              |                     |        |                      |
              |  + 交互式 shell     |        |  + tk/pystray 控件   |
              +----------+----------+        +----------------------+
                         |
              +----------v----------+
              |  commands.py        |
              |  CommandRegistry    |
              +---------------------+
```

引擎从不直接 import `cli` 或 `commands`，只调用 `self.gui.*`。`CLIManager`
完整复刻了引擎用到的所有方法：`tray.change_icon`、`status.update`、
`channels.set_watching/clear/display`、`progress.display`、`inv.add_campaign`、
`websockets.update`、`login.ask_login`、`login.ask_enter_code`、`set_games`、
`display_drop`、`clear_drop`、`print`、`save`、`start`、`stop`、`close`、
`close_window`、`prevent_close`、`grab_attention`、`coro_unless_closed`、
`wait_until_closed`、`running`、`close_requested`。

新增命令在 `commands.py` 的 `_register_builtins()` 里注册。

## 致谢

这个项目是命令行分支，没有下面这些工作就不会存在：

- **[DevilXD/TwitchDropsMiner](https://github.com/DevilXD/TwitchDropsMiner)** ——
  原版程序，以及本分支运行的整个挂宝引擎：GQL 管线、WebSocket 分片、掉宝跟踪、
  频道切换全部来自上游。MIT 协议。
- **[rangermix/TwitchDropsMiner](https://github.com/rangermix/TwitchDropsMiner)** ——
  浏览器登录助手和 integrity 续签方案。助手协议、Kasada 签发思路、以及"让它可续签"
  这个设计都来自那个分支；本项目实现的是 miner 这一侧。
- Twitch 的掉宝系统，以及上游项目的每一位贡献者。

## 许可证

MIT，与上游一致。原始版权归 [DevilXD](https://github.com/DevilXD)，详见 `LICENSE`。
