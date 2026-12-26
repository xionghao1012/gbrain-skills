---
name: gbrain
description: 使用 gbrain 共享知识库（MCP 服务器 gbrain，主脑运行在本机）：检索已有知识、回忆事实、写入记忆与页面、发现完整工具列表。当用户提到"知识库 / 之前记录过 / 记忆里 / gbrain"，或需要长期记忆、跨会话事实时使用。
---

# gbrain 共享知识库

gbrain 是运行在服务器（`192.168.31.228`，tailnet 名 `xionghao-system-product-name.tailae76fa.ts.net`）上的个人知识大脑，
由 Postgres + 向量检索支撑，通过 MCP 远程访问。本机的 Claude Code 和 opencode 共用同一份数据。

- MCP 服务器名：`gbrain`
- **主脑在本机运行**：Postgres 17（Postgres.app）监听 `127.0.0.1:5434`，HTTP MCP 监听 `127.0.0.1:3131`
- 本机客户端端点：`http://127.0.0.1:3131/mcp`
- 其他机器（服务器 `192.168.31.228`）通过 tailnet 访问：
  `https://xionghaodemac-mini.tailae76fa.ts.net:3131/mcp`
- 凭据保存在各客户端的 MCP 配置里，**不要打印、复制或提交 token**

## 使用原则

1. **先查内，再查外**：用户问"以前说过吗 / 知识库里有没有 / 我们之前怎么做的"，先 `query`（问题式混合检索）或 `recall`，再考虑外部检索。
2. **明确要求才写**：用户说"记住 / 记下来 / 存到知识库"时，用 `remember` 存事实，或用 `put` 写整页；写入前先 `query`/`get` 查重。
3. **共享可见**：这是两台机器共用的库，写入对其他 agent 可见，不要写入临时草稿或敏感信息。
4. **工具不止表面的这些**：MCP 只默认列出常用工具；需要更多能力时调用 `request_tools`（无参 = 列出全部；传 `tools: [名字]` = 取 schema），然后直接调用。

## 常用工具

| 工具 | 用途 |
| --- | --- |
| `query` / `ask` | 混合检索（RRF），适合问题式查询 |
| `search` | 关键词检索（tsvector） |
| `recall` | 按实体或关键词回忆 facts |
| `remember` | 保存用户明确要求记住的事实 |
| `get` / `put` | 按 slug 读取 / 写入页面 |
| `list` / `find` | 列出 / 按 slug、路径、标题查找页面 |
| `request_tools` | 列出全部工具或获取指定工具 schema |
| `whoami` | 查看当前连接的身份与授权状态 |

## 页面 slug 约定

- 知识页面：`people/…`、`companies/…`、`deals/…`、`concepts/…`、`projects/…`、`ideas/…`
- 机器生成内容（文章、转写）在 `media/…`、`meetings/transcripts/…`
- 不确定 slug 时先 `find` 或 `list`，不要猜。

## 故障排查

- 连接失败：确认 Tailscale 在线、服务器上 gbrain-http.service 正常；本机配置可用 `claude mcp get gbrain` 查看。
- 401 / permission denied：令牌被吊销或作用域不足，需要在服务器上重新 `gbrain auth create` 并更新本机配置。
- 不要自行重启服务器上的 gbrain 服务或修改其数据库。
