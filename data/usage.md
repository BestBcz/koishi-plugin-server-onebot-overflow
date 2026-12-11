# server-onebot-overflow

OneBot v11 服务端插件，基于 `server-onebot` 针对 **Overflow** 与 **QQ 官方机器人（`adapter-qq`）** 做了深度适配。

## 主要配置说明

- `selfId`：对外展示的机器人纯数字 QQ 号。
- `enabledWs` / `enabledWsReverse`：启用正向 WebSocket 服务或反向 WebSocket 客户端（至少启用一项）。
- `autoPassiveReply`：默认开启。对 `qq` / `qqguild` 平台在发消息未显式携带 `reply` 段时，自动注入最近一条未过期入站消息的被动回复上下文。
- `passiveReplyTtl`：被动回复上下文缓存有效期（秒），默认 `290` 秒（略小于 QQ 官方 5 分钟窗口）。
- `loggerinfo`：开启调试日志，便于查看 `message_id` 映射、被动回复命中状态与详细错误堆栈。
