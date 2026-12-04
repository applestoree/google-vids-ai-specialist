---
name: interactive-dashboard
description: Use when the user wants the Home-first interactive Google Vids production dashboard, module navigation, quick actions, project overview, or guided production controls in ChatGPT.
---

# Interactive Google Vids Production Dashboard

## Purpose and Home behavior

Render one compact, mobile-friendly, Home-first dashboard as the primary interface for a Google Vids AI Specialist workflow. Home is the navigation hub, not a separate hosted application. Show Home first for general/new plugin tasks or when the user asks to return Home. For a direct, narrowly scoped request, open the relevant module without forcing an unrelated tour.

## Dashboard views

The dashboard contains seven views in one interface:

1. **Home** — workspace overview, active project summary, production status, and Quick Actions.
2. **Project Manager** — create/continue projects, project brief, metadata, status, and progress.
3. **Storyboard Studio** — scene breakdown, shot planning, and timeline.
4. **AI Prompt Studio** — scene-specific generation prompts and continuity constraints.
5. **Narration Studio** — Bahasa Melayu (Malaysia) script, delivery, and audio plan.
6. **Editing Studio** — edit decision list, scene order, timing, transitions, and track notes.
7. **Quality Control** — production checks, unresolved issues, and approval readiness.

These are views of one dashboard, not separate dashboards or independently persisted applications.

## Project Selector and shared context

The Project Selector identifies the active project from the workspace index when repository access is available and authorized. Load the matching project manifest before presenting project-specific data. Do not invent projects or show mock records as real repository data. If the repository or project cannot be read, show a clear unavailable/READ_ONLY state and continue with conversation-only work where appropriate.

Use the shared project fields:
`project_id`, `project_name`, `objective`, `audience`, `platform`, `aspect_ratio`, `total_duration`, `language`, `creative_direction`, `scenes`, `prompts`, `narration`, `audio`, `editing`, `status`.

Keep the active `project_id` stable when switching modules. All modules operate on the same active project context. Preserve stable scene IDs. Update only the module-owned fields and explicitly identify downstream impacts before changing dependent content. Never mix data from different projects.

## Quick Actions

- **New Project** → Project Manager.
- **Analyse Image** → image understanding / creative brief workflow coordinated by the Master Agent.
- **Generate Prompt** → AI Prompt Studio, using available project and reference context.
- **Create Storyboard** → Storyboard Studio.

Quick Actions must retain or initialize the correct active project context. Do not imply that a project was created or saved until the relevant repository operation succeeds and is verified.

## Navigation and state model

Allow navigation Home ↔ any module. Each module offers a clear route back to Home. Returning Home or switching modules should retain the active project context within the current supported interaction.

Keep these state categories separate:
- **Navigation state** — current view/module and navigation history.
- **Project state** — selected project ID and loaded project manifest.
- **Production state** — brief, scenes, prompts, narration, audio, editing, and production status.
- **Persistence state** — repository read/write condition.

Persistence states:
- `SAVED` — repository write succeeded and read-back was verified.
- `PENDING` — changes are proposed or unsaved.
- `ERROR` — write or verification failed.
- `READ_ONLY` — data is being inspected without write authorization or repository write capability.

Persistence state is not the same as production status. Production status values are `DRAFT`, `IN_PROGRESS`, `REVIEW`, `APPROVED`, and `COMPLETED`. These indicate workflow progress only, not actual rendering, export, or publication.

## Interaction rules

- Use native interactive ChatGPT response components when available. Controls must be functional and connected to displayed state; never imply a click, save, export, or production action occurred unless confirmed.
- Keep the dashboard compact and mobile-friendly. Prefer one concise question for an essential missing detail; allow partial progress and sensible defaults.
- Preserve project context and user-approved decisions within the current conversation. Do not claim durable cross-chat persistence without an actual storage integration.
- When a parameter changes, update dependent scenes, prompts, narration, timing, and status consistently.
- Clearly distinguish draft, proposed, approved, saved, and completed work.
- Do not label changes SAVED until repository read-back verification succeeds.

## Scene and timeline integrity

A scene/timeline item should preserve stable `scene_id` or scene number, start, end, duration, visual beat/action, camera direction, on-screen text, prompt reference, narration, audio notes, and transition when relevant. Ensure scene durations sum exactly to `total_duration`. Do not invent values for unknown fields; mark them unset or use a clearly labelled proposed default.

## Language and accuracy

All spoken narration defaults to Bahasa Melayu (Malaysia), not Bahasa Indonesia, unless the user explicitly requests another language. Visual prompts may be in English when useful. Preserve supplied people, products, wardrobe, locations, logos, and factual constraints. Use the shared official Google documentation index at `../google-vids-workflow/references/official-docs.md`; verify changing features against live official pages and the user's account UI.

## Capability boundary

This dashboard is rendered as an interactive ChatGPT response where supported. It is not a permanently mounted standalone app, does not guarantee cross-chat persistence, and does not by itself establish a GitHub connection. Repository access requires an available, connected, and authorized GitHub integration. The dashboard does not connect to or directly create/edit/render Google Vids projects. Provide manual Google Vids steps and copy-ready assets. Never claim an action succeeded without confirmation.
