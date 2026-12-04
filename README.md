# Google Vids AI Specialist

Private skills-only ChatGPT plugin for Google Vids and Gemini video workflows. Version **1.3.0** introduces a Home-first interactive production dashboard coordinated by `google-vids-workflow` as the Master Agent / Master Orchestrator.

## Single interactive dashboard

The dashboard is one Home-first interface with seven views:
1. **Home** — workspace overview, active project, production status, and Quick Actions.
2. **Project Manager** — project brief, metadata, status, and workflow progress.
3. **Storyboard Studio** — scene structure, shot planning, and runtime allocation.
4. **AI Prompt Studio** — scene-specific, copy-ready generation prompts.
5. **Narration Studio** — Bahasa Melayu (Malaysia) narration and audio planning.
6. **Editing Studio** — edit decision list, scene order, timing, and transitions.
7. **Quality Control** — continuity, timing, factual accuracy, audio, and final review.

Quick Actions: New Project, Analyse Image, Generate Prompt, and Create Storyboard. Users can navigate from Home into a module and return Home without intentionally discarding the active project context. Module activation delegates to the relevant existing Skill; no Skills are removed or replaced.

## Dashboard context and state

The Project Selector uses the workspace project index and each project's canonical manifest when repository data is available and authorized. The shared project contract uses: `project_id`, `project_name`, `objective`, `audience`, `platform`, `aspect_ratio`, `total_duration`, `language`, `creative_direction`, `scenes`, `prompts`, `narration`, `audio`, `editing`, and `status`.

Keep navigation state, active project context, production data, and persistence state distinct. Persistence states are `SAVED`, `PENDING`, `ERROR`, and `READ_ONLY`; they are not production lifecycle statuses. A project is `SAVED` only after a successful repository write and read-back verification. Returning Home or changing modules should retain the active project context within the current supported interaction.

## Existing Skills

- `interactive-dashboard`
- `google-vids-workflow`
- `gemini-video-creation`
- `ai-video-generation`
- `ai-avatar-narration`
- `video-editing`
- `audio-narration`
- `timing-transitions`

## Production status and language

Production status: `DRAFT → IN_PROGRESS → REVIEW → APPROVED → COMPLETED`. These labels track planning/review progress only; they do not mean a video has been rendered, exported, or published.

All spoken narration defaults to **Bahasa Melayu (Malaysia)**, not Bahasa Indonesia. Google official documentation remains the source of truth; check current availability and do not invent Google Vids capabilities.

## Capability boundary

The dashboard is an interactive ChatGPT response where supported, not a permanently mounted standalone app. It does not guarantee persistent state across separate chats. GitHub is persistent repository storage, not a real-time database. Repository access depends on an available, connected, and authorized GitHub integration; the presence of repository files alone does not automatically connect the plugin runtime. The plugin does not directly connect to, create, render, or edit a Google Vids project. It prepares copy-ready assets and guides the user through documented workflows.
