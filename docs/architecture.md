# GitHub Integration Architecture

**Repository:** applestoree/google-vids-ai-specialist  
**Workspace contract:** 1.0.0  
**Dashboard baseline:** Requirement Specification v1.4.0

## 1. Purpose
Define how the Google Vids AI Specialist reads and updates its GitHub-backed workspace while preserving plugin identity, all eight Skills, and the canonical project data contract.

GitHub is persistent version-controlled storage for plugin source and workspace artifacts. It is not a realtime database or a continuously running application backend.

## 2. Integration boundary

User → Single Interactive Dashboard → Google Vids AI Specialist / Master Orchestrator → Connected and Authorized GitHub Integration → Repository.

The dashboard and Skills define user experience and operating rules. Actual repository I/O is performed by a GitHub integration available and authorized in the current ChatGPT environment. Markdown instructions do not create OAuth authorization, credentials, a network client, or an executable connector inside the plugin. A public repository URL alone does not grant access.

## 3. Repository boundaries
Keep these domains identifiable:
- Plugin source: plugin.json, .codex-plugin/, skills/, and root documentation.
- Workspace data: workspace/.
- Architecture documentation: docs/.

Do not change Plugin ID, plugin identity, version, visibility, or the eight existing Skills as a side effect of workspace operations. Workspace writes must not silently modify plugin source.

## 4. Workspace data model
- workspace/workspace.json is the project registry.
- Each registry entry contains project_id, project_name, production_status, current_stage, project_path, and last_updated.
- project_path points to the canonical project.json under workspace/projects/<project_id>/.
- project.json follows workspace/schemas/project.schema.json.
- workspace/workspace.json follows workspace/schemas/workspace.schema.json.
- Templates are not active projects and must not appear in the registry.
- An empty projects array means no registered projects; do not show mock/sample projects as real.

Canonical project fields: project_id, project_name, objective, audience, platform, aspect_ratio, total_duration, language, creative_direction, scenes, prompts, narration, audio, editing, status. Spoken narration defaults to Bahasa Melayu (Malaysia), ms-MY.

## 5. Access and approval model
| Mode | Purpose | Approval |
|---|---|---|
| READ | Read metadata, refs, index, schemas, project files, history | No write approval; access still required |
| PROPOSE | Prepare content and exact diffs without writing | No write approval; remains unsaved |
| WRITE | Create/update approved files | Explicit approval for exact paths and content |
| BRANCH | Create/update a branch | Explicit authorization for branch action |
| COMMIT | Persist a tree as a commit | Explicit authorization covering commit |
| PR | Create/update pull request | Separate explicit authorization |
| MERGE | Merge pull request | Separate explicit authorization |

Approval for one action does not authorize later or unrelated actions. If a write endpoint automatically creates a commit, disclose and obtain approval for both effects. Never infer merge approval.

## 6. Read architecture
1. Verify repository identity and access.
2. Read repository metadata and intended branch/ref.
3. Read workspace/workspace.json and validate its schema.
4. Enumerate only actual registry entries.
5. Validate selected project ID and safe path before reading.
6. Read project.json from the same ref; validate schema and match IDs across registry, manifest, and directory.
7. Load supporting files only after validation.
8. Mark active context READ_ONLY until an approved write is performed and verified.

Reject absolute paths, traversal segments, unexpected roots, and paths outside workspace/projects/<project_id>/. Do not guess paths from invalid entries.

## 7. Write architecture
1. Identify project, target branch, and exact paths.
2. Read current content and version/SHA for every target.
3. Prepare complete content; validate JSON, schema, references, and cross-file relationships.
4. Produce a file-level diff with create/update/delete, reason, and impact.
5. Disclose commit side effects of the write mechanism.
6. Obtain explicit approval for exact write scope and Git operations.
7. Write only approved paths on the authorized branch; do not force-update.
8. Read every changed file back from the resulting ref.
9. Compare read-back content with intended content and verify approved diff scope.
10. Report branch, commit, changed paths, and verification status.

Never overwrite based on stale reads. On conflict, fetch latest state, reconcile, prepare a new diff, and obtain renewed approval if content or scope changes.

## 8. Git lifecycle
- Normal development uses feature/*, docs/*, or fix/* branches based on the latest intended base.
- Keep plugin-source and project-workspace changes separate where practical.
- Never force-push.
- Commit messages use type(scope): description.
- PR creation and merge are separate authorized actions.
- Review PR scope, schemas, IDs, paths, regression, and read-back evidence.
- Merge only after separate explicit user approval.
- Initial migration into an empty repository was a one-time bootstrap exception.

## 9. Error model
| Error | Meaning | Recovery |
|---|---|---|
| NOT_FOUND | Repository/ref/path missing | Verify exact identity/path/ref; do not invent replacements |
| UNAUTHORIZED | Connection/authentication unavailable | Ask user to connect or reauthorize GitHub |
| FORBIDDEN | Required permission missing | Request correct permission through GitHub UI |
| CONFLICT | Branch head or file version changed | Fetch latest, compare, reconcile, re-approve changed diff |
| VALIDATION_ERROR | JSON/schema/ID/path invalid | Correct proposal before write |
| RATE_LIMITED | GitHub rate limit | Pause; retry after appropriate interval |
| NETWORK_ERROR | Transport failure | Verify current state before retrying |
| UNKNOWN_ERROR | Unclassified failure | Preserve evidence; do not claim success |

Never request or store a personal access token in chat or repository files.

## 10. Verification and persistence
Verification: VERIFIED means all required read-back, schema, identity, path, and approved-scope checks pass; PARTIALLY_VERIFIED means some checks could not be completed; FAILED means a required check failed; NOT_VERIFIED means evidence is insufficient.

Persistence: SAVED means write and read-back passed; PENDING means proposed but not persisted; ERROR means write or verification failed; READ_ONLY means inspection only or write authorization/capability unavailable. These are distinct from production status (DRAFT, IN_PROGRESS, REVIEW, APPROVED, COMPLETED).

## 11. Audit trail
Git commit history is authoritative for persisted changes. Project event records may be maintained under workspace/history/ and should reference commit SHA, project ID, changed paths, timestamp, and verification status. Never record VERIFIED before read-back checks pass.

## 12. Capability limitations
- GitHub is not a realtime database; re-read to obtain current repository state.
- A ChatGPT dashboard response is not a permanently mounted SPA and does not guarantee cross-chat in-memory state.
- A Skill file is guidance, not an executable GitHub API integration.
- Repository access requires an actual connected and authorized GitHub integration in the current environment.
- The plugin does not directly create, edit, render, export, or publish Google Vids projects.