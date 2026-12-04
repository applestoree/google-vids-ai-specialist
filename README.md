# Google Vids AI Specialist

A skills-based ChatGPT specialist for Google Vids and Gemini video workflows. The plugin identity and version remain **1.3.0**. Plugin discoverability remains private; this GitHub source repository is **public**.

The specialist coordinates a single Home-first production dashboard, eight focused Skills, and a GitHub-backed project workspace. It prepares production plans and copy-ready assets; it does not directly operate Google Vids.

## Single interactive dashboard

The dashboard is one Home-first interface with seven views:

1. **Home** — workspace overview, active project, production status, and Quick Actions.
2. **Project Manager** — project brief, metadata, status, and workflow progress.
3. **Storyboard Studio** — scene structure, shot planning, and runtime allocation.
4. **AI Prompt Studio** — scene-specific, copy-ready generation prompts.
5. **Narration Studio** — Bahasa Melayu (Malaysia) narration and audio planning.
6. **Editing Studio** — edit decision list, scene order, timing, and transitions.
7. **Quality Control** — continuity, timing, factual accuracy, audio, and final review.

Quick Actions: **New Project**, **Analyse Image**, **Generate Prompt**, and **Create Storyboard**. Users can navigate between Home and a module while retaining the active project context within the current supported interaction.

## Eight Skills

| Skill | Responsibility |
|---|---|
| `interactive-dashboard` | Home dashboard, navigation, Project Selector, Quick Actions, and persistence indicators |
| `google-vids-workflow` | Master Agent / Master Orchestrator, routing, shared context, GitHub workflow, and quality control |
| `gemini-video-creation` | Video concept, storyboard, and scene planning |
| `ai-video-generation` | Text-to-video, image-to-video, reference-image, and generation prompt engineering |
| `ai-avatar-narration` | Avatar-led presenter and narration planning |
| `audio-narration` | Voice-over, dialogue, music direction, sound effects, and audio tracks |
| `video-editing` | Editing workflow, scene assembly, and edit guidance |
| `timing-transitions` | Runtime allocation, pacing, and transitions |

The Master Orchestrator routes requests to these existing Skills. The dashboard is the interface layer; Skills provide specialist guidance. No Skill is removed or replaced by this architecture.

## Project context and data contract

The Project Selector reads the workspace registry and the selected project's canonical manifest when repository access is available and authorized.

The shared project contract preserves these fields:

`project_id`, `project_name`, `objective`, `audience`, `platform`, `aspect_ratio`, `total_duration`, `language`, `creative_direction`, `scenes`, `prompts`, `narration`, `audio`, `editing`, and `status`.

Keep navigation state, active project context, production data, and persistence state distinct. Persistence states are `SAVED`, `PENDING`, `ERROR`, and `READ_ONLY`; they are not production lifecycle statuses. A project is `SAVED` only after a successful repository write and read-back verification.

The current workspace registry has no registered projects. The dashboard must show an empty state until a real project is created and verified; it must not display mock records as repository data.

## GitHub repository integration

Canonical repository: [applestoree/google-vids-ai-specialist](https://github.com/applestoree/google-vids-ai-specialist).

GitHub is the persistent, version-controlled store for plugin source and project workspace files. It is not a real-time database. Repository operations require a connected and authorized GitHub integration available to the assistant in the current ChatGPT environment.

A public repository URL or the presence of repository files does not automatically connect the plugin runtime. Skill files define the workflow; they do not create OAuth authorization, credentials, or an executable API connector.

The integration workflow separates:
- **READ** — inspect repository and project data.
- **PROPOSE** — prepare content and diffs without saving.
- **WRITE** — create/update only specifically approved files.
- **GIT** — branch, commit, PR, and merge actions with their own authorization requirements.

A write mechanism that automatically creates a commit must be disclosed as both a file write and a commit. PR creation and merge are separate actions. No merge is implied by approval of a previous step.

See [GitHub Integration Architecture](docs/architecture.md) and [GitHub Integration Workflows](docs/workflows.md).

## Workspace structure

- [Workspace guide](workspace/README.md)
- [Workspace registry](workspace/workspace.json)
- [Workspace JSON Schema](workspace/schemas/workspace.schema.json)
- [Project JSON Schema](workspace/schemas/project.schema.json)
- `workspace/projects/` — registered project records.
- `workspace/templates/` — reusable project templates.
- `workspace/history/` — guidance for project audit events; Git history remains authoritative.

Project creation and updates must validate IDs, paths, schemas, and cross-file references. Never register a project before its manifest is valid.

## Production status and language

Production status sequence: `DRAFT → IN_PROGRESS → REVIEW → APPROVED → COMPLETED`. These labels track planning/review progress only; they do not mean a video has been rendered, exported, or published.

All spoken narration defaults to **Bahasa Melayu (Malaysia)**, represented as `ms-MY`, not Bahasa Indonesia, unless the user explicitly requests another language. English visual prompts may be used where helpful for model clarity.

Google official documentation remains the source of truth. Verify current feature availability and do not invent Google Vids capabilities, product specifications, prices, or offers.

## Capability boundaries

- The dashboard is an interactive ChatGPT response where supported, not a permanently mounted standalone application.
- It does not guarantee persistent in-memory state across separate chats.
- GitHub persistence depends on an actual connected, authorized integration and successful write/read-back verification.
- The plugin does not directly connect to, create, edit, render, export, or publish a Google Vids project.
- It prepares copy-ready assets and guides the user through documented Google Vids workflows.

## Documentation

- [GitHub Integration Architecture](docs/architecture.md)
- [GitHub Integration Workflows](docs/workflows.md)
- [Workspace Guide](workspace/README.md)
- [Official Google documentation index](skills/google-vids-workflow/references/official-docs.md)
