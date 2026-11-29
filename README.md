# lx-music-desktop-mcp

[NuSYiXue/lx-music-desktop](https://github.com/NuSYiXue/lx-music-desktop) 的 MCP server。
该播放器是 [lyswhut/lx-music-desktop](https://github.com/lyswhut/lx-music-desktop) 的修改版，在上游基础上扩展了 Open API。

> [!IMPORTANT]
> **必须搭配修改版播放器使用。** 上游原版只开放基础控制接口（状态、歌词、播放/暂停/切歌/音量/收藏），
> 本 server 的搜索、歌单管理、播放队列、批量入库都依赖修改版扩展的接口，
> 接上游原版会直接返回 `HTTP 401 Forbidden`。

编译成一个**单文件可执行程序**，无运行时依赖（不需要 Node、Python 或任何运行库），
任何支持 MCP 的 agent（Reasonix / Claude Desktop / Cursor / Cline 等）都能直接接进来，
用自然语言搜索歌曲、整理歌单、控制播放。

---

## 快速开始

### 1. 构建

```bash
go build -trimpath -ldflags "-s -w -X main.version=dev" -o mcp/lx-music-mcp.exe ./cmd/lx-music-mcp
```

或者用 PowerShell 脚本：

```powershell
.\build.ps1                    # 本机平台
.\build.ps1 -All               # 交叉编译 windows / linux / darwin
```

产物约 8.3 MB，静态链接，`CGO_ENABLED=0`。

### 2. 接入

见 [`mcp/README.md`](mcp/README.md)——接入指南，里面的说明对人和 AI 都适用。

**安装位置只有一处**：把 `mcp/lx-music-mcp.exe` 复制到 `%UserProfile%\.lx-music-desktop-mcp\`
（macOS / Linux 为 `~/.lx-music-desktop-mcp/`），**所有 host 都指向这一份**。
不要把 exe 散落在各个工作区 / 项目目录里——多份副本之间不会自动同步，升级时必然漏掉正在用的那份。

最简形式（Reasonix，项目根 `./reasonix.toml`；`${USERPROFILE}` 会被展开）：

```toml
[[plugins]]
name    = "lx-music"
command = '${USERPROFILE}\.lx-music-desktop-mcp\lx-music-mcp.exe'
```

### 3. 前置条件

- 配套的修改版播放器正在运行（[NuSYiXue/lx-music-desktop](https://github.com/NuSYiXue/lx-music-desktop/releases)）
- 在 LX Music 设置里开启 **Open API 服务**（默认端口 23330；改过端口就用环境变量
  `LX_OPEN_API` 指定完整地址）

---

## 可用工具

| 工具 | 用途 |
|---|---|
| `lx_status` | 当前播放状态（默认含 `volume` / `mute`） |
| `lx_control` | 播放 / 暂停 / 切歌 / 跳转 / 音量（设定或增减） / 静音 / 收藏 |
| `lx_lyric` | 歌词 |
| `lx_queue` | 播放队列 |
| `lx_search` | 搜索（酷我 / 酷狗 / 咪咕 / QQ音乐 / 网易云） |
| `lx_playlists` | 歌单的列出 / 新建 / 删除 |
| `lx_playlist_songs` | 歌单内歌曲的查看 / 追加 / 移除 / 覆盖 |
| `lx_play` | 播放歌单里的指定歌曲 |
| `lx_batch_add` | 批量按歌名找歌并入库（自动过滤非原唱版本） |

---

## 设计要点

### ref 缓存：歌曲信息不出进程

搜索结果的完整 `MusicInfo` 留在服务端内存里，对模型只暴露一个精简列表：

```json
{"ref":"kg_abc_123","name":"夜曲","singer":"周杰伦","source":"kg","quality":["flac","320k"]}
```

播放和入库时，模型传的是 `ref`，服务端自己取回完整对象。

这样做同时解决两个问题：

1. **上下文开销**——50 首歌从约 25 KB 降到约 2 KB。
2. **静默播放失败**——`MusicInfo.meta` 的字段集因音源而异（kg 有 `hash`、
   tx 有 `strMediaMid`、mg 有 `copyrightId`），模型一旦手动裁剪或重构对象，
   歌就会"进了歌单但永远播不出来"。用 ref 之后，这在结构上不可能发生。

`internal/musicstore/store_test.go` 里有一条测试专门守着这个保证：
原始 JSON 字节必须逐字节不变。

### 并发与重试都在服务端

LX 的 Open API 服务端是单线程的，超过约 5 个并发连接会偶发 `ECONNRESET`。
所以限流做在 `lxapi.Client` 里（信号量，5 路），另带一次针对连接重置的重试。

这样无论 host 怎么并发调工具，都不会打爆服务端——不再依赖"叮嘱模型少发并发请求"。

### 高阶批量工具

`lx_batch_add` 把整个流程放进服务端一次完成：

```
解析输入（歌名 / 歌手 - 歌名 / 歌手 歌名）
  → 并发搜索（5 路）
  → 过滤疑似非原唱的版本（Live / DJ / 翻唱 / 伴奏 / 纯音乐…，可 --all 旁路）
  → 分批入库（30 首一批）
  → 返回结构化汇总（added / failed / uncertain）
```

让模型自己循环调 `lx_search` 几十次，既慢又会撑爆上下文，所以做成一个工具。

### 为什么没有实时订阅工具

LX 的 Open API 里有一个 SSE 端点 `/subscribe-player-status`，连上去后服务端会持续推送
播放状态变化（`event: progress` / `data: 109.24…` 这样一条条发）。本 server **有意不为它提供工具**：

- MCP 的工具是**请求-响应**范式，没有"服务端主动推给模型"的通道，
  SSE 的长连接模型没法直接表达
- 唯一近似的做法是"限时监听 N 秒、收集事件后一次性返回"，
  但那会让工具调用**阻塞 N 秒**，模型干等
- 这类需求（"等这首歌放完叫我"）在音乐控制场景里占比很低，
  用 `lx_status` 轮询已能覆盖
- 每多一个工具，`tools/list` 就多占一份**常驻上下文**

所以 9 个工具是有意收敛的结果，而不是遗漏——23 个 HTTP 端点里覆盖了 22 个。

### `lx_status` 的默认字段集定义在 server 侧

LX 自己的默认状态集里**没有**音量与静音，而问「当前状态」时它们几乎总是上下文的一部分。
缺了它们，模型只能靠 `volume_up` / `volume_down` 的返回值反推当前音量——而那两个动作是
「读 → 加减 → 写回」，会真的改一次音量（真实发生过：为了读音量把音量抖了 1）。

所以 `lx_status` 不传 `filter` 时用的是 server 侧定义的默认集
（`internal/tools/player.go` 的 `defaultStatusFilter`），在 LX 默认集之上补了
`volume` 与 `mute`；显式传 `filter` 时仍以传入值为准。
`lxapi.Status` 保持「filter 为空则不传」的薄透传语义——这个取舍放在 tools 层。

---

## 项目结构

```
cmd/lx-music-mcp/      入口：组装 server，走 stdio
internal/lxapi/        LX Open API 客户端（限流、重试、字节透传）
internal/musicstore/   MusicInfo 缓存与音质工具
internal/batch/        批量找歌逻辑（纯逻辑，可单测）
internal/tools/        MCP 工具定义与注册
mcp/                   分发目录：产物 exe + 接入指南
test/e2e.js            端到端冒烟测试（手写 JSON-RPC，无 npm 依赖）
```

---

## 测试

```bash
go test ./...          # 单元测试（含注册 schema 的防 panic 测试）
node test/e2e.js       # 端到端冒烟，不需要 LX 以外的任何依赖
node test/full.js      # 全面功能测试（9 个工具每条分支 + 错误路径 + 并发可靠性）
```

`test/full.js` 是主力验收脚本，覆盖：协议层握手与 schema、`lx_status` 字段过滤与默认字段
（含守着「默认即含 `volume` / `mute`」的断言）、`lx_control` 全部动作及其非法参数、
歌词、队列、5 个音源逐一搜索、搜索各修饰参数、歌单 CRUD、歌单内歌曲增删改覆盖、
批量入库的汇总自洽性，以及连续 20 次调用、并发 8 请求、并发 6 搜索等可靠性场景。

两个脚本都会创建并自动删除测试歌单（`__MCP-SMOKE-TEST__` / `__MCP-FULL-TEST__`），
但**都会切换当前播放**，跑之前请先知会用户。

> 关于清理顺序：`full.js` 会**先把播放挪出测试歌单、再删除它**。顺序反了会让播放队列
> 指向一个已不存在的歌单，LX 播放器随即卡死——`status` 恒为 `playing` 但 `duration`
> 恒为 0，`play`/`pause` 全部失效，且只能靠重启播放器恢复。这个坑真实踩到过。

---

## 与 lx-music-desktop 的关系

本仓库**只通过 HTTP 调用 LX 的 Open API**，不改 LX 一行代码——但依赖的是
[NuSYiXue/lx-music-desktop](https://github.com/NuSYiXue/lx-music-desktop)
（上游 `lyswhut/lx-music-desktop` 的修改版）**扩展后的** Open API。
上游原版的接口只有 `status` / `lyric` / 播放控制那十来个，搜索与歌单管理都没有；
修改版补上了 `/search`、`/playlists`、`/playlist/*`、`/player/*`，本 server 才能工作。

两者的发布是**独立**的：

- 绿色版（`lx-music-desktop-v<版本>-win_x64-green.7z`）只含播放器本身，**不含 `mcp/`**；
- MCP server 走 `lx-music-mcp-v<版本>.zip`，解压后把 `lx-music-mcp.exe` 装到
  `%UserProfile%\.lx-music-desktop-mcp\`，所有 host 指向那一份。

这样升级 MCP 只需覆盖那一个文件，不必因为 MCP 改动而重打整个绿色版。

> 早期方案是把 `mcp/` 复制进绿色版根目录，结果是**每分发一处就多一份副本**，
> 升级时容易漏掉正在用的那份（真实踩到过：机器上四份副本，更新了三份，偏偏漏了在用的）。
> 已改为上面的独立分发 + 单一安装位置。
