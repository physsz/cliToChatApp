# OpenClaw Architecture Research

Research findings from studying [openclaw/openclaw](https://github.com/openclaw/openclaw) (244k stars, MIT license).

## 1. Slack Integration

**Location**: `src/slack/` (~50 files)

**Key patterns**:

- Uses **@slack/bolt** (v4.6.0) + **@slack/web-api** (v7.14.1) — same stack we chose
- Supports two connection modes:
  - **Socket Mode** (default) — uses `appToken` for WebSocket connection, no public URL needed
  - **HTTP Mode** — webhook-based with signing secret verification, for production deployments
- Bot setup via `new App({ token, appToken, socketMode: true })` with automatic reconnect logic (exponential backoff, max 12 attempts)
- Thread context resolution in `threading.ts` — determines if a message is a thread reply or a new conversation using `thread_ts`, `event_ts`, and `parent_user_id`
- Channel/user allowlisting — resolves Slack names to IDs at startup, supports per-channel and per-user access control
- Slash command support is configurable per-account

**Takeaway for us**: Their Slack setup is production-hardened but much more complex than we need. We can follow their Bolt + Socket Mode pattern but skip the multi-account, allowlist, and HTTP mode complexity.

## 2. Session/Agent Lifecycle

**Location**: `src/channels/session.ts`, `src/sessions/`, `src/gateway/`

**Key patterns**:

- **Session key** = normalized string derived from sender identity + channel context
- Sessions are scoped per config: `per-sender` (default), or shared
- `recordInboundSession()` persists session metadata to a store file on disk
- The Gateway (`src/gateway/server.ts`) is the central control plane — it manages:
  - WebSocket connections to clients/channels
  - Agent invocation and response routing
  - Auth, rate limiting, config reload
- Session state is tracked via a file-based store (`storePath`), not in-memory
- `lastRoute` tracking — records which channel/thread last interacted with a session, so responses route back correctly

**Takeaway for us**: Their session model is overkill for our v1. We just need a simple map of `{slackThreadTs → claudeSessionId}`. But their concept of routing responses back to the originating thread is exactly what we need.

## 3. Streaming Output

**Location**: `src/slack/streaming.ts`, `src/slack/draft-stream.ts`, `src/slack/stream-mode.ts`

**Two streaming approaches**:

### a) Native Slack Streaming (newer)
- Uses Slack's built-in AI streaming API: `chat.startStream` → `chat.appendStream` → `chat.stopStream`
- Wraps `@slack/web-api`'s `ChatStreamer` class
- Words appear incrementally in a single updating message — same UX as Slack's native AI apps
- Requires Slack's "Agents & AI Apps" feature

### b) Draft Stream (legacy fallback)
- Sends a message, then repeatedly **edits it** as new content arrives
- Throttled at 1 second intervals (min 250ms) to respect Slack rate limits
- Max 4000 chars per stream message — stops updating if exceeded
- Three modes: `replace` (overwrite message), `append` (add to end), `status_final` (show "thinking..." then replace with final)
- Has `forceNewMessage()` to start a fresh message when the current one hits limits

**Takeaway for us**: For v1, the draft stream (edit-in-place) approach is simpler and doesn't require special Slack app permissions. Send a "thinking..." message, then edit it with the final Claude Code output. For streaming, we can upgrade to native streaming later.

## 4. Repo Structure & Extensibility

**Monorepo layout** (pnpm workspace):

```
openclaw/
├── src/                    # Core gateway + all channel integrations
│   ├── gateway/            # Central server, auth, WebSocket, agent orchestration
│   ├── slack/              # Slack channel (Bolt SDK)
│   ├── telegram/           # Telegram channel
│   ├── discord/            # Discord channel
│   ├── whatsapp/           # WhatsApp channel
│   ├── signal/             # Signal channel
│   ├── imessage/           # iMessage via BlueBubbles
│   ├── web/                # Web chat UI
│   ├── channels/           # Shared channel abstractions (session, typing, streaming)
│   ├── sessions/           # Session key utils, model overrides
│   ├── memory/             # Memory plugins
│   ├── plugins/            # Plugin system
│   ├── providers/          # LLM provider integrations
│   └── ...
├── skills/                 # 60+ bundled skills (slack, github, coding-agent, etc.)
├── extensions/             # Optional integrations (MS Teams, Matrix, Zalo)
├── apps/                   # Native apps (iOS/Swift, Android/Kotlin, macOS)
├── packages/               # Legacy package names (clawdbot, moltbot)
├── ui/                     # Web frontend
└── docs/                   # Documentation
```

**Key design decisions**:
- Single Gateway process — NOT multi-agent orchestration
- Skills are lazy-loaded: only name/description injected into prompt, full SKILL.md read on demand
- Plugins via npm packages + local extension loading
- MCP support via external `mcporter` tool, decoupled from core

**License**: MIT

## 5. Build On Top vs. Build From Scratch?

### Arguments for building on OpenClaw:
- Already has production Slack integration with streaming, threading, reconnect
- 60+ skills including a `coding-agent` skill
- Active community (900+ contributors)
- MIT licensed

### Arguments for building from scratch:
- OpenClaw is a **full personal assistant platform** — massive scope vs. our narrow "Slack → Claude Code" bridge
- Adding Claude Code as a provider/skill means understanding their entire gateway, config, and plugin system
- Their codebase is 200k+ lines with complex abstractions
- We'd inherit their opinions on session management, auth, config that may not fit our needs
- Our use case is niche: we specifically want to spawn and manage **local Claude Code CLI processes**, not just call an LLM API

### Recommendation

**Build from scratch for v1, borrow patterns from OpenClaw.**

Specifically adopt:
1. **Bolt SDK + Socket Mode** — same setup pattern
2. **Thread-based session mapping** — `thread_ts` → session ID
3. **Edit-in-place streaming** — send message, edit with updates, finalize
4. **Reconnect with backoff** — their socket reconnect pattern is clean

Skip their gateway, plugin system, multi-channel abstractions, and config complexity.
