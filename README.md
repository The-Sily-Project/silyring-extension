# silyring for VSCode & Cursor

Let your editor's AI agent ring or notify your phone via [silyring](https://silyring.com).

## Setup
1. Install the extension.
2. Run **Silyring: Set Key** and paste your webhook key (silyring app → *Your webhook*).
3. Ask your agent: *"call me when the build finishes."*

The extension registers a local MCP server exposing three tools — `silyring_call`,
`silyring_push`, and `silyring_send_markdown` — that the agent invokes automatically.

## Commands
- **Silyring: Set Key** — save/replace your key (stored at `~/.silyring/key`).
- **Silyring: Send Test Notification** — confirm end-to-end delivery.
- **Silyring: Register MCP Server** — re-run editor registration.
- **Silyring: Show Status** — key / server / Cursor registration state.

## Privacy
Your key is stored locally at `~/.silyring/key` (chmod 600) and sent only to
`api.silyring.com`. No telemetry.
