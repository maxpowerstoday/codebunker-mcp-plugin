---
name: snapshots
description: >-
  Create local recovery snapshots in CodeBunker before and after high-impact edits or refactors.
  Use when the user asks for a checkpoint, backup, pre-flight snapshot, or post-flight snapshot
  in CodeBunker.
---

# CodeBunker Recovery Snapshots

Use the `codebunker_snapshot` MCP tool from the `codebunker` server to capture safe recovery checkpoints in the user's local CodeBunker workspace.

## Snapshot Types

- `ai_pre_flight`: Use immediately **before** large multi-file refactors, migrations, or automated edits.
- `ai_post_flight`: Use **after** verifying that a complex change succeeded.
- `manual`: Default user-requested checkpoint.
- `auto_checkpoint`: Routine milestone checkpoint.
- `emergency`: Urgent recovery point when investigating instability.

## Workflow

1. Pass `project_dir` pointing to the active workspace root, a clear `message` describing the milestone, and the appropriate `snapshot_type`.
2. If CodeBunker Desktop is offline, notify the user to start CodeBunker Desktop before proceeding with high-impact changes.
3. Confirm the created snapshot ID and message back to the user.
