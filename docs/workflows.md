# GitHub Integration Workflows

Follow docs/architecture.md for the integration boundary and approval model.

## A. Repository preflight
1. Confirm repository is exactly applestoree/google-vids-ai-specialist.
2. Confirm it is accessible and not archived.
3. Read default branch and intended working ref.
4. Confirm current ref head before planning a write.
5. Confirm the GitHub integration has required access.
6. If access is missing, stop repository operations and report UNAUTHORIZED or FORBIDDEN. Never ask the user to paste a token.

## B. Discover projects
1. Read workspace/workspace.json from the selected ref.
2. Parse JSON and validate against workspace/schemas/workspace.schema.json.
3. If projects is empty, show No registered projects.
4. Validate required fields and project_path for every entry.
5. Display only verified registry entries; do not synthesize examples.

## C. Load a project
1. User selects a registered project.
2. Validate project_id format.
3. Validate project_path is relative under workspace/projects/<project_id>/ and ends in project.json.
4. Reject traversal, absolute paths, unexpected roots, and mismatched directory IDs.
5. Read project.json from the same ref as the workspace index.
6. Parse and validate against workspace/schemas/project.schema.json.
7. Verify manifest project_id matches the index entry and directory.
8. Read only required supporting files.
9. Set active project context and persistence state READ_ONLY.

If identity/path/schema validation fails, do not load that project. Report the failed check.

## D. Prepare a project change
1. Identify affected project fields and files.
2. Preserve stable project and scene identifiers.
3. Read current content and SHAs from the intended branch.
4. Draft complete new content; do not patch based on unseen or stale data.
5. Validate JSON syntax, schema constraints, references, IDs, path boundaries, and scene/timeline consistency.
6. Prepare a concise diff listing exact paths, action, reason, and downstream impact.
7. Mark changes PENDING; do not describe them as saved.

## E. Approve and write
1. Present exact target paths and create/update/delete actions.
2. State branch/ref and whether the write mechanism creates a commit automatically.
3. State additional Git side effects.
4. Obtain explicit approval for exact scope and side effects.
5. Re-fetch current branch head and target versions immediately before writing.
6. If state differs from reviewed diff, stop, reconcile, and obtain renewed approval.
7. Write only approved paths using a non-force update.
8. Do not modify unrelated README, plugin config, Skills, or workspace files.

## F. Read-back verification
For each changed file: fetch from the exact resulting ref; confirm path exists; compare content with intended content; parse JSON and validate schemas; verify IDs and references; compare Git diff against approved paths; confirm no unrelated file changed or was deleted.

Set VERIFIED/SAVED only if all required checks pass. Otherwise report ERROR/FAILED or PARTIALLY_VERIFIED.

## G. Branch, commit, PR, and merge
- Create a branch only from the intended, freshly checked base.
- Use feature/docs/fix branch naming.
- Commit only when commit is explicitly authorized.
- PR creation is a separate action; include scope, verification, and test evidence.
- Review PR file list and diff against approved scope.
- Merge only after separate explicit approval.
- Do not delete branches or close PRs unless separately authorized.

## H. Conflict and failure recovery
CONFLICT: stop write; fetch latest branch and files; compare; reconcile; show a new diff and obtain renewed approval if content or paths change.
NOT_FOUND: check exact repository, path, branch, and case; do not create a missing file unless creation is approved.
UNAUTHORIZED/FORBIDDEN: stop writes; ask user to connect GitHub or grant access through official UI.
VALIDATION_ERROR: do not write invalid JSON, schema violations, unsafe paths, mismatched IDs, or broken references.
RATE_LIMITED/NETWORK_ERROR: do not repeat unchanged requests rapidly; re-check state before retrying to avoid duplicate operations.

## I. Project creation sequence
1. Prepare a unique project_id.
2. Copy the template into workspace/projects/<project_id>/.
3. Fill project.json with canonical project fields.
4. Add approved supporting files (brief, storyboard, prompts, narration, editing, QC).
5. Validate manifest and supporting references.
6. Add one corresponding entry to workspace/workspace.json.
7. Validate the updated index.
8. Review the complete multi-file diff and obtain approval for all paths.
9. Write approved files and index update.
10. Read back every file and verify registry/manifest consistency.

Do not register a project before its directory and manifest are valid. Do not register the template itself as a project.

## J. Project update sequence
1. Load active project from the same intended ref.
2. Identify module-owned fields/files to update.
3. Preserve project ID and stable scene IDs.
4. Update only approved content and necessary dependent references.
5. Keep registry status/stage/timestamp consistent with project state when those fields change.
6. Review exact diff and obtain approval.
7. Write, read back, and verify all affected files.

## K. Audit event record
After a verified project write, an event record may be prepared under workspace/history/ only when that path is included in the approved write scope. Include event_id, project_id, action, changed_files, ISO 8601 timestamp, commit_sha, and verification_status. Git history remains authoritative. Never record VERIFIED if read-back checks failed.