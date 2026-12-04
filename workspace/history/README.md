# Workspace History

Git commit history is the authoritative record of persisted repository changes. This directory defines a readable event-record convention for project-level audit trails.

## Event record contract

A history event should contain:

```json
{
  "event_id": "unique_event_id",
  "project_id": "project_id",
  "action": "UPDATE_STORYBOARD",
  "changed_files": [
    "projects/project_id/storyboard.md"
  ],
  "timestamp": "2026-01-01T00:00:00Z",
  "commit_sha": "git_commit_sha",
  "verification_status": "VERIFIED"
}
```

## Rules

- `event_id` must be unique.
- `project_id` must identify an existing project.
- `changed_files` must contain repository-relative paths belonging to that project, unless the event explicitly describes a workspace-level change.
- `timestamp` uses ISO 8601 date-time.
- `commit_sha` identifies the commit that persisted the change.
- `verification_status` is one of `VERIFIED`, `PARTIALLY_VERIFIED`, `FAILED`, or `NOT_VERIFIED`.
- Never record a write as verified until the saved content has been read back and checked.
- Do not use this event convention as a substitute for Git commit history.

## Persistence states

Dashboard persistence states (`SAVED`, `PENDING`, `ERROR`, `READ_ONLY`) describe the current save condition. They are not production lifecycle states.
