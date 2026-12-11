# koishi-plugin-server-onebot-overflow

[![npm](https://img.shields.io/npm/v/koishi-plugin-server-onebot-overflow?style=flat-square)](https://www.npmjs.com/package/koishi-plugin-server-onebot-overflow)
[![license](https://img.shields.io/npm/l/koishi-plugin-server-onebot-overflow?style=flat-square)](./LICENSE)

为 `server-onebot` 适配 Overflow 与 QQ 官方机器人（`adapter-qq`）的 Koishi OneBot v11 服务端插件。

> 基于 [koishi-shangxue-plugins/koishi-shangxue-apps](https://github.com/koishi-shangxue-plugins/koishi-shangxue-apps) 中的 `koishi-plugin-server-onebot` 改造，遵循 MIT 协议。

## 特性

- **双向 `int32` `message_id` 映射**：将 QQ 官方 `ROBOT1.0_...` 等字符串消息 ID 映射为正 `int32` 整数（带 LRU 淘汰与回绕），解决 Overflow 解析 `NumberFormatException`，并在 `reply` / `get_msg` / `delete_msg` 中自动还原。
- **QQ 被动回复上下文自动注入**：按会话缓存最近入站 `session`（默认 TTL 290 秒，可配置开关 `autoPassiveReply` 与 `passiveReplyTtl`），连续图文回复时配合 `adapter-qq` 自动递增 `msg_seq`。
- **QQ 图文混排按原顺序单气泡发送**：可配置 `qqTextImageLayout`（默认 `markdown`）：插件「图在前、文在后」走原生 `msg_type: 7` 单气泡；「文在前、图在后」或混合图文自动通过 `adapter-qq-crack` 原生 Markdown 单气泡按插件原顺序发送，无权限或失败时自动回落富媒体模式。
- **Overflow / OneBot v11 严格兼容**：数值字段类型校验、`@机器人` 与前导空白清洗、`base64://` / `file://` / `http(s)://` 多媒体处理，以及常用查询接口的优雅降级。
- **向后兼容**：保持原有正向/反向 WebSocket、心跳、自定义 Action 扩展能力，同时兼容其他非 QQ 官方适配器。

## 安装

在 Koishi 插件市场搜索 `server-onebot-overflow` 安装，或使用包管理器安装：

```bash
npm install koishi-plugin-server-onebot-overflow
```

## 开发与测试

```bash
npm install
npm run build
npm test
```

## License

MIT
