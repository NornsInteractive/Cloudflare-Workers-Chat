# Cloudflare Chat Room · Chinese-enhanced edition

[简体中文](README.md) · English

A WebSocket chat demonstration based on [Cloudflare Workers](https://workers.cloudflare.com/) and Durable Objects, derived from [cloudflare/workers-chat-demo](https://github.com/cloudflare/workers-chat-demo). This fork adds a Chinese interface and administrative cleanup features. The [upstream English demo](https://edge-chat-demo.cloudflareworkers.com/) does not include those changes.

## Local quick start

Install Node.js and the Wrangler CLI. This lightweight JavaScript/HTML application has no frontend build dependencies.

```bash
git clone https://github.com/NornsInteractive/Cloudflare-Workers-Chat.git
cd Cloudflare-Workers-Chat
npx wrangler dev
```

Before launching, configure a random local-only `ADMIN_SECRET_KEY` in a Git-ignored `.dev.vars`. Open the URL printed by Wrangler. Join the same test room in two browser tabs, send a message and refresh to check history. Do not send confidential information.

## Architecture

- `src/chat.mjs`: Worker routing and Durable Object classes; `src/chat.html`: browser UI.
- `rooms` / `ChatRoom`: WebSocket broadcasting, room coordination and persistent history.
- `limiters` / `RateLimiter`: temporary per-IP send-rate controls across rooms.
- `wrangler.toml`: Worker name, HTML import rule and SQLite Durable Object migration. Rooms operate independently, but single-room capacity remains bounded.
- [WebSocket Hibernation update](https://github.com/cloudflare/workers-chat-demo/pull/32): idle connections can survive object hibernation, reducing unnecessary active duration; actual charges depend on usage and plan.

## Deployment and administrative safety

This is a demo, not an authenticated private messaging service. Room names and links do not constitute access authentication. Existing administrative endpoints can clear chat history and rate-limit state and use an unsafe fallback key if none is configured. They also carry keys in URL parameters. **Do not expose this directly to the public**: set a random Secret, restrict administrative access and review authentication, authorization, logging and URL leakage. Never disclose credentials in chat, source, screenshots or browsing history.

Enable Durable Objects in your own Cloudflare account; verify the Worker name and bindings in Wrangler:

```bash
npx wrangler login
npx wrangler secret put ADMIN_SECRET_KEY
npx wrangler deploy
```

For Dashboard Git integration use `npx wrangler deploy` as the deploy command in your own project and configure the runtime Secret. Bulk administration covers only named rooms in `ALL_ROOM_NAMES`, not dynamically generated IDs. Deleting history also deletes historical usernames; redeployment does not restore them. Any cleanup, deletion or Durable Object migration needs backups, verified scope and authorized administration; removing a class deletes its persistent data. Test a fresh isolated project first rather than replacing production bindings.

## References and license

- [Introducing Durable Objects](https://blog.cloudflare.com/introducing-workers-durable-objects)
- [Durable Objects documentation](https://developers.cloudflare.com/durable-objects/)
- [WebSocket hibernation](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/)

Original copyright belongs to Cloudflare. See [LICENSE](LICENSE).
