# Google Vids AI Specialist Workspace

Workspace is the persistent project-data area for the Google Vids AI Specialist plugin.

## Principles

- `workspace.json` is the project index; each project's `project.json` is its canonical manifest.
- Project data is isolated under `projects/<project_id>/`.
- Project IDs are stable and unique. A project ID must match its directory name.
- Templates are starting points, not active projects.
- No sample project is registered by default.
- The canonical project fields from plugin v1.3.0 are preserved.
- Narration defaults to Bahasa Melayu (Malaysia), represented as `ms-MY`.
- GitHub is persistent storage, not a real-time database. A save is complete only after the write succeeds and read-back verification passes.

## Directory map

- `workspace.json`: index of registered projects.
- `schemas/`: JSON Schema contracts for workspace and project manifests.
- `projects/`: actual project records, one directory per project ID.
- `templates/project-template/`: reusable starter files for a new project.
- `history/`: human-readable guidance for audit events. Git commits remain the authoritative version history.

## Project creation

1. Generate a unique `project_id`.
2. Copy the project template into `projects/<project_id>/`.
3. Set the same ID in the directory, project manifest, and workspace index.
4. Validate the manifest and index against their schemas.
5. Review the proposed diff and obtain approval for the specific write.
6. Write the files, read them back, and verify the saved content.

Do not register a project until its project directory and manifest are valid.

## Persistence states

- `SAVED`: write succeeded and read-back was verified.
- `PENDING`: local or proposed changes are not yet persisted.
- `ERROR`: a write or verification operation failed.
- `READ_ONLY`: data is being inspected without write authorization.

These persistence states are separate from the production `status` stored in `project.json`.

## Validation

Use JSON Schema Draft 2020-12:
- `schemas/workspace.schema.json`
- `schemas/project.schema.json`

The schemas validate the agreed contract while allowing future compatible extension fields.
