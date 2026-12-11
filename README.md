# CodeBunker MCP Plugin

Official MCP plugin for **CodeBunker Desktop**, compatible with **Google Antigravity** and standard Model Context Protocol (MCP) agent environments. Archive reusable code to your local Vault, create recovery checkpoints before complex refactors, analyze files, convert structures with CodeMorph, log project notes, and manage time tracking—all local-first.

## Capabilities

- **Vault Capture:** Save workspace files or agent-generated snippets directly into CodeBunker Vault with titles, language metadata, and engineering notes.
- **AI Recovery Snapshots:** Create `ai_pre_flight`, `ai_post_flight`, and manual recovery checkpoints before and after high-impact edits.
- **Code Analysis & CodeMorph:** Send source files straight to CodeBunker's analysis engine or CodeMorph converter.
- **Project Notes & Time Tracking:** Log architecture decisions and check or toggle project time tracking sessions without leaving Antigravity.
- **Instant Navigation:** Bring CodeBunker Desktop to the foreground on the exact view you need (`vault`, `analysis`, `codemorph`, `skills`, or `dashboard`).
- **Workspace Diagnostics & Speed Test:** Run environment and language-pack AST diagnostics or measure real internet download/upload speed via CodeBunker Live Monitor.

## Requirements

1. **CodeBunker Desktop** (Windows) installed and running on your machine ([codebunker.dev](https://codebunker.dev)).
2. The official **`cbk-agy`** companion binary available on your system `PATH` (automatically installed and registered on `PATH` by the CodeBunker Desktop installer).
3. One-time pairing approval in CodeBunker Desktop on first connection.

## Example Prompts

- *"Create an AI pre-flight recovery snapshot in CodeBunker before refactoring the auth module."*
- *"Save this middleware snippet to my CodeBunker Vault with the title 'JWT Refresh Middleware'."*
- *"Send `src/schema.sql` to CodeBunker CodeMorph."*
- *"Log an engineering note in CodeBunker explaining why we switched to PKCE."*
- *"Check my CodeBunker workspace status and time tracking stats."*
- *"Measure my internet connection speed using CodeBunker Live Monitor."*
- *"Run CodeBunker diagnostics including language pack verification."*

## Troubleshooting

- **CodeBunker Desktop offline:** Launch CodeBunker Desktop and retry your prompt.
- **Pairing required:** Approve the pairing prompt inside CodeBunker Desktop, or manage pairing from **Settings → Extensions → Antigravity Plugin (AGY)**.
- **`cbk-agy` not found:** Ensure the `cbk-agy` binary is installed and available on your `PATH`, then restart the MCP server from Antigravity Customizations.

---

*Disclaimer: CodeBunker is an independent product. All third-party product names and trademarks belong to their respective owners.*
