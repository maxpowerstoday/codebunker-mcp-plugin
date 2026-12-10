---
name: workspace-tools
description: >-
  Interact with CodeBunker Desktop workspace tools: check connection status, run environment
  diagnostics and language-pack AST self-tests, measure real internet connection speed, send
  files to Code Analysis or CodeMorph, save project engineering notes, check or toggle time
  tracking, and focus specific CodeBunker views. Use when the user mentions CodeBunker status,
  doctor, internet speed test, analysis, CodeMorph, notes, timer, or opening CodeBunker.
---

# CodeBunker Workspace Tools

Use the `codebunker` MCP server tools to integrate Antigravity with the user's running CodeBunker Desktop workspace:

- **`codebunker_status`**: Verify that CodeBunker Desktop is reachable and confirm which project is synchronized.
- **`codebunker_analyze`**: Send a source file to CodeBunker Code Analysis (`file_path`, optional `language`).
- **`codebunker_morph`**: Send a file to CodeMorph and open the converter view (`file_path`, optional `language`).
- **`codebunker_note`**: Save a persistent engineering note linked to the active project (`text`, optional `title`).
- **`codebunker_timer`**: Inspect (`action: "status"`) or toggle (`action: "toggle"`) the active project's time tracking session.
- **`codebunker_open`**: Bring CodeBunker Desktop to the foreground, optionally focusing a specific view (`vault`, `skills`, `codemorph`, `analysis`, `dashboard`).
- **`codebunker_doctor`**: Run a non-destructive diagnostic of CodeBunker Desktop connectivity, project sync, and (with `check_languages: true`) a read-only AST self-test across installed language packs.
- **`codebunker_speed`**: Measure real internet download speed, ping, and (with `include_upload: true`) upload speed via CodeBunker Live Monitor. Summarize the results concisely in Mbps and ms.

## Guidelines

- Always pass `project_dir` when operating on a specific workspace.
- Never assume CodeBunker Desktop is running; if a tool reports an offline error, ask the user to launch CodeBunker Desktop and try again.
