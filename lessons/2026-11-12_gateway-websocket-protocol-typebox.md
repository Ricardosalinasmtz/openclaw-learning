# 🎓 OpenClaw Lesson: Gateway WebSocket Protocol & TypeBox
**Date:** 2026-11-12 | **Day:** 32 of learning streak
**Source:** gateway/protocol.md, concepts/typebox.md | **Difficulty:** advanced

## 🎯 What You'll Learn

Today we go under the hood of the OpenClaw Gateway's control plane. You'll learn how every operator and node client — the CLI, the web UI, the macOS app, phone and headless nodes — speaks to the Gateway over a single WebSocket protocol, and how TypeBox schemas act as the single source of truth that generates runtime validation, JSON Schema, and native Swift/Kotlin code from one definition.

## 📖 The Concept

The Gateway WS protocol is the single transport for everything OpenClaw: status, channels, models, chat, agents, sessions, nodes, approvals, and more. Clients connect over WebSocket and declare a **role** and **scope** at handshake time. Notably, agent tools running *inside* a Gateway don't open a second WebSocket at all — they dispatch through that Gateway's router directly, keeping method scopes, approval authority, deadlines, and cancellation.

Every message on the wire is exactly one of three frame types: a **request** (`{ type: "req", id, method, params }`), a **response** (`{ type: "res", id, ok, payload | error }`), or a **server event** (`{ type: "event", event, payload, seq? }`). The first frame must be a `connect` request; the server answers with `hello-ok`, which carries the negotiated protocol version, a conservative feature-discovery list (`features.methods` and `features.events`), a state snapshot, the auth role/scopes, and connection policy limits. After that, clients simply call methods like `health`, `chat.send`, `sessions.list`, and `cron.run` and subscribe to events like `tick`, `presence`, and `agent`.

That's where TypeBox comes in. TypeBox is a TypeScript-first schema library, and OpenClaw uses it to define the entire protocol. One set of schemas drives four consumers: runtime validation (every inbound frame is compiled and checked server-side, and clients validate responses and events too), JSON Schema export, and code generation for the Swift (macOS) and Kotlin (Android) models. Unknown frame types are intentionally preserved as raw payloads in generated clients, so a newer server doesn't break an older app.

Versioning is deliberately strict: `PROTOCOL_VERSION` is currently `4`, clients send a `minProtocol`/`maxProtocol` range, and the server **rejects** any range that doesn't include its current version. Side-effecting methods (`send`, `agent`, `chat.send`, and friends) require an `idempotencyKey` in params so retries are safe. If you ever add a Gateway method, the flow is: define TypeBox schemas in the owning module, register the method in the methods list and scope classification, run `pnpm protocol:check`, and the validators, JSON Schema, and native models all regenerate from the same source.

## 🔑 Key Takeaways

- One WebSocket protocol is the control plane and node transport; agent tools inside a Gateway call its router directly instead of opening another socket.
- Exactly three frame types — `req`, `res`, `event` — and `connect` must be the first frame; `hello-ok` carries the negotiated version, feature discovery, and policy limits.
- TypeBox schemas are the single source of truth: runtime validation, JSON Schema export, and Swift/Kotlin codegen all derive from them; native outputs are build artifacts, never committed.
- Protocol versioning rejects mismatched ranges (clients send `minProtocol`/`maxProtocol`), and side-effecting methods require an `idempotencyKey` for safe retries.

## 💡 Practical Example

The minimal useful client flow — connect, then health — straight from the docs:

```ts
import { WebSocket } from "ws";

const ws = new WebSocket("ws://127.0.0.1:18789");

ws.on("open", () => {
  ws.send(JSON.stringify({
    type: "req",
    id: "c1",
    method: "connect",
    params: {
      minProtocol: 4,
      maxProtocol: 4,
      client: {
        id: "cli",
        displayName: "example",
        version: "dev",
        platform: "node",
        mode: "cli",
      },
    },
  }));
});

ws.on("message", (data) => {
  const msg = JSON.parse(String(data));
  if (msg.type === "res" && msg.id === "c1" && msg.ok) {
    ws.send(JSON.stringify({ type: "req", id: "h1", method: "health" }));
  }
  if (msg.type === "res" && msg.id === "h1") {
    console.log("health:", msg.payload);
    ws.close();
  }
});
```

Notice the shape: every request gets an `id`, and you match the response by that id. Server events like `tick` arrive unprompted with a `seq` number. If you're building your own Gateway client, the docs point to the Building a Gateway client page and the live beta JSON Schema as the reference contracts.

## 🔗 Related Concepts

- Gateway architecture (docs/concepts/architecture.md)
- Operator scopes (docs/gateway/operator-scopes.md)
- Gateway runbook (docs/gateway/index.md)
- Building a Gateway client (docs/gateway/clients.md)

## 🤔 Quick Check

You're writing a small headless node app that connects to a Gateway currently running protocol version 4. Your draft connect frame advertises `minProtocol: 3, maxProtocol: 3`. What will the server do with that connection, and how should you change the handshake so it succeeds now while staying compatible if the Gateway is later upgraded to a newer protocol?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The server will reject the connection, because it only accepts a range that includes its own current protocol version — your range tops out at 3 while the server is on 4. Advertise a range that spans both, e.g. `minProtocol: 3, maxProtocol: 4` (or set `maxProtocol` to the highest version your client understands). Since generated clients preserve unknown frame types as raw payloads, a slightly newer server can still be decoded, so declaring the widest honest range is the compatibility-safe choice.

</details>

---
*Lesson 41 of Phase 4 (Deep Dives) | Streak: 32 days*
