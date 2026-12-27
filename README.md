# Cloudflare 聊天室 · 汉化增强版

简体中文 · [English](README.en.md)

基于 [Cloudflare Workers](https://workers.cloudflare.com/) 与 Durable Objects 的实时 WebSocket 聊天演示，来自 [cloudflare/workers-chat-demo](https://github.com/cloudflare/workers-chat-demo)。此分支提供汉化界面和额外管理清理功能。[上游英文演示](https://edge-chat-demo.cloudflareworkers.com/) 不包含这些增强功能。

## 本地体验

准备 Node.js 与 Wrangler CLI。仓库为轻量 JavaScript/HTML 应用，没有前端构建依赖。

```bash
git clone https://github.com/NornsInteractive/Cloudflare-Workers-Chat.git
cd Cloudflare-Workers-Chat
npx wrangler dev
```

启动之前在本地 Git 忽略的 `.dev.vars` 中配置随机测试 `ADMIN_SECRET_KEY`。打开 Wrangler 显示的地址，两个浏览器标签页选择同一测试房间并发送消息，刷新后检查历史记录。不要发送机密信息。

## 架构

- `src/chat.mjs`：Worker 请求路由及 Durable Objects 类；`src/chat.html`：浏览器界面。
- `rooms` / `ChatRoom`：WebSocket 广播、房间协调与持久聊天记录。
- `limiters` / `RateLimiter`：按 IP 的临时发送频率限制，跨房间协调。
- `wrangler.toml`：Worker 名、HTML 导入规则和 SQLite Durable Object 迁移。不同房间独立处理，但单房间仍有资源限制。
- [WebSocket Hibernation 更新](https://github.com/cloudflare/workers-chat-demo/pull/32)：空闲连接可以在对象休眠时保持，减少不必要的活动持续时间；实际费用取决于用量和计划。

## 部署与管理安全

本项目是演示，房间名称或链接不是访问认证。管理接口支持清理房间历史及速率限制，现有代码在未配置密钥时有不安全的默认值，且通过 URL 参数携带密钥。**不要直接公开部署**；先设置自己的随机 Secret，并限制管理端点访问，审计真实身份认证与权限、日志及 URL 泄漏风险。不要在聊天、代码、截图或浏览器历史泄露凭据。

在拥有的 Cloudflare 账户启用 Durable Objects，核对 Wrangler 的 Worker 名称和绑定：

```bash
npx wrangler login
npx wrangler secret put ADMIN_SECRET_KEY
npx wrangler deploy
```

若通过 Dashboard 的 Git 集成，部署命令为 `npx wrangler deploy`，选择对应项目并在运行时配置 Secret。批量管理仅处理 `ALL_ROOM_NAMES` 配置中的命名房间，不自动覆盖动态 ID 房间。删除记录也会删除历史用户名，且无法依靠重新部署恢复。任何清理、删除或 Durable Object 迁移应先完成备份、确认范围并仅由授权管理员操作；移除类会删除相应持久数据。首次部署请用独立测试项目，不要替换生产绑定。

## 参考与许可证

- [Durable Objects 介绍](https://blog.cloudflare.com/introducing-workers-durable-objects)
- [Durable Objects 文档](https://developers.cloudflare.com/durable-objects/)
- [WebSocket 休眠](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/)

原始代码版权归 Cloudflare 所有，具体条款见 [LICENSE](LICENSE)。
