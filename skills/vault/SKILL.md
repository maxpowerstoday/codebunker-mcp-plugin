---
name: vault
description: >-
  Save source files, configuration templates, SQL queries, or generated code snippets
  to the user's local CodeBunker Vault with structured titles, language metadata, and notes.
  Use when the user asks to save, archive, bookmark, or send code or notes to CodeBunker Vault.
---

# CodeBunker Vault Capture

Use the `codebunker_vault_send` MCP tool from the `codebunker` server to store reusable code, configuration files, or generated snippets in the user's local CodeBunker Vault.

## Workflow

1. **Determine the source:**
   - If the user references an existing workspace file, pass `file_path` (absolute or workspace-relative) and `project_dir`.
   - If the user wants to store a snippet generated in chat or an excerpt, pass `content` directly along with a clear `title` and `language`.
2. **Add high-signal metadata:**
   - Provide a concise, searchable `title` (e.g., `"JWT Refresh Middleware"` rather than `"snippet"`).
   - Provide a short `note` explaining context, usage constraints, or why it was archived when helpful.
   - Set `language` explicitly when passing raw `content` (e.g., `typescript`, `rust`, `sql`, `yaml`, `json`).
3. **Handle offline state gracefully:**
   - If the tool reports that CodeBunker Desktop is not running, inform the user clearly to launch CodeBunker Desktop and retry—do not fabricate success or fall back to arbitrary shell commands.
4. **Confirm concisely:**
   - Report the saved title, detected language, and line count. Offer to open the Vault view via `codebunker_open` (`view: "vault"`) if the user wants to inspect it immediately.
