# 🎓 OpenClaw Lesson: Nodes & Media Understanding
**Date:** 2026-11-04 | **Day:** 26 of learning streak
**Source:** nodes/index.md, nodes/media-understanding.md, tools/media-overview.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

A **node** is a companion device — a Mac, iPhone, Apple Watch, or Android phone — that pairs with your Gateway and exposes its hardware and OS capabilities (camera, screen, notifications, location, files) to the agent. **Media understanding** is the pipeline that turns inbound images, audio, and video into short text *before* the reply runs, so command parsing and routing work off text instead of raw bytes.

## 📖 The Concept

**Nodes are peripherals, not gateways.** A node connects to the Gateway's WebSocket server with `role: "node"` and exposes a command surface — `camera.*`, `device.*`, `notifications.*`, `system.*`, and friends — that the agent can call via `node.invoke`. The macOS menu bar app runs in "node mode" and adds widget panel, camera, screen, notification, and computer-control commands to that same surface. What a node never does is run the gateway service or receive channel messages: Telegram or WhatsApp messages land on the gateway, not on the node. Which commands a node accepts is governed by the node command policy (platform default allowlists, dangerous commands opt-in). Beyond device commands, nodes can host OpenClaw sessions in isolated containers, run allowlisted exec commands, expose MCP servers and skills, and transfer files.

**Media understanding summarizes inbound media before the reply pipeline runs.** When a message arrives with an image, voice note, or video, OpenClaw collects the attachments, selects the ones to process (default: first attachment only, per capability), picks the first eligible model from `tools.media.models[]` (checking size, capability, and auth), and describes or transcribes it. On success the body becomes a short `[Image]`, `[Audio]`, or `[Video]` text block — audio also sets a transcript that command parsing uses. The whole thing is best-effort: if a model errors, times out, or the file exceeds `maxBytes`, the next model is tried, and failures never block the reply.

**Model selection has fallback and auto-detection built in.** Each `tools.media.models[]` entry is either a **provider** entry (e.g. Google Gemini for image+audio+video, OpenAI for transcription) or a **CLI** entry that runs a local binary such as `whisper` or `gemini` with template placeholders like `{{AttachmentPath}}` and `{{MaxChars}}`. If you configure nothing, OpenClaw auto-detects in order: the configured image model, then the active reply model if its provider supports the capability, then provider auth (tried before local CLIs for audio), then local CLIs like `sherpa-onnx-offline`, `whisper-cli`, `parakeet-mlx`, and `whisper`. Two smart shortcuts: if your primary reply model is natively vision-capable, the image is passed through directly with no description pass; if the reply model is text-only, image attachments are preserved as offloaded `media://inbound/*` refs so image/PDF tools can still inspect them instead of the attachment being lost.

**Everything is scoped and observable.** Per-capability controls include `enabled`, `preferredModel`, `maxChars`, `maxBytes`, `timeoutSeconds`, an `attachments` selection policy (`first` vs `all`, `maxAttachments`), and `scope`, which gates understanding to specific channels or chats (e.g. DMs only). After a run, `/status` shows a per-capability line such as `📎 Media: image ok (openai/...) · audio ok (whisper-cli observed=metal)`, and `openclaw nodes` is the CLI for listing, inspecting, and managing the paired fleet.

## 🔑 Key Takeaways

- Nodes are paired peripherals exposing a command surface to the agent — they never run the gateway or receive channel messages.
- Node command policy allowlists decide which commands the agent may invoke on a node; dangerous commands require explicit opt-in.
- Media understanding converts inbound image/audio/video to short text before routing — best-effort, with a model fallback chain, and it never blocks the reply.
- `tools.media` holds one capability-tagged model list (provider or CLI entries) plus per-capability limits, attachment selection, and channel scope.
- `/status` tells you which model actually served each capability; `openclaw nodes` manages the device fleet.

## 💡 Practical Example

Configure an explicit understanding chain — Gemini for image+video, OpenAI for transcription, with a local whisper fallback for when provider APIs are unavailable:

```json5
{
  tools: {
    media: {
      models: [
        { provider: "google", model: "gemini-3-flash-preview", capabilities: ["image", "video"] },
        { provider: "openai", model: "gpt-4o-mini-transcribe", capabilities: ["audio"] },
        {
          type: "cli",
          command: "whisper",
          args: ["--model", "base", "{{AttachmentPath}}"],
          capabilities: ["audio"],
        },
      ],
      image: { maxChars: 500 },
      audio: { attachments: { mode: "all", maxAttachments: 2 } },
    },
  },
}
```

Then inspect the fleet and what actually ran:

```bash
openclaw nodes list   # paired nodes, status, and host stats
/status               # → 📎 Media: image ok (google/gemini-3-flash-preview) · audio ok (whisper observed=cpu)
```

If the Gemini image call fails or the photo exceeds `maxBytes`, the next image-capable entry is tried automatically; if nothing works, the agent still gets the original attachment and the reply proceeds anyway.

## 🔗 Related Concepts

- [Camera capture](nodes/camera) — per-platform photo and clip limits on node cameras
- [Media playback](nodes/media-playback) — the outbound side: playing audio/video through a node
- [Talk mode](nodes/talk) — live voice conversation on a node (distinct from batch STT)
- [Channels overview](channels/index.md) — where inbound messages land before media understanding
- [Session hosting on nodes](nodes/session-hosting) — running isolated OpenClaw sessions on paired devices

## 🤔 Quick Check

Your OpenClaw gateway runs on a headless VPS with a text-only reply model, and you pair your iPhone as a node. When a teammate sends a 30-second voice note with a whiteboard photo, what does OpenClaw do to that audio and that image before the agent's reply is generated?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The voice note goes through the audio understanding pipeline — a configured provider transcriber or an auto-detected fallback — and the agent sees it as an `[Audio]` block carrying the transcript, which command parsing uses. The photo is described by an image-capable model, so the reply receives the description text instead of the raw pixels; because the reply model is text-only, the image is additionally preserved as an offloaded `media://inbound/*` ref so image or PDF tools can still open it. Both stages run through a fallback chain of models, so a failure in one entry just tries the next and never blocks the reply.

</details>

---
*Lesson 35 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 26 days*
