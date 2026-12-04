# Google Vids AI Specialist

Private skills-only ChatGPT plugin for Google Vids and Gemini video workflows. Version **1.3.0** introduces a Home-first interactive production dashboard coordinated by `google-vids-workflow` as the Master Agent / Master Orchestrator.

## Home dashboard
The Home dashboard is the primary entry point and routes work to six modules:
1. **Project Manager** — project brief, metadata, status, and workflow progress.
2. **Storyboard Studio** — scene structure, shot planning, and runtime allocation.
3. **AI Prompt Studio** — scene-specific, copy-ready generation prompts.
4. **Narration Studio** — Bahasa Melayu (Malaysia) narration and audio planning.
5. **Editing Studio** — edit decision list, scene order, timing, and transitions.
6. **Quality Control** — continuity, timing, factual accuracy, audio, and final review.

Quick Actions: New Project, Analyse Image, Generate Prompt, and Create Storyboard. Users can navigate from Home into a module and return Home. Module activation delegates to the relevant existing Skill; no Skills are removed or replaced.

## Existing Skills
- `interactive-dashboard`
- `google-vids-workflow`
- `gemini-video-creation`
- `ai-video-generation`
- `ai-avatar-narration`
- `video-editing`
- `audio-narration`
- `timing-transitions`

## Shared project data contract
The common project model uses: `project_id`, `project_name`, `objective`, `audience`, `platform`, `aspect_ratio`, `total_duration`, `language`, `creative_direction`, `scenes`, `prompts`, `narration`, `audio`, `editing`, and `status`. Scene/timeline outputs should carry stable scene identity, start/end/duration, visual action, camera direction, on-screen text, prompt, narration, audio notes, and transition where relevant. Scene durations must sum to `total_duration`.

Production status: `DRAFT → IN_PROGRESS → REVIEW → APPROVED → COMPLETED`. These labels track planning/review progress only; they do not mean a video has been rendered, exported, or published.

All spoken narration defaults to **Bahasa Melayu (Malaysia)**, not Bahasa Indonesia. Google official documentation remains the source of truth; check current availability and do not invent Google Vids capabilities.

## Capability boundary
The dashboard is an interactive ChatGPT response where supported, not a permanently mounted standalone app. Skills can coordinate planning and structured outputs in the conversation, but do not guarantee persistent state across separate chats. The plugin does not directly connect to, create, render, or edit a Google Vids project. It prepares copy-ready assets and guides the user through documented workflows.
