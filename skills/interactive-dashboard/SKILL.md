---
name: interactive-dashboard
description: Use when the user wants the Home-first interactive Google Vids production dashboard, module navigation, quick actions, project overview, or guided production controls in ChatGPT.
---

# Interactive Google Vids Production Dashboard

## Purpose and Home behavior
Render a compact, mobile-friendly Home dashboard as the primary entry point for a new Google Vids AI Specialist workflow. Home is the navigation hub; it is not a separate hosted application. Show the Home dashboard first when the user starts a general plugin task or asks to return Home. For a direct, narrowly scoped request, open the relevant module without forcing an unrelated tour.

## Home dashboard
Present six navigable modules:
1. **Project Manager** — create/continue projects, brief, project metadata, status, and progress.
2. **Storyboard Studio** — scene breakdown, shot planning, and timeline.
3. **AI Prompt Studio** — scene-specific generation prompts and continuity constraints.
4. **Narration Studio** — Bahasa Melayu (Malaysia) script, delivery, and audio plan.
5. **Editing Studio** — edit decision list, scene order, timing, transitions, and track notes.
6. **Quality Control** — production checks, unresolved issues, and approval readiness.

Quick Actions:
- **New Project** → Project Manager.
- **Analyse Image** → image understanding / creative brief workflow coordinated by the Master Agent.
- **Generate Prompt** → AI Prompt Studio, using available project and reference context.
- **Create Storyboard** → Storyboard Studio.

Allow navigation Home ↔ Module. Each module view should offer a clear route back to Home. Activating a module routes the task to its corresponding existing Skill; the dashboard is the interface layer and Skills are the expertise/workflow layer.

## Interaction rules
- Use native interactive ChatGPT response components when available. Controls must be functional and connected to displayed state; never imply a click, save, export, or production action occurred unless confirmed.
- Keep the dashboard compact and mobile-friendly. Prefer one concise question for an essential missing detail; allow partial progress and sensible defaults.
- Preserve project context and user-approved decisions within the current conversation. Do not claim durable cross-chat persistence without an actual storage integration.
- When a parameter changes, update dependent scenes, prompts, narration, timing, and status consistently.
- Clearly distinguish draft, proposed, approved, and completed work.

## Shared project contract
Use the shared fields: `project_id`, `project_name`, `objective`, `audience`, `platform`, `aspect_ratio`, `total_duration`, `language`, `creative_direction`, `scenes`, `prompts`, `narration`, `audio`, `editing`, `status`.

A scene/timeline item should preserve stable `scene_id` or scene number, start, end, duration, visual beat/action, camera direction, on-screen text, prompt reference, narration, audio notes, and transition when relevant. Ensure scene durations sum exactly to `total_duration`. Do not invent values for unknown fields; mark them unset or use a clearly labelled proposed default.

Production status values: `DRAFT`, `IN_PROGRESS`, `REVIEW`, `APPROVED`, `COMPLETED`. These indicate workflow progress only, not actual rendering, export, or publication.

## Language and accuracy
All spoken narration defaults to Bahasa Melayu (Malaysia), not Bahasa Indonesia, unless the user explicitly requests another language. Visual prompts may be in English when useful. Preserve supplied people, products, wardrobe, locations, logos, and factual constraints. Use the shared official Google documentation index at `../google-vids-workflow/references/official-docs.md`; verify changing features against live official pages and the user's account UI.

## Capability boundary
This dashboard is rendered as an interactive ChatGPT response where supported. It is not a permanently mounted standalone app, does not guarantee cross-chat persistence, and does not connect to or directly create/edit/render Google Vids projects. Provide manual Google Vids steps and copy-ready assets. Never claim an action succeeded without confirmation.
