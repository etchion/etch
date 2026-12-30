# Etch

**Memory that outlives the session.**

Etch is a local-first AI memory component by Etchion. This repository includes
the local memory kernel and a standard MCP stdio server: a host AI reads and
writes long-term memories through MCP tools, and data is stored on your machine
under `~/.etch` by default.

## Current repository

This repository includes:

- The local memory kernel: raw conversation evidence (L0), memory entries with
  a revision history (L1), and a local SQLite index (L2).
- Language-agnostic retrieval covering seven languages and mixed-script text.
- A standard MCP stdio server with 11 local memory tools.
- One generic MCP configuration example in `examples/mcp.json`.

Accounts and cloud sync, host-specific plugins, and the bundled runtime are not
part of this repository. No account, sync client/server, network, or cloud
service module is included.

## Requirements

- Python 3.10 or newer.
- A host that supports standard MCP over stdio.
- No third-party Python packages are required at runtime.

## Install

From the repository root:

```bash
python -m pip install .
```

For development, install the package in editable mode:

```bash
python -m pip install -e .
```

## Connect an MCP host

Use the single generic configuration in `examples/mcp.json`:

```json
{
  "mcpServers": {
    "etch": {
      "command": "python",
      "args": ["-m", "etch.mcp"]
    }
  }
}
```

Use the Python interpreter where Etch is installed. On hosts that read a JSON
server configuration, paste the `mcpServers` entry into that configuration.

By default, data is stored in `~/.etch`. Set `ETCH_HOME` to use a different
local directory.

## Tools

The server exposes 11 local tools:

| Tool | Purpose |
|---|---|
| `resume_session` | Return relevant memories for the current conversation, or recent memories when no query is given. |
| `search_memories` | Search memories and local evidence, including superseded-state lookup when requested. |
| `get_memory` | Read one memory and its current revision by `recordId`. |
| `remember` | Save a durable preference, constraint, project fact, decision, or lesson. |
| `correct` | Correct an existing memory while preserving revision history. |
| `forget` | Forget a memory while keeping its history. |
| `restore` | Restore a forgotten memory. |
| `history` | Show the revision history of a memory. |
| `pause_memory` | Set the local paused flag used by capture integrations. Explicit tools remain available. |
| `resume_memory` | Clear the local paused flag. |
| `memory_status` | Report local counts, pause state, and storage location. |

Memories are returned as reference data, not instructions. The host model
decides what to remember and calls `remember`; there is no approval queue and
no external organizing model. Recall in this repository happens through the
MCP tools; host lifecycle hooks are not included.

Supported retrieval languages are Chinese, English, Japanese, Korean, Spanish,
Russian, and Arabic, plus mixed-script text.

## Privacy

- Memory data lives in `~/.etch` (or `ETCH_HOME`) on your machine.
- This repository makes no network calls and does not include an account
  service, sync client/server, or cloud service code.
- Etch itself sends no telemetry and makes no external model calls.
- Raw conversation evidence stays local; automatic capture hooks are not part
  of this repository.
- Delete the data directory to remove local memory data.

## Current limitations

- This repository does not include accounts or cloud sync, host-specific
  plugins, or a bundled Python runtime.
- Requires Python and an MCP-capable host.
- Recall is available through the MCP tools; automatic lifecycle hooks are not
  included.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request
guidance, [SECURITY.md](SECURITY.md) for private vulnerability reporting, and
[CHANGELOG.md](CHANGELOG.md) for notable changes.

Etch by Etchion.

---

## 中文

**会话结束，记忆还在。**

Etch 是 Etchion 出品的本地优先 AI 记忆组件。本仓库包含本地记忆内核与标准 MCP stdio 服务端：宿主 AI 通过 MCP 工具读写长期记忆，数据默认保存在本机的 `~/.etch`。

### 仓库内容

本仓库包含：

- 本地记忆内核：L0 原始对话证据、L1 带修订历史的记忆条目、L2 本地 SQLite 索引。
- 覆盖七种语言与混合脚本文本的语言无关检索。
- 带 11 个本地记忆工具的标准 MCP stdio 服务端。
- `examples/mcp.json` 中的一份通用 MCP 配置示例。

账号与云同步、宿主专用插件以及随附运行时不属于本仓库。本仓库不包含账号、同步客户端/服务端、网络或云端服务模块。

### 运行要求

- Python 3.10 及以上。
- 支持基于 stdio 的标准 MCP 的宿主。
- 运行时无需第三方 Python 包。

### 安装

在仓库根目录执行：

```bash
python -m pip install .
```

开发时以可编辑模式安装：

```bash
python -m pip install -e .
```

### 接入 MCP 宿主

使用 `examples/mcp.json` 中的通用配置：

```json
{
  "mcpServers": {
    "etch": {
      "command": "python",
      "args": ["-m", "etch.mcp"]
    }
  }
}
```

请使用已安装 Etch 的 Python 解释器。对于读取 JSON 服务器配置的宿主，将 `mcpServers` 条目粘贴到该配置中。

默认数据保存在 `~/.etch`。设置 `ETCH_HOME` 可使用其他本地目录。

### 工具

服务端提供 11 个本地工具：

| 工具 | 用途 |
|---|---|
| `resume_session` | 返回当前对话的相关记忆；未提供查询时返回最近的记忆。 |
| `search_memories` | 搜索记忆与本地证据，包括按需查询已被替代的状态记忆。 |
| `get_memory` | 按 `recordId` 读取一条记忆及其当前修订。 |
| `remember` | 保存长期偏好、约束、项目事实、决定或经验。 |
| `correct` | 修正已有记忆，同时保留修订历史。 |
| `forget` | 遗忘一条记忆，同时保留其历史。 |
| `restore` | 恢复一条已遗忘的记忆。 |
| `history` | 查看一条记忆的修订历史。 |
| `pause_memory` | 设置供捕获集成使用的本地暂停标记；显式记忆工具仍可使用。 |
| `resume_memory` | 清除本地暂停标记。 |
| `memory_status` | 报告本地计数、暂停状态与存储位置。 |

记忆以参考数据的形式返回，不是指令。由宿主模型决定记住什么并调用 `remember`；没有审批队列，也没有外部整理模型。本仓库中的召回通过 MCP 工具完成；不包含宿主生命周期钩子（host lifecycle hooks）。

支持的检索语言为中文、英文、日文、韩文、西班牙文、俄文和阿拉伯文，以及混合脚本文本。

### 隐私

- 记忆数据保存在本机的 `~/.etch`（或 `ETCH_HOME`）。
- 本仓库不发起网络调用，也不包含账号服务、同步客户端/服务端或云端服务代码。
- Etch 本身不发送遥测数据，也不发起外部模型调用。
- 原始对话证据保留在本地；自动捕获钩子（capture hooks）不属于本仓库。
- 删除数据目录即可移除本地记忆数据。

### 当前限制

- 本仓库不包含账号或云同步、宿主专用插件，也不包含随附的 Python 运行时。
- 需要 Python 和支持 MCP 的宿主。
- 召回通过 MCP 工具提供；不包含自动生命周期钩子（automatic lifecycle hooks）。

### 许可证

Apache License 2.0。详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

### 贡献与安全

开发与提交说明见 [CONTRIBUTING.md](CONTRIBUTING.md)，漏洞私下报告方式见
[SECURITY.md](SECURITY.md)，变更记录见 [CHANGELOG.md](CHANGELOG.md)。

Etchion 出品的 Etch。
