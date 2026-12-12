# server-onebot-overflow

OneBot v11 服务端插件，基于 `server-onebot` 针对 **Overflow** 与 **QQ 官方机器人（`adapter-qq`）** 做了深度适配。

## 主要配置说明

- `selfId`：对外展示的机器人纯数字 QQ 号。
- `enabledWs` / `enabledWsReverse`：启用正向 WebSocket 服务或反向 WebSocket 客户端（至少启用一项）。
- `autoPassiveReply`：默认开启。对 `qq` / `qqguild` 平台在发消息未显式携带 `reply` 段时，自动注入最近一条未过期入站消息的被动回复上下文。
- `passiveReplyTtl`：被动回复上下文缓存有效期（秒），默认 `290` 秒（略小于 QQ 官方 5 分钟窗口）。
- `qqIdQueries` 默认开启。仅本群群主和管理员可用，无法确认角色时拒绝查询。回复在群内公开可见。
  - `@机器人 群号` 返回群名、群 OpenID 和 OneBot 映射群号。配置 `vericode` 时请用群 OpenID。
  - `@机器人 @成员 查询` 返回成员名字和 OpenID。请使用 QQ 的 @ 功能选择一位群成员。
- `loggerinfo`：开启调试日志，便于查看 `message_id` 映射、被动回复命中状态与详细错误堆栈。
